# shared_buffers配置过高引发swap风暴导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `1GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-01** → **OB-020**: shared_buffers配置为物理内存的80%，导致操作系统可用内存（包括page cache）严重不足。当数据库需要读取不在shared_buffers中的数据页时，操作系统因page cache被挤占，无法提供缓存命中，频繁触发缺页中断，进而迫使操作系统将其他进程的内存页交换（swap）到磁盘以腾出空间，导致swap使用率持续上升。
- **OB-020** → **OB-004**: 操作系统频繁进行内存页交换（swap in/out）导致磁盘I/O负载增加。当数据库进程需要访问被交换出去的内存页时，会发生严重的页面错误（major page fault），必须等待磁盘I/O将数据从swap分区读回内存，这个过程会阻塞查询执行，导致查询响应时间异常升高。
- **OB-004** → **OB-028**: 大量查询因等待内存页交换（swap in）而阻塞，这些阻塞的I/O请求在操作系统层面排队。同时，数据库正常的读写I/O（如数据文件、WAL）与swap I/O产生激烈竞争，导致磁盘队列深度增加，平均服务时间（await）和响应时间（svctm）持续处于高位，表现为磁盘I/O等待率高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，使用iostat命令观察到数据库数据盘（/dev/sdb）的await指标持续超过200ms（正常<20ms），util接近100%，表明磁盘I/O已饱和。同时，业务侧反馈多个关键查询响应时间从平时的毫秒级增长到数秒甚至数十秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

DBA首先怀疑是数据库内部大量临时文件或checkpoint导致I/O突发。检查数据库内部状态。
1. 检查是否有大量排序或hash操作溢出到磁盘。
2. 检查checkpoint活动。
3. 检查操作系统内存和swap状态。

**观察到的现象**: OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, query, temp_files, temp_bytes FROM dbe_perf.session_stat WHERE temp_files > 0 ORDER BY temp_bytes DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean, maxwritten_clean FROM dbe_perf.stat_bgwriter;"
```

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
sar -B 2 5
```

**关键发现**: 1. 未发现大量temp_files生成。2. checkpoint活动频率正常。3. `free -h`显示可用内存（available）极低，swap使用量（used）高达32GB且在持续增长。`vmstat`显示si（swap in）和so（swap out）指标持续非零，`sar -B`显示pgpgin/s和pgpgout/s很高，且major fault（majflt/s）指标飙升。这表明系统正在经历严重的swap交换。

**考虑的假设**: C4-RC-01, C4-RC-02, C2-RC-05
**排除的假设**: C4-RC-01 (随机读负载突增)：未发现导致随机读突增的特定业务SQL或全表扫描激增。, C4-RC-02 (checkpoint期间full_page_writes致I/O突发)：checkpoint统计信息正常，且I/O压力持续，非周期性。, C2-RC-05 (大量并发hash join同时持有内存)：检查活动会话，未发现大量高work_mem消耗的hash join操作。

### 根因确认 [T+25m]

DBA将排查重点转向内存配置。检查数据库内存相关参数，并与系统总内存对比。

**确认根因**: C2-RC-01
**证据**: 1. 执行 `gsql -d postgres -c 'SHOW shared_buffers;'` 显示 shared_buffers = 64GB。
2. 执行 `gsql -d postgres -c 'SHOW max_connections;'` 显示 max_connections = 1000。
3. 主机总物理内存为80GB。计算：shared_buffers (64GB) + OS及其他进程开销 (~16GB) ≈ 80GB，几乎耗尽所有物理内存。这导致操作系统几乎没有内存用于page cache。当数据库需要读取新的数据块时，无法从page cache命中，且操作系统为分配内存被迫进行swap，引发连锁反应。通过 `cat /proc/meminfo | grep -E '(MemTotal|MemFree|Cached|Buffers|SwapCached|SwapTotal|SwapFree)'` 进一步确认Cached和Buffers值异常低，而SwapCached值高。

### 修复措施

动态调整shared_buffers参数，并规划后续优化。

**修复操作**:

- 1. 在业务低峰期，使用gsql连接数据库，执行 `ALTER SYSTEM SET shared_buffers = '32GB';`。
- 2. 执行 `SELECT pg_reload_conf();` 使配置生效（shared_buffers需重启生效，但先修改配置）。
- 3. 规划近期维护窗口，重启数据库实例使新的shared_buffers(32GB)生效。重启后，操作系统将有约48GB内存可用，足以支撑page cache。
- 4. 建议后续结合业务负载和监控数据，进一步优化shared_buffers、work_mem等内存参数。
