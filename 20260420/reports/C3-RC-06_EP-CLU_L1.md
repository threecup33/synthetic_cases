# 主备复制延迟导致WAL目录占满磁盘，引发GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-06** → **OB-024**: 由于备库复制延迟，主库的WAL发送进程（WAL Sender）无法将已发送的WAL日志标记为已接收（receive_lsn未推进）。根据GaussDB的WAL保留机制，主库必须保留所有未在备库持久化的WAL日志（`wal_keep_segments`或`replication_slot`机制），导致pg_xlog/pg_wal目录持续增长，最终占满数据盘空间。
- **OB-024** → **OB-041**: 数据盘（通常是`/data`或`/gaussdb/data`）被WAL日志占满后，数据库进程无法写入新的WAL日志、检查点文件或临时文件。这导致所有数据库事务（包括系统事务）无法继续，数据库进程（gaussdb）进入异常状态。集群管理组件（CM）检测到主DN进程异常后，尝试启动备DN接管，但因磁盘满导致备DN也无法正常启动或写入数据，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产GaussDB集群状态为“不可用”。所有业务应用连接数据库均失败，返回“无法连接到服务器”或“连接被拒绝”错误。通过CM管理界面查看，集群状态显示为“Unavailable”，主备DN均未处于“Normal”状态。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过SSH登录到主DN所在服务器，尝试使用gsql连接本地实例失败。检查数据库进程状态，发现gaussdb进程存在但无响应。执行`df -h`命令检查磁盘空间，发现数据盘`/gaussdb`使用率达到100%。进一步定位到是WAL目录（`/gaussdb/data/dn1/pg_xlog`）大小异常，占用了绝大部分空间。

**观察到的现象**: OB-024

**执行的命令**:

```sql
ssh db-primary-node
```

```sql
gsql -p 5432 -d postgres -c '\q'
```

```sql
ps aux | grep gaussdb
```

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog/* | sort -rh | head -10
```

**关键发现**: 数据盘`/gaussdb`使用率100%。`/gaussdb/data/dn1/pg_xlog`目录大小超过300GB，远超正常范围（通常几十GB）。数据库进程僵死，无法接受新连接。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-01：检查归档配置和日志，未发现归档命令执行失败的记录，且`archive_mode`为on，近期归档成功。, C3-RC-03：检查表空间使用情况，`pg_database_size`未发现近期有单表或库的异常暴增，排除业务数据膨胀。

### 根因确认 [T+15m]

在清理出少量磁盘空间后，紧急重启主DN进程。待数据库启动后，立即连接并检查主备复制状态。查询发现备库的`replay_lsn`严重落后于主库的`flush_lsn`，延迟达数小时。进一步检查备库日志，发现备库在约5小时前因网络闪断导致WAL接收中断，虽然网络后来恢复，但积压的WAL量巨大，备库回放速度跟不上，导致主库必须保留大量历史WAL文件。

**执行的命令**:

```sql
gs_ctl start -D /gaussdb/data/dn1 -M primary
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT pg_size_pretty(pg_xlog_location_diff(pg_current_xlog_location(), (SELECT restart_lsn FROM pg_replication_slots WHERE slot_name = 'standby1')));"
```

```sql
ssh db-standby-node "tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log"
```

**确认根因**: C3-RC-06
**证据**: 1. 主库`pg_stat_replication`视图显示备库`replay_lsn`严重落后，延迟的WAL量超过200GB。2. 计算`pg_xlog_location_diff`确认主库因复制槽机制必须保留的WAL大小与磁盘占用量吻合。3. 备库日志证实了数小时前的网络中断和持续的高回放延迟。这符合`C3-RC-06`的定义：主备复制延迟导致主库保留WAL无法回收，最终占满磁盘。

### 修复措施

根本解决需要追平复制延迟并建立磁盘空间监控与预警。采取紧急措施恢复服务，并制定长期预防策略。

**修复操作**:

- 1. 紧急措施：在备库暂时调整`recovery_min_apply_delay`为0并提升`max_apply_workers`，加速WAL回放。同时，在主库监控下，谨慎清理部分已归档的旧WAL文件（使用`pg_archivecleanup`），释放部分磁盘空间。
- 2. 服务恢复：待备库延迟显著缩小，主库磁盘空间释放到安全阈值（如80%）后，业务连接逐步恢复。
- 3. 长期优化：优化备库硬件配置（如使用SSD提升I/O）。调整`wal_keep_segments`为更合理的值，并设置磁盘使用率超过85%的告警。部署脚本定期监控`pg_stat_replication`的延迟情况。
