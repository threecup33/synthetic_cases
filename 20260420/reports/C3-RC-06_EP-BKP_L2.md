# 主备复制延迟导致WAL目录膨胀及备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于备库与主库之间的网络带宽不足，导致备库接收和应用WAL日志的速度远低于主库生成WAL日志的速度，复制延迟持续升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有尚未被备库接收和应用的WAL日志，以保证复制连续性。复制延迟越高，主库需要保留的WAL日志就越多，导致pg_xlog（或pg_wal）目录大小异常增长。
- **OB-025** → **OB-050**: 当使用gs_basebackup进行物理备份时，需要读取并复制所有数据文件，包括WAL目录。由于WAL目录异常巨大，备份进程在复制过程中耗尽主库数据盘剩余空间，导致备份进程因磁盘空间不足而失败，返回非0退出码。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务失败告警。运维人员检查备份日志，发现gs_basebackup命令执行失败，退出码为1。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主库节点，首先检查备份日志详情，发现错误信息为“could not write to file "/data/backup/...": No space left on device”。初步怀疑是备份目标磁盘空间不足。但检查备份目标盘，发现空间充足。转而怀疑是主库数据盘空间不足，导致备份进程在读取/复制数据时失败。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

**关键发现**: 主库数据盘使用率已达98%（OB-024）。其中，WAL目录（pg_xlog）大小异常，达到300GB，远超正常水平（通常几十GB）。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03：检查主要业务表大小和膨胀情况（SELECT pg_size_pretty(pg_relation_size('table_name'))），未发现近期有表或索引异常膨胀。, C3-RC-05：检查数据库日志目录（pg_log）大小，处于正常范围。

### 根因确认 [T+25m]

WAL目录异常膨胀通常与复制或归档有关。检查主备复制状态。

**确认根因**: C3-RC-06
**证据**: 1. 在主库执行 `SELECT * FROM pg_stat_replication;`，发现备库的 `replay_lag` 字段显示延迟高达数小时。`sent_lsn` 与 `replay_lsn` 差距巨大（OB-034）。
2. 检查主库当前最小所需WAL日志位置：`SELECT pg_current_xlog_location();` 与 `SELECT pg_xlog_location_diff(pg_current_xlog_location(), sent_lsn) FROM pg_stat_replication;`。计算发现主库需要保留大量WAL日志以满足 `wal_keep_segments` 和复制延迟的需求。
3. 进一步调查发现，在备份失败前几小时，业务进行了大批量历史数据迁移，产生了海量WAL日志。同时，主备库之间的网络带宽配置较低，导致备库应用速度跟不上，复制延迟急剧升高。主库为等待备库，无法回收旧的WAL日志，最终撑满磁盘。

### 修复措施

解决磁盘空间问题并修复复制延迟。

**修复操作**:

- 1. 紧急清理：在主库执行 `CHECKPOINT;` 并尝试清理旧WAL（需谨慎，需确保不影响备库恢复）。由于空间已满，先临时扩容数据盘或移动部分非关键日志。
- 2. 提升复制能力：临时增加主备间网络带宽。在备库调整恢复相关参数，如 `recovery_parallel_workers`，以加快WAL应用速度。
- 3. 监控与预防：设置对 `pg_xlog` 目录大小的监控告警。优化大批量数据操作，采用分批提交。评估并合理设置 `wal_keep_segments` 和 `max_size_for_xlog_prune` 参数。
- 4. 重新执行备份：在磁盘空间和复制延迟恢复正常后，重新发起 gs_basebackup 备份任务。
