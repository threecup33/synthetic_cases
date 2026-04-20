# 磁盘空间耗尽致集群不可用：临时文件堆积引发连锁故障

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `temp_file_limit` = `0 (unlimited)`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 大量未清理的临时文件（如排序、哈希操作产生的 temp files）持续占用磁盘空间，导致数据库所在分区的磁盘使用率迅速攀升至100%。
- **OB-024** → **OB-054**: 磁盘空间耗尽后，数据库进程（DN）无法写入新的WAL日志或数据文件，导致I/O操作失败。当DN因故障重启或主备切换需要启动时，启动进程尝试初始化或写入必要文件会因磁盘满而失败，报出I/O错误。
- **OB-054** → **OB-041**: 在分布式集群中，一个或多个DN节点因磁盘I/O错误无法启动，CM（Cluster Manager）检测到DN下线。当故障DN数量达到多数派或影响关键分片时，集群无法提供完整的读写服务，状态变为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示集群状态为“不可用”。通过gs_om工具或cm_ctl查询集群状态，确认集群已无法提供正常服务。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先检查集群管理器状态，发现一个DN节点状态为“Down”。尝试通过cm_ctl start命令启动该DN失败。登录故障节点，检查数据库日志（pg_log/）。

**观察到的现象**: OB-054

**执行的命令**:

```sql
cm_ctl query
```

```sql
cm_ctl start -D /gaussdb/data/dn1
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query显示DN1状态异常。启动命令失败。数据库日志显示大量“could not write block XX of temporary file: No space left on device”和“PANIC: could not open file "pg_xlog/XXXXXXXX": No space left on device”错误。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-02
**排除的假设**: C3-RC-01 (归档阻塞): 检查archive_command和pg_xlog目录，未发现大量积压的.ready文件，且近期归档日志正常。, C3-RC-03 (表膨胀): 使用gs_dump --schema-only检查主要业务表，未发现异常巨大的表或索引。pg_database_size在故障前增长平稳，无突增。

### 根因确认 [T+15m]

检查磁盘空间使用情况，发现数据库数据目录所在分区使用率为100%。进一步分析空间占用明细，发现base/pgsql_tmp目录下存在大量以“pgsql_tmp”开头的临时文件，总大小超过200GB。结合数据库日志中关于临时文件写入失败的记录，确认根因。

**确认根因**: C3-RC-02
**证据**: 1. `df -h` 显示 /gaussdb 分区使用率100%。2. `du -sh /gaussdb/data/dn1/base/pgsql_tmp/*` 显示该目录占用超过200GB空间。3. 数据库日志（pg_log）中存在大量临时文件写入失败的报错，与空间耗尽时间点吻合。4. 查询dbe_perf.session_stat_activity历史，发现故障前有大量复杂查询执行，其执行计划可能涉及大表排序或哈希连接，触发生成临时文件。

### 修复措施

紧急清理磁盘空间，恢复DN节点，重启集群服务。

**修复操作**:

- 1. 在确保无活跃查询使用后，手动清理 /gaussdb/data/dn1/base/pgsql_tmp/ 目录下的临时文件。
- 2. 扩大磁盘分区或迁移部分数据以增加可用空间。
- 3. 使用 cm_ctl start 命令成功启动故障DN节点。
- 4. 集群状态恢复为“Normal”。
- 5. 后续优化：a) 设置合理的 temp_file_limit 参数限制单个查询的临时文件使用。b) 优化问题查询，增加索引避免大规模排序。c) 加强磁盘空间监控告警。
