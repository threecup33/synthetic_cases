# 读写分离路由错误致备库高延迟，连锁反应引发数据页checksum告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `synchronous_standby_names` = `'ANY 1 (standby1)'`
  - `lock_timeout` = `1min`
  - `data_replicate_buffer_size` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件或应用配置错误，将大量读请求路由到备库，导致备库回放压力增大，WAL日志应用速度跟不上主库发送速度，复制延迟持续升高。
- **OB-034** → **OB-004**: 由于备库复制延迟高，其数据状态落后于主库。当应用通过读写分离中间件连接到该备库执行查询时，查询需要等待回放进程追上所需的数据点，或者查询本身被回放进程阻塞，导致响应时间异常升高。
- **OB-004** → **OB-005**: 部分对数据一致性要求高的查询（如带时间戳或序列号的查询），在延迟备库上可能因为等待特定WAL日志回放而长时间处于‘running’状态，看起来无进展。
- **OB-005** → **OB-012**: 长时间运行的查询可能持有锁（如AccessShareLock），阻塞了后续需要更强锁（如AccessExclusiveLock）的DDL操作（如VACUUM FULL），导致锁等待时间超过配置的lock_timeout。
- **OB-012** → **OB-048**: 被阻塞的DDL操作中可能包括对数据页的修复或重组操作（如REINDEX、VACUUM FULL）。这些操作被长时间阻塞，导致本应被修复的、因早期静默错误产生的坏页（checksum失败）无法得到及时处理，巡检脚本持续报出checksum错误告警。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-048
- 排除证据: 通过 `cm_ctl query` 和 `gs_ctl status -D /path/to/data` 检查集群状态，确认当前只有一个主节点（Primary）在线，备节点（Standby）状态正常，未发现双主或旧主未停止的情况。同时，检查pg_log日志，未发现‘multiple primary nodes’或‘conflicting WAL records’等脑裂相关错误日志。数据页checksum错误仅出现在特定表上，且通过主库查询该表数据正常，排除了脑裂导致数据分叉的可能性。

## 诊断过程

### 告警触发 [T+0m]

数据库巡检脚本告警，报告某业务表存在数据页checksum校验失败。告警信息包含具体的relfilenode和block number。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录主库，尝试对报错的数据页进行读取和修复操作。发现涉及该表的查询响应很慢，且一个计划执行的VACUUM FULL操作长时间等待锁。检查锁等待和活动会话。

**观察到的现象**: OB-012, OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_event = 'lock' AND query LIKE '%VACUUM%';"
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid), * FROM dbe_perf.session WHERE state = 'active' AND query NOT LIKE '%dbe_perf%';"
```

```sql
gsql -d postgres -c "SELECT sent_lsn, replay_lsn, replay_lag FROM pg_stat_replication;"
```

**关键发现**: 1. 发现一个VACUUM FULL操作在等待AccessExclusiveLock，已超过lock_timeout（1分钟）。2. 阻塞它的是一个来自应用IP的长时间运行的SELECT查询，该查询在备库（standby1）上执行。3. 检查主备复制状态，发现备库的replay_lag高达数小时，复制延迟严重。

**考虑的假设**: D1-RC-01, D1-RC-02
**排除的假设**: D1-RC-01: 通过集群状态检查和日志分析，排除了脑裂的可能性。

### 根因确认 [T+45m]

深入调查为何读查询会跑到高延迟的备库上，以及为何备库延迟如此之高。联系应用团队并检查中间件配置。

**确认根因**: D1-RC-02
**证据**: 1. 应用团队确认，近期更新了读写分离中间件配置，误将‘读权重’全部配给了备库（standby1），导致所有读请求路由到备库。2. 在备库上执行 `gsql -d postgres -c \"SELECT count(*) FROM pg_stat_activity WHERE application_name = '中间件名称';\"`，发现大量来自该中间件的连接。3. 备库的WAL回放进程因CPU和IO资源被大量读查询挤占，无法及时应用WAL，导致replay_lag持续增长。高延迟备库上的长查询阻塞了主库发起的维护操作（VACUUM FULL），使得checksum坏页无法被修复，告警持续产生。

### 修复措施

修正读写分离路由配置，恢复主库读流量，并修复损坏数据页。

**修复操作**:

- 协调应用团队立即修正读写分离中间件配置，将读请求按合理比例分配回主库和备库。
- 在业务低峰期，于主库上对报checksum错误的表执行 `REINDEX` 操作以重建索引页，并使用 `VACUUM FULL`（在确保无阻塞后）修复表数据页。
- 监控备库复制延迟，确认延迟逐渐降低并恢复正常。
- 建议建立中间件配置变更与DBA的联动评审机制。
