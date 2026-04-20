# 备库磁盘I/O性能退化导致复制延迟与主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库磁盘I/O性能不足，导致WAL日志回放速度跟不上主库发送速度，复制延迟持续升高。
- **C4-RC-05** → **OB-034**: 备库存储硬件（如磁盘）性能退化，读写延迟增加，同样导致WAL回放速度变慢，复制延迟升高。
- **OB-034** → **OB-036**: 复制延迟的本质是备库回放点（replay_lsn）持续落后于主库发送点（sent_lsn），两者差距不断扩大。
- **OB-036** → **OB-025**: 备库回放慢，主库上已发送但未被备库确认的WAL日志无法被及时清理，导致pg_xlog/pg_wal目录持续堆积，占用大量磁盘空间。
- **OB-025** → **OB-037**: WAL目录空间被未清理的日志占满，导致归档进程（archive_command）尝试移动或复制WAL文件时因目标路径空间不足而执行失败。
- **OB-037** → **OB-027**: 归档失败导致WAL日志无法被移出pg_xlog目录，这些日志文件持续占用数据库实例的存储空间，使得pg_database_size查询结果异常增长。
- **OB-027** → **OB-004**: 磁盘空间紧张，特别是WAL目录所在盘，导致数据库进行I/O操作（如写WAL、checkpoint）时等待时间变长，进而影响所有查询的响应时间。
- **OB-004** → **OB-024**: 查询响应时间升高是业务系统感知到的表象，但运维监控系统最先捕捉到的是底层磁盘使用率超过预设阈值（如90%）的告警。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034, OB-036
- 排除证据: 使用 `gsql -d postgres -c "SELECT sender_sent_location, receiver_replay_location, sync_percent, sync_state FROM pg_stat_get_wal_senders();"` 检查主备网络状态，发现 `sync_state` 为 'Sync'，且 `sender_sent_location` 与 `receiver_replay_location` 的LSN差值稳定，但增长缓慢，说明网络传输正常，瓶颈在回放端。同时，使用 `sar -n DEV 1 5` 监控备库网卡流量，未达到带宽上限。

### 假设 2: E1-RC-03 — 大事务致WAL日志量突增

- 支持该假设的 OB: OB-025, OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, xact_start, query_start, state, query FROM pg_stat_activity WHERE state NOT IN ('idle') ORDER BY xact_start;"` 检查当前活动事务，未发现运行时间极长的事务。同时，查询 `dbe_perf.stat_database` 视图，对比历史WAL生成速率（`pg_stat_get_db_stat_file_bytes` 函数估算），近期并未出现异常峰值，排除了大事务导致WAL洪峰的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主库数据库服务器 `/data` 分区磁盘使用率达到 92%，超过 90% 的告警阈值。告警信息包含文件系统挂载点和当前使用率。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库服务器，首先使用 `df -h` 确认磁盘使用情况，发现 `/data` 分区确实接近满载。进一步使用 `du -sh /data/gaussdb/data/pg_xlog/*` 发现 `pg_xlog` 目录异常巨大，占用了绝大部分空间。初步怀疑是WAL日志堆积。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/data/pg_xlog/*
```

**关键发现**: `/data` 分区使用率92%，其中 `pg_xlog` 目录大小异常，超过500GB。

### 排查过程 [T+15m]

检查WAL归档状态和主备复制状态。首先查看归档日志，发现近期有大量 `archive_command` 执行失败的记录。然后检查主备复制延迟。

**观察到的现象**: OB-037, OB-034, OB-036, OB-027

**执行的命令**:

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -i archive
```

```sql
gsql -d postgres -c "SELECT sender_sent_location, receiver_replay_location, sync_percent, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size('postgres'));"
```

**关键发现**: 1. 日志显示 `archive_command` 频繁因 `No space left on device` 失败。2. 主备复制存在严重延迟，`receiver_replay_location` 远落后于 `sender_sent_location`。3. 数据库逻辑大小正常，但物理 `pg_xlog` 目录巨大，说明是WAL文件积压。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01 (通过检查网络状态和复制sender状态排除), E1-RC-03 (通过检查活动事务和WAL生成历史排除)

### 排查过程 [T+30m]

排除网络和大事务因素后，怀疑问题出在备库。登录备库，检查其I/O状态和数据库负载。发现备库服务器 `iostat` 显示 `await` 指标异常高，磁盘利用率持续100%。同时，备库上的简单查询也变慢。

**观察到的现象**: OB-031, OB-004

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT now() - query_start AS duration, query FROM pg_stat_activity WHERE state = 'active' ORDER BY duration DESC LIMIT 5;"
```

**关键发现**: 备库磁盘 `await` 超过200ms，`%util` 持续100%。备库上一些简单的 `SELECT` 查询也执行了数十秒，响应时间异常。

### 根因确认 [T+45m]

综合所有证据，确认根因。备库的存储硬件（可能是磁盘阵列中某块盘）性能严重退化，导致I/O时延极高。这直接影响了备库回放WAL日志的速度（E1-RC-02），进而引发一系列连锁反应。同时，硬件性能退化本身也是一个独立的根因（C4-RC-05）。两个根因共同作用，导致备库回放极慢，主库WAL堆积，最终触发主库磁盘空间告警。

**确认根因**: E1-RC-02, C4-RC-05
**证据**: 1. 备库 `iostat` 显示磁盘 `await` 极高且利用率100%，是典型的硬件性能瓶颈。2. 主备复制延迟持续增长，且网络和大事务因素已被排除，指向备库回放能力不足。3. 因果链完整：备库I/O差 -> 回放慢 -> 主库WAL堆积 -> 归档失败 -> 磁盘空间耗尽 -> 告警触发。

### 修复措施

短期应急与长期修复。

**修复操作**:

- 1. 短期：在备库服务器上，临时清理非关键日志文件，释放部分空间，确保归档命令能恢复执行，缓解主库空间压力。
- 2. 中期：联系硬件供应商，对备库存储进行诊断和维修/更换故障硬件组件。
- 3. 长期：优化监控，增加对备库I/O性能（如await, util%）和主备复制延迟的告警阈值，做到提前预警。
