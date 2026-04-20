# 主备同步流量激增致网络拥塞触发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=26001 remotehost=192.168.1.11 remoteport=26001`
  - `heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 由于业务执行了大规模历史数据迁移或批量更新操作，导致主库产生大量WAL日志，主备同步进程（WAL sender）需要将这些WAL数据通过网络传输到备库，瞬间占用了主备间网络链路的绝大部分带宽。
- **OB-032** → **OB-041**: 主备间网络带宽被同步数据完全占满，导致集群管理器（CM）节点之间的心跳包以及DN节点间的状态同步消息无法在规定时间内送达，CM误判多个节点失联，触发保护机制，将整个集群置为不可用状态以阻止数据不一致。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示GaussDB集群状态异常，所有业务连接中断，应用报错无法连接到数据库。通过cm_ctl查询集群状态，确认集群已进入不可用（Unavailable）状态。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理器状态和数据库节点进程。尝试使用cm_ctl查询状态，发现命令响应缓慢。登录主CM节点，检查系统资源。

**观察到的现象**: OB-032, OB-033

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
top -bn1 | head -20
```

```sql
sar -n DEV 1 3
```

**关键发现**: cm_ctl query命令超时。top显示系统负载正常，但sar命令显示主备节点间网卡（eth0）的发送带宽利用率持续在95%以上，接收端有少量丢包。同时，观察到大量gaussdb进程处于活跃状态。

**考虑的假设**: A1-RC-02, C5-RC-04
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：虽然网络有问题，但初步ping测试显示主备IP仍可通，非完全分区。C5-RC-04 (网络设备配置不当)：网络配置近期未变更，且历史流量正常，暂排除。

### 根因确认 [T+15m]

聚焦于高网络流量的来源。连接到尚未完全挂起的一个CN节点，查询当前活跃的WAL发送进程和复制状态。同时，检查近期是否有大型数据操作。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -c "SELECT query FROM pg_stat_activity WHERE state='active' AND application_name <> 'WAL Sender' ORDER BY query_start DESC LIMIT 5;"
```

**确认根因**: C5-RC-02
**证据**: 1. pg_stat_get_wal_senders视图显示所有WAL sender进程状态均为'streaming'，但sent_lsn与对端write_lsn的差距持续增大，说明有大量WAL积压正在传输。2. 在活动查询中，发现一条数小时前开始的、来自ETL工具的`INSERT INTO target_table SELECT * FROM huge_source_table`语句仍在运行。该操作涉及数亿行数据，导致主库产生超乎寻常的WAL日志量。正是这些WAL数据的同步，瞬间耗尽了主备间的千兆网络带宽，进而阻塞了CM心跳，触发集群不可用。

### 修复措施

紧急终止导致大量数据写入的ETL任务，并临时调整集群网络策略以恢复服务。

**修复操作**:

- 1. 使用gsql连接到数据库，通过`SELECT pg_terminate_backend(pid)`终止对应的ETL会话。
- 2. 数据写入停止后，主备同步流量迅速下降，网络带宽释放。
- 3. 等待约1分钟后，使用`cm_ctl start`命令尝试重启集群服务，集群成功恢复可用状态。
- 4. 事后与业务方沟通，将大规模数据迁移任务调整为分批执行，并错开业务高峰，同时在迁移期间监控网络流量。
