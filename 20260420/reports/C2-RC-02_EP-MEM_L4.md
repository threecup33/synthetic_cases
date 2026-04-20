# 高并发复杂查询因work_mem过大与连接数激增共同触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L4 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `256MB`
  - `max_thread_num` = `200`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-02** → **OB-018**: work_mem参数设置过大（如256MB），当大量并发查询同时执行排序、哈希连接等需要内存的操作时，每个会话都会尝试申请接近work_mem大小的内存，导致系统总内存需求急剧膨胀。
- **B1-RC-10** → **OB-014**: 应用端连接池配置不当，突发大量连接请求，超过了数据库线程池的快速处理能力，导致新连接请求在队列中等待。
- **OB-014** → **OB-015**: 线程池队列积压导致所有可用工作线程都被占用，无法处理新的请求，表现为活跃线程数达到配置上限（max_thread_num）。
- **OB-015** → **OB-018**: 活跃线程数达到上限，每个线程都在处理一个查询，导致pg_stat_activity中同时出现大量状态为‘active’的会话。
- **OB-018** → **OB-004**: 大量活跃查询并发执行，争抢CPU、内存和I/O资源，导致每个查询的执行时间都显著变长，整体响应时间升高。
- **OB-018** → **OB-020**: 大量并发查询消耗了巨大的物理内存（主要来自work_mem），当物理内存不足时，操作系统开始将不活跃的内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-016**: swap使用率高导致大量CPU时间被用于处理内存页的换入换出（swap in/out），系统CPU开销剧增，表现为CPU使用率持续超过90%。
- **OB-016** → **OB-019**: 高CPU使用率（部分源于处理swap）和持续的内存压力，最终导致操作系统内存耗尽，OOM Killer被触发以杀死占用内存最多的进程（通常是数据库进程）来释放内存。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 通过gsql连接数据库，查询参数 `show shared_buffers;`，显示值为 `16GB`。服务器总内存为 `64GB`。计算得出shared_buffers仅占物理内存的25%，远未达到挤占OS cache的常见阈值（如50%以上）。同时，监控显示在故障发生前，操作系统缓存（cached）一直维持在较高水平，并未被显著挤出。

### 假设 2: C2-RC-03 — 长连接内存泄漏未释放

- 支持该假设的 OB: OB-018, OB-020
- 排除证据: 通过查询 `dbe_perf.session_memory_detail` 和 `pg_stat_activity`，结合 `backend_start` 时间分析，发现内存占用高的会话都是近期（故障时段内）建立的，其内存使用量与会话生命周期内的操作（如排序）相关，且会话断开后内存被正常回收。未发现存在持续数小时或数天且内存只增不减的‘僵尸’连接。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1）数据库服务器内存使用率超过95%；2）swap使用率在10分钟内从5%飙升至40%；3）OOM Killer触发，导致一个CN节点上的gaussdb进程被杀死，客户端连接中断。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA登录幸存CN节点，首先检查系统资源。使用top命令确认CPU使用率极高，load average远超CPU核数。检查/var/log/messages确认OOM日志。初步怀疑是数据库内存配置不当或内存泄漏。

**观察到的现象**: OB-016, OB-017, OB-019, OB-020

**执行的命令**:

```sql
top -b -n 1
```

```sql
grep -i 'oom' /var/log/messages
```

```sql
free -h
```

**关键发现**: CPU使用率98%，load average 35（机器为16核）。messages日志显示‘Out of memory: Killed process xxx (gaussdb)’。free显示swap已用45%。

**考虑的假设**: C2-RC-01, C2-RC-03
**排除的假设**: C2-RC-01: shared_buffers配置检查正常，未过度占用。, C2-RC-03: 未发现典型的长连接内存泄漏特征。

### 排查过程 [T+15m]

排除配置和泄漏后，转向分析数据库内部状态。使用gsql连接，查看当前活动会话和资源等待情况。发现大量活跃查询，且很多处于排序或哈希连接状态。同时注意到线程池状态异常。

**观察到的现象**: OB-018, OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001';"
```

```sql
gsql -d postgres -c "show work_mem;"
```

**关键发现**: 1. 有超过180个会话状态为‘active’。2. 线程池显示‘busy’线程数为200（达到max_thread_num），且‘waiting’队列中有请求。3. work_mem参数设置为256MB。结合pg_stat_activity中查询文本，发现大量并发报表查询涉及大表排序和关联。

**考虑的假设**: B1-RC-10, C2-RC-02

### 根因确认 [T+25m]

进行量化分析。估算并发内存消耗：180个活跃会话，假设其中一半（90个）正在进行需要work_mem的操作，每个会话申请256MB，峰值内存需求可达90 * 256MB ≈ 23GB。这远超了操作系统为其他进程和文件缓存预留的内存。同时，应用日志显示在故障发生前有批量任务启动，瞬间建立了大量数据库连接。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query, waiting_reason, session_memory_mb FROM dbe_perf.session_memory_detail sm JOIN pg_stat_activity a ON sm.sessionid = a.pid WHERE a.state = 'active' ORDER BY session_memory_mb DESC LIMIT 10;"
```

**确认根因**: C2-RC-02, B1-RC-10
**证据**: 1. session_memory_detail显示排名靠前的活跃会话内存占用均在200MB以上，与work_mem设置吻合，且等待原因多为‘None’（正在计算）。2. 数据库连接数监控图显示，在故障时刻连接数从稳态100激增至接近max_connections。两个因素叠加：高并发连接（B1-RC-10）导致大量活跃查询同时执行，而过大的work_mem（C2-RC-02）使得每个查询消耗巨量内存，共同耗尽了系统内存，引发swap和最终OOM。

### 修复措施

采取临时和长期措施。

**修复操作**:

- 临时：在业务低峰期，通过gs_guc reload调整work_mem为32MB，并重启应用连接池以降低并发连接数。
- 长期：1. 与开发团队优化报表查询，增加索引避免全表排序。2. 将work_mem设置为更合理的值（如64MB），并考虑对特定复杂查询在会话级单独设置。3. 调整应用端连接池配置，设置合理的最大连接数和等待超时。4. 加强监控，对活跃会话数、会话内存使用、swap使用率设置预警阈值。
