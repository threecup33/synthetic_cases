# 备库存储I/O瓶颈导致主备复制延迟持续增长

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_commit` = `on`
  - `wal_receiver_timeout` = `60s`
  - `recovery_min_apply_delay` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-02** → **OB-031**: 备库所在物理服务器的存储子系统（如磁盘阵列）性能不足或出现瓶颈，导致WAL日志的接收和回放（Apply）过程中，读写磁盘的延迟（await）显著增加。
- **OB-031** → **OB-034**: 备库回放进程（WAL Receiver/Apply）因I/O延迟高而处理WAL日志的速度远低于主库发送速度，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟（replay_lag）不断累积并升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产环境GaussDB主备集群的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线呈线性增长趋势。告警级别为严重。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，使用gsql连接数据库，首先检查主备复制状态，确认备库连接正常但延迟确实存在。随后登录备库操作系统，检查系统资源使用情况。

**观察到的现象**: OB-034, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn, (pg_current_xlog_location() - replay_lsn) AS replay_lag FROM pg_stat_replication;"
```

```sql
ssh standby_node "iostat -x 1 5"
```

```sql
ssh standby_node "df -h /gaussdb/data"
```

```sql
ssh standby_node "cat /proc/meminfo | grep -E 'MemTotal|MemFree'"
```

```sql
gsql -h standby_node -d postgres -c "SELECT pg_is_in_recovery();"
```

```sql
gsql -h standby_node -d postgres -c "SELECT * FROM dbe_perf.replication_stat;"
```

**关键发现**: 1. 主库pg_stat_replication视图显示，备库的replay_lsn持续落后，replay_lag不断增大，但WAL sender进程状态为'streaming'，连接未断开。2. 备库节点CPU和内存使用率正常。3. 备库节点的磁盘I/O监控（iostat）显示，数据盘（/dev/sdb）的await指标持续在150ms以上，util接近100%，表明磁盘I/O队列严重，响应延迟极高。4. 备库数据库目录磁盘空间充足。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-02
**排除的假设**: E1-RC-01：网络监控显示主备间网络带宽使用率和延迟正常，未发现丢包。, E1-RC-03：检查主库近期未执行超大事务，WAL生成速率平稳。

### 根因确认 [T+20m]

结合备库节点极高的磁盘I/O等待时间（await）和利用率（util），判断问题根因在于备库的存储I/O性能不足，无法及时处理主库发送过来的WAL日志流，导致回放进程被阻塞，复制延迟累积。

**确认根因**: E1-RC-02
**证据**: 1. 备库服务器iostat数据明确显示数据盘await >150ms，util=100%。2. 主库sent_lsn增长速率稳定，但备库replay_lsn增长极其缓慢，两者差值（replay_lag）的增长率与磁盘I/O延迟正相关。3. 排除网络和主库大事务因素。

### 修复措施

临时缓解：联系系统管理员，排查备库存储层的具体问题（如RAID卡策略、慢盘、并发其他I/O密集型应用）。长期解决：规划将备库迁移至I/O性能更强的存储或服务器。

**修复操作**:

- 1. 协调系统管理员检查备库服务器存储硬件状态及RAID配置。
- 2. 临时停止在备库服务器上运行的非数据库I/O密集型任务。
- 3. 评估并计划进行备库实例的硬件升级或迁移。
