# 分布式集群因单DN网络中断导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-03 — 少数派DN网络中断 |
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
| A2-RC-03 | RC | 少数派DN网络中断 | root_cause |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-03** → **OB-043**: 分布式集群中，一个数据节点（DN）因网络中断与集群管理节点（CM）及其他DN失联，CM检测到该DN下线，但集群多数派DN仍存活，因此集群进入降级运行状态，部分数据分片不可用。
- **OB-043** → **OB-004**: 集群降级后，所有涉及故障DN上数据分片的查询，协调节点（CN）无法从该DN获取数据，查询会因等待超时或重试而失败或响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统触发大量数据库查询超时告警，用户投诉核心业务页面加载缓慢。DBA登录监控平台，发现平均查询响应时间（P95）从正常的50ms飙升至5s以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接到任一CN节点，检查当前活跃会话和慢查询。发现大量查询状态为‘active’，但执行时间远超正常范围。进一步检查集群状态。

**观察到的现象**: OB-004, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, pid, usename, application_name, client_addr, state, query_start, now()-query_start as duration, query FROM pg_stat_activity WHERE state='active' AND now()-query_start > interval '2 seconds' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, build_info FROM pgxc_node;"
```

```sql
cm_ctl query -Cvd
```

**关键发现**: 1. 慢查询涉及多个业务表。2. pgxc_node视图显示一个DN（dn_6003）状态为‘Down’。3. cm_ctl查询显示集群状态为‘Degraded’，并明确提示dn_6003节点不可用。

**考虑的假设**: B1-RC-01, B1-RC-02, A2-RC-02, A2-RC-03
**排除的假设**: B1-RC-01（缺少索引）：查询计划在问题发生前是正常的，且问题影响所有涉及特定数据分片的查询，非特定SQL。, B1-RC-02（统计信息滞后）：统计信息问题通常导致计划突变，而非节点级全局查询失败。, A2-RC-02（少数派DN磁盘故障）：初步检查未在操作系统层面发现该DN节点的磁盘I/O错误或空间满告警。

### 根因确认 [T+15m]

DBA登录到故障DN（dn_6003）所在物理主机进行排查。首先检查数据库进程状态，然后检查网络连通性。

**确认根因**: A2-RC-03
**证据**: 1. 数据库进程（gaussdb）仍在运行。2. 使用ping和telnet命令测试该主机到CM节点及其他DN节点的网络连接，发现全部超时。3. 检查主机网络配置（ifconfig/ip addr），发现业务网卡状态为DOWN，且无IP地址。确认为主机层面网络故障导致该DN与集群网络中断。

### 修复措施

联系基础设施团队修复主机网络故障。网络恢复后，通过集群管理工具将下线的DN重新加入集群。

**修复操作**:

- 1. 基础设施团队修复dn_6003主机网络，重启网卡。
- 2. 使用cm_ctl命令启动该DN：`cm_ctl start -n dn_6003`。
- 3. 使用cm_ctl query确认集群状态恢复为‘Normal’。
- 4. 观察应用监控，查询响应时间恢复正常水平。
