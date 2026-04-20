# work_mem配置不足引发磁盘排序，连锁导致I/O与CPU资源争抢致查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `4MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如默认4MB），当复杂查询（如多表JOIN、大结果集排序）所需内存超过此值时，排序和Hash操作无法在内存中完成，被迫使用磁盘临时文件。
- **OB-002** → **OB-028**: 大量并发查询同时生成磁盘临时文件，导致对存储系统（特别是存放pg_tmp目录的磁盘）的随机I/O请求激增，磁盘I/O等待队列变长，await指标持续升高。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态（不可中断睡眠），CPU空闲时间减少。同时，系统需要频繁调度进程以检查I/O是否完成，上下文切换开销增大，导致CPU使用率（特别是sys部分）被推高。
- **OB-016** → **OB-005**: CPU资源饱和，导致所有正在执行的查询（包括那些等待I/O后准备继续计算的）获取CPU时间片的速度变慢，执行进度停滞，在pg_stat_activity中表现为长时间处于‘active’状态且无进展。
- **OB-005** → **OB-004**: 大量查询执行时间因CPU争抢和I/O等待而显著拉长，最终体现为应用端感知的查询响应时间（P99/P95）异常升高，触发应用超时告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 通过gsql连接数据库，使用`EXPLAIN (ANALYZE, BUFFERS)`分析慢查询语句。执行计划显示关键WHERE条件和JOIN字段上均使用了索引扫描（Index Scan或Index Only Scan），而非全表扫描（Seq Scan）。同时查询`dbe_perf.statement`视图，确认这些慢SQL的`plan_time`占比很低，主要耗时在`execution_time`，排除了因索引缺失导致计划生成慢或数据扫描量大的可能。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，多个核心报表查询和交易详情页面加载缓慢。DBA收到应用团队投诉，称数据库响应时间从平时的毫秒级飙升到数十秒甚至超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到其中一个Coordinator节点(CN)，使用gsql检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-016, OB-017, OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, now() - xact_start AS xact_duration, now() - query_start AS query_duration FROM pg_stat_activity WHERE state = 'active' AND query_duration > interval '10 seconds' ORDER BY query_duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_statistics ORDER BY cpu_time DESC LIMIT 5;"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 发现大量活跃查询（OB-018）已运行超过30秒但未完成（OB-005）。操作系统层面显示数据库进程CPU使用率接近95%（OB-016），load average达到48（机器为32核）（OB-017）。iostat显示数据盘await指标持续在150ms以上（OB-028）。

**考虑的假设**: B1-RC-01, B1-RC-04, C4-RC-01
**排除的假设**: B1-RC-01：通过分析慢查询执行计划，确认相关表索引存在且被使用，排除了缺少索引的假设。

### 根因确认 [T+25m]

进一步分析查询执行细节和数据库内部统计信息，定位到资源消耗的源头。

**确认根因**: B1-RC-04
**证据**: 1. 查询`dbe_perf.statement`，发现大量慢SQL的`sorts`和`hash_cond`操作次数很高。2. 执行`gsql -c 'SHOW work_mem;'`，确认所有CN和DN节点的`work_mem`均为默认的4MB。3. 检查临时文件使用情况：`SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';` 发现业务数据库的`temp_bytes`在告警期间急剧增长。4. 登录到一个DataNode(DN)，检查`$GAUSSHOME/pg_tmp`目录，发现大量临时文件（OB-002），且文件大小多在数MB到数十MB，远超work_mem的4MB。5. 选取一个典型慢查询，使用`EXPLAIN (ANALYZE, VERBOSE, BUFFERS)`分析，在计划中明确看到`Sort Method: external merge Disk: xxxkB`和`HashAggregate Buckets: xxx Batches: xxx Memory Usage: xxxkB Disk Usage: xxxkB`，证实排序和Hash聚合因内存不足溢出了磁盘。

### 修复措施

临时调整work_mem参数并优化问题查询，长期则需评估合理配置并考虑查询改写。

**修复操作**:

- 在业务低峰期，通过gsql连接到每个CN和DN节点，动态调整work_mem参数：`ALTER SYSTEM SET work_mem TO '32MB';`
- 执行`SELECT pg_reload_conf();`使动态参数生效。
- 通知应用开发团队，对几个使用超大结果集排序的报表查询进行优化，考虑增加LIMIT或分区查询。
- 将work_mem的调整写入postgresql.conf配置文件，确保重启后生效。
- 建立监控项，持续观察`temp_files`和`temp_bytes`的增长情况。
