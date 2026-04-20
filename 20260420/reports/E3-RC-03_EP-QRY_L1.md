# 物理备份导致目标DN磁盘满，引发集群查询性能全面劣化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_directory` = `/gaussdb/data/dn1`
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`
  - `max_files_per_process` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E3-RC-03** → **OB-024**: 运维人员执行 `gs_basebackup` 进行物理备份，备份文件直接写入目标DN的数据盘。由于目标DN数据盘剩余空间不足，备份进程在写入过程中持续占用空间，导致磁盘使用率迅速超过95%的告警阈值。
- **OB-024** → **OB-004**: 磁盘空间不足导致数据库进程在进行WAL写入、创建临时文件等I/O操作时，系统调用（如 `write`）因等待可用块而阻塞时间显著增加。同时，文件系统缓存效率下降，大量读写请求排队，最终表现为所有查询的响应时间（包括简单查询）都异常升高。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到大量应用超时告警，业务反馈核心交易系统响应缓慢。DBA登录后，通过 `gsql` 执行简单查询 `SELECT 1;` 也出现数秒延迟，确认数据库整体响应异常。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查集群状态和活跃会话，排除锁等待和慢SQL问题。随后检查系统资源，发现其中一个DN节点的磁盘使用率异常。

**观察到的现象**: OB-004, OB-024

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
ssh dn1-host "df -h /gaussdb/data"
```

```sql
ssh dn1-host "iostat -x 1 5"
```

**关键发现**: `cm_ctl` 显示集群所有节点状态正常，无降级。`dbe_perf.session_stat` 中活跃会话的 `wait_event` 多为 `DataFileWrite` 和 `WALWrite`，指向I/O等待。`df -h` 显示DN1节点的 `/gaussdb/data` 分区使用率已达98%。`iostat` 显示该盘 `await` 指标持续在200ms以上，利用率接近100%。

**考虑的假设**: C4-RC-01, C4-RC-02, E3-RC-03
**排除的假设**: C4-RC-01 (随机读负载突增)：检查 `pg_stat_statements` 未发现新的高IOPS查询模式，且 `iostat` 显示写负载为主，排除。, C4-RC-02 (checkpoint致I/O突发)：检查 `pg_stat_bgwriter`，`checkpoints_timed` 和 `checkpoints_req` 频率正常，且当前非checkpoint高峰时段，排除。

### 根因确认 [T+15m]

DBA深入排查DN1磁盘空间被占用的原因，定位到是运维操作引发。

**确认根因**: E3-RC-03
**证据**: 1. 使用 `lsof +L1 /gaussdb/data` 发现大量由 `gs_basebackup` 进程打开且已被删除的大文件（deleted状态），说明备份进程仍在运行并占用空间。2. 检查备份日志 `/gaussdb/log/gs_basebackup-xxx.log`，确认备份任务于30分钟前启动，目标路径为DN1的数据盘。3. 计算备份前磁盘剩余空间与待备份数据量（通过 `SELECT pg_database_size('my_db');`），发现剩余空间远小于所需空间。根因为执行 `gs_basebackup` 运维操作前，未检查目标节点（DN1）的磁盘资源是否充足。

### 修复措施

立即终止备份进程，清理临时文件，并扩容磁盘。

**修复操作**:

- 使用 `kill -TERM <gs_basebackup_pid>` 终止备份进程。
- 由于文件已被进程删除，进程终止后空间自动释放。通过 `df -h` 确认磁盘使用率下降至正常水平（~70%）。
- 监控显示数据库查询响应时间在几分钟内恢复正常。
- 制定运维规范：执行 `gs_basebackup` 等可能占用大量磁盘空间的操作前，必须使用脚本检查目标路径的可用空间，并预估备份文件大小。
