# 并发更新订单与库存导致死锁，引发应用查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B3-RC-03 — 锁获取顺序不一致致死锁 |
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
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-03 | RC | 锁获取顺序不一致致死锁 | root_cause |
| OB-011 | OB | 死锁日志出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-03** → **OB-011**: 两个并发事务以相反的顺序请求对同一组行加排他锁（FOR UPDATE），形成循环等待，数据库检测到死锁并记录日志。
- **OB-011** → **OB-004**: 死锁检测器会强制回滚其中一个事务以解除死锁，导致该事务的查询失败或重试，从应用视角看，相关查询的响应时间显著升高或出现超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个涉及订单处理的接口响应时间从正常的几十毫秒飙升至数秒，部分请求超时失败。监控大盘显示数据库平均查询响应时间（RT）曲线出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先连接到主库，检查当前活动会话和锁等待情况。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY backend_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT w.locktype, w.pid AS waiting_pid, w.mode AS waiting_mode, w.relation::regclass, w.page, w.tuple, w.virtualxid, w.transactionid, w.classid, w.objid, w.objsubid, b.pid AS blocking_pid, b.mode AS blocking_mode FROM dbe_perf.waiting_locks w JOIN dbe_perf.locks b ON w.pid != b.pid AND w.locktype = b.locktype AND w.database = b.database AND w.relation = b.relation AND w.page = b.page AND w.tuple = b.tuple AND w.virtualxid = b.virtualxid AND w.transactionid = b.transactionid AND w.classid = b.classid AND w.objid = b.objid AND w.objsubid = b.objsubid AND NOT w.granted AND b.granted ORDER BY w.pid;"
```

**关键发现**: 发现多个会话处于‘active’状态，但执行时间不长。锁等待查询未发现明显的长时间阻塞链。怀疑是瞬时锁竞争或死锁。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01: 未发现持有锁时间极长的会话。, B3-RC-02: 查询pg_stat_activity和pg_locks未发现AccessExclusiveLock等待。

### 根因确认 [T+10m]

DBA检查数据库日志，寻找死锁相关记录。

**执行的命令**:

```sql
tail -n 1000 /var/log/gaussdb/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -A 20 -B 5 'deadlock detected'
```

**确认根因**: B3-RC-03
**证据**: 在日志中发现多条‘deadlock detected’记录。关键日志片段显示：事务A持有对订单表（order_tbl）行ID=1001的排他锁，并等待库存表（stock_tbl）行ID=2001的排他锁；而事务B持有对库存表行ID=2001的排他锁，并等待订单表行ID=1001的排他锁。两个事务的锁请求顺序相反，形成循环等待，触发死锁检测。应用代码审查确认，存在两个并发的业务逻辑：1. 先更新订单状态，再扣减库存；2. 先检查并锁定库存，再创建订单。在高并发下，这两个逻辑可能同时操作相同的订单和库存记录，导致锁序不一致。

### 修复措施

修复措施包括短期规避和长期代码优化。

**修复操作**:

- 1. 短期：建议应用为涉及多表更新的关键事务定义一个全局的锁获取顺序（例如，始终先锁订单表，再锁库存表），并在代码中遵循此顺序。
- 2. 长期：推动业务架构优化，考虑使用更细粒度的锁或乐观锁机制来减少锁冲突范围。
- 3. 监控：增加对数据库死锁发生频率的监控告警。
