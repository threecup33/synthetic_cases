# 逻辑复制冲突阻塞导致主库查询响应时间升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_replication_slots` = `10`
  - `max_logical_replication_workers` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制订阅端（备库）在应用WAL时，遇到主库已删除但备库仍在引用的行（例如，主库DELETE，备库有未提交事务持有该行的锁），产生冲突。冲突未被订阅端的冲突处理规则（如`conflict_resolution`）正确处理，导致该WAL条目应用被阻塞，后续WAL持续堆积在复制槽中，形成积压。
- **OB-038** → **OB-004**: 逻辑复制槽积压导致主库必须保留大量未发送或未确认的WAL日志。这增加了主库的WAL目录（pg_xlog/）空间压力，并可能影响WAL写入和清理效率。同时，主库需要持续为积压的复制槽维护状态，增加了系统开销。这些综合因素导致主库整体I/O和CPU负载升高，进而影响所有查询的响应时间。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统告警，显示核心业务查询平均响应时间从正常的50ms左右飙升至2秒以上，大量请求超时。用户投诉系统卡顿。DBA登录主库检查，通过`gsql`连接后查询`dbe_perf.statement`视图，确认多个常用查询的执行时间异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先怀疑是主库资源瓶颈。检查系统监控，发现主库CPU使用率（OB-016）和磁盘I/O等待（OB-028）有轻微上升，但未达到瓶颈阈值。检查`pg_stat_activity`（OB-018），发现大量活跃查询状态为`active`，但等待事件并非锁等待。检查WAL目录大小（OB-025），发现其占用远高于平时。进一步检查复制状态，使用`gsql`查询逻辑复制槽状态。

**观察到的现象**: OB-016, OB-028, OB-018, OB-025, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn, pg_wal_lsn_diff(restart_lsn, confirmed_flush_lsn) AS lag_bytes FROM pg_replication_slots WHERE slot_type = 'logical';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, state, sync_state, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_database WHERE datname = 'subscriber_db';"
```

**关键发现**: 发现一个名为`sub1`的逻辑复制槽，其`restart_lsn`与`confirmed_flush_lsn`的差值（`lag_bytes`）非常大且持续增长，表明有大量WAL未被订阅端确认。物理复制流（主备）状态正常，无延迟（OB-034）。

**考虑的假设**: C1-RC-01, C4-RC-01, E1-RC-01
**排除的假设**: C1-RC-01: CPU使用率高主要由全表扫描引起，但检查执行计划未发现突变（OB-003）。, C4-RC-01: 磁盘I/O时延高是现象而非根因，且检查存储层无异常告警。, E1-RC-01: 物理复制延迟（OB-034）为0，排除网络或备库I/O问题。

### 根因确认 [T+25m]

聚焦于逻辑复制槽积压问题。登录逻辑订阅端（备库），检查逻辑复制工作进程状态和应用错误日志。

**确认根因**: D1-RC-03
**证据**: 在订阅端的`pg_log`目录下，发现逻辑复制应用进程（`logical replication worker`）的日志中有持续的错误信息：`ERROR: duplicate key value violates unique constraint "pk_orders"` 和 `CONTEXT: logical replication target public.orders`。这表明主库对`orders`表的INSERT操作，在备库应用时违反了唯一约束，发生了冲突。检查订阅端的冲突处理配置（`ALTER SUBSCRIPTION ... SET`），发现未设置有效的`conflict_resolution`策略（例如`apply_ignore`或`last_update_wins`），导致冲突发生后，该事务的应用被完全阻塞，后续所有WAL都无法应用，复制槽持续积压。主库因需保留大量WAL并维护复制槽状态，导致性能下降。

### 修复措施

解决逻辑复制冲突并恢复复制。

**修复操作**:

- 在订阅端，根据业务容忍度，为订阅`sub1`设置冲突解决策略：`ALTER SUBSCRIPTION sub1 SET (conflict_resolution = 'apply_ignore');`
- 在订阅端，重启逻辑复制应用以跳过冲突行并继续应用后续WAL：`ALTER SUBSCRIPTION sub1 DISABLE; ALTER SUBSCRIPTION sub1 ENABLE;`
- 监控主库复制槽`sub1`的`lag_bytes`，确认其开始下降并最终归零。
- 主库查询响应时间随之恢复正常。后续与开发团队沟通，梳理数据流，避免在主备库同时操作有唯一约束的相同键值。
