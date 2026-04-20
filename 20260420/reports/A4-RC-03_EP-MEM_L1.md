# CN节点因网络中断连接DN失败，导致查询堆积触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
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
  - `max_connections` = `1000`
  - `work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-03** → **OB-018**: CN节点与后端DN的连接中断，导致所有发往该DN的查询无法完成，查询状态长期保持为‘active’，在pg_stat_activity视图中堆积。
- **OB-018** → **OB-019**: 大量未完成的查询进程持续占用内存（如work_mem、连接上下文内存），导致CN节点物理内存耗尽，触发Linux OOM Killer强制终止进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示集群中一个CN节点的内存使用率在5分钟内从60%飙升至99%，随后触发OOM Killer，导致部分数据库连接异常断开。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

登录问题CN节点，首先检查系统日志确认OOM事件，然后检查数据库活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-039, OB-040

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session_statistics GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, state, query FROM dbe_perf.session_statistics WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT nodename, node_type, node_port, node_host, nodeis_active FROM pgxc_node;"
```

```sql
ping -c 5 <DN_IP>
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 系统日志确认postgres进程被OOM Killer终止。2. pg_stat_activity显示有超过300个会话状态为‘active’，查询语句多为业务SQL。3. 这些‘active’查询的持续时间都已超过10分钟，远超正常执行时间。4. 通过pgxc_node视图发现一个DN节点状态为‘unknown’。5. 从CN节点ping该DN节点IP，发现网络不通。6. cm_ctl查询显示该DN节点状态异常，心跳超时。

**考虑的假设**: A4-RC-01, A4-RC-03
**排除的假设**: A4-RC-01：CN进程OOM崩溃。虽然表象是OOM，但根因并非CN自身内存泄漏或配置错误，而是外部因素导致的内存耗尽。

### 根因确认 [T+15m]

结合网络排查和集群状态，确认根因是网络设备故障导致CN与其中一个DN节点的网络连接中断。

**确认根因**: A4-RC-03
**证据**: 1. 网络团队确认CN与问题DN之间的交换机端口故障。2. 故障时间点与CN节点上查询开始堆积的时间点完全吻合。3. 所有堆积的‘active’查询均涉及故障DN上的分片数据，导致这些查询在CN端等待DN响应，无法完成也无法释放资源。

### 修复措施

修复网络连接，并重启CN节点以清理残留的僵尸连接。

**修复操作**:

- 协调网络团队修复交换机故障，恢复CN与DN的网络连通性。
- 在业务低峰期，使用cm_ctl restart -n <CN_Node_Name>重启问题CN节点，释放所有异常连接和内存。
- 重启后，监控CN节点内存使用率和活动会话数，确认恢复正常。
