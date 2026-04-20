# 主备延迟致WAL积压，磁盘满引发查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-06_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-06 — 主备复制延迟致主库保留WAL无法回收 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `wal_keep_segments` = `0`
  - `max_size_for_xlog_prune` = `0`
  - `synchronous_standby_names` = `'*'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-06 | RC | 主备复制延迟致主库保留WAL无法回收 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-06** → **OB-034**: 由于主备之间的网络带宽不足，备库接收和应用WAL日志的速度远低于主库生成WAL日志的速度，导致主库记录的备库接收位置（sent_lsn）与应用位置（replay_lsn）差距持续拉大，表现为复制延迟持续升高。
- **OB-034** → **OB-025**: GaussDB主库需要保留所有尚未被所有同步备库应用（replay）的WAL日志文件，以确保数据一致性。当复制延迟持续升高时，备库落后的WAL日志量越来越多，导致主库的pg_xlog（或pg_wal）目录下积压了大量无法被删除的WAL文件，目录大小异常增长。
- **OB-025** → **OB-004**: WAL目录所在的文件系统空间被大量积压的WAL日志文件占满。当数据库需要写入新的WAL日志或检查点需要刷新脏页时，由于磁盘空间不足，I/O操作（尤其是写入操作）会因等待可用空间而变得极其缓慢甚至阻塞，导致所有依赖I/O的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示多个核心业务查询的响应时间（P99）从正常的几十毫秒飙升至数秒甚至超时。用户投诉页面加载缓慢。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先检查数据库负载和锁情况。发现pg_stat_activity中有大量查询状态为‘active’，但等待事件并非锁等待，而是‘IO:DataFileWrite’。检查系统资源，发现数据库数据目录所在磁盘的使用率已达到99%。

**观察到的现象**: OB-004, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND pid <> pg_backend_pid();"
```

```sql
df -h /gaussdb/data
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_stat WHERE sessid=pg_backend_pid();"
```

**关键发现**: 1. 大量活跃查询在等待‘IO:DataFileWrite’。2. 数据库数据盘使用率99%。3. 初步怀疑是磁盘空间满导致I/O阻塞。

**考虑的假设**: C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-03: 表/索引膨胀通常是一个渐进过程，不会在短时间内导致磁盘爆满。检查最大表空间占用，未发现异常增长。, C3-RC-05: 检查pg_log目录大小，其占用在合理范围内，且已配置日志轮转。

### 根因确认 [T+25m]

定位到磁盘空间主要被pg_xlog目录占用。进一步检查主备复制状态和WAL日志保留原因。

**确认根因**: C3-RC-06
**证据**: 1. 执行 `du -sh /gaussdb/data/pg_xlog` 发现该目录占用超过300GB，远超正常范围。
2. 执行 `gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"` 发现备库的replay_location严重落后于主库的sent_location，延迟达数小时。
3. 执行 `gsql -d postgres -c "SELECT pg_current_xlog_location(), pg_xlogfile_name(pg_current_xlog_location()), pg_xlogfile_name(sent_location), pg_xlogfile_name(replay_location) FROM pg_stat_get_wal_senders();"` 并结合 `ls -l /gaussdb/data/pg_xlog` 确认，主库保留了从备库replay_location之后的所有WAL文件，因为备库尚未应用，主库不能删除。
4. 检查网络：在备库执行 `ping -c 10 <primary_ip>` 发现存在间歇性高延迟和少量丢包。主备同步网络带宽被其他应用占用，导致WAL传输缓慢。综上，根本原因是网络问题导致的主备复制延迟，进而使得主库WAL无法回收，最终撑满磁盘。

### 修复措施

紧急清理磁盘空间以恢复服务，并修复复制延迟的根本原因。

**修复操作**:

- 1. 【紧急恢复】在主库临时将synchronous_standby_names参数设置为空字符串（异步模式），并执行检查点：`gsql -d postgres -c 'ALTER SYSTEM SET synchronous_standby_names TO \"\"; SELECT pg_reload_conf(); CHECKPOINT;'`。此举允许主库删除已发送但备库未应用的WAL日志，释放磁盘空间。
- 2. 监控磁盘使用率，待pg_xlog目录大小下降后，业务查询响应时间逐渐恢复正常。
- 3. 【根本解决】协调网络团队，排查并修复主备节点之间的网络链路质量和带宽争用问题。
- 4. 网络恢复后，将主库的synchronous_standby_names参数改回原值，恢复同步复制模式。
- 5. 考虑长期优化：评估并适当增大wal_keep_segments或设置max_size_for_xlog_prune，为处理临时延迟提供缓冲；加强主备网络监控。
