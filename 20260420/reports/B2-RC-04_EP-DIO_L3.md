# 存储过程死循环致线程池耗尽引发磁盘I/O告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-04_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-04 — 函数/存储过程内部死循环 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_thread_num` = `500`
  - `thread_pool_attr` = `'16,2,0'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-04 | RC | 函数/存储过程内部死循环 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-04** → **OB-005**: 一个被应用程序频繁调用的存储过程内部存在逻辑错误，导致无限循环。该过程一旦被会话执行，就会持续占用CPU和线程资源，永不返回结果，从外部看该SQL语句一直处于running状态。
- **OB-005** → **OB-004**: 多个应用连接并发调用该有问题的存储过程，导致大量会话被卡住。这些会话不释放连接，后续新的查询请求无法立即获得执行线程，需要在队列中等待，整体查询响应时间因此显著升高。
- **OB-004** → **OB-014**: 由于大量慢查询（卡住的存储过程调用）长期占用执行线程，新的查询请求无法立即得到处理，开始在GaussDB的线程池队列中堆积，表现为线程池队列长度持续增长。
- **OB-014** → **OB-015**: 线程池队列积压导致数据库尝试创建更多工作线程来处理积压请求。由于`max_thread_num`配置有上限，最终所有可用线程都被这些卡住的会话及其引发的排队请求占满，达到配置上限。
- **OB-015** → **OB-028**: 所有数据库工作线程都被占用，导致关键的后台进程（如负责刷脏页的bgwriter、pagewriter）无法获得足够的CPU时间片或线程资源来及时执行。脏页不能及时写入磁盘，在checkpoint时产生巨大的I/O压力，导致磁盘I/O队列激增，await指标持续高位。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 使用gsql连接数据库，查询`dbe_perf.wait_events`视图，未发现大量`Lock`或`LWLock`类型的等待事件。进一步查询`pg_catalog.pg_locks`与`dbe_perf.session`关联视图，确认长时间running的会话并未在等待任何行锁或对象锁，其`wait_event_type`和`wait_event`字段均为空或显示为`CPU`，表明其处于活跃计算状态，而非阻塞等待状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘await指标持续超过200ms，接近1秒，I/O利用率接近100%。同时，数据库概览页面显示平均查询响应时间从平时的毫秒级飙升到数秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

DBA首先登录服务器，使用iostat确认是数据库数据目录所在磁盘的await异常高。然后连接数据库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-005, OB-014, OB-015

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session WHERE state = 'active' ORDER BY duration desc LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%pool%';"
```

**关键发现**: 发现大量（超过300个）会话状态为`active`，且执行时间（duration）非常长。执行的SQL都是`CALL proc_calculate_report(...)`。线程池状态显示活跃工作线程数已达500（max_thread_num），且队列中有请求积压。

**考虑的假设**: B2-RC-01, B2-RC-04, C1-RC-02
**排除的假设**: B2-RC-01: 通过检查锁等待和会话等待事件排除（见red_herrings）。C1-RC-02: 虽然CPU使用率高，但根本原因是大量线程执行卡住的存储过程，而非单纯的短查询争抢。

### 根因确认 [T+25m]

为了定位`proc_calculate_report`存储过程内部问题，DBA尝试分析其执行。由于直接调用会卡住新会话，决定从操作系统层面观察一个已卡住会话对应的后端进程。

**确认根因**: B2-RC-04
**证据**: 1. 使用`ps -ef | grep gaussdb`找到几个长时间运行的后端进程PID。2. 对其中一个PID执行`top -Hp <PID>`，发现其一个线程的CPU使用率持续接近100%。3. 使用`gstack <PID>`获取该进程的堆栈信息，多次采样后发现堆栈轨迹始终停留在`proc_calculate_report`函数内部的同一段循环逻辑中。4. 联系开发人员查看该存储过程源码，确认其中存在一个边界条件判断错误，在特定输入参数下会导致`WHILE`循环无法退出。

### 修复措施

立即终止卡住的会话以释放线程池资源，修复存储过程逻辑错误，并优化调用策略。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid) FROM dbe_perf.session WHERE query LIKE '%proc_calculate_report%' AND duration > 300;` 终止所有长时间运行的该存储过程调用。
- 线程池资源释放后，磁盘I/O等待指标迅速恢复正常。
- 与开发团队共同修复`proc_calculate_report`存储过程中的循环边界条件Bug，并在测试环境充分验证。
- 建议应用层增加对该存储过程的调用超时机制，并避免在高峰时段高并发调用此计算密集型过程。
