# 主备复制延迟引发WAL堆积导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 localheartbeatport=5434 remotehost=192.168.1.11 remoteport=5432 remoteheartbeatport=5434`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-06** → **OB-025**: 主库产生的WAL日志需要被备库接收并应用后才能被回收。由于主备复制延迟，备库的replay_lsn长期落后于主库的flush_lsn，导致主库的pg_xlog/pg_wal目录下大量已刷盘的WAL文件因未被备库确认而无法被删除或归档，目录大小持续增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog/pg_wal）是数据库数据目录的重要组成部分。其大小异常增长会直接占用大量磁盘空间，导致数据盘的整体使用率快速上升并超过告警阈值。
- **OB-024** → **OB-034**: 磁盘使用率过高（例如超过95%）可能导致系统I/O性能下降，甚至影响WAL sender进程向备库发送WAL日志的效率。同时，告警系统在检测到磁盘空间不足时，会触发高优先级告警，其中可能包含对复制延迟的关联性检查，从而将复制延迟作为最直观的用户侧表象进行上报。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续触发告警：1. 主备复制延迟持续超过5分钟。2. 主库数据盘使用率超过95%。DBA首先注意到的是复制延迟告警（OB-034）。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和磁盘空间。

**观察到的现象**: OB-034, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location(), pg_last_xlog_replay_location();"
```

**关键发现**: 1. pg_stat_get_wal_senders显示备库的receiver_replay_location远落后于主库的sender_sent_location，延迟约500MB。2. 数据盘使用率96%，其中pg_xlog目录占用高达120GB，远超正常范围（通常几十GB）。3. 主库当前WAL位置与备库回放位置差距巨大。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-01：检查归档命令和日志，发现归档进程运行正常，/archive目录下文件持续增长，说明WAL能被正常归档，但主库pg_xlog目录旧文件仍未删除，问题不在归档阻塞。, C3-RC-03：检查主要业务表大小和膨胀情况（SELECT schemaname, relname, pg_size_pretty(pg_relation_size(relid)) FROM pg_stat_user_tables ORDER BY pg_relation_size(relid) DESC LIMIT 10;），未发现异常增长，表空间稳定。

### 根因确认 [T+25m]

深入分析WAL堆积原因，确认是复制延迟导致主库WAL保留策略生效，无法回收旧文件。

**确认根因**: C3-RC-06
**证据**: 1. 执行 `gsql -d postgres -c \"SELECT pg_xlogfile_name(pg_current_xlog_location()), pg_xlogfile_name(pg_stat_get_wal_senders().receiver_replay_location) FROM pg_stat_get_wal_senders();\"`，确认备库回放的文件名与主库当前文件名相差甚远。2. 查询 `SELECT * FROM pg_stat_get_wal_senders();` 显示备库状态为 'async'，但 replay_lsn 增长极其缓慢。3. 检查主库参数 `max_size_for_xlog_prune` 为0，表示依赖备库反馈来回收WAL。由于备库回放慢，主库必须保留从备库反馈点之后的所有WAL，导致堆积。根本原因是备库I/O性能不足（OB-034的因），引发了主库WAL堆积（OB-025）和磁盘满（OB-024）。

### 修复措施

解决备库回放慢的问题并清理磁盘空间。

**修复操作**:

- 1. 登录备库，排查I/O性能问题（发现是底层存储带宽被其他应用占用），协调资源。
- 2. 临时在主库扩大 `wal_keep_segments` 以防WAL被过早覆盖，但这不是根本解决。
- 3. 在业务低峰期，重启备库的WAL receiver进程以加速追赶：`gs_ctl restart -D /data/gaussdb/data/standby -m fast`。
- 4. 监控备库回放位置，待其逐步追上主库后，主库pg_xlog目录的旧文件被自动清理，磁盘使用率回落。
- 5. 长期方案：优化备库硬件配置，调整主库 `max_size_for_xlog_prune` 设置一个合理的上限作为安全兜底。
