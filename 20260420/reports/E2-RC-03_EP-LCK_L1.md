# 因gs_basebackup参数配置错误触发死锁告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-03_EP-LCK_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-03 — 备份工具配置错误（路径/权限/参数） |
| 表象入口 | OB-011 — 死锁日志出现 |
| 入口组 | EP-LCK |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `wal_level` = `hot_standby`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-03 | RC | 备份工具配置错误（路径/权限/参数） | root_cause |
| OB-050 | OB | 备份进程退出码非0 | intermediate |
| OB-011 | OB | 死锁日志出现 | surface |

### 因果边

- **E2-RC-03** → **OB-050**: 在配置错误的备份任务中，`gs_basebackup` 命令使用了错误的 `--format=plain` 参数（应为 `--format=tar` 或 `--format=plain` 配合正确的 `--pgdata` 路径），导致备份进程在尝试初始化目标目录时遇到内部错误，无法正常启动备份流程，最终以非0退出码（如 1）异常退出。
- **OB-050** → **OB-011**: 配置错误的备份进程（`gs_basebackup`）在启动失败前，会短暂获取数据库的 `AccessShareLock` 锁。当该进程因配置错误而快速、反复地启动和失败时，其持有的锁可能与另一个正在执行 `CREATE INDEX CONCURRENTLY` 的事务（该事务需要获取 `ShareUpdateExclusiveLock`）产生锁等待循环，从而在 `pg_log` 中生成死锁检测日志。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，提示数据库主节点日志中出现死锁错误。登录服务器查看 `/gaussdb/data/db1/pg_log/postgresql-2024-12-12_10*.log`，发现确实存在死锁记录，涉及一个备份进程和一个创建索引的会话。

**观察到的现象**: OB-011

### 排查过程 [T+5m]

首先检查当前活动会话和锁等待情况。使用 gsql 连接数据库，查询 `dbe_perf.wait_events` 和 `pg_stat_activity`，未发现活跃的死锁或长时间的锁等待。怀疑是瞬时问题。进一步检查备份任务日志。

**观察到的现象**: OB-050

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, wait_event, wait_event_type, query FROM pg_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks WHERE pid IN (SELECT pid FROM pg_stat_activity);"
```

```sql
tail -n 50 /var/log/cron
```

```sql
find /opt/backup/ -name "*.log" -mtime -1 | xargs tail
```

**关键发现**: 当前无活跃锁等待。但在 `/opt/backup/` 目录下发现多个以时间戳命名的日志文件，内容显示 `gs_basebackup` 命令反复执行且快速失败。查看其中一个日志，关键错误信息为：`gs_basebackup: could not create directory "/opt/backup/full_20241212": File exists` 和进程退出码为 1。

**考虑的假设**: B2-RC-01, E2-RC-02
**排除的假设**: B2-RC-01 (等待行锁被其他事务阻塞)：死锁日志中涉及的锁是对象级锁（`AccessShareLock` 和 `ShareUpdateExclusiveLock`），并非行锁，且当前查询未发现行锁等待。, E2-RC-02 (备份期间长事务阻塞备份进程)：备份进程日志显示它在获取初始锁后立即失败，并未进入长时间的备份阶段，因此不是被长事务阻塞。

### 根因确认 [T+15m]

定位到自动备份脚本 `/opt/scripts/auto_backup.sh`。检查脚本内容，发现其调用 `gs_basebackup` 的命令行存在错误。

**确认根因**: E2-RC-03
**证据**: 脚本中的命令为：`gs_basebackup -D /opt/backup/full_$(date +%Y%m%d) -h 127.0.0.1 -p 26000 --format=plain -v 2>&1`。问题在于 `--format=plain` 要求目标目录 (`-D` 指定) 必须为空或不存在。而脚本未做目录存在性检查，且配置了每日执行。当目录已存在时，`gs_basebackup` 会报错并立即退出（退出码非0）。同时，脚本被配置在 crontab 中每分钟重试一次（配置错误），导致进程高频启动-失败。该进程在失败前会短暂获取 `AccessShareLock`，与恰好同时运行的 `CREATE INDEX CONCURRENTLY` 命令形成了锁循环，触发死锁检测并记录日志。

### 修复措施

修正备份脚本的配置错误，并清理无效的备份目录。

**修复操作**:

- 停止错误的 crontab 备份任务。
- 修改 `/opt/scripts/auto_backup.sh` 脚本：1) 在 `gs_basebackup` 命令前增加 `rm -rf /opt/backup/full_$(date +%Y%m%d)` 或使用 `--format=tar` 避免目录冲突；2) 修正 crontab 为每日一次，而非每分钟。
- 手动清理 `/opt/backup/` 下残留的无效目录和日志。
- 验证修复：手动执行修正后的备份脚本，确认 `gs_basebackup` 成功运行并生成备份文件，进程退出码为0。
