# 高并发复杂查询因work_mem配置过高触发OOM Killer

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `work_mem` = `1GB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-02** → **OB-002**: work_mem参数设置过高（如1GB），当多个会话并发执行包含排序或Hash操作的复杂查询时，每个会话都会尝试分配接近work_mem大小的内存用于排序/哈希表。并发数较高时，总的内存需求迅速超过物理内存，导致部分查询无法在内存中完成操作，被迫使用磁盘临时文件。
- **OB-002** → **OB-004**: 查询执行计划从内存排序/Hash退化为磁盘排序/Hash，磁盘I/O操作（读写temp files）的时延远高于内存操作，导致单个查询的响应时间显著增加。
- **OB-004** → **OB-005**: 响应时间升高的查询长时间占用数据库连接和计算资源，在应用端表现为语句长时间处于‘running’状态，无法返回结果，阻塞后续业务请求。
- **OB-005** → **OB-020**: 大量并发查询因内存不足而使用磁盘临时文件，同时内存中仍持有部分工作集，导致物理内存压力剧增。操作系统开始将部分内存页换出（swap out）到磁盘以腾出空间，引发swap使用率持续快速上升。
- **OB-020** → **OB-019**: 随着swap使用率持续攀升，系统可用内存耗尽。当新的内存分配请求（如新的数据库连接或查询需要内存）无法得到满足时，Linux内核的OOM Killer被触发，选择并终止占用大量内存的进程（通常是数据库后端进程），以释放内存。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过gsql连接数据库，查询关键内存配置：`SHOW shared_buffers;` 结果显示 shared_buffers 配置为 16GB，而服务器总物理内存为 64GB，占比25%，处于GaussDB推荐范围（25%-40%）内。同时，检查操作系统内存使用 `free -h`，发现 `buff/cache` 列仍有约30GB，表明操作系统缓存并未被严重挤占。因此，shared_buffers配置过高不是本次内存危机的主因。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：数据库主节点所在服务器的可用内存低于5%，swap使用率在10分钟内从5%飙升至60%，并紧接着出现OOM Killer事件，多个名为‘gaussdb’的进程被终止。应用侧反馈大量查询超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+10m]

登录告警服务器，首先检查系统资源。确认OOM Killer日志（/var/log/messages）确实记录了终止gaussdb进程。使用gsql连接仍存活的主库，检查当前活动会话和资源等待。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
free -h
```

```sql
grep -i 'oom' /var/log/messages
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. 系统free内存几乎为0，swap使用率70%且仍在增长。2. OOM日志显示多个后端进程因内存不足被kill。3. 活动会话中有大量查询处于‘active’状态，等待事件多为‘DataFileRead’和‘DataFileWrite’，且查询文本多包含ORDER BY、GROUP BY或DISTINCT子句。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 (排除原因见red_herrings部分)

### 根因确认 [T+25m]

深入分析慢查询和内存配置。检查数据库参数，并统计临时文件使用情况。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, query_start, query FROM dbe_perf.session_stat_activity WHERE query LIKE '%temp%' OR query LIKE '%sort%' OR query LIKE '%hash%';"
```

```sql
gsql -d postgres -c "SELECT count(*) as active_sessions FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
find /var/lib/opengauss/data/base/pgsql_tmp -name "pgsql_tmp*" -type f | wc -l
```

**确认根因**: C2-RC-02
**证据**: 1. `work_mem`参数被设置为1GB，这是一个非常高的值。2. 当前有超过80个活跃会话，且大部分都在执行包含排序或聚合的报表类查询。3. 临时文件目录（pgsql_tmp）中存在大量临时文件。计算潜在内存需求：80个会话 * 1GB (work_mem) = 80GB，远超服务器64GB物理内存。这证实了高并发下，过高的work_mem配置导致每个查询都试图分配大量内存，总和远超物理内存上限，引发内存竞争、大量换页（swap），最终触发OOM Killer。

### 修复措施

临时降低work_mem参数，并优化问题查询。长期需进行容量评估和应用改造。

**修复操作**:

- 1. 紧急调整work_mem参数至合理值（如64MB）：`gsql -d postgres -c \"ALTER SYSTEM SET work_mem TO '64MB';\"` 并执行 `gs_ctl reload` 使配置生效。
- 2. 重启因OOM被杀死的数据库服务（备库自动接管或手动启动主库）。
- 3. 与应用开发团队沟通，对消耗大量内存的复杂查询进行优化，考虑增加索引、分页查询或调整业务逻辑。
- 4. 建立监控，对work_mem使用情况和临时文件生成进行持续观察。
