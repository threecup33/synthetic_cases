# 主库UPDATE业务高峰期间因checkpoint与full_page_writes叠加导致CPU持续高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-02** → **OB-021**: 由于业务存在大量UPDATE操作，且`full_page_writes=on`，每次checkpoint需要刷脏页时，会触发大量包含完整页面的WAL写入，导致checkpoint进程需要处理的数据量剧增，为了在规定时间（checkpoint_timeout）内完成，系统被迫提高checkpoint频率以分散I/O压力。
- **OB-021** → **OB-028**: 频繁的checkpoint进程与业务进程（执行UPDATE）同时竞争磁盘I/O资源。checkpoint进程需要将大量脏页（包含完整页镜像）写入数据文件，而业务进程需要写入WAL日志，导致磁盘队列深度激增，平均等待时间（await）持续处于高位。
- **OB-028** → **OB-004**: 高磁盘I/O等待导致所有需要读写磁盘的查询（包括UPDATE、SELECT等）都被阻塞在I/O系统调用上，语句执行时间显著增加，表现为查询响应时间（RT）异常升高。
- **OB-004** → **OB-018**: 查询响应时间变慢，导致每个查询占用数据库连接的时间变长。在固定连接数下，更多的连接处于“active”执行状态，等待I/O完成，而不是快速释放。`pg_stat_activity`中显示大量长时间运行的active会话。
- **OB-018** → **OB-016**: 大量活跃的会话意味着数据库后端进程（postgres）数量多。这些进程虽然大部分时间在等待I/O（iowait），但一旦I/O完成，CPU需要密集地处理数据页、执行计划、生成WAL记录等，导致CPU在短时间内被大量唤醒的进程争抢，用户态CPU使用率持续飙高。操作系统`top`命令显示`%Cpu(s) us`持续超过90%。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-004
- 排除证据: 通过查询`dbe_perf.statement`视图，发现耗时最长的SQL主要是UPDATE语句，而非大量SELECT。同时，使用`iostat -x 1`观察磁盘读写模式，发现`%util`和`await`高的时段，写吞吐（`wkB/s`）显著高于读吞吐（`rkB/s`），且`svctm`保持正常，排除了随机读负载突增导致I/O队列长的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率（用户态）持续超过95%，持续时间超过10分钟。同时，业务侧反馈多个核心交易接口响应缓慢。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先确认CPU使用情况，并检查数据库活跃会话和慢SQL。

**观察到的现象**: OB-016, OB-018, OB-004

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT query, total_time, calls FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 1. `top`命令确认`%Cpu(s) us`高达98%，`%wa`约为15%。2. `pg_stat_activity`显示有超过200个活跃会话，状态均为‘active’，执行时间普遍较长。3. `dbe_perf.statement`显示耗时最长的TOP SQL均为对几个核心业务表的大批量UPDATE操作。

**考虑的假设**: C4-RC-01, C4-RC-02
**排除的假设**: C4-RC-01：证据见`red_herrings`部分。

### 根因确认 [T+20m]

排除随机读负载后，聚焦于写I/O。检查数据库I/O相关统计和checkpoint活动。

**执行的命令**:

```sql
iostat -x 1 10
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SHOW full_page_writes;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replication_lag FROM pg_stat_replication;"
```

**确认根因**: C4-RC-02
**证据**: 1. `iostat`显示磁盘`await`持续在100ms以上，`%util`接近100%，且`wkB/s`异常高。2. `pg_stat_bgwriter`显示近5分钟内`checkpoints_req`（请求的checkpoint）次数激增，远超`checkpoints_timed`，且`buffers_checkpoint`数值巨大。3. `full_page_writes`参数为`on`。结合业务主要是UPDATE，推断在checkpoint周期内，由于`full_page_writes`机制，每个被修改的页在checkpoint后第一次修改时，其完整页面镜像会被写入WAL，这大大增加了checkpoint需要刷脏的数据量（因为脏页可能包含大量首次修改的页）。为了在`checkpoint_timeout`内完成，系统被迫频繁发起checkpoint（`checkpoints_req`），导致I/O队列持续饱和，进而拖慢所有查询，最终表现为大量活跃会话和CPU高使用率（进程在I/O等待后集中消耗CPU）。

### 修复措施

临时调整checkpoint相关参数，分散I/O压力；长期优化业务UPDATE模式并评估关闭full_page_writes的风险。

**修复操作**:

- 1. 动态调整参数（需评估业务可接受的数据恢复风险）：`gsql -d postgres -c \"ALTER SYSTEM SET checkpoint_timeout TO '15min';\"` 和 `gsql -d postgres -c \"ALTER SYSTEM SET checkpoint_completion_target TO 0.9;\"`。
- 2. 执行`gsql -d postgres -c \"SELECT pg_reload_conf();\"`使参数生效。
- 3. 建议业务将大批量UPDATE改为分批执行，避开checkpoint高峰。
- 4. 在后续维护窗口，评估在确保有完整备份和归档的前提下，于业务低峰期尝试将`full_page_writes`设置为`off`，并密切监控。
