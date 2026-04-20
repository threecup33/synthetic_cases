# 归档目标存储异常导致WAL积压磁盘写满，引发GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `archive_mode` = `on`
  - `archive_command` = `scp %p backup_server:/archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档脚本配置的远程NFS挂载点因网络问题变为只读，导致`archive_command`中的`scp`命令持续失败，归档进程（archiver）无法将已切换的WAL段文件成功归档到远程存储。
- **OB-037** → **OB-025**: 由于归档命令持续失败，主DN无法清理`pg_xlog`（或`pg_wal`）目录下已切换的旧WAL文件。同时，数据库持续产生新WAL日志，导致WAL目录占用的磁盘空间持续快速增长，直至占满数据盘。
- **OB-025** → **OB-041**: WAL目录所在的数据盘被完全写满（100%使用率），导致数据库进程无法写入新的WAL日志或检查点文件。主DN进程因磁盘空间不足而进入只读或挂起状态，CM（Cluster Manager）检测到主DN异常后，尝试触发主备切换。但由于备DN同步状态也可能因网络问题落后，或备DN磁盘同样紧张，切换失败，最终整个集群进入不可用状态，所有业务连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“集群状态异常”告警。DBA通过cm_ctl查询集群状态，发现集群状态为“Unavailable”，主备DN均显示为“Unknown”，业务应用无法连接数据库，报错“Connection refused”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录主DN所在服务器，检查数据库进程和磁盘空间。发现数据盘（/data）使用率为100%。进一步定位到是`/data/gaussdb/data/pg_xlog`目录大小异常，占用了绝大部分空间。检查数据库日志（pg_log），发现大量“WARNING: archive command failed with exit code 1”和“PANIC: could not write to file "pg_xlog/xlogtemp.123": No space left on device”错误。尝试手动执行归档命令也失败。

**观察到的现象**: OB-024, OB-025, OB-037

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
tail -100 /data/gaussdb/data/pg_log/postgresql-*.log
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

**关键发现**: 1. 数据盘使用率100%。2. pg_xlog目录巨大。3. 数据库日志显示归档命令持续失败，最后因磁盘满导致PANIC。4. `pg_stat_archiver`视图显示`last_failed_time`为最近时间，`last_failed_wal`有值，`failed_count`很高。

**考虑的假设**: C3-RC-03, C3-RC-06, C3-RC-01
**排除的假设**: C3-RC-03（表/索引膨胀）：通过`gsql`查询`pg_database_size`和`pg_relation_size`，未发现单个表或库有异常暴增，且膨胀不会在短时间内导致磁盘100%写满。, C3-RC-06（主备复制延迟）：检查备库状态（`gsql`查询`pg_stat_replication`），虽然存在延迟，但日志和`pg_stat_archiver`明确指向归档失败是首要问题，且WAL积压是磁盘满的直接原因。

### 根因确认 [T+20m]

DBA检查归档命令配置的远程备份服务器和网络路径。发现用于接收归档日志的NFS共享目录因网络存储设备故障，在约6小时前变为只读状态。归档命令`scp`尝试写入时因权限问题失败。由于没有设置`archive_timeout`或该值较大，数据库仅在WAL段切换时尝试归档，但每次尝试都失败。失败的归档进程没有释放已切换的WAL文件，同时数据库持续运行产生新WAL，最终写满磁盘，导致集群崩溃。

**确认根因**: C3-RC-01
**证据**: 1. 手动测试归档命令失败：`scp /data/gaussdb/data/pg_xlog/0000000100000001000000AA backup_server:/archive_path/` 返回权限错误。2. 数据库日志中归档失败的时间线与存储设备告警时间吻合。3. `pg_stat_archiver`视图的`last_failed_wal`与`pg_xlog`目录中积压的最早WAL文件一致。

### 修复措施

1. 紧急清理：临时扩大磁盘空间或移动部分非核心日志（在确保可恢复的前提下）。2. 修复存储：联系存储团队修复备份服务器的NFS共享，恢复读写权限。3. 启动数据库：在确保归档目标可用后，以单节点模式启动主DN（可能需要使用`-c ignore_archiver_failure`或先移动积压的WAL文件至其他位置），并手动执行积压WAL的归档。4. 恢复集群：启动备DN，重建主备复制关系。5. 优化配置：设置合理的`archive_timeout`，在`archive_command`中加入超时和重试机制，并增强对归档目标可用性的监控。

**修复操作**:

- 联系存储团队修复NFS
- 临时清理磁盘空间
- 使用gs_ctl单节点启动并手动归档
- 恢复主备同步
- 优化archive_command脚本并添加监控
