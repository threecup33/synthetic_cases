# 高并发报表查询引发内存耗尽与OOM故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-MEM_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `3000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-05** → **OB-020**: 大量并发查询执行hash join操作，每个连接的工作内存（work_mem）用于构建hash表，累积内存需求远超物理内存，导致操作系统开始使用swap空间，swap使用率持续上升。
- **B1-RC-10** → **OB-004**: 应用端连接池配置过大，瞬间建立大量数据库连接并发执行复杂报表查询，导致数据库服务端CPU和内存资源被严重争抢，查询排队等待，整体响应时间异常升高。
- **OB-004** → **OB-005**: 由于资源争抢和排队，部分查询在获得执行机会后，因等待CPU或内存资源，长时间处于‘running’状态但无法完成执行计划中的任何一步。
- **OB-005** → **OB-012**: 长时间运行的查询可能持有表锁，后续对同一表的DML操作（如UPDATE）需要获取行锁或表锁，因前序查询未完成而长时间等待，最终超过lock_timeout设置。
- **OB-020** → **OB-016**: 操作系统内存严重不足，大量页面被交换到swap，当进程需要访问这些数据时，会产生大量缺页中断并触发磁盘I/O，CPU需要花费大量时间处理中断和等待I/O，导致CPU使用率（尤其是sys和iowait）持续处于高位。
- **OB-016** → **OB-017**: 高CPU使用率意味着大量进程处于可运行状态（R状态）或在不可中断睡眠（D状态，等待I/O），导致系统负载平均值（load average）持续超过CPU物理核心数。
- **OB-017** → **OB-019**: 系统负载极高，内存严重不足且swap频繁读写，最终触发Linux内核的OOM Killer机制，选择并终止占用内存较大的进程（通常是某个或某几个GaussDB的backend进程）以释放内存，防止系统完全僵死。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 通过gsql连接数据库，查询 `SHOW shared_buffers;`，显示值为 `16GB`。服务器总内存为 `128GB`。计算得出shared_buffers仅占总内存的12.5%，远未达到挤占操作系统缓存的程度。同时检查 `/proc/meminfo`，发现 `Cached` 字段仍有较大数值，表明OS文件缓存依然存在，排除了此假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 查询 `SHOW work_mem;`，显示值为 `64MB`。这是一个相对保守的配置。通过查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，发现单个会话在排序或哈希操作时，内存使用峰值确实在work_mem限制内。问题在于并发会话数极高，每个会话都使用了接近上限的work_mem，是并发量而非单个配置值过大导致的问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1）数据库服务器内存使用率超过95%；2）swap使用率在5分钟内从10%飙升至60%；3）随后触发OOM Killer告警，/var/log/messages中出现 `"Out of memory: Killed process ... (gaussdb)"` 日志。业务反馈核心报表系统大面积超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA登录故障节点，首先检查系统资源。使用 `top` 和 `free -h` 确认内存和swap告警属实，load average达到48（机器为16核）。通过 `gsql` 连接CN，检查数据库状态和活跃会话。

**观察到的现象**: OB-016, OB-017, OB-004, OB-005, OB-028

**执行的命令**:

```sql
top -c -u gaussdba
```

```sql
free -h
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, state, duration FROM dbe_perf.session WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. 系统load average高达48，iowait占比超过30%。2. 数据库活跃会话数激增至近800个，远超平日水平。3. 大量活跃会话执行时间超过5分钟，执行的SQL均为涉及多表关联（JOIN）的复杂报表查询。4. 使用 `SHOW` 命令检查了 shared_buffers 和 work_mem 配置。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-05, B1-RC-10
**排除的假设**: C2-RC-01 (shared_buffers仅16GB，占总内存比例合理，OS cache未完全被挤占), C2-RC-02 (单个work_mem配置64MB正常，问题在于并发会话数过高)

### 根因确认 [T+25m]

深入分析会话内存使用和SQL执行计划。通过系统视图和 `EXPLAIN ANALYZE` 分析一个典型慢查询，并追溯问题发生时间点的应用日志。

**确认根因**: C2-RC-05, B1-RC-10
**证据**: 1. 查询 `dbe_perf.session_memory_detail`，发现大量活跃会话的 `used_work_mem` 字段接近64MB，且 `peak_work_mem` 同样高企，内存上下文显示大量内存用于 `HashJoin` 操作。2. 对典型慢SQL执行 `EXPLAIN (ANALYZE, VERBOSE)`，显示执行计划中使用了 `Hash Join`，且 `Hash` 步骤的 `Peak Memory` 显示为 `62 MB`。3. 估算并发800个此类查询，仅Hash Join部分的理论内存需求就达 `800 * 62MB ≈ 49.6GB`，远超物理内存。4. 与应用团队确认，在故障时间点，报表系统因定时任务触发，连接池配置为无限制获取连接，瞬间建立了近千个数据库连接并发执行报表，导致连接数(B1-RC-10)和并发Hash Join内存需求(C2-RC-05)双双突破极限。

### 修复措施

采取紧急限流和长期优化措施。

**修复操作**:

- 紧急：通过 `cm_ctl` 在CN上动态设置 `max_connections` 到一个安全值（如500），并kill部分最早发起且未完成的长查询会话。
- 优化：1. 与应用团队协作，修改报表系统连接池配置，设置最大连接数和等待队列。2. 优化报表SQL，对部分大表关联增加索引，将一些Hash Join转为效率更高的Nested Loop或Merge Join。3. 考虑对超大规模报表引入中间汇总表或使用物化视图。4. 调整数据库资源管理（Resource Manager）配置，对报表类查询进行资源组隔离和并发度限制。
