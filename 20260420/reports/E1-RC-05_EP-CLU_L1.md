# 逻辑复制冲突阻塞回放致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `wal_level` = `logical`
  - `max_connections` = `1000`
  - `recovery_max_timeout` = `10min`
  - `enable_slot_log` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-05** → **OB-034**: 备库在应用逻辑复制流时，遇到主库已删除但备库仍在查询的数据行，产生‘找不到元组’的复制冲突。由于未配置冲突处理规则，备库的WAL回放进程（walsender/walreceiver）被阻塞，无法继续应用后续的WAL日志，导致主备之间的LSN差距持续拉大，复制延迟不断升高。
- **OB-034** → **OB-041**: 集群管理器（CM）持续检测到备库复制延迟超过预设的故障切换阈值（例如，recovery_max_timeout）。CM判定主备数据同步已不可靠，为防止脑裂和数据不一致，自动触发保护机制，将整个集群状态置为‘不可用’，停止所有读写服务，等待人工介入。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产GaussDB集群状态为‘不可用’。所有业务应用连接数据库均失败，返回‘无法连接到服务器’错误。集群管理界面显示集群服务已停止。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到集群任一节点，使用cm_ctl工具检查集群状态。发现CM服务运行正常，但数据库实例状态异常。进一步检查主备同步状态。

**观察到的现象**: OB-034

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d).log
```

**关键发现**: 1. cm_ctl显示集群状态为‘Unavailable’。2. 主库pg_stat_replication视图中，备库的replay_lsn长时间停滞不前，与sent_lsn差距巨大，sync_state为‘async’，但state仍为‘streaming’。3. 计算出的replication_lag超过30分钟并持续增长。4. 检查备库日志（通过主库或直接登录备库），发现大量错误日志：‘ERROR: could not find tuple with OID xxx in table yyy’，表明逻辑复制回放时遇到数据行缺失冲突。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03, E1-RC-05
**排除的假设**: E1-RC-01: 网络监控显示主备间带宽使用率正常，无丢包。, E1-RC-02: 备库服务器监控显示磁盘I/O利用率、await指标正常，排除I/O瓶颈。, E1-RC-03: 查询主库近期无超大事务（SELECT * FROM dbe_perf.transactions WHERE xact_start > now() - interval '1 hour';），WAL生成速率平稳。

### 根因确认 [T+25m]

聚焦于备库日志中的逻辑复制冲突错误。确认冲突原因及对集群状态的影响路径。

**确认根因**: E1-RC-05
**证据**: 1. 备库错误日志明确显示‘could not find tuple’错误，这是典型的逻辑复制冲突。2. 查询pg_replication_slots，确认逻辑复制槽的confirmed_flush_lsn也停滞不前，与备库replay_lsn位置一致，证明回放进程在此冲突点卡住。3. 经与开发团队确认，业务存在一个特殊场景：在极短时间内对同一行数据执行了‘主库删除 -> 备库复杂查询（涉及该行）’的操作。由于逻辑复制是异步的，备库查询时该行尚未被删除，但随后应用删除WAL时，备库上该行可能因缓存或事务快照原因已不可见，导致冲突。4. 集群配置了recovery_max_timeout，当CM检测到备库延迟超过此阈值时，自动将集群置为不可用状态，以防止在数据不一致的情况下进行故障切换。

### 修复措施

处理逻辑复制冲突，恢复集群服务。

**修复操作**:

- 1. 在备库上，使用gsql连接到数据库，执行：`SELECT pg_replication_origin_advance('逻辑复制源名称', '冲突WAL位置的下一LSN');` 手动跳过冲突的事务点。此操作需谨慎评估数据一致性影响。
- 2. 配置逻辑复制冲突处理参数：在备库的postgresql.conf中设置 `max_logical_replication_workers=4` 并重启，以增加处理能力。同时，评估并设置合适的 `logical_decoding_work_mem`。
- 3. 为规避此类冲突，建议应用优化查询逻辑，避免在备库上查询即将被逻辑复制更改的‘临界’数据，或使用同步逻辑复制。
- 4. 使用cm_ctl手动启动集群服务：`cm_ctl start`。
- 5. 验证主备同步状态恢复，复制延迟降为0。
