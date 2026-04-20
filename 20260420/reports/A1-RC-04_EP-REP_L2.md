# 主DN数据文件损坏导致进程异常退出及主备切换延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `*`
  - `recovery_time_target` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: 主DN（Primary）上的某个关键数据文件（如表文件、WAL段文件）发生物理损坏。当数据库进程尝试读取或写入该损坏的文件区域时，会触发I/O错误，导致进程无法继续正常运行，最终引发进程崩溃或异常退出。
- **OB-056** → **OB-040**: 主DN进程异常退出后，集群管理组件（CM）通过心跳机制检测到该DN节点已无响应。在连续多次心跳超时后，CM判定该DN节点已下线，并更新集群状态。
- **OB-040** → **OB-034**: CM检测到主DN下线后，会触发高可用切换流程，尝试将备DN（Standby）提升为新主。在切换完成前，集群处于无主状态，无法处理新的写事务，导致备库无法接收到新的WAL日志，复制延迟（sent_lsn - replay_lsn）会持续增长。即使切换完成，备库也需要时间追平切换期间产生的WAL日志，延迟会在一段时间内持续存在。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过设定的5分钟阈值。告警信息显示备库的WAL replay进程已停止推进。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录备库，使用gsql连接数据库，查询复制状态。发现sent_lsn与replay_lsn差距巨大且sent_lsn长时间未更新。尝试连接主库失败。通过SSH登录主库服务器，发现GaussDB进程已不存在。检查集群管理状态。

**观察到的现象**: OB-034, OB-040, OB-043

**执行的命令**:

```sql
# 在备库查询复制状态
```

```sql
gsql -d postgres -c "SELECT pid, state, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
# 检查主库进程
```

```sql
ps aux | grep gaussdb
```

```sql
# 查看集群状态
```

```sql
cm_ctl query -Cvd
```

**关键发现**: 1. 备库pg_stat_get_wal_senders视图中，sender_sent_location长时间未变化，receiver_replay_location停滞不前，state为'startup'。2. 主库服务器上无gaussdb进程。3. cm_ctl查询结果显示主DN状态为'Down'，集群状态为'Degraded'（降级）。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-04
**排除的假设**: A1-RC-02（网络分区）：检查主备节点间网络（ping, ssh），发现网络连通性正常，排除网络分区。, A1-RC-03（存储硬件故障）：初步检查主库磁盘SMART信息（smartctl -a /dev/sdX），未报告严重硬件错误。

### 根因确认 [T+15m]

检查主库数据库日志（$GAUSSLOG/pg_log/），寻找进程退出的原因。发现日志中存在PANIC级别的错误，指示在读取某个特定数据文件时发生校验和（checksum）错误或I/O错误。尝试以只读模式启动主库进程进行验证。

**执行的命令**:

```sql
# 查看主库最新数据库日志
```

```sql
tail -100 $GAUSSLOG/pg_log/postgresql-*.log | grep -E "PANIC|FATAL|ERROR.*file"
```

```sql
# 尝试以恢复模式启动主库（不对外服务）
```

```sql
gs_ctl start -D $GAUSSDATA -M standby
```

**确认根因**: A1-RC-04
**证据**: 主库日志文件中发现关键错误："PANIC: invalid page in block XXX of relation base/16384/12345" 或 "FATAL: could not read from file \"pg_xlog/0000000100000001000000F2\" at offset 8192: Input/output error"。这表明特定数据页或WAL文件存在物理损坏。尝试以standby模式启动也因读取相同损坏区域而失败，确认了数据文件损坏是根本原因。

### 修复措施

由于主DN数据文件损坏且无法启动，决定执行故障切换，将备库提升为新的主库。之后从新主库重建损坏的旧主节点。

**修复操作**:

- 1. 使用cm_ctl执行手动切换，将备DN提升为主DN：`cm_ctl switchover -n <备节点ID> -D $GAUSSDATA`。
- 2. 验证新主库可正常读写，应用连接切换到新主库。
- 3. 清理旧主库损坏的数据目录：`rm -rf $GAUSSDATA`。
- 4. 使用gs_basebackup从新主库全量备份数据到旧主节点：`gs_basebackup -D /path/to/new_data -h <新主IP> -p <端口> -U replication`。
- 5. 配置旧主库为新的备库，并启动同步复制。
- 6. 后续计划对存储进行更深入的检查和修复。
