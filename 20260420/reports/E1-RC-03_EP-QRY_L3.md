# 大事务导致WAL激增、磁盘I/O瓶颈及查询响应变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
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
  - `wal_level` = `logical`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个未提交的大事务（如批量更新数千万行）持续产生大量WAL日志，导致pg_xlog目录下的WAL文件快速生成并堆积，目录大小急剧膨胀。
- **OB-025** → **OB-034**: 主库WAL日志量激增，备库的WAL接收和回放速率（受限于网络或I/O）无法跟上主库的生成速率，导致备库的replay_lsn与主库的sent_lsn差距持续拉大，复制延迟升高。
- **OB-025** → **OB-024**: WAL日志文件在pg_xlog目录下大量堆积，直接占用了数据库所在分区的磁盘空间，导致磁盘使用率快速上升并超过告警阈值（如90%）。
- **OB-024** → **OB-028**: 磁盘空间紧张，文件系统元数据操作（如inode分配、文件扩展）和WAL日志写入的I/O竞争加剧，导致磁盘平均等待时间（await）显著升高。
- **OB-028** → **OB-004**: 所有需要读写磁盘的查询（包括读取数据页、写入WAL等）都因高I/O等待而变慢，整体查询响应时间异常升高，用户端感知明显延迟。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_location, write_location, flush_location, replay_location, sync_state FROM pg_stat_replication;"` 查看复制状态，发现备库的 `write_location` 和 `flush_location` 也严重落后于 `sent_location`，说明WAL在备库本地写入和落盘就已延迟，瓶颈在备库I/O而非网络传输。同时，使用 `sar -n DEV 1` 监控主备间网卡流量，发现带宽利用率远未达到上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个关键业务查询响应时间从平时的毫秒级飙升至数十秒，部分前端页面超时。监控大屏显示数据库主节点查询平均响应时间曲线异常陡升。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-005, OB-025, OB-024, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, usename, application_name, state, query, query_start FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid = <可疑长事务PID>;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

**关键发现**: 发现一个来自ETL工具的会话，其`state`为`active`，`query`为一个涉及数千万行记录的`UPDATE`语句，已运行超过1小时。`/gaussdb/data`分区使用率已达92%。`pg_xlog`目录大小异常，达到300GB，远超正常水平（通常<50GB）。同时，监控显示主备复制延迟持续增大。

**考虑的假设**: E1-RC-01, E1-RC-03
**排除的假设**: E1-RC-01 (通过检查网络流量和备库WAL写入状态排除)

### 根因确认 [T+30m]

DBA深入分析WAL增长源头和I/O性能。

**确认根因**: E1-RC-03
**证据**: 1. 使用 `gsql -d postgres -c "SELECT pg_current_xlog_location();"` 和 `gsql -d postgres -c "SELECT pg_xlogfile_name_offset('上述位置');"` 结合长事务开始时间，估算出该事务已产生约280GB WAL。
2. 使用 `iostat -x 1` 观察磁盘指标，发现 `await` 持续在100ms以上，`%util`接近100%，确认存在I/O瓶颈。
3. 综合时间线：长事务开始 -> WAL目录暴增 -> 磁盘空间紧张 -> I/O等待飙升 -> 所有查询变慢。根因为未拆分的大事务产生了海量WAL，引发连锁反应。

### 修复措施

紧急干预并优化业务流程。

**修复操作**:

- 与应用方沟通后，使用 `gsql -d postgres -c "SELECT pg_terminate_backend(<长事务PID>);"` 终止该大事务（业务可接受回滚）。
- 事务终止后，观察 `pg_xlog` 目录，由于未提交事务的WAL无法立即清理，空间未立即释放，但WAL生成速率恢复正常。
- 建议业务方将大批量更新拆分为小批次（如每批10万行）提交，并评估在业务低峰期执行。
- 临时增加磁盘空间以缓解压力，并规划长期存储扩容。
- 加强监控，对长时间运行且预估影响大的事务设置告警。
