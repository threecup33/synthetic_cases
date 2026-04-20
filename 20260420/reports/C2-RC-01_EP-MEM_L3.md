# 共享内存配置过高引发连锁反应最终触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers参数被静态配置为物理内存的80%，数据库启动时即分配大量共享内存，导致共享内存使用率持续处于高位，接近操作系统内核参数kernel.shmall或kernel.shmmax的限制。
- **OB-023** → **OB-020**: 过高的共享内存占用挤占了操作系统文件缓存（page cache）所需的内存空间。当业务查询需要读取不在shared_buffers中的数据页时，操作系统因page cache不足，无法提供缓存加速，导致大量磁盘I/O。频繁的磁盘I/O和内存压力触发了操作系统的内存回收机制，将部分不活跃的内存页交换（swap）到磁盘，以腾出物理内存。
- **OB-020** → **OB-028**: swap使用率持续上升意味着物理内存严重不足。当进程访问被交换到swap分区的内存页时，会发生缺页中断，需要从速度慢得多的磁盘（swap分区）读取数据，这导致磁盘I/O队列增长和等待时间（await）急剧升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续高位，导致所有依赖磁盘读写的数据库操作（如全表扫描、索引扫描、WAL写入、checkpoint刷脏）都变得异常缓慢，进而表现为应用端感知的查询响应时间（RT）普遍升高。
- **OB-004** → **OB-019**: 查询响应时间变慢导致部分事务执行时间拉长，持有连接和内存的时间更久。同时，缓慢的I/O和内存压力可能使某些后台进程（如autovacuum）也变慢。在内存持续紧张且swap已大量使用的情况下，当某个突发的高内存需求进程（或内核）尝试分配内存时，触发OOM Killer，选择并终止数据库或其他进程以释放内存。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-004, OB-028
- 排除证据: 通过gsql连接数据库，查询`pg_stat_activity`和`dbe_perf.session_memory`视图，发现当前活跃会话数正常（约50个），且每个会话的work_mem使用峰值远低于参数设置（`show work_mem;` 显示为64MB）。同时，检查`pg_stat_statements`中近期慢查询，未发现大量使用排序、哈希聚合等消耗work_mem的操作。系统总体的动态会话内存消耗稳定，与物理内存总量相比占比很小，不足以引发OOM。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主机物理内存使用率超过95%，swap使用率在30分钟内从5%飙升到60%，同时数据库主节点有进程被OOM Killer终止，导致部分客户端连接中断。应用侧反馈查询响应时间明显变慢。

**观察到的现象**: OB-019, OB-020, OB-004

### 排查过程 [T+10m]

登录故障主机，首先确认OOM事件。检查系统日志`/var/log/messages`，发现内核日志记录`Out of memory: Killed process XXXX (gaussdb)`。随后检查数据库状态，主备复制正常，但通过`gsql`执行简单查询也感觉迟缓。使用`top`和`free -h`确认内存和swap使用情况。初步怀疑是某个内存参数配置不当或存在内存泄漏。

**观察到的现象**: OB-019, OB-020, OB-018

**执行的命令**:

```sql
cat /var/log/messages | grep -i 'out of memory'
```

```sql
free -h
```

```sql
gsql -p 26000 -d postgres -c "select pid, query_start, state, query from pg_stat_activity where state != 'idle';"
```

```sql
gsql -p 26000 -d postgres -c "show shared_buffers; show work_mem;"
```

**关键发现**: 1. 确认gaussdb进程被OOM Killer杀死后自动重启。2. 物理内存128G，已用122G，free内存仅几百MB。swap 32G已用20G。3. 数据库活跃会话约50个，无明显异常长查询。4. 关键参数：shared_buffers=64GB，work_mem=64MB。

**考虑的假设**: C2-RC-02, C2-RC-03, C2-RC-01
**排除的假设**: C2-RC-02：通过检查会话内存和查询特征，排除了work_mem并发消耗过大的可能。

### 根因确认 [T+40m]

深入分析内存构成。使用`ipcs -m`查看共享内存段，发现单个巨大的共享内存段（约64GB）被gaussdb持有。结合`shared_buffers`配置，意识到问题所在。计算总内存：128GB物理内存 - 64GB (shared_buffers) - 操作系统基础服务占用 ≈ 剩余可用于page cache的内存已非常有限。当业务负载产生大量数据读写时，OS因缺乏page cache而被迫使用swap，引发I/O性能雪崩，最终在内存压力峰值时触发OOM。

**执行的命令**:

```sql
ipcs -m
```

```sql
gsql -p 26000 -d postgres -c "select sum(heap_blks_read + heap_blks_hit) as total_heap_access, sum(heap_blks_hit) / greatest(1, sum(heap_blks_read + heap_blks_hit)) as hit_ratio from dbe_perf.statio_user_tables;"
```

```sql
iostat -x 1 5 | grep -A1 'Device'
```

**确认根因**: C2-RC-01
**证据**: 1. `ipcs -m`显示共享内存段大小与`shared_buffers`配置完全吻合（64GB）。2. 查询`dbe_perf.statio_user_tables`发现堆表块的命中率（hit ratio）较低（约70%），说明有大量数据访问需要依赖OS page cache，但后者已被挤压。3. `iostat`显示磁盘`await`指标持续在100ms以上，证实I/O等待严重。根本原因是`shared_buffers`配置为物理内存的50%（64GB/128GB），比例过高，严重侵占了操作系统运行和文件缓存所需的内存空间。

### 修复措施

动态调整shared_buffers参数至合理值，并重启数据库生效。同时，优化应用查询，减少全表扫描。

**修复操作**:

- 1. 在业务低峰期，使用gsql修改postgresql.conf文件中的shared_buffers参数，从64GB调整为16GB（约为物理内存的12.5%）。
- 2. 重启openGauss主节点使配置生效：`gs_ctl restart -D /gaussdb/data/dn1 -M primary`。
- 3. 重启后监控内存、swap和磁盘I/O指标，确认swap使用率逐渐下降，磁盘await恢复正常，查询响应时间改善。
- 4. 建议后续对表进行分析并考虑增加索引，以提升shared_buffers内的命中率。
