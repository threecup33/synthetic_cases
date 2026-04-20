# 备份与日志文件堆积致磁盘耗尽引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `数据目录` = `/gaussdb/data/dn1`
  - `备份目录` = `/gaussdb/backup`
  - `日志目录` = `/gaussdb/data/dn1/pg_log`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份脚本未配置清理策略，导致备份目录下累积了大量历史备份文件，持续占用磁盘空间，最终使数据盘使用率超过95%的告警阈值。
- **C3-RC-05** → **OB-025**: 日志轮转配置错误（log_rotation_size设置过大），导致pg_log目录下的日志文件无限增长，持续占用磁盘空间，加剧了磁盘使用率上升。
- **OB-024** → **OB-004**: 磁盘空间不足导致数据库进程在写入数据文件或WAL日志时，I/O操作需要等待可用空间或进行空间回收，磁盘I/O等待时间增加，进而导致查询响应时间升高。
- **OB-024** → **OB-005**: 磁盘空间接近耗尽，数据库后台进程（如checkpointer、bgwriter）和用户事务在执行需要磁盘写入的操作时被阻塞，表现为语句长时间处于running状态但无进展。
- **OB-004** → **OB-042**: 数据库内部因磁盘空间问题出现性能严重下降和进程阻塞，导致新的客户端连接请求无法被正常处理和响应，gsql连接返回超时或拒绝连接错误。
- **OB-005** → **OB-042**: 大量活跃会话因等待I/O而挂起，消耗了所有可用连接槽位，导致新的连接请求无法建立，客户端连接全部被拒绝。
- **OB-042** → **OB-041**: 集群管理器（CM）检测到主DN无法接受任何新的客户端连接，且内部健康检查也失败，判定该DN故障。由于是单主备架构，备DN因同步延迟或配置问题未能及时接管，CM将整个集群状态标记为不可用（Unavailable）。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: 检查归档状态：使用 gsql 连接数据库，查询 `SELECT * FROM pg_stat_archiver;`，发现 `last_archived_time` 是最新的，`failed_count` 为0。同时检查 `archive_command` 配置和归档目标目录，确认WAL文件已被正常归档和清理，归档进程未阻塞。因此WAL目录增长并非由于归档失败。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-004
- 排除证据: 检查临时文件目录：登录数据库节点，检查 `$GAUSSLOG/pg_tmp*` 和 `$GAUSSDATA/base/pgsql_tmp` 目录。使用 `du -sh` 命令发现其总大小仅几百MB，与已占用的数百GB磁盘空间相比微不足道。同时查询 `dbe_perf.session_stat_activity` 未发现大量正在执行排序/哈希的会话。排除了临时文件堆积导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：GaussDB集群状态变为'不可用'。DBA尝试使用gsql连接数据库，均返回'connection refused'或超时错误。CM管理界面显示集群状态为'Unavailable'，主DN状态为'Down'。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先通过SSH登录主数据库节点，检查数据库进程状态。使用 `cm_ctl query` 确认CM认为主DN异常。尝试手动启动主DN进程：`gs_ctl start -D /gaussdb/data/dn1 -Z single_node`，启动失败，日志中提示 'No space left on device'。

**观察到的现象**: OB-024

**执行的命令**:

```sql
cm_ctl query
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -Z single_node
```

```sql
tail -n 50 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: 数据库启动失败，直接原因为磁盘空间不足。检查磁盘使用率：`df -h /gaussdb`，发现 `/gaussdb` 挂载点使用率已达99%。

### 排查过程 [T+15m]

需要定位是哪个目录或文件占用了大量空间。使用 `du -sh /gaussdb/*` 和 `du -sh /gaussdb/data/dn1/*` 进行逐层分析。发现 `/gaussdb/backup` 目录占用约400GB，`/gaussdb/data/dn1/pg_log` 目录占用约150GB，两者合计已远超磁盘容量。同时，业务反馈最近几天部分复杂查询变慢，应用有超时。

**观察到的现象**: OB-025, OB-027, OB-004, OB-005

**执行的命令**:

```sql
du -sh /gaussdb/*
```

```sql
du -sh /gaussdb/data/dn1/*
```

```sql
gsql -d postgres -c "SELECT pg_database_size('my_db');"
```

```sql
gsql -d postgres -c "SELECT schemaname, tablename, pg_total_relation_size(schemaname||'.'||tablename) FROM pg_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY 3 DESC LIMIT 5;"
```

**关键发现**: 备份目录存在大量以日期命名的 `.tar.gz` 文件，时间跨度超过半年，显然未定期清理。pg_log目录下日志文件体积巨大，单个文件超过1GB，且数量众多。数据库实际数据文件大小（`pg_database_size`）正常，未发生突增。业务查询变慢与磁盘I/O等待有关。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-01 (通过检查归档状态排除), C3-RC-02 (通过检查临时文件目录大小排除), C3-RC-03 (通过检查表大小排除)

### 根因确认 [T+30m]

深入分析备份和日志配置。检查备份脚本 `crontab -l` 和脚本内容，发现脚本只有备份命令，没有删除过期备份的逻辑。检查数据库日志配置 `cat /gaussdb/data/dn1/postgresql.conf | grep log`，发现 `log_rotation_size = 100MB` 配置正确，但 `log_filename` 模式可能导致旧文件未被覆盖？进一步检查发现，是运维人员错误地将日志轮转的清理脚本移除了，导致旧的 `.log` 和 `.log.csv` 文件一直堆积。

**确认根因**: C3-RC-04, C3-RC-05
**证据**: 1. 备份目录 `/gaussdb/backup` 下存在超过180个历史全量备份文件，最早的为6个月前，总大小约400GB。备份脚本中无 `find /gaussdb/backup -mtime +30 -name "*.tar.gz" -delete` 之类的清理命令。2. 日志目录 `/gaussdb/data/dn1/pg_log` 下存在超过1000个日志文件，总大小150GB。经查，原有的日志清理脚本 `/usr/local/bin/clean_old_logs.sh` 已被误删除，导致日志无限累积。这两个独立原因共同耗尽了磁盘空间。

### 修复措施

1. 紧急清理：立即删除过期的备份文件（保留最近7天）和部分最早的历史日志文件，释放磁盘空间。2. 启动数据库：磁盘空间释放后，使用 `cm_ctl start` 启动集群，恢复服务。3. 修复配置：在备份脚本中添加自动清理过期备份的逻辑（如保留最近30天）。恢复或重新部署日志定期清理脚本（如每日清理7天前的日志）。4. 加强监控：在监控平台中添加对备份目录和日志目录大小的专项监控，设置使用率告警阈值（如80%）。

**修复操作**:

- find /gaussdb/backup -mtime +7 -name "*.tar.gz" -exec rm {} \;
- find /gaussdb/data/dn1/pg_log -mtime +3 -name "*.log*" -exec rm {} \;
- cm_ctl start
- 编辑备份cron job，添加清理命令
- 部署新的日志清理脚本并加入cron
