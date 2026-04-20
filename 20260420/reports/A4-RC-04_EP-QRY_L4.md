# CN连接数配置过低与业务高峰叠加致集群降级与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 9
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `50`
  - `thread_pool_size` = `16`
  - `cstore_buffers` = `16GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-014 | OB | 线程池队列积压 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-04** → **OB-015**: CN节点的max_connections参数被错误设置为一个极低的值（如50），远低于业务实际并发需求，导致活跃连接数迅速达到上限。
- **B1-RC-10** → **OB-014**: 业务应用突发大量连接请求，连接数超过CN线程池容量，导致新连接请求在队列中积压等待。
- **OB-015** → **OB-014**: 活跃线程数达到上限后，新的连接请求无法立即获得处理线程，只能进入线程池等待队列，造成队列积压。
- **OB-014** → **OB-039**: 线程池队列积压导致CN处理能力严重下降，CN向DN发送的心跳包无法被及时处理和发送，在CN端形成网络发送队列积压，最终表现为多个DN心跳连续超时。
- **OB-039** → **OB-040**: 集群管理器（CM）连续检测到多个DN心跳超时，根据集群仲裁规则，判定这些DN节点下线。
- **OB-040** → **OB-043**: 由于多个DN被判定下线，集群可用数据副本数不足，为保证数据一致性，集群自动进入降级运行状态，部分分片数据不可读写。
- **OB-043** → **OB-005**: 集群降级后，涉及下线DN分片的查询请求无法获取完整数据，在CN协调节点上长时间等待（等待超时或重试），表现为语句长时间running无进展。
- **OB-005** → **OB-004**: 大量查询语句长时间运行无进展，导致应用端整体查询响应时间（P99/P999）异常升高，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过 `top` 命令和 `gs_ctl query` 检查，CN进程（gaussdb）的PID存在且状态为运行中，内存使用率稳定，未发现内存异常增长或OOM Killer触发的系统日志（/var/log/messages）。使用 `gsql` 连接CN执行 `select * from dbe_perf.session_memory_detail;` 也未发现单个会话内存异常泄漏。

### 假设 2: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 使用 `df -h` 检查CN节点的数据目录、WAL目录（pg_xlog）和日志目录（pg_log），磁盘使用率均低于70%。检查CN的 `pg_log/postgresql-*.log`，未发现 "could not write to log file", "disk full" 或 WAL相关写入错误。使用 `gsql` 连接CN执行 `select * from pg_stat_archiver;`，显示归档状态正常，未积压。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，用户投诉核心交易页面加载缓慢。DBA收到告警后，初步检查发现应用日志显示数据库查询响应时间P99从平时的200ms飙升至15s以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，使用gsql连接数据库，检查当前活动会话和运行语句。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "select datname, usename, state, query, now()-query_start as duration from pg_stat_activity where state='active' order by duration desc limit 20;"
```

**关键发现**: 发现大量会话状态为 'active'，但查询语句（多为简单的点查或小范围扫描）已运行超过30秒仍未返回结果，且这些语句涉及多个不同的业务表。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01 (通过检查进程状态和内存使用排除), A4-RC-02 (通过检查磁盘空间和WAL日志排除)

### 排查过程 [T+15m]

排除CN节点自身资源问题后，DBA怀疑问题可能出在集群状态或DN节点上。检查集群状态和线程池情况。

**观察到的现象**: OB-043, OB-040, OB-014, OB-015, OB-039

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -d postgres -p 25308 -c "select * from dbe_perf.thread_wait_status;"
```

```sql
gsql -d postgres -p 25308 -c "select count(*) from pg_stat_activity where state='active';"
```

```sql
gsql -d postgres -p 25308 -c "show max_connections;"
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为 `Degraded`，有三个DN显示状态为 `Down`。2. `thread_wait_status` 显示大量线程状态为 `waiting in thread pool`。3. 活跃会话数恰好为50个。4. `max_connections` 参数显示为50。同时，检查CN的 `pg_log`，发现大量 `"could not send heart-beat to DN"` 和 `"DN heartbeat timeout"` 日志。

**考虑的假设**: A4-RC-03, A4-RC-04
**排除的假设**: A4-RC-03 (网络检查显示CN与DN物理链路正常，问题在于CN无法及时发送心跳)

### 根因确认 [T+25m]

综合所有现象，DBA分析出完整的因果链。根本原因有两个：1. CN节点的max_connections参数被错误地设置为一个极低的数值（50）。2. 恰逢业务高峰，连接请求激增。两者共同作用，导致CN线程池迅速饱和，心跳发送受阻，CM误判DN下线，集群降级，最终引发查询大面积超时。

**确认根因**: A4-RC-04, B1-RC-10
**证据**: 关键证据：1. `show max_connections;` 返回值为50，远低于同环境其他CN（通常为1000）。2. 活跃会话数达到50后不再增长，且线程池出现积压。3. 时间线上，业务监控显示连接数激增与心跳超时、集群降级、查询超时相继发生。4. 调整max_connections并重启CN后，集群状态恢复，查询响应时间恢复正常。

### 修复措施

1. 紧急预案：通过负载均衡器将部分业务流量切至其他可用的CN节点，缓解当前CN压力。2. 根本解决：在业务低峰期，修改故障CN的postgresql.conf文件，将max_connections调整为合理的数值（如1000），并重启CN实例使配置生效。3. 整改：审查所有CN节点的参数配置，确保一致性。4. 优化：建议业务侧优化连接池配置，避免瞬时连接冲击。

**修复操作**:

- 修改负载均衡策略，将流量导向CN2和CN3。
- 在故障CN上执行 `gs_guc reload -Z coordinator -N cn1 -D /gaussdb/data -c 'max_connections=1000'` (若reload不生效则重启实例)。
- 使用 `cm_ctl query` 确认所有DN状态恢复为 `Normal`，集群状态恢复为 `Normal`。
- 编写参数配置核查脚本，纳入日常巡检。
