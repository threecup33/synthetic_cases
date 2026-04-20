# work_mem配置过低引发磁盘排序风暴，导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如默认4MB），当复杂查询（如多表JOIN、GROUP BY、ORDER BY）需要的内存超过此限制时，排序和哈希操作无法在内存中完成，被迫使用磁盘临时文件（temp files）。
- **OB-002** → **OB-028**: 大量磁盘排序操作产生频繁的临时文件读写I/O，导致存储设备的I/O队列深度增加，平均等待时间（await）显著升高。
- **OB-028** → **OB-004**: 高I/O等待时间导致依赖这些临时文件的查询执行时间大幅延长，表现为查询响应时间异常升高。
- **OB-004** → **OB-018**: 查询响应时间变慢导致单个查询占用连接的时间变长，在并发量不变的情况下，同时处于active状态的查询会话数（pg_stat_activity.state='active'）会显著增加。
- **OB-018** → **OB-016**: 大量活跃查询并发执行，虽然部分时间在等待I/O，但CPU需要频繁进行上下文切换、执行计划运算、处理返回结果等，导致CPU使用率持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-018
- 排除证据: 通过检查慢查询的执行计划（使用 EXPLAIN ANALYZE），发现主要耗时并非在表扫描（Seq Scan）上，而是在排序（Sort Method: external merge Disk）和哈希（HashAggregate）步骤。同时，查询 dbe_perf.statement_history 或 pg_stat_statements 发现相关表上已存在合适的索引，且执行计划中使用了索引扫描（Index Scan）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，load average达到16（8核CPU）。业务侧反馈多个报表查询和数据分析接口响应极慢。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

登录主节点，首先检查当前活跃会话和慢查询。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, now()-query_start as duration FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
top -c -u omm
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量（超过50个）长时间运行的active查询，查询内容多为涉及多表JOIN和GROUP BY的报表SQL。2. top命令显示多个gaussdb进程CPU占用较高。3. iostat显示磁盘await高达100ms以上，util接近100%。

**考虑的假设**: B1-RC-01, B1-RC-04
**排除的假设**: B1-RC-01：通过分析几个典型慢查询的执行计划，确认相关表已建有索引且被使用，主要瓶颈不在数据读取阶段。

### 根因确认 [T+20m]

深入分析执行计划和数据库临时文件使用情况，定位到work_mem配置问题。

**确认根因**: B1-RC-04
**证据**: 1. 对典型慢查询执行 EXPLAIN ANALYZE，输出显示 'Sort Method: external merge Disk: xxxkB' 和 'HashAggregate (actual time=... loops=...)' 且内存使用超出限制。2. 查询系统视图确认临时文件使用量激增：gsql -c "SELECT sum(temp_bytes) FROM dbe_perf.session_stat;" 返回数值巨大。3. 检查数据库参数：gsql -c "SHOW work_mem;" 显示仅为 4MB。4. 结合业务高峰时段并发执行大量需要排序/聚合的查询，每个查询都因work_mem不足而频繁读写磁盘临时文件，引发I/O瓶颈和CPU高负载。

### 修复措施

调整work_mem参数，并优化相关查询。

**修复操作**:

- 在业务低峰期，通过gsql连接数据库，执行 SET work_mem='32MB'; 对当前会话进行测试，确认典型查询性能显著提升（排序转为内存排序）。
- 评估系统总内存，制定参数修改方案。修改 postgresql.conf 文件中的 work_mem 参数为 '32MB'。
- 执行 gs_ctl reload 使配置生效（动态参数）。
- 建议应用层对部分超大规模聚合查询进行分批处理或优化SQL写法。
