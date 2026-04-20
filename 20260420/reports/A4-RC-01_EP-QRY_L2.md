# 分布式集群CN节点OOM崩溃导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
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
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或并发大查询消耗内存超过节点物理内存上限，触发Linux内核OOM Killer机制，强制终止进程以释放内存。
- **OB-019** → **OB-056**: OOM Killer选择并终止了CN进程，导致CN节点上的数据库服务进程异常退出，表现为单个CN节点进程消失。
- **OB-056** → **OB-004**: 在分布式架构中，客户端连接通常通过CN节点路由。当某个CN进程崩溃后，连接到该CN的客户端查询请求会失败或重连到其他CN，导致部分查询响应时间急剧升高，同时其他存活的CN节点负载突增，整体查询响应时间出现异常。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，业务应用大量查询超时，应用侧日志显示数据库查询响应时间（P99）从正常的200ms飙升至10秒以上。通过gsql连接数据库执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查集群整体状态和负载。使用cm_ctl查询集群状态，发现一个CN节点状态异常。登录该异常CN节点，检查数据库进程和系统资源。

**观察到的现象**: OB-056, OB-019

**执行的命令**:

```sql
cm_ctl query
```

```sql
gsql -p 25308 -d postgres -c "SELECT node_name, node_type, node_host, status FROM pgxc_node;"
```

```sql
ps aux | grep gaussdb | grep -v grep
```

```sql
dmesg | tail -50
```

```sql
free -h
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) FROM dbe_perf.session_stat;"
```

**关键发现**: 1. cm_ctl query显示集群中一个CN节点（cn_5002）状态为'Down'。2. 在cn_5002节点上，未找到gaussdb主进程。3. 系统dmesg日志中发现有'Out of memory: Killed process xxx (gaussdb)'的记录。4. 系统剩余内存充足，但OOM记录表明之前发生了内存耗尽。5. 其他存活的CN节点上，session_stat显示连接数比平时高出约30%。

**考虑的假设**: A4-RC-03, A4-RC-04, A4-RC-01
**排除的假设**: A4-RC-03 (CN与DN连接中断)：排除，因为cm_ctl显示是CN进程本身状态异常，而非网络分区或连接问题。, A4-RC-04 (CN配置参数错误)：排除，因为该CN节点此前运行正常，近期无配置变更，且OOM日志直接指向内存问题。

### 根因确认 [T+15m]

进一步分析OOM发生前的内存使用情况和可能触发OOM的查询。检查系统日志和数据库慢日志。

**确认根因**: A4-RC-01
**证据**: 1. 检查/var/log/messages和数据库pg_log，发现在OOM发生前，有多个并发执行的大型分析查询，涉及多张大表的哈希连接和排序。2. 查询dbe_perf.statement_history（如果开启）或结合应用日志，确认这些查询的work_mem估计需求远超配置的64MB，导致大量临时文件生成（temp files），但更重要的是进程的私有内存（用于执行器状态、元组存储等）持续累积。3. 结合max_process_memory配置（32GB）和节点物理内存（64GB），分析认为在高并发复杂查询场景下，CN进程的总内存消耗（shared_buffers + 各会话私有内存）超过了max_process_memory限制或物理内存，触发了OOM Killer。根本原因是应用负载模式变化，导致CN进程内存需求突增超出限制。

### 修复措施

重启崩溃的CN节点，并采取优化措施防止复发。

**修复操作**:

- 使用cm_ctl start -n cn_5002 重启故障CN节点。
- 监控重启后CN节点内存使用情况，确认恢复正常。
- 与应用团队沟通，优化引发内存激增的查询，例如增加索引避免全表扫描和哈希连接，或分批处理数据。
- 评估并适当调整CN节点的max_process_memory参数（需综合考虑物理内存和其他进程需求）。
- 考虑启用资源管理（resource pool）对复杂查询进行并发度和内存限制。
