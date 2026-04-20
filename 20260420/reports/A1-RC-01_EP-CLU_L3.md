# 分布式GaussDB集群因DN内存突增触发OOM导致选主失败进入不可用状态

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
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
  - `max_process_memory` = `32GB`
  - `work_mem` = `64MB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-01** → **OB-019**: 业务高峰期并发执行多个包含超大结果集排序和Hash Join的复杂报表查询，导致DN进程的工作内存（work_mem）需求急剧增加，总和远超节点物理内存，触发操作系统OOM Killer。
- **OB-019** → **OB-056**: OOM Killer根据策略（oom_score）选择了内存占用最高的GaussDB DN主进程（gaussdb）进行强制终止（kill -9），导致该DN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM Agent）通过心跳机制检测到该DN进程已消失，无法响应心跳请求，连续超时后，CM判定该DN节点下线，并更新集群状态。
- **OB-040** → **OB-044**: 在分布式部署（一主两备）中，主DN异常退出触发了自动故障切换（Failover）。CM尝试在剩余的备DN中启动选主流程以选举新的主DN。
- **OB-044** → **OB-041**: 由于剩余的两个备DN在故障前也承受了高负载，其中一个备DN因资源紧张导致WAL回放缓慢，同步状态落后，不符合快速接管条件；另一个备DN的健康检查因短暂I/O延迟未通过。CM的选主流程因没有符合条件的候选节点而启动后无法完成，导致集群在超过故障切换超时时间后，进入不可用状态。

## 误导假设

### 假设 1: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-040, OB-044
- 排除证据: DBA通过 `cm_ctl query -Cvid` 检查集群视图，发现所有节点的CM Agent进程状态均为“Normal”，且能查询到一致的集群拓扑。通过 `ping` 和 `ssh` 命令测试节点间网络连通性，均正常。进一步查询 `pg_stat_replication` 视图，在主DN崩溃前的瞬间，两个备库的 `sent_lsn` 和 `write_lsn` 均正常推进，无网络中断迹象。这些证据排除了网络分区导致多数派DN失联的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警，显示生产GaussDB集群状态为“不可用（Unavailable）”。业务应用大量报错“连接被拒绝”或“连接超时”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录运维平台，首先检查集群整体状态。使用cm_ctl查询集群状态，发现集群处于Degrade（降级）后的Stop状态，无主DN。检查系统日志发现OOM Killer记录。初步怀疑是网络问题导致选主失败。

**观察到的现象**: OB-040, OB-044, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl query
```

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
ping -c 3 <备DN1_IP>
```

```sql
ping -c 3 <备DN2_IP>
```

```sql
gsql -p <port> -d postgres -c "SELECT * FROM pg_stat_replication;"  # 在主DN遗留的日志中查找
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为“Unavailable”，DN1角色为“Unknown”，DN2和DN3角色为“Standby”。2. 系统日志 `/var/log/messages` 中发现约在告警前1分钟，有记录 `"Out of memory: Killed process <pid> (gaussdb)"`。3. 节点间网络连通性测试正常。4. 从故障前备份的监控数据中查得，主DN的 `pg_stat_replication` 在故障瞬间显示两个备库连接正常。

**考虑的假设**: A1-RC-02, A1-RC-01
**排除的假设**: A1-RC-02 (证据见上方refutation_evidence)

### 根因确认 [T+25m]

聚焦于OOM事件，深入分析故障时间点前后的数据库负载和内存使用情况。

**确认根因**: A1-RC-01
**证据**: 1. 查询历史监控，发现故障时间点前后，DN1节点的内存使用率从70%在2分钟内飙升至95%以上，随后出现OOM记录。2. 分析 `dbe_perf.statement_history` 或慢日志，发现同一时间段有多个来自报表系统的复杂查询并发执行，这些查询涉及多张大表的关联和排序（`ORDER BY`, `GROUP BY`）。3. 计算这些查询的理论内存消耗：每个查询可能申请多个 `work_mem` 用于排序和Hash，并发数（假设10个）* 每个查询可能的工作集（假设2个work_mem）* `work_mem`(64MB) ≈ 1.28GB，这还不包括共享内存和会话其他开销。在已有较高基线内存使用的背景下，这直接导致了内存耗尽。4. 备DN资源紧张的证据：检查备DN日志，在故障切换期间有 `"WAL receiver process"` 延迟警告和 `"health check timeout"` 记录，说明其因负载也处于亚健康状态，无法成功接管。

### 修复措施

首先手动恢复集群，然后优化配置防止复发。

**修复操作**:

- 1. 使用 `cm_ctl start` 尝试启动集群。因选主失败，改为手动指定一个状态较好的备DN（DN2）提升为主库：`gs_ctl failover -D <DN2_data_dir>`，然后通过CM重新加载配置。
- 2. 集群恢复后，立即对报表类查询进行限流，并优化其SQL，增加有效索引以避免全表扫描和大量排序。
- 3. 调整数据库内存参数：适当降低 `work_mem`（如从64MB调至32MB），并设置会话级 `work_mem` 覆盖。同时，评估并调整 `max_process_memory` 的上限，确保为操作系统预留足够内存。
- 4. 设置基于 `dbe_perf.session_memory` 的监控告警，对单个DN进程内存使用率设置阈值（如85%）。
- 5. 优化备DN硬件资源配置，确保其有充足能力在故障时接管。
