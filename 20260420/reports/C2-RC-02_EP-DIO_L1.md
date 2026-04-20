# 高并发查询因work_mem配置过高触发内存交换，导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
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
  - `work_mem` = `256MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-02** → **OB-020**: work_mem参数设置过高（如256MB），当大量并发查询同时执行排序、哈希连接等操作时，每个会话都会申请大量内存，导致物理内存迅速耗尽，操作系统被迫将内存页交换（swap）到磁盘，以腾出物理内存空间。
- **OB-020** → **OB-028**: 操作系统频繁进行内存页换入换出（swap in/out），产生了大量额外的磁盘I/O操作。这些I/O与数据库本身的读写I/O叠加，导致磁盘队列深度增加，I/O等待时间（await）持续升高，表现为磁盘I/O饱和。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续超过50ms的告警，告警持续10分钟未恢复。同时，业务侧反馈多个应用查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

登录主库节点，首先检查操作系统层面的I/O和内存状态，以区分是数据库内部I/O压力还是系统资源问题。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
free -h
```

```sql
vmstat 1 5
```

```sql
top -b -n 1 | head -20
```

**关键发现**: iostat显示磁盘await指标持续在80-120ms高位，%util接近100%。free命令显示可用内存（available）极低，swap使用量（used）在持续快速增长。vmstat显示si（swap in）和so（swap out）指标持续非零，且数值较高。top显示GaussDB进程占用大量内存，但CPU使用率并不极端。

**考虑的假设**: C4-RC-01, C4-RC-02, C2-RC-02
**排除的假设**: C4-RC-01 (随机读负载突增)：检查pg_stat_statements视图，未发现大量新的或突增的随机读密集型查询模式。, C4-RC-02 (checkpoint期间full_page_writes致I/O突发)：检查pg_stat_bgwriter，checkpoints_timed和checkpoints_req数量正常，未发现checkpoint频率异常。

### 根因确认 [T+15m]

怀疑是内存不足导致swap，进而引发I/O问题。进一步排查数据库内存配置和当前会话内存使用情况。

**确认根因**: C2-RC-02
**证据**: 1. 使用gsql连接数据库，查询work_mem配置：`SHOW work_mem;`，结果为256MB。
2. 查询当前活跃会话及其内存使用：`SELECT pid, query, application_name, state, (pg_stat_get_activity_memory_contexts(pid)->'work_mem')::bigint as work_mem_used FROM pg_stat_activity WHERE state = 'active' AND pid <> pg_backend_pid();`。发现大量（约200个）并发活跃会话，每个会话的work_mem_used都接近或达到256MB。
3. 估算并发内存消耗：200个会话 * 256MB ≈ 50GB，远超服务器物理内存（32GB）。结合之前观察到的swap持续增长，确认根因为work_mem配置过高，在高并发场景下导致物理内存耗尽，触发大量swap，进而引发磁盘I/O瓶颈。

### 修复措施

动态调整work_mem参数，并优化相关查询。

**修复操作**:

- 1. 在业务低峰期，通过gsql执行动态调整：`SET work_mem TO '16MB';`（针对当前会话）并观察影响。确认有效后，在postgresql.conf中将work_mem从256MB修改为16MB。
- 2. 使用gs_ctl reload重新加载配置：`gs_ctl reload -D /gaussdb/data/db1`。
- 3. 建议业务侧对需要大内存的复杂查询（如大表排序、哈希连接）进行优化，例如增加索引、分批处理。
- 4. 监控swap使用率和磁盘I/O等待时间，确认指标恢复正常。
