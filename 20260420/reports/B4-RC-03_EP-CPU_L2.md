# 长事务阻塞线程池引发CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `thread_pool_attr` = `'16,2,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-03** → **OB-015**: 多个长事务（例如未提交的批量数据操作）持续占用数据库连接和线程池中的工作线程，导致活跃线程数长时间维持在配置上限，无法释放给新请求使用。
- **OB-015** → **OB-014**: 由于所有活跃线程都被长事务占用，新的客户端连接请求无法立即获得工作线程进行处理，只能在线程池队列中排队等待，导致队列长度不断积压。
- **OB-014** → **OB-016**: 积压的查询请求在队列中等待，一旦有线程释放，大量等待的查询会立即被调度执行，导致CPU瞬间被大量并发执行的查询任务抢占，引发CPU使用率持续高位运行。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接数据库，执行简单查询也感觉响应迟缓。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是业务查询负载突增或存在大量复杂计算。登录数据库主节点，使用gsql连接，检查当前活跃会话和线程池状态。

**观察到的现象**: OB-015, OB-014, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -p 26000 -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT nodename, thread_pool_info FROM pg_stat_threadpool;"
```

**关键发现**: 1. top命令显示多个gaussdb进程CPU占用高。2. pg_stat_activity显示大量状态为'active'的会话。3. thread_pool_info显示'busy_thread_num'为64（达到配置的最大活跃线程数），'waiting_task_cnt'队列积压超过100。

**考虑的假设**: C1-RC-01, C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_activity中当前执行的SQL，并未发现异常的全表扫描语句。C1-RC-02（高并发短查询）：CPU高负载持续且稳定，不符合短查询突发特征，且线程池队列积压表明请求无法及时得到处理。B4-RC-02（大量慢查询）：虽然存在慢查询，但核心问题是所有线程被占用且不释放，重点检查占用线程的会话状态。

### 根因确认 [T+20m]

深入分析占用活跃线程的会话，发现根源在于几个长时间运行且未提交的事务。

**确认根因**: B4-RC-03
**证据**: 执行查询：`gsql -d postgres -p 26000 -c "SELECT pid, state, query_start, xact_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start;"`。发现多个会话的xact_start时间在30分钟以前，状态为'active'，执行的是同一个批量UPDATE语句的一部分。这些长事务持有着工作线程，导致线程池被耗尽。进一步检查`pg_locks`视图，确认这些事务持有大量行锁，但并未阻塞其他会话（无锁等待），只是单纯地不释放线程资源。

### 修复措施

定位到具体的长事务后，与业务方确认该批量操作可以中断。选择在业务低峰期，终止这些长事务以释放线程资源。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid);`命令，终止已确认可中断的几个长事务会话。
- 观察线程池状态`pg_stat_threadpool`，看到busy_thread_num下降，waiting_task_cnt队列快速被清空。
- 监控CPU使用率在几分钟内回落至正常水平（30%以下）。
- 与开发团队复盘，建议对大批量数据操作进行分批提交，并设置合理的statement_timeout。
