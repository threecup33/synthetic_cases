# 长事务阻塞线程池导致 GaussDB 集群服务不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_thread_num` = `4096`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-013 | OB | 事务平均持续时间异常长 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-03** → **OB-013**: 应用层存在未提交的长事务（如未提交的批量数据导入），这些事务持续占用数据库连接和会话资源，导致事务平均持续时间统计指标异常升高。
- **OB-013** → **OB-015**: 长事务持续持有其对应的数据库服务线程不释放。当此类事务数量累积，占用的线程数达到线程池配置的最大值（max_thread_num），导致活跃线程数达到上限，新连接无法获取线程资源。
- **OB-015** → **OB-014**: 由于活跃线程数已达上限，新的客户端连接请求无法立即分配到服务线程，只能进入线程池的等待队列中排队，造成队列积压。
- **OB-014** → **OB-042**: 线程池队列积压到一定程度，队列满后，数据库服务端开始拒绝新的客户端连接请求，返回连接失败错误，导致所有新客户端连接被拒绝。
- **OB-042** → **OB-041**: 由于所有新连接均被拒绝，业务应用完全无法访问数据库，从业务视角看，数据库集群服务已不可用。同时，集群管理组件（CM）可能因无法建立健康检查连接而触发状态变更告警。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-015, OB-014
- 排除证据: 通过 gsql 连接数据库后（使用已有连接），查询 `SHOW max_thread_num;` 显示配置为 4096。同时查询 `dbe_perf.thread_wait_status` 视图，发现大量线程状态为 `active` 且关联的查询为空或处于 `idle in transaction` 状态，而非正在执行复杂查询。这表明线程资源是被空闲长会话占用，而非因为配置的线程池容量本身不足。进一步检查历史负载，平时并发峰值远低于此配置值。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示 GaussDB 集群状态为 '不可用'。业务侧反馈所有应用均无法连接到数据库，报错 'FATAL: sorry, too many clients already' 或连接超时。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA 首先尝试使用 gsql 从运维网络连接数据库，发现连接也被拒绝。通过集群管理节点使用 cm_ctl 检查集群状态，显示所有 CN、DN 进程都在运行，但 CN 节点服务端口无法连接。登录到其中一个 CN 节点，尝试从本地使用 gsql 通过 Unix Domain Socket 连接。

**观察到的现象**: OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h /tmp -p 5432 -U omm postgres -c "SELECT 1;"
```

**关键发现**: cm_ctl 显示集群物理状态正常，但 gsql 本地连接成功。这说明数据库进程存活，但网络监听服务可能出了问题。

### 排查过程 [T+10m]

在成功建立的本地连接中，查询当前连接和线程状态。发现活跃连接数接近 max_thread_num 配置，且大量连接处于空闲事务状态。同时，查询线程池状态，发现等待队列已满。

**观察到的现象**: OB-015, OB-014, OB-013

**执行的命令**:

```sql
SELECT count(*) FROM pg_stat_activity WHERE state='active';
```

```sql
SELECT count(*) FROM pg_stat_activity WHERE state='idle in transaction';
```

```sql
SELECT * FROM dbe_perf.thread_wait_status WHERE status='waiting in queue';
```

```sql
SHOW max_thread_num;
```

**关键发现**: 活跃线程数（active状态）已达到 max_thread_num (4096)。其中超过 3800 个会话的状态是 `idle in transaction`。线程池视图显示有数百个请求在队列中等待。这初步指向线程池资源耗尽。

**考虑的假设**: B4-RC-01
**排除的假设**: B4-RC-01 (通过检查配置和线程状态排除)

### 根因确认 [T+25m]

进一步分析这些长事务的来源。通过查询长时间运行的事务和其发起的客户端信息，定位到是由一个凌晨启动的批量数据维护脚本引起。该脚本开启了事务但未提交，并且连接未设置 idle_in_transaction_session_timeout。

**执行的命令**:

```sql
SELECT pid, usename, application_name, client_addr, state, xact_start, now() - xact_start AS duration, query FROM pg_stat_activity WHERE state = 'idle in transaction' ORDER BY xact_start;
```

```sql
SELECT sum(now() - xact_start) / count(*) as avg_tx_duration FROM pg_stat_activity WHERE state = 'idle in transaction' AND xact_start IS NOT NULL;
```

**确认根因**: B4-RC-03
**证据**: 发现大量 `idle in transaction` 会话的 `xact_start` 时间集中在凌晨 2 点，持续时间已超过 8 小时，且来自相同的应用名称和客户端 IP。事务平均持续时间异常长。这些会话长期持有线程资源但不释放，导致线程池被逐步占满。当业务高峰到来时，新建连接因无可用线程而排队并最终被拒绝，致使集群服务不可用。

### 修复措施

1. 紧急清理：在业务低峰期，通过 superuser 账号，强制终止这些空闲长事务会话。2. 预防措施：调整数据库参数 `idle_in_transaction_session_timeout` 为一个合理值（如 10 分钟），自动清理空闲事务。3. 规范流程：要求所有批量作业必须设置合理的超时，并在事务结束后及时提交或回滚。

**修复操作**:

- SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND application_name = 'batch_maintenance_job' AND now() - xact_start > interval '1 hour';
- gs_guc reload -Z coordinator -N all -I all -c "idle_in_transaction_session_timeout=10min"
- 与运维团队修订批量作业规范，增加事务超时和连接池配置检查。
