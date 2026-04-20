# 主库shared_buffers配置过高引发OOM Killer触发

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-01** → **OB-028**: shared_buffers配置过高，导致操作系统文件缓存（OS cache）可用内存被严重挤占。当数据库需要读取不在shared_buffers中的数据页时，无法利用OS cache进行缓冲，大量I/O请求直接落盘，造成磁盘I/O等待队列增长，await指标持续升高。
- **OB-028** → **OB-019**: 磁盘I/O等待率高导致系统整体响应变慢，大量进程（包括数据库进程和其他系统进程）因等待I/O而阻塞。这些阻塞进程持有的内存无法及时释放，同时系统为缓解I/O压力可能启动更多后台任务，进一步加剧内存消耗。最终，系统可用内存耗尽，触发OOM Killer强制终止进程以回收内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示数据库主节点（Primary）的系统日志中出现OOM Killer记录，数据库连接出现间歇性中断，部分业务查询失败。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

登录故障节点，首先检查系统资源使用情况。使用free -h命令发现系统可用内存（available）极低，swap使用率开始上升。使用iostat -x 1命令观察磁盘I/O，发现数据库数据盘（/dev/sdb）的await指标持续在100ms以上，远高于正常值（<10ms）。

**观察到的现象**: OB-020, OB-028

**执行的命令**:

```sql
free -h
```

```sql
iostat -x 1
```

```sql
grep -i 'killed process' /var/log/messages
```

**关键发现**: 1. 系统可用内存不足100MB。2. 磁盘/dev/sdb的await持续在120-150ms高位。3. 系统日志确认postgres进程被OOM Killer终止。

**考虑的假设**: C2-RC-02, C2-RC-05, C2-RC-01
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 通过gsql连接数据库，查询`SELECT sum(work_mem) FROM pg_stat_activity WHERE state='active';`，估算并发work_mem使用总量远小于系统总内存。, C2-RC-05 (大量并发hash join同时持有内存): 检查`dbe_perf.session_stat_activity`视图，未发现大量执行hash join的慢查询。

### 根因确认 [T+20m]

怀疑是数据库内存配置问题。检查数据库内存配置，并与系统物理内存对比。同时，分析高I/O等待的根源。

**确认根因**: C2-RC-01
**证据**: 1. 通过gsql执行`SHOW shared_buffers;`，显示配置为64GB。服务器总物理内存为128GB。shared_buffers占用了50%的物理内存，比例过高。2. 根据GaussDB/openGauss最佳实践，shared_buffers通常建议设置为物理内存的25%-40%。过高的shared_buffers挤占了操作系统用于文件缓存（Page Cache）的内存。3. 使用`cat /proc/meminfo | grep -E "^(Cached|Buffers)"`查看，发现Cached值异常低（仅几百MB），印证了OS cache被严重挤占。4. 高I/O等待（OB-028）正是由于缺少OS cache缓冲，导致所有未命中shared_buffers的读操作都成为物理读，拖慢了系统并最终因内存争用触发OOM。

### 修复措施

动态调整shared_buffers参数，并规划在业务低峰期重启生效。

**修复操作**:

- 通过gsql以管理员身份连接，执行`ALTER SYSTEM SET shared_buffers TO '32GB';` 修改内存参数（调整为物理内存的25%）。
- 在确认的维护窗口，使用`gs_ctl restart -D /gaussdb/data`重启数据库实例使配置生效。
- 重启后，持续监控系统可用内存、磁盘I/O await指标及数据库性能，确认问题解决。
