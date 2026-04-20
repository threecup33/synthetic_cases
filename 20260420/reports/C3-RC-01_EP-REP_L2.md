# 归档进程阻塞导致WAL堆积与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `/opt/scripts/archive_wal.sh %p %f`
  - `wal_keep_segments` = `1024`
  - `max_wal_size` = `64GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令（archive_command）配置为调用一个外部脚本，该脚本因网络超时或目标存储故障而长期阻塞，导致归档进程（archiver）无法完成当前WAL文件的归档，进程状态持续为‘archiving’或‘failed’，在pg_stat_archiver视图中表现为last_failed_time持续更新且last_archived_time停滞。
- **OB-037** → **OB-025**: 由于归档进程长期阻塞，主库无法将已写满的WAL段文件（pg_xlog或pg_wal目录下）成功归档并标记为可回收。根据GaussDB/openGauss的WAL保留机制，未成功归档的WAL文件必须被保留，导致pg_xlog目录下的文件数量持续堆积，目录占用空间异常增长。
- **OB-025** → **OB-034**: WAL目录空间被大量未归档文件占满，导致主库的WAL发送进程（WAL sender）在读取和发送WAL日志时，因磁盘I/O争抢和可能的空间紧张而效率下降。同时，备库的WAL接收和回放进程虽然正常，但接收到的WAL流变慢，导致备库的replay_lsn与主库的sent_lsn/send_lsn之间的差距（replay lag）持续扩大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过10分钟，且延迟曲线呈稳定上升趋势。同时收到备库健康状态告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先登录备库，使用gsql检查复制状态。发现sent_lsn与replay_lsn差距巨大且持续扩大。检查主备网络和备库I/O，未发现明显异常。随后登录主库进行深入排查。

**观察到的现象**: OB-034, OB-037, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, replay_lsn, sync_state FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
ls -l /gaussdb/data/db1/pg_xlog | wc -l
```

```sql
ps aux | grep archiver
```

**关键发现**: 1. pg_stat_replication显示sent_lsn与replay_lsn差距达数十GB。2. pg_stat_archiver显示last_archived_time为2小时前，last_failed_time为当前时间，表明归档持续失败。3. pg_xlog目录大小超过80GB，远超max_wal_size配置，且文件数量极多。4. 存在archiver进程，但状态可疑。

**考虑的假设**: E1-RC-01, E1-RC-02, C3-RC-06
**排除的假设**: E1-RC-01（网络带宽不足）：主备间网络带宽监控显示利用率正常，排除。, E1-RC-02（备库I/O能力不足）：检查备库磁盘I/O等待和利用率，均在正常范围，排除。, C3-RC-06（主备复制延迟致WAL无法回收）：这是延迟的结果而非原因，且pg_stat_archiver显示归档失败在先，排除。

### 根因确认 [T+20m]

聚焦于归档失败问题。检查archive_command配置的脚本，并尝试手动执行。发现脚本在调用远程存储（NFS）时因网络超时设置过长而挂起，导致归档进程被阻塞。

**确认根因**: C3-RC-01
**证据**: 1. 手动执行归档命令 `sudo -u gaussdb /opt/scripts/archive_wal.sh pg_xlog/0000000100000001000000A5 0000000100000001000000A5`，命令长时间无返回。2. 使用 `strace -p <archiver_pid>` 发现进程卡在NFS相关的write系统调用上。3. 检查NFS挂载点，发现对端存储服务异常，但客户端挂载点未超时断开。这导致归档进程无限期等待I/O响应，长期阻塞。

### 修复措施

解决归档阻塞问题，清理积压的WAL文件，恢复复制。

**修复操作**:

- 临时修复：在NFS服务器恢复前，修改archive_command为一个本地拷贝命令（并确保有足够磁盘空间），或临时将archive_mode设置为off（需评估数据丢失风险）。本例选择将归档命令临时改为本地目录拷贝：`archive_command = 'cp %p /home/gaussdb/archive_wal/%f'`。
- 执行 `SELECT pg_switch_wal();` 触发新的归档尝试，观察pg_stat_archiver状态是否恢复。
- 归档恢复后，WAL文件开始被清理。使用 `pg_controldata` 确认最旧所需的WAL文件，手动清理更早的、已确认归档的文件以快速释放空间。
- 根本解决：修复NFS存储服务，优化归档脚本，增加超时和重试机制，并加强归档目标存储的监控。
