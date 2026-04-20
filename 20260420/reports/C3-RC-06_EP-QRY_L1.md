# 主备延迟导致WAL积压占满磁盘，引发查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-06** → **OB-024**: 由于主备复制延迟，备库的replay_lsn持续落后于主库的sent_lsn。主库为保障数据一致性，必须保留所有未被备库确认的WAL日志文件（pg_xlog目录下），导致该目录空间持续增长，最终占满数据盘可用空间。
- **OB-024** → **OB-004**: 数据盘被WAL日志占满后，数据库进程无法写入新的WAL日志、临时文件或数据文件，所有需要磁盘I/O的操作（包括查询）都会因等待I/O而阻塞或超时，表现为查询响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个核心业务查询出现超时，响应时间从平时的毫秒级上升到数十秒甚至超时。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库负载和锁等待情况。通过gsql连接到主库，查询dbe_perf.session_stat视图，发现大量会话状态为'active'，但等待事件并非锁，而是'I/O'或'DataFileWrite'。检查磁盘空间，发现数据目录所在分区使用率已达99%。进一步定位，发现pg_xlog目录异常巨大。

**观察到的现象**: OB-018, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' LIMIT 10;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
ls -lh /gaussdb/data/pg_xlog | head -20
```

**关键发现**: 1. 大量活跃会话在等待I/O事件。2. 数据盘使用率99%。3. pg_xlog目录占用超过200GB，远超正常范围（通常几十GB）。4. 目录中存在大量未被清理的旧WAL日志文件（如0000000100001234000000A*）。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-01
**排除的假设**: C3-RC-03（表膨胀）：检查pg_database_size和表大小未发现异常增长，排除。, C3-RC-05（日志无限增长）：检查pg_log目录大小正常，排除。, C3-RC-01（归档阻塞）：检查归档目录，发现WAL文件已正常归档，且archive_command执行成功，排除。

### 根因确认 [T+25m]

怀疑是主备复制问题导致WAL无法回收。检查主备复制状态和延迟。

**确认根因**: C3-RC-06
**证据**: 在主库执行查询，发现sent_lsn与flush_lsn差距巨大，且replay_lsn远落后于sent_lsn，复制延迟高达数小时。进一步检查备库状态，发现备库的replay进程存在，但回放速度极慢。检查备库I/O和CPU，发现其磁盘I/O等待率极高，存在性能瓶颈。由于备库回放慢，主库的WAL保留策略（基于备库进度）无法回收任何WAL文件，导致pg_xlog目录持续膨胀直至占满磁盘。

### 修复措施

1. 紧急清理：在确认归档完整且备库数据可重建的前提下，于主库执行checkpoint并手动删除部分已归档的旧WAL文件（需谨慎），临时释放磁盘空间，恢复业务查询。2. 解决根因：排查备库I/O性能瓶颈（发现是底层存储性能退化），进行存储优化或迁移。3. 监控加固：增加对pg_xlog目录大小和主备复制延迟的监控告警。

**修复操作**:

- （紧急操作）在主库执行：gsql -d postgres -c "CHECKPOINT;"
- （紧急操作）手动移动已确认归档的WAL文件到临时位置：find /gaussdb/data/pg_xlog -name "00000001*" -mtime +1 | xargs mv -t /tmp/old_wal/
- （根因修复）优化备库存储配置，将数据目录迁移至高性能SSD。
- （长期预防）调整监控脚本，增加对`pg_xlog`目录大小和`pg_stat_replication`中`replay_lag`指标的监控。
