# 分布式GaussDB集群因表膨胀致磁盘满触发DN下线，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-03 — 表/索引膨胀致空间持续增长 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `autovacuum` = `on`
  - `autovacuum_vacuum_scale_factor` = `0.2`
  - `autovacuum_analyze_scale_factor` = `0.1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-03 | RC | 表/索引膨胀致空间持续增长 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-03** → **OB-027**: 由于表/索引膨胀，物理存储空间持续增长，导致数据库整体大小（pg_database_size）快速增加。
- **OB-027** → **OB-024**: 数据库文件（数据文件、索引文件）的持续膨胀，最终占满了数据目录所在分区的磁盘空间，导致磁盘使用率达到100%。
- **OB-024** → **OB-054**: 磁盘空间耗尽后，数据库进程（DN）在启动或运行中尝试写入新数据或WAL日志时，因无法分配磁盘块而发生I/O错误，进程异常退出。
- **OB-054** → **OB-040**: DN进程因I/O错误退出后，集群管理器（CM）通过心跳检测发现该DN节点下线，并触发告警。
- **OB-040** → **OB-041**: 在分布式部署中，当超过半数的DN节点（多数派）因磁盘满导致的I/O错误而相继下线后，集群因无法满足多数派存活条件而进入不可用状态，拒绝所有读写请求。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了WAL目录（`pg_xlog`）大小，发现其增长正常，未出现异常堆积。通过查询`pg_stat_archiver`视图，确认`last_failed_time`为NULL，`last_archived_wal`和`last_archived_time`持续更新，表明归档进程运行正常，WAL日志被及时归档和清理。因此排除归档阻塞导致WAL积压占满磁盘的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。应用侧反馈所有数据库连接均失败，业务中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查集群状态，发现超过半数的DN节点状态异常。随后登录到其中一个异常的DN节点进行排查。

**观察到的现象**: OB-040, OB-054

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.global_instance_time;"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: `cm_ctl query`显示两个DN节点状态为“Down”。检查其中一个DN的日志，发现大量“could not extend file "base/...": No space left on device”和“FATAL:  could not write to file "pg_xlog/...": No space left on device”错误，最终进程退出。

**考虑的假设**: C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-01

### 根因确认 [T+25m]

确认磁盘空间耗尽是直接原因后，DBA进一步分析是何种数据占用了大量空间。检查数据库大小和表空间使用情况，定位到具体膨胀的表。

**确认根因**: C3-RC-03
**证据**: 1. 使用`df -h`确认数据盘使用率100%。2. 在幸存的CN节点上，使用`SELECT pg_database_size('业务库');`发现数据库大小在过去一周内增长了300%，远超业务数据增量。3. 查询`dbe_perf.stat_user_tables`，发现核心交易表`t_order`的`n_live_tup`为5000万，`n_dead_tup`高达2亿，且`last_autovacuum`为3天前。4. 使用`pg_relation_size`函数计算该表及其索引大小，发现其物理空间是逻辑数据量的5倍以上，确认存在严重的表与索引膨胀。根本原因是该表存在高频的UPDATE/DELETE操作，而`autovacuum_vacuum_scale_factor`（0.2）设置对于此超大表来说阈值过高，导致autovacuum未能及时触发清理死元组，空间无法回收，持续膨胀直至占满磁盘。

### 修复措施

紧急清理磁盘空间，恢复集群，并优化表维护策略。

**修复操作**:

- 1. 临时清理服务器其他日志文件，释放少量空间。
- 2. 在CN节点使用`gsql`连接，对膨胀最严重的表`t_order`执行`VACUUM FULL`（需在业务低峰期，并评估锁影响）。
- 3. 重启因磁盘满退出的DN进程。
- 4. 监控`cm_ctl`显示集群状态恢复为“Normal”。
- 5. 长期优化：针对`t_order`表设置更小的、基于行数的autovacuum阈值（`ALTER TABLE t_order SET (autovacuum_vacuum_scale_factor = 0.05, autovacuum_vacuum_threshold = 5000);`），并考虑定期在维护窗口执行`REINDEX`。
