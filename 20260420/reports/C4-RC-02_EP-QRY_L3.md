# 业务高峰期checkpoint I/O风暴导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `32GB`
  - `checkpoint_timeout` = `5min`
  - `max_wal_size` = `64GB`
  - `full_page_writes` = `on`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-02** → **OB-021**: 由于业务写入负载激增，WAL日志生成速率加快，导致checkpoint间隔缩短，checkpoint频率异常升高。
- **OB-021** → **OB-028**: checkpoint进程在刷脏页时，由于full_page_writes参数开启，需要将每个脏页的完整映像写入WAL，导致checkpoint期间产生大量顺序写I/O，磁盘I/O等待率（await）持续升高。
- **OB-028** → **OB-031**: 磁盘I/O队列深度增加，平均服务时间（svctm）和等待时间（await）均大幅上升，表现为存储读写延迟突增。
- **OB-031** → **OB-005**: 高I/O延迟导致正在执行的查询（特别是涉及数据页读取的查询）长时间等待I/O完成，在pg_stat_activity中显示为长时间running且无进展。
- **OB-005** → **OB-004**: 大量查询因等待I/O而阻塞，整体查询队列处理速度下降，最终表现为应用端感知到的查询响应时间异常升高和超时。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-028, OB-031
- 排除证据: 通过查询dbe_perf.statement_history和pg_stat_statements，发现高峰期TOP SQL多为UPDATE/INSERT操作，且通过iostat命令观察到磁盘写利用率（%util）和写吞吐量（wkB/s）在checkpoint期间同步飙升，而读负载（rkB/s）相对平稳，排除了随机读负载突增的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务高峰期，监控系统告警显示核心交易接口平均响应时间从正常的50ms飙升至2秒以上，大量请求超时。应用日志显示数据库查询超时错误增多。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE granted = false;"
```

**关键发现**: 发现大量会话状态为'active'，等待事件类型多为'IO'（如DataFileRead, WALWrite），但未发现严重的行锁或对象锁等待。

**考虑的假设**: C4-RC-01, B2-RC-01
**排除的假设**: B2-RC-01：pg_locks视图未显示大量未授予的锁，排除锁竞争。

### 排查过程 [T+15m]

怀疑是I/O瓶颈。检查操作系统级I/O指标和数据库后台写入活动。

**观察到的现象**: OB-028, OB-031, OB-021, OB-030

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

**关键发现**: iostat显示磁盘await指标持续在100ms以上，%util接近100%，且写吞吐量（wkB/s）周期性出现尖峰。pg_stat_bgwriter显示最近5分钟内checkpoints_req（请求的检查点）数量异常增加，buffers_checkpoint（检查点刷脏页数）值巨大。

**考虑的假设**: C4-RC-01, C4-RC-02
**排除的假设**: C4-RC-01：通过分析iostat，发现写负载（wkB/s）是主要压力来源，且与checkpoint周期同步，读负载（rkB/s）并未显著突增，初步排除随机读负载问题。

### 根因确认 [T+25m]

深入分析checkpoint和WAL写入详情，确认根因。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name IN ('checkpoint_timeout', 'max_wal_size', 'full_page_writes');"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_walfile_name(pg_current_wal_lsn());"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -i checkpoint
```

**确认根因**: C4-RC-02
**证据**: 1. 配置确认full_page_writes=on。2. 数据库日志显示频繁出现“checkpoint starting: time”和“checkpoint complete: wrote X buffers”记录，间隔远小于checkpoint_timeout（5min），说明因WAL生成过快触发检查点。3. 结合iostat写吞吐尖峰与checkpoint完成时间点完全吻合，且由于full_page_writes开启，每个脏页首次修改的完整页需写入WAL，极大放大了checkpoint期间的I/O写入量，形成周期性I/O风暴，阻塞了正常查询的I/O请求。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 1. 临时措施：在业务允许的时间窗口，通过gsql执行`CHECKPOINT;`手动触发检查点，并适当调大`max_wal_size`（如从64GB增至128GB），以延长自动检查点间隔，降低频率。
- 2. 长期优化：评估在存储使用RAID或SSD缓存的情况下，将`full_page_writes`设置为`off`的可能性（需确保有完整的备份与恢复策略）。同时，优化业务批量写入逻辑，减少峰值写入压力。
- 3. 监控加固：将checkpoint频率（checkpoints_req）和磁盘await指标纳入监控告警。
