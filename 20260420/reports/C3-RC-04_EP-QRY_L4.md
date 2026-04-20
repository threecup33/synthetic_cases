# 备份文件堆积与高并发共同导致磁盘满及查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`
  - `lock_timeout` = `3min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-051 | OB | 备份目标路径剩余空间不足 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-010 | OB | 锁等待出现 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-04** → **OB-051**: 备份脚本未配置定期清理旧备份文件，导致备份目录空间被占满，新备份无法写入，备份进程检测到剩余空间不足。
- **OB-051** → **OB-024**: 备份目录位于数据库主数据盘分区，备份文件持续累积占用了大量磁盘空间，导致该分区的磁盘使用率超过95%的告警阈值。
- **OB-024** → **OB-018**: 磁盘空间不足导致数据库后台进程（如autovacuum）在尝试写入临时文件或扩展数据文件时被阻塞，这些进程长时间处于active状态，占用了数据库连接资源。
- **B1-RC-10** → **OB-018**: 应用端连接池配置过大，在业务高峰时段创建了大量并发连接，pg_stat_activity中显示大量并发执行的查询。
- **OB-018** → **OB-010**: 大量并发活跃查询争抢有限的表锁和行锁资源，导致部分查询需要等待其他事务释放锁，从而出现锁等待。
- **OB-010** → **OB-012**: 锁等待链条中的某个事务持有锁时间过长（例如被磁盘IO阻塞的事务），导致等待该锁的其他事务等待时间超过了数据库配置的lock_timeout（例如3分钟）。
- **OB-012** → **OB-005**: 事务因等待锁超时而被强制取消前，在应用视角会一直显示为running状态，但实际上没有任何进展，表现为语句hang住。
- **OB-005** → **OB-004**: 大量查询因锁等待而hang住，阻塞了后续业务请求的处理队列，从应用层面观察到的整体查询响应时间（P99）异常升高，触发用户投诉。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: 检查pg_log/下的数据库日志，未发现归档命令（archive_command）执行失败的记录。使用gsql连接数据库查询`SELECT * FROM pg_stat_archiver;`，结果显示last_failed_wal和last_failed_time均为空，且archived_count持续增长，表明归档进程运行正常。同时，检查WAL目录(pg_xlog)大小，其增长在正常范围内，与总数据盘空间占用相比比例很小。

### 假设 2: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: 使用操作系统命令检查数据库临时文件目录（由参数temp_tablespaces或默认pg_default表空间决定），发现其占用空间不大。进一步查询`SELECT datname, temp_files, temp_bytes FROM pg_stat_database;`，结果显示temp_files和temp_bytes在近期没有异常激增。磁盘空间的主要占用者并非临时文件目录。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，核心交易系统的多个查询接口响应时间（P99）从平时的200ms飙升至20秒以上，大量请求超时，用户投诉激增。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库节点，使用gsql检查当前活动会话和数据库状态。

**观察到的现象**: OB-018, OB-010

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, wait_event_type, wait_event, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY xact_start LIMIT 10;"
```

**关键发现**: 发现大量会话（超过300个）处于‘active’状态，其中很多会话的wait_event_type为‘Lock’，表明存在严重的锁等待。同时，部分会话的xact_start时间很早，但查询并未执行完毕。

**考虑的假设**: B3-RC-01, B2-RC-01
**排除的假设**: 初步怀疑是长事务或行锁阻塞，但检查未发现明显的单点长事务持有大量锁，锁等待分布较广。

### 排查过程 [T+15m]

DBA检查系统资源状态，发现数据库所在磁盘分区使用率异常高。同时，尝试分析锁等待链条。

**观察到的现象**: OB-024, OB-012

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT pg_blocking_pids(pid), * FROM pg_stat_activity WHERE wait_event_type = 'Lock';"
```

**关键发现**: 数据库数据盘（/gaussdb/data）使用率达到98%。锁等待链条复杂，阻塞源头之一是几个autovacuum worker进程。这些worker进程状态为active，但似乎没有进展。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-01，C3-RC-02

### 排查过程 [T+25m]

聚焦磁盘满的根本原因。检查各目录空间占用，并回顾近期运维操作。

**观察到的现象**: OB-051

**执行的命令**:

```sql
du -sh /gaussdb/data/* | sort -rh | head -20
```

```sql
ls -lh /gaussdb/data/backup_full/
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 发现`/gaussdb/data/backup_full/`目录占用了超过70%的磁盘空间，该目录存放了历史全量备份文件，最早的文件是3个月前的。目录下文件数量极多，且没有明显的清理策略。归档状态正常。

**考虑的假设**: C3-RC-04

### 根因确认 [T+35m]

综合所有线索，确认根因。磁盘空间不足导致系统进程（如autovacuum）阻塞，与业务高峰的高并发连接叠加，引发了连锁反应。

**确认根因**: C3-RC-04, B1-RC-10
**证据**: 1. 磁盘使用率98%的直接原因是备份目录`/gaussdb/data/backup_full/`堆积了数百GB的历史备份文件，且无自动清理机制（C3-RC-04）。2. `pg_stat_activity`显示活跃连接数接近`max_connections`上限，大量短查询并发，加剧了资源争抢（B1-RC-10）。3. 磁盘满导致autovacuum等后台进程I/O受阻，这些进程持有了表锁，进而阻塞了后续的DML操作，形成锁等待雪崩。

### 修复措施

紧急清理磁盘空间并优化连接配置。

**修复操作**:

- 1. 立即清理`/gaussdb/data/backup_full/`目录中超过保留策略（如保留最近7天）的旧备份文件，释放磁盘空间。
- 2. 磁盘空间释放后，被阻塞的autovacuum等进程自动恢复，锁链解除，业务查询逐渐恢复正常。
- 3. 与运维团队修订备份脚本，增加自动清理旧备份的逻辑。
- 4. 与应用团队协调，优化连接池配置，降低最大连接数，避免不必要的并发争抢。
