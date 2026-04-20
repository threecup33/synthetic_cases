# shared_buffers配置过高导致内存争抢引发查询性能骤降

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-01** → **OB-020**: shared_buffers配置过高，导致操作系统可用内存（包括文件系统缓存）被严重挤占。当物理内存不足时，操作系统开始将不活跃的内存页交换（swap）到磁盘，以腾出空间，表现为swap使用率持续上升。
- **OB-020** → **OB-028**: 由于大量内存页被交换到磁盘，当数据库进程需要访问这些数据时，会触发大量的磁盘I/O操作（swap in/out）。同时，被挤占的OS cache也导致数据库的磁盘读操作无法利用缓存，直接访问磁盘。这两者叠加导致磁盘I/O队列变长，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）高，意味着每个需要读取或写入磁盘的查询操作都被阻塞在I/O上，等待磁盘响应。这直接导致查询的整体执行时间（响应时间）异常升高，用户感知为查询变慢或超时。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个核心业务查询响应时间从平时的毫秒级飙升至数秒甚至数十秒，部分前端请求超时。通过gsql连接到数据库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是锁或慢查询导致。检查pg_stat_activity和锁信息，未发现大量阻塞或异常长事务。检查系统资源，发现数据库服务器CPU使用率正常（~30%），但磁盘I/O等待异常高。

**观察到的现象**: OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

```sql
iostat -x 1 5
```

**关键发现**: iostat显示磁盘设备（例如/dev/sdb）的await指标持续在100ms以上，远高于正常值（<10ms），%util接近100%。这表明磁盘I/O是瓶颈。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-01 (随机读负载突增)：检查pg_stat_statements和历史监控，未发现查询模式有剧烈变化。, C4-RC-02 (checkpoint)：检查pg_stat_bgwriter，checkpoint频率正常，且当前并非checkpoint期间。, C4-RC-03 (shared_buffers过小)：shared_buffers配置为32GB，理论上不小。

### 根因确认 [T+25m]

磁盘I/O等待高，但业务负载未变，怀疑是内存不足导致大量换页。检查操作系统内存和swap使用情况。

**确认根因**: C2-RC-01
**证据**: 执行 `free -h` 和 `vmstat 1` 发现，服务器总内存64GB，shared_buffers配置为32GB。可用内存（free+buffers/cache）极低，swap使用量在持续增长且swap in/out频繁。这表明物理内存被数据库进程（主要是shared_buffers）大量占用，挤占了操作系统文件缓存（OS cache）所需的内存。当OS cache不足且物理内存耗尽时，系统被迫使用swap，导致所有I/O（包括数据库读数据和系统换页）都排队在磁盘上，引发I/O等待飙升，最终表现为查询响应时间升高。根本原因是shared_buffers配置（32GB）相对于总内存（64GB）比例过高。

### 修复措施

动态调整shared_buffers参数，并规划后续优化。

**修复操作**:

- 通过gsql连接数据库，执行 `ALTER SYSTEM SET shared_buffers TO '16GB';`
- 执行 `SELECT pg_reload_conf();` 使配置生效（注意：shared_buffers完全生效需要重启，但重载后新连接会使用新值，且能缓解内存压力）。
- 监控swap使用率和磁盘I/O await，观察到指标逐渐恢复正常。
- 制定计划，在业务低峰期重启数据库实例，使shared_buffers新配置完全生效。并建议未来扩容服务器内存。
