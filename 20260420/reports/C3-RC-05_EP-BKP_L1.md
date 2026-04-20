# 日志文件无限增长导致磁盘满，进而引发数据库备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `log_directory` = `pg_log`
  - `log_min_messages` = `debug5`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 数据库日志文件（pg_log）因日志级别配置不当或日志轮转策略失效而无限增长，持续占用磁盘空间，导致数据盘使用率快速攀升至接近100%。
- **OB-024** → **OB-050**: 备份工具 `gs_basebackup` 在备份前需要检查并预留目标路径空间，当数据盘剩余空间不足时，备份进程无法创建或写入备份文件，直接失败并返回非0退出码。

## 诊断过程

### 告警触发 [T+0m]

DBA收到备份系统告警，显示凌晨的例行全量备份任务失败。备份脚本日志显示 `gs_basebackup` 命令执行失败，退出码为1。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主数据库节点，首先检查备份命令的详细错误信息，发现报错提示磁盘空间不足。随后检查数据库所在数据盘的磁盘使用率。

**观察到的现象**: OB-024

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
tail -n 20 /var/log/backup/backup_script.log
```

**关键发现**: `/data/gaussdb` 分区使用率已达99%。备份日志显示错误信息：`gs_basebackup: could not create file "/data/backup/base.tar": No space left on device`。

**考虑的假设**: C3-RC-03, C3-RC-06, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）：通过 `gsql` 连接数据库，查询 `pg_relation_size` 和 `pg_database_size`，发现数据文件大小稳定，未发现异常增长。, C3-RC-06（主备延迟致WAL无法回收）：检查 `pg_stat_replication` 视图，备库 `replay_lag` 正常，且 `pg_xlog` (WAL) 目录大小正常，未积压。

### 根因确认 [T+25m]

排除了数据文件和WAL文件膨胀的可能性后，重点排查其他可能占用大量磁盘空间的目录。发现 `pg_log` 目录异常巨大。

**确认根因**: C3-RC-05
**证据**: 执行 `du -sh /data/gaussdb/pg_log` 发现日志目录占用超过200GB。检查 `postgresql.conf` 配置文件，发现 `log_min_messages` 被误设置为 `debug5`（产生海量调试日志），且 `log_rotation_age` 和 `log_rotation_size` 均为0（禁用日志轮转）。结合 `ls -lh` 查看日志文件，存在单个超过50GB的日志文件，证实日志无限增长是磁盘满的直接原因。

### 修复措施

首先紧急清理历史日志释放空间，然后修正日志配置参数，并设置日志轮转策略。

**修复操作**:

- 1. 使用 `find /data/gaussdb/pg_log -name "*.log" -mtime +7 -delete` 删除7天前的历史日志文件，释放磁盘空间。
- 2. 通过 `gsql` 执行 `ALTER SYSTEM SET log_min_messages TO 'warning';` 将日志级别从 `debug5` 调整为 `warning`，减少日志输出量。
- 3. 通过 `gsql` 执行 `ALTER SYSTEM SET log_rotation_age TO '1d';` 和 `ALTER SYSTEM SET log_rotation_size TO '100MB';` 启用日志按时间和大小轮转。
- 4. 执行 `gs_ctl reload` 使配置生效。
- 5. 重新执行备份任务 `gs_basebackup -D /data/backup/new_base -h 127.0.0.1 -p 5432`，备份成功完成。
