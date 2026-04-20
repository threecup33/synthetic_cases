# 备份文件堆积导致数据库磁盘空间耗尽引发业务查询卡顿

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `data_directory` = `/data/ogdata`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /data/archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-04** → **OB-053**: 备份脚本配置了错误的压缩参数（如`--compress-algorithm=none`），导致生成的备份文件体积巨大，远超预期。同时，备份保留策略（如`--retention-days`）未生效或脚本逻辑错误，导致历史备份文件未被清理。
- **OB-053** → **OB-027**: 巨大的、未被清理的备份文件直接存储在数据库服务器的本地磁盘上（例如`/data/backup/`目录），这些文件被操作系统统计为磁盘使用量，导致`pg_database_size`函数查询到的数据库总大小（包含数据目录）在操作系统层面表现为占用空间突增。
- **OB-027** → **OB-004**: 数据库所在分区的磁盘空间被备份文件大量占用，剩余可用空间极少。当数据库需要执行写操作（如插入、更新、创建临时文件、写WAL）时，操作系统无法高效分配磁盘块，导致I/O等待时间急剧增加，表现为查询响应时间异常升高。
- **OB-004** → **OB-005**: 磁盘I/O性能严重下降后，任何需要磁盘I/O的查询（特别是涉及大量数据写入或临时文件生成的查询）都会长时间卡在I/O等待状态，在`pg_stat_activity`视图中显示为`active`且长时间无进展。
- **OB-005** → **OB-024**: DBA收到慢查询告警后，登录服务器进行排查，首先使用`df -h`命令检查系统资源，发现数据库数据盘（如`/data`）使用率已达到99%，触发了磁盘空间告警。这是用户最先观察到的直接表象。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL归档状态和目录大小。使用`gsql`连接数据库后，查询`pg_stat_archiver`视图，显示`last_archived_time`为最近时间，`failed_count`为0，归档进程正常。同时，检查`pg_xlog`（或`pg_wal`）目录大小`du -sh $PGDATA/pg_xlog`，发现其大小在正常范围内（如几个GB），并未异常增长。这表明WAL日志可以被正常归档和清理，排除了归档阻塞导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA同时收到两条告警：1）应用监控显示核心交易接口平均响应时间从50ms飙升到5秒以上（OB-004）。2）服务器监控显示数据库主节点`/data`磁盘分区使用率达到99%（OB-024）。

**观察到的现象**: OB-004, OB-024

### 排查过程 [T+5m]

DBA首先登录数据库主节点，检查数据库运行状态。使用`gsql`连接后，查询`dbe_perf.session_stat_activity`视图，发现大量会话状态为`active`，但`wait_event`为`DataFileWrite`或`WALWrite`，且`duration`已超过数分钟（OB-005）。初步判断是磁盘I/O问题。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query, state, wait_event, duration FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
df -h /data
```

**关键发现**: 发现大量活跃会话卡在I/O等待，`/data`分区使用率99%。

**考虑的假设**: C4-RC-05, C3-RC-01
**排除的假设**: C4-RC-05: 使用`iostat -x 1`观察磁盘I/O，发现`%util`持续100%，但`await`极高(>1000ms)，`svctm`正常，表明是磁盘满导致I/O排队，而非硬件性能退化。

### 排查过程 [T+15m]

DBA开始排查磁盘空间被谁占用。首先检查数据库数据目录和WAL目录大小，然后考虑常见的空间占用原因。

**观察到的现象**: OB-027, OB-053

**执行的命令**:

```sql
du -sh /data/ogdata/pg_xlog
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /data/archive/
```

```sql
find /data -type f -name "*.tar" -o -name "*.sql" -o -name "*.backup" | xargs ls -lh | tail -20
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_database_size('my_biz_db');"
```

```sql
du -sh /data/ogdata/base/`oid`/ --exclude="pg_internal.init" 2>/dev/null | sort -rh | head -5
```

**关键发现**: 1) WAL目录大小正常（3GB），归档目录大小正常（100GB），且归档状态正常，排除C3-RC-01。2) 发现`/data/backup/`目录下有大量以日期命名的`.tar.gz`文件，总大小超过500GB。3) 数据库实际数据文件大小约200GB，但`pg_database_size`报告的大小与`du -sh /data`结果相差巨大，暗示有非数据库文件占用了空间（OB-027）。备份文件大小普遍在15-20GB，但最近几天的备份文件大小异常，达到60GB（OB-053）。

**考虑的假设**: C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-01: 证据见`refutation_evidence`。 C3-RC-03: 检查了最大的几个表，`pg_relation_size`与历史记录相比增长平稳，无异常膨胀。

### 根因确认 [T+30m]

DBA检查备份脚本和日志，确认根因。

**确认根因**: C3-RC-04
**证据**: 检查定时任务`crontab -l`和备份脚本`/opt/scripts/backup_db.sh`。发现脚本中使用了`gs_dump`命令，但一周前修改脚本时错误地将`--compress-algorithm=gzip`参数移除，导致备份文件未压缩，体积增大3倍。同时，脚本中的清理旧备份逻辑`find /data/backup -mtime +7 -delete`因路径拼写错误（`backup` vs `backups`）而未执行。这导致过去两周产生的未压缩备份文件全部堆积在`/data/backup`目录，耗尽了磁盘空间。备份日志`/var/log/backup.log`也记录了备份成功但文件巨大的警告信息。

### 修复措施

立即清理过期备份文件，修复备份脚本，并临时扩容或迁移部分文件以恢复业务。

**修复操作**:

- 紧急清理：`find /data/backup -name '*.tar' -mtime +1 -exec rm {} \;` （保留最近一天备份，立即释放约400GB空间）。
- 业务恢复：磁盘空间释放后，卡住的查询陆续自动完成，监控显示响应时间恢复正常。
- 根本解决：1) 修复备份脚本，恢复压缩参数并修正清理逻辑的路径。2) 增加备份目录的磁盘空间监控。3) 将备份目录迁移至专属的、容量更大的存储卷。
