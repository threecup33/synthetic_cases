# GaussDB主节点查询响应时间飙升，因内核bug导致后端进程卡在系统调用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-03 — 内核bug致进程卡在系统调用 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `thread_pool_workers` = `64`
  - `statement_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-03 | RC | 内核bug致进程卡在系统调用 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-03** → **OB-005**: 数据库后端进程在处理特定查询时，触发了一个内核级别的bug，导致进程在执行某个系统调用（如futex等待、文件I/O）时陷入无限等待状态，无法返回用户态，查询执行被永久挂起。
- **OB-005** → **OB-004**: 由于多个后端进程被内核bug卡住，无法完成查询处理，导致应用端发起的请求长时间得不到响应，整体查询响应时间（P99/P999）从正常的毫秒级飙升至数十秒甚至超时。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，显示核心交易应用的数据库查询平均响应时间从5ms陡增至15秒，大量请求超时。应用日志显示大量数据库连接等待响应超时（statement_timeout）。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA登录主库，首先检查数据库整体状态和活跃会话。发现大量会话状态为‘active’，但执行时间远超正常范围。尝试分析这些慢查询，发现它们并非复杂SQL，且执行计划正常。

**观察到的现象**: OB-005, OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '10 seconds';"
```

**关键发现**: 发现超过20个会话的‘active’状态持续时间超过30秒，但查询语句非常简单（如单行点查）。这些会话的CPU使用率在操作系统层面显示为0%。

**考虑的假设**: B2-RC-01, B4-RC-02
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：检查pg_locks视图，未发现这些被卡住的会话持有或等待任何用户表级别的锁。, B4-RC-02 (大量慢查询长期占用线程)：线程池监控显示仍有空闲工作线程，且被卡住的查询本身并非慢查询，其执行计划成本极低。

### 根因确认 [T+25m]

怀疑是进程本身Hang住。对其中一个长时间‘active’但CPU为0的后端进程PID进行操作系统层面的深度诊断。使用strace跟踪其系统调用，发现进程卡在某个futex系统调用上，且没有任何进展。结合数据库日志和内核日志，发现同一时间点有多个后端进程出现类似情况。查询社区已知问题，发现与当前使用的操作系统内核版本（特定小版本）的一个已知bug匹配，该bug在特定并发场景下会导致futex等待异常。

**执行的命令**:

```sql
strace -p <pid_of_hung_backend>
```

```sql
cat /var/log/messages | grep -i "futex" | tail -20
```

```sql
uname -a
```

**确认根因**: A6-RC-03
**证据**: 1. 多个后端进程状态为‘active’但执行无进展（OB-005）。2. strace跟踪显示这些进程均卡在‘futex(..., FUTEX_WAIT, ...)’系统调用，且参数显示其在等待一个不可能被唤醒的条件变量。3. 操作系统内核版本与已知存在该futex bug的版本完全一致。4. 重启单个受影响进程后，该进程恢复正常，但同一内核环境下其他进程随后也可能随机触发此问题，符合内核bug的特征。

### 修复措施

临时规避：在业务低峰期，分批重启受影响的数据库后端进程（通过pg_terminate_backend）。长期解决：联系操作系统供应商，升级内核至已修复该bug的版本。在升级前，调整数据库连接池配置，降低单个节点的连接并发压力，以减少触发该内核bug的概率。

**修复操作**:

- 在业务低峰期，使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '300 seconds';` 清理僵尸进程。
- 安排停机窗口，将数据库服务器操作系统内核升级至推荐版本。
- 优化应用连接池配置，将最大连接数从1000降至800，并设置更快的空闲连接超时。
