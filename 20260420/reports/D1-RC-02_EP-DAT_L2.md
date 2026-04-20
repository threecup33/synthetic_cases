# 读写分离路由指向高延迟备库引发数据一致性告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-02_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-02 — 读写分离路由错误读到高延迟备库 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(node1, node2)`
  - `wal_receiver_timeout` = `60s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-02 | RC | 读写分离路由错误读到高延迟备库 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-02** → **OB-034**: 读写分离中间件（如ShardingSphere、应用自研路由）或数据库代理（如GaussDB的CN节点）配置了不健康或高延迟的备库作为读节点。由于备库复制延迟高，其数据版本落后于主库，导致应用通过读路由查询到的数据是过时的旧版本。
- **OB-034** → **OB-004**: 应用业务逻辑依赖数据的强一致性（例如先写后读）。当读写分离路由将读请求错误地导向高延迟备库时，应用读取到的仍是旧数据，可能触发业务层的重试或复杂补偿逻辑，导致查询响应时间异常升高，甚至表现为业务操作卡顿。
- **OB-004** → **OB-048**: 运维或监控系统定期执行数据一致性校验（如使用gs_check或自定义脚本对比主备数据）。当脚本从主库读取基准数据，然后从被错误路由的高延迟备库读取对比数据时，由于备库数据版本落后，计算出的checksum值与主库不一致，从而触发‘数据页checksum校验失败’的告警（这里的checksum是逻辑校验和，而非物理页损坏）。

## 诊断过程

### 告警触发 [T+0m]

夜间巡检脚本告警，显示在备库 `node2` 上执行的数据一致性校验失败，报告‘数据页checksum校验失败’。告警信息包含具体的表名和块ID。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA 首先怀疑是物理数据损坏。登录告警的备库 `node2`，使用 gsql 连接后，尝试直接查询告警中提到的数据块，查询成功且未报错。检查系统日志 `pg_log/` 目录，未发现关于页面损坏或 I/O 错误的记录。使用 `gs_check -i CheckDataConsistency` 工具在 `node2` 本地运行，也未发现异常。这排除了物理损坏的可能性。

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM 告警表名 WHERE ctid='(告警块ID,1)'"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i 'error\|fail\|corrupt'
```

```sql
gs_check -i CheckDataConsistency -U omm
```

**关键发现**: 直接查询数据块正常，系统日志无物理错误，gs_check 本地校验通过。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）、D2-RC-04（存储层静默错误）：因为直接查询数据块成功，且无相关错误日志。

### 根因确认 [T+25m]

重新审视校验脚本逻辑。发现该脚本从负载均衡器VIP（指向主库）获取‘基准数据’，然后分别连接两个备库的独立IP进行数据对比。检查主备复制状态，发现备库 `node2` 的 `replay_lsn` 严重落后。同时，查看应用监控，发现部分只读业务查询响应时间（P99）在告警时段内显著上升。核查应用配置，发现其读写分离配置中，读数据源列表包含了 `node2` 的IP，且未设置延迟检测或权重。

**确认根因**: D1-RC-02
**证据**: 1. 在主库查询：`SELECT pid, application_name, client_addr, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;` 显示 `node2` 的 `replay_lsn` 落后主库 `sent_lsn` 超过 1GB。2. 在 `node2` 上查询：`SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;` 显示延迟超过 5 分钟。3. 应用配置文件中明确将高延迟的 `node2` IP 配置为读节点。校验脚本从主库取基准，从 `node2` 取对比数据，因 `node2` 数据旧，导致 checksum 不一致。

### 修复措施

1. 立即从应用读写分离配置中移除高延迟备库 `node2` 的IP。2. 排查导致 `node2` 高延迟的原因（发现是磁盘IO瓶颈，有大量临时文件写入），进行优化。3. 在读写分离中间件或应用连接池配置中增加备库健康检查机制，自动屏蔽复制延迟超过阈值（如30秒）的备库。4. 优化一致性校验脚本，改为从当前主库获取备库的连接信息（或通过系统视图判断同步状态），确保只与健康备库进行对比。

**修复操作**:

- 更新应用配置文件，移除 node2 的读数据源。
- 在备库 node2 上分析 IO 问题：检查 `dbe_perf.session_stat_activity` 和 `pg_stat_statements` 找到产生大量临时文件的慢SQL并优化。
- 配置中间件健康检查：`SELECT CASE WHEN pg_last_xact_replay_timestamp() IS NULL THEN 0 ELSE EXTRACT(EPOCH FROM now() - pg_last_xact_replay_timestamp()) END AS lag;` 并设置屏蔽阈值。
