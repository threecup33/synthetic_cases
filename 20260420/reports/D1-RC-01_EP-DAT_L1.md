# 主备切换后旧主未停引发脑裂，导致备库回放损坏WAL并触发数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_replicate_buffer_size` = `16MB`
  - `wal_receiver_connect_timeout` = `60s`
  - `enable_data_replicate` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-01** → **OB-034**: 主备切换后，旧主节点因网络分区或进程hang未完全停止，仍以主库身份接受写入，导致新旧主库数据分叉，备库无法同时追赶两个数据源，复制延迟持续升高。
- **OB-034** → **OB-048**: 备库在追赶高延迟的WAL日志时，可能因网络问题或日志传输错误，接收到损坏的WAL数据块。当这些损坏的WAL被回放并写入数据页后，导致数据页的checksum值与存储的内容不匹配，触发校验失败。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统触发告警，显示备库节点出现数据页checksum校验失败错误。告警信息包含具体的表空间OID、数据文件OID和块号。同时，应用侧反馈从备库读取某些表的数据时偶现错误。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录备库节点，首先检查数据库日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），确认了checksum错误的具体位置。随后检查主备复制状态。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT local_role, db_state, sync_state FROM pg_stat_get_stream_replications();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT sender_pid, sender_sent_location, receiver_replay_location, sync_state FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_size_pretty(pg_xlog_location_diff(sender_sent_location, receiver_replay_location)) AS replication_lag FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 查询显示备库的replay_lsn严重落后于主库的sent_lsn，复制延迟高达数GB。cm_ctl查询显示集群当前有一个主库（node1）和一个备库（node2），但历史告警显示约30分钟前发生过一次由网络抖动触发的自动切换，原主库为node3。

**考虑的假设**: D2-RC-01, D1-RC-01
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）被排除，因为checksum错误集中在特定时间段写入的数据页，且系统硬件SMART检测无异常。

### 根因确认 [T+45m]

DBA登录原主库节点（node3）进行排查，发现该节点数据库进程仍在运行，并且有应用连接在持续写入。检查node3的复制状态，发现其WAL发送进程已断开。对比node1和node3上同一张关键业务表的最新数据，发现数据不一致。

**确认根因**: D1-RC-01
**证据**: 1. 通过 `ps aux | grep gaussdb` 和 `gs_ctl status -D /gaussdb/data/dn1` 确认node3的数据库进程仍在运行且状态为“Primary”。2. 在node3上执行 `SELECT count(*) FROM key_business_table;` 与在node1上执行相同查询，结果不一致。3. 检查node3的pg_log，发现切换时刻有“FATAL: terminating walreceiver process due to administrator command”日志，但随后有新的客户端连接和DML操作日志，证明其在“被切换”后并未停止服务，形成了双主。4. 备库（node2）的日志显示，在切换后的一段时间内，其WAL接收源在node1和node3之间出现过跳动，并伴随“invalid record length”等WAL接收错误，时间点与checksum错误的数据页写入时间吻合。

### 修复措施

立即停止脑裂的旧主节点（node3），以新主（node1）的数据为准重建受损的备库（node2），并修复导致切换后旧主未完全停止的故障（如网络配置、进程监控脚本问题）。

**修复操作**:

- 在node3上执行 `gs_ctl stop -D /gaussdb/data/dn1 -m immediate` 强制停止旧主进程。
- 在node2（备库）上执行 `gs_basebackup -D /gaussdb/data/dn1_bak -h node1 -p 26000 -U replica -c fast` 从当前有效主库node1获取全量备份。
- 停止node2原实例，用新备份替换数据目录，修改recovery.conf指向node1，重启node2作为新备库。
- 审查并加固集群管理软件（CM）的故障切换流程，确保切换时对旧主库执行强制停止命令，并增加切换后双主检测机制。
