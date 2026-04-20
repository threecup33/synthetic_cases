# 磁盘空间耗尽引发主备复制延迟故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 由于work_mem配置不足，大量复杂查询（如排序、哈希连接）产生临时文件，且系统未及时清理旧文件，导致临时文件目录占用持续增长。
- **C3-RC-06** → **OB-025**: 备库复制延迟导致主库需要保留更多的WAL日志以供备库追赶，WAL日志无法被及时归档和清理，使得pg_xlog目录大小持续增长。
- **OB-026** → **OB-024**: 临时文件目录占用过大，直接消耗了数据盘的大量可用空间。
- **OB-025** → **OB-024**: WAL目录异常增长，进一步消耗了数据盘的可用空间，两者共同作用导致磁盘使用率超过阈值（如90%）。
- **OB-024** → **OB-037**: 磁盘空间不足，导致归档进程尝试将WAL日志移动到归档目录时因目标盘空间不足而执行失败。
- **OB-037** → **OB-035**: 归档命令持续失败，导致WAL发送进程无法将已发送的WAL日志标记为可回收，最终WAL发送进程因无法写入新的WAL日志而断开与备库的连接。
- **OB-035** → **OB-034**: WAL发送进程断开，主备复制链路中断，备库无法接收新的WAL日志，导致复制延迟持续升高。
- **OB-024** → **OB-004**: 磁盘空间接近满状态，导致所有需要写入磁盘的操作（如WAL写入、临时文件创建）都变得极其缓慢，进而引起查询响应时间异常升高。
- **OB-004** → **OB-034**: 主库上所有事务的提交都因WAL写入缓慢而变慢，WAL日志的产生速度下降，间接影响了WAL发送到备库的速率，加剧了复制延迟。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: 检查归档进程状态（`ps aux | grep archive`）和日志（`pg_log/postgresql-*.log`），发现归档进程并未卡住或报权限错误，其失败日志明确显示为‘No space left on device’。同时，查询`pg_stat_archiver`视图，`last_failed_time`与当前时间接近，但`last_failed_wal`之后仍有成功归档记录，表明归档进程本身功能正常，失败是瞬时的空间问题导致，而非长期阻塞。

### 假设 2: C3-RC-03 — 表/索引膨胀致空间持续增长

- 支持该假设的 OB: OB-024, OB-027
- 排除证据: 使用`gsql`连接数据库，查询`SELECT pg_database_size('my_db');`发现数据库总大小在告警前一周内增长平稳，无突增。进一步查询`SELECT schemaname, tablename, pg_relation_size(oid) FROM pg_catalog.pg_tables WHERE schemaname NOT LIKE 'pg_%' ORDER BY 3 DESC LIMIT 10;`，最大的几张表尺寸稳定。检查膨胀情况：`SELECT n_dead_tup, n_live_tup FROM pg_stat_user_tables WHERE relname = 'large_table';`，死元组比例正常。表空间增长不是本次磁盘满的直接原因。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主备复制延迟持续升高，延迟时间从几分钟迅速增长到超过30分钟。同时收到备库日志告警，提示WAL接收异常。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录主库，检查复制状态。使用gsql查看主备连接和WAL发送情况。

**观察到的现象**: OB-035, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: `pg_stat_replication`中备库对应的WAL发送进程（sender）状态为`startup`，但`sent_location`长时间未更新。`pg_stat_archiver`显示`last_failed_wal`不为空，且`last_failed_time`是最近时间，归档失败。

**考虑的假设**: C3-RC-01
**排除的假设**: C3-RC-01 (证据见red_herrings)

### 排查过程 [T+15m]

怀疑是磁盘空间问题。检查数据库数据目录所在磁盘的使用率。同时，为了全面排查空间占用，检查了数据库大小和表膨胀情况。

**观察到的现象**: OB-024, OB-025, OB-026, OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
du -sh /gaussdb/data/base/pgsql_tmp
```

```sql
gsql -d my_db -c "SELECT pg_database_size('my_db');"
```

```sql
gsql -d my_db -c "SELECT schemaname, tablename, pg_relation_size(oid) FROM pg_catalog.pg_tables WHERE schemaname NOT LIKE 'pg_%' ORDER BY 3 DESC LIMIT 5;"
```

**关键发现**: 磁盘使用率达到99%。`pg_xlog`目录占用巨大（约200GB），远超正常范围。`pgsql_tmp`目录也异常庞大（约150GB）。数据库总大小约500GB，与历史监控一致，无异常突增。大表尺寸稳定。

**考虑的假设**: C3-RC-03, C3-RC-02, C3-RC-06
**排除的假设**: C3-RC-03 (证据见red_herrings)

### 排查过程 [T+25m]

深入分析临时文件和WAL增长原因。检查近期是否有大量复杂查询，并分析WAL保留情况。

**观察到的现象**: OB-004

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, query_start, query FROM dbe_perf.session_history WHERE query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%' OR query LIKE '%JOIN%' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location()), pg_xlog_location_diff(pg_current_xlog_location(), replay_location) AS lag_bytes FROM pg_stat_replication;"
```

**关键发现**: 会话历史中存在大量涉及多表关联和排序的报表查询。备库的延迟字节数（lag_bytes）极大，且主库当前WAL位置与备库回放位置差距持续拉大。结合`wal_keep_segments`配置，主库为等待延迟的备库保留了大量WAL文件。同时，业务反馈部分复杂查询变慢。

### 根因确认 [T+35m]

综合所有证据，确认根因。

**确认根因**: C3-RC-02, C3-RC-06
**证据**: 1. `pgsql_tmp`目录占用150GB，且内部文件时间戳显示为过去24小时内生成，与报表查询时间吻合，确认存在大量未清理的临时文件（C3-RC-02）。2. `pg_xlog`目录占用200GB，`pg_stat_replication`显示巨大复制延迟，`wal_keep_segments`机制导致主库为落后的备库保留了超量的WAL日志无法删除（C3-RC-06）。两者共同耗尽磁盘空间，导致归档失败，进而WAL发送进程断开，复制延迟恶性循环。

### 修复措施

紧急清理磁盘空间并优化配置。

**修复操作**:

- 1. 在业务低峰期，手动清理过期的临时文件：`rm -f /gaussdb/data/base/pgsql_tmp/*`。
- 2. 评估后，使用`gs_ctl`在备库执行`gs_ctl build -D /gaussdb/data/standby -b full`重建备库以快速追平数据（因延迟太大，常规等待不现实）。
- 3. 临时调整主库`wal_keep_segments`为较小值并重启，强制清理部分旧WAL（需确认归档有备份）。
- 4. 根因优化：调整`work_mem`参数，优化问题查询，增加临时文件目录的监控和定期清理任务。
