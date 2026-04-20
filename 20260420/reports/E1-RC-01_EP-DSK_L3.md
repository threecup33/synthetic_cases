# 主备集群因网络带宽不足引发复制延迟，最终导致主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /archive/%f'`
  - `max_wal_size` = `64GB`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间网络带宽不足，导致WAL日志传输速率低于主库生成速率，备库接收和回放WAL日志的速度持续落后于主库，复制延迟持续升高。
- **OB-034** → **OB-025**: 由于备库复制延迟高，主库需要保留更多的WAL日志文件以备备库同步，无法及时清理旧的WAL日志，导致pg_xlog（或pg_wal）目录大小持续异常增长。
- **OB-025** → **OB-037**: WAL目录空间被大量未清理的日志文件占用，导致归档进程尝试将WAL日志移动到归档目录时，目标磁盘空间不足，归档命令执行失败。
- **OB-037** → **OB-004**: 归档命令失败，导致主库WAL日志无法被归档和清理。当WAL目录空间即将耗尽时，数据库写入操作（包括DML和DDL）会因等待WAL日志写入空间而阻塞，表现为查询响应时间异常升高。
- **OB-004** → **OB-024**: 查询响应时间升高是系统资源紧张的表象之一，最终触发磁盘使用率监控告警，DBA通过告警发现主库WAL目录所在磁盘使用率已超过95%的阈值。

## 误导假设

### 假设 1: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034
- 排除证据: DBA登录备库，通过 `gsql -d postgres -c "SELECT replay_lag FROM pg_stat_replication;"` 和 `iostat -x 1` 命令观察。发现备库磁盘 `%util` 和 `await` 指标正常，I/O负载不高。进一步通过 `gsql -d postgres -c "SELECT sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 发现 `sent_lsn` 与 `write_lsn` 差距巨大，而 `write_lsn` 与 `replay_lsn` 差距很小，说明延迟主要发生在WAL日志从主库传输到备库的阶段（网络），而非备库写入或回放阶段（I/O），因此排除了备库I/O能力不足的假设。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示主库（Primary）节点 `/data` 分区使用率超过95%阈值。DBA登录主库节点，使用 `df -h` 命令确认 `/data` 分区使用率已达96%，其中 `/data/gaussdb/pg_xlog` 目录占用空间异常巨大。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA首先检查数据库状态和慢查询。通过 `gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"` 发现存在大量状态为 `active` 但执行时间很长的查询。检查主备复制状态：`gsql -d postgres -c "SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lag FROM pg_stat_replication;"`，发现 `replay_lag` 高达数小时，且 `sent_lsn` 远大于 `write_lsn`。检查归档状态：`gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"`，发现 `last_failed_time` 为最近时间，`last_failed_wal` 有值，表明归档失败。

**观察到的现象**: OB-034, OB-025, OB-037, OB-004

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/gaussdb/pg_xlog
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. 主库WAL目录占用巨大。2. 主备复制延迟极高。3. 归档命令执行失败。4. 主库存在大量活跃慢查询。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-01
**排除的假设**: E1-RC-02 (通过检查备库I/O状态和详细LSN位置排除), C3-RC-01 (归档目标路径空间充足，排除归档目标磁盘满)

### 根因确认 [T+30m]

为了定位复制延迟的根本原因，DBA在备库上执行了更详细的LSN查询和I/O监控。同时，在主备节点间使用 `iperf3` 测试网络带宽。发现主备间实际可用带宽远低于预期（例如，预期1Gbps，实测仅~10Mbps），且网络存在丢包。结合之前观察到的 `sent_lsn` 与 `write_lsn` 的巨大差距，确认瓶颈在于网络传输。

**确认根因**: E1-RC-01
**证据**: 1. `iperf3` 测试显示主备间网络带宽严重不足且不稳定。2. 主库 `pg_stat_replication` 视图中 `sent_lsn` 与 `write_lsn` 的差值持续扩大，表明WAL日志在网络上积压。3. 备库 `iostat` 显示磁盘I/O利用率低，排除了备库I/O瓶颈。综合判断，根因为网络带宽不足导致同步延迟。

### 修复措施

临时措施：1. 紧急清理部分历史WAL日志（在确认可归档的范围内）以释放主库磁盘空间。2. 临时调整 `wal_keep_segments` 参数，并重启归档进程，尝试恢复归档。3. 联系网络团队排查并修复主备节点间的网络链路问题。长期措施：1. 优化网络架构，确保主备间有充足、稳定的专用带宽。2. 设置更精细的WAL目录空间监控和告警。3. 考虑增加备库节点或调整同步策略。

**修复操作**:

- 联系网络团队修复链路，恢复带宽
- 在业务低峰期，手动执行 `pg_archivecleanup` 清理已传输到备库的WAL日志
- 监控 `pg_stat_replication` 和 `pg_stat_archiver` 状态直至恢复正常
