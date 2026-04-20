# 权限不足的VACUUM FULL操作引发锁等待链式反应最终触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
  - `max_connections` = `1000`
  - `autovacuum_max_workers` = `10`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-05** → **OB-005**: 运维人员使用权限不足的账号执行`VACUUM FULL`，该操作需要AccessExclusiveLock，但账号无权限获取该锁，导致SQL语句在获取锁阶段长时间等待，表现为语句长时间running无进展。
- **OB-005** → **OB-018**: `VACUUM FULL`语句因等待锁而长时间处于active状态，阻塞了后续其他需要清理锁的autovacuum worker进程，导致大量autovacuum worker进程堆积在`pg_stat_activity`视图中，显示为大量active查询。
- **OB-018** → **OB-015**: 每个活跃的autovacuum worker进程都占用一个数据库连接/线程。大量因锁等待而堆积的autovacuum worker进程持续占用线程资源，导致数据库活跃线程数迅速达到`max_connections`配置上限，新连接无法建立。
- **OB-015** → **OB-020**: 活跃线程数达到上限后，系统无法创建新的进程来处理内存回收等任务。同时，大量已存在的进程因等待锁而持续占用内存且无法释放。当物理内存被占满后，操作系统开始将内存页交换到swap分区，导致swap使用率持续上升。
- **OB-020** → **OB-019**: swap的频繁读写严重拖慢系统性能，但内存需求仍在增长（如新的查询尝试分配work_mem）。当物理内存和swap空间均被严重消耗时，Linux内核的OOM Killer被触发，选择并终止占用内存大的进程（如某个GaussDB的backend进程）以释放内存。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-005, OB-018
- 排除证据: DBA检查了运维脚本的前置检查日志，确认磁盘空间、内存阈值、版本号等检查均通过。同时，通过`gsql -d postgres -U omm -c "SELECT * FROM dbe_perf.session_stat WHERE query LIKE '%VACUUM%'"`查询，发现失败的`VACUUM FULL`操作是由一个普通运维账号`op_user`发起的，而非脚本中预设的具有高权限的`omm`用户，排除了环境检查失败导致脚本中止的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主机物理内存使用率超过95%，swap使用率在5分钟内从10%飙升到80%，随后告警升级，检测到OOM Killer事件，一个GaussDB的backend进程被终止。应用侧报告部分查询超时。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录主机，首先确认OOM事件。使用`free -h`和`dmesg | tail -20`确认了swap激增和OOM Killer日志。然后连接数据库检查当前状态。

**观察到的现象**: OB-018, OB-015, OB-005

**执行的命令**:

```sql
gsql -d postgres -U omm -c "SELECT count(*), state FROM pg_stat_activity GROUP BY state;"
```

```sql
gsql -d postgres -U omm -c "SELECT datname, usename, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;"
```

```sql
gsql -d postgres -U omm -c "SHOW max_connections;"
```

**关键发现**: 发现数据库活跃连接数(`active`状态)高达950+，接近`max_connections=1000`的上限。其中大量查询是`autovacuum: VACUUM`，且`wait_event_type`为`Lock`。同时发现一条由用户`op_user`发起的`VACUUM FULL public.big_table`语句已运行超过1小时，状态为`active`，也在等待锁。

**考虑的假设**: E3-RC-01, B3-RC-02
**排除的假设**: E3-RC-01 (被red_herring部分证据排除), B3-RC-02 (DDL与DML争锁是表象，但根本原因是权限不足的账号发起了需要高锁的DDL)

### 根因确认 [T+25m]

DBA深入分析`VACUUM FULL`卡住的原因。检查该操作的锁等待情况，并验证执行账号的权限。

**确认根因**: E3-RC-05
**证据**: 执行`gsql -d postgres -U omm -c "SELECT pg_blocking_pids(pid) FROM pg_stat_activity WHERE query LIKE '%VACUUM FULL%big_table%';"`发现该语句没有被其他PID阻塞。进一步检查权限：`gsql -d postgres -U omm -c "\du op_user"` 并对比`VACUUM FULL`所需权限。发现`op_user`仅有表的`SELECT, INSERT, UPDATE, DELETE`权限，但缺少执行`VACUUM FULL`（需要成为表所有者或具有超级用户权限）所需的权限。该账号通过运维平台执行清理任务时，配置错误使用了低权限账号。由于权限不足，其`VACUUM FULL`请求在内部获取`AccessExclusiveLock`时失败并进入等待，但未向客户端返回明确的权限错误，而是表现为无限期等待锁，从而引发了后续的连锁反应。

### 修复措施

终止问题会话，修正权限配置，并临时增加资源缓解问题。

**修复操作**:

- 1. 使用`omm`账号执行`SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = 'op_user' AND query LIKE '%VACUUM FULL%';`，终止卡住的`VACUUM FULL`会话。
- 2. 锁被释放后，堆积的autovacuum worker进程得以继续执行，活跃连接数逐渐下降。
- 3. 修改运维平台任务配置，将执行`VACUUM FULL`等高风险DDL操作的账号从`op_user`更正为具有适当权限（如表所有者）的专用运维账号。
- 4. 为`op_user`账号明确禁止执行`VACUUM FULL`命令，或将其从相关运维角色中移除。
