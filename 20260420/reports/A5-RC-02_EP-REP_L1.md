# 容灾倒换脚本配置错误致备库拒接，主备复制延迟持续攀升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(*)`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中配置的备DN接管触发条件（如同步状态、数据一致性检查）过于严格或不正确，导致备DN在满足实际接管条件时仍拒绝执行提升为主的操作。
- **OB-055** → **OB-034**: 备DN拒绝接管，导致原主DN在发生故障后，集群无法自动完成主备切换。原主DN进程可能已异常或hang住，WAL发送进程（WAL sender）停止工作，但备库仍在尝试连接和请求WAL日志，由于没有新的WAL日志产生，备库的replay_lsn无法推进，与sent_lsn（或主库的flush_lsn）的差距持续拉大，表现为复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产主备集群间的复制延迟（replay lag）持续升高，已超过10分钟，且延迟曲线呈线性增长趋势。同时，业务侧反馈部分只读查询响应变慢。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录备库，通过gsql连接检查复制状态。发现WAL发送进程存在，但sent_lsn与flush_lsn长时间未变化，而备库的replay_lsn持续落后。尝试连接主库，发现主库gsql连接非常缓慢，但并未完全拒绝。检查集群管理状态。

**观察到的现象**: OB-034, OB-043

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_current_wal_flush_lsn();"
```

```sql
gsql -h <primary_ip> -d postgres -p 26000 -c "SELECT 1;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. 备库上`pg_stat_replication`视图显示，WAL sender进程状态为`startup`，`sent_lsn`、`write_lsn`、`flush_lsn`均固定在一个值上超过10分钟，而`replay_lsn`已追平该值，延迟计算为`flush_lsn`与`replay_lsn`之差，因此延迟持续增长是因为主库未发送新WAL。2. 直接连接主库IP，SQL执行超时。3. `cm_ctl query`显示集群状态为`Degraded`，主DN状态为`Unknown`，备DN状态为`Standby`。这表明主DN可能已故障，但备DN未提升为主。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-02
**排除的假设**: A5-RC-01 (容灾网络中断致数据未同步)：检查备库与主库的网络连通性（ping, telnet端口）正常，且WAL sender进程仍存在，并非网络断开导致的进程消失。, A5-RC-03 (备集群数据未追齐主集群)：查询显示备库的replay_lsn已追平最后接收到的flush_lsn，不存在数据未追齐的情况。

### 根因确认 [T+20m]

聚焦于备DN为何在集群降级、主DN状态未知的情况下拒绝接管。检查集群自动倒换的日志和配置。发现用于容灾自动倒换的脚本（由crontab或CM回调触发）中，有一项数据一致性检查的配置错误。

**确认根因**: A5-RC-02
**证据**: 查看容灾倒换脚本日志（`/path/to/switchover.log`），发现最近一次自动触发倒换时，脚本因检查条件 `CHECK_DATA_CONSISTENCY='STRICT'` 而失败退出，该配置本应为 `CHECK_DATA_CONSISTENCY='FAST'`。脚本中的错误配置导致其要求进行一次耗时的全量数据校验，而在主库疑似hang住的情况下该校验无法完成，从而脚本判断条件不满足，未向备库发出接管指令。手动模拟脚本逻辑执行 `gs_ctl failover -D /path/to/standby/data` 被拒绝，提示需要先通过一致性检查。

### 修复措施

1. 立即手动执行强制故障转移。2. 修正容灾倒换脚本中的错误配置。3. 验证新主库服务正常后，修复原主库问题并将其重建为新备库。

**修复操作**:

- 在备库数据目录下，使用 `gs_ctl failover -D /path/to/standby/data -m immediate` 命令强制提升备库为主库。
- 修改容灾倒换脚本，将 `CHECK_DATA_CONSISTENCY` 参数从 `'STRICT'` 更正为 `'FAST'`，并重新测试脚本功能。
- 通过 `cm_ctl switchover -n <new_primary_node_id>` 通知集群管理器更新拓扑。
- 业务应用验证读写功能正常后，对原主DN进行故障排查、修复，并使用 `gs_basebackup` 将其重建为新的备库。
