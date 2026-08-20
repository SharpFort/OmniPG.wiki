# 脚本部署（一键方案）

一键部署由 `scripts/deploy-all.sh` 编排五个阶段，每阶段对应一个子脚本。全部脚本遵循 `set -euo pipefail`：任一步失败立即退出。

## 一键部署命令

```bash
# 一键全量部署（默认 development）
bash scripts/deploy-all.sh development

# 或分步（等价于 deploy-all 的前四步）
bash scripts/deploy-infra.sh all development   # 1 基础设施
bash scripts/deploy-db.sh development          # 2 数据库
bash scripts/deploy-gateway.sh development     # 3 网关
bash scripts/init-apisix-routes.sh               # 4 APISIX 路由初始化（Logto 版）
bash scripts/e2e-test.sh                       # 5 端到端验收
```

## 总入口 scripts/deploy-all.sh 执行顺序

| 阶段 | 命令 | 失败提示 |
| --- | --- | --- |
| \[1/5] 基础设施 | `bash scripts/deploy-infra.sh all $ENV` | 检查 Pigsty 安装/部署日志 |
| \[2/5] 数据库 | `bash scripts/deploy-db.sh $ENV` | 检查 bootstrap/迁移/apply-src 日志 |
| \[3/5] 网关 | `bash scripts/deploy-gateway.sh $ENV` | 检查 docker compose 与健康检查输出 |
| \[4/5] APISIX 路由初始化 | `cd gateway && bash ../scripts/init-apisix-routes.sh`（Logto 版，2026-08-19 起唯一部署链入口） | Logto 运行（:3001 JWKS）、`APISIX_ADMIN_KEY` / `LOGTO_WEBHOOK_SIGNING_KEY`、`docker logs app-apisix` |
| \[5/5] E2E 测试 | `bash scripts/e2e-test.sh` | 服务状态与 Logto 登录链路 |

> 注：第 4 步前会 `export $(grep -v '^#' .env | xargs)` 加载 `gateway/.env`（`APISIX_ADMIN_KEY`、`JWKS_JSON` 等）。

## deploy-infra.sh：Pigsty 基础设施

```bash
bash scripts/deploy-infra.sh [all|db|gateway] [environment]
```

| 步骤 | 动作 | 说明 |
| --- | --- | --- |
| \[1/5] | 检测/安装 Pigsty | `$HOME/pigsty` 不存在则 `curl https://pigsty.cc/get | bash -s v4.4.0` |
| \[2/5] | 复制唯一配置文件 | `infra/pigsty.yml`（唯一 inventory；db/gateway 模式经官方剧本 + `LIMIT` 主机限制） |
| \[3/5] | 复制配置 | pigsty.yml 复制到 `~/pigsty/`；db/all 模式额外复制 `pgbouncer.ini`、`userlist.txt`（/etc/pgbouncer，chmod 640）、`redis.conf`（/etc/redis）；pg\_hba 由 pigsty.yml 的 `pg_hba_rules` 生成 |
| \[4/5] | 执行部署 | `~/pigsty/deploy.yml`，随后 `./etcd.yml` |
| \[5/5] | 验证 | PG 5432 / pgBouncer 6432（app\_owner 登录）、`redis-cli ping`、etcd `https://127.0.0.1:2379/health` |

失败计数 >0 则 exit 1。幂等性：Pigsty 已安装时跳过下载；Pigsty playbook 自身可重复执行。

## deploy-db.sh：数据库 schema 与迁移（dbmate）

```bash
bash scripts/deploy-db.sh [environment] [db_port]   # 默认端口 5432
```

连接凭据全部来自 `.env.<environment>`（`DB_USER`/`DB_PASSWORD`/`DB_NAME`/`DB_HOST`），不硬编码密码：

| 步骤 | 动作 | 说明 |
| --- | --- | --- |
| \[1/4] | bootstrap | `apply-src.sh $DB_URI --bootstrap`：init（扩展/schema/角色）+ `src/public/types`（枚举）前置——迁移 059/060 引用 src 枚举，必须先建（依赖倒置修复） |
| \[2/4] | dbmate up | `export DBMATE_DATABASE_URL=$DB_URI; dbmate up`（在 `db/` 下读取 dbmate.toml，migrations\_dir=`./migrations/public`） |
| \[3/4] | apply-src 全量 | 幂等源码重放（见下） |
| \[4/4] | 验证 | `dbmate status` |

`scripts/apply-src.sh` 全量重放顺序与规则：

    §6.3 迁移目录代码对象扫描（CREATE FUNCTION/VIEW/TRIGGER/TYPE/POLICY 命中即失败）
    → src/public/types（枚举）→ src/public 其余（functions/triggers/views/privileges）
    → api_v1/_shared + api_v1/public 的 rpc → views → 其余（privileges/zz_grant_all.sql 排最后）
    → db/init → db/migrations/public 重放（幂等性验证）
    每遍失败文件进重试队列，最多 3 遍收敛；3 遍仍失败 = 真错误，终止。

## deploy-gateway.sh：PostgREST / APISIX / Logto

```bash
bash scripts/deploy-gateway.sh [environment]
```

| 步骤 | 动作 | 说明 |
| --- | --- | --- |
| \[1/5] | 复制环境配置 | `cp .env.$ENV gateway/.env`（⚠️ 占位符不展开，见 [environment-config.md](03-部署指南-environment-config)） |
| \[2/5] | 拉取镜像 | `docker compose pull --ignore-pull-failures`（syncer 已退役移除） |
| \[3/5] | 重启服务 | `docker compose down && docker compose up -d` |
| \[4/5] | 等待 | sleep 15 + 加载 gateway/.env |
| \[5/5] | 健康检查 | APISIX `http://localhost:7085/status`、PostgREST `http://localhost:3100/`、Logto `http://localhost:3001/oidc/.well-known/openid-configuration`、Swagger `http://localhost:8082/` |

> ✅ 2026-08-19：`docker compose build syncer` 与 `policy-syncer` 容器检查已从 deploy-gateway.sh 移除（Syncer 退役）。

## 网关路由初始化（新旧并存）

**目标架构事实（Logto 版路由集）**：由 `scripts/init-apisix-routes.sh` 定义，共 7 条——

| 路由 ID | 路径 | 优先级 | 要点 |
| --- | --- | ---: | --- |
| `logto_jwks` | `/.well-known/jwks` | 100 | 代理 Logto JWKS（app-logto:3001），公开 |
| `logto_proxy` | `/logto/*` | 60 | Logto 同源代理，`^/logto/(.*)` → `/$1` |
| `webhook_logto` | `POST /rpc/webhook_logto` | 95 | HMAC-SHA256 验签（`logto-signature-sha-256` vs rawBody），无 jwt-auth |
| `ensure_user` | `POST /rpc/ensure_user` | 80 | JWT auth（`key_claim_name: sub`），登录 JIT 建档 |
| `api_v1_public` | `/api/v1/public/*` | 50 | 重写 `^/api/v1/public/(.*)` → `/$1`，JWT auth |
| `rpc_all` | `/rpc/*` | 40 | 全部 RPC，JWT auth |
| `catch_all` | `/*` | 10 | 兜底，JWT auth |

同时写入 RS256 + Logto JWKS 的 `plugin_metadata/jwt-auth` 与全局 CORS（global\_rules/1）。执行：`bash scripts/init-apisix-routes.sh`（需 `gateway/.env` 的 `APISIX_ADMIN_KEY` 与 `LOGTO_WEBHOOK_SIGNING_KEY`，后者缺失 fail-closed `exit 1`）。完整路由表与优先级说明见 [网关路由](06-API参考-gateway-routing)。

> ✅ 2026-08-19 已收敛：`setup_apisix.sh` 与 `apisix.yaml`（Casdoor 时代残留）已删除，部署链（Makefile / deploy-all / deploy-gateway / deploy-gateway.yml）统一为 `init-apisix-routes.sh`。详见 [网关路由](06-API参考-gateway-routing)。

### init-apisix-routes.sh（Logto 版路由初始化，2026-08-19 起唯一部署链入口）

```bash
bash scripts/init-apisix-routes.sh   # 依赖 gateway/.env 的 APISIX_ADMIN_KEY 与 LOGTO_WEBHOOK_SIGNING_KEY（缺 signing key 时 webhook 路由 fail-closed）
```

| 步骤 | 动作 |
| --- | --- |
| \[0] | 幂等清理 Casdoor 时代旧路由（jwks / user\_login\_sso / refresh\_token\_rtr / casdoor\_proxy / api\_v1\_sys / api\_v1\_sales / api\_v1\_inventory） |
| \[1] | 等待 APISIX Status API（http://localhost:7085/status 返回 ok，15 次 × 1s） |
| \[2] | 从 Logto OIDC discovery（:3001）拉取 JWKS，PUT `plugin_metadata/jwt-auth`（RS256） |
| \[3] | PUT `global_rules/1`：全局 CORS（含 `logto-signature-sha-256` header） |
| \[4] | 创建 7 条业务路由（logto\_jwks / logto\_proxy / webhook\_logto / ensure\_user / api\_v1\_public / rpc\_all / catch\_all，均为 Admin API PUT，幂等） |

完成后输出 Dashboard（http://localhost:9180/ui）、Admin API（http://localhost:9180/apisix/admin）、Status API（http://localhost:7085/status）与路由数量。

> 🔒 2026-08-20 端口收敛：9080 为唯一对外端口；9180 仅内网管理；7085 仅本机回环；9443 不再映射宿主。详见 [APISIX 端口收敛与安全访问](08-运维-apisix-port-hardening)。

> ✅ 2026-08-19：Casdoor 时代 `setup_apisix.sh` 已删除，部署链统一为 `scripts/init-apisix-routes.sh`（RS256 + Logto JWKS、`/logto/*` 代理、`/rpc/webhook_logto` HMAC 验签、`/rpc/ensure_user`）。

## 初始化数据

| 数据 | 来源 | 说明 |
| --- | --- | --- |
| 种子数据 | `db/migrations/public/066_v010_seed_data.sql` | app\_config(14)、dict\_type(2)、dict\_data(9)、iam\_menu(55)，`ON CONFLICT (id) DO NOTHING` 幂等；iam\_menu 按 parent\_id 拓扑序 |
| 幂等源码 | `db/src/` + `db/api_v1/` | apply-src 全量重放（函数/视图/触发器/RLS/枚举/授权） |
| ip2region | `bash scripts/import-ip2region.sh [数据源] [PG_DSN]` | TRUNCATE 后全量重灌 `ip_region_v4`（默认 GitHub 免费版 ~52 万行） |
| GeoLite2 | `MAXMIND_LICENSE_KEY=xxx bash scripts/import-geolite2.sh [PG_DSN]` | 下载 GeoLite2-City-CSV → COPY staging → `import_geolite2_city()` 转换（ip2region 兜底） |

种子数据在 deploy-db 的 dbmate 阶段自动写入；ip2region/geolite2 不在 deploy-all 链中，按需执行。

## 部署后验证：verify-stack.sh / verify-fresh-db.sh / e2e-test.sh

### verify-stack.sh（全栈 10 项）

```bash
bash scripts/verify-stack.sh
```

覆盖：依赖预检（docker/curl/psql/python3）、容器→宿主 pgbouncer 网络链路、宿主 pgbouncer（authenticator 登录）、PostgREST OpenAPI、APISIX Status、Dashboard、路由清单（预期 7 条，Logto 版）、Logto OIDC Discovery、无 docker PG 残留。

> ✅ 2026-08-19：verify-stack.sh 已按 Logto 架构重写（Casdoor/Syncer 检查移除，8 项）。

### verify-fresh-db.sh（全新库冷启动）

```bash
bash scripts/verify-fresh-db.sh [dbname]   # 默认 app_db_verify，参照库 app_db
```

8 步：DROP+CREATE scratch 库（WITH FORCE）→ superuser 建扩展（内联最小集，权威 = Pigsty infra/\*.yml）→ 02-schemas + src types → `dbmate up`（--no-dump-schema）→ apply-src 全量 → apply-src 二遍（幂等验证）→ 与参照库结构比对（表/列/约束/种子/函数/视图/触发器/策略/索引，排除 pg\_cron）→ pgTAP。

生产无 sudo 时用 `PG_SUPER_CMD` / `PG_SUPER_POSTGRES_CMD` 覆盖超级用户执行方式。

### e2e-test.sh（Logto 版端到端）

```bash
bash scripts/e2e-test.sh
```

走 Logto OIDC authorization code + PKCE 全流程（`logto_login()` 模拟浏览器交互），随后验证：环境就绪（PostgREST 3100 / APISIX 路由 / Logto discovery / Swagger / Logto JWKS）、认证流程（登录拿 token、错误密码拒绝、无 token 401、带 token 访问镜像表、get\_user\_menu）、权限与镜像表只读（写操作被拒）等。可配置 `BASE_URL` / `PGRST_URL` / `LOGTO_URL` / `CLIENT_ID` / `ORG_ID` / `E2E_USER` / `E2E_PASSWORD` 等环境变量。

## 幂等性与重跑注意事项

| 脚本/阶段 | 幂等性设计 | 重跑注意事项 |
| --- | --- | --- |
| deploy-infra.sh | Pigsty 已安装检测；playbook 可重跑 | 配置变更后重跑会覆盖 `~/pigsty/pigsty.yml` 与 /etc 下配置文件 |
| deploy-db.sh | bootstrap 全 IF NOT EXISTS；dbmate 跳过已应用；apply-src 全量重放两遍不炸（DDL 均幂等）；§6.3 扫描零容忍 | 迁移若含非幂等 DDL 会在 apply-src 重放时暴露；先 `dbmate status` 确认账本 |
| deploy-gateway.sh | `down`+`up` 重建容器，环境变量即配置 | ✅ 2026-08-19：syncer build/检查段已移除 |
| init-apisix-routes.sh | Admin API PUT 幂等（同 id 覆盖），开头清理 Casdoor 时代残留路由 | 唯一路由脚本（2026-08-19 起） |
| import-*.sh | TRUNCATE 后全量重灌 | 会清空 ip\_region\_v4 / ip\_geolite2\_* 再导入，非增量 |
| verify-fresh-db.sh | scratch 库 DROP+重建 | 参照库 app\_db 需与目标版本一致，否则结构比对差异属预期 |

整体结论：deploy-all 可以在同环境重复执行（数据库阶段幂等、网关阶段重建容器），但 Logto 初始化（phase2/init-logto.py）与辅助数据导入不在自动链内，需按需手工补跑。

## CI/CD 部署入口（简述）

`.github/workflows/deploy-all.yml`（staging/production 手工触发）在服务器上执行 `git pull` + `bash scripts/deploy-all.sh <env>` + e2e；`deploy-db.yml`、`deploy-gateway.yml`、`deploy-infra.yml` 提供分步部署。详见 [部署指南总览](03-部署指南-deployment-overview) 的 CI/CD 小节。

## 相关页面

*   [部署指南总览](03-部署指南-deployment-overview)
*   [环境变量配置](03-部署指南-environment-config)
*   [手动部署（逐步方案）](03-部署指南-manual-deploy)
*   [升级与回滚](03-部署指南-upgrade-rollback)
*   [07-测试/验证脚本](07-测试-verify-scripts)
*   [07-测试/E2E 测试](07-测试-e2e-tests)
*   [06-API参考/网关路由](06-API参考-gateway-routing)

> 参考：本页以 `scripts/` 各脚本、`gateway/docker-compose.yml`、`gateway/apisix/config.yaml` 当前代码为准；ci-cd v2.1 文档中的 syncer/standalone 描述已被 21/22 号文档与传统模式演进取代。
