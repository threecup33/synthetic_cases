# XID wraparound导致数据页损坏，备份任务失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-BKP_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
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
  - `autovacuum` = `off`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于autovacuum被禁用或配置不当，导致事务ID（XID）未被及时清理，数据库中最老的事务年龄持续增长，接近或超过20亿（2^31）的wraparound阈值。
- **OB-049** → **OB-048**: 当XID age接近wraparound阈值时，数据库为防止数据丢失，会强制进入只读模式并启动紧急autovacuum。在此过程中，对数据页的某些内部操作（如冻结元组）可能因极端情况或内部错误，导致数据页的checksum计算与存储内容不一致，从而在校验时失败。
- **OB-048** → **OB-050**: gs_basebackup等备份工具在读取数据文件时，会对每个数据页进行checksum校验。当遇到checksum校验失败的页面时，备份进程会因无法安全读取数据而报错退出，返回非0的退出码，导致备份任务失败。

## 诊断过程

### 告警触发 [T+0m]

夜间例行全量备份任务失败告警。运维平台显示，使用 `gs_basebackup` 对主库进行物理备份时，进程异常退出，返回码为1。备份日志文件 `gs_basebackup.log` 中仅记录到 'could not read from file' 的通用错误信息。

**观察到的现象**: OB-050

### 排查过程 [T+15m]

登录主库节点，首先检查备份目标路径空间和权限，均正常。尝试手动执行备份命令复现问题。同时检查数据库主进程日志 `postgresql-*.log`。

**观察到的现象**: OB-048

**执行的命令**:

```sql
gs_basebackup -D /backup/20241101 -h 127.0.0.1 -p 5432 -U backup_user -c fast
```

```sql
tail -n 100 /gaussdb/data/db1/pg_log/postgresql-2024-11-01_*.log
```

**关键发现**: 手动执行 `gs_basebackup` 同样失败，退出码为1。数据库日志中发现大量警告：'page verification failed, calculated checksum X but expected Y'，指向特定的数据文件（如 `base/16384/12345`）。这表明备份进程在读取数据页时遇到了checksum校验失败。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：检查存储SMART信息及操作系统dmesg日志，未发现磁盘硬件错误报告。D2-RC-04（存储层静默错误）：虽然现象符合，但通常静默错误是偶发的、零散的，而当前日志显示多个页面的checksum错误集中在少数几个表文件中，需要进一步排查数据库内部状态。

### 根因确认 [T+45m]

怀疑是数据库内部逻辑错误导致的数据不一致。检查数据库的事务年龄和autovacuum状态。

**确认根因**: D2-RC-03
**证据**: 执行SQL查询 `SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;`，发现多个数据库的 `age(datfrozenxid)` 值已超过19亿，非常接近wraparound危险阈值（20亿）。进一步查询 `SELECT name, setting FROM pg_settings WHERE name LIKE '%autovacuum%';`，发现 `autovacuum` 参数被设置为 `off`。结合之前发现的checksum错误集中在老表，推断由于长期禁用autovacuum，XID age达到危险阈值，数据库在内部强制处理wraparound风险的过程中，可能触发了某些极端情况，导致部分数据页的元组冻结或页面重构逻辑出错，最终表现为checksum不一致。备份工具读取到这些页面时因校验失败而中止。

### 修复措施

紧急处理XID wraparound风险，修复数据页，然后重新备份。

**修复操作**:

- 1. 在业务低峰期，以单用户模式（`gsql -p 5432 postgres -r -C "-c autovacuum=on -c maintenance_work_mem=2GB"`）连接数据库，对年龄最大的数据库执行 `VACUUM FREEZE;`，强制清理事务ID。
- 2. 对于checksum失败的具体表，在确认业务可接受后，使用 `gs_dump` 逻辑导出再导入的方式重建。
- 3. 永久修改 `postgresql.conf`，将 `autovacuum` 设置为 `on`，并合理配置 `autovacuum_vacuum_cost_delay`、`autovacuum_vacuum_scale_factor` 等参数。
- 4. 重新执行 `gs_basebackup` 备份任务，成功完成。
