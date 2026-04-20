# 主备网络带宽瓶颈引发复制延迟，最终导致主库磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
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
  - `max_connections` = `1000`
  - `lock_timeout` = `1min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-01** → **OB-032**: 主备节点间网络带宽被其他应用大量占用，导致WAL传输速率受限，网络监控显示带宽使用率持续接近上限。
- **OB-032** → **OB-034**: 网络带宽瓶颈导致备库接收WAL日志的速度远低于主库生成速度，主备间的sent_lsn与replay_lsn差距持续拉大，复制延迟持续升高。
- **C3-RC-06** → **OB-034**: 主备复制延迟是导致主库WAL无法回收的直接原因，因为主库需要为延迟的备库保留未应用的WAL日志。
- **OB-034** → **OB-025**: 由于复制延迟，主库的pg_xlog（或pg_wal）目录中为备库保留的WAL日志文件无法被删除或回收，导致该目录占用空间持续异常增长。
- **OB-025** → **OB-004**: WAL目录所在磁盘空间被大量WAL文件占用，导致数据库进行checkpoint、事务提交等需要写入WAL的操作时，I/O等待时间显著增加，进而引起查询响应时间异常升高。
- **OB-004** → **OB-005**: 响应时间升高的查询在系统中堆积，表现为大量查询长时间处于‘active’状态，看起来像是‘running无进展’，实际上是等待I/O资源。
- **OB-005** → **OB-012**: 长时间运行的查询可能持有锁（如表锁、行锁），后续需要访问相同对象的查询会被阻塞，等待时间超过配置的lock_timeout参数，产生锁等待超时错误或长时间等待。
- **OB-012** → **OB-024**: 虽然锁等待本身不直接消耗磁盘空间，但它是整个系统因磁盘空间不足导致I/O性能恶化、进而引发一系列连锁反应的最终用户可见表象之一。磁盘空间告警（OB-024）是触发本次排查的源头。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 检查归档状态：使用 `gsql -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_archived_time` 时间戳持续更新，`failed_count` 为0。同时检查 `archive_command` 配置的脚本执行日志，未发现失败记录。这表明归档进程运行正常，WAL文件能被成功归档，因此归档阻塞不是WAL堆积的原因。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: 排查临时文件目录：使用 `du -sh $PGDATA/pg_tblspc/*` 和检查系统 `/tmp` 目录，未发现异常巨大的临时文件占用。同时查询 `dbe_perf.session_memory` 和 `pg_stat_database` 中的 `temp_files` 和 `temp_bytes` 统计信息，近期数值处于正常基线水平，未出现突增。排除了临时文件导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

登录主节点，首先使用 `df -h` 确认磁盘使用率。然后定位占用空间最大的目录，发现 `$GAUSSDATA/pg_xlog` 目录异常巨大。初步怀疑是WAL日志堆积。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh $GAUSSDATA/* | sort -rh | head -10
```

```sql
ls -lh $GAUSSDATA/pg_xlog | wc -l
```

**关键发现**: `/data` 分区使用率96%，其中 `$GAUSSDATA/pg_xlog` 目录占用超过300GB，远超正常范围（通常几十GB）。目录内WAL文件数量超过5000个。

**考虑的假设**: C3-RC-01, C3-RC-02
**排除的假设**: C3-RC-01 (归档正常), C3-RC-02 (临时文件正常)

### 排查过程 [T+30m]

排除归档和临时文件问题后，开始检查复制状态。同时，应用团队反馈部分关键业务查询变慢，且有事务报锁等待超时。

**观察到的现象**: OB-034, OB-004, OB-005, OB-012

**执行的命令**:

```sql
gsql -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"
```

```sql
gsql -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'WALSync' OR wait_event LIKE '%WAL%';"
```

```sql
gs_ctl query -D $GAUSSDATA
```

**关键发现**: 备库（Standby）的 `replay_lsn` 严重落后于主库的 `sent_lsn`，延迟超过2小时。`pg_stat_replication` 显示 `state='streaming'` 但 `replay_lsn` 增长缓慢。同时，`pg_stat_activity` 中观察到多个查询状态为 `active` 且持续时间长，部分等待事件为 `WALSync` 或 `DataFileRead`。

**考虑的假设**: C3-RC-06

### 根因确认 [T+60m]

深入分析复制延迟的原因。检查主备节点间的网络状况和备库自身负载。

**执行的命令**:

```sql
ssh standby-node "sar -n DEV 1 5"
```

```sql
ssh standby-node "iostat -x 1 5"
```

```sql
gsql -c "SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes FROM pg_stat_replication;"
```

```sql
检查网络监控历史数据
```

**确认根因**: C3-RC-06, E1-RC-01
**证据**: 1. 网络监控显示，在主备同步的网卡接口上，过去24小时的平均带宽使用率持续在90%以上，峰值接近线速，存在明显的带宽瓶颈（OB-032 -> E1-RC-01）。2. 备库的I/O和CPU使用率正常，排除备库自身性能问题。3. 主库因 `wal_keep_segments` 和复制延迟机制，必须保留所有未在备库应用的WAL文件，导致 `pg_xlog` 目录不断增长（OB-034 -> C3-RC-06）。两个根因（网络带宽不足和由此引发的复制延迟）共同作用，导致主库磁盘空间耗尽。

### 修复措施

采取临时和长期措施解决磁盘空间问题并消除根因。

**修复操作**:

- 临时措施：在业务低峰期，手动清理部分早期WAL文件（需确保备库不再需要），并扩容 `/data` 分区。
- 长期措施：1. 与网络团队协调，为主备同步链路增加带宽或配置 QoS 保证数据库同步流量。2. 优化 `wal_keep_segments` 参数，在保证可恢复性的前提下适当调整。3. 加强网络带宽和复制延迟的监控告警。
