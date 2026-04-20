# 长连接内存泄漏导致内存耗尽，引发swap激增与查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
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
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-03** → **OB-020**: 应用连接池配置不当，导致大量长连接未释放，且应用逻辑存在内存泄漏（如未释放游标、未清理会话级临时对象），导致每个连接占用的内存持续增长，最终耗尽物理内存，迫使操作系统频繁使用swap空间来满足内存需求。
- **OB-020** → **OB-028**: 由于物理内存耗尽，大量活跃数据页被交换到swap分区。当数据库进程需要访问这些数据时，会产生大量的磁盘I/O操作（从swap分区读取），导致磁盘I/O等待队列变长，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 查询执行过程中，需要频繁访问数据页。由于磁盘I/O等待时间极高，数据页的读取速度成为瓶颈，导致查询的整体响应时间异常升高，用户感知到明显的性能下降。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务查询响应时间从毫秒级骤升至数秒甚至数十秒，用户投诉应用超时。通过监控系统初步观察，主库节点查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+15m]

DBA登录主库节点进行排查。首先检查数据库活动会话和锁等待情况，未发现大量锁争用。随后检查操作系统资源使用情况。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='active';"
```

```sql
top -b -n 1 | head -20
```

```sql
free -h
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示大量'idle'和'active'状态的连接，总数接近max_connections上限。2. 操作系统free命令显示可用内存几乎为0，swap使用率高达80%且持续增长。3. iostat显示磁盘await指标持续超过200ms，util接近100%。

**考虑的假设**: C4-RC-01, C4-RC-05, C2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增): 检查pg_stat_statements未发现新的高IOPS查询模式。, C4-RC-05 (存储硬件性能退化): 备用节点I/O指标正常，排除共享存储硬件问题。, C2-RC-02 (work_mem过大致并发内存消耗): 检查当前活跃查询的work_mem使用，未发现异常高的并发排序/哈希操作。

### 根因确认 [T+45m]

DBA怀疑是内存泄漏导致。进一步分析数据库进程内存使用和连接行为。

**确认根因**: C2-RC-03
**证据**: 1. 使用`ps aux | grep gaussdb`查看主进程RSS内存，发现其远大于shared_buffers配置。2. 使用`gsql -d postgres -c \"SELECT pid, query_start, state_change, state, query FROM pg_stat_activity WHERE backend_type = 'client backend' AND state != 'idle' ORDER BY query_start LIMIT 20;\"`发现大量连接已持续活跃数小时，但执行的查询很简单。3. 使用GaussDB提供的`dbe_perf.session_memory_detail`视图（或`pg_stat_get_session_memory_detail`函数）追踪具体连接的内存上下文，发现多个长连接的`SessionContext`和`TempSmallContext`内存上下文占用异常高且持续增长，与连接存活时间正相关。结合应用日志分析，确认应用使用了固定大小的连接池，但未正确关闭游标和清理会话级临时表，导致内存随连接生命周期泄漏。

### 修复措施

修复措施分为紧急缓解和根本解决。

**修复操作**:

- 紧急措施：在业务低峰期，通过`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE backend_type = 'client backend' AND state = 'idle' AND state_change < now() - interval '1 hour';`谨慎清理部分空闲长连接，释放内存。
- 根本解决：1. 联系应用团队修复代码，确保游标使用后显式关闭，并避免在会话级创建长期存在的临时对象。2. 建议应用配置合理的连接池空闲超时时间。3. 为数据库节点增加物理内存。
