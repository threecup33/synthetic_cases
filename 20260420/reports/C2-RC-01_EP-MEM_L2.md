# shared_buffers配置过高引发内存耗尽与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `40GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-01** → **OB-020**: shared_buffers配置过高（例如，超过物理内存的60%），导致操作系统可用内存（OS cache）被严重挤占。当数据库需要读取不在shared_buffers中的数据时，操作系统无法提供足够的缓存，只能频繁地从磁盘读取，并将不活跃的进程内存交换（swap）到磁盘以腾出物理内存，从而引发swap使用率持续上升。
- **OB-020** → **OB-028**: 操作系统swap使用率持续上升，意味着物理内存严重不足。当数据库进程需要访问被交换到磁盘的内存页时，会发生大量的缺页中断（page fault），这些中断需要从swap分区进行磁盘I/O操作。同时，由于OS cache被挤占，数据库的磁盘读操作也失去了缓存加速，导致磁盘I/O队列变长，平均等待时间（await）持续升高。
- **OB-028** → **OB-019**: 磁盘I/O等待率持续高位，导致系统整体响应变慢。当系统内存压力极大时，内核会尝试通过回收页缓存和swap来释放内存。如果此时又有新的内存分配请求（如新的数据库连接或查询需要内存），而系统无法快速回收足够内存，内核的OOM Killer就会被触发，选择并终止占用内存较多的进程（通常是数据库进程或其子进程），以阻止系统因内存耗尽而完全僵死。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点发生OOM（Out-Of-Memory）事件，导致一个gaussdb进程被内核强制终止（kill）。随后，集群管理工具cm_ctl显示主DN状态异常，备DN尝试启动接管流程。应用侧报告大量连接中断和查询失败。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录到故障节点，首先检查系统日志（/var/log/messages）确认OOM Killer事件。然后检查系统资源状态。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages | tail -5
```

```sql
free -h
```

```sql
vmstat 2 5
```

```sql
iostat -x 2 5
```

**关键发现**: 系统日志确认gaussdb进程因内存不足被kill。`free -h`显示swap分区使用率高达85%且仍在缓慢增长（OB-020）。`vmstat`显示si（swap in）和so（swap out）持续非零。`iostat`显示sda磁盘的await指标持续在100ms以上，远高于正常值（OB-028）。

**考虑的假设**: C2-RC-02, C2-RC-03, C2-RC-05
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 通过gsql连接数据库，查询`SELECT sum(used_memory) FROM dbe_perf.session_memory_detail WHERE usename NOT LIKE '%omm%';`，发现会话内存总和远小于系统总内存。, C2-RC-03 (长连接内存泄漏未释放): 检查`pg_stat_activity`中连接持续时间，未发现异常长连接。通过`top`命令观察gaussdb进程RES内存，在OOM前未观察到持续单向增长，而是在一个高位波动。, C2-RC-05 (大量并发hash join同时持有内存): 检查`pg_stat_activity`中当前活跃查询，未发现大量执行hash join的复杂查询。

### 根因确认 [T+25m]

排除了应用层内存消耗问题后，怀疑是数据库静态配置占用了过多内存。检查数据库关键内存参数配置。

**确认根因**: C2-RC-01
**证据**: 通过gsql执行`SHOW shared_buffers;`，显示配置值为40GB。该物理服务器总内存为64GB。shared_buffers一项就占用了物理内存的62.5%，留给操作系统内核、进程私有内存和OS文件缓存的空间不足20GB。结合之前观察到的swap使用率高和I/O等待高，这正是因为OS cache被严重挤占，导致文件系统缓存几乎失效，所有未命中shared_buffers的读操作都直接落盘，并因内存紧张触发swap，最终系统不堪重负触发OOM Killer。

### 修复措施

动态调整shared_buffers参数并重启实例，长期优化需要调整参数配置。

**修复操作**:

- 1. 在备DN完成升主，业务恢复后，在原故障节点（现为备DN）上，使用gs_guc工具修改postgresql.conf中的shared_buffers参数：`gs_guc set -Z datanode -N all -I all -c "shared_buffers=16GB"`。
- 2. 重启该DN节点使配置生效：`gs_ctl restart -D /gaussdb/data/dn1`。
- 3. 观察系统swap使用率逐渐下降，磁盘await指标恢复正常。
- 4. 根据经验公式（通常不超过物理内存的1/4）和业务负载特点，制定参数优化方案，将shared_buffers设置为16GB（物理内存的25%），为OS和其他组件预留充足内存。
