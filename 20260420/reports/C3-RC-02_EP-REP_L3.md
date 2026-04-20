# 临时文件堆积致磁盘满，连锁引发归档失败与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/wal_archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-036 | OB | 备库replay_lsn落后于sent_lsn | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 大量未清理的临时文件（如排序、hash溢出产生的temp files）持续占用磁盘空间，导致数据盘使用率快速上升并超过告警阈值。
- **OB-024** → **OB-037**: 磁盘使用率超过95%后，文件系统剩余空间不足，导致主库的归档进程（archiver）在执行归档命令（如cp或rsync到远程存储）时，因无法写入目标文件或创建临时文件而失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的WAL日志文件无法被成功归档并从pg_xlog/pg_wal目录中移除。主库会保留这些WAL日志文件，等待归档成功，导致WAL目录大小异常增长。
- **OB-025** → **OB-036**: WAL目录空间被占满，主库的WAL sender进程无法写入新的WAL日志，导致备库接收到的sent_lsn停滞不前。而备库的WAL replay进程仍在追赶，最终导致replay_lsn落后于sent_lsn的差距逐渐缩小并趋于稳定，但sent_lsn本身不再增长。
- **OB-036** → **OB-034**: 备库的replay_lsn虽然持续追赶，但sent_lsn（代表主库最新可发送位置）因WAL写入阻塞而停滞，从监控视角看，备库的replay_lsn与一个不动的sent_lsn之间的“差距”在持续拉大，表现为复制延迟持续升高。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-037, OB-025
- 排除证据: 检查归档进程状态 `ps aux | grep archiver` 和数据库日志 `grep -i archive pg_log/postgresql-*.log`，发现归档进程（gaussdb archiver）本身处于活跃状态，并未阻塞或僵死。日志中反复出现 'archive command failed with exit code 1' 和 'No space left on device' 错误，表明是命令执行失败，而非进程阻塞。进一步检查归档目标目录空间充足，问题出在数据库本地的WAL目录所在磁盘。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：备库复制延迟持续升高，延迟时间从几分钟增长到超过30分钟，并且没有收敛迹象。同时收到磁盘使用率超过95%的告警（针对主库数据盘）。

**观察到的现象**: OB-034, OB-024

### 排查过程 [T+15m]

登录主库，首先检查复制状态和磁盘空间。怀疑是归档问题导致WAL堆积，进而影响复制。

**观察到的现象**: OB-036, OB-025, OB-037

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/pg_xlog
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-2024-11-01_*.log | grep -i archive
```

**关键发现**: 1. pg_stat_replication显示备库replay_lsn持续增长，但sent_lsn在近20分钟内未变化。2. 数据盘使用率98%。3. pg_xlog目录大小高达120GB，远超正常范围。4. pg_stat_archiver显示last_failed_time为当前时间，last_failed_wal不断更新，归档持续失败。5. 数据库日志中大量 'archive command failed with exit code 1' 和 'No space left on device' 错误。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-06
**排除的假设**: C3-RC-01：归档进程本身未阻塞，是命令执行失败。C3-RC-06：复制延迟是结果，不是WAL无法回收的原因，且备库状态正常，不存在apply lag。

### 根因确认 [T+40m]

既然归档失败的原因是 'No space left on device'，但归档目标目录空间充足，问题出在本地。需要找出是什么占满了磁盘，导致归档命令无法在本地创建临时文件或写入。检查大文件和非数据库文件。

**确认根因**: C3-RC-02
**证据**: 执行 `find /gaussdb/data -type f -name 'pgsql_tmp*' -exec ls -lh {} \; | head -20` 发现大量临时文件，总大小超过80GB，位于base/pgsql_tmp目录下。结合 `gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE temp_bytes > 0;"` 查询，发现业务数据库的temp_bytes在过去一周内暴增。进一步检查发现，一个近期上线的复杂报表查询缺少索引，且work_mem设置较小，导致大量排序和hash操作溢出到磁盘，生成巨额临时文件。由于temp_file_limit设置为-1（无限制），且没有定期清理机制，这些文件一直堆积。

### 修复措施

紧急清理临时文件释放空间，优化问题查询，并建立临时文件监控清理机制。

**修复操作**:

- 1. 在业务低峰期，停止相关业务连接，手动清理历史临时文件：`rm -f /gaussdb/data/base/pgsql_tmp/*`。
- 2. 磁盘空间释放后，归档命令自动恢复执行，WAL目录大小逐渐恢复正常，复制延迟快速下降。
- 3. 分析导致大量临时文件的SQL，为其关联字段创建复合索引，避免全表扫描和磁盘排序。
- 4. 调整数据库参数：适当增大work_mem（如128MB），并设置合理的temp_file_limit（如100GB）。
- 5. 将临时文件目录（pgsql_tmp）纳入日常监控，并编写定时清理脚本（如清理超过24小时的临时文件）。
