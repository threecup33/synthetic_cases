# 长连接内存泄漏引发swap激增，最终导致数据库磁盘I/O等待率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `enable_thread_pool` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-03** → **OB-020**: 应用层存在内存泄漏的会话（如未释放的游标、未提交的事务持有临时内存），导致数据库进程的私有内存（如会话上下文、临时结果集）持续增长，最终耗尽物理内存，触发操作系统大量使用swap分区进行内存交换。
- **OB-020** → **OB-028**: 操作系统swap使用率持续上升，意味着大量内存页需要在物理内存和磁盘swap分区之间频繁换入换出。这种换页操作（page in/page out）产生了大量额外的、随机的磁盘I/O，与正常的数据库I/O请求叠加，导致磁盘I/O队列深度增加，平均等待时间（await）持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。DBA登录主机，通过 `iostat -x 1` 命令观察到数据库数据盘（/dev/sdb）的 `await` 指标持续在100ms以上，远超平时的5-10ms，同时 `%util` 接近100%。数据库整体响应时间变慢，部分前端应用出现超时。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

初步怀疑是数据库内部大量刷脏或临时文件I/O导致。首先检查数据库内部I/O活动。通过gsql连接数据库，查询 `dbe_perf.session_stat` 和 `dbe_perf.session_memory` 视图，未发现异常大量的物理读或临时文件写入。检查 `pg_stat_bgwriter`，checkpoint活动正常。使用 `free -h` 和 `vmstat 1` 命令查看系统资源，发现物理内存使用率接近100%，swap分区使用量（si/so）持续有数据交换，且swap使用率已从平时的1%上升到40%并持续增长。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE usename NOT LIKE 'gs%';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail ORDER BY totalsize DESC LIMIT 10;"
```

```sql
free -h
```

```sql
vmstat 1
```

**关键发现**: 磁盘I/O等待高，但数据库内部I/O统计未发现明显异常源。系统物理内存耗尽，swap使用率异常高且持续增长，存在大量内存换页。

**考虑的假设**: C4-RC-01, C4-RC-02, C2-RC-01, C2-RC-02
**排除的假设**: C4-RC-01（随机读负载突增）: 数据库内部I/O统计未支持此假设。, C4-RC-02（checkpoint I/O突发）: checkpoint统计和WAL生成速率正常。, C2-RC-01（shared_buffers配置过高）: shared_buffers为32GB，服务器总内存128GB，配置合理。, C2-RC-02（work_mem过大）: work_mem为64MB，并发查询数量未显著变化，不足以耗尽内存。

### 根因确认 [T+30m]

聚焦于内存泄漏问题。使用 `top` 命令按内存排序，发现多个 `gaussdb` 进程的 `RES` 内存远高于正常水平。通过 `gsql` 连接，查询 `pg_stat_activity` 并结合 `dbe_perf.get_global_memory_detail()` 函数，定位到几个已连接数天、状态为 `idle in transaction` 或 `active` 但执行简单查询的会话，其私有内存上下文（如`CacheMemoryContext`）占用了数百MB至GB级别的内存，且随着时间推移缓慢增长。这些会话来自一个使用了连接池但未正确关闭游标和释放语句句柄的Java应用。

**确认根因**: C2-RC-03
**证据**: 1. 存在多个长期存活的数据库连接（长连接）。2. 这些连接的私有内存上下文大小异常，远超典型会话（从 `dbe_perf.session_memory_detail` 和 `dbe_perf.get_global_memory_detail()` 查询确认）。3. 内存增长模式与连接存活时间正相关，符合内存泄漏特征。4. 应用日志证实相关服务存在未正确释放数据库资源的代码缺陷。

### 修复措施

采取短期和长期措施解决。

**修复操作**:

- 短期：在业务低峰期，通过 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE ...` 谨慎终止已确认存在内存泄漏的特定会话，释放被占用的内存。操作后观察，swap使用率开始下降，磁盘 `await` 指标逐渐恢复正常。
- 长期：1. 修复应用代码，确保数据库资源（如Connection、Statement、ResultSet）在使用后于finally块中正确关闭。2. 在连接池配置中增加连接最大存活时间（maxLifetime）和空闲超时（idleTimeout）设置，强制回收可能发生泄漏的连接。3. 考虑在数据库层面设置 `idle_in_transaction_session_timeout` 参数，自动终止长时间空闲的事务。
