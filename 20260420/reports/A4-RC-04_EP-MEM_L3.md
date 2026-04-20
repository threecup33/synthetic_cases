# CN节点shared_buffers配置过高触发OOM导致集群降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L3 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `shared_buffers` = `80GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-04** → **OB-023**: CN节点上`shared_buffers`参数被误配置为物理内存的80%，导致数据库启动后即占用大量共享内存，接近操作系统内核参数`kernel.shmall`和`kernel.shmmax`的限制，使得可用于其他进程和文件缓存的物理内存锐减。
- **OB-023** → **OB-020**: 由于物理内存被`shared_buffers`过度占用，当业务查询需要额外内存（如work_mem）时，操作系统被迫将不活跃的内存页交换（swap）到磁盘，以腾出物理内存，导致swap使用率持续上升。
- **OB-020** → **OB-017**: 频繁的swap in/out操作（页面换入换出）产生了大量的磁盘I/O等待，导致大量进程处于`D`（不可中断睡眠）状态，系统负载平均值（load average）因此飙升，远超CPU核心数。
- **OB-017** → **OB-018**: 高系统负载和I/O等待导致所有正在执行的查询（包括简单的查询）处理速度极慢，大量查询长时间处于`active`状态，无法完成，在`pg_stat_activity`视图中堆积。
- **OB-018** → **OB-019**: 大量`active`查询持续占用内存（如会话内存、排序/哈希内存），而系统已无可用物理内存且swap已用尽。OOM Killer被触发，选择占用内存大的进程（包括GaussDB的CN进程）进行强制终止，以回收内存。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019
- 排除证据: 检查操作系统日志`/var/log/messages`，发现OOM Killer杀死的进程是`gaussdb`的CN进程，这符合OB-019的现象。但进一步分析，进程崩溃是结果而非原因。通过`gsql`连接幸存的其他CN节点，查询`dbe_perf.session_memory`和`pg_stat_activity`，并未发现单条SQL或会话消耗异常巨大的`work_mem`。同时，在OOM发生前，监控已显示OB-023（共享内存高）和OB-020（swap高）持续存在，表明是系统性内存配置问题导致资源耗尽，而非单一进程突发内存泄漏（A4-RC-01的典型特征）。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1）集群状态降级（部分CN不可用）；2）节点10.0.0.11（CN-2）的OOM Killer被触发；3）该节点swap使用率在告警前已持续达到95%。业务反馈部分查询超时失败。

**观察到的现象**: OB-019, OB-043

### 排查过程 [T+5m]

登录管理节点，使用cm_ctl检查集群状态。发现CN-2节点状态为Down，集群运行在降级模式。登录CN-2节点，检查操作系统日志和数据库日志。

**观察到的现象**: OB-040, OB-043

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

**关键发现**: 1. `cm_ctl`显示CN-2状态异常。2. `/var/log/messages`确认OOM Killer杀死了PID为`8842`的`gaussdb`进程。3. 数据库日志在进程终止前无ERROR日志，但有大量检查点完成变慢的提示。通过`gsql`连接幸存的CN-1节点，检查当前活动会话和内存使用。

**考虑的假设**: A4-RC-01, A4-RC-04
**排除的假设**: A4-RC-01 (理由见red_herrings部分)

### 根因确认 [T+25m]

排除突发OOM后，聚焦于系统性内存压力。检查CN-2节点（已重启恢复）及同规格CN-1节点的内存配置和近期使用趋势。

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SHOW shared_buffers;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM dbe_perf.shared_memory_detail;"
```

```sql
free -h
```

```sql
cat /proc/meminfo | grep -E 'Shmem|Swap'
```

```sql
grep -E '^kernel\.shm(max|all)' /etc/sysctl.conf
```

**确认根因**: A4-RC-04
**证据**: 1. 在CN-2上执行`SHOW shared_buffers;`显示为`80GB`。该节点物理内存总大小为`96GB`。2. `free -h`和`/proc/meminfo`显示，数据库启动后，`Shared memory`占用接近`80GB`。3. 检查`/etc/sysctl.conf`，`kernel.shmmax`设置为`90GB`，`shared_buffers`配置已接近此上限。4. 对比运维手册，发现该配置是在一次性能调优中被错误地从`24GB`修改为`80GB`，未考虑操作系统和其他进程的内存需求。过高的`shared_buffers`导致系统可用内存枯竭，是引发swap激增、负载飙升、查询堆积直至触发OOM的根源。

### 修复措施

动态调整shared_buffers参数并重启CN节点，后续修改集群配置模板。

**修复操作**:

- 1. 在幸存的CN-1节点上，使用`gsql`执行`ALTER SYSTEM SET shared_buffers TO '24GB';`并`SELECT pg_reload_conf();`（避免立即重启影响业务）。
- 2. 在运维窗口期，依次重启CN-2及其他CN节点，使新的`shared_buffers`配置生效。
- 3. 使用`cm_ctl`检查集群状态，确认所有CN节点恢复，集群状态恢复正常。
- 4. 更新集群的标准化配置模板，将`shared_buffers`设置为物理内存的25%-40%，并加入配置审核流程。
