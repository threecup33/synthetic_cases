# 磁盘临时文件堆积导致备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `data_directory` = `/gaussdb/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 大量未清理的临时文件（如排序、hash溢出产生的temp files）持续占用磁盘空间，导致数据目录所在分区的磁盘使用率持续上升并超过告警阈值（如90%）。
- **OB-024** → **OB-050**: 磁盘使用率超过阈值，导致备份工具（如gs_basebackup）在尝试创建备份文件时，因目标数据目录所在磁盘空间不足而无法写入，进程异常退出并返回非0错误码。

## 诊断过程

### 告警触发 [T+0m]

夜间例行全量物理备份任务失败，监控系统收到备份进程退出码非0的告警。

**观察到的现象**: OB-050

### 排查过程 [T+5m]

登录主节点，首先检查备份日志，发现错误信息为“No space left on device”。随后检查数据库数据目录所在磁盘空间。

**观察到的现象**: OB-024

**执行的命令**:

```sql
tail -f /var/log/gs_basebackup_20241101.log
```

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/* --max-depth=1
```

**关键发现**: 备份日志显示空间不足错误。`/gaussdb/data` 分区使用率达到99%。进一步查看发现 `base/pgsql_tmp` 目录异常巨大，占用超过200GB空间。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-02
**排除的假设**: C3-RC-03（表/索引膨胀）：通过 `SELECT pg_size_pretty(pg_database_size('postgres'));` 查询数据库逻辑大小正常，与 `du` 命令看到的物理大小差异巨大，排除。, C3-RC-05（日志文件无限增长）：检查 `pg_log` 目录大小正常，排除。

### 根因确认 [T+15m]

定位到临时文件目录异常后，检查数据库临时文件相关配置和生成情况。

**确认根因**: C3-RC-02
**证据**: 1. 查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%temp%';` 发现 `temp_file_limit` 设置为 -1（无限制）。2. 查询 `SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname='postgres';` 发现 `temp_files` 计数和 `temp_bytes` 总量极高，表明近期有大量查询触发了磁盘临时文件。3. 结合 `ls -lh /gaussdb/data/base/pgsql_tmp/` 看到大量以 `pgsql_tmp` 开头的文件，创建时间分散在过去几天，且无自动清理迹象。确认是大量临时文件未清理导致磁盘耗尽。

### 修复措施

清理临时文件并调整配置，重启备份任务。

**修复操作**:

- 1. 停止可能产生临时文件的业务负载（经确认后）。
- 2. 安全清理临时文件：`rm -f /gaussdb/data/base/pgsql_tmp/pgsql_tmp*`。
- 3. 重新执行 `df -h` 确认磁盘空间已释放。
- 4. 重新发起全量备份命令 `gs_basebackup -D /backup/20241101 -h 127.0.0.1 -p 5432 -U backup_user`，备份成功。
- 5. 后续优化：评估并合理设置 `temp_file_limit` 参数；在业务低峰期定期检查并清理临时文件目录；优化高内存消耗的SQL，减少磁盘排序/Hash。
