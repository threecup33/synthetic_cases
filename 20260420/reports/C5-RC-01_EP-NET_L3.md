# 数据迁移任务抢占带宽导致主备延迟与查询性能下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-NET_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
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
  - `synchronous_standby_names` = `'*'`
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-01** → **OB-034**: 大量数据复制流量与主备同步WAL流竞争网络带宽，导致备库接收和回放WAL日志的速度变慢，复制延迟持续增加。
- **C5-RC-01** → **OB-033**: 网络带宽被数据复制流量占满，导致网络队列拥塞，部分数据包因缓冲区溢出或超时而被丢弃，丢包率上升。
- **OB-034** → **OB-004**: 由于主备复制延迟持续升高，主库需要保留更多未同步的WAL日志，这增加了checkpoint的压力和I/O竞争，间接影响了主库上其他查询的响应时间。
- **OB-033** → **OB-005**: 网络丢包导致数据库客户端与服务器之间的TCP重传增加，连接响应变慢，使得部分查询语句在pg_stat_activity中长时间显示为running状态，但实际进展缓慢。
- **OB-004** → **OB-032**: 查询响应时间升高和语句长时间running，促使DBA检查系统资源，通过操作系统命令（如sar, iftop）发现网络接口的带宽使用率已接近物理上限，这是所有网络相关问题的最终可观测表象。
- **OB-005** → **OB-032**: 语句长时间running无进展，结合业务反馈，引导DBA排查网络连通性与性能，最终通过监控工具确认网络带宽使用率饱和。

## 误导假设

### 假设 1: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-034
- 排除证据: 通过查询备库的pg_stat_replication视图，发现sent_lsn和replay_lsn的差距（replay_lag）虽然大，但sent_lsn的增长速度（即主库WAL生成速率）与历史基线相比并未显著增加。同时，检查主库近期无大事务（通过查询dbe_perf.transaction_summary），排除了因业务大事务导致WAL日志量突增的可能。

## 诊断过程

### 告警触发 [T+0m]

DBA收到网络监控告警，显示数据库主节点所在服务器的eth0网卡入/出带宽使用率持续超过95%，已接近1Gbps上限。同时，业务方反馈部分查询响应变慢。

**观察到的现象**: OB-032

### 排查过程 [T+10m]

DBA首先登录主库，检查数据库内部状态。发现存在大量活跃查询，且部分简单查询执行时间异常。同时检查主备复制状态。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, now() - xact_start AS duration FROM dbe_perf.session WHERE state = 'active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT client_addr, application_name, sent_lsn, replay_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

**关键发现**: 1. pg_stat_activity显示有多个查询状态为'active'且持续时间超过5分钟（OB-005）。2. pg_stat_replication显示备库的replay_lag高达15分钟，并且持续增长（OB-034）。3. 活动会话数正常，未达到max_connections上限。

**考虑的假设**: C5-RC-02, C5-RC-01
**排除的假设**: C5-RC-02。通过检查主库WAL生成速率（对比sent_lsn变化）和排查近期无大事务，排除了主备同步数据量自身突增的可能。

### 根因确认 [T+30m]

排除数据库内部原因后，DBA将排查重点转向服务器和网络层。使用系统命令排查网络流量来源。

**确认根因**: C5-RC-01
**证据**: 在数据库主节点服务器上执行 `sudo iftop -P -i eth0`，发现除了与备库（IP_B）的数据库端口通信外，还存在一个到另一台非数据库服务器（IP_C）的持续、高带宽的TCP流，目标端口为一个自定义端口。经与运维团队确认，该流量来自于一个临时的、未经协调的跨机房数据迁移任务（使用gs_dump/gs_restore或类似工具），该任务正在从主库所在服务器拉取大量数据，完全占用了出口带宽。网络丢包率（通过 `netstat -s | grep -i 'segments retransmited'` 发现重传率增高）也因此上升（OB-033）。

### 修复措施

协调暂停数据迁移任务，并制定错峰执行计划。

**修复操作**:

- 1. 立即联系相关团队，暂停从生产数据库主节点直接发起的大数据量迁移任务。
- 2. 网络带宽使用率迅速回落至正常水平。
- 3. 观察pg_stat_replication，备库replay_lag开始下降并逐渐恢复正常。
- 4. 制定规范，要求大数据迁移操作必须从备库进行，或在业务低峰期使用限速工具执行。
