# 因work_mem配置过低导致临时文件暴增引发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `1MB`
  - `temp_file_limit` = `-1`
  - `maintenance_work_mem` = `16MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-05** → **OB-026**: 数据库参数 `work_mem` 配置过低，导致大量并发排序/哈希操作无法在内存中完成，被迫生成大量临时文件（temp files）到磁盘的临时目录（如 `$GAUSSLOG/pg_tmp` 或 `$GAUSSDATA/base/pgsql_tmp`）。
- **OB-026** → **OB-024**: 短时间内生成的大量临时文件持续占用磁盘空间，导致数据库实例所在分区的磁盘使用率迅速超过告警阈值（如90%）。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率告警，显示数据库主节点（Primary）数据盘使用率已达95%，超过90%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

登录主节点，首先检查数据库数据目录大小，发现 `$GAUSSDATA` 目录下 `base/pgsql_tmp` 子目录异常巨大，占用了绝大部分空间。

**观察到的现象**: OB-026

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh $GAUSSDATA/*
```

```sql
ls -lh $GAUSSDATA/base/pgsql_tmp/ | head -20
```

**关键发现**: `/data` 分区使用率95%，其中 `$GAUSSDATA/base/pgsql_tmp` 目录大小超过200GB，内部有大量 `pgsql_tmp*` 文件。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03（表/索引膨胀）：通过 `gsql -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;"` 检查，未发现异常巨大的表。, C3-RC-05（日志文件无限增长）：检查 `$GAUSSLOG/pg_log` 目录，日志文件大小正常，且已配置日志轮转。

### 根因确认 [T+15m]

进一步排查临时文件生成的原因。检查当前活跃会话和数据库参数配置。

**确认根因**: D3-RC-05
**证据**: 1. 通过 `gsql -c "SELECT pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 5;"` 发现多个会话正在执行包含 `ORDER BY` 和 `GROUP BY` 的复杂报表查询，且 `temp_bytes` 值巨大。
2. 检查数据库参数：`gsql -c "SHOW work_mem;"` 返回 `1MB`。该值过低，无法满足并发复杂查询的内存需求。
3. 检查 `pg_stat_database`：`gsql -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = '业务库名';"` 显示该库临时文件总量与磁盘占用吻合。根因为 `work_mem` 配置过低，触发了内存限制，迫使大量查询使用磁盘临时文件。

### 修复措施

临时清理磁盘并优化参数配置。

**修复操作**:

- 1. 在业务低峰期，使用 `gsql -c "SELECT pg_terminate_backend(pid) FROM dbe_perf.session_stat WHERE temp_files > 1000;"` 终止部分正在生成大量临时文件的会话，释放磁盘空间。
- 2. 清理临时文件目录：`rm -f $GAUSSDATA/base/pgsql_tmp/*` (需确认无活跃查询依赖这些文件)。
- 3. 动态调整 `work_mem` 参数：`gsql -c "ALTER SYSTEM SET work_mem TO '16MB';"` 并执行 `gsql -c "SELECT pg_reload_conf();"` 使其生效。
- 4. 评估业务查询模式，考虑对频繁使用排序/哈希的大表增加索引，或优化查询语句，从根源上减少对 `work_mem` 的依赖。
- 5. 将 `work_mem` 的优化值写入 `postgresql.conf` 配置文件。
