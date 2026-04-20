# CN节点max_process_memory配置过低引发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `8GB`
  - `shared_buffers` = `4GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-04** → **OB-022**: CN节点上，参数 `max_process_memory` 被误配置为远小于物理内存，导致数据库进程可用的总内存上限过低。当并发查询增多，工作内存（work_mem）和会话内存等动态内存需求超过此上限时，进程的“other”内存（即非shared_buffers的动态内存）使用率会迅速攀升至接近配置上限。
- **OB-022** → **OB-020**: 由于 `max_process_memory` 限制，数据库进程无法从操作系统申请更多内存来满足查询需求。操作系统内核开始将部分不活跃的内存页交换（swap）到磁盘，以腾出物理内存供数据库进程使用，导致系统swap使用率持续上升。
- **OB-020** → **OB-019**: 随着swap使用率持续升高，系统可用物理内存耗尽。当有新的内存分配请求（如新的查询连接或大内存操作）时，操作系统因无可用物理内存且swap已满或性能极差，触发OOM Killer机制，选择并终止占用内存较多的进程（通常是GaussDB的CN进程或其子进程），以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群中一个CN节点的进程被OOM Killer终止，导致该CN节点服务中断，部分客户端连接失败。系统日志（/var/log/messages）中出现 `"Out of memory: Killed process"` 记录，被杀进程为GaussDB的CN进程（gaussdb）。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障CN节点所在服务器进行排查。首先检查系统资源历史记录和当前状态。

**观察到的现象**: OB-020, OB-022

**执行的命令**:

```sql
free -h
```

```sql
cat /proc/meminfo | grep -E '^(Swap|Mem)'
```

```sql
dmesg | tail -50 | grep -i oom
```

```sql
gsql -p 25308 postgres -c "SELECT name, setting, unit FROM pg_settings WHERE name LIKE '%memory%' OR name = 'max_process_memory';"
```

```sql
top -b -n 1 | head -20
```

**关键发现**: 1. 系统物理内存为64GB，但swap使用率在告警前已从10%快速上升至80%。2. dmesg确认GaussDB CN进程因OOM被kill。3. 通过gsql查询数据库内存参数，发现 `max_process_memory` 设置为8GB，`shared_buffers` 为4GB。4. 在CN进程被kill前，监控显示其RSS内存持续在7.5GB左右徘徊，`other`内存使用率（通过 `dbe_perf.memory_node_detail` 视图计算）接近100%。

**考虑的假设**: C2-RC-02, C2-RC-05, A4-RC-01
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗)：检查 `pg_stat_activity` 和慢日志，未发现异常大量消耗work_mem的并发查询。且work_mem为64MB，在合理范围。, C2-RC-05 (大量并发hash join同时持有内存)：查询 `dbe_perf.session_memory_detail` 和历史性能视图，未发现异常高的hash操作内存使用模式。, A4-RC-01 (CN进程OOM崩溃)：这是结果而非根因，需要找到导致OOM的底层原因。

### 根因确认 [T+25m]

深入分析内存限制参数与物理内存的关系。

**确认根因**: A4-RC-04
**证据**: 关键证据：服务器物理内存为64GB，而CN节点的 `max_process_memory` 参数仅配置为8GB。此参数限制了单个数据库节点（CN）所有动态内存（包括work_mem、维护操作内存、会话内存等）的上限。当业务负载上升，并发查询所需的动态内存总量接近8GB时，进程无法再申请更多内存。操作系统被迫使用swap，最终触发OOM。进一步核查，该参数是在一次错误的配置批量修改中被误设，其他正常CN节点的 `max_process_memory` 均为56GB。

### 修复措施

修正错误的内存参数配置，并重启CN服务。

**修复操作**:

- 1. 使用gsql连接至故障CN节点（若进程已重启），执行 `ALTER SYSTEM SET max_process_memory TO '56GB';`。
- 2. 由于CN进程已被OOM Killer终止，直接使用 `cm_ctl start -n <故障CN节点名>` 启动CN进程。新进程将读取修正后的参数。
- 3. 启动后，验证参数生效：`gsql -c 'show max_process_memory;'`。
- 4. 观察系统swap使用率逐渐下降，CN节点内存使用恢复正常，业务连接恢复。
- 5. 巡检其他节点，确保无类似配置错误。
