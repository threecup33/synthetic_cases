# work_mem配置过高导致并发查询触发OOM Killer

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `work_mem` = `512MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `500`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-02** → **OB-023**: work_mem参数设置过大（如512MB），当多个并发会话同时执行需要大量内存的操作（如排序、哈希连接）时，每个会话会申请其work_mem大小的私有内存。这些内存从操作系统的共享内存段（用于shared_buffers等）之外动态分配，但总的内存消耗会迅速推高数据库进程的总内存使用，导致共享内存段（通过/proc/meminfo的Shmem统计）的分配和使用率接近操作系统或数据库配置的上限。
- **OB-023** → **OB-020**: 当数据库进程（gaussdb）的总内存使用（包括共享内存和动态分配的私有内存）接近或超过物理内存总量时，操作系统内核开始将不活跃的内存页交换（swap）到磁盘，以腾出物理内存空间。这导致系统swap使用率持续上升，表现为vmstat或free命令中si/so活动频繁，swap分区使用量不断增长。
- **OB-020** → **OB-019**: 随着swap使用率持续上升，系统可用物理内存（包括缓存和缓冲区）被耗尽。当有新的内存分配请求（如新的查询需要work_mem）或系统需要为关键进程分配内存时，内核的OOM Killer被触发。OOM Killer根据评分机制选择并终止占用内存最多的进程以释放内存，通常gaussdb进程因内存占用巨大而成为目标，导致数据库进程被强制杀死，在系统日志（/var/log/messages）中出现‘Out of memory: Kill process’记录。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发主机内存告警，随后数据库主节点（Primary）突然失联，应用出现大量连接失败。登录服务器检查，发现系统日志（/var/log/messages）中存在‘Out of memory: Kill process’记录，被终止的进程PID对应gaussdb数据库主进程。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

首先检查系统资源状态。使用gs_ctl restart重启数据库主节点成功。然后排查内存使用历史。通过监控历史数据发现，在故障前，系统swap使用率在几分钟内从5%急剧上升到80%。检查数据库参数配置。

**观察到的现象**: OB-020

**执行的命令**:

```sql
free -h
```

```sql
grep -i 'out of memory' /var/log/messages
```

```sql
gsql -p 26000 postgres -c "SELECT name, setting FROM pg_settings WHERE name IN ('work_mem', 'shared_buffers', 'max_connections');"
```

```sql
gsql -p 26000 postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: 1. 数据库参数 work_mem 设置为 512MB，shared_buffers 为 16GB。2. 故障发生时，活跃会话数约为 120。3. 系统物理内存为 64GB。简单估算：120个活跃会话，若均使用接近work_mem的内存，潜在内存消耗可达 120 * 512MB ≈ 60GB，加上shared_buffers的16GB，已远超物理内存。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-03
**排除的假设**: C2-RC-01 (shared_buffers配置过高挤占OS cache)：shared_buffers为16GB，在64GB内存中占比合理，且该参数是静态分配，不会因并发数变化导致内存突增。排除。, C2-RC-03 (长连接内存泄漏未释放)：数据库刚重启，不存在长期运行的长连接。且通过查询pg_stat_activity，未发现异常空闲事务。排除。

### 根因确认 [T+20m]

进一步分析故障时间点附近的数据库内存使用和会话行为。查询内存上下文和会话正在执行的操作类型。

**执行的命令**:

```sql
gsql -p 26000 postgres -c "SELECT * FROM dbe_perf.memory_node_detail ORDER BY totalsize DESC LIMIT 10;"
```

```sql
gsql -p 26000 postgres -c "SELECT query, state FROM pg_stat_activity WHERE state='active' LIMIT 5;" -- 模拟故障前场景，假设查到大量排序操作
```

```sql
gsql -p 26000 postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name='work_mem';"
```

**确认根因**: C2-RC-02
**证据**: 1. memory_node_detail显示‘CacheMemoryContext’和‘ExecutorState’等上下文占用内存巨大，与大量并发执行器状态相符。2. 结合应用日志，故障前正好有一批需要大内存排序和哈希连接的报表查询并发执行。3. 核心证据是参数配置：work_mem=512MB， max_connections=500。在并发120个需要大量work_mem的查询时，理论峰值私有内存消耗可达60GB，与物理内存64GB接近，极易触发内存耗尽和OOM。这直接证实了‘work_mem过大致并发内存消耗’的根因。

### 修复措施

调整work_mem参数至合理范围，并考虑应用优化。

**修复操作**:

- 使用gsql连接数据库，执行：ALTER SYSTEM SET work_mem TO '32MB';
- 重启数据库使参数生效：gs_ctl restart -D /gaussdb/data/dn1 -Z single_node
- 建议应用层将大批量、高内存消耗的查询错峰执行，避免同时并发过多此类查询。
- 考虑对特定会话在查询级别使用‘SET LOCAL work_mem’进行单独设置。
