# 主库WAL归档失败导致磁盘空间耗尽与查询性能下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /nfs_backup/archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令因网络或存储问题（如NFS挂载点异常）执行失败，导致归档进程（archiver）持续重试并阻塞，无法将已写满的WAL段文件（segment）归档并标记为可重用。
- **OB-037** → **OB-025**: 由于归档进程阻塞，旧的WAL文件无法被清理，新的WAL文件持续生成，导致pg_xlog（或pg_wal）目录下的WAL文件数量不断累积，目录大小持续异常增长。
- **OB-025** → **OB-004**: WAL目录所在的数据盘空间被大量WAL文件占用，导致数据库在进行checkpoint、事务提交等需要写入新WAL的操作时，磁盘I/O等待时间变长，进而影响所有需要写WAL的查询响应时间。
- **OB-004** → **OB-005**: 随着磁盘空间进一步紧张，部分需要大量写入WAL的DML操作（如大事务更新）可能因无法申请到新的WAL空间而长时间等待，在pg_stat_activity中显示为长时间running且无进展。
- **OB-005** → **OB-024**: 最终，数据盘（包含WAL目录的分区）使用率达到或超过告警阈值（如95%），触发磁盘空间告警，这是DBA最先观察到的表象。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-026
- 排除证据: DBA通过SQL查询 `SELECT sum(temp_bytes) FROM dbe_perf.session_stat;` 发现当前会话临时文件使用总量不高。同时检查 `$GAUSSHOME/pg_tblspc` 下临时表空间目录以及 `$GAUSSHOME/base/pgsql_tmp` 目录，未发现大量残留的临时文件。磁盘空间分析工具显示，占用空间最大的目录是 `pg_xlog`，而非临时文件目录。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到96%，超过95%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率96%。然后进入数据库数据目录，使用 `du -sh *` 命令发现 `pg_xlog` 目录大小异常，占用了近80%的磁盘空间。同时，业务反馈部分关键交易响应时间变慢，且偶有超时。

**观察到的现象**: OB-025, OB-004, OB-005

**执行的命令**:

```sql
df -h /data
```

```sql
cd /data/openGauss/data; du -sh * | sort -rh
```

```sql
gsql -p 26000 postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND wait_event_type='IO';"
```

```sql
gsql -p 26000 postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

**关键发现**: 1. `/data` 分区使用率96%。2. `pg_xlog` 目录大小约400GB，远超正常范围。3. `pg_stat_activity` 中有多个活跃查询处于 `IO` 等待状态。4. 数据库总大小 (`pg_database_size`) 并未显著突增。

**考虑的假设**: C3-RC-02, C3-RC-01
**排除的假设**: C3-RC-02: 检查临时文件目录和会话临时文件使用量，均未发现异常，排除此假设。

### 根因确认 [T+30m]

DBA怀疑WAL归档异常。检查数据库日志 `pg_log/postgresql-*.log`，发现大量 `archive command failed` 错误，错误信息提示 `cp: cannot create regular file '/nfs_backup/archive/0000000100000001000000F2': No space left on device`。进一步检查归档目标NFS挂载点 `/nfs_backup`，发现其已满。由于归档命令持续失败，主库的WAL文件无法被及时清理，导致 `pg_xlog` 目录不断膨胀，最终占满数据盘。

**确认根因**: C3-RC-01
**证据**: 1. 数据库日志中持续存在归档命令执行失败的错误。2. 归档目标路径 `/nfs_backup` 磁盘空间为0。3. `pg_stat_archiver` 视图查询 `gsql -c "SELECT * FROM pg_stat_archiver;"` 显示 `last_failed_time` 为最近时间，`last_failed_wal` 有值，而 `last_archived_time` 停留在很久之前，确认归档进程已阻塞。

### 修复措施

1. **紧急清理**：立即清理NFS备份服务器上的过期备份文件，释放 `/nfs_backup` 空间。2. **恢复归档**：空间释放后，归档进程自动恢复，开始清理积压的WAL文件。观察 `pg_xlog` 目录大小开始下降。3. **监控与预防**：a) 为NFS备份目录设置独立的磁盘空间监控。b) 调整归档脚本，增加对目标路径空间的检查。c) 考虑增加 `wal_keep_segments` 作为缓冲，但需权衡磁盘空间。

**修复操作**:

- 清理NFS备份服务器磁盘空间
- 监控 `pg_stat_archiver` 状态直至 `last_archived_time` 更新
- 观察 `pg_xlog` 目录大小下降趋势
