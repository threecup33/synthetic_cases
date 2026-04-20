# 主备延迟致WAL堆积引发磁盘I/O瓶颈与查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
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
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于备库所在节点的网络带宽被其他应用抢占，导致备库接收和回放WAL日志的速度远低于主库生成速度，主备之间的LSN差距持续拉大，复制延迟持续升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有尚未被所有备库接收和回放的WAL日志文件，以确保数据一致性。由于复制延迟持续升高，大量WAL日志文件无法被回收，导致pg_xlog（或pg_wal）目录大小异常增长。
- **OB-025** → **OB-024**: WAL日志目录位于数据盘上，其大小异常增长直接消耗了数据盘的存储空间，导致磁盘使用率快速上升并超过设定的告警阈值（如90%）。
- **OB-024** → **OB-028**: 磁盘空间即将耗尽时，文件系统进行元数据更新和空间分配的操作会变得异常缓慢，同时数据库进程在写入新数据或WAL日志时，I/O操作需要等待更长时间，导致磁盘I/O等待率（await）持续处于高位。
- **OB-028** → **OB-004**: 所有需要读写磁盘的查询（包括更新、插入、以及需要读取不在shared_buffers中的数据块的查询）都会受到高I/O等待的影响，执行时间显著增加，表现为查询响应时间异常升高。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: DBA检查了归档配置和日志：1) `gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"` 显示归档命令配置正确。2) 检查 `pg_log/` 目录下的数据库日志，未发现 `archive command failed` 或 `archive command failed with exit code` 等错误信息。3) 检查归档目标目录，发现最新的归档WAL文件时间戳与当前时间接近，表明归档进程近期仍在正常工作。因此排除归档进程阻塞的假设。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务接口响应时间（P99）从平时的200ms内飙升至5秒以上，部分前端页面加载超时。登录数据库节点，通过gsql执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先检查数据库活动状态和资源使用情况。

**观察到的现象**: OB-018, OB-024, OB-028

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, pid, usename, application_name, client_addr, state, query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

```sql
top -b -n 1 | head -20
```

```sql
df -h /data
```

```sql
iostat -x 1 5
```

**关键发现**: 1) pg_stat_activity显示大量查询处于‘active’状态，但查询本身并不复杂。2) CPU使用率正常（~40%）。3) 数据盘（/data）使用率达到95%。4) iostat显示磁盘await指标持续在200ms以上，util接近100%。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-06
**排除的假设**: C3-RC-01 (通过检查归档日志和配置排除，见red_herrings), C3-RC-03 (通过检查表空间增长速率排除：`SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname NOT IN ('pg_catalog', 'information_schema') ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 10;` 发现表大小在过去几小时无明显变化)

### 根因确认 [T+25m]

DBA将注意力转向WAL日志和复制状态，因为磁盘空间告警且I/O高，WAL目录是常见嫌疑点。

**确认根因**: C3-RC-06
**证据**: 1) `du -sh /data/gaussdb/data/pg_xlog` 显示该目录占用超过200GB，远超正常范围。2) 在主库执行 `gsql -d postgres -c "SELECT pg_current_xlog_location();"` 获取当前LSN。3) 在备库执行 `gsql -d postgres -c "SELECT pg_last_xlog_receive_location(), pg_last_xlog_replay_location();"`。计算后发现备库回放LSN严重落后。4) 进一步在主库查询详细复制状态：`gsql -d postgres -c "SELECT client_addr, application_name, state, sync_state, sent_location, write_location, flush_location, replay_location FROM pg_stat_replication;"`，确认replay_location与主库的sent_location差距巨大且持续扩大。5) 检查备库节点网络，发现其eth0网卡在故障时段RX带宽持续接近千兆上限，经排查是同一宿主机上其他虚拟机在进行大规模数据迁移。这导致备库接收WAL的网络带宽严重不足，复制延迟升高，主库WAL无法回收。

### 修复措施

解决网络带宽争抢问题，并临时清理空间以恢复服务。

**修复操作**:

- 协调基础设施团队，暂停备库节点所在宿主机上其他虚拟机的大规模数据迁移任务，释放网络带宽。
- 监控 `pg_stat_replication`，确认备库replay_location开始快速追赶，复制延迟下降。
- 观察到WAL目录（pg_xlog）空间开始自动回收后，磁盘使用率逐渐下降。
- 为预防未来类似问题，建议：a) 调整备库部署，确保其网络带宽独立或得到保障。b) 设置更精细的磁盘空间监控，对WAL目录单独设置阈值告警。c) 评估并适当调整 `wal_keep_segments` 参数（需权衡保留更多WAL以应对长延迟和磁盘空间的关系）。
