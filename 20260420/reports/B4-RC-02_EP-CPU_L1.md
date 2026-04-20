# 慢查询耗尽线程池导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-02 — 大量慢查询长期占用线程 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `thread_pool_attr` = `16, 256`
  - `max_connections` = `1000`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-02 | RC | 大量慢查询长期占用线程 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-02** → **OB-015**: 多个复杂查询（如多表关联、大表聚合）执行时间过长，每个查询占用一个工作线程且不释放，导致活跃线程数迅速达到线程池配置的最大值，新连接请求无法获取线程资源。
- **OB-015** → **OB-016**: 活跃线程数达到上限后，所有线程都在并发执行计算密集型慢查询（如全表扫描、排序、哈希连接），持续消耗CPU资源，导致系统CPU使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示某CN节点的CPU使用率持续超过95%，持续时间超过15分钟。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录问题CN节点，首先检查系统负载和进程状态，然后连接数据库检查活跃会话和线程池状态。

**观察到的现象**: OB-015, OB-016, OB-018

**执行的命令**:

```sql
top -c -u gaussdba
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, application_name, state, query_start, query FROM dbe_perf.session_stat WHERE state != 'idle';"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) as active_threads FROM dbe_perf.thread_wait_status WHERE tid != 0;"
```

```sql
gsql -p 25308 -d postgres -c "SHOW thread_pool_attr;"
```

**关键发现**: 1. top命令显示多个gaussdb进程CPU占用率高。2. 查询dbe_perf.session_stat发现大量状态为'active'的会话，执行时间均超过5分钟，查询内容多为涉及大表的复杂关联和聚合。3. 查询dbe_perf.thread_wait_status显示活跃线程数（active_threads）为256，与参数thread_pool_attr中配置的最大工作线程数一致。4. 线程池队列中无等待线程，说明所有线程均已被占用。

**考虑的假设**: C1-RC-01, C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查执行计划，部分慢查询确实使用了全表扫描，但这是线程被占用的结果而非CPU高的直接原因。C1-RC-02（高并发短查询CPU争抢）：观察到的查询均为长查询，不符合短查询特征。

### 根因确认 [T+20m]

通过分析慢查询和线程池状态，确认根因是大量执行时间过长的慢查询占满了所有工作线程，导致线程池无空闲资源，这些被占用的线程持续进行高CPU消耗的计算，推高了整体CPU使用率。

**确认根因**: B4-RC-02
**证据**: 1. 活跃线程数达到配置上限（256）。2. 所有活跃线程对应的会话状态均为'active'，且查询执行时间均超过5分钟，属于慢查询。3. 这些慢查询的SQL文本显示涉及多张大表的全表扫描和哈希连接，是CPU密集型操作。4. 线程池队列为空，证明新请求已无法获取线程。

### 修复措施

采取紧急措施终止部分慢查询以释放线程，并长期优化问题SQL。

**修复操作**:

- 使用gsql连接数据库，通过`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE state = 'active' AND query_start < now() - interval '5 min';`终止部分长时间运行的慢查询，立即释放线程。
- 观察CPU使用率和活跃线程数下降，系统恢复响应。
- 收集问题SQL，分析执行计划，为相关表添加缺失的索引。
- 考虑调整`thread_pool_attr`参数以增加工作线程数，并设置`statement_timeout`参数防止查询无限期运行。
