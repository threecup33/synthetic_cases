# 日志文件无限增长导致磁盘满，进而引发主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `log_directory` = `pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_truncate_on_rotation` = `off`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 由于日志轮转配置不当（如log_filename未包含时间戳或log_truncate_on_rotation为off），导致pg_log目录下的数据库日志文件（如postgresql-2024-xx-xx_xxxxxx.log）未被清理而持续累积，占用大量磁盘空间。
- **OB-025** → **OB-024**: pg_log目录所在的文件系统（通常与数据目录共享）因日志文件无限增长，可用空间被快速耗尽，导致磁盘使用率超过告警阈值（如90%）。
- **OB-024** → **OB-034**: 磁盘空间不足导致主库的WAL发送进程（WAL Sender）在尝试写入新的WAL段文件或复制状态文件时，因I/O错误或空间不足而变慢或阻塞，无法及时将WAL日志发送给备库，从而导致主备复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过5分钟。备库的gs_ctl query命令显示replay_lsn与primary_sent_lsn差距不断扩大。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

首先检查主备网络和备库回放状态。使用gsql连接主库，查询dbe_perf.replication_stat视图，发现sender_sent_location与sender_write_location差距不大，但sender_flush_location增长缓慢。检查备库回放进程状态正常。怀疑主库WAL发送或生成环节有问题。

**观察到的现象**: OB-034, OB-024

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.replication_stat;"
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_current_wal_lsn();"
```

```sql
ssh primary_node "df -h /gaussdb/data"
```

**关键发现**: 主备网络连通性正常。备库回放进程状态为streaming。主库的WAL发送进程状态存在间歇性卡顿。执行df命令发现主库数据目录所在磁盘使用率已达98%。

**考虑的假设**: E1-RC-01, C3-RC-06
**排除的假设**: E1-RC-01（网络带宽不足致同步延迟）：通过ping和iperf测试，主备间网络带宽充足，延迟正常，排除此原因。, C3-RC-06（主备复制延迟致主库保留WAL无法回收）：检查主库pg_xlog目录大小正常，且未发现因max_wal_size限制而大量保留的WAL文件，wal_keep_segments配置也合理。此现象是结果而非原因。

### 根因确认 [T+25m]

磁盘空间不足是直接原因。进一步定位具体是哪个目录或文件占用了大量空间。检查数据目录下各子目录大小，发现pg_log目录异常庞大。

**确认根因**: C3-RC-05
**证据**: 执行 `du -sh /gaussdb/data/dn1/pg_log/` 发现该目录占用超过200GB。检查日志文件列表 `ls -lh /gaussdb/data/dn1/pg_log/`，发现存在大量历史日志文件（如postgresql-2024-01-01_000000.log, postgresql-2024-01-02_000000.log...），文件数量多达上千个，且每个文件大小在100MB-500MB不等。检查postgresql.conf配置，发现log_filename配置了日期但log_truncate_on_rotation为off，且未配置log_rotation_age或log_rotation_size，导致日志文件只创建新文件，从不删除旧文件，无限增长。

### 修复措施

清理历史日志文件释放空间，并修正日志轮转配置以防止问题复发。

**修复操作**:

- （紧急处理）在主库上，使用find命令清理超过30天的历史日志文件：`find /gaussdb/data/dn1/pg_log/ -name "postgresql-*.log" -mtime +30 -delete`。操作后磁盘使用率降至75%。
- （根本解决）修改主库postgresql.conf中的日志配置：设置 `log_rotation_age = 1d` 和 `log_rotation_size = 100MB`，并确保 `log_truncate_on_rotation = on`（或配置外部日志轮转工具如logrotate）。
- 执行 `gs_ctl reload -D /gaussdb/data/dn1` 重载配置。
- 观察主备复制延迟，在磁盘空间释放后，延迟迅速下降并恢复正常。
