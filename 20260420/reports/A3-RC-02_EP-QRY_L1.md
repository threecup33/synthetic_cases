# 主DN故障后因备库延迟过高导致集群无主，引发业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-02 — 备DN同步落后超阈值致接管被拒 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `candidate_standby_delay_threshold` = `1048576`
  - `replconninfo1` = `localhost=192.168.1.2 localport=5433 remotehost=192.168.1.1 remoteport=5433`
  - `synchronous_standby_names` = `ANY 1(dn_6001)`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-02 | RC | 备DN同步落后超阈值致接管被拒 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-02** → **OB-045**: 主DN因硬件故障宕机，CM触发自动选主。但由于备DN与旧主DN之间的复制延迟过大，超过了cm_ctl配置的`candidate_standby_delay_threshold`阈值，备DN拒绝接管成为新主，导致整个DN组没有可用的主节点，集群进入无主状态。
- **OB-045** → **OB-004**: DN组处于无主状态，所有发往该DN的读写请求（包括通过CN路由的分布式查询）都无法得到处理，连接在CN或客户端侧等待超时，从应用视角观察到的现象就是查询响应时间异常升高甚至完全超时失败。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示业务关键应用的数据库查询平均响应时间从正常的50ms飙升至5秒以上，大量应用日志报出数据库连接或查询超时错误。DBA尝试通过gsql连接CN执行简单查询`SELECT 1;`，发现响应极其缓慢，部分连接直接报超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个CN节点，检查集群状态和活跃会话。

**观察到的现象**: OB-045

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT nodename, nodeport, nodeis_primary, nodeis_preferred, nodeis_active FROM pgxc_node WHERE node_type='D';"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM dbe_perf.session_statistics WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

**关键发现**: `pgxc_node`视图显示所有CN正常，但其中一个DN（nodeoid对应dn_6001）的`nodeis_active`状态为`f`（false）。`cm_ctl query`命令显示该DN组（group 0）的状态为`Unavailable`，且没有主节点（Primary），备节点（Standby）状态为`Normal`但未提升。活跃会话查询显示大量会话处于`idle in transaction`或`active`但长时间无进展状态，等待事件多为`DN connect wait`。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01 (网络抖动致选主超时)：检查CM日志(`/var/log/cm/cm_agent-xxx.log`)和网络监控，未发现当时有网络丢包或中断记录，且备DN与CM之间心跳正常，排除网络问题。, A3-RC-03 (CM配置错误致选主失败)：检查CM配置文件(`/cluster/config/cm_config.ini`)，`candidate_standby_delay_threshold`等参数配置正确，且其他DN组选主历史正常，排除配置错误。

### 根因确认 [T+15m]

深入分析故障DN组的状态和日志，确认选主失败的具体原因。

**确认根因**: A3-RC-02
**证据**: 1. 查询故障前主备同步状态：在幸存的备DN上执行 `gsql -p 5433 -d postgres -c \"SELECT last_replayed_read_ptr, sender_replay_location FROM pg_stat_get_wal_receiver();\"`，结合CM日志中记录的主DN最后发送的LSN，计算出故障瞬间的延迟约为120MB，远超`candidate_standby_delay_threshold`默认值1MB（1048576字节）。
2. 检查备DN的`pg_log`目录日志，发现关键条目：`LOG:  I am the standby candidate, but the delay 125829120 exceeds the threshold 1048576, so I refuse to be the primary.`。
3. 进一步调查发现，故障发生前约30分钟，业务执行了一个未提交的大批量历史数据删除事务，产生了大量WAL日志，导致主备间同步持续存在较大延迟。

### 修复措施

由于备DN因延迟拒绝接管，且旧主DN硬件故障无法快速恢复，采取手动干预方式恢复服务。

**修复操作**:

- 1. 使用cm_ctl强制指定备DN为主节点，忽略延迟检查：`cm_ctl switchover -n <备DN节点ID> -D <备DN数据目录> --force`。
- 2. 强制切换后，集群状态恢复为`Normal`，CN上的业务查询逐渐恢复正常。
- 3. 事后优化：a) 根据业务容忍度评估并适当调大`candidate_standby_delay_threshold`参数。b) 加强监控，对主备复制延迟设置告警。c) 规范运维，避免在业务高峰执行未拆分的大事务。
