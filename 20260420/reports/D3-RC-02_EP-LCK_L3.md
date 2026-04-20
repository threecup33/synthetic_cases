# 因表被误删引发的连锁反应：从查询报错到死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `2min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-02** → **OB-004**: 应用尝试访问一个已被删除的表，由于表不存在，相关查询无法正常执行，导致应用重试逻辑触发，并发起大量新的连接和查询请求，这些请求在等待表锁或处理其他逻辑时，整体响应时间被拉高。
- **OB-004** → **OB-005**: 应用层因响应时间升高而触发重试机制，导致同一业务逻辑（包含对已删除表的操作）被并发执行多次。这些并发会话在尝试访问不存在的表时，会因等待对象锁或内部元数据锁而长时间处于运行状态，但无法完成。
- **OB-005** → **OB-010**: 多个长时间运行的会话，在尝试对同一个不存在的表名执行DDL（如CREATE TABLE IF NOT EXISTS）或DML时，会在系统表（如pg_class）的元数据上产生锁竞争（如ShareUpdateExclusiveLock或AccessShareLock），形成锁等待链。
- **OB-010** → **OB-012**: 锁等待链中的会话因等待的锁资源（元数据锁）被其他长时间运行的事务持有而无法获取，等待时间逐渐累积，最终超过了数据库会话级别的lock_timeout参数设置（例如默认的2分钟），触发超时错误。
- **OB-012** → **OB-011**: 当锁等待超时（lock_timeout）触发时，等待会话会报错并尝试回滚。在GaussDB/openGauss中，如果多个会话因锁超时几乎同时回滚并释放锁，可能改变锁的持有顺序，在极端并发下，与仍在运行的其他事务形成循环等待条件，从而被死锁检测器捕获并记录死锁日志。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA使用gsql连接数据库，执行`\c dbname app_user`切换到应用账号，然后尝试手动执行应用报错的SQL语句。手动执行时，错误信息明确为`ERROR: relation "target_table" does not exist`，而非权限相关的`ERROR: permission denied for relation target_table`。同时，查询`pg_catalog.pg_roles`确认应用账号对schema拥有USAGE和CREATE权限，排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点pg_log目录下出现死锁日志条目。同时，应用侧反馈大量请求超时，错误日志中伴有`deadlock detected`和`relation \"target_table\" does not exist`等错误信息。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主节点，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-010, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM pg_catalog.pg_locks WHERE NOT granted ORDER BY pid;"
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -A 5 -B 5 'deadlock detected'
```

**关键发现**: 发现大量`active`状态的会话，其查询语句都涉及`target_table`，且存在锁等待（`wait_event_type`为`Lock`）。pg_locks显示多个会话在等待`relation`锁，但锁定的`relation` OID对应的表名在pg_class中查询不到。死锁日志详细描述了两个事务在获取`pg_class`的`ShareUpdateExclusiveLock`时形成循环等待。

**考虑的假设**: D3-RC-01, D3-RC-02
**排除的假设**: D3-RC-01 (排除原因见red_herrings部分)

### 根因确认 [T+20m]

深入分析表缺失原因。检查表的历史操作和数据库对象状态。

**执行的命令**:

```sql
gsql -d db1 -c "SELECT schemaname, tablename, tableowner FROM pg_catalog.pg_tables WHERE tablename = 'target_table';"
```

```sql
gsql -d db1 -c "SELECT oid, relname FROM pg_catalog.pg_class WHERE relname = 'target_table';"
```

```sql
gsql -d db1 -c "SELECT * FROM pg_catalog.pg_stat_operations WHERE objname = 'target_table' ORDER BY starttime DESC LIMIT 10;"
```

```sql
gsql -d db1 -c "SELECT schemaname, tablename, tableowner FROM pg_catalog.pg_tables WHERE tablename LIKE '%target_table%';"
```

**确认根因**: D3-RC-02
**证据**: 1. `pg_tables`和`pg_class`中均查询不到`target_table`，确认该表在物理上已被删除。2. 查询`pg_stat_operations`（需要开启审计），发现约在30分钟前有一条由`admin_user`执行的`DROP TABLE target_table CASCADE;`操作记录。3. 应用代码逻辑包含`CREATE TABLE IF NOT EXISTS target_table ...`和随后的DML操作。当表被删除后，第一个执行该逻辑的会话会成功建表，但建表操作本身会持有排他锁。与此同时，其他并发会话在`IF NOT EXISTS`检查时（需要AccessShareLock）或后续DML时，会因等待第一个会话的锁而阻塞，并因锁超时和重试机制，在极端情况下诱发了死锁检测器记录的死锁。

### 修复措施

1. 立即与应用团队确认，该表被误删除，且无近期备份可直接恢复。2. 为避免持续影响，在业务低峰期，协调应用暂时停止相关功能模块。3. 根据应用提供的表结构定义，使用gsql重新创建`target_table`表。4. 与应用团队一起修复代码逻辑，增加对关键表存在的预检查，并规范运维操作流程，避免未经审核的直接数据库操作。

**修复操作**:

- 协调应用侧停止向涉及`target_table`的功能发送流量。
- 使用gsql执行应用提供的CREATE TABLE语句重建表结构：`gsql -d db1 -f recreate_target_table.sql`。
- 通知应用团队重新启动相关服务模块。
- 审查并收紧生产环境数据库账号的DDL权限。
