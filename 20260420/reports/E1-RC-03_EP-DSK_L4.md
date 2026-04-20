# 大事务与磁盘排序叠加导致数据盘空间耗尽及主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `1MB`
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `'scp %p backup_server:/archive/%f'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-03** → **OB-027**: 一个长时间运行、涉及大量数据更新的大事务，在提交前会持续生成WAL日志，导致数据库整体大小（pg_database_size）在事务期间持续增长。
- **OB-027** → **OB-025**: 由于大事务生成的WAL日志量巨大，且事务未提交，这些WAL日志无法被回收，导致pg_wal目录（WAL目录）大小异常增长。
- **OB-025** → **OB-034**: 主库产生的大量WAL日志需要通过网络传输到备库并回放，巨大的WAL日志量超过了备库的常规处理能力，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-037**: 由于复制延迟高，主库的WAL日志无法被备库快速消费，同时归档进程尝试归档这些WAL文件。但归档命令（如scp/rsync）因目标存储空间不足或网络问题而执行失败，导致归档进程阻塞。
- **OB-037** → **OB-024**: 归档命令失败导致WAL日志无法被成功归档并从pg_wal目录中移除。同时，大事务仍在持续生成新WAL，使得pg_wal目录占用的磁盘空间持续增长，最终触发磁盘使用率超过阈值告警。
- **B1-RC-04** → **OB-002**: 一个复杂的分析查询由于work_mem参数配置过低，无法在内存中完成排序操作，被迫将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-026**: 该查询生成了大量的临时文件，堆积在数据库的临时文件目录（如pg_tblspc下的临时空间或默认的base/pgsql_tmp）中，导致该目录占用空间急剧增大。
- **OB-026** → **OB-024**: 临时文件目录和WAL目录（pg_wal）通常位于同一数据盘。临时文件的大量占用，与WAL目录的异常增长叠加，共同耗尽了该磁盘的剩余空间，导致磁盘使用率超过阈值。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: 使用`gsql`连接到主库，查询`pg_stat_replication`视图，发现`sent_lsn`与`write_lsn`的差距很小，而`write_lsn`与`flush_lsn`/`replay_lsn`的差距巨大。同时，使用`iftop`或`nethogs`监控主备间网络流量，发现带宽使用率远未达到上限（例如仅占用1Gbps带宽的30%）。这表明WAL日志已成功发送到备库，延迟主要发生在备库的回放阶段，而非网络传输阶段。

### 假设 2: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034
- 排除证据: 登录备库，使用`iostat -x 1`命令观察磁盘I/O状况。发现备库数据盘的`%util`和`await`指标在WAL回放期间并未持续处于高位，磁盘并未成为明显瓶颈。同时，检查备库`pg_stat_database`视图，未发现异常的`blks_read`速率。进一步检查备库`dbe_perf.session_stat`视图，发现回放进程（`WalReceiver`或`Startup`进程）的CPU使用率较高，表明延迟可能源于CPU密集型操作（如大量索引更新）而非纯I/O等待。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率超过90%阈值，达到95%。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库节点，首先使用 `df -h` 确认 `/data` 分区使用率。然后进入数据库数据目录，使用 `du -sh *` 快速定位占用空间最大的子目录。发现 `pg_wal` 和 `base/pgsql_tmp` 目录异常巨大。

**观察到的现象**: OB-025, OB-026

**执行的命令**:

```sql
df -h /data
```

```sql
cd /data/gaussdb/data/dn1
```

```sql
du -sh * | sort -rh
```

**关键发现**: `pg_wal` 目录占用约 200GB，`base/pgsql_tmp` 目录占用约 80GB。两者合计接近已用空间增量。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: E1-RC-01 (通过检查网络流量和pg_stat_replication排除), E1-RC-02 (通过检查备库I/O和CPU负载排除)

### 根因确认 [T+25m]

进一步深入分析。首先检查WAL增长原因。使用 `gsql` 连接数据库，查询长时间运行的事务和活跃查询。发现一个已运行超过2小时的事务，其XID为 1234567。同时，在 `pg_stat_activity` 中发现另一个长时间运行的复杂SELECT查询，其状态为 'active'，且等待事件为 'DataFileWrite'。检查该查询的执行计划，发现存在 Sort 节点且 `Work_mem` 不足。检查 `pg_stat_database` 发现特定数据库的 `temp_files` 和 `temp_bytes` 在近期激增。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, xid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start;"
```

```sql
gsql -d mydb -c "EXPLAIN (ANALYZE, BUFFERS) <问题SELECT语句>";
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = 'mydb';"
```

**确认根因**: E1-RC-03, B1-RC-04
**证据**: 1. 存在一个XID为1234567的活跃事务，其关联的查询是一个涉及数百万行数据更新的批处理作业（大事务）。2. 该事务开始后，`pg_wal` 目录大小开始线性增长。3. 同时，另一个分析查询因 `work_mem=1MB` 配置过低，在执行大规模排序时生成了大量临时文件（`temp_bytes` 显示增长数十GB），占满了 `base/pgsql_tmp` 空间。两个因素共同导致 `/data` 分区空间耗尽。空间耗尽又导致WAL归档命令（scp）失败，WAL无法清理，加剧空间问题并阻塞了备库的回放（因为需要读取WAL文件）。

### 修复措施

采取紧急措施释放空间并优化配置。

**修复操作**:

- 1. 与业务方确认后，终止了产生大量临时文件的慢查询会话：`SELECT pg_terminate_backend(<pid>);`。
- 2. 评估大事务风险后，建议业务方将其拆分为多个小批次提交。当前事务已近完成，等待其提交。事务提交后，WAL日志方可被归档和清理。
- 3. 临时清理部分旧的、已归档的WAL日志以快速释放空间（在确认归档成功后执行）：`pg_archivecleanup /data/gaussdb/data/dn1/pg_wal <oldest_required_wal_file>`。
- 4. 调整数据库参数：适当增加 `work_mem` 至 '16MB'，并设置 `log_temp_files` 以监控临时文件使用。
- 5. 优化归档脚本，增加失败重试和告警机制。
- 6. 建议对频繁进行大批量数据操作的业务进行评审，避免超长事务。
