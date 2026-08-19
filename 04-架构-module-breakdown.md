# 模块划分

> 本章按数据库 schema 划分模块边界：public 承载核心业务与授权，对外暴露层为多 schema（api\_v1\_public 现行 + api\_v1\_sales / api\_v1\_inventory 声明/退役），extensions（net/cron 等）是扩展宿主。表/对象清单以 db/ 下实际 SQL 为准。

## schema 一览

| schema | 职责 | 目录 | 说明 |
| --- | --- | --- | --- |
| public | 核心业务：镜像表、自主表、授权、审计、日志、IP 归属；全部业务函数/触发器/视图/RLS | db/src/public/、db/migrations/public/ | 物理表 24 张（064 镜像 6 + 065 业务 18），另含 schema\_migrations |
| api\_v1\_public | 对外 API 暴露层（现行）：视图投影（视图名 = 底层表名）+ RPC 包装函数 | db/api\_v1/public/ | 只放投影与包装，不放物理表；29 视图 + 44 RPC 全部在此 |
| ~~api\_v1\_sales / api\_v1\_inventory~~ | ~~对外 API 暴露层声明~~ | 2026-08-15 退役；2026-08-19 从 postgrest.conf 移除、占位目录已清理；运行态只暴露 api\_v1\_public |
| api\_v1\_sys | 027 改名链兼容（历史迁移引用），遗留空 schema | db/init/02-schemas.sql | init 幂等创建 |
| net | pg\_net 扩展宿主 schema | 扩展管理 | owner=postgres；已对 authenticated REVOKE EXECUTE（SSRF 防护，02-schemas） |
| cron | pg\_cron 扩展宿主 schema | 扩展管理（Pigsty 集群级） | cron.job / cron.job\_run\_details |
| 扩展（非 schema） | **不存在 extensions schema**：pgcrypto/pgtap 装在 public，pg\_net 宿主 net，pg\_cron 宿主 cron；ip2region/GeoLite2 离线表在 public；说明文档见 wiki/01-项目简介/extensions/ | wiki/01-项目简介/extensions/、infra/pigsty.yml | 以 infra/pigsty.yml 为权威 |

> schema 现实（以 db/init/02-schemas.sql 为准）：public、api\_v1\_public、api\_v1\_sys（027 改名链兼容，新代码不用）、net（pg\_net 宿主）——**不存在 extensions schema**，也不存在 api\_v1\_sales / api\_v1\_inventory schema（postgrest.conf 声明已于 2026-08-19 移除）。db/api\_v1/ 下含 \_shared（空，apply-src API 模块排序前缀 *shared 在前）、public（实际内容）。兼容视图 public.sys\_user（users+user\_profile 投影，password\_hash 恒 NULL，Logto 管密码）与 public.casbin\_rule（055 双段投影：API 段=iam\_role\_menu→iam\_menu 按钮行端点、菜单段=router）是刻意保留的兼容层，非未清理的 sys* 残留。

## public：核心业务层

### 表清单（db/migrations/public/064 + 065）

| 分组 | 表 | 权威方/写通道 |
| --- | --- | --- |
| Logto 镜像（064） | users、tenants、user\_tenants、role、organization\_role、user\_role | Logto 权威；写通道 = sync\_\* / ensure\_user / 对账；业务只读 |
| 组织/权限自主（065） | department、position、user\_position、iam\_menu、iam\_role\_menu、iam\_role\_data\_scope | 业务 PG 权威；管理端经 RPC 写（has\_permission） |
| 用户扩展（065） | user\_profile | 业务 PG 权威；本人/超管写（profile\_tenant\_policy） |
| 字典/配置（065） | dict\_type、dict\_data、app\_config | 业务 PG 权威；RPC 写 |
| 审计/日志（065） | audit\_log、login\_log、cron\_job\_log、webhook\_event\_log | 写经 SECURITY DEFINER 函数/触发器/同步函数 |
| IP 归属（065） | ip\_region\_v4、ip\_geolite2\_city、ip\_geolite2\_blocks、ip\_geolite2\_locations | 导入脚本写入，只读 |

### 目录结构（db/src/public/）

| 目录 | 内容 | 示例 |
| --- | --- | --- |
| functions/ | 会话 helper、权限判定、同步、审计、IP 归属、工具 | has\_permission、current\_data\_scope、sync\_user\_upsert、write\_audit\_log、geo\_locate、logto\_ts、derive\_route\_name |
| triggers/ | 审计触发器 + updated\_at 批量挂载 | trg\_audit\_iam\_menu、trg\_updated\_at |
| types/ | 原生 ENUM | scope\_type、iam\_menu\_type、audit\_operation、gender |
| templates/ | 审计字段模板（建表参考，非执行对象） | audit\_fields.sql |
| privileges/ | RLS 策略集中清单 | rls\_policies.sql（20 个策略） |
| views/ | 兼容层视图（刻意保留，非 sys\_ 残留） | casbin\_rule（055 双段投影：API 段=iam\_role\_menu→iam\_menu 按钮行端点、菜单段=router）、sys\_user（users+user\_profile 投影，security\_invoker，password\_hash 恒 NULL） |

## api\_v1：对外暴露层

职责：视图投影（29 个视图文件）+ RPC 包装（44 个函数文件，数量随演进变化）。函数命名注意：文件名统一 `rpc_xxx.sql`，但函数名部分带 `rpc_` 前缀（如 rpc\_create\_department、rpc\_set\_role\_data\_scope）、部分不带（如 search\_users、update\_config、get\_user\_menu、webhook\_logto）——HTTP 端点是 `/rpc/<函数名>`。

### 视图分类

| 类别 | 视图 | 说明 |
| --- | --- | --- |
| 基础投影 | users、role、department、position、iam\_menu、iam\_role\_menu、user\_tenants、dict\_type、dict\_data、login\_log、audit\_log、app\_config、config\_admin、cron\_job\_log、organization\_role、user\_position | 视图名 = 底层表名；隐藏敏感列（如 users 不含 password\_hash） |
| 列表/详情聚合 | v\_user\_list、v\_role\_list、v\_dept\_list、v\_dict\_list、v\_user\_roles、v\_role\_users、v\_user\_role\_detail、v\_role\_menu\_detail、v\_audit\_log\_detail | join 租户名/部门名/绑定计数等 |
| 时间线/统计 | v\_audit\_log\_timeline、v\_system\_stats、v\_system\_stats\_realtime | 按天聚合、系统统计卡片 |
| 地理增强 | v\_login\_log | LATERAL geo\_locate 实时地理 join |

### RPC 分类

| 类别 | 代表函数 | 权限模型 |
| --- | --- | --- |
| 查询类（INVOKER + RLS） | search\_users、search\_audit\_log、get\_dept\_tree、get\_audit\_log\_timeline、get\_all\_public\_configs | 无额外门槛，RLS 行级兜底 |
| 自查/工具 | get\_current\_user、get\_user\_menu、get\_user\_profile、get\_config、ensure\_user | DEFINER，仅返回自身/镜像数据 |
| CRUD（DEFINER + 权限点） | rpc\_create/update/delete\_department、rpc\_create/update/delete\_menu、rpc\_create/update/delete\_dict\_*、rpc\_create/update/delete\_position、rpc\_assign\_user\_positions、rpc\_update\_user\_profile、rpc\_update\_config、rpc\_import\_csv | require\_permission / has\_permission（public:* 权限点） |
| 授权绑定 | rpc\_set\_role\_menus、rpc\_set\_role\_data\_scope、rpc\_get\_role\_data\_scope、rpc\_get\_role\_permissions、rpc\_get\_user\_roles | has\_permission（public:role-menu:bind / public:data-scope:bind / public:tenant-member:list） |
| 平台级（超管） | rpc\_list\_cron\_jobs、rpc\_list\_cron\_job\_runs、rpc\_list\_webhook\_events、rpc\_replay\_webhook\_event | require\_super\_admin / is\_super\_admin |
| 组织/租户 | rpc\_list\_tenants、rpc\_list\_tenant\_members | has\_permission（public:tenant:list / public:tenant-member:list） |
| webhook 入口 | webhook\_logto | GRANT EXECUTE TO web\_anon（幂等分发） |
| 登录日志 | rpc\_search\_login\_logs | has\_permission('public:login-log:list') + 租户成员过滤 |

## extensions：扩展与辅助数据

*   **权威扩展清单**：infra/pigsty.yml（唯一 inventory，2026-08-19 方案 A；pg\_extensions 节点级装包 + pg\_databases\[].extensions 库内启用；db/init/01-extensions.sql 已于 2026-08-19 移除），逐扩展说明见 wiki/01-项目简介/extensions/：
    *   已启用：pgcrypto（辅助加密，sha256 等非密码场景）、pg\_net（异步 HTTP，宿主 net；02-schemas 已收紧 REVOKE EXECUTE FROM authenticated，调用须经 SECURITY DEFINER 封装）、pgtap（单元测试框架，db/tests/public/）、pg\_cron（定时任务，cron schema）、pg\_graphql（GraphQL 补充，预留）
    *   已拍板待启用：safeupdate / plpgsql\_check / pg\_jsonschema / omni\_csv / pgmemento / pg\_mockable / jsquery / index\_advisor / pg\_repack（24 号文档批次，yml 已列）
*   **不启用/退役扩展**：pgaudit 不启用、pgsodium 2026-08-16 退役（二者 2026-08-19 从 yml 移除，节点包卸载待环境就绪后人工执行）、plpython3u/pgjwt 不使用。
*   **辅助数据**：`ip_region_v4`（ip2region 离线库，import-ip2region.sh 导入）、`ip_geolite2_*`（GeoLite2-City staging + 终表，import-geolite2.sh 导入）；扩展说明文档见 wiki/01-项目简介/extensions/（pgcrypto.md / pgtap.md / pg\_net.md 等）。

## 各业务模块归属

| 业务模块 | public 对象 | api\_v1\_public 暴露 | 权威方/写通道 |
| --- | --- | --- | --- |
| IAM / 认证授权 | role、organization\_role、user\_role、iam\_menu、iam\_role\_menu、iam\_role\_data\_scope | role、iam\_menu、iam\_role\_menu、v\_role\_list、v\_user\_roles、v\_role\_users、v\_role\_menu\_detail、get\_user\_menu、rpc\_set\_role\_menus、rpc\_set/get\_role\_data\_scope、rpc\_get\_role\_permissions | 角色/分配 = Logto（镜像）；绑定/数据范围 = PG 自主（RPC + 权限点） |
| 用户与资料 | users（镜像）、user\_profile（自主） | users、v\_user\_list、get\_current\_user、get\_user\_profile、rpc\_update\_user\_profile、search\_users、ensure\_user | users = Logto；user\_profile = PG（本人/超管写） |
| 组织/租户 | tenants、user\_tenants | user\_tenants、rpc\_list\_tenants、rpc\_list\_tenant\_members | Logto（Membership.Updated 增量 + 对账） |
| 部门/岗位 | department、position、user\_position | department、position、user\_position、v\_dept\_list、get\_dept\_tree、get\_position\_tree、rpc\_create/update/delete\_department、rpc\_create/update/delete\_position、rpc\_assign\_user\_positions | PG 自主（租户隔离 RLS RESTRICTIVE） |
| 菜单/权限点 | iam\_menu、iam\_role\_menu | iam\_menu、get\_menu\_tree\_admin、rpc\_create/update/delete\_menu、rpc\_set\_role\_menus、rpc\_get\_role\_permissions | PG 自主（055 单表化） |
| 字典 | dict\_type、dict\_data | dict\_type、dict\_data、v\_dict\_list、rpc\_create/update/delete\_dict\_type、rpc\_create/update/delete\_dict\_data | PG 自主（全局 + 租户两级） |
| 配置 | app\_config | app\_config（公开）、config\_admin（管理）、get\_config、get\_all\_public\_configs、update\_config | PG 自主（public:config:write） |
| 审计 | audit\_log + trg\_audit\_\* | audit\_log、v\_audit\_log\_detail、v\_audit\_log\_timeline、search\_audit\_log、get\_audit\_log\_timeline | 触发器/RPC 写（SECURITY DEFINER）；读 = 超管/本租户 |
| 运维/登录 | login\_log、cron\_job\_log、webhook\_event\_log | v\_login\_log、login\_log、cron\_job\_log、rpc\_search\_login\_logs、rpc\_list\_cron\_jobs、rpc\_list\_cron\_job\_runs、rpc\_list\_webhook\_events、rpc\_replay\_webhook\_event | 登录 = Logto PostSignIn；cron = pg\_cron；webhook 日志 = 事件落库 |
| IP 归属 | ip\_region\_v4、ip\_geolite2\_city/blocks/locations | v\_login\_log（geo\_locate 实时解析） | 离线库导入脚本 |

## 模块间依赖与数据流约束

1.  **建表依赖**：064 镜像表先建（users/tenants/role 等），065 业务表 FK 指向镜像表（user\_profile→users/tenants/department、user\_role→users/role 等）；dbmate 按文件名排序应用。
2.  **写通道约束**：
    *   镜像表（users/tenants/role/organization\_role/user\_tenants/user\_role）**业务只读**，写通道仅 sync\_\* / ensure\_user / 对账脚本（N4：镜像只读原则）；
    *   自主表（iam\_*、department、dict\_*、app\_config 等）管理端经 RPC 写，RPC 内 has\_permission 门槛；
    *   audit\_log/login\_log/webhook\_event\_log 写经 SECURITY DEFINER 函数或同步函数，不直接暴露 INSERT（role\_admin 无 DELETE 授权）。
3.  **apply-src 重放顺序**（scripts/apply-src.sh）：bootstrap（init 扩展/schema + src types 枚举）→ src/public（types → 其余，多遍收敛）→ api\_v1（API\_MODULES="\_shared public"：rpc → views → privileges/zz\_grant\_all.sql 最后）→ init → migrations；后置模块可依赖前置模块，反之不可。
4.  **跨 schema 依赖**：api\_v1\_public 只依赖 public（视图投影 public 表、RPC 调用 public 函数）；api\_v1\_public 不写 public 表（除 SECURITY DEFINER 内部）。
5.  **权限面**：db/api\_v1/public/privileges/zz\_grant\_all.sql 按角色分层（authenticated SELECT、role\_guest/role\_editor/role\_admin 递增、super\_admin ALL）；RLS 是数据级最终边界；角色（PG 系统角色）由 Pigsty 管理（02-schemas 头注参考）。
6.  **退役对象与新旧并存**：iam\_api / iam\_role\_api 已删（055 单表化）；inventory/sales 测试模块已退役（063），postgrest.conf 声明与占位目录已于 2026-08-19 清理、init-apisix-routes.sh 已移除对应路由（按需重建）；net.request\_status 等旧遗留已清理——模块归属以当前 db/ 为准，暴露层以「api\_v1\_public 单 schema（compose 运行态权威）」为准。

***

> 参考：目录结构规范见 [仓库结构](05-开发指南-repo-layout)；新增 API 流程见 [添加 API](05-开发指南-adding-api)；schema 划分决策见 [关键决策](04-架构-key-decisions)；暴露层与 DTO 映射见 [视图与 DTO 定位（05.5）](05-开发指南-adding-api)。
