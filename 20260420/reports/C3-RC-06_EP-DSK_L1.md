# 主备复制延迟导致WAL堆积引发数据盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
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
  - `wal_keep_segments` = `0`
  - `max_size_for_xlog_prune` = `0`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-06** → **OB-025**: 主备复制延迟导致备库的replay_lsn持续落后于主库的flush_lsn。根据GaussDB的WAL保留机制，主库必须保留所有未被所有备库应用（replay）的WAL段文件，以确保备库最终能追平数据。因此，延迟期间产生的WAL文件在主库pg_xlog目录下持续累积，无法被自动删除或回收，导致目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘上，其大小不受控制的异常增长会持续消耗磁盘空间。当累积的WAL文件总量超过磁盘可用空间阈值时，最终触发磁盘使用率告警，表现为数据盘使用率超过预设的告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点（Primary）的数据盘使用率已达到95%，超过90%的告警阈值。告警信息显示磁盘空间在过去6小时内持续快速下降。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先使用df -h命令确认了数据盘使用率确实超过95%。接着，使用du -sh命令定位到占用空间最大的目录是数据库的数据目录（/gaussdb/data/db1）。进一步使用du -sh /gaussdb/data/db1/pg_xlog/* | sort -rh | head -10发现pg_xlog目录占用了超过200GB空间，远超正常水平（通常为几十GB）。

**观察到的现象**: OB-025

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/db1
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/* | sort -rh | head -10
```

**关键发现**: 数据盘使用率95%，其中pg_xlog目录占用超过200GB空间，是导致磁盘满的直接原因。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03：检查pg_database_size和表膨胀情况，未发现单个表或数据库大小有异常突增。, C3-RC-05：检查pg_log目录大小，发现其大小正常，且日志轮转策略配置正确。

### 根因确认 [T+25m]

DBA怀疑是WAL保留策略或复制问题导致。首先检查主备复制状态。在主库使用gsql连接后，查询dbe_perf.replication_slots和dbe_perf.replication_stat视图。发现备库的replay_lsn与主库的flush_lsn存在巨大差距，复制延迟（sent_lsn - replay_lsn）高达数百GB。进一步检查备库状态，发现备库的replay进程状态正常，但I/O监控显示备库数据盘I/O等待极高，导致WAL回放速度远低于主库WAL生成速度。

**确认根因**: C3-RC-06
**证据**: 1. 主库查询：`SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;` 显示备库槽位active为true，但confirmed_flush_lsn远落后于当前WAL位置。
2. 主库查询：`SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;` 显示replay_lsn与sent_lsn/flush_lsn差距巨大，计算延迟超过200GB。
3. 备库I/O监控（iostat）显示%util持续100%，await时间异常高，证实备库I/O能力不足是复制延迟的根本原因。由于延迟，主库必须保留所有未应用的WAL文件，导致pg_xlog目录膨胀。

### 修复措施

根本解决需要提升备库I/O能力。作为临时应急措施，先清理部分历史WAL并缓解空间压力，然后优化备库。

**修复操作**:

- 1. 临时措施：在确认有完整备份和归档的前提下，在主库执行`SELECT pg_switch_xlog();`切换WAL文件，并手动清理部分已归档且确认备库不再需要的早期WAL文件（需谨慎评估）。
- 2. 根本解决：联系基础设施团队，排查并解决备库存储节点的I/O性能瓶颈（如更换故障磁盘、调整RAID策略、升级存储硬件）。
- 3. 监控优化：增加对`pg_xlog`目录大小和主备复制延迟的监控告警，设置更低的阈值以便提前干预。
