# CN节点wal_keep_segments误配致WAL堆积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-04 — CN配置参数错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `100000`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-04 | RC | CN配置参数错误 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-04** → **OB-025**: CN节点的`wal_keep_segments`参数被误配置为极大值（如100000），导致CN节点上产生的WAL日志文件在归档或复制到备库之前，会长时间保留在pg_xlog/pg_wal目录下，无法被及时清理，造成该目录空间持续增长。
- **OB-025** → **OB-027**: WAL日志是数据库物理存储的一部分，其目录的异常增长直接导致通过`pg_database_size()`函数查询到的数据库总大小（包含WAL）出现突增。
- **OB-027** → **OB-004**: 磁盘空间被WAL日志大量占用，导致数据库进行读写操作时，可用的I/O带宽和IOPS减少，同时可能触发文件系统层面的空间紧张处理机制，使得所有依赖磁盘I/O的查询响应时间普遍升高。
- **OB-004** → **OB-005**: 随着磁盘空间进一步耗尽，I/O等待队列急剧增长，一些需要大量临时文件或频繁读写数据页的复杂查询（如大表Join、排序）会长时间卡在I/O等待状态，在`pg_stat_activity`中显示为长时间running但无进展。
- **OB-005** → **OB-024**: 大量查询因I/O问题挂起，业务感知为系统缓慢或不可用，但根本的、用户可见的表象是监控系统发出的磁盘使用率超过阈值（如95%）的告警。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA通过`gsql`连接CN，执行`SELECT * FROM dbe_perf.session_stat WHERE sessid = pg_backend_pid();` 检查当前会话内存使用，并检查`/var/log/messages`及`dmesg`，均未发现OOM Killer杀死GaussDB进程的记录。同时，`top`命令显示`gaussdb`进程内存占用（RES）稳定，并未出现持续暴涨后骤降的OOM典型模式。因此排除OOM崩溃导致性能问题的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示集群中一个CN节点的数据盘使用率在2小时内从70%快速上升至96%，超过预设的90%阈值。告警信息包含节点IP和挂载点路径。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录告警CN节点，首先使用`df -h`确认磁盘使用率告警属实。随后检查数据库进程状态和日志，试图定位空间占用源。

**观察到的现象**: OB-025, OB-004

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 数据库进程运行正常，日志中无致命错误。但发现近期有大量`LOG: archive command failed`的警告，不过归档失败在备库正常时通常不会立即导致空间问题。使用`du -sh /gaussdb/data/*`发现`pg_xlog`目录异常巨大，占用了超过200GB空间。同时，业务方反馈连接该CN的应用程序出现大量查询超时。

**考虑的假设**: A4-RC-01, C3-RC-01
**排除的假设**: A4-RC-01 (通过检查系统日志和进程内存状态排除OOM), C3-RC-01 (归档失败确实存在，但通常WAL会在复制后被清理，怀疑有其它原因阻止了清理)

### 根因确认 [T+45m]

深入调查WAL堆积的原因。检查WAL保留策略相关的配置参数，并与正常CN节点进行对比。

**确认根因**: A4-RC-04
**证据**: 通过`gsql`连接该CN，执行`SHOW wal_keep_segments;`，显示结果为`100000`。而集群中其他正常CN节点的该参数值为`1024`。`wal_keep_segments`参数指定为备库保留的WAL段文件的最小数量。设置为极值100000意味着CN需要保留约3TB的WAL日志（假设每个段16MB），这远超磁盘容量。进一步查询`SELECT * FROM pg_stat_replication;`发现备库复制正常，但WAL发送位置（sent_lsn）远早于当前WAL写入位置（write_lsn），由于`wal_keep_segments`的限制，即使复制位置之后的WAL也无法被删除，导致`pg_xlog`目录持续膨胀直至占满磁盘。

### 修复措施

修正错误配置，并清理积压的WAL日志以释放磁盘空间。

**修复操作**:

- 1. 在业务低峰期，通过`gsql`执行`ALTER SYSTEM SET wal_keep_segments TO 1024;` 并`SELECT pg_reload_conf();` 动态修改参数。
- 2. 由于磁盘已近满，手动执行`pg_switch_wal()`切换WAL段，并观察旧的WAL文件是否被清理。发现清理缓慢，因为文件系统删除大文件也需要I/O。
- 3. 为快速释放空间，在确认备库同步位置后，使用`gs_ctl`工具指定保留点清理更早的WAL：`gs_ctl -D /gaussdb/data cleanup -m immediate`。
- 4. 监控磁盘空间释放情况，并验证业务查询性能恢复正常。事后复盘，该错误配置源于一次批量参数推送时的笔误。
