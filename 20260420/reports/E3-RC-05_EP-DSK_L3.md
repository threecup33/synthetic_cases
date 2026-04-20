# 因归档账号权限不足导致WAL堆积触发磁盘满与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_mode` = `on`
  - `archive_command` = `'/home/gs_archive/archive_script.sh %p %f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-05** → **OB-037**: 运维账号（例如 `gs_archive`）对归档目标目录（如 NFS 挂载点）没有写入权限，导致 `archive_command` 脚本执行失败，WAL 日志无法被成功归档和清理。
- **OB-037** → **OB-025**: 由于归档命令持续失败，数据库无法将已写满的 WAL 日志文件（位于 `pg_xlog` 或 `pg_wal` 目录）标记为可删除，导致该目录下堆积大量未归档的 WAL 文件，目录大小持续增长。
- **OB-025** → **OB-027**: WAL 目录是数据库存储空间的一部分。`pg_database_size` 函数计算数据库大小时会包含所有数据文件、索引和 WAL 日志。WAL 目录的异常膨胀直接导致 `pg_database_size` 的返回值急剧增加。
- **OB-027** → **OB-019**: 数据库实例进程（如 `gaussdb`）在内存中管理 WAL 缓冲区并准备写入磁盘。当磁盘空间即将耗尽时，操作系统（OS）的虚拟内存子系统可能因无法为进程分配新的内存页或交换空间而触发 OOM Killer，优先杀死占用内存大的进程以释放资源。
- **OB-019** → **OB-024**: OOM Killer 杀死了数据库主进程或其他关键进程（如 WAL writer），导致数据库实例异常终止。虽然进程被杀，但已占满的磁盘空间（主要由未清理的 WAL 文件导致）并未释放，因此磁盘使用率告警持续存在，成为用户最直接观察到的表象。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-037
- 排除证据: DBA 检查了归档脚本本身和其依赖的环境（如网络连通性、目标存储可用性）。通过手动在数据库服务器上切换到 `gs_archive` 用户并执行归档脚本，脚本逻辑和网络访问均正常。但脚本在尝试写入目标目录时报 `Permission denied` 错误，这表明问题不是环境条件（如网络、存储挂载）未通过，而是具体的文件系统权限问题，属于账号权限范畴。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点 `/data` 分区磁盘使用率达到 98%，超过 95% 的告警阈值。同时，Zabbix 监控到该节点在告警前有 OOM Killer 事件记录。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA 登录主节点，首先确认磁盘空间情况，发现 `/data/gaussdb/data/pg_xlog` 目录异常巨大。检查数据库状态，发现主库进程已重启（由 OOM 导致），备库 replication 状态正常但 lag 略有增加。初步怀疑是 WAL 清理机制出了问题。

**观察到的现象**: OB-025, OB-037, OB-019

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gs_ctl status -D /data/gaussdb/data
```

```sql
gsql -p 26000 -c "select pid, state, query from pg_stat_activity where application_name like '%walsender%' or application_name like '%walreceiver%';"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log
```

**关键发现**: 1. `/data/gaussdb/data/pg_xlog` 目录占用 200GB+ 空间。2. 数据库日志中频繁出现 `archive command failed with exit code 1` 和 `Permission denied` 错误。3. 最近一次数据库重启日志显示 `Killed process 12345 (gaussdb) score 998`，确认为 OOM。

**考虑的假设**: E3-RC-01, E3-RC-05
**排除的假设**: E3-RC-01：通过手动测试归档脚本和网络，排除了脚本逻辑错误、网络中断或目标存储不可用等前置环境问题。

### 根因确认 [T+30m]

聚焦于归档命令的权限问题。检查归档脚本的执行用户和目录权限。

**确认根因**: E3-RC-05
**证据**: 1. 执行 `sudo -u gs_archive /home/gs_archive/archive_script.sh dummy dummy` 模拟归档，脚本在 `cp` 命令到远程 NFS 目录 `/backup/archive` 时报 `cp: cannot create regular file '/backup/archive/...': Permission denied`。2. 检查 NFS 目录权限：`ls -ld /backup/archive` 显示属组为 `backup_admin`，权限为 `drwxrws---`。3. 检查 `gs_archive` 用户所属组：`id gs_archive` 显示其不属于 `backup_admin` 组。结论：负责执行 `archive_command` 的 `gs_archive` 用户对归档目标目录没有写入权限，导致归档持续失败。

### 修复措施

修复权限并清理积压的 WAL 以释放空间。

**修复操作**:

- 1. 将 `gs_archive` 用户加入 `backup_admin` 组：`usermod -a -G backup_admin gs_archive`。
- 2. 切换至 `gs_archive` 用户验证写入权限。
- 3. 手动触发检查点并尝试切换 WAL 文件，观察归档是否成功：`gsql -p 26000 -c 'checkpoint; select pg_switch_xlog();'`。
- 4. 监控 `pg_xlog` 目录，确认旧 WAL 文件被逐步清理。
- 5. 设置计划任务，在业务低峰期对积压的 WAL 文件进行选择性清理（在确认备库同步正常后）。
- 6. 将账号权限检查加入日常巡检和变更前检查清单。
