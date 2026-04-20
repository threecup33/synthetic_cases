# 分布式集群CN节点因内存泄漏触发OOM导致服务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-01** → **OB-020**: CN进程因内存泄漏或超大查询消耗内存超过物理内存上限，导致操作系统开始将内存页交换（swap out）到磁盘，swap使用率持续上升。
- **OB-020** → **OB-019**: swap使用率持续上升导致系统可用内存耗尽，触发Linux内核OOM Killer机制，选择并强制终止消耗内存最多的进程（即CN进程），以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出内存告警，显示集群中一个CN节点的swap使用率在5分钟内从5%飙升至95%，随后该节点上的所有数据库连接被拒绝，应用报错“无法连接到数据库”。

**观察到的现象**: OB-019, OB-042

### 排查过程 [T+5m]

DBA首先通过集群管理工具检查集群状态，发现一个CN节点状态异常。随后登录问题节点操作系统，检查系统日志和数据库日志。

**观察到的现象**: OB-019, OB-020, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -f /var/log/messages
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE node_name = 'cn_001';"
```

**关键发现**: 1. `cm_ctl query` 显示节点 `cn_001` 状态为 `Unknown`。2. 系统日志 `/var/log/messages` 中发现记录：`Out of memory: Killed process 12345 (gaussdb) ...`。3. 尝试连接该CN节点的gsql失败。4. 在问题发生前，监控显示该CN节点的内存使用率缓慢但持续增长，最终触发了OOM。

**考虑的假设**: A4-RC-03, A4-RC-01
**排除的假设**: A4-RC-03 (CN与DN连接中断)：通过检查其他正常CN节点与DN的连接状态，以及问题节点网络配置，排除了网络中断导致CN异常的可能性。

### 根因确认 [T+15m]

结合系统日志和数据库内存监控历史数据，确认根因为CN进程内存耗尽被OOM Killer终止。进一步分析内存增长原因。

**确认根因**: A4-RC-01
**证据**: 1. 系统日志明确记录gaussdb进程因OOM被杀死。2. 调取该CN节点历史性能数据，显示其`session_stat`视图中的`process_memory`字段在崩溃前数小时内持续线性增长，远超其`max_process_memory`配置的32GB，最终达到约48GB。3. 检查同期业务，发现有一个分析型应用在该CN节点上执行了多个未优化的大表关联查询，且连接未正常关闭，疑似存在连接级内存泄漏或查询未释放大内存工作集。

### 修复措施

重启CN进程恢复服务，并优化应用查询与连接管理。

**修复操作**:

- 使用 `cm_ctl start -n cn_001` 命令重启故障CN节点。
- 重启后集群状态恢复正常。
- 与开发团队协作，优化问题查询，增加`work_mem`的会话级设置，并确保查询完成后及时提交/回滚以释放资源。
- 在数据库层面设置会话级`memory_limit`，并加强监控对CN节点`dbe_perf.session_memory`视图的跟踪。
