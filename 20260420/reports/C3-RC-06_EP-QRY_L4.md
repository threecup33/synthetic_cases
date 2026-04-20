# 主备延迟与work_mem不足共同导致磁盘满及查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `1MB`
  - `max_connections` = `1000`
  - `wal_keep_segments` = `0`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 主备网络带宽不足或备库回放能力受限，导致备库接收和回放WAL日志的速度慢于主库产生WAL日志的速度，复制延迟持续增加。
- **OB-034** → **OB-025**: 由于复制延迟，主库必须保留尚未被所有备库接收的WAL日志文件，以确保数据一致性。延迟越高，需要保留的WAL日志文件就越多，导致pg_xlog（或pg_wal）目录占用空间持续增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接消耗了数据库所在分区的磁盘空间，导致磁盘使用率快速上升并超过告警阈值。
- **B1-RC-04** → **OB-002**: work_mem参数配置过低，导致大量并发查询在执行排序、哈希连接等操作时，无法在内存中完成，必须将中间结果写入磁盘临时文件。
- **OB-002** → **OB-028**: 大量并发查询同时读写磁盘临时文件，产生了极高的随机I/O负载，超过了存储子系统的处理能力，导致I/O等待队列变长，磁盘await指标持续升高。
- **OB-024** → **OB-028**: 磁盘使用率过高（接近100%）会严重影响文件系统的性能，特别是元数据操作和空间分配，进一步加剧了所有I/O操作的延迟。
- **OB-028** → **OB-005**: 高I/O等待导致所有依赖磁盘读写的查询（包括正常的业务查询和生成临时文件的查询）执行速度极慢，在pg_stat_activity中表现为长时间处于‘active’状态但无进展。
- **OB-005** → **OB-004**: 大量查询长时间运行无进展，导致应用端请求堆积，平均响应时间（RT）和P99响应时间均出现异常升高，最终触发应用超时和用户投诉。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: DBA检查了归档日志目录，发现归档文件正常生成且时间连续。通过`gsql -c "SELECT * FROM pg_stat_archiver;"`查询，发现`last_archived_time`与当前时间接近，`failed_count`为0，`last_failed_time`为空，表明归档进程运行正常，未发生阻塞。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: DBA使用`du -sh $PGDATA/base/pgsql_tmp/*`检查临时文件目录，发现其总大小仅为几百MB，与TB级别的磁盘空间消耗不符。同时，通过`gsql -c "SELECT sum(temp_bytes) FROM dbe_perf.session_stat;"`查询当前会话产生的临时文件总量，数值远小于磁盘已用空间增量，排除了临时文件是主要空间占用者的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务数据库的查询平均响应时间（P99）在30分钟内从50ms飙升至5秒以上，同时应用侧出现大量超时错误和用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和系统资源。发现大量活跃查询，且许多查询状态为‘active’但执行时间已超过数分钟。同时，操作系统监控显示数据库数据盘使用率已达98%。

**观察到的现象**: OB-005, OB-018, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
df -h /data/gaussdb
```

**关键发现**: pg_stat_activity显示大量长时间运行的查询。磁盘/data/gaussdb使用率98%。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-03（通过快速检查几个大表的大小，未发现异常膨胀）

### 排查过程 [T+25m]

DBA开始排查磁盘空间被什么占用。首先怀疑WAL归档失败或临时文件堆积。检查归档状态和临时文件目录大小。

**观察到的现象**: OB-025, OB-026

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /data/gaussdb/pg_xlog
```

```sql
du -sh /data/gaussdb/base/pgsql_tmp
```

```sql
gsql -d postgres -c "SELECT sum(temp_bytes) FROM dbe_perf.session_stat;"
```

**关键发现**: 归档状态正常。pg_xlog目录大小异常，达到200GB。pgsql_tmp目录仅500MB。session_temp_files总量约2GB。

**考虑的假设**: C3-RC-01, C3-RC-02
**排除的假设**: C3-RC-01, C3-RC-02

### 排查过程 [T+40m]

WAL目录异常增长通常与复制或检查点相关。DBA检查主备复制状态，发现备库存在严重延迟。同时，检查系统I/O状态，发现await极高。进一步分析发现大量查询正在写临时文件。

**观察到的现象**: OB-034, OB-028, OB-002

**执行的命令**:

```sql
gsql -d postgres -c "SELECT client_addr, state, sync_state, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_bytes > 0 ORDER BY temp_bytes DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

**关键发现**: 备库replay_lag为2小时。磁盘await持续在500ms以上。多个会话的temp_bytes巨大。work_mem参数仅为1MB。

**考虑的假设**: C3-RC-06, B1-RC-04

### 根因确认 [T+55m]

DBA将现象串联起来，形成完整的因果链。根因有两个：1. 主备网络带宽在业务高峰期间不足，导致复制延迟高企；2. work_mem配置过低，导致大量并发查询产生磁盘临时文件。两者共同作用导致磁盘I/O饱和、空间耗尽，进而引发所有查询性能雪崩。

**确认根因**: C3-RC-06, B1-RC-04
**证据**: 1. 复制延迟（OB-034）直接导致WAL堆积（OB-025），是磁盘空间的主要消耗者。2. work_mem=1MB的配置与观测到的大量临时文件（OB-002）相符，这些临时文件在高并发下压垮了磁盘I/O（OB-028）。磁盘满（OB-024）和高I/O等待（OB-028）共同导致查询Hang（OB-005）和响应时间升高（OB-004）。

### 修复措施

采取紧急措施缓解问题，随后进行参数优化和架构调整。

**修复操作**:

- 紧急清理：在业务低峰期，手动执行`gs_basebackup`从主库重建延迟过大的备库，以快速消除WAL堆积，释放磁盘空间。
- 参数调整：根据物理内存情况，分阶段将`work_mem`从1MB调整至16MB，并设置`maintenance_work_mem`为较大值。
- 监控强化：增加对`pg_stat_replication`中复制延迟的监控告警，阈值设置为15分钟。
- 架构评估：评估主备间网络带宽，计划升级网络链路或考虑增加级联备库分担读压力。
