# 因随机读负载激增导致的CPU饱和故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-01 — 随机读负载突增 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `work_mem` = `16MB`
  - `checkpoint_timeout` = `15min`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-01 | RC | 随机读负载突增 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-01** → **OB-028**: 大量随机读I/O请求涌入存储设备，导致I/O队列深度增加，平均等待时间（await）显著上升。
- **OB-028** → **OB-031**: 磁盘I/O等待时间（await）高企，直接表现为存储读写延迟（如iostat的await和svctm）的突增。
- **OB-031** → **OB-004**: 存储读写延迟的突增导致依赖磁盘I/O的查询（如全表扫描、索引扫描）响应时间显著变慢。
- **OB-004** → **OB-017**: 大量查询响应时间变慢，导致单个查询执行时间变长，更多查询进程处于可运行状态（R状态），排队等待CPU调度，系统负载（load average）因此升高。
- **OB-017** → **OB-016**: 高系统负载（load average）意味着大量进程在CPU就绪队列中等待，CPU调度器忙于上下文切换，CPU在用户态和内核态（处理I/O中断、调度）的时间占比极高，导致整体CPU使用率持续超过90%。

## 误导假设

### 假设 1: C4-RC-02 — checkpoint期间full_page_writes致I/O突发

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: 检查pg_stat_bgwriter视图，发现checkpoints_timed和checkpoints_req在告警时段内无明显突增。同时，检查pg_log中的checkpoint记录，其频率与配置的checkpoint_timeout一致，未出现异常密集的checkpoint。此外，通过iostat观察磁盘写入量（wkB/s），在告警时段并未出现与checkpoint周期同步的突发写入高峰，写入流量相对平稳，因此排除checkpoint导致的I/O突发。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。同时，应用侧反馈多个关键业务查询响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA首先登录主节点，使用top命令确认CPU使用率确实超过90%，且load average（15分钟）达到48，远超CPU核数（32）。通过gsql连接数据库，查询dbe_perf.session_stat视图，发现大量活跃会话状态为‘active’，且执行时间较长。初步怀疑是CPU密集型任务或I/O瓶颈导致。

**观察到的现象**: OB-016, OB-017, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /opt/gaussdb/data/postmaster.pid`
```

```sql
gsql -p 26000 -d postgres -c "SELECT datid, pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. 数据库进程CPU占用高，但单个线程CPU不高，说明是大量并发导致。2. 大量活跃查询在执行，部分查询已运行数分钟。

**考虑的假设**: C4-RC-02, C1-RC-01
**排除的假设**: C1-RC-01：虽然看到大量活跃查询，但通过pg_stat_statements查看，并未出现大量新的全表扫描语句，业务SQL模式未变。

### 排查过程 [T+15m]

为了定位是CPU密集型任务还是I/O等待导致CPU使用率虚高，DBA使用iostat和pidstat工具进行分析。同时，检查数据库内部I/O和checkpoint状态，以排除C4-RC-02（checkpoint）的可能性。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
pidstat -d 1 5
```

```sql
gsql -p 26000 -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

**关键发现**: 1. iostat显示磁盘await高达150ms以上，%util接近100%，但读写吞吐量（rMB/s, wMB/s）并未达到硬件极限，且写入流量平稳。2. pidstat显示数据库进程的%wait（等待I/O）比例很高。3. pg_stat_bgwriter显示checkpoint频率正常，未突增。

**考虑的假设**: C4-RC-02
**排除的假设**: C4-RC-02：checkpoint频率和写入流量平稳，排除checkpoint导致I/O突发的可能。

### 根因确认 [T+25m]

DBA深入分析I/O模式。高await但吞吐未满，是随机I/O的典型特征。通过查询dbe_perf.statement和pg_stat_statements，结合业务反馈，定位到在告警开始时间点，有一个新的报表任务上线，该任务并发执行大量基于非聚集索引的随机点查询（SELECT ... WHERE unindexed_column = ?），且查询的数据分布非常离散，导致大量随机物理读。shared_buffers（32GB）无法缓存如此大量离散的数据页，造成磁盘随机读负载激增。

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT query, calls, total_time, rows, shared_blks_hit, shared_blks_read FROM pg_stat_statements ORDER BY shared_blks_read DESC LIMIT 10;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT schemaname, relname, indexrelname FROM pg_stat_user_indexes WHERE idx_scan > 10000 ORDER BY idx_scan DESC LIMIT 5;"
```

**确认根因**: C4-RC-01
**证据**: 1. pg_stat_statements显示，在告警时段，一种新的查询模式调用次数(calls)激增，且shared_blks_read（从磁盘读取的块数）异常高，而shared_blks_hit（缓存命中）比例极低。2. 该查询的WHERE条件字段确认未建立有效索引，导致大量随机读。3. 与业务研发确认，该时段确有新的高并发报表查询上线。三者结合，确认根因为‘随机读负载突增’。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 1. 临时措施：与业务方协调，暂时停止该高并发报表任务，并重启应用连接池以清空积压的查询队列。观察CPU使用率和磁盘await迅速回落。
- 2. 根本解决：建议业务方为报表查询的关键过滤字段添加合适的索引，将随机读转化为索引扫描，大幅减少物理I/O。同时，评估调整shared_buffers大小或使用分区表优化数据局部性。
- 3. 优化：在数据库层面设置会话级或用户级resource pool，限制此类报表任务的并发度，避免其过度挤占I/O资源。
