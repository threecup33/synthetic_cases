# 并发I/O负载与autovacuum失效共同导致业务查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `autovacuum` = `off`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发的大量数据导入和备份任务同时发起大量磁盘读写请求，超出存储子系统处理能力，导致I/O队列深度增加，await时间飙升。
- **B1-RC-03** → **OB-007**: autovacuum被错误禁用，导致UPDATE/DELETE操作产生的死元组无法被及时清理，死元组比例持续累积超过健康阈值。
- **OB-007** → **OB-021**: 高比例的死元组导致表膨胀，每次checkpoint需要刷脏的数据页增多，同时autovacuum不工作，清理工作也由checkpoint间接触发，导致checkpoint频率异常升高。
- **OB-021** → **OB-028**: 频繁的checkpoint进程与业务查询、数据导入等任务争抢磁盘I/O资源，进一步加剧了磁盘I/O等待时间（await）。
- **OB-028** → **OB-031**: 持续高企的磁盘I/O等待时间直接表现为存储读写延迟（如iostat中的await和svctm指标）的显著增加。
- **OB-031** → **OB-002**: 存储读写延迟高，导致需要大量磁盘I/O的操作（如排序、Hash连接因work_mem不足而溢出到磁盘）执行缓慢，temp files生成和读写时间显著延长。
- **OB-002** → **OB-005**: 由于磁盘排序/Hash溢出操作严重依赖慢速的磁盘I/O，这些操作在I/O高延迟下几乎停滞，导致相关SQL语句长时间处于running状态但无进展。
- **OB-005** → **OB-004**: 大量关键业务查询因等待I/O而长时间挂起，无法返回结果，从应用视角看，整体查询响应时间（P99/P999）出现异常升高，触发应用超时告警。

## 误导假设

### 假设 1: B2-RC-01 — 等待行锁被其他事务阻塞

- 支持该假设的 OB: OB-005, OB-010
- 排除证据: DBA通过gsql连接数据库，查询`dbe_perf.wait_events`视图，发现大量等待事件为`DataFileRead`和`DataFileWrite`，而非`Lock`相关事件。同时查询`pg_locks`和`pg_stat_activity`，未发现长时间持有行锁的阻塞事务。排除了锁等待导致语句Hang的假设。

### 假设 2: B2-RC-03 — 客户端未读取结果致发送缓冲区满

- 支持该假设的 OB: OB-005
- 排除证据: DBA检查了应用连接池配置和网络监控，未发现异常。通过`netstat -anp | grep gaussdb`检查数据库端连接状态，发送队列（Send-Q）未出现持续积压。同时，在数据库端使用`pg_cancel_backend()`取消一个Hang住的查询后，客户端立即收到了连接中断的错误，说明发送通道是通的，排除了客户端未读取结果的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易接口P99响应时间从平时的200ms飙升至15秒以上，大量请求超时。用户投诉业务卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话和等待事件。

**观察到的现象**: OB-005, OB-007

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT relname, n_dead_tup, n_live_tup, round(n_dead_tup::float/(n_dead_tup+n_live_tup+1)*100,2) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 10000 ORDER BY dead_ratio DESC LIMIT 10;"
```

**关键发现**: 发现大量活跃查询状态为`active`，等待事件多为`DataFileRead`。同时发现多个核心业务表的死元组比例（dead_ratio）超过40%，远超10%的健康阈值。

**考虑的假设**: B2-RC-01
**排除的假设**: B2-RC-01 (通过检查等待事件和锁信息排除)

### 排查过程 [T+15m]

怀疑I/O瓶颈。检查操作系统级I/O状态，并查看数据库checkpoint和临时文件情况。同时检查autovacuum状态。

**观察到的现象**: OB-028, OB-021, OB-002

**执行的命令**:

```sql
iostat -xmt 1
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean FROM dbe_perf.stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='myapp';"
```

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

**关键发现**: iostat显示磁盘`await`持续在150ms以上，`%util`接近100%。数据库`checkpoints_req`（请求的检查点）在过去5分钟内激增。`temp_files`数量也在快速增长。关键发现：`autovacuum`参数显示为`off`。进一步询问得知，凌晨有大规模数据导入和定时全量备份任务同时在进行。

**考虑的假设**: B2-RC-03, B1-RC-03
**排除的假设**: B2-RC-03 (通过检查网络和连接状态排除)

### 根因确认 [T+30m]

综合分析所有证据，确认根因。

**确认根因**: B2-RC-02, B1-RC-03
**证据**: 1. 根因一(B2-RC-02)：并发的大数据导入和gs_basebackup备份任务产生了极高的顺序读写负载，与业务查询的随机读写混合，彻底压垮了存储I/O子系统，导致所有依赖磁盘的操作严重延迟。这是导致语句Hang和响应时间飙升的直接驱动力。2. 根因二(B1-RC-03)：数据库`autovacuum`被错误关闭，导致死元组无法清理，表膨胀并引发频繁的检查点，这些检查点进程进一步加剧了I/O竞争，形成了恶性循环。两个根因共同作用，汇聚成查询性能灾难。

### 修复措施

采取紧急措施缓解问题，并实施长期优化。

**修复操作**:

- 1. 紧急协调暂停非关键的数据导入任务和备份任务，立即降低I/O负载。
- 2. 在业务低峰期，通过gsql手动执行`VACUUM ANALYZE`对死元比例最高的表进行紧急清理。
- 3. 修改数据库参数文件(postgresql.conf)，将`autovacuum`设置为`on`，并适当调优`autovacuum_vacuum_cost_limit`和`autovacuum_naptime`参数。执行`gs_ctl reload`使参数生效。
- 4. 建议运维团队将大数据导入、全量备份等重I/O操作安排在相互错开的时间窗口，并评估存储升级方案。
