# 批量备份与业务高峰叠加导致存储I/O排队，引发查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `lock_timeout` = `2min`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发的大量数据备份任务（gs_basebackup）和业务批量更新操作同时进行，对存储子系统产生高强度的顺序读写I/O请求，导致磁盘设备队列深度饱和，平均I/O等待时间（await）持续处于高位。
- **OB-028** → **OB-031**: 磁盘I/O队列饱和导致每个I/O请求的完成时间显著增加，表现为从操作系统和数据库视角观测到的存储读写延迟（包括读/写操作的响应时间）急剧上升。
- **OB-031** → **OB-005**: 数据库执行计划中需要读取数据页的查询（如Seq Scan、Index Scan），因底层存储读写延迟极高，导致其长时间处于‘running’状态，但实际进展缓慢，等待I/O完成。
- **OB-005** → **OB-012**: 长时间运行的查询（等待I/O）可能持有某些锁（如AccessShareLock）。其他需要获取冲突锁（如AccessExclusiveLock）的DDL操作（如ALTER TABLE）因此被阻塞，等待时间超过预设的lock_timeout参数，最终报错。
- **OB-012** → **OB-004**: 锁等待超时报错导致相关业务事务失败或重试，而底层I/O排队又导致所有依赖磁盘的查询响应时间普遍升高。从应用和用户视角看，整体查询响应时间出现异常升高，部分请求超时。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-012
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图和pg_stat_activity视图，发现大量会话的wait_event类型为‘DataFileRead’或‘DataFileWrite’，而非‘transactionid’或‘tuple’。同时，执行`SELECT * FROM pg_locks WHERE granted = false;`查询，未发现大量行级锁（tuple）等待，排除了行锁阻塞作为首要原因。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台触发多个业务应用数据库查询超时告警，DBA同时收到业务部门投诉，称核心交易页面加载缓慢，部分订单提交失败，报‘锁等待超时’错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和锁信息，初步怀疑是锁竞争导致。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT locktype, database, relation::regclass, pid, mode, granted FROM pg_locks WHERE NOT granted;"
```

**关键发现**: 发现大量会话状态为‘active’，等待事件为‘IO’下的‘DataFileRead’。未授予的锁中有少量AccessExclusiveLock，但阻塞链源头会话的等待事件也是‘DataFileRead’。这提示可能不是单纯的锁问题。同时，有业务会话报出‘lock timeout’错误（OB-012）。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01 - 初步锁查询未发现大规模行锁等待，且阻塞源会话也在等待IO，指向更深层的资源争抢。

### 根因确认 [T+20m]

DBA将排查方向转向系统资源。首先检查操作系统级I/O指标，并回顾同期运维操作。

**确认根因**: B2-RC-02
**证据**: 1. 在数据库服务器上执行 `iostat -x 1`，发现数据盘（`/dev/sdb`）的`%util`持续接近100%，`await`指标高达500ms以上（OB-028）。2. 检查数据库日志（`pg_log`），发现大量`‘could not read block XXX in file "base/...": read only 0 of 8192 bytes’`的慢I/O警告，表明读延迟极高（OB-031）。3. 通过`ps aux | grep gaussdb`和`ps aux | grep basebackup`，发现同时存在多个`gs_basebackup`进程（为另一套测试环境拉取全量备份）以及多个业务批量数据补录进程。4. 与运维团队确认，上午10点整准时启动了大规模备份任务。结论：备份任务（顺序读）与业务高峰期的随机读写I/O在存储层产生严重排队，是导致所有数据库I/O操作延迟飙升、查询Hang住乃至锁等待超时的根本原因。

### 修复措施

采取紧急措施缓解I/O压力，并优化运维窗口。

**修复操作**:

- 1. 立即与业务方协调，暂停非紧急的批量数据补录任务。
- 2. 评估后，使用`kill`命令终止了正在进行中的`gs_basebackup`进程。
- 3. 在监控中确认磁盘`await`和`%util`指标开始下降，数据库活跃会话的IO等待事件减少。
- 4. 后续规定：大型备份操作必须在业务低峰期（如凌晨）进行，并与业务批量作业时间窗错开。
- 5. 建议评估存储升级或使用更高性能的SSD，以提升整体I/O吞吐能力。
