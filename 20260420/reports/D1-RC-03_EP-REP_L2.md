# 逻辑复制冲突导致备库回放停滞与主备延迟激增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_replication_slots` = `8`
  - `hot_standby` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 备库在应用逻辑复制槽的WAL日志时，遇到数据冲突（如唯一键冲突），导致apply进程暂停，WAL日志无法被消费，在逻辑复制槽中持续积压。
- **OB-038** → **OB-035**: 逻辑复制槽积压导致备库apply进程长时间无进展，主库的WAL sender进程持续发送日志但备库无法确认消费，最终因网络缓冲区满或超时导致WAL sender进程与备库的连接断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断，备库无法接收新的WAL日志，其replay_lsn位置停滞不前，而主库的sent_lsn持续增长，导致复制延迟（sent_lsn - replay_lsn）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（sent_lsn - replay_lsn）持续升高，已超过设定的10GB阈值，且延迟曲线无收敛迹象。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，检查复制状态。首先确认主备网络连通性正常。通过系统视图查看WAL sender进程状态，发现进程存在但状态异常。检查备库回放进程状态。

**观察到的现象**: OB-034, OB-035, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h standby_ip -d postgres -c "SELECT pid, state, replay_lsn FROM pg_stat_get_wal_receiver();"
```

```sql
gsql -h standby_ip -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

**关键发现**: 1. 主库pg_stat_get_wal_senders视图中，对应备库的WAL sender进程state为'startup'，但sent_location与备库的replay_lsn差值巨大且sent_location不再增长。2. 备库pg_stat_get_wal_receiver视图中，receiver进程state为'streaming'，但replay_lsn长时间不变。3. 备库逻辑复制槽的confirmed_flush_lsn远落后于主库的当前WAL位置，且restart_lsn与confirmed_flush_lsn差值很大，表明有大量WAL未被应用。

**考虑的假设**: E1-RC-01, E1-RC-02, D1-RC-03
**排除的假设**: E1-RC-01: 网络带宽不足。通过检查主备间网络监控，带宽使用率正常，无丢包。, E1-RC-02: 备库I/O能力不足。检查备库磁盘I/O监控，await和utilization指标正常，排除I/O瓶颈。

### 根因确认 [T+20m]

聚焦于逻辑复制槽积压问题。检查备库日志，寻找apply进程的报错信息。发现关键错误日志，指示了冲突的具体表和操作。

**确认根因**: D1-RC-03
**证据**: 在备库的pg_log日志中，发现持续的错误日志：'ERROR: duplicate key value violates unique constraint \"pk_orders\"\nDETAIL: Key (order_id)=(10001) already exists.\nCONTEXT: logical replication apply worker for subscription \"sub_order_sync\"'。这表明备库在应用逻辑复制的INSERT语句时，遇到了主键冲突，apply进程因错误而暂停，导致逻辑复制槽积压，进而引发后续的WAL sender断开和复制延迟升高。冲突原因是应用程序曾在备库直接插入了order_id=10001的记录，与后续从主库逻辑复制过来的同一条记录产生冲突。

### 修复措施

处理逻辑复制冲突，恢复复制链路。

**修复操作**:

- 1. 在备库上，使用gsql连接到订阅所在的数据库，执行 `SELECT pg_replication_origin_advance('sub_order_sync', '目标LSN')` 跳过冲突的WAL记录（需评估数据一致性影响）。
- 2. 或者，在确认业务逻辑后，于备库手动删除冲突行：`DELETE FROM orders WHERE order_id = 10001;`。
- 3. 处理冲突后，在备库重启逻辑复制apply worker：`SELECT pg_logical_replication_worker_restart();`。
- 4. 观察主库pg_stat_get_wal_senders和备库复制延迟，确认复制恢复正常。
- 5. 建立规范，禁止在逻辑复制的备库上直接进行DML操作，并加强监控逻辑复制槽的confirmed_flush_lsn滞后情况。
