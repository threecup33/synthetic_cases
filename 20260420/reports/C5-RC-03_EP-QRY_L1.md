# 业务查询返回超大结果集导致网络拥塞，引发应用普遍超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用执行了未带WHERE条件的SELECT * FROM large_table查询，导致数据库需要通过网络向客户端传输数百万行数据，瞬间占用了主CN与客户端网络链路的绝大部分带宽。
- **OB-032** → **OB-004**: 网络带宽被超大结果集传输占满，导致其他正常业务查询的网络包（包括查询请求和返回结果）在网卡队列中排队等待，显著增加了查询的网络往返时间（RTT），表现为整体查询响应时间升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示多个业务应用的数据库查询响应时间（P99）从平时的50ms左右飙升至5秒以上，大量应用日志报出数据库查询超时错误，用户投诉页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主CN节点，检查数据库负载和活跃会话。使用gsql连接后，查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，但CPU和IO等待并不高。进一步检查网络层面指标。

**观察到的现象**: OB-018, OB-032

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datid, pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
top -n 1 -b | head -20
```

```sql
sar -n DEV 1 3
```

**关键发现**: dbe_perf.session_stat显示有数个会话正在执行类似 `SELECT * FROM user_behavior_log` 的查询，该表有数千万行数据。`sar`命令显示主CN节点的eth0网卡出口带宽利用率持续在95%以上，接近1Gbps的物理上限，而入口流量很低。

**考虑的假设**: C1-RC-01, C4-RC-01, C5-RC-03
**排除的假设**: C1-RC-01 (大量并发全表扫描): 排除，因为top显示数据库进程CPU使用率合计约30%，未达到瓶颈。, C4-RC-01 (磁盘I/O时延高): 排除，使用iostat检查磁盘util和await均在正常范围，且问题表现为网络相关。

### 根因确认 [T+15m]

结合网络带宽打满和活跃会话中的全表扫描语句，定位到根本原因。为了确认数据量，进一步查询了目标表的大小和会话实际传输状态。

**确认根因**: C5-RC-03
**证据**: 1. 执行 `SELECT pg_size_pretty(pg_total_relation_size('user_behavior_log'));` 显示该表总大小约为120GB。
2. 在问题会话上执行 `SELECT pg_stat_get_activity_send_count(pid) FROM pg_stat_activity WHERE query LIKE '%user_behavior_log%';` （模拟，实际可能用其他视图），观察到发送计数持续快速增加。
3. 与应用团队确认，确实有一个新上线的数据导出功能误将生产环境全表查询当成了测试，且未设置分页或行数限制。网络带宽在该功能执行时开始饱和，与其时间点完全吻合。

### 修复措施

立即终止导致问题的会话，优化问题查询，并建立防护措施。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止几个正在执行 `SELECT * FROM user_behavior_log` 的会话。
- 观察网络带宽使用率在会话终止后迅速下降至正常水平（~10%），应用查询响应时间随之恢复正常。
- 与开发团队协作，修复数据导出功能，强制增加WHERE条件时间范围限制和LIMIT子句。
- 在数据库层面，考虑对特定用户或应用设置 `statement_timeout` 或 `max_result_size`（如果版本支持）进行防护。
