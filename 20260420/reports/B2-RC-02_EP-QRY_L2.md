# 批量数据导入期间业务查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发执行的多个数据密集型任务（如全表扫描、批量更新、备份）同时向存储设备发起大量I/O请求，超出存储设备的处理能力，导致I/O队列深度增加，平均等待时间（await）显著升高。
- **OB-028** → **OB-031**: 磁盘I/O等待队列过长，导致每个I/O请求从发出到完成的平均时间（读写延迟）大幅增加。这种延迟体现在数据库层面，就是数据页读取和WAL写入的耗时变长。
- **OB-031** → **OB-004**: 数据库查询执行过程中需要频繁读取数据页和写入WAL日志。存储读写延迟的突增，直接导致每个查询的物理I/O操作耗时变长，进而使得整个查询的响应时间异常升高，甚至触发应用超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心交易查询的响应时间（P99）从平时的毫秒级飙升至数秒，部分查询触发应用侧超时（30秒）。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查是否有锁等待或慢查询阻塞。通过gsql连接数据库，查询当前活动会话和锁信息。

**观察到的现象**: OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE NOT granted OR mode LIKE '%Exclusive%' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status = 'wait' ORDER BY total_wait_time DESC LIMIT 10;"
```

**关键发现**: 发现大量会话状态为 'active'，但 wait_event_type 主要为 'IO' 和 'DataFileRead'，没有发现典型的行锁（tuple）或对象锁（relation）等待。锁查询显示只有常规的AccessShareLock，无长时间未授予的排他锁。等待事件视图显示，IO类等待事件（如DataFileRead）的累计等待时间非常高。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01, B3-RC-01。排查未发现长时间持有行锁或AccessExclusiveLock的事务，锁等待不是主要矛盾。

### 根因确认 [T+15m]

怀疑是存储I/O瓶颈。进一步检查操作系统级I/O指标和数据库内部正在执行的并发任务。

**确认根因**: B2-RC-02
**证据**: 1. 在数据库服务器上执行 `iostat -x 1`，发现数据盘（`/dev/sdb`）的 `%util` 持续接近100%，`await` 指标高达数百毫秒（正常<10ms），`avgqu-sz`（平均队列长度）超过50，确认存在严重I/O排队。
2. 同时，通过 `gsql -d postgres -c \"SELECT pid, query FROM pg_stat_activity WHERE query LIKE '%COPY%' OR query LIKE '%INSERT%' OR application_name = 'gs_basebackup';\"` 发现，除了大量业务查询外，还有一个来自数据团队的 `COPY ... FROM` 批量导入任务和一个 `gs_basebackup` 全量备份任务正在并发执行。这两个任务都是数据密集型操作，会产生大量的顺序和随机磁盘读写。
3. 结合时间线，业务查询响应时间开始飙升的时间点与批量导入和备份任务启动的时间点完全吻合。结论：并发执行的批量导入和全量备份任务挤占了存储子系统的I/O带宽，导致I/O队列深度激增、延迟暴涨，进而拖慢了所有依赖磁盘I/O的业务查询。

### 修复措施

协调资源使用，错峰执行高I/O负载任务。

**修复操作**:

- 与数据团队沟通，立即暂停批量导入任务（通过 `SELECT pg_terminate_backend(pid);` 终止相关会话）。
- 评估备份任务的紧急程度，若非紧急，同样暂停或安排在业务低峰期执行。
- 业务查询响应时间在停止高I/O任务后数分钟内恢复正常。
- 后续制定运维规范，禁止在业务高峰时段执行 `gs_basebackup`、大规模 `COPY`、`VACUUM FULL` 等高I/O负载的运维操作。
