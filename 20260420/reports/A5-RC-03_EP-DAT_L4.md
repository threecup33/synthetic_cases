# 容灾倒换因备库数据延迟与主库表膨胀触发数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-DAT_L4` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `max_connections` = `1000`
  - `wal_keep_segments` = `1024`
  - `data_checksums` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-03** → **OB-034**: 容灾演练时，主集群持续有大量数据写入，而备集群因网络带宽或I/O能力限制，无法及时应用WAL日志，导致sent_lsn与replay_lsn差距持续拉大，复制延迟升高。
- **OB-034** → **OB-035**: 由于复制延迟过高，备库长时间无法确认WAL接收，主库的WAL sender进程因等待备库确认而超时，最终被操作系统或数据库内核断开连接。
- **OB-035** → **OB-043**: 主备复制连接断开后，集群管理器（CM）检测到备库状态异常，触发集群降级保护机制，将备库标记为不可用，集群进入降级运行状态（仅主库可读写）。
- **B1-RC-03** → **OB-007**: 主库上autovacuum被错误禁用，导致UPDATE/DELETE操作产生的死元组无法被及时清理，死元组比例持续攀升，远超autovacuum_vacuum_scale_factor阈值。
- **OB-007** → **OB-025**: 高比例的死元组导致表膨胀，后续的DML操作（尤其是UPDATE）需要修改更多的数据页，产生远超正常水平的WAL日志量，使得pg_xlog/pg_wal目录大小异常快速增长。
- **OB-025** → **OB-049**: WAL日志的异常快速增长占用了大量存储空间，并可能影响事务提交效率。同时，由于autovacuum未工作，冻结事务ID（freeze）操作也无法进行，导致数据库中最早的事务年龄（XID age）不断增长，逼近事务ID回卷的危险阈值。
- **OB-049** → **OB-048**: 当XID age接近回卷阈值时，数据库会进入紧急模式，强制进行全库范围的FREEZE操作。此操作会密集地读写大量数据页。在数据页因长期未维护（如autovacuum缺失）而存在潜在逻辑错误或存储静默损坏的情况下，这种高强度的全库扫描和修改触发了checksum校验失败。
- **OB-043** → **OB-048**: 集群降级后，容灾倒换流程自动启动，试图将备库提升为新主。但由于备库数据未追齐（OB-034的根源），提升过程中需要从旧主（或归档）恢复缺失的WAL，在应用这些WAL日志修复数据页时，发现了与当前备库数据页状态不一致的checksum错误。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: DBA使用 `ping` 和 `gs_ctl query -D /path/to/data` 检查主备间网络连通性和复制状态，发现网络延迟和丢包率正常。进一步查询 `pg_stat_replication` 视图，显示 `sent_lsn` 和 `write_lsn` 持续增长，只是 `flush_lsn` 和 `replay_lsn` 增长缓慢，证明网络链路通畅，WAL可以发送到备库，问题在于备库的应用（I/O）能力，而非网络传输中断。

### 假设 2: A5-RC-02 — 倒换脚本配置错误

- 支持该假设的 OB: OB-043, OB-048
- 排除证据: DBA检查了容灾管理平台日志和倒换脚本的配置参数（如 `recovery_target`、`primary_conninfo`），并与标准配置模板对比，未发现错误。手动执行倒换脚本中的关键命令 `gs_ctl failover -D /path/to/standby_data` 可以成功执行，但同样报出数据页错误，证明问题不在于脚本配置，而在于底层数据状态。

## 诊断过程

### 告警触发 [T+0m]

DBA在监控平台收到两条紧急告警：1) 容灾演练倒换失败，备库提升过程中报告数据页checksum校验失败。2) 主库巡检报告XID age超过19亿，接近告警阈值。

**观察到的现象**: OB-048, OB-049

### 排查过程 [T+15m]

DBA首先登录容灾管理平台，查看倒换失败日志，确认错误信息为“invalid page in block XXX of relation base/XXX/XXX”。同时，通过cm_ctl查询集群状态，发现集群已降级，备库状态为“Unknown”。DBA开始排查可能导致数据不一致和倒换失败的常见原因。

**观察到的现象**: OB-043, OB-035, OB-007, OB-025

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /path/to/gs_log/omm/om/gs_local-*.log
```

```sql
gsql -p 5432 -c "SELECT pid, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -p 5432 -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup),3) as dead_ratio FROM pg_stat_user_tables WHERE n_dead_tup > 0 ORDER BY dead_ratio DESC LIMIT 5;"
```

**关键发现**: 1. 集群状态为降级（Degraded）。2. 主库的pg_stat_replication中已无备库记录，表明复制连接已断。3. 主库多个核心业务表的死元组比例超过50%。4. 主库WAL目录使用率超过85%。

**考虑的假设**: A5-RC-01, A5-RC-02, A5-RC-03
**排除的假设**: A5-RC-01 (通过检查网络和复制发送进度排除), A5-RC-02 (通过检查脚本配置和手动执行排除)

### 根因确认 [T+60m]

排除网络和脚本问题后，DBA深入分析数据不一致的根源。检查主库的autovacuum设置和历史运行记录，并尝试分析倒换前备库的复制延迟情况。通过历史监控数据回溯，发现了关键时间线。

**执行的命令**:

```sql
gsql -p 5432 -c "SHOW autovacuum;"
```

```sql
gsql -p 5432 -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
gsql -p 5432 -c "SELECT * FROM dbe_perf.global_redo_stat;"
```

```sql
查看监控系统中备库 `replay_lag` 的历史曲线图
```

**确认根因**: A5-RC-03, B1-RC-03
**证据**: 1. 主库 `autovacuum=off`，且 `pg_stat_user_tables` 显示最后一次 `last_autovacuum` 为两周前，证实autovacuum长期未工作（B1-RC-03）。2. 监控历史显示，在容灾演练开始前3小时，备库的复制延迟已开始从几分钟逐渐增长到数小时，并在倒换前达到峰值（A5-RC-03）。3. 主库最大数据库的XID age已达到19.5亿。结合死元比例高和WAL目录大的现象，表明系统长期处于非健康状态，最终在强制FREEZE和倒换恢复数据时暴露出数据页checksum问题。

### 修复措施

由于主库数据页已损坏，且备库数据不完整，无法直接倒换。采取以下修复措施：

**修复操作**:

- 1. 暂停主库所有非核心写入业务。
- 2. 在主库上，紧急手动执行VACUUM FREEZE对关键高龄表进行操作，并逐步开启autovacuum。
- 3. 使用 `gs_basebackup` 从主库重新搭建一个全新的备库，确保数据基线一致。
- 4. 建立复制后，密切监控复制延迟和备库应用状态。
- 5. 待新备库数据追齐且稳定后，更新容灾配置，将新备库纳入容灾体系。
- 6. 修复后，将主库 `autovacuum` 参数改为 `on`，并优化 `autovacuum_vacuum_scale_factor` 等参数。
