# 网络双工模式错误与高并发叠加导致带宽持续饱和及复制异常

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-04_EP-NET_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-04 — 网络设备配置不当（限速/双工） |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replconninfo1` = `localhost=192.168.1.10 localport=5432 remotehost=192.168.1.11 remoteport=5432`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-04 | RC | 网络设备配置不当（限速/双工） | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-04** → **OB-033**: 网络交换机端口被错误配置为半双工模式，导致数据包在发送和接收时发生冲突，引发大量丢包和重传。
- **OB-033** → **OB-034**: 主备节点间WAL日志传输因丢包重传而效率低下，备库接收WAL日志的速度远低于主库生成速度，导致复制延迟持续增长。
- **OB-034** → **OB-035**: 备库长时间无法追平主库，主库的WAL sender进程因发送缓冲区积压和网络超时而频繁断开连接。
- **OB-035** → **OB-032**: WAL sender进程断开后，主库会尝试重新建立连接并快速重传积压的WAL日志，这种突发性的重传流量瞬间占满网络带宽。
- **B1-RC-10** → **OB-018**: 应用连接池配置过大，导致大量并发连接涌入数据库，pg_stat_activity视图显示大量状态为‘active’的会话。
- **OB-018** → **OB-004**: 大量活跃查询并发执行，争抢CPU、内存和I/O资源，导致单个查询的平均响应时间显著升高。
- **OB-004** → **OB-005**: 部分复杂查询因资源争抢和网络延迟（等待结果集返回给客户端）而长时间处于‘running’状态，无法完成。
- **OB-005** → **OB-032**: 大量长时间运行的查询持续占用连接，并不断向客户端返回数据，这些持续的数据流叠加在一起，构成了稳定的高网络带宽占用。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 通过查询 `dbe_perf.session_stat` 和 `pg_stat_activity`，未发现长时间运行的 `gs_dump`、`gs_basebackup` 或 `COPY` 等数据迁移进程。同时检查后台任务日志，确认近期无计划内的数据迁移作业。

### 假设 2: C5-RC-02 — 主备同步数据量突增

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过 `gsql` 连接主库查询 `pg_stat_replication`，发现 `sent_lsn` 和 `write_lsn` 差距并不大，说明WAL生成速率正常。进一步检查业务表，未发现有大事务或批量数据写入的迹象，排除了因业务写入突增导致WAL日志量暴涨的可能。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主备节点间网络链路带宽使用率持续超过95%，告警级别为严重。

**观察到的现象**: OB-032

### 排查过程 [T+5m]

DBA首先登录数据库主机，使用系统命令和数据库视图进行初步排查。怀疑是数据迁移或主备同步异常。

**观察到的现象**: OB-018, OB-034, OB-035

**执行的命令**:

```sql
iftop -i eth0 -P
```

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' AND backend_type='client backend';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

**关键发现**: 1. `iftop` 显示 `eth0` 网卡双向流量均很高。2. `pg_stat_activity` 显示有超过300个活跃的客户端查询。3. `pg_stat_replication` 显示备库的 `replay_lsn` 严重落后于 `sent_lsn`，且 `sync_state` 在 `async` 和 `disconnected` 间跳动。

**考虑的假设**: C5-RC-01, C5-RC-02
**排除的假设**: C5-RC-01：未发现数据迁移进程。, C5-RC-02：主库WAL生成速率平稳，非业务写入导致。

### 排查过程 [T+20m]

排除数据迁移和业务写入突增后，开始深入分析网络质量和应用行为。发现应用响应变慢，并检查网络设备配置。

**观察到的现象**: OB-033, OB-004, OB-005

**执行的命令**:

```sql
ping -c 100 -f 192.168.1.11
```

```sql
ethtool eth0 | grep -E "Speed|Duplex"
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
netstat -s | grep -E "segments retransmited|packet errors"
```

**关键发现**: 1. `ping` 测试显示有约15%的丢包率。2. `ethtool` 显示 `eth0` 协商速度为 `1000Mb/s`，但双工模式为 `Half`（半双工）。3. `netstat` 显示TCP重传报文段数量异常高。4. 应用侧反馈多个查询超时。检查数据库，发现部分简单查询也执行缓慢。

**考虑的假设**: B1-RC-10, C5-RC-04

### 根因确认 [T+35m]

结合所有证据，确认根本原因有两个，且相互影响，共同导致了网络带宽饱和的表象。

**确认根因**: C5-RC-04, B1-RC-10
**证据**: 1. **网络设备配置不当 (C5-RC-04)**：`ethtool` 输出确认为半双工模式，`ping` 丢包和 `netstat` 重传数据证实了网络层存在严重冲突和效率低下，这是导致主备复制延迟和WAL sender断连的直接原因。2. **连接数过高 (B1-RC-10)**：`pg_stat_activity` 显示活跃连接数远超正常业务水平，应用连接池配置过大，产生了大量并发查询，这些查询本身消耗带宽，并在网络质量差的情况下恶化了排队和超时问题。两个根因的效应在网络带宽使用率（OB-032）上汇聚叠加。

### 修复措施

分两步实施修复：首先修复网络配置，然后优化应用连接。

**修复操作**:

- 1. 联系网络管理员，将连接数据库服务器的交换机端口强制设置为全双工（Full Duplex）模式。
- 2. 在数据库服务器上重启网络服务或重启网卡，使新配置生效。
- 3. 通知应用团队，将数据库连接池的最大连接数从1000下调至合理的200。
- 4. 观察 `pg_stat_replication` 和网络监控，确认复制延迟消失，带宽使用率恢复正常水平。
