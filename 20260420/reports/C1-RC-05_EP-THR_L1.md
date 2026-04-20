# 报表查询并发高峰导致线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-05_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | C1-RC-05 — 大量复杂排序/聚合并发执行 |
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
  - `max_connections` = `1000`
  - `thread_pool_workers` = `32`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **C1-RC-05** → **OB-016**: 多个业务会话同时执行包含复杂排序（ORDER BY）和聚合（GROUP BY）的报表查询，这些查询在内存中执行大量计算，导致数据库进程CPU使用率被持续拉高。
- **OB-016** → **OB-014**: CPU资源被高计算负载的查询完全占用，导致每个查询的执行时间显著延长，线程池中的工作线程被长时间占用而无法释放，新到达的查询请求因无可用线程而进入等待队列，形成积压。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库连接池出现大量排队，应用日志反馈部分报表查询响应超时，新连接建立缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库CN节点，首先检查线程池状态和活跃会话。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT waiting_reason, count(*) FROM dbe_perf.waiting_on_lock GROUP BY waiting_reason;"
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task | awk '{print $1}'`
```

**关键发现**: 1. `dbe_perf.waiting_on_lock` 中未发现大量锁等待。2. `pg_stat_activity` 显示大量活跃会话的查询状态为 `active`，且查询内容多为包含 `ORDER BY` 和 `GROUP BY` 的复杂报表SQL。3. `top` 命令显示 `gaussdb` 进程的多个线程CPU使用率接近100%，系统整体 `load average` 远高于CPU核数。

**考虑的假设**: B4-RC-01, B2-RC-01, C1-RC-05
**排除的假设**: B4-RC-01 (线程池大小配置不足)：检查配置 `thread_pool_workers=32`，在非高峰时段是充足的，排除静态配置问题。, B2-RC-01 (等待行锁被其他事务阻塞)：`waiting_on_lock` 视图和 `pg_stat_activity` 的 `wait_event` 字段均未显示典型的锁等待事件，排除锁竞争。

### 根因确认 [T+15m]

进一步分析当前高CPU消耗的SQL语句，确认其执行计划。

**确认根因**: C1-RC-05
**证据**: 使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析几个长时间运行的报表查询，发现其执行计划中包含 `Sort` 和 `HashAggregate` 节点，且 `EXCLUSIVE_TIME` 占比极高。同时，查询 `dbe_perf.session_stat` 或 `pg_stat_statements`（若已安装），发现同一时段内，执行时间最长的Top SQL均为这些复杂报表查询，且并发执行数从平时的个位数激增至20+。这证实了根因是大量消耗CPU的排序聚合查询并发执行，耗尽了CPU资源，进而导致线程池工作线程被长时间占用，引发队列积压。

### 修复措施

临时限流并优化查询，长期规划资源隔离。

**修复操作**:

- 1. 紧急通过应用侧或数据库资源管理（如使用`gs_resgroup`）对报表类查询进行并发度限制。
- 2. 对关键报表查询进行优化，检查是否可添加更有效的索引来避免全表排序，或调整`work_mem`参数使排序/哈希操作更多在内存中完成。
- 3. 建议业务将批量报表查询任务调度至业务低峰期执行。
- 4. 长期考虑对报表查询和OLTP查询使用不同的资源池进行隔离。
