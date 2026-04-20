# 因WAL归档失败导致物理备份进程异常退出

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-05_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | E2-RC-05 — WAL归档失败致备份不完整 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `/home/opengauss/archive_script.sh %p %f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-05 | RC | WAL归档失败致备份不完整 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-05** → **OB-037**: 由于归档命令配置错误（如脚本路径不存在），导致WAL日志文件无法被成功复制到归档存储，归档进程持续报错。
- **OB-037** → **OB-025**: 归档命令持续失败，导致pg_xlog（或pg_wal）目录下的WAL日志文件无法被清理，旧日志持续堆积，目录占用空间快速增长。
- **OB-025** → **OB-050**: gs_basebackup进行物理备份时，需要读取并复制所有WAL日志文件。由于WAL目录异常巨大，备份进程在复制过程中因磁盘I/O压力或超时而失败，返回非0退出码。

## 诊断过程

### 告警触发 [T+0m]

夜间例行物理备份任务失败告警。通过备份脚本日志发现，执行 gs_basebackup 命令时进程异常退出，返回码为1。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主库节点，首先检查备份命令本身和磁盘空间。

**执行的命令**:

```sql
df -h /data
```

```sql
tail -100 /var/log/backup.log
```

**关键发现**: 备份目标路径空间充足，备份日志显示 gs_basebackup 在复制数据文件一段时间后卡住，最终超时退出。初步怀疑是数据库内部问题。

**考虑的假设**: E2-RC-01, E2-RC-03
**排除的假设**: E2-RC-01（目标路径空间充足），E2-RC-03（备份命令语法和权限检查正常）

### 排查过程 [T+15m]

检查数据库状态和关键目录大小，发现WAL目录异常。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
du -sh /data/openGauss/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. pg_xlog 目录大小超过200GB，远超正常范围。2. 查询 pg_stat_archiver 视图显示 last_failed_time 为当前时间，last_failed_wal 有值，表明归档持续失败。

**考虑的假设**: E2-RC-05

### 根因确认 [T+25m]

进一步检查归档配置和日志，确认根因。

**执行的命令**:

```sql
cat /data/openGauss/data/postgresql.conf | grep archive
```

```sql
tail -50 /data/openGauss/data/pg_log/postgresql-*.log
```

**确认根因**: E2-RC-05
**证据**: 1. 配置文件 archive_command 指向的脚本路径 '/home/opengauss/archive_script.sh' 不存在（该脚本曾被误删除）。2. 数据库日志中持续打印 'archive command failed with exit code 127' 错误，与配置错误相符。归档失败导致WAL堆积，进而使依赖完整WAL链的 gs_basebackup 失败。

### 修复措施

修复归档命令并清理积压的WAL日志。

**修复操作**:

- 1. 恢复正确的归档脚本并修正 archive_command 配置。
- 2. 执行 gs_ctl checkpoint 强制创建检查点。
- 3. 手动执行归档命令测试成功。
- 4. 观察 pg_xlog 目录大小逐渐恢复正常后，重新发起备份任务并成功。
