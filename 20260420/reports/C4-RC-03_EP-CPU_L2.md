# shared_buffers配置过小引发I/O风暴与CPU高负载

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-CPU_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C4-RC-03** → **OB-028**: shared_buffers配置过小，导致数据库无法缓存足够的热数据页，大量查询需要从磁盘读取数据，引发频繁的物理I/O操作，使得磁盘I/O等待队列变长，await指标持续升高。
- **OB-028** → **OB-017**: 磁盘I/O等待率高导致大量进程被阻塞在I/O操作上，这些进程处于不可中断睡眠状态（D状态），导致系统负载（load average）中包含了大量等待I/O的进程，使得load average值超过CPU核数。
- **OB-017** → **OB-016**: 高负载（load average）意味着大量进程（包括数据库工作进程和OS等待进程）在竞争CPU时间片。虽然部分进程在等待I/O，但当I/O完成或新查询到达时，它们会迅速转为运行状态，争抢CPU资源，导致CPU使用率持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发CPU使用率告警，显示数据库主节点CPU使用率持续超过95%，持续10分钟。通过gsql连接数据库，执行简单查询也感觉响应迟缓。

**观察到的现象**: OB-016

### 排查过程 [T+5m]

首先怀疑是业务查询负载突增或存在大量复杂计算。登录数据库主节点，使用gsql连接，检查当前活跃会话和系统负载。

**观察到的现象**: OB-017, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active';"
```

```sql
top -b -n 1 | head -20
```

```sql
iostat -x 1 5
```

**关键发现**: 1. pg_stat_activity显示有约30个活跃查询，状态多为‘active’，等待事件多为‘DataFileRead’。2. top命令显示系统load average为24（机器为16核）。3. iostat显示磁盘设备await指标持续在150ms以上，util接近100%。

**考虑的假设**: C1-RC-01, C1-RC-05, C4-RC-01
**排除的假设**: C1-RC-01（大量并发全表扫描）：检查pg_stat_user_tables，未发现seq_scan计数在告警期间有异常突增。, C1-RC-05（大量复杂排序/聚合）：检查dbe_perf.session中查询语句，多为简单的点查和范围查询，未发现大量排序/聚合操作。, C4-RC-01（随机读负载突增）：业务方确认查询模式未发生变更，且历史同期未出现此问题，排除了业务侧突变的可能。

### 根因确认 [T+25m]

结合高I/O等待和高系统负载的现象，怀疑是数据库缓存命中率低导致。进一步检查数据库缓冲区命中率和shared_buffers配置。

**确认根因**: C4-RC-03
**证据**: 1. 执行 `gsql -d postgres -c "SELECT sum(blks_hit)*100/(sum(blks_hit)+sum(blks_read)) as cache_hit_ratio FROM dbe_perf.statement;"`，结果显示缓冲区命中率仅为65%，远低于健康阈值（通常>99%）。2. 检查postgresql.conf，发现shared_buffers参数被设置为128MB，而服务器物理内存为64GB。该配置严重偏小，无法有效缓存热数据。3. 查询 `SELECT datname, blks_read, blks_hit FROM dbe_perf.stat_database WHERE datname='业务库名';`，发现blks_read数值极高，印证了物理读频繁。

### 修复措施

动态调整shared_buffers参数，并规划在业务低峰期重启生效。

**修复操作**:

- 1. 评估可用内存，将shared_buffers参数从128MB调整为16GB（约为物理内存的25%）。使用 `gs_guc reload -D /gaussdb/data/db1 -c "shared_buffers=16GB"` 动态加载。注意：动态调整不能超过原shared_buffers的2倍，否则需重启。
- 2. 由于调整幅度大，安排在下一个维护窗口重启数据库实例以完全生效：`gs_ctl restart -D /gaussdb/data/db1 -M primary`。
- 3. 重启后监控显示，磁盘await降至5ms以下，CPU使用率恢复正常（~30%），缓冲区命中率提升至99.8%。
