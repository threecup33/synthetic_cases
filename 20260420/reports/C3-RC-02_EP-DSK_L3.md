# 因work_mem不足导致临时文件堆积引发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `1MB`
  - `temp_file_limit` = `-1 (unlimited)`
  - `maintenance_work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **C3-RC-02** → **OB-002**: 由于work_mem配置不足，大量复杂查询（如排序、Hash Join）无法在内存中完成，被迫将中间结果写入磁盘临时文件，导致temp files持续生成。
- **OB-002** → **OB-026**: 持续生成的临时文件累积在数据库的临时文件目录（如 pg_temp_tbs 或 base/pgsql_tmp）下，导致该目录占用空间快速增长。
- **OB-026** → **OB-004**: 临时文件目录所在磁盘空间被大量占用，I/O队列变长，读写延迟增加，导致依赖磁盘I/O的查询（包括生成临时文件的查询本身）响应时间显著升高。
- **OB-004** → **OB-005**: 查询响应时间恶化，部分复杂查询因等待缓慢的磁盘I/O而长时间处于‘running’状态，看起来没有进展。
- **OB-026** → **OB-024**: 临时文件目录占用空间持续增长，最终导致数据库数据盘的整体使用率超过告警阈值。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024
- 排除证据: 通过 gsql 连接数据库，查询 `pg_catalog.pg_stat_archiver` 视图，发现 `last_archived_time` 和 `last_failed_time` 均为正常时间戳，且 `failed_count` 未增长。同时检查 `pg_xlog`（或 `pg_wal`）目录大小，发现其大小稳定，并未异常增长。使用 `gs_ctl query -D $GAUSSDATA` 检查WAL段文件数量也在正常回收范围内，排除了WAL堆积导致磁盘满的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（Primary）数据盘使用率达到95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录服务器，首先怀疑是WAL日志堆积或表数据膨胀。使用 `df -h` 和 `du -sh` 命令初步定位占用空间最大的目录。发现 `$GAUSSDATA/pg_temp_tbs` 目录异常巨大。同时，业务方反馈部分报表查询变得非常慢，甚至超时。

**观察到的现象**: OB-026, OB-027

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh $GAUSSDATA/* | sort -rh | head -10
```

```sql
gsql -p 26000 -d postgres -c "SELECT datname, pg_database_size(oid) FROM pg_catalog.pg_database ORDER BY 2 DESC;"
```

**关键发现**: `/data/gaussdb` 使用率95%，其中 `$GAUSSDATA/pg_temp_tbs` 目录占用超过200GB。数据库总大小（`pg_database_size`）正常，未突增。

**考虑的假设**: C3-RC-01, C3-RC-03
**排除的假设**: C3-RC-01 (通过检查归档状态和WAL目录大小排除), C3-RC-03 (数据库总大小正常，排除表/索引膨胀)

### 根因确认 [T+30m]

聚焦于临时文件目录。检查数据库临时文件生成统计和当前慢SQL。发现大量查询正在生成临时文件，且 `work_mem` 配置仅为1MB，对于复杂的排序和Hash操作严重不足。

**确认根因**: C3-RC-02
**证据**: 1. 执行 `gsql -c "SELECT datname, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC;"`，发现多个会话生成了GB级别的临时文件。
2. 执行 `gsql -c "SELECT query, temp_files, temp_blks_written FROM dbe_perf.statement ORDER BY temp_blks_written DESC LIMIT 5;"`，定位到几个涉及大表排序和Hash Join的报表SQL是临时文件的主要生产者。
3. 检查参数 `show work_mem;` 结果为 `1MB`，结合慢SQL分析，确认是 `work_mem` 配置过低，导致大量中间结果落盘，且 `temp_file_limit` 为-1（无限制），临时文件未被清理，持续累积占满磁盘。

### 修复措施

临时清理空间并优化配置。

**修复操作**:

- 1. 紧急清理：在业务低峰期，重启数据库实例（`gs_ctl restart -D $GAUSSDATA`），重启后临时文件目录被清空，释放磁盘空间。
- 2. 参数优化：根据服务器内存和并发度，在 `postgresql.conf` 中将 `work_mem` 从 1MB 调整为 16MB，并设置 `temp_file_limit = 10GB` 以防止单个查询耗尽磁盘。
- 3. SQL优化：将根因分析中定位到的TOP SQL提交给开发团队，建议增加合适的索引或改写查询逻辑，减少排序和Hash操作的数据量。
- 4. 监控增强：将 `temp_files` 和 `temp_bytes` 指标加入日常监控，并设置 `pg_temp_tbs` 目录大小的告警阈值。
