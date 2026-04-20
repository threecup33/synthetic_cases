# 大事务写满WAL目录导致GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_wal_size` = `64GB`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 一个长时间运行、涉及大量数据修改的批处理事务，在提交前持续产生WAL日志，导致pg_xlog目录下的WAL文件数量激增，目录占用空间快速上涨。
- **OB-025** → **OB-041**: WAL目录所在磁盘分区被写满，导致主DN无法继续写入新的WAL日志。根据GaussDB的故障处理机制，当无法写入WAL时，数据库进程会主动停止服务以防止数据不一致，从而触发集群管理器（CM）检测到主DN下线，整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态变更告警，显示生产GaussDB集群状态为“不可用”。应用侧反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录集群管理节点，使用cm_ctl工具检查集群状态。发现主DN（node1）状态为“Down”，备DN（node2）状态为“Normal”但无法提供读写服务。尝试在主DN节点上启动数据库进程失败。检查主DN节点的数据库日志（$GAUSSLOG/pg_log/postgresql-*.log），发现大量“could not write to log file 0 at offset 0: No space left on device”错误，最终进程退出。

**观察到的现象**: OB-041

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M primary
```

```sql
tail -100 $GAUSSLOG/pg_log/postgresql-*.log
```

**关键发现**: 主DN因磁盘空间不足无法写入WAL日志而停止。集群因主DN下线进入不可用状态。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01（归档失败）：检查归档配置和日志，未发现归档命令失败记录。, C3-RC-03（表膨胀）：检查pg_database_size，数据库总大小未发生突变。, C3-RC-05（日志文件无限增长）：检查pg_log目录大小正常。

### 根因确认 [T+15m]

排查磁盘空间占用。发现主DN数据目录下的pg_xlog目录占用空间超过配置的max_wal_size，接近所在分区的总容量。进一步分析pg_xlog目录中的WAL文件生成时间，发现最近1小时内生成了异常多的WAL文件。通过查询dbe_perf.session_history视图（或检查pg_stat_activity历史快照），定位到在故障发生前，有一个来自ETL工具的批量UPDATE事务已运行超过2小时，涉及数千万行数据，且一直未提交。

**确认根因**: E1-RC-03
**证据**: 1. `df -h` 显示 `/gaussdb/data` 分区使用率100%。`du -sh /gaussdb/data/dn1/pg_xlog` 显示该目录占用超过60GB。2. `ls -lth /gaussdb/data/dn1/pg_xlog/` 显示大量近1-2小时内生成的WAL文件。3. 通过历史监控或查询 `SELECT * FROM dbe_perf.session_history WHERE start_time > now() - interval '3 hours' ORDER BY start_time DESC;` 发现一个长时间运行的UPDATE事务，其xact_start时间与WAL文件激增开始时间吻合。该事务的SQL文本为大规模数据更新。

### 修复措施

紧急清理磁盘空间，恢复集群服务，并优化大事务处理流程。

**修复操作**:

- 1. 临时清理服务器上其他非关键日志文件，释放少量磁盘空间。
- 2. 在备DN节点上，使用 `cm_ctl switchover -n node2` 尝试将备DN切换为新的主DN，但由于原主DNWAL目录满，可能影响切换流程，需先确保有足够空间。
- 3. 更稳妥的方案：联系应用方确认后，在数据库层面终止该大事务进程（使用 `SELECT pg_terminate_backend(pid);`），事务回滚会消耗时间但能最终释放WAL空间引用。待事务回滚完成后，主DN可正常启动。
- 4. 启动主DN后，集群恢复正常。
- 5. 后续优化：与应用开发团队制定规范，将大批量操作拆分为小批次提交；调整GaussDB的`max_wal_size`并监控WAL目录使用率；加强磁盘空间监控告警。
