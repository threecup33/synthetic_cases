# 存储过程死循环导致线程池耗尽与连接积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16, 100'`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 一个被频繁调用的存储过程内部存在逻辑错误，导致其进入无限循环状态。该存储过程一旦被会话执行，便会持续占用CPU和线程资源，无法正常结束，表现为查询长时间处于‘active’状态且无任何进展。
- **OB-005** → **OB-014**: 多个会话并发调用该有问题的存储过程，导致多个线程被这些永不结束的查询长期占用。由于线程池大小有限，活跃线程数很快达到上限，后续新的连接请求无法获取到线程资源，只能在队列中等待，形成积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示应用端大量数据库连接请求超时或被拒绝。通过gsql连接数据库时，连接建立缓慢。检查数据库监控，发现线程池等待队列长度持续处于高位。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录主库，首先检查当前活跃会话状态，以确认是否有慢查询或锁竞争导致线程被长时间占用。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query, query_start, now()-query_start as duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_count FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT count(*) as waiting_count FROM dbe_perf.session WHERE state='idle in transaction' OR wait_status='acquire lwlock';"
```

**关键发现**: 发现大量会话（超过线程池大小）的state为‘active’，且执行时间（duration）极长（数小时），但执行的SQL语句看起来是一个简单的存储过程调用 `CALL proc_calculate_bonus(...)`。这些会话的CPU使用率（通过OS命令top查看对应PID）持续在100%附近。没有观察到明显的锁等待（wait_event为空）。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：排除，因为查询 `SELECT * FROM pg_locks WHERE pid IN (...)` 显示这些长时间运行的会话并未持有或等待任何行锁或对象锁。, B2-RC-02：排除，因为通过 `iostat -x 1` 观察磁盘I/O，并未发现持续高await或高利用率，且这些会话的等待事件并非I/O相关。

### 根因确认 [T+25m]

怀疑是存储过程 `proc_calculate_bonus` 内部逻辑问题。为了验证，尝试分析该存储过程的执行逻辑。由于无法直接终止占用线程的会话（避免业务影响），决定在测试环境复现。通过日志和代码审查，定位到问题。

**确认根因**: B2-RC-04
**证据**: 1. 获取存储过程定义：`gsql -d postgres -c "\sf proc_calculate_bonus"`。
2. 审查代码发现，其中包含一个基于游标的循环，循环终止条件依赖于一个被循环内修改的变量，但由于逻辑错误，该变量在某些业务数据条件下永远不会达到终止值，导致无限循环。
3. 在测试库使用生产数据样本执行该存储过程，可稳定复现CPU 100%且永不返回的现象，与生产现象一致。

### 修复措施

修复存储过程中的逻辑错误，并紧急处理生产环境已僵死的会话。

**修复操作**:

- 1. 在业务低峰期，使用 `SELECT pg_terminate_backend(pid)` 分批终止所有正在执行问题存储过程的会话，释放线程池资源。
- 2. 开发修复后的存储过程版本，并经过充分测试。
- 3. 在数据库中替换有缺陷的存储过程定义：`gsql -d postgres -f fixed_proc_calculate_bonus.sql`。
- 4. 建议业务方在存储过程开发中增加超时控制或更严谨的循环边界检查。
