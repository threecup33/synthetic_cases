# 批量更新事务阻塞导致系统I/O等待异常升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `lock_timeout` = `1min`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-01** → **OB-005**: 一个批量更新事务持有了大量行锁且未提交，导致后续大量并发查询和更新操作在等待这些行锁时被阻塞，在pg_stat_activity中显示为长时间running状态。
- **OB-005** → **OB-028**: 大量被阻塞的会话虽然自身未执行物理I/O，但其持有的连接和未完成的事务占用了数据库进程资源，导致系统整体吞吐量下降。同时，被阻塞的会话中可能包含后台autovacuum等维护进程，这些进程的阻塞导致死元组无法及时清理，后续查询需要扫描更多数据页，从而引发额外的磁盘I/O负载，最终表现为操作系统层面磁盘await指标持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库服务器磁盘I/O等待时间（await）持续超过50ms，远高于平时的5ms以下。同时，业务侧反馈多个应用模块响应缓慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录数据库主节点，检查系统负载和数据库活动会话。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM pg_stat_activity WHERE state NOT LIKE 'idle%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state_change, waiting, state, query FROM dbe_perf.session_stat WHERE state != 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid, pg_blocking_pids(pid) AS blocked_by FROM pg_locks WHERE relation IS NOT NULL AND mode LIKE '%Exclusive%' ORDER BY granted, relation;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. iostat显示磁盘await指标持续在80ms左右。2. pg_stat_activity显示有超过200个会话处于‘active’状态，且其中大量会话的wait_event_type为‘Lock’，wait_event为‘transactionid’。3. 发现一个最早的活跃事务（xact_start在30分钟前），其SQL为一个大表的批量UPDATE操作（UPDATE large_table SET status = 'processed' WHERE create_time < now() - interval '1 day'）。4. 查询pg_locks发现，该批量更新事务的PID持有大量行锁（RowExclusiveLock），而其他大量会话正在等待这些锁（granted为false）。

**考虑的假设**: C4-RC-01, C4-RC-02, B2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增)：检查pg_stat_statements未发现新的高IOPS查询模式。, C4-RC-02 (checkpoint致I/O突发)：检查pg_stat_bgwriter，buffers_checkpoint和checkpoints_timed/req频率正常。, B2-RC-02 (存储被并发任务挤占)：排除，因为高I/O等待是结果而非原因，根本原因是大量会话被锁阻塞导致系统异常。

### 根因确认 [T+20m]

进一步分析锁等待链，确认根因。

**确认根因**: B2-RC-01
**证据**: 执行查询 `SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE waiting;` 发现，几乎所有被阻塞的会话（waiting为true）的阻塞者列表都指向同一个PID，即那个执行了30分钟的批量UPDATE事务。该事务未设置statement_timeout，且由于更新的数据量巨大（约千万行），执行缓慢并长期持有行锁，导致后续依赖该表的读写操作全部排队等待，系统吞吐量骤降。被阻塞的会话中包括autovacuum worker，导致表膨胀加剧，进而引发了额外的全表扫描I/O，放大了磁盘await指标。

### 修复措施

与开发人员确认后，决定终止该长事务，并优化批量更新逻辑。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(<blocking_pid>);` 终止阻塞源头事务。
- 2. 观察到被阻塞的会话迅速恢复正常，磁盘await指标在1分钟内回落至正常水平（<5ms）。
- 3. 建议开发将批量更新改为分批次执行，每批次提交事务，并添加合适的statement_timeout。
- 4. 对相关大表进行VACUUM ANALYZE，清理因autovacuum被阻塞而产生的死元组。
