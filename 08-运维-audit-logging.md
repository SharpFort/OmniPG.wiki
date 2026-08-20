# 审计与日志

本文基于当前代码（master，2026-08-18 核对）整理 OmniPG 的审计与日志体系：**数据变更审计（触发器）**、**登录日志**、**操作日志**、**cron 任务记录**与 **webhook 事件日志**。表名均为无 sys\_ 前缀的现库名称（public schema）。

## 1. 审计体系总览

| 链路 | 触发器/函数 | 落点 | 用途 |
| --- | --- | --- | --- |
| **变更日志审计（生产主链路）** | trg\_audit\_<表> → audit\_trigger\_func('tenant\_aware') | write\_audit\_log() → public.audit\_log（old\_data/new\_data 全量 JSON） | 谁在何时改了什么 —— INSERT/UPDATE/DELETE 全覆盖 |
| **字段自动填充（可选辅助）** | update\_updated\_at() / audit\_user\_fields() / audit\_deletion\_user() / audit\_created\_at() | 行内 updated\_at / \_by / created\_at 字段 | 维护行内审计字段供查询/过滤，不落日志 |
| **登录审计** | Logto PostSignIn webhook → sync\_login\_log\_write() | public.login\_log | 登录成功事件（含 IP/UA/归属地） |
| **操作审计** | log\_operate()（业务 RPC 调用） | public.audit\_log（log\_type='operate'） | 配置修改、导入、webhook 重放等业务操作 |
| **任务执行日志** | pg\_cron（扩展）+ 应用侧写入 | public.cron\_job\_log | pg\_cron 任务执行结果 |
| **同步事件日志** | api\_v1\_public.webhook\_logto() | public.webhook\_event\_log | Logto webhook 接收/处理结果，payload 留存可重放 |

## 2. 审计字段与审计触发器

### 2.1 变更日志触发器（trg\_audit\_\*）

源码位于 db/src/public/triggers/，全部为「DROP IF EXISTS + CREATE」幂等写法，共 9 个：

| 触发器 | 表 | 参数 |
| --- | --- | --- |
| trg\_audit\_app\_config | app\_config | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_department | department | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_dict\_data | dict\_data | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_dict\_type | dict\_type | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_iam\_menu | iam\_menu | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_position | position | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_role\_menu | iam\_role\_menu | audit\_trigger\_func()（无参） |
| trg\_audit\_user\_position | user\_position | audit\_trigger\_func('tenant\_aware') |
| trg\_audit\_user\_profile | user\_profile | audit\_trigger\_func('tenant\_aware') |

> 注：audit\_trigger\_func() 源码（db/src/public/functions/audit\_trigger\_func.sql）为无参版本，函数体不读 TG\_ARGV，与库内触发器按 'tenant\_aware' 语义创建等价（历史审查 34 号已确认行为等价）。**不涉及** Casdoor/casbin/Syncer。

### 2.2 审计函数

| 函数 | 作用 | 关键实现 |
| --- | --- | --- |
| audit\_trigger\_func() | 触发器回调：按 TG\_OP 生成 old/new JSONB，调 write\_audit\_log | SECURITY DEFINER；DELETE 返回 OLD，其余返回 NEW |
| write\_audit\_log(p\_table\_name, p\_operation, p\_old\_data, p\_new\_data, p\_source, p\_description) | 通用审计写入 | SECURITY DEFINER；tenant\_id 优先取自 new\_data 再取 old\_data 的 tenant\_id；user\_id = current\_user\_id()（JWT sub，Logto 用户 id） |
| update\_updated\_at() | BEFORE UPDATE 自动更新 updated\_at | 绑定所有含 updated\_at 的 public 基表（trg\_updated\_at.sql 自动生成 trg\_<表>\_updated\_at，BASE TABLE 过滤） |
| audit\_user\_fields() | INSERT 填 created\_by / UPDATE 填 updated\_by | 无 JWT 上下文（系统/同步/匿名）置 NULL |
| audit\_deletion\_user() | 软删除时填 deleted\_by | 仅 deleted\_at 从 NULL → 非 NULL 时触发 |
| audit\_created\_at() | 保护 created\_at 不可篡改 | INSERT 强制 now()，UPDATE 强制恢复 OLD 值 |
| is\_uuid\_v7(p\_uuid uuid) | 校验 UUID v7 | 可选 CHECK 用（业务表主键）；\_by 为 TEXT 不适用 |

> 现状说明：现库业务表挂的是 **trg\_audit\_* 变更日志链路*\*；audit\_user\_fields / audit\_deletion\_user / audit\_created\_at 为**按需绑定**的可选辅助（当前未全局绑定，见审查 35 号 D2）。

### 2.3 audit\_log 表结构（db/migrations/public/065\_v010\_baseline.sql）

| 列 | 类型 | 说明 |
| --- | --- | --- |
| id | uuid DEFAULT uuidv7() | 主键 |
| tenant\_id / user\_id | text | Logto 组织/用户 id（user\_id 由 write\_audit\_log 从 JWT sub 提取） |
| username | varchar(100) | 兼容遗留列（当前写入路径不填，查询经 v\_audit\_log\_detail 关联） |
| operation | varchar(50) NOT NULL | INSERT / UPDATE / DELETE / 业务动作 |
| table\_name | varchar(100) | 操作对象表 |
| record\_id | uuid | 兼容遗留列 |
| old\_data / new\_data | jsonb | 变更前后全量 JSON |
| ip\_address / user\_agent | inet / text | 兼容遗留列 |
| created\_at | timestamptz NOT NULL DEFAULT now() | 审计时间 |
| log\_type | text DEFAULT 'data\_change' | data\_change / operate / login / exception / event / open\_api |
| module / action / target\_type / target\_id | text | 业务操作维度（log\_operate 填充） |
| result | text | success / fail |
| ip / region | inet / text | 业务操作 IP 与归属地 |
| duration\_ms | integer | 耗时（毫秒） |
| source | varchar(20) DEFAULT 'trigger' | trigger / manual / rpc / business |
| description | text | 业务描述 |

索引（065）：idx\_audit\_created(created\_at)、idx\_audit\_logtype(log\_type, created\_at DESC)、idx\_audit\_operation(operation)、idx\_audit\_tenant(tenant\_id)、idx\_audit\_user(user\_id)。

### 2.4 API 暴露（api\_v1\_public）

| 对象 | 说明 |
| --- | --- |
| api\_v1\_public.audit\_log | 只读视图：id, table\_name, operation, old\_data, new\_data, user\_id, tenant\_id, created\_at |
| api\_v1\_public.v\_audit\_log\_detail | 含 username、tenant\_name（LEFT JOIN users 镜像 / tenants） |
| api\_v1\_public.v\_audit\_log\_timeline | 按天聚合：log\_date, table\_name, operation, change\_count, unique\_users |
| api\_v1\_public.search\_audit\_log(p\_query, p\_table\_name, p\_operation, p\_start\_date, p\_end\_date, p\_limit, p\_offset) | 搜索（INVOKER + RLS；LIMIT 上限 100）；源码文件为 rpc\_search\_audit\_log.sql |
| api\_v1\_public.get\_audit\_log\_timeline(p\_start\_date, p\_end\_date) | 时间线（默认近 7 天） |

查询示例（经 APISIX，token 为 Logto access\_token）：

```bash
# 最近 20 条审计（经网关）
curl -s 'http://localhost:9080/api/v1/public/rpc/search_audit_log' \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_limit":20}'

# 按表名模糊 + 时间范围
curl -s 'http://localhost:9080/api/v1/public/rpc/search_audit_log' \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_table_name":"department","p_start_date":"2026-08-01T00:00:00Z"}'
```

## 3. login\_log 与登录日志查询

### 3.1 表结构（065）

id bigserial、tenant\_id text（NULL = 登录前阶段）、user\_id text（无 FK：用户可能尚未镜像落库）、username、login\_type（password/social/sso/unknown）、result（success/failed）、fail\_reason、ip inet、user\_agent、region、logto\_event、created\_at。

*   写入：Logto PostSignIn webhook → api\_v1\_public.webhook\_logto → sync\_login\_log\_write(payload jsonb)（SECURITY DEFINER）。函数从 payload 提取 userId/userIp/userAgent/createdAt/identities，username 查 users 镜像，region 用 ip2region() 计算；任何异常被吞掉（独立容错，不阻断 webhook 处理）。
*   索引：idx\_login\_log\_created(created\_at DESC)、idx\_login\_log\_user(user\_id, created\_at DESC)。

### 3.2 查询

| 对象 | 说明 |
| --- | --- |
| api\_v1\_public.login\_log | 只读视图（含 fail\_reason 等全列） |
| api\_v1\_public.v\_login\_log | 含 geo\_locate() 实时归属（region\_snapshot / region\_live / 经纬度 / timezone） |
| api\_v1\_public.rpc\_search\_login\_logs(p\_user\_id, p\_result, p\_from, p\_to, p\_limit, p\_offset, p\_login\_type, p\_region) | 分页搜索；**需权限点 public:login-log:list**（否则 42501）；非超管仅能查本租户成员（user\_tenants 关联）；LIMIT 上限 100 |

```bash
curl -s 'http://localhost:9080/api/v1/public/rpc/rpc_search_login_logs' \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"p_result":"success","p_limit":20,"p_offset":0}'
```

## 4. 操作日志（log\_operate）

log\_operate(p\_module, p\_action, p\_target\_type, p\_target\_id, p\_result, p\_detail)（SECURITY DEFINER）向 audit\_log 写一行 log\_type='operate'，user\_id/tenant\_id 取自 JWT 上下文。当前调用点：

| 调用方 | 场景 |
| --- | --- |
| api\_v1\_public.update\_config() | 配置修改（public:config:write 门槛通过后） |
| api\_v1\_public.import\_csv() | CSV 导入（成功/失败均记，detail 含 total/inserted/errors） |
| api\_v1\_public.rpc\_replay\_webhook\_event() | webhook 事件重放（detail 含 event/replay 结果） |

## 5. cron 任务与执行记录

*   pg\_cron 扩展由 Pigsty 集群级管理（infra/pigsty.yml 扩展列表含 pg\_cron）。
*   public.cron\_job\_log（id bigserial、job\_name、execution\_time、result jsonb、duration\_ms）记录任务执行结果；api\_v1\_public.cron\_job\_log 为只读视图（id, job\_name, execution\_time, result, duration\_ms）。
*   查询 RPC（**仅超管**，SECURITY DEFINER）：

| RPC | 数据源 | 说明 |
| --- | --- | --- |
| api\_v1\_public.rpc\_list\_cron\_jobs() | cron.job | 任务定义：jobid, jobname, schedule, command, nodename, nodeport, database, username, active |
| api\_v1\_public.rpc\_list\_cron\_job\_runs(p\_limit int DEFAULT 100) | cron.job\_run\_details | 执行记录：runid, jobid, status, return\_message, start\_time, end\_time；LIMIT 上限 1000 |

```bash
curl -s 'http://localhost:9080/api/v1/public/rpc/rpc_list_cron_jobs' -H "Authorization: Bearer $TOKEN"
curl -s 'http://localhost:9080/api/v1/public/rpc/rpc_list_cron_job_runs' -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"p_limit":20}'
```

## 6. webhook 事件日志（同步链路可观测）

public.webhook\_event\_log（id uuidv7、hook\_id、event、logto\_created、payload jsonb、result、error、created\_at；**注释约定保留 90 天**）：

*   result 取值：received（已落库未处理完）/ success / error（同步失败，error 列存 SQLERRM）/ ignored（未知事件）。
*   相关 RPC（均仅超管）：rpc\_list\_webhook\_events(p\_result, p\_limit≤100, p\_offset)、rpc\_replay\_webhook\_event(p\_event\_id uuid)（重放 payload 调 webhook\_logto 并记 log\_operate）。

## 7. 日志保留与清理策略

| 日志 | 现状 | 建议 |
| --- | --- | --- |
| audit\_log | 无自动清理/分区（B7 未落地）；全库增长最快 | 按月分区或归档；保留 N 月后删除；查询走索引（created\_at/log\_type/tenant/user） |
| login\_log | 表注释明确「业务端保留长期记录」 | 与审计合规要求对齐后设定保留期（如 1-3 年），超期归档到对象存储 |
| webhook\_event\_log | 注释约定保留 90 天 | 用 pg\_cron 定期 DELETE 超期行（需先确认无待重放事件） |
| cron\_job\_log | 无清理 | 保留最近 N 条（rpc 查询已有 LIMIT 上限） |

> ⚠️ 以上清理均**未在代码中实现**（当前仓库无清理任务），属于运维侧待办（TODO）。

## 8. 对接外部日志系统的建议

1.  **只读导出**：创建最小只读账号，直接 SELECT api\_v1\_public.audit\_log / login\_log（RLS 已隔离租户；建议只给超管）。
2.  **定时导出归档**：pg\_cron + pg\_dump 单表（--table=public.audit\_log --data-only）或 COPY TO CSV，落对象存储（S3/OSS），审计日志原始 JSON 保留在 old\_data/new\_data 中。
3.  **流式对接**：若需实时，可基于表上的触发器把变更写入 pg\_net 回调（pg\_net 已装，注意 SSRF 风险面：net schema 已 REVOKE 给 authenticated，调用必须经 SECURITY DEFINER 封装）或外部 WAL 捕获工具。
4.  **告警联动**：webhook\_event\_log.result='error' 与 login\_log 失败次数可在 Grafana/Pigsty 监控上做指标（Grafana 已由 Pigsty 提供，端口 3000）。

> 参考：[安全设计](08-运维-security) · [RPC 参考](06-API参考-rpc-reference) · [Logto Webhook](06-API参考-logto-webhook) · [迁移指南](05-开发指南-migrations) · [审计字段模板参考](05-开发指南-audit-fields-reference) · [生产问题排查](08-运维-production-troubleshooting)
