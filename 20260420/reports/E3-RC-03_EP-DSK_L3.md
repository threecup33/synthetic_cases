# 备DN归档目录磁盘满导致复制延迟与节点下线

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-03** → **OB-025**: 目标备DN的归档目录所在磁盘空间不足，导致新生成的WAL日志无法被及时归档，WAL文件在pg_xlog目录下持续堆积，占用大量空间。
- **OB-025** → **OB-037**: 由于归档目录磁盘已满，归档进程（archiver）在执行archive_command时因无法写入目标文件而持续失败，在pg_log中留下大量归档失败的错误日志。
- **OB-037** → **OB-034**: 归档失败导致主库无法清理已发送给备库的旧WAL文件（因为需要确保备库已接收并应用）。主库保留的WAL日志增多，同时备库因磁盘I/O压力（来自WAL堆积）导致回放变慢，主备延迟持续增大。
- **OB-034** → **OB-040**: 备DN（Standby）因磁盘I/O饱和和复制延迟过高，其健康状态持续恶化，最终无法响应集群管理器（CM）的心跳检测。CM连续多次心跳超时后，判定该备DN已下线。
- **OB-040** → **OB-024**: CM检测到备DN下线后，会触发告警。同时，DBA在收到告警后，登录该问题节点进行检查，使用`df -h`命令发现其数据盘（包含pg_xlog和归档目录的分区）使用率已达到99%，触发磁盘空间告警。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-040, OB-034
- 排除证据: DBA首先怀疑是运维操作（如升级或数据迁移）的前置检查未通过导致备库异常。但通过检查CM日志（`cm_ctl query -Cv`）和备库的`postgresql-*.log`，未发现任何与运维操作（如`gs_upgradectl`或`gs_dump`）相关的失败记录或检查报错。同时，`gs_om -t status`显示集群在告警前一直处于正常稳态，排除了近期有运维操作触发的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA同时收到两条告警：1. 集群监控显示备DN（node3）状态为“Down”。2. 节点监控显示node3的数据盘使用率超过95%阈值。

**观察到的现象**: OB-040, OB-024

### 排查过程 [T+10m]

DBA首先登录CM主节点，使用`cm_ctl query -Cv`确认集群状态，发现node3（备DN）确实被标记为不可用。随后登录node3节点进行排查。

**观察到的现象**: OB-025, OB-037, OB-034

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
df -h /gaussdb/data
```

```sql
df -h /archive_path
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.gs_wal_receiver_stat;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1. node3的数据盘使用率99%，其中`/gaussdb/data/pg_xlog`目录异常巨大。2. 归档目录`/archive_path`所在分区也已100%占满。3. 数据库日志中充满“archive command failed with exit code 1”、“could not archive WAL file”的错误。4. 查询`dbe_perf.gs_wal_receiver_stat`显示接收和回放的LSN差距很大。

**考虑的假设**: E3-RC-01, E3-RC-03
**排除的假设**: E3-RC-01 (排除原因见red_herrings部分)

### 根因确认 [T+30m]

DBA分析因果链：归档目录磁盘满 -> 归档失败 -> WAL堆积 & 主备延迟升高 -> 备库I/O和状态恶化 -> CM心跳超时判定节点下线。最终确认根因是目标节点（备DN）的归档目录磁盘资源不足。

**确认根因**: E3-RC-03
**证据**: 关键证据：1. `df -h`确认`/archive_path`分区使用率100%。2. 日志中连续的归档失败错误与磁盘满的时间点吻合。3. `pg_xlog`目录大小与`wal_keep_segments`配置不符，证明因归档失败导致WAL无法被清理。

### 修复措施

紧急清理磁盘空间，恢复归档，并重建备库。

**修复操作**:

- 1. 临时清理`/archive_path`下的过期归档文件以释放空间。
- 2. 手动执行归档命令测试：`cp $(ls -t /gaussdb/data/pg_xlog/000* | head -1) /archive_path/test` 确认成功。
- 3. 观察数据库日志，确认归档进程恢复，`pg_xlog`目录开始缩小。
- 4. 由于备库延迟过高且状态不稳，使用`gs_basebackup`从主DN重新拉取全量数据，重建该备DN。
- 5. 后续优化：为归档目录设置独立的大容量存储，并部署日志清理策略。
