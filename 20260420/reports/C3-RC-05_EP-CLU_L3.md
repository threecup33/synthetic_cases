# 日志文件无限增长导致磁盘满，进而引发DN下线与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
  - `log_directory` = `/gaussdb/data/dn1/pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_size` = `0`
  - `log_truncate_on_rotation` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-05** → **OB-025**: 由于日志文件无限增长，首先会占用WAL目录（pg_xlog）所在分区的空间，导致该目录大小持续异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长持续消耗磁盘空间，最终导致整个数据盘的使用率超过阈值（例如95%）。
- **OB-024** → **OB-054**: 磁盘使用率达到100%后，数据库进程（DN）尝试写入WAL日志或数据文件时，会因磁盘空间不足而触发I/O错误，导致DN进程启动失败或在运行中异常退出。
- **OB-054** → **OB-040**: DN进程因I/O错误无法启动或异常退出后，集群管理器（CM）通过心跳检测发现该DN节点下线，并记录DN下线事件。
- **OB-040** → **OB-041**: 在分布式或主备集群中，当多数派或关键DN节点被CM检测为下线时，集群将因无法满足数据一致性或服务可用性要求而进入不可用状态，拒绝所有读写请求。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: 通过gsql连接数据库，查询归档状态：`SELECT * FROM pg_stat_archiver;`。发现`last_archived_time`字段显示最近归档时间正常，`failed_count`为0。同时检查`archive_mode`和`archive_command`配置正常，且归档目标目录有持续更新的归档文件。这表明WAL日志可以被正常归档和清理，排除了归档进程阻塞导致WAL堆积的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。所有业务应用连接数据库均失败，返回连接被拒绝错误。通过cm_ctl查询集群状态确认告警。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先使用cm_ctl检查集群整体状态，发现一个DN节点状态异常。然后登录该异常DN所在服务器，检查数据库进程和磁盘空间。

**观察到的现象**: OB-040, OB-024, OB-025

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
du -sh /gaussdb/data/dn1/pg_log
```

```sql
tail -n 20 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: 1. cm_ctl显示DN1节点状态为“Down”。2. 数据盘`/gaussdb/data`使用率100%。3. WAL目录(`pg_xlog`)大小约50GB，虽大但非异常暴涨。4. 日志目录(`pg_log`)大小异常，超过200GB，内部有大量历史日志文件。5. 数据库日志末尾显示“No space left on device”错误，随后是进程退出的记录。

**考虑的假设**: C3-RC-01, C3-RC-05
**排除的假设**: C3-RC-01：通过检查归档状态和归档目录，确认WAL归档正常，非WAL堆积导致。

### 根因确认 [T+25m]

深入分析日志目录暴涨的原因。检查数据库日志相关参数配置，并分析日志文件生成模式。

**确认根因**: C3-RC-05
**证据**: 执行gsql命令查看日志参数：`SHOW log_filename; SHOW log_rotation_size; SHOW log_truncate_on_rotation;`。发现`log_rotation_size`设置为0，`log_truncate_on_rotation`为off，且`log_filename`包含时间格式。这意味着日志文件不会按大小切换，只会按天生成新文件，且旧日志文件永远不会被自动清理或覆盖。结合`find`命令发现`pg_log`目录下存在超过一年的每日日志文件，总大小与占满磁盘的空间量吻合。确认根因为日志文件无限增长策略导致磁盘空间耗尽。

### 修复措施

清理磁盘空间以恢复服务，并修改日志配置防止问题复发。

**修复操作**:

- 1. 临时清理：在确保有备份后，删除`pg_log`目录下部分最早的历史日志文件，释放磁盘空间。
- 2. 启动DN：使用`cm_ctl start -n dn1`启动下线的DN节点。
- 3. 修改配置：通过gsql连接数据库，执行`ALTER SYSTEM SET log_rotation_size TO '100MB';` 和 `ALTER SYSTEM SET log_truncate_on_rotation TO on;`。
- 4. 配置日志清理策略：在操作系统层面配置cron任务，定期清理超过30天的数据库日志文件。
- 5. 验证：确认集群状态恢复为“Normal”，磁盘使用率下降至安全水位。
