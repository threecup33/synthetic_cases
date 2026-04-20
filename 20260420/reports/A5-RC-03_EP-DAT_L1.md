# 容灾倒换后数据页校验失败：备集群数据未追齐即强行切换

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(node_standby1)`
  - `wal_keep_segments` = `1024`
  - `data_replicate_buffer_size` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-03** → **OB-034**: 由于容灾演练或故障切换需求，在备集群数据尚未完全同步（即未追齐）的情况下，强行停止了主集群的WAL发送进程，导致备集群的接收和回放LSN（Log Sequence Number）远远落后于主集群的发送LSN，复制延迟持续显示为最大值。
- **OB-034** → **OB-048**: 在备集群数据严重落后的情况下，运维人员误操作或自动化脚本错误地将其提升为主集群并对外提供服务。由于大量数据页从未被回放，其内容可能处于未初始化、部分写入或旧版本状态。当新写入的查询访问这些数据页时，GaussDB的checksum校验机制检测到页内容与存储的checksum值不匹配，从而触发数据页checksum校验失败错误。

## 诊断过程

### 告警触发 [T+0m]

在完成一次计划内的容灾倒换演练，将业务流量从原主集群切换到原备集群（新主）后不久，监控系统告警显示新主集群的数据库日志中出现大量 'invalid page in block' 和 'checksum verification failed' 错误。部分业务查询开始返回 'XX001: invalid page header in block' 错误，导致应用报错。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先登录新主集群，检查数据库日志确认checksum错误。随后检查集群状态和复制关系，发现原主集群已关机，新主集群为单点运行。尝试查询关键业务表时，在特定数据块上复现了checksum错误。接着，DBA检查倒换前的监控历史，以了解备集群的状态。

**观察到的现象**: OB-048, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.global_replication_status;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-2024-*.log | grep -E '(checksum|invalid page)'
```

```sql
检查监控历史：倒换前1小时备集群的 `replay_lag` 指标
```

**关键发现**: 1. 当前集群无复制流。2. 数据库日志确认了数据页checksum错误。3. 从监控历史发现，在倒换命令执行前，备集群的复制延迟（replay_lag）高达数小时，且呈现持续升高趋势，并未收敛。

**考虑的假设**: A5-RC-03, D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：检查服务器硬件日志（如dmesg, smartctl）未发现磁盘告警。错误集中在特定表的部分数据块，非全盘随机，不符合典型硬件故障模式。, D2-RC-04（存储层静默错误）：环境使用企业级存储并有定期巡检，近期无异常。且错误与倒换操作时间点强相关，静默错误通常无此时间关联性。

### 根因确认 [T+45m]

结合倒换前的高延迟告警和倒换后的checksum错误，DBA推断根本原因是在备集群数据严重落后（未追齐）的情况下执行了倒换。为了证实，DBA尝试从归档日志中恢复数据。

**确认根因**: A5-RC-03
**证据**: 1. 查询倒换时刻的WAL归档记录：`gsql -c "SELECT * FROM pg_catalog.pg_stat_archiver WHERE last_archived_time > (now() - interval '2 hours');"` 显示倒换前归档正常。2. 在新主集群上，尝试对报错表执行 `pg_checksums` （或使用gs_check工具）进行离线校验，确认大量页面checksum失败。3. 最关键证据：从运维平台的操作日志中确认，执行倒换的自动化脚本跳过了“检查备库复制延迟是否低于阈值”这一关键步骤，直接发出了提升备库为主的命令。这直接导致了 A5-RC-03（备集群数据未追齐主集群）的发生。

### 修复措施

立即停止向新主集群写入数据。从完好的备份和持续的WAL归档中，重建一个新的备集群。待新备集群数据追齐后，将其提升为新的主集群，恢复业务。修复倒换脚本，强制增加对 `replay_lag` 和 `sync_state` 的检查，只有同步状态为‘Sync’且延迟低于可接受阈值（如5分钟）时，才允许执行倒换操作。

**修复操作**:

- 停止应用连接，将新主集群置为只读。
- 使用最新的物理全量备份（gs_basebackup）和归档WAL，搭建新的数据节点。
- 启动新的数据节点作为备库，追赶数据。
- 使用 cm_ctl 工具进行主备切换，将数据完整的新节点设为主库。
- 修改并测试容灾倒换自动化脚本，增加预检查环节：`gsql -c "SELECT replay_lag FROM dbe_perf.global_replication_status;"` 并判断延迟。
