# 长事务阻塞线程池导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `5000`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B4-RC-03** → **OB-015**: 应用端存在未提交的长事务（如未提交的批量数据处理），这些事务持续占用数据库会话和线程池中的工作线程。由于线程池采用固定大小（如thread_pool_size=64），被长事务占用的线程无法释放，无法处理新的查询请求。
- **OB-015** → **OB-004**: 当活跃线程数达到线程池配置上限后，新的查询请求无法立即获取到工作线程，只能在队列中等待。这导致查询请求的整体响应时间（RT）从正常的毫秒级急剧上升到数秒甚至数十秒，表现为应用端大量查询超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，核心交易系统的数据库查询平均响应时间（P99）从平日的50ms左右突然飙升至5秒以上，大量前端请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查系统负载和会话状态，排除CPU、内存、I/O等基础资源瓶颈。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_threads FROM dbe_perf.thread_wait_status WHERE thread_status != 'wait cmd';"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 1. 发现大量会话状态为‘idle in transaction’。2. 活跃线程数（active_threads）显示为64，恰好等于thread_pool_size的配置值。3. 存在数个已运行超过30分钟且状态为‘active’的事务，这些事务来自同一个应用IP，执行的是复杂的UPDATE操作但未提交。

**考虑的假设**: B4-RC-01, B4-RC-02, B4-RC-03
**排除的假设**: B4-RC-01（线程池大小配置不足）：检查thread_pool_size历史配置，近期未变更，且平日峰值负载下线程池使用率仅50%，配置本身是充足的。, B4-RC-02（大量慢查询长期占用线程）：通过查询dbe_perf.statement，未发现大量新的、执行时间特别长的慢查询语句。当前的慢查询主要是那些被阻塞在队列中的新请求。

### 根因确认 [T+20m]

进一步分析长时间运行的事务，确认其阻塞了线程池资源。

**确认根因**: B4-RC-03
**证据**: 1. 执行 `SELECT pid, application_name, client_addr, xact_start, query_start, state, query FROM pg_stat_activity WHERE backend_xid IS NOT NULL ORDER BY xact_start;` 发现3个来自应用服务器（10.1.2.100）的事务，xact_start时间在30分钟前，状态为‘active’，正在执行大批量数据UPDATE。2. 这些事务持有的线程ID在thread_wait_status中显示状态为‘running’。3. 由于thread_pool_size=64，这3个长事务占用了3个工作线程且永不释放，导致可用工作线程减少。当并发请求稍高时，剩余61个线程被快速占满，后续所有请求均进入队列等待，引发响应时间飙升。根本原因是应用逻辑缺陷，在进行大批量操作时未设置合理的超时和提交点，形成了‘僵尸’长事务。

### 修复措施

紧急终止长事务以释放线程池资源，并推动应用修复。

**修复操作**:

- 1. 在确认业务可接受后，使用 `SELECT pg_terminate_backend(pid);` 终止已识别的3个长事务进程。
- 2. 观察线程池状态，活跃线程数立刻下降，队列中的查询被迅速处理，响应时间恢复正常。
- 3. 与开发团队沟通，修复应用代码：a) 为批量操作增加分批次提交逻辑。b) 在应用层设置事务超时。c) 考虑使用`SET session_timeout`在数据库会话层面设置超时。
