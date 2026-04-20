# 数据导入期间业务查询Hang住，根因为存储I/O资源被并发任务挤占

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`
  - `max_wal_size` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-02** → **OB-021**: 后台并发执行大量数据导入任务，产生大量脏页，触发频繁的checkpoint以将脏页刷盘，以控制恢复时间目标（RTO）。
- **B2-RC-02** → **OB-004**: 前台业务查询与后台数据导入任务共享同一存储子系统，I/O资源被大量写入操作抢占，导致查询读取数据页的I/O延迟显著增加。
- **OB-021** → **OB-031**: checkpoint进程在刷写大量脏页时，与前台查询的读I/O以及数据导入任务的写I/O在磁盘队列中混合，导致整体存储读写延迟（包括读延迟）急剧上升。
- **OB-004** → **OB-005**: 查询因等待I/O响应而阻塞，在pg_stat_activity中表现为长时间处于‘active’状态但无实际进展，等待事件为‘DataFileRead’或‘DataFileWrite’。
- **OB-031** → **OB-028**: 操作系统层面监控（如iostat）显示，磁盘设备的平均等待时间（await）和平均服务时间（svctm）持续处于高位，表明I/O请求在设备队列中排队严重。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图和pg_stat_activity视图，发现大量‘active’会话的wait_event_type为‘IO’，wait_event为‘DataFileRead’，而非‘Lock’。同时，查询SELECT * FROM pg_locks WHERE granted = false; 返回结果为空，且pg_log中未发现死锁日志（OB-011）。这排除了锁等待是导致语句Hang的主要原因。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过100ms，阈值告警为50ms。同时，业务侧反馈多个关键查询页面响应超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA登录数据库主节点，首先检查数据库活动会话和锁状态，怀疑是锁竞争导致。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.wait_events WHERE wait_event_type IS NOT NULL ORDER BY pid;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pg_read_file('pg_log/postgresql-'||to_char(CURRENT_DATE, 'YYYY-MM-DD')||'.log') LIKE '%deadlock%';"
```

**关键发现**: 发现大量会话状态为‘active’，等待事件类型为‘IO’，等待事件为‘DataFileRead’。未发现未授予的锁，日志中无死锁记录。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01：证据表明等待事件是I/O，而非锁。

### 排查过程 [T+15m]

排除锁问题后，深入检查数据库内部I/O相关统计和系统资源。

**观察到的现象**: OB-021, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, query_start, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
iostat -x 1 5
```

```sql
top -c -u gaussdb -b -n 1 | head -20
```

**关键发现**: 1. pg_stat_bgwriter显示近期checkpoints_req（请求的检查点）数量激增。2. pg_stat_activity中发现大量来自ETL工具的‘COPY FROM’导入会话和业务查询会话并存。3. iostat显示磁盘util接近100%，await持续在150ms以上。4. CPU使用率不高。

**考虑的假设**: C4-RC-02, B2-RC-02

### 根因确认 [T+25m]

关联所有发现，确认根因。

**确认根因**: B2-RC-02
**证据**: 时间线关联：ETL数据导入任务启动后，pg_stat_bgwriter.checkpoints_req开始快速增长，同时系统磁盘await飙升。导入任务产生大量脏页，触发频繁检查点（OB-021）。检查点刷盘、导入任务写数据、业务查询读数据三者同时竞争有限的磁盘I/O带宽，导致存储读写延迟突增（OB-031）。业务查询因读取数据页的I/O延迟极高而响应时间异常升高（OB-004），最终在客户端表现为语句长时间运行无进展（OB-005），并在系统层面体现为磁盘I/O等待率高（OB-028）。

### 修复措施

协调资源使用，优化I/O负载。

**修复操作**:

- 与业务方协调，将大规模数据导入任务调整至业务低峰期执行。
- 临时调整检查点参数，适当增大checkpoint_timeout和max_wal_size，以减少检查点频率，但需评估恢复时间风险。
- 建议未来架构优化：将ETL库与核心业务库分离，或使用更高I/O能力的存储。
