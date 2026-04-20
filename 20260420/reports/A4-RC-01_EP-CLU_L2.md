# 分布式集群CN进程OOM导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `256MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或突发高内存消耗，导致其占用的内存超过操作系统物理内存上限，触发Linux内核的OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer根据其评分算法，选择并强制终止了内存占用最高的CN进程，导致CN进程异常退出。在分布式架构中，CN被视为一个特殊的DN进程，其异常退出被集群管理器（CM）检测为单DN进程异常退出。
- **OB-056** → **OB-041**: 在分布式集群中，CN是协调节点，负责接收客户端请求、生成执行计划并分发到DN。当唯一的CN进程异常退出后，集群管理器（CM）无法立即拉起新的CN，导致客户端无法连接到数据库，集群整体对外表现为不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，提示集群进入不可用状态。通过gsql尝试连接数据库，均返回"connection refused"错误。集群管理界面显示集群状态为"Unavailable"。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到任一节点，使用cm_ctl工具检查集群状态。发现CN节点状态为"Down"，而所有DN节点状态均为"Normal"。检查CN节点的数据库日志（pg_log/），发现进程在某个时间点突然终止，无正常关闭记录。同时检查操作系统日志（/var/log/messages），发现关键信息。

**观察到的现象**: OB-056, OB-019

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h <dn_ip> -p <port> -d postgres -c "select * from pg_stat_activity;"
```

```sql
tail -100 /var/log/messages
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl显示CN节点状态异常。操作系统日志中显示在CN进程终止的时间点，有"Out of memory: Killed process <pid> (gaussdb)"的记录。CN节点的数据库日志在终止前无报错，进程突然消失。

**考虑的假设**: A4-RC-01, A4-RC-03, A4-RC-04
**排除的假设**: A4-RC-03 (CN与DN连接中断)：排除，因为DN节点状态正常，且如果是网络问题，CN进程应仍在运行而非退出。, A4-RC-04 (CN配置参数错误)：排除，因为集群此前运行正常，且配置错误通常在启动阶段就会导致失败，而非运行中突然崩溃。

### 根因确认 [T+15m]

结合操作系统日志中明确的OOM Killer记录和CN进程异常退出的现象，确认根因。进一步分析CN节点在崩溃前的内存使用趋势，发现其内存使用率在崩溃前几分钟内持续快速攀升至接近100%。

**确认根因**: A4-RC-01
**证据**: 1. 操作系统日志(/var/log/messages)明确记录CN进程(gaussdb)被OOM Killer终止。2. 监控历史数据显示CN节点内存使用率在故障前呈直线上升趋势，最终触顶。3. CN进程异常退出(OB-056)的时间点与OOM日志时间点完全吻合。

### 修复措施

首先通过CM手动启动CN进程，恢复集群服务。然后分析导致CN内存激增的原因，发现是某个新上线的分析型查询未设置内存使用限制，且并发执行时，每个查询在CN端为hash join分配了大量work_mem，导致CN进程总内存消耗超出max_process_memory限制，最终被OOM Killer终止。

**修复操作**:

- 使用命令 `cm_ctl start -n <cn_node_name>` 启动CN节点。
- 优化问题查询，增加`/*+ nestloop*/`提示或改写SQL避免在CN端进行大hash join。
- 临时调低`work_mem`参数，并考虑为特定业务用户设置`memory_limit`。
- 加强监控，对CN进程内存使用率设置预警阈值。
