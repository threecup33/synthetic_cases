# 应用连接池突增致线程池队列积压引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B4-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | B4-RC-04 — 连接数超过线程池容量 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `thread_pool_attr` = `16, (nobind)`
  - `max_connections` = `5000`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B4-RC-04 | RC | 连接数超过线程池容量 | root_cause |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B4-RC-04** → **OB-014**: 应用端连接池配置过大，并发连接请求瞬间超过线程池最大容量，导致新连接请求无法立即分配到工作线程，只能在队列中等待。
- **OB-014** → **OB-015**: 线程池中所有工作线程已被活跃连接占用，处理现有请求，无法再分配新线程处理队列中的连接请求，导致活跃线程数持续处于配置上限。
- **OB-015** → **OB-004**: 由于没有空闲线程，新到达的查询请求（包括心跳查询）必须在队列中长时间等待，导致其端到端响应时间急剧升高。
- **OB-004** → **OB-039**: 集群管理器（CM）向各数据节点（DN）发送的心跳检测查询因无法获取线程而长时间排队等待，连续多次超时，CM判定多个DN失联。
- **OB-039** → **OB-041**: CM检测到多数派DN心跳超时，认为集群无法维持多数派健康状态，触发保护机制，将集群状态置为不可用（Unavailable），停止服务所有外部请求。

## 误导假设

### 假设 1: B4-RC-01 — 线程池大小配置不足

- 支持该假设的 OB: OB-014, OB-015
- 排除证据: 通过 gsql 连接数据库后（在故障前建立的连接），查询 `pg_catalog.gs_threadpool_status` 视图，显示线程池配置 `thread_pool_attr` 为 `'16, (nobind)'`，即16个线程绑定所有CPU核，此配置对于该8核32G的DN节点是合理的。同时，检查历史监控，在业务平稳期该配置下的线程利用率通常低于50%，排除了静态配置不足的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示生产GaussDB集群状态为“不可用”。业务应用反馈所有数据库连接失败，报错“FATAL: sorry, too many clients already”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA通过运维平台紧急登录到集群管理节点（CM Server）。首先使用 `cm_ctl query -Cv` 确认集群状态为“Unavailable”。检查CM日志 `/var/log/cm/cm_server/run.log`，发现大量“DN heartbeat timeout”告警。

**观察到的现象**: OB-039, OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
tail -100 /var/log/cm/cm_server/run.log
```

**关键发现**: 集群状态确认为不可用。CM日志显示在告警时间点附近，多个DN（如dn_6001, dn_6002, dn_6003）的心跳连续超时，触发了集群状态降级。

**考虑的假设**: A1-RC-02, B4-RC-01
**排除的假设**: A1-RC-02: 网络分区致多数派DN失联。通过 `ping` 和 `ssh` 测试，所有DN节点网络连通性正常，且CM与DN之间的管理网络链路无丢包，排除网络分区。

### 排查过程 [T+15m]

尝试连接一个报告心跳超时的DN（dn_6001）进行深入检查。通过一个预先存在的管理连接（非线程池分配）登录。检查系统负载和连接情况。

**观察到的现象**: OB-014, OB-015, OB-004

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM dbe_perf.thread_wait_status;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_catalog.gs_threadpool_status;"
```

**关键发现**: 1. `pg_stat_activity` 显示活跃会话数高达480+，远超平时。2. `thread_wait_status` 显示大量线程状态为 `'wait cmd'` 或 `'latch wait'`，但更关键的是，`gs_threadpool_status` 显示 `current_queue_size`（当前队列长度）持续在100以上，`total_processed` 计数增长缓慢。活跃线程数 `working_thread_num` 稳定在16（即配置上限）。

**考虑的假设**: B4-RC-01, B4-RC-02
**排除的假设**: B4-RC-01: 线程池大小配置不足。证据见 red_herrings 部分。, B4-RC-02: 大量慢查询长期占用线程。检查 `pg_stat_activity` 中运行时间，并未发现大量运行时间极长的查询，多数新查询处于 `'idle in transaction'` 或刚建立连接状态，并非计算密集型慢查询耗尽线程。

### 根因确认 [T+25m]

结合线程池队列积压和超高连接数的现象，怀疑是瞬间涌入了大量连接。检查应用日志和数据库连接统计。

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT datname, usename, count(*) FROM pg_stat_activity GROUP BY 1,2 ORDER BY 3 DESC LIMIT 5;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_sleep(1);" -- 测试简单查询响应
```

```sql
分析应用侧发布的记录
```

**确认根因**: B4-RC-04
**证据**: 1. 连接分组统计显示，来自同一个应用服务（相同用户名和应用名）的连接数激增到450个。2. 即使在数据库内执行 `pg_sleep(1)` 这样的简单查询，也需等待近30秒才返回，证实请求在队列中等待极长时间。3. 与应用团队确认，在故障发生前，该应用服务进行了重启，且其连接池配置 `maxPoolSize` 被误从50修改为500，导致服务启动时瞬间尝试建立500个数据库连接。这远超过了DN线程池16个工作线程的即时处理能力，造成连接请求队列爆满。队列中的请求包括CM的心跳查询，导致心跳超时，进而触发集群不可用。

### 修复措施

紧急降低应用连接数，恢复集群，并修正配置。

**修复操作**:

- 1. 协调应用团队立即重启该服务，并将数据库连接池最大大小修正回50。
- 2. 应用重启后，数据库连接数迅速下降。观察 `gs_threadpool_status`，队列长度归零，活跃线程数下降。
- 3. CM心跳迅速恢复，约1分钟后，`cm_ctl query -Cv` 显示集群状态自动恢复为 "Normal"。
- 4. 后续加固：在数据库层面，考虑使用 `pg_hba.conf` 或连接限制功能对特定用户设置最大并发连接数限制，并优化应用连接池的重连和伸缩策略。
