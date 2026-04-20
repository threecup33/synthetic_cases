# CN节点WAL日志清理参数配置错误导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_size_for_xlog_prune` = `1MB`
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-04** → **OB-025**: CN节点上的`max_size_for_xlog_prune`参数被误设置为一个极小的值（如1MB），导致CN的WAL日志清理策略失效，即使WAL日志已成功同步到备库，也无法被及时清理，造成WAL目录空间持续累积。
- **OB-025** → **OB-024**: CN节点WAL目录（`pg_xlog`或`pg_wal`）下的日志文件无法被清理，持续占用磁盘空间，最终导致CN节点所在数据盘的磁盘使用率超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示集群中一个CN节点（cn1）的数据盘使用率已达到92%，超过90%的告警阈值。告警信息显示磁盘空间在近24小时内持续线性增长。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录cn1节点，首先检查数据目录下各子目录的磁盘占用情况，发现`/gaussdb/data/db1/pg_xlog`目录异常巨大，占用了绝大部分空间。随后检查数据库运行状态和WAL相关配置。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/db1/*
```

```sql
gsql -p 25308 -d postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name LIKE '%wal%' OR name LIKE '%xlog%' OR name LIKE '%archive%';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location());"
```

```sql
ls -lh /gaussdb/data/db1/pg_xlog/ | head -20
```

**关键发现**: 1. `/gaussdb/data/db1/pg_xlog`目录占用超过200GB，且目录中存在大量已归档（以`.done`结尾）和未归档的WAL日志文件，最早的日志文件可追溯到一周前。2. `pg_stat_archiver`视图显示`last_archived_time`正常，归档进程正在工作。3. 关键参数`max_size_for_xlog_prune`的值为`1MB`，这是一个极不合理的值。该参数用于控制触发WAL日志清理的目录大小阈值。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放)：`pg_stat_archiver`状态正常，`last_archived_time`为最近时间，排除归档阻塞。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收)：CN节点不承担主备复制中的主库角色，其WAL日志主要用于自身崩溃恢复和逻辑解码，清理机制与DN不同，且检查备库同步状态正常，排除此原因。

### 根因确认 [T+30m]

聚焦于`max_size_for_xlog_prune`参数。查阅GaussDB文档确认，该参数定义了当`pg_xlog`目录总大小超过此阈值时，系统会尝试清理已归档且不再需要的WAL日志。将其设置为1MB意味着清理机制几乎永远无法被触发，因为目录大小很容易就超过1MB。

**确认根因**: A4-RC-04
**证据**: 1. 通过`gs_guc reload`命令验证，该参数在`postgresql.conf`文件中的确被设置为`max_size_for_xlog_prune = 1MB`。2. 对比集群中其他CN节点，该参数值均为合理的`20GB`。3. 参数设置错误的时间点与磁盘空间开始异常增长的时间点吻合。确认根因为CN节点（cn1）的`max_size_for_xlog_prune`参数配置错误。

### 修复措施

动态修改参数并手动清理历史WAL日志。

**修复操作**:

- 1. 使用`gs_guc reload -Z coordinator -N cn1 -D /gaussdb/data/db1 -c 'max_size_for_xlog_prune=20GB'`命令在线修改参数，使WAL清理策略生效。
- 2. 参数生效后，系统自动清理了部分旧WAL日志，但为快速释放空间，在确认归档完整后，使用`pg_archivecleanup`命令手动清理了指定时间点之前的WAL日志文件。
- 3. 清理后磁盘使用率下降至65%，告警恢复。
- 4. 复盘配置变更记录，确认该错误配置源于一次批量参数调整时的误操作，并完善了配置变更审核流程。
