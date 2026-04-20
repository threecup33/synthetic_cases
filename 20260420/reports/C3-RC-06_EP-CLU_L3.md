# 备库延迟引发主库磁盘满，导致GaussDB主备集群服务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于备库网络带宽不足或I/O性能瓶颈，导致WAL日志在备库回放缓慢，主备之间的LSN差距持续增大，表现为复制延迟升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有未在备库完成回放的WAL日志，以备重传。复制延迟持续升高意味着大量WAL日志无法被回收，导致pg_xlog（或pg_wal）目录占用空间持续快速增长。
- **OB-025** → **OB-024**: WAL目录的异常增长迅速消耗了数据盘（通常与数据目录同盘）的可用空间，导致磁盘使用率超过告警阈值（如90%）。
- **OB-024** → **OB-042**: 当数据盘空间耗尽时，数据库进程无法写入新的WAL日志或数据文件。此时，新的客户端连接请求（如gsql连接）在尝试建立会话或进行认证时，会因底层I/O错误而失败，表现为所有新连接被拒绝。
- **OB-042** → **OB-041**: 由于所有新的客户端连接都无法建立，业务应用完全无法访问数据库，从外部视角看，集群丧失了服务能力，进入不可用状态。集群管理工具（如cm_ctl）查询集群状态也可能因内部连接失败而报告异常。

## 误导假设

### 假设 1: C3-RC-01 — 归档进程长期阻塞致WAL无法释放

- 支持该假设的 OB: OB-025, OB-024
- 排除证据: DBA检查了归档配置和日志：1) 使用 `gsql -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"` 确认 `archive_mode` 为 `on`。2) 检查 `pg_log` 目录下的数据库日志，未发现 `archive command failed` 或 `archiver process` 相关的错误信息。3) 查询 `pg_stat_archiver` 视图：`SELECT * FROM pg_stat_archiver;`，发现 `last_archived_time` 是最新的，`failed_count` 为0，表明归档进程运行正常且成功。因此排除了归档阻塞导致WAL堆积的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过cm_ctl工具检查集群状态，发现主节点状态异常，业务应用大量报错，提示数据库连接失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接主库，发现连接被拒绝。转而通过操作系统登录主库服务器进行排查。

**观察到的现象**: OB-042, OB-024, OB-025

**执行的命令**:

```sql
gsql -h 127.0.0.1 -p 26000 -d postgres -U omm
```

```sql
df -h /data/gaussdb/data
```

```sql
du -sh /data/gaussdb/data/pg_xlog/
```

**关键发现**: 1) gsql连接失败，提示‘connection refused’。2) `df -h` 显示数据盘 `/data` 使用率已达100%。3) `du -sh` 显示 `pg_xlog` 目录占用超过200GB，远超正常范围。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 (证据见red_herrings部分)

### 根因确认 [T+20m]

排除归档问题后，DBA将注意力转向主备复制状态。检查主备同步情况和备库状态，以确认WAL堆积是否由复制延迟引起。

**确认根因**: C3-RC-06
**证据**: 1) 在主库（通过本地socket连接）执行：`SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();` 发现 `sent_location` 与 `flush_location`/`replay_location` 差距巨大，`state` 为 `streaming`。2) 在备库执行：`gsql -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"` 显示延迟高达数小时。3) 进一步检查备库服务器网络和I/O，发现备库所在主机的网络带宽在故障时间段内被其他应用大量占用，导致WAL传输和回放缓慢。主库因 `wal_keep_segments` 和复制状态限制，无法清理落后的WAL文件，最终撑满磁盘。

### 修复措施

采取紧急措施恢复服务，并解决根本问题。

**修复操作**:

- 1. 临时清理主库服务器上非数据库文件，释放少量空间。
- 2. 在备库服务器上，限制或停止占用带宽的非数据库应用。
- 3. 待备库网络恢复后，复制延迟开始下降。主库WAL逐渐被回收，磁盘空间释放。
- 4. 服务恢复后，优化备库网络QoS策略，并设置磁盘空间使用率预警，将WAL目录大小纳入监控。
