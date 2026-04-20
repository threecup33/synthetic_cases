# CN节点磁盘满引发WAL写入阻塞并最终触发OOM Killer

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘（包含WAL目录）被写满，导致磁盘使用率监控指标达到或超过预设的告警阈值（如95%）。
- **OB-024** → **OB-025**: 磁盘空间耗尽后，数据库进程尝试写入WAL日志时，由于无法分配新的磁盘块，导致WAL写入操作被阻塞并重试，WAL发送进程（WAL sender）和归档进程（archiver）也因此停滞，使得WAL文件在pg_xlog/pg_wal目录下持续堆积而无法被清理或归档，表现为目录大小异常增长。
- **OB-025** → **OB-019**: WAL写入进程（backend process）因磁盘满而阻塞在I/O系统调用上，持续重试并持有内存不释放。同时，其他需要申请内存的操作（如查询执行）也可能因等待WAL写入完成而阻塞。这些被阻塞的进程持有的内存无法回收，导致系统可用内存快速耗尽，触发Linux内核的OOM Killer机制，强制终止占用内存大的进程（可能是数据库进程或其他系统进程）以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中一个CN节点的操作系统内存使用率急剧下降，并伴随OOM Killer事件日志。同时，该CN节点上的业务应用开始报告连接超时和查询失败。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障CN节点，首先检查系统日志确认OOM事件，然后检查数据库进程状态和资源使用情况。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

**关键发现**: 1. 系统日志确认postgres进程被OOM Killer终止。2. cm_ctl显示该CN节点状态为'Unknown'。3. gsql无法连接本地数据库，提示'could not connect to server: Connection refused'。4. 数据盘(/data)使用率为100%。5. WAL目录(pg_xlog)占用空间异常巨大，远超正常范围。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01: CN进程OOM崩溃。虽然表象是OOM，但初步排查发现磁盘先满，且进程是被内核强制杀死，而非自身内存泄漏崩溃。需要先排查磁盘满的原因。

### 根因确认 [T+15m]

深入分析磁盘满的根本原因，检查归档和WAL清理机制。

**确认根因**: A4-RC-02
**证据**: 执行命令 `ls -l /archive_path/` 发现最近几小时的归档文件缺失。检查数据库日志(pg_log)发现大量错误信息 'could not archive file "xxx": return code 1'，原因是归档目标目录 `/archive_path` 所在的分区也已写满，导致archive_command持续失败。由于归档失败，数据库无法清理旧的WAL日志，WAL在pg_xlog目录下持续累积，最终写满了数据盘。磁盘满导致任何需要写入磁盘的操作（包括新的WAL写入）被阻塞，进而引发进程内存无法释放和OOM。

### 修复措施

清理磁盘空间，恢复归档，重启CN服务。

**修复操作**:

- 1. 紧急清理归档目标目录的过期备份文件，释放空间。
- 2. 手动执行归档命令，将积压的WAL日志归档：`gsql -p 25308 postgres -c 'SELECT pg_switch_xlog();'` (多次执行直至积压减少)。
- 3. 确认archive_command可以成功执行后，清理数据盘上部分已归档的WAL日志（需谨慎操作）。
- 4. 使用cm_ctl启动该CN节点：`cm_ctl start -n cn1`。
- 5. 优化监控，增加对归档目录和WAL目录的磁盘使用率告警。
