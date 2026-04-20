# 大事务导致WAL积压与归档失败，引发主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_level` = `logical`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /data/archive/%f`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个未提交的大事务（例如批量数据清理）持续生成大量WAL日志，导致pg_xlog目录下的WAL文件快速累积，目录大小急剧增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘上，其异常增长直接导致该数据盘的使用率迅速攀升并超过告警阈值（如90%）。
- **OB-024** → **OB-037**: 磁盘使用率过高，导致归档进程尝试将WAL文件移动到同样位于该磁盘的归档目录时，因空间不足而执行失败，归档状态持续为失败。
- **OB-037** → **OB-038**: 归档失败导致WAL文件无法被及时清理。对于启用了逻辑复制的场景，主库需要为备库保留未应用的WAL日志，这些无法归档和删除的WAL日志堆积在逻辑复制槽中，造成复制槽积压（restart_lsn与confirmed_flush_lsn差距巨大）。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库需要回放的WAL日志量巨大。即使网络通畅，备库的WAL replay进程也需要花费大量时间追赶主库的WAL生成进度，导致主备复制延迟（sent_lsn与replay_lsn的差值）持续升高且无法收敛。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 查询复制状态，发现备库的 `sent_lsn` 与 `write_lsn` 差距很小，说明WAL数据已成功发送到备库所在主机。同时，使用 `sar -n DEV 1 5` 监控主备节点间网卡流量，发现带宽利用率远未达到上限。这排除了网络带宽是复制延迟瓶颈的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replication lag）持续升高，已超过30分钟，且延迟值仍在不断增大。同时收到磁盘使用率超过90%的告警。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和网络状况，以排除常见的网络问题。然后检查WAL归档状态和磁盘空间使用详情。

**观察到的现象**: OB-037, OB-025, OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
sar -n DEV 1 5
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver WHERE last_failed_time IS NOT NULL ORDER BY last_failed_time DESC LIMIT 5;"
```

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog
```

**关键发现**: 1. 复制状态显示 `sent_lsn` 与 `write_lsn` 接近，但 `replay_lsn` 远落后。2. 网络带宽空闲。3. `pg_stat_archiver` 显示最近多次归档失败，原因为 'disk full'。4. `/data` 分区使用率95%，其中 `/data/gaussdb/data/db1/pg_xlog` 目录占用超过200GB。5. 查询 `pg_replication_slots` 发现逻辑复制槽的 `restart_lsn` 远小于当前 `pg_current_wal_lsn()`，积压严重。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)，证据：网络监控显示带宽充足，且WAL发送进度正常。

### 根因确认 [T+25m]

DBA聚焦于WAL异常增长的原因。通过查询当前活动事务和WAL生成速率，定位到罪魁祸首。

**确认根因**: E1-RC-03
**证据**: 执行 `gsql -d postgres -c "SELECT pid, xact_start, query_start, state_change, state, query FROM dbe_perf.session_history WHERE query LIKE '%DELETE%' ORDER BY xact_start LIMIT 10;"` 发现一个从数小时前开始的 `DELETE FROM large_table WHERE ...` 事务仍在运行。同时，执行 `gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), '0/0')/1024/1024 as wal_size_mb;"` 并间隔一分钟再次查询，计算得出WAL生成速率异常高（>100MB/s），远超日常水平。这证实了一个未提交的大删除事务正在疯狂产生WAL日志。

### 修复措施

紧急终止大事务以停止WAL增长，并清理磁盘空间。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止运行大事务的会话。
- 事务终止后，观察发现WAL生成速率恢复正常。
- 由于事务回滚会继续产生WAL，等待一段时间后，归档进程成功清理部分WAL文件，磁盘使用率开始下降。
- 后续建议：1. 将大批量删除操作改为分批次提交。2. 调整 `max_size_for_xlog_prune` 参数，在归档失败时允许强制清理部分WAL（需评估数据丢失风险）。3. 监控长事务并设置告警。
