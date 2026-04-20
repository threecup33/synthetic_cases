# 逻辑复制冲突导致备库回放停滞，主备延迟持续增长

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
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
  - `max_replication_slots` = `8`
  - `hot_standby` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库在应用逻辑复制流时，遇到主库已删除但备库仍存在的数据行，导致回放进程因唯一键约束冲突而暂停。由于冲突未被自动处理，回放进程持续等待，WAL日志无法被消费，导致逻辑复制槽中的LSN位置停滞不前，WAL日志持续堆积。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的`replay_lsn`长时间无法推进，而主库的`sent_lsn`和`flush_lsn`持续增长。主备之间的LSN差距（`sent_lsn` - `replay_lsn`）不断拉大，表现为`gs_stat_replication`视图中的`replay_lag`指标持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备数据库间的复制延迟（replay_lag）已超过30分钟，且延迟曲线呈持续上升趋势，无收敛迹象。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，使用gsql连接数据库，首先检查复制状态，确认延迟确实存在且备库状态正常。随后检查备库的WAL接收和应用情况。

**观察到的现象**: OB-034, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
ssh standby_node "tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(ERROR|FATAL|PANIC).*replication|apply)'"
```

**关键发现**: 1. `pg_stat_replication`显示备库状态为`streaming`，但`replay_lag`巨大且`replay_lsn`长时间未变化。2. `pg_replication_slots`中对应备库的逻辑复制槽`confirmed_flush_lsn`远落后于主库的当前LSN，且`active`为`t`。3. 备库日志中发现大量重复的错误日志："ERROR: duplicate key value violates unique constraint \"pk_orders\"" 和 "CONTEXT: logical replication apply worker for subscription \"sub_standby\""。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03, E1-RC-05
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：通过`ping`和`sar -n DEV`检查，主备间网络延迟和带宽使用率均正常，排除网络问题。, E1-RC-02 (备库I/O能力不足)：检查备库`iostat`，磁盘util和await指标正常，且备库CPU/内存负载较低，排除I/O瓶颈。, E1-RC-03 (大事务致WAL日志量突增)：检查主库`pg_current_wal_lsn()`增长速率平稳，未发现短时间内WAL暴增的情况，排除大事务影响。

### 根因确认 [T+25m]

根据备库日志中的唯一键冲突错误，结合逻辑复制槽积压的现象，定位问题为逻辑复制冲突。进一步调查冲突的具体数据。

**确认根因**: E1-RC-05
**证据**: 1. 备库错误日志明确指向`pk_orders`约束冲突。2. 查询发现，主库上`orders`表在不久前执行过`DELETE FROM orders WHERE ...`，删除了部分历史数据。但备库上由于之前某次手动数据修复（未通过复制链路），存在主库已删除记录的同主键数据。当逻辑复制流应用主库的DELETE操作时，在备库找不到对应行（本应无事发生），但随后应用更早的INSERT操作（从堆积的WAL中读取）时，因备库已存在同主键数据而失败，导致回放worker停止。通过`gsql`在备库查询冲突的主键值，与主库缺失的记录比对，确认了数据不一致。

### 修复措施

解决逻辑复制冲突，恢复备库回放进程。

**修复操作**:

- 在备库上，暂停逻辑复制订阅：`gsql -d postgres -c \"ALTER SUBSCRIPTION sub_standby DISABLE;\"`。
- 手动处理冲突数据：在备库上删除导致冲突的冗余数据行 `DELETE FROM orders WHERE id = <conflict_id>;`。
- 重新启用逻辑复制订阅：`gsql -d postgres -c \"ALTER SUBSCRIPTION sub_standby ENABLE;\"`。
- 观察`pg_stat_replication`和`pg_replication_slots`，确认`replay_lsn`开始推进，延迟逐渐下降。
- 建立规范：避免在备库直接进行数据修改，如需修复，应通过主库进行。
