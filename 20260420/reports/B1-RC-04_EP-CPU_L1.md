# work_mem配置过低引发磁盘排序风暴，导致数据库节点CPU持续满载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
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
  - `work_mem` = `1MB`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 数据库全局参数 work_mem 配置过低（如 1MB），当并发执行的查询需要进行排序或哈希操作时，每个操作分配的内存不足以在内存中完成，导致数据库进程必须将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-016**: 大量并发查询同时进行磁盘排序，导致数据库进程（postgres）和操作系统内核（处理文件I/O）的CPU使用率急剧升高。进程需要频繁在用户态和内核态之间切换，以管理临时文件的读写，CPU时间大量消耗在排序算法执行和I/O系统调用上。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB集群中一个数据节点（DN1）的CPU使用率持续超过95%，持续时间超过10分钟。告警级别为严重。通过gsql连接到该节点，执行top命令确认postgres进程组CPU占用率合计超过90%。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

初步怀疑是业务高峰或慢查询导致。首先通过gsql连接到问题DN，查询当前活跃会话，发现大量会话状态为‘active’，且执行时间较长。进一步检查这些会话的等待事件和当前查询。

**观察到的现象**: OB-018, OB-002

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid() ORDER BY duration DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT IN ('template0', 'template1', 'postgres');"
```

**关键发现**: 1. 发现大量活跃会话在执行包含 ORDER BY、GROUP BY 或 DISTINCT 的复杂报表查询。2. 查询 pg_stat_database 视图发现业务数据库的 temp_files 和 temp_bytes 在告警期间出现急剧增长，表明有大量临时文件生成。

**考虑的假设**: C1-RC-01, C1-RC-05, B1-RC-04
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查 pg_stat_user_tables 未发现异常增长的 seq_scan，且问题查询大多有索引条件。, C1-RC-05（大量复杂排序/聚合）：现象符合，但需要确认是内存排序还是磁盘排序。通过检查执行计划和临时文件增长，更倾向于磁盘排序。

### 根因确认 [T+15m]

为了确认排序是否发生在磁盘，选取一个典型慢查询会话，获取其执行计划，并检查数据库关键内存参数配置。

**确认根因**: B1-RC-04
**证据**: 1. 对典型慢查询执行 EXPLAIN (ANALYZE, BUFFERS) 显示计划中存在‘Sort Method: external merge Disk: xxxkB’字样，明确指示了磁盘排序。2. 执行 `gsql -c 'SHOW work_mem;'` 显示该参数全局设置为 1MB。3. 结合当前并发活跃会话数（约80个）和每个会话可能触发多个排序操作的情况，1MB的 work_mem 远不足以支撑并发内存排序，必然导致大量临时文件写入。4. 临时文件目录（/data/gaussdb/tmp）的I/O监控显示写入吞吐量激增，与CPU高峰时间完全吻合。

### 修复措施

临时调整 work_mem 参数以缓解问题，并制定长期优化方案。

**修复操作**:

- 在业务低峰期，通过gsql以超级用户连接，执行 `ALTER SYSTEM SET work_mem TO '16MB';`
- 执行 `SELECT pg_reload_conf();` 使参数生效（无需重启）。
- 观察监控，DN1节点的CPU使用率在5分钟内从90%+下降至30%左右，temp_files生成速率归零。
- 后续建议：根据业务查询特征和系统内存容量，重新评估并设置合理的 work_mem（如32MB或64MB）。对常出现排序的大表考虑增加复合索引，从根本上减少排序操作。
