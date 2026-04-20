# 日志文件无限增长导致磁盘满，引发查询性能全面劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
  - `log_directory` = `pg_log`
  - `log_min_duration_statement` = `0`
  - `log_rotation_age` = `0`
  - `log_rotation_size` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 由于日志文件（如 pg_log/ 下的运行日志）未配置日志轮转或日志级别设置不当（如 log_min_duration_statement=0），导致日志文件持续写入且无限增长，快速消耗磁盘空间。
- **OB-024** → **OB-031**: 当数据盘（通常与日志文件同盘）使用率超过95%后，文件系统剩余空间不足，导致数据库进程（如 backend、checkpointer）在写入WAL、数据文件或临时文件时，I/O操作因等待可用块分配而排队，磁盘I/O等待时间（await）急剧上升。
- **OB-031** → **OB-004**: 存储读写延迟（await）的持续高位，导致所有依赖磁盘I/O的数据库操作（如全表扫描、索引扫描、WAL写入、checkpoint刷脏）都变得缓慢，最终表现为应用层感知的查询响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务查询的响应时间（P99）从平时的毫秒级飙升至数秒甚至数十秒，用户投诉页面加载超时。通过 gsql 连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

初步怀疑是SQL性能问题或资源争抢。首先检查数据库活动会话和锁情况。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks l JOIN dbe_perf.session s ON l.pid = s.pid WHERE NOT granted;"
```

**关键发现**: 活动会话中并未发现大量锁等待（wait_event_type 多为 IO），且查询本身并不复杂。排除了锁竞争（B3）和语句Hang（B2）的常见原因。

**考虑的假设**: B3-RC-01, B2-RC-02
**排除的假设**: B3-RC-01（未发现大量未授权的锁等待）, B2-RC-02（会话状态为active而非idle in transaction，且I/O等待是现象而非原因）

### 排查过程 [T+25m]

转向检查系统资源。使用操作系统命令检查数据库所在服务器的磁盘和I/O状态。

**观察到的现象**: OB-024, OB-031

**执行的命令**:

```sql
df -h /data
```

```sql
iostat -x 1 5
```

```sql
du -sh /data/gaussdb/data/pg_log/
```

**关键发现**: 发现 /data 分区使用率已达98%。iostat显示磁盘 await 指标持续在200ms以上，util接近100%。进一步发现 /data/gaussdb/data/pg_log/ 目录大小异常，达到200GB，且内部有大量巨大的 .log 文件。

**考虑的假设**: C3-RC-03, C3-RC-01, C3-RC-05
**排除的假设**: C3-RC-03（检查主要业务表大小无异常膨胀）, C3-RC-01（检查WAL目录 pg_xlog 大小正常，且归档状态正常）

### 根因确认 [T+40m]

深入分析日志配置和增长原因。检查数据库日志相关参数，并查看最新日志内容。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW log_min_duration_statement; SHOW log_rotation_age; SHOW log_rotation_size;"
```

```sql
tail -n 100 /data/gaussdb/data/pg_log/postgresql-2024-*.log | head -20
```

**确认根因**: C3-RC-05
**证据**: 关键证据：1. 参数 `log_min_duration_statement=0`，导致所有SQL语句无论执行时间长短都被记录。2. 参数 `log_rotation_age` 和 `log_rotation_size` 均为0，意味着日志文件永不轮转。3. 查看日志内容，充满了大量执行时间极短（<1ms）的简单查询记录。这证实了由于配置不当，运行日志记录了海量冗余信息且无限增长，最终撑满磁盘。

### 修复措施

紧急清理磁盘并修正日志配置，防止问题复发。

**修复操作**:

- 1. 紧急清理：使用 `find /data/gaussdb/data/pg_log -name '*.log' -mtime +7 -delete` 删除7天前的历史日志文件（保留近期用于排查）。
- 2. 立即释放空间：清理后，磁盘使用率下降至70%。
- 3. 动态调整配置：通过 gsql 执行 `ALTER SYSTEM SET log_min_duration_statement TO 1000;` (记录超过1秒的语句)。
- 4. 配置日志轮转：`ALTER SYSTEM SET log_rotation_age TO '1d'; ALTER SYSTEM SET log_rotation_size TO '100MB';`。
- 5. 重载配置：`SELECT pg_reload_conf();`。
- 6. 监控验证：观察磁盘I/O await 指标迅速回落至正常水平（<10ms），应用查询响应时间恢复正常。
