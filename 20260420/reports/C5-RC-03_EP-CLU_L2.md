# 分布式集群因超大结果集查询耗尽网络带宽导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `wal_sender_timeout` = `60s`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用发起一个未带WHERE条件的全表查询，导致数据库需要通过网络向客户端传输TB级别的结果集，瞬间占满CN与客户端之间、以及CN与DN之间的网络带宽。
- **OB-032** → **OB-039**: CN与DN之间的网络带宽被超大结果集传输完全占用，导致集群管理器（CM）与各DN之间的心跳包无法在规定时间内送达或收到响应，触发心跳超时告警。
- **OB-039** → **OB-041**: 集群管理器（CM）检测到超过半数的DN心跳超时，根据多数派原则，判定集群无法维持正常服务，主动将集群状态置为不可用（Unavailable），拒绝所有新的读写请求。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发集群状态告警，显示集群状态从“Normal”变为“Unavailable”。通过gsql连接任意CN节点均失败，提示“FATAL: The cluster is unavailable.”。业务应用报告所有数据库连接中断。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到集群管理节点，使用cm_ctl工具检查集群状态。发现CM日志中频繁出现DN心跳超时的记录。初步怀疑是网络或DN节点故障。

**观察到的现象**: OB-039, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/cm/cm_server.log
```

**关键发现**: cm_ctl query显示集群状态为“Unavailable”。CM日志显示，在告警时间点前后，多个DN（dn_6001, dn_6002, dn_6003）的心跳连续超时，触发了多数派故障判定。

**考虑的假设**: A1-RC-02, A1-RC-03
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：通过SSH登录各DN节点物理机，网络连通性测试（ping）正常，排除底层网络分区。, A1-RC-03 (存储介质硬件故障)：检查各DN节点磁盘SMART信息及dmesg日志，未发现硬件错误告警。

### 根因确认 [T+15m]

排除硬件和基础网络问题后，怀疑是网络拥塞。检查集群网络交换机监控和节点网络接口统计。同时，在仍可登录的一个CN节点上，查询故障时间点附近的活跃会话历史。

**执行的命令**:

```sql
ifconfig eth0 | grep "RX packets"
```

```sql
gsql -d postgres -c "SELECT query_start, state_change, query FROM dbe_perf.session_history WHERE state='active' AND query_start < now() - interval '5 minutes' ORDER BY query_start DESC LIMIT 10;"
```

**确认根因**: C5-RC-03
**证据**: 1. 网络接口统计显示，在故障时段，CN节点的eth0网卡接收字节数（RX bytes）增长平缓，但发送字节数（TX bytes）出现爆炸式增长，远超正常水平，表明有大量数据从CN向外发送。2. 从session_history中，发现一条在故障发生前瞬间开始的、来自特定业务应用的查询：“SELECT * FROM huge_report_table;”。该表是一个事实表，数据量超过1TB。3. 结合网络发送暴增和该全表扫描查询，确认根因为业务查询返回超大结果集，瞬间占满CN出口带宽，进而阻塞了CM与DN之间的心跳通信。

### 修复措施

1. 紧急措施：通过CM强制停止（kill）该CN节点上执行超大查询的客户端会话进程。2. 根本解决：联系业务方，优化查询逻辑，必须为大数据量查询添加有效的WHERE条件、分页（LIMIT/OFFSET）或使用游标分批获取。3. 预防措施：在数据库层面设置`statement_mem`或`max_query_size`限制，或在应用与数据库之间部署查询审计与拦截中间件，防止类似查询再次执行。

**修复操作**:

- 使用cm_ctl或操作系统命令终止肇事查询会话。
- 集群网络带宽恢复后，CM自动检测到DN心跳恢复，集群状态自动恢复为“Normal”。
- 与开发团队评审并优化报表查询SQL。
- 评估并设置数据库级查询资源限制参数。
