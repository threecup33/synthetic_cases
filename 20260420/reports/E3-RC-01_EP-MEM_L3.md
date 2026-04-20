# 在线迁移脚本未检查约束致主键冲突，引发线程池耗尽与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `thread_pool_workers` = `64`
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-015 | OB | 活跃线程数达到配置上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-01** → **OB-005**: 运维人员执行在线数据迁移脚本，脚本在开始前未检查目标表是否存在主键约束。迁移脚本中的INSERT语句因违反主键约束而持续重试，导致大量SQL语句长时间处于运行状态，无法完成。
- **OB-005** → **OB-018**: 大量因主键冲突而重试的INSERT语句持续占用数据库连接，在pg_stat_activity视图中表现为大量状态为‘active’的会话，且执行时间（query_start）远早于当前时间。
- **OB-018** → **OB-015**: 每个活跃的数据库连接都会占用一个后台工作线程。大量长时间运行的active会话持续占用线程池资源，导致线程池中所有可用线程被耗尽，新的连接请求无法获取线程资源。
- **OB-015** → **OB-020**: 线程池满导致系统无法处理新的请求，但已存在的活跃会话仍在消耗内存（如排序、hash表）。当物理内存被这些会话占满后，操作系统开始将内存页交换（swap）到磁盘，导致swap使用率持续攀升。
- **OB-020** → **OB-019**: 持续的内存压力和极高的swap使用率导致系统整体内存资源枯竭。当有新的进程（如系统守护进程或新的数据库连接尝试）申请内存时，Linux内核的OOM Killer被触发，选择并终止占用内存大的进程（通常是数据库工作进程）以释放内存。

## 误导假设

### 假设 1: E3-RC-02 — 网络中断致运维操作中断

- 支持该假设的 OB: OB-005, OB-018
- 排除证据: DBA检查了网络监控和数据库日志。使用`ping`和`traceroute`命令验证运维跳板机到数据库节点网络连通性正常，无丢包和延迟突增。检查`pg_log`中的连接日志，未发现大量连接超时或重置的记录。同时，`gsql -c "SELECT 1;"`可以立即返回结果，证明网络层和数据库监听服务正常，排除了网络中断导致操作卡住的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：数据库服务器内存使用率超过95%，swap使用率在10分钟内从5%飙升至80%，并伴随一条“OOM Killer terminated process gaussdb”的告警。同时，业务应用反馈部分查询超时。

**观察到的现象**: OB-019, OB-020

### 排查过程 [T+5m]

DBA登录故障节点，首先检查系统资源。使用`top`和`free -h`确认内存已耗尽，swap持续增长。检查`/var/log/messages`发现OOM Killer确实杀死了多个GaussDB工作进程。随后连接数据库，检查当前活动会话。

**观察到的现象**: OB-018, OB-015, OB-005

**执行的命令**:

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, application_name, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

**关键发现**: 发现大量来自同一应用（迁移脚本）的INSERT语句，状态为‘active’，且已运行超过15分钟。查询内容为向目标表`t_order_mig`插入数据。线程池监控显示活跃线程数达到配置上限64。

**考虑的假设**: E3-RC-02, B4-RC-02
**排除的假设**: E3-RC-02 (通过网络检查排除), B4-RC-02 (慢查询是现象，非根本原因，需进一步分析为何慢)

### 根因确认 [T+25m]

DBA分析卡住的INSERT语句，怀疑是锁或约束问题。检查目标表结构和迁移脚本逻辑。发现脚本在开始迁移前，未检查目标表`t_order_mig`是否已存在数据或是否定义了主键/唯一约束。手动执行一条冲突的INSERT语句进行测试。

**执行的命令**:

```sql
gsql -p 25308 -d mydb -c "\d+ t_order_mig"
```

```sql
gsql -p 25308 -d mydb -c "SELECT count(*) FROM t_order_mig;"
```

```sql
gsql -p 25308 -d mydb -c "INSERT INTO t_order_mig (order_id, ...) VALUES (1001, ...);"
```

```sql
cat /opt/scripts/data_migration.sh | head -50
```

**确认根因**: E3-RC-01
**证据**: 1. 表`t_order_mig`已存在数据，且定义了主键`order_id`。2. 迁移脚本的逻辑是直接从源表`SELECT *`然后`INSERT`，未做去重或`ON CONFLICT`处理。3. 手动执行INSERT主键冲突的值，语句会长时间挂起（等待锁？），而非立即报错，这与观察到的现象一致。根本原因是运维脚本缺少“检查目标表约束及数据状态”这一前置条件检查，导致大量会话因主键冲突而长时间运行，最终耗尽资源。

### 修复措施

立即终止失控的迁移脚本进程，并kill掉相关数据库会话。优化迁移脚本，增加前置检查步骤。考虑使用`INSERT ... ON CONFLICT DO NOTHING`或先`TRUNCATE`目标表。

**修复操作**:

- 使用`SELECT pg_terminate_backend(pid) FROM dbe_perf.session_statistics WHERE application_name LIKE '%migration%';`终止所有迁移会话。
- 在运维流程中强制规定，所有数据迁移类脚本必须包含目标环境检查（表结构、约束、现有数据量）。
- 修改原迁移脚本，在正式插入前先执行`TRUNCATE t_order_mig;`（在业务允许的时间窗口）。
