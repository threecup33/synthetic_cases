# 因缺少索引导致全表扫描，引发磁盘空间快速消耗告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-01 — 缺少必要索引 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-01 | RC | 缺少必要索引 | root_cause |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-01** → **OB-001**: 由于核心业务表缺少针对高频查询条件的索引，优化器无法选择索引扫描，只能强制使用全表扫描来满足查询条件。
- **OB-001** → **OB-024**: 全表扫描需要读取表的全部数据页，产生大量物理I/O，导致数据库数据文件所在磁盘的写入和读取量激增，快速消耗磁盘空间，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）数据盘使用率在2小时内从75%快速上升至95%，超过90%的告警阈值。告警信息提示`/gaussdb/data`目录空间即将耗尽。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录主节点，首先使用`df -h`确认`/gaussdb/data`分区使用率确实为95%。然后使用`du -sh /gaussdb/data/*`命令定位空间占用最大的子目录，发现是`base`目录（存放用户表数据）增长最快。接着连接到数据库，使用`gsql`工具查询数据库大小和表空间使用情况。

**观察到的现象**: OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/* | sort -rh
```

```sql
gsql -d postgres -c "SELECT pg_database_size('prod_db')/1024/1024/1024 as db_size_gb;"
```

```sql
gsql -d prod_db -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename)/1024/1024/1024 as size_gb FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY size_gb DESC LIMIT 5;"
```

**关键发现**: 数据库总大小约1.2TB。其中，业务核心表`t_order`大小约800GB，且在过去2小时内增长了约50GB，增长速度异常。

**考虑的假设**: C3-RC-03, B1-RC-01
**排除的假设**: C3-RC-03（表/索引膨胀致空间持续增长）：通过查询`pg_stat_all_tables`，发现`t_order`表的`n_dead_tup`（死元组）数量稳定在较低水平，且`last_autovacuum`时间很近，表明autovacuum工作正常，表膨胀不是主要原因。

### 根因确认 [T+45m]

DBA怀疑是业务写入或查询模式异常导致数据文件快速膨胀。检查`t_order`表上的活跃查询。通过查询`dbe_perf.session_history`和`pg_stat_statements`（假设已安装），发现大量针对`t_order`表的查询，其执行计划都显示为全表扫描（Seq Scan）。进一步分析这些查询的WHERE条件，发现都使用了`create_time`和`customer_id`字段进行过滤，但该表上仅有一个主键索引（在`order_id`上），缺少`(create_time, customer_id)`的组合索引。

**确认根因**: B1-RC-01
**证据**: 1. 执行`gsql -d prod_db -c \"EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM t_order WHERE create_time > '2024-01-01' AND customer_id = 10086;\"`，输出显示`Seq Scan on t_order`，且`Buffers: shared hit=0 read=1024000`，表明发生了大规模物理读。
2. 查询`SELECT count(*) FROM pg_indexes WHERE tablename = 't_order' AND indexdef LIKE '%create_time%' AND indexdef LIKE '%customer_id%';`返回0，确认缺少相关索引。
3. 业务确认近期上线了新功能，该查询频率从每小时几次激增至每分钟上千次。缺少索引导致每次查询都触发全表扫描，读取全部800GB数据，产生巨大的I/O负载，直接表现为数据文件所在磁盘空间使用率的快速上升。

### 修复措施

在业务低峰期，为`t_order`表创建缺失的复合索引，并建议业务优化查询逻辑。

**修复操作**:

- 使用gsql执行DDL：`CREATE INDEX CONCURRENTLY idx_t_order_ctime_cid ON t_order(create_time, customer_id);`
- 创建索引后，再次执行相同查询，执行计划变为`Index Scan using idx_t_order_ctime_cid`，响应时间从分钟级降至毫秒级。
- 观察磁盘I/O和空间使用率，增长曲线恢复平缓。
- 建立索引设计评审流程，避免类似问题再次发生。
