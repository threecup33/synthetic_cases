# 逻辑复制冲突致备库WAL积压与数据页损坏

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=5) |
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
  - `max_replication_slots` = `10`
  - `enable_data_replicate` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制槽订阅的表在主库上发生UPDATE/DELETE，但在备库上对应的行已被其他操作（如手动清理）删除或修改，导致备库回放WAL时发生冲突。冲突未被自动处理或手动解决，导致WAL日志在备库无法应用，逻辑复制槽的confirmed_flush位置停滞不前，LSN持续积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的replay_lsn无法推进，而主库的sent_lsn持续增长，导致主备复制延迟（replay_lag）持续升高。备库无法消费和应用来自主库的WAL流。
- **OB-034** → **OB-048**: 备库因复制延迟长期处于不一致状态。当主库发生checkpoint并清理旧WAL后，备库为了追赶进度，可能尝试从归档日志中读取WAL进行回放。如果归档日志损坏或在传输过程中发生静默错误，备库回放损坏的WAL日志会导致数据页被写入错误数据，从而在下一次数据页读取或巡检时触发checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

数据库日常巡检脚本在备库执行`gs_check -i CheckDataIntegrity`时告警，提示在表`public.user_actions`的某个数据页上检测到checksum校验失败。告警信息包含文件路径和块号。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA登录备库，首先确认备库状态和复制延迟。使用`gsql`连接备库，查询`pg_stat_replication`视图发现`replay_lag`异常高且持续增长。同时检查逻辑复制槽状态。

**观察到的现象**: OB-034, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.replication_stat;"
```

**关键发现**: 1. `pg_stat_replication`显示`replay_lag`高达数小时，且`sent_lsn`与`replay_lsn`差距巨大。2. `pg_replication_slots`中名为`slot_bi_sync`的逻辑复制槽，其`confirmed_flush_lsn`在数小时前已停止更新，与当前`replay_lsn`相同，远落后于主库的当前LSN。这表明有WAL日志在备库无法应用。

**考虑的假设**: D1-RC-01, D1-RC-02, E1-RC-01, E1-RC-02, D1-RC-03
**排除的假设**: D1-RC-01：检查主备节点进程和集群状态（`cm_ctl query`），未发现脑裂或双主迹象，排除。, D1-RC-02：此现象是备库数据损坏，而非路由错误，排除。, E1-RC-01/E1-RC-02：网络和备库I/O监控正常，延迟根源是WAL无法应用，而非传输或回放能力不足，排除。

### 根因确认 [T+45m]

聚焦于逻辑复制槽积压问题。检查备库日志（`/var/log/gaussdb/pg_log/`），发现大量关于逻辑复制冲突的ERROR日志，涉及表`public.user_actions`。日志显示在回放`UPDATE`操作时，找不到目标行（`could not find tuple`）。进一步调查发现，该表在备库曾被运维人员误操作执行过`TRUNCATE`以清理测试数据，但未暂停逻辑复制。

**确认根因**: D1-RC-03
**证据**: 1. 备库日志明确记录逻辑复制冲突错误：`ERROR: could not find tuple (xid, table_oid)=(xxx, yyy) for logical replication conflict resolution`。2. 逻辑复制槽`slot_bi_sync`的`confirmed_flush_lsn`停滞时间与冲突错误首次出现时间吻合。3. 手动查询冲突表`public.user_actions`在备库的行数远少于主库，证实数据不一致。冲突导致WAL积压，备库长期落后，最终在从归档回放损坏的WAL时写入错误数据页。

### 修复措施

解决逻辑复制冲突并修复损坏数据。

**修复操作**:

- 1. 暂停逻辑复制订阅（在主库执行`ALTER SUBSCRIPTION sub_bi_sync DISABLE;`）。
- 2. 在备库上，根据冲突日志和业务逻辑，手动修复`public.user_actions`表的数据，使其与冲突发生前的主库状态一致（或使用从主库导出的增量数据修复）。
- 3. 使用`gs_basebackup`从主库重新拉取一份新的备库基线（或在修复后，手动推进复制槽LSN：`SELECT pg_replication_slot_advance('slot_bi_sync', target_lsn);`，需谨慎）。
- 4. 重新启用逻辑复制订阅（`ALTER SUBSCRIPTION sub_bi_sync ENABLE;`）。
- 5. 修复损坏的数据页：在确认主库数据正确后，在备库上对损坏的表执行`VACUUM FULL`或`REINDEX`（如果索引损坏），或从主库重新同步该表。
- 6. 建立规范：禁止在逻辑复制备库上直接修改已订阅的表；配置逻辑复制冲突处理策略（如`ALTER SUBSCRIPTION ... SET (skip_on_conflict = off, enable_binary = on);`并加强监控）。
