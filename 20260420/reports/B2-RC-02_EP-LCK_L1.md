# 批量任务并发导致存储I/O瓶颈，进而引发应用死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `lock_timeout` = `1min`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 业务高峰时段，多个并发批量数据导入任务（INSERT INTO ... SELECT）和例行备份任务（gs_basebackup）同时执行，它们都需要大量读写磁盘，导致存储设备的I/O队列深度（queue depth）饱和，磁盘平均等待时间（await）从正常的几毫秒飙升至数百毫秒甚至秒级。
- **OB-028** → **OB-011**: 由于磁盘I/O响应时间极长，事务中获取行锁（SELECT ... FOR UPDATE）和更新数据（UPDATE）的步骤变得异常缓慢。这导致多个并发事务持有锁的时间远超预期，锁等待时间（lock_timeout）被触发前，事务间形成了循环等待依赖。例如，事务A等待事务B释放锁，事务B等待事务C释放锁，而事务C又在等待事务A释放锁。这种循环等待因I/O延迟而被长时间维持，最终被GaussDB的死锁检测器（deadlock detector）发现并记录到日志中。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用侧告警，多个业务模块报告数据库操作超时并伴随死锁错误。检查主库（Primary）的pg_log日志，发现近期频繁出现`deadlock detected`日志条目，涉及多个业务表。

**观察到的现象**: OB-011

### 排查过程 [T+10m]

初步怀疑是应用逻辑或长事务导致的锁竞争。首先通过gsql连接数据库，查询当前活跃事务和锁等待情况。

**观察到的现象**: OB-010

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, usename, application_name, state, query_start, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT w.query as waiting_query, w.pid as waiting_pid, w.usename as waiting_user, l.query as blocking_query, l.pid as blocking_pid, l.usename as blocking_user, l.mode as held_lock_mode FROM pg_stat_activity w JOIN pg_locks l1 ON w.pid = l1.pid AND NOT l1.granted JOIN pg_locks l2 ON l1.relation = l2.relation AND l2.granted JOIN pg_stat_activity l ON l2.pid = l.pid WHERE w.pid <> l.pid;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event like '%IO%' OR wait_event like '%DataFile%';"
```

**关键发现**: 发现确实存在多个锁等待链，但阻塞方（blocking_pid）的查询状态多为`active`，且执行的是一些数据导入的INSERT语句，并非传统意义上的“长事务”或DDL。同时注意到`wait_events`视图中，大量会话在等待`DataFileRead`和`DataFileWrite`事件。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01：阻塞查询主要是数据导入，并未发现明显的行锁冲突（如FOR UPDATE长时间不提交）。, B3-RC-01：未发现长时间未提交的、持有锁的事务。所有活跃事务的query_start时间都在近期。

### 根因确认 [T+25m]

锁等待的源头会话都在执行I/O密集型操作。怀疑底层存储存在瓶颈。登录数据库服务器，使用操作系统命令检查磁盘I/O状态。同时检查数据库后台任务。

**确认根因**: B2-RC-02
**证据**: 1. 执行 `iostat -x 1` 发现数据库数据盘（例如 `/dev/sdb`）的 `%util` 持续接近100%，`await` 指标高达500ms以上（正常应低于20ms）。2. 通过 `gsql -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE application_name LIKE '%gs_basebackup%' OR query LIKE '%INSERT INTO%SELECT%';"` 确认，同时存在一个 `gs_basebackup` 物理备份进程和至少3个并发的大批量 `INSERT INTO ... SELECT` 数据迁移任务。3. 这些任务均在同一存储卷上运行，其并发的高吞吐量I/O请求压垮了存储的处理能力，导致所有I/O操作（包括锁操作所需的数据页读写）严重延迟，从而戏剧性地增加了死锁发生的概率和频率。

### 修复措施

协调业务与运维窗口，错开高I/O负载任务。

**修复操作**:

- 立即与业务方沟通，暂停非紧急的批量数据导入任务。
- 检查并调整备份策略，将 `gs_basebackup` 的执行时间安排在业务低峰期。
- 在数据库层面，为关键批量任务设置资源队列（如果版本支持）或使用 `gs_cgroup` 进行I/O优先级控制，限制其最大I/O带宽。
- 建议基础设施团队评估存储性能，考虑升级或使用更高性能的存储设备。
