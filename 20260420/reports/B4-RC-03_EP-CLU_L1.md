# 长事务阻塞线程池导致GaussDB集群状态不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | B4-RC-03 — 长事务持有线程不释放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `thread_pool_attr` = `16, 2, (nobind)`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-03 | RC | 长事务持有线程不释放 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-03** → **OB-015**: 应用端一个批量数据处理事务未提交，长时间持有数据库连接和线程池中的工作线程，导致该线程无法被释放回池中供其他请求使用。
- **OB-015** → **OB-041**: 线程池中所有工作线程均被长事务占用，新的客户端连接请求（包括集群管理器CM的心跳检测）无法获取线程进行处理，导致CM与DN节点间心跳超时，CM判定集群不可用并触发状态变更。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示GaussDB集群状态为“不可用”。通过gs_om工具查看集群状态，确认集群已无法提供正常服务，所有业务连接尝试均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理器（CM）状态和日志，排除CM自身故障。然后登录其中一个CN节点，检查数据库进程状态和资源使用情况。

**观察到的现象**: OB-039, OB-015

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE node_name = 'dn_6001';"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, backend_start, xact_start, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start;"
```

**关键发现**: 1. CM状态正常，但报告与部分DN节点心跳超时（OB-039）。2. 数据库进程存活，但`pg_stat_activity`显示大量连接状态为‘active’，且`thread_wait_status`视图显示线程池活跃线程数已达到配置上限16个（OB-015）。3. 发现一个`xact_start`时间在2小时前的活跃事务，其查询为一个未提交的批量UPDATE操作。

**考虑的假设**: A1-RC-01, A4-RC-01, B4-RC-01
**排除的假设**: A1-RC-01 (DN内存突增)：检查DN节点`/proc/meminfo`和数据库内存上下文，未发现异常内存使用峰值。, A4-RC-01 (CN进程OOM)：CN进程运行正常，系统日志`/var/log/messages`无OOM Killer记录。, B4-RC-01 (线程池配置不足)：线程池配置为16，平时峰值使用在10左右，配置本身并非根本原因。

### 根因确认 [T+25m]

深入分析占用线程的事务，并与应用团队确认。

**确认根因**: B4-RC-03
**证据**: 1. 通过`pg_stat_activity`确认一个PID为`35421`的会话，其事务开始时间（`xact_start`）远早于其他会话，且执行语句为一个涉及百万级数据更新的`UPDATE large_table SET ... WHERE ...`，该语句已执行完成但事务未提交。2. 该会话对应的`thread_id`在`dbe_perf.thread_wait_status`中状态为`running`，且正是线程池中的工作线程。3. 应用侧确认，该批量任务因程序逻辑缺陷（未处理完所有子任务前不提交事务）而长时间挂起，导致数据库侧事务和线程一直被占用。

### 修复措施

终止长事务以释放线程池资源，修复应用逻辑，并考虑增加事务超时监控。

**修复操作**:

- 在确认业务可接受后，使用`SELECT pg_terminate_backend(35421);`终止该长事务会话。
- 观察线程池状态，确认活跃线程数下降，新连接可以正常建立。
- 使用`cm_ctl switchover`或等待CM自动检测恢复，集群状态恢复正常。
- 协同应用开发修改程序逻辑，将大事务拆分为小批次并及时提交，同时设置客户端侧的事务超时。
- 建议在数据库层面设置`idle_in_transaction_session_timeout`参数，防止未来类似情况发生。
