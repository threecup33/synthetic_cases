# 网络中断导致远程归档失败，进而引发主备复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `scp %p backup-server:/backup/gs_arch/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-038 | OB | 逻辑复制槽积压 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 远程备份脚本通过scp将归档WAL文件传输到备份服务器，网络中断导致scp命令执行失败，归档进程返回非零退出码。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已生成的WAL日志文件无法被成功归档和清理，WAL目录（pg_xlog/pg_wal）中的文件持续累积，占用空间异常增长。
- **OB-025** → **OB-038**: WAL目录空间增长导致逻辑复制槽（用于备份）的WAL保留位置无法向前推进，因为需要保留的WAL文件因归档失败而无法删除，复制槽的restart_lsn停滞，产生积压。
- **OB-038** → **OB-035**: 逻辑复制槽积压导致主库的WAL发送进程（WAL sender）需要为备库保留大量历史WAL文件，当备库请求的WAL段因空间或网络问题无法有效发送时，WAL sender进程可能因超时或错误而断开连接。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断，备库的replay_lsn停止前进，而主库的sent_lsn（当前写入位置）持续增长，导致复制延迟（sent_lsn - replay_lsn）持续升高。

## 误导假设

### 假设 1: E2-RC-01 — 备份目标路径磁盘空间不足

- 支持该假设的 OB: OB-025, OB-037
- 排除证据: DBA登录备份服务器，使用`df -h`检查备份目标挂载点，发现剩余空间充足（>70%）。同时检查归档日志存放目录，未发现`No space left on device`类错误。在备库上查询`pg_stat_archiver`，发现`last_failed_time`持续更新，但失败原因是`could not connect to server: Connection timed out`，而非空间不足。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发“主备复制延迟持续升高”告警，延迟值从几分钟迅速增长到数小时。DBA登录主库，使用gsql查询`dbe_perf.replication_stat`视图，确认sent_lsn与replay_lsn差距巨大且持续扩大。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA首先检查备库状态和网络连通性。登录备库，使用`cm_ctl query`确认备库进程状态正常。尝试从备库ping主库，网络通畅。接着检查主库WAL发送进程和归档状态。

**观察到的现象**: OB-035, OB-037, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: `pg_stat_replication`显示备库对应的WAL sender进程state为`startup`（异常），且sent_lsn远大于备库的flush_lsn。`pg_stat_archiver`显示`last_failed_time`和`last_failed_wal`持续更新，归档失败。同时，检查`$GAUSSHOME/pg_xlog`目录发现文件数量远超`wal_keep_segments`配置。

**考虑的假设**: E2-RC-01, E2-RC-04
**排除的假设**: E2-RC-01 (通过检查备份服务器磁盘空间和归档失败具体错误信息排除)

### 根因确认 [T+25m]

聚焦归档失败原因。DBA手动执行归档命令进行测试，并检查网络链路。

**确认根因**: E2-RC-04
**证据**: 1. 在主库手动执行归档命令`scp $GAUSSHOME/pg_xlog/某个WAL文件 backup-server:/backup/gs_arch/`，命令卡住后超时退出，提示`Connection timed out`。
2. 使用`traceroute`或`mtr`检查到备份服务器的网络路径，发现经过的核心交换机节点存在丢包和延迟激增。
3. 检查逻辑复制槽状态：`gsql -d postgres -c 'SELECT slot_name, plugin, slot_type, database, active, restart_lsn FROM pg_replication_slots;'`，发现用于备份的槽位`restart_lsn`远落后于当前`pg_current_wal_lsn()`，证实积压。网络中断是导致归档命令失败、进而引发一系列连锁反应的根因。

### 修复措施

修复网络并清理积压的WAL。

**修复操作**:

- 1. 联系网络团队修复主库到备份服务器之间的网络链路。
- 2. 网络恢复后，临时将`archive_command`改为一个本地拷贝命令（如`cp %p /tmp/arch_bak/%f`），并手动执行一次，以快速清理积压的WAL文件。
- 3. 观察`pg_stat_archiver`状态恢复为成功，`pg_stat_replication`中备库状态恢复为`streaming`，复制延迟逐渐减少。
- 4. 评估并可能增加`wal_keep_segments`或设置`max_slot_wal_keep_size`，为网络临时中断提供更长的缓冲时间。
