# 核心交易表索引膨胀引发全表扫描与空间激增，最终导致磁盘告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-05_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | B1-RC-05 — 索引长期未REINDEX维护 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`
  - `autovacuum` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-05 | RC | 索引长期未REINDEX维护 | root_cause |
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-008 | OB | 索引bloat ratio过高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-05** → **OB-008**: 索引因大量UPDATE/DELETE操作产生大量死元组，且未通过REINDEX重建，导致索引页内空闲空间过多，索引物理尺寸远大于有效数据量，索引膨胀率（bloat ratio）显著升高。
- **C3-RC-03** → **OB-027**: 表和索引的物理文件因膨胀而持续增长，导致数据库整体占用的磁盘空间（pg_database_size）快速增加。
- **OB-008** → **OB-001**: 索引膨胀导致索引扫描效率急剧下降（需要读取更多无效页面），优化器可能因此放弃使用索引，转而选择全表扫描（Seq Scan）。
- **OB-001** → **OB-004**: 全表扫描需要读取整个表的数据，I/O开销巨大，导致查询响应时间（RT）异常升高。
- **OB-001** → **OB-028**: 大量并发查询进行全表扫描，产生密集的随机/顺序磁盘I/O请求，超出存储子系统处理能力，导致I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-016**: 高I/O等待导致大量进程处于D状态（不可中断睡眠），CPU空闲时间减少，同时进程从等待中唤醒后需要CPU处理数据，综合导致CPU使用率持续超过90%。
- **OB-027** → **OB-024**: 数据库文件（pg_database_size）的持续快速增长，最终耗尽数据盘可用空间，触发磁盘使用率超过阈值的告警。
- **OB-016** → **OB-024**: 高CPU使用率导致系统监控、日志写入等后台进程响应变慢，可能影响临时文件清理等操作，间接加剧了磁盘空间的消耗压力，与文件膨胀共同导致磁盘告警。

## 误导假设

### 假设 1: B1-RC-01 — 缺少必要索引

- 支持该假设的 OB: OB-001, OB-004
- 排除证据: 通过 gsql 连接数据库，查询 `dbe_perf.statement` 视图，发现慢SQL语句的执行计划（`query_plan` 字段）明确显示使用了索引，但扫描行数（`rows`）异常高。进一步使用 `EXPLAIN (ANALYZE, BUFFERS) SELECT ...` 对具体语句进行分析，确认索引存在且被选择，但`Index Scan`步骤的`Buffers: shared hit=XX read=XXXX`显示读取了远超预期的数据块，指向索引本身效率问题，而非索引缺失。

### 假设 2: B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行

- 支持该假设的 OB: OB-001, OB-003
- 排除证据: 检查 `pg_catalog.pg_settings` 视图，确认 `autovacuum` 和 `autoanalyze` 均为 `on`。查询 `pg_catalog.pg_stat_user_tables`，关键业务表的 `last_analyze` 和 `last_autoanalyze` 时间均在最近几小时内，`analyze_count` 近期有增长。使用 `SELECT * FROM pg_catalog.pg_stats WHERE tablename='关键表名';` 查看统计信息，发现数据分布（`histogram_bounds`）是最新的。这表明统计信息收集正常，优化器拥有较新的数据分布信息，排除了因统计信息陈旧导致执行计划误判的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点 `/data` 分区磁盘使用率达到 95%，超过 90% 的告警阈值。同时，业务侧反馈核心交易查询响应缓慢，部分页面超时。

**观察到的现象**: OB-024, OB-004

### 排查过程 [T+15m]

DBA 首先登录主节点，使用 `df -h` 确认 `/data` 分区空间告急。进入数据库日志目录 `cd /data/gaussdb/data/pg_log` 并使用 `du -sh *` 检查，发现日志大小正常。初步怀疑是数据文件增长过快。连接数据库后，检查数据库总体大小和表空间使用情况。

**观察到的现象**: OB-027, OB-016, OB-028

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -d postgres -p 5432 -c "SELECT pg_database_size('业务库名') as db_size, pg_size_pretty(pg_database_size('业务库名'));"
```

```sql
gsql -d 业务库名 -p 5432 -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as total_size FROM pg_catalog.pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;"
```

**关键发现**: 数据库总体大小（`pg_database_size`）相比一周前增长了约 40%。排名前两位的表均为核心交易表，其总大小（含索引）异常巨大。同时，`top` 命令显示 `gaussdb` 进程 CPU 使用率持续在 95% 以上，`iostat -x 1` 显示 `await` 指标持续超过 100ms。

**考虑的假设**: B1-RC-01, B1-RC-02
**排除的假设**: B1-RC-01 (通过执行计划分析确认索引存在但低效), B1-RC-02 (通过检查pg_stat_user_tables和pg_stats确认统计信息更新正常)

### 根因确认 [T+45m]

排除索引缺失和统计信息问题后，聚焦于索引本身效率。检查关键表的索引膨胀情况，并分析当前慢查询的真实执行计划。

**执行的命令**:

```sql
gsql -d 业务库名 -p 5432 -c "SELECT schemaname, tablename, indexname, pg_size_pretty(pg_relation_size(schemaname||'.'||indexname)) as idx_size, (pg_relation_size(schemaname||'.'||indexname)::float8 / NULLIF(pg_relation_size(schemaname||'.'||tablename), 0)) as idx_to_tbl_ratio FROM pg_catalog.pg_indexes WHERE tablename IN ('核心表1', '核心表2') ORDER BY pg_relation_size(schemaname||'.'||indexname) DESC;"
```

```sql
gsql -d 业务库名 -p 5432 -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM 核心表1 WHERE trade_no='xxx';"
```

**确认根因**: B1-RC-05, C3-RC-03
**证据**: 1. 索引膨胀分析：发现核心交易表上的多个唯一索引和查询索引，其物理大小（`idx_size`）甚至接近或超过了表数据本身的大小，`idx_to_tbl_ratio` 异常高（>0.8），这是典型的索引膨胀（Bloat）。
2. 执行计划确认：`EXPLAIN ANALYZE` 显示，虽然查询使用了索引，但`Index Scan`步骤的`Buffers: shared read=850` 表明需要读取大量数据块，验证了膨胀索引导致扫描效率低下。
3. 空间关联：正是这些膨胀的索引文件（以及伴随的表膨胀）导致了 `pg_database_size` 的突增（C3-RC-03），与磁盘告警直接关联。
4. 历史确认：查询维护记录，确认这些核心索引已超过一年未进行 `REINDEX` 操作。

### 修复措施

制定低峰期维护窗口，对膨胀索引进行重建，并优化后续维护策略。

**修复操作**:

- 1. 业务低峰期，在备库上验证 `REINDEX INDEX CONCURRENTLY 索引名;` 命令的可行性。
- 2. 在主库上，对非关键索引使用 `REINDEX INDEX 索引名;`，对业务关键索引使用 `REINDEX INDEX CONCURRENTLY 索引名;` 以避免长时间锁表。
- 3. 对核心大表执行 `VACUUM FULL` 以回收表级死空间（在维护窗口进行）。
- 4. 调整 `maintenance_work_mem` 参数为 `4GB`，以加速 `REINDEX` 过程。
- 5. 将索引膨胀率检查纳入日常巡检脚本，定期通过估算函数检查并预警。
