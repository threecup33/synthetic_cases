# 因gs_basebackup参数配置错误导致归档失败并引发主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /data/archive/%f`
  - `wal_keep_segments` = `1024`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-03** → **OB-037**: 使用 `gs_basebackup` 进行物理备份时，错误地将 `--xlog-method=stream` 参数配置为 `--xlog-method=fetch`，导致备份进程无法持续流式传输 WAL 日志。当备份进程尝试通过 `fetch` 方式获取 WAL 时，由于网络或权限问题，无法从主库的 `pg_xlog` 目录成功拉取 WAL 文件，从而触发了归档命令执行失败。
- **OB-037** → **OB-034**: 归档命令持续失败导致主库的 WAL 日志无法被及时清理。根据 GaussDB/openGauss 的复制机制，主库必须保留所有尚未被所有备库接收和应用的 WAL 日志。由于归档失败，主库的 `pg_xlog` 目录空间持续增长，WAL sender 进程向备库发送日志的速率可能受到影响或产生内部等待。同时，备库的 WAL receiver 进程也可能因为接收到的日志流不连续或主库资源紧张而出现延迟，最终表现为备库的 replay_lsn 持续落后于主库的 sent_lsn，复制延迟不断升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线无收敛趋势。同时，主库的WAL目录（pg_xlog）使用率告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库，检查复制状态和WAL相关情况。首先确认主备连接和WAL发送状态。

**观察到的现象**: OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
ls -lh /data/archive/ | head -20
```

```sql
tail -100 /data/gaussdb/log/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(archive|ERROR|FATAL)'
```

**关键发现**: `pg_stat_replication` 显示备库状态为 `streaming`，但 `sent_lsn` 与 `replay_lsn` 差距持续扩大。`pg_stat_archiver` 视图显示 `last_failed_time` 和 `last_failed_wal` 有近期记录，`last_archived_time` 停留在数小时前，表明归档已失败。归档目录 `/data/archive/` 下最新文件时间戳与 `last_archived_time` 吻合。数据库日志中发现大量 "archive command failed" 错误，但未明确具体失败原因。

**考虑的假设**: E2-RC-05, E2-RC-01
**排除的假设**: E2-RC-05 (WAL归档失败致备份不完整)：检查发现归档命令本身（cp）在手动测试时可以执行，且目标路径权限正常，排除了归档命令本身配置错误或目标存储不可用的问题。, E2-RC-01 (备份目标路径磁盘空间不足)：检查 `/data/archive/` 所在磁盘，剩余空间充足（>80%），排除空间不足导致归档失败。

### 根因确认 [T+25m]

进一步排查发现，在归档失败的时间点附近，有一个 `gs_basebackup` 备份任务启动。检查该备份任务的日志和命令行参数。

**确认根因**: E2-RC-03
**证据**: 在备份服务器上找到备份脚本，发现调用 `gs_basebackup` 的命令行中，错误地将流式备份参数写为 `--xlog-method=fetch`。根据 GaussDB/openGauss 文档，`fetch` 模式要求备份期间主库的 WAL 段文件必须可通过 `archive_command` 访问。然而，该备份任务在另一个网络分区执行，无法直接访问主库的 `pg_xlog` 目录，导致备份进程反复尝试拉取 WAL 失败，这个失败被数据库记录为归档命令执行失败（OB-037）。备份进程自身的日志（`gs_basebackup_*.log`）也证实了在尝试获取 WAL 文件时出现超时和权限错误。正是这个错误的参数配置，引发了连锁反应。

### 修复措施

停止配置错误的备份任务，修正 `gs_basebackup` 参数，并清理因归档失败积压的WAL。

**修复操作**:

- 在备份服务器上，使用 `pkill -f 'gs_basebackup.*fetch'` 终止错误的备份进程。
- 修改备份脚本，将 `--xlog-method=fetch` 更正为 `--xlog-method=stream`，确保使用流式复制协议传输WAL，不依赖 `archive_command`。
- 登录主库数据库，执行 `SELECT pg_switch_wal();` 几次，并观察 `pg_stat_archiver` 状态，确认归档恢复正常。
- 监控备库复制延迟，确认 `replay_lag` 逐渐下降并恢复至0。
