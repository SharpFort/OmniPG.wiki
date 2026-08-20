# 审计接口与字段模板完整参考（v4.5 模板 TEXT 化 + 镜像表原则版）

> **定位：** 本文档是 v4 文档的整理版——整合决策树、10 个接口字段定义、函数说明，作为开发时的完整参考。
> **来源：** 基于 `02-数据库建模-Schema触发器与核心逻辑-v4.md` 整理，修复 P0/P1/P2 问题。
> **代码文件：** 函数位于 `db/src/public/functions/`（`update_updated_at.sql` / `audit_user_fields.sql` / `audit_deletion_user.sql` / `audit_created_at.sql` / `is_uuid_v7.sql`）；触发器模板位于 `db/src/public/triggers/`。

***

## 0. 审计字段相关函数总览

| # | 函数名 | 触发时机 | 功能 | 必需性 |
|:---:|:---|:---|:---|:---:|
| 1 | `update_updated_at()` | BEFORE UPDATE | 自动设置 `updated_at = now()` | ⭐ 必需（有 updated\_at 的表） |
| 2 | `audit_user_fields()` | BEFORE INSERT/UPDATE | 自动填充 `created_by` / `updated_by` | 可选（推荐） |
| 3 | `audit_deletion_user()` | BEFORE UPDATE | 软删除时自动填充 `deleted_by` | 可选（推荐） |
| 4 | `audit_created_at()` | BEFORE INSERT/UPDATE | 强制保护 `created_at` 不可篡改 | 可选（推荐） |
| 5 | `is_uuid_v7()` | - | 验证 UUID 是否为 v7 版本 | 可选（按需启用） |

### 0.1 函数详细说明

#### 函数 1：`update_updated_at()`

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

| 项目 | 说明 |
|:---|:---|
| **触发时机** | BEFORE UPDATE |
| **功能** | 每次 UPDATE 时自动将 `updated_at` 设为当前时间 |
| **必需性** | 所有包含 `updated_at` 字段的表必须绑定 |
| **绑定示例** | `CREATE TRIGGER trg_department_updated_at BEFORE UPDATE ON department FOR EACH ROW EXECUTE FUNCTION update_updated_at();` |
| **注意** | 应用层不应手动设置 `updated_at`，由触发器统一维护 |

***

#### 函数 2：`audit_user_fields()`

```sql
CREATE OR REPLACE FUNCTION audit_user_fields()
RETURNS TRIGGER AS $$
BEGIN
    IF (TG_OP = 'INSERT') THEN
        NEW.created_by := current_user_id();  -- 无 JWT 上下文时返回 NULL
    ELSIF (TG_OP = 'UPDATE') THEN
        NEW.updated_by := current_user_id();
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

| 项目 | 说明 |
|:---|:---|
| **触发时机** | BEFORE INSERT / UPDATE |
| **功能** | INSERT 时自动填充 `created_by`，UPDATE 时自动填充 `updated_by` |
| **必需性** | 可选（推荐，避免应用层遗漏） |
| **NULL 处理** | 无 JWT 上下文时 `current_user_id()` 返回 NULL，`_by` 自动置 NULL |
| **NULL 语义** | `_by` 为 NULL = 系统/同步/匿名操作；查询用 `IS NULL`，聚合 COUNT 自动忽略 NULL |
| **绑定示例** | `CREATE TRIGGER trg_department_audit_user BEFORE INSERT OR UPDATE ON department FOR EACH ROW EXECUTE FUNCTION audit_user_fields();` |

***

#### 函数 3：`audit_deletion_user()`

```sql
CREATE OR REPLACE FUNCTION audit_deletion_user()
RETURNS TRIGGER AS $$
BEGIN
    IF (OLD.deleted_at IS NULL AND NEW.deleted_at IS NOT NULL) THEN
        NEW.deleted_by := current_user_id();  -- 无 JWT 上下文时返回 NULL
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

| 项目 | 说明 |
|:---|:---|
| **触发时机** | BEFORE UPDATE |
| **功能** | 仅当 `deleted_at` 从 NULL 变为非 NULL 时，自动填充 `deleted_by` |
| **必需性** | 可选（推荐，追踪谁执行了软删除） |
| **不触发场景** | 恢复软删除（NOT NULL → NULL）时不触发，需手动清除 `deleted_by` |
| **绑定示例** | `CREATE TRIGGER trg_department_audit_deletion BEFORE UPDATE ON department FOR EACH ROW EXECUTE FUNCTION audit_deletion_user();` |

***

#### 函数 4：`audit_created_at()`

```sql
CREATE OR REPLACE FUNCTION audit_created_at()
RETURNS TRIGGER AS $$
BEGIN
    IF (TG_OP = 'INSERT') THEN
        NEW.created_at := now();
    ELSIF (TG_OP = 'UPDATE') THEN
        NEW.created_at := OLD.created_at;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

| 项目 | 说明 |
|:---|:---|
| **触发时机** | BEFORE INSERT / UPDATE |
| **功能** | INSERT 时强制覆盖为 `now()`，UPDATE 时强制恢复为旧值 |
| **必需性** | 可选（推荐，作为最后一道防线） |
| **防护目标** | 防止应用层恶意或错误修改 `created_at` |
| **绑定示例** | `CREATE TRIGGER trg_department_audit_created_at BEFORE INSERT OR UPDATE ON department FOR EACH ROW EXECUTE FUNCTION audit_created_at();` |

***

#### 函数 5：`is_uuid_v7()`

```sql
CREATE OR REPLACE FUNCTION is_uuid_v7(p_uuid uuid)
RETURNS boolean AS $$
BEGIN
    RETURN p_uuid ~ '^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$';
END;
$$ LANGUAGE plpgsql IMMUTABLE STRICT PARALLEL SAFE;
```

| 项目 | 说明 |
|:---|:---|
| **触发时机** | 无（纯函数，用于 CHECK 约束或查询） |
| **功能** | 验证 UUID 是否为 v7 版本（时间有序 UUID） |
| **必需性** | 可选（按需启用） |
| **UUID v7 结构** | `xxxxxxxx-xxxx-7xx-xxxx-xxxxxxxxxxxx`（版本位=7，变体位=8/9/a/b） |
| **使用场景** | CHECK 约束、数据质量检查、查询验证 |
| **约束示例** | `CHECK (is_uuid_v7(id))`（业务表主键；`_by` 为 text 不适用） |
| **查询示例** | `SELECT * FROM department WHERE NOT is_uuid_v7(id);` |

***

## 1. `id` 字段 UUID v7 约束策略（业务表）

> **类型体系三分层（务必区分，v4.6 显式化）：** `id` 与 `_by` 是两个正交维度，类型互不影响：
>
> | 字段 | 业务表 | IdP 镜像表（users/tenants/role/organization\_role） | 日志表（login\_log/cron\_job\_log） |
> |:---|:---|:---|:---|
> | `id` | **UUID v7**（`uuidv7()` 默认值，本策略适用） | **TEXT**（Logto nanoid，21 位，同步而来，本策略不适用） | BIGINT（BIGSERIAL 历史遗留） |
> | `_by` | **TEXT**（Logto 用户 id，指向镜像表 `users.id`；NULL=系统/同步操作） | 无（镜像表不套用审计模板，061 已移除） | 无 |
>
> `_by` 的 TEXT 化只改变"谁操作的"这一语义（其值必须与 Logto 用户 id 类型一致才可引用），
> **不影响也不改变任何 `id` 列**——业务表主键始终是 UUID v7。

> **类型基准（v4.5）：** `_by` 字段为 **TEXT**（Logto 用户 id，21 位 nanoid），不适用 UUID v7 校验；
> UUID v7 策略仅针对业务表主键 `id`（默认值 `uuidv7()` 生成）。镜像表 `id` 为 Logto 同步的
> nanoid 字符串（text），同样不适用本策略。

### 1.1 策略选择

| 方案 | 优点 | 缺点 | 适用场景 |
|:---|:---|:---|:---|
| **A. 不约束** | 灵活、零开销 | 无法保证数据质量 | 快速迭代、信任应用层（`uuidv7()` 默认值已保证） |
| **B. 强制 CHECK** | 数据库层保证质量 | 限制边缘场景（如历史数据迁移） | 严格合规要求 |
| **C. 可选约束** | 按需启用 | 需要用户了解选项 | **推荐（默认）** |

### 1.2 推荐方案：可选约束

主键默认由 `uuidv7()` 生成，CHECK 作为最后防线，按需启用：

```sql
    -- 主键：UUID v7（时间有序）
    id UUID PRIMARY KEY DEFAULT uuidv7(),  -- 可选: CHECK (is_uuid_v7(id))
```

如需严格验证，请取消注释 CHECK，或建表后通过 ALTER TABLE 添加：

```sql
ALTER TABLE <表名> ADD CONSTRAINT chk_<表名>_id_uuid7
    CHECK (is_uuid_v7(id));
```

### 1.3 约束规则

*   **业务表**：`id` 为 UUID v7（`uuidv7()` 默认值），CHECK 仅作最后防线
*   **镜像表**：`id` 为 Logto nanoid（text），不适用本策略
*   **历史数据兼容**：已存在的历史数据不受影响（仅新增/修改时触发约束）

***

## 2. 模板选择决策树

    新建数据库对象需要审计字段吗？
    │
    ├── 系统级表（cron_job_log）
    │   └── ❌ 不需要审计字段
    │       原因：系统任务写入，无用户上下文，审计无意义
    │       注：sys_secret / sys_token_blacklist / sys_user_session 已移除
    │          （密钥与令牌黑名单、会话交由 IdP 管理，不再自建表）
    │
    ├── 审计日志表（audit_log）
    │   └── ❌ 不需要审计字段
    │       原因：审计日志本身记录变更，无需再审计
    │       治理：业务角色禁 UPDATE/DELETE（追加保护）+ 分区/归档策略
    │
    ├── 静态参考数据表（ip_geolite2_* / ip_region_v4）
    │   └── ❌ 不需要审计字段
    │       原因：外部数据源导入，审计在数据源/导入流程
    │
    ├── IdP 镜像/同步表（users / tenants / role / organization_role / user_tenants）
    │   └── ❌ 不套用本项目审计模板——完全以 Logto 同步数据为准：
    │       仅保留 created_at（Logto createdAt）+ logto_updated_at / joined_at 同步元数据；
    │       无 _by（写入者是 webhook，无用户语义）、无软删（Logto 删除 = 行删除）
    │
    ├── 配置/字典表（app_config / dict_type / dict_data 等）
    │   └── ✅ 推荐：模板 6（IAuditedObject）
    │       原因：配置/字典变更安全敏感，需可追溯修改者（谁改了什么配置）
    │
    ├── 关联表（M:N 关系表，如 user_role / iam_role_menu / user_position / iam_role_data_scope）
    │   └── ⚠️ 推荐：模板 1（IHasCreationTime）或 模板 3（ICreationAuditedObject）
    │       原因：关联表通常只需知道"何时创建"，无需修改/删除审计
    │       实现：复合主键、硬删不软删、无 updated_at 触发器
    │
    ├── 日志/事件表（login_log / webhook_event_log）
    │   └── ⚠️ 推荐：模板 1（IHasCreationTime）
    │       原因：只追加、不修改，无需软删除
    │       防护：业务角色 REVOKE UPDATE/DELETE，写入走 SECURITY DEFINER 函数
    │
    ├── 视图（VIEW）
    │   └── ❌ 不需要审计字段
    │       原因：视图是虚拟表，审计字段应在基表中
    │
    ├── 核心业务表（department / position / user_profile 等）
    │   └── ✅ 推荐：模板 10（IFullAuditedObject）⭐⭐
    │       原因：完整生命周期追踪（创建+修改+删除）
    │       注意：软删 + 唯一约束必须用部分唯一索引（WHERE deleted_at IS NULL）
    │
    └── 只读/缓存表（如物化视图、缓存表）
        └── ❌ 不需要审计字段
            原因：数据从其他表同步，审计应在源表

***

> **软删 vs 硬删判定原则（模板 10 与 6 的分界）：** ① 权限/安全目录（iam\_menu、role）必须硬删——软删存在查询遗忘 `deleted_at` 过滤导致权限"复活"的 fail-open 风险；② 被存活业务行 FK 引用的实体（department、position 等）必须软删保引用完整性；③ 删除事件本身已由 `trg_audit_*` 触发器全量写入 audit\_log（DELETE 的 old\_data 落库），硬删不丢审计。
>
> **时间戳默认值提示：** 审计字段（created\_at/updated\_at）用 `now()`（事务开始时间，行业惯例）；日志表如需精确到每行写入时刻可用 `clock_timestamp()`。

***

## 3. ABP 审计接口完整映射表（10 个接口）

| # | C# 接口名 | 继承关系 | 定义的性质（Properties） | PostgreSQL 字段数 | 适用场景 |
|:---:|:---|:---|:---|:---:|:---|
| 1 | `IHasCreationTime` | - | `CreationTime` | **1** | 仅需知道创建时间 |
| 2 | `IMayHaveCreator` | - | `CreatorId` | **1** | 仅需知道创建者 |
| 3 | `ICreationAuditedObject` | 1 + 2 | `CreationTime`, `CreatorId` | **2** | 创建审计 |
| 4 | `IHasModificationTime` | - | `LastModificationTime` | **1** | 仅需知道修改时间 |
| 5 | `IModificationAuditedObject` | 4 | `LastModificationTime`, `LastModifierId` | **2** | 修改审计 |
| 6 | `IAuditedObject` | 3 + 5 | `CreationTime`, `CreatorId`, `LastModificationTime`, `LastModifierId` | **4** | 创建+修改审计 |
| 7 | `ISoftDelete` | - | `IsDeleted` | **1** | 仅软删除 |
| 8 | `IHasDeletionTime` | 7 | `IsDeleted`, `DeletionTime` | **2** | 软删除+时间 |
| 9 | `IDeletionAuditedObject` | 8 | `IsDeleted`, `DeletionTime`, `DeleterId` | **3** | 删除审计 |
| 10 | `IFullAuditedObject` | 6 + 9 | `CreationTime`, `CreatorId`, `LastModificationTime`, `LastModifierId`, `IsDeleted`, `DeletionTime`, `DeleterId` | **7** | 完整审计 ⭐ |

***

## 4. 10 个接口各自的 PostgreSQL 字段定义

> **使用说明：** 建表时按需复制对应模板的字段代码块。
> **类型说明（v4.5）：** `_by` 字段为 **TEXT**（Logto 用户 id）；UUID v7 约束仅用于主键 `id`，见 §1。

***

### 接口 1：`IHasCreationTime`

**性质：** `CreationTime`
**PostgreSQL 字段：** `created_at`

```sql
    -- ============================================================
    -- 【模板 1】接口 IHasCreationTime
    -- 性质：CreationTime
    -- 适用：仅需记录创建时间，如日志表、配置表
    -- ============================================================

    -- 审计字段：创建时间（由数据库默认值填充，应用层不应修改）
    -- 如需强制保护，请绑定 audit_created_at() 触发器
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
```

***

### 接口 2：`IMayHaveCreator`

**性质：** `CreatorId`
**PostgreSQL 字段：** `created_by`

```sql
    -- ============================================================
    -- 【模板 2】接口 IMayHaveCreator
    -- 性质：CreatorId
    -- 适用：仅需知道创建者，如自动采集的数据
    -- ============================================================

    -- 审计字段：创建者用户 ID（TEXT = Logto 用户 id；NULL 表示系统/同步/匿名创建）
    -- 注意：不强制外键约束——镜像表用户会随 Logto 物理删除，FK 会破坏审计留痕
    created_by TEXT,
```

***

### 接口 3：`ICreationAuditedObject`

**性质：** `CreationTime`, `CreatorId`（继承 1 + 2）
**PostgreSQL 字段：** `created_at`, `created_by`

```sql
    -- ============================================================
    -- 【模板 3】接口 ICreationAuditedObject
    -- 性质：CreationTime, CreatorId
    -- 适用：需要完整创建审计的实体
    -- ============================================================

    -- 审计字段：创建者 + 创建时间
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by TEXT,  -- Logto 用户 id（NULL=系统/同步创建）
```

***

### 接口 4：`IHasModificationTime`

**性质：** `LastModificationTime`
**PostgreSQL 字段：** `updated_at`

```sql
    -- ============================================================
    -- 【模板 4】接口 IHasModificationTime
    -- 性质：LastModificationTime
    -- 适用：仅需记录最后修改时间，如无需追踪修改者的实体
    -- ============================================================

    -- 审计字段：最后修改时间（由 update_updated_at() 触发器自动维护，应用层不应修改）
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
```

***

### 接口 5：`IModificationAuditedObject`

**性质：** `LastModificationTime`, `LastModifierId`（继承 4 + 新增）
**PostgreSQL 字段：** `updated_at`, `updated_by`

```sql
    -- ============================================================
    -- 【模板 5】接口 IModificationAuditedObject
    -- 性质：LastModificationTime, LastModifierId
    -- 适用：需要完整修改审计的实体（不关心创建信息）
    -- ============================================================

    -- 审计字段：最后修改时间 + 最后修改者
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by TEXT,  -- Logto 用户 id（NULL=系统/同步修改）
    -- 注释：updated_at 由 update_updated_at() 触发器自动维护
    -- 注释：updated_by 由应用层或 audit_user_fields() 触发器填充
```

***

### 接口 6：`IAuditedObject` ⭐

**性质：** `CreationTime`, `CreatorId`, `LastModificationTime`, `LastModifierId`（继承 3 + 5）
**PostgreSQL 字段：** `created_at`, `created_by`, `updated_at`, `updated_by`

```sql
    -- ============================================================
    -- 【模板 6】接口 IAuditedObject（推荐：创建+修改审计）
    -- 性质：CreationTime, CreatorId, LastModificationTime, LastModifierId
    -- 适用：需要完整生命周期追踪（创建+修改），但不需要软删除的实体
    -- ============================================================

    -- 审计字段：创建 + 修改
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by TEXT,  -- Logto 用户 id（NULL=系统/同步创建）
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by TEXT,  -- Logto 用户 id（NULL=系统/同步修改）
    -- 注释：updated_at 由 update_updated_at() 触发器自动维护
    -- 注释：updated_by 由应用层或 audit_user_fields() 触发器填充
```

***

### 接口 7：`ISoftDelete`

**性质：** `IsDeleted`（BOOLEAN，true/false）
**PostgreSQL 字段：** `deleted_at`（TIMESTAMPTZ 等价替代）

```sql
    -- ============================================================
    -- 【模板 7】接口 ISoftDelete
    -- 性质：IsDeleted (BOOLEAN true/false)
    -- PostgreSQL 实现：deleted_at TIMESTAMPTZ（NULL=未删除, NOT NULL=已删除）
    -- 适用：仅需软删除能力的实体（不关心删除者和删除时间）
    -- ============================================================

    -- 审计字段：软删除标记
    deleted_at TIMESTAMPTZ,
    -- 注释：NULL = 未删除，有值 = 已软删除（删除时间）
    -- 注释：等效于 ABP 的 IsDeleted（deleted_at IS NOT NULL = true）
```

***

### 接口 8：`IHasDeletionTime`

**性质：** `IsDeleted`, `DeletionTime`（继承 7 + 新增）
**PostgreSQL 字段：** `deleted_at`

```sql
    -- ============================================================
    -- 【模板 8】接口 IHasDeletionTime
    -- 性质：IsDeleted, DeletionTime
    -- PostgreSQL 实现：deleted_at TIMESTAMPTZ（取代表示）
    -- 适用：需要软删除+删除时间，但不需要删除者的实体
    -- ============================================================

    -- 审计字段：软删除 + 删除时间
    deleted_at TIMESTAMPTZ,
    -- 注释：NULL = 未删除，有值 = 已软删除（记录删除时间）
    -- 注释：deleted_at 同时承载 IsDeleted 和 DeletionTime 两个语义
```

***

### 接口 9：`IDeletionAuditedObject`

**性质：** `IsDeleted`, `DeletionTime`, `DeleterId`（继承 8 + 新增）
**PostgreSQL 字段：** `deleted_at`, `deleted_by`

```sql
    -- ============================================================
    -- 【模板 9】接口 IDeletionAuditedObject
    -- 性质：IsDeleted, DeletionTime, DeleterId
    -- PostgreSQL 实现：deleted_at TIMESTAMPTZ, deleted_by TEXT
    -- 适用：需要完整删除审计的实体（删除标记+时间+删除者）
    -- ============================================================

    -- 审计字段：完整删除审计
    deleted_at TIMESTAMPTZ,
    deleted_by TEXT,  -- Logto 用户 id（NULL=系统/同步删除）
    -- 注释：deleted_at = 删除时间（NULL=未删除）
    -- 注释：deleted_by = 执行删除操作的用户 ID
    -- 注释：deleted_by 由应用层或 audit_deletion_user() 触发器填充
```

***

### 接口 10：`IFullAuditedObject` ⭐⭐

**性质：** `CreationTime`, `CreatorId`, `LastModificationTime`, `LastModifierId`, `IsDeleted`, `DeletionTime`, `DeleterId`（继承 6 + 9）
**PostgreSQL 字段：** `created_at`, `created_by`, `updated_at`, `updated_by`, `deleted_at`, `deleted_by`

```sql
    -- ============================================================
    -- 【模板 10】接口 IFullAuditedObject（推荐：完整审计）
    -- 性质：CreationTime, CreatorId, LastModificationTime, LastModifierId,
    --        IsDeleted, DeletionTime, DeleterId
    -- PostgreSQL 实现：6 个字段（deleted_at 取代表示 IsDeleted + DeletionTime）
    -- 适用：核心业务实体，需要完整生命周期追踪（创建+修改+删除）
    -- ============================================================

    -- 审计字段：完整审计（创建 + 修改 + 软删除）
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by TEXT,  -- Logto 用户 id（NULL=系统/同步创建）
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by TEXT,  -- Logto 用户 id（NULL=系统/同步修改）
    deleted_at TIMESTAMPTZ,
    deleted_by TEXT,  -- Logto 用户 id（NULL=系统/同步删除）
    -- 注释：created_at = 创建时间，不可变
    -- 注释：created_by = 创建者（NULL=系统创建）
    -- 注释：updated_at = 最后修改时间（触发器自动维护）
    -- 注释：updated_by = 最后修改者（应用层/触发器填充）
    -- 注释：deleted_at = 软删除时间（NULL=未删除）
    -- 注释：deleted_by = 删除者（应用层/触发器填充）
```

***

## 5. 字段类型对照总表

| ABP 性质 | ABP 类型 | PostgreSQL 列名 | PostgreSQL 类型 | 默认值 | 约束 |
|:---|:---|:---|:---|:---|:---|
| `CreationTime` | `DateTime` | `created_at` | `TIMESTAMPTZ` | `now()` | NOT NULL |
| `CreatorId` | `string?` | `created_by` | `TEXT` | NULL | Logto 用户 id（21 位 nanoid，不强制外键） |
| `LastModificationTime` | `DateTime?` | `updated_at` | `TIMESTAMPTZ` | `now()` | NOT NULL |
| `LastModifierId` | `string?` | `updated_by` | `TEXT` | NULL | Logto 用户 id（不强制外键） |
| `IsDeleted` | `bool` | `deleted_at` | `TIMESTAMPTZ` | NULL | - |
| `DeletionTime` | `DateTime?` | `deleted_at` | `TIMESTAMPTZ` | NULL | - |
| `DeleterId` | `string?` | `deleted_by` | `TEXT` | NULL | Logto 用户 id（不强制外键） |

> **注：** `deleted_at` 同时承载 `IsDeleted` 和 `DeletionTime` 两个语义；`_by` 为 Logto 用户 id（text）。镜像表不套用本对照表（见 §2 决策树）。

***

## 6. 触发器绑定（配合审计字段）

### 6.0 先分清两条审计链路（生产主链路 vs 字段自动填充）

| 链路 | 触发器 | 落点 | 用途 |
|:---|:---|:---|:---|
| **变更日志审计（生产主链路）** | `trg_audit_<表名>` → `audit_trigger_func('tenant_aware')` | `write_audit_log` → `audit_log`（old\_data/new\_data 全量 JSON） | 谁在何时改了什么——INSERT/UPDATE/DELETE 全覆盖 |
| **字段自动填充（可选辅助）** | §6.1-6.4：`update_updated_at()` / `audit_user_fields()` / `audit_deletion_user()` / `audit_created_at()` | 行内 `updated_at` / `_by` / `created_at` 字段 | 维护行内审计字段供查询/过滤，不落日志 |

现库业务表（department / dict\_data / dict\_type / iam\_menu / iam\_role\_menu / position / user\_position / user\_profile / app\_config）均挂 `trg_audit_*`（变更日志链路）；§6.1-6.4 的字段填充触发器按需追加绑定。镜像表不挂任何本项目审计触发器（见 §2 决策树）。

### 6.1 `updated_at` 自动维护（必需）

```sql
-- 每个使用 updated_at 的表都需要绑定此触发器
-- 函数 update_updated_at() 已在 Migration 001 中定义

CREATE TRIGGER trg_<表名>_updated_at
    BEFORE UPDATE ON <表名>
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### 6.2 `created_by` / `updated_by` 自动填充（可选，推荐）

```sql
-- 可选：通过触发器自动维护 created_by / updated_by
-- 注意：需要从 JWT claims 中获取当前用户 ID（current_user_id() 函数已定义）
-- 注意：无 JWT 上下文时（如系统任务），自动设为 NULL

CREATE TRIGGER trg_<表名>_audit_user
    BEFORE INSERT OR UPDATE ON <表名>
    FOR EACH ROW EXECUTE FUNCTION audit_user_fields();
```

### 6.3 `deleted_by` 自动填充（可选，推荐）

```sql
-- 可选：通过触发器自动维护 deleted_by
-- 注意：仅在 deleted_at 从 NULL 变为非 NULL 时触发

CREATE TRIGGER trg_<表名>_audit_deletion
    BEFORE UPDATE ON <表名>
    FOR EACH ROW EXECUTE FUNCTION audit_deletion_user();
```

### 6.4 `created_at` 强制保护（可选，推荐）

```sql
-- 可选：通过触发器强制保护 created_at
-- INSERT 时强制覆盖为 now()，UPDATE 时强制恢复为旧值

CREATE TRIGGER trg_<表名>_audit_created_at
    BEFORE INSERT OR UPDATE ON <表名>
    FOR EACH ROW EXECUTE FUNCTION audit_created_at();
```

### 6.5 主键 UUID v7 严格验证（可选，按需启用）

```sql
-- 可选：通过 CHECK 约束强制主键为 UUID v7
-- 默认值 uuidv7() 已保证，CHECK 仅作最后防线（_by 为 text，不适用 v7 校验）

ALTER TABLE <表名> ADD CONSTRAINT chk_<表名>_id_uuid7
    CHECK (is_uuid_v7(id));
```

***

## 7. 查询辅助

### 7.1 软删除过滤（必须）

```sql
-- 所有查询软删除表时，必须添加此条件
-- WHERE deleted_at IS NULL

-- 示例：
SELECT * FROM <表名> WHERE deleted_at IS NULL;
```

### 7.2 查询已删除数据

```sql
-- 查询已软删除的数据
SELECT * FROM <表名> WHERE deleted_at IS NOT NULL;
```

### 7.3 创建过滤视图（可选）

```sql
-- 为高频查询的表创建自动过滤软删除的视图
CREATE OR REPLACE VIEW <表名>_active AS
SELECT * FROM <表名> WHERE deleted_at IS NULL;

-- 使用：
SELECT * FROM <表名>_active;
```

### 7.4 数据质量检查（可选）

```sql
-- 检查业务表 id 中是否有非 UUID v7 的数据（逐表执行，示例为 department）
SELECT count(*) AS total,
       count(*) FILTER (WHERE NOT is_uuid_v7(id)) AS invalid_uuid7
FROM department;

-- 镜像表 id 为 Logto nanoid（text），不做 v7 校验
```

***

## 8. 现有表审计字段完整性分析（2026-08-15 实际状态）

| 表名 | 当前审计字段 | 对应 ABP 模板 | 完整度 | 建议 |
|:---|:---|:---|:---|:---|
| `app_config` | created\_at, updated\_at | 4（IHasModificationTime） | ✅ 合理 | 配置表无软删；如需追踪修改者建议升级模板 6 |
| `audit_log` | created\_at | 1（IHasCreationTime） | ✅ 合理 | 审计日志本身无需再审计；操作者由 user\_id 列承载（write\_audit\_log 写入）；062 已删死列 created\_by；建议追加保护（业务角色禁 UPDATE/DELETE） |
| `cron_job_log` | execution\_time | 无 | ✅ 合理 | 系统级日志（execution\_time 即时间戳语义） |
| `department` | created\_at, created\_by, updated\_at, updated\_by, deleted\_at, deleted\_by | 10（IFullAuditedObject） | ✅ 完整 | - |
| `dict_data` | created\_at, created\_by, updated\_at, updated\_by | 6（IAuditedObject） | ✅ 完整 | 字典数据无软删 |
| `dict_type` | created\_at, created\_by, updated\_at, updated\_by | 6（IAuditedObject） | ✅ 完整 | 字典类型无软删 |
| `iam_menu` | created\_at, created\_by, updated\_at, updated\_by | 6（IAuditedObject） | ✅ 合理 | 菜单硬删（无软删） |
| `iam_role_data_scope` | created\_at, created\_by | 3（ICreationAuditedObject） | ✅ 合理 | 关联表 |
| `iam_role_menu` | created\_at, created\_by | 3（ICreationAuditedObject） | ✅ 合理 | 关联表 |
| `ip_geolite2_blocks` / `ip_geolite2_city` / `ip_geolite2_locations` / `ip_region_v4` | 无 | 无 | ✅ 合理 | 静态参考数据（外部导入，审计在数据源） |
| `login_log` | created\_at | 1（IHasCreationTime） | ✅ 合理 | 日志表只追加、仅 SELECT 策略 |
| `organization_role` | created\_at, logto\_updated\_at | 镜像表专用（061 已清理） | ✅ 已收敛 | 同步水位承载修改语义；删除走 sync\_organization\_role\_delete 硬删 |
| `position` | created\_at, created\_by, updated\_at, updated\_by, deleted\_at, deleted\_by | 10（IFullAuditedObject） | ✅ 完整 | - |
| `role` | created\_at, logto\_updated\_at | 镜像表专用（061 已清理） | ✅ 已收敛 | 同步水位承载修改语义；删除走 sync\_role\_delete 硬删 |
| `tenants` | created\_at, logto\_updated\_at | 镜像表专用（061 已清理） | ✅ 已收敛 | 完全以 Logto 为准；sync\_tenant\_delete 硬删（方案 A：先解绑 user\_profile.tenant\_id） |
| `user_position` | created\_at, created\_by | 3（ICreationAuditedObject） | ✅ 合理 | 关联表 |
| `user_profile` | created\_at, created\_by, updated\_at, updated\_by, deleted\_at, deleted\_by | 10（IFullAuditedObject） | ✅ 完整 | - |
| `user_role` | created\_at | 1（IHasCreationTime） | ✅ 合理 | 关联表 |
| `user_tenants` | joined\_at | 无 | ✅ 合理 | 关联表（joined\_at 即创建时间语义） |
| `users` | created\_at, logto\_updated\_at | 镜像表专用（061 已清理） | ✅ 已收敛 | 完全以 Logto 为准：仅同步数据 + 同步水位；删除走 sync\_user\_delete 硬删（FK CASCADE） |
| `webhook_event_log` | created\_at | 1（IHasCreationTime） | ✅ 合理 | 事件日志只追加 |

> **已移除表（v3.1 之后不再存在）：** `sys_tenant`（退役，租户改由 `tenants` 镜像承载）、`sys_api`（API 权限点单表化并入 `iam_menu`）、`sys_user_session` / `sys_token_blacklist`（会话与令牌黑名单交由 IdP 管理）、`sys_secret`（JWKS 由 IdP 提供，不再在库中存密钥）。
> **拆分表：** `sys_user` 由 `users`（Logto 镜像）+ `user_profile`（业务档案）承载；`public.sys_user` 兼容视图已于 2026-08-20 移除，直接查 `public.users` / `api_v1_public.users`。
> **镜像表审计原则（2026-08-15 拍板，061 已落地）：** 镜像表完全以 Logto 同步数据为准，不套用本项目审计模板——仅保留 `created_at`（Logto createdAt）与 `logto_updated_at` / `joined_at` 同步元数据；`_by` 与软删字段已由迁移 061 移除；删除经 sync\_\*\_delete 硬删（Logto 删除 = 行删除）。users 镜像列集保持稳定：updated\_at 映射 logto\_updated\_at，deleted\_at/\_by 恒 NULL（原 sys\_user 兼容视图列集亦如此，视图已于 2026-08-20 移除）。

***

## 9. 使用示例：创建新表时引用模板

### 9.1 示例：创建 `article` 表（文章管理，使用模板 10）

```sql
CREATE TABLE article (
    -- 主键
    id UUID PRIMARY KEY DEFAULT uuidv7(),
    
    -- 业务字段
    title VARCHAR(200) NOT NULL,
    content TEXT,
    author_name VARCHAR(50),
    status VARCHAR(20) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
    tenant_id TEXT NOT NULL REFERENCES tenants(id) ON DELETE RESTRICT,  -- Logto 租户 nanoid
    
    -- 审计字段：模板 10（IFullAuditedObject）
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by TEXT,  -- Logto 用户 id
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by TEXT,  -- Logto 用户 id
    deleted_at TIMESTAMPTZ,
    deleted_by TEXT   -- Logto 用户 id
);

-- 索引（PostgreSQL 标准写法）
CREATE INDEX idx_article_tenant ON article(tenant_id);
CREATE INDEX idx_article_status ON article(status);

-- 绑定触发器
CREATE TRIGGER trg_article_updated_at
    BEFORE UPDATE ON article
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER trg_article_audit_user
    BEFORE INSERT OR UPDATE ON article
    FOR EACH ROW EXECUTE FUNCTION audit_user_fields();

CREATE TRIGGER trg_article_audit_deletion
    BEFORE UPDATE ON article
    FOR EACH ROW EXECUTE FUNCTION audit_deletion_user();

-- 可选：主键 UUID v7 严格验证
-- ALTER TABLE article ADD CONSTRAINT chk_article_id_uuid7
--     CHECK (is_uuid_v7(id));

-- 启用 RLS
ALTER TABLE article ENABLE ROW LEVEL SECURITY;

CREATE POLICY article_tenant_isolation ON article
AS RESTRICTIVE
USING (tenant_id = current_tenant_id())
WITH CHECK (tenant_id = current_tenant_id());

-- 注释
COMMENT ON TABLE article IS '文章管理表';
COMMENT ON COLUMN article.deleted_at IS '软删除时间，NULL=未删除';
```

### 9.2 示例：`login_log` 表（登录日志，使用模板 1）

```sql
CREATE TABLE login_log (
    -- 主键
    id BIGSERIAL PRIMARY KEY,
    
    -- 业务字段（与现库实际列一致）
    tenant_id TEXT,               -- Logto 租户 nanoid；NULL = 登录前阶段（认证失败等）
    user_id TEXT,                 -- Logto 用户 id（无 FK：用户可能尚未镜像落库）
    username TEXT,
    login_type TEXT NOT NULL,     -- password / social / sso 等
    result TEXT NOT NULL,         -- success / failed 等
    fail_reason TEXT,
    ip INET,
    user_agent TEXT,
    region TEXT,
    logto_event TEXT,             -- Logto 登录事件标识
    
    -- 审计字段：模板 1（IHasCreationTime）
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
    -- 注释：日志表只需记录创建时间，无需修改和软删除
);

-- 索引（与现库一致）
CREATE INDEX idx_login_log_created ON login_log(created_at DESC);
CREATE INDEX idx_login_log_user ON login_log(user_id, created_at DESC);

-- 日志表不需要 updated_at 触发器
-- RLS：仅 SELECT 策略（现库 login_log_read_policy），写入经 SECURITY DEFINER
-- 函数（sync_login_log_write），业务角色无直接 INSERT/UPDATE/DELETE
```

***

## 10. 总结

| 要点 | 说明 |
|:---|:---|
| **模板用途** | 不建表，仅作为字段参考片段 |
| **推荐模板** | 模板 10（IFullAuditedObject）—— 完整审计 |
| **核心字段** | `created_at`, `updated_at`, `deleted_at` + 可选 `_by` 字段 |
| **触发器** | `updated_at` 必须绑定 `update_updated_at()`；`_by` 字段推荐绑定 `audit_user_fields()` / `audit_deletion_user()` |
| **查询规范** | 所有业务查询必须加 `WHERE deleted_at IS NULL` |
| **外键策略** | `_by` 字段不强制外键约束（镜像表用户会物理删除，FK 会破坏审计留痕） |
| **NULL 语义** | `_by` 字段为 NULL 表示系统/同步/匿名操作 |
| **UUID v7 约束** | 可选约束（主键 `id`），通过 `is_uuid_v7()` 函数实现；`_by` 为 TEXT（Logto 用户 id）不适用 |
| **ISoftDelete 实现** | `deleted_at IS NOT NULL` 等价 `IsDeleted = true` |
| **IDataFilter 实现** | 通过 RLS 策略 + 手动过滤实现运行时软删除过滤 |

***

## 11. 修订日志

| 版本 | 日期 | 变更内容 |
|:---|:---|:---|
| v4.0 | 2026-07-21 | 初始版本：审计字段模板参考（基于 ABP.io Auditing Interfaces） |
| v4.1 | 2026-07-21 | 补充完整 10 个接口的独立模板、字段类型对照表、IDataFilter 说明 |
| v4.2 | 2026-07-27 | 整理版：修复 P0（循环外键）、P1（过时表格、冗余 Migration、MySQL 索引语法）、P2（注释不准确、全零 UUID）；新增决策树（含系统表/视图/关联表）；新增函数总览与详细说明；新增 `audit_created_at()` 函数 |
| v4.3 | 2026-07-27 | 新增 `is_uuid_v7()` 公共函数；新增 UUID v7 约束策略说明（可选约束方案）；更新模板文件添加可选 CHECK 约束注释；更新字段类型对照表；新增数据质量检查查询示例 |
| v4.4 | 2026-08-15 | 表名对齐现库：去除 sys\_ 前缀（§0.1 绑定示例、§2 决策树、§7.4、§8、§9）；§8 按库内实际状态重建（改名/拆分/移除/新增表全量更新）；§9.1 `article` 示例 tenant\_id 改 TEXT 对齐 Logto 租户 id；§9.2 重写为现库 `login_log` 真实列 |
| v4.5 | 2026-08-15 | `_by` 字段模板整体 TEXT 化（对齐 Logto 用户 id）：§0.1 函数体、§1 改为 id UUID v7 策略、§4/§5/§6.5/§9.1；§2 决策树按最佳实践重构（新增镜像表/静态参考数据分支、配置表升级推荐模板 6、软删/硬删判定原则）；镜像表审计原则（完全以 Logto 为准）写入 §2/§8；修复文档头代码路径（D1）与 §7.4 查询（D4）；§6 新增 6.0 生产审计链路对照（D2 闭环）、§2 补时间戳默认值提示（B8） |
| v4.6 | 2026-08-15 | 迁移 061 落地：镜像表审计字段物理移除（users/tenants 删 `_by`×3+deleted\_at+updated\_at；role/organization\_role 删 updated\_at），sync\_**delete 硬删化（方案 A）、sync**\_upsert 去 updated\_at；兼容视图 updated\_at 映射 logto\_updated\_at、deleted\_at/\_by 恒 NULL（列集稳定，前端零破坏）；§8 镜像行更新为实际状态 |
| v4.7 | 2026-08-15 | 迁移 062 追平：department 的 `_by`×3 uuid→text（对齐 Logto 用户 id，与其余业务表一致，存量全 NULL 零风险）；audit\_log.created\_by 死列删除（417 行全 NULL，操作者由 user\_id 承载）；§1 新增类型体系三分层对照表（id 与 \_by 正交） |
