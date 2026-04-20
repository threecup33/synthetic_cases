# work_mem配置过低导致磁盘排序引发系统I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-04** → **OB-002**: work_mem参数配置过低（如默认64MB），当查询执行排序、哈希聚合等操作所需内存超过此值时，优化器被迫使用磁盘临时文件（temp files）来存储中间结果，导致磁盘排序。
- **OB-002** → **OB-026**: 大量并发查询同时触发磁盘排序，持续生成临时文件，导致数据库临时文件目录（如 pg_temp_tbs/）占用空间快速增长，远超正常水平。
- **OB-026** → **OB-004**: 查询执行过程中频繁读写磁盘临时文件，I/O操作成为瓶颈，导致查询整体响应时间显著增加，从毫秒级变为秒级甚至分钟级。
- **OB-004** → **OB-005**: 响应时间异常升高的查询长时间占用数据库连接和计算资源，在应用端表现为语句长时间处于‘running’状态，但实际进展缓慢，等待I/O。
- **OB-005** → **OB-028**: 大量长时间运行的查询持续进行磁盘排序，对存储系统产生高并发、高频率的随机I/O请求，导致磁盘I/O队列深度增加，平均等待时间（await）持续处于高位。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 通过 gsql 连接到数据库，使用 `EXPLAIN (ANALYZE, BUFFERS)` 分析慢查询语句，发现执行计划中关键表连接和过滤条件均已使用索引扫描（Index Scan），而非全表扫描（Seq Scan）。同时查询 `dbe_perf.statement` 视图，确认相关语句的 `planid` 未发生突变，且 `tuples_fetched` 与 `tuples_returned` 比例合理，排除了因缺少索引导致全表扫描进而引发性能问题的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，远高于正常基线（<10ms）。同时，业务侧反馈多个关键报表查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录数据库主节点，首先检查系统负载和数据库活动会话。

**观察到的现象**: OB-017, OB-018, OB-005

**执行的命令**:

```sql
top -c
```

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';"
```

**关键发现**: 系统 load average 达到 8（4核CPU）。iostat显示 `%util` 接近100%，`await` 高达150ms。`pg_stat_activity` 显示大量活跃查询状态为‘active’，且执行时间（`now()-query_start`）超过1分钟。这些查询多为涉及多表关联和排序的报表类SQL。

**考虑的假设**: B1-RC-01, B1-RC-04
**排除的假设**: B1-RC-01 (通过执行计划分析排除)

### 根因确认 [T+25m]

深入分析慢查询的执行细节和数据库内部统计信息。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
du -sh /gaussdb/data/db1/base/pg_temp_tbs/*
```

```sql
gsql -d postgres -c "SELECT query, sorts, sort_mem_used, sort_spill_count, sort_spill_size FROM dbe_perf.statement WHERE sorts > 0 ORDER BY sort_spill_size DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

**确认根因**: B1-RC-04
**证据**: 1. `pg_stat_database` 显示业务数据库的 `temp_bytes` 在告警期间激增数十GB。2. 临时文件目录占用超过50GB。3. `dbe_perf.statement` 视图显示，响应时间最差的几个查询的 `sort_spill_count`（溢出到磁盘的次数）和 `sort_spill_size`（溢出数据量）指标极高。4. `SHOW work_mem` 确认全局 `work_mem` 参数仅为64MB。结合执行计划分析，确认这些慢查询在执行排序和哈希聚合时，由于中间结果集远超64MB，频繁触发磁盘排序（spill to disk），产生大量临时文件I/O，最终导致磁盘I/O饱和和查询性能急剧下降。

### 修复措施

临时缓解并最终优化 work_mem 配置。

**修复操作**:

- 1. 在业务低峰期，通过 gsql 执行 `SET work_mem TO '256MB';` 对当前会话进行临时调整，验证关键查询性能立即得到改善，磁盘I/O等待下降。
- 2. 根据业务查询模式和服务器内存资源（总内存128GB），评估并制定新的 work_mem 参数值。
- 3. 通过修改主备节点的 `postgresql.conf` 文件，将 `work_mem` 从 '64MB' 调整为 '256MB'。
- 4. 执行 `gs_ctl reload -D /gaussdb/data/db1` 重载配置，使新参数生效（无需重启）。
- 5. 建议开发团队对极端复杂的查询考虑在会话级设置更高的 work_mem，或优化SQL写法（如增加过滤条件减少排序数据集）。
