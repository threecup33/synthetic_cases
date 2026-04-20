# work_mem配置过低引发磁盘排序风暴，导致系统CPU使用率持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如默认的64MB），当并发执行的查询需要进行排序、哈希连接或聚合操作，且所需内存超过work_mem时，优化器会使用磁盘临时文件（temp files）来存储中间结果，导致磁盘排序或哈希溢出。
- **OB-002** → **OB-028**: 大量并发查询同时进行磁盘排序，会生成大量临时文件并频繁读写磁盘。这种密集的随机I/O操作会显著增加磁盘I/O队列长度和等待时间（await），导致存储子系统I/O时延升高。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程被阻塞在I/O操作上，CPU因等待I/O完成而处于空闲状态的比例降低。同时，操作系统和数据库进程需要花费更多CPU周期来处理I/O中断、调度和上下文切换，以管理这些被阻塞和等待的进程，从而导致整体CPU使用率（尤其是sys和iowait部分）持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过10分钟。通过操作系统top命令确认，主要是gaussdb进程的CPU占用率高，且iowait指标也同步升高。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

登录数据库主节点，首先检查当前活跃会话和资源消耗情况，排除锁等待或大量全表扫描的可能性。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, state, count(*) FROM dbe_perf.session_statistics GROUP BY datname, usename, client_addr, state ORDER BY count DESC;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. 发现大量活跃会话（state='active'）在执行包含ORDER BY、GROUP BY或DISTINCT的复杂查询。2. iostat显示磁盘await指标持续在100ms以上，%util接近100%，表明磁盘I/O压力极大。3. 会话中未发现明显的锁等待事件（wait_event_type非Lock）。

**考虑的假设**: C1-RC-01, C4-RC-01
**排除的假设**: C1-RC-01：虽然CPU高，但查询并非全表扫描，执行计划显示使用了索引。C4-RC-01：磁盘I/O时延高是现象，需要找到导致高I/O的源头。

### 根因确认 [T+15m]

进一步分析查询执行细节和数据库内部统计信息，定位I/O压力的来源。

**确认根因**: B1-RC-04
**证据**: 1. 查询pg_stat_statements视图，发现大量慢查询的shared_blks_dirtied和shared_blks_written不高，但temp_blks_read和temp_blks_written数值巨大。2. 检查数据库临时文件目录(pg_tblspc/临时表空间)，发现大量临时文件正在被创建和写入。3. 执行`gsql -d postgres -c \"SELECT name, setting FROM pg_settings WHERE name LIKE '%work_mem%' OR name LIKE '%temp%';\"`，发现work_mem参数仅为64MB。4. 结合业务反馈，近期上线了新的报表功能，会并发执行多个涉及大表排序和聚合的查询。当这些查询所需内存超过64MB时，优化器被迫使用磁盘临时文件，导致磁盘排序风暴。

### 修复措施

临时调整work_mem参数，并优化问题查询。长期需要评估业务负载，制定合理的参数配置和查询优化策略。

**修复操作**:

- 在业务低峰期，通过gsql连接数据库，执行`ALTER SYSTEM SET work_mem TO '256MB';`，并执行`SELECT pg_reload_conf();`使参数生效（注意：此操作影响所有会话，需谨慎评估内存总量）。
- 针对最消耗临时空间的几个报表查询，与开发人员协同优化，尝试增加过滤条件减少处理数据集，或考虑使用物化视图预计算。
- 在数据库监控中增加对`dbe_perf.statement_temp_files`视图的监控，定期检查temp_files使用量过高的查询。
