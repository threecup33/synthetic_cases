# 分布式GaussDB因DN内存泄漏触发OOM，导致集群降级与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-05 — DN进程内存泄漏累积 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-05** → **OB-022**: DN进程因代码缺陷或第三方库问题，在处理特定查询后未释放分配的内存，导致进程的‘other’内存（非shared_buffers、work_mem等）持续累积增长。
- **OB-022** → **OB-019**: DN进程内存泄漏导致其RSS（常驻内存集）持续增长，最终超过操作系统为进程或cgroup设置的内存限制，触发Linux OOM Killer机制。
- **OB-019** → **OB-056**: OOM Killer强制终止了发生内存泄漏的DN主进程，导致该DN实例异常退出，进程消失。
- **OB-056** → **OB-040**: 集群管理器（CM）通过定期心跳检测发现该DN进程已不存在，连续多次心跳超时后，CM将该DN标记为下线状态。
- **OB-040** → **OB-004**: 在分布式架构中，一个DN下线导致数据分片不可用。CN节点在执行涉及该分片的查询时，会因无法连接到对应DN而报错或长时间等待重连，从应用视角看就是查询响应时间异常升高或失败。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-022, OB-019
- 排除证据: 通过查询 dbe_perf.session_memory 和 dbe_perf.session_memory_detail 视图，发现内存占用最高的会话并非在执行复杂查询（如大表Hash Join、排序等），其‘used memory’并不高，但进程总RSS却持续增长。同时，检查 pg_stat_activity 发现活跃会话数和查询复杂度在故障前保持平稳，未出现突增的业务负载。这排除了因业务负载突增导致的工作内存（work_mem）等动态内存短期暴涨，指向了进程自身的内存管理问题（泄漏）。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统告警，显示核心交易接口平均响应时间从50ms飙升至5秒以上，失败率超过30%。DBA接到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录CN节点，使用gsql检查当前活动会话和集群状态。发现部分查询卡在‘running’状态。检查CM状态时发现异常。

**观察到的现象**: OB-005, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND duration > interval '10 second';"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

**关键发现**: 1. 多个查询状态为‘active’，但等待事件为‘coordinator transaction’。2. cm_ctl查询显示，集群中一个DN（dn_6002）状态为‘Down’。3. pgxc_node视图中该DN状态为‘d’。

**考虑的假设**: A1-RC-01, A1-RC-05, A1-RC-03
**排除的假设**: A1-RC-03: 通过检查该DN所在主机的dmesg和磁盘SMART信息，未发现硬件I/O错误或坏块报告。

### 根因确认 [T+25m]

DBA登录故障DN所在主机，检查操作系统日志和数据库日志，定位进程退出原因。

**执行的命令**:

```sql
ssh dn_host "sudo tail -100 /var/log/messages"
```

```sql
ssh dn_host "sudo grep -A 5 -B 5 'gaussdb' /var/log/messages | tail -50"
```

```sql
ssh dn_host "cat /gaussdb/data/dn_6002/pg_log/postgresql-*.log | grep -E '(FATAL|ERROR|terminating)' | tail -20"
```

```sql
ssh dn_host "ps aux | grep gaussdb"
```

**确认根因**: A1-RC-05
**证据**: 1. 操作系统/var/log/messages显示在故障时间点有日志‘Out of memory: Killed process [gaussdb pid]’。确认OOM Killer触发。2. 数据库日志中无数据文件损坏或事务回滚相关的FATAL错误。3. 结合之前排除A1-RC-01的证据（无高负载会话），以及监控历史显示该DN进程RSS在过去24小时内呈缓慢但稳定的线性增长（从~10GB增长至~30GB，直至触发32GB的max_process_memory限制），最终确认为DN进程内存泄漏。

### 修复措施

1. 紧急重启故障DN以恢复服务。2. 长期措施：收集core dump和内存快照，联系研发分析泄漏点；在修复前，为该DN主机设置更激进的内存监控和自动重启策略。

**修复操作**:

- cm_ctl start -n dn_6002
- 监控确认DN状态恢复为‘Normal’，集群恢复完整服务能力。
- 调整主机监控，对GaussDB进程RSS设置阈值告警（如达到max_process_memory的85%）。
