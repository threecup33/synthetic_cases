# 备库磁盘空间不足致WAL归档失败并触发空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-03** → **OB-037**: 运维操作（如gs_basebackup）执行前，未检查目标备库磁盘空间。当主库WAL日志持续产生并发送至备库时，备库归档进程尝试将WAL归档到已满的磁盘目录，导致归档命令因磁盘空间不足而持续失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致备库的pg_xlog/pg_wal目录下的WAL日志文件无法被成功归档并清理。新的WAL日志持续从主库接收并写入该目录，但旧的WAL文件无法被移除，造成WAL目录占用空间持续异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog/pg_wal）是数据库运行的关键目录，其大小异常增长直接消耗了备库数据盘的大量空间。由于磁盘空间本身已接近饱和，WAL的堆积最终导致整个数据盘的使用率超过告警阈值（如95%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库（IP: 192.168.2.101）数据盘使用率达到97%，超过预设的95%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录备库，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。随后检查数据库日志和归档状态。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog
```

```sql
tail -100 /data/gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. /data分区使用率97%。2. pg_xlog目录占用超过200GB。3. 数据库日志中频繁出现 'archive command failed with exit code 1' 和 'No space left on device' 错误。4. pg_stat_archiver视图显示 last_failed_time 持续更新，last_failed_wal 有值，但 last_archived_wal 长时间未更新。

**考虑的假设**: C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：检查主要业务表大小未发现异常膨胀。C3-RC-06（主备复制延迟）：查询主备延迟（gs_ctl query -D /data/gaussdb/data/db1）显示延迟在秒级，并非导致WAL积压的主因。

### 根因确认 [T+20m]

进一步追溯磁盘空间消耗的源头。检查发现，在触发告警前，曾执行过gs_basebackup操作，将备份文件存放于与归档目录相同的文件系统，但后续未及时清理。同时，归档目录所在分区本身预留空间不足。

**确认根因**: E3-RC-03
**证据**: 1. 执行 `ls -lh /archive_path/` 发现存在一个约150GB的gs_basebackup备份文件，其创建时间与磁盘使用率开始飙升的时间点吻合。2. 该备份操作由运维脚本自动执行，但脚本中未包含对目标路径（/archive_path）剩余空间的检查逻辑。3. 备份文件占用了大量空间，导致后续产生的WAL日志无法归档，引发连锁反应。

### 修复措施

清理冗余文件并优化运维流程。

**修复操作**:

- 1. 临时清理 /archive_path/ 下过期的备份文件，释放磁盘空间。
- 2. 手动执行归档命令测试：`cp $(find /data/gaussdb/data/db1/pg_xlog -name "*0000000100000001*" | head -1) /archive_path/` 确认成功。
- 3. 观察pg_stat_archiver，确认归档进程恢复正常，last_archived_wal开始推进。
- 4. 修改运维脚本，在gs_basebackup等可能消耗大量空间的操作前，强制检查目标路径的可用空间，并设置保留策略自动清理旧备份。
- 5. 扩容备库数据盘或调整归档路径至更大容量的存储。
