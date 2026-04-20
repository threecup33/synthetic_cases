# 大批量更新阻塞并发导致线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-04_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-04 — 大批量更新未分批执行 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B3-RC-04** → **OB-010**: 一个未分批的大批量UPDATE语句（例如，UPDATE t SET col=val WHERE condition），会一次性锁定大量行。当其他并发事务尝试更新或删除这些被锁定的行时，会进入等待状态，导致锁等待链形成。
- **OB-010** → **OB-005**: 由于锁等待链的存在，大量并发会话被阻塞在等待行锁的状态。在pg_stat_activity视图中，这些会话的状态显示为‘active’，但查询长时间没有进展，因为它们在等待前一个事务释放锁。
- **OB-005** → **OB-014**: 大量活跃会话被锁阻塞，长时间占用数据库工作线程（backend）不释放。当新的连接请求到达时，由于所有工作线程都被这些被阻塞的会话占用，新请求无法立即获得线程执行，只能在队列中等待，形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库连接池队列积压，大量应用连接请求超时或被拒绝。通过gsql连接数据库响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-010, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE NOT granted ORDER BY query_start;"
```

```sql
top -c -u gaussdb -n 1 | head -20
```

**关键发现**: 1. 发现大量会话状态为‘active’。2. 其中一个会话正在执行一个涉及数百万行记录的UPDATE语句（UPDATE orders SET status='processed' WHERE create_time < '2024-01-01'）。3. 大量其他会话的查询被阻塞，等待模式为‘RowExclusiveLock’或‘ShareRowExclusiveLock’。4. CPU使用率不高，但活跃会话数接近max_connections。

**考虑的假设**: B3-RC-01, B4-RC-02
**排除的假设**: B3-RC-01：虽然有长事务（大批量UPDATE），但根因是其持锁行为，而非单纯的事务未提交。, B4-RC-02：虽然有慢查询（大批量UPDATE），但根本原因是它引发了锁竞争，导致其他查询被阻塞，进而占满线程，而非慢查询本身直接消耗所有线程。

### 根因确认 [T+15m]

分析锁等待链和阻塞源头，确认根因。

**确认根因**: B3-RC-04
**证据**: 使用pg_blocking_pids函数追溯阻塞源头，确认所有被阻塞的会话都在等待最初执行大批量UPDATE的那个会话持有的行锁。该UPDATE语句一次性试图更新超过500万行记录，没有使用LIMIT分批，也没有在低峰期执行，导致长时间持有大量行锁，阻塞了所有对同一批订单进行状态更新的并发业务操作。

### 修复措施

终止阻塞源头，优化批量操作策略，并考虑调整锁超时参数。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止执行大批量UPDATE的源头会话（在业务允许的情况下）。
- 立即恢复被阻塞的业务。
- 与开发团队沟通，将该大批量更新任务重构为分批执行（例如，使用游标或循环加LIMIT子句），并在业务低峰期执行。
- 评估并适当调低 `lock_timeout` 参数，避免单个语句长时间持锁阻塞整个系统。
