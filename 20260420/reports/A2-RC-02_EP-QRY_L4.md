# 分布式集群因少数派DN磁盘故障及大表锁竞争导致查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `2000`
  - `autovacuum` = `on`
  - `autovacuum_freeze_max_age` = `200000000`
  - `autovacuum_vacuum_cost_limit` = `200`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-009 | OB | autovacuum进程等待锁 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-02** → **OB-056**: DN2所在节点的磁盘发生物理故障（如坏道），导致数据文件读写I/O错误，DN进程因无法访问关键文件而异常崩溃退出。
- **OB-056** → **OB-040**: DN2进程退出后，集群管理器（CM）通过心跳检测机制发现该DN节点无响应，连续超时后将其标记为下线状态。
- **OB-040** → **OB-043**: 集群检测到少数派DN（DN2）下线，但多数派DN（DN1, DN3）仍存活，根据Raft/Paxos协议，集群进入降级运行状态，数据分片2的副本数减少，但仍可提供读写服务。
- **OB-043** → **OB-004**: 集群降级后，原本由三个DN分担的负载现在由两个DN承担，且部分查询需要跨节点重试或等待超时，导致整体查询响应时间升高。
- **B1-RC-06** → **OB-007**: 业务高峰期对某大表进行大批量UPDATE/DELETE操作，产生了大量死元组，而autovacuum的清理速度（受限于`autovacuum_vacuum_cost_limit`和I/O）跟不上，导致死元组比例迅速超过`autovacuum_freeze_max_age`的10%阈值。
- **OB-007** → **OB-009**: autovacuum worker进程被触发以清理该大表的死元组，但清理过程需要获取AccessExclusiveLock。此时该表上存在未提交的长事务或频繁的DML操作，导致autovacuum进程长时间等待锁。
- **OB-009** → **OB-010**: autovacuum进程等待表级锁，阻塞了后续需要对该表执行DDL（如加索引）或特定DML的操作，在`pg_stat_activity`中观察到这些会话处于`waiting`状态，等待锁类型为`AccessExclusiveLock`。
- **OB-010** → **OB-004**: 关键业务表的DML和DDL操作因等待autovacuum持有的锁（或反之）而挂起，事务无法完成，导致相关查询的响应时间异常升高，甚至触发应用端超时。

## 误导假设

### 假设 1: A2-RC-03 — 少数派DN网络中断

- 支持该假设的 OB: OB-040, OB-043
- 排除证据: 使用`cm_ctl query`查看集群状态，发现DN2节点状态为`Down`而非`Unavailable`。登录DN2主机，使用`gs_ctl status -D /gaussdb/data/dn2`发现DN进程不存在。进一步检查网络，`ping`和`ssh`到DN2节点均正常，排除了网络分区问题。关键证据：查看DN2的`pg_log/postgresql-*.log`，发现大量`could not read block XXX in file "base/XXX/XXX": Input/output error`的磁盘I/O错误日志，直接指向存储故障。

### 假设 2: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-004, OB-043
- 排除证据: 检查所有存活DN（DN1, DN3）的监控指标。使用`gsql`连接CN，查询`dbe_perf.session_memory`和`dbe_perf.session_stat`视图，未发现异常的内存会话。检查OS级别`/proc/meminfo`和`top`输出，在故障时间点附近，存活DN节点的内存使用率平稳，未触发OOM。同时，若因内存突增导致DN异常，CM日志应显示进程因OOM被kill，但实际日志显示的是进程因I/O错误退出，且故障节点DN2已完全离线，非内存问题导致的性能抖动。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控平台触发告警，显示核心交易系统的平均查询响应时间（P95）从平时的50ms飙升至5s以上，大量应用连接池报出超时错误。DBA收到用户投诉，称业务操作卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录运维平台，检查集群整体状态。使用`cm_ctl query -Cvid`命令查看集群状态，发现集群状态为`Degraded`（降级），进一步查看详情，发现DN2节点状态为`Down`。同时，在`gsql`中查询`dbe_perf.global_thread_wait_status`，观察到大量会话在等待`Lock`和`DataNode`响应。

**观察到的现象**: OB-043, OB-040, OB-010

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT node_name, state FROM pgxc_node;"
```

```sql
gsql -d postgres -c "SELECT wait_status, count(*) FROM dbe_perf.global_thread_wait_status GROUP BY 1 ORDER BY 2 DESC;"
```

**关键发现**: 1. 集群状态为降级（Degraded），DN2节点下线。2. 大量会话等待状态为`Lock`和`DataNode`。

**考虑的假设**: A2-RC-03, A1-RC-01
**排除的假设**: A2-RC-03 (通过检查DN2日志发现磁盘I/O错误而非网络超时), A1-RC-01 (通过检查存活节点内存使用率平稳且无OOM日志)

### 根因确认 [T+25m]

DBA分两路排查：一路排查DN2下线根因，另一路排查存活集群上的锁等待问题。
1. 对于DN2：登录其所在主机，发现`gaussdb`进程已不存在。检查`/gaussdb/data/dn2/pg_log/`下最新的日志，发现大量磁盘I/O错误。使用`smartctl -a /dev/sdb`检查疑似数据盘，发现SMART属性`Reallocated_Sector_Ct`和`Current_Pending_Sector`值异常高，确认磁盘硬件故障。
2. 对于锁等待：在CN上执行`SELECT relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE relation = 'public.big_transaction_table'::regclass;`，发现autovacuum进程正在等待该表的`AccessExclusiveLock`。查询`pg_stat_all_tables`发现该表的`n_dead_tup`高达数千万，`last_autovacuum`是很久之前。结合业务日志，确认在故障前有大批量更新作业。

**确认根因**: A2-RC-02, B1-RC-06
**证据**: 1. DN2日志中的`Input/output error`及磁盘SMART检测失败，确认为少数派DN磁盘故障（A2-RC-02）。2. `big_transaction_table`表的死元组比例极高，`pg_locks`显示autovacuum因此被触发并与业务事务发生锁竞争，确认为autovacuum清理跟不上产生速率（B1-RC-06）。两个根因共同导致：磁盘故障使集群降级、负载集中；表膨胀与锁竞争在负载集中的环境下被放大，最终表现为查询响应时间飙升。

### 修复措施

采取紧急恢复和长期优化措施。

**修复操作**:

- 1. 紧急操作：在CM管理界面，将故障节点DN2标记为不可用，防止其尝试自动重启。对于锁竞争，在业务低峰期，使用`gsql`以超级用户身份执行`SELECT pg_terminate_backend(pid)`终止阻塞autovacuum的少数长事务，让autovacuum完成清理。
- 2. 数据恢复：由于是少数派故障，数据未丢失。准备新服务器，通过`gs_basebackup`从存活副本（DN1或DN3，同分片）拉取数据，重建DN2实例。完成后，使用`cm_ctl set --run --node-id=2`将其重新加入集群。
- 3. 长期优化：调整`big_transaction_table`相关表的`autovacuum_vacuum_cost_limit`和`autovacuum_vacuum_scale_factor`，加快清理速度。对业务批量更新程序进行改造，引入分批提交。加强磁盘硬件监控与定期巡检。
