# 临时文件堆积致磁盘耗尽引发GaussDB分布式集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `work_mem` = `1MB`
  - `temp_file_limit` = `-1 (unlimited)`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 由于work_mem配置不足或复杂查询并发高，数据库在排序、哈希等操作时生成了大量临时文件，且系统未及时清理（如temp_file_limit设置过大或进程异常未删除），导致临时文件目录占用持续增长。
- **OB-026** → **OB-024**: 临时文件目录（如`base/pgsql_tmp`）占用的磁盘空间持续增加，最终导致数据库所在分区的磁盘使用率超过安全阈值（如95%），系统可用空间告急。
- **OB-024** → **OB-054**: 磁盘空间耗尽导致数据库进程（DN）在启动或运行过程中，无法向数据目录写入新的WAL日志、临时文件或元数据，触发I/O错误（如ENOSPC），进程启动失败。
- **OB-054** → **OB-040**: DN进程因I/O错误无法正常启动或运行，CM（Cluster Manager）通过心跳检测发现该DN节点无响应，连续超时后判定该DN下线，并更新集群状态。
- **OB-040** → **OB-041**: 在分布式集群中，当超过半数的DN节点（多数派）被CM检测为下线时，集群无法满足数据一致性和可用性要求，CM将集群状态置为不可用，拒绝所有读写请求。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA通过`gsql`连接数据库，查询`pg_stat_archiver`视图，发现`last_archived_time`和`last_failed_time`均为近期时间，归档状态正常。同时检查WAL目录(`pg_xlog`)大小，发现其增长在预期范围内，并未出现因归档失败导致的WAL日志无限堆积。排除了归档问题导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产GaussDB集群状态为“不可用”。业务应用反馈所有数据库连接均失败，报错“无法连接到服务器”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先使用`cm_ctl query`命令查看集群状态，确认集群处于“Unavailable”状态。进一步查看CM日志，发现日志中连续记录DN1、DN2节点心跳超时，最终被标记为“Down”。尝试通过`gs_ctl start -D /gaussdb/data/dn1`手动启动DN1失败，报错提示数据目录空间不足。

**观察到的现象**: OB-040, OB-041, OB-054

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

```sql
gs_ctl start -D /gaussdb/data/dn1
```

**关键发现**: 集群因多个DN下线进入不可用状态。手动启动DN1失败，报错“No space left on device”。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-01：检查归档进程和WAL目录后排除。

### 根因确认 [T+25m]

在排除WAL堆积的可能性后，DBA登录到DN1所在服务器，使用`df -h`确认`/gaussdb`分区使用率已达100%。通过`du -sh /gaussdb/data/dn1/*`命令逐级排查，发现`/gaussdb/data/dn1/base/pgsql_tmp`目录大小异常，占用了近200GB空间。该目录下存在大量以`pgsql_tmp`开头的临时文件，创建时间分布在过去一周内。进一步查询数据库，发现近期有多个报表类复杂查询频繁执行，且`pg_stat_database`中`temp_files`和`temp_bytes`指标激增。

**执行的命令**:

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/dn1/*
```

```sql
ls -lh /gaussdb/data/dn1/base/pgsql_tmp | head -20
```

```sql
gsql -p 25308 -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -p 25308 -c "SELECT pid, query_start, query FROM pg_stat_activity WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%';" (在故障前历史监控数据中)
```

**确认根因**: C3-RC-02
**证据**: 1. 磁盘根因是`pgsql_tmp`目录被大量临时文件占满。2. 数据库统计信息显示`temp_files`和`temp_bytes`在过去一周内异常增长。3. 结合`work_mem=1MB`的较小配置和复杂的并发报表查询，确认是查询执行时内存不足，溢出到磁盘生成大量临时文件，且由于`temp_file_limit`设置为无限制以及进程异常未清理，导致文件堆积。

### 修复措施

1. **紧急恢复**：手动清理`/gaussdb/data/dn1/base/pgsql_tmp`目录下的历史临时文件，释放磁盘空间。2. **启动服务**：磁盘空间释放后，使用`cm_ctl start`命令自动恢复DN节点，集群状态恢复正常。3. **根本解决**：a) 优化`work_mem`参数，根据业务负载调整为更合理的值（如16MB）。b) 设置合理的`temp_file_limit`，防止单个查询无限制使用临时文件。c) 对产生大量临时文件的复杂查询进行优化，如增加索引、改写SQL。d) 增加监控，对`temp_files`目录大小和`pg_stat_database.temp_bytes`设置告警阈值。

**修复操作**:

- rm -f /gaussdb/data/dn1/base/pgsql_tmp/pgsql_tmp*
- cm_ctl start
- gs_guc reload -D /gaussdb/data/dn1 -c "work_mem=16MB"
- gs_guc reload -D /gaussdb/data/dn1 -c "temp_file_limit=10GB"
