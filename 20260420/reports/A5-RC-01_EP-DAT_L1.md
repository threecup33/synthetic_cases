# 容灾演练倒换后查询报数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_replicate_mode` = `同步流复制`
  - `enable_data_replicate` = `on`
  - `enable_roach_ha` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 容灾网络中断导致主备集群间的WAL日志流传输中断，备集群无法接收和应用来自主集群的最新数据变更，因此主备复制延迟（sent_lsn与replay_lsn的差值）会持续升高并最终达到最大值。
- **OB-034** → **OB-048**: 在容灾倒换演练中，由于备集群数据严重落后，被强制提升为新主。当应用连接新主并尝试读取旧主上已提交但未同步到备集群的数据页时，新主数据库进程在内存中构建这些缺失的数据页（可能基于旧的基础数据页和部分WAL进行推测性回放），这些在内存中构建的页面的checksum值与从持久化存储中读取的预期checksum不匹配，从而触发checksum校验失败错误。

## 诊断过程

### 告警触发 [T+0m]

在计划内的容灾倒换演练中，DBA通过ROACH（GaussDB高可用管理组件）执行了主备切换命令，将备集群提升为新的主集群。切换完成后，业务应用尝试连接新主集群执行查询，部分关键报表查询返回错误："invalid page in block XXX of relation base/XXX/XXX"，日志中明确记录为数据页checksum校验失败（OB-048）。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA首先怀疑是存储硬件故障或数据文件损坏。登录新主节点，检查操作系统日志（/var/log/messages）和数据库日志（/gaussdb/data/pg_log/），未发现磁盘I/O错误或坏道告警。使用gsql连接数据库，查询系统视图检查数据页完整性。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_database WHERE datname NOT LIKE 'template%' ORDER BY 2 DESC;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.check_observer();"
```

```sql
gsql -d postgres -c "SELECT sender_pid, local_role, peer_role, sync_state, sync_priority, sync_most_available FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT replay_lag FROM pg_stat_get_stream_replications();"
```

```sql
gsql -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush FROM pg_replication_slots;"
```

**关键发现**: 1. XID年龄正常，排除wraparound风险。2. 观察者状态正常。3. 关键发现：查询pg_stat_get_wal_senders和pg_stat_get_stream_replications视图显示，在倒换前，原备库（现新主）的`replay_lag`字段值异常巨大，显示为'99:99:99'，表明复制延迟已超过工具显示上限（OB-034）。4. 逻辑复制槽的`confirmed_flush` LSN远落后于当前`pg_current_wal_lsn()`。

**考虑的假设**: A1-RC-03, D2-RC-01, A5-RC-01
**排除的假设**: A1-RC-03 (存储介质硬件故障): 排查OS及数据库日志未发现存储层报错，且错误仅在特定查询访问特定数据页时出现，非全局性损坏。, D2-RC-01 (硬件故障致数据页损坏): 对报错的数据文件进行gs_checkperf工具校验，并通过dd命令读取原始块，未发现底层读写错误。同时，在原主库（现已降为备库）上查询相同数据正常，说明原始数据页未损坏。

### 根因确认 [T+30m]

结合倒换前巨大的复制延迟（OB-034）和倒换后立即出现的数据页校验错误（OB-048），怀疑是数据未同步完整就进行了强制切换。进一步检查容灾网络链路和倒换前的监控记录。

**确认根因**: A5-RC-01
**证据**: 1. 查询网络设备日志发现，在倒换演练前2小时，连接主备数据中心的光纤模块出现间歇性故障，导致网络带宽骤降并伴随高丢包率，持续时间约1小时。2. 检查GaussDB集群管理日志（/gaussdb/cm/cm_server/），发现该时间段内持续打印"wal sender to standby XXX timeout"警告。3. 对比故障时间段内主备集群的WAL LSN位置：原主库最后发送的LSN为`0/EFE0A8D0`，而原备库（现新主）最后确认应用的LSN仅为`0/A123B450`，存在巨大的数据缺口。根因为容灾网络中断导致主备数据同步长时间停滞，在数据未追齐的情况下执行强制倒换，新主库缺失部分已提交事务的WAL日志，导致访问相关数据时出现checksum校验失败。

### 修复措施

1. 立即停止向新主库写入新数据。2. 暂停容灾演练，恢复原主库为生产主库。3. 修复容灾网络链路，更换故障光纤模块。4. 待网络恢复后，监控备库复制延迟直至追平。5. 重新制定容灾演练流程，增加强制倒换前的数据一致性校验步骤，确保`replay_lag`在可接受阈值内（如1GB WAL以内）方可执行切换。

**修复操作**:

- 修复物理网络设备。
- 使用gs_ctl failover命令回切至原主集群。
- 监控`pg_stat_get_stream_replications`视图确认复制延迟消除。
- 修订运维SOP，增加倒换前数据同步状态强制检查。
