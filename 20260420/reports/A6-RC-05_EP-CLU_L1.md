# 线程池耗尽导致GaussDB集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16, 1000`
  - `max_connections` = `5000`
  - `statement_timeout` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池大小配置不足，当大量并发慢查询涌入时，所有工作线程被长时间占用。新到达的客户端连接请求无法立即获得工作线程，只能在队列中等待，导致线程池队列持续积压。
- **OB-014** → **OB-041**: 线程池队列深度超过集群管理器（CM）的心跳超时阈值。CN节点无法及时处理来自CM的健康检查请求，导致CM误判CN节点故障。由于所有CN节点均出现此问题，CM无法找到可用的CN来协调查询，最终宣告集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。所有业务应用均报告无法连接到数据库，连接超时。CM管理界面显示集群状态为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl检查集群状态，确认所有DN节点进程在线，但CN节点状态异常。尝试通过gsql直连CN节点，连接建立极其缓慢或超时。登录CN节点操作系统，检查数据库进程和资源。

**观察到的现象**: OB-017, OB-043

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "SELECT 1;"
```

```sql
top -c -u gaussdba
```

```sql
ps aux | grep gaussdb | grep cn
```

**关键发现**: cm_ctl显示集群状态为“Degraded”，原因为“CN connection timeout”。gsql连接CN1节点耗时超过30秒才返回结果。top命令显示CN节点的gaussdb进程CPU使用率不高（约20%），但load average（OB-017）高达40（机器为16核）。进程数正常，无OOM迹象。

**考虑的假设**: A4-RC-01, C5-RC-01
**排除的假设**: A4-RC-01 (CN进程OOM崩溃): 进程列表显示所有CN进程均存在，内存使用稳定，/var/log/messages无OOM Killer记录，排除OOM。, C5-RC-01 (网络带宽满): 使用sar -n DEV 1检查CN节点网络流量，入站和出站带宽利用率均低于10%，无丢包，排除网络带宽瓶颈。

### 根因确认 [T+15m]

深入检查CN节点数据库内部状态。通过一个侥幸成功的gsql连接，查询线程池和会话状态。发现大量活跃会话在执行几个特定的报表查询，这些查询运行时间已超过1小时。同时，线程池队列中有数百个连接在等待。

**执行的命令**:

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "SELECT count(*), state FROM dbe_perf.session_statistics GROUP BY state;"
```

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status WHERE thread_name LIKE '%worker%' AND status='waiting';"
```

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "SHOW thread_pool_attr;"
```

```sql
gsql -h cn1 -p 5432 -U monitor -d postgres -c "SELECT query, state, duration FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 5;"
```

**确认根因**: A6-RC-05
**证据**: 关键证据：1. `SHOW thread_pool_attr;` 返回 `'16,1000'`，表示只有16个工作线程。2. `dbe_perf.thread_wait_status` 显示所有16个worker线程状态均为 `'running'`，没有空闲线程。3. `dbe_perf.session_statistics` 显示有超过300个会话状态为 `'active'`，但其中大量会话的实际查询并未执行，而是在队列中等待。4. 同时，有约50个会话状态为 `'idle in transaction'`，持有线程不释放。这证实了工作线程被长查询和长事务完全占用，新连接请求在队列中积压（OB-014），队列长度最终导致CM健康检查超时，触发集群不可用（OB-041）。

### 修复措施

临时措施是终止部分长时间运行的查询和空闲事务，释放工作线程。根本解决需要调整线程池配置，并优化慢查询。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid) FROM dbe_perf.session_statistics WHERE state='idle in transaction' AND duration > 1800;` 终止长时间空闲事务。
- 与业务方确认后，终止了几个运行超过2小时的报表查询。
- 监控显示线程池队列迅速下降，CM健康检查恢复，集群状态自动恢复为“Normal”。
- 后续优化：将 `thread_pool_attr` 参数从 `'16,1000'` 调整为 `'64,5000'`，增加工作线程数。同时，为报表查询增加 `statement_timeout` 限制，并优化其执行计划。
