# 数据迁移任务抢占带宽导致主备复制延迟升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-01_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | C5-RC-01 — 大量数据复制/迁移占用带宽 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `*`
  - `wal_sender_timeout` = `60s`
  - `max_wal_senders` = `10`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-01 | RC | 大量数据复制/迁移占用带宽 | root_cause |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C5-RC-01** → **OB-032**: 业务部门执行了跨数据中心的数据迁移任务，使用gs_dump/gs_restore工具，该任务持续产生大量TCP数据流，占用了主备节点间网络链路的绝大部分带宽。
- **OB-032** → **OB-034**: 主备同步（WAL sender/receiver）进程与数据迁移任务竞争网络带宽，导致WAL日志传输速率下降，备库replay_lsn追赶主库sent_lsn的速度变慢，复制延迟持续累积升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟持续升高，已超过设定的5分钟阈值。告警显示备库的replay_lsn与主库的sent_lsn差距不断扩大。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主库，首先检查复制状态和WAL发送进程。

**观察到的现象**: OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, sync_state, sync_priority FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_wal_lsn();"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE pid IN (SELECT pid FROM pg_stat_replication);"
```

```sql
top -b -n 1 | grep -E '(wal|sender|receiver)'
```

```sql
ss -tinp | grep -E ':(5432|5433)'
```

**关键发现**: pg_stat_replication显示备库状态为'streaming'，但replay_lsn落后sent_lsn约800MB且差距在缓慢增大。WAL sender进程状态正常，无错误日志。ss命令显示主库与备库IP间存在大量ESTABLISHED连接，且发送队列（Send-Q）有积压。

**考虑的假设**: E1-RC-02, E1-RC-03
**排除的假设**: E1-RC-02：备库I/O能力不足。检查备库磁盘I/O使用率（iostat）和CPU负载均正常，排除。, E1-RC-03：大事务致WAL日志量突增。检查主库pg_stat_activity和pg_current_wal_insert_lsn()变化速率，未发现异常大事务，WAL生成速率平稳，排除。

### 根因确认 [T+25m]

怀疑网络带宽成为瓶颈。进一步排查网络使用情况，并关联同时段其他运维操作。

**确认根因**: C5-RC-01
**证据**: 1. 使用iftop命令观察主备节点间网卡流量，发现eth0网卡出/入带宽持续稳定在950Mbps左右，接近1Gbps物理上限。2. 通过netstat -anp | grep ESTABLISHED | grep 备库IP，发现除了5432端口的WAL发送连接，还有多个到备库服务器其他端口（如22, 8000）的高流量连接。3. 与运维团队沟通确认，在告警发生前半小时，启动了从主库所在数据中心A到备库所在数据中心B的批量数据迁移任务，使用gs_dump导出后通过scp传输，该任务占用了跨数据中心专线的主要带宽。

### 修复措施

协调暂停或限速数据迁移任务，恢复主备同步带宽。

**修复操作**:

- 1. 立即联系业务部门，暂停正在进行的数据迁移scp任务。
- 2. 观察网络带宽使用率（iftop）迅速下降至200Mbps以下。
- 3. 监控显示主备复制延迟开始下降，并在15分钟后恢复正常（<10秒）。
- 4. 制定策略：后续大数据量迁移需安排在业务低峰期，并配置网络QoS策略，确保数据库复制流量拥有最低保障带宽。
