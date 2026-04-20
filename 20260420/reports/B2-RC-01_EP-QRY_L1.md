# 长事务持锁未提交导致批量更新查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-01 — 等待行锁被其他事务阻塞 |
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
  - `lock_timeout` = `1min`
  - `statement_timeout` = `5min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-01 | RC | 等待行锁被其他事务阻塞 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-01** → **OB-005**: 一个未提交的长事务持有了目标行的行级排他锁（FOR UPDATE），导致后续需要更新或锁定同一行的查询被阻塞，在 pg_stat_activity 中显示为长时间 running 状态，无法获取锁而无法继续执行。
- **OB-005** → **OB-004**: 大量被阻塞的查询在等待锁释放期间，其响应时间（从客户端发送到收到结果）持续累积，最终超过应用设置的超时阈值，导致应用端感知到查询响应时间异常升高并触发告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的批量订单状态更新接口平均响应时间从平时的200ms飙升至超过30秒，大量请求超时失败。通过gsql连接到数据库，执行简单查询确认数据库服务可访问。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查数据库负载和活动会话，排除资源瓶颈和慢SQL本身的问题。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start, now()-query_start as duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' ORDER BY wait_event;"
```

```sql
gsql -d postgres -c "SELECT datname, count(*), state FROM dbe_perf.session GROUP BY datname, state;"
```

**关键发现**: 发现大量会话状态为 'active'，但查询（UPDATE orders SET status='processed' WHERE order_id IN (...))）已运行超过2分钟未完成。进一步查看等待事件，这些会话的 wait_event 为 'Lock'，wait_event_type 为 'Lock'，表明它们在等待某种锁。系统总连接数未达上限，CPU和内存使用率正常。

**考虑的假设**: B2-RC-02, B2-RC-01
**排除的假设**: B2-RC-02：检查系统I/O监控（如iostat），发现磁盘await和utilization均在正常范围，排除存储I/O排队导致语句Hang的假设。

### 根因确认 [T+15m]

深入分析锁等待的具体情况，定位持锁的事务。

**确认根因**: B2-RC-01
**证据**: 执行锁等待链查询：`gsql -d postgres -c "SELECT w1.pid as waiting_pid, w1.usename as waiting_user, w1.query as waiting_query, w2.pid as blocking_pid, w2.usename as blocking_user, w2.query as blocking_query, w2.query_start as blocking_start, now()-w2.query_start as blocking_duration FROM dbe_perf.session w1 JOIN dbe_perf.session w2 ON w1.wait_event = w2.pid::text WHERE w1.wait_event_type = 'Lock' AND w1.wait_status='waiting';"`。结果显示，所有被阻塞的UPDATE语句都在等待同一个PID（例如 7890）持有的锁。查询该阻塞会话的详细信息，发现其执行的是一个复杂的报表查询 `SELECT ... FROM orders FOR UPDATE`，该查询已运行超过1小时未提交，持有了orders表大量行的行级排他锁。这正是导致后续批量更新无法获取锁的根本原因。

### 修复措施

与业务方确认后，终止持锁长事务，并优化业务逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(7890);` 终止阻塞源头会话（PID 7890）。
- 观察发现，之前被阻塞的UPDATE语句立即开始执行并快速完成，应用响应时间恢复正常。
- 与开发团队复盘，建议：1) 避免在长时间运行的只读查询中使用 `FOR UPDATE` 子句；2) 对报表类查询使用只读事务或设置较短的 `lock_timeout`；3) 建立长事务监控机制。
