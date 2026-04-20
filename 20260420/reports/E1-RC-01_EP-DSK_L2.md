# 主备复制网络带宽不足导致主库WAL堆积及磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_wal_senders` = `8`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间的网络带宽不足，导致WAL日志从主库传输到备库的速度远低于主库生成WAL的速度，备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-025**: 由于复制延迟持续存在，主库无法及时清理已发送但备库尚未确认回放的WAL日志文件。根据GaussDB的WAL保留机制，这些日志必须保留在pg_xlog目录下，导致该目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）的异常增长占用了大量磁盘空间，最终导致整个数据盘的使用率超过告警阈值，触发磁盘空间告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库节点（Primary）的数据盘使用率超过90%的阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库节点，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。随后检查主备复制状态，发现复制延迟极高。初步怀疑是备库I/O能力不足或网络问题。

**观察到的现象**: OB-025, OB-034

**执行的命令**:

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes FROM pg_stat_replication;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过200GB。2. pg_stat_replication视图显示备库replay_lag持续在数GB级别，且replay_lsn增长缓慢。3. 主库sent_lsn与备库replay_lsn差值巨大，且差值在持续扩大。

**考虑的假设**: E1-RC-02, E1-RC-01
**排除的假设**: E1-RC-02：备库I/O能力不足。通过登录备库检查iostat，发现磁盘I/O利用率并不高，且备库replay进程状态正常，排除了备库自身I/O瓶颈。

### 根因确认 [T+20m]

为了确认网络带宽是否为瓶颈，DBA在主备节点间进行网络性能测试，并检查了网络监控历史数据。

**确认根因**: E1-RC-01
**证据**: 1. 使用iperf3在主备节点间测试，测得实际可用带宽仅为10Mbps，远低于预期的千兆网络。2. 网络监控历史图显示，在业务高峰时段（大量数据导入操作），主备间网络流量已持续饱和（接近10Mbps）。3. 结合pg_stat_replication中sent_lsn的增长速度估算的WAL生成速率，超过了当前网络带宽的传输能力，导致WAL积压。

### 修复措施

临时清理部分历史WAL以释放磁盘空间，并从根本上解决网络带宽瓶颈。

**修复操作**:

- 在主库执行检查点并手动切换WAL文件：`gsql -d postgres -c 'CHECKPOINT; SELECT pg_switch_wal();'`，以尝试清理部分可回收的WAL。
- 联系网络团队排查并修复主备节点间的网络链路，恢复至正常千兆带宽。
- 网络恢复后，观察pg_stat_replication视图，确认复制延迟逐渐降低，pg_xlog目录大小恢复正常。
