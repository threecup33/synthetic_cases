# 业务查询风暴挤占网络带宽导致主备复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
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
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用发起大量返回超大结果集（如无WHERE条件的SELECT * FROM large_table）的查询，这些查询结果通过网络从数据库服务器传输到应用服务器，占用了主库与外部网络之间的绝大部分带宽。
- **OB-032** → **OB-033**: 网络接口带宽持续饱和，导致网络队列拥塞，部分数据包因缓冲区满或超时而被网络设备丢弃，表现为丢包率上升。
- **OB-033** → **OB-035**: 主备复制流（WAL sender进程）发送的WAL数据包因网络丢包而丢失或延迟确认，导致TCP重传或连接超时，最终WAL sender进程与备库的WAL receiver进程之间的连接断开。
- **OB-035** → **OB-036**: WAL sender进程断开后，主库会尝试重新建立连接并发送WAL，但断开期间产生的WAL无法发送，导致备库的replay_lsn（已回放位置）与主库的sent_lsn（已发送位置）之间产生差距。
- **OB-036** → **OB-034**: 备库replay_lsn持续落后于主库sent_lsn，且由于网络问题导致WAL发送断断续续，差距不断累积，表现为监控系统上显示的复制延迟（replay lag）持续升高。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过在主库执行 `SELECT pid, application_name, client_addr, state, query FROM pg_stat_activity WHERE backend_type = 'client backend' AND state = 'active';` 和检查 `dbe_perf.session_stat_activity`，未发现任何使用 `gs_dump`、`gs_basebackup` 或类似工具进行数据复制/迁移的会话。同时，检查操作系统进程 `ps aux | grep -E '(gs_dump|gs_basebackup|rsync)'` 也未发现相关后台任务。网络流量分析（如 `iftop -P -n -N`）显示，高带宽连接的目标IP是应用服务器集群，而非备份服务器或另一个数据库节点。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示主备集群间复制延迟持续升高，已超过5分钟阈值。告警信息显示备库的 replay lag 从正常的几秒增长到了超过300秒，并且仍在上升。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态和网络连通性。使用 gsql 连接主库，查询复制状态和WAL发送进程。同时，在操作系统层面检查网络带宽使用情况。

**观察到的现象**: OB-032, OB-033, OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
iftop -P -n -N
```

```sql
ping -c 10 192.168.1.11
```

```sql
netstat -anp | grep 5432 | grep ESTABLISHED
```

**关键发现**: 1. `pg_stat_replication` 显示备库状态为 `startup` 或频繁在 `startup` 和 `streaming` 间切换，`sent_lsn` 与 `flush_lsn` 差距大。2. `iftop` 显示主库出口网卡（eth0）带宽利用率持续在95%以上。3. `ping` 测试显示到备库IP有少量丢包（~2%）。4. `netstat` 显示大量到应用服务器IP的ESTABLISHED连接。

**考虑的假设**: C5-RC-01, C5-RC-03
**排除的假设**: C5-RC-01 — 未发现任何数据复制/迁移任务（gs_dump, gs_basebackup等）的进程或会话。高带宽连接的目标是应用服务器，而非备份目标。

### 根因确认 [T+15m]

聚焦于占用带宽的应用查询。通过数据库活跃会话和操作系统网络连接分析，定位到具体应用和SQL。

**确认根因**: C5-RC-03
**证据**: 1. 执行 `gsql -d postgres -c \"SELECT datname, pid, application_name, client_addr, state, substring(query for 100) FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY backend_start;\"`，发现大量来自同一应用（`report_app`）的会话，其查询均为 `SELECT * FROM t_financial_detail WHERE ...`（省略条件简单），该表有数千万行。2. 结合 `iftop` 和 `netstat`，确认这些会话对应的客户端IP正是消耗带宽的应用服务器IP。3. 临时终止其中一个此类会话后，观察到对应网络连接流量骤降，且复制延迟增长趋势有所放缓，反向验证了因果关系。

### 修复措施

与应用开发团队协作，优化问题查询，并实施短期流量控制。

**修复操作**:

- 1. 紧急联系应用负责人，暂停触发全量数据拉取的后台报表任务。
- 2. 指导开发优化SQL，增加有效的WHERE条件、分页查询（LIMIT/OFFSET），并考虑使用物化视图或预聚合表。
- 3. 在数据库层面，考虑对特定用户或IP设置网络优先级（需结合OS层面策略），或使用连接池（如PgBouncer）的语句超时（statement_timeout）限制。
- 4. 监控复制状态直至延迟消除：`gsql -d postgres -c \"SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;\"`。
