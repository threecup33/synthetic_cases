# 归档命令失败导致WAL目录爆满引发查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `archive_command` = `gs_archive -a -f %p -F /backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-04** → **OB-025**: 由于配置的归档命令（archive_command）长期执行失败（例如目标存储不可达），导致已切换的WAL段文件无法被成功归档和清理，WAL目录（pg_xlog/pg_wal）下的文件持续累积，占用大量磁盘空间。
- **OB-025** → **OB-004**: WAL目录所在的文件系统空间被大量未清理的WAL文件占满，导致数据库进程在尝试写入新的WAL日志或检查点文件时，遭遇I/O错误或写入速度急剧下降。这直接影响了所有需要写WAL的事务提交速度，进而导致依赖这些事务的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间从平时的毫秒级飙升至数秒甚至数十秒，部分前端页面加载超时。通过监控平台查看数据库主节点，发现平均查询响应时间（avg_query_time）指标异常升高。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主节点，使用gsql连接数据库，检查当前活动会话和资源使用情况。初步怀疑是锁竞争或慢查询导致。

**观察到的现象**: OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_database ORDER BY 2 DESC;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 活动会话中未发现明显的锁等待（wait_event_type 非 Lock）。数据库总大小（pg_database_size）无明显突增。但发现数据库数据目录所在文件系统的使用率已达到98%。

**考虑的假设**: B1-RC-01, B2-RC-01, C3-RC-03
**排除的假设**: B1-RC-01（缺少索引）: 查询计划未发生突变，且问题影响所有查询，非特定SQL。, B2-RC-01（锁等待）: session_stat视图中未观察到大量Lock等待事件。, C3-RC-03（表膨胀）: 数据库总大小稳定，非表数据文件膨胀。

### 根因确认 [T+25m]

DBA聚焦于磁盘空间问题，定位具体是哪个目录占用了大量空间。检查WAL目录和归档状态。

**确认根因**: E1-RC-04
**证据**: 1. 执行 `du -sh /gaussdb/data/pg_xlog/*` 发现pg_xlog目录大小异常，远超wal_keep_segments配置应保留的量。
2. 检查数据库日志（pg_log/）发现大量 `archive command failed` 错误，时间戳显示已持续数日。错误信息为 `gs_archive: could not connect to backup server`。
3. 执行 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 显示 last_failed_time 为最近时间，last_failed_wal 有值，而 last_archived_time 是很久之前。这确认了归档命令长期失败，导致WAL文件无法被清理。
4. 尝试手动执行配置的归档命令 `gs_archive -a -f /gaussdb/data/pg_xlog/0000000100000001000000F0 -F /backup/archive/0000000100000001000000F0` 同样失败，确认是归档目标 `/backup/archive` 的网络路径不可达（存储服务器故障）。

### 修复措施

修复归档存储并清理积压的WAL文件。

**修复操作**:

- 1. 紧急联系存储团队，修复备份存储服务器的网络连接。
- 2. 在确认存储恢复后，临时将 archive_command 修改为一个可成功执行的命令（例如复制到本地临时目录），以触发积压WAL的归档。命令：`gs_ctl reload` 使配置生效。
- 3. 观察 pg_stat_archiver 视图，确认归档进程开始工作，last_archived_time 更新。
- 4. 监控 pg_xlog 目录大小，确认文件被逐步清理，磁盘空间释放。
- 5. 应用查询响应时间逐渐恢复正常。
- 6. 事后将 archive_command 改回正确的远程归档路径，并加强该路径的监控告警。
