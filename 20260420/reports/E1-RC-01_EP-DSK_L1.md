# 主备网络带宽不足引发WAL积压与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-01 — 网络带宽不足致同步延迟 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_wal_senders` = `8`
  - `max_replication_slots` = `8`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-01 | RC | 网络带宽不足致同步延迟 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E1-RC-01** → **OB-034**: 主备节点间网络带宽不足，导致WAL日志传输速率远低于主库生成速率，备库回放位置持续落后于主库发送位置，复制延迟持续升高。
- **OB-034** → **OB-024**: 由于复制延迟持续升高，主库必须保留大量尚未被备库接收和确认的WAL日志文件，无法被pg_archivecleanup或checkpoint清理，导致pg_xlog/pg_wal目录占用的磁盘空间持续增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主库节点磁盘使用率超过90%的告警，告警对象为主库数据目录所在磁盘分区。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库节点，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。随后检查主备复制状态，发现复制延迟极高。初步怀疑是复制异常导致WAL积压。

**观察到的现象**: OB-024, OB-034

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_location, write_location, flush_location, replay_location, sync_priority FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replication_lag_bytes FROM pg_stat_replication;"
```

**关键发现**: 1. /gaussdb/data/pg_xlog目录占用超过200GB。2. pg_stat_replication视图显示备库状态为'streaming'，但replay_lsn严重落后于sent_lsn，延迟超过100GB。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-02：检查备库节点iostat，未发现磁盘I/O等待异常。, E1-RC-03：查询近期无超大事务（SELECT * FROM pg_stat_activity WHERE state='active' AND xact_start IS NOT NULL ORDER BY xact_start;），且业务无批量数据导入。

### 根因确认 [T+20m]

排除备库I/O和大事务因素后，聚焦网络问题。在主备节点间进行网络带宽测试，发现实际传输速率远低于网络标称带宽。结合业务高峰时段WAL生成速率，确认网络带宽是瓶颈。

**确认根因**: E1-RC-01
**证据**: 1. 使用iperf3测试主备间TCP带宽，稳定速率仅为50Mbps，而业务高峰时主库WAL生成速率峰值可达80Mbps。2. 查询历史监控，发现网络带宽使用率在告警前持续接近100%。3. 网络延迟（ping）在业务时段有轻微升高。综合判断，网络带宽不足是复制延迟的根本原因，进而导致主库WAL积压和磁盘空间告警。

### 修复措施

临时清理部分归档WAL以释放空间，并协调网络团队扩容主备间带宽。

**修复操作**:

- 在主库执行：gsql -p 26000 -d postgres -c "SELECT pg_switch_wal();" 尝试切换WAL段。
- 手动将部分已归档的WAL文件移动到其他存储（需确认备库不再需要）。
- 联系网络运维团队，将主备数据库节点间的网络链路从1Gbps升级至10Gbps。
- 升级后观察pg_stat_replication视图，复制延迟逐渐下降，pg_xlog目录大小恢复正常。
