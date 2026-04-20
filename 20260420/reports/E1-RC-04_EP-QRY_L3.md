# 归档命令失败引发磁盘满，进而导致主备延迟与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /wrong/path/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 配置错误的归档命令（如目标路径不存在或权限不足）导致每次归档尝试都失败，在数据库日志中留下持续的错误记录。
- **OB-037** → **OB-025**: 归档失败导致已生成的WAL日志文件无法被成功清理，WAL文件在pg_xlog目录下持续累积，占用大量空间。
- **OB-025** → **OB-024**: WAL目录的异常增长直接导致数据库所在分区的磁盘使用率快速上升，最终超过预设的告警阈值（如90%）。
- **OB-024** → **OB-034**: 磁盘空间紧张导致主库的WAL发送进程和备库的WAL回放进程的I/O性能严重下降，WAL的生成、发送和回放链路整体变慢，复制延迟持续增加。
- **OB-034** → **OB-004**: 主备复制延迟升高，导致基于流复制构建的读写分离中间件将部分读请求路由到延迟过高的备库，这些查询需要等待备库回放到最新状态，响应时间显著变长。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 查看复制状态，发现 sent_lsn 与 flush_lsn 差距不大，但 replay_lsn 落后严重，说明网络传输不是瓶颈。同时，使用 `sar -n DEV 1` 监控主备间网卡流量，发现带宽利用率远未达到上限，排除了网络带宽不足的假设。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台触发大量数据库查询超时告警，用户投诉核心交易页面加载缓慢。DBA登录数据库后，通过 `gsql` 执行简单查询也感觉响应迟滞。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库负载和活动会话。使用 `gsql -d postgres -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"` 发现大量查询状态为 'active'，但执行时间远超平时。检查系统资源，使用 `df -h` 发现数据库数据目录所在分区使用率已达95%。

**观察到的现象**: OB-018, OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
df -h
```

```sql
du -sh $GAUSSDATA/pg_xlog/
```

**关键发现**: 数据库分区磁盘使用率95%，pg_xlog目录占用空间异常巨大。活动会话中有许多来自读写分离中间件的查询。

**考虑的假设**: E1-RC-01, C4-RC-01
**排除的假设**: E1-RC-01 (通过检查网络流量和复制状态排除), C4-RC-01 (虽然I/O可能变慢，但这是磁盘满的结果而非原因)

### 根因确认 [T+25m]

聚焦WAL目录异常增长的原因。检查归档状态和日志。首先查看归档命令配置：`gsql -d postgres -c "SHOW archive_command;"`，发现路径配置错误。然后检查数据库日志（`tail -100 $GAUSSDATA/pg_log/postgresql-*.log`），发现大量连续的 'archive command failed' 错误，且错误码提示 'No such file or directory'。同时，检查备库复制延迟确认其与磁盘空间紧张相关。

**确认根因**: E1-RC-04
**证据**: 1. `archive_command` 配置为指向一个不存在的目录 `/wrong/path/archive/`。2. 数据库日志中持续、大量地记录归档命令执行失败的错误。3. 磁盘使用率与WAL目录大小增长的时间线，与归档错误开始出现的时间吻合。

### 修复措施

修复归档配置并清理磁盘空间以恢复服务。

**修复操作**:

- 1. 紧急清理磁盘：在业务低峰期，使用 `gs_ctl checkpoint` 强制创建检查点，并手动将部分较旧的WAL日志移动到其他有空间的磁盘（需确保备份）。
- 2. 修正归档配置：将 `archive_command` 修改为正确的、有足够权限和空间的路径，例如 `'cp %p /correct/archive/path/%f'`。
- 3. 重新加载配置：`gsql -d postgres -c "SELECT pg_reload_conf();"`。
- 4. 监控归档恢复：观察日志中归档成功的信息，并监控 `pg_stat_archiver` 视图。
- 5. 设置磁盘空间监控告警，并定期巡检归档任务状态。
