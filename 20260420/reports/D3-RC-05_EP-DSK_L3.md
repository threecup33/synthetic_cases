# 因 statement_timeout 过短引发大量磁盘排序致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-05 — 资源限制触发（statement_timeout/memory limit） |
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
  - `statement_timeout` = `5s`
  - `work_mem` = `4MB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-05 | RC | 资源限制触发（statement_timeout/memory limit） | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-026 | OB | temp_files目录占用过大 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-05** → **OB-004**: 由于 `statement_timeout` 设置过短（如 5s），复杂查询在内存中无法完成排序/聚合，被迫进入磁盘临时文件阶段，导致单次查询执行时间显著增加，超过正常响应时间。
- **OB-004** → **OB-005**: 应用端未感知超时，持续发起相同查询。每个查询在达到 `statement_timeout` 后被强制终止，但应用立即重试，导致在数据库视角下，该查询一直处于 `active` 状态，表现为长时间 `running` 无进展。
- **OB-005** → **OB-002**: 大量并发查询在超时前都进入了磁盘排序阶段，生成了大量临时文件（temp files）。每次查询超时后，临时文件被清理，但新的查询立刻开始并再次生成临时文件，导致磁盘 I/O 和临时文件生成活动持续处于高位。
- **OB-002** → **OB-026**: 持续高并发的磁盘排序操作，使得数据库临时文件目录（`$GAUSSLOG/pg_tmp*` 或 `$PGDATA/base/pgsql_tmp`）下的临时文件总大小迅速累积，占用大量磁盘空间。
- **OB-026** → **OB-024**: 临时文件目录占用的磁盘空间持续增长，最终导致数据库所在分区的磁盘使用率超过告警阈值（如 90%），触发磁盘空间告警。

## 误导假设

### 假设 1: D3-RC-01 — 

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA 使用 `gsql` 连接数据库，执行 `SELECT * FROM dbe_perf.session_stat_activity WHERE state='active';` 观察长时间运行的会话，并尝试在另一个会话中用 `SET ROLE` 切换到应用账号直接执行问题 SQL，SQL 可以正常执行但同样超时，排除了权限问题。同时检查 `pg_hba.conf` 和应用连接串，确认认证方式无误。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率达到 92%，超过 90% 的阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA 登录主节点，首先使用 `df -h` 确认 `/data` 分区使用率确为 92%。随后使用 `du -sh /data/gaussdb/data/base/pgsql_tmp` 和 `du -sh /data/gaussdb/log/pg_tmp*` 命令检查，发现临时文件目录占用超过 50GB。同时，通过 `gsql` 连接数据库，查询 `dbe_perf.session_stat_activity` 发现大量状态为 `active` 的查询，其查询文本均为同一涉及大表排序和聚合的报表 SQL，且已执行时间都徘徊在 4-5 秒左右。

**观察到的现象**: OB-026, OB-005, OB-004

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/base/pgsql_tmp
```

```sql
du -sh /data/gaussdb/log/pg_tmp*
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query, extract(epoch from now()-query_start) as duration_sec FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration_sec DESC LIMIT 10;"
```

**关键发现**: 1. 磁盘空间主要被临时文件目录占用。2. 数据库中存在大量长时间运行（约5秒）的相同查询。

**考虑的假设**: D3-RC-01, B1-RC-04
**排除的假设**: D3-RC-01 (权限配置错误): 通过切换应用账号直接执行SQL，可执行但同样超时，排除权限问题。, B1-RC-04 (work_mem不足致磁盘排序): 虽然是直接原因之一，但为何会突然出现大量此类查询并发？需要进一步追溯。

### 根因确认 [T+25m]

DBA 分析其中一个活跃会话的查询计划（通过 `EXPLAIN (ANALYZE, BUFFERS) ...`），发现其 `Sort Method` 为 `external merge`，且 `Temp Written` 很大，确认发生了磁盘排序。检查数据库参数 `SHOW statement_timeout;` 发现被设置为 `5s`。结合应用日志发现，报表系统在此时段有定时任务启动，并发请求该复杂报表。由于 `statement_timeout=5s` 过短，查询无法在内存中完成，进入磁盘排序阶段后很快被强制终止。但应用端的重试逻辑（未处理查询超时错误）立即发起了新一轮查询，导致大量查询持续生成临时文件，迅速耗尽磁盘空间。

**确认根因**: D3-RC-05
**证据**: 1. `SHOW statement_timeout;` 返回 `5s`。2. 查询计划显示 `Sort Method: external merge Disk: xxxkB`。3. 应用日志显示同一SQL在超时错误后立即被重试。4. 临时文件目录大小与并发查询数量、超时时间存在强相关。

### 修复措施

临时清理磁盘空间并调整超时参数，长期优化查询。

**修复操作**:

- 1. 紧急联系应用方暂停报表定时任务。
- 2. 在业务低峰期，安全清理部分临时文件（确认无活跃查询使用后）。
- 3. 使用 `gs_guc reload -D /data/gaussdb/data -c "statement_timeout=30s"` 临时调整超时参数，避免查询在磁盘排序阶段被过早终止。
- 4. 与开发团队 review 该报表 SQL，考虑增加索引、优化查询逻辑或调整 `work_mem`。
- 5. 建议应用端增加对查询超时的正确处理逻辑，避免无限重试。
