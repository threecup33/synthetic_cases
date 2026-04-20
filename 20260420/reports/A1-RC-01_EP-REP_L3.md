# 主DN因内存突增被OOM Killer终止导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-01** → **OB-016**: 内存不足导致系统频繁进行内存交换（swap），交换过程消耗大量CPU资源，同时数据库进程因内存争抢而频繁调度，CPU使用率飙升。
- **A1-RC-01** → **OB-019**: 工作负载内存需求持续超出物理内存上限，导致操作系统OOM Killer被触发，以终止占用内存最多的进程来释放内存。
- **OB-019** → **OB-056**: OOM Killer选择并终止了主DN（Primary）的gaussdb进程，导致数据库实例异常退出。
- **OB-056** → **OB-035**: 主DN进程异常退出，导致其上的WAL sender进程也随之终止，与备库（Standby）的WAL流复制连接断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，备库无法继续接收主库发送的WAL日志，导致备库的replay_lsn停滞不前，与主库的sent_lsn差距（复制延迟）持续增大。

## 误导假设

### 假设 1: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-035, OB-034
- 排除证据: 使用 `cm_ctl query` 检查集群状态，发现主备节点间的网络链路正常，`ping` 和 `traceroute` 测试无丢包和延迟异常。使用 `gsql` 连接CM（Cluster Manager）查询 `pgxc_node` 视图，显示所有节点状态均为正常，未出现节点离线告警（OB-040）。同时，检查主备节点间的防火墙和网络设备日志，未发现阻断或异常事件。因此排除网络分区问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续升高”告警，延迟曲线从几分钟前开始陡增，目前已超过30分钟。备库的查询返回陈旧数据。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录备库，使用 gsql 检查复制状态。发现 WAL sender 进程消失，确认连接断开。初步怀疑网络或主库进程问题。检查网络连通性正常后，登录主库节点排查。

**观察到的现象**: OB-035, OB-040, OB-043

**执行的命令**:

```sql
# 在备库检查复制状态
```

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
# 检查备库pg_log，发现连接断开日志
```

```sql
tail -100 /var/lib/opengauss/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E 'disconnect|terminating'
```

```sql
# 测试主备网络连通性
```

```sql
ping -c 5 <primary_ip>
```

```sql
# 通过CM查看集群状态
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 备库 `pg_stat_get_wal_senders` 视图无记录，确认 WAL sender 进程不存在（OB-035）。备库日志显示“FATAL: could not receive data from WAL stream: server closed the connection unexpectedly”。CM查询显示主DN状态为“Down”（OB-040），集群处于降级状态（OB-043）。网络 ping 测试正常。

**考虑的假设**: A1-RC-02, A1-RC-01, A1-RC-04
**排除的假设**: A1-RC-02 (网络分区) - 网络测试和CM节点状态查询未发现网络隔离证据。

### 根因确认 [T+20m]

登录主库物理服务器，检查操作系统日志和数据库进程状态。发现OOM Killer日志，并关联到数据库进程异常退出的时间点。进一步分析内存使用历史，定位到触发内存突增的特定业务操作。

**执行的命令**:

```sql
# 检查系统日志，发现OOM记录
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
# 检查数据库进程是否存在
```

```sql
ps aux | grep gaussdb | grep -v grep
```

```sql
# 分析内存使用历史（若部署了监控）
```

```sql
# 查询故障前活跃的、可能消耗大内存的会话（从备库或历史视图）
```

```sql
gsql -d postgres -h <standby_ip> -c "SELECT * FROM dbe_perf.session_history WHERE start_time > now() - interval '1 hour' ORDER BY query_mem DESC LIMIT 10;"
```

```sql
# 检查数据库错误日志
```

```sql
tail -200 /var/lib/opengauss/data/pg_log/postgresql-$(date +%Y-%m-%d).log
```

**确认根因**: A1-RC-01
**证据**: 系统日志 `/var/log/messages` 显示在复制延迟开始的时间点，有一条记录：`"Out of memory: Killed process 12345 (gaussdb) ..."`（OB-019）。同时，`ps` 命令确认主库 gaussdb 进程不存在（OB-056）。结合从备库查询到的 `session_history` 信息，发现在故障发生前几分钟，有一个分析型查询开始执行，该查询涉及大表关联和排序，预估内存使用远超单个 `work_mem` 配置，且并发执行，导致总工作负载内存需求瞬间超过 `max_process_memory` 限制，触发系统OOM Killer。

### 修复措施

首先重启主DN恢复服务，然后优化问题查询并调整资源管控。

**修复操作**:

- 使用 `cm_ctl start -n <node_name>` 命令重启故障的主DN节点，恢复主备复制。
- 与开发团队沟通，对识别出的消耗内存过大的查询进行优化：增加索引避免全表扫描，将大查询拆分为分批处理。
- 评估并调整数据库内存参数，在 `postgresql.conf` 中适当调低每个后端进程的 `work_mem`，并设置会话级 `memory_limit` 以防止单个查询耗尽内存。
- 考虑部署更细粒度的资源池（Resource Pool）来隔离分析型负载和事务型负载。
