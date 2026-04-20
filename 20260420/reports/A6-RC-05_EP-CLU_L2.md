# 线程池耗尽致集群状态误判不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-05 — 线程池耗尽新请求无法处理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `thread_pool_attr` = `'16,2,(nobind)'`
  - `max_connections` = `500`
  - `session_timeout` = `10min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-05 | RC | 线程池耗尽新请求无法处理 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A6-RC-05** → **OB-014**: 线程池（thread pool）中所有工作线程都被长时间运行的慢查询或长事务占用，无法处理新的连接请求，导致新连接请求在队列中持续积压。
- **OB-014** → **OB-042**: 线程池队列积压达到配置上限后，数据库连接管理器（如CM）无法为新客户端连接分配处理线程，导致所有新的客户端连接尝试（包括健康检查连接）都被拒绝。
- **OB-042** → **OB-041**: 集群管理器（CM）无法连接到主DN节点进行健康检查，误判主DN节点故障，触发集群状态切换。但由于备DN也无法建立新的管理连接进行状态确认和接管，整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示数据库集群状态变为不可用（Degraded）。通过CM管理界面查看，集群状态显示为“Unavailable”，主备DN均显示为“Unknown”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先尝试通过gsql连接主DN，发现连接超时被拒绝。使用cm_ctl查询集群详细状态。同时登录主DN所在服务器，检查数据库进程和端口监听情况。

**观察到的现象**: OB-042, OB-046

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
ss -tlnp | grep 5432
```

```sql
ps aux | grep gaussdb
```

```sql
gsql -p 5432 -d postgres -c '\q'
```

**关键发现**: 1. cm_ctl显示集群状态为Degraded，主DN状态为Down，备DN状态为Unknown。2. 主DN的gaussdb进程（PID 12345）CPU使用率为0%，但内存占用很高，且进程存在。3. 数据库端口5432处于LISTEN状态。4. 直接使用gsql连接超时失败。5. 检查操作系统日志（/var/log/messages）未发现OOM Killer记录。

**考虑的假设**: A4-RC-01, A1-RC-05
**排除的假设**: A4-RC-01: CN进程OOM崩溃。证据：主DN进程仍在，且系统日志无OOM记录。, A1-RC-05: DN进程内存泄漏累积。证据：进程内存虽高但稳定，且进程未崩溃，无法解释连接被拒绝。

### 根因确认 [T+15m]

由于进程仍在但拒绝连接，怀疑是线程池或连接管理问题。通过操作系统工具查看数据库进程的线程状态，并检查数据库内部线程池视图。

**确认根因**: A6-RC-05
**证据**: 1. 使用 `pstack <gaussdb_pid>` 查看进程内多个线程堆栈，发现大量线程堆栈停留在复杂的业务SQL处理函数中（如多表关联、排序）。2. 通过已有的一个管理连接（在问题发生前建立）查询 `SELECT * FROM dbe_perf.thread_wait_status;`，发现几乎所有工作线程（worker）的状态都是‘active’，且执行时间都超过了 `session_timeout`（10分钟）。3. 查询 `SELECT * FROM dbe_perf.global_threadpool_status;`，显示 `waiting_task_cnt`（等待任务数）高达数百，而 `pooler_active_conn_cnt` 等于 `thread_pool_attr` 中配置的最大工作线程数（16）。这表明线程池已完全耗尽，新连接请求在队列中无限等待。

### 修复措施

紧急重启主DN进程以释放被占用的线程，并后续优化引发慢查询的业务SQL，调整线程池配置或设置查询超时。

**修复操作**:

- 通过cm_ctl强制重启主DN: `cm_ctl restart -n <primary_dn_name>`
- 重启后集群恢复正常。
- 分析慢查询日志（pg_log/），定位并优化导致长时间运行的SQL语句。
- 评估并调整 `thread_pool_attr` 配置，或为应用SQL增加 `statement_timeout` 设置。
