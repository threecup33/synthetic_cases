# 网络带宽瓶颈引发主备延迟，连锁反应导致业务查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间网络带宽不足，导致WAL日志传输速率受限，备库接收和回放WAL的速度远低于主库生成WAL的速度，复制延迟持续累积升高。
- **OB-034** → **OB-025**: 由于复制延迟持续升高，主库需要保留更多的WAL日志文件以备备库追赶，无法及时清理pg_xlog目录下的旧WAL文件，导致WAL目录占用空间异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）位于数据盘，其大小异常增长直接导致数据盘使用率快速上升，超过预设的告警阈值（如85%）。
- **OB-024** → **OB-005**: 磁盘使用率过高，特别是WAL所在磁盘，可能导致新的WAL写入操作因空间紧张而变慢，进而阻塞所有需要写入WAL的事务提交，表现为事务长时间处于running状态无进展。
- **OB-005** → **OB-004**: 大量事务因等待WAL写入而长时间running，阻塞了后续的查询请求，导致应用端感知到的查询响应时间普遍异常升高，甚至超时。

## 误导假设

### 假设 1: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034
- 排除证据: 通过gsql连接备库，查询dbe_perf.replay_stat视图，发现replay_lag持续增长，但进一步检查备库系统监控（如iostat），显示磁盘I/O利用率（%util）和平均等待时间（await）均处于正常水平，且备库pg_xlog目录下的WAL文件积压不多，表明备库回放能力并非瓶颈。同时，在主库查询pg_stat_replication，发现sender_sent_location与sender_write_location的差距远大于sender_write_location与receiver_replay_location的差距，证明延迟主要产生在WAL的网络传输环节，而非备库的I/O回放环节。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务接口响应时间从平均50ms飙升至5秒以上，大量请求超时。监控大盘显示数据库主节点活跃连接数激增。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql检查当前活动会话。发现大量会话状态为‘active’，但执行时间（query_start）与当前时间差很大，SQL本身并不复杂。同时检查系统资源。

**观察到的现象**: OB-005, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid = <某个长时间运行的PID>;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 1. 大量简单UPDATE/INSERT语句显示为长时间running。2. 数据盘使用率达到92%，远超平时的65%。其中pg_xlog目录大小异常，占用了大量空间。

**考虑的假设**: E1-RC-02, C3-RC-01
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放)：检查归档日志目录和归档命令状态，发现归档进程运行正常，归档目录空间充足，且pg_xlog目录下最早的WAL文件时间戳很近，说明不是归档问题导致WAL堆积。

### 根因确认 [T+30m]

聚焦于WAL异常增长和复制延迟。首先怀疑备库回放慢，但排除了备库I/O问题。进而检查主备网络状态和复制流。

**确认根因**: E1-RC-01
**证据**: 1. 在主库执行：`gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, write_lag, replay_lag FROM pg_stat_replication;"`。结果显示write_lag（sent_lsn与write_lsn之差）持续在数分钟级别，且不断增长，而replay_lag相对较小。这表明WAL在网络上传输到备库就产生了巨大延迟。2. 联系系统团队核查历史监控，发现故障时间段内，主备节点间的网络带宽使用率持续接近100%（由其他系统的大数据备份任务抢占带宽导致）。3. 临时限制备份任务带宽后，观察pg_stat_replication，write_lag开始下降。

### 修复措施

定位到根因是网络带宽被其他任务占满，导致数据库主备同步流量受阻。

**修复操作**:

- 1. 立即与系统团队协调，将非关键的大数据备份任务调度至业务低峰期，或对其施加严格的带宽限制策略。
- 2. 临时增加主备同步流量的网络优先级（QoS）。
- 3. 监控主备复制延迟，确认write_lag和replay_lag恢复正常水平。
- 4. 观察数据盘pg_xlog目录大小，随着复制延迟消除，旧WAL文件被自动清理，磁盘使用率回落。
- 5. 业务查询响应时间随之恢复正常。
