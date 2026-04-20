# 逻辑复制冲突致WAL积压，引发主库历史数据页Checksum告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-03_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D1-RC-03 — 逻辑复制冲突未正确处理 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `wal_level` = `logical`
  - `max_replication_slots` = `10`
  - `data_checksums` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-03 | RC | 逻辑复制冲突未正确处理 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-03** → **OB-038**: 逻辑复制订阅端（备库）在应用来自发布端（主库）的WAL变更时，遇到主键冲突或唯一约束冲突。由于冲突处理策略配置不当（如默认的‘error’），订阅端的apply worker进程报错并停止回放，导致逻辑复制槽中的WAL位置（confirmed_flush_lsn）不再向前推进，产生积压。
- **OB-038** → **OB-048**: 逻辑复制槽积压导致主库上对应的WAL文件无法被及时清理。当主库进行常规的VACUUM或CHECKPOINT操作，需要读取并验证之前已生成但尚未被所有复制槽消费的WAL所对应的旧数据页时，由于这些WAL文件在磁盘上存放时间过长，可能因存储介质的静默错误（Silent Data Corruption）或文件系统损坏，导致读取出的数据页内容与当初写入时计算出的checksum值不匹配，从而触发checksum校验失败告警。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统触发告警，显示主库（Primary）节点出现数据页checksum校验失败（OB-048）。告警信息包含具体的表OID和块号。同时，巡检脚本也报告了相同错误。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录主库，首先确认checksum功能已开启，并尝试读取报错的数据页以复现问题。随后检查系统日志（pg_log）寻找相关错误。发现除了checksum错误外，还有关于逻辑复制槽的警告。

**观察到的现象**: OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT name, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS slot_lag FROM pg_replication_slots WHERE name = 'sub_app_to_report';"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(ERROR|WARNING).*sub_app_to_report|checksum'
```

**关键发现**: 发现名为‘sub_app_to_report’的逻辑复制槽状态为active，但其confirmed_flush_lsn严重落后于当前WAL位置（pg_current_wal_lsn()），滞后超过100GB，确认存在逻辑复制槽积压（OB-038）。系统日志中在更早时间点有记录：‘ERROR: duplicate key value violates unique constraint "pk_report_table" on table "report_table"’ 和 ‘Logical replication apply worker for subscription "sub_app_to_report" has started’。

**考虑的假设**: D2-RC-04, D1-RC-03
**排除的假设**: D2-RC-04。假设是存储层静默错误直接导致数据页损坏。但检查发现报错的数据页所属的表正是逻辑复制冲突涉及的表，且错误发生在尝试读取较旧的WAL关联的数据页时，而非最新的数据块。同时，没有其他不相关的表报告checksum错误，降低了纯硬件故障的概率。

### 根因确认 [T+45m]

进一步排查逻辑复制冲突的根源。连接到逻辑订阅端（Standby），检查订阅状态和应用错误。

**确认根因**: D1-RC-03
**证据**: 在订阅端执行查询，确认apply worker因唯一键冲突而停止：`gsql -d reportdb -c "SELECT subname, pid, relid, received_lsn, last_msg_send_time, last_msg_receipt_time, latest_end_lsn, latest_end_time FROM pg_stat_subscription;"` 显示状态异常。查询订阅端`report_table`表，发现存在与主库冲突数据相同主键的记录（例如，因之前的手动数据修复导致）。冲突发生后，由于订阅端的逻辑复制冲突处理参数`gin.conflict_resolution`未配置或设置为‘error’，apply worker停止，导致复制槽积压。主库长期保留大量WAL文件，其中一份老旧WAL文件在磁盘上发生位翻转（静默错误），随后在主库进行一致性检查时被读取，触发checksum校验失败。

### 修复措施

解决逻辑复制冲突，清理积压，并修复损坏的数据页。

**修复操作**:

- 在订阅端，根据业务规则决定冲突数据的去留（例如，删除订阅端的冲突行）：`gsql -d reportdb -c "DELETE FROM report_table WHERE id = <conflict_id>;"`
- 在订阅端重启逻辑复制应用：`gsql -d reportdb -c "ALTER SUBSCRIPTION sub_app_to_report DISABLE; ALTER SUBSCRIPTION sub_app_to_report ENABLE;"`
- 监控主库pg_replication_slots视图，确认confirmed_flush_lsn开始向前推进，积压的WAL逐渐被清理。
- 对于主库上checksum失败的数据页，使用备份进行恢复，或如果影响不大且可接受数据丢失，使用`gsql -d postgres -c "SET allow_segment_datanode = on; SELECT pg_relation_filepath(<reloid>);"`找到文件后，使用`dd`或文件系统工具从其他健康副本恢复该特定数据块（需在维护窗口进行）。
- 评估并设置订阅端的逻辑复制冲突处理策略，例如`gin.conflict_resolution = 'skip'`或在订阅定义中使用`WITH (skip_conflict = true)`。
