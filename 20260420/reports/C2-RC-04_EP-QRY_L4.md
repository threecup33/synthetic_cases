# 应用连接池泄漏与突发高并发共同导致内存耗尽与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-012 | OB | 锁等待时间超过lock_timeout | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-04** → **OB-019**: 应用层连接池配置不当，导致大量长连接持有未释放的动态内存（如游标、临时结果集），内存使用量持续攀升，最终触发操作系统的OOM Killer机制，强制终止进程以释放内存。
- **B1-RC-10** → **OB-016**: 应用突发大量连接，远超数据库正常处理能力，导致大量并发查询争抢CPU资源，系统CPU使用率被推高至接近饱和。
- **OB-019** → **OB-020**: OOM Killer频繁触发，导致数据库进程（如gaussdb、gs_clean）被意外终止后重启，进程重启期间内存页被换出到swap分区，且由于内存压力持续存在，swap使用率不断上升。
- **OB-020** → **OB-028**: 高swap使用率导致大量内存页需要在物理内存和磁盘swap分区之间换入换出，产生大量额外的磁盘I/O，显著提高了磁盘I/O等待时间（await）。
- **OB-016** → **OB-005**: CPU使用率持续高位，导致查询调度和执行队列积压，大量查询处于‘running’状态但无法获得足够的CPU时间片来推进计算，表现为长时间无进展。
- **OB-028** → **OB-012**: 磁盘I/O等待时间高，导致持有锁的事务（如更新操作）因等待I/O完成而无法快速提交，进而阻塞其他等待相同锁的查询，锁等待时间超过预设的lock_timeout。
- **OB-005** → **OB-004**: 大量查询长时间处于‘running’状态，无法返回结果，从应用视角看，整体查询响应时间（包括排队、执行、等待）显著升高。
- **OB-012** → **OB-004**: 锁等待超时导致查询被中止或长时间挂起，直接增加了这些查询的响应时间，并可能引发应用重试，进一步加剧负载和响应延迟。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示配置为 16GB，而服务器总物理内存为 64GB。同时检查 `/proc/meminfo`，发现 `MemFree` 和 `Cached` 在问题发生前仍保持健康水平，并未出现操作系统缓存被严重挤占的迹象。排除此假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-016, OB-019
- 排除证据: 检查 `SHOW work_mem;` 显示为 64MB，属于合理范围。进一步查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail`，发现当前会话的work_mem使用峰值远未达到配置上限，且未观察到大量并发排序/哈希操作。同时，`pg_stat_activity` 中未出现大量因排序而写入临时文件的查询。排除此假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务接口响应时间从平均200ms飙升至10秒以上，大量请求超时，用户投诉激增。通过监控大盘初步观察，数据库主节点查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录数据库主节点，使用 gsql 检查当前活动会话和系统状态。
1. 检查活跃会话和等待事件。
2. 检查系统资源使用情况。
3. 初步怀疑是内存配置问题（C2-RC-01, C2-RC-02），并进行排查。

**观察到的现象**: OB-005, OB-016, OB-017, OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state, wait_event_type FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state, wait_event_type;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, wait_event, query FROM pg_stat_activity WHERE state='active' ORDER BY xact_start LIMIT 20;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
gsql -d postgres -c "SHOW shared_buffers; SHOW work_mem;"
```

```sql
cat /proc/meminfo | grep -E '^(MemTotal|MemFree|Cached|SwapCached|SwapTotal|SwapFree)'
```

**关键发现**: 发现大量会话状态为 'active'，但 wait_event 多为 'ClientRead' 或 'IO' 相关。操作系统层面，CPU使用率超过95%，load average达到48（16核机器），swap使用率从5%快速上升至40%。数据库参数 shared_buffers=16GB, work_mem=64MB。初步排除 shared_buffers 配置过高（仍有足够OS缓存）和 work_mem 并发消耗过大（未见大量排序操作）的可能性。

**考虑的假设**: C2-RC-01, C2-RC-02
**排除的假设**: C2-RC-01 (shared_buffers配置证据不足), C2-RC-02 (work_mem使用未达上限)

### 根因确认 [T+45m]

排除配置问题后，深入分析内存消耗细节和连接模式。
1. 分析进程内存使用和OOM事件。
2. 分析连接数趋势和会话内存详情。
3. 与应用团队核对部署变更。

**执行的命令**:

```sql
dmesg | grep -i 'killed process' | tail -20
```

```sql
ps aux | grep gaussdb | grep -v grep | awk '{print $2, $4, $6/1024"MB"}'
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity;"
```

```sql
gsql -d postgres -c "SELECT count(*), application_name FROM pg_stat_activity GROUP BY application_name ORDER BY count DESC;"
```

```sql
gsql -d postgres -c "SELECT s.pid, s.query_start, s.state, sm.used_memory, sm.peak_memory FROM pg_stat_activity s JOIN dbe_perf.session_memory sm ON s.sessionid = sm.sessionid WHERE s.application_name = 'ProblematicApp' ORDER BY sm.peak_memory DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory_detail WHERE sessionid IN (SELECT sessionid FROM pg_stat_activity WHERE application_name = 'ProblematicApp') AND memorytype = 'CURSOR';"
```

**确认根因**: C2-RC-04, B1-RC-10
**证据**: 1. dmesg 显示近期多次出现 `'gaussdb' process killed by OOM` 日志，确认 OB-019 发生。
2. `pg_stat_activity` 显示连接数突然从稳态300激增至900+，接近 max_connections，且大部分来自同一个应用（'ProblemApp'），确认存在异常高并发（B1-RC-10）。
3. 对问题应用会话的内存分析显示，大量会话的 `used_memory` 和 `peak_memory` 异常高，且 `session_memory_detail` 中 `CURSOR` 类型内存占用巨大且持续增长，即使会话处于空闲状态也未释放。与应用团队确认，其新版本连接池存在缺陷，未正确关闭游标，导致每个连接持有的动态内存（游标上下文）持续累积（C2-RC-04）。
4. 高并发连接与每个连接的内存泄漏叠加，导致系统内存迅速耗尽，触发OOM和swap，进而引发CPU、I/O、锁等一系列连锁问题，最终表现为查询超时。

### 修复措施

采取紧急措施恢复服务，并推动根本解决。

**修复操作**:

- 紧急阶段：通过 cm_ctl 手动重启主数据库节点，强制释放所有泄漏的内存。重启后，监控显示资源指标恢复正常，查询响应时间回落。
- 临时规避：在应用修复前，通过 gsql 执行 `ALTER SYSTEM SET max_connections = 500;` 并重载配置，限制异常应用的连接数，防止其耗尽所有连接资源。
- 根本解决：推动应用团队修复其连接池代码，确保游标在使用后立即正确关闭。修复后，观察 session_memory 中 CURSOR 内存不再异常增长。
- 长期优化：建议应用团队优化连接池配置，增加空闲连接回收和泄漏检测机制。
