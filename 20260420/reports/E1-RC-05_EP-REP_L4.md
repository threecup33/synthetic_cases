# 逻辑复制冲突与磁盘空间不足共同导致主备延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `wal_level` = `logical`
  - `max_connections` = `500`
  - `archive_mode` = `on`
  - `archive_command` = `'scp %p backup_server:/archive_path/%f'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| B3-RC-04 | RC | 大批量更新未分批执行 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库回放进程在应用逻辑复制流时，遇到主库已删除但备库仍依赖的行（例如外键约束），产生冲突。冲突未被自动处理或手动跳过，导致回放进程挂起，逻辑复制槽中的WAL位置无法推进，积压持续增加。
- **B3-RC-04** → **OB-005**: 应用执行了一个未分批次的大批量UPDATE操作，涉及数百万行，该事务长时间运行，持续持有锁并生成大量WAL日志。
- **OB-005** → **OB-012**: 长时间运行的大批量UPDATE事务持有了目标表的行锁，阻塞了其他并发事务对同一批行的访问，导致这些事务的锁等待时间超过了配置的lock_timeout参数。
- **OB-005** → **OB-025**: 长时间运行的大事务持续生成WAL日志，由于备库回放被阻塞，主库的WAL发送进程无法将已发送的WAL标记为已消费，导致pg_xlog/pg_wal目录下的WAL文件无法被及时清理，目录大小持续异常增长。
- **OB-025** → **OB-024**: WAL目录的异常增长占用了大量磁盘空间，导致存放WAL日志的文件系统使用率超过预设的告警阈值（如85%）。
- **OB-024** → **OB-037**: 归档进程尝试将WAL文件归档到远程存储时，由于本地WAL目录所在磁盘空间不足，导致归档命令（如通过archive_command调用scp或rsync）执行失败，返回非零退出码。
- **OB-038** → **OB-034**: 逻辑复制槽积压意味着备库的replay_lsn长期停滞不前，而主库的sent_lsn和flush_lsn持续增长，两者之间的差值（复制延迟）因此持续升高。
- **OB-037** → **OB-034**: 归档命令执行失败会阻止已写满的旧WAL段文件被移除。在启用了归档的配置下，这会导致主库的WAL发送进程也停止向前推进（防止未归档的WAL被覆盖），间接加剧了主备之间LSN的差距，表现为复制延迟升高。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"` 检查主备连接状态，发现 `sent_lsn`, `write_lsn`, `flush_lsn` 三者几乎一致且持续增长，但 `replay_lsn` 长期不变。同时，通过 `sar -n DEV 1 5` 监控主备间网卡流量，发现带宽利用率远未达到上限（<30%）。这表明WAL数据已成功送达备库，延迟发生在回放环节，而非网络传输环节。

### 假设 2: E1-RC-02 — 备库I/O能力不足（apply lag）

- 支持该假设的 OB: OB-034, OB-024
- 排除证据: 登录备库，使用 `iostat -x 1 5` 检查磁盘I/O状况，发现 `%util` 和 `await` 指标均处于正常水平，没有明显的I/O瓶颈。同时，检查备库的WAL回放进程状态：`gsql -d postgres -c "SELECT pid, usename, application_name, state, sync_state FROM pg_stat_activity WHERE backend_type='walsender' OR backend_type='walreceiver';"` 发现WAL接收进程状态正常。进一步查询 `dbe_perf.wait_events` 视图，未发现回放进程大量等待 `DataFileRead` 或 `WALWrite` 等I/O事件。排除了备库I/O性能导致回放慢的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主备数据库间的复制延迟持续升高，已超过30分钟，且延迟值呈线性增长趋势。同时收到备库WAL归档失败的告警。

**观察到的现象**: OB-034, OB-037

### 排查过程 [T+10m]

DBA首先登录主库，检查复制状态和系统资源。初步怀疑是网络或备库I/O问题。

**观察到的现象**: OB-034, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
sar -n DEV 1 5
```

```sql
df -h /gaussdb/data
```

**关键发现**: 1. 主备连接正常，sent/write/flush_lsn持续前进，但replay_lsn停滞。2. 网络带宽使用率正常。3. 主库WAL目录（/gaussdb/data/pg_xlog）所在磁盘使用率达92%。

**考虑的假设**: E1-RC-01, E1-RC-02
**排除的假设**: 通过网卡流量和复制状态视图排除了E1-RC-01（网络带宽不足）。通过备库I/O监控和等待事件视图排除了E1-RC-02（备库I/O不足）。

### 排查过程 [T+25m]

聚焦于主库WAL目录膨胀和备库回放停滞。检查是否有长事务或逻辑复制问题。

**观察到的现象**: OB-038, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state <> 'idle' AND backend_type <> 'parallel worker' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -h standby_ip -c "SELECT pg_last_xlog_replay_location();"
```

**关键发现**: 1. 发现一个逻辑复制槽（用于下游数据订阅），其confirmed_flush_lsn远落后于当前WAL位置。2. 主库存在一个已运行超过1小时的大规模UPDATE语句。3. 计算主备LSN差距巨大，且与逻辑复制槽的落后位置接近。

**考虑的假设**: B3-RC-04, E1-RC-05

### 根因确认 [T+40m]

深入分析备库日志和逻辑复制状态，确认根因。

**执行的命令**:

```sql
ssh standby_ip 'tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -A5 -B5 "conflict"'
```

```sql
gsql -d postgres -h standby_ip -c "SELECT * FROM pg_stat_replication WHERE application_name LIKE '%logical%';"
```

```sql
gsql -d postgres -c "SELECT relation::regclass, mode, granted, pid, query FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE mode LIKE '%Exclusive%' AND granted = true;"
```

**确认根因**: E1-RC-05, B3-RC-04
**证据**: 1. 备库日志中明确存在错误：'ERROR: duplicate key value violates unique constraint ...' 和 'CONTEXT: logical replication table synchronization worker for subscription ...'，表明逻辑复制在应用INSERT时因唯一键冲突而失败，且未配置冲突处理规则。2. 主库上确认长时间运行的UPDATE语句正在更新逻辑复制所涉及的表，该事务持有锁并阻止了某些清理操作，同时生成了海量WAL。这两个根因共同作用：逻辑复制冲突阻塞了回放进程（E1-RC-05），大事务导致WAL暴涨并占满磁盘进而引发归档失败（B3-RC-04），两者叠加导致复制延迟指标持续恶化。

### 修复措施

采取紧急措施恢复复制并清理磁盘空间，随后进行配置优化。

**修复操作**:

- 1. 在备库上，使用 `gsql -d postgres -c "ALTER SUBSCRIPTION sub1 DISABLE;"` 和 `gsql -d postgres -c "ALTER SUBSCRIPTION sub1 SET (skip_conflict = on);"` 临时跳过冲突，然后重新启用订阅。
- 2. 与业务方协调，在主库中断（kill）了长时间运行的大批量UPDATE事务。
- 3. 清理主库过期的WAL文件：先手动执行归档命令清理部分文件以释放空间，然后检查并调整 `wal_keep_segments` 参数。
- 4. 为逻辑复制订阅配置冲突处理策略（如修改为UPDATE或忽略）。
- 5. 优化批量更新业务逻辑，强制要求分批次提交并设置合理的锁超时。
