# 长事务与高并发短查询共同导致线程池满与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_size` = `512`
  - `max_connections` = `2000`
  - `work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| C1-RC-02 | RC | 高并发短查询CPU争抢 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用层存在未提交的长事务（如未提交的BEGIN块），这些事务持续占用数据库连接和线程池中的工作线程，导致事务平均持续时间指标异常升高。
- **OB-013** → **OB-015**: 长事务持有的工作线程无法释放回线程池，导致活跃工作线程数持续处于配置上限（thread_pool_size），新的连接请求无法立即获得工作线程。
- **C1-RC-02** → **OB-018**: 业务高峰期，应用并发发起大量短查询（如点查、简单聚合），导致pg_stat_activity中同时出现大量状态为‘active’的会话。
- **OB-015** → **OB-014**: 由于活跃线程数已达上限，新到达的查询请求无法立即分配到工作线程，只能在线程池的等待队列中排队，形成积压。
- **OB-018** → **OB-017**: 大量并发执行的active查询（包括长事务持有的空闲连接和短查询）在操作系统层面产生大量可运行进程/线程，导致系统负载平均值（load average）持续超过物理CPU核心数。
- **OB-014** → **OB-004**: 查询请求在队列中等待分配工作线程的时间被计入总响应时间，导致从客户端感知的查询响应时间异常升高。
- **OB-017** → **OB-016**: 高系统负载意味着大量进程/线程在CPU就绪队列中等待调度，CPU需要频繁进行上下文切换以处理这些任务，导致用户态CPU使用率持续超过90%。
- **OB-004** → **OB-016**: 响应时间升高的查询本身也在持续消耗CPU资源进行计算（如解析、优化、执行），进一步加剧了CPU使用率的压力。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过 gsql 连接数据库，查询参数 `show thread_pool_size;`，显示值为 512。同时查询系统视图 `select count(*) from dbe_perf.thread_wait_status;`，显示总线程数约为 500，未达到参数上限。结合服务器规格（64核），当前配置是合理的，排除了配置不足导致队列积压的假设。

### 假设 2: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-004, OB-015
- 排除证据: 通过查询 `dbe_perf.session_stat_activity`，按 `state='active'` 和 `duration` 排序，发现大量活动会话的持续时间（duration）很短（< 1秒），但状态保持active。进一步使用 `select query, state, duration from pg_stat_activity where state='active' order by duration desc limit 10;`，发现占用时间最长的几个会话，其执行的SQL非常简单（如 `SELECT 1`），但事务开始时间（xact_start）却非常早。这表明线程被占用是因为长事务，而非执行缓慢的复杂查询。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示业务集群中某个CN节点的CPU使用率持续5分钟超过95%。同时，应用侧反馈部分查询响应变慢，超时增多。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录告警CN节点，首先检查系统负载和数据库整体状态。

**观察到的现象**: OB-017, OB-018

**执行的命令**:

```sql
top -H -b -n 1 | head -20
```

```sql
gsql -p 25308 -d postgres -c "select count(*), state from dbe_perf.session_stat_activity group by state;"
```

**关键发现**: 系统 load average 达到 120+（机器64核）。数据库活跃会话数（active）接近500。大量 GaussDB 工作线程处于 Running 状态，CPU占用分散但总和很高。

**考虑的假设**: C1-RC-02

### 排查过程 [T+10m]

怀疑是线程池配置不足或慢查询堆积。检查线程池配置和使用情况，并分析活动会话。

**观察到的现象**: OB-014, OB-015

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "show thread_pool_size;"
```

```sql
gsql -p 25308 -d postgres -c "select count(*) from dbe_perf.thread_wait_status where status='waiting';"
```

```sql
gsql -p 25308 -d postgres -c "select count(*) from dbe_perf.thread_wait_status;"
```

**关键发现**: 线程池大小配置为512，当前总工作线程数约500，等待队列中的请求数超过1000。活跃线程数已达上限。初步怀疑线程池配置不足(B4-RC-01)或大量慢查询(B4-RC-02)。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01

### 排查过程 [T+15m]

深入分析占用线程的会话，排除慢查询假设，发现长事务线索。同时，应用反馈部分简单查询也超时，符合队列积压特征。

**观察到的现象**: OB-013, OB-004

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "select datname, usename, application_name, xact_start, query_start, state, substr(query,1,100) as query_sample from pg_stat_activity where state='active' order by xact_start asc limit 20;"
```

**关键发现**: 发现多个会话的 `xact_start` 时间在30分钟以前，但当前执行的 `query` 非常简单或为空(`idle in transaction`)。这些会话长期持有事务和线程，导致线程池资源被无效占用。同时，确实存在大量并发短查询（`xact_start` 和 `query_start` 接近）。

**排除的假设**: B4-RC-02

### 根因确认 [T+25m]

综合所有证据，确认根因。长事务来自某个中间件连接池的配置错误，其测试连接后未正确提交或回滚事务。高并发短查询是正常的业务高峰。

**确认根因**: B4-RC-03, C1-RC-02
**证据**: 1. 存在约50个会话状态为 `idle in transaction` 且事务开启时间超过30分钟，直接对应 `B4-RC-03`。2. 其余大量活跃会话执行短平快查询，查询文本和持续时间符合业务特征，对应 `C1-RC-02`。两者共同作用：长事务锁定了部分线程池资源，减少了可用于处理业务查询的线程；业务高峰的并发查询迅速占满了剩余线程并产生队列积压；积压和并发执行导致CPU调度负载和计算负载激增，引发CPU饱和告警。

### 修复措施

紧急清理长事务，优化应用连接配置，并考虑短期扩容。

**修复操作**:

- 1. 通过 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='idle in transaction' AND xact_start < now() - interval '10 min';` 终止长时间空闲事务。
- 2. 联系应用团队，修复中间件连接池配置，确保连接归还前事务状态正确。
- 3. 在业务低峰期，建议应用对非事务操作使用自动提交模式。
- 4. 监控线程池队列长度和长事务指标，设置预警。
