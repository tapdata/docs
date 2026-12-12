---
pdkId: polar-db-postgres
---
# PolarDB PostgreSQL
import Content from '../../reuse-content/_all-features.md';

<Content />

请遵循以下说明以确保在 Tapdata 中成功添加和使用 PolarDB PostgreSQL 数据库。

### 支持版本

PolarDB PostgreSQL 11

### 准备工作

#### 授权数据库账号（作为源）

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```

#### 授权数据库账号（作为源）

```sql
GRANT INSERT,UPDATE,DELETE,TRUNCATE ON ALL TABLES IN SCHEMA <schemaname> TO <username>;
```



:::tip

以上只是基本权限的设置，实际场景可能更加复杂。

:::

### 节点高级特性

在配置数据同步或转换任务时，将该数据源作为目标节点时支持配置 **清空表时级联**（默认关闭）：关闭时清空目标表执行不带 `CASCADE` 的 `TRUNCATE`，若目标表被其他表外键引用则会报错，避免误清空其他任务写入的子表；开启后执行 `TRUNCATE ... CASCADE`，会同时清空所有通过外键引用该表的子表，请谨慎开启。