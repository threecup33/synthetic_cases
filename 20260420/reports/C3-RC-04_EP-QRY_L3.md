# 备份文件堆积致磁盘满引发的查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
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
  - `data_directory` = `/gaussdb/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-04** → **OB-051**: 每日全量备份脚本成功运行，但历史备份文件清理策略失效，导致备份目录累积了大量历史备份文件，占用了大量磁盘空间，最终使备份目标路径（通常与数据盘共享）剩余空间不足。
- **OB-051** → **OB-024**: 备份文件占用空间持续增长，导致数据库所在文件系统的整体磁盘使用率超过95%的告警阈值，操作系统监控触发告警。
- **OB-024** → **OB-002**: 磁盘空间严重不足，导致数据库在执行需要大量临时空间的查询（如排序、Hash连接）时，无法在临时表空间（pg_tblspc）中正常创建临时文件，或创建过程极其缓慢，表现为大量temp files生成且I/O等待高。
- **OB-002** → **OB-005**: 由于临时文件I/O成为瓶颈，依赖磁盘排序或Hash的查询语句执行被阻塞，在pg_stat_activity中长时间处于‘active’状态，但几乎没有进度。
- **OB-005** → **OB-004**: 大量并发查询因等待临时文件I/O而挂起，不仅自身执行时间变长，还占用了数据库连接和计算资源，导致整个数据库的查询响应时间（P99 Latency）异常升高，应用端出现超时。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL归档状态：1) 使用 `gsql -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_archived_time` 为最近时间，`failed_count` 为0，归档进程正常。2) 检查WAL目录 `pg_xlog` (`pg_wal`) 大小稳定，未异常增长。3) 查询 `pg_catalog.pg_ls_dir('pg_xlog')` 并计算文件数量，与 `max_wal_size` 配置匹配，无积压。这些证据排除了归档阻塞导致WAL无法回收、进而占满磁盘的可能性。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，监控平台显示核心交易系统的数据库查询平均响应时间从平时的50ms飙升至5秒以上，P99延迟超过30秒。应用日志中出现大量数据库操作超时告警，用户投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql检查当前活动会话。发现大量会话状态为‘active’，但执行时间（query_start）已过去数分钟，查询多为涉及大表关联和排序的报表类SQL。同时，操作系统监控告警显示数据库服务器根分区磁盘使用率达96%。

**观察到的现象**: OB-005, OB-024, OB-002

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
df -h /gaussdb
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM dbe_perf.session_history WHERE state='active');"
```

**关键发现**: 1. 有超过20个会话执行时间超过300秒。2. 数据库数据目录 `/gaussdb` 所在分区使用率96%。3. 这些长时间运行的会话的 `temp_files` 计数正在快速增长。

**考虑的假设**: C3-RC-01, C3-RC-04
**排除的假设**: C3-RC-01 (证据见上方red_herrings)

### 根因确认 [T+45m]

排除WAL归档问题后，DBA重点排查 `/gaussdb` 目录下的大文件。发现 `/gaussdb/backups` 目录体积异常庞大，占用了近70%的磁盘空间。该目录存放每日全量物理备份。检查备份脚本和日志，发现备份成功，但配套的清理脚本因权限问题在两周前开始执行失败，无人察觉，导致历史备份从未被删除。

**确认根因**: C3-RC-04
**证据**: 1. 执行 `du -sh /gaussdb/backups/*` 显示有超过30个日期连续的备份目录，每个约50GB，总大小约1.5TB。2. 检查备份日志 `/var/log/gaussdb/backup.log`，发现每日备份成功记录，但清理步骤的日志最后一条成功记录在两周前，之后是连续的 `Permission denied` 错误。3. 计算 `/gaussdb` 总空间2TB，数据文件约400GB，WAL约20GB，备份文件1.5TB，与磁盘使用率96%吻合。

### 修复措施

立即清理过期备份文件以释放磁盘空间，修复备份清理脚本的权限问题，并优化监控策略。

**修复操作**:

- 1. 紧急评估后，保留最近3天的备份，使用 `rm -rf /gaussdb/backups/backup_2024-09-*` 命令清理更早的备份文件。
- 2. 磁盘使用率迅速下降至40%，观察 `pg_stat_activity`，之前卡住的查询陆续完成，系统响应时间恢复正常。
- 3. 修复备份清理脚本的权限配置，并添加执行结果校验和告警。
- 4. 在监控系统中为 `/gaussdb/backups` 目录添加磁盘使用率监控，阈值设置为80%。
