# 因运维账号权限不足导致归档失败引发的磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-05_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-05 — 运维账号权限不足 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L1 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `/home/gs_archive/archive_wal.sh %p %f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-05 | RC | 运维账号权限不足 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-05** → **OB-037**: 运维人员使用权限不足的账号（如仅有monitor角色）执行了修改归档路径的配置操作（archive_command），由于缺乏superuser权限，配置变更失败，但系统未返回明确错误，导致归档命令被设置为一个无效或权限不足的脚本路径。
- **OB-037** → **OB-025**: 由于archive_command配置错误（脚本路径权限不足），WAL日志文件（位于pg_xlog目录）无法被成功归档。根据GaussDB的WAL管理机制，未归档的WAL日志会一直保留在pg_xlog目录下，无法被回收，导致该目录空间持续增长。
- **OB-025** → **OB-024**: pg_xlog目录所在的磁盘分区空间被持续累积的、无法归档的WAL日志文件占满，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘使用率超过95%的告警，告警对象为主数据库节点（Primary）的数据盘。DBA登录服务器后，使用`df -h`命令确认`/data`分区使用率已达98%。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA首先定位占用空间最大的目录。使用`du -sh /data/gaussdb/data/* | sort -rh`命令，发现`pg_xlog`目录异常巨大，占用了绝大部分空间。接着检查WAL归档状态和日志。

**观察到的现象**: OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/* | sort -rh
```

```sql
gsql -p 26000 -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'archive%';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log | grep -i archive
```

**关键发现**: 1. `pg_xlog`目录大小超过200GB。2. `pg_stat_archiver`视图显示`last_failed_time`持续为当前时间，`last_failed_wal`不断更新，`failed_count`持续增长，表明归档持续失败。3. 数据库日志中反复出现`archive command failed with exit code 1`和`Permission denied`的错误信息。4. 当前`archive_command`配置为`/home/gs_archive/archive_wal.sh %p %f`。

**考虑的假设**: C3-RC-01, E1-RC-04
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放)：检查发现归档进程（archiver）本身在运行，没有阻塞，是命令执行失败。, E1-RC-04 (归档命令长期失败)：这是观察到的现象（OB-037），但需要找到其根因，例如脚本错误、路径权限、磁盘空间等。

### 根因确认 [T+20m]

DBA怀疑是归档脚本或路径权限问题。尝试手动执行归档命令，并检查相关配置历史。

**确认根因**: E3-RC-05
**证据**: 1. 手动执行`sudo -u gaussdb /home/gs_archive/archive_wal.sh`失败，提示权限不足。2. 检查脚本归属和权限：`ls -l /home/gs_archive/archive_wal.sh`，发现脚本属主为root，且gaussdb用户无执行权限。3. 查询配置变更记录（若有审计日志）或询问团队，得知不久前有运维人员尝试优化归档，使用了一个权限受限的数据库账号（仅具备monitor和部分运维角色，非superuser）通过gsql执行了`ALTER SYSTEM SET archive_command TO ...`。由于该账号无权限修改`archive_command`参数（此参数需要sysadmin或更高级权限），命令虽未报错（静默失败？或客户端未捕获错误），但实际上参数未被成功写入`postgresql.conf`文件，而数据库运行时参数可能被部分加载或缓存了一个错误值，最终指向了一个权限配置错误的脚本路径。关键证据：当前生效的`archive_command`参数值与`postgresql.auto.conf`或`postgresql.conf`中的值不一致，且脚本文件权限不正确。

### 修复措施

修复归档命令权限，清理积压WAL（需谨慎），恢复归档。

**修复操作**:

- 使用superuser账号（如omm）登录数据库，正确设置archive_command：`gsql -p 26000 -d postgres -c "ALTER SYSTEM SET archive_command TO '/opt/huawei/archive_wal.sh %p %f';"`
- 重启数据库实例使配置生效（或发送SIGHUP信号）：`gs_ctl reload -D /data/gaussdb/data`
- 修正归档脚本`/opt/huawei/archive_wal.sh`的权限，确保gaussdb用户可执行：`chown gaussdb:gaussdb /opt/huawei/archive_wal.sh && chmod 750 /opt/huawei/archive_wal.sh`
- 监控`pg_stat_archiver`视图，确认归档恢复成功，`last_archived_wal`开始推进。
- 在确认归档正常后，根据WAL保留策略，在业务低峰期使用`pg_archivecleanup`工具清理过期的WAL日志文件，释放磁盘空间。
- 制定规范，要求修改关键数据库参数必须使用具备相应权限的账号，并在操作后验证参数是否生效。
