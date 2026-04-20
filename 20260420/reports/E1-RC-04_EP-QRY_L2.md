# 归档脚本权限错误导致WAL堆积引发查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -X log -D /gaussdb/data/db1 -C "scp %p backup@192.168.1.100:/archive/%f"`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中配置的远程存储路径权限错误，导致`archive_command`命令在尝试移动WAL段文件时持续失败，返回非零退出码，数据库日志中记录归档失败信息。
- **OB-037** → **OB-025**: 归档命令长期失败导致已写满的WAL段文件（如`0000000100000001000000F5`）无法被成功归档和清理。数据库主节点必须保留所有未归档的WAL文件以供备库同步和可能的PITR恢复，因此`pg_xlog`（或`pg_wal`）目录下的文件数量持续累积，目录大小异常增长。
- **OB-025** → **OB-004**: WAL目录所在的文件系统（通常也是数据目录所在盘）空间被大量WAL文件占满，导致数据库在进行任何需要写入新WAL记录的操作（如DML）时，I/O等待时间急剧增加。同时，检查点进程在尝试清理旧WAL时也可能因空间不足而效率低下，进一步加剧I/O争抢，最终表现为所有涉及数据修改的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，核心交易系统的数据库查询平均响应时间从正常的50ms内飙升至2秒以上，大量前端请求超时，用户投诉激增。通过gsql连接数据库执行简单UPDATE语句也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先检查数据库负载和锁情况。使用gsql连接主节点，查询`dbe_perf.session_stat`和`pg_catalog.pg_locks`，未发现大量活跃锁等待或异常阻塞会话。检查`dbe_perf.statement`视图，发现大量DML语句的`duration`字段值异常高，但执行计划本身无突变。随后检查系统资源，发现数据库数据目录所在磁盘使用率已达98%。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT datid, pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT relation::regclass, locktype, mode, granted, pid FROM pg_catalog.pg_locks WHERE granted = false;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT query, duration FROM dbe_perf.statement ORDER BY duration DESC LIMIT 10;"
```

```sql
df -h /gaussdb/data
```

**关键发现**: 活跃会话数正常，无显著锁竞争。但数据目录磁盘空间告急。进一步定位发现是`/gaussdb/data/db1/pg_xlog`目录大小异常，占用了绝大部分空间。

**考虑的假设**: C3-RC-03, C3-RC-05, E1-RC-03
**排除的假设**: C3-RC-03（表膨胀）：检查`pg_catalog.pg_relation_size`和`dbe_perf.stat_user_tables`，主要业务表大小稳定，无异常增长。, C3-RC-05（日志无限增长）：检查`pg_log`目录，大小正常，日志轮转配置生效。, E1-RC-03（大事务）：检查`pg_catalog.pg_stat_activity`中事务持续时间，未发现运行时间极长的事务。查询`pg_current_xlog_location()`和`pg_stat_replication`，备库同步延迟并不高，排除大事务导致WAL激增。

### 根因确认 [T+25m]

WAL目录异常增长通常与归档失败有关。DBA检查数据库日志`/gaussdb/data/db1/pg_log/postgresql-*.log`，发现大量连续的归档失败错误日志，如“archive command failed with exit code 1”、“could not archive file”。手动执行归档命令进行测试，确认失败。检查归档脚本和远程备份服务器，发现备份服务器上的归档目录`/archive`权限配置错误，数据库服务器用户无写权限，导致`scp`命令长期失败。

**执行的命令**:

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-*.log | grep -E "archive|failed"
```

```sql
su - omm -c "gs_archive -X log -D /gaussdb/data/db1 -C 'scp /gaussdb/data/db1/pg_xlog/0000000100000001000000F5 backup@192.168.1.100:/archive/0000000100000001000000F5'"
```

```sql
ssh backup@192.168.1.100 "ls -ld /archive"
```

**确认根因**: E1-RC-04
**证据**: 1. 数据库日志中存在大量连续的归档失败记录。2. 手动执行配置的`archive_command`命令，返回权限拒绝错误，与日志匹配。3. 远程备份服务器上目标目录权限为`drwxr-xr-x`，属主为`backup`，导致来自数据库服务器的`scp`写入失败。

### 修复措施

修复归档命令，清理WAL文件，恢复磁盘空间和数据库性能。

**修复操作**:

- 在备份服务器上，修正归档目录权限：`chmod 775 /archive`（或更改为合适的属主）。
- 在数据库主节点上，手动触发一次成功的归档，验证命令可用：`gs_archive -X log -D /gaussdb/data/db1 -C 'scp %p backup@192.168.1.100:/archive/%f' -f`。
- 观察数据库日志，确认归档开始成功运行。
- （可选但推荐）在业务低峰期，使用`pg_switch_xlog()`（或对应GaussDB函数）触发WAL切换，加速旧WAL文件的归档和清理进程。
- 监控磁盘空间，确认`pg_xlog`目录大小逐渐恢复正常。
- 建立对归档失败日志和WAL目录大小的常态化监控告警。
