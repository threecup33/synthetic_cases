# 线程池配置不足导致CN节点CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `2000`
  - `cpu_cores` = `32`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-01** → **OB-015**: 线程池大小（thread_pool_size）配置过低，导致系统无法为所有并发请求分配工作线程。当并发请求数超过线程池容量时，活跃线程数立即达到配置上限，新请求只能排队等待。
- **OB-015** → **OB-016**: 由于活跃线程数已达上限，所有可用的工作线程都在满负荷处理请求，没有空闲线程。这些线程持续执行查询逻辑（如解析、优化、数据访问、计算），导致CPU资源被完全占用，使用率持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示CN-01节点的CPU使用率持续超过95%，持续时间超过10分钟。通过gsql连接到CN-01，执行简单查询（如SELECT 1）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是业务负载突增或存在大量复杂查询。通过gsql连接到CN-01，查询当前活跃会话和线程池状态。

**观察到的现象**: OB-015

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -p 25308 -c "SHOW thread_pool_size;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
top -H -p `head -1 $GAUSSHOME/bin/gs_ctl status | grep -oP 'PID:\s*\K\d+'`
```

**关键发现**: 1. 活跃会话数约180个，但`dbe_perf.global_threadpool_status`显示`active_thread_count`稳定在16（等于thread_pool_size配置），`waiting_task_count`持续在160以上。2. `thread_wait_status`显示大量会话状态为`thread pool wait`。3. top命令显示GaussDB进程下所有工作线程CPU使用率都很高，且线程数稳定在配置值附近。

**考虑的假设**: C1-RC-02, B4-RC-02
**排除的假设**: C1-RC-02（高并发短查询CPU争抢）：虽然CPU高，但检查`dbe_perf.statement`视图，并未发现大量超短耗时（<10ms）的查询。同时，线程池排队现象表明瓶颈在于线程资源，而非纯粹的CPU计算竞争。, B4-RC-02（大量慢查询长期占用线程）：检查长时间运行的会话，发现其执行的SQL本身并不复杂，且`dbe_perf.thread_wait_status`显示它们大部分时间在等待线程分配，而非在执行。慢查询是结果，不是原因。

### 根因确认 [T+15m]

结合线程池状态和系统配置，确认根因。

**确认根因**: B4-RC-01
**证据**: 关键证据：1. `SHOW thread_pool_size;`返回值为16。2. 服务器CPU核数为32。3. `dbe_perf.global_threadpool_status`中`active_thread_count`恒等于16，`waiting_task_count`远大于0。这表明线程池大小（16）远小于系统可用的CPU并行能力（32核），也远小于实际并发请求数（~180）。当业务并发量上升时，线程池立即成为瓶颈，所有线程满负荷运行导致CPU使用率100%，同时大量请求在队列中等待，整体响应时间变差。

### 修复措施

动态调整线程池大小，并评估长期配置。

**修复操作**:

- 使用gsql执行动态修改（需重启生效的参数将在后续计划重启中应用）：`gsql -d postgres -p 25308 -c "ALTER SYSTEM SET thread_pool_size TO 32;"`
- 执行`gs_ctl reload`使部分参数生效（thread_pool_size为静态参数，需重启生效，但先执行重载检查配置语法）。
- 在业务低峰期，计划重启CN-01节点使新配置生效：`gs_ctl restart -D $GAUSSDATA -M primary`。
- 重启后监控显示`active_thread_count`上限变为32，`waiting_task_count`降至个位数，CPU使用率稳定在70%-80%，业务响应时间恢复正常。
- 根据业务峰值和CPU核数，将生产环境所有CN节点的`thread_pool_size`参数统一调整为`cpu_cores * 0.8`（取整）。
