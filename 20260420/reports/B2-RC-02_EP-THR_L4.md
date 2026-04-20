# 高并发查询与频繁Checkpoint叠加导致I/O瓶颈，引发线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-THR_L4` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_pool_size` = `200`
  - `shared_buffers` = `32GB`
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 大量并发查询（如报表生成、数据导出）同时发起，对存储子系统产生密集的随机和顺序I/O请求，导致磁盘I/O队列深度增加，平均等待时间（await）显著上升。
- **C4-RC-02** → **OB-021**: 由于业务写入量激增，WAL日志生成速度加快，导致checkpoint间隔缩短，频繁触发。checkpoint进程需要将脏页刷写到磁盘，这是一个高I/O负载的操作。
- **OB-021** → **OB-028**: 频繁的checkpoint进程与业务查询的I/O请求在存储层形成竞争，进一步加剧了磁盘I/O队列的拥塞，使得I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-031**: 高I/O等待时间直接转化为应用层可感知的存储读写延迟增加，表现为数据页读取和WAL写入的响应时间变长。
- **OB-031** → **OB-005**: 数据库查询执行过程中，需要从磁盘读取数据页或写入WAL日志。存储读写延迟的突增导致这些I/O操作耗时极长，使得正在执行的SQL语句长时间处于‘running’状态，但实际进展缓慢。
- **OB-005** → **OB-004**: 大量SQL语句因等待I/O而执行时间变长，导致整体查询响应时间（P99/P95）出现异常升高，业务端感知到系统变慢。
- **OB-004** → **OB-015**: 由于每个查询的响应时间变长，处理单个请求所需的线程持有时间增加。在高并发下，有限的线程池资源被这些慢查询长时间占用，导致活跃线程数迅速达到配置的最大值（max_thread_pool_size）。
- **OB-015** → **OB-014**: 当活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程，只能进入线程池的等待队列，形成积压。应用端开始出现连接超时或排队告警。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接数据库，查询`dbe_perf.wait_events`和`pg_catalog.pg_locks`视图，发现虽然有大量`DataFileRead`和`WALWrite`等待事件，但涉及`RowExclusiveLock`或`RowShareLock`的锁等待数量极少，且`pg_stat_activity`中`wait_event_type`和`wait_event`字段指向I/O，而非Lock。同时检查`pg_log/`目录下的日志，未发现死锁（deadlock）记录。这排除了行锁竞争是主要阻塞原因。

### 假设 2: B2-RC-03 — 客户端未读取结果致发送缓冲区满

- 支持该假设的 OB: OB-005
- 排除证据: DBA使用`netstat -anp | grep gaussdb`和`ss -tnp`命令检查数据库端口的网络连接状态，发现发送队列（Send-Q）并未持续积压。同时，在数据库端使用`dbe_perf.session_stat`视图监控各会话的发送字节数，发现数据在正常传输给客户端。此外，通过调整应用日志级别，确认客户端程序在持续接收查询结果，并未发生‘僵尸’连接。因此，客户端未读取结果的假设不成立。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：数据库连接池队列积压超过阈值，应用端大量请求超时。DBA登录运维平台，发现主库（Primary）的线程池活跃线程数持续在200（max_thread_pool_size），等待队列长度超过50且持续增长。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先通过gsql连接到主库，检查当前活动会话状态。发现大量会话状态为‘active’，但执行时间（query_start）已远超平时。初步怀疑是锁或慢查询导致。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query_start, now()-query_start as duration, wait_event_type, wait_event, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 查询结果显示，排名靠前的会话执行时间长达300-600秒，等待事件（wait_event）多为‘DataFileRead’和‘WALWrite’，等待事件类型（wait_event_type）为‘IO’。查询语句多为业务报表类复杂SELECT和批量UPDATE。

**考虑的假设**: B2-RC-01, B2-RC-03
**排除的假设**: B2-RC-01 (通过检查锁视图和等待事件排除), B2-RC-03 (通过检查网络状态和会话统计排除)

### 排查过程 [T+15m]

排除锁和客户端问题后，DBA将注意力转向系统资源。检查操作系统级监控，发现数据库所在服务器的磁盘utilization持续100%，平均await高达200ms以上。同时，检查数据库内部统计信息。

**观察到的现象**: OB-028, OB-031, OB-021

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time, buffers_checkpoint, buffers_clean FROM dbe_perf.stat_bgwriter;"
```

**关键发现**: iostat显示sdb磁盘的%util为100%，await在150-300ms间波动。`stat_bgwriter`显示最近5分钟内请求触发的checkpoint（checkpoints_req）次数异常增多，checkpoint写时间（checkpoint_write_time）占比很高。结合业务反馈，当时正好有批量数据导入和多个并发报表任务在执行。

**考虑的假设**: C4-RC-02, B2-RC-02

### 根因确认 [T+25m]

DBA综合分析所有证据。高并发的业务查询（报表+批量导入）本身产生了巨大的I/O压力（B2-RC-02）。同时，批量导入导致WAL日志激增，频繁触发checkpoint（C4-RC-02）。checkpoint进程为了确保数据一致性，在`full_page_writes=on`时会写入完整页，产生了额外的、密集的顺序写I/O。这两股I/O洪流在存储层汇聚，严重超出了底层磁盘（很可能是SATA盘或配置不当的RAID）的处理能力，形成了持久的I/O排队。

**确认根因**: B2-RC-02, C4-RC-02
**证据**: 1. `dbe_perf.session_stat`中大量会话等待`DataFileRead`/`WALWrite`。2. `iostat`显示磁盘await持续>150ms，util 100%。3. `dbe_perf.stat_bgwriter`显示`checkpoints_req`在短时间内陡增，`buffers_checkpoint`数值巨大。4. 时间线与业务侧发起的批量数据导入和并发报表任务完全吻合。两个根因共同作用，导致I/O成为系统性瓶颈。

### 修复措施

采取短期缓解和长期优化结合的策略。

**修复操作**:

- 短期：1. 与业务方协调，立即暂停非紧急的批量数据导入和大型报表查询任务，降低即时I/O负载。2. 临时调大`checkpoint_timeout`和`max_wal_size`，减少checkpoint频率，但需警惕WAL目录空间风险。
- 长期：1. 规划将数据库存储迁移至更高性能的SSD或NVMe设备。2. 优化批量任务执行计划，错峰执行，避免与在线查询高峰重叠。3. 评估对超大表进行分区，减少单次操作的数据扫描范围。4. 考虑使用连接池中间件，对查询进行更细粒度的排队和流控。
