# 长连接内存泄漏与全表扫描并发导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-DIO_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| C1-RC-01 | RC | 大量并发全表扫描 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-03** → **OB-019**: 长连接内存泄漏导致数据库进程内存持续增长，最终触发操作系统OOM Killer，强制终止部分进程以释放内存。
- **C1-RC-01** → **OB-016**: 大量并发全表扫描操作是CPU密集型任务，导致数据库服务器CPU使用率持续处于高位。
- **OB-019** → **OB-020**: OOM Killer触发后，系统内存压力暂时缓解，但内存泄漏根源未除，系统被迫频繁使用swap空间，导致swap使用率持续上升。
- **OB-020** → **OB-004**: swap使用率高导致内存页频繁换入换出，磁盘I/O成为瓶颈，查询需要等待内存数据，响应时间显著升高。
- **OB-016** → **OB-017**: CPU使用率持续高位导致大量进程在运行队列中等待CPU时间片，系统负载平均值（load average）因此超过CPU物理核心数。
- **OB-004** → **OB-005**: 查询响应时间异常升高，部分复杂查询因等待I/O和CPU资源，长时间处于running状态而无实际进展。
- **OB-017** → **OB-028**: 高系统负载（load average）意味着大量进程处于可运行或不可中断睡眠（如等待I/O）状态，磁盘I/O队列深度增加，导致平均I/O等待时间（await）持续升高。
- **OB-005** → **OB-028**: 大量长时间运行的查询（包括全表扫描）持续产生磁盘I/O请求，加剧了磁盘I/O队列的拥堵，进一步推高了I/O等待时间。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-004
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示配置为 16GB。服务器总内存为 128GB，shared_buffers 占比仅为 12.5%，远未达到挤占操作系统缓存的程度。同时，`free -h` 命令显示 buffers/cache 仍有大量空闲，排除此假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019, OB-016
- 排除证据: 检查 `SHOW work_mem;` 显示为 64MB。查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail`，发现当前活跃会话的实际 work_mem 使用量远低于配置值。同时，通过 `top` 命令观察，内存增长主要来自少数几个长时间存在的 `gaussdb` 进程，而非大量并发会话的瞬时内存叠加，因此排除 work_mem 配置问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点磁盘平均等待时间（await）持续超过100ms，I/O使用率接近100%。同时，业务侧反馈多个关键查询响应变慢，部分页面加载超时。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+15m]

登录数据库主节点，首先检查操作系统资源。使用 `iostat -x 1` 确认磁盘 await 指标异常高。`top` 命令显示系统负载（load average）高达 48（机器为16核），且多个 `gaussdb` 进程CPU使用率接近100%。`free -h` 显示可用内存极低，swap使用率在快速上升。初步怀疑是内存不足引发swap，进而导致I/O瓶颈。

**观察到的现象**: OB-028, OB-016, OB-017, OB-020, OB-019

**执行的命令**:

```sql
iostat -x 1
```

```sql
top
```

```sql
free -h
```

```sql
dmesg | tail -20
```

**关键发现**: 1. 磁盘 await > 150ms。2. Load average: 48。3. Swap使用率从10%升至40%并持续增长。4. dmesg 显示有进程被 OOM Killer 终止。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03, C1-RC-01
**排除的假设**: C2-RC-01 (通过检查 shared_buffers 配置和 free 命令排除), C2-RC-02 (通过检查 work_mem 配置和 session_memory 视图排除)

### 根因确认 [T+45m]

排除配置问题后，聚焦于进程级内存使用。使用 `ps aux | grep gaussdb` 观察进程运行时间，发现几个 `gaussdb` 子进程已持续运行数周，且 RES 内存占用异常高（超过20GB）。通过 gsql 查询 `dbe_perf.session_memory` 和 `pg_stat_activity`，关联发现这些高内存进程对应的是几个长期未断开的应用程序连接，其 `used_memory` 字段值异常巨大且持续增长。同时，`pg_stat_activity` 显示当前有大量状态为 'active' 的查询，其查询文本多为对大表的无索引扫描。结合 `vmstat` 和 `iostat`，确认高CPU和I/O负载与这些全表扫描查询的时间点完全吻合。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
gsql -c "SELECT pid, query_start, state, query, used_memory FROM dbe_perf.session_memory sm JOIN pg_stat_activity psa ON sm.sessionid = psa.pid WHERE psa.pid <> pg_backend_pid() ORDER BY used_memory DESC LIMIT 10;"
```

```sql
vmstat 1
```

```sql
gsql -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 5;"
```

**确认根因**: C2-RC-03, C1-RC-01
**证据**: 1. 存在多个运行时间超过2周的会话，其 used_memory 高达数GB，且在新连接创建、旧连接未释放的日常模式下持续累积，这是典型的内存泄漏迹象。2. `pg_stat_user_tables` 显示某核心业务表在过去几分钟内 seq_tup_read 激增数亿，确认存在突发的大量全表扫描。两个根因共同作用：内存泄漏导致OOM和swap，全表扫描消耗CPU并产生大量物理I/O，最终汇聚成磁盘I/O等待极高的表象。

### 修复措施

采取短期缓解和长期根治措施。

**修复操作**:

- 短期：1. 在业务低峰期，通过 `SELECT pg_terminate_backend(pid);` 谨慎终止已确认内存泄漏的少数几个长连接，立即释放内存。2. 为正在全表扫描的查询紧急创建缺失的索引。3. 重启受OOM影响的数据库进程（备库先升主，再重启原主）。
- 长期：1. 联系应用团队修复连接池配置，确保连接定期回收，避免长连接内存泄漏。2. 审查所有慢查询，优化SQL，确保关键查询路径上有索引。3. 设置数据库参数 `session_memory_limit` 和 `statement_mem_limit` 限制单个会话内存。4. 增强监控，对连接时长和会话内存设置告警。
