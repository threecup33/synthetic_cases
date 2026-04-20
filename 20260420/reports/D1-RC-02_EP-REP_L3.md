# 读写分离路由至延迟备库导致业务查询响应慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_commit` = `on`
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | surface |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件（如ShardingSphere）或应用连接池配置了读负载均衡，将读请求路由到备库。由于备库存在性能瓶颈，WAL回放和应用速度慢于主库的WAL生成速度，导致复制延迟持续升高。
- **OB-034** → **OB-004**: 应用查询被路由到延迟较高的备库，查询需要等待备库回放到足够新的WAL位置才能返回最新（或相对新）的数据，导致查询响应时间变长。
- **OB-004** → **OB-005**: 部分对数据实时性要求高的查询（如刚写入后的查询），在延迟很高的备库上执行时，会长时间等待回放进程追上所需的数据版本，在应用端表现为语句长时间处于running状态，没有进展。
- **OB-031** → **OB-034**: 备库所在节点的存储I/O性能下降（如磁盘故障、高并发I/O竞争），导致WAL日志的读取和回放速度变慢，无法及时追上主库发送的WAL日志，复制延迟持续升高。
- **OB-002** → **OB-031**: 备库上执行的一个复杂报表查询（由读路由引入）因work_mem不足，在磁盘上生成了大量临时文件进行排序和Hash操作。这些密集的I/O操作挤占了存储带宽，导致存储读写延迟整体突增，影响了包括WAL回放在内的所有I/O操作。

## 误导假设

### 假设 1: D1-RC-01 — 主备切换旧主未完全停止（脑裂）

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: 通过gs_ctl query命令确认集群当前只有一个主节点（Primary），且通过cm_ctl query -Cv确认集群状态正常，无脑裂告警。同时，在主库上执行`select pg_current_xlog_location()`和在备库上执行`select pg_last_xlog_replay_location()`，确认备库的replay LSN落后于主库的sent LSN，但两者属于同一条WAL流，排除了存在两个可写主库（脑裂）的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警：主备复制延迟持续超过5分钟，且延迟量（sent_lsn - replay_lsn）仍在增长。同时，业务侧反馈部分查询响应时间变慢，偶有查询卡住。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先登录数据库集群，检查复制状态和集群健康度。

**观察到的现象**: OB-034, OB-004, OB-005

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "select pid, state, sent_location, write_location, flush_location, replay_location from pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -c "select pg_current_xlog_location();"
```

```sql
gsql -d postgres -h standby_ip -p 26000 -c "select pg_last_xlog_receive_location(), pg_last_xlog_replay_location();"
```

```sql
cm_ctl query -Cv
```

```sql
gsql -d postgres -p 26000 -c "select datid, pid, usename, application_name, client_addr, state, query from pg_stat_activity where state='active' order by query_start;"
```

**关键发现**: 确认主备复制链路正常，WAL sender进程状态为streaming，但replay_location明显落后于sent_location，延迟约500MB。集群状态显示为Normal，主备角色清晰。活跃会话中发现部分来自应用服务器的查询在备库上执行时间很长。

**考虑的假设**: D1-RC-01, D1-RC-02, E1-RC-02
**排除的假设**: D1-RC-01 (脑裂) - 通过cm_ctl和WAL位置查询排除，集群状态正常，无多主。

### 根因确认 [T+45m]

深入分析备库性能瓶颈和查询路由来源。

**确认根因**: D1-RC-02
**证据**: 1. 检查应用配置：与应用团队确认，其使用的ShardingSphere读写分离配置中，负载均衡策略为‘随机’，且未设置‘读库禁用’或延迟探测。
2. 分析备库性能：在备库上执行`iostat -x 1`发现磁盘util持续100%，await很高。检查备库当前活动，发现一个来自应用IP的复杂分析查询正在执行，且通过`dbe_perf.session_memory`和`dbe_perf.session_stat_activity`视图看到该查询生成了大量temp files。
3. 关联性验证：临时终止该复杂查询后，备库磁盘I/O等待立即下降，随后复制延迟开始稳步减少。同时，业务反馈卡住的查询恢复。这证实了读写分离路由将高负载查询引向了备库，而备库因此产生的I/O瓶颈（由临时文件导致）进一步加剧了复制延迟，形成了一个恶性循环：延迟高 -> 读到旧数据/查询慢 -> 可能触发更重查询 -> 备库更慢 -> 延迟更高。

### 修复措施

修复措施

**修复操作**:

- 短期：在ShardingSphere配置中，为受影响的业务数据源添加`slaveThreshold=1000`（单位毫秒）配置，自动屏蔽延迟过高的备库，将读请求强制路由至主库。
- 中期：优化引发备库I/O瓶颈的复杂查询，增加合适的索引，调整GUC参数如`work_mem`，避免在备库上产生大量临时文件。
- 长期：评估并引入具备更智能路由（如基于延迟感知）的中间件，或考虑使用物理复制+逻辑解码将报表查询引流至专属分析节点，避免影响线上业务复制链。
