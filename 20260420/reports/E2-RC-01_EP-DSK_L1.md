# GaussDB全量备份因目标磁盘空间不足失败并触发磁盘告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /data/archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份任务启动时，gs_basebackup进程尝试在配置的目标路径（/data/backup）写入数据，但由于该路径所在磁盘分区剩余空间远小于待备份数据库的大小，导致进程无法分配足够的磁盘块来写入备份文件。
- **OB-051** → **OB-024**: 备份进程（gs_basebackup）在尝试写入备份文件时，会持续消耗目标路径的剩余空间。当剩余空间耗尽时，文件系统使用率将达到或接近100%，触发操作系统级别的磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）的 `/data` 分区磁盘使用率超过95%阈值。告警显示使用率在短时间内从75%急剧上升到99%。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主节点，首先检查磁盘空间使用详情，发现 `/data/backup` 目录占用空间巨大。同时，检查数据库日志（`pg_log/`）发现与备份相关的错误信息。

**观察到的现象**: OB-024, OB-051, OB-050

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/backup/*
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E "(gs_basebackup|ERROR|FATAL)"
```

**关键发现**: `/data` 分区使用率99%，其中 `/data/backup` 目录下存在一个正在生成但大小异常的备份文件（`base.tar`），其大小与磁盘剩余空间接近。数据库日志中存在错误：`"ERROR: could not write to file \"/data/backup/base.tar\": No space left on device"`。同时，通过 `ps aux | grep gs_basebackup` 发现备份进程已退出，退出状态码非0。

**考虑的假设**: E2-RC-01, E2-RC-02, C3-RC-01
**排除的假设**: E2-RC-02 (备份期间长事务阻塞备份进程)：检查 `pg_stat_activity` 视图，未发现运行时间超过备份时长的长事务。备份日志也未显示进程在等待锁。, C3-RC-01 (归档进程长期阻塞致WAL无法释放)：检查 `archive_status` 目录和日志，WAL归档正常，未积压。`pg_xlog` 目录大小正常。

### 根因确认 [T+15m]

DBA进一步分析备份任务配置和磁盘规划。确认备份脚本中指定的目标路径为 `/data/backup`，该路径与数据库数据文件、WAL日志共享同一个 `/data` 分区。在备份启动前，该分区剩余空间已不足容纳完整的数据库物理备份。

**确认根因**: E2-RC-01
**证据**: 1. 数据库错误日志明确记录 `"No space left on device"`，且指向备份文件路径。2. 执行 `gs_basebackup --version` 确认备份工具正常。3. 计算数据库大小 `SELECT pg_database_size('postgres');` 结果为约 200GB，而备份前 `/data` 分区剩余空间仅 10GB。4. 备份脚本配置检查确认目标路径无误，但未包含磁盘空间检查逻辑。

### 修复措施

清理无效的备份文件，为备份任务配置独立的、空间充足的存储路径，并在备份脚本中增加前置磁盘空间检查。

**修复操作**:

- 停止所有备份相关进程：`pkill -f gs_basebackup`
- 清理失败的备份文件：`rm -f /data/backup/base.tar*`
- 为数据库备份挂载并配置一个独立的、容量为 500GB 的磁盘分区（如 `/backup`）。
- 修改自动化备份脚本，将目标路径从 `/data/backup` 改为 `/backup`。
- 在备份脚本开头增加磁盘空间检查逻辑：`required_space=$(计算值); available_space=$(df /backup | awk 'NR==2 {print $4}'); if [ $available_space -lt $required_space ]; then exit 1; fi`
- 重新启动全量备份任务。
