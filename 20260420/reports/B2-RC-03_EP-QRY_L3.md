# 应用端未及时消费结果集导致数据库线程池耗尽及查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | B2-RC-03 — 客户端未读取结果致发送缓冲区满 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `1000`
  - `thread_pool_attr` = `'16,128'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-03 | RC | 客户端未读取结果致发送缓冲区满 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-03** → **OB-005**: 应用端未及时读取查询结果，导致数据库服务端发送缓冲区（TCP send buffer）被填满，数据库进程在发送数据时被阻塞在write系统调用上，查询状态持续为‘running’但无实际进展。
- **OB-005** → **OB-014**: 大量查询因发送阻塞而长时间占用数据库工作线程，导致新的查询请求无法立即获得工作线程，只能在队列中等待，形成线程池队列积压。
- **OB-014** → **OB-015**: 线程池队列中的请求持续等待，而所有工作线程均被阻塞的查询占用，导致活跃线程数（即工作线程数）长时间保持在配置的最大值，无法释放。
- **OB-015** → **OB-018**: 活跃线程数达到上限，意味着所有工作线程都在处理查询，这些查询的状态在pg_stat_activity视图中均显示为‘active’，导致观察到大量active查询。
- **OB-018** → **OB-004**: 大量活跃查询（实质上是被阻塞的查询）占用了所有数据库处理能力，导致后续进入队列的查询需要长时间等待，从应用端感知到的整体查询响应时间显著升高。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: 通过gsql连接数据库，查询dbe_perf.wait_events视图，发现等待事件并非‘Lock’相关（如‘RowLock’），而是大量‘Streaming’或‘ClientWrite’等待。同时，查询pg_catalog.pg_locks视图，未发现与这些长时间运行查询相关的行锁冲突。排除了锁等待的可能性。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个业务模块的数据库查询响应时间（P99）从平时的毫秒级突增至数十秒，部分查询超时失败。监控大屏显示数据库集群整体QPS下降，但活跃连接数很高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql检查当前活动会话和系统负载。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat_activity WHERE application_name LIKE '%AppServer%' GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: 发现大量来自应用服务器的会话状态为‘active’，且已持续运行数分钟。这些查询本身是简单的SELECT语句，理论上应快速返回。wait_event列显示为‘Streaming’或为空（表示在CPU上运行，但结合状态时间不合理）。

**考虑的假设**: B2-RC-01, B2-RC-02
**排除的假设**: B2-RC-01：检查锁等待后排除，见red_herrings。B2-RC-02：检查系统iostat，发现磁盘I/O等待（await）和利用率均处于正常水平，排除存储I/O瓶颈。

### 排查过程 [T+25m]

DBA怀疑是数据库内部资源争抢。检查线程池状态和操作系统网络连接。

**观察到的现象**: OB-014, OB-015

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.threadpool_status;"
```

```sql
ss -tnp | grep :5432 | head -20
```

```sql
netstat -anp | grep ESTABLISHED | grep gaussdb | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head -5
```

**关键发现**: threadpool_status显示所有16个工作线程（workers）状态均为‘working’，队列中积压了数十个请求。通过ss/netstat命令发现，许多与数据库ESTABLISHED的连接，其发送队列（Send-Q）堆积了大量数据（数MB），而接收队列（Recv-Q）为空，表明数据卡在服务端发往客户端的过程。

**考虑的假设**: B4-RC-02, B2-RC-03
**排除的假设**: B4-RC-02：慢查询是结果，而非原因。根本原因是查询执行后结果发不出去。

### 根因确认 [T+40m]

DBA与应用团队协作，定位到其中一个发起大量查询的应用服务器节点。在该节点上使用tcpdump和strace跟踪一个问题进程。

**确认根因**: B2-RC-03
**证据**: 在应用服务器上，strace跟踪数据库连接对应的Java进程，发现其频繁调用recvfrom系统调用读取数据库返回的数据，但读取速度极其缓慢（每次读取小块数据后长时间休眠）。进一步检查应用日志和代码，发现该批次任务中，一个数据处理线程在获取数据库大结果集后，因等待下游系统资源而阻塞，未及时消费ResultSet，导致数据库发送缓冲区被填满，进而阻塞了数据库服务端的工作线程。网络包捕获（tcpdump）也显示大量TCP ZeroWindow或Window Full报文，证实了接收端窗口已满。

### 修复措施

修复措施

**修复操作**:

- 1. 立即重启有问题的应用服务器节点，中断异常的数据库连接，释放数据库端被占用的工作线程。
- 2. 优化应用端代码逻辑，对于可能返回大结果集的查询，采用分页（LIMIT/OFFSET）或游标方式读取，并确保消费线程有足够能力及时处理数据。
- 3. 在数据库层面，为特定用户或应用设置statement_timeout，防止单个查询无限期占用资源。
- 4. 建议应用侧增加连接池配置，如设置连接最大存活时间、验证查询有效性等。
