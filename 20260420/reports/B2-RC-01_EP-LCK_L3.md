# 批量对账任务并发更新热点账户导致死锁与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `5min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-01** → **OB-013**: 一个长事务（Txn_A）持有行锁未释放，导致其自身及后续依赖其提交的事务持续时间被拉长，整体事务平均持续时间升高。
- **OB-013** → **OB-010**: 长事务Txn_A持锁期间，其他并发事务（Txn_B, Txn_C）尝试更新同一行数据，因无法立即获得行锁而进入等待状态，形成锁等待链。
- **OB-010** → **OB-012**: 锁等待链中的事务等待时间不断累积，超过了数据库配置的lock_timeout参数（例如5分钟），触发了超时机制。
- **OB-012** → **OB-004**: 锁等待超时的事务被强制终止并回滚，应用端感知到这些查询失败或响应时间极长，导致整体查询响应时间指标异常升高。
- **OB-012** → **OB-011**: 在复杂的并发场景下，多个事务（如Txn_B, Txn_C, Txn_D）以不同的顺序尝试获取多行数据的锁，当锁等待链形成环时，数据库的死锁检测器被触发，强制回滚其中一个事务并记录死锁日志。

## 误导假设

### 假设 1: B2-RC-02 — 存储子系统被并发任务挤占致I/O排队

- 支持该假设的 OB: OB-028, OB-004
- 排除证据: 通过 `iostat -x 1` 观察磁盘 I/O 指标，发现 `%util` 和 `await` 均在正常范围内，未出现持续高位。同时，查询 `dbe_perf.session_stat_activity` 视图，发现大量会话状态为 'active' 且 `wait_event_type` 为 'Lock'，而非 'IO'。这排除了存储 I/O 瓶颈是导致查询慢的主要原因。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库死锁日志激增，同时应用侧报告大量对账查询超时失败。

**观察到的现象**: OB-011, OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查近期日志确认死锁详情，然后检查系统负载和等待事件。

**观察到的现象**: OB-011, OB-010, OB-005, OB-013

**执行的命令**:

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -A 5 -B 5 'deadlock'
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 日志中频繁出现涉及 `UPDATE account_balance SET ... WHERE account_id = ...` 的死锁报告。2. `session_stat_activity` 显示大量会话处于 'active' 状态，`wait_event_type` 为 'Lock'，且执行时间远超平时。3. `iostat` 显示磁盘 I/O 使用率正常，`await` 低于 10ms。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-02：磁盘I/O指标正常，且会话等待事件明确指向锁，而非I/O。

### 根因确认 [T+15m]

深入分析锁等待链和事务行为，定位到具体的长事务和热点行。

**确认根因**: B2-RC-01
**证据**: 执行 `gsql -d postgres -c "SELECT locktype, database, relation::regclass, page, tuple, virtualxid, transactionid, classid, objid, objsubid, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE a.state = 'active' AND locktype = 'tuple';"` 发现多个会话在等待同一个 `tuple` 锁。结合应用日志，确认是夜间启动的批量对账任务，以高并发方式循环更新一批核心账户（`account_id` 在 1000-1100 之间），且每个账户的更新事务因业务逻辑复杂（包含多个子操作）而运行时间较长（>2分钟），形成了长时间的行锁持有。当多个这样的并发任务以不同顺序更新这些交叉的热点账户时，最终引发了锁等待超时（`lock_timeout`）和死锁。

### 修复措施

紧急停止问题批次任务，优化应用逻辑，并考虑调整数据库配置。

**修复操作**:

- 1. 协调应用团队立即停止正在运行的夜间批量对账任务。
- 2. 建议应用优化：a) 将对账任务拆分为更小的批次，降低并发度。b) 对账户更新操作使用 `SELECT ... FOR UPDATE` 在事务开始时明确锁顺序，或使用应用层队列串行化对同一账户的操作。c) 优化事务内逻辑，缩短持锁时间。
- 3. 评估并调整 `lock_timeout` 参数（非根本解决，临时缓解）。
