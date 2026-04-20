# 主库磁盘因WAL日志无限增长而耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `128`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-05** → **OB-005**: 由于日志文件无限增长，磁盘I/O压力剧增，导致数据库进程（包括WAL归档进程）在写入日志或读取数据时，因等待磁盘I/O而长时间处于running状态，但无实际进展。
- **OB-005** → **OB-037**: 负责执行WAL归档命令的进程（如archive_command中指定的脚本）因磁盘I/O等待而长时间卡住，无法正常完成归档任务，导致归档命令执行失败。
- **OB-037** → **OB-024**: 归档命令持续失败，导致已写满的WAL日志文件无法被及时清理或移动到归档目录。数据库持续生成新的WAL日志，但旧的日志文件无法被移除，最终导致WAL目录所在磁盘的使用率持续上升直至超过阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库（Primary）数据盘使用率超过95%的阈值。告警信息显示磁盘空间在最近几小时内快速消耗。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主库节点，首先检查数据库进程状态和磁盘空间占用详情。发现pg_xlog（WAL日志）目录占用异常巨大。同时观察到数据库中有多个进程长时间处于active状态但无进展。

**观察到的现象**: OB-005, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%dbe_perf%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. /data分区使用率已达98%。2. pg_xlog目录占用超过300GB，远超正常范围。3. pg_stat_archiver视图显示last_failed_time为当前时间，last_failed_wal文件存在，且failed_count持续增加，表明归档命令执行失败。4. 存在多个状态为'active'的会话，其wait_event_type为'IO'，关联查询为WAL写入或常规DML。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01：归档进程本身并未被锁等待阻塞（pg_stat_activity中未发现相关锁等待），而是归档命令执行失败。, C3-RC-03：检查主要业务表大小和膨胀情况，未发现异常增长，排除表/索引膨胀导致。

### 根因确认 [T+30m]

进一步排查归档命令失败的原因。检查归档目标目录和脚本权限，发现归档目录所在存储已满，导致cp命令失败。但根本原因是日志文件本身无限增长，消耗了主库磁盘空间。

**确认根因**: C3-RC-05
**证据**: 1. 执行 `tail -f /data/gaussdb/pg_log/postgresql-*.log` 发现大量 "archive command failed" 错误，原因为 "No space left on device"。2. 检查归档脚本和目录：`df -h /archive` 显示归档目标盘使用率100%。3. 追溯发现，由于业务误操作，在测试环境配置了错误的日志级别（log_min_messages=debug5）且未设置日志轮转策略（log_rotation_size/log_rotation_age），导致数据库日志文件（pg_log）在短时间内膨胀到数百GB，先填满了归档目标盘，进而导致主库WAL无法归档，最终主库自身磁盘被WAL日志填满。

### 修复措施

紧急清理磁盘空间并修正配置。

**修复操作**:

- 1. 临时清理归档目标磁盘的部分历史备份文件，释放空间。
- 2. 手动执行归档命令清理积压的WAL日志：`gs_ctl archive -D /data/gaussdb/data`。
- 3. 修正主库的日志配置参数：`gs_guc reload -D /data/gaussdb/data -c "log_min_messages=warning" -c "log_rotation_size=100MB"`。
- 4. 清理主库节点上过大的历史日志文件（pg_log目录下）。
- 5. 建立日志文件定期清理的运维规范，并检查监控告警是否覆盖归档目标磁盘空间。
