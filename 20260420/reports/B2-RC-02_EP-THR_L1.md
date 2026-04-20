# 并发运维任务导致存储I/O瓶颈，引发线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_connections` = `1000`
  - `thread_pool_workers` = `100`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 数据库后台并发执行大量数据备份（gs_basebackup）和批量数据导入任务，这些任务产生密集的磁盘读写请求，远超存储设备的IOPS和吞吐量处理能力，导致磁盘I/O队列深度增加，平均等待时间（await）急剧上升。
- **OB-028** → **OB-014**: 高I/O等待导致所有正在执行查询的数据库会话（线程）被阻塞在磁盘读取或写入的系统调用上，无法及时完成并释放线程资源。线程池中的活跃线程被长时间占用，新的客户端连接请求因无可用线程而进入等待队列，形成积压。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示数据库主节点线程池队列积压超过阈值，大量应用连接请求超时或被拒绝。通过gsql连接数据库时，响应缓慢。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

登录数据库主节点，首先检查数据库活动会话和线程池状态。发现大量会话状态为‘active’，但执行时间远超正常范围。同时检查系统资源使用情况。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE wait_status != 'none' LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT wait_event, count(*) FROM pg_stat_activity WHERE state='active' GROUP BY wait_event ORDER BY count DESC;"
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量活跃会话的wait_event为‘DataFileRead’或‘DataFileWrite’。2. iostat显示数据库数据盘（/dev/sdb）的util持续在99%以上，await指标高达数百毫秒，远超正常值（<20ms）。3. 操作系统层面发现多个gs_basebackup和gsql进程正在运行，且CPU使用率不高，但I/O等待很高。

**考虑的假设**: B2-RC-01, B4-RC-02
**排除的假设**: B2-RC-01（等待行锁被其他事务阻塞）：检查pg_locks和pg_stat_activity，未发现大量行锁（ExclusiveLock）等待，排除了锁竞争导致Hang的可能性。, B4-RC-02（大量慢查询长期占用线程）：虽然存在慢查询，但根本原因是其I/O等待时间极长，而非查询本身复杂。且系统层面观察到高I/O等待，指向存储子系统问题。

### 根因确认 [T+20m]

进一步排查存储I/O压力的来源。通过系统进程和数据库后台任务确认，在告警时段内，同时启动了全实例物理备份（gs_basebackup）和一个大型历史数据批量导入任务。

**确认根因**: B2-RC-02
**证据**: 1. 通过`ps aux | grep -E '(gs_basebackup|gsql)'`确认存在多个高I/O进程。2. 查询dbe_perf.operator_history或检查作业调度记录，确认批量数据导入任务与备份任务时间重叠。3. iostat和iotop命令显示，这些进程是数据盘/dev/sdb的主要I/O消费者，其合并的读写吞吐量接近磁盘的理论上限。存储子系统的并发I/O请求被排队处理，导致所有数据库会话的I/O操作延迟飙升。

### 修复措施

协调并错开高I/O负载的运维任务，临时调整任务优先级，并考虑优化存储架构。

**修复操作**:

- 立即暂停了正在进行的历史数据批量导入任务（与业务方协调后）。
- 待当前的gs_basebackup任务完成后，制定运维窗口规范，禁止全量备份与大规模数据迁移/加工任务同时进行。
- 评估并计划将备份存储路径迁移至独立的物理磁盘，与数据库数据文件分离，减少I/O干扰。
- 监控存储性能指标，设置I/O等待时间告警阈值。
