# 日志文件无限增长导致磁盘满，引发查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `log_directory` = `./pg_log`
  - `log_statement` = `all`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-029 | OB | checkpoint期间查询响应时间抖动 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 由于日志文件（pg_log）的日志级别配置不当（如log_statement=all）且未设置日志轮转或清理策略，导致pg_log目录下的日志文件持续写入且不被清理，占用大量存储空间。
- **OB-025** → **OB-024**: WAL目录（pg_xlog/pg_wal）和日志目录（pg_log）通常位于同一数据盘。日志文件的无限增长直接消耗磁盘空间，导致磁盘使用率快速上升并超过告警阈值（如90%）。
- **OB-024** → **OB-031**: 磁盘可用空间严重不足时，文件系统需要花费更多时间进行块分配和元数据更新，同时数据库进程（如backend、checkpointer）在写入WAL或数据文件时，因磁盘空间紧张导致I/O操作排队和延迟显著增加。
- **OB-031** → **OB-029**: Checkpoint进程需要将脏页刷写到磁盘，在磁盘I/O延迟极高的环境下，刷盘操作变得极其缓慢，长时间占用I/O资源，阻塞了其他查询对数据文件的读写，导致在checkpoint期间所有查询的响应时间都出现剧烈抖动和延迟。
- **OB-029** → **OB-004**: Checkpoint频率因I/O延迟而变相“延长”，导致查询在大部分时间都处于高I/O延迟的环境中运行，平均响应时间持续异常升高，最终触发应用超时和用户投诉。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: 通过gsql连接数据库，查询`pg_catalog.pg_stat_archiver`视图，发现`last_archived_time`和`last_failed_time`均为近期时间，`failed_count`未持续增长。同时检查WAL目录（`pg_xlog`）下的归档状态文件（`archive_status`），未发现大量`.ready`文件积压。使用`gs_ctl query`查看数据库状态，确认归档命令配置正确且进程活跃。这表明WAL文件可以被正常归档和清理，磁盘空间增长并非由WAL堆积导致。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务数据库的查询平均响应时间（P99）从平时的50ms飙升至5秒以上，大量应用连接超时，用户投诉无法完成交易。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_statistics ORDER BY cpu_time DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃查询状态为‘active’，但CPU时间并不高。进一步检查系统资源，发现磁盘I/O等待异常高。

**考虑的假设**: C3-RC-01, C4-RC-02
**排除的假设**: C4-RC-02：检查`pg_stat_bgwriter`视图，发现checkpoints_timed和checkpoints_req频率正常，未发现因full_page_writes导致的突发I/O模式。

### 排查过程 [T+25m]

怀疑是磁盘空间问题导致I/O延迟。检查数据库各目录空间占用。

**观察到的现象**: OB-024, OB-025, OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
du -sh /gaussdb/data/pg_log
```

```sql
gsql -d postgres -c "SELECT pg_database_size('postgres');"
```

**关键发现**: 发现数据盘使用率已达98%。`pg_xlog`目录大小正常（约20GB），但`pg_log`目录异常巨大，占用超过300GB空间。`pg_database_size`显示数据库实际数据量仅为500GB，与磁盘已用空间不符。

**考虑的假设**: C3-RC-01, C3-RC-05
**排除的假设**: C3-RC-01：按照red_herrings中的证据进行排除。

### 根因确认 [T+40m]

深入分析pg_log目录，确认根因为日志配置不当。

**确认根因**: C3-RC-05
**证据**: 1. 检查postgresql.conf配置：`log_statement = 'all'`（记录所有SQL），`log_rotation_age = 0`，`log_rotation_size = 0`（禁用日志轮转）。2. 查看pg_log目录：存在数十个超过10GB的日志文件，且最新的日志文件仍在快速增大。3. 结合磁盘I/O监控（await>500ms），确认高I/O延迟由磁盘空间不足引起。因果链完整：无限增长的日志文件占满磁盘 -> 磁盘I/O延迟暴增 -> checkpoint及所有查询I/O操作受阻 -> 查询响应时间异常升高。

### 修复措施

紧急清理日志并修正配置，恢复磁盘空间和数据库性能。

**修复操作**:

- 1. 停止业务（在维护窗口），使用`gs_ctl stop`停止数据库。
- 2. 备份并清理过期的pg_log文件：`mv /gaussdb/data/pg_log/*.log /backup/ && gzip /backup/*.log`。
- 3. 修改postgresql.conf：`log_statement = 'ddl'`，`log_rotation_age = '1d'`，`log_rotation_size = '100MB'`，并设置`log_filename`包含时间戳。
- 4. 启动数据库：`gs_ctl start -D /gaussdb/data`。
- 5. 建立日志定期清理的crontab任务。
