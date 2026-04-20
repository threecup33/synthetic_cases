# 并发I/O负载引发死锁的故障诊断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-LCK_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `lock_timeout` = `1min`
  - `deadlock_timeout` = `1s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发的大量数据导入和备份任务同时读写磁盘，导致存储设备I/O队列饱和，平均等待时间（await）急剧升高。
- **OB-028** → **OB-005**: 高I/O等待导致所有依赖磁盘读写的SQL语句（包括UPDATE/DELETE）执行速度极慢，在pg_stat_activity中长时间处于‘active’状态，无进展。
- **OB-005** → **OB-011**: 多个长时间运行的UPDATE事务因执行缓慢，持锁时间远超预期。当它们以交叉顺序尝试更新相同行时，因每个事务都在等待I/O完成以释放或获取下一把锁，形成了典型的循环等待，最终触发死锁检测并记录死锁日志。

## 诊断过程

### 告警触发 [T+0m]

应用日志频繁报出‘deadlock detected’错误，提示多个业务更新事务发生死锁。DBA登录数据库检查，在`$GAUSSLOG/pg_log/dn_6001/postgresql-*.log`中确认存在死锁日志条目。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

初步怀疑是应用逻辑或锁竞争问题。首先检查当前活动会话和锁等待情况。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' AND wait_event_type IS NOT NULL;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, database, relation, page, tuple, virtualxid, transactionid, classid, objid, objsubid, mode, granted, pid, query FROM dbe_perf.locks l JOIN dbe_perf.session_stat_activity a ON l.pid = a.pid WHERE NOT granted;"
```

**关键发现**: 发现大量UPDATE语句处于‘active’状态，但`wait_event_type`多为‘IO’或空（表示在CPU上运行但极慢），未发现典型的行锁（`tuple`）等待链。锁查询显示有未授予的锁，但持有者（granted=true）的会话也在长时间运行。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01。典型的行锁等待链不明显，且持有锁的会话本身也执行极慢，不符合单纯的‘事务A持锁阻塞事务B’模型。

### 根因确认 [T+15m]

转向检查系统资源。使用iostat查看磁盘状态，并检查当前数据库后台活动。

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query FROM dbe_perf.session_stat_activity WHERE application_name LIKE '%gs_dump%' OR application_name LIKE '%gs_basebackup%' OR query LIKE '%COPY%FROM%STDIN%';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT schemaname, relname, n_tup_ins, n_tup_upd, n_tup_del FROM dbe_perf.stat_all_tables WHERE schemaname NOT LIKE 'pg_%' AND schemaname != 'information_schema' ORDER BY (n_tup_ins+n_tup_upd+n_tup_del) DESC LIMIT 5;"
```

**确认根因**: B2-RC-02
**证据**: 1. `iostat`输出显示`await`指标持续超过500ms（正常应<20ms），`%util`接近100%，表明磁盘I/O队列严重拥堵。2. 发现同时存在一个`gs_basebackup`全量备份任务和一个应用发起的批量`COPY FROM STDIN`数据导入任务正在运行。3. 统计信息显示目标表更新频繁。结论：备份任务（顺序读）和批量导入任务（顺序写/读）与业务UPDATE（随机读/写）并发，挤占了存储子系统所有I/O带宽，导致所有磁盘操作排队，事务执行极其缓慢，持锁时间过长，从而诱发了死锁。

### 修复措施

协调任务执行时间，避免高I/O负载任务与业务高峰重叠，并考虑优化存储。

**修复操作**:

- 与运维团队协调，立即暂停了`gs_basebackup`备份任务（使用`kill`命令终止进程）。
- 与应用团队沟通，将批量数据导入任务调整至业务低峰期执行。
- 监控磁盘`await`指标，在降至正常范围后，观察业务死锁告警消失。
- 后续规划：评估存储性能，考虑将备份流量导向存储副本，或升级更高IOPS的存储设备。
