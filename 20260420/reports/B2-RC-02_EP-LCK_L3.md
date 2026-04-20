# 存储I/O瓶颈诱发连锁反应，最终触发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-LCK_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `lock_timeout` = `3s`
  - `deadlock_timeout` = `1s`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 存储子系统（如SAN/NAS）因并发大量数据备份任务（gs_basebackup）和业务批量更新，导致物理磁盘I/O队列深度激增，系统监控显示磁盘await指标持续高位。
- **OB-028** → **OB-031**: 高I/O等待率直接转化为应用层可感知的存储读写延迟（如fsync, read）突增，表现为数据库进程在等待I/O系统调用时耗时显著增加。
- **OB-031** → **OB-012**: 事务在获取行锁或表锁后，需要将WAL日志刷盘（commit）或读取数据页，因存储延迟高，这些I/O操作耗时远超预期，导致事务持锁时间异常延长，超过了其他等待该锁的事务所设置的lock_timeout。
- **OB-012** → **OB-005**: 等待锁的事务因超时（lock_timeout）被强制取消并回滚，但回滚过程同样需要大量I/O来撤销更改，在持续高I/O延迟下，回滚操作也变得极其缓慢，表现为语句长时间处于‘running’或‘idle in transaction (aborted)’状态，看似无进展。
- **OB-005** → **OB-011**: 多个长时间运行的事务（包括因锁超时而缓慢回滚的事务）在等待不同资源（如锁、I/O）时，形成了复杂的等待环路。由于每个事务的‘运行’都因I/O而极其缓慢，等待图检测周期内环路无法解开，死锁检测器（deadlock_timeout后）判定为死锁并记录日志，强制牺牲其中一个事务。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-011, OB-012, OB-005
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图，发现大量等待事件为‘DataFileRead’、‘DataFileWrite’和‘WALWrite’，而非‘RowLock’。同时，查询pg_catalog.pg_locks与pg_catalog.pg_stat_activity关联，发现被阻塞的会话大多在等待‘transactionid’或‘virtualxid’类型的锁，且持有这些锁的会话其wait_event也多为I/O类，表明持锁者自身也因I/O慢而无法快速释放锁，非单纯的行锁争用。

## 诊断过程

### 告警触发 [T+0m]

监控平台告警显示数据库主节点日志中出现死锁错误。应用侧反馈部分订单更新接口偶发性报‘死锁’错误，但重试后成功。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

DBA登录主库，首先检查当前锁和事务状态，怀疑是应用逻辑导致的锁竞争（B2-RC-01）。

**观察到的现象**: OB-005, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, locktype, mode, granted, relation::regclass FROM pg_catalog.pg_locks WHERE NOT granted;"
```

```sql
gsql -d postgres -c "SELECT pid, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY wait_count DESC LIMIT 10;"
```

**关键发现**: 发现数个会话状态为‘active’，但wait_event为‘DataFileRead’或‘WALWrite’。有少量未授予的‘transactionid’锁。wait_events统计中I/O相关事件计数和等待时间占比最高。

**考虑的假设**: B2-RC-01
**排除的假设**: 初步怀疑B2-RC-01，但持锁会话也在等待I/O，非单纯应用逻辑锁争用。

### 排查过程 [T+15m]

排除单纯行锁阻塞后，转向检查系统资源。发现数据库服务器整体I/O延迟很高。同时注意到有备份任务正在运行。

**观察到的现象**: OB-028, OB-031

**执行的命令**:

```sql
ssh db-primary "iostat -x 1 5"
```

```sql
ssh db-primary "ps aux | grep gs_basebackup"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum FROM pg_catalog.pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;"
```

**关键发现**: iostat显示磁盘await持续在200ms以上，util接近100%。确认有一个全量gs_basebackup任务在运行。同时，业务上一个定时批量历史数据归档任务也在执行大量UPDATE。pg_stat_user_tables显示几个核心表死元组数在上升，autovacuum进程已启动。

**考虑的假设**: C4-RC-02, B1-RC-06
**排除的假设**: 检查checkpoint相关参数（checkpoint_timeout, checkpoint_completion_target）无异常，且当前非checkpoint高峰；autovacuum进程存在，但清理速度受限于高I/O延迟。

### 根因确认 [T+25m]

综合分析，根因是存储I/O能力被并发的高负载任务耗尽，导致所有数据库I/O操作排队，进而引发连锁反应。

**确认根因**: B2-RC-02
**证据**: 1. 系统级监控（iostat）证实存储await异常高，util达100%。2. 存在并发I/O密集型任务：gs_basebackup（全量读）和业务批量UPDATE（产生WAL写和可能的读旧版本）。3. 数据库等待事件分析显示主要瓶颈在I/O（DataFileRead/WALWrite），而非锁。4. 锁超时（lock_timeout）和死锁是I/O延迟导致事务生命周期变长后的衍生现象。

### 修复措施

采取短期规避和长期优化措施。

**修复操作**:

- 1. 与业务方协调，暂停非紧急的批量历史数据归档任务。
- 2. 评估后，对正在进行的gs_basebackup任务添加速率限制（通过ionice和cgroups），降低其对业务I/O的影响。
- 3. 临时调整核心业务的lock_timeout至一个更合理的值（如10s），避免在I/O波动时过早触发锁超时回滚，但需评估业务容忍度。
- 4. 长期计划：将备份窗口调整至业务低峰期；考虑升级存储硬件或采用更高性能的存储方案；对批量作业进行更细粒度的分片和限流。
