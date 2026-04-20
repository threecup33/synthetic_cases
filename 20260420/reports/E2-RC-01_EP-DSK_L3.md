# GaussDB物理备份因目标盘空间不足失败并触发磁盘告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份目标路径所在的磁盘分区剩余空间不足以容纳完整的物理备份文件，导致备份进程在写入时检测到空间不足。
- **OB-051** → **OB-050**: gs_basebackup进程在尝试写入备份数据时，因目标磁盘空间不足而触发I/O错误，进程异常退出并返回非零退出码。
- **OB-050** → **OB-053**: 备份进程因空间不足提前终止，导致生成的备份文件不完整，文件大小远小于预期或为空文件。
- **OB-053** → **OB-024**: 备份文件虽然异常，但仍占用了部分磁盘空间。更重要的是，数据库主库数据文件（pg_database_size）在备份期间持续增长，与备份失败无关，但共同导致磁盘使用率最终超过告警阈值。
- **OB-027** → **OB-024**: 业务应用持续写入大量数据，导致数据库主库的数据文件物理大小（pg_database_size）在短时间内显著增加，直接消耗了磁盘空间。

## 误导假设

### 假设 1: E2-RC-02 — 备份期间长事务阻塞备份进程

- 支持该假设的 OB: OB-050
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.session_stat_activity 视图，未发现运行时间超过备份开始时间的长事务。同时，检查 pg_stat_activity 中等待事件，未发现备份进程（gs_basebackup）处于等待 AccessShareLock 的状态。备份日志中也无‘waiting for AccessShareLock’或类似锁等待超时的记录。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）的 `/backup` 目录所在磁盘分区使用率达到95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA首先登录主节点，检查磁盘空间使用详情，并发现 `/backup` 目录下有一个新生成的但大小异常的备份文件。同时，检查备份任务日志发现失败记录。初步怀疑是备份失败导致空间未释放或备份进程被阻塞。

**观察到的现象**: OB-053, OB-050, OB-027

**执行的命令**:

```sql
df -h /backup
```

```sql
ls -lh /backup/gaussdb_full_backup_$(date +%Y%m%d).tar
```

```sql
tail -50 /gaussdb/log/pg_log/postgresql-$(date +%Y-%m-%d)*.log | grep -A5 -B5 basebackup
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
du -sh /gaussdb/data/dn1/base
```

**关键发现**: 1. `/backup` 分区使用率95.5%，剩余空间仅10GB。2. 备份文件 `/backup/gaussdb_full_backup_20231027.tar` 大小仅为1.2GB，远小于平时约50GB的规模。3. 数据库日志显示 gs_basebackup 进程于告警前启动，但随后报错‘could not write to file "/backup/...": No space left on device’并退出，返回码为1。4. 数据库会话中无长事务。5. 数据库数据目录大小约为200GB，较上周增长约20GB。

**考虑的假设**: E2-RC-02, E2-RC-01
**排除的假设**: E2-RC-02 (通过检查会话和等待事件，排除了长事务阻塞备份进程的可能性)

### 根因确认 [T+25m]

DBA综合所有信息，确认根因。备份启动时，目标分区剩余空间已不足以容纳完整的数据库备份（约50GB）。虽然备份进程因空间不足而失败，但失败前已写入部分数据（1.2GB）。与此同时，业务数据持续增长（pg_database_size突增），两者共同作用，最终将磁盘使用率推高至告警阈值。

**确认根因**: E2-RC-01
**证据**: 1. 备份日志明确报错‘No space left on device’。2. `df` 命令显示备份目标分区 `/backup` 在备份开始前剩余空间仅约10GB。3. 计算所需备份大小（数据目录200GB + 必要的WAL）远大于10GB。4. 排除锁阻塞等其他干扰因素。

### 修复措施

清理 `/backup` 目录下的历史备份文件以释放空间，并扩容备份磁盘或更改备份至更大容量的存储。同时，优化备份策略，增加备份前磁盘空间检查，并设置更早的磁盘使用率预警。

**修复操作**:

- 1. 清理 /backup 目录中过期的历史备份文件。
- 2. 监控告警恢复后，重新执行 gs_basebackup 命令进行全量备份。
- 3. 将备份前磁盘空间检查脚本加入备份任务流程。
- 4. 计划对备份存储进行扩容。
