# 长连接内存泄漏引发OOM Kill后CPU过载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层存在内存泄漏的会话（长连接）持续运行，其进程的私有内存（非shared_buffers等）因代码缺陷或资源未释放而不断累积，导致进程的other内存使用率持续攀升。
- **OB-022** → **OB-019**: 多个存在内存泄漏的数据库后端进程（gaussdb）持续消耗内存，导致节点物理内存被耗尽。操作系统为回收内存以维持系统运行，触发了OOM Killer，强制终止了部分占用内存高的进程。
- **OB-019** → **OB-016**: OOM Killer终止了部分数据库后端进程，导致其上的客户端连接异常断开。应用连接池或客户端立即发起重连，短时间内创建大量新连接并执行查询，引发连接风暴和查询风暴。大量新进程启动和查询编译执行，导致CPU使用率瞬间飙升至90%以上并持续。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机CPU使用率持续超过95%的告警。通过gsql连接数据库，发现部分查询响应变慢，但数据库主备状态正常。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先排查高CPU的源头。登录主机，使用top命令确认是gaussdb进程组CPU使用率高。通过gsql连接数据库，查询当前活跃会话和资源消耗。

**观察到的现象**: OB-018, OB-019

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query, application_name FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pid, query_id, query, cpu_time FROM dbe_perf.session_stat ORDER BY cpu_time DESC LIMIT 10;"
```

**关键发现**: 发现大量state为‘active’的会话，其query字段显示为简单的业务查询（如`SELECT * FROM user WHERE id=?`），但CPU_TIME并不高。同时，通过`dmesg | tail -20`发现系统日志中有`"Out of memory: Killed process ... (gaussdb)"`的记录，表明不久前触发了OOM Killer。检查内存使用历史，发现内存在告警前曾持续缓慢增长直至耗尽。

**考虑的假设**: C1-RC-02, C2-RC-02
**排除的假设**: C1-RC-02 (高并发短查询CPU争抢): 虽然观察到大量活跃查询，但查询本身简单，且历史监控显示在CPU飙升前，QPS并无显著突增，不符合单纯查询风暴的特征。, C2-RC-02 (work_mem过大致并发内存消耗): 检查了work_mem配置(64MB)和当前并发数，计算出的最大潜在内存消耗远小于物理内存总量，且OOM日志显示是进程的私有内存持续增长导致。

### 根因确认 [T+25m]

聚焦于OOM Killer触发的根本原因。既然不是配置参数导致的一次性内存分配过高，则怀疑是进程内存泄漏。通过检查进程内存明细和长连接会话，定位泄漏源。

**确认根因**: C2-RC-03
**证据**: 1. 使用`ps aux | grep gaussdb`观察进程RES内存，并对比`gsql -c \"SELECT pg_backend_pid(), pg_stat_get_backend_idset() FROM generate_series(1, (SELECT count(*) FROM pg_stat_activity));\"`获取的会话PID，发现几个由特定应用服务（application_name标记）建立的、已持续运行数天的长连接，其对应的后端进程RES内存异常高（超过2GB），且仍在缓慢增长。
2. 查询`dbe_perf.session_memory`视图，确认这些长连接会话的`session_memory`和`session_memory_peak`极高，且`session_memory`接近`session_memory_peak`，说明内存未被释放。
3. 与应用开发团队确认，该应用服务在使用连接池时，错误地在会话级别缓存了大量中间数据且未正确释放，导致每个长连接会话内存持续泄漏。多个此类会话累积，最终耗尽了节点内存。

### 修复措施

修复应用层内存泄漏问题，并临时重启泄漏会话以快速释放内存。

**修复操作**:

- 1. 协调应用团队，定位并修复了应用代码中在数据库会话内不当缓存数据的逻辑。
- 2. 在业务低峰期，使用`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '[泄漏应用名]' AND state = 'idle';`终止已存在内存泄漏的空闲会话。
- 3. 建议应用优化连接池配置，避免过长的连接生命周期，并增加对会话内存使用的监控。
