# 备库I/O瓶颈导致主库WAL积压与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库磁盘I/O性能差，导致WAL日志回放速度（apply）远低于主库WAL发送速度，sent_lsn与replay_lsn的差距持续拉大，复制延迟持续升高。
- **OB-034** → **OB-024**: 主备复制延迟持续升高，导致主库需要为备库保留大量未应用的WAL日志文件（pg_xlog目录），无法被正常清理或归档，WAL日志文件在主库磁盘上持续累积，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主库（Primary）节点磁盘使用率超过90%的告警。DBA登录主库节点，使用`df -h`命令确认`/data`分区（数据库数据目录所在分区）使用率已达95%，且仍在缓慢增长。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA首先排查空间占用大户。使用`du -sh /data/gaussdb/data/pg_xlog/*`命令，发现`pg_xlog`目录占用空间异常巨大，远超正常水平。随后检查主备复制状态。

**观察到的现象**: OB-034

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/*
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_xlog_location_diff(pg_current_xlog_location(), replay_location)) AS replication_lag FROM pg_stat_get_wal_receiver();"
```

**关键发现**: 1. `pg_xlog`目录占用超过200GB。2. 查询`pg_stat_replication`视图显示，备库（Standby）状态为`streaming`，但`sent_lsn`与`replay_lsn`差距巨大，复制延迟达到数小时。3. 备库的`replay_lsn`增长极其缓慢。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-02
**排除的假设**: E1-RC-01（网络带宽不足）：通过`ping`和`iperf`测试，主备间网络带宽充足，延迟正常，排除网络问题。, E1-RC-03（大事务致WAL日志量突增）：检查`pg_stat_activity`和近期WAL生成速率（`pg_current_xlog_insert_location`差值），未发现异常的大事务或WAL生成速率突增。

### 根因确认 [T+30m]

DBA登录备库节点进行深入排查。检查备库的I/O状况和数据库进程状态。

**确认根因**: E1-RC-02
**证据**: 1. 在备库执行`iostat -x 1`，发现`vdb`（数据盘）的`%util`持续接近100%，`await`（平均I/O等待时间）高达数百毫秒，表明磁盘I/O存在严重瓶颈。2. 检查备库`pg_log`，发现大量`WAL redo`相关日志的耗时记录异常长。3. 备库的`pg_stat_database`视图显示，`blks_read`速率很高，但`blk_read_time`增长更快，印证了读I/O性能差。综合判断，备库磁盘I/O能力严重不足，是导致复制延迟（apply lag）并进而引发主库WAL积压和磁盘空间告警的根本原因。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时措施】在主库执行`CHECKPOINT`，并尝试手动清理部分较早的WAL日志（需谨慎评估备库同步位置）。考虑临时增加`wal_keep_segments`以防备库需要旧日志。
- 【根本解决】联系基础设施团队，对备库节点的存储进行性能诊断。发现是底层RAID卡缓存策略配置错误且硬盘存在老化。更换故障硬盘，优化RAID卡写策略和文件系统mount参数（如`noatime`）。
- 修复后，备库I/O指标恢复正常，复制延迟快速下降，主库`pg_xlog`目录空间被逐步回收，磁盘使用率恢复正常。
