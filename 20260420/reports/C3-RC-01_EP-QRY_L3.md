# 归档失败引发磁盘满，进而导致查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档脚本因网络超时或权限问题执行失败，导致归档进程（archiver）持续处于等待状态，无法将已写满的WAL文件移动到归档目录，从而阻塞了后续的WAL回收流程。
- **OB-037** → **OB-025**: 由于归档进程被阻塞，pg_xlog（或pg_wal）目录下的WAL文件无法被及时清理，新的WAL日志持续写入，导致该目录占用的磁盘空间快速增长。
- **OB-025** → **OB-024**: WAL目录的异常增长直接消耗了数据盘的大量空间，导致整个数据盘的使用率迅速超过预设的告警阈值（如85%）。
- **OB-024** → **OB-002**: 磁盘空间不足，导致数据库在执行需要临时文件的复杂查询（如大表排序、Hash Join）时，无法在默认的临时表空间（pg_default）创建足够的临时文件，或者临时文件I/O性能因磁盘满而急剧下降，表现为大量temp files生成且I/O等待高。
- **OB-002** → **OB-004**: 大量查询因需要将中间结果写入缓慢的临时文件而性能严重退化，执行时间从毫秒级延长至分钟级，整体查询响应时间异常升高，引发应用超时和用户投诉。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-002, OB-004
- 排除证据: DBA通过 `gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.statement WHERE temp_files > 0 order by temp_bytes desc limit 10;"` 检查，发现当前会话的临时文件使用量并未达到异常水平。同时，检查 `$GAUSSLOG/pg_log/` 下的数据库日志，未发现大量遗留的临时文件清理失败记录。进一步使用 `du -sh /tmp` 和 `find /tmp -name "pgsql_tmp*" -type f -mtime +1` 命令检查操作系统临时目录，也未发现大量陈旧的数据库临时文件。因此，临时文件是当前查询性能差的结果，而非导致磁盘满的初始原因。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示核心业务数据库的查询平均响应时间（P99）从正常的50ms飙升至15秒以上，应用日志中出现大量SQL超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话和慢查询。发现大量处于‘active’状态的查询，其等待事件多为‘DataFileIO’或‘TempFile’。初步怀疑是I/O问题或资源争抢。

**观察到的现象**: OB-002, OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现多个复杂报表查询执行时间异常长，等待事件与临时文件I/O相关。同时，`dbe_perf.statement` 视图显示 `temp_files` 和 `temp_bytes` 指标显著高于历史基线。

**考虑的假设**: C3-RC-02, C4-RC-01
**排除的假设**: C3-RC-02 (通过检查临时文件历史和系统临时目录排除了大量历史临时文件未清理的可能性), C4-RC-01 (通过 `iostat -x 1` 观察磁盘util和await，发现util并未持续100%，但磁盘剩余空间极低，怀疑是空间问题而非纯粹的性能问题)

### 根因确认 [T+25m]

在排除临时文件堆积后，DBA检查磁盘空间使用情况。发现数据盘使用率已达98%。进一步分析空间占用大头，发现是WAL目录异常膨胀。检查WAL归档状态和进程，最终定位到根因。

**确认根因**: C3-RC-01
**证据**: 1. 执行 `df -h` 确认数据盘使用率98%。2. 执行 `du -sh $PGDATA/pg_xlog` 发现该目录大小超过200GB，远超正常范围。3. 执行 `gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"` 发现 `last_failed_wal` 和 `last_failed_time` 有近期记录，且 `failed_count` 持续增长，`last_archived_time` 停留在数小时前。4. 检查 `$GAUSSLOG/pg_log/postgresql-*.log`，发现持续报错 `‘archive command failed with exit code 1’`，原因为归档目标目录 `/archive` 的NFS挂载点因网络问题不可写。5. 使用 `ps aux | grep archiver` 确认归档进程存在但处于睡眠状态，等待失败的归档命令重试。

### 修复措施

修复归档问题并清理磁盘空间，恢复数据库正常状态。

**修复操作**:

- 1. 紧急联系存储/网络团队，恢复归档目录 `/archive` 的NFS挂载点的可写性。
- 2. 手动执行归档命令测试：`cp $PGDATA/pg_xlog/<一个旧WAL文件> /archive/` 确认成功。
- 3. 重启归档进程（或通过 `gs_ctl` 发送信号）以触发积压WAL的归档：`gs_ctl kill -SIGUSR1 <gaussdb主进程PID>`。
- 4. 监控 `pg_stat_archiver` 视图，确认 `last_archived_time` 开始更新，`failed_count` 停止增长。
- 5. 观察 `pg_xlog` 目录大小开始下降，磁盘空间逐步释放。
- 6. 为防止未来类似问题，优化监控，增加对 `pg_stat_archiver.failed_count` 和 WAL目录大小的告警。
