# 跨版本数据恢复引发语句阻塞与内存耗尽

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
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
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-04** → **OB-005**: 运维人员执行了跨大版本（如5.x到6.x）的gs_dump/gs_restore数据迁移，由于新版本数据库内核优化器或存储格式变更，导致在恢复过程中，某些复杂DDL语句（如创建包含特定函数索引的表）的语法或执行逻辑在新版本中不兼容，从而卡住，长时间处于running状态。
- **OB-005** → **OB-018**: 由于gs_restore进程中的卡住语句持有了某些系统锁（如AccessExclusiveLock），阻塞了后续依赖该对象的其他会话的查询。同时，应用端连接池持续尝试重连和发起新查询，这些新查询因等待锁而堆积在活动会话中，导致pg_stat_activity中显示大量active状态的查询。
- **OB-018** → **OB-019**: 大量active状态的查询（包括被阻塞的和持续发起的新查询）会消耗数据库连接的工作内存（work_mem）以及进程的私有内存。当并发堆积的会话数超过系统承载能力时，每个会话累积的内存消耗导致节点总内存使用量急剧上升，最终触发操作系统的OOM Killer，选择性地杀死进程（可能包括数据库进程gsql或gs_restore）以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点操作系统内存耗尽，OOM Killer被触发，杀死了若干进程。数据库连接出现间歇性失败，部分业务查询超时。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障节点，首先检查系统内存和数据库进程状态。发现gaussdb进程仍在运行，但存在大量数据库连接。使用gsql连接数据库，尝试查看当前活动会话。

**观察到的现象**: OB-018, OB-020

**执行的命令**:

```sql
free -h
```

```sql
ps aux | grep -E '(gaussdb|gsql|gs_restore)'
```

```sql
gsql -d postgres -c "SELECT count(*), state FROM dbe_perf.session_stat GROUP BY state;"
```

**关键发现**: 系统可用内存极低，swap使用率开始上升。数据库活动会话数（state='active'）异常高，接近max_connections配置上限。

**考虑的假设**: C2-RC-02, B4-RC-04
**排除的假设**: C2-RC-02: work_mem配置过高导致并发内存消耗。检查发现work_mem为64MB，属于常规配置，且当前并无大量复杂排序/哈希操作。, B4-RC-04: 连接数超过线程池容量。检查线程池配置，确认连接数虽高但仍在配置范围内，且问题表现为内存耗尽而非单纯的连接拒绝。

### 根因确认 [T+25m]

进一步分析active会话的具体SQL。发现大量会话在等待同一个锁，锁定的对象是一个正在被创建的索引。追溯发现，有一个gs_restore进程正在执行，且其PID对应的会话处于‘active’状态，执行一个CREATE INDEX语句已超过1小时。询问运维团队得知，当前正在执行从旧版本GaussDB 5.0集群的数据迁移恢复任务。检查gs_restore日志和该卡住语句的详情。

**确认根因**: E3-RC-04
**证据**: 1. 执行 `gsql -d postgres -c "SELECT query, wait_event_type, wait_event, state FROM dbe_perf.session_stat WHERE pid = <gs_restore_pid>;"` 显示该会话状态为active，查询为创建特定函数索引的语句。
2. 检查gs_restore日志文件，发现警告信息：`WARNING: some commands in the dump file were ignored due to version mismatch`。
3. 对比源库（GaussDB 5.0）和目标库（GaussDB 6.0）的该函数索引依赖的函数的定义，发现函数返回值类型或稳定性标记（如IMMUTABLE/STABLE）存在差异，导致新版本优化器在处理该索引创建时进入异常逻辑循环，无法完成。

### 修复措施

终止导致阻塞的gs_restore进程，解除锁等待。针对版本兼容性问题，调整数据迁移方案。

**修复操作**:

- 1. 使用 `SELECT pg_terminate_backend(<gs_restore_pid>);` 终止卡住的恢复会话。
- 2. 监控系统内存和活动会话数，确认逐渐恢复正常。
- 3. 制定新的迁移方案：先在目标库（GaussDB 6.0）中手动创建兼容版本的函数，然后使用gs_dump时加 `--exclude-table-data` 导出表结构，再使用 `--data-only` 和 `--disable-triggers` 仅导入数据，最后手动创建索引。
- 4. 建立规范：重大版本升级前，必须在测试环境进行完整的数据迁移演练和兼容性测试。
