# 应用日志配置错误导致磁盘满，引发数据库锁超时与归档失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `log_directory` = `/gaussdb/app/log/pg_log`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-05** → **OB-005**: 应用层日志配置错误，导致日志文件无限增长，最终占满磁盘。当数据库尝试写入新的日志条目时，由于磁盘空间不足，I/O操作被阻塞，表现为SQL语句长时间运行无进展。
- **OB-005** → **OB-010**: 长时间运行的SQL语句（如DDL或DML）会持有表级锁。当其他会话尝试访问被锁定的对象时，会进入等待状态，导致锁等待出现。
- **OB-010** → **OB-012**: 由于磁盘I/O被阻塞，持有锁的事务无法完成，导致锁等待时间不断累积，最终超过数据库配置的lock_timeout参数，触发语句超时错误。
- **OB-012** → **OB-037**: 归档进程（archiver）在尝试归档WAL日志时，也需要写入磁盘。由于磁盘已满，归档命令执行失败，并记录错误日志，进一步加剧了磁盘空间问题（因为错误日志也在写入）。
- **OB-037** → **OB-024**: 归档失败导致WAL日志无法被清理，同时应用日志和数据库错误日志持续写入，磁盘使用率持续攀升至100%，触发告警。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037, OB-024
- 排除证据: 通过检查 `pg_stat_archiver` 视图，发现 `last_failed_time` 和 `last_failed_wal` 字段为空，且 `archived_count` 持续增长，说明归档进程在磁盘满之前运行正常。磁盘空间告警后，`last_failed_time` 才出现时间戳，证明归档失败是磁盘满的结果，而非原因。同时，使用 `du -sh $GAUSSLOG/pg_log/` 命令发现应用日志目录占用异常巨大，远超WAL目录（`pg_xlog`）的大小。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点 `/gaussdb` 分区磁盘使用率超过95%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库空间使用情况，排除数据表膨胀或WAL堆积。

**观察到的现象**: OB-027, OB-037

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: `pg_database_size` 正常，WAL目录 (`pg_xlog`) 大小在预期范围内。但 `pg_stat_archiver` 显示最近一次归档失败，失败时间与磁盘告警时间接近。初步怀疑是归档失败导致WAL堆积（C3-RC-01）。

**考虑的假设**: C3-RC-01

### 排查过程 [T+15m]

进一步排查磁盘空间具体占用。发现应用日志目录异常巨大。同时，业务反馈部分关键交易超时。检查数据库活动会话。

**观察到的现象**: OB-005, OB-010, OB-012

**执行的命令**:

```sql
du -sh /gaussdb/* | sort -rh
```

```sql
du -sh /gaussdb/app/log/pg_log/*
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' AND now() - query_start > interval '30 seconds';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, wait_event FROM dbe_perf.locks WHERE NOT granted;"
```

**关键发现**: `/gaussdb/app/log/pg_log` 目录占用超过200GB，且内部有大量未轮转的 `.log` 文件。`dbe_perf.session` 显示多个长时间运行的DDL语句（如CREATE INDEX）。`dbe_perf.locks` 显示这些语句持有AccessExclusiveLock，其他查询在等待。锁等待时间已接近 `lock_timeout`。

**考虑的假设**: C3-RC-01, B2-RC-01
**排除的假设**: C3-RC-01

### 根因确认 [T+25m]

分析应用日志配置。确认根因是日志配置错误，导致日志文件无限增长，最终占满磁盘。

**确认根因**: C3-RC-05
**证据**: 1. 检查 `postgresql.conf` 中 `log_filename` 配置为 `'postgresql-%Y-%m-%d_%H%M%S.log'`，但 `log_rotation_age` 和 `log_rotation_size` 均被注释（默认值很大）。2. 检查部署的启动脚本，发现错误地设置了环境变量 `GaussDB_LOG_PATH` 指向了 `/gaussdb/app/log/pg_log`，并且该目录的日志清理策略（logrotate）因配置错误从未生效，导致日志文件只生成不删除。3. 磁盘满的时间线与最后一个超大日志文件的创建时间吻合。

### 修复措施

紧急清理磁盘并修复日志配置。

**修复操作**:

- 紧急清理：备份并删除 `/gaussdb/app/log/pg_log` 目录下最老的部分日志文件，释放磁盘空间。
- 重启受影响服务：磁盘空间释放后，被阻塞的DDL语句完成，锁链解除。手动执行 `gs_ctl reload` 使数据库重读配置。
- 修复配置：修正应用层的日志轮转配置（logrotate），确保按时间和大小切割并删除旧日志。在 `postgresql.conf` 中显式设置合理的 `log_rotation_age`（如1d）和 `log_rotation_size`（如100MB）。
- 验证：观察磁盘使用率下降，`pg_stat_archiver` 状态恢复为正常，业务超时告警消失。
