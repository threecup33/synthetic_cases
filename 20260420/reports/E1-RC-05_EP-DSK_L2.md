# 逻辑复制冲突致WAL积压引发主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 逻辑复制槽用于跟踪主库已发送的WAL位置。当备库回放进程因数据冲突（如主备对同一行执行了不兼容的DML）而暂停时，备库无法确认WAL消费进度，导致主库上的逻辑复制槽位置停滞不前，WAL日志持续累积在槽中，形成积压。
- **OB-038** → **OB-025**: 逻辑复制槽积压意味着主库无法删除已被该槽占用的旧WAL日志文件（pg_xlog目录）。随着主库持续产生新的WAL日志，未被清理的旧日志文件会持续占用磁盘空间，导致WAL目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录通常位于数据库主数据目录下。其大小的异常增长会直接占用该数据盘的空间，当增长量超过磁盘剩余空间时，最终触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主库（Primary）节点数据盘使用率超过90%的告警。告警显示磁盘空间在过去2小时内从70%快速上升至92%。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先检查各目录空间占用情况，发现pg_xlog目录异常巨大。随后检查复制状态和WAL日志清理情况。

**观察到的现象**: OB-025, OB-038

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/* | sort -rh | head -20
```

```sql
gsql -d postgres -c "SELECT slot_name, active, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS lag_bytes FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过200GB，远超正常范围。2. 存在一个名为`logical_slot_sub1`的逻辑复制槽，其`lag_bytes`（积压字节数）高达180GB，且状态为`active`。3. `pg_stat_replication`视图中对应此逻辑槽的`state`为`streaming`，但`write_lsn`、`flush_lsn`、`replay_lsn`长时间未变化。

**考虑的假设**: E1-RC-03, E1-RC-04
**排除的假设**: E1-RC-03: 大事务致WAL日志量突增。检查`pg_stat_activity`未发现长时间运行的大事务，且WAL生成速率监控显示正常。, E1-RC-04: 归档命令长期失败。检查归档目录和日志，归档进程运行正常，旧WAL日志已成功归档。问题在于有逻辑复制槽占用的WAL即使已归档也无法被删除。

### 根因确认 [T+30m]

登录备库（Standby）检查逻辑复制回放状态，发现回放进程因冲突而暂停。

**确认根因**: E1-RC-05
**证据**: 在备库上执行 `gsql -d postgres -c \"SELECT pid, application_name, state, sync_state, sync_priority, replay_lag FROM pg_stat_get_wal_receiver();\"` 显示接收状态正常。进一步查询逻辑复制工作进程状态：`gsql -d postgres -c \"SELECT * FROM pg_stat_activity WHERE application_name LIKE '%logical%' AND state = 'idle in transaction';\"` 发现一个逻辑复制应用进程长时间处于 `idle in transaction` 状态。检查备库日志（`pg_log/`）发现大量错误：`ERROR: duplicate key value violates unique constraint \"pk_orders\"` 和 `CONTEXT: logical replication apply worker for subscription \"sub1\"`。这表明备库在应用来自主库的WAL时，遇到了唯一键冲突，导致回放进程挂起，进而使得主库的逻辑复制槽无法推进，WAL无法被清理。

### 修复措施

解决逻辑复制冲突并清理积压的WAL。

**修复操作**:

- 1. 在备库上，根据业务规则确定冲突数据的处理方式（例如，使用`pg_replication_origin_advance`跳过冲突的事务，或在备库手动修复冲突数据）。本例中，经业务确认后，在备库执行`SELECT pg_replication_origin_advance('pg_xxx', '目标LSN')`跳过冲突事务。
- 2. 冲突解决后，备库逻辑复制应用进程恢复运行，主库逻辑复制槽位置开始推进。
- 3. 在主库执行检查点：`gsql -d postgres -c \"CHECKPOINT;\"`，并观察`pg_xlog`目录，确认旧的WAL文件被自动清理。
- 4. 为防止未来类似问题，优化应用逻辑，避免在主备库同时对有唯一约束的同一行数据进行冲突操作，并设置逻辑复制冲突处理策略。
