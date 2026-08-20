# 安全设计

本文描述 OmniPG 当前代码（master，2026-08-18 核对）的安全基线。架构事实以代码为准：**Logto（OIDC）→ APISIX（验签/路由）→ PostgREST（api\_v1\_public）→ PostgreSQL（RLS + SECURITY DEFINER 函数）**。历史上 Casdoor / casbin / Go PolicySyncer / 库内 JWKS 等方案均已退役，不再出现在任何安全链路中。

## 信任边界

浏览器 / 客户端 → APISIX (9080，jwt-auth 验签：Logto JWKS) → PostgREST (3100，仅网关可见；角色映射 pg\_role) → pgBouncer (6432) → PostgreSQL (5432，RLS + has\_permission + SECURITY DEFINER 写路径)。

三层防线各司其职：网关负责**认证（token 是否有效）**，PostgREST 负责**角色切换**，数据库负责**授权（行/列/操作）**。即使绕过 APISIX 直连 PostgREST，库内 RLS 与权限函数仍然生效。

## 1. 认证安全

### 1.1 认证链路（Logto OIDC）

*   登录：前端走 Logto OIDC code flow（PKCE），见 scripts/e2e-test.sh 的 logto\_login()（/oidc/auth → /api/interaction → /oidc/token；token 交换必须带 resource 参数，否则 Logto 签发 opaque token 而非 JWT）。
*   Logto 服务：gateway/docker-compose.yml 的 logto 容器（容器名 app-logto），宿主端口 3001（Core/OIDC）/ 3002（Admin Console）。
*   token 校验：APISIX jwt-auth 插件读取 **Logto JWKS 公钥**验签；PostgREST 用同一 JWKS（PGRST\_JWT\_SECRET='${JWKS\_JSON}'）做第二道校验。
*   登录事件：Logto 推送 PostSignIn webhook → sync\_login\_log\_write() 写入 login\_log（见 [审计与日志](08-运维-audit-logging)）。

### 1.2 网关验签（APISIX）

*   路由初始化脚本为 **scripts/init-apisix-routes.sh**（Logto 版）：
    *   从 Logto OIDC discovery（http://localhost:3001/oidc/.well-known/openid-configuration）拉取 jwks\_uri，将 JWKS 写入 APISIX plugin\_metadata/jwt-auth（algorithm: RS256）。
    *   业务路由 /api/v1/public/*、/rpc/*、/\* 均挂 jwt-auth；/.well-known/jwks 与 /logto/\* 为公开代理（指向 app-logto:3001）。
*   算法口径（统一）：开发环境 JWKS\_JSON 为 **HS256 对称密钥**（gateway/.env.example / .env.development）；staging/production 指向 Logto JWKS 公钥 **RS256**（05 文档与 init-apisix-routes.sh 口径）。gateway compose 注释与 .env.staging / .env.production 注释写 **ES384** —— 口径不一致，需以 Logto 实际配置核实（TODO）。
*   ✅ 2026-08-19：Casdoor 时代 `scripts/setup_apisix.sh` 已删除，部署链统一 `scripts/init-apisix-routes.sh`（RS256 + Logto JWKS）。

### 1.3 PostgREST 角色映射

*   生效配置来自 compose 环境变量（覆盖 gateway/postgrest/postgrest.conf）：
    *   PGRST\_DB\_SCHEMAS: "api\_v1\_public" —— 只暴露 API 层，public 物理表不可见；PGRST\_DB\_EXTRA\_SEARCH\_PATH: "api\_v1\_public,public"；PGRST\_MAX\_ROWS: "1000"；
    *   PGRST\_JWT\_ROLE\_CLAIM\_KEY: ".pg\_role" —— Logto customizer 注入的 pg\_role claim（scripts/phase2/init-logto.py 的 CLAIMS\_SCRIPT 生成：role\_super\_admin → super\_admin、role\_admin → role\_admin、role\_editor → role\_editor，其余 role\_guest）；
    *   PGRST\_DB\_PRE\_REQUEST: "" —— 旧的 token 黑名单 pre-request 已退役（会话/吊销交 Logto）。
*   数据库侧角色（authenticator / web\_anon / authenticated / role\_\*）由 **Pigsty 管理**（infra/pigsty.yml 的 pg\_users，以及 db/init/02-schemas.sql 头注中的角色模型参考）。

### 1.4 Webhook 验签

*   Logto webhook 入口：POST /rpc/webhook\_logto，路由在 init-apisix-routes.sh §4.3 创建，**不挂 jwt-auth**，改由 serverless-pre-function 做 **HMAC-SHA256(rawBody) vs logto-signature-sha-256** 校验；LOGTO\_WEBHOOK\_SIGNING\_KEY 缺失时脚本 **exit 1（fail-closed，N15）**。
*   ⚠️ 注意：该路由不可叠加 request-validation 插件（JSON 重排会破坏 rawBody 签名）；大 body 会落临时文件，脚本内用 get\_body\_file() 回退读取。
*   数据库侧 api\_v1\_public.webhook\_logto(jsonb) 已 GRANT EXECUTE TO web\_anon，因此 **3100 端口不应暴露到公网**（仅 APISIX 可达），否则可绕过验签。

### 1.5 密钥轮换

*   Logto 密钥：JWKS 支持多 key + kid 匹配；轮换后重新执行 init-apisix-routes.sh 即可刷新 APISIX 的 plugin\_metadata/jwt-auth（脚本每次从 Logto 实时拉取）。当前**没有自动轮换脚本**（TODO）。
*   PostgREST 侧 PGRST\_JWT\_SECRET 引用 JWKS\_JSON 环境变量，轮换时同步更新 gateway/.env 并重建容器。
*   APISIX Admin Key：**默认值是官方示例 edd1c9f034335f136f87ad84b625c8f1（全网公开）**，docker-compose.yml 与 gateway/.env.example 均已标注警告；任何非本地环境必须更换（openssl rand -hex 16）。

## 2. 防注入

### 2.1 PostgREST 参数化

PostgREST 只接受预定义视图/RPC 调用，HTTP 参数作为绑定值传递，**无法拼接到 SQL 中**；db-schemas 仅 api\_v1\_public，底层表与敏感列不对应用暴露。这是架构层面的第一道防注入保障。

### 2.2 PL/pgSQL 动态 SQL 规范

唯一剩余注入面是函数内的手动 EXECUTE。仓库规范（承自历史审查结论，与当前代码一致）：

*   禁止 EXECUTE '...' || 用户输入 拼接；
*   必须使用 EXECUTE ... USING $1（值参数化）或 format('%I', 标识符) / quote\_ident()（标识符引用）；
*   表名白名单先行校验。

### 2.3 实际代码核查（2026-08-18）

| 文件 | 动态 SQL 写法 | 安全性 |
| --- | --- | --- |
| db/api\_v1/public/rpc/rpc\_import\_csv.sql | 显式白名单（6 张业务表）→ quote\_ident 列名 → format('INSERT INTO api\_v1\_public.%I ...') + EXECUTE ... USING v\_item | ✅ 标识符引用 + 值参数化 |
| db/src/public/triggers/trg\_updated\_at.sql | EXECUTE format('CREATE TRIGGER trg\_%s\_updated\_at BEFORE UPDATE ON %I ...', t, t) | ✅ %I 引用表名 |
| 各搜索类 RPC（rpc\_search\_login\_logs / search\_users / search\_audit\_log） | ILIKE '%' || p\_query || '%' | ✅ 值级表达式拼接，非 SQL 拼接；p\_limit 均 GREATEST(1, LEAST(..., 100)) 钳制 |

结论：当前代码**没有发现可注入的动态 SQL**。

## 3. 密钥管理

### 3.1 .env 分层

| 层级 | 文件 | 处理方式 |
| --- | --- | --- |
| 本地开发 | .env.development / gateway/.env | 占位/开发值，不入 git（.gitignore）；gateway/.env.example 提供模板 |
| Staging / 生产 | .env.staging / .env.production | 敏感值一律 ${VAR} 占位，由环境注入 |
| CI/CD | GitHub Secrets | SSH\_PRIVATE\_KEY、DB\_SERVER\_HOST、GATEWAY\_SERVER\_HOST、SERVER\_USER、DBMATE\_DATABASE\_URL、DB\_URI、APISIX\_ADMIN\_KEY、JWKS\_JSON（另建议 LOGTO\_WEBHOOK\_SIGNING\_KEY、LOGTO\_M2M\_SECRET） |
| 服务器 | 环境变量 / Systemd EnvironmentFile | 部署时注入，不硬编码进脚本 |

### 3.2 需要重点保护的密钥

| 密钥 | 存放位置 | 泄露影响 | 处置 |
| --- | --- | --- | --- |
| DB\_PASSWORD（app\_owner） | .env.*、infra/userlist.txt、infra/pigsty.yml | 数据库全量读写 | 生产换强随机值；userlist.txt 权限 640 |
| AUTHENTICATOR\_PASSWORD | .env.*、userlist.txt、pigsty.yml | PostgREST 连接串 | 同上 |
| APISIX\_ADMIN\_KEY | gateway/.env → config.yaml | 网关全部路由/插件可被篡改 | 上线前必须更换默认值；9180 仅内网可达（allow\_admin 私网段） |
| JWKS\_JSON | gateway/.env | PostgREST 验签密钥（Logto 时代为公钥 JWKS） | 与 Logto 一致即可；公钥泄露风险低 |
| LOGTO\_WEBHOOK\_SIGNING\_KEY | gateway/.env | webhook 可被伪造（fail-open） | 必填，脚本缺失即拒绝部署 |
| LOGTO\_M2M\_SECRET | 环境变量 / --m2m-secret | Management API 全量读写 | 不硬编码；init-logto.py 缺失即拒绝（N23） |
| Logto 数据库密码 | docker-compose.yml 的 LOGTO\_DB\_PASSWORD | Logto 数据 | 生产注入 |

### 3.3 已知风险点（需人工跟进）

*   Logto 业务库走宿主 **5433**（统一端口口径，compose 中 host.docker.internal:5433/logto）；但 infra/pigsty.yml 的 pg\_users **未声明 logto 用户**，infra/pgbouncer.ini / userlist.txt 也未含 logto 库条目 —— 首次部署前需在 Pigsty 侧创建 logto 角色与 logto 库（可 5432 直连或经池），待补齐（TODO，见 [生产问题排查](08-运维-production-troubleshooting)）。
*   infra/redis.conf 为 bind 0.0.0.0 且无密码（开发环境），生产需收窄绑定并启用认证。

## 4. 网络安全

### 4.1 PostgreSQL 访问控制（infra/pg\_hba.conf + infra/pigsty.yml）

| 网段 | 方法 | 说明 |
| --- | --- | --- |
| local（Unix socket） | peer | 本机 postgres 管理 |
| 127.0.0.1/32、::1/128 | scram-sha-256 | 本地 TCP |
| 172.17.0.0/16 | scram-sha-256 | Docker 默认桥接 |
| 172.20.0.0/16 | scram-sha-256 | Docker app-net（compose 网段） |
| 10.0.0.0/8（pigsty.yml，2026-08-19 单文件合并） | scram-sha-256 | Phase 2 内网 |

pigsty.yml 使用 pg\_hba\_builtin: \[] + 自定义 pg\_hba\_rules，与仓库内 pg\_hba.conf 一致。

### 4.2 pgBouncer（infra/pgbouncer.ini）

*   listen\_addr = 0.0.0.0:6432（供 Docker 经 host 访问）；auth\_type = scram-sha-256，认证文件 userlist.txt。
*   pool\_mode = session；max\_client\_conn = 100、default\_pool\_size = 20、reserve\_pool\_size = 5。
*   连接串只接受 PostgreSQL 侧已放行的网段（见上表）；生产建议收窄监听地址。

### 4.3 Redis（infra/redis.conf）

*   bind 0.0.0.0（开发）；appendonly yes + appendfsync everysec；maxmemory 256mb + allkeys-lru。
*   无密码 —— 生产必须收窄绑定 + requirepass（TODO）。

### 4.4 APISIX 管理面（gateway/apisix/config.yaml）

*   Traditional 模式：etcd（compose 内 app-etcd:2379，不映射宿主端口，避免与 Pigsty etcd 冲突）。
*   **端口收敛（2026-08-20）**：对外仅 9080；Admin API 9180 + 内置 Dashboard（/ui）仅内网管理，`allow_admin` 已收窄为私网段（127.0.0.0/8、10.0.0.0/8、172.16.0.0/12、192.168.0.0/16）；Status API 7085 宿主仅绑 127.0.0.1；Control API 9092 容器内回环；9443 不再映射宿主（预留）。
*   详见 [APISIX 端口收敛与安全访问](08-运维-apisix-port-hardening)。
*   全局 CORS 规则（init-apisix-routes.sh 写入）：allow\_origins: "\*"，生产建议收窄为前端域名。

### 4.5 PostgREST 暴露面

*   宿主端口 3100:3000（compose），Swagger 浏览器端直连拉 spec 因此 PGRST\_CORS\_ORIGINS: "\*"。
*   生产环境 3100 应仅允许 APISIX 所在网段访问（webhook 入口依赖 APISIX 验签）。
*   ✅ 2026-08-19：gateway/postgrest/postgrest.conf 已清理 api\_v1\_sales / api\_v1\_inventory / check\_token\_blacklist，与 compose 运行态对齐（单 schema api\_v1\_public、.pg\_role、无 pre-request）。

### 4.6 数据库扩展面（Pigsty 管理）

*   **扩展权威** = infra/pigsty.yml（唯一 inventory，2026-08-19 方案 A；pg\_extensions 装包 + pg\_databases\[].extensions 库内启用）；逐扩展说明见 wiki/01-项目简介/extensions/；db/init/01-extensions.sql 已于 2026-08-19 移除。
*   已启用：pgcrypto / pg\_net / pgtap / pg\_cron / pg\_graphql；已拍板待启用：safeupdate 等 9 个（24 号文档批次）。
*   pgaudit **不启用**、pgsodium 2026-08-16 **退役**（二者 2026-08-19 从 yml 移除，节点包卸载待环境就绪后人工执行）、plpython3u / pgjwt 不使用。
*   CI extensions-check（scripts/check-extensions.sh）自动校验"yml 声明 ↔ 说明页"一致并禁止退役扩展回归。

## 5. RLS 作为数据访问的最后防线

### 5.1 策略总览（db/src/public/privileges/rls\_policies.sql，共 20 条）

| 表 | 策略 | 语义 |
| --- | --- | --- |
| users | users\_tenant\_policy | 超管全量 / 本人 / 同租户 profile 关联 |
| tenants | tenants\_read\_policy | 超管 / 当前组织 / 成员可见本组织 |
| user\_tenants | user\_tenants\_policy | 本人 / 当前组织 |
| role | role\_read\_policy | 全局只读 |
| user\_profile | profile\_tenant\_policy | 读：超管/本人/同租户；写：本人/超管（WITH CHECK） |
| department | dept\_tenant\_isolation\_policy | RESTRICTIVE，tenant\_id = current\_tenant\_id() |
| position | position\_tenant\_isolation\_policy | 同上 |
| user\_position | user\_position\_tenant\_isolation\_policy | 同上 |
| iam\_menu | menu\_read\_policy | 仅 is\_active 菜单可读 |
| iam\_role\_menu | role\_menu\_read\_policy | 系统级共享读 |
| audit\_log | audit\_log\_read\_policy | 超管 / 本租户管理员 |
| login\_log | login\_log\_read\_policy | 超管 / 本租户 / 本人（020 补本人可见） |
| dict\_type / dict\_data | dict\_\*\_read\_policy | 超管 / 全局（tenant\_id IS NULL）/ 本租户 |
| user\_role | user\_role\_read\_policy | 超管 / 本人 |
| webhook\_event\_log | webhook\_event\_log\_select\_policy | 仅超管 |
| organization\_role | org\_role\_select\_policy | 全局只读 |
| iam\_role\_data\_scope | role\_data\_scope\_read\_policy | 全局只读 |
| ip\_geolite2\_city / ip\_region\_v4 | geolite2\_read\_policy / ip\_region\_read\_policy | 静态参考数据，公开只读 |

### 5.2 写路径一律 SECURITY DEFINER

业务角色不直接写敏感表，写入走定义者权限函数（调用者无法绕过）：

*   write\_audit\_log() / audit\_trigger\_func() —— 审计写入（audit\_log）；
*   sync\_\*（sync\_user\_upsert / sync\_role\_upsert / sync\_tenant\_upsert / sync\_membership\_delta / sync\_user\_suspension 等）—— Logto 镜像表写入；
*   sync\_login\_log\_write() —— login\_log 写入（REVOKE EXECUTE ... FROM PUBLIC）；
*   log\_operate() —— 操作日志写入；
*   api\_v1\_public.import\_csv / update\_config —— 业务写，内置 require\_permission 门槛。

### 5.3 权限判定函数

*   is\_super\_admin()：JWT roles 含 role\_super\_admin；
*   has\_permission(p\_code)：超管短路，否则查 iam\_role\_menu（按 JWT roles 中的 role\_code 匹配 button 行 api\_code）；
*   require\_permission(p\_code) / require\_super\_admin()：不通过即 RAISE 42501。
*   详见 [认证与授权设计](04-架构-auth-design) 与 [权限开发](05-开发指南-permission-development)。

## 6. 审计与合规

*   数据变更审计：trg\_audit\_\* → audit\_trigger\_func('tenant\_aware') → write\_audit\_log → audit\_log（old\_data/new\_data 全量 JSON）；共 9 张业务表挂载（见 [审计与日志](08-运维-audit-logging)）。
*   登录审计：Logto PostSignIn → sync\_login\_log\_write → login\_log（业务端长期保留，Logto 审计日志会被清理）。
*   操作审计：log\_operate() 写入 audit\_log(log\_type='operate')（配置修改、导入、webhook 重放等）。
*   追加保护：audit\_log / login\_log / webhook\_event\_log 只有 SELECT 型 RLS 策略，业务角色无 UPDATE/DELETE 授权；webhook\_event\_log 注释约定保留 90 天。
*   保留策略：目前**无自动分区/归档任务**（B7 建议未落地），audit\_log 是全库增长最快的表，需在运维侧制定保留 N 月 + 归档方案（见 [审计与日志](08-运维-audit-logging) 与 [备份与恢复](08-运维-backup-restore)）。

## 7. 安全 Checklist

*   \[ ] 所有敏感变量不入库、不入日志（DB\_PASSWORD / JWKS\_JSON / LOGTO\_WEBHOOK\_SIGNING\_KEY 等仅存 .env / Secrets）
*   \[ ] 数据库账号最小权限：app\_owner（业务主账号）、authenticator（PostgREST 切换角色）、web\_anon（匿名，无表权限）；镜像表对应用只读
*   \[ ] RLS 覆盖所有业务表（当前 20 条策略，新增表必须补策略）
*   \[ ] 网关启用 jwt-auth + 全局 CORS（生产收窄 allow\_origins）
*   \[ ] APISIX Admin Key 已更换默认值（compose 兜底值仍是官方示例 edd1c9…）；allow\_admin 已收窄为私网段；9180/9092/7085 不暴露公网（2026-08-20 端口收敛已落地）
*   \[ ] PostgREST 3100 端口仅 APISIX 可达（webhook 验签依赖网关）
*   \[ ] LOGTO\_WEBHOOK\_SIGNING\_KEY 已配置且 init-apisix-routes.sh 可 fail-closed
*   \[ ] 密钥定期轮换（Logto JWKS + APISIX plugin\_metadata 刷新）
*   \[ ] 审计日志保留策略与归档任务已建立
*   \[ ] 迁移/发布前备份完成（见 [备份与恢复](08-运维-backup-restore)）
*   \[x] 网关侧遗留清理（2026-08-19）：setup\_apisix.sh / apisix.yaml / verify-webhook/ 已删除，部署链统一 init-apisix-routes.sh，verify-stack.sh / start.sh 已更新，ci.yml syncer-check 已移除；postgrest.conf 参考文件残留已于 2026-08-19 清理
*   \[x] 扩展面对齐（2026-08-19：扩展权威 = infra/pigsty.yml，01-extensions.sql 已移除，pgaudit/pgsodium 已清理；CI extensions-check 防回归）

> 参考：[认证与授权设计](04-架构-auth-design) · [数据流](04-架构-data-flow) · [网关路由](06-API参考-gateway-routing) · [Logto Webhook](06-API参考-logto-webhook) · [审计与日志](08-运维-audit-logging) · [生产问题排查](08-运维-production-troubleshooting)
