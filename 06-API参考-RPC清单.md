# RPC 清单

本页是 api\_v1\_platform schema 对外 RPC 的**当前权威索引**：以 `db/api_v1/platform/rpc/*.sql`（44 个文件，2026-08 现状）为准，包含签名、参数、返回与权限门槛。PostgREST 会按「函数名 + 参数」把每个函数暴露为 `POST /rpc/<name>`（无参函数也支持 GET）。

> 范围说明：本页只覆盖 **api\_v1\_platform 域**（`db/api_v1/platform/`，即 URL 前缀 `/api/v1/platform/*` 重写后的对象）。Schema 布局以 `db/init/02-schemas.sql` 为准（platform / api\_v1\_platform / ext（扩展宿主）/ net）；PostgREST **运行态以 `gateway/docker-compose.yml` 为权威，仅暴露 api\_v1\_platform 单 schema**。`gateway/postgrest/postgrest.conf` 参考文件已于 2026-08-19 对齐运行态（单 schema api\_v1\_platform、`.pg_role`、无 pre-request）；sales/inventory 模块已退役（schema 未创建、对应 URL 路由 2026-08-15 已移除）——详见 [PostgREST 使用指南](06-API参考-PostgREST使用指南) 与 [网关路由](06-API参考-网关路由)。

> ⚠️ 历史 API 文档（API接口文档、API速查表、openapi.yaml，已随 docs/ 归档清理）为 Casdoor 时代旧版，其中 `user_login_sso`、`refresh_token_rtr`、`create_user`、`kick_user`、`health_check`、`logout`、`sys_user` 等端点**已删除**，请勿引用。机器可读的最新契约 = PostgREST 根路径 OpenAPI（见 [PostgREST 使用指南](06-API参考-PostgREST使用指南)）。

## 调用约定

*   路径：经网关 `http://localhost:9080/rpc/<name>`（jwt-auth 保护）；调试可直连 `http://localhost:3100/rpc/<name>`。
*   鉴权：除 `webhook_logto`（web\_anon）外全部 `GRANT EXECUTE ... TO authenticated`，需携带 `Authorization: Bearer <Logto token>`。
*   参数：POST body 中参数名即 SQL 参数名（统一 `p_` 前缀，如 `{"p_user_id": "abc"}`）；DEFAULT 参数可省略。
*   权限模式两类：
    *   **SECURITY DEFINER + has\_permission('platform:xxx')**：管理类写/读 RPC，显式权限点，不通过抛 `42501 permission denied`；
    *   **SECURITY INVOKER + RLS**：查询类（search\_users / search\_audit\_log / get\_dept\_tree 等），靠行级安全隔离。
    *   超管专属（require\_super\_admin）：cron 与 webhook 管理 RPC。
*   返回：绝大多数为 `json`（直接返回 JSON 对象）；`rpc_list_cron_jobs`/`rpc_list_cron_job_runs` 返回 `TABLE(...)`（JSON 数组）；`update_config` 返回 boolean。

## 全量索引（44 个）

| # | 函数（URL: /rpc/<name>） | 模块 | 参数（SQL 签名） | 返回 | 权限门槛 |
|:--:|:---|:---|:---|:---|:---|
| 1 | `get_current_user` | 认证与用户 | （无） | json | 有效 JWT |
| 2 | `ensure_user` | 认证与用户 | （无，读 claims） | text | 有效 JWT |
| 3 | `search_users` | 认证与用户 | p\_query text, p\_status text, p\_dept\_id uuid, p\_limit int=20, p\_offset int=0 | json | INVOKER + RLS（limit≤100） |
| 4 | `rpc_get_user_profile` | 认证与用户 | p\_user\_id text | json | 本人 / 超管 / 同租户 |
| 5 | `rpc_update_user_profile` | 认证与用户 | p\_user\_id text, p\_updates jsonb | json | 本人免门槛；他人 platform:profile:update |
| 6 | `rpc_get_user_roles` | 认证与用户 | p\_user\_id text, p\_org\_id text DEFAULT NULL | json | platform:tenant-member:list |
| 7 | `get_user_menu` | 认证与用户 | （无） | json | 有效 JWT（委托 platform.get\_user\_menu） |
| 8 | `rpc_list_tenants` | 组织与成员 | p\_query text, p\_limit int=20, p\_offset int=0 | json | platform:tenant:list |
| 9 | `rpc_list_tenant_members` | 组织与成员 | p\_org\_id text, p\_query text, p\_limit int=50, p\_offset int=0 | json | platform:tenant-member:list |
| 10 | `get_dept_tree` | 组织与成员 | p\_tenant\_id text DEFAULT NULL | json | INVOKER + RLS |
| 11 | `rpc_get_position_tree` | 组织与成员 | （无） | json | platform:position:list |
| 12 | `rpc_assign_user_positions` | 组织与成员 | p\_user\_id text, p\_position\_ids uuid\[], p\_primary\_position\_id uuid DEFAULT NULL | json | platform:position:assign |
| 13 | `rpc_create_department` | 组织与成员 | p\_dept\_name text, p\_parent\_id uuid, p\_sort\_order int=0 | json | platform:dept:create |
| 14 | `rpc_update_department` | 组织与成员 | p\_id uuid, p\_parent\_id uuid, p\_dept\_name text, p\_sort\_order int, p\_is\_active boolean | json | platform:dept:update |
| 15 | `rpc_delete_department` | 组织与成员 | p\_id uuid | json | platform:dept:delete |
| 16 | `rpc_create_position` | 组织与成员 | p\_pos\_name text, p\_parent\_id uuid, p\_pos\_code text, p\_sort\_no int=0 | json | platform:position:create |
| 17 | `rpc_update_position` | 组织与成员 | p\_id uuid, p\_parent\_id uuid, p\_pos\_name text, p\_pos\_code text, p\_sort\_no int, p\_status boolean | json | platform:position:update |
| 18 | `rpc_delete_position` | 组织与成员 | p\_id uuid | json | platform:position:delete |
| 19 | `get_role_permissions` | 角色权限 | p\_role\_code text | json | 有效 JWT |
| 20 | `rpc_set_role_menus` | 角色权限 | p\_role\_code text, p\_menu\_ids uuid\[] | json | platform:role-menu:bind |
| 21 | `rpc_set_role_data_scope` | 角色权限 | p\_role\_code text, p\_scope\_type text, p\_dept\_ids uuid\[] DEFAULT NULL | json | platform:data-scope:bind |
| 22 | `rpc_get_role_data_scope` | 角色权限 | p\_role\_code text | json | platform:data-scope:bind |
| 23 | `rpc_create_dict_type` | 字典 | p\_dict\_name text, p\_dict\_label text, p\_tenant\_scoped boolean=false, p\_sort\_no int=0 | json | platform:dict:create |
| 24 | `rpc_update_dict_type` | 字典 | p\_id uuid, p\_dict\_label text, p\_sort\_no int, p\_status boolean | json | platform:dict:update |
| 25 | `rpc_delete_dict_type` | 字典 | p\_id uuid | json | platform:dict:delete |
| 26 | `rpc_create_dict_data` | 字典 | p\_dict\_name text, p\_item\_label text, p\_item\_value text, p\_item\_type text='default', p\_is\_default boolean=false, p\_sort\_no int=0 | json | platform:dict:create |
| 27 | `rpc_update_dict_data` | 字典 | p\_id uuid, p\_item\_label text, p\_item\_value text, p\_item\_type text, p\_is\_default boolean, p\_sort\_no int, p\_status boolean | json | platform:dict:update |
| 28 | `rpc_delete_dict_data` | 字典 | p\_id uuid | json | platform:dict:delete |
| 29 | `get_menu_tree_admin` | 菜单 | （无） | json | 有效 JWT |
| 30 | `rpc_create_menu` | 菜单 | p\_menu\_name text, p\_parent\_id uuid, p\_menu\_type text='menu', p\_api\_code text, p\_router text, p\_component text, p\_icon text, p\_order\_num int=0, p\_is\_visible boolean=true, p\_remark text, p\_route\_name text, p\_is\_link boolean, p\_is\_iframe boolean, p\_redirect text, p\_is\_cache boolean, p\_api\_url text, p\_api\_method text, p\_is\_affix boolean | json | platform:menu:create |
| 31 | `rpc_update_menu` | 菜单 | p\_id uuid + 与 create 相同的 19 个可空字段（含 p\_is\_active） | json | platform:menu:update |
| 32 | `rpc_delete_menu` | 菜单 | p\_id uuid | json | platform:menu:delete |
| 33 | `get_config` | 配置 | p\_config\_key text | json | 有效 JWT（仅公开配置） |
| 34 | `get_all_public_configs` | 配置 | （无） | json | 有效 JWT |
| 35 | `update_config` | 配置 | p\_config\_key text, p\_config\_value text | boolean | platform:config:write |
| 36 | `search_audit_log` | 审计与登录日志 | p\_query text, p\_table\_name text, p\_operation text, p\_start\_date timestamptz, p\_end\_date timestamptz, p\_limit int=20, p\_offset int=0 | json | INVOKER + RLS（limit≤100） |
| 37 | `get_audit_log_timeline` | 审计与登录日志 | p\_start\_date timestamp DEFAULT now()-interval '7 days', p\_end\_date timestamp DEFAULT now() | json | 有效 JWT |
| 38 | `rpc_search_login_logs` | 审计与登录日志 | p\_user\_id text, p\_result text, p\_from timestamptz, p\_to timestamptz, p\_limit int=50, p\_offset int=0, p\_login\_type text, p\_region text | json | platform:login-log:list |
| 39 | `rpc_list_cron_jobs` | Cron | （无） | TABLE | require\_super\_admin |
| 40 | `rpc_list_cron_job_runs` | Cron | p\_limit int=100 | TABLE | require\_super\_admin（limit≤1000） |
| 41 | `webhook_logto` | Webhook | payload jsonb | jsonb | web\_anon（网关验签） |
| 42 | `rpc_list_webhook_events` | Webhook | p\_result text, p\_limit int=50, p\_offset int=0 | json | require\_super\_admin（limit≤100） |
| 43 | `rpc_replay_webhook_event` | Webhook | p\_event\_id uuid | json | require\_super\_admin |
| 44 | `import_csv` | 导入 | p\_table\_name text, p\_data jsonb, p\_dry\_run boolean=true | json | platform:import |

## 模块详解与示例

### 认证与用户

**get\_current\_user()** — 当前登录用户（users 镜像 + user\_profile + tenants + department），并回显 JWT `roles`：

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:9080/rpc/get_current_user
# → {"id":"...","username":"...","email":"...","tenant_id":"...","tenant_name":"...",
#    "dept_id":"...","dept_name":"...","is_active":true,"roles":["role_super_admin"],
#    "created_at":"...","updated_at":"..."}
```

**ensure\_user()** — 登录 JIT 兜底建档：读 claims（sub/username/name/avatar/organization\_id/global\_roles/org\_roles），仅缺失补建 users/user\_profile；user\_role 按 global/org 两段**增量对齐**（角色不变零写入、保留 created\_at、空角色清空；无 global\_roles/org\_roles 的旧 token 跳过）。返回 sub：

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" http://localhost:9080/rpc/ensure_user
# → "logto_user_id"
```

**rpc\_get\_user\_roles(p\_user\_id, p\_org\_id DEFAULT NULL)** — 某用户的角色分配镜像（global 段 organization\_id='' + 指定 org 段），同租户约束、跨租户仅超管：

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_user_id":"logto_user_id"}' http://localhost:9080/rpc/rpc_get_user_roles
# → {"user_id":"...","org_id":"...","global_roles":[{"role_code":"role_super_admin","role_id":"..."}],"org_roles":[]}
```

**search\_users(p\_query, p\_status, p\_dept\_id, p\_limit=20, p\_offset=0)** — 分页搜索（关键词匹配 username/email，p\_status ∈ active/inactive，p\_dept\_id 过滤），返回 {total, limit, offset, items}，limit 上限 100（SECURITY INVOKER + RLS）。

**rpc\_get\_user\_profile(p\_user\_id)** / **rpc\_update\_user\_profile(p\_user\_id, p\_updates jsonb)** — 用户档案：查/改本人或同租户成员；update 走 user\_profile 动态列白名单（排除主键/租户/审计列），他人修改需 platform:profile:update，档案缺失时自动补建（JIT 语义）。

**get\_user\_menu()** — 当前用户菜单树，委托 `platform.get_user_menu()`（roles claim → iam\_role\_menu → iam\_menu 递归）。

### 组织与成员

**rpc\_list\_tenants(p\_query, p\_limit=20, p\_offset=0)** — 租户分页列表（名称模糊，含 member\_count），limit≤100。

**rpc\_list\_tenant\_members(p\_org\_id, p\_query, p\_limit=50, p\_offset=0)** — 租户成员分页列表（默认当前租户；跨租户仅超管），limit≤100：

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{}' http://localhost:9080/rpc/rpc_list_tenant_members
# → {"total":N,"limit":50,"offset":0,"items":[{"user_id":"...","username":"...","email":"...","is_active":true,"joined_at":"..."}]}
```

**get\_dept\_tree(p\_tenant\_id DEFAULT NULL)** — 部门树（递归 CTE，返回 level/path，如 "总部 > 研发部"），INVOKER + RLS。

**rpc\_get\_position\_tree()** — 岗位树（递归，含 pos\_code/status/depth/path\_name），platform:position:list。

**rpc\_assign\_user\_positions(p\_user\_id, p\_position\_ids uuid\[], p\_primary\_position\_id DEFAULT NULL)** — 用户岗位**全量覆盖**分配（先删后插，可指定主岗位），目标用户须为本租户成员，platform:position:assign。

**部门/岗位 CRUD**：rpc\_create/update/delete\_department、rpc\_create/update/delete\_position——统一模式：SECURITY DEFINER + 对应权限点 + log\_operate 审计 + 返回 {ok, id?}；删除时校验子节点/引用（有子节点或挂用户/岗位则拒绝）。department 按 current\_tenant\_id() 隔离。

### 角色权限

**get\_role\_permissions(p\_role\_code)** — 角色权限详情（055 单表化后 apis 段 = 角色菜单下挂 button 行的 api\_url/api\_method，menus 段 = 菜单）：

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_role_code":"tenant_admin"}' http://localhost:9080/rpc/get_role_permissions
# → {"role_id":"...","role_code":"tenant_admin","role_name":"tenant_admin","type":"User",
#    "apis":[...],"menus":[...],"api_count":N,"menu_count":M}
```

**rpc\_set\_role\_menus(p\_role\_code, p\_menu\_ids uuid\[])** — 角色菜单绑定**全量覆盖**（role\_code = Logto 角色名，须存在于 role 镜像），platform:role-menu:bind。

**rpc\_set\_role\_data\_scope(p\_role\_code, p\_scope\_type, p\_dept\_ids DEFAULT NULL)** / **rpc\_get\_role\_data\_scope(p\_role\_code)** — 数据范围绑定/查询。p\_scope\_type ∈ `all / dept_and_child / self / custom`；custom 必须带 dept\_ids，非 custom 禁止带；全量覆盖写入 iam\_role\_data\_scope；门槛 platform:data-scope:bind。

### 字典

rpc\_create/update/delete\_dict\_type 与 rpc\_create/update/delete\_dict\_data——六件套 CRUD，platform:dict:create/update/delete。要点：

*   全局字典（p\_tenant\_scoped=false / tenant\_id NULL）仅超管可写；
*   租户字典作用域校验（非本租户拒绝）；
*   delete\_dict\_type 级联删除同作用域 dict\_data（无 FK，手动清理）。

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_dict_name":"gender","p_dict_label":"性别","p_tenant_scoped":true}' \
  http://localhost:9080/rpc/rpc_create_dict_type
# → {"ok":true,"id":"<uuid>"}
```

### 菜单

**get\_menu\_tree\_admin()** — 管理端完整菜单树（含 menu\_type/api\_code/api\_url/api\_method/is\_affix，授权弹窗数据源）。

**rpc\_create\_menu(...)** / **rpc\_update\_menu(...)** / **rpc\_delete\_menu(p\_id)** — 菜单 CRUD，platform:menu:create/update/delete。约束（代码内校验 + 表级 CHECK 兜底）：

*   p\_menu\_type ∈ `directory / menu / button / link`（PG ENUM iam\_menu\_type）；
*   **button 必须 api\_code**（单码制，040），且禁止携带 router/component 等导航字段（055 D8）；
*   api\_url/api\_method **仅 button 行**可用，且端点成对（055 D6）；
*   route\_name 手填优先，否则 directory/menu 行按 router 末段推导（056 B2）；
*   删除时校验无子节点，并级联清理 iam\_role\_menu。

### 配置

*   `get_config(p_config_key)`：单个公开配置（is\_public=true）。
*   `get_all_public_configs()`：全部公开配置（前端初始化）。
*   `update_config(p_config_key, p_config_value)`：更新配置（platform:config:write），键不存在抛 P0001。

### 审计与登录日志

**search\_audit\_log(p\_query, p\_table\_name, p\_operation, p\_start\_date, p\_end\_date, p\_limit=20, p\_offset=0)** — 审计日志搜索（036 增强：p\_query 匹配操作人 username 或 old/new\_data 文本；p\_table\_name 模糊；时间范围），INVOKER + RLS 超管/本租户隔离，limit≤100。

**get\_audit\_log\_timeline(p\_start\_date DEFAULT 近7天, p\_end\_date DEFAULT now())** — 按天聚合（v\_audit\_log\_timeline），返回 {start\_date, end\_date, items}。

**rpc\_search\_login\_logs(p\_user\_id, p\_result, p\_from, p\_to, p\_limit=50, p\_offset=0, p\_login\_type, p\_region)** — 登录日志（数据源 = Logto PostSignIn webhook 写入的 login\_log），门槛 platform:login-log:list；租户管理员仅看本租户成员（超管豁免），limit≤100。

### Cron

*   `rpc_list_cron_jobs()` → TABLE(jobid, jobname, schedule, command, nodename, nodeport, database, username, active)，来源 pg\_cron cron.job，**仅超管**（非超管返回空）。
*   `rpc_list_cron_job_runs(p_limit=100)` → TABLE(runid, jobid, status, return\_message, start\_time, end\_time)，来源 cron.job\_run\_details，仅超管，limit≤1000。

### Webhook

*   `webhook_logto(payload jsonb)`：Logto webhook 唯一入口（web\_anon，网关 HMAC 验签），事件分发 + webhook\_event\_log 落库。事件与 sync\_\* 映射、幂等与失败处理见 [Logto Webhook 接入](06-API参考-LogtoWebhook接入)。
*   `rpc_list_webhook_events(p_result DEFAULT NULL, p_limit=50, p_offset=0)`：事件日志查询（result ∈ received/success/error/ignored），require\_super\_admin，limit≤100，返回 {total, rows}（含 payload）。
*   `rpc_replay_webhook_event(p_event_id)`：把历史 payload 重喂 webhook\_logto（sync\_\* 幂等，重放结果新落一行 + log\_operate 审计），require\_super\_admin。

### 导入

**import\_csv(p\_table\_name, p\_data jsonb, p\_dry\_run=true)** — 通用导入（platform:import）：

*   显式白名单：`department / position / user_position / dict_type / dict_data / iam_menu`（镜像表/审计/日志/绑定表禁止；055 后 iam\_api 已并入 iam\_menu 从白名单移除）；
*   jsonb\_populate\_record 参数化列子集插入（防注入），dry\_run 预览 + 逐行错误收集；
*   返回 {table, total, inserted, errors, dry\_run}。

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_table_name":"department","p_dry_run":true,"p_data":[{"dept_name":"研发部","sort_order":1}]}' \
  http://localhost:9080/rpc/import_csv
```

## 一致性提示

*   所有 SECURITY DEFINER 管理 RPC 均写 `log_operate(...)` 审计（audit\_log 的 operate 类记录），镜像表只读原则（写入仅 sync\_\*/JIT/对账）。
*   分页类 RPC 的 p\_limit 统一上限 100（cron 1000）；PostgREST 对视图分页另有 max-rows=1000 全局限制。
*   新增 RPC：在 `db/api_v1/platform/rpc/` 新建 SQL（CREATE OR REPLACE FUNCTION api\_v1\_platform.xxx），文件末尾 GRANT EXECUTE TO authenticated，然后跑 `scripts/apply-src.sh` 重放；PostgREST 无需重启即可在 OpenAPI 中出现。

***

> 参考：[PostgREST 使用指南](06-API参考-PostgREST使用指南) · [Logto Webhook 接入](06-API参考-LogtoWebhook接入) · [网关路由](06-API参考-网关路由) · [权限开发指南](05-开发指南-权限开发指南) · [数据库测试](07-测试-pgTAP测试指南)
