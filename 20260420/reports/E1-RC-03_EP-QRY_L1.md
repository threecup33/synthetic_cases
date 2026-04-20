# 大事务阻塞同步提交导致查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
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
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-03** → **OB-034**: 应用执行了一个涉及数百万行数据更新的大事务，该事务在提交前生成大量WAL日志。备库的WAL接收和回放进程（WAL receiver和startup）处理速度跟不上主库WAL的生成速度，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-004**: 由于主备复制延迟持续升高，触发了主库的‘synchronous_commit = on’或‘remote_apply’模式下的同步提交机制。主库上的事务提交需要等待至少一个备库的WAL回放确认，导致所有涉及提交的查询（包括该大事务本身和后续并发事务）的响应时间异常升高，应用端出现超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个业务模块的数据库查询响应时间从平时的毫秒级飙升至数十秒，大量请求超时。监控面板显示数据库主节点活跃连接数高，但CPU和内存使用率正常。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接到主库，检查当前活动会话和锁等待情况。发现大量会话状态为‘active’，但执行的SQL并不复杂。同时注意到许多会话在等待事件‘SyncRep’，这表明同步复制可能出现了问题。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' ORDER BY backend_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'SyncRep';"
```

**关键发现**: 发现超过100个会话的wait_event为‘SyncRep’，意味着它们在等待备库的同步复制确认。这解释了查询卡住的原因。

**考虑的假设**: B2-RC-01, B3-RC-01, E1-RC-01
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：检查pg_locks和pg_stat_activity，未发现大量行锁（ExclusiveLock）等待。, B3-RC-01（长事务未及时提交持锁）：检查长事务（`SELECT * FROM pg_stat_activity WHERE state = 'idle in transaction'`），数量很少，且与等待SyncRep的会话不重叠。, E1-RC-01（网络带宽不足致同步延迟）：检查主备节点间的网络监控，带宽使用率正常，无丢包。

### 根因确认 [T+15m]

DBA将排查重点转向复制状态。查询主备复制延迟，发现延迟高达数十分钟且仍在增长。进一步检查主库WAL生成情况和当前活动事务，定位到一个长时间运行、已生成巨量WAL的大事务。

**确认根因**: E1-RC-03
**证据**: 1. 执行 `gsql -d postgres -c "SELECT pid, application_name, xact_start, query_start, state_change, state, query FROM pg_stat_activity WHERE backend_xid IS NOT NULL ORDER BY xact_start LIMIT 1;"` 发现一个已运行超过30分钟的事务，其SQL为批量更新语句。
2. 执行 `gsql -d postgres -c "SELECT sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"` 显示replay_lsn严重落后于sent_lsn，延迟持续扩大。
3. 检查WAL目录大小（`du -sh /gaussdb/data/db1/pg_xlog`）发现异常增长，与事务开始时间吻合。综合判断，正是这个未提交的大事务产生了海量WAL，导致备库回放跟不上，进而阻塞了所有需要同步提交的请求。

### 修复措施

由于该大事务已无法快速完成，且阻塞了整个系统，决定在应用侧协调后终止该事务。随后调整大表更新策略，并考虑临时调整同步模式。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(pid);` 终止运行大事务的会话进程。
- 2. 事务终止后，观察到主库上等待‘SyncRep’的会话迅速减少，应用响应时间恢复正常。
- 3. 与开发团队复盘，将该批量更新任务拆分为多个小批次事务执行，并安排在业务低峰期。
- 4. 评估并设置 `max_size_for_xlog_prune` 和 `wal_keep_segments` 参数，防止未来类似情况导致磁盘爆满。
