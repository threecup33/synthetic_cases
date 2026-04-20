# 权限不足的备份操作引发内存耗尽与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `500`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-05** → **OB-005**: 运维人员使用权限不足的账号执行 `gs_basebackup` 备份命令，该命令因无法获取必要的锁或访问特定系统目录而卡住，进入长时间等待状态，表现为语句长时间running无进展。
- **OB-005** → **OB-018**: 由于 `gs_basebackup` 进程长时间卡住不释放连接和资源，后续运维人员或监控脚本多次重试该命令，导致大量备份进程连接堆积在数据库会话中，`pg_stat_activity` 视图显示大量状态为 'active' 的查询。
- **OB-018** → **OB-019**: 每个 `gs_basebackup` 进程在内存中都会维护备份的上下文和缓冲区。大量卡住的备份进程累积消耗了海量内存，最终导致系统物理内存耗尽，触发 Linux OOM Killer 机制，开始强制终止进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出内存告警，显示数据库主节点物理内存使用率超过99%，随后触发 OOM Killer。系统日志 /var/log/messages 中出现 `"Out of memory: Killed process"` 记录，被杀的进程包括多个 `gs_basebackup` 和个别 `gaussdb` 子进程。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA 登录主节点，首先检查数据库连接和活动会话。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 5432 -c "SELECT pid, application_name, state, query, query_start, now()-query_start as duration FROM dbe_perf.session_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 20;"
```

```sql
top -c -o %MEM
```

```sql
ps aux | grep gs_basebackup
```

**关键发现**: 1. `gsql` 查询结果显示有超过30个会话，其 `application_name` 为 `gs_basebackup`，状态为 'active'，且 `duration`（持续时间）均超过1小时。查询语句显示为 `BASE BACKUP`。
2. `top` 命令显示多个 `gs_basebackup` 进程占用大量内存（RSS），合计超过20GB。
3. `ps` 命令确认这些 `gs_basebackup` 进程均处于运行状态，未退出。

**考虑的假设**: C2-RC-03, C2-RC-04, B4-RC-02
**排除的假设**: C2-RC-03 (长连接内存泄漏未释放)：`gs_basebackup` 是工具进程，非数据库长连接，且其内存占用与备份数据量相关，非持续增长型泄漏。, C2-RC-04 (进程动态内存持续增长未释放)：检查 `gs_basebackup` 进程的 VSZ 和 RSS，发现其稳定在高位，并非持续线性增长，不符合典型内存泄漏特征。, B4-RC-02 (大量慢查询长期占用线程)：`gs_basebackup` 是外部工具进程，不占用数据库线程池线程。问题焦点在于其自身进程为何卡住并堆积。

### 根因确认 [T+25m]

DBA 尝试手动终止一个 `gs_basebackup` 进程，并检查其日志。同时，检查执行备份命令的账号权限。

**确认根因**: E3-RC-05
**证据**: 1. 检查 `/home/opengauss/backup_log/` 目录下最早的 `gs_basebackup` 日志，发现日志尾部重复打印 `"WARNING: could not obtain lock on relation ..."` 或 `"FATAL: permission denied for schema pg_catalog"` 类似信息后停滞。
2. 询问运维团队得知，近期为了安全，新建了一个专用备份账号 `backup_user`，并计划用其执行定时备份。本次手动执行的备份命令为 `gs_basebackup -D /backup/data -h 127.0.0.1 -p 5432 -U backup_user`。
3. 使用高权限账号连接数据库，检查 `backup_user` 的权限：`gsql -c "\du backup_user"` 和 `gsql -c "SELECT * FROM pg_roles WHERE rolname='backup_user';"`。发现该用户仅有默认的 `PUBLIC` 角色权限，缺少执行 `gs_basebackup` 所必需的 `REPLICATION` 权限以及对部分系统目录的 `SELECT` 权限。
4. 根因确认：`backup_user` 权限不足，导致 `gs_basebackup` 在启动后尝试获取初始快照或读取系统表时被阻塞或拒绝，进程卡住。操作人员未检查错误，反复执行命令，导致大量进程堆积，耗尽内存。

### 修复措施

修复账号权限并清理异常进程。

**修复操作**:

- 1. 使用 `kill -9` 命令强制终止所有卡住的 `gs_basebackup` 进程。
- 2. 使用高权限账号为 `backup_user` 授予必要权限：`gsql -c "ALTER USER backup_user REPLICATION;"` 和 `gsql -c "GRANT SELECT ON ALL TABLES IN SCHEMA pg_catalog TO backup_user;"`。
- 3. 验证修复：使用 `backup_user` 执行一次快速的 `gs_basebackup` 测试命令，确认可以成功启动并正常结束。
- 4. 优化运维流程：将权限检查加入备份脚本的前置检查步骤，并设置备份任务的并发控制和超时机制。
