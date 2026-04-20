# 并发插入违反唯一键约束引发的死锁

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-04_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-04 — 约束冲突（唯一键/外键） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `deadlock_timeout` = `1s`
  - `log_lock_waits` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-04 | RC | 约束冲突（唯一键/外键） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-04** → **OB-010**: 应用并发执行违反唯一键约束的INSERT语句，导致多个事务同时尝试插入相同键值。第一个成功的事务持有该行的行级排他锁（RowExclusiveLock），后续事务因等待该锁而被阻塞，形成锁等待。
- **OB-010** → **OB-011**: 当两个或多个被阻塞的事务，其等待的锁资源形成循环依赖时（例如，事务A持有行R1的锁并等待行R2的锁，事务B持有行R2的锁并等待行R1的锁），GaussDB的死锁检测器（deadlock_timeout后触发）会检测到死锁，并选择其中一个事务回滚以打破循环，同时在pg_log中记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务请求因数据库死锁而失败。DBA登录数据库主节点，检查pg_log目录下的最新日志，发现存在死锁记录。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA首先通过系统视图查看当前的锁等待和活动会话情况，以定位涉及死锁的具体对象和会话。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state = 'active' AND query LIKE '%INSERT%';"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, pid, mode, granted FROM dbe_perf.locks WHERE pid IN (SELECT pid FROM dbe_perf.session_stat WHERE state = 'active') AND mode LIKE '%Exclusive%' ORDER BY relation;"
```

```sql
gsql -d postgres -c "SELECT w.pid AS waiting_pid, w.query AS waiting_query, b.pid AS blocking_pid, b.query AS blocking_query FROM dbe_perf.waiting w JOIN dbe_perf.threads b ON w.block_sessionid = b.sessionid;"
```

**关键发现**: 发现多个活跃会话正在执行向同一张表（`orders`）的INSERT操作，且存在明显的锁等待链。等待的锁模式为`RowExclusiveLock`。阻塞查询和被阻塞查询的SQL文本高度相似，都包含`ON CONFLICT DO NOTHING`子句。

**考虑的假设**: B3-RC-01, B3-RC-04
**排除的假设**: B3-RC-01（长事务未及时提交持锁）：检查发现所有涉及的事务都是短事务，执行时间很短。B3-RC-04（大批量更新未分批执行）：涉及的操作为INSERT，且单次插入数据量很小。

### 根因确认 [T+15m]

DBA进一步分析死锁日志的详细内容和表结构，以确定死锁的根本原因。

**确认根因**: D3-RC-04
**证据**: 1. 分析死锁日志文件（`/gaussdb/data/db1/pg_log/postgresql-2024-*.log`），日志明确显示死锁涉及`orders`表的唯一键约束`orders_order_no_key`。等待图显示事务T1持有`orders`表某行的锁并等待另一行的锁，事务T2持有T1等待的那行的锁并等待T1持有的那行的锁。
2. 检查`orders`表结构：`CREATE TABLE orders (id SERIAL PRIMARY KEY, order_no VARCHAR(50) UNIQUE NOT NULL, ...);`。
3. 与应用开发人员确认，业务逻辑是在高并发场景下，多个请求可能同时尝试插入`order_no`相同的订单记录（例如，因前端重复提交或消息队列重复消费）。应用使用`INSERT ... ON CONFLICT DO NOTHING`来处理潜在的冲突。然而，当两个事务并发插入同一个不存在的`order_no`时，它们都会通过唯一性检查（因为此时该键值在索引中尚不存在），然后尝试获取目标数据页上的排他锁以插入行。如果两个事务尝试插入的`order_no`哈希到不同的数据页，就可能形成交叉等待，触发死锁检测。

### 修复措施

修复措施包括应用层防重和调整数据库处理策略。

**修复操作**:

- 1. 应用层修复：在业务逻辑入口增加分布式锁或幂等性校验，确保同一`order_no`在短时间内只有一个处理线程。
- 2. 数据库层调整：评估将`INSERT ... ON CONFLICT DO NOTHING`改为先使用`SELECT FOR UPDATE SKIP LOCKED`在应用层序列化尝试的可行性，或在极端情况下对`orders`表的相关插入操作进行应用层串行化。
- 3. 监控：加强对`dbe_perf.locks`和死锁日志的监控告警。
