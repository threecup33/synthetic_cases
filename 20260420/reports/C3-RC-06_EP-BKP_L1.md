# 主备延迟导致WAL堆积，磁盘满引发物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `enable_xlog_prune` = `on`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-06** → **OB-024**: 主备复制延迟导致备库的replay_lsn持续落后于主库的sent_lsn。根据GaussDB的WAL保留机制，主库必须保留所有未被所有备库接收并持久化的WAL文件，以防止备库需要重连时数据丢失。这些被保留的WAL文件在pg_xlog目录下持续累积，占用了大量磁盘空间，最终导致数据盘使用率超过90%的告警阈值。
- **OB-024** → **OB-050**: 磁盘使用率超过95%后，文件系统剩余空间不足。当使用gs_basebackup进行物理备份时，该工具需要创建临时文件并写入备份数据。由于目标数据盘空间不足，gs_basebackup进程在尝试写入文件时遭遇“No space left on device”错误，导致进程异常退出，返回非0的退出码。

## 诊断过程

### 告警触发 [T+0m]

夜间定时物理备份任务失败告警。监控系统显示备份作业退出码为1，日志中提示“gs_basebackup: could not write to file "./base.tar.gz": No space left on device”。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主库节点，首先检查磁盘空间使用情况。发现数据库数据目录所在分区使用率已达96%。随后检查占用空间最大的目录。

**观察到的现象**: OB-024

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/* | sort -rh | head -10
```

**关键发现**: /gaussdb/data目录总大小为500GB，其中pg_xlog目录占用了超过300GB空间，远超正常水平（通常应小于几十GB）。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：通过查询`pg_relation_size`估算用户表总大小，远小于磁盘占用总量，排除。, C3-RC-05（日志文件无限增长）：检查pg_log目录大小正常，且日志轮转策略生效，排除。

### 根因确认 [T+15m]

聚焦于WAL目录异常增长的原因。检查主备复制状态和WAL保留情况。

**确认根因**: C3-RC-06
**证据**: 1. 在主库执行 `SELECT * FROM pg_stat_replication;` 发现备库状态为`streaming`，但`replay_lag`字段显示延迟高达数小时。`sent_lsn`与`replay_lsn`差值巨大。
2. 查询WAL保留情况：`SELECT * FROM pg_get_wal_replay_pause_info();` 显示由于备库延迟，大量WAL文件因`replication`原因被标记为不可删除。
3. 检查备库`pg_log`，发现大量`WARNING: replication apply delay...`日志，结合网络监控，确认在备份任务开始前数小时，主备间网络带宽曾出现持续波动，导致备库应用WAL的速度远低于主库产生WAL的速度。主库为等待备库追平，必须保留所有未应用的WAL文件，最终撑满磁盘。

### 修复措施

解决磁盘空间问题并修复复制延迟。

**修复操作**:

- 1. 紧急清理：在确认备库在线后，手动切换归档模式并执行`pg_switch_xlog()`，促使部分已归档的WAL被清理。同时，临时扩大磁盘空间。
- 2. 修复复制延迟：排查并解决主备间网络瓶颈。在备库使用`gs_ctl querybuild -D /gaussdb/data`确认追赶进度。
- 3. 预防措施：调整`wal_keep_segments`为一个合理的非零值，并设置`max_size_for_xlog_prune`，避免因极端延迟无限保留WAL。加强主备网络监控和告警。
- 4. 重试备份：磁盘空间释放后，重新执行`gs_basebackup`备份任务，成功完成。
