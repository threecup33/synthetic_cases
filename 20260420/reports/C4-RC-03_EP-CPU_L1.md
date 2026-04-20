# shared_buffers配置过小引发磁盘I/O瓶颈，最终导致CPU使用率飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-CPU_L1` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-03** → **OB-028**: shared_buffers配置过小，导致数据库无法缓存足够的热数据页。大量查询无法从内存中获取数据，必须频繁地从磁盘读取数据，造成磁盘I/O等待队列堆积，iostat观察到磁盘await指标持续处于高位。
- **OB-028** → **OB-016**: 高磁盘I/O等待导致大量进程被阻塞在I/O操作上。当I/O完成时，这些进程被唤醒并进入可运行状态，CPU需要处理大量积压的请求，导致CPU使用率被推高至90%以上，形成CPU饱和现象。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续时间超过15分钟。告警来源为操作系统监控。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

DBA登录主节点，首先怀疑是大量并发查询或计算密集型操作导致CPU饱和。使用gsql连接数据库，查询当前活跃会话和资源消耗情况。

**观察到的现象**: OB-018, OB-028

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -d postgres -p 5432 -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -p 5432 -c "SELECT datname, pid, usename, application_name, client_addr, backend_start, xact_start, query_start, state_change, waiting, state, query FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: top命令确认gaussdb进程CPU占用率极高。pg_stat_activity显示有大量活跃查询，状态多为‘active’，但wait_event_type多为‘IO’，wait_event多为‘DataFileRead’。这表明大量会话在等待磁盘I/O，而非进行CPU计算。

**考虑的假设**: C1-RC-01, C1-RC-02, C4-RC-01
**排除的假设**: C1-RC-01 (大量并发全表扫描)：虽然存在全表扫描，但会话状态显示主要阻塞在I/O等待，而非CPU计算。, C1-RC-02 (高并发短查询CPU争抢)：查询多为分析型查询，并非短查询，且等待事件指向I/O。, C4-RC-01 (随机读负载突增)：业务方确认查询模式未发生突变，负载平稳。

### 根因确认 [T+25m]

DBA进一步分析I/O等待的根本原因。检查数据库缓冲区命中率和操作系统磁盘I/O状态。

**确认根因**: C4-RC-03
**证据**: 1. 执行 `gsql -d postgres -p 5432 -c "SELECT datname, blks_hit, blks_read, round(blks_hit*100/(blks_hit+blks_read+1),2) as hit_ratio FROM pg_stat_database;"` 发现缓冲区命中率极低，仅为65%（正常应>99%）。
2. 执行 `iostat -x 1 10` 观察到磁盘设备util接近100%，await指标持续在100ms以上，证实存在严重的I/O瓶颈。
3. 检查配置文件 `cat /gaussdb/data/db1/postgresql.conf | grep shared_buffers`，发现shared_buffers仅配置为128MB，相对于32GB的物理内存和数百GB的业务数据量严重不足。这是导致缓存命中率低、频繁发生物理读（cache miss）的直接原因。

### 修复措施

动态调整shared_buffers参数，并规划后续优化。

**修复操作**:

- 在业务低峰期，使用gsql执行 `ALTER SYSTEM SET shared_buffers TO '8GB';` 动态调整参数（openGauss 5.0支持动态修改shared_buffers）。
- 执行 `SELECT pg_reload_conf();` 使配置生效。
- 观察监控，确认磁盘await指标下降，CPU使用率回落至正常水平（30%-40%）。
- 将参数修改写入postgresql.conf文件，确保重启后生效。
- 建议后续根据业务负载和内存情况，进一步优化shared_buffers大小，并考虑使用dbe_perf.statement视图分析TOP SQL，优化索引。
