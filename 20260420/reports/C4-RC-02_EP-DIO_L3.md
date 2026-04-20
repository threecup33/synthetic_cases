# GaussDB主备集群因checkpoint配置与full_page_writes叠加导致周期性I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `max_wal_size` = `1GB`
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`
  - `shared_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-02** → **OB-021**: 由于`max_wal_size`设置过小，导致checkpoint频繁触发。每次checkpoint都需要将脏页刷盘，而`full_page_writes`开启时，checkpoint后的第一次修改需要将整个数据页写入WAL，这增加了WAL生成量，进一步缩短了checkpoint间隔。
- **OB-021** → **OB-031**: 频繁的checkpoint导致大量脏页在短时间内集中刷盘，同时`full_page_writes`机制使得WAL写入量也同步激增。这两股I/O流（数据页刷盘和WAL写入）同时冲击存储设备，导致磁盘队列深度增加，读写延迟（await）急剧上升。
- **OB-031** → **OB-004**: 存储读写延迟的突增，使得所有依赖磁盘I/O的数据库操作（如数据页读取、WAL写入）都变慢。这直接导致SQL查询的物理I/O等待时间变长，整体响应时间（RT）异常升高。
- **OB-004** → **OB-005**: 查询响应时间普遍升高，部分原本较快的查询也因等待I/O而长时间处于`active`状态，在`pg_stat_activity`中表现为大量语句长时间`running`且无明显进展。
- **OB-005** → **OB-028**: 大量语句因等待I/O而长时间运行，这些等待在操作系统层面体现为磁盘I/O等待（iowait）。使用`iostat -x`等工具观察，可以看到磁盘设备的`await`（平均I/O等待时间）和`%util`（利用率）持续处于高位。

## 误导假设

### 假设 1: C4-RC-01 — 随机读负载突增

- 支持该假设的 OB: OB-004, OB-005, OB-028
- 排除证据: DBA使用`gsql`连接数据库，查询`dbe_perf.statement`视图，发现慢查询的`wait_event`类型主要为`DataFileWrite`和`WALWrite`，而非`DataFileRead`。同时，检查`pg_stat_database`发现`blks_read`（磁盘读取）速率平稳，而`blks_written`（磁盘写入）速率在告警时段出现周期性尖峰，与checkpoint周期吻合，排除了随机读负载突增的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O等待率告警。DBA登录主机，使用`iostat -x 1`命令观察，发现数据盘`/dev/sdb`的`await`指标持续在150ms以上，`%util`接近100%。同时，业务侧反馈多个应用接口响应变慢，超时增多。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是业务查询导致随机读负载过高（C4-RC-01）。使用`gsql`连接到主库，执行命令分析当前活动会话和语句。

**观察到的现象**: OB-004, OB-005, OB-021

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT datname, blks_read, blks_hit, blks_written, xact_commit, xact_rollback FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time, buffers_checkpoint, buffers_clean FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -p 26000 -c "SHOW max_wal_size; SHOW checkpoint_timeout; SHOW full_page_writes;"
```

**关键发现**: 1. 大量活跃会话的`wait_event`为`DataFileWrite`和`WALWrite`。2. `blks_written`（写入）速率呈周期性尖峰，`blks_read`（读取）平稳。3. `pg_stat_bgwriter`显示`checkpoints_req`（请求式checkpoint）数量异常高，`buffers_checkpoint`（checkpoint刷盘页数）巨大。4. 关键参数：`max_wal_size=1GB`, `checkpoint_timeout=5min`, `full_page_writes=on`。

**考虑的假设**: C4-RC-01
**排除的假设**: C4-RC-01。证据：慢查询主要等待写I/O而非读I/O；磁盘写入速率呈周期性尖峰，与读取负载特征不符。

### 根因确认 [T+20m]

结合`checkpoints_req`高和`max_wal_size`设置较小，推断是WAL日志快速写满触发频繁checkpoint。进一步分析WAL生成速率。

**确认根因**: C4-RC-02
**证据**: 通过计算WAL生成速率发现，在业务高峰时段，由于`full_page_writes`开启，大量数据页的第一次修改需要整页写入WAL，导致WAL生成速率远超预期，大约每2-3分钟就会触发一次checkpoint（由`max_wal_size`限制）。每次checkpoint都需要将大量脏页和因`full_page_writes`产生的额外WAL数据同步刷盘，造成周期性I/O突发，与观察到的`blks_written`尖峰和`await`高峰完全吻合。

### 修复措施

临时调整参数缓解I/O压力，长期优化需结合业务负载调整。

**修复操作**:

- 1. 在业务低峰期，通过`gsql`执行`ALTER SYSTEM SET max_wal_size TO '4GB';`，增加WAL段文件总大小，降低checkpoint频率。
- 2. 评估在存储性能足够且使用带掉电保护RAID卡的情况下，于维护窗口尝试`ALTER SYSTEM SET full_page_writes TO off;`（需确保备份与恢复策略完备）。
- 3. 考虑升级存储硬件或优化`checkpoint_completion_target`参数，使刷盘过程更平滑。
- 4. 重启数据库实例使参数生效（或使用`SELECT pg_reload_conf();`对部分参数生效）。
