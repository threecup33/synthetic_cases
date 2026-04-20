# 业务高峰DDL加列操作引发全库查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B3-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B3-RC-02 — DDL操作与DML争AccessExclusiveLock |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `thread_pool_attr` = `'16,2,(cpubind:0-3)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B3-RC-02** → **OB-010**: 业务高峰期间，运维人员对核心业务表执行了ALTER TABLE ADD COLUMN操作，该DDL需要获取AccessExclusiveLock。与此同时，大量并发的DML（如INSERT, UPDATE）正在该表上运行，这些DML需要获取RowExclusiveLock。AccessExclusiveLock与RowExclusiveLock互斥，导致DML操作被阻塞，形成锁等待队列。
- **OB-010** → **OB-012**: 由于DDL操作执行时间较长（例如，表很大或包含索引重建），被阻塞的DML事务等待锁的时间超过了数据库配置的lock_timeout（例如默认的1分钟），导致这些等待的事务被强制取消，并抛出锁超时错误。
- **OB-012** → **OB-005**: 锁超时的事务被取消后，应用通常会重试。重试的事务再次进入锁等待队列，等待同一个AccessExclusiveLock。只要DDL未完成，这些重试的事务就会持续处于‘running’状态但无实际进展，因为它们在等待锁。
- **OB-005** → **OB-014**: 大量重试的事务长时间占用数据库连接和线程池中的工作线程，导致新的业务请求无法获取到可用的工作线程，只能在队列中等待，形成线程池队列积压。
- **OB-014** → **OB-004**: 线程池队列积压导致用户请求的整体处理延迟增加。即使那些不涉及被锁表的查询，也可能因为无法及时获取工作线程而排队等待，最终表现为所有查询的响应时间（P99）普遍升高，触发应用超时告警。

## 误导假设

### 假设 1: B3-RC-01 — 长事务未及时提交持锁

- 支持该假设的 OB: OB-010, OB-012
- 排除证据: 通过查询`dbe_perf.wait_events`和`pg_stat_activity`视图，发现大量等待事件为`relation`类型，且`pg_locks`视图显示阻塞锁的`mode`为`AccessExclusiveLock`，`locktype`为`relation`。进一步查询`pg_stat_activity`中持有该锁的会话，发现其`query`字段显示为`ALTER TABLE ... ADD COLUMN ...`，而非一个长时间运行的DML事务。同时，检查`pg_stat_activity`中`state='idle in transaction'`的会话，未发现长时间未提交的事务。这排除了长事务持锁的假设，确认是DDL操作引发的锁竞争。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，用户投诉核心交易页面加载缓慢。DBA查看数据库监控大盘，发现主库的P99查询响应时间从平时的50ms陡增至5s以上，且持续攀升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql连接，检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name NOT LIKE '%gaussdb%' GROUP BY state;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, usename, pid, state, query FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT wait_event, count(*) FROM dbe_perf.wait_events GROUP BY wait_event ORDER BY count DESC;"
```

**关键发现**: 发现大量会话状态为`active`，但`wait_event`为`relation`。同时，`pg_stat_activity`中看到多个会话的查询状态长时间不变，且查询内容为对同一张业务表`t_order`的INSERT操作。初步怀疑是锁等待。

**考虑的假设**: B3-RC-01, B3-RC-02
**排除的假设**: B3-RC-01 — 初步查看未发现明显的`idle in transaction`长事务。

### 根因确认 [T+10m]

为了定位锁的持有者，DBA深入查询锁信息。

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT locktype, database, relation::regclass, mode, granted, pid FROM pg_locks WHERE relation = 't_order'::regclass AND mode = 'AccessExclusiveLock';"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query_start, state_change, query FROM dbe_perf.session_stat_activity WHERE pid = <上一步查出的pid>;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, mode, granted, waitstart FROM dbe_perf.locks WHERE relation = (SELECT oid FROM pg_class WHERE relname = 't_order') ORDER BY waitstart;"
```

**确认根因**: B3-RC-02
**证据**: 查询结果显示，一个会话（pid=7890）在`t_order`表上持有一个`AccessExclusiveLock`，且其执行的SQL为`ALTER TABLE t_order ADD COLUMN new_remark text DEFAULT '';`。同时，`dbe_perf.locks`视图显示有超过100个会话正在等待该表上的`RowExclusiveLock`，等待时间均已超过30秒。这直接证实了DDL操作（加列）与并发的DML操作发生了严重的锁竞争。检查`thread_pool_status`视图，发现工作线程全忙，队列深度达到50+。

### 修复措施

与业务和运维团队沟通后，采取紧急措施并制定规范。

**修复操作**:

- 1. 紧急评估：由于DDL已执行一段时间，回退成本高。与业务方确认该DDL非紧急需求后，决定由DBA在gsql中执行`SELECT pg_cancel_backend(7890);`终止该DDL会话。
- 2. 锁释放后，监控显示被阻塞的DML事务迅速完成，线程池队列清空，P99响应时间在1分钟内恢复正常。
- 3. 制定运维规范：禁止在业务高峰时段（09:00-18:00）对核心表执行DDL。必须执行的DDL，需在变更窗口（如凌晨）进行，并使用`LOCK TIMEOUT`参数（如`SET lock_timeout = '5s';`）避免长时间阻塞。
- 4. 对大型表加列等可能耗时长的DDL，建议先评估使用`ALTER TABLE ... ADD COLUMN ... NOT NULL DEFAULT ...`对性能的影响，或在测试环境模拟。
