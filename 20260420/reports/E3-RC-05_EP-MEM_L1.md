# 运维账号权限不足致DN重启失败，内存泄漏进程终被OOM Killer终结

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `128MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-05** → **OB-056**: 运维人员使用权限不足的账号执行 `gs_ctl restart -D /gaussdb/data/dn1` 命令，意图重启一个负载过高的DN以缓解内存压力。由于该账号缺少对DN数据目录 `/gaussdb/data/dn1` 的写权限，命令执行失败，DN进程未能正常重启。
- **OB-056** → **OB-019**: 由于DN进程未能按计划重启，其内存泄漏问题持续存在，进程内存占用持续增长。最终，操作系统因物理内存耗尽，触发了OOM Killer机制，强制杀死了该DN进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出内存告警，显示集群中一个DN节点（dn1）的物理内存使用率持续超过95%，并最终触发了OOM Killer事件，导致该DN进程被强制终止。集群状态显示该DN下线，集群进入降级运行状态。

**观察到的现象**: OB-019, OB-040, OB-043

### 排查过程 [T+5m]

DBA登录到故障节点，首先检查操作系统日志 `/var/log/messages`，确认了OOM Killer事件。随后检查GaussDB日志 `/gaussdb/data/dn1/pg_log/postgresql-*.log`，发现DN进程在OOM前已运行数日，且日志中有大量内存上下文（MemoryContext）增长未释放的警告。初步判断为DN进程存在内存泄漏。在OOM事件发生前约10分钟，日志中记录了一次由运维人员发起的重启尝试。

**观察到的现象**: OB-019, OB-056

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
grep -E '(WARNING|ERROR|FATAL).*memory' /gaussdb/data/dn1/pg_log/postgresql-*.log | tail -20
```

```sql
grep 'restart' /gaussdb/data/dn1/pg_log/postgresql-*.log | tail -5
```

**关键发现**: 1. 系统日志确认postgres进程被OOM Killer杀死。2. GaussDB日志显示DN进程存在内存泄漏迹象。3. 在OOM发生前，有记录显示执行了重启命令但未成功。

**考虑的假设**: C2-RC-04, E3-RC-05
**排除的假设**: C2-RC-04 (进程动态内存持续增长未释放)：虽然日志支持内存泄漏的假设，但无法解释为何在计划重启后，进程依然存在并最终被OOM杀死。需要进一步调查重启失败的原因。

### 根因确认 [T+15m]

DBA进一步检查重启失败的具体原因。通过查询系统安全日志（如audit.log）和检查命令历史，发现运维人员使用的是具有`gs_role_operator`角色的账号，该角色通常用于日常监控和简单查询，但缺少对数据目录执行`gs_ctl restart`操作所需的文件系统权限。重启命令因权限不足而失败，DN进程继续运行，内存泄漏持续，最终触发OOM。

**确认根因**: E3-RC-05
**证据**: 1. 在`/var/log/secure`或审计日志中发现类似 `'gs_ctl' command failed for user 'op_user': Permission denied` 的记录。2. 使用 `ls -ld /gaussdb/data/dn1` 确认数据目录的属主和权限，发现执行重启命令的`op_user`账号不在属组中，也没有写权限。3. 与执行操作的运维人员确认，其使用的正是权限受限的`op_user`账号。

### 修复措施

1. 使用具有`gs_role_admin`权限的账号（如`omm`）成功执行 `gs_ctl start -D /gaussdb/data/dn1 -M standby` 先将该DN以备机模式启动，追同步。2. 待数据同步完成后，进行主备切换，恢复集群完整状态。3. 修复应用程序或数据库配置中导致内存泄漏的根本问题。4. 修订运维规范，明确区分监控账号和运维操作账号的权限，并对高风险操作（如重启、备份恢复）进行权限复核或采用双人复核机制。

**修复操作**:

- su - omm -c "gs_ctl start -D /gaussdb/data/dn1 -M standby"
- 使用cm_ctl或gs_ctl进行主备切换，使原故障DN作为新备机运行
- 分析并修复导致内存泄漏的SQL或配置
- 更新账号权限矩阵和运维SOP
