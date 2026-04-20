# 因数据库突增与磁盘空间不足导致 gs_basebackup 全量备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-01_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-01 — 备份目标路径磁盘空间不足 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-01 | RC | 备份目标路径磁盘空间不足 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **E2-RC-01** → **OB-051**: 备份目标磁盘空间不足，导致备份进程无法写入完整备份文件，表现为剩余空间不足告警。
- **OB-051** → **OB-053**: 由于磁盘空间不足，备份进程在写入过程中因空间耗尽而提前终止，导致生成的备份文件不完整，文件大小远小于预期。
- **OB-053** → **OB-050**: 备份进程因无法完成文件写入而异常退出，返回非零的退出码，表示备份任务失败。
- **OB-027** → **OB-051**: 数据库数据量（pg_database_size）近期因业务导入大量数据而急剧增长，导致本次全量备份所需空间远超历史值，超过了备份目标路径的剩余容量。
- **OB-024** → **OB-051**: 备份目标磁盘的整体使用率已接近100%，剩余空间不足以容纳本次全量备份文件，加剧了空间不足的问题。

## 误导假设

### 假设 1: E2-RC-02 — 备份期间长事务阻塞备份进程

- 支持该假设的 OB: OB-050
- 排除证据: 通过 gsql 连接到数据库，查询 dbe_perf.session_stat 和 pg_stat_activity 视图，未发现运行时间超过备份开始时间的长事务。同时，检查备份日志，未出现 'waiting for AccessShareLock' 或类似锁等待超时的信息。备份进程的报错信息明确指向文件写入错误，而非锁等待超时。

## 诊断过程

### 告警触发 [T+0m]

DBA 收到监控系统告警，显示凌晨执行的例行全量物理备份任务失败。备份脚本的日志显示 gs_basebackup 命令以非零退出码（错误码 1）退出，任务失败。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

DBA 首先登录备份任务执行节点，检查备份日志。日志末尾显示错误信息：'could not write to file \"/backup/gs_basebackup_20240515/base.tar.gz\": No space left on device'。这直接指向磁盘空间问题。DBA 初步怀疑是长事务阻塞导致备份进程获取不到快照而失败（E2-RC-02），因此决定先排查数据库内是否有长事务。

**观察到的现象**: OB-050

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, backend_start, xact_start, query_start, query FROM dbe_perf.session_stat WHERE state <> 'idle' ORDER BY xact_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_activity WHERE backend_type = 'client backend' AND state = 'active' AND now() - xact_start > interval '1 hour';"
```

```sql
tail -n 50 /var/log/gaussdb/pg_log/dn_6001/postgresql-2024-05-15_030000.log
```

**关键发现**: 数据库内未发现运行时间超过1小时的活动事务。数据库日志中也未发现与锁等待或备份进程被阻塞相关的记录。备份日志的错误信息非常明确，是写入文件时磁盘空间不足。

**考虑的假设**: E2-RC-02
**排除的假设**: E2-RC-02：排查后未发现长事务，且错误信息明确为磁盘空间不足，非锁等待。

### 根因确认 [T+25m]

排除长事务阻塞后，DBA 聚焦于磁盘空间问题。首先检查备份目标目录的磁盘使用情况，发现使用率已达99%。然后检查生成的备份文件，发现其大小异常，远小于上周同期的备份文件。接着，DBA 检查数据库本体的数据量增长情况，发现近期有大量数据导入，导致数据库大小激增。综合判断，根本原因是备份目标磁盘空间不足，而空间不足的直接诱因是数据库数据量突增，使得本次备份所需空间超过了磁盘剩余容量。

**确认根因**: E2-RC-01
**证据**: 1. `df -h /backup` 显示备份分区使用率 99%，剩余空间仅 2GB。2. `ls -lh /backup/gs_basebackup_20240515/` 显示 base.tar.gz 文件大小仅为 1.5GB，而上周同期为 25GB。3. `gsql -d postgres -c \"SELECT pg_database_size('my_db');\"` 显示数据库大小已从一周前的 200GB 增长至 280GB。备份所需空间（约280GB）远超目标路径剩余空间（2GB）。

### 修复措施

1. 立即清理备份目录下的历史过期备份文件，释放磁盘空间。2. 扩容备份目标磁盘或迁移至更大容量的存储。3. 执行成功的全量备份。4. 优化监控，增加对备份目标目录磁盘使用率的预警阈值（如>85%告警），并建立数据库增长与备份空间需求的关联监控。

**修复操作**:

- rm -rf /backup/gs_basebackup_20240510/
- 扩容 /backup 所在磁盘文件系统
- 重新执行 gs_basebackup 命令进行全量备份
