# 归档失败引发磁盘空间告警与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -a %p -d /backup/archive`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档脚本因网络问题或目标存储故障而长期阻塞，导致归档进程无法正常完成，pg_stat_archiver视图显示last_failed_time持续更新且last_archived_time停滞。
- **OB-037** → **OB-025**: 归档失败导致已写满的WAL段文件（pg_xlog/pg_wal目录下）无法被移除，新的WAL日志持续生成，使得WAL目录占用空间不断累积，大小异常增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘，其异常增长直接导致数据盘使用率快速上升，最终超过预设的告警阈值（如85%）。
- **OB-024** → **OB-004**: 磁盘空间紧张影响所有I/O操作，包括数据文件读写和WAL写入，导致查询执行时I/O等待时间显著增加，整体响应时间异常升高。
- **OB-004** → **OB-034**: 主库上查询响应变慢，WAL的生成和发送速度受到影响。同时，备库回放也可能因I/O压力而变慢，综合导致sent_lsn与replay_lsn之间的差距持续拉大，复制延迟持续升高。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: DBA检查了`dbe_perf.session_memory`和`pg_stat_activity`，未发现大量使用临时文件的查询。同时，使用命令`du -sh $PGDATA/pg_tblspc/*`和`find $PGDATA/base -name "pgsql_tmp*"`检查临时表空间和临时文件目录，发现其占用空间极小（<1GB），与磁盘使用率90%的体量不符，因此排除此假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟持续升高，延迟时间从几分钟增长到超过30分钟。同时收到磁盘使用率超过85%的告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+15m]

DBA首先登录主库，检查复制状态和系统资源。

**观察到的现象**: OB-034, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, replay_lsn, write_lag, replay_lag FROM pg_stat_replication;"
```

```sql
df -h
```

```sql
du -sh $PGDATA/pg_xlog --exclude="*archive_status*"
```

**关键发现**: 1. 主备连接正常，但replay_lag持续增长。2. 数据盘使用率已达90%。3. WAL目录(pg_xlog)占用空间异常巨大，达到200GB，远超正常范围。

**考虑的假设**: C3-RC-02, C3-RC-01
**排除的假设**: C3-RC-02 (通过检查临时文件目录占用空间极小被排除)

### 根因确认 [T+30m]

聚焦WAL目录异常增长的原因，检查归档状态和WAL文件清理情况。

**确认根因**: C3-RC-01
**证据**: 执行命令 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_archived_time` 停留在24小时前，而 `last_failed_time` 为当前时间，`failed_count` 持续增加。检查归档命令日志 `/var/log/gaussdb/archive.log`，发现大量 `'gs_archive' failed with exit code 1` 错误，原因是归档目标 `/backup/archive` 所在的NFS存储因网络分区暂时不可达，导致归档进程长期阻塞失败。由于 `archive_command` 持续失败，已切换的旧WAL文件无法被清理，堆积在pg_xlog目录下，最终占满磁盘并影响主备复制。

### 修复措施

恢复归档功能并清理积压的WAL文件。

**修复操作**:

- 1. 联系存储团队修复NFS网络问题，恢复 `/backup/archive` 路径的访问。
- 2. 手动执行归档命令测试：`gs_archive -a `ls -t $PGDATA/pg_xlog/0000000100000001* | head -1` -d /backup/archive`，确认成功。
- 3. 数据库归档进程自动重试后恢复正常，观察 `pg_stat_archiver` 中 `last_archived_time` 开始更新。
- 4. 由于空间紧张，在业务低峰期，使用 `pg_switch_wal()` 触发WAL切换并等待归档，逐步释放空间。监控磁盘使用率下降。
- 5. 优化监控，对 `pg_stat_archiver.failed_count` 和 `last_failed_time` 设置告警。
