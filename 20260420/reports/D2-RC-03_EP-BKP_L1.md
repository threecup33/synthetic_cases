# GaussDB主库因XID wraparound进入只读保护导致物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-03_EP-BKP_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-03 — XID wraparound未及时处理 |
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
  - `autovacuum` = `on`
  - `autovacuum_freeze_max_age` = `2000000000`
  - `vacuum_freeze_min_age` = `50000000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-03 | RC | XID wraparound未及时处理 | root_cause |
| OB-049 | OB | XID age接近wraparound危险阈值 | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-03** → **OB-049**: 由于未及时执行VACUUM FREEZE或开启autovacuum_freeze_max_age，数据库中的事务ID（XID）持续增长，导致最老事务的年龄（age）接近或超过20亿（2^31）的wraparound危险阈值。
- **OB-049** → **OB-050**: 当XID age接近wraparound阈值时，数据库为防止数据丢失，会强制进入只读模式以阻止新事务。此时，gs_basebackup等备份工具尝试获取备份所需的快照或读取数据时，会因数据库处于只读保护状态而失败，返回非0的退出码。

## 诊断过程

### 告警触发 [T+0m]

DBA收到备份系统告警，显示当日凌晨的GaussDB物理全量备份任务失败。备份日志显示gs_basebackup命令执行失败，返回退出码1。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录主库节点，首先检查备份目标路径空间和网络连通性，均正常。尝试手动执行备份命令复现问题，并检查数据库状态。

**观察到的现象**: OB-049

**执行的命令**:

```sql
df -h /backup
```

```sql
gs_basebackup -D /tmp/test_backup -h 127.0.0.1 -p 5432 -U backup_user
```

```sql
gsql -p 5432 -c "SELECT pg_is_in_recovery();"
```

```sql
gsql -p 5432 -c "SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY 2 DESC;"
```

**关键发现**: 手动执行gs_basebackup同样失败，报错信息包含'could not access status of transaction'或类似内容。数据库未处于恢复模式。查询发现，模板数据库template0的datfrozenxid年龄（age）已超过19.5亿，接近20亿的紧急阈值。

**考虑的假设**: E2-RC-02, E2-RC-03, D2-RC-03
**排除的假设**: E2-RC-02 (备份期间长事务阻塞备份进程): 检查pg_stat_activity未发现运行时间超过备份窗口的长事务。, E2-RC-03 (备份工具配置错误): 使用与之前成功备份相同的参数和账号手动执行也失败，排除配置错误。

### 根因确认 [T+25m]

进一步检查数据库的autovacuum运行情况和XID wraparound相关参数，确认根因。

**确认根因**: D2-RC-03
**证据**: 1. 查询`SELECT name, setting FROM pg_settings WHERE name LIKE '%freeze%';` 显示`autovacuum_freeze_max_age`设置为20亿（默认值）。2. 查询`SELECT schemaname, relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE n_dead_tup > 0 ORDER BY n_dead_tup DESC LIMIT 5;` 发现多个系统表（如pg_database, pg_authid）的last_autovacuum时间远早于当前时间，说明针对防止wraparound的autovacuum未及时触发或完成。3. 结合`age(datfrozenxid)`接近阈值和备份失败的现象，确认为XID age达到危险阈值，数据库进入保护性只读状态，导致任何需要创建快照的操作（包括备份）失败。

### 修复措施

紧急处理XID wraparound问题，恢复数据库可写状态后重新执行备份。

**修复操作**:

- 在业务低峰期，以单用户模式（-m immediate）启动数据库，绕过只读保护。
- 执行紧急VACUUM FREEZE操作：`VACUUM FREEZE;`（此操作会扫描所有数据库并冻结旧事务ID）。
- 操作完成后，正常重启数据库。
- 验证XID age：`SELECT datname, age(datfrozenxid) FROM pg_database;`，确认年龄已大幅降低。
- 重新执行失败的备份任务并成功。
- 长期措施：调整`autovacuum_freeze_max_age`为一个更保守的值（如15亿），并加强监控`max(age(datfrozenxid))`。
