# 主库shared_buffers配置过高引发连锁反应致CPU持续告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-CPU_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `8MB`
  - `max_connections` = `1000`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers参数被静态配置为物理内存的80%（64GB），导致数据库启动后即占用大量共享内存，接近操作系统内核可分配上限，挤压了操作系统用于文件系统缓存（page cache）的内存空间。
- **OB-023** → **OB-020**: 操作系统文件系统缓存（page cache）被严重挤压后，无法有效缓存数据文件。当数据库需要读取不在shared_buffers中的热数据时，会频繁触发缺页中断，操作系统被迫将部分内存页交换（swap）到磁盘，以腾出空间，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 频繁的swap in/out操作以及因page cache不足导致的直接磁盘I/O，使得磁盘队列深度增加，I/O等待时间（await）显著升高，存储读写延迟突增。
- **OB-028** → **OB-004**: 高磁盘I/O等待导致执行查询时，从磁盘读取数据块的物理I/O操作变得异常缓慢，原本可以在内存中快速完成的查询，响应时间大幅升高。
- **OB-004** → **OB-016**: 大量查询因等待缓慢的I/O而处于I/O wait状态，但操作系统调度器会不断唤醒这些进程尝试执行，同时新的查询请求仍在持续到达。这导致CPU大量时间消耗在进程上下文切换和I/O中断处理上，系统整体CPU使用率（特别是sys和iowait）持续超过90%。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-016, OB-004
- 排除证据: 通过gsql连接数据库，查询`dbe_perf.session_memory`和`pg_stat_activity`视图，发现当前活跃会话的`work_mem`使用峰值远低于单个会话配置的`work_mem`上限（8MB）。同时，使用`top`命令观察`gaussdb`进程的RES内存增长平稳，未出现因大量并发排序/哈希操作导致内存瞬间飙升的迹象。排除了因`work_mem`配置不当导致OOM或内存争抢引发CPU高的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率持续超过95%的告警，告警持续15分钟未恢复。登录主机，使用`top`命令确认`gaussdb`进程及其子进程的CPU总使用率在92%-98%之间波动，其中`iowait`占比约30%。

**观察到的现象**: OB-016

### 排查过程 [T+10m]

首先怀疑是业务高峰或慢查询导致。使用gsql连接数据库，查询`dbe_perf.session_stat_activity`视图，发现大量查询状态为‘active’，但执行时间普遍较长。查看`dbe_perf.statement`历史视图，发现同一批查询在历史时间段内执行速度正常，现在响应时间（`total_time`）普遍增长了5-10倍。同时，通过`iostat -x 1`命令观察到数据盘`await`指标持续在50ms以上，远高于平时的<5ms。

**观察到的现象**: OB-004, OB-028

**执行的命令**:

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -d postgres -c "SELECT datname, usename, state, query, now()-query_start as duration FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
iostat -x 1
```

**关键发现**: 发现大量活跃查询执行缓慢，磁盘I/O等待异常高。观察到OB-004和OB-028。

**考虑的假设**: C2-RC-02, C4-RC-01, C1-RC-01
**排除的假设**: C2-RC-02 (通过检查会话内存使用排除), C4-RC-01 (业务负载模式未变，排除随机读突增), C1-RC-01 (查询模式未变，排除全表扫描突增)

### 根因确认 [T+25m]

排除应用层问题后，聚焦于系统资源。使用`free -h`和`vmstat 1`命令，发现系统可用内存（`available`）极低，swap分区使用量（`si/so`）持续有数据交换，且`swap`使用率已从一周前的1%升至25%。检查数据库内存配置，发现`shared_buffers`被设置为64GB，而服务器总物理内存为80GB。结合`ipcs -m`查看共享内存段，确认数据库占用了接近64GB的共享内存。这导致操作系统可用的page cache内存严重不足。当业务读取未缓存在shared_buffers中的数据时，必须进行昂贵的磁盘I/O，并触发swap，最终表现为高I/O等待和高CPU消耗。

**执行的命令**:

```sql
free -h
```

```sql
vmstat 1
```

```sql
gsql -d postgres -c "SHOW shared_buffers;"
```

```sql
ipcs -m | grep `id -u gaussdb`
```

**确认根因**: C2-RC-01
**证据**: 1. `shared_buffers`配置为64GB，占物理内存80%，配置过高。2. 操作系统可用内存（`available`）长期低于2GB。3. Swap使用率异常升高且持续有交换活动（`vmstat`显示非零的`si/so`）。4. 磁盘I/O等待（`await`）与swap活动、page cache不足存在时间关联性。这符合`shared_buffers`挤占OS cache，导致系统级I/O恶化并引发CPU饱和的因果链。

### 修复措施

在业务低峰期，动态调整`shared_buffers`参数，并重启数据库实例使配置生效。

**修复操作**:

- 1. 使用gsql执行 `ALTER SYSTEM SET shared_buffers TO '32GB';` (调整为物理内存的40%)。
- 2. 在备库完成数据同步后，使用`gs_ctl restart -D /gaussdb/data`重启主库GaussDB实例。
- 3. 重启后监控显示swap使用率停止增长并开始下降，磁盘`await`恢复正常，CPU使用率回落至30%以下。
- 4. 后续制定配置规范，要求`shared_buffers`不超过物理内存的50%，并为操作系统保留足够内存。
