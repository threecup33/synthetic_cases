# 网络中断致WAL清理失败，引发主库磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-02** → **OB-037**: DBA执行清理旧WAL日志的运维操作（如手动删除或移动归档日志），由于操作期间网络中断（如SSH连接断开、NFS挂载点失效），导致清理命令未完整执行，归档进程（archiver）后续尝试归档新WAL日志时，因目标路径不可达或状态异常而持续失败。
- **OB-037** → **OB-024**: 归档进程持续失败，导致已写满的WAL段文件（pg_xlog或pg_wal目录下）无法被成功归档并清理。主库会保留这些未归档的WAL日志，防止数据丢失。随着数据库持续运行产生新的WAL日志，WAL目录占用的磁盘空间持续增长，最终触发磁盘使用率告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主库（Primary）所在服务器的 `/data` 分区磁盘使用率达到95%，超过90%的告警阈值。告警信息包含节点IP和挂载点。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录主库服务器，首先检查各目录空间占用情况，发现 `pg_xlog` 目录异常巨大。随后检查数据库日志和归档状态。

**观察到的现象**: OB-037, OB-024

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog
```

```sql
tail -100 /data/gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. `pg_xlog` 目录占用超过300GB，为主要空间消耗者。2. 数据库日志中频繁出现 `archive command failed with exit code 1` 错误，最近一次成功归档记录是2天前。3. `pg_stat_archiver` 视图显示 `last_failed_time` 持续更新，`last_failed_wal` 不断变化，但 `last_archived_wal` 和 `last_archived_time` 已长时间未更新。

**考虑的假设**: C3-RC-01, E3-RC-02
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放): 检查发现归档命令配置正确，且归档目标目录 `/backup/archive` 本地权限和空间均正常。排除了因归档目标本身问题导致的长期阻塞。

### 根因确认 [T+25m]

进一步调查两天前的运维记录和网络状态。发现当时DBA曾执行过清理 `/backup/archive` 目录下过期归档日志的操作，该目录通过NFS挂载。

**确认根因**: E3-RC-02
**证据**: 1. 查询服务器历史命令记录 (`history` 或审计日志)，发现约两天前有 `rm -rf /backup/archive/*.old` 命令执行记录，但随后不久有 `Write failed: Broken pipe` 和 `Connection reset by peer` 的SSH连接错误日志。2. 检查NFS挂载状态 (`mount | grep backup`)，发现挂载参数中未使用 `hard` 和 `intr` 选项。3. 模拟测试：在清理命令执行过程中，手动断开网络，复现了归档命令后续持续失败的现象，且 `pg_xlog` 目录开始堆积。结合时间点吻合，确认根因为网络中断导致运维操作（清理）未完成，进而破坏了归档路径的可用性。

### 修复措施

修复网络连接和归档进程，清理积压的WAL日志以释放磁盘空间。

**修复操作**:

- 1. 恢复稳定的网络连接，并重新正确挂载NFS目录 (`mount -o hard,intr nfs_server:/backup/archive /backup/archive`)。
- 2. 手动执行归档命令测试：`cp /data/gaussdb/data/db1/pg_xlog/0000000100000001000000A1 /backup/archive/`，确认成功。
- 3. 在数据库中使用 `gsql` 执行 `SELECT pg_switch_wal();` 触发归档进程尝试归档当前WAL段，观察日志确认归档恢复成功。
- 4. 监控 `pg_stat_archiver` 视图，确认 `last_archived_wal` 开始推进。
- 5. 待归档进程正常运行一段时间，清理掉已归档的WAL段文件后，磁盘使用率下降至正常水平。
- 6. 制定运维规范：对涉及数据库外部依赖（如网络存储）的运维操作，需在操作前检查网络稳定性，并在操作后验证功能正常；考虑为关键清理操作编写具备断点续做和状态检查的脚本。
