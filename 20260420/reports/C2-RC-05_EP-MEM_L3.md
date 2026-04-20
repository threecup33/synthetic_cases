# 业务高峰并发报表查询触发大量Hash Join溢出，导致内存耗尽触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-05** → **OB-002**: 大量并发查询同时执行Hash Join，每个连接分配的work_mem不足以容纳哈希表，导致哈希表溢出到磁盘，生成大量临时文件。
- **OB-002** → **OB-020**: 大量临时文件（temp files）的读写操作，以及哈希表溢出后频繁的磁盘I/O，导致系统内存压力增大，操作系统开始将不活跃的内存页交换（swap）到磁盘，swap使用率持续上升。
- **OB-020** → **OB-016**: 高swap使用率导致系统频繁进行内存页换入换出操作，这些操作本身消耗大量CPU资源，同时由于内存访问效率急剧下降，CPU在等待I/O时处于高负载状态，整体CPU使用率持续超过90%。
- **OB-016** → **OB-004**: CPU资源被内存管理（swap）和数据库进程（处理溢出到磁盘的哈希表）严重挤占，导致所有查询的处理速度变慢，查询响应时间（RT）异常升高。
- **OB-004** → **OB-019**: 查询响应时间升高导致大量查询积压，每个查询仍在尝试分配和持有内存（如work_mem），系统物理内存和swap空间被耗尽，最终触发Linux OOM Killer，强制终止占用内存最多的进程以释放内存。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 通过gsql连接数据库，查询当前shared_buffers配置：`SHOW shared_buffers;`，显示值为`16GB`。服务器总物理内存为`64GB`，shared_buffers占比为25%，符合GaussDB最佳实践（通常建议为总内存的25%-40%）。同时，通过操作系统命令`free -h`观察，在故障发生前，`available`内存充足，OS cache并未被严重挤占。因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警：数据库主CN节点（cn1）的PostgreSQL进程被OOM Killer终止，随后自动重启。客户端应用出现大量连接中断和超时错误。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

登录服务器，首先检查系统日志（/var/log/messages）确认OOM Killer事件。然后检查数据库日志（/gaussdb/data/pg_log/postgresql-*.log），发现大量连接断开记录。接着检查系统资源历史状态。

**观察到的现象**: OB-020, OB-016

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages | tail -5
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E 'FATAL|terminating connection'
```

```sql
sar -r -s '09:00' -e '09:30'  // 查看内存历史使用
```

```sql
sar -S -s '09:00' -e '09:30'  // 查看swap历史使用
```

```sql
gsql -d postgres -c "SHOW shared_buffers;"
```

```sql
free -h
```

**关键发现**: 1. 系统日志确认postgres进程因内存不足被kill。2. sar数据显示，在故障时间点前10分钟，swap使用率从5%急剧上升到80%。3. 故障时CPU使用率接近100%。4. shared_buffers配置为16GB，服务器总内存64GB，配置比例合理。

**考虑的假设**: C2-RC-01, C2-RC-05
**排除的假设**: C2-RC-01：shared_buffers配置为16GB（总内存64GB），占比25%，且故障前可用内存充足，OS cache未被严重挤占。

### 根因确认 [T+20m]

深入分析故障时间点的数据库活动。连接至数据库，查询故障时间点附近的活跃会话和执行计划。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE query_start > now() - interval '30 minutes' AND state='active' ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -c "SELECT pid, query, plan FROM dbe_perf.session_memory_detail WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state='active') AND memorytype='HashJoin';"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) <从历史记录中找到的典型报表查询SQL>"
```

**确认根因**: C2-RC-05
**证据**: 1. 从session_history发现，故障时间点有超过50个并发会话在执行相似的复杂报表查询。2. pg_stat_database显示，业务数据库的temp_files和temp_bytes在短时间内激增了数十GB。3. 对典型报表查询执行EXPLAIN ANALYZE，发现其执行计划包含多个大表的Hash Join，且由于work_mem（64MB）不足，出现了`Hash Cond: (t1.id = t2.id) (Hash Join spilled to Disk)`的提示，表明哈希表溢出到磁盘。4. 结合时间点，正是业务部门的批量报表生成时间。结论：大量并发报表查询同时执行Hash Join，每个连接消耗的work_mem及溢出到磁盘的临时文件操作，共同耗尽了系统内存，最终触发OOM。

### 修复措施

采取临时限流和长期优化相结合的措施。

**修复操作**:

- 【临时】通过应用侧或连接池限制同一时间执行复杂报表查询的并发数。
- 【优化】评估并适当调大`work_mem`参数（例如从64MB调整至256MB），以减少Hash Join溢出。但需谨慎评估总内存消耗。
- 【优化】建议业务方对报表查询进行改造，例如增加过滤条件、分页查询，或为关联字段创建合适的索引，引导优化器选择Nested Loop或Merge Join而非Hash Join。
- 【监控】加强对`dbe_perf.session_memory`和`pg_stat_database.temp_files`的监控，设置告警阈值。
