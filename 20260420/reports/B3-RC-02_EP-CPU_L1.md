# 在线DDL阻塞并发DML导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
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
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 一个在线执行的 ALTER TABLE ADD COLUMN 操作需要获取 AccessExclusiveLock，该锁与正在运行的大量并发 DML 事务（持有 AccessShareLock 或 RowExclusiveLock）冲突，导致 DML 事务被阻塞，形成锁等待队列。
- **OB-010** → **OB-016**: 被阻塞的 DML 事务（如 SELECT, UPDATE）并未释放其持有的 CPU 资源（例如，它们可能正在执行复杂的 WHERE 条件过滤或 JOIN 计算），这些进程处于 active 状态但等待锁，持续消耗 CPU 周期，导致整体 CPU 使用率居高不下。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，执行top命令确认gaussdb进程CPU占用率极高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

初步怀疑是业务查询负载突增或执行计划劣化。首先检查活跃会话和等待事件。

**观察到的现象**: OB-010, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, wait_event_type, wait_event FROM dbe_perf.session WHERE state != 'idle' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session s ON l.pid = s.pid WHERE NOT granted ORDER BY query_start;"
```

**关键发现**: 发现大量活跃会话（state='active'）的 wait_event_type 为 'Lock'，wait_event 为 'relation'。锁查询显示一个 ALTER TABLE 操作（pid=8848）正在等待 `AccessExclusiveLock`，而数十个其他会话（执行 SELECT/UPDATE）正在等待 `AccessShareLock` 或 `RowExclusiveLock`，且这些锁的 relation 都是同一个表 `t_order`。这些被阻塞的会话查询时间都已超过 lock_timeout（1分钟），但进程并未终止。

**考虑的假设**: C1-RC-01, C1-RC-02, B3-RC-02
**排除的假设**: C1-RC-01 (大量并发全表扫描)：检查被阻塞会话的查询，发现大部分使用了索引，且 pg_stat_statements 显示其历史执行计划良好，排除。, C1-RC-02 (高并发短查询CPU争抢)：虽然并发高，但当前现象的核心是大量会话被阻塞在锁等待，而非单纯执行竞争，CPU高是阻塞的衍生现象。

### 根因确认 [T+15m]

深入分析锁争用源头。确认DDL操作详情及其启动时间。

**确认根因**: B3-RC-02
**证据**: 查询发现 pid=8848 的会话在约12分钟前执行了 `ALTER TABLE t_order ADD COLUMN new_flag INT DEFAULT 0;`。该操作需要获取目标表的 `AccessExclusiveLock`，这是最高级别的锁，与任何其他锁（包括 `AccessShareLock`）冲突。与此同时，业务高峰期的并发DML（查询和更新`t_order`表）持续不断，每个DML事务都需要获取较低级别的锁（如`AccessShareLock`）。DDL操作在等待这些DML事务释放锁，而后续的DML事务又在等待DDL操作释放锁，形成大规模锁等待链。被阻塞的DML事务并未退出，其关联的后端进程仍在消耗CPU资源（例如，在获取锁之前可能已完成部分内存中的计算），导致系统CPU持续满载。使用 `SELECT pg_blocking_pids(8848);` 进一步确认了阻塞链。

### 修复措施

与开发团队沟通后，决定在业务低峰期执行DDL。立即终止阻塞源头的DDL操作，释放锁。

**修复操作**:

- 使用超级用户连接，执行 `SELECT pg_terminate_backend(8848);` 终止执行ALTER TABLE的会话。
- 锁释放后，观察到被阻塞的DML会话迅速继续执行并完成，系统CPU使用率在1分钟内回落至正常水平（~30%）。
- 与运维规范团队更新流程，要求所有在线DDL必须提前评估，并在变更窗口内使用 `LOCK_TIMEOUT` 参数或使用在线DDL工具（如pt-osc原理的变种）来减少锁持有时间和影响范围。
