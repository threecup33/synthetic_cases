# 备库磁盘I/O瓶颈导致主库查询响应时间升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-02 — 备库I/O能力不足（apply lag） |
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
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-02 | RC | 备库I/O能力不足（apply lag） | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **E1-RC-02** → **OB-034**: 备库磁盘I/O性能差（如磁盘老化、IOPS/吞吐量不足），导致WAL日志回放（apply）速度远低于主库发送（send）速度，复制延迟（replay_lsn - sent_lsn）持续增大。
- **OB-034** → **OB-025**: 由于备库回放慢，主库上已发送但备库未确认的WAL日志无法被及时清理，导致主库pg_xlog（或pg_wal）目录下的WAL文件积压，目录大小异常增长。
- **OB-025** → **OB-004**: 主库WAL目录空间紧张，影响所有需要写入WAL的事务提交和检查点（checkpoint）的I/O性能，导致所有读写事务的响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示，多个业务模块的数据库查询平均响应时间在30分钟内从毫秒级上升至秒级，部分前端请求超时。DBA通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先怀疑主库自身性能问题。检查主库活动会话、锁、CPU、内存和磁盘I/O。

**观察到的现象**: OB-024, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state != 'idle';"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events ORDER BY total_wait_time DESC LIMIT 10;"
```

```sql
iostat -x 1 5
```

```sql
df -h /data/gaussdb/data
```

**关键发现**: 主库活动会话数正常，未发现大量锁等待（OB-010）。CPU使用率约60%（OB-016），内存使用率正常。但iostat显示主库数据盘（/dev/sdb）的await（平均I/O等待时间）高达200ms以上（OB-031），util接近100%。检查磁盘空间，发现WAL目录（pg_xlog）所在分区使用率已达95%（OB-024）。

**考虑的假设**: C4-RC-01, C4-RC-02, C4-RC-03
**排除的假设**: C4-RC-01（随机读负载突增）, C4-RC-02（checkpoint I/O突发）, C4-RC-03（shared_buffers过小）, 排查发现主库自身业务负载平稳，shared_buffers配置合理，且当前并非checkpoint高峰。高I/O等待主要来自WAL写入。

### 根因确认 [T+25m]

DBA将注意力转向WAL目录异常增长的原因。检查主备复制状态和WAL清理情况。

**确认根因**: E1-RC-02
**证据**: 1. 查询主备复制状态：`gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"` 发现备库的replay_lsn严重落后于sent_lsn，延迟持续增大（OB-034）。
2. 登录备库，使用`iostat -x 1 5`和`iotop`命令，发现备库数据盘的util持续100%，await超过300ms，大量I/O来自gaussdb进程的读/写操作，表明备库磁盘I/O能力严重不足。
3. 主库上`pg_ls_waldir()`或检查`pg_xlog`目录大小，确认WAL文件大量积压（OB-025）。
4. 综合判断：备库磁盘I/O瓶颈（E1-RC-02）导致回放慢（OB-034），进而导致主库WAL积压（OB-025），主库WAL写入受阻，最终表现为所有查询响应时间升高（OB-004）。

### 修复措施

临时缓解与根本解决。

**修复操作**:

- 【临时】在主库执行`CHECKPOINT;`，并尝试手动清理部分旧WAL（需谨慎评估）。
- 【临时】联系运维团队，检查备库磁盘硬件状态（SMART信息），确认是否存在硬件故障或性能退化。
- 【根本】制定维护窗口，将备库迁移至I/O性能更好的存储（如更高性能的SSD）。
- 【优化】评估并调整备库的`wal_receiver_timeout`、`recovery_min_apply_delay`（如有）等参数，但需注意数据一致性风险。
- 【监控】加强主备复制延迟、主备库磁盘I/O使用率和延迟的监控告警。
