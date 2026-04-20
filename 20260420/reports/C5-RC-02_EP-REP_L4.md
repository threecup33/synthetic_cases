# 主备复制延迟飙升：WAL激增与网络丢包的叠加效应

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C5-RC-02_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | C5-RC-02 — 主备同步数据量突增 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `hot_standby`
  - `max_wal_senders` = `8`
  - `autovacuum` = `off`
  - `checkpoint_timeout` = `5min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C5-RC-02 | RC | 主备同步数据量突增 | root_cause |
| B1-RC-03 | RC | autovacuum被禁用或配置不当 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-021 | OB | checkpoint频率异常高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-032 | OB | 网络带宽使用率接近上限 | intermediate |
| OB-033 | OB | 网络设备丢包率上升 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **B1-RC-03** → **OB-007**: 由于autovacuum进程被禁用，大量UPDATE/DELETE操作产生的死元组无法被及时清理，导致表上的死元组比例持续上升。
- **OB-007** → **OB-021**: 高死元组比例导致表文件膨胀，每次checkpoint需要刷脏的数据量增大，为了在checkpoint_timeout内完成，数据库被迫提高checkpoint频率。
- **OB-021** → **OB-025**: checkpoint频率增加导致WAL日志中full page write记录增多，同时高死元组比例也使得后续的UPDATE操作需要修改更多数据页，两者共同导致WAL日志生成速率和总量异常增长。
- **C5-RC-02** → **OB-032**: 主库WAL日志量突增，导致主备同步需要传输的WAL数据量远超平时，占用了大量网络带宽。
- **OB-032** → **OB-033**: 网络带宽持续接近饱和，导致网络设备（交换机/网卡）缓冲区溢出，进而引发数据包丢失，丢包率上升。
- **OB-033** → **OB-035**: 网络丢包导致主库WAL sender进程发送给备库WAL receiver进程的TCP数据包丢失，TCP重传失败或超时，最终导致WAL sender进程连接断开。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断。虽然进程会尝试重连，但在高丢包环境下重连困难或成功后传输效率极低，导致备库接收和回放WAL的进度严重落后于主库，复制延迟持续升高。
- **OB-025** → **C5-RC-02**: WAL日志量异常增长是导致主备同步数据量突增的直接原因。

## 误导假设

### 假设 1: C5-RC-01 — 大量数据复制/迁移占用带宽

- 支持该假设的 OB: OB-032
- 排除证据: 使用 `gsql -d postgres -c "SELECT pid, application_name, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_replication;"` 确认只有主备复制这一个WAL sender进程。使用 `netstat -anp | grep gaussdb | grep ESTABLISHED` 和 `ps aux | grep gaussdb` 检查，未发现gs_basebackup、gs_dump或其他数据迁移工具进程在运行。业务方也确认当时没有进行批量数据迁移操作。

### 假设 2: C5-RC-03 — 业务查询返回超大结果集

- 支持该假设的 OB: OB-032, OB-004
- 排除证据: 通过 `gsql -d postgres -c "SELECT query, state, client_addr FROM pg_stat_activity WHERE state = 'active' AND backend_type = 'client backend';"` 检查活跃会话，未发现执行 `SELECT * FROM large_table` 这类返回大量数据的查询。同时，监控显示应用服务器与数据库之间的网络流量正常，而主备节点间的网络流量异常高，说明带宽占用主要发生在主备同步链路上，而非业务查询链路。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主备集群间复制延迟持续升高，已超过30分钟，且延迟曲线呈上升趋势。告警级别为严重。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查复制状态和网络基础状态。

**观察到的现象**: OB-034, OB-032

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, state, sent_location, write_location, flush_location, replay_location, sync_state FROM pg_stat_replication;"
```

```sql
ping -c 10 standby_ip
```

```sql
sar -n DEV 1 5
```

**关键发现**: 1. 主备复制状态显示 `state` 在 `streaming` 和 `catchup` 间频繁切换，`sent_lsn` 与 `replay_lsn` 差距巨大且持续扩大。2. 主备间网络基础延迟正常（<1ms），但 `sar` 显示主备间网卡（eth0）的 `rxkB/s` 和 `txkB/s` 均接近千兆网卡上限（约115MB/s），利用率超过95%。

**考虑的假设**: C5-RC-01, C5-RC-03
**排除的假设**: C5-RC-01 (无数据迁移进程), C5-RC-03 (无返回大结果集的业务查询)

### 排查过程 [T+20m]

排除常见带宽占用原因后，深入分析WAL生成和网络质量。检查WAL目录、数据库内部统计和网络丢包情况。

**观察到的现象**: OB-025, OB-021, OB-007, OB-033

**执行的命令**:

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, buffers_checkpoint, buffers_clean FROM pg_stat_bgwriter;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, n_live_tup, n_dead_tup, round(n_dead_tup::float/(n_live_tup+n_dead_tup),3) as dead_ratio FROM pg_stat_user_tables WHERE n_live_tup > 10000 ORDER BY dead_ratio DESC LIMIT 5;"
```

```sql
ifconfig eth0 | grep -E '(dropped|errors)'
```

```sql
mtr --report -c 10 standby_ip
```

**关键发现**: 1. WAL目录大小异常，达到200GB，远超平时水平。2. `checkpoints_req`（请求的检查点）数量近期急剧增加。3. 核心业务表的死元组比例高达45%。4. 主库网卡有大量发送丢包（`tx dropped`）。5. `mtr` 报告显示主备路径上有约2%的丢包率。

**考虑的假设**: B1-RC-03, C5-RC-04
**排除的假设**: C5-RC-04 (网络设备配置近期未变更，且其他业务网络正常)

### 根因确认 [T+35m]

将死元组、WAL增长、网络丢包和复制延迟关联起来，并检查autovacuum配置，确认根本原因链。

**执行的命令**:

```sql
gsql -d postgres -c "SHOW autovacuum;"
```

```sql
gsql -d postgres -c "SELECT count(*) FROM pg_stat_activity WHERE backend_type = 'autovacuum worker';"
```

```sql
tail -n 50 /gaussdb/data/db1/pg_log/postgresql-*.log | grep -i 'sender'
```

**关键发现**: 1. `autovacuum` 参数被设置为 `off`。2. `pg_stat_activity` 中无autovacuum工作进程。3. 数据库日志中频繁出现 `WAL sender process (PID XXXX) was terminated by signal: Broken pipe` 和 `could not receive data from client: Connection reset by peer` 错误。

**确认根因**: B1-RC-03, C5-RC-02
**证据**: 根本原因链确认：`autovacuum=off` (B1-RC-03) → 死元比例超高 (OB-007) → checkpoint频繁 (OB-021) → WAL量激增 (OB-025) → 主备同步数据量突增 (C5-RC-02) → 网络带宽打满 (OB-032) → 网络丢包 (OB-033) → WAL sender频繁断开 (OB-035) → 主备复制延迟持续升高 (OB-034)。两个根因（B1-RC-03和C5-RC-02）汇聚导致最终表象。

### 修复措施

采取临时和长期措施解决当前故障并防止复发。

**修复操作**:

- 1. 【临时】在业务低峰期，手动对死元组比例最高的表执行 `VACUUM ANALYZE <table_name>;`，快速减少死元组。
- 2. 【临时】联系网络团队，检查并修复主备间网络链路的丢包问题（更换故障网线/光模块）。
- 3. 【长期】修改数据库参数：`gs_guc reload -D /gaussdb/data/db1 -c "autovacuum=on" -c "autovacuum_max_workers=5" -c "autovacuum_vacuum_cost_limit=2000"`，并设置合理的 `autovacuum_vacuum_scale_factor`。
- 4. 【长期】将主备网络链路升级为万兆，并部署网络质量监控。
