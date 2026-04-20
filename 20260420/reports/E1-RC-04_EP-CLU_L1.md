# 归档失败导致磁盘满，进而引发GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -a -f %p -D /backup/archive`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-04** → **OB-024**: 归档命令因目标存储故障而长期失败，导致数据库无法清理已写满的WAL日志文件，WAL目录持续占用磁盘空间，最终导致数据库所在磁盘使用率达到100%。
- **OB-024** → **OB-041**: 磁盘使用率达到100%后，数据库进程无法写入新的WAL日志或数据文件，导致主DN进程因I/O错误而异常退出。CM（Cluster Manager）检测到主DN下线后，尝试启动备DN接管，但备DN启动时同样因磁盘满无法写入而失败，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出集群状态告警，显示GaussDB集群状态为不可用（Unavailable）。通过gs_om工具查询集群状态，确认主备两个DN节点均无法提供服务，业务连接全部失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到主DN所在服务器，首先检查数据库进程状态。发现gaussdb主进程已退出。检查pg_log日志，发现大量关于无法写入文件的错误。接着检查系统磁盘空间。

**观察到的现象**: OB-024, OB-041

**执行的命令**:

```sql
gs_om -t status --detail
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
df -h /gaussdb
```

**关键发现**: 1. gs_om显示集群状态为‘Unavailable’，主备DN均‘Down’。2. 数据库日志最后显示‘could not write to file "pg_xlog/...": No space left on device’。3. 命令‘df -h’显示数据库数据目录所在磁盘使用率为100%。

**考虑的假设**: A1-RC-03, C3-RC-01
**排除的假设**: A1-RC-03 (存储介质硬件故障)：使用smartctl检查磁盘健康状态，未发现坏道或SMART错误，初步排除硬件故障。

### 根因确认 [T+15m]

磁盘满通常是空间未及时释放导致。检查WAL归档配置和状态。发现WAL目录(pg_xlog)异常巨大。进一步检查归档日志和归档命令执行历史。

**确认根因**: E1-RC-04
**证据**: 1. 执行SQL ‘SELECT * FROM pg_stat_archiver;’，发现‘last_failed_time’为近期时间，且‘failed_count’持续增长，‘last_archived_wal’很久未更新，表明归档长期失败。2. 检查归档命令配置‘archive_command’，其目标路径‘/backup/archive’所在的NFS存储因网络调整已无法访问。3. 由于‘wal_keep_segments=1024’，数据库保留了大量未归档的WAL文件，加上业务持续产生WAL，最终撑满磁盘。归档命令长期失败是导致WAL堆积和磁盘满的直接原因。

### 修复措施

1. 紧急清理磁盘空间：临时移动或删除部分非核心日志文件，释放少量空间。2. 修复归档：修复NFS存储连接或临时修改‘archive_command’指向一个可用的本地目录，并手动执行归档。3. 重启数据库：在确保有足够空间和归档功能恢复后，使用gs_om工具启动主DN。4. 长期措施：监控归档状态，设置归档失败告警，并定期检查备份存储的可用性。

**修复操作**:

- 清理 /gaussdb/log/om 下部分历史日志
- mount -o soft,timeo=30,retrans=3 backup_nas:/archive /backup/archive
- gs_om -t start
- 设置 crontab 监控 pg_stat_archiver 视图
