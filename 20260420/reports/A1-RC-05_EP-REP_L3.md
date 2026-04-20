# 主DN内存泄漏触发OOM致集群不可用与复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-05 | RC | DN进程内存泄漏累积 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-05** → **OB-019**: DN进程因内存泄漏导致其RSS（常驻内存集）持续增长，最终超过操作系统物理内存上限，触发Linux OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer强制终止了主DN的gaussdb进程，导致该DN实例异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现主DN进程消失，无法响应心跳，判定该DN节点下线。
- **OB-040** → **OB-041**: 在分布式部署（一主两备）中，主DN下线导致多数派（2/3）DN不可用，集群无法满足多数派存活条件，CM将集群状态置为不可用（Unavailable），停止所有服务。
- **OB-041** → **OB-034**: 集群进入不可用状态后，所有WAL发送进程（wal sender）停止工作，备库无法接收到新的WAL日志，导致备库的replay_lsn停滞，与主库（原主库已宕机）的sent_lsn差距持续增大，监控系统上报复制延迟持续升高告警。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-019
- 排除证据: 通过查询历史监控和 dbe_perf.session_memory_detail 视图，发现故障前并无突发的、高内存消耗的查询（如大规模Hash Join、排序）。同时，检查 pg_stat_activity 历史快照，活跃会话数和工作负载模式与平日基线一致，排除了业务负载突增导致内存耗尽的可能性。内存使用曲线显示为缓慢、持续的增长，而非突增，符合内存泄漏特征。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警，显示生产集群的备库复制延迟（replication lag）持续升高，已超过30分钟，且延迟值仍在不断增大。同时，业务侧反馈应用连接数据库失败。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接CN节点，发现连接被拒绝。立即登录服务器，使用cm_ctl查询集群状态。发现集群状态为不可用（Unavailable）。进一步查询DN节点状态，发现主DN（dn_6001）状态为Down。检查主DN服务器系统日志（/var/log/messages），发现关键信息：内核日志记录了OOM Killer杀死了gaussdb进程。

**观察到的现象**: OB-041, OB-040, OB-056, OB-019

**执行的命令**:

```sql
gsql -h cn_host -p 25308 postgres -c "select 1;"
```

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query
```

```sql
tail -100 /var/log/messages | grep -E '(oom|gaussdb)'
```

**关键发现**: 1. 集群状态为不可用。2. 主DN进程被OOM Killer终止。3. 系统日志显示gaussdb进程被杀前，内存使用率极高。

**考虑的假设**: A1-RC-01, A1-RC-05
**排除的假设**: A1-RC-01：排查发现故障前并无高内存负载业务，内存增长曲线平缓非突增。

### 根因确认 [T+25m]

为了确认是配置问题还是内存泄漏，DBA在重启主DN恢复服务后，开启内存详细监控。通过对比进程RSS与数据库内部内存上下文的使用情况，发现‘CacheMemoryContext’上下文的内存使用在无业务压力时仍缓慢增长，且不会被释放。结合故障前长达一周的监控趋势图，主DN的常驻内存（RSS）呈现每日约500MB的线性增长，最终在故障日触及物理内存上限。这明确指向了数据库进程内部存在内存泄漏，而非外部负载导致。

**确认根因**: A1-RC-05
**证据**: 1. 历史监控显示主DN进程RSS呈线性缓慢增长（约500MB/天），符合内存泄漏特征。2. 故障时系统日志确认为OOM Killer触发。3. 通过 gsql 连接后，查询 `select * from dbe_perf.memory_node_detail;` 和 `select contextname, sum(totalsize) from pg_stat_get_context_memory_info() group by contextname order by 2 desc;`，观察到‘CacheMemoryContext’等上下文内存只增不减，确认存在内部泄漏。

### 修复措施

1. 短期措施：协调业务窗口，重启存在内存泄漏的主DN节点，临时释放泄漏累积的内存。2. 长期措施：将监控到的内存上下文增长信息、进程RSS增长曲线以及数据库版本信息提交给华为技术支持，申请修复内存泄漏的补丁版本。3. 加固监控：增加对DN进程RSS的增长率告警，在达到危险阈值前提前介入重启。

**修复操作**:

- 1. 使用 `cm_ctl restart -n dn_6001` 重启泄漏DN。
- 2. 申请并升级至修复了该内存泄漏问题的 GaussDB 6.0 SP1 版本。
- 3. 配置 Prometheus 规则，对 `process_resident_memory_bytes{gaussdb}` 的日增长率超过300MB进行告警。
