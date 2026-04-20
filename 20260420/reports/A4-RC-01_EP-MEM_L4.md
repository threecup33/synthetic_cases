# 分布式GaussDB集群CN节点因内存泄漏与连接风暴触发OOM崩溃

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `thread_pool_attr` = `'16,64'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用端连接池配置错误，瞬间创建大量数据库连接并发执行查询，导致pg_stat_activity视图显示大量活跃会话。
- **OB-018** → **OB-015**: 活跃会话数超过CN节点配置的max_connections上限，所有可用连接槽位被占满。
- **OB-015** → **OB-014**: 由于连接数已达上限，新的连接请求无法立即获得处理线程，只能在连接池或操作系统层面排队等待，形成队列积压。
- **A4-RC-01** → **OB-022**: CN进程内部存在内存泄漏（如查询计划缓存未正确释放），导致进程私有内存（非shared_buffers）持续增长，表现为进程other内存使用率不断攀升。
- **OB-022** → **OB-020**: CN进程私有内存持续消耗物理内存，迫使操作系统将部分不活跃内存页交换（swap）到磁盘，以腾出物理内存，导致swap使用率持续上升。
- **OB-022** → **OB-023**: CN进程除了私有内存泄漏，其正常运行的shared_buffers等共享内存区域也因高负载而占用大量空间，使得整体共享内存使用率接近操作系统配置的上限（kernel.shmmax）。
- **OB-020** → **OB-019**: swap频繁读写导致系统响应变慢，同时物理内存被CN进程持续耗尽。当系统可用内存低于最低阈值时，内核OOM Killer被触发，选择分数最高的进程（即内存泄漏的CN进程）杀死以释放内存。
- **OB-023** → **OB-019**: 共享内存使用率接近上限，导致CN进程尝试申请新的共享内存（如新的连接上下文）时失败，加剧了内存紧张状况，成为OOM Killer选择该进程的另一个关键因素。
- **OB-014** → **OB-019**: 线程池队列积压意味着大量查询等待处理，这些查询持有的临时内存（如结果集缓存）无法及时释放，加剧了整体内存压力，与内存泄漏共同将系统推向OOM的临界点。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA使用 `df -h` 和 `du -sh /gaussdb/data/pg_xlog/` 检查CN节点磁盘，发现数据盘使用率为65%，WAL目录大小正常，未达到告警阈值。同时，查询CN日志（`tail -f /gaussdb/data/pg_log/postgresql-*.log`）未发现‘could not write to WAL’或‘disk full’相关错误。排除了磁盘满导致进程异常的可能性。

### 假设 2: A4-RC-03 — CN与DN连接中断

- 支持该假设的 OB: OB-004, OB-005, OB-039
- 排除证据: DBA通过 `cm_ctl query` 检查集群状态，显示所有DN节点状态正常，无心跳超时告警。在存活的CN节点上使用 `gsql -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"` 查看CN到DN的连接线程池，状态均为‘active’，无大量‘idle’或‘down’连接。同时，在问题发生前片刻的慢查询日志中，查询涉及跨DN访问的语句执行时间分布正常，无网络超时错误。排除了网络中断导致CN异常的根本原因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发主机级告警：某CN节点（cn1）可用内存骤降至5%以下，swap使用率在10分钟内从1%飙升至40%，并伴随一条‘Out of memory: Killed process’（OOM Killer触发）的系统日志。同时，业务侧反馈部分应用连接到该CN节点时超时或报错。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA登录cn1节点，首先检查系统资源。使用 `top` 命令发现一个 `gaussdb` 进程的RES内存占用异常高，且CPU使用率为0。检查 `/var/log/messages` 确认该进程被OOM Killer杀死。DBA尝试重启CN进程 (`cm_ctl restart -n cn1`)，重启后初期正常，但几分钟后内存再次快速上涨。DBA开始排查数据库内部状态。

**观察到的现象**: OB-018, OB-015

**执行的命令**:

```sql
top -p `pidof gaussdb`
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
cm_ctl restart -n cn1
```

```sql
free -m
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

**关键发现**: 1. OOM Killer确实杀死了CN进程。2. CN重启后，`pg_stat_activity` 显示 `active` 状态的连接数迅速攀升至近5000（max_connections上限）。3. 系统free内存持续下降。

**考虑的假设**: A4-RC-02, A4-RC-03, B1-RC-10
**排除的假设**: A4-RC-02, A4-RC-03

### 根因确认 [T+25m]

DBA深入分析内存增长源头。在CN进程再次出现高内存时，使用 `gsql` 连接并查询内存上下文。同时，分析应用日志发现，在内存开始暴涨的时间点，有一个新版本的应用服务上线，其连接池配置存在错误，导致瞬间向cn1建立了大量连接并发送批量查询。DBA结合监控，发现即使后续连接数有所下降，CN进程的私有内存（通过 `ps aux | grep gaussdb` 查看VSZ/RSS差值估算）并未等比释放，而是维持在高位。

**确认根因**: A4-RC-01, B1-RC-10
**证据**: 1. 连接风暴证据：应用日志显示批量任务启动时间与 `pg_stat_activity` 中连接数激增时间完全吻合。`gsql -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY totalsize DESC LIMIT 10;"` 显示大量内存被会话级别的‘CacheMemoryContext’占用，且与大量并发的相同查询模板相关，怀疑是计划缓存泄漏。2. 内存泄漏证据：在强制断开部分连接（`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '问题应用'`）后，通过 `gs_guc reload -N cn1 -c 'plan_cache_mode=force_generic_plan'` 临时禁用自定义计划缓存，观察一段时间，CN进程的私有内存增长趋势明显放缓，但已消耗的内存未完全回收，符合内存泄漏特征。两者叠加，导致物理内存被快速耗尽。

### 修复措施

采取短期规避和长期修复措施。

**修复操作**:

- 1. 紧急操作：在CM管理界面将cn1节点权重调低，将业务连接引流至其他CN节点。
- 2. 修复应用：联系应用团队修正连接池配置，将最大连接数限制在合理范围，并增加连接建立的重试退避机制。
- 3. 数据库参数调整：针对该CN节点，临时将 `plan_cache_mode` 设置为 `force_generic_plan`，并重启CN进程，以避免有缺陷的计划缓存逻辑继续泄漏内存。
- 4. 升级补丁：向华为技术支持提case，获取针对该版本GaussDB已知内存泄漏问题的补丁包，并进行滚动升级。
- 5. 监控加固：增加对CN进程私有内存（RSS减去shared_buffers估算值）的监控告警。
