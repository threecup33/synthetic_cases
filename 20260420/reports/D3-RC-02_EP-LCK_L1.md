# 因序列被删除引发的应用死锁故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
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
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **D3-RC-02** → **OB-010**: 应用会话A尝试删除一个正在被会话B使用的序列（例如作为默认值），会话B持有该序列上的AccessShareLock。会话A请求AccessExclusiveLock，被会话B阻塞，形成锁等待。
- **OB-010** → **OB-011**: 在会话A等待会话B释放序列锁的同时，会话B的后续操作（如插入数据）又需要获取被会话A的删除事务以某种方式（如外键约束、触发器）间接锁定的其他资源（如表上的RowExclusiveLock），形成循环等待，触发数据库死锁检测并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库死锁日志激增。应用日志同时报出大量‘deadlock detected’错误，导致部分订单提交事务失败。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先查询当前的锁等待和活动会话情况。

**观察到的现象**: OB-010, OB-011

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, relation::regclass, mode, granted, fastpath FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT pg_read_file(pg_current_logfile()) WHERE pg_read_file(pg_current_logfile()) LIKE '%deadlock%' ORDER BY mtime DESC LIMIT 1;"
```

**关键发现**: 1. 发现存在多个会话在等待`AccessExclusiveLock`，对象是一个名为`order_id_seq`的序列。2. 同时，持有该序列`AccessShareLock`的会话正在执行INSERT操作。3. 查看最新的死锁日志详情，显示死锁涉及两个会话：会话A（pid: 1001）等待序列`order_id_seq`的`AccessExclusiveLock`，会话B（pid: 1002）等待表`orders`上某个元组的`RowExclusiveLock`；而会话B持有序列锁，会话A持有表上的某个锁。

**考虑的假设**: B3-RC-01, B3-RC-03
**排除的假设**: B, 3, -, R, C, -, 0, 1, （, 长, 事, 务, 持, 锁, ）, ：, 检, 查, `, d, b, e, _, p, e, r, f, ., s, e, s, s, i, o, n, _, s, t, a, t, _, a, c, t, i, v, i, t, y, `, ，, 相, 关, 事, 务, 开, 始, 时, 间, 并, 不, 长, 。, B, 3, -, R, C, -, 0, 3, （, 锁, 顺, 序, 不, 一, 致, ）, ：, 死, 锁, 日, 志, 显, 示, 锁, 获, 取, 涉, 及, 序, 列, 和, 表, ，, 非, 典, 型, 的, 同, 类, 型, 多, 对, 象, 顺, 序, 问, 题, 。, 初, 步, 怀, 疑, 有, D, D, L, 操, 作, 介, 入, 。

### 根因确认 [T+15m]

深入分析死锁日志中的SQL语句和会话状态，定位引发DDL锁请求的源头。

**确认根因**: D3-RC-02
**证据**: 1. 根据死锁日志中的会话PID（1001），查询其完整历史SQL：`gsql -d postgres -c \"SELECT query FROM dbe_perf.session_stat_activity WHERE pid=1001;\"`，发现其正在执行 `DROP SEQUENCE order_id_seq CASCADE;`。2. 核查`order_id_seq`的使用情况：`gsql -d postgres -c \"SELECT tablename, column_name FROM information_schema.columns WHERE column_default LIKE '%order_id_seq%';\"`，确认该序列是`orders`表`id`字段的默认值`nextval('order_id_seq'::regclass)`。3. 因此，当会话B执行INSERT到`orders`表时，会调用`nextval`并在`order_id_seq`上持有`AccessShareLock`。此时会话A执行`DROP SEQUENCE`请求`AccessExclusiveLock`，被会话B阻塞。同时，会话A的删除事务（可能因为CASCADE或事务上下文）已持有`orders`表上的某些锁，与会话B后续需要的锁形成循环依赖，最终触发死锁。根因是应用错误地尝试删除一个正在被活跃事务引用的序列对象。

### 修复措施

1. 立即终止引发问题的DDL会话（pid: 1001）。2. 与应用开发团队确认，该删除操作为误执行，应取消。3. 加强运维流程，禁止在业务高峰时段执行高危DDL。4. 建议应用在类似操作前，先检查对象依赖关系并确保无活跃引用。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(1001);` 终止删除序列的会话。
- 通知应用团队回滚变更脚本。
- 在运维规范中增加DDL执行前检查清单。
