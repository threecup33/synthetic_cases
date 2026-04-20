# 临时文件堆积导致磁盘满，引发查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `temp_tablespace` = `pg_temp_tbs`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-02** → **OB-026**: 由于未配置或未执行临时文件清理策略（如定期清理 pg_temp_tbs 或系统临时表空间），导致大量查询产生的临时文件（如排序、Hash溢出文件）在磁盘上持续累积，占用大量空间。
- **OB-026** → **OB-024**: 临时文件目录（如 pg_temp_tbs 或系统临时表空间）占用过大，直接导致数据库所在数据盘或临时表空间所在分区的磁盘使用率快速上升，超过预设的监控阈值（如90%）。
- **OB-024** → **OB-004**: 磁盘使用率超过阈值（接近100%）后，文件系统剩余空间极小，导致数据库在进行任何需要写入临时文件或扩展数据文件的查询操作时，I/O性能急剧下降，甚至触发文件系统级别的写入延迟或阻塞，最终表现为所有涉及磁盘I/O的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务查询响应时间（P99）从平时的毫秒级飙升至数十秒，部分查询超时失败。用户投诉业务页面加载缓慢。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，检查当前活动会话和资源使用情况。

**观察到的现象**: OB-018, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_cpu_stat ORDER BY cpu_time DESC LIMIT 5;"
```

```sql
df -h /data/gaussdb/data
```

**关键发现**: 发现大量活跃查询状态为‘active’，但CPU时间不高。执行 `df -h` 发现数据库数据盘 `/data` 使用率达到99%。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）：通过 `SELECT pg_size_pretty(pg_database_size('my_db'));` 和 `SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 5;` 检查，发现数据库总大小和主要表大小与历史相比无异常增长。, C3-RC-05（日志文件无限增长）：检查 `pg_log` 目录大小 `du -sh /data/gaussdb/data/pg_log`，发现其大小正常（几百MB），且日志轮转配置有效。

### 根因确认 [T+15m]

DBA聚焦于磁盘空间的具体占用者。由于排除了数据文件和日志文件，怀疑是临时文件或WAL文件。

**确认根因**: C3-RC-02
**证据**: 执行命令 `find /data/gaussdb/data -type f -name "pgsql_tmp*" | wc -l` 和 `du -sh /data/gaussdb/data/pg_temp_tbs/`，发现临时表空间目录 `pg_temp_tbs` 下存在数十万个临时文件，总大小超过200GB，占用了绝大部分磁盘空间。进一步查询 `SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='my_db';`，确认该数据库产生了海量的临时文件。结合近期有大量复杂报表查询（涉及大表排序和Hash连接）的历史，判断是这些查询因 `work_mem` 不足生成了大量临时文件，且系统未自动清理，导致磁盘被占满。

### 修复措施

紧急清理临时文件并优化配置，恢复磁盘空间。

**修复操作**:

- 1. 在业务低峰期，停止可能产生临时文件的报表任务。
- 2. 使用系统命令安全清理旧的临时文件：`find /data/gaussdb/data/pg_temp_tbs -type f -name "pgsql_tmp*" -mtime +1 -delete` （删除一天前的临时文件）。
- 3. 监控磁盘空间释放情况：`df -h /data`。
- 4. 磁盘空间释放后，业务查询响应时间立即恢复正常。
- 5. 长期措施：a) 评估并适当调大 `work_mem` 参数，减少磁盘临时文件生成。b) 配置定时任务（crontab），定期清理超过一定时间的临时文件。c) 考虑为临时表空间使用独立磁盘分区，并设置磁盘使用率监控。
