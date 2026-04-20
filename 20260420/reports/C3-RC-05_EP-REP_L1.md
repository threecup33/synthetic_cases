# 日志文件无限增长占满磁盘导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
  - `log_directory` = `pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `10MB`
  - `wal_level` = `hot_standby`
  - `max_wal_senders` = `10`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 数据库日志文件（如 pg_log 下的日志）因配置不当（如 log_filename 未包含时间戳，log_rotation_age 设置过大或为0）而未被轮转清理，持续写入导致日志文件所在磁盘分区的空间被占满。
- **OB-024** → **OB-034**: 主库的 WAL 日志（pg_xlog 或 pg_wal 目录）与数据库运行日志（pg_log）通常位于同一数据盘。磁盘空间耗尽后，主库无法写入新的 WAL 日志，导致 WAL sender 进程无法读取和发送新的 WAL 记录给备库，备库的 replay_lsn 因此停滞不前，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线呈直线上升趋势。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA 登录备库，通过 gsql 连接数据库，查询复制状态，确认备库 replay_lsn 已长时间未变化。随后登录主库，检查 WAL sender 进程状态和磁盘空间。

**观察到的现象**: OB-024, OB-034

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog /data/gaussdb/data/pg_log
```

**关键发现**: 1. 备库 replay_lsn 落后主库 sent_lsn 约 1GB。2. 主库 WAL sender 进程状态为 'streaming'，但 sent_lsn 也长时间未增长。3. 主库数据目录所在磁盘使用率已达 100%。4. pg_xlog 目录大小正常，但 pg_log 目录下存在一个超过 200GB 的单个日志文件 postgresql-2024-01-15_000000.log。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01 (网络带宽不足致同步延迟)：检查主备网络带宽使用率正常，且备库 replay_lsn 停滞，非持续缓慢增长。, E1-RC-02 (备库I/O能力不足)：备库磁盘I/O监控显示空闲，无瓶颈。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收)：检查主库 pg_xlog 目录大小正常，且未发现大量未归档的WAL文件，排除此原因。

### 根因确认 [T+25m]

进一步检查主库的日志配置，发现日志轮转配置异常。

**确认根因**: C3-RC-05
**证据**: 执行 `gsql -p 26000 -d postgres -c 'SHOW log_rotation_age;'` 显示为 '0'，表示禁用基于时间的日志轮转。同时，`SHOW log_filename;` 显示为 'postgresql-%Y-%m-%d_%H%M%S.log'，但实际存在一个未按此模式命名的超大文件。结合磁盘空间被 pg_log 目录下单一超大文件占满的事实，确认根因为日志轮转配置不当（log_rotation_age=0）导致日志文件无限增长，最终占满磁盘，阻塞了 WAL 的正常写入和发送。

### 修复措施

清理日志释放磁盘空间，并修正日志配置。

**修复操作**:

- 在主库上，使用 `rm` 命令删除过大的日志文件（postgresql-2024-01-15_000000.log），释放磁盘空间。
- 立即观察到主库 WAL sender 进程的 sent_lsn 开始增长，备库延迟开始下降。
- 修改主库 postgresql.conf 配置文件，设置 `log_rotation_age = 1d` 和 `log_rotation_size = 100MB`，并重启数据库使配置生效。
- 设置日志清理的 crontab 任务，定期清理过期的日志文件。
