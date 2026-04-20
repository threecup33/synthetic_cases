# 线程池配置不足导致业务高峰期连接排队积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `32`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池最大线程数（thread_pool_size）配置过低，当并发连接请求超过此数值时，所有可用线程立即被占满，导致活跃线程数达到配置上限。
- **OB-015** → **OB-014**: 由于所有活跃线程已被占用，新到达的客户端连接请求无法立即分配到工作线程，只能进入线程池的等待队列中排队，从而形成线程池队列积压。

## 诊断过程

### 告警触发 [T+0m]

业务高峰期，监控系统告警显示应用连接数据库的平均响应时间显著升高，部分应用日志报错显示连接超时。DBA登录CN节点，通过gsql连接时也感受到明显延迟。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先检查CN节点的系统资源使用情况，发现CPU和内存使用率均处于正常范围，排除资源瓶颈。接着检查数据库内部状态，查询线程池和连接信息。

**观察到的现象**: OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_count, state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SHOW thread_pool_size;"
```

```sql
gsql -d postgres -c "SHOW max_connections;"
```

**关键发现**: `dbe_perf.thread_wait_status` 视图显示大量会话状态为 `thread pool queue`。`pg_stat_activity` 显示 `active` 状态的会话数稳定在32个，与 `thread_pool_size` 配置值一致，而 `idle` 状态的会话数很少。`thread_pool_size` 配置为32，`max_connections` 为1000。

**考虑的假设**: B4-RC-02, B4-RC-01
**排除的假设**: B4-RC-02 (大量慢查询长期占用线程)：通过 `pg_stat_activity` 查看 `active` 会话的执行语句，发现大部分是正常的业务查询，执行时间在几十到几百毫秒，未发现长时间运行的慢查询独占线程。

### 根因确认 [T+15m]

结合监控数据和配置信息，确认根因为线程池大小配置不足。业务高峰期的并发请求数远超线程池容量，导致请求排队。

**确认根因**: B4-RC-01
**证据**: 关键证据：1. `SHOW thread_pool_size;` 返回值为32。2. `pg_stat_activity` 中 `active` 状态的会话数持续为32，达到配置上限。3. `dbe_perf.thread_wait_status` 中大量会话处于 `thread pool queue` 状态。这三者共同指向线程池容量是瓶颈。

### 修复措施

根据服务器CPU核心数（64核）和业务并发模型，动态调整线程池大小配置，并观察业务响应时间。

**修复操作**:

- 使用 gsql 执行 `ALTER SYSTEM SET thread_pool_size TO '128';` 在线调整参数。
- 执行 `SELECT pg_reload_conf();` 使配置生效。
- 监控 `dbe_perf.thread_wait_status` 视图，确认队列积压现象消失。
- 观察应用连接响应时间监控，确认恢复正常。
