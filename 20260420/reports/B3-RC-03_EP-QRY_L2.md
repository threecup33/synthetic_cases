# 并发转账业务因锁序不一致触发死锁导致查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个或多个并发事务以不同的顺序请求同一组资源的行级锁（例如，事务T1先锁A后锁B，事务T2先锁B后锁A），导致它们互相等待对方持有的锁，形成循环等待，数据库检测到后记录死锁日志并回滚其中一个事务。
- **OB-011** → **OB-005**: 发生死锁后，被选为牺牲品的事务会被强制回滚，其关联的会话会显示为长时间运行但无进展（等待锁或回滚中）。同时，其他被死锁阻塞的事务在死锁被解除前也处于等待状态，表现为长时间running。
- **OB-005** → **OB-004**: 大量事务因死锁或等待死锁解除而长时间运行，无法完成，导致应用端请求堆积，整体查询响应时间（P99或平均）显著升高，最终触发应用超时或用户投诉。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示核心交易数据库的P99查询响应时间从平时的50ms飙升至5秒以上，应用日志中出现大量SQL超时错误，用户投诉转账业务缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event, query_start, now()-query_start as duration FROM dbe_perf.session WHERE state='active' AND duration > interval '10 seconds' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' AND wait_event like '%lock%';"
```

```sql
top -c -p `head -1 /proc/`pidof gaussdb`/stat | awk '{print $1}'`
```

**关键发现**: 发现多个会话状态为 'active' 但 wait_event_type 为 'Lock'，且持续时间超过30秒。CPU使用率正常，未达到瓶颈。初步怀疑是锁等待。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01：检查未发现持有锁的极长事务（`SELECT * FROM dbe_perf.transactions WHERE xact_start < now() - interval '10 minutes';` 结果为空）。, B3-RC-02：检查近期DDL操作记录（`SELECT * FROM pg_stat_operations WHERE classid='pg_class'::regclass AND objsubid=0 AND actiontag LIKE '%ALTER%' AND statime > now() - interval '1 hour';`）和当前锁信息，未发现AccessExclusiveLock等待。

### 根因确认 [T+15m]

怀疑死锁，检查数据库日志。

**执行的命令**:

```sql
tail -n 1000 /var/log/gaussdb/pg_log/postgresql-`date +%Y-%m-%d`.log | grep -A 5 -B 5 'deadlock'
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid FROM dbe_perf.locks WHERE mode IN ('RowExclusiveLock', 'RowShareLock') AND relation::regclass::text IN ('accounts');"
```

**确认根因**: B3-RC-03
**证据**: 在数据库日志中发现了明确的死锁记录。日志显示，两个并发的转账事务（T1: 从A账户转给B账户；T2: 从B账户转给A账户）在更新 `accounts` 表时，T1试图先锁A行后锁B行，而T2试图先锁B行后锁A行，形成了循环等待。数据库在 deadlock_timeout (1s) 后检测到死锁，选择回滚了事务T2。同时，查询当前锁信息也看到了对 `accounts` 表相同行ID的锁等待。结合应用代码审查，确认转账业务逻辑中未规定统一的账户ID更新顺序，导致在高并发下随机触发死锁。

### 修复措施

修复应用层逻辑，并考虑短期的数据库端缓解措施。

**修复操作**:

- 紧急措施：通知应用团队暂时降低并发度。
- 根本解决：修改应用代码，在转账业务中，强制规定 always lock the row with the smaller account_id first（或使用其他全局一致的排序规则），确保所有事务以相同的顺序获取行锁，破坏死锁的循环等待条件。
- 优化建议：在业务允许的情况下，考虑使用 `SELECT ... FOR UPDATE` 在事务开始时一次性锁定所有需要的行，或者使用更粗粒度的锁（如表锁）但会牺牲并发性。
