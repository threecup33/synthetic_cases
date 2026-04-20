# 逻辑复制冲突阻塞回放导致主库查询性能劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-05 — 逻辑复制冲突未处理阻塞回放 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `hot_standby` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-05 | RC | 逻辑复制冲突未处理阻塞回放 | root_cause |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-05** → **OB-038**: 备库在应用逻辑复制流时，遇到主库已删除但备库仍尝试更新的数据行，导致复制冲突。备库的apply进程因冲突而暂停，无法消费WAL日志，使得逻辑复制槽中的LSN位置长期不推进，WAL日志在发送端持续堆积，形成积压。
- **OB-038** → **OB-004**: 逻辑复制槽积压导致主库必须保留大量未应用的WAL日志文件，占用了大量磁盘空间和内存资源。同时，主库需要持续向备库发送WAL数据，但备库无法确认接收，增加了主库的网络和I/O负载。这些额外的资源消耗和后台进程的等待，影响了主库处理正常业务查询的能力，导致查询响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心业务的数据库查询平均响应时间从平时的50ms左右飙升至2秒以上，部分前端页面加载超时，用户投诉激增。DBA通过监控大盘确认，主库节点CPU和内存使用率正常，但查询延迟指标异常。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，检查是否有慢查询或锁等待。使用gsql连接数据库，查询dbe_perf.session_stat视图，发现大量业务查询处于‘active’状态，但等待事件并非锁等待，而是‘ClientRead’。检查系统负载（load average）和磁盘I/O（iostat），均处于正常范围。初步排除CPU、内存、I/O瓶颈和锁竞争问题。随后检查复制状态，发现备库的复制延迟（replay_lag）指标异常高且持续增长。

**观察到的现象**: OB-038

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datid, pid, usename, application_name, state, query FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS retained_wal, pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn) AS pending_wal FROM pg_replication_slots;"
```

```sql
gsql -h <standby_ip> -d postgres -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn(), pg_wal_lsn_diff(pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn()) AS replay_lag;"
```

**关键发现**: 1. 主库活动会话中业务查询状态正常，无典型锁等待。2. 主库上名为‘sub_app_to_report’的逻辑复制槽，其pending_wal（积压的WAL量）高达数百GB，且持续增长。3. 备库的replay_lag（回放延迟）与主库复制槽的pending_wal数值接近，且备库的pg_last_wal_replay_lsn长时间未变化。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-01（网络带宽不足）：主备间网络监控显示带宽使用率不足30%，延迟正常。, E1-RC-02（备库I/O能力不足）：检查备库磁盘iostat，utilization和await均很低，排除I/O瓶颈。, E1-RC-03（大事务致WAL突增）：查询主库近期无长时间运行的大事务，WAL生成速率平稳。

### 根因确认 [T+25m]

怀疑逻辑复制槽积压是由于备库回放进程卡住。登录备库，检查其日志（pg_log）。

**确认根因**: E1-RC-05
**证据**: 在备库的日志文件（/var/log/gaussdb/pg_log/postgresql-2024-xx-xx_xxxxxx.log）中，发现持续打印的ERROR日志：'ERROR: duplicate key value violates unique constraint "pk_report_table"' 和 'CONTEXT: logical replication apply worker for subscription "sub_app_to_report"'。这表明逻辑复制订阅在应用数据时，遇到了唯一键冲突（例如，主库对某行执行了UPDATE，但备库在更早的WAL中已经插入了相同主键的行，导致备库应用UPDATE时冲突）。此冲突导致备库的apply worker进程停止工作，不再消费WAL，进而导致主库逻辑复制槽积压（OB-038），最终资源消耗影响到主库查询性能（OB-004）。

### 修复措施

解决逻辑复制冲突，恢复备库回放，释放主库资源。

**修复操作**:

- 1. 在备库上，使用gsql连接，执行：`SELECT pg_replication_origin_advance('sub_app_to_report', pg_current_wal_lsn());` 跳过当前冲突的WAL位置。（注：此操作可能导致备库数据与主库不一致，需业务评估）。
- 2. 重启备库的逻辑复制apply worker：`ALTER SUBSCRIPTION sub_app_to_report DISABLE; ALTER SUBSCRIPTION sub_app_to_report ENABLE;`
- 3. 观察主库复制槽的pending_wal开始下降，备库的replay_lag逐渐减少。
- 4. 主库查询响应时间在数分钟后逐渐恢复正常。
- 5. 后续与开发团队制定规范，避免在逻辑复制表上产生此类冲突的操作序列，或配置逻辑复制冲突处理策略（如修改订阅的`conflict_resolution`参数）。
