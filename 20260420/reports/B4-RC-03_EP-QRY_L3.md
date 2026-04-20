# 批量作业长事务未提交导致线程池耗尽与查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `thread_pool_size` = `64`
  - `thread_pool_attr` = `1`
  - `lock_timeout` = `1min`
  - `statement_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用层存在未提交的长事务（例如未提交的批量数据处理），导致事务在数据库中长时间保持活跃状态，拉高了事务平均持续时间。
- **OB-013** → **OB-015**: 活跃的长事务会持续占用数据库工作线程（backend process）。当多个长事务并发存在时，会迅速消耗掉线程池中配置的线程数，导致活跃线程数达到上限。
- **OB-015** → **OB-014**: 当活跃线程数达到配置上限后，新的客户端连接请求无法立即分配到工作线程，只能在队列中等待，形成线程池队列积压。
- **OB-014** → **OB-005**: 队列中的查询请求需要等待前面的长事务释放线程资源后才能被处理，因此在 pg_stat_activity 视图中，这些查询长时间处于 ‘active’ 状态但无实际进展。
- **OB-005** → **OB-004**: 大量查询在队列中长时间等待，导致从应用视角看，查询的整体响应时间（包括排队时间）显著升高，触发应用超时告警。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: DBA 检查了数据库参数 `max_connections` (设置为 1000) 和 `thread_pool_size` (设置为 64)。通过计算 `thread_pool_size` * `thread_pool_attr` 确认线程池容量为 64，与日常并发峰值（通常<30）相比是充足的。进一步查看历史监控，发现线程池满的现象是在特定批量作业启动后才出现的，而非持续存在，因此排除了静态配置不足的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到应用团队告警，多个业务模块的查询响应时间从平均 100ms 飙升至超过 10 秒，大量请求超时，用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录主库，检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-013

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为 ‘active’，且其中数个会话的持续时间已超过 30 分钟，执行的是相同的批量 UPDATE 语句。同时，`top` 命令显示数据库 CPU 使用率正常（~40%），但 load average 略高。

**考虑的假设**: B4-RC-01, B4-RC-03
**排除的假设**: B4-RC-01

### 根因确认 [T+15m]

DBA 深入分析线程池状态和长事务的关联。

**确认根因**: B4-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT count(*) FROM dbe_perf.thread_wait_status WHERE tid != 0;"` 返回 64，表明所有工作线程均被占用。结合之前发现的长时间运行的批量 UPDATE 事务（共5个，每个已运行超过30分钟未提交），确认是这些长事务持有了工作线程且未释放。进一步查询 `dbe_perf.transaction` 视图，确认这些长事务的 XID 一直未变化，处于空闲事务状态。应用日志证实，批量作业程序在发起更新后因逻辑问题挂起，未发送 COMMIT 指令。

### 修复措施

紧急终止长事务以释放线程池资源，并优化应用逻辑。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(pid)` 逐个终止已确认的、长时间未提交的批量作业会话。
- 2. 监控线程池状态，确认 `OB-015` 和 `OB-014` 现象消失，查询响应时间 `OB-004` 逐渐恢复正常。
- 3. 与开发团队复盘，要求在批量作业中设置合理的分批次提交策略和事务超时（`statement_timeout`）。
- 4. 考虑在数据库层面配置 `idle_in_transaction_session_timeout` 参数，自动清理空闲过长的交易。
