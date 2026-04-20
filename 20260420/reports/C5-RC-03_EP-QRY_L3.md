# 超大结果集查询挤占网络带宽导致集群查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-03_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C5-RC-03 — 业务查询返回超大结果集 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_sender_timeout` = `60s`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-03 | RC | 业务查询返回超大结果集 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-03** → **OB-032**: 业务应用执行了未带WHERE条件的SELECT * FROM large_table查询，数据库需要将数GB的结果集通过网络发送给客户端，瞬间占满了数据库节点与交换机之间的网络带宽。
- **OB-032** → **OB-033**: 网络接口带宽饱和导致数据包在队列中积压，超出交换机端口缓冲区容量，触发了尾部丢弃（Tail Drop），网络设备丢包率因此上升。
- **OB-033** → **OB-034**: 网络丢包导致主库发送给备库的WAL日志数据包丢失，TCP重传机制生效，严重降低了主备同步的有效带宽，备库回放进度落后，复制延迟持续升高。
- **OB-032** → **OB-005**: 网络带宽被超大结果集查询独占，导致其他并发查询（包括系统内部查询和用户业务查询）在发送结果数据时被阻塞在TCP发送缓冲区，在pg_stat_activity中显示为长时间running状态。
- **OB-005** → **OB-004**: 大量并发查询因网络发送阻塞而长时间处于running状态，无法完成，从应用端观察到的整体查询响应时间（包括等待网络资源的时间）异常升高，最终触发应用超时告警。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032, OB-034
- 排除证据: 通过gsql连接数据库，查询`dbe_perf.session_stat`和`pg_stat_activity`视图，未发现`gs_basebackup`、`COPY TO`或大量INSERT/UPDATE等数据迁移相关的后台进程或会话。同时检查`pg_stat_replication`，发现`sent_lsn`和`write_lsn`差距不大，但`flush_lsn`和`replay_lsn`落后严重，表明延迟主要发生在网络传输后的回放阶段，而非主库主动发送大量WAL数据。结合`iftop`或`nethogs`工具实时观察，发现占用带宽最高的进程PID对应的是一个普通的应用查询会话，而非备份或ETL进程。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心业务接口平均响应时间从正常的50ms飙升至5秒以上，大量请求超时。登录数据库监控平台，发现数据库Primary节点的QPS（每秒查询数）无明显变化，但平均查询响应时间图表出现尖峰。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录Primary节点，使用gsql检查当前活动会话和系统状态。初步怀疑是锁竞争或慢查询导致。

**观察到的现象**: OB-005, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

**关键发现**: `pg_stat_activity`显示有数十个会话状态为‘active’，但`query`字段显示其SQL本身并不复杂。`dbe_perf.wait_events`中未发现显著的锁等待事件。同时，备库监控显示复制延迟正在持续增长。

**考虑的假设**: B2-RC-01, C5-RC-01
**排除的假设**: B2-RC-01：检查`pg_locks`和`pg_stat_activity`的`wait_event_type`字段，未发现大量会话等待`Lock`类型事件，排除行锁阻塞。

### 排查过程 [T+15m]

DBA注意到备库延迟（OB-034）和主库查询堆积（OB-005）同时发生，怀疑是网络或带宽问题。开始检查系统层指标。

**观察到的现象**: OB-032, OB-033

**执行的命令**:

```sql
ssh primary_node "sar -n DEV 1 5"
```

```sql
ssh primary_node "ifconfig eth0 | grep 'dropped'"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

**关键发现**: `sar`命令显示主库网卡`eth0`的`rxkB/s`正常，但`txkB/s`（发送带宽）持续接近千兆网卡上限（约117MB/s）。`ifconfig`显示`eth0`的`dropped`包计数在快速增加。`pg_stat_replication`显示备库的`replay_lsn`严重落后于`sent_lsn`。一个应用IP发起的查询会话，其发送数据量异常巨大。

**考虑的假设**: C5-RC-01, C5-RC-02
**排除的假设**: C5-RC-01：排查过程见上方`red_herrings`中的`refutation_evidence`。

### 根因确认 [T+25m]

定位到占用高带宽的特定会话PID后，DBA进一步分析该会话正在执行的查询。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT query FROM pg_stat_activity WHERE pid = <高带宽会话PID>;"
```

**确认根因**: C5-RC-03
**证据**: 该会话执行的SQL为 `SELECT * FROM user_behavior_log WHERE create_date > '2023-01-01';`。`user_behavior_log`表是一个未分区的大表，数据量约5亿行，占用存储800GB。该查询没有有效的WHERE条件过滤（日期条件范围过大），且未使用分页（LIMIT），导致数据库需要准备并发送整个结果集（预计超过600GB数据）。这正是导致网络带宽瞬间打满、进而引发连锁反应的根源。

### 修复措施

立即终止问题会话以释放网络带宽，并与开发团队沟通优化查询逻辑。

**修复操作**:

- 使用 `SELECT pg_terminate_backend(<高带宽会话PID>);` 终止问题查询。
- 建议应用方为该查询增加有效的分页（LIMIT/OFFSET）或更精确的过滤条件，并考虑对`user_behavior_log`表进行时间分区。
- 短期监控网络带宽使用情况，确认集群响应时间与复制延迟恢复正常。
