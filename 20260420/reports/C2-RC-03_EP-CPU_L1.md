# 长连接内存泄漏触发OOM Killer导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`
  - `session_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-03** → **OB-019**: 应用层存在内存泄漏的会话（长连接）持续运行，其占用的内存（如会话上下文、游标缓存）随执行次数线性增长且不释放，最终导致数据库进程总内存占用超过操作系统限制，触发OOM Killer。
- **OB-019** → **OB-016**: OOM Killer强制终止了部分数据库后台进程（如WAL writer、checkpointer）或工作进程。这些关键进程被杀死后，数据库需要重启它们并恢复状态，此过程消耗大量CPU资源，同时业务查询因等待资源而堆积，进一步推高CPU使用率。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。通过gsql连接数据库执行简单查询（如SELECT 1;）响应明显变慢。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

首先怀疑是业务查询负载突增或执行计划突变。登录问题节点，使用top命令确认是数据库进程（gaussdb）占用CPU过高。通过gsql连接，查询活跃会话和资源等待情况。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

**关键发现**: 1. top显示gaussdb进程CPU占用率在85%-98%之间波动，但load average并未极端高。2. pg_stat_activity显示有大量‘active’状态的查询，但查询文本多为常规业务SQL，无明显异常。3. wait_events视图未显示明显的锁或I/O等待。此时注意到系统日志（/var/log/messages）中有‘Out of memory: Killed process’的记录，时间点与CPU开始飙升的时间吻合。

**考虑的假设**: C1-RC-01, C1-RC-02, C2-RC-03
**排除的假设**: C1-RC-01 (大量并发全表扫描)：通过检查pg_stat_activity中的查询和pg_stat_statements（如果启用），未发现大量新增的全表扫描语句。, C1-RC-02 (高并发短查询CPU争抢)：并发连接数检查（SELECT count(*) FROM pg_stat_activity WHERE state='active';）处于正常水平，未显著高于平日。

### 根因确认 [T+25m]

聚焦于OOM事件。检查数据库内存使用和操作系统内存历史。

**确认根因**: C2-RC-03
**证据**: 1. 检查系统日志确认OOM Killer杀死了gaussdb的子进程（PID与pg_stat_activity中消失的进程匹配）。2. 查询数据库内存动态视图：`gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY usedsize DESC LIMIT 20;"` 发现有几个来自同一应用IP、已持续运行数天的会话，其‘used memory’异常高（达到数百MB），且内存使用量（usedsize）远高于其他同类会话。这些会话对应的查询在业务上是一个周期性调用的存储过程。3. 进一步跟踪，在OOM发生前，通过历史监控数据看到该节点的可用内存（free + buffer/cache）呈线性下降趋势，直至触底，随后发生OOM和CPU飙升。结合应用日志分析，确认该存储过程在循环中未正确释放游标或临时内存上下文，导致每次执行都在连接生命周期内‘泄漏’少量内存。

### 修复措施

修复内存泄漏问题并重启受影响会话。

**修复操作**:

- 1. 联系应用开发团队，定位并修复存储过程中的内存泄漏代码（确保游标关闭、临时上下文重置）。
- 2. 为避免立即影响业务，通过`SELECT pg_terminate_backend(pid);`命令终止已识别出的几个高内存泄漏会话。
- 3. 观察系统内存和CPU使用率，在泄漏会话被终止后，内存使用停止增长并缓慢回落，CPU使用率在几分钟内降至正常水平（<30%）。
- 4. 建议应用侧优化连接管理，对长时间运行的会话设置合理的超时（session_timeout）或定期重连。
