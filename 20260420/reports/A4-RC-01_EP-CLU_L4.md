# 分布式GaussDB集群因CN进程OOM及连接风暴导致不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-CLU_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `max_connections` = `5000`
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `thread_pool_attr` = `'16, 65535'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **B1-RC-10** → **OB-019**: 应用端连接池配置错误，瞬间创建大量连接，每个连接消耗内存，导致CN节点总内存需求超出物理内存上限，触发操作系统OOM Killer。
- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或work_mem配置不当，在执行复杂查询时内存使用失控，持续增长直至耗尽系统内存，触发OOM Killer。
- **OB-019** → **OB-056**: OOM Killer根据策略选择并终止了内存消耗最大的CN进程，导致该CN进程异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现CN进程消失，判断该CN节点下线。
- **OB-040** → **OB-044**: 在分布式架构中，CN是协调节点，其下线触发了该CN所在分区的选主流程，试图从备CN中选出新的主CN。
- **OB-044** → **OB-045**: 由于备CN节点资源紧张或网络问题，选主流程超时或失败，导致该分区在一段时间内没有可用的主CN，进入无主状态。
- **OB-045** → **OB-042**: 无主状态意味着没有CN可以接受和处理客户端连接请求，因此所有新的客户端连接尝试都会被拒绝。
- **OB-042** → **OB-041**: 客户端连接被拒绝，导致业务完全中断，从集群外部视角看，集群已进入不可用状态。

## 误导假设

### 假设 1: A4-RC-02 — CN磁盘满致WAL写入失败

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 通过 `df -h` 检查CN节点磁盘使用率，发现数据盘和WAL盘使用率分别为65%和70%，未达到告警阈值（如85%）。检查 `pg_log/` 近期日志，未发现 'could not write to log file' 或 'disk full' 等WAL写入失败的错误。排除了磁盘满导致CN进程崩溃的可能性。

### 假设 2: A4-RC-03 — CN与DN连接中断

- 支持该假设的 OB: OB-039, OB-040
- 排除证据: 使用 `cm_ctl query -Cvid` 检查集群状态，发现故障CN节点对应的DN节点状态均为 'Normal'，且心跳正常。查询故障前 `dbe_perf.session_history` 或 `pg_log`，未发现大量 'connection to DN lost' 或 'timeout' 相关错误。同时，其他CN节点可以正常连接DN，排除了网络分区或DN集体故障导致CN连接中断的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为 'Unavailable'。业务侧反馈所有应用无法连接到数据库，连接超时。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录运维平台，首先检查集群整体状态。使用 `cm_ctl query` 查看集群概览，发现一个CN节点状态为 'Down'，其所在分区的状态为 'No primary'。尝试通过gsql连接该CN的IP和端口，连接被拒绝。检查其他CN节点，发现连接正常但业务负载极高。

**观察到的现象**: OB-045, OB-042, OB-016

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -h <down_cn_ip> -p 25308 -d postgres -U omm -W '*****'
```

```sql
top -c -u omm
```

**关键发现**: CN节点 `cn1` 状态为Down，其所在分区无主节点。直接连接 `cn1` 失败。其他存活CN节点CPU和内存使用率均很高。

**考虑的假设**: A4-RC-02, A4-RC-03
**排除的假设**: A4-RC-02 (通过磁盘空间检查排除), A4-RC-03 (通过DN状态和网络连通性检查排除)

### 根因确认 [T+25m]

登录故障CN节点 `cn1` 的宿主机。首先检查系统日志 `/var/log/messages`，发现关键信息：`'oom-killer: gaussdb process invoked oom-killer'` 和 `'Killed process <pid> (gaussdb)'`。确认OOM Killer杀死了CN进程。进一步分析，通过 `dbe_perf.session_history` 和 `pg_log` 回溯故障前瞬间，发现两个关键现象：1) 应用日志显示在故障前有批量任务启动，瞬间建立了上千个新连接；2) 同时有一个后台分析报表SQL正在执行，该SQL涉及大表关联和排序，历史执行时曾消耗大量内存。结合 `gs_ctl query -D $GAUSSDATA` 查看进程退出码和 `dmesg` 中的内存分配失败记录，最终确认根因。

**执行的命令**:

```sql
grep -i oom /var/log/messages
```

```sql
tail -n 500 $GAUSSLOG/pg_log/postgresql-*.log | grep -E '(FATAL|ERROR).*memory'
```

```sql
gs_ctl query -D /gaussdb/data/dn1
```

```sql
dmesg | tail -50
```

**确认根因**: A4-RC-01, B1-RC-10
**证据**: 1) 系统日志明确记录OOM Killer杀死了gaussdb进程 (OB-019)。2) 应用日志和数据库会话历史显示故障前连接数暴增，远超正常水平。3) pg_log中在OOM前有该复杂查询申请大量work_mem的日志。4) 结合两个根因：连接风暴(B1-RC-10)消耗了大量基础内存，复杂查询(A4-RC-01)进一步榨干剩余内存，共同导致内存耗尽触发OOM。

### 修复措施

1. 紧急重启故障CN节点 `cn1`：`cm_ctl start -n cn1`。2. 重启后，集群选主成功，状态恢复。3. 与业务侧确认，临时调整应用连接池配置，限制最大连接数，并错峰执行批量任务。4. 对消耗内存大的报表SQL进行优化，增加索引，并考虑分批查询。5. 长期层面，评估并调整CN节点的物理内存规格，并设置数据库参数 `max_process_memory` 和 `work_mem` 进行更严格的限制，防止单个查询耗尽内存。

**修复操作**:

- cm_ctl start -n cn1
- 优化应用连接池配置
- 为报表SQL增加索引并改写
- 调整数据库内存相关参数
