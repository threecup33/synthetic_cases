# CN节点pg_hba.conf配置错误导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_connections` = `2000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-04** → **OB-039**: CN节点的 `pg_hba.conf` 配置错误，错误地限制了来自DN节点的连接，导致CN无法与部分DN建立或维持正常的心跳连接，从而引发心跳超时。
- **OB-039** → **OB-004**: 由于多个DN心跳超时，CN节点无法感知这些DN的实时状态，导致查询计划器无法正确路由或并行执行计划失效。当查询需要访问这些DN上的数据时，CN会反复尝试连接或等待超时，最终表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键业务查询响应时间从平均100ms飙升至10秒以上，部分查询超时失败。用户投诉系统卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录到其中一个CN节点，使用gsql连接数据库，检查当前活跃会话和慢查询。发现大量查询状态为‘active’，但执行时间远超正常。检查系统负载，CPU和内存使用率正常。

**观察到的现象**: OB-004, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat ORDER BY query_start DESC LIMIT 20;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.statement ORDER BY total_elapsed_time DESC LIMIT 10;"
```

```sql
top -n 1 -b | head -20
```

**关键发现**: `dbe_perf.session_stat` 视图显示大量查询长时间处于‘active’状态。`dbe_perf.statement` 视图显示这些查询的总耗时异常高。系统资源（CPU，内存）使用率正常，排除资源瓶颈。

**考虑的假设**: B1-RC-01, B1-RC-02, A4-RC-03
**排除的假设**: B1-RC-01（缺少必要索引）：通过EXPLAIN分析几个典型慢查询，执行计划正常，使用了合适的索引。, B1-RC-02（统计信息滞后）：检查相关表的`pg_stat_all_tables`，`last_analyze`和`last_autoanalyze`时间均为近期，统计信息较新。, A4-RC-03（CN与DN连接中断）：初步检查网络连通性，使用ping和telnet测试CN到DN的IP和端口，显示网络层是通的。

### 根因确认 [T+25m]

深入检查CN与DN的数据库连接状态。使用cm_ctl工具检查集群状态，发现CN日志中频繁出现连接DN失败或超时的记录。进一步检查CN节点的pg_hba.conf配置。

**确认根因**: A4-RC-04
**证据**: 1. 执行 `cm_ctl query -Cvid` 发现部分DN的状态在CN视角下间歇性显示为‘Unknown’。
2. 查看CN的pg_log日志（`tail -f /data/gaussdb/log/pg_log/postgresql-*.log`），发现大量错误信息：`"FATAL: no pg_hba.conf entry for host \"<DN_IP>\", user \"omm\", database \"postgres\", SSL off"`。
3. 检查CN节点的 `/data/gaussdb/data/pg_hba.conf` 文件，发现其中一条规则错误地将DN网段（如 10.10.20.0/24）的访问限制为仅允许特定用户，而未包含集群内部通信所需的用户（如omm），导致CN发往这些DN的心跳和查询连接被拒绝。

### 修复措施

修正CN节点的pg_hba.conf配置，并重载配置使生效。

**修复操作**:

- 备份原配置文件：`cp /data/gaussdb/data/pg_hba.conf /data/gaussdb/data/pg_hba.conf.bak`
- 编辑 `/data/gaussdb/data/pg_hba.conf`，添加或修正允许DN网段使用omm用户连接的规则，例如：`host all omm 10.10.20.0/24 trust`。
- 使用gsql重载配置：`gsql -d postgres -p 25308 -c \"SELECT pg_reload_conf();\"`
- 观察CN日志，确认连接DN的错误信息消失。
- 使用cm_ctl再次查询集群状态，确认所有DN状态恢复正常。
- 通知业务方验证，查询响应时间恢复至正常水平。
