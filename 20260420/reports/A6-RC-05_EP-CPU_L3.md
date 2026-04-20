# 线程池配置不足引发主库CPU饱和与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_size` = `50`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池大小（thread_pool_size）配置过低，无法处理突发的并发连接请求，导致新连接请求在队列中积压等待。
- **OB-014** → **OB-015**: 线程池队列中的请求会尝试获取线程资源，但由于线程池已满，活跃线程数持续保持在配置上限，无法为新请求分配线程。
- **OB-015** → **OB-004**: 新到达的查询请求因无法获取线程而长时间排队等待，已获取线程的查询在高并发下争抢CPU资源，导致所有查询的整体响应时间显著升高。
- **OB-004** → **OB-017**: 大量查询请求在操作系统层面排队等待CPU时间片，导致系统负载平均值（load average）持续高于CPU物理核心数，反映出CPU资源的严重争抢。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程处于可运行状态，CPU调度器需要频繁切换上下文，CPU大部分时间用于处理进程调度和用户态计算，导致整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-004, OB-016
- 排除证据: 通过 gsql 连接到数据库，执行 `SELECT pid, state, query_start, xact_start, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start;` 查询，未发现运行时间异常长的活动事务。同时检查 `pg_stat_activity` 视图，`backend_xid` 和 `backend_xmin` 字段未显示有事务持有大量元组版本。排除了长事务阻塞导致资源争抢的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示主数据库节点CPU使用率持续超过95%，持续时间超过10分钟。同时，业务侧反馈核心交易接口响应时间从平均50ms飙升到5秒以上。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先通过SSH登录主节点，使用top命令确认CPU使用率确实超过90%，且load average达到32（机器为16核）。初步怀疑是大量并发查询或长事务导致。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

**关键发现**: top显示多个gaussdb进程CPU占用高。gsql查询显示大量会话处于‘active’状态。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02 (通过检查未发现长事务)

### 根因确认 [T+15m]

排除长事务后，进一步检查线程池状态和连接排队情况。发现线程池已满，大量连接在队列中等待，这正是新查询响应时间飙升的直接原因。而线程池耗尽的根本原因是其静态配置值过低，无法承载业务高峰期的并发请求。

**确认根因**: A6-RC-05
**证据**: 1. 执行 `gsql -c \"SELECT sum(waiting) as waiting_queue, sum(working) as active_threads FROM dbe_perf.threadpool_status;\"`，结果显示 waiting_queue 持续大于0，active_threads 恒等于50（即thread_pool_size配置值）。
2. 检查配置文件 `postgresql.conf`，确认 `thread_pool_size = 50`，而业务高峰期的并发会话需求估算在80以上。
3. 结合 `dbe_perf.session_stat` 中大量‘active’状态的查询，以及操作系统的高负载，确认是线程池资源耗尽导致请求排队，进而引发CPU饱和和响应延迟。

### 修复措施

动态调整线程池大小以缓解当前压力，并评估长期配置。

**修复操作**:

- 1. 使用 gs_guc reload 命令动态调整线程池大小：`gs_guc reload -Z datanode -N all -I all -c \"thread_pool_size=80\"`。
- 2. 观察监控，CPU使用率和load average逐渐下降，业务响应时间恢复正常。
- 3. 根据业务历史并发模式，重新评估并制定合适的 `thread_pool_size` 和 `max_connections` 配置值，更新至配置文件。
- 4. 建议业务层优化查询，并考虑使用连接池管理数据库连接。
