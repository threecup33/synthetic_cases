# 磁盘空间被历史临时文件占满导致查询性能急剧下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 由于运维脚本或定时任务失败，未能清理历史遗留的临时文件（如pg_temp_*），导致临时文件目录占用大量磁盘空间。
- **OB-026** → **OB-024**: 临时文件目录占用过大，直接导致数据库所在分区的磁盘使用率超过90%的告警阈值。
- **OB-024** → **OB-002**: 磁盘可用空间严重不足，导致数据库在执行需要大量中间结果集的操作（如排序、Hash连接）时，无法在内存中完成，被迫频繁生成临时文件到磁盘。
- **OB-002** → **OB-028**: 大量并发查询同时进行磁盘排序/Hash操作，产生密集的临时文件读写I/O请求，超出了磁盘的处理能力，导致I/O等待队列变长，await指标持续升高。
- **OB-028** → **OB-004**: 高I/O等待时间使得所有依赖磁盘I/O的查询操作（特别是那些需要读写临时文件的查询）响应时间显著变慢，导致应用端出现超时和用户投诉。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL目录(pg_xlog)大小，发现其增长在正常范围内。查询`pg_stat_archiver`视图，显示`last_archived_time`和`last_failed_time`均为正常时间点，且`failed_count`未增长，确认归档进程运行正常，WAL日志可以被及时归档和清理。因此排除了归档阻塞导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队反馈，多个核心业务查询响应时间从毫秒级骤升至数十秒，部分查询超时失败。监控平台显示数据库主节点所在服务器的磁盘使用率已达95%。

**观察到的现象**: OB-004, OB-024

### 排查过程 [T+10m]

DBA首先登录主节点，检查数据库整体状态和空间使用情况。初步怀疑是WAL日志堆积或表膨胀导致。

**观察到的现象**: OB-024, OB-025, OB-027

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 数据库总大小正常，WAL目录大小约20GB，属于合理范围。归档状态正常。但`/gaussdb/data`分区使用率确实高达95%。

**考虑的假设**: C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-01 (归档阻塞导致WAL堆积) - 证据见red_herrings部分。C3-RC-03 (表膨胀) - 检查了最大的几张表，`pg_relation_size`与业务数据量匹配，未发现异常膨胀。

### 排查过程 [T+25m]

排除WAL和表膨胀后，DBA开始定位其他占用大量空间的文件。同时，检查当前正在执行的慢查询，发现大量查询正在等待I/O。

**观察到的现象**: OB-026, OB-002, OB-028, OB-005

**执行的命令**:

```sql
find /gaussdb/data/db1 -type f -name "*tmp*" -o -name "*temp*" | xargs ls -lh | head -20
```

```sql
du -sh /gaussdb/data/db1/base/pgsql_tmp
```

```sql
gsql -d postgres -c "SELECT pid, query, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND wait_event_type LIKE '%IO%';"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

**关键发现**: 发现`/gaussdb/data/db1/base/pgsql_tmp`目录异常庞大，占用超过200GB空间。该目录下存在大量以`pgsql_tmp`开头的陈旧文件，修改时间从几天前到几周前不等。`pg_stat_database`显示当前会话产生的临时文件数量（temp_files）并不高，说明这些是历史残留文件。同时，活跃会话中有多个查询的等待事件为`DataFileRead`，指向临时文件。

**考虑的假设**: C3-RC-02

### 根因确认 [T+40m]

DBA深入分析临时文件目录，并与运维记录核对。

**确认根因**: C3-RC-02
**证据**: 1. `pgsql_tmp`目录大小与磁盘空间缺口吻合。2. 目录中文件命名格式符合GaussDB/openGauss临时文件规范，但文件修改时间戳显示它们并非当前查询产生，而是历史遗留。3. 检查运维记录，发现一周前曾有一次批量数据矫正脚本因网络中断而异常退出，该脚本会执行大量复杂排序。脚本失败后，其清理临时文件的步骤未执行。4. 由于`temp_file_limit`参数设置为-1（无限制），且磁盘空间当时充足，这些临时文件一直未被系统自动清理，累积至今。

### 修复措施

清理历史临时文件，并优化临时文件管理策略。

**修复操作**:

- 在业务低峰期，停止数据库服务（主备切换至备机提供服务）。
- 使用命令 `rm -f /gaussdb/data/db1/base/pgsql_tmp/*` 清理历史临时文件。
- 重启原主节点数据库服务，使其作为新备库运行。
- 验证磁盘空间释放，监控I/O等待和查询响应时间恢复正常。
- 修改运维脚本，增加异常退出时的临时文件清理逻辑。
- 评估并合理设置 `temp_file_limit` 参数，防止单个查询失控。
