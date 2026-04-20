# work_mem配置过低导致磁盘排序泛滥，引发磁盘空间告警与查询全面超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `1MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **D3-RC-05** → **OB-002**: 数据库会话的 work_mem 参数被设置为一个极低的值（如 1MB），导致执行复杂排序或哈希连接操作时，内存不足以容纳中间结果，数据库被迫将数据溢出到磁盘上的临时文件中，引发大量磁盘I/O。
- **OB-002** → **OB-005**: 由于需要频繁读写磁盘上的临时文件，I/O操作成为瓶颈，导致SQL语句的执行速度极其缓慢，在 pg_stat_activity 视图中长时间处于 ‘active’ 状态，看起来像是卡住无进展。
- **OB-005** → **OB-026**: 大量并发执行且需要磁盘排序的查询持续生成临时文件，这些文件在查询结束前不会被清理，导致数据库临时文件目录（如 pg_temp/）的磁盘空间占用迅速增长。
- **OB-026** → **OB-024**: 临时文件目录所在的文件系统（通常是数据盘）空间被大量临时文件快速消耗，导致该文件系统的磁盘使用率超过预设的监控告警阈值（如 90%）。
- **OB-024** → **OB-004**: 磁盘空间紧张导致文件系统性能下降，进一步加剧了所有依赖磁盘I/O的操作（包括读写临时文件、WAL日志、数据文件）的延迟，最终表现为所有查询的响应时间都出现异常升高。

## 误导假设

### 假设 1: D3-RC-01 — 权限配置错误

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA使用 gsql 连接到数据库，执行 `\c` 确认当前连接用户为应用使用的业务账号。随后执行 `SELECT has_table_privilege('app_user', 'target_big_table', 'SELECT');` 和 `SELECT has_table_privilege('app_user', 'target_big_table', 'INSERT');` 检查，结果均返回 ‘t’，确认该用户对相关表拥有完整的读写权限，排除了权限问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续收到应用侧大量查询超时告警，同时数据库所在服务器的磁盘使用率告警被触发，显示数据盘使用率已达92%。DBA登录数据库，使用简单查询测试，发现响应时间从平时的毫秒级变为数秒甚至数十秒。

**观察到的现象**: OB-004, OB-024

### 排查过程 [T+10m]

DBA首先怀疑是权限问题导致应用连接异常，但检查后排除。随后查看当前活动会话，发现大量会话长时间处于‘active’状态，执行复杂的报表类SQL。检查系统I/O和空间使用情况。

**观察到的现象**: OB-005, OB-026

**执行的命令**:

```sql
gsql -d postgres -c "SELECT usename, application_name, state, query, now() - xact_start AS duration FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname = '业务库名';"
```

```sql
du -sh /gaussdb/data/db1/pg_temp/
```

```sql
df -h /gaussdb/data
```

**关键发现**: 1. 发现超过50个会话执行时间超过300秒，查询涉及多表关联和排序。2. pg_stat_database显示业务库的temp_files和temp_bytes在短时间内激增。3. pg_temp目录大小已超过50GB。4. 数据盘使用率确认为92%，其中pg_temp目录是主要增长点。

**考虑的假设**: D3-RC-01, B1-RC-04
**排除的假设**: D3-RC-01 (权限配置错误) - 通过权限检查SQL排除。

### 根因确认 [T+25m]

DBA深入分析慢查询的执行计划，并检查相关会话的参数设置，最终定位到根本原因。

**确认根因**: D3-RC-05
**证据**: DBA抽取一个典型慢查询，使用 `EXPLAIN (ANALYZE, BUFFERS) ...` 查看其执行计划，发现计划中存在多个‘Sort Method: external merge Disk’的节点，说明发生了磁盘排序。进一步检查该会话的设置：`SELECT name, setting FROM pg_settings WHERE name = 'work_mem' AND source = 'session';` 发现大量会话的work_mem被设置为1MB（通过应用连接池配置错误地传入）。而数据库postgresql.conf中默认的work_mem为4MB，但会话级设置覆盖了全局设置。极低的work_mem迫使几乎所有中等复杂度的排序和哈希操作都溢出到磁盘，产生海量临时文件，占满磁盘空间并拖垮I/O性能。

### 修复措施

临时清理磁盘空间并修正错误的参数配置。

**修复操作**:

- 1. 紧急联系业务方，协调停止部分非关键批处理任务，以终止正在生成临时文件的查询。
- 2. 在业务低峰期，重启数据库实例（主备切换），利用实例重启自动清理pg_temp目录，释放磁盘空间。
- 3. 修正应用连接池（如Druid, HikariCP）的JDBC连接字符串，移除错误的‘options=-c work_mem=1MB’参数。
- 4. 在数据库层面，使用 `ALTER SYSTEM SET work_mem TO '16MB';` 适当调高全局work_mem默认值，并执行 `SELECT pg_reload_conf();` 使其生效，为未来可能的错误配置提供缓冲。
- 5. 设置磁盘空间使用率监控，并增加对temp_files生成速率的监控告警。
