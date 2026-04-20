# work_mem配置过低与高并发复杂查询共同导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `1MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| C1-RC-05 | RC | 大量复杂排序/聚合并发执行 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如1MB），当查询执行排序（ORDER BY）或哈希连接（Hash Join）所需内存超过此限制时，数据库被迫将中间结果写入磁盘临时文件，导致磁盘排序/Hash溢出。
- **C1-RC-05** → **OB-016**: 业务高峰时段，多个报表查询并发执行，每个查询都包含复杂的排序和聚合操作，导致CPU资源被大量消耗，使用率持续超过90%。
- **C1-RC-05** → **OB-017**: 大量并发执行的复杂查询导致系统负载急剧上升，运行队列中的进程数超过CPU物理核心数，load average指标异常升高。
- **OB-002** → **OB-026**: 大量并发查询因work_mem不足而生成磁盘临时文件，这些文件在数据库的临时目录（如pg_tmp）中快速累积，导致temp_files目录占用空间急剧增长。
- **OB-016** → **OB-005**: CPU资源被大量排序/聚合计算任务耗尽，导致其他查询任务无法及时获得CPU时间片，在pg_stat_activity中呈现长时间running但无实际进展的状态。
- **OB-017** → **OB-005**: 系统负载过高，进程调度延迟严重，导致查询语句在操作系统层面等待CPU资源，执行时间被拉长，表现为长时间running。
- **OB-026** → **OB-028**: 大量并发查询同时读写磁盘临时文件，对存储系统产生极高的随机I/O压力，导致磁盘I/O队列深度增加，平均等待时间（await）持续处于高位。
- **OB-005** → **OB-004**: 大量查询语句因等待CPU和I/O资源而长时间运行，无法快速返回结果，导致整体查询响应时间（P99/P95）异常升高，业务端感知到性能下降。
- **OB-004** → **OB-028**: 前端应用因查询响应慢而重试或发起更多并发请求，进一步加剧了后端数据库的I/O负载，形成正反馈循环，使得磁盘I/O等待率持续恶化。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA使用gsql连接数据库，通过`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询语句的执行计划，发现关键查询均已使用了索引扫描（Index Scan或Index Only Scan），且索引的选择性良好。同时查询`dbe_perf.statement`视图，未发现全表扫描（Seq Scan）占比异常升高（OB-001未出现）。因此排除缺少索引的假设。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-004, OB-003
- 排除证据: DBA检查`postgresql.conf`配置文件，确认`autovacuum`和`autoanalyze`均为开启状态。查询`pg_stat_all_tables`视图，关键业务表的`last_analyze`和`last_autoanalyze`时间均在最近几小时内，`n_mod_since_analyze`值很小。同时，对比历史执行计划（通过`dbe_perf.statement_history`），未发现同一SQL的执行计划发生突变（OB-003未出现）。因此排除统计信息滞后的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘平均等待时间（await）持续超过100ms，I/O使用率接近100%。同时，业务侧反馈多个报表查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录数据库服务器，首先使用`iostat -x 1`命令确认磁盘I/O等待高。然后连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-016, OB-017

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND application_name NOT LIKE 'gs_%';"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
top -c -u gaussdb
```

**关键发现**: 1. `iostat`显示`await`指标持续高位，`%util`接近100%。2. `pg_stat_activity`显示大量`active`状态的查询，执行时间已超过数分钟（OB-005）。3. `top`命令显示`gaussdb`进程CPU使用率超过95%（OB-016），系统load average达到32（服务器为16核，OB-017）。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01, B1-RC-02

### 根因确认 [T+30m]

DBA深入分析慢查询和系统资源消耗的关联。检查数据库临时文件生成情况和具体查询的执行细节。

**确认根因**: B1-RC-04, C1-RC-05
**证据**: 1. 执行`gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='业务库名';"`，发现`temp_files`和`temp_bytes`在告警时段内激增（OB-002，OB-026）。2. 检查服务器`/gaussdb/data/base/pg_tmp`目录，发现大量临时文件。3. 分析一个典型慢查询的执行计划：`EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT ... ORDER BY ... GROUP BY ...`，在计划中看到`Sort Method: external merge Disk: 123456kB`，明确显示因内存不足使用了磁盘排序。4. 检查数据库参数`show work_mem;`，返回值为`1MB`，对于当前的复杂查询和并发量严重不足。5. 结合业务日志，确认告警时段正是每日报表生成高峰，大量包含`ORDER BY`和`GROUP BY`的复杂查询并发执行（C1-RC-05）。两个根因共同作用：work_mem不足导致大量磁盘临时文件（B1-RC-04），高并发复杂查询消耗大量CPU并加剧I/O竞争（C1-RC-05），最终导致磁盘I/O饱和（OB-028）。

### 修复措施

采取临时调整和长期优化相结合的措施。

**修复操作**:

- 1. 在业务低峰期，通过gsql动态调整work_mem参数：`ALTER SYSTEM SET work_mem TO '16MB'; SELECT pg_reload_conf();`。
- 2. 优化报表查询：与开发团队协作，对部分查询进行改写，减少不必要的排序和聚合；考虑使用物化视图预计算。
- 3. 实施查询队列管理：对报表类查询使用资源组（Resource Group）进行限流，避免所有查询同时并发。
- 4. 监控加固：将temp_files生成速率和磁盘排序次数加入日常监控。
