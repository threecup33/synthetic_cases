# XID接近回卷触发集群只读，导致备份进程因checksum错误失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `autovacuum` = `on`
  - `vacuum_freeze_table_age` = `150000000`
  - `autovacuum_freeze_max_age` = `2000000000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于长期未执行VACUUM FREEZE，数据库中最老事务的XID年龄持续增长，超过了告警阈值（默认2亿），系统开始发出警告。
- **OB-049** → **OB-041**: 当XID年龄超过安全阈值（默认20亿）时，为防止事务ID回卷导致数据损坏，数据库会强制进入只读模式，拒绝所有写操作，集群从应用视角进入不可用状态。
- **OB-041** → **OB-042**: 集群进入只读模式后，任何尝试执行写操作（包括DDL、DML）的客户端连接都会被拒绝，返回错误信息，导致应用端连接失败。
- **OB-041** → **OB-048**: 在XID wraparound的紧急模式下，系统内部为保护数据完整性而进行的强制操作（如紧急VACUUM）或数据页的异常状态，可能触发数据页checksum校验失败，作为内部错误被记录。
- **OB-048** → **OB-050**: gs_basebackup备份进程在读取数据文件时，遇到checksum校验失败的页面，出于数据安全考虑，备份进程会立即中止并返回非0的退出码，导致备份任务失败。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-048
- 排除证据: DBA检查了系统日志（`/var/log/messages`）和磁盘SMART状态，未发现硬件I/O错误或坏道告警。同时，使用`gs_check -i CheckDataIntegrity`命令对数据库进行一致性检查，发现仅个别页面checksum失败，且这些页面与系统表相关，并非用户数据表，不符合硬件故障导致的随机、大面积损坏特征。进一步检查发现，这些失败页面均出现在`pg_database`等系统目录表上，与XID wraparound紧急处理时系统表的异常状态更为吻合。

## 诊断过程

### 告警触发 [T+0m]

凌晨定时备份任务失败告警。监控系统显示，使用`gs_basebackup`对主库进行的物理备份作业异常退出，退出码为1。备份日志显示进程在备份过程中报错中止。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

DBA登录主库节点，首先检查备份目标路径空间和网络连通性，均正常。尝试手动执行备份命令复现问题。同时检查数据库集群状态。

**观察到的现象**: OB-050, OB-041

**执行的命令**:

```sql
df -h /backup
```

```sql
gs_basebackup -D /tmp/test_backup -h 127.0.0.1 -p 26000
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 备份目标路径空间充足（`/backup`使用率65%）。手动执行`gs_basebackup`命令同样失败，错误信息包含`"page verification failed, calculated checksum"`。集群状态查询显示主备复制正常，但CM（Cluster Manager）日志中有数据库进入`"read-only mode"`的记录。

**考虑的假设**: D2-RC-01, D2-RC-03
**排除的假设**: D2-RC-01：初步怀疑是数据页损坏导致备份读取失败。但检查系统硬件日志和磁盘状态后，未发现异常。

### 根因确认 [T+25m]

DBA连接到数据库，检查系统状态和关键指标。发现数据库处于只读模式，无法执行任何写操作。进一步查询事务年龄。

**确认根因**: D2-RC-03
**证据**: 使用gsql连接数据库，执行`SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;`，发现`template1`库的`age`值已超过20亿（`2147483647`）。同时，查询`dbe_perf.global_transaction`视图确认无异常长事务。检查`pg_log`日志，发现大量`"database is not accepting commands to avoid wraparound data loss"`和`"emergency mode"`相关日志。确认是XID年龄超过`autovacuum_freeze_max_age`，系统为防止回卷自动进入只读紧急模式。在此模式下，系统内部活动可能导致了系统表页面的异常，触发了checksum校验失败，进而使备份工具报错退出。

### 修复措施

根据openGauss官方手册，在单机模式下处理XID回卷紧急状态。由于集群已进入只读模式，需在维护窗口操作。

**修复操作**:

- 1. 申请维护窗口，通知业务停服。
- 2. 使用`gs_ctl`以单用户模式（`-m immediate`）启动主库。
- 3. 在单用户模式下，对年龄最大的数据库执行`VACUUM FREEZE;`。
- 4. 完成后，正常重启数据库集群。
- 5. 验证数据库恢复读写，并立即执行一次成功的`gs_basebackup`备份。
- 6. 复盘并调整`autovacuum_freeze_max_age`为更保守的值（如18亿），并加强对该指标的监控告警。
