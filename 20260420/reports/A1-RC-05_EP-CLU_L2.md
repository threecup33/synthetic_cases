# 分布式GaussDB集群因DN进程内存泄漏触发OOM导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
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
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-05** → **OB-019**: DN进程因代码缺陷或资源管理不当，导致其私有内存（如会话内存、排序/哈希内存）在操作后未完全释放，内存使用量随时间推移持续线性增长，最终耗尽节点物理内存，触发操作系统OOM Killer。
- **OB-019** → **OB-056**: OOM Killer根据其策略（如基于oom_score）选择并强制终止了内存占用最高的GaussDB DN主进程（gaussdb），导致该DN进程非正常退出。
- **OB-056** → **OB-041**: 在分布式部署（一主两备）中，一个DN异常退出后，CM（Cluster Manager）尝试启动备DN接管。但由于内存泄漏问题可能同样存在于备DN进程，或主DN崩溃导致部分状态异常，备DN启动失败或立即再次因OOM被杀死。当多数派（2个及以上）DN在短时间内连续异常退出或无法提供服务时，集群无法达成多数派共识，CM宣告集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过CM管理界面和gsql连接均确认集群状态为不可用（Unavailable），所有业务连接被拒绝。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl查询集群状态，发现两个DN状态为Down。检查操作系统日志（/var/log/messages）发现关键线索。

**观察到的现象**: OB-056

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /var/log/messages | grep -E "gaussdb|oom"
```

```sql
gsql -p 25308 postgres -c "SELECT * FROM pg_stat_get_thread();"
```

**关键发现**: cm_ctl显示DN1和DN2状态为Down，DN3为Primary但很快也变为Down。系统日志显示在告警时间点附近，有多次'Out of memory: Killed process XXXX (gaussdb)'记录，对应不同的DN进程PID。尝试连接存活的CN节点查询线程状态失败。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-05
**排除的假设**: A1-RC-01 (DN工作负载内存突增超出上限)：检查了告警前业务监控，未发现查询并发或数据量有突发尖峰。, A1-RC-02 (网络分区致多数派DN失联)：通过cm_ctl query -Cvd查看CM节点间网络状态正常，且DN进程是被OOM Killer杀死，并非网络断开。

### 根因确认 [T+25m]

DBA聚焦于OOM Killer触发的根本原因。由于是多个DN进程先后被杀死，怀疑是共性的内存问题。检查了DN进程崩溃前的内存使用趋势和数据库内部内存上下文。

**执行的命令**:

```sql
grep -A5 -B5 'Killed process.*gaussdb' /var/log/messages | head -30
```

```sql
分析监控历史：查看过去24小时各DN节点的内存使用率（非shared_buffers）趋势图
```

```sql
在尝试重启一个DN后，通过gsql连接并查询：SELECT * FROM dbe_perf.memory_node_detail ORDER BY totalsize DESC LIMIT 10;
```

**确认根因**: A1-RC-05
**证据**: 1. 监控历史显示，三个DN节点的‘进程其他内存’（即物理内存减去shared_buffers和OS cache的部分）在过去12小时内均呈现稳定、缓慢的线性增长趋势，直至触达节点物理内存上限，与突发负载导致的内存骤增模式不符。2. 在临时重启一个DN并模拟业务负载后，通过dbe_perf.memory_node_detail观察到名为‘SessionContext’或‘ExecutorState’的内存上下文（memory context）的大小在相同业务操作下持续增长，且在执行完操作后并未回落到基线，表明存在内存泄漏。结合OOM日志，确认是DN进程内部内存泄漏累积，最终被操作系统终止。

### 修复措施

确定为数据库软件潜在缺陷导致的内存泄漏。采取临时规避和长期解决措施。

**修复操作**:

- 1. 紧急重启整个集群，暂时恢复服务。重启后DN进程内存从零开始累积，为排查和修复争取时间。
- 2. 联系华为技术支持，提供相关日志（/var/log/messages, pg_log/dn_*/postgresql-*.log）及内存上下文监控截图，申请针对该内存泄漏问题的补丁或修复版本。
- 3. 在补丁发布前，加强监控，对DN进程的‘其他内存’使用率设置更严格的预警阈值（如超过70%），并制定计划性重启预案。
