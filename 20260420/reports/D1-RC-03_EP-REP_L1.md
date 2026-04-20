# 逻辑复制冲突阻塞回放导致主备延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `hot_standby_feedback` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制槽用于跟踪主库WAL的发送位置。当备库回放进程遇到冲突（如主备对同一行数据执行了不兼容的DML）且未配置或未正确处理冲突解决规则时，回放进程会暂停，导致备库无法消费WAL，主库上的逻辑复制槽位置无法向前推进，WAL日志在复制槽中持续积压。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的`replay_lsn`与主库的`sent_lsn`差距持续拉大。由于备库回放进程被冲突阻塞，无法应用新的WAL记录，主备之间的物理复制延迟（`replay_lag`）会持续升高，监控系统会触发复制延迟告警。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备集群间的复制延迟持续升高，延迟值从正常的毫秒级已增长至数分钟，且没有回落趋势。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查物理复制状态和网络连通性。使用gsql连接主库，查询复制槽状态和备库回放进度。

**观察到的现象**: OB-034, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_replication_slots;"
```

**关键发现**: `pg_stat_replication`视图显示备库的`replay_lsn`长时间停滞不前，与主库的`sent_lsn`差距巨大。`pg_replication_slots`视图发现用于逻辑订阅的复制槽`sub_slot_1`的`confirmed_flush_lsn`也停滞了，且与`restart_lsn`的差值（积压的WAL量）非常大。备库的WAL接收进程（walreceiver）状态正常，但回放进程（startup）似乎被阻塞。

**考虑的假设**: E1-RC-01, E1-RC-02, D1-RC-03
**排除的假设**: E1-RC-01：网络带宽使用率正常，排除带宽瓶颈。, E1-RC-02：检查备库磁盘I/O监控，await和utilization指标正常，排除备库I/O能力不足。

### 根因确认 [T+25m]

登录备库，检查回放进程的详细状态和日志，定位阻塞点。

**确认根因**: D1-RC-03
**证据**: 在备库的`pg_log`目录下查看最新日志，发现大量重复的错误日志：`ERROR: duplicate key value violates unique constraint "pk_orders"`，表`orders`的主键冲突。进一步查询，确认该表在主库上有一个逻辑订阅。冲突原因是：主库上某个会话在`orders`表插入了一条id=1000的记录并通过逻辑复制发送WAL，而在此之前，备库上（由于某种运维误操作或旧数据残留）已经存在一条id=1000的记录。由于逻辑复制回放进程没有配置冲突解决规则（`conflict_resolution`），遇到唯一约束冲突时默认暂停并报错，导致整个回放进程被阻塞，复制槽积压，进而表现为物理复制延迟升高。

### 修复措施

解决逻辑复制冲突，恢复备库回放。

**修复操作**:

- 在备库上，使用gsql连接，根据业务规则手动处理冲突数据（例如，删除备库上的冲突行）：`DELETE FROM public.orders WHERE id = 1000;`
- 在备库上，使用系统函数推进被阻塞的复制槽：`SELECT pg_replication_origin_advance('pg_逻辑订阅标识', '新的LSN位置');` （注：具体函数可能因版本而异，需根据实际情况调整）
- 观察备库`pg_stat_replication`视图，确认`replay_lsn`开始向前推进，延迟逐渐下降。
- 为逻辑订阅配置冲突解决策略，例如在创建订阅时指定`conflict_resolution = 'skip'`或在冲突表上创建`REPLICA IDENTITY FULL`以便更灵活地处理更新/删除冲突。
