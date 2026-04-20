# 分布式集群网络分区导致CN查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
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
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`
  - `cmserver_heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-03** → **OB-039**: CN节点与部分DN节点之间的网络链路中断，导致CN无法通过心跳机制检测到这些DN的存活状态，CM（Cluster Manager）连续收到心跳超时报告。
- **OB-039** → **OB-004**: 由于CM检测到多个DN心跳超时，集群进入降级保护状态，CN节点将无法向这些失联的DN下发查询计划或获取数据分片。应用发起的涉及这些DN的分布式查询会长时间等待或超时，整体响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发大量应用超时告警，用户投诉核心交易查询响应时间从正常的几十毫秒飙升至数秒甚至超时。DBA通过监控大盘观察到CN节点的平均查询响应时间曲线出现断崖式上升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录到其中一个CN节点，使用gsql连接数据库，检查当前活动会话和慢查询。发现大量查询状态为‘active’，但执行时间远超正常。初步怀疑是资源争抢或慢查询导致。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '5 second' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '5 second');"
```

**关键发现**: 发现大量活跃查询的等待事件为‘DN connect’，且持续时间很长。这表明CN在尝试连接DN时遇到了问题。

**考虑的假设**: B1-RC-10, C1-RC-01
**排除的假设**: B1-RC-10 (连接数过高致资源争抢)：检查pg_stat_activity，总连接数远未达到max_connections上限。, C1-RC-01 (大量并发全表扫描)：通过dbe_perf.statement视图未发现突增的全表扫描语句，且CPU使用率正常。

### 根因确认 [T+15m]

DBA转而检查集群状态，使用cm_ctl工具查询集群整体健康度和节点间连接状态。发现CM日志中频繁报告特定DN节点心跳超时。进一步检查网络连通性。

**确认根因**: A4-RC-03
**证据**: 1. 执行 `cm_ctl query -Cvid` 显示，集群状态为‘Degraded’，且节点2和节点3（均为DN角色）的状态为‘Unknown’。
2. 执行 `cm_ctl check -B` 显示，CM与节点2、节点3的心跳连接失败。
3. 在CN节点上执行 `ping` 和 `telnet` 命令测试到节点2、节点3的IP和数据库端口，确认网络不通。
4. 联系网络团队确认，机房交换机在告警时间点附近进行了误操作配置，导致CN网段与部分DN网段之间出现临时性网络隔离。这直接导致了CN与这些DN的连接中断(A4-RC-03)，进而触发CM心跳超时(OB-039)，最终使得所有需要访问这些DN数据的查询响应时间异常升高(OB-004)。

### 修复措施

修复网络分区，恢复CN与所有DN的网络连通性，并观察集群状态恢复正常。

**修复操作**:

- 协调网络团队回退错误的交换机配置，恢复CN与故障DN节点之间的网络路由。
- 网络恢复后，观察CM日志：`tail -f /var/log/cm/cm_server/run.log`，确认心跳恢复。
- 执行 `cm_ctl query -Cvid` 确认所有节点状态恢复为‘Normal’，集群状态恢复为‘Normal’。
- 监控业务查询响应时间曲线，确认已回落至正常水平。
- 建议网络团队建立变更评审机制，避免影响生产数据库网络。
