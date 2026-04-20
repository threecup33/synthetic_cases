# 分布式GaussDB集群因DN线程池耗尽导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `thread_pool_size` = `64`
  - `max_connections` = `5000`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池中所有工作线程均被占用，新到达的客户端连接请求无法立即获得处理线程，只能进入等待队列，导致队列长度持续增长。
- **OB-014** → **OB-015**: 线程池队列积压的直接原因是所有工作线程（数量由thread_pool_size配置）都处于活跃状态，正在处理其他请求，导致活跃线程数达到配置上限。
- **OB-015** → **OB-042**: 由于没有空闲线程处理新的连接请求，数据库监听端口虽然开放，但新的TCP连接在完成三次握手后，无法被数据库服务进程accept并分配线程，最终导致连接超时或被拒绝。
- **OB-042** → **OB-040**: 集群管理器（CM）定期通过配置的IP和端口向DN发送心跳探测。由于DN的线程池已满，CM的心跳连接请求也被拒绝，导致CM连续多次无法与DN建立连接，从而判定该DN节点下线。
- **OB-040** → **OB-041**: 在分布式集群中，当CM检测到多数派DN节点下线（或无法连接）时，会触发集群状态切换，将集群标记为不可用状态，以防止数据不一致。此时所有业务操作均会失败。

## 误导假设

### 假设 1: A6-RC-02 — 长事务未提交持续占用资源

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接到一个尚未完全阻塞的CN节点，查询`dbe_perf.thread_wait_status`和`pg_stat_activity`视图，发现虽然存在一些运行时间较长的查询（OB-005），但并未观察到大量锁等待（OB-010）的典型模式。进一步检查`pg_locks`，未发现被长事务持有的阻塞性锁（如AccessExclusiveLock）。同时，监控显示系统CPU和I/O负载并不高，与长事务持续占用大量计算或I/O资源的特征不符。因此排除长事务阻塞作为根本原因。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示生产GaussDB集群状态为“不可用”。业务应用大量报错，提示数据库连接失败。通过CM管理界面查看，集群状态确认为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先尝试通过gsql连接集群的CN节点，发现连接极其缓慢，大部分连接请求超时。成功连接上一个CN后，立即检查集群状态。同时，登录服务器检查系统资源。

**观察到的现象**: OB-017, OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h cn1 -p 5432 -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
top -n 1
```

```sql
netstat -anp | grep 5432 | grep ESTABLISHED | wc -l
```

**关键发现**: `cm_ctl query`显示集群状态为`Unavailable`。`pgxc_node`查询显示，三个DN节点中，有两个状态为`Unknown`。系统load average很高（OB-017），但CPU使用率并未饱和（约70%）。数据库端口存在大量ESTABLISHED连接。初步怀疑是DN节点故障。

**考虑的假设**: A6-RC-02, A1-RC-01
**排除的假设**: A1-RC-01 (DN内存突增) 被快速排除，因为监控显示DN节点内存使用率平稳，无OOM迹象。

### 排查过程 [T+15m]

聚焦于状态为`Unknown`的DN节点。尝试直接连接该DN的管理端口，发现连接被拒绝。登录到该DN所在主机，检查数据库进程和日志。同时，为了排查长事务假设，深入分析当前活动会话。

**观察到的现象**: OB-018, OB-042

**执行的命令**:

```sql
gsql -h dn1 -p 5433 -d postgres -c "SELECT 1;"
```

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
gsql -h cn2 -p 5432 -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -h cn2 -p 5432 -d postgres -c "SELECT locktype, mode, granted, pid FROM pg_locks WHERE granted = false;"
```

**关键发现**: 直接连接DN端口失败，日志中未记录明显的崩溃或错误。数据库主进程存在且CPU占用为0。在CN上查询发现大量`active`状态的会话（OB-018），但锁等待数量很少。这开始指向资源耗尽的场景，而非单纯的锁阻塞。检查DN的`pg_stat_activity`受限，因为连接不上。

**考虑的假设**: A6-RC-02
**排除的假设**: A6-RC-02 (长事务) 被排除，证据见red_herrings部分。

### 根因确认 [T+25m]

既然DN进程存活但拒绝连接，且非长事务阻塞，重点转向线程池和连接处理机制。通过CN节点查询分布式线程池状态视图（GaussDB特有）。

**执行的命令**:

```sql
gsql -h cn2 -p 5432 -d postgres -c "SELECT node_name, thread_pool_busy, thread_pool_max, thread_pool_waiting FROM dbe_perf.thread_pool_status;"
```

**关键发现**: 查询结果显示，故障DN（dn1）的`thread_pool_busy`等于`thread_pool_max`（均为64），且`thread_pool_waiting`数值非常高（数百）。这表明该DN的所有工作线程都在忙碌，且有大量请求在队列中等待（OB-014，OB-015）。结合之前连接被拒的现象（OB-042），根因明确为线程池耗尽。CM因无法建立心跳连接而判定DN下线（OB-040），最终导致集群不可用（OB-041）。

**确认根因**: A6-RC-05
**证据**: `dbe_perf.thread_pool_status`视图明确显示故障DN的`thread_pool_busy`达到配置上限，且`thread_pool_waiting`队列积压严重，直接证明了线程池资源已耗尽，新请求（包括CM心跳和业务连接）无法被处理。

### 修复措施

立即终止部分占用线程池的会话以释放线程，恢复CM心跳和基本连接。随后分析导致线程池耗尽的具体SQL，进行优化，并评估调整`thread_pool_size`的合理性。

**修复操作**:

- 通过操作系统信号SIGTERM终止部分GaussDB工作线程（需谨慎，在测试环境验证后执行），使线程池出现空闲线程。
- CM成功建立心跳，集群状态自动恢复为`Normal`。
- 业务恢复后，立即从`dbe_perf.thread_pool_status`和`pg_stat_activity`中抓取导致高并发占用的SQL语句。
- 对识别出的慢查询和低效SQL进行优化，例如增加索引、调整查询写法。
- 根据业务峰值并发需求，在低峰期评估并适当调大`thread_pool_size`参数，并设置`thread_pool_attr`中的队列长度限制。
