# 促销活动期间并发Hash Join查询耗尽内存触发OOM与CPU饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-05_EP-CPU_L4` |
| 生成模式 | direct |
| 根因 | C2-RC-05 — 大量并发hash join同时持有内存 |
| 表象入口 | OB-016 — CPU使用率持续超过90% |
| 入口组 | EP-CPU |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `shared_buffers` = `16GB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-05 | RC | 大量并发hash join同时持有内存 | root_cause |
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-017 | OB | load average超过CPU核数 | intermediate |
| OB-016 | OB | CPU使用率持续超过90% | surface |

### 因果边

- **C2-RC-05** → **OB-019**: 多个并发会话执行包含大表Hash Join的复杂查询，每个Hash Join在work_mem中构建哈希表，导致进程总内存需求远超物理内存，触发OOM Killer终止进程以释放内存。
- **B1-RC-10** → **OB-005**: 应用连接池配置过大，导致大量并发连接涌入数据库，每个连接执行查询，线程池被占满，新查询进入等待队列，表现为语句长时间running无进展。
- **OB-019** → **OB-020**: OOM Killer终止部分数据库进程后，系统内存压力暂时缓解，但剩余进程因内存不足，部分匿名页被交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-028**: 进程访问被交换到swap分区的内存页时，需要从磁盘读取，产生大量额外的磁盘I/O，导致磁盘I/O等待时间（await）急剧升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间高，导致所有依赖磁盘读写的查询（包括正常的表扫描、索引扫描以及因内存不足产生的临时文件读写）响应时间都异常升高。
- **OB-005** → **OB-017**: 大量查询语句长时间处于running状态，意味着大量进程/线程处于可运行状态（R状态），排队等待CPU调度，导致系统负载平均值（load average）持续超过CPU物理核心数。
- **OB-004** → **OB-017**: 查询响应时间升高，单个查询占用CPU的时间变长，单位时间内完成的查询数减少，导致更多任务在运行队列中积压，进一步推高系统负载。
- **OB-017** → **OB-016**: 极高的系统负载（load average）意味着大量线程竞争有限的CPU资源，CPU调度器上下文切换频繁，CPU时间大量花费在进程调度和等待I/O完成上，导致用户态CPU使用率持续超过90%，系统整体表现为CPU饱和。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-028
- 排除证据: 通过 gsql 连接数据库，执行 `SHOW shared_buffers;` 显示值为 '16GB'。服务器总内存为128GB，shared_buffers占比12.5%，符合GaussDB最佳实践（通常建议占总内存的25%左右）。同时检查 `/proc/meminfo`，发现 `MemFree` 和 `Cached` 仍有较大空间，并非被数据库进程完全挤占。因此排除此假设。

### 假设 2: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-019, OB-005
- 排除证据: 执行 `SHOW work_mem;` 显示为 '4MB'，这是一个相对保守的配置。通过查询 `dbe_perf.session_memory` 和 `dbe_perf.session_memory_detail` 视图，发现虽然总内存使用高，但单个会话的 `work_mem` 占用并不突出。内存消耗主要来自 `hash_table` 类型，且数量与并发执行的查询数吻合，指向特定操作（Hash Join）而非通用参数过高。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发CPU使用率告警，显示业务CN节点CPU使用率持续超过95%，同时伴随load average飙升至40+（该节点CPU核数为16）。业务侧反馈核心交易查询响应极慢，部分页面超时。

**观察到的现象**: OB-016, OB-017

### 排查过程 [T+5m]

DBA首先登录问题CN节点，使用top命令确认CPU和load情况。随后通过gsql连接数据库，检查当前活动会话和资源等待。

**观察到的现象**: OB-018, OB-005, OB-019

**执行的命令**:

```sql
top -c -u omm
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*), state FROM dbe_perf.session GROUP BY state;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT query, state, wait_event, wait_event_type FROM dbe_perf.session WHERE state='active' ORDER BY duration desc LIMIT 10;"
```

**关键发现**: top显示多个gaussdb进程CPU占用高。数据库内存在大量'active'状态的会话（超过200个），且多数wait_event为NULL，表示在CPU上运行。部分慢查询语句显示涉及多张大表的JOIN操作。同时，/var/log/messages中发现有gaussdb进程被OOM Killer终止的记录。

**考虑的假设**: C2-RC-01, C2-RC-02, C2-RC-05
**排除的假设**: C2-RC-01 (通过检查shared_buffers配置和系统剩余内存排除), C2-RC-02 (通过检查work_mem配置和会话内存详情排除)

### 根因确认 [T+25m]

排除通用内存参数问题后，深入分析具体查询的内存使用模式。检查系统swap和I/O状态，并关联分析慢查询的执行计划。

**确认根因**: C2-RC-05, B1-RC-10
**证据**: 1. 执行 `gsql -c 'EXPLAIN (analyze, buffers) <某个典型慢查询>;'`，发现执行计划中包含对超过1000万行表的 `Hash Join`，且 `Hash` 步骤的 `Peak Memory` 显示为 ~200MB，远超配置的work_mem(4MB)，说明优化器为Hash Join动态分配了大量内存。
2. 查询 `dbe_perf.session_memory_detail`，使用 `SELECT * FROM dbe_perf.session_memory_detail WHERE memorytype='hash_table' AND usedsize > 10485760 ORDER BY usedsize DESC;` 发现同时存在数十个占用数百MB内存的hash_table。
3. 计算总内存需求：30个并发会话 * 200MB ≈ 6GB，加上shared_buffers等，总内存需求逼近物理内存上限。
4. 检查应用配置，发现为应对促销，连接池最大连接数临时调至500，导致并发查询请求激增（B1-RC-10）。大量并发会话同时执行类似的带Hash Join的报表查询，瞬间申请大量内存（C2-RC-05），触发OOM。OOM后剩余进程因内存不足使用swap，引发I/O等待，查询变慢，任务积压，最终导致CPU在调度和I/O等待间空转，使用率居高不下。

### 修复措施

采取临时限流和优化查询双管齐下的策略。

**修复操作**:

- 1. 与应用团队协调，立即将数据库连接池最大连接数下调至200（临时措施）。
- 2. 为引发问题的几个核心报表查询，在连接条件列上创建索引，将执行计划从Hash Join引导为Nested Loop Index Scan，避免构建大哈希表。使用 `CREATE INDEX idx_table_a_bid ON table_a(b_id);`。
- 3. 优化查询语句，减少单次查询的数据处理量，添加更有效的WHERE条件。
- 4. 在业务低峰期，考虑适当增加 `work_mem` 并设置 `hash_mem_multiplier` 以更准确控制Hash Join内存，但需评估整体并发影响。
