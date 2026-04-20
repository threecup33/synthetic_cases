# 高并发连接导致临时文件激增触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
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
  - `max_connections` = `5000`
  - `thread_pool_workers` = `100`
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-10** → **OB-002**: 连接数远超线程池容量，大量并发查询同时执行，导致每个查询可分配的内存（work_mem）被严重挤压。当复杂查询（如排序、Hash Join）所需内存超过其被挤压后的work_mem时，数据库被迫将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-024**: 大量并发查询持续生成临时文件，这些文件累积在数据库的临时目录（如 pg_temp_tblspc）下，导致该目录所在磁盘分区的使用率快速上升并触发告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点 `/data` 分区使用率超过 95%。告警信息显示空间在过去 2 小时内快速增长了约 100GB。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA 登录主节点，首先检查数据库数据目录大小，发现增长主要来自临时文件目录。随后检查数据库活动状态和资源使用情况。

**观察到的现象**: OB-002, OB-024

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/pg_temp_tblspc/*
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name IN ('max_connections', 'thread_pool_workers', 'work_mem');"
```

**关键发现**: 1. `/data/gaussdb/data/base/pg_temp_tblspc` 目录占用超过 90GB。2. `pg_stat_activity` 显示有超过 800 个活跃会话。3. `dbe_perf.session_stat` 显示大量会话的 `temp_files` 和 `temp_bytes` 值非常高，且查询多为包含 `ORDER BY` 或 `GROUP BY` 的报表类 SQL。4. 配置显示 `max_connections=5000`，但 `thread_pool_workers=100`，存在严重不匹配。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）: 检查 `pg_relation_size` 未发现近期有表或索引大小异常暴增。, C3-RC-05（日志文件无限增长）: 检查 `pg_log` 目录大小正常，且日志轮转配置正确。

### 根因确认 [T+45m]

结合活跃连接数远超线程池容量、大量临时文件生成的现象，以及业务反馈近期有大量并发报表查询上线，确认根因。

**确认根因**: B1-RC-10
**证据**: 1. 活跃会话数（>800）远大于线程池工作线程数（100），导致大量查询在队列中等待，线程池过载。2. 当查询获得执行机会时，由于并发过高，每个查询实际能获得的 `work_mem` 被严重稀释，无法在内存中完成排序/哈希操作，被迫大量写临时文件。3. 业务确认新上线了并发报表查询功能，未进行连接池和查询并发度控制。

### 修复措施

临时清理磁盘空间并优化连接与查询模式。

**修复操作**:

- 1. 使用 `gsql` 连接数据库，执行 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = 'ReportApp' AND state = 'active';` 终止部分报表查询以快速释放临时文件空间。
- 2. 与业务侧协调，在应用端增加连接池（如 HikariCP）并限制报表查询的最大并发数。
- 3. 评估后，将 `thread_pool_workers` 从 100 调整为 300（需重启生效），以更好地匹配业务并发需求。
- 4. 建议业务对部分大结果集报表查询进行分页或优化，减少单次查询的数据处理量。
