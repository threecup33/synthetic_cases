# 存储过程死循环导致线程池耗尽与连接积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-THR_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_worker` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 应用程序调用了一个存在逻辑错误的存储过程，该过程内部因条件判断错误进入了无限循环，导致执行该过程的SQL会话在数据库层面长时间处于‘active’状态且无法完成。
- **OB-005** → **OB-015**: 多个并发会话同时调用该有问题的存储过程，每个会话都会启动一个数据库工作线程（backend process）并陷入死循环。这些线程因无法结束而长期占用线程池资源，导致活跃线程数迅速达到max_connections或thread_pool_worker配置的上限。
- **OB-015** → **OB-014**: 当所有工作线程都被死循环会话占用后，新的客户端连接请求无法立即分配到工作线程，只能进入线程池的等待队列，形成积压，表现为连接延迟或连接被拒绝的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库连接池队列积压，大量应用连接超时或被拒绝。通过gsql连接主库时也感受到明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主库，首先检查数据库连接和线程状态。发现大量活跃会话，且其状态长时间无变化。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_count FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT count(*) as total_count FROM pg_stat_activity;"
```

**关键发现**: 发现超过450个会话状态为‘active’，且其中约400个会话的持续时间（duration）已超过10分钟，执行的查询均为对同一个存储过程‘proc_calculate_bonus’的调用。这些会话的query_start时间相近。活跃会话数已接近max_connections上限。

**考虑的假设**: B2-RC-01, B2-RC-02, B2-RC-04
**排除的假设**: B2-RC-01：检查pg_locks视图，未发现这些长时间运行的会话持有或等待行锁，排除了锁等待阻塞。, B2-RC-02：检查dbe_perf.statement视图和OS iostat，未发现这些会话有显著的物理读或I/O等待，CPU使用率虽高但均匀，排除了I/O资源争抢导致的排队。

### 根因确认 [T+15m]

聚焦于有问题的存储过程。通过查询系统表获取其定义，并尝试分析其逻辑。同时，在测试环境复现调用。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT prosrc FROM pg_proc WHERE proname = 'proc_calculate_bonus';"
```

```sql
gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%' AND pid <> pg_backend_pid() LIMIT 1;" (在测试会话上执行，用于释放一个线程以便分析)
```

```sql
在测试库中创建同结构测试表，并模拟调用 proc_calculate_bonus。
```

**确认根因**: B2-RC-04
**证据**: 分析存储过程‘proc_calculate_bonus’的源代码，发现其中包含一个基于游标的循环，循环的退出条件依赖于一个被错误初始化的局部变量，导致循环条件永远为真。在测试库中调用该过程后，会话立即进入‘active’状态且CPU持续占用，无法自行退出，完美复现了生产现象。确认根因为存储过程内部的逻辑错误导致死循环。

### 修复措施

紧急终止问题会话以释放线程池资源，修复存储过程逻辑错误，并加强代码审核。

**修复操作**:

- 使用‘SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE query LIKE '%proc_calculate_bonus%’ AND state='active';’ 批量终止所有执行问题存储过程的会话。
- 线程池资源释放后，连接队列积压告警自动消除。
- 联系开发人员修复‘proc_calculate_bonus’存储过程中的循环退出条件逻辑。
- 将修复后的存储过程在业务低峰期部署上线。
- 建议在存储过程中增加超时控制逻辑，并完善上线前的代码评审流程。
