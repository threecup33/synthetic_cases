# 数据导入操作引发磁盘空间耗尽，导致WAL归档阻塞与集群查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-03** → **OB-024**: 运维操作（如数据迁移、大表创建）需要大量临时磁盘空间，导致目标DN节点的数据盘使用率快速上升并超过安全阈值（如95%）。
- **OB-024** → **OB-025**: 磁盘空间不足导致WAL日志无法被及时归档清理，WAL日志文件在pg_xlog目录下持续堆积，目录大小异常增长。
- **OB-025** → **OB-037**: WAL日志文件堆积导致归档进程（如配置的archive_command）在尝试归档时，因目标归档存储空间也已满或权限问题（由磁盘满间接引发）而持续执行失败。
- **OB-037** → **OB-005**: 归档命令持续失败会阻塞检查点（checkpoint）的完成，因为未归档的WAL日志不能被回收。这导致后续所有需要写入WAL的事务（包括用户查询）在等待WAL写入时被阻塞，表现为语句长时间处于running状态但无进展。
- **OB-005** → **OB-004**: 大量关键业务查询被WAL写入阻塞，整体系统吞吐量急剧下降，从应用视角观察到的就是查询响应时间（P99/P95）异常升高，最终触发应用超时告警。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-037, OB-005
- 排除证据: DBA检查了运维操作（数据导入）脚本的前置检查日志，发现所有环境检查（如网络连通性、端口、用户权限）均显示为通过（PASS）。同时，使用 `gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status='pending';"` 查询，发现大量线程等待事件为 'WalWriter' 或 'BgWriter' 相关，而非权限或环境检查失败相关的等待。这排除了前置检查失败导致操作阻塞的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心交易系统的多个关键查询接口响应时间P99从平时的200ms飙升至15秒以上，大量请求超时。监控大盘显示整体数据库TPS下降超过80%。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，使用gsql检查当前活动会话。发现大量会话状态为‘active’，但执行时间远超正常范围。同时注意到有运维同事正在执行一个大规模历史数据导入任务。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 发现多个数据导入会话已运行超过1小时，同时大量业务查询会话的‘duration’时间异常长（>30秒），但查询本身很简单。

**考虑的假设**: B2-RC-01, E3-RC-01
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞) - 通过查询 `pg_locks` 视图，未发现大量行锁（tuple）等待，主要锁等待与WAL写入相关。

### 排查过程 [T+20m]

怀疑是运维操作（数据导入）引发的问题。检查导入任务的目标DN节点（dn_3）状态和资源。通过CM工具和OS命令检查。

**观察到的现象**: OB-024, OB-025, OB-037

**执行的命令**:

```sql
cm_ctl query -Cvid dn_3
```

```sql
ssh dn3_host "df -h /gaussdb/data"
```

```sql
ssh dn3_host "du -sh /gaussdb/data/pg_xlog"
```

**关键发现**: CM显示dn_3状态为Normal，但OS检查发现其数据盘 `/gaussdb/data` 使用率达到98%。WAL目录 (`pg_xlog`) 大小高达120GB，远超正常范围（通常<20GB）。检查归档日志发现大量失败记录。

**考虑的假设**: E3-RC-01
**排除的假设**: E3-RC-01 - 如red_herrings中所述，检查了运维脚本日志和数据库等待事件，排除了前置检查失败的可能。

### 根因确认 [T+35m]

将现象串联分析。数据导入操作需要大量临时空间和产生大量WAL日志，导致目标DN（dn_3）磁盘被写满。磁盘满导致WAL归档命令失败，进而阻塞了检查点和WAL回收。这最终使得所有需要写入WAL的事务（包括简单查询）被阻塞，引发全局性能雪崩。

**确认根因**: E3-RC-03
**证据**: 1. `df` 命令确认 dn_3 数据盘使用率98%。2. `pg_xlog` 目录大小异常（120GB）。3. DN日志中持续出现 `archive command failed with exit code 1` 和 `could not write to log file: No space left on device` 错误。4. `pg_stat_archiver` 视图显示 `last_failed_time` 为最近时间，`failed_count` 持续增长。5. 停止数据导入任务并清理部分空间后，WAL归档恢复，查询阻塞立即缓解，验证了因果链。

### 修复措施

采取紧急措施恢复业务，并制定长期预防策略。

**修复操作**:

- 1. 立即中止引发问题的大规模数据导入运维任务。
- 2. 紧急清理目标DN (dn_3) 磁盘空间：删除过期的日志文件、临时备份文件，将部分WAL日志手动移动到其他存储并调整归档路径。
- 3. 监控WAL归档状态，确认归档进程恢复，观察 `pg_stat_archiver` 的 `last_archived_time` 更新。
- 4. 业务查询响应时间在归档恢复后5分钟内逐步恢复正常。
- 5. 事后优化：对所有运维操作增加目标节点磁盘空间预检步骤；设置更积极的磁盘使用率告警阈值（如85%）；评估并调整WAL保留策略。
