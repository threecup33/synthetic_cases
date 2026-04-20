# 容灾倒换演练因备库数据延迟而失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-03** → **OB-037**: 备集群因网络或存储问题，无法及时从主集群拉取并应用WAL日志，导致主集群的归档进程因备集群接收缓慢而阻塞，最终归档命令因超时或资源不足而执行失败。
- **OB-037** → **OB-035**: 归档命令持续失败，导致主集群的WAL日志无法被及时清理，pg_wal目录空间持续增长。当空间接近耗尽时，主库的WAL sender进程因无法写入新的WAL日志而被迫断开与备库的连接。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断，备库无法接收新的WAL日志进行回放。即使WAL sender进程后续自动重连，备库的replay_lsn与主库的sent_lsn之间的差距（复制延迟）也会持续累积并升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示生产主库与容灾备库之间的复制延迟（replay_lag）持续升高，已超过30分钟，且告警无法自动恢复。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录主库，检查复制状态和WAL发送情况。发现WAL sender进程状态异常。

**观察到的现象**: OB-035, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE query LIKE '%walsender%';"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(archive|WAL)'
```

**关键发现**: pg_stat_replication视图中，备库对应的WAL sender进程状态为'startup'，且sent_lsn长时间未更新。数据库日志中频繁出现'archive command failed'和'could not send data to WAL stream'的错误信息。

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01：检查主备网络连通性（ping, telnet）正常，排除网络中断导致数据未同步。

### 根因确认 [T+30m]

DBA登录容灾备库，检查其数据回放状态和资源使用情况，发现根本问题在于备库自身。

**确认根因**: A5-RC-03
**证据**: 在备库执行 `gsql -d postgres -c 'SELECT pg_last_xlog_replay_location(), pg_current_xlog_location();'` 并与主库的 `pg_current_xlog_location()` 对比，发现差距极大。检查备库I/O状态（iostat）发现其磁盘util持续100%，await异常高。进一步调查发现，备库所在主机的存储子系统在演练前已存在性能瓶颈，导致其应用WAL日志的速度远低于主库产生WAL的速度，数据长期无法追齐。主库的归档命令因备库接收慢而堆积阻塞失败，进而影响了WAL发送进程。

### 修复措施

修复备库存储性能问题，并重新同步数据。

**修复操作**:

- 暂停对备库产生压力的其他任务。
- 联系存储团队修复备库存储性能问题。
- 问题修复后，在备库执行 `gs_ctl build -D /gaussdb/data -b full` 进行全量重建，以确保数据完全一致。
- 重建完成后，重新配置主备复制，并持续监控复制延迟直至恢复正常。
