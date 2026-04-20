# 存储I/O无响应致数据库查询大面积Hang

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A6-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A6-RC-04 — 进程等待I/O响应无超时机制 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A6-RC-04 | RC | 进程等待I/O响应无超时机制 | root_cause |
| OB-047 | OB | strace显示进程卡在系统调用 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A6-RC-04** → **OB-047**: 数据库后端进程在执行查询时，需要从存储读取数据页。由于存储设备（如SAN/NAS）出现暂时性I/O延迟或故障，进程在发起`read()`或`pread()`系统调用后，内核等待底层存储驱动响应。由于该I/O操作没有设置超时机制，进程被无限期阻塞在系统调用中，无法返回用户态。使用strace工具可以观察到进程长时间停留在`pread64`或`read`系统调用状态。
- **OB-047** → **OB-005**: 进程卡在等待I/O响应的系统调用中，导致该进程无法继续执行查询逻辑，也无法响应客户端。在`pg_stat_activity`视图中，该会话的`state`显示为`active`，但`wait_event`可能为空或显示为`IO`（取决于版本），且查询执行时间持续增长，但没有任何进展。其他依赖该进程释放锁或资源的会话也可能被阻塞。
- **OB-005** → **OB-004**: 大量前端应用发起的查询请求，其对应的后端进程因等待I/O而长时间无进展，无法返回结果。应用连接池中的连接被这些挂起的查询占用，新的查询请求要么排队等待，要么因连接池耗尽而失败。从应用视角看，所有涉及该慢存储上数据的查询响应时间都异常升高，甚至超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务接口响应时间从毫秒级飙升至数十秒，大量请求超时。监控大盘显示数据库平均查询响应时间（RT）曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主库，使用gsql检查当前活动会话。发现大量会话状态为`active`，但已运行很长时间且没有变化。检查系统资源，CPU和内存使用率正常，但磁盘I/O监控显示某块数据盘的`await`指标异常高。初步怀疑是锁竞争或慢查询导致。

**观察到的现象**: OB-005

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event, query FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted, pid FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.state = 'active';"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: `pg_stat_activity`显示超过50个会话的`state`为`active`，`wait_event`多为空或`DataFileRead`，查询已运行数分钟至数十分钟。`pg_locks`未发现大量锁等待。`top`显示CPU idle较高。`iostat`显示`/dev/sdb`（数据盘）的`await`持续在5000ms以上，但`%util`并不高，疑似存储端问题。

**考虑的假设**: B2-RC-01, B3-RC-01
**排除的假设**: B2-RC-01（等待行锁）: pg_locks查询未发现大量未授予的行锁。, B3-RC-01（长事务持锁）: 未发现持有AccessExclusiveLock的长时间未提交事务。

### 根因确认 [T+25m]

排除锁问题后，DBA将焦点转向I/O。选取一个长时间`active`且`wait_event`为`DataFileRead`的进程PID（例如12345），使用strace进行跟踪，发现进程卡在特定的系统调用上。同时，联系存储团队检查对应LUN的状态。

**执行的命令**:

```sql
strace -p 12345 -T -tt -o /tmp/strace_12345.log
```

```sql
cat /tmp/strace_12345.log | tail -20
```

```sql
gsql -d postgres -c "SELECT pg_relation_filepath('schema_name.table_name');" # 根据挂起查询涉及的表定位文件
```

```sql
存储团队检查命令：检查对应存储阵列LUN的路径状态和延迟
```

**确认根因**: A6-RC-04
**证据**: 1. `strace`日志显示进程12345反复且长时间地执行`pread64(文件描述符, 缓冲区, 8192, 偏移量) = ?`，并且没有返回（即没有等号后的返回值），表明进程在`pread64`系统调用中被阻塞。2. 存储团队反馈，承载该数据文件的存储LUN因后端控制器固件bug导致部分I/O路径无响应，但未触发路径故障切换。3. 数据库进程在发起该I/O请求后，由于内核/驱动层对此类存储I/O没有设置超时或超时时间极长，导致进程无限期等待，形成Hang。

### 修复措施

临时恢复业务并根治问题。

**修复操作**:

- 1. 【临时恢复】与业务方确认后，使用`SELECT pg_terminate_backend(pid);`强制终止所有卡在I/O上的后端进程。操作后，应用响应时间恢复正常。
- 2. 【存储修复】协调存储团队对故障存储控制器进行固件升级并重启，修复I/O路径无响应的bug。
- 3. 【预防措施】评估并调整操作系统层面的存储多路径超时参数（如`device-mapper-multipath`的`no_path_retry`和`polling_interval`），配置更积极的故障切换策略。在数据库层面，考虑对非关键查询设置`statement_timeout`，避免单个查询耗尽连接资源。
