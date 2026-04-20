# 批量数据操作引发主备同步流量激增，导致业务查询响应变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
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
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`
  - `synchronous_commit` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C5-RC-02** → **OB-032**: 由于业务执行了批量数据清理和重建索引操作，生成了远超日常水平的WAL日志，主库WAL sender进程需要将这些WAL日志通过网络同步到备库，导致主备间网络流量激增，带宽使用率迅速接近物理上限。
- **OB-032** → **OB-004**: 主备同步占用了绝大部分网络带宽，导致应用客户端与数据库服务器之间的正常业务查询数据包（SQL请求和结果集）在网络队列中排队等待，网络延迟显著增加，最终表现为应用端感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

上午10:05，监控系统触发告警，多个核心业务应用的数据库查询平均响应时间从平时的50ms左右飙升至2秒以上，应用日志中出现大量超时错误。DBA通过gsql连接数据库执行简单查询，也感觉到明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查数据库内部状态，排除常见的性能问题。
1. 检查当前活动会话和锁等待情况。
2. 检查系统负载和关键性能指标。
3. 检查主备复制状态。

**观察到的现象**: OB-034, OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_database WHERE datname = '业务库名';"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
top -b -n 1 | head -20
```

```sql
sar -n DEV 1 3
```

**关键发现**: 1. pg_stat_activity中未发现明显的锁等待或异常长查询。
2. wait_events中未出现异常的I/O或锁等待事件。
3. 主备复制状态正常，但sent_lsn与flush_lsn的差距在缓慢增大，显示备库回放略有延迟(OB-034)。
4. 操作系统层面，CPU和内存使用率正常，但sar命令显示主备数据库服务器之间网卡(eth1)的接收/发送带宽利用率持续在95%以上(OB-032)。

**考虑的假设**: B1-RC-01, B3-RC-01, C5-RC-02
**排除的假设**: B1-RC-01：检查近期执行计划无突变，关键查询计划未改变。, B3-RC-01：未在pg_locks和pg_stat_activity中发现阻塞链。

### 根因确认 [T+15m]

DBA将注意力转向异常的网络带宽使用。进一步调查高网络流量的来源。通过检查WAL生成速率和近期操作日志，定位到流量激增的起始时间点。

**确认根因**: C5-RC-02
**证据**: 1. 查询WAL生成历史：`gsql -d postgres -c "SELECT pg_current_wal_lsn() - '0/0'::pg_lsn;` 并与10分钟前记录的值对比，计算出WAL生成速率异常高，达到约200MB/分钟，而平时仅为10MB/分钟。
2. 检查操作日志：发现约在告警前30分钟（09:35），运维人员曾在业务库执行了`TRUNCATE large_table;`和`CREATE INDEX CONCURRENTLY ...`操作，该表数据量约50GB。这些操作产生了海量的WAL日志。
3. 网络流量与WAL生成时间点吻合：sar历史数据显示，eth1网卡带宽利用率从09:40开始持续攀升至饱和。
结论：批量DDL操作导致主库WAL日志量暴增，主备同步需要传输这些WAL，瞬间占满主备间千兆网络带宽，进而挤压了业务查询的网络通道，导致查询响应时间升高。

### 修复措施

临时缓解与长期优化。

**修复操作**:

- 1. 【临时缓解】联系业务方，确认后暂时停止非紧急的批量数据操作任务。
- 2. 【临时缓解】在业务低峰期，考虑临时调整`wal_sender_timeout`或流复制参数，但需评估数据一致性风险。
- 3. 【长期优化】规划升级主备间网络链路至万兆。
- 4. 【流程优化】制定规范，要求大型数据操作必须在业务绝对低峰期进行，并提前评估WAL生成量及对网络的影响。
