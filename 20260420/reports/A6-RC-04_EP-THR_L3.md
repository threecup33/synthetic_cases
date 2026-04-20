# 存储I/O无响应致线程池饱和与查询排队

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-THR_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
| 表象入口 | OB-014 — 线程池队列积压 |
| 入口组 | EP-THR |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_num` = `500`
  - `thread_pool_attr` = `'16,500,0'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-014 | OB | 线程池队列积压 | surface |

### 因果边

- **A6-RC-04** → **OB-005**: 数据库后端进程在执行查询时，因等待存储I/O响应（如读取大表数据）而阻塞，且该等待操作未设置超时，导致进程长时间处于‘running’状态但无实际进展。
- **OB-005** → **OB-015**: 大量后端进程因等待I/O而长时间处于活跃状态，持续占用线程池中的工作线程，导致活跃线程数迅速达到配置上限（max_thread_num）。
- **OB-015** → **OB-018**: 活跃线程数达到上限后，新的客户端连接请求无法立即分配到工作线程，只能以‘active’状态排队等待，导致pg_stat_activity视图中积压大量状态为‘active’的查询。
- **OB-018** → **OB-004**: 由于线程池已满，新到达的查询请求必须在队列中等待空闲线程，导致这些查询的端到端响应时间（从发送到收到结果）异常升高。
- **OB-004** → **OB-014**: 查询响应时间恶化导致业务端感知到系统变慢，可能触发重试或更多并发请求，进一步加剧线程池队列的积压，形成恶性循环，最终通过监控系统观察到明显的线程池队列积压告警。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-015
- 排除证据: 通过gsql连接数据库，查询dbe_perf.session_stat视图，使用`SELECT pid, xact_start, query_start, state, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY xact_start;`。发现大量长时间running的查询，其事务开始时间（xact_start）并不早，且这些查询多为只读SELECT语句，并非长时间未提交的写事务。同时，检查`pg_stat_activity`中等待事件（wait_event_type和wait_event），发现大量进程的等待事件为‘IO’或‘DataFileRead’，而非‘Lock’。这排除了长事务持锁阻塞其他会话的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务数据库集群的多个CN节点线程池队列积压（thread_pool_queue_size）持续超过阈值，同时伴随客户端连接超时错误增多。

**观察到的现象**: OB-014

### 排查过程 [T+5m]

DBA登录到告警最严重的CN节点，首先检查数据库整体状态和活跃会话。

**观察到的现象**: OB-015, OB-018

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'cn_5001' LIMIT 20;"
```

**关键发现**: 发现大量会话状态为‘active’，但通过thread_wait_status视图看到许多线程的等待事件为‘Streaming’和‘DataFileRead’。活跃线程数接近配置上限500。

**考虑的假设**: A6-RC-02, A6-RC-05, C4-RC-01
**排除的假设**: A6-RC-05被初步排除，因为线程池配置（500）相对于日常连接数（~300）是充足的。C4-RC-01（随机读负载突增）被纳入考虑，但需要进一步定位是哪个具体查询或对象导致。

### 排查过程 [T+15m]

深入分析长时间运行的会话，并检查系统资源。同时，为了排除长事务（A6-RC-02）的可能性，对活跃事务进行了详细检查。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT pid, xact_start, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY query_start LIMIT 30;"
```

```sql
iostat -x 1 5
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state_change, waiting, state, query FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid() ORDER BY query_start;"
```

```sql
gsql -p 25308 postgres -c "SELECT pg_sleep(1);" -- 测试简单查询响应
```

**关键发现**: 关键发现：1) 大量‘active’会话的查询是简单的单表SELECT，但已运行数分钟，等待事件为‘IO’和‘DataFileRead’。2) 这些会话的事务开始时间（xact_start）与查询开始时间（query_start）基本一致，且多为只读查询，排除了长写事务持锁的可能。3) 执行一个简单的`pg_sleep(1)`测试查询，响应也超过10秒，表明新请求处理极慢。4) iostat显示对应数据盘的await指标异常高（>500ms），但util并未饱和，暗示存储响应延迟极高。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02被正式排除。证据：长时间卡住的会话并非由未提交的长事务引起，而是大量并发的读查询卡在I/O等待上。pg_stat_activity中未发现早于卡住查询的事务。

### 根因确认 [T+25m]

结合存储I/O延迟高和进程卡在I/O等待的现象，怀疑是底层存储问题。进一步使用系统工具跟踪数据库进程状态，并联系基础设施团队核查存储阵列。

**确认根因**: A6-RC-04
**证据**: 1) 在操作系统层面，对几个卡住的GaussDB后端进程PID使用`strace -p <PID>`，发现进程反复卡在`pread64`系统调用上，长时间无返回。2) 基础设施团队反馈，该CN节点所在的物理机连接的共享存储阵列的一个控制器在告警时间段内出现间歇性故障，导致I/O路径响应超时，但未完全断开。3) GaussDB的后端进程在发起该I/O请求时，未设置操作超时，导致进程无限期等待存储响应，从而‘Hang’住。这符合A6-RC-04（进程等待I/O响应无超时机制）的定义。

### 修复措施

采取紧急恢复和根本性解决措施。

**修复操作**:

- 1. 紧急措施：在存储团队确认故障控制器被隔离后，重启受影响的CN节点（使用`cm_ctl restart -n cn_5001`），释放所有被Hang住的工作线程。
- 2. 根本解决：a) 推动存储团队修复硬件故障并完善监控。b) 评估并反馈给研发团队，建议在数据库内核的某些关键I/O路径（如从数据文件读取）增加可配置的超时机制，防止单个存储慢请求拖垮整个线程池。c) 临时调整业务，将访问特定大表的查询路由到其他CN节点，分散风险。
