# 跨版本数据恢复触发内存泄漏致集群节点OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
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
  - `work_mem` = `64MB`
  - `max_connections` = `5000`
  - `enable_thread_pool` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-04** → **OB-005**: 运维人员执行了从低版本（5.0.0）备份的数据，使用gs_restore恢复到高版本（6.0）数据库。由于版本间内部数据结构或系统函数存在不兼容，导致恢复过程中部分DDL语句（如创建复杂索引、物化视图）在解析或执行时陷入内部循环或等待，长时间无法完成。
- **OB-005** → **OB-018**: 长时间运行的gs_restore会话（表现为一个或多个活跃的backend进程）持续占用数据库连接和资源。由于恢复操作未完成，后续依赖该会话的进程（如autovacuum worker尝试清理临时对象）也可能被阻塞或排队，导致pg_stat_activity中积累大量状态为‘active’的会话。
- **OB-018** → **OB-022**: 大量活跃的数据库后端进程（gaussdb）每个都持有其会话内存（如work_mem、维护的元数据缓存）。由于版本兼容性问题导致的异常执行状态，这些进程可能无法正常释放已分配的内存，或者内存管理模块存在版本差异导致内存碎片化、泄露，使得进程的‘other’内存（非shared_buffers部分）使用率持续攀升。
- **OB-022** → **OB-020**: 多个数据库进程的‘other’内存使用量总和持续增长，逐渐耗尽节点的物理内存。操作系统开始将部分不活跃的内存页交换（swap）到磁盘，以维持系统运行，导致swap使用率持续上升。
- **OB-020** → **OB-019**: 当物理内存和swap空间均被大量占用，系统内存压力达到极限时，Linux内核的OOM Killer被触发，选择并终止占用内存最多的进程以释放内存，通常首先终止的就是内存异常增长的gaussdb进程。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-005, OB-019
- 排除证据: DBA首先怀疑是gs_restore的前置检查（如磁盘空间、权限、版本声明）未通过。通过检查gs_restore的详细日志（`gs_restore --verbose ... 2>&1 | tee restore.log`），发现日志中明确显示‘restore operation completed’的前置检查阶段已通过，并已开始执行数据定义语句。同时，使用`gsql -d postgres -c "SELECT datname, datcompatibility FROM pg_database WHERE datname='target_db';"`确认目标数据库的兼容性参数设置正确。排除了因环境检查失败导致操作卡住的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：集群中一个DN数据节点（dn_6001）的物理内存使用率超过95%，swap使用率在10分钟内从5%飙升到60%，随后触发OOM Killer，该DN上的gaussdb主进程被终止，导致该DN下线。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录故障节点，首先检查系统日志（/var/log/messages）确认OOM事件，并发现被杀的进程是gaussdb。使用`cm_ctl query -Cvid`确认dn_6001状态为down。登录该节点，尝试重启DN进程前，先检查故障前瞬间的系统状态。使用`top -c -b -n1`和`free -m`历史记录确认内存耗尽过程。检查数据库日志（`grep -A 10 -B 5 'ERROR\|FATAL' $GAUSSLOG/pg_log/dn_6001/postgresql-*.log`），未发现明显的错误日志，但在日志末尾发现大量来自同一客户端IP的连接和查询活动记录。

**观察到的现象**: OB-019, OB-020

**执行的命令**:

```sql
cat /var/log/messages | grep -i oom
```

```sql
cm_ctl query -Cvid
```

```sql
top -c -b -n1 | head -20
```

```sql
grep -A 10 -B 5 'ERROR\|FATAL' $GAUSSLOG/pg_log/dn_6001/postgresql-*.log | tail -50
```

**关键发现**: 1. OOM Killer确实杀死了gaussdb进程。2. 系统内存耗尽前，存在大量来自运维网段IP的数据库连接。3. 数据库日志无致命错误，但活跃查询记录在OOM前突然增多。

**考虑的假设**: E3-RC-01, C2-RC-03
**排除的假设**: E3-RC-01 (证据见red_herrings), C2-RC-03 (长连接内存泄漏)：检查`pg_stat_activity`历史快照未发现异常长连接；且故障发生在一次明确的运维操作（数据恢复）之后，非业务常态。

### 根因确认 [T+25m]

DBA将排查焦点转向故障发生前正在执行的运维操作。经与运维团队确认，当时正在对dn_6001所在的数据库实例执行从旧版本（GaussDB 5.0.0）的全量逻辑备份恢复。DBA找到了gs_restore的执行日志。分析日志发现，恢复过程在创建某个特定的复合索引时停滞（日志停止更新）。同时，从集群管理日志中发现，在OOM前，该DN的`dbe_perf.session_stat`视图中显示有大量状态为‘active’的会话，且其`query`字段与恢复操作相关。进一步，DBA在测试环境复现：使用相同的5.0.0备份文件向6.0环境恢复，并使用`ps -eo pid,pmem,pcpu,cmd --sort=-pmem | grep gaussdb`和`cat /proc/<pid>/status | grep VmRSS`监控内存，观察到负责恢复会话的gaussdb进程RSS内存缓慢但持续增长，而执行计划停留在创建索引步骤，最终在耗尽内存后行为与生产一致。确认是6.0版本在解析或执行5.0.0备份文件中某些特定的索引定义时，存在兼容性缺陷，导致执行引擎陷入异常状态并引发内存泄漏。

**执行的命令**:

```sql
cat /path/to/restore_operation.log | tail -100
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE node_name = 'dn_6001' ORDER BY sessionid;" (查询历史快照)
```

```sql
ps -eo pid,pmem,pcpu,cmd --sort=-pmem | grep gaussdb
```

**确认根因**: E3-RC-04
**证据**: 1. 故障时间线与gs_restore操作时间完全吻合。2. gs_restore日志显示在创建特定对象时卡住。3. 测试环境复现了相同的内存增长模式和OOM结果，且仅在使用跨版本备份恢复时出现。4. 检查官方发布说明，确认6.0版本在索引存储格式上有不向后兼容的改动。

### 修复措施

1. 紧急措施：重启故障DN（dn_6001），使用cm_ctl启动。2. 清理恢复环境：终止异常的gs_restore会话，回滚已创建的部分对象（`DROP DATABASE target_db;`）。3. 根本解决：采用中间版本过渡恢复策略。先将5.0.0的备份恢复到同版本的5.0.0临时环境，然后在该环境使用gs_dump导出为纯SQL脚本（`gs_dump -F p ...`）。手动审核并修改SQL脚本中可能与6.0不兼容的语法或对象定义（特别是索引和物化视图）。最后将修改后的SQL脚本在6.0环境执行。4. 规范流程：制定严格的跨版本升级/迁移检查清单，要求先在测试环境进行完整恢复验证。

**修复操作**:

- cm_ctl start -n dn_6001
- gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name LIKE '%gs_restore%' AND query_start < now() - interval '1 hour';"
- gsql -d postgres -c "DROP DATABASE IF EXISTS target_db;"
- 在测试环境执行：gs_dump -F p -f migrated.sql source_db@5.0.0; 手动编辑migrated.sql; gsql -d target_db@6.0 -f migrated.sql
