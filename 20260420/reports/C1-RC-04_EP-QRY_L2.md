# 并行查询配置过高导致CPU过载与查询响应变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C1-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C1-RC-04 — 不合理并行查询配置 |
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
| C1-RC-04 | RC | 不合理并行查询配置 | root_cause |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C1-RC-04** → **OB-016**: 并行查询配置参数（如max_parallel_workers_per_gather）设置过高，导致单个查询启动过多并行工作进程，每个进程都消耗CPU资源，使得系统CPU使用率被快速推高。
- **OB-016** → **OB-017**: 大量并行工作进程在CPU上争抢执行时间，导致CPU队列中等待调度的进程数激增，系统负载平均值（load average）因此显著超过物理CPU核心数。
- **OB-017** → **OB-004**: 高系统负载导致CPU调度延迟增加，所有查询（包括并行查询本身和其他并发查询）的指令执行和上下文切换都变慢，最终表现为查询响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务查询的响应时间（P99）较日常基线升高了3-5倍，部分前端请求超时。通过gsql连接到主库，执行简单查询也感觉有明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先怀疑是锁等待或慢查询导致。检查pg_stat_activity和锁信息，未发现大量阻塞。随后检查系统资源。

**观察到的现象**: OB-016, OB-018

**执行的命令**:

```sql
top -H -p `head -1 /proc/`pidof gaussdb`/task/`pidof gaussdb`/children`
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' AND query NOT LIKE '%dbe_perf%' LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT locktype, relation::regclass, mode, granted FROM pg_locks l JOIN pg_stat_activity a ON l.pid = a.pid WHERE a.state='active';"
```

**关键发现**: 1. 操作系统层面显示，gaussdb进程的多个子进程CPU使用率都很高，系统整体CPU使用率持续在95%以上。2. 数据库活动会话中，存在多个状态为'active'的查询，其执行计划显示使用了并行扫描（Gather）。3. 未发现显著的锁等待。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: B2-RC-01: 锁等待不是主要原因，因为wait_event_type多为NULL或CPU。, B1-RC-01: 虽然看到并行扫描，但这是执行计划选择的结果，需要进一步分析为何选择并行以及为何消耗如此高CPU。

### 根因确认 [T+15m]

DBA深入分析CPU高消耗的源头和并行查询配置。检查系统负载和并行查询参数。

**确认根因**: C1-RC-04
**证据**: 1. 执行 `uptime` 命令，显示 load average 为 48, 45, 42，而服务器物理CPU核心数为16。确认了OB-017。2. 查询数据库并行相关参数：`gsql -d postgres -c 'SHOW max_parallel_workers_per_gather;'` 返回结果为 '16'。3. 结合之前观察到的多个并行查询会话，计算得出：单个复杂查询可能启动最多16个并行工作进程，多个此类查询并发时，产生的进程数远超CPU核心数，导致严重的CPU资源争抢和调度负载。这正是CPU使用率高和负载高的直接原因。

### 修复措施

临时降低并行度以快速恢复，后续根据业务负载和硬件资源进行优化配置。

**修复操作**:

- 在业务低峰期，通过gsql动态调整参数：`ALTER SYSTEM SET max_parallel_workers_per_gather TO 4;`
- 执行 `SELECT pg_reload_conf();` 使参数生效（部分会话可能需要重连）。
- 监控CPU使用率和负载平均值，观察到两者迅速下降至正常水平，查询响应时间恢复。
- 制定长期优化方案：根据测试，将 `max_parallel_workers_per_gather` 设置为CPU核心数的1/4，并考虑设置 `parallel_setup_cost` 和 `parallel_tuple_cost` 以更精细地控制优化器选择并行计划的倾向。
