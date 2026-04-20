# 长连接内存泄漏引发OOM杀进程，导致系统负载与CPU使用率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`
  - `work_mem` = `64MB`
  - `enable_thread_pool` = `on`
  - `memory_detail_directory` = `/dev/shm`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层长连接池中的连接未正确释放，导致连接持有的会话内存（如游标缓存、查询计划缓存）持续累积，无法被操作系统回收，表现为进程的‘other’内存（非shared_buffers）使用率不断攀升。
- **OB-022** → **OB-019**: 进程‘other’内存持续泄漏，最终耗尽系统可用物理内存，触发Linux OOM Killer机制，随机选择并杀死占用内存高的进程以释放内存。
- **OB-019** → **OB-005**: OOM Killer杀死了部分关键的数据库后台进程（如WAL writer、checkpointer）或应用连接进程，导致依赖这些进程的查询事务被挂起，无法继续执行，表现为语句长时间处于‘running’状态但无进展。
- **OB-005** → **OB-017**: 大量查询语句被挂起，但其对应的数据库进程（gsql或CN进程）并未退出，持续占用系统进程槽位。同时，应用端因查询未返回而不断发起重试，创建新的连接和进程，导致系统负载（load average）中的可运行进程和不可中断睡眠进程数激增，远超CPU核数。
- **OB-017** → **OB-016**: 极高的系统负载导致CPU调度器需要频繁进行上下文切换，以管理远多于CPU核心数量的活跃/等待进程。大量的上下文切换开销和进程调度竞争，使得CPU大部分时间消耗在内核态，用户态有效计算时间占比下降，但整体CPU使用率因系统繁忙而持续处于高位。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-022, OB-019
- 排除证据: 通过 `gsql -c "SHOW shared_buffers;"` 检查，发现 shared_buffers 配置为 16GB，而服务器总内存为 64GB，占比25%，处于合理范围。同时，使用 `free -h` 和 `cat /proc/meminfo` 观察，发现 `MemAvailable` 极低且 `Slab` 和 `SUnreclaim` 内存异常高，指向进程内存泄漏，而非 shared_buffers 挤占。使用 `pidstat -r -p <gaussdb_pid> 1` 监控数据库主进程，其常驻内存集（RSS）增长缓慢，但系统总内存被大量其他进程占用，与C2-RC-01不符。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库集群中一个CN节点的CPU使用率持续超过95%，持续时间超过10分钟。通过SSH登录该节点，使用 `top` 命令确认用户态（us）和系统态（sy）CPU使用率均很高，且 load average 显示为 48（该节点CPU核数为16）。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+15m]

首先怀疑是业务查询激增。使用 `gsql` 连接CN，查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，发现大量查询状态为 'active' 但执行时间异常长（OB-005）。同时，`dbe_perf.wait_events` 显示大量等待事件为 'CPU' 和 'LWLock'，而非I/O等待。检查系统内存，`free -g` 显示可用内存几乎为0，swap使用开始增加（OB-020）。`dmesg | tail -50` 发现近期有 `oom-killer` 日志，杀死了多个进程（OB-019）。初步怀疑是内存配置问题（C2-RC-01）导致OOM，进而引发连锁反应。

**观察到的现象**: OB-005, OB-019, OB-020, OB-017

**执行的命令**:

```sql
top -c -u gaussdba
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid != pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, state, now() - xact_start AS duration FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
free -g
```

```sql
vmstat 1 5
```

```sql
dmesg | grep -i 'oom\|kill' | tail -20
```

**关键发现**: 1. CPU高，load average极高。2. 大量active查询长时间运行。3. 系统可用内存极低，有OOM事件。4. 数据库主进程RSS稳定，但系统总内存耗尽。

**考虑的假设**: C2-RC-01, C2-RC-03
**排除的假设**: C2-RC-01 — 通过检查 shared_buffers 配置和观察内存分布，发现并非数据库缓存挤占，而是大量进程内存泄漏。

### 根因确认 [T+45m]

排除 shared_buffers 问题后，聚焦于进程内存泄漏。使用 `ps aux --sort=-%mem | head -20` 发现多个应用服务进程（Java）内存占用异常高且持续增长。与业务侧确认，该节点部署了一个使用数据库连接池的Java应用。检查应用日志，发现存在数据库连接未正确关闭的警告。同时，在数据库端，通过 `gsql` 执行 `SELECT count(*) FROM pg_stat_activity WHERE application_name = 'MyApp' AND state = 'idle';` 发现大量来自该应用的 idle 连接，且存在时间长达数小时。这些 idle 连接持有的会话内存（通过 `pg_backend_memory_contexts` 视图可查看）未被释放。应用连接池的泄漏导致数据库服务端会话内存持续累积（OB-022），最终触发OOM。

**确认根因**: C2-RC-03
**证据**: 1. `pidstat -r -p <java_app_pid> 1` 显示应用进程RSS持续线性增长。2. 数据库中存在大量长时间 idle 的应用连接，且其内存上下文占用高。3. 应用日志中存在连接泄漏告警。4. 重启应用服务后，系统内存使用率稳步下降，CN节点CPU和load逐渐恢复正常，验证了因果关联。

### 修复措施

修复应用层连接池配置，确保连接在使用后正确释放。临时重启应用服务以快速释放泄漏的内存。建议业务侧优化代码，增加连接池健康检查和泄漏检测。数据库层面，考虑配置 `idle_in_transaction_session_timeout` 或通过连接池中间件强制回收超时空闲连接。

**修复操作**:

- 协调业务方紧急重启有内存泄漏的Java应用服务。
- 指导业务开发修复连接池配置，将 `testOnBorrow` 或 `validationQuery` 配置启用。
- 在数据库CN参数中临时设置 `idle_in_transaction_session_timeout = '10min'` 以防止类似情况无限期挂起连接。
- 建议对应用进行压测，验证连接池回收机制是否有效。
