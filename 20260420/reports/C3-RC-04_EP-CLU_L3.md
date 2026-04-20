# 备份文件积压致磁盘满，引发主DN异常与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `data_directory` = `/data/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份文件持续累积，占用了大量磁盘空间，导致数据盘使用率持续上升并最终达到100%。
- **OB-024** → **OB-025**: 磁盘空间耗尽后，数据库进程无法在pg_xlog目录下创建新的WAL文件，导致WAL目录大小停止增长，但已存在的WAL文件无法被归档或删除，表现为目录大小异常（无法回收）。
- **OB-025** → **OB-037**: 归档进程尝试将WAL文件移动到已满的归档目录时失败，归档命令因目标磁盘空间不足而执行失败，错误信息被记录在数据库日志中。
- **OB-037** → **OB-040**: 主DN因WAL归档失败，无法继续生成新的WAL日志（受max_wal_size和wal_keep_segments限制），最终导致主DN进程因无法写入WAL而异常退出。CM（Cluster Manager）检测到主DN进程消失，判定该DN下线。
- **OB-040** → **OB-041**: 在分布式集群中，多数派DN下线（本例中因主DN下线，且备DN因磁盘满也无法启动）导致集群无法满足多数派存活条件，CM将集群状态置为不可用（Unavailable）。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 通过 `gsql -d postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE backend_type = 'archiver';"` 查询，发现归档进程状态为 `idle` 而非 `active` 或阻塞状态。进一步检查归档日志 `$GAUSSLOG/pg_log/dn_*/postgresql-*.log`，发现大量 `could not archive file "xxx": No space left on device` 错误，表明归档失败的直接原因是目标磁盘空间不足，而非归档进程本身被锁或其他资源阻塞。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态不可用”告警。DBA通过CM管理界面确认集群状态为“Unavailable”，所有业务连接中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录其中一个CN节点，使用cm_ctl检查集群状态，发现主DN（dn_6001）状态为“Down”，备DN状态为“Normal”但无法提升为主。初步怀疑是DN进程异常。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check -B
```

**关键发现**: cm_ctl query 显示 dn_6001 状态为 Down。cm_ctl check 报告集群健康检查失败，原因为“多数派DN不可用”。

**考虑的假设**: A1-RC-04, A2-RC-02
**排除的假设**: A1-RC-04: 登录备节点检查备DN日志，未发现数据文件损坏的报错。A2-RC-02: 检查主DN所在服务器的系统日志（/var/log/messages），未发现磁盘硬件SMART错误或坏块报告。

### 排查过程 [T+15m]

DBA登录主DN所在服务器，尝试手动启动主DN进程失败。检查数据库日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），发现大量关于WAL归档失败和无法创建WAL文件的致命错误。同时注意到系统命令 `df -h` 显示数据盘 `/data` 使用率为100%。

**观察到的现象**: OB-024, OB-025, OB-037

**执行的命令**:

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/dn1/pg_xlog
```

```sql
ls -lh /backup/archive/ | tail -20
```

**关键发现**: 1. 数据库日志最后几行显示 `PANIC: could not create file "pg_xlog/xxx": No space left on device`。2. 更早的日志有大量 `archive command failed with exit code 1` 和 `No space left on device` 错误。3. `/data` 磁盘已满。4. `/backup` 分区（与归档目录共享）也已满，目录下存在大量日期久远的 `gs_basebackup` 生成的完整备份文件。

**考虑的假设**: C3-RC-01, C3-RC-04
**排除的假设**: C3-RC-01: 通过 gsql 连接到尚存的备DN，查询归档进程状态正常（idle），且日志错误明确指向‘No space left on device’，排除了归档进程被锁阻塞的假设。

### 根因确认 [T+25m]

DBA深入分析磁盘空间占用。发现 `/backup` 目录下除了归档日志，还有大量每周全量备份文件，最近一次清理是在3个月前。备份策略是每周全备但未设置自动清理旧备份，导致备份文件累积占满磁盘。

**确认根因**: C3-RC-04
**证据**: 1. 执行 `du -sh /backup/*` 显示，`/backup/full_backup_*` 目录总大小占用了 `/backup` 分区85%的空间。2. 检查备份脚本和计划任务（crontab），确认没有删除过期备份的步骤。3. 归档目录 `/backup/archive` 与备份目录共享同一文件系统，备份文件积压是导致该文件系统空间耗尽的根本原因。

### 修复措施

1. 紧急清理：在 `/backup` 文件系统上，根据备份保留策略（如保留最近4周），手动删除最旧的全量备份目录以释放空间。2. 恢复服务：磁盘空间释放后，WAL归档自动恢复。使用 `cm_ctl start -n dn_6001` 启动原主DN，CM自动将其作为备DN加入集群，集群状态恢复为“Normal”。3. 长期修复：修改备份脚本，在生成新备份后自动删除超过保留期限的旧备份文件。同时，将归档目录和备份目录规划到不同的物理磁盘或文件系统，避免相互影响。

**修复操作**:

- rm -rf /backup/full_backup_202401* (示例)
- cm_ctl start -n dn_6001
- 更新备份脚本，加入 `find /backup/full_backup_* -mtime +28 -exec rm -rf {} \;` 逻辑
