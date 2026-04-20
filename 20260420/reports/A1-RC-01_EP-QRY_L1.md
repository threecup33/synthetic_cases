# 分布式集群中因复杂查询内存消耗过大导致DN进程OOM，引发查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-01 — DN工作负载内存突增超出上限 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `work_mem` = `256MB`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-01 | RC | DN工作负载内存突增超出上限 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-01** → **OB-056**: 业务高峰期执行一个未经优化的复杂报表查询，该查询涉及大表关联和聚合，并发执行时消耗的 work_mem 等动态内存总量超过了操作系统分配给该 DN 进程的物理内存上限，触发 OOM Killer 强制终止了 DN 主进程。
- **OB-056** → **OB-004**: DN 进程异常退出导致该数据分片不可用。对于分布式查询，协调节点（CN）在等待该 DN 的查询结果时超时，整体查询失败或部分数据缺失导致重试，最终表现为应用端查询响应时间异常升高或超时。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，核心报表页面加载缓慢。DBA 通过监控大盘发现，集群整体查询平均响应时间（P99）从平时的 200ms 飙升至 15s 以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA 首先登录到协调节点（CN），检查当前活跃会话和慢查询。发现大量查询状态为 'active'，但执行时间远超正常范围。进一步检查集群状态，发现有一个 DN 节点状态异常。

**观察到的现象**: OB-005, OB-056

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - query_start > interval '10 seconds';"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -c "SELECT node_name, node_type, status FROM pgxc_node;"
```

**关键发现**: 1. CN 上存在大量运行超过10秒的活跃查询，其等待事件多为 'CN wait for response from DNs'。2. 集群管理工具 cm_ctl 显示，其中一个 DN（dn_6002）的状态为 'Down'，而非 'Normal'。3. 系统视图 pgxc_node 确认该 DN 状态为 'down'。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-01
**排除的假设**: A1-RC-02 (网络分区)：通过 ping 和 ssh 测试，该异常 DN 节点的网络连通性正常，且同机柜其他 DN 节点状态正常，排除网络分区。, A1-RC-03 (存储硬件故障)：检查该 DN 节点操作系统日志（/var/log/messages）和磁盘 SMART 状态，未发现硬件错误告警。

### 根因确认 [T+20m]

DBA 登录到故障 DN 节点主机，检查 GaussDB 日志和系统资源历史记录。

**执行的命令**:

```sql
tail -n 100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

```sql
grep -i 'killed' /var/log/messages
```

```sql
free -h
```

```sql
sar -r 1 10
```

**确认根因**: A1-RC-01
**证据**: 1. 在 DN 的 pg_log 中，发现进程终止前的最后一条日志包含大量内存分配相关的警告。紧接着，日志显示 'terminating connection because of crash of another server process' 和 'database system is shut down'。2. 操作系统日志 /var/log/messages 中，在对应时间点有内核日志：'Out of memory: Killed process 12345 (gaussdb)'。3. 结合业务时间点分析，正是在一个定时运行的复杂报表任务开始后，系统内存使用率急剧上升，最终触发 OOM Killer。该报表查询涉及多张大表的哈希连接和排序，在并发执行时，多个会话的 work_mem 等动态内存需求总和超出了 max_process_memory 的限制。

### 修复措施

1. 紧急重启故障 DN 节点，恢复数据分片服务。2. 优化问题查询，增加索引避免全表扫描和哈希连接，减少单次查询内存占用。3. 调整数据库参数，对特定业务用户会话临时设置更低的 work_mem。4. 建立查询审核机制，对复杂查询进行上线前性能评估。

**修复操作**:

- cm_ctl start -n dn_6002
- 在业务低峰期，为报表查询涉及的表创建合适的复合索引。
- gsql -d postgres -c "ALTER ROLE report_user SET work_mem='64MB';"
- 将问题查询加入慢查询监控清单，并通知开发团队进行重构。
