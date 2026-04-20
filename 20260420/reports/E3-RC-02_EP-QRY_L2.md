# 物理备份触发网络闪断致集群降级与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: DBA在备DN节点执行gs_basebackup进行物理备份时，网络交换机发生瞬时闪断，导致备DN与主DN之间的心跳网络连接中断。CM（Cluster Manager）组件无法在指定超时时间内收到备DN的心跳响应，记录心跳超时事件。
- **OB-039** → **OB-043**: CM检测到备DN心跳连续超时，根据集群仲裁规则，判断该备DN节点已故障。CM触发集群状态切换，将该备DN标记为不可用，集群从‘Normal’状态进入‘Degraded’（降级）状态，此时集群仅剩主DN可用，数据副本数减少，高可用性降低。
- **OB-043** → **OB-004**: 集群降级后，所有读写请求都只能由唯一的主DN处理，失去了备DN分担只读查询的能力。主DN的CPU、内存和I/O压力骤增，导致处理每个查询的排队时间和执行时间都显著增加，整体查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统触发大量慢查询告警，DBA收到业务方投诉，称核心交易接口响应时间从平均50ms飙升至2秒以上，部分查询超时失败。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查数据库负载和活动会话。使用gsql连接CN，查询dbe_perf.session_stat视图，发现大量active状态的查询，且wait_event多为‘CPU’或‘DataFileRead’，表明DN处理繁忙。检查CM集群状态。

**观察到的现象**: OB-043, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, type, state, detail FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat WHERE state='active' LIMIT 10;"
```

**关键发现**: 1. `pgxc_node`显示有一个DN（dn_6002）状态为‘Down’。2. `cm_ctl query`显示集群状态为‘Degraded’，故障节点为dn_6002。3. `dbe_perf.session_stat`显示几乎所有活跃查询都集中在状态为‘Normal’的另一个DN（dn_6001）上。

**考虑的假设**: A1-RC-01, A2-RC-02, C1-RC-01
**排除的假设**: A1-RC-01 (DN内存突增): 检查系统内存使用率正常，未触发OOM。, A2-RC-02 (磁盘故障): 登录故障DN节点，磁盘可读写，无SMART错误。, C1-RC-01 (CPU高): 是结果而非原因，需要找到导致集群降级的根源。

### 根因确认 [T+20m]

DBA登录故障的备DN节点（dn_6002），检查数据库日志和系统日志。发现故障时间点附近，正在执行gs_basebackup命令进行定期物理备份。同时，系统日志（/var/log/messages）显示网络接口有‘link down’和‘link up’的短暂记录。检查CM的日志，发现大量关于与dn_6002心跳超时的告警，时间点与网络中断记录吻合。

**确认根因**: E3-RC-02
**证据**: 1. 故障时间点与gs_basebackup执行时间完全重合。2. 操作系统日志证实网络发生瞬时中断（link down/up）。3. CM日志显示因心跳超时将dn_6002判定为故障。4. 网络恢复后，dn_6002进程本身是健康的，但已被集群排除。根本原因是运维操作（备份）期间遭遇底层网络闪断，导致集群管理误判节点故障。

### 修复措施

1. 确认网络已稳定后，通过CM手动将降级的备DN（dn_6002）重新加入集群。2. 执行`cm_ctl switchover`或`cm_ctl restart`命令，让CM重新管理该节点，并启动数据同步。3. 集群状态恢复为‘Normal’，查询负载重新均衡，响应时间恢复正常。4. 与网络团队排查交换机闪断原因，并评估在备份窗口期调整网络维护计划。

**修复操作**:

- cm_ctl set --param --agent --node=dn_6002 --key=--disable --value=false
- cm_ctl restart --node=dn_6002
- 监控集群状态直至恢复‘Normal’，并观察查询响应时间指标
