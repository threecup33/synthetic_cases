# 网络中断致在线重建索引阻塞，并发查询积压触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-02** → **OB-005**: 运维人员执行在线表重建（REINDEX CONCURRENTLY）时，主备节点间网络中断，导致备库无法接收WAL流，主库上的REINDEX CONCURRENTLY操作在等待备库确认时被阻塞，长时间处于running状态。
- **OB-005** → **OB-018**: 被阻塞的REINDEX CONCURRENTLY操作持有一个AccessShareLock，后续大量对该表的查询请求（包括应用业务查询）因等待该锁而排队，导致pg_stat_activity中积累了大量active状态的查询会话。
- **OB-018** → **OB-019**: 大量活跃查询会话持续消耗内存（如work_mem、维护临时结果集），而REINDEX CONCURRENTLY操作本身也在消耗内存构建新索引。系统总内存需求超出物理内存上限，触发OOM Killer杀死数据库进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出OOM告警，显示数据库主机内存耗尽，OOM Killer已杀死进程。随后应用报错，大量数据库连接中断。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录主机，通过dmesg确认OOM Killer杀死了gaussdb进程。重启数据库后，立即通过gsql连接，检查当前活动会话。

**观察到的现象**: OB-018, OB-005

**执行的命令**:

```sql
dmesg | grep -i kill
```

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

**关键发现**: dmesg显示gaussdb进程因内存不足被杀死。重启后，session_stat_activity视图显示大量对同一张大表（tbl_order）的查询处于active状态，且大部分在等待'Lock'事件。同时发现一个REINDEX CONCURRENTLY进程长时间运行。

**考虑的假设**: B1-RC-10, B2-RC-01, C2-RC-02
**排除的假设**: B1-RC-10 (连接数过高致资源争抢)：连接数未达上限，且问题在重启后立即复现，非持续高并发导致。, B2-RC-01 (等待行锁被其他事务阻塞)：检查pg_locks未发现异常的行锁争用。, C2-RC-02 (work_mem过大致并发内存消耗)：单个work_mem配置为64MB，在问题初期不足以直接触发OOM。

### 根因确认 [T+25m]

深入分析REINDEX CONCURRENTLY阻塞原因。检查主备复制状态和数据库日志。

**确认根因**: E3-RC-02
**证据**: 1. 执行 `gsql -d postgres -c "SELECT local_role, db_state FROM pg_stat_get_stream_replications();"` 发现备库状态为'unknown'，sent_location与flush_location差距巨大。
2. 检查备库日志（/var/log/gaussdb/pg_log/），发现大量 `FATAL: could not receive data from WAL stream: Connection timed out` 错误，时间点与开始执行REINDEX操作吻合。
3. 在主库执行 `gsql -d postgres -c "SELECT pg_current_xlog_location();"` 与备库位置对比，确认主备复制中断。
4. 网络团队确认，在运维操作开始后不久，主备节点间的物理链路因交换机故障中断了15分钟。REINDEX CONCURRENTLY需要等待所有事务（包括备库回放）达到一致点，因网络中断导致备库失联，该操作被无限期挂起，阻塞了后续所有查询。

### 修复措施

修复网络链路，并安全终止阻塞的运维操作。

**修复操作**:

- 1. 协调网络团队修复主备间网络连接。
- 2. 在确认网络恢复后，在备库执行 `gs_ctl build -D /gaussdb/data -b full` 重建备库数据。
- 3. 在主库，通过 `SELECT pg_terminate_backend(pid)` 终止被阻塞的REINDEX CONCURRENTLY进程。
- 4. 在业务低峰期，重新执行对tbl_order表的索引重建操作。
- 5. 建议未来执行类似长时间运行的运维操作前，强制检查主备复制状态并设置statement_timeout。
