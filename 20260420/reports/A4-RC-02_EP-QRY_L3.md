# CN节点磁盘满导致WAL写入阻塞，引发集群查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`
  - `lock_timeout` = `30s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘被WAL日志、临时文件等持续写入，最终耗尽所有可用空间，导致磁盘使用率达到100%。
- **OB-024** → **OB-025**: 磁盘满后，WAL日志无法被归档进程清理或回收，导致pg_xlog/pg_wal目录下积压大量未清理的WAL文件，目录大小持续异常增长。
- **OB-025** → **OB-005**: 当有新事务需要写入WAL时，由于磁盘已满，WAL写入操作（如XLogInsert）会因ENOSPC错误而阻塞，导致所有需要写WAL的DML语句（如INSERT/UPDATE/DELETE）长时间处于‘running’状态，无法推进。
- **OB-005** → **OB-012**: 长时间运行的DML语句会持有事务锁（如行锁、表锁）。后续需要访问相同数据行的查询或事务会因等待这些锁而阻塞，等待时间最终超过lock_timeout参数设置，导致查询失败或超时。
- **OB-012** → **OB-004**: 大量查询因锁等待超时而失败或长时间等待，从应用视角看，整体查询的响应时间（包括成功和失败的时间）显著升高，触发应用超时告警和用户投诉。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-005, OB-004
- 排除证据: 通过gsql连接CN，查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，进程PID均存在，并未被杀死。同时，检查操作系统日志（/var/log/messages）和数据库日志（pg_log/），均未发现‘Out of memory’或‘OOM killer’相关的记录。使用top命令观察CN进程内存占用稳定，未出现内存急剧增长后消失的现象。

## 诊断过程

### 告警触发 [T+0m]

监控平台显示业务应用大量SQL查询超时告警，用户投诉页面加载缓慢。通过负载均衡器查看，指向特定CN节点的请求响应时间（P99）从平时的50ms飙升至30秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录响应异常的CN节点，检查数据库连接和活动会话。初步怀疑是锁竞争或资源瓶颈。

**观察到的现象**: OB-005, OB-012, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, query, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state = 'active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid, waitstart FROM pg_locks l JOIN dbe_perf.session_stat s ON l.pid = s.pid WHERE NOT granted ORDER BY waitstart;"
```

```sql
df -h /data/gaussdb/data
```

**关键发现**: 1. 发现大量会话状态为‘active’，执行简单的UPDATE语句，但wait_event为‘WALWrite’。2. 存在大量因等待‘ExclusiveLock’而阻塞的会话，等待时间已超过20秒。3. CN节点的数据盘（/data）使用率为100%。

**考虑的假设**: A4-RC-01, B3-RC-01
**排除的假设**: A4-RC-01：检查进程和日志后排除OOM可能。, B3-RC-01：虽然有锁等待，但根源是前端UPDATE语句因WAL写入而卡住，非单纯的长事务持锁。

### 根因确认 [T+15m]

聚焦磁盘满问题，深入检查WAL和归档状态，确认根本原因。

**确认根因**: A4-RC-02
**证据**: 1. 执行 `du -sh /data/gaussdb/data/pg_xlog` 发现WAL目录占用空间异常巨大，远超正常范围。2. 检查归档日志目录 `/archive` 发现磁盘空间也已满。3. 查询 `SELECT * FROM pg_stat_archiver;` 显示 last_failed_time 为最近时间，last_failed_wal 有值，说明归档命令因目标磁盘空间不足而持续失败。4. 由于 archive_command 失败，且磁盘已满，数据库无法清理旧的WAL日志（pg_xlog），导致WAL目录膨胀。最终，活跃事务因无法申请新的WAL空间而全部阻塞。

### 修复措施

紧急清理磁盘空间，恢复归档，解除WAL写入阻塞。

**修复操作**:

- 1. 紧急清理归档目录 `/archive` 下的过期备份文件，释放磁盘空间。
- 2. 手动执行归档命令测试：`cp $(ls -tr /data/gaussdb/data/pg_xlog/ | head -1) /archive/` 确认成功。
- 3. 数据库自动检测到归档恢复后，开始清理已归档的WAL日志，pg_xlog目录大小逐渐下降。
- 4. 阻塞的WAL写入操作得以继续，持有锁的UPDATE事务完成，后续被阻塞的查询陆续执行成功。
- 5. 长期措施：优化归档策略，增加归档目录磁盘空间监控告警，设置WAL保留阈值。
