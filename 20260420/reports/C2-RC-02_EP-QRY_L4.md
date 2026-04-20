# 高并发复杂查询场景下work_mem配置过大引发内存交换与I/O等待，导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-02_EP-QRY_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-02 — work_mem过大致并发内存消耗 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `512MB`
  - `maintenance_work_mem` = `2GB`
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-02 | RC | work_mem过大致并发内存消耗 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C2-RC-02** → **OB-020**: work_mem配置过高（如512MB），当大量并发查询执行排序、Hash操作时，每个会话可能申请接近work_mem的内存，导致物理内存迅速耗尽，操作系统被迫将内存页交换到swap分区。
- **B1-RC-10** → **OB-018**: 应用连接池配置不当，导致短时间内创建了远超正常业务需求的数据库连接，这些连接同时执行查询，在pg_stat_activity中显示为大量active状态。
- **OB-018** → **OB-015**: 大量活跃查询同时执行，每个查询占用一个后台工作线程，导致活跃线程数迅速达到max_connections或thread_pool_worker配置的上限，新的连接请求进入等待队列。
- **OB-015** → **OB-002**: 由于活跃线程数已满，部分查询虽然获得执行机会，但系统整体内存资源紧张。当这些查询需要执行排序或Hash Join时，因无法分配到足够的work_mem内存，被迫将中间结果写入磁盘临时文件（temp files）。
- **OB-020** → **OB-028**: 高swap使用率导致大量内存页需要在物理内存和磁盘swap分区之间换入换出，这产生了额外的磁盘I/O负载，显著提高了磁盘的平均等待时间（await）。
- **OB-028** → **OB-005**: 磁盘I/O等待时间高，导致所有依赖磁盘I/O的操作（包括读取数据页、写入临时文件、WAL日志写入）都变得缓慢。正在执行的查询因等待I/O而长时间处于running状态但无实际进展。
- **OB-002** → **OB-005**: 查询执行过程中产生大量磁盘临时文件，读写这些临时文件需要消耗大量I/O时间，导致查询执行时间显著拉长，表现为语句长时间running。
- **OB-005** → **OB-004**: 大量查询因I/O等待和磁盘排序而长时间运行无进展，从应用视角看，这些查询的响应时间（从发送到收到结果）异常升高，最终触发应用超时或用户投诉。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 发现其值为 '16GB'。而服务器总物理内存为64GB。结合 `free -g` 命令观察，即使在内存压力大时，操作系统缓存（buff/cache）仍有数GB，并非被完全挤占。同时，检查启动日志未发现因 shared_buffers 过大导致启动失败的记录。因此排除此假设。

### 假设 2: C2-RC-03 — 长连接内存泄漏未释放

- 支持该假设的 OB: OB-018, OB-020
- 排除证据: 使用 `SELECT pid, query_start, state_change, state, query FROM pg_stat_activity WHERE state = 'active' ORDER BY query_start;` 观察长时间活跃的会话。发现大部分会话的查询都是新发起的，且执行完后连接被应用池回收，会话状态变为 'idle'。通过 `pmap` 和 `ps` 定期监控几个典型后端进程的RSS，未发现随时间持续单调增长的趋势。重启部分CN节点后，内存问题在业务高峰时依旧快速出现，表明不是特定连接累积泄漏所致。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警及业务部门投诉，称核心报表系统查询超时，页面加载缓慢。监控平台显示多个CN节点的平均查询响应时间（P95）从平时的200ms飙升至15秒以上。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录其中一个响应时间异常的CN节点，检查当前数据库活动状态和系统资源。

**观察到的现象**: OB-018, OB-017, OB-020, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
top -b -n 1 | head -20
```

```sql
free -g
```

```sql
iostat -x 1 5
```

**关键发现**: 发现该CN节点上有超过300个活跃（active）查询。系统load average达到48（机器为32核）。物理内存几乎耗尽，Swap使用率高达40%。磁盘await指标持续在150ms以上。

**考虑的假设**: C2-RC-01, C2-RC-03
**排除的假设**: C2-RC-01 (通过检查shared_buffers配置及free命令输出排除), C2-RC-03 (通过分析pg_stat_activity和进程内存趋势排除)

### 排查过程 [T+20m]

DBA深入分析具体是什么查询在消耗资源，并检查数据库内部配置。

**观察到的现象**: OB-005, OB-002

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, now()-query_start as duration, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SHOW work_mem;"
```

```sql
find /gaussdb/data/db1/base/pgsql_tmp -name 'pgsql_tmp*' | wc -l
```

```sql
du -sh /gaussdb/data/db1/base/pgsql_tmp
```

**关键发现**: 最耗时的查询都是涉及多表关联和排序的报表SQL。work_mem参数配置为512MB。临时文件目录中存在大量文件，总大小超过50GB。许多活跃查询的等待事件为 'IO: DataFileRead' 或 'IO: DataFileWrite'。

**考虑的假设**: B1-RC-10, C2-RC-02

### 根因确认 [T+35m]

DBA将现象串联，并计算理论内存消耗，确认根因。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE state='active' AND query LIKE '%ORDER BY%' OR query LIKE '%GROUP BY%' OR query LIKE '%JOIN%';"
```

```sql
echo "理论峰值内存 = 活跃复杂查询数 * work_mem" | bc
```

**确认根因**: C2-RC-02, B1-RC-10
**证据**: 1. 并发连接数过高（B1-RC-10）：同一时刻有超过300个活跃查询，远超日常水平，与应用发布新功能后连接池配置错误有关。2. work_mem配置过大（C2-RC-02）：每个复杂查询理论上可申请512MB内存，即使只有100个这样的查询并发，理论内存需求也达50GB，远超节点可用物理内存，直接导致Swap激增。Swap和临时文件读写又引发高I/O等待，形成恶性循环，最终表现为查询响应时间异常升高。

### 修复措施

采取临时限流和参数优化，长期推动应用优化。

**修复操作**:

- 1. 紧急联系应用团队，回滚有问题的连接池配置，将并发查询压力降至正常水平。
- 2. 在业务低峰期，动态调整CN节点的work_mem参数：`gsql -d postgres -c \"ALTER SYSTEM SET work_mem TO '64MB';\"` 并执行 `SELECT pg_reload_conf();`。
- 3. 建议业务对报表SQL进行优化，增加有效索引，减少排序和Hash操作的数据量。
- 4. 设置 per-query 内存限制，防止单个查询过度消耗内存：`ALTER SYSTEM SET max_process_memory TO '40GB';` (需要重启生效，列入变更计划)。
