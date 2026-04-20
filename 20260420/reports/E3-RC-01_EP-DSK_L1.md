# 主备切换失败根因：备库磁盘满未在切换前置检查中被发现

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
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
  - `data_directory` = `/gaussdb/data/dn1`
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-01** → **OB-055**: 运维人员执行主备切换（failover）操作时，切换脚本中的前置检查逻辑未检测到备DN数据目录所在磁盘空间已满，导致检查通过，切换流程继续执行。当备DN尝试启动为新主时，因无法写入新的WAL日志或临时文件而启动失败，表现为拒绝接管。
- **OB-055** → **OB-024**: 备DN拒绝接管导致主备切换失败，集群仍处于原主DN提供服务、备DN启动失败的状态。运维人员检查备DN日志发现启动失败原因为磁盘空间不足，进而通过系统命令（如 `df -h`）确认备DN数据目录所在磁盘使用率已超过95%的告警阈值。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库备节点（Standby DN）的 `/gaussdb` 分区磁盘使用率达到96%，超过90%的告警阈值。同时，业务系统反馈部分查询响应变慢。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录备节点，首先确认磁盘空间使用情况，并检查数据库日志。发现备DN进程已不存在，且日志中有大量关于无法分配WAL缓冲区和创建临时文件的错误。此时，原计划的主备切换演练即将开始。

**观察到的现象**: OB-024, OB-056

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
ps -ef | grep gaussdb
```

**关键发现**: 备DN数据目录所在磁盘使用率96%。备DN日志最后显示 `PANIC: could not write to file "pg_xlog/xlogtemp.12345": No space left on device` 后进程退出。备DN进程未运行。

**考虑的假设**: C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-03（表/索引膨胀致空间持续增长）：通过 `gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('postgres'));"` 查询数据库大小，发现与历史备份相比增长正常，非异常膨胀。, C3-RC-01（归档进程长期阻塞致WAL无法释放）：检查 `archive_mode` 配置为 `on`，但 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 显示 `last_failed_time` 为空，最近归档成功。问题聚焦于当前磁盘已满的状态。

### 根因确认 [T+30m]

在清理部分旧日志文件释放少量空间后，尝试手动启动备DN失败。此时，按原计划执行主备切换命令 `gs_ctl failover -D /gaussdb/data/dn1`。命令执行后，原主DN降为备库，但原备DN（目标新主）启动失败。检查切换脚本日志和备DN新日志，发现切换流程中的 `pre_check.sh` 脚本虽然检查了网络连通性和进程状态，但其磁盘空间检查逻辑存在缺陷：它检查的是 `/` 根分区而非数据库实际数据目录 `/gaussdb` 的剩余空间，导致检查误通过。

**确认根因**: E3-RC-01
**证据**: 1. 查看切换脚本日志 `/var/log/gs_failover.log`，显示 `Pre-check passed: Disk space on / is sufficient.`。2. 脚本源码 `pre_check.sh` 中 `check_disk_space()` 函数使用 `df -P / | awk 'NR==2 {print $4}'`，确认为检查根目录。3. 此时执行 `df -h /gaussdb` 显示使用率仍为94%，空间不足导致备DN作为新主启动时立即因无法写入WAL而失败，错误信息与之前一致。

### 修复措施

修复切换脚本的前置检查逻辑，并紧急清理磁盘空间以恢复集群。

**修复操作**:

- 紧急清理备节点 `/gaussdb/data/dn1/pg_log/` 下的历史日志文件，释放约10%的磁盘空间。
- 修正运维切换脚本 `pre_check.sh` 中的 `check_disk_space()` 函数，改为检查数据库配置参数 `data_directory` 或 `wal_log_directory` 对应的实际路径。
- 在磁盘空间充足后，重新执行 `gs_ctl failover` 命令，切换成功。
- 复盘并规定所有运维操作脚本必须明确检查目标业务目录的磁盘空间，而非笼统检查根分区。
