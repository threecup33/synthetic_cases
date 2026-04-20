# 备库磁盘性能瓶颈导致主备复制延迟持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-02** → **OB-031**: 备库所在服务器的存储硬件（如磁盘）性能瓶颈或老化，导致读取WAL文件和写入数据页的I/O延迟显著增加。
- **OB-031** → **OB-028**: 存储读写延迟高直接体现在操作系统层面，表现为磁盘I/O等待队列变长，iostat命令显示await指标持续处于高位。
- **OB-028** → **OB-036**: 备库的WAL replay进程需要从磁盘读取主库发送的WAL日志，并写入数据文件。高I/O等待导致replay进程处理WAL的速度远低于主库发送WAL的速度，使得replay_lsn持续落后于sent_lsn。
- **OB-036** → **OB-025**: 由于备库回放缓慢，主库需要保留更多已发送但未被备库应用的WAL日志文件，以防备库需要重新拉取，导致主库pg_xlog/pg_wal目录下的WAL文件积压，目录大小异常增长。
- **OB-025** → **OB-034**: 主备复制延迟的计算通常基于LSN差距。replay_lsn持续落后，且主库WAL积压，使得监控系统计算出的复制延迟（sent_lsn - replay_lsn）或（write_lsn - flush_lsn）持续升高并触发告警。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过在主备库间使用`iperf3`测试网络带宽，发现带宽充足且稳定（>1Gbps）。同时，查询`pg_stat_replication`视图，发现`sent_lsn`与`write_lsn`差距很小，而`write_lsn`与`flush_lsn`或`replay_lsn`差距巨大，表明WAL数据已快速送达备库，瓶颈在备库的写入/回放环节，而非网络传输。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续升高”告警，延迟值从几分钟迅速增长到超过30分钟，并且没有回落趋势。DBA登录OMS（运维管理系统）确认告警信息。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql检查复制状态。初步怀疑是网络问题。

**观察到的现象**: OB-036

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

**关键发现**: 查询显示，备库的`sent_lsn`与`write_lsn`几乎一致，但`replay_lsn`严重落后，`replay_lag`超过30分钟。这表明WAL日志已送达备库OS缓存，但备库应用（回放）极慢。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01：通过iperf3排除了网络带宽问题。E1-RC-03：检查主库近期无超大事务提交，`pg_current_wal_lsn()`增长速率正常。

### 根因确认 [T+25m]

DBA登录备库服务器进行深入排查。重点检查备库的I/O和资源状态。

**确认根因**: E1-RC-02
**证据**: 1. 在备库执行 `iostat -x 1`，发现数据盘(`/dev/sdb`)的`await`指标持续在200ms以上，`%util`接近100%。2. 检查`dbe_perf.wait_events`视图，备库WAL replay进程大量处于`DataFileRead`和`DataFileWrite`等待事件。3. 使用`gs_ctl query -D /gaussdb/data`确认备库状态为`in archive recovery`，回放进程正常但缓慢。4. 联系基础设施团队，确认该备库虚拟机所在的物理主机，其共享存储阵列的一个磁盘组在前一日晚间出现过性能降级告警，但未自动恢复，导致该备库的I/O能力严重不足。

### 修复措施

修复存储硬件问题并观察复制延迟恢复。

**修复操作**:

- 1. 协调基础设施团队对故障磁盘组进行维护和性能恢复。
- 2. 存储性能恢复后，在备库观察到`iostat`的`await`下降至正常水平（<10ms）。
- 3. 监控显示，`pg_stat_replication`中的`replay_lag`开始快速下降，约1小时后延迟消除，告警恢复。
- 4. 建议后续对数据库宿主机存储性能增加更细粒度的监控。
