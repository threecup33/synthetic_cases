# 存储I/O无响应致线程池积压

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-THR_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16, 1024`
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-04** → **OB-005**: 数据库进程在执行查询时，因底层存储I/O响应缓慢且无超时机制，导致进程在等待I/O完成时被无限期挂起，查询状态持续为‘running’但无实际进展。
- **OB-005** → **OB-014**: 大量被挂起的进程持续占用线程池中的工作线程，导致线程池中无空闲线程处理新连接请求，新请求在队列中积压，表现为线程池队列长度持续增长。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用连接数据库时出现大量连接超时和连接被拒绝的错误。DBA登录到其中一个CN节点，发现gsql连接缓慢，且通过cm_ctl query -Cvd查看集群状态时，发现该CN节点状态为‘Normal’，但连接数告警。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA首先检查CN节点的线程池状态。使用gsql连接后，查询dbe_perf.thread_wait_status视图，发现大量工作线程状态为‘running’，但等待事件为‘DataFileRead’。进一步查询dbe_perf.session_stat视图，发现这些‘running’状态的会话已持续很长时间，且无CPU消耗和逻辑读增长。

**观察到的现象**: OB-005, OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, tid, lwtid, wait_status, wait_event FROM dbe_perf.thread_wait_status WHERE wait_status='running';"
```

```sql
gsql -d postgres -p 25308 -c "SELECT sessionid, query, state, duration, n_tuples_fetched FROM dbe_perf.session_stat WHERE state='active' AND duration > interval '5 minutes' ORDER BY duration DESC;"
```

**关键发现**: 发现超过50个工作线程状态为‘running’，等待事件为‘DataFileRead’，且对应的会话持续时间超过10分钟，但逻辑读取行数（n_tuples_fetched）在最近几分钟内没有变化。线程池监控显示活跃线程数达到配置上限（16），队列中有数百个连接在等待。

**考虑的假设**: B4-RC-02, B2-RC-02
**排除的假设**: B4-RC-02 (大量慢查询长期占用线程)：检查了长时间‘running’会话的SQL，多为简单的点查和范围查询，理论上不应是慢查询。且其逻辑读未增长，不符合慢查询特征。, B2-RC-02 (存储I/O排队)：使用iostat检查磁盘，发现该CN节点本地数据盘（用于存储临时表空间和部分用户表空间）的await指标异常高，持续超过10秒，而util并未达到100%。这表明是单个I/O请求延迟极高，而非高并发导致的排队。

### 根因确认 [T+25m]

DBA怀疑是底层存储问题。通过操作系统命令对疑似有问题的数据文件进行读取测试，发现读取延迟极高且不稳定。同时，检查数据库日志（pg_log/），未发现I/O错误报告。结合之前观察到的现象——进程在‘DataFileRead’事件上无限等待，且操作系统层面磁盘await异常高但无错误——确认是存储子系统（可能是SAN网络或后端磁盘）出现严重性能退化或间歇性故障，导致I/O响应时间极长。而GaussDB数据库进程在发起读I/O请求后，缺乏一个有效的超时机制来中断这种无响应的等待，导致工作线程被永久挂起。

**确认根因**: A6-RC-04
**证据**: 1. dbe_perf.thread_wait_status显示大量线程卡在‘DataFileRead’。2. 操作系统iostat显示对应磁盘的await指标持续超过10秒。3. 对挂起进程进行strace跟踪，发现其卡在read/pread64系统调用上。4. 重启受影响的CN节点后，问题暂时消失，但一段时间后同类现象在其他CN节点复现，指向共享存储的间歇性问题。

### 修复措施

根本解决需要修复存储硬件或网络问题。临时措施是重启被挂起线程所在的CN节点以释放线程池资源。长期措施包括：1. 推动存储团队修复底层SAN网络或更换故障磁盘。2. 评估并调整数据库相关I/O超时参数（如GaussDB的io_timeout，如果版本支持）的可行性。3. 加强存储层性能监控，对await等指标设置更严格的告警阈值。

**修复操作**:

- 使用 cm_ctl restart -n cn_node_name 重启受影响的CN节点，快速恢复业务连接。
- 联系存储团队，提供iostat和数据库日志证据，要求检查SAN网络和后端磁盘阵列。
- 在数据库层面，暂时将 thread_pool_attr 中的线程数调高，作为缓冲，但明确这只是权宜之计。
