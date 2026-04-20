# 大事务阻塞WAL回收导致主备延迟及查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `2000`
  - `replication_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、涉及大量数据修改的事务（例如，批量更新或删除数千万行数据）会持续产生WAL日志。由于事务未提交，相关的WAL日志无法被回收或归档，导致pg_xlog（或pg_wal）目录下的WAL文件持续堆积，占用大量磁盘空间。
- **OB-025** → **OB-034**: WAL目录空间被大量未提交事务的日志占满，导致主库的WAL发送进程（WAL sender）无法及时将新的WAL日志发送给备库。同时，备库的WAL接收和应用进程也可能因为需要处理海量的WAL数据而I/O饱和，处理速度跟不上主库的生成速度，从而复制延迟持续升高。
- **OB-034** → **OB-004**: 在分布式GaussDB中，CN节点需要协调所有DN的数据。当某个DN因复制延迟导致其备库数据严重落后时，CN发起的涉及该DN的强一致性读查询（或某些需要所有DN状态一致的内部操作）会被阻塞，等待该DN的备库追平进度或超时，从而导致应用端查询响应时间异常升高甚至超时。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台显示，多个业务模块的数据库查询响应时间（P99）从凌晨开始异常升高，部分关键交易出现超时告警。DBA收到应用团队投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录CN节点，使用gsql检查当前活跃会话和慢查询。发现大量查询状态为‘active’，但执行时间远超平时，且等待事件多为‘DN waiting’。进一步检查集群状态和DN节点。

**观察到的现象**: OB-034, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - state_change > interval '30s' ORDER BY query_start;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -h dn1 -p 15400 -d postgres -c "SELECT pg_xlog_location_diff(pg_current_xlog_location(), replay_location) AS replication_lag_bytes, * FROM pg_stat_get_wal_senders();"
```

**关键发现**: 1. 大量查询在等待某个特定的DN节点（假设为DN1）。2. cm_ctl显示集群状态正常，所有节点在线。3. 查询pg_stat_replication发现，DN1备库的replay_lsn与主库sent_lsn差距巨大，且延迟字节数在持续增长（OB-034）。4. 登录DN1主节点，发现pg_xlog目录使用率已达95%（OB-025）。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01：检查主备节点间网络带宽和延迟，未发现异常。, E1-RC-02：检查备库节点磁盘I/O（iostat），发现utilization不高，排除备库自身I/O瓶颈。

### 根因确认 [T+25m]

聚焦于DN1主库WAL目录爆满的原因。检查未归档的WAL段和长时间运行的事务。

**确认根因**: E1-RC-03
**证据**: 执行命令 `gsql -h dn1 -p 15400 -d postgres -c "SELECT pid, xid, query_start, now() - query_start AS duration, query FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - query_start > interval '1 hour' ORDER BY duration DESC;"` 发现一个已运行超过2小时的会话，其SQL为 `UPDATE huge_table SET status = 'processed' WHERE create_time < '2024-01-01';`。该表有数亿行数据。同时，`pg_stat_activity`中该事务的`backend_xid`不为空，表明它是一个写事务。正是这个长事务阻止了其开始时间点之前的WAL日志被回收（`pg_xlog`或`pg_wal`），导致WAL目录被撑满，进而阻塞了主备复制。

### 修复措施

与开发团队确认后，决定终止该长事务，并建议业务将大批量操作改为分批次执行。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(pid);` 终止导致问题的大事务进程。
- 事务终止后，观察到DN1主库的WAL发送进程恢复，积压的WAL开始快速同步到备库，复制延迟逐渐下降。
- 监控显示，应用查询响应时间在几分钟内恢复正常。
- 后续与开发团队制定规范，禁止在业务高峰期运行未分批次的大数据量DML操作。
