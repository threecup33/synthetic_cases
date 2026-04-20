# 容灾倒换后数据页checksum失败，根因为备集群数据未追齐

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `scp %p standby_host:/gaussdb/archive/%f`
  - `synchronous_standby_names` = `"standby1"`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-03** → **OB-037**: 主集群与备集群之间的网络链路存在间歇性中断，导致主集群的归档进程（archiver）无法将WAL日志文件成功传输到备集群的归档目录，归档命令因网络超时而执行失败。
- **OB-037** → **OB-034**: 归档命令持续失败，导致备集群无法通过归档日志（archive log）的方式追赶主集群的WAL进度。备集群的WAL接收（receiver）进程只能依赖主集群的流复制（streaming replication），当网络波动导致流复制中断时，备集群的replay_lsn与主集群的sent_lsn差距会持续拉大，形成复制延迟。
- **OB-034** → **OB-048**: 在容灾倒换演练中，由于备集群数据严重落后于主集群，但倒换脚本未进行严格的数据一致性校验便强制将备集群提升为主。新主集群启动后，为了提供服务，会回放本地落后的WAL日志。在回放过程中，由于部分WAL日志段在之前的网络问题中已损坏或丢失，导致回放进程尝试应用损坏的WAL记录去更新数据页，从而触发了数据页的checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

DBA在执行年度容灾倒换演练。在通过脚本将备集群提升为主集群后，新主集群的数据库日志（pg_log）中频繁出现 "invalid page in block xxx of relation xxx/xxx/xxx" 和 "checksum verification failed" 错误。应用连接新主集群后，部分查询返回错误，业务出现中断。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先登录新主集群，检查数据库状态和错误日志的上下文。怀疑是存储硬件故障或内存错误导致的数据损坏。同时，检查原主集群的状态，确认其已完全停止。

**观察到的现象**: OB-048

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_database WHERE datname='myapp';"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log | grep -E '(checksum|invalid|corrupt)'
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 新主集群状态为Primary，但日志显示多个表的数据页校验失败。原主集群进程已停止。集群管理组件CM显示集群状态正常，但数据层面报错。

**考虑的假设**: A1-RC-03, A1-RC-04
**排除的假设**: A1-RC-03（存储介质硬件故障）：使用gs_checkos工具检查磁盘SMART状态，未发现硬件告警。同时，错误集中在特定表，而非全盘随机，不符合硬件故障特征。, A1-RC-04（DN数据文件损坏）：检查原主集群停止前的健康状态日志，未报告任何数据文件损坏或I/O错误。损坏似乎发生在倒换之后。

### 根因确认 [T+45m]

DBA将排查方向转向数据一致性问题。检查倒换前备集群的同步状态和归档日志。查询备集群历史监控和日志，发现关键线索。

**执行的命令**:

```sql
gsql -h old_standby -d postgres -c "SELECT pg_last_xlog_receive_location(), pg_last_xlog_replay_location(), pg_current_xlog_location();"
```

```sql
ssh old_standby 'grep -c failed /gaussdb/data/pg_log/postgresql-*.log | grep archive'
```

```sql
ssh old_standby 'ls -lh /gaussdb/archive/ | tail -5'
```

```sql
gsql -h old_standby -d postgres -c "SELECT * FROM dbe_perf.replication_stat;"
```

**确认根因**: A5-RC-03
**证据**: 1. 在备集群的历史监控快照中发现，在倒换前一周，其 `pg_last_xlog_replay_location()` 长期大幅落后于原主集群的 `pg_current_xlog_location()`，存在持续的OB-034（主备复制延迟持续升高）。2. 备集群的日志中大量存在 `archive command failed with exit code 1` 的记录（OB-037），原因是配置的 `archive_command` 使用scp，而主备间的网络防火墙规则曾临时阻断了相关端口，导致归档中断。3. 由于归档失败且流复制也不稳定，备集群实际上并未拥有完整的、连续的WAL日志序列。强制倒换后，数据库回放进程试图应用不完整/损坏的WAL日志，最终引发了数据页checksum错误（OB-048）。根本原因是备集群数据未追齐主集群（A5-RC-03）。

### 修复措施

立即中止演练，将业务切回原主集群。修复主备间网络策略，确保归档和流复制通道稳定。在备集群上，使用 `gs_basebackup` 从原主集群重新搭建一个全新的备库，并严格监控同步延迟，确保数据完全追齐后，再重新规划容灾倒换测试。

**修复操作**:

- 1. 启动原主集群，恢复业务。
- 2. 修复网络防火墙规则，确保主备间9280（流复制）、22（scp归档）端口畅通。
- 3. 在备节点停止旧实例，清空数据目录，使用 `gs_basebackup -h primary_host -D /gaussdb/data -p 5432 -U replica --progress` 重建备库。
- 4. 配置更健壮的归档命令（如增加重试机制），并部署归档失败监控告警。
- 5. 修改容灾倒换流程，强制增加数据一致性校验（如检查备库replay LSN是否与主库current LSN一致）步骤。
