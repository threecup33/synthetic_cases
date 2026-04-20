# 备DN磁盘I/O异常致健康检查失败，引发DN分片无主与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A3-RC-05 — 备DN健康检查长期不通过 |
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
  - `max_connections` = `500`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-05 | RC | 备DN健康检查长期不通过 | root_cause |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A3-RC-05** → **OB-045**: 备DN因健康检查（如磁盘I/O、网络可达性、进程状态）长期不通过，被集群管理器（CM）判定为不健康，无法参与或完成选主流程，导致整个DN分片（Shard）没有可用的主节点，集群进入无主状态。
- **OB-045** → **OB-004**: DN分片处于无主状态，所有发往该分片的读写请求（包括跨分片查询）都无法被处理，客户端连接会长时间等待或超时，宏观上表现为所有涉及该分片数据的查询响应时间异常升高甚至完全失败。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个关键业务查询响应时间从平均100ms飙升至30秒以上，大量请求超时，用户投诉服务不可用。通过gsql连接CN节点执行简单查询也异常缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查CN节点状态和负载。通过gsql连接CN，查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，但执行时间（duration）已超过statement_timeout（默认5分钟）。尝试执行一个不涉及业务数据的系统视图查询（如SELECT * FROM pg_tables LIMIT 1;）也响应缓慢，排除了单一业务SQL或CN负载过高的可能。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datid, pid, state, query, duration FROM dbe_perf.session_stat WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_tables LIMIT 1;"
```

**关键发现**: CN节点CPU、内存正常，但大量会话卡住。简单系统查询也慢，怀疑后端DN通信异常。

**考虑的假设**: A4-RC-03, A3-RC-01
**排除的假设**: A4-RC-03 (CN与DN连接中断)：使用cm_ctl query检查集群状态，发现一个DN分片（例如group_1）状态异常，并非所有CN-DN连接中断。, A3-RC-01 (网络抖动致选主超时)：检查CM日志和网络监控，未发现大规模网络丢包或延迟突增，且异常状态持续超过10分钟，非短暂抖动。

### 根因确认 [T+15m]

使用cm_ctl工具详细检查集群状态，重点关注异常DN分片。发现group_1的备DN（dn_6002）状态持续为‘Unavailable’，而主DN（dn_6001）已停止。CM日志显示多次尝试选主失败，原因是备dn_6002的健康检查（health check）一直返回失败。登录备DN节点dn_6002，检查数据库日志（pg_log/）和系统日志。发现大量磁盘I/O超时的报错。使用iostat命令确认该DN数据盘await值持续超过500ms，而其他节点磁盘正常。进一步检查发现，该ECS实例的云盘性能突发积分（BPS）已耗尽，导致基础I/O性能严重下降。CM的健康检查包含对数据目录的读测试，因此因I/O超时而失败，备DN被标记为不健康，无法升主。

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check -B
```

```sql
ssh dn_6002 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log"
```

```sql
ssh dn_6002 "iostat -x 1 5"
```

```sql
ssh dn_6002 "df -h /gaussdb/data"
```

**确认根因**: A3-RC-05
**证据**: 1. cm_ctl query显示group_1状态为‘Unavailable’，无主节点。2. CM日志（/var/log/cm/cm_agent.log）持续记录对dn_6002的健康检查失败：‘Health check for dn_6002 failed: disk check timeout’。3. 节点dn_6002的系统iostat输出显示数据盘vdb的await持续高于500ms，%util接近100%。4. 云监控确认该云盘性能突发积分已为0。

### 修复措施

根本原因是底层云盘性能瓶颈导致备DN健康检查失败。临时恢复方案是重启该ECS实例，触发云盘迁移/重置（或联系云厂商扩容云盘性能）。长期方案是优化云盘配置和监控。操作步骤：1. 通过cm_ctl手动停止dn_6002实例。2. 在云控制台重启dn_6002所在的ECS实例。3. 实例启动后，启动dn_6002的数据库进程（gs_ctl start）。4. 观察CM日志，待dn_6002健康检查通过后，CM会自动完成group_1的选主。5. 业务查询响应时间恢复正常。

**修复操作**:

- cm_ctl stop -n dn_6002
- 通过云控制台重启ECS实例（主机名对应dn_6002）
- ssh dn_6002 "gs_ctl start -D /gaussdb/data/dn1 -Z datanode"
- cm_ctl start -n dn_6002
- 监控cm_ctl query状态直到group_1恢复‘Normal’
- 验证业务查询性能
