# CN节点wal_keep_segments参数误配导致磁盘空间耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `100000`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-04** → **OB-025**: CN节点上的`wal_keep_segments`参数被误配置为一个极大值（如100000），导致数据库为支持潜在的主备复制延迟，在pg_xlog/pg_wal目录下保留了大量已归档的WAL日志文件，无法被自动清理，造成该目录空间持续异常增长。
- **OB-025** → **OB-027**: 在GaussDB/openGauss中，`pg_database_size()`函数计算数据库大小时，会包含该数据库相关的所有文件，包括WAL日志（虽然WAL是全局的，但逻辑上其空间消耗反映在数据库整体存储上）。WAL目录的异常膨胀直接导致通过`pg_database_size`查询到的数据库总大小出现不符合业务数据增长的突增。
- **OB-027** → **OB-024**: 数据库数据目录（包含数据文件、WAL日志等）所在的文件系统总空间是固定的。由于WAL日志的异常保留导致数据库总占用空间（pg_database_size）持续快速增长，最终耗尽了该文件系统的可用空间，触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境GaussDB集群中一个CN节点（cn1）的`/data`分区磁盘使用率超过95%阈值。告警信息显示该分区剩余空间不足10GB，且使用率在过去24小时内从70%快速攀升。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录cn1节点，首先使用`df -h`确认`/data`分区使用率已达96%。初步怀疑是某个业务表数据暴增或产生了大量临时文件。使用gsql连接本地数据库，查询数据库总体大小和表空间使用情况。

**观察到的现象**: OB-027, OB-025

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, pg_database_size(datname) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT spcname, pg_tablespace_size(oid) FROM pg_tablespace;"
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

**关键发现**: 1. `pg_database_size`显示业务数据库总大小约500GB，但`/data`分区总容量为1TB，已使用960GB，存在约460GB的‘不明’空间占用。2. 表空间大小正常。3. `du`命令发现`/data/gaussdb/data/pg_xlog/`目录大小竟高达约450GB，远超正常水平（通常应维持在几十GB以内）。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-06
**排除的假设**: C3-RC-03（表/索引膨胀）：查询`dbe_perf.stat_user_tables`未发现异常膨胀的表，且膨胀无法解释WAL目录的巨量增长。, C3-RC-05（日志文件无限增长）：检查`pg_log`目录大小正常，排除。, C3-RC-06（主备复制延迟）：检查备库同步状态`gs_ctl query -D /data/gaussdb/data`显示`Sent LSN`和`Replay LSN`基本一致，延迟很小，且主备延迟通常不会在CN节点（非数据节点）产生如此巨量的WAL保留。

### 根因确认 [T+45m]

聚焦于WAL目录异常增长的原因。检查与WAL保留和清理相关的关键参数配置。发现`wal_keep_segments`参数被设置为100000，这是一个极不合理的值（通常设置为几百到几千）。这意味着数据库会尝试在pg_xlog目录中保留最多100000个WAL段文件，每个段文件默认16MB，理论上最大可占用约1.6TB空间，直接导致了磁盘空间被快速耗尽。进一步核查，该参数是在一次错误的配置变更中，在cn1节点的`postgresql.conf`中被误修改的。

**确认根因**: A4-RC-04
**证据**: 1. 执行`gsql -p 25308 -d postgres -c 'SHOW wal_keep_segments;'`返回值为`100000`。2. 查看`/data/gaussdb/data/postgresql.conf`文件，找到`wal_keep_segments = 100000`的配置项。3. 对比集群其他CN和DN节点的该参数，均为默认值`0`或合理的`1024`。确认此错误配置仅存在于cn1节点。

### 修复措施

立即修正错误配置，清理过期WAL文件，并监控空间回收情况。

**修复操作**:

- 1. 在线动态修改参数（无需重启）：`gsql -p 25308 -d postgres -c 'ALTER SYSTEM SET wal_keep_segments TO 1024;'`
- 2. 重载配置使动态修改生效：`gsql -p 25308 -d postgres -c 'SELECT pg_reload_conf();'`
- 3. 执行checkpoint并手动清理过期WAL：`gsql -p 25308 -d postgres -c 'CHECKPOINT;'`，随后观察或使用`pg_archivecleanup`（需谨慎）清理早于当前最旧所需WAL的文件。
- 4. 监控`/data`分区空间使用率，确认空间被逐步回收。
- 5. 建立配置变更审核流程，防止类似误操作。
