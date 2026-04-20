# 长连接内存泄漏引发OOM Killer触发最终导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-03_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-03 — 长连接内存泄漏未释放 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-03 | RC | 长连接内存泄漏未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-03** → **OB-022**: 应用层连接池配置不当，导致大量长连接会话长期不释放，且应用存在内存泄漏（如未释放的游标、未清理的会话级临时对象），使得每个会话的私有内存（如work_mem、temp_buffers）持续累积，最终体现在进程的'other'内存使用率异常升高。
- **OB-022** → **OB-020**: 数据库进程（gaussdb）的私有内存持续泄漏，导致系统可用物理内存被耗尽。操作系统为了维持运行，开始将不活跃的内存页交换（swap）到磁盘上，以腾出物理内存空间，从而引发swap使用率持续上升。
- **OB-020** → **OB-019**: 当swap空间也被大量占用，系统物理内存和swap空间均接近耗尽时，Linux内核的OOM Killer被触发，开始选择并终止占用内存高的进程以回收内存，防止系统完全僵死。
- **OB-019** → **OB-004**: OOM Killer可能终止了关键的数据库后台进程（如WAL writer、checkpointer）或部分工作进程。进程被杀死后重启需要时间，且内存被强制回收导致缓存失效（如shared_buffers内容丢失），后续查询需要从磁盘重新加载数据，导致查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量查询因缓存失效和进程重启后的冷启动，需要从磁盘读取大量数据页。同时，被OOM Killer杀死的进程重启时也需要从磁盘加载数据和WAL日志。这些突增的同步磁盘I/O请求超出了存储设备的处理能力，导致I/O队列堆积，平均等待时间（await）持续处于高位。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-019
- 排除证据: 通过 gsql 连接数据库，使用 'SHOW shared_buffers;' 命令检查，发现 shared_buffers 配置为 16GB，而服务器总物理内存为 64GB，该配置处于合理范围（通常建议为总内存的1/4）。同时，观察操作系统监控，在内存压力出现初期，并非 buffer cache 占用高，而是 GaussDB 进程的 RES 内存持续增长。使用 'top' 命令并按内存排序，可见多个 gaussdb 进程的 RES 远大于其 SHR（共享内存部分），表明是进程私有内存泄漏，而非 shared_buffers 配置问题。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点磁盘平均等待时间（await）持续超过50ms（阈值20ms），同时部分业务接口响应时间（P99）出现尖刺。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先登录服务器，使用 iostat -x 1 命令确认磁盘 await 指标确实持续高位。同时检查数据库活动，发现大量查询状态为 active，但执行时间变长。初步怀疑是存储性能问题或数据库缓存失效。检查 dbe_perf.session_memory 视图，发现部分会话的 used_memory 异常高且持续增长。同时，操作系统 free -m 显示可用内存极低，swap 使用率在快速上升。

**观察到的现象**: OB-022, OB-020, OB-005

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -c "SELECT pid, query_start, state, query FROM dbe_perf.session_memory ORDER BY used_memory DESC LIMIT 10;"
```

```sql
free -m
```

```sql
gsql -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM dbe_perf.session_memory WHERE used_memory > 100*1024*1024);"
```

**关键发现**: 1. 磁盘 await 持续在 60-80ms。2. 多个数据库会话的 used_memory 超过 200MB，且这些会话的 query_start 时间很早（数小时前），但查询状态仍为 active 或 idle in transaction。3. 系统可用内存不足 1%，swap 使用率已达 40% 并增长。

**考虑的假设**: C2-RC-01, C2-RC-03
**排除的假设**: C2-RC-01 (排除原因见 red_herrings 部分)

### 根因确认 [T+45m]

在排查过程中，系统突然出现大量 'gaussdb: segfault' 日志，部分客户端连接断开。检查 /var/log/messages，发现内核日志出现 'Out of memory: Killed process XXXX (gaussdb)'。确认 OOM Killer 已被触发。结合之前发现的长时间 idle 会话持有高内存的现象，深入分析应用连接池配置。与应用团队确认，其使用的连接池未正确配置空闲连接超时和泄漏检测，导致部分有缺陷的业务逻辑（未关闭游标和临时表）的会话长期存在，内存持续累积，最终耗尽系统内存。

**执行的命令**:

```sql
tail -f /var/log/messages | grep -E '(oom|gaussdb)'
```

```sql
gsql -c "SELECT count(*), state FROM pg_stat_activity WHERE backend_type = 'client backend' GROUP BY state;"
```

```sql
gsql -c "SELECT now() - xact_start AS xact_duration, now() - query_start AS query_duration, * FROM pg_stat_activity WHERE state = 'idle in transaction' ORDER BY xact_start LIMIT 5;"
```

**确认根因**: C2-RC-03
**证据**: 1. 内核日志明确记录 OOM Killer 杀死了 gaussdb 进程。2. pg_stat_activity 显示存在大量长时间（超过6小时）的 'idle in transaction' 会话，这些会话的进程 ID 与之前观察到的高内存会话 ID 匹配。3. 强制终止其中一个高内存会话后，通过操作系统监控观察到该进程占用的 RES 内存被释放，验证了内存泄漏存在于这些特定会话中。4. 与应用配置核对，确认其连接池的 minIdle 设置过高且未设置 testOnBorrow 或 validationQuery，导致泄漏连接无法被回收。

### 修复措施

1. 紧急措施：通过 pg_terminate_backend() 分批终止 identified 的长时间 idle 且高内存的会话，快速释放内存。2. 优化配置：指导应用团队调整连接池配置，设置合理的空闲连接超时（idleTimeout）和连接有效性检测。3. 监控加固：在数据库层面增加对长时间 idle 事务和会话内存使用的监控告警。4. 代码审查：推动应用侧修复未正确释放游标和临时对象的代码逻辑。

**修复操作**:

- SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND now() - xact_start > interval '1 hour';
- 与应用团队协作修改连接池配置：设置 maxIdleTime=10分钟，增加 testWhileIdle=true。
- 部署脚本定期查询 dbe_perf.session_memory 并告警 used_memory > work_mem * 5 的会话。
