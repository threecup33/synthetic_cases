# 跨数据中心数据迁移抢占带宽导致主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 跨数据中心的数据迁移任务（如使用gs_dump/gs_restore或COPY TO/FROM）产生持续、高吞吐量的网络流量，占用了主备复制链路所在的物理网络带宽。
- **OB-032** → **OB-033**: 网络带宽饱和导致交换机/路由器端口队列拥塞，部分数据包因缓冲区溢出而被丢弃，表现为网络设备丢包率上升。
- **OB-033** → **OB-035**: 主库的WAL sender进程向备库发送WAL日志时，因网络丢包导致TCP重传和连接不稳定，最终可能触发TCP超时或keepalive失败，导致WAL sender进程间歇性断开连接。
- **OB-035** → **OB-036**: WAL sender进程断开后，主备复制链路会尝试重建，在此期间主库产生的WAL日志无法发送到备库，导致备库的replay_lsn（已回放位置）与主库的sent_lsn（已发送位置）之间的差距拉大。
- **OB-036** → **OB-034**: 备库replay_lsn持续落后于主库的sent_lsn，且差距随时间扩大，通过查询`pg_stat_replication`视图可观测到`replay_lag`或`write_lag`指标持续增长，即主备复制延迟持续升高。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034, OB-036
- 排除证据: 通过在主库执行 `SELECT pg_current_xlog_location()` 和 `SELECT pg_stat_replication` 对比历史WAL生成速率，发现WAL生成速率（`pg_xlog_location_diff`计算）保持平稳，并未出现突增。同时，检查业务侧无大事务或批量数据写入告警，排除了因业务写入导致WAL日志量突增的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发“主备复制延迟持续升高”告警，延迟从几秒迅速增长到数分钟。DBA登录主库检查，确认告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先检查主备复制状态，确认备库回放进度严重落后。初步怀疑是备库I/O或网络问题。同时，考虑到可能是业务写入突增（C5-RC-02）导致WAL量变大。

**观察到的现象**: OB-034, OB-036

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -c "SELECT pg_xlog_location_diff(pg_current_xlog_location(), '上次查询位置') / 60 as wal_gen_rate_per_min;" -- 对比历史数据
```

**关键发现**: `pg_stat_replication`显示备库`replay_lag`为300秒且仍在增长，`replay_lsn`远落后于`sent_lsn`。但计算发现近一小时的WAL生成速率与日常基线持平，无明显突增。

**考虑的假设**: C5-RC-02
**排除的假设**: C5-RC-02：因WAL生成速率稳定，排除业务写入导致数据量突增的假设。

### 排查过程 [T+15m]

排除业务写入问题后，转向网络和备库本身排查。检查备库`pg_log`发现存在WAL sender连接断开的日志。同时在主备节点执行网络质量测试和带宽监控。

**观察到的现象**: OB-035, OB-033, OB-032

**执行的命令**:

```sql
ssh standby_node "tail -100 /var/log/gaussdb/pg_log/postgresql-*.log | grep -E '(sender|disconnected|timeout)'"
```

```sql
ping -c 100 primary_ip (在备库执行)
```

```sql
sar -n DEV 1 10 (在主备库执行，查看网络接口吞吐量和丢包)
```

**关键发现**: 备库日志中出现多条“FATAL: terminating wal sender process due to replication timeout”记录。`sar`命令显示主备间网络接口（eth0）的`rxkB/s`和`txkB/s`均接近千兆网卡上限（~117MB/s），且`rxdrop/s`和`txdrop/s`有非零值，表明存在丢包。网络Ping测试有少量延迟波动和丢包。

### 根因确认 [T+25m]

网络带宽饱和且丢包是直接原因。DBA进一步排查是什么进程占用了大量带宽。联系系统管理员，发现同一时间段有一个从生产库（非本集群）到测试环境的全库迁移任务正在运行，使用了`gs_dump`和`gs_restore`，流量路径经过了主备复用的核心交换机。

**确认根因**: C5-RC-01
**证据**: 1. 网络监控历史图显示，在复制延迟开始增长的时间点，机房核心交换机的总出口带宽利用率从40%骤升至95%以上。2. 系统进程列表确认存在高流量的`gs_dump`和`scp`/`rsync`进程，其源/目标IP与数据迁移任务描述相符。3. 暂停数据迁移任务后，网络带宽利用率下降，主备复制延迟在几分钟内开始回落并恢复正常。

### 修复措施

临时暂停跨数据中心的大数据量迁移任务，为主备复制让出带宽。长期规划将核心业务流量（如数据库复制）与数据迁移/备份流量进行物理或逻辑隔离（如专用网络链路、差异化QoS策略），并制定迁移作业的窗口期，避开业务高峰和重要复制时段。

**修复操作**:

- 协调暂停正在进行中的跨数据中心`gs_dump`数据迁移任务。
- 在运维计划中明确规定，大数据量迁移操作需在审批后的低峰期进行，并提前评估对生产网络的影响。
- 建议网络团队对数据库主备复制流量配置独立的VLAN或更高的QoS优先级。
