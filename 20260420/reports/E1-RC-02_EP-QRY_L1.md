# 备库磁盘I/O瓶颈导致复制延迟，进而引发应用查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `recovery_max_workers` = `4`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库节点的磁盘I/O性能（如IOPS、吞吐量）低于主库WAL日志生成速率，导致备库回放进程（WAL receiver/apply）无法及时消费和回放接收到的WAL日志，sent_lsn与replay_lsn之间的差距持续扩大。
- **OB-034** → **OB-004**: 应用配置了读写分离，将部分只读查询路由至备库。由于备库复制延迟高，这些查询读取到的数据是过时的旧版本，当查询需要访问最近被修改但尚未在备库回放的数据时，会因等待数据可见性而阻塞，导致响应时间显著升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个面向用户的只读查询页面响应时间从正常的200ms内飙升至5秒以上，部分查询触发应用侧超时。告警集中在上午业务高峰时段。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活跃会话和资源使用情况。发现主库负载正常，CPU、内存、I/O均在合理范围内。怀疑问题可能出在负责处理只读流量的备库上。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND application_name NOT LIKE '%gs_clean%' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat WHERE node_name = 'dn_6001_6002';"
```

```sql
iostat -x 1 5
```

**关键发现**: 主库pg_stat_activity中未发现明显慢查询。主库iostat显示磁盘utilization约30%，await正常。

**考虑的假设**: B1-RC-01, C1-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：主库执行计划正常，且问题具有时段性，非全时段慢。, C1-RC-01 (CPU使用率高)：主库CPU使用率监控显示峰值仅60%，未达瓶颈。

### 排查过程 [T+15m]

DBA登录备库进行检查。首先确认备库状态和复制延迟。发现备库回放严重落后。同时观察到备库磁盘I/O等待非常高。

**观察到的现象**: OB-034, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 26000 -h standby_host -c "SELECT sender_sent_location, receiver_replay_location, (sender_sent_location - receiver_replay_location) AS delay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -h standby_host -c "SELECT pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
ssh standby_host "iostat -x 1 5"
```

```sql
ssh standby_host "df -h /gaussdb/data"
```

**关键发现**: 查询显示备库replay_lsn落后主库sent_lsn约2GB（持续增长）。备库iostat显示磁盘utilization持续在98%以上，await高达200ms以上，表明磁盘I/O是瓶颈。磁盘使用率未满。备库pg_stat_activity中有大量处于‘active’状态的只读查询，其query_start时间较早，说明查询执行被挂起。

**考虑的假设**: E1-RC-01, E1-RC-03, E1-RC-02
**排除的假设**: E1-RC-01 (网络带宽不足)：主备间网络监控显示带宽使用率未饱和，ping延迟正常。, E1-RC-03 (大事务致WAL日志量突增)：检查主库近期未执行超大规模事务，WAL生成速率相对平稳。

### 根因确认 [T+25m]

结合备库极高的磁盘I/O等待和持续增长的复制延迟，确认根因为备库存储I/O性能不足，无法跟上主库的WAL产生速率，导致应用查询因读取陈旧数据而等待。

**确认根因**: E1-RC-02
**证据**: 1. 备库`iostat`输出显示磁盘`%util`持续>98%，`await`>200ms，是明确的I/O瓶颈指标。2. `pg_stat_get_wal_senders`视图显示`delay_lsn`持续线性增长，与I/O瓶颈时间点吻合。3. 问题在业务高峰（写入量增大，WAL生成加速）时出现，符合I/O能力不足的特征。

### 修复措施

临时缓解：在应用层暂时将部分关键只读查询切回主库，降低对高延迟备库的依赖。长期修复：对备库存储进行升级或优化，例如更换为更高性能的SSD，调整I/O调度策略，并考虑增加只读备库分摊压力。

**修复操作**:

- 联系应用团队修改数据源配置，将超时敏感查询路由至主库。
- 协调基础设施团队，对备库节点存储进行性能评估与升级规划。
- 监控复制延迟指标，待备库I/O性能提升后观察延迟是否收敛。
