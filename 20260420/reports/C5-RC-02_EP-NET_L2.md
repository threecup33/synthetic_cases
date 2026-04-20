# 批量数据清理引发主备同步流量激增导致网络饱和与查询延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-NET_L2` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-032 — 网络带宽使用率接近上限 |
| 入口组 | EP-NET |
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
  - `synchronous_standby_names` = `'*'`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | surface |

### 因果边

- **C5-RC-02** → **OB-034**: 主库执行了批量数据清理（DELETE FROM ... WHERE ...），产生了大量WAL日志。由于WAL日志量远超日常水平，主备同步所需的网络传输数据量激增，超过了日常基线，导致备库回放速度跟不上主库WAL发送速度，复制延迟开始持续升高。
- **OB-034** → **OB-004**: 应用配置了读写分离，部分只读查询被路由到备库。由于备库复制延迟持续升高，这些查询读取到的数据是几十分钟前的旧数据状态。对于依赖实时数据的业务逻辑，这导致查询结果不符合预期，应用层重试或等待，从用户视角看表现为查询响应时间异常升高。
- **OB-004** → **OB-032**: DBA在排查查询响应时间升高问题时，检查系统资源使用情况。通过操作系统命令（如 sar -n DEV 1）或监控平台，发现主备节点间网络接口（如 eth0）的发送/接收带宽持续达到物理上限（如1Gbps的95%以上），远高于业务正常时段水平，确认网络带宽使用率接近上限。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队反馈，多个业务系统的只读查询响应时间异常升高，部分页面加载超时。同时，网络监控平台触发告警，显示数据库主备节点间的网络带宽使用率持续超过95%的阈值。

**观察到的现象**: OB-004, OB-032

### 排查过程 [T+10m]

DBA首先登录备库，检查集群状态和慢查询。发现大量只读查询状态为‘active’，但执行时间远超历史正常值。检查主备复制状态，发现复制延迟非常大。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' AND application_name NOT LIKE '%WAL%' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_get_wal_senders();"
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. 备库上存在大量活跃的只读查询，执行时间从几分钟到十几分钟不等。2. `pg_stat_replication`视图显示`replay_lag`高达数十分钟（例如00:45:21.552）。3. `sar`命令显示主备间网卡`eth0`的`rxkB/s`和`txkB/s`持续在110000kB/s以上，接近1Gbps带宽极限。

**考虑的假设**: C5-RC-03, C5-RC-04
**排除的假设**: C5-RC-03（业务查询返回超大结果集）：检查备库上长时间运行的查询语句，均为带有WHERE条件的SELECT，返回结果集行数在几百到几千，并非超大结果集。且网络流量是持续高位，而非查询执行时瞬时高峰，不符合。, C5-RC-04（网络设备配置不当）：联系网络团队检查交换机端口，确认配置为1Gbps全双工，无错误计数，配置正常。问题出现时间与业务操作相关，非持续性问题，排除静态配置问题。

### 根因确认 [T+30m]

DBA登录主库，检查近期是否有产生大量WAL日志的操作。通过查询WAL发送进程状态和数据库对象大小变化，定位到问题根源。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT usename, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn(), pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn) AS unsent_bytes FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d mydb -c "SELECT schemaname, relname, n_dead_tup, last_autovacuum, last_autoanalyze FROM pg_stat_all_tables WHERE n_dead_tup > 10000 ORDER BY n_dead_tup DESC LIMIT 5;"
```

```sql
gsql -d mydb -c "SELECT query, calls, total_time, rows FROM dbe_perf.statement_history WHERE query LIKE '%DELETE%' AND start_time > now() - interval '1 hour' ORDER BY total_time DESC LIMIT 3;"
```

**确认根因**: C5-RC-02
**证据**: 在`dbe_perf.statement_history`中，发现约在告警开始前30分钟，有一条`DELETE FROM audit_log WHERE create_time < '2024-01-01';`语句执行完成，该表原有约5亿条记录，此操作删除了约4.8亿条记录。该操作产生了巨量的WAL日志。`pg_wal_lsn_diff`显示主库已产生但尚未被备库确认的WAL数据量（unsent_bytes）一度高达数百GB，这解释了主备间持续的高网络流量（OB-032）和不断增长的复制延迟（OB-034）。

### 修复措施

1. 短期：通知业务方影响范围，建议非紧急查询暂缓。监控网络流量和复制延迟，等待积压的WAL同步完成。2. 长期：优化数据清理策略，对于超大表的历史数据清理，建议使用分区表，通过`DROP PARTITION`方式替代全表`DELETE`，减少WAL生成。或在业务低峰期分批次执行`DELETE`，并设置合适的`commit batch size`。3. 评估并调整主备间网络带宽。

**修复操作**:

- 监控复制延迟直至恢复正常
- 与开发团队评审并制定了分区表改造和分批删除方案
