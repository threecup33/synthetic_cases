# 备库磁盘I/O瓶颈引发主库WAL积压与查询性能下降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `synchronous_commit` = `on`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-02** → **OB-031**: 备库所在节点的存储硬件（如磁盘）性能不足或老化，导致I/O子系统（尤其是随机写）的响应时间（await）显著增加，这是备库回放能力不足的直接硬件表现。
- **OB-031** → **OB-034**: 备库WAL回放进程（WAL receiver和WAL writer）因磁盘I/O延迟高而处理缓慢，无法及时应用从主库接收到的WAL日志，导致备库的replay_lsn与主库的sent_lsn之间的差距持续拉大。
- **OB-034** → **OB-025**: 由于主备复制延迟持续存在，主库上的WAL发送进程（WAL sender）会持续保留尚未被备库确认接收的WAL日志文件，导致pg_xlog（或pg_wal）目录下的文件无法被及时清理，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接占用了主库节点的磁盘空间，导致主库所在数据盘的磁盘使用率快速上升并超过预设的告警阈值（如85%）。
- **OB-024** → **OB-004**: 主库磁盘空间紧张，特别是WAL目录所在磁盘，可能触发文件系统层面的性能下降，并影响所有需要读写磁盘的数据库操作（如checkpoint、WAL写入、临时文件生成），导致整体查询响应时间升高。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA通过在主备节点间执行`ping`和`iperf3`测试，发现网络往返延迟（RTT）正常，带宽测试结果也接近链路理论值，排除了网络瓶颈。同时，查询`pg_stat_replication`视图发现`sent_lsn`与`write_lsn`差距不大，但`flush_lsn`和`replay_lsn`严重落后，表明WAL已通过网络送达备库但积压在备库的I/O层，进一步指向备库I/O问题而非网络问题。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易系统的多个查询接口平均响应时间从平时的50ms飙升至2秒以上，大量请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查数据库活动状态和资源使用情况。
1. 使用`gsql`连接数据库，查询`dbe_perf.session_stat_activity`视图，发现大量活跃会话状态为‘active’，但未发现明显的锁等待（`wait_event_type`不为'Lock'）。
2. 检查操作系统资源，发现主库CPU和内存使用率正常，但数据盘（`/gaussdb/data`）使用率已达92%，触发告警。
3. 进一步定位空间占用，发现`pg_xlog`目录大小异常，达到200GB，远超正常范围。
4. 检查主备复制状态，发现备库延迟极大。

**观察到的现象**: OB-024, OB-025, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

**关键发现**: 1. 主库活跃查询无明显锁等待。2. 主库磁盘使用率92%。3. `pg_xlog`目录占用200GB空间。4. 备库`replay_lsn`严重落后`sent_lsn`超过100GB，复制状态为`async`（因延迟过大已自动降级）。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01 (通过网络测试和WAL发送/接收位置分析排除), E1-RC-03 (检查近期无超大事务执行记录，WAL生成速率平稳)

### 根因确认 [T+25m]

DBA将排查重点转向备库。登录备库节点进行检查。
1. 检查备库数据库进程和日志，未发现错误。
2. 检查备库所在服务器的I/O性能。

**执行的命令**:

```sql
ssh standby_node "iostat -x 1 10"
```

```sql
ssh standby_node "gsql -d postgres -c 'SELECT pg_last_xlog_replay_location(), pg_current_xlog_location();'"
```

```sql
ssh standby_node "cat /proc/diskstats | grep $(df /gaussdb/data | tail -1 | awk '{print $1}' | sed 's/.*\///')"
```

**确认根因**: E1-RC-02
**证据**: 在备库节点执行`iostat`命令，发现数据盘（`/dev/sdb`）的`await`（平均I/O等待时间）持续在150ms以上，`%util`接近100%。同时，`svctm`（服务时间）也异常偏高。这表明存储子系统存在严重性能瓶颈。结合主库观察到的WAL积压和备库`replay_lsn`落后，确认根因是备库磁盘I/O能力不足，无法及时消化主库发送的WAL日志，导致复制延迟，进而引发主库WAL保留、磁盘空间告警和查询性能下降的连锁反应。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时】在主库执行检查点并手动清理部分已归档的WAL日志（`pg_archivecleanup`），暂时释放磁盘空间。
- 【临时】在业务低峰期，暂时将主库的`synchronous_commit`参数改为`local`，降低因备库延迟对主库提交性能的影响。
- 【根本】联系基础设施团队，对备库节点的存储硬件进行诊断和更换，将机械硬盘（HDD）升级为高性能固态硬盘（SSD）。
- 【优化】调整备库的`wal_receiver_buffer_size`和`wal_writer_delay`参数，优化WAL回放和写入的批处理。
- 【监控】加强备库节点的磁盘I/O性能监控，设置`await`和`%util`的告警阈值。
