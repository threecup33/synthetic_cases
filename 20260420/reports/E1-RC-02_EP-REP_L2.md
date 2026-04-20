# 备库存储I/O瓶颈导致主备复制延迟持续增长

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L1 (score=4) |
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
  - `replication_type` = `1`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-02** → **OB-031**: 备库所在服务器的存储子系统（如磁盘阵列或云盘）性能达到瓶颈，导致读取WAL日志文件和写入数据文件的I/O操作响应时间显著增加。
- **OB-031** → **OB-036**: 由于备库WAL回放进程（WAL replayer）需要从磁盘读取主库发送过来的WAL日志，并写入数据文件，存储I/O延迟高直接导致回放速度远低于主库WAL发送速度，使得备库的replay_lsn与主库的sent_lsn差距持续拉大。
- **OB-036** → **OB-034**: replay_lsn与sent_lsn的差距即为物理复制延迟。回放进程持续落后，导致通过`pg_stat_replication`视图或`cm_ctl query`命令查询到的复制延迟（replay_lag）指标持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境GaussDB主备集群的复制延迟（replay_lag）持续升高，已超过5分钟，且延迟值仍在增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查复制状态，确认延迟存在且备库状态正常。随后登录备库节点，检查系统资源使用情况，以定位延迟根源。

**观察到的现象**: OB-036, OB-031

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, replay_lag FROM pg_stat_replication;"
```

```sql
ssh standby_node "iostat -x 1 5"
```

```sql
ssh standby_node "df -h /gaussdb/data"
```

```sql
gsql -h standby_node -d postgres -p 26000 -c "SELECT pg_current_xlog_replay_location();"
```

**关键发现**: 1. 主库`pg_stat_replication`显示备库`replay_lsn`远落后于`sent_lsn`，`replay_lag`持续增长（OB-036）。2. 备库节点`iostat`显示`await`（I/O平均等待时间）指标持续超过200ms，`%util`接近100%（OB-031）。3. 备库数据目录磁盘空间充足，排除磁盘满。4. 网络连通性测试正常，排除网络问题。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-02
**排除的假设**: E1-RC-01: 网络带宽不足。通过`iftop`或`sar -n DEV`观察备库网络流入流量并未达到带宽上限，且网络延迟（ping）正常。, E1-RC-03: 大事务致WAL日志量突增。检查主库近期无长时间运行的大事务，且WAL生成速率（`pg_current_wal_lsn`变化）处于正常业务水平。

### 根因确认 [T+15m]

结合备库节点极高的磁盘I/O等待时间和100%的磁盘使用率，判断延迟根源在于备库的存储I/O性能不足，无法及时消化主库发送过来的WAL日志进行回放。

**确认根因**: E1-RC-02
**证据**: 1. 备库节点操作系统层面`iostat`显示磁盘`await`指标异常高且`%util`持续100%，这是存储性能瓶颈的直接证据。2. 排除网络和主库WAL生成突增因素后，备库回放速度慢的唯一合理解释是本地I/O能力不足。3. 通过`pidstat -d`命令可观察到`gaussdb`进程的磁盘读写速率很高，与高I/O等待现象吻合。

### 修复措施

临时缓解：联系系统管理员，检查备库存储硬件状态（如云盘IOPS/吞吐量配额、RAID卡缓存策略、是否有坏盘）。长期解决：规划存储升级或优化，如将备库数据目录迁移至更高性能的SSD盘，并调整GaussDB的I/O相关参数（如`effective_io_concurrency`）。

**修复操作**:

- 1. 协调运维团队检查备库服务器底层存储健康状态。
- 2. 临时调整业务，减少主库写入压力。
- 3. 制定备库存储升级方案并执行。
- 4. 升级后监控复制延迟恢复正常。
