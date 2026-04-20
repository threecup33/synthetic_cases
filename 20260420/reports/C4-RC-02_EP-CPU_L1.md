# Checkpoint期间Full Page Writes引发I/O风暴导致CPU使用率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-02** → **OB-028**: checkpoint进程触发后，由于full_page_writes参数启用，数据库需要将每个脏页的完整映像写入WAL，并在checkpoint期间将大量脏页刷写到磁盘。这导致磁盘I/O请求量在短时间内急剧增加，远超存储子系统（如SATA SSD）的稳态处理能力，引发I/O队列深度飙升和平均等待时间（await）持续处于高位。
- **OB-028** → **OB-016**: 磁盘I/O等待时间（await）持续高位，意味着大量数据库进程（包括后端会话和后台进程）在等待I/O操作完成时被操作系统置于不可中断睡眠（D状态）。这些等待的进程虽然不消耗CPU，但会显著增加系统的负载（load average）。同时，系统CPU（sys%）在处理I/O中断、调度和上下文切换上的开销也急剧增加。当大量进程因I/O阻塞而频繁切换时，内核调度器开销和中断处理占用了大量CPU时间，导致整体CPU使用率（特别是sys%）持续超过90%。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，且系统负载（load average）达到40（远高于16核CPU）。告警时段与业务高峰时段不重合。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先检查数据库活动会话和慢查询，试图定位消耗CPU的SQL。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement ORDER BY total_elapsed_time DESC LIMIT 10;"
```

```sql
top -H -p `head -1 /home/omm/gaussdb/data/postmaster.pid`
```

**关键发现**: 活动会话中并未发现大量长时间运行的复杂查询。statement视图中也未出现异常耗时的SQL。top命令显示，消耗CPU的主要是多个postgres后端进程和checkpointer进程，但单个进程的CPU占用并不极端，而是大量进程处于‘D’（不可中断睡眠）状态。

**考虑的假设**: C1-RC-01, C1-RC-02
**排除的假设**: C1-RC-01（大量并发全表扫描）, C1-RC-02（高并发短查询CPU争抢）

### 排查过程 [T+15m]

怀疑是I/O瓶颈导致进程等待，进而引发高系统CPU开销。使用iostat命令检查磁盘I/O状况，并查询数据库的I/O和checkpoint相关统计信息。

**观察到的现象**: OB-028, OB-021

**执行的命令**:

```sql
iostat -xmt 2
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time, buffers_checkpoint, buffers_clean, maxwritten_clean FROM dbe_perf.stat_bgwriter;"
```

```sql
gsql -d postgres -c "SHOW full_page_writes;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_last_checkpoint_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), pg_last_checkpoint_lsn()) / 1024 / 1024 AS checkpoint_lag_mb;"
```

**关键发现**: iostat显示磁盘await指标持续在200ms以上，util接近100%，写吞吐量（wkB/s）周期性出现尖峰。stat_bgwriter显示最近请求的checkpoint（checkpoints_req）数量在增加，且checkpoint_write_time和checkpoint_sync_time显著升高。full_page_writes参数为on。计算发现，checkpoint滞后（checkpoint_lag_mb）在告警时段前曾接近max_wal_size的阈值。

**考虑的假设**: C4-RC-01, C4-RC-03, C4-RC-02
**排除的假设**: C4-RC-01（随机读负载突增）: iostat显示写负载（wkB/s）是主要压力，读负载平稳。, C4-RC-03（shared_buffers过小）: shared_buffers配置为32GB，对于当前业务规模合理，且cache miss率未发现异常。

### 根因确认 [T+30m]

结合周期性I/O尖峰、checkpoint统计信息异常以及full_page_writes开启的状态，确认根因。进一步分析WAL生成速率和checkpoint触发规律。

**确认根因**: C4-RC-02
**证据**: 1. 时间关联性：CPU和I/O await的峰值与stat_bgwriter中记录的checkpoint完成时间点完全吻合。
2. 配置证据：full_page_writes=on，且数据库在近期经历过异常关机（日志中有crash recovery记录），导致首次启动后必须开启FPW以确保数据一致性。
3. 量化证据：在checkpoint触发期间，通过`pg_stat_statements`观察到大量UPDATE/INSERT语句的共享块写入次数激增，这与FPW导致每个脏页首次修改需写整页WAL的逻辑一致。计算显示，单个checkpoint需要刷写的脏页数量（buffers_checkpoint）是平时的3倍以上，直接导致了I/O队列拥塞。
4. 排除硬件：同一存储上的其他服务I/O表现正常，排除C4-RC-05（存储硬件性能退化）。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 【临时缓解】在业务低峰期，通过gsql执行`CHECKPOINT;`，手动触发一次checkpoint，以平滑I/O，观察CPU和I/O指标回落。
- 【参数调整】评估数据安全性后，在确认数据库已稳定运行且已完成一次全量备份后，通过gs_guc reload修改postgresql.conf：`full_page_writes = off`。**（注意：此操作仅在确保存储具有防断电损坏机制（如电池后备缓存）且接受一定风险时进行，生产环境需严格评估）**
- 【优化checkpoint】增加`max_wal_size`（从默认1GB增加到4GB），减少checkpoint频率，从而分散I/O压力。调整`checkpoint_completion_target`至0.9，使checkpoint刷盘过程更平缓。
- 【监控加固】将`buffers_checkpoint`和磁盘await指标纳入监控，并设置告警阈值。
