# 批量导入引发存储I/O瓶颈，导致线程池队列积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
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
  - `max_thread_num` = `100`
  - `thread_pool_attr` = `'16,100,(nobind)'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发执行的批量数据导入任务和常规业务查询同时发起大量随机I/O请求，超出存储设备（如SATA SSD）的IOPS处理能力，导致I/O请求在存储队列中排队等待，系统级监控（如iostat）显示磁盘await指标持续处于高位。
- **OB-028** → **OB-005**: 数据库进程在执行查询时，需要从磁盘读取数据页。由于存储I/O等待时间（await）极高，每个I/O操作都变得异常缓慢，导致执行查询的线程大部分时间都在等待I/O完成，因此查询状态长时间显示为‘running’但实际进展缓慢。
- **OB-005** → **OB-004**: 大量并发查询因等待I/O而执行时间显著拉长，导致应用端感知到的查询响应时间（P99/P999）异常升高，业务监控系统触发慢查询告警。
- **OB-004** → **OB-015**: 由于每个查询的执行时间都因I/O等待而变长，数据库线程池中的工作线程被这些慢查询长时间占用，无法及时释放。新的连接请求到来时，数据库会分配新的线程处理，直到达到线程池配置的最大活跃线程数（max_thread_num）。
- **OB-015** → **OB-014**: 当活跃线程数达到配置上限后，新的客户端连接请求无法立即获得工作线程进行处理，这些请求会被放入线程池的等待队列中积压，导致连接建立延迟或应用端收到连接池满的告警。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过 gsql 连接数据库，查询 dbe_perf.wait_events 视图，未发现大量会话在等待‘row lock’或‘transactionid’相关事件。同时，查询 pg_catalog.pg_locks 和 pg_catalog.pg_stat_activity，未发现明显的锁等待链。大部分会话的 wait_event 字段显示为‘DataFileRead’或‘BufFileRead’，指向I/O等待，而非锁等待。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，数据库连接池出现大量排队，应用日志报错“连接获取超时”。通过 gsql 尝试连接，发现连接建立非常缓慢。登录数据库主节点，使用 cm_ctl query 确认集群状态正常，但通过系统视图观察到线程池队列有积压。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

首先检查数据库内部状态。使用 gsql 连接后，查询 dbe_perf.thread_wait_status 和 dbe_perf.session_stat，发现大量会话状态为‘active’，但执行时间很长。进一步查询 dbe_perf.wait_events，观察到排名靠前的等待事件是‘DataFileRead’。同时，检查 pg_catalog.pg_stat_activity，发现许多长时间运行的查询，其中包含业务报表查询和几个批量数据导入会话。

**观察到的现象**: OB-005, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT node_name, tid, lwtid, wait_status, wait_event FROM dbe_perf.thread_wait_status WHERE wait_status != 'none' ORDER BY wait_status;"
```

```sql
gsql -d postgres -c "SELECT query, state, wait_event, wait_event_type, pg_catalog.age(now(), query_start) AS duration FROM pg_catalog.pg_stat_activity WHERE state = 'active' AND application_name != 'gsql' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 大量活跃会话的等待事件为‘DataFileRead’，执行时间超过5分钟。活跃线程数接近配置的100上限。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：通过检查锁信息排除了锁等待。执行命令：gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_catalog.pg_locks WHERE pid IN (SELECT pid FROM pg_catalog.pg_stat_activity WHERE state = 'active') AND mode LIKE '%Exclusive%' OR mode = 'AccessShareLock';" 未发现大量排他锁冲突。同时，检查 pg_catalog.pg_stat_activity 的 waiting 字段，大部分为 false。

### 根因确认 [T+15m]

怀疑是存储I/O问题。在数据库服务器上执行 iostat -x 1 命令，发现数据盘（/dev/sdb）的 await 指标持续在 500ms 以上，%util 接近100%。同时，通过操作系统进程查看，发现除了数据库进程外，还有几个并发的 gs_dump 备份任务也在运行。结合之前发现的批量导入会话，判断是并发的高I/O任务（批量导入+逻辑备份）挤占了存储带宽，导致所有依赖磁盘读写的查询变慢。

**确认根因**: B2-RC-02
**证据**: 1. iostat 显示磁盘 await 持续 >500ms，%util ~100%，证明存储子系统存在严重排队。2. pg_stat_activity 显示同时存在多个批量数据导入会话（INSERT INTO ... SELECT）和 gs_dump 进程。3. 暂停一个批量导入任务后，iostat 的 await 指标立刻下降，线程池队列开始消化。

### 修复措施

立即与业务方协调，暂停非紧急的批量数据导入任务。调整备份策略，将逻辑备份（gs_dump）安排在业务低峰期执行。长期优化：1. 评估存储性能，考虑升级为更高IOPS的NVMe SSD。2. 对批量导入任务进行限流，避免在业务高峰并发执行。3. 优化相关查询，增加索引减少全表扫描产生的I/O。

**修复操作**:

- 通过操作系统 kill 命令暂停了正在执行的批量导入进程。
- 修改了备份作业计划，将 gs_dump 执行时间调整到凌晨。
- 在数据库层面，对受影响的报表查询语句进行了执行计划分析，建议业务方后续增加过滤条件索引。
