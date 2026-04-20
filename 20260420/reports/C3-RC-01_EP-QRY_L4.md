# 归档阻塞与锁竞争共同导致磁盘满与查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -X log -D %p /archive_path/%f`
  - `lock_timeout` = `3s`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| B3-RC-02 | RC | DDL操作与DML争AccessExclusiveLock | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令因网络或存储问题执行失败，导致归档进程持续重试并阻塞，无法成功归档WAL文件。
- **B3-RC-02** → **OB-012**: 运维人员在业务高峰期执行了需要AccessExclusiveLock的DDL（如CREATE INDEX CONCURRENTLY后的REINDEX），该锁与活跃的DML事务冲突，导致大量后续DML事务等待锁超时。
- **OB-037** → **OB-025**: 归档进程阻塞，WAL日志文件无法被及时清理，导致pg_xlog（或pg_wal）目录下的WAL文件持续堆积，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘，其异常增长直接导致数据盘使用率快速上升并超过预警阈值（如90%）。
- **OB-024** → **OB-005**: 磁盘空间不足导致数据库后台进程（如checkpointer, bgwriter）和需要写临时文件或WAL的用户事务I/O操作被阻塞或极度缓慢，表现为语句长时间处于running状态但无进展。
- **OB-012** → **OB-010**: 锁等待时间超过lock_timeout参数设置后，会话可能被强制中断（报错），但新的会话继续尝试获取锁，形成持续的锁等待现象。
- **OB-005** → **OB-004**: 大量语句执行被I/O阻塞，整体系统吞吐量下降，应用端感知到的查询响应时间（包括排队和执行时间）异常升高。
- **OB-010** → **OB-004**: 锁等待导致事务串行化，并发能力下降，同样使得应用端感知到的查询响应时间升高。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-005
- 排除证据: 通过检查数据库临时文件目录 `ls -lh $PGDATA/base/pgsql_tmp/` 和查询 `SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database;`，发现temp_files数量和总大小在正常范围内，且与磁盘使用率增长趋势不匹配。磁盘空间的主要占用者是pg_xlog目录。

### 假设 2: C3-RC-03 — 表/索引膨胀致空间持续增长

- 支持该假设的 OB: OB-024, OB-027
- 排除证据: 使用 `SELECT schemaname, relname, pg_size_pretty(pg_relation_size(oid)) FROM pg_catalog.pg_class ORDER BY pg_relation_size(oid) DESC LIMIT 10;` 检查最大表/索引，其大小在过去几小时内稳定。同时查询 `SELECT pg_size_pretty(pg_database_size(current_database()));` 显示数据库总大小增长缓慢，与WAL目录的爆炸式增长不符，排除了用户数据表膨胀为主要原因。

## 诊断过程

### 告警触发 [T+0m]

应用监控平台告警显示核心交易接口平均响应时间从50ms飙升至5s以上，大量请求超时。DBA同时收到磁盘使用率超过90%的告警。

**观察到的现象**: OB-004, OB-024

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和系统资源。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
df -h /data
```

```sql
top -c -u gaussdb
```

**关键发现**: 发现大量活跃查询状态为‘active’，但执行时间远超平时。操作系统层面显示/data分区使用率达95%。数据库进程CPU和内存使用正常，但iowait偏高。

**考虑的假设**: C3-RC-02, C3-RC-03, C4-RC-01
**排除的假设**: C4-RC-01 (磁盘I/O时延高) — 虽然iowait高，但这是结果而非原因，需先定位导致高I/O的源头。

### 排查过程 [T+15m]

DBA深入分析磁盘空间占用和数据库内部状态。首先怀疑是数据膨胀或临时文件导致。

**观察到的现象**: OB-025, OB-010

**执行的命令**:

```sql
du -sh $PGDATA/pg_xlog $PGDATA/base/pgsql_tmp
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.stat_database WHERE datname=current_database();"
```

**关键发现**: 发现pg_xlog目录占用超过200GB，而pgsql_tmp目录仅几百MB。数据库总大小稳定。同时，检查锁等待情况，发现大量会话在等待同一个关系上的AccessExclusiveLock。

**考虑的假设**: C3-RC-02, C3-RC-03, B3-RC-02
**排除的假设**: C3-RC-02 — 临时文件非主因。, C3-RC-03 — 表膨胀非主因。

### 排查过程 [T+25m]

DBA检查WAL归档状态和导致AccessExclusiveLock的源头。

**观察到的现象**: OB-037, OB-012

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_stat_archiver WHERE last_failed_time > now() - interval '1 hour' OR last_failed_wal IS NOT NULL;"
```

```sql
gsql -d postgres -c "SELECT pid, mode, granted, relation::regclass FROM dbe_perf.locks l JOIN dbe_perf.session_history s ON l.pid = s.pid WHERE mode = 'AccessExclusiveLock' AND granted = false;"
```

**关键发现**: pg_stat_archiver显示last_failed_wal不为空，且last_failed_time在持续更新，说明归档命令反复失败。锁查询显示一个REINDEX操作持有了AccessExclusiveLock，阻塞了大量后续DML。同时，发现一些会话因等待锁超过lock_timeout而报错。

**考虑的假设**: C3-RC-01, B3-RC-02, E1-RC-04

### 根因确认 [T+35m]

综合所有证据，确认两个相互加剧的根因。

**确认根因**: C3-RC-01, B3-RC-02
**证据**: 1. 归档失败证据确凿：`pg_stat_archiver` 显示持续失败，手动测试归档命令 `gs_archive -X log -D dummy /archive_path/dummy` 也失败，原因为归档存储NFS挂载点异常。2. 锁竞争证据确凿：`dbe_perf.locks` 和 `dbe_perf.session_history` 清晰显示一个长时间运行的 `REINDEX` 操作持有 `AccessExclusiveLock`，且该操作因磁盘I/O缓慢（由WAL目录满导致）而本身执行极慢，形成了恶性循环。两个根因共同导致磁盘空间耗尽和查询性能崩溃。

### 修复措施

采取紧急措施恢复服务，并实施长期修复。

**修复操作**:

- 1. 紧急清理：在确认备库同步正常后，使用 `gs_ctl checkpoint` 强制创建检查点，并手动清理部分已归档的旧WAL文件（在确保有备份的前提下）。
- 2. 终止阻塞操作：使用 `SELECT pg_terminate_backend(pid);` 终止持有AccessExclusiveLock的REINDEX会话，立即解除锁等待链。
- 3. 修复归档：修复归档存储NFS服务，恢复归档命令可用性。监控 `pg_stat_archiver` 确认归档恢复正常。
- 4. 优化运维窗口：制定策略，禁止在业务高峰执行需要AccessExclusiveLock的DDL操作。
- 5. 增加监控：加强对磁盘空间、归档状态和长锁等待的监控告警。
