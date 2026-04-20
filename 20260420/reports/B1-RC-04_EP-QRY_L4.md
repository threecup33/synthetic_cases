# work_mem不足与高并发共同导致查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `work_mem` = `1MB`
  - `max_connections` = `2000`
  - `shared_buffers` = `16GB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem配置过低（如1MB），导致复杂查询（如多表JOIN、大结果集排序）无法在内存中完成排序或Hash操作，被迫使用磁盘临时文件。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，导致大量并发连接涌入，pg_stat_activity中显示大量状态为‘active’的查询。
- **OB-002** → **OB-028**: 大量并发查询同时生成磁盘临时文件，导致对临时表空间（pg_tblspc）的I/O请求激增，磁盘I/O等待队列变长，await指标持续升高。
- **OB-018** → **OB-016**: 大量并发active查询同时执行，争抢CPU资源进行计算（如数据过滤、聚合、排序），导致系统CPU使用率被推高至90%以上。
- **OB-028** → **OB-005**: 高I/O等待导致执行查询的进程大部分时间在等待磁盘I/O完成，查询执行进度缓慢，在pg_stat_activity中表现为长时间running但无进展。
- **OB-016** → **OB-017**: 高CPU使用率导致大量进程处于可运行状态（R状态），排队等待CPU调度，系统负载平均值（load average）因此超过CPU物理核心数。
- **OB-005** → **OB-004**: 大量查询因I/O和CPU争抢而执行缓慢，整体平均响应时间（RT）显著升高，触发应用超时告警和用户投诉。
- **OB-017** → **OB-004**: 高系统负载导致进程上下文切换频繁，CPU调度延迟增加，进一步拖慢了每个查询的执行效率，加剧了响应时间的升高。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 使用gsql连接数据库，对慢查询语句执行EXPLAIN (ANALYZE, BUFFERS)。分析执行计划发现，关键WHERE条件字段和JOIN字段上均已存在索引，且计划中显示使用了索引扫描（Index Scan或Index Only Scan），排除了因全表扫描导致性能下降的可能。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-003, OB-004
- 排除证据: 1) 查询pg_catalog.pg_settings确认autovacuum和autoanalyze均为on。2) 查询dbe_perf.statement_history或pg_stat_user_tables，确认相关大表在最近24小时内都有autovacuum和autoanalyze活动记录（last_autovacuum, last_autoanalyze）。3) 手动对关键表执行ANALYZE后，查询性能无改善，且执行计划未发生改变，排除了统计信息滞后的影响。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，核心交易查询接口平均响应时间（P99）从平时的200ms飙升至15秒以上。用户开始投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，使用gsql查看当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-016, OB-017

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session group by state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 发现活跃会话数（state='active'）异常高，接近300个，且多数在执行类似的复杂报表查询。top命令显示CN节点CPU使用率95%，load average为48（机器为32核）。

**考虑的假设**: B1-RC-01, B1-RC-10
**排除的假设**: B1-RC-01 (通过后续执行计划分析排除)

### 排查过程 [T+15m]

针对一个典型的慢查询，抓取其执行计划并检查I/O和临时文件使用情况。同时检查是否有锁等待。

**观察到的现象**: OB-002, OB-028, OB-005

**执行的命令**:

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS, VERBOSE) SELECT ... (慢查询语句)"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, now() - query_start as duration, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND wait_event_type LIKE '%IO%' OR wait_event='CPU';"
```

```sql
ssh cn01 "iostat -x 1 5 | grep -E '(Device|sd|await|%util)'"
```

**关键发现**: 执行计划显示关键步骤使用了索引，但Sort和Hash Join节点出现了‘Disk: xxxkB’的提示，表明使用了磁盘临时文件。iostat显示数据盘和临时文件所在盘的await高达150ms以上，%util接近100%。pg_stat_activity中大量会话的wait_event为‘DataFileRead’或‘BufFileRead’。

**考虑的假设**: B1-RC-02, B1-RC-04
**排除的假设**: B1-RC-02 (通过检查autoanalyze状态和手动验证排除)

### 根因确认 [T+30m]

综合所有证据，确认根本原因。检查数据库关键参数配置，并与历史正常时段对比连接数。

**确认根因**: B1-RC-04, B1-RC-10
**证据**: 1) 查询gs_guc check确认work_mem全局设置为1MB：`gs_guc check -I all -c work_mem`。此值对于当前并发下的复杂查询严重不足。2) 查询pg_catalog.pg_settings确认max_connections为2000，且当前连接数（`SELECT count(*) FROM dbe_perf.session;`）已超过800，远超平时基线（~200）。3) 结合执行计划中的磁盘排序和系统级的I/O、CPU、负载指标，形成完整证据链：低work_mem导致大量磁盘临时文件，高并发加剧了I/O和CPU资源的争抢，最终引发性能雪崩。

### 修复措施

采取临时缓解和长期优化措施。

**修复操作**:

- 临时方案：通过gs_guc reload动态调大work_mem至16MB：`gs_guc reload -I all -c "work_mem=16MB"`。通知应用团队临时缩减连接池大小。
- 长期方案：1) 根据业务查询特征，在会话级或用户级设置更合理的work_mem。2) 与应用团队评审，优化连接池配置，避免无效长连接。3) 考虑对频繁使用磁盘排序的查询进行SQL优化或增加索引。4) 将临时表空间迁移至更高性能的存储设备。
