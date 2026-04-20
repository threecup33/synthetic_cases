# 分布式GaussDB集群因线程池配置不足触发心跳超时导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-01 — 线程池大小配置不足 |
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
  - `thread_pool_size` = `16`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-01 | RC | 线程池大小配置不足 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-01** → **OB-014**: 线程池最大线程数（thread_pool_size）配置过低（如默认值16），当业务并发连接请求超过此阈值时，新连接无法立即分配到工作线程，只能在队列中等待，导致队列积压。
- **OB-014** → **OB-015**: 由于队列积压，所有已分配的线程（达到thread_pool_size上限）都在处理请求，处于活跃状态，没有空闲线程来处理新的连接请求或心跳检测等内部任务。
- **OB-015** → **OB-039**: 集群管理器（CM）需要定期向各DN发送心跳以检测其健康状态。心跳检测请求需要数据库工作线程来处理。由于所有工作线程都被业务SQL占用，心跳请求无法被及时处理，导致多个DN的心跳响应连续超时。
- **OB-039** → **OB-040**: CM在连续多次（如默认3次）未收到DN的心跳响应后，会判定该DN节点已下线，并更新集群状态。
- **OB-040** → **OB-041**: 在分布式架构下，当CM检测到超过半数的DN节点下线时，集群将无法满足多数派存活的要求，CM会触发集群状态切换，将集群置为不可用状态（Unavailable），以保护数据一致性。

## 误导假设

### 假设 1: B4-RC-02 — 大量慢查询长期占用线程

- 支持该假设的 OB: OB-014, OB-015, OB-005
- 排除证据: 通过查询 `dbe_perf.session_stat` 和 `dbe_perf.statement` 视图，发现积压队列中的连接大部分是新建连接，正在执行的SQL语句平均执行时间在正常范围内（<100ms），并未发现大量执行时间超过数分钟或数小时的慢查询。同时，`pg_stat_activity` 显示 `state` 为 'active' 的会话并未执行复杂查询。因此，慢查询导致线程被长期占用的假设不成立。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示生产GaussDB集群状态由“Normal”变为“Unavailable”。应用侧反馈所有数据库连接均失败，业务完全中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过CM工具检查集群状态，确认集群不可用。然后登录其中一个CN节点，尝试分析数据库内部状态。

**观察到的现象**: OB-040, OB-041, OB-014, OB-015

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.global_threadpool_status;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, state, duration FROM dbe_perf.session_stat WHERE duration > interval '1 minute' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为 `Unavailable`，且有两个DN被标记为 `Down`。2. `global_threadpool_status` 显示 `thread_pool_size` 为16，`waiting_task_cnt`（等待任务数）高达45。3. `pg_stat_activity` 显示有16个会话状态为 `active`，无 `idle` 会话。4. 未发现执行时间超过1分钟的慢查询。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-02：排查未发现大量慢查询，活跃会话执行的均为简单查询。

### 根因确认 [T+15m]

结合线程池状态和CM日志，推断出根本原因。检查CM的 `cm_server` 日志，确认心跳超时细节。

**确认根因**: B4-RC-01
**证据**: 1. 关键证据：`dbe_perf.global_threadpool_status` 中 `waiting_task_cnt` 持续高位，且 `pooler_conn_cnt` 接近 `thread_pool_size`，证明线程池容量是瓶颈。2. CM日志 (`/var/log/cm/cm_server-*.log`) 显示大量 `"heartbeat to dn_600x timeout"` 错误，时间点与业务并发高峰吻合。3. 业务监控显示，故障前瞬间应用并发连接数从平时的20激增至60，远超 `thread_pool_size(16)`。线程池队列满导致心跳任务无法执行，进而触发DN下线和集群不可用。

### 修复措施

临时重启集群恢复服务，并调整线程池配置。

**修复操作**:

- 1. 紧急协调业务降级，减少并发请求。
- 2. 使用 `cm_ctl restart` 重启整个集群，使集群状态恢复为 `Normal`。
- 3. 业务恢复后，动态调整所有CN节点的线程池参数：`gs_guc reload -Z coordinator -N all -I all -c 'thread_pool_size=64'`。
- 4. 将 `thread_pool_size` 的永久配置写入 `postgresql.conf` 文件，并制定容量规划，确保其大于业务常态并发峰值。
