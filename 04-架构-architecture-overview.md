# 架构概览

> 本文描述 OmniPG 的系统拓扑、请求主链路、分层设计与模块划分总览。所有事实均与当前代码（db/、gateway/、scripts/、infra/）核对，历史方案中的 Casdoor / casbin 网关引擎 / Go PolicySyncer 等组件已退役，不再出现。

## 系统拓扑

```text
┌──────────────┐   OIDC 重定向 / token 交换（认证旁路）   ┌───────────────────────┐
│ 客户端/前端    │ ───────────────────────────────────────▶ │  Logto（自部署 OSS）    │
│ (Vue3 + SDK) │ ◀─────────────────────────────────────── │  认证/组织（租户）/角色目录 │
└──────┬───────┘                                         │  签发 JWT（roles/…）    │
       │ Bearer JWT（组织 token）                          └───────────┬───────────┘
       ▼                                                             │ webhook 事件
┌──────────────────────────────────────────────────────────┐         │ (User.*/Org.*/…)
│ APISIX 网关（traditional 模式，etcd 存路由配置）            │         │
│  · jwt-auth：Logto JWKS 验签（开发 HS256 / 生产 RS256）   │         │
│  · 路由：/api/v1/public/* 去前缀→schema、/logto/*、/rpc/*  │         │
│  · 全局 CORS；对外 9080(HTTP)，管理 9180(仅内网)          │         │
└──────────────┬───────────────────────────────────────────┘         │
               ▼                                                      ▼
┌──────────────────────────────────────────────────────────┐  ┌───────────────────────┐
│ PostgREST（容器 3000 / 宿主 3100）                        │  │ /rpc/webhook_logto     │
│  · 暴露层 schema：api_v1_public 等（conf 多 schema 声明） │◀─┘（webhook 接收 RPC）     │
│  · 验签：PGRST_JWT_SECRET = JWKS_JSON（Logto 公钥 JSON）   │
│  · 按 JWT claim pg_role 切换 PG 角色（authenticator 登录）  │
│  · 注入 request.jwt.claims（sub/roles/organization_id/…）  │
└──────────────┬───────────────────────────────────────────┘
               ▼ SQL（经 pgbouncer 6432）
┌──────────────────────────────────────────────────────────┐
│ PostgreSQL（Pigsty 统一管理：集群 + pgbouncer + redis）    │
│  · public：业务表/RPC/视图/触发器/RLS（镜像表 + 自主表）    │
│  · api_v1_*：对外 API 视图与 RPC（只放投影，不放物理表）   │
│  · net / cron：pg_net / pg_cron 扩展宿主 schema           │
└──────────────────────────────────────────────────────────┘
```

组件清单（以 gateway/docker-compose.yml 为准）：

| 组件 | 镜像/版本 | 容器端口 | 宿主端口 | 职责 |
| --- | --- | --- | --- | --- |
| etcd | bitnamilegacy/etcd:3.5.11 | 2379（容器内，不映射宿主） | — | APISIX 配置中心（traditional 模式路由/插件元数据存储） |
| apisix | apache/apisix:3.17.0-debian | 9080/9180/7085（容器内；9443 默认监听但未映射） | 9080（对外）/ 9180（仅内网）/ 127.0.0.1:7085（仅本机） | 网关：JWT 验签、路由、CORS；9180 为 Admin API + Dashboard（仅内网），7085 为 Status API（仅本机回环） |
| postgrest | postgrest/postgrest:v14.15 | 3000 | 3100 | REST 引擎：api\_v1\_public schema 自动映射 + /rpc/\* 函数端点 |
| swagger-ui | swaggerapi/swagger-ui:v5.2.0 | 8080 | 8082 | OpenAPI 文档（浏览器端直连拉取 PostgREST spec） |
| logto | ghcr.io/logto-io/logto:latest（OSS v1.42） | 3001/3002 | 3001/3002 | 认证/授权 IdP：OIDC、组织（租户）、角色目录、签发 JWT、webhook |

> 注：gateway/docker-compose.yml 头部注释仍保留 "Casdoor/Syncer" 字样，属历史遗留；实际 compose 服务只有上表 5 个。PostgreSQL / pgbouncer / Redis 不在 compose 内，由宿主 Pigsty 管理（PostgREST 经 host.docker.internal:6432 连接 pgbouncer）。

端口速查：APISIX 9080(HTTP，唯一对外)/9180(Admin+Dashboard，仅内网)/7085(Status，仅本机回环；9443 预留未映射) · PostgREST 3100（容器内 3000）· Logto 3001(Core)/3002(Console) · Swagger 8082 · PostgreSQL 5432 · pgBouncer 6432 · Redis 6379 · Logto 业务库走宿主 5433（logto 容器 DB\_URL 指向 host.docker.internal:5433/logto）。

版本口径（与 tech-stack 一致）：Pigsty v4.4.0 / PostgreSQL 18 / PostgREST v14.15 / APISIX 3.17.0 / etcd 3.5.11 / Logto OSS v1.42 / Swagger v5.2.0 / dbmate / pgTAP / GitHub Actions。

## 请求主链路

1.  **认证（旁路，不经过业务 API）**：前端 Logto SDK 重定向到 Logto 登录页 → 用户完成认证 → authorization code → SDK 换 access token + refresh token → 用 refresh token flow 换取组织 token（携带 resource + organization\_id；组织 token 不能从 code flow 直接获取）。
2.  **JWT 签发**：Logto 在签发时执行 Custom Token Claims 脚本（scripts/phase2/init-logto.py 的 CLAIMS\_SCRIPT），从 context 零 fetch 提取角色，注入 roles（全局角色 ∪ 当前组织组织角色）、global\_roles、org\_roles 与 pg\_role（PostgREST 角色映射）。
3.  **网关鉴权**：客户端携带 Authorization: Bearer <JWT> 请求 APISIX → jwt-auth 插件用 Logto JWKS 验签 → 命中路由（如 /api/v1/public/\* 经 proxy-rewrite 去掉前缀，映射到 api\_v1\_public 等 schema 对象）→ 全局 CORS 处理 → 转发 PostgREST。
4.  **API 层**：PostgREST 再次验签（PGRST\_JWT\_SECRET），按 JWT pg\_role claim 切换数据库角色，把 JWT claims 注入 request.jwt.claims，解析 /rpc/<函数> 或表/视图查询。
5.  **数据访问**：SQL 进入 PostgreSQL：RLS 策略按 request.jwt.claims 强制行过滤（租户/本人/角色例外）；RPC 内部再用 has\_permission / require\_permission / require\_super\_admin 做操作级判定。
6.  **webhook 旁路**：Logto 事件（用户/组织/成员/角色/登录）异步 POST 到 http://host.docker.internal:9080/rpc/webhook\_logto（经网关进入 PostgREST），由 api\_v1\_public.webhook\_logto 分发到 sync\_\* 函数写镜像表。

路由表（**scripts/init-apisix-routes.sh 的 Logto 路由集**，通过 Admin API 写入 etcd；apisix.yaml standalone 留档已于 2026-08-19 删除）：

| 路由 id | URI | 上游 | 插件 | 优先级 | 说明 |
| --- | --- | --- | --- | --- | --- |
| logto\_jwks | /.well-known/jwks | app-logto:3001 | —（公开） | 100 | Logto JWKS 公钥代理（前端 SDK / OIDC 客户端拉取） |
| logto\_proxy | /logto/\* | app-logto:3001 | proxy-rewrite（公开） | 60 | Logto 同源代理 ^/logto/(.*) → /$1（CORS 规避） |
| webhook\_logto | /rpc/webhook\_logto（POST） | app-postgrest:3000 | serverless-pre-function（无 jwt-auth） | 95 | webhook 接收入口；HMAC-SHA256(rawBody) vs logto-signature-sha-256 验签，缺 LOGTO\_WEBHOOK\_SIGNING\_KEY 时 fail-closed（N15） |
| ensure\_user | /rpc/ensure\_user（POST） | app-postgrest:3000 | jwt-auth（key\_claim\_name=sub） | 80 | 登录 JIT 建档 |
| api\_v1\_public | /api/v1/public/* | app-postgrest:3000 | proxy-rewrite + jwt-auth | 50 | 去掉前缀 ^/api/v1/public/(.*) → /$1，映射 api\_v1\_public 等 schema 对象 |
| rpc\_all | /rpc/* | app-postgrest:3000 | jwt-auth | 40 | 其余 RPC（/rpc/webhook\_logto 优先级更高先命中） |
| catch\_all | /\* | app-postgrest:3000 | jwt-auth | 10 | 兜底（未匹配请求交给 PostgREST 返回 404） |

> api\_v1\_sales / api\_v1\_inventory 路由已随 063 退役移除（init-apisix-routes.sh 注释：测试模块退役，后续按需重建）；`/api/v1/public/*` 是 API 暴露层 URL 前缀（与 schema api\_v1\_public 同名；原 `/api/v1/sys/*` 历史前缀已于 2026-08-20 迁移对齐），表名本身无 sys\_ 前缀。

### 已知不一致 / 待收敛（路由脚本新旧并存，务必区分）

| 对象 | 现状 | 判定 |
| --- | --- | --- |
| gateway/apisix/config.yaml | traditional 模式（etcd + Admin API + 内置 Dashboard），注释明确"不再读取 apisix.yaml" | ✅ 现行配置 |
| ~~gateway/apisix/apisix.yaml~~ | ~~Casdoor 时代 standalone 路由~~ | 2026-08-19 已删除 |
| ~~scripts/setup\_apisix.sh~~ | ~~Casdoor 时代路由脚本~~ | 2026-08-19 已删除（部署链统一 init-apisix-routes.sh） |
| scripts/init-apisix-routes.sh | Logto 时代新脚本（上表路由集 + webhook 验签 fail-closed），**未接入 Makefile/部署链**，仅被 scripts/e2e-test.sh 注释引用 | ✅ 目标架构事实；接入部署链为待办（TODO） |

> ✅ 已收敛（2026-08-19）：部署链统一 init-apisix-routes.sh；setup\_apisix.sh 与 apisix.yaml 已删除；Syncer 残留已清理。

## 分层说明

| 层 | 组件 | 职责 | 配置位置 |
| --- | --- | --- | --- |
| 网关层 | APISIX + etcd | JWT 验签、路由/重写、CORS、webhook 验签；Admin API/Dashboard 管理配置 | gateway/apisix/config.yaml；scripts/init-apisix-routes.sh（Logto 路由，唯一入口） |
| 认证层（旁路） | Logto | 登录/注册/MFA/第三方、组织（租户）容器、角色目录与分配、签发 JWT、webhook | gateway/docker-compose.yml（logto 服务）、scripts/phase2/init-logto.py |
| API 层 | PostgREST | 把对外暴露层 schema（单 api\_v1\_public；conf 参考文件 2026-08-19 已对齐）暴露为 REST；/rpc/\* 函数端点；注入 request.jwt.claims；OpenAPI 生成 | gateway/docker-compose.yml（postgrest 环境变量，运行态权威）、gateway/postgrest/postgrest.conf（参考文件） |
| 数据层 | PostgreSQL（Pigsty 集群 + pgbouncer + redis） | 业务表 + 镜像表、视图、RPC、触发器、RLS、审计；pg\_cron 定时任务 | db/（迁移 + src/api\_v1 幂等源码）、infra/pigsty.yml、infra/pgbouncer.ini |

PostgREST 运行配置（gateway/docker-compose.yml 环境变量，覆盖同名 conf）：

| 配置 | 值 | 说明 |
| --- | --- | --- |
| PGRST\_DB\_URI | postgres://authenticator:…@host.docker.internal:6432/app\_db | 经 pgbouncer 连接 |
| PGRST\_DB\_SCHEMAS | api\_v1\_public（compose env，运行时生效） | 运行时以 env 为准；postgrest.conf 参考文件已对齐单 schema（2026-08-19） |
| PGRST\_DB\_EXTRA\_SEARCH\_PATH | api\_v1\_public,public | 函数解析搜索路径 |
| PGRST\_DB\_ANON\_ROLE | web\_anon | 匿名角色（无默认表权限） |
| PGRST\_JWT\_SECRET | ${JWKS\_JSON} | 开发环境 = HS256 对称密钥（.env.example 占位）；staging/production = Logto JWKS 公钥，RS256（05 文档与 init-apisix-routes.sh 口径；compose/.env 注释写 ES384，口径不一致，需以 Logto 实际配置核实） |
| PGRST\_JWT\_ROLE\_CLAIM\_KEY | .pg\_role | JSPath 语法，取 Logto customizer 注入的 pg\_role claim |
| PGRST\_DB\_PRE\_REQUEST | （空） | 旧 token 黑名单预请求已退役（D12：会话/吊销交 Logto） |
| PGRST\_MAX\_ROWS | 1000 | 单请求最大行数 |
| PGRST\_DB\_TX\_END | commit | 事务结束方式 |
| PGRST\_CORS\_ORIGINS | \* | 供 Swagger 浏览器拉取 spec |

> 配置来源说明：**运行态以 gateway/docker-compose.yml 为权威**（单 schema api\_v1\_public、.pg\_role、extra search path = api\_v1\_public,public、max-rows 1000、pre-request 已清空、宿主 3100）；postgrest.conf 为参考文件（2026-08-19 已与运行态对齐：单 schema、.pg\_role、无 pre-request；jwt-secret="$(JWKS\_JSON)" 由 gateway/.env 注入），以 compose 为运行态权威。

## 模块划分总览（按 schema）

| Schema | 职责 | 目录 |
| --- | --- | --- |
| public | 核心业务：镜像表（users/tenants/role/…）、自主表（iam\_menu/iam\_role\_menu/…）、全部业务函数/触发器/视图/RLS、审计与日志 | db/src/public/、db/migrations/public/ |
| api\_v1\_public | 对外暴露层（现行）：视图投影（视图名 = 底层表名）与 RPC 包装（api\_v1\_public.\*） | db/api\_v1/public/ |
| ~~api\_v1\_sales / api\_v1\_inventory~~ | ~~对外暴露层声明~~ | 2026-08-15 退役；2026-08-19 从 postgrest.conf 移除，占位目录已清理 |
| net | pg\_net 扩展宿主 schema（owner=postgres；已对 authenticated 收紧权限） | 扩展管理，项目不驻留对象 |
| cron | pg\_cron 扩展宿主 schema（任务定义 cron.job、运行历史 cron.job\_run\_details） | 扩展管理（Pigsty 集群级安装） |
| 扩展（非 schema） | 不存在 extensions schema：pgcrypto/pgtap 装在 public，pg\_net 宿主 net，pg\_cron 宿主 cron；ip2region/GeoLite2 离线表在 public；说明文档见 wiki/01-项目简介/extensions/（权威 = infra/pigsty.yml） | wiki/01-项目简介/extensions/、infra/pigsty.yml |

> schema 现实（以 db/init/02-schemas.sql 为准）：public、api\_v1\_public、net（pg\_net 宿主）——**不存在 extensions schema**，也不存在 api\_v1\_sales / api\_v1\_inventory schema（063 已退役；postgrest.conf 声明与占位目录已于 2026-08-19 清理，按需重建时再补）。运行态暴露层为单 schema api\_v1\_public。db/api\_v1/ 目录含 \_shared（空，apply-src API 模块排序前缀）、public（实际内容）。原兼容视图 public.sys\_user / public.casbin\_rule 已于 2026-08-20 移除（不再借鉴 Casbin 权限模型），用户数据直接查 public.users + public.user\_profile。db/api\_v1/public/privileges/zz\_grant\_all.sql 与 db/src/public/privileges/rls\_policies.sql 是授权/策略的集中清单。详见 [模块划分](04-架构-module-breakdown)。

## 架构关键特性：数据库即后端、RLS 数据隔离

*   **数据库即后端**：全部业务逻辑（认证授权判定、菜单树、审计、IP 归属、webhook 同步）以表/RPC/视图/触发器形式落在 PostgreSQL；PostgREST 自动生成 REST 面，前端直接消费，无自建业务服务。
*   **三层授权（05.4 定稿）**：前端缓存管"看不看得到"（UX）、has\_permission 管"能不能做"（操作级）、RLS 管"能看到哪些行"（数据级）。网关 jwt-auth 为前置防御。
*   **RLS 集中清单**：db/src/public/privileges/rls\_policies.sql 共 20 个策略（租户隔离 RESTRICTIVE、全局共享只读、超管豁免等），全部读取 PostgREST 注入的 request.jwt.claims，零查询。
*   **SECURITY DEFINER + search\_path 锁定**：写/管理 RPC 与 helper 一律 SECURITY DEFINER SET search\_path = public, pg\_temp，函数内自校验（has\_permission / require\_super\_admin）——DEFINER 会绕过 RLS，必须函数内兜底。
*   **17 号铁律（代码对象归位）**：迁移文件只承载表结构 + 数据（幂等 IF NOT EXISTS / DO 块）；函数/视图/触发器/类型/RLS 归 db/src/public/ 与 db/api\_v1/public/；scripts/apply-src.sh 全量幂等重放（含 §6.3 迁移目录代码对象扫描，命中即失败）。
*   **部署链**：scripts/deploy-db.sh = bootstrap（init 扩展/schema + src types 枚举）→ dbmate up（迁移）→ apply-src 全量重放；scripts/deploy-gateway.sh = compose 起服务 + 路由初始化（scripts/init-apisix-routes.sh，2026-08-19 起唯一入口）。CI 见 .github/workflows/ci.yml、deploy-gateway.yml、deploy-infra.yml（syncer-check 作业与 syncer build 段已于 2026-08-19 移除）。

***

> 参考：分层/RLS/防御思想源自 [项目总纲](01-项目简介-overview)；技术栈细节见 [技术栈全景](01-项目简介-tech-stack)；网关路由见 [网关路由](06-API参考-gateway-routing)；PostgREST 配置见 [PostgREST 配置](06-API参考-postgrest)；模块归属见 [模块划分](04-架构-module-breakdown)。
