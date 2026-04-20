# 物理备份因数据页checksum校验失败而中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `data_checksums` = `on`
  - `wal_level` = `hot_standby`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-01** → **OB-048**: 存储介质（如SSD/HDD）出现物理坏块或静默错误，导致存储在特定数据页上的数据发生位翻转或损坏。当数据库进程读取该数据页时，会计算其checksum并与存储的checksum值进行比对，因数据已损坏，校验失败。
- **OB-048** → **OB-050**: gs_basebackup等备份工具在读取数据文件进行物理备份时，会逐页读取并验证数据页的checksum。当遇到checksum校验失败的损坏页时，备份进程会立即终止并返回非0的错误退出码，以防止备份出包含损坏数据的备份集。

## 诊断过程

### 告警触发 [T+0m]

夜间例行物理备份任务失败告警。监控系统显示，使用gs_basebackup工具对主库进行全量备份的脚本执行失败，进程退出码为1。备份日志文件仅显示“ERROR: could not read block 12345 of relation 1663/16384/24576: read only 0 of 8192 bytes”，随后进程终止。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

DBA登录主库节点，首先检查备份目标路径空间和权限，均正常。尝试手动执行备份命令复现问题。同时，检查数据库主进程日志（pg_log），寻找与备份失败时间点相关的错误信息。

**观察到的现象**: OB-048

**执行的命令**:

```sql
df -h /backup
```

```sql
ls -la /backup
```

```sql
gs_basebackup -D /backup/test_recovery -h 127.0.0.1 -p 5432 -U backup_user -W
```

```sql
grep -A 5 -B 5 '12345' /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d)*.log
```

**关键发现**: 手动执行gs_basebackup命令同样失败，错误信息与告警一致。在数据库日志中，发现了一条更详细的错误记录：“PANIC: invalid page in block 12345 of relation base/16384/24576”。这表明数据库在尝试读取该数据块时触发了严重错误。数据库主进程并未崩溃，但该读取请求失败。

**考虑的假设**: E2-RC-02, D2-RC-01
**排除的假设**: E2-RC-02 (备份期间长事务阻塞备份进程)：检查pg_stat_activity，未发现运行时间超过备份窗口的未提交事务。且错误信息是具体的I/O读取失败，而非锁等待超时，故排除。

### 根因确认 [T+30m]

根据日志中的“invalid page”和checksum校验失败的特征，怀疑是存储层数据损坏。为了定位具体对象并确认损坏范围，使用gsql连接数据库，尝试通过pageinspect扩展（如果已安装）或直接查询pg_class来定位损坏页对应的表。同时，检查操作系统dmesg日志和磁盘SMART状态。

**确认根因**: D2-RC-01
**证据**: 1. 通过查询`SELECT pg_relation_filepath(oid), relname FROM pg_class WHERE oid = 24576;`，确认损坏页属于核心业务表`t_order`。
2. 执行`SELECT * FROM t_order WHERE ctid = '(12345, 1)';` 查询特定行时，会话报错“ERROR: invalid page in block 12345 of relation base/16384/24576”，确认该数据页无法被正常SQL访问。
3. 检查操作系统日志`dmesg | grep -i error`，发现多条关于`/dev/sdb`（数据库数据目录所在磁盘）的I/O错误记录：“blk_update_request: I/O error, dev sdb, sector xxxxx”。
4. 使用`smartctl -a /dev/sdb`检查磁盘，发现“Reallocated_Sector_Ct”和“Current_Pending_Sector”计数非零且持续增长，确认为磁盘硬件故障导致的物理坏块。

### 修复措施

由于是主备环境，且备库同步状态正常，采取从备库恢复损坏页并计划更换磁盘的方案。

**修复操作**:

- 1. 立即停止主库写入（通知应用或设置连接限制），防止坏块影响扩大。
- 2. 在备库上，使用`pg_checksums`工具（或通过创建只读实例）验证备库数据文件完整性，确认备库数据完好。
- 3. 执行主备切换（switchover），将备库提升为新主库提供服务。命令：`gs_ctl switchover -D /gaussdb/data/standby`。
- 4. 隔离原主库，对故障磁盘进行更换。
- 5. 使用新磁盘后，通过gs_basebackup从新主库重建原故障节点作为新备库，重新加入集群。
- 6. 对故障表`t_order`在新主库上执行`VACUUM FULL`或`REINDEX`以确保其物理结构完全健康。
- 7. 复盘并加强磁盘健康状态的监控告警。
