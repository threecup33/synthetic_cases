# CM仲裁超时配置错误导致集群无主并触发复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A3-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A3-RC-03 — CM配置错误致选主失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `arbitrate_delay_base_timeout` = `1ms`
  - `arbitrate_delay_incremental_timeout` = `1`
  - `arbitrate_delay_number` = `3`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A3-RC-03 | RC | CM配置错误致选主失败 | root_cause |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A3-RC-03** → **OB-044**: CM（Cluster Manager）的配置文件中，`arbitrate_delay_base_timeout`参数被误设为极低值（如1ms），远低于网络RTT。当主DN因计划内重启或网络瞬时抖动而短暂失联时，CM会立即触发选主流程，但由于超时时间过短，备DN无法在限定时间内完成状态同步和投票，导致选主流程反复启动又超时，无法选出新的主节点。
- **OB-044** → **OB-045**: 由于选主流程反复超时失败，集群在超过`arbitrate_delay_base_timeout` * `arbitrate_delay_incremental_timeout` * `arbitrate_delay_number`定义的总时间后，CM判定选主失败。集群中所有DN节点均无法获得主角色（Primary），导致整个数据分片（Shard）或主备组进入无主状态，所有读写操作均无法被处理。
- **OB-045** → **OB-034**: 集群进入无主状态后，原有的WAL发送进程（WAL Sender）和接收进程（WAL Receiver）均会停止。监控系统（如Prometheus exporter）通过`gs_stat_replication`视图查询备库回放位置时，由于无法连接到有效的主库获取最新的`sent_lsn`，只能获取到最后一个已知的`replay_lsn`。监控系统计算出的延迟（`sent_lsn` - `replay_lsn`）会显示为一个不再增长的固定值，但告警系统可能将其误判为“延迟持续升高”或“延迟不收敛”而触发告警。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：DN组 group_1 的主备复制延迟持续升高，超过阈值10分钟未恢复。同时，业务应用报告连接该分片的查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试连接出问题的DN组，发现连接被拒绝。通过CM管理节点查看集群状态。

**观察到的现象**: OB-042, OB-041, OB-045

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. 直接连接DN端口（如25308）失败，提示`FATAL:  the database system is not accepting connections`。2. `cm_ctl query`显示，DN组 group_1 的状态为`Unavailable`，角色信息为空，无Primary节点。3. 其他DN组状态正常。

**考虑的假设**: A3-RC-01, A3-RC-02, A3-RC-03
**排除的假设**: A3-RC-01: 检查网络监控和操作系统日志（`dmesg`, `sar -n DEV`），未发现网络丢包或接口错误激增。A3-RC-02: 检查备DN日志（`/gaussdb/data/dn1/pg_log`），在故障前未发现`FATAL`级别的同步错误或`WARNING`级别的落后告警。

### 根因确认 [T+15m]

深入检查CM日志和配置文件，定位配置错误。

**确认根因**: A3-RC-03
**证据**: 1. 查看CM日志（`/gaussdb/app/cm/cm_server/log`），发现大量关于 group_1 的选主日志：`[WARNING] arbitrate timeout, arbitrate again`，且两次日志间隔极短（约1ms）。2. 检查CM配置文件`/gaussdb/app/cm/cm_server/cm_server.conf`，发现参数`arbitrate_delay_base_timeout`被误配置为`1ms`（正常应为数百毫秒至秒级）。3. 结合`arbitrate_delay_incremental_timeout=1`和`arbitrate_delay_number=3`，计算得出总选主超时时间仅约`1ms * (1+2+3) = 6ms`，在网络稍有波动时必然导致选主失败。此配置错误是导致集群无主状态的直接原因。

### 修复措施

修正CM配置并恢复集群。

**修复操作**:

- 1. 登录CM主节点，停止CM服务：`cm_ctl stop`。
- 2. 备份并编辑`cm_server.conf`，将`arbitrate_delay_base_timeout`修改为推荐值`500ms`。
- 3. 启动CM服务：`cm_ctl start`。
- 4. 观察CM日志，确认其成功为 group_1 选出新的Primary DN。
- 5. 验证业务连接和复制状态恢复正常：`cm_ctl query` 和 `gsql -c 'SELECT * FROM pg_stat_replication;'`。
