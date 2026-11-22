# 网关路由

APISIX 是本项目唯一对外的 API 网关（入口 9080），负责 JWT 验签、webhook 验签、路径重写、CORS 与上游转发；PostgREST 只在容器网络内被 APISIX 访问（宿主 3100 仅用于调试/OpenAPI）。本文档以当前代码为准：`gateway/docker-compose.yml`、`gateway/apisix/config.yaml`、`scripts/init-apisix-routes.sh`。

## 配置位置与运行模式

| 文件 | 作用 | 状态 |
|:---|:---|:---|
| `gateway/apisix/config.yaml` | APISIX **启动配置**（traditional 模式、etcd 地址、Admin Key、Dashboard/Status/Control 开关） | ✅ 当前生效 |
| ~~`gateway/apisix/apisix.yaml`~~ | ~~standalone 历史留档~~ | 2026-08-19 已删除 |
| `gateway/docker-compose.yml` | 网关栈容器编排（etcd / apisix / postgrest / swagger-ui / logto） | ✅ 当前生效 |
| `scripts/init-apisix-routes.sh` | **唯一**路由初始化脚本（Logto 版：RS256 JWKS、webhook 验签、业务路由）——本页路由表的来源 | ✅ 部署链唯一入口（2026-08-19 起）：Makefile dev / deploy-all.sh / deploy-gateway.yml 均调用 |
| ~~`scripts/setup_apisix.sh`~~ | ~~Casdoor/HS256 时代旧脚本~~ | 2026-08-19 已删除 |

关键运行模式（`config.yaml`）：

*   `deployment.role: traditional`，`config_provider: etcd`——**路由/插件/上游全部存 etcd**，经 Admin API 管理；不读 `apisix.yaml`。
*   etcd 为 compose 内 `app-etcd`（`http://app-etcd:2379`），**不映射宿主端口**（宿主 2379 被 Pigsty etcd 占用）。
*   Admin API 需要 `X-API-KEY`（`APISIX_ADMIN_KEY`，由 `gateway/.env` 注入）；`allow_admin` 已收窄为私网段（127.0.0.0/8、10.0.0.0/8、172.16.0.0/12、192.168.0.0/16），仅内网管理（2026-08-20）。
*   内置 Dashboard（`enable_admin_ui: true`，仅内网管理）、Status API（7085，宿主仅本机回环）、Control API（9092，容器内回环）。

## 对外端口与服务映射

来源：`gateway/docker-compose.yml`（ports 段）+ Pigsty 侧约定：

| 宿主端口 | 服务 | 容器内 | 说明 |
|:---:|:---|:---|:---|
| 9080 | APISIX 数据面 HTTP | 9080 | 所有业务流量入口（唯一对外端口） |
| 9443 | APISIX 数据面 HTTPS | —（未映射宿主） | 预留；需要时由外层 LB/反代终结 TLS，或配置 ssl 证书后恢复映射 |
| 9180 | APISIX Admin API + Dashboard | 9180 | REST 管理接口；浏览器 `http://localhost:9180/ui`；仅内网管理（allow\_admin 收窄私网段） |
| 7085 | APISIX Status API | 127.0.0.1:7085 | 健康探针 `GET /status` → `{"status":"ok"}`；仅本机回环 |
| 3100 | PostgREST | 3000 | 调试/OpenAPI 直连；**业务必须走 9080**（OpenAPI Base URL 亦为 9080） |
| 8082 | Swagger UI | 8080 | `API_URL` 指向 PostgREST（${PGRST\_PORT}=3100，拉 spec）；Base URL 显示 9080（网关入口） |
| 3001 | Logto Core / OIDC / Management API | 3001 | 签发 token、`/oidc/.well-known/openid-configuration` |
| 3002 | Logto Admin Console | 3002 | 管理员控制台 |
| —（不映射） | etcd | 2379 | 容器间 `app-etcd:2379` |
| 6432 | pgBouncer（宿主 Pigsty） | — | PostgREST 经 `host.docker.internal:6432` 连接；Logto 走宿主 PG `5433` |

> ⚠️ 历史文档（服务访问速查手册，已归档）与 `scripts/verify-stack.sh`、`scripts/start.sh` 仍写 PostgREST=3001、Casdoor=8000——那是 Logto 迁移前的旧值。**当前以本表为准**：3001 是 Logto，PostgREST 是 3100，Casdoor 已移除。

## 路由表（当前，由 `scripts/init-apisix-routes.sh` 写入）

路由优先级：数字越大越先匹配（相同 URI 前缀下 webhook 路由 `/rpc/webhook_logto` 优先级 95 高于 `/rpc/*` 的 40，因此不会被 jwt-auth 拦截）。

| 路由 ID | 路径 | 方法 | 优先级 | 上游 | 插件 | 说明 |
|:---|:---|:---|:---:|:---|:---|:---|
| `logto_jwks` | `/.well-known/jwks` | 全部 | 100 | `app-logto:3001` | 无（公开） | Logto JWKS 公钥端点代理（OIDC 客户端拉公钥） |
| `logto_proxy` | `/logto/*` | 全部 | 60 | `app-logto:3001` | `proxy-rewrite`：`^/logto/(.*)` → `/$1` | Logto 同源代理（前端 SDK 用 `http://localhost:9080/logto` 规避 CORS） |
| `webhook_logto` | `/rpc/webhook_logto` | POST | 95 | `app-postgrest:3000` | `serverless-pre-function`：HMAC-SHA256 验签（`logto-signature-sha-256` vs rawBody） | **无 jwt-auth**（web\_anon 可调）；**禁止叠加 request-validation**（JSON 重排会破坏 rawBody 签名）；缺 `LOGTO_WEBHOOK_SIGNING_KEY` 时脚本 exit 1（fail-closed） |
| `ensure_user` | `/rpc/ensure_user` | POST | 80 | `app-postgrest:3000` | `jwt-auth`（`key_claim_name: sub`） | 登录 JIT 建档兜底（见 [Logto Webhook 接入](06-API参考-LogtoWebhook接入)） |
| `api_v1_platform` | `/api/v1/platform/*` | 全部 | 50 | `app-postgrest:3000` | `proxy-rewrite`：`^/api/v1/platform/(.*)` → `/$1`；`jwt-auth`（`key_claim_name: sub`） | 视图/业务 API：`/api/v1/platform/users` → PostgREST `/users` |
| `rpc_all` | `/rpc/*` | 全部 | 40 | `app-postgrest:3000` | `jwt-auth`（`key_claim_name: sub`） | 全部 RPC（`webhook_logto` 因优先级更高先命中） |
| `catch_all` | `/*` | 全部 | 10 | `app-postgrest:3000` | `jwt-auth`（`key_claim_name: sub`） | 兜底：未匹配路径进 PostgREST 由其返回 404 |

历史差异（已删除的 `setup_apisix.sh` / `apisix.yaml`）：曾有 `api_v1_sales`、`api_v1_inventory`（`/api/v1/sales/*`、`/api/v1/inventory/*`）与 Casdoor JWKS/`user_login_sso`/`refresh_token_rtr` 路由，**均已退役**（2026-08-15 起 sales/inventory 测试模块移除；登录改为 Logto OIDC）。`init-apisix-routes.sh` 第 0 步会幂等删除这些残留路由。

## 路由初始化（2026-08-19 定稿）

| 对象 | 现状 | 判定 |
| --- | --- | --- |
| `scripts/init-apisix-routes.sh` | Logto 路由集（本页路由表的来源：logto\_jwks / logto\_proxy / webhook\_logto / ensure\_user / api\_v1\_platform / rpc\_all / catch\_all 共 7 条），开头幂等清理 Casdoor 时代残留路由 | ✅ 唯一部署链入口（Makefile dev / deploy-all.sh / deploy-gateway.yml / deploy-gateway.yml 工作流） |
| ~~`gateway/apisix/apisix.yaml`~~ | ~~standalone 时代留档~~ | 2026-08-19 已删除 |
| ~~`scripts/setup_apisix.sh`~~ | ~~Casdoor 时代初始化脚本~~ | 2026-08-19 已删除 |
| PostgREST schema 配置 | **运行态以 `gateway/docker-compose.yml` 为权威**：`PGRST_DB_SCHEMAS=api_v1_platform`（单 schema）、`PGRST_JWT_ROLE_CLAIM_KEY=.pg_role`、`PGRST_DB_EXTRA_SEARCH_PATH=api_v1_platform,platform,ext`、`PGRST_MAX_ROWS=1000`、`PGRST_DB_PRE_REQUEST` 已清空、`PGRST_JWT_SECRET=$(JWKS_JSON)`；`gateway/postgrest/postgrest.conf` 仅为参考文件（2026-08-19 已与运行态对齐：单 schema api\_v1\_platform、.pg\_role、无 pre-request） | ✅ compose 为运行态权威；引用 conf 时须注明“以 compose 为准” |
| `scripts/verify-stack.sh` / `scripts/start.sh` | 已按 Logto 架构更新（2026-08-19）：8 项检查、路由预期 7 条、Logto OIDC、无 Casdoor/Syncer | ✅ 现行 |

**Schema 布局（`db/init/02-schemas.sql`）**：`platform`（核心业务：表/函数/触发器/RLS）、`api_v1_platform`（对外暴露层：视图/RPC，027 定稿名）、`net`（pg\_net 扩展宿主）、ext（扩展宿主：pgcrypto/pgtap 迁入）；public 让给 Logto（40 号方案）。PostgREST 运行态只暴露 `api_v1_platform` 单 schema（compose 环境变量权威，见上表）。`db/api_v1/` 目录按 `_shared`/`platform` 分域（当前仅 `platform/` 下有实体 SQL 文件；sales/inventory 模块已于 2026-08-15 退役、占位目录已清理，按需重建）。URL 前缀 `/api/v1/platform/*` 重写 `^/api/v1/platform/(.*)` → `/$1`，落到 `api_v1_platform`。

## 鉴权与安全插件

### jwt-auth（业务路由）

`scripts/init-apisix-routes.sh` 步骤 2 从 Logto OIDC discovery（`http://localhost:3001/oidc/.well-known/openid-configuration` → `jwks_uri`）拉取 RS256 JWKS，写入 Admin API：

```bash
curl -s -X PUT http://localhost:9180/apisix/admin/plugin_metadata/jwt-auth \
  -H "X-API-KEY: $APISIX_ADMIN_KEY" -H 'Content-Type: application/json' \
  -d '{"algorithm":"RS256","key":"<JWKS_JSON字符串>"}'
```

业务路由的 `jwt-auth` 配置 `key_claim_name: "iss"`（2026-11-22 修复：`iss` 同环境恒定，单 consumer `logto-users` 覆盖全部用户；此前 `sub` 要求按用户逐一建 consumer，且 consumer 只存于 etcd、Dashboard 手工维护，清卷/冷启动即全量 401）。consumer 由 `init-apisix-routes.sh` \[2.5] 步骤自动引导（ES384 公钥从 Logto JWKS 现场派生 PEM，幂等可重放）。验签通过后原样转发 `Authorization` 头给 PostgREST 二次验签。

> 算法口径：Logto 实际签发 **ES384**（JWKS kty=EC, crv=P-384）；`PGRST_JWT_SECRET=$(JWKS_JSON)` 由 PostgREST v12+ 原生按 JWKS 解析验签。`init-apisix-routes.sh` 的 plugin\_metadata 写入仅为兼容留档（APISIX 3.17 jwt-auth 不读取 metadata，真实验签走 consumer 凭据）。

### webhook 验签（serverless-pre-function）

`/rpc/webhook_logto` 路由挂载 Lua 函数（`init-apisix-routes.sh` 生成）：

*   读取原始请求体（大 body 落到临时文件时用 `ngx.req.get_body_file()` 回退读取）；
*   取请求头 `logto-signature-sha-256`，与 `HMAC-SHA256(signingKey, rawBody)` 的 hex 结果比较；
*   不一致或缺头 → 直接 `ngx.exit(401)`；
*   signingKey 来自 `gateway/.env` 的 `LOGTO_WEBHOOK_SIGNING_KEY`，缺失时脚本 **exit 1 拒绝部署**（fail-closed，N15 修复）。

### 全局 CORS（global\_rules/1）

```json
{
  "plugins": {
    "cors": {
      "allow_origins": "*",
      "allow_methods": "GET,POST,PUT,PATCH,DELETE,OPTIONS",
      "allow_headers": "Authorization,Content-Type,X-Requested-With,logto-signature-sha-256",
      "expose_headers": "X-Total-Count,Content-Range",
      "max_age": 3600,
      "allow_credentials": false
    }
  }
}
```

注意：`allow_headers` 显式包含 `logto-signature-sha-256`；`expose_headers` 暴露 PostgREST 分页头（X-Total-Count / Content-Range）。

### 限流 / 安全头（当前状态）

*   **限流（limit-req）**：历史方案文档（10-APISIX路由批量配置，已归档）曾设计全局 `limit-req`（rate=100/burst=50），**未落入当前 `init-apisix-routes.sh`**——当前 global\_rules 只有 CORS。如需限流请新增 global\_rule 或路由级插件。
*   **安全头**（real-ip、http-to-https、UA 校验等）：当前未配置。TODO：生产环境需补充（参照 10 号文档 §10 生产注意事项）。

## 新增一条路由的操作步骤

以新增独立端点 `/platform/foo` 为例：

1.  **确认走 Admin API（etcd）**（`apisix.yaml` standalone 留档已于 2026-08-19 删除）。
2.  用 PUT 创建路由（幂等，同 ID 覆盖）：

```bash
curl -s -X PUT http://localhost:9180/apisix/admin/routes/public_foo \
  -H "X-API-KEY: $APISIX_ADMIN_KEY" -H 'Content-Type: application/json' \
  -d '{
    "uri": "/platform/foo",
    "methods": ["GET"],
    "upstream": {"type": "roundrobin", "nodes": {"app-postgrest:3000": 1}},
    "priority": 60
  }'
```

3.  若需要 JWT 保护，加 `"plugins": {"jwt-auth": {"key_claim_name": "sub"}}`；若需要路径重写，加 `proxy-rewrite` 的 `regex_uri`；若需要签名校验（webhook 类），参考 `webhook_logto` 的 serverless-pre-function 写法。
4.  验证：

```bash
curl -s http://localhost:9180/apisix/admin/routes -H "X-API-KEY: $APISIX_ADMIN_KEY"   # 列表确认
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:9080/platform/foo             # 数据面实测
```

5.  需要长期固化的路由，**同步写进 `scripts/init-apisix-routes.sh`**（第 4 步 put 段），保证新环境一键重建。

路由优先级注意：`/rpc/webhook_logto` 的 95 必须高于 `/rpc/*` 的 40；更具体路径的公开路由（如登录回调）应高于 catch\_all 的 10。

## 部署与验证

*   部署：`bash scripts/deploy-gateway.sh development`（检查 APISIX 7085、PostgREST 3100、Logto 3001、Swagger 8082；syncer build 段已于 2026-08-19 移除）。
*   路由初始化：`bash scripts/init-apisix-routes.sh`（需 `gateway/.env` 已配置 `APISIX_ADMIN_KEY` 与 `LOGTO_WEBHOOK_SIGNING_KEY`；2026-08-19 起为唯一部署链入口）。
*   手动验证：
    *   `curl -sf http://localhost:7085/status` → `{"status":"ok"}`
    *   `curl -sf http://localhost:9180/ui` → HTML（Dashboard）
    *   `curl -sf http://localhost:9080/logto/oidc/.well-known/openid-configuration` → Logto 同源代理
    *   无 token 访问 `http://localhost:9080/api/v1/platform/users` → 401（jwt-auth）
*   ✅ 2026-08-19：`scripts/start.sh` / `scripts/verify-stack.sh` 已更新（无 Casdoor/Syncer）；CI `syncer-check` job 已移除。

***

> 参考：[PostgREST 使用指南](06-API参考-PostgREST使用指南) · [Logto Webhook 接入](06-API参考-LogtoWebhook接入) · [RPC 清单](06-API参考-RPC清单) · [部署总览](03-部署指南-部署总览) · [数据流](04-架构-数据流)
