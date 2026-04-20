# CN节点磁盘满导致WAL写入阻塞，引发集群查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点的WAL（Write-Ahead Logging）目录所在的磁盘分区被写满，导致磁盘使用率监控指标达到或超过预设的告警阈值（如95%）。
- **OB-024** → **OB-025**: 磁盘空间不足时，WAL日志无法被正常归档或清理，新的WAL段文件持续生成但旧文件无法被移除，导致pg_xlog或pg_wal目录大小持续异常增长，远超正常水平。
- **OB-025** → **OB-004**: 当WAL目录所在磁盘空间耗尽时，任何需要写入WAL的事务（包括用户查询产生的DML和DDL）都会因无法写入WAL日志而阻塞。所有后续查询（包括只读查询，因为可能涉及快照信息）都会等待WAL写入，表现为查询响应时间普遍异常升高甚至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队反馈，业务系统大量查询超时。通过监控大盘观察到，集群整体查询平均响应时间（P99）从正常的几十毫秒飙升至数秒，且持续恶化。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录集群，尝试定位慢查询源头。使用gsql连接CN，查询dbe_perf.session_history和dbe_perf.statement视图，发现大量处于‘active’状态的简单查询，其等待事件多为‘WALWriteLock’。同时，尝试执行一个简单的SELECT 1也出现明显延迟。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, query, state, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY start_time DESC LIMIT 10;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, query, state, wait_event FROM pg_stat_activity WHERE state='active' AND wait_event_type='LWLock' LIMIT 5;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT 1;"
```

**关键发现**: 1. 大量活跃会话的等待事件为‘WALWriteLock’。2. 简单测试查询响应缓慢。这指向了WAL写入可能存在瓶颈。

**考虑的假设**: B1-RC-01, B3-RC-01, C4-RC-01
**排除的假设**: B1-RC-01 (缺少索引): 慢查询涉及大量简单语句，且等待事件非IO或CPU，排除。, B3-RC-01 (锁竞争): 等待事件是WAL写锁，非行锁或对象锁，且无死锁报告，排除。, C4-RC-01 (磁盘IO时延高): 需要进一步检查磁盘状态。

### 根因确认 [T+15m]

DBA登录到出现问题的CN节点（假设为cn1）操作系统，检查磁盘和数据库日志。发现WAL目录所在磁盘分区使用率100%。检查数据库日志（pg_log）发现大量‘could not write to log file’, ‘No space left on device’错误。同时，由于archive_command配置的归档路径可能也位于同一磁盘或已满，导致WAL无法归档，积压在pg_xlog目录下。

**确认根因**: A4-RC-02
**证据**: 1. 操作系统命令 `df -h` 显示数据库数据目录（含pg_xlog）所在磁盘使用率为100%。2. 数据库日志文件（/data/gaussdb/data/db1/pg_log/postgresql-2024-*.log）中存在连续报错：'PANIC: could not write to log file 0000000100000001000000AB at offset 8167424: No space left on device' 以及 'WARNING: archive command failed with exit code 1'。3. 命令 `du -sh /data/gaussdb/data/db1/pg_xlog` 显示该目录大小异常巨大，远超正常保留量。

### 修复措施

紧急清理磁盘空间，恢复WAL写入，然后排查空间满的根本原因并设置预防措施。

**修复操作**:

- 1. 紧急处理：在确保有备份的前提下，清理了该CN节点上非关键的日志文件（如过期的pg_log）和临时文件，快速释放部分磁盘空间。
- 2. 空间释放后，CN节点的WAL写入自动恢复，监控显示查询响应时间迅速回落至正常水平。
- 3. 根因整改：检查并修复归档命令或归档存储，确保其正常运行且有足够空间。调整WAL保留策略（如wal_keep_segments）和归档清理脚本。
- 4. 设置监控：加强对CN节点（特别是数据目录和归档目录）磁盘使用率的监控告警，阈值设置为85%。
