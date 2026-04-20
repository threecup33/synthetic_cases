# 归档目标存储故障导致磁盘满，进而引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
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
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /mnt/archive/%f`
  - `wal_keep_segments` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-01** → **OB-024**: 归档进程因目标存储故障而长期阻塞，无法将已切换的WAL日志文件归档并删除，导致pg_xlog目录下的WAL日志文件持续累积，占满数据盘空间。
- **OB-024** → **OB-041**: 数据盘被WAL日志占满后，数据库进程无法写入新的WAL日志或数据文件，导致主DN进程因I/O错误而异常退出。CM（Cluster Manager）检测到主DN下线后，尝试启动备DN接管，但备DN启动时同样因磁盘满无法写入必要文件而失败，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为不可用。通过CM管理工具查询集群状态，确认主备DN均无法提供服务。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主节点服务器，首先检查数据库进程状态和磁盘空间。发现数据盘使用率已达100%。进一步定位占用空间最大的目录是数据库的pg_xlog目录。检查数据库日志（pg_log），发现大量“could not write to file”和“No space left on device”错误。

**观察到的现象**: OB-024, OB-041

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog/
```

```sql
tail -100 /data/gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 数据盘（/data）使用率100%。pg_xlog目录大小超过300GB，占用了绝大部分空间。数据库日志显示WAL写入失败，随后主DN进程退出。CM状态显示主DN为Down，备DN启动失败。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-01
**排除的假设**: C3-RC-03（表/索引膨胀）：通过gsql连接（在清理部分空间后）查询pg_tablespace_size和表大小，未发现异常大的表或索引。, C3-RC-05（日志文件无限增长）：检查了pg_log目录，大小正常，非问题根源。

### 根因确认 [T+20m]

怀疑是WAL归档问题。检查归档配置和状态。发现archive_command配置为复制到远程NFS目录/mnt/archive。尝试手动执行归档命令失败，提示网络路径不可访问。检查NFS挂载点，发现存储设备故障导致挂载点失效。查询pg_stat_archiver视图，发现last_failed_wal和last_failed_time持续有值，且last_archived_time停留在很久之前，证实归档已长时间失败。由于wal_keep_segments=0，理论上已切换的WAL在归档成功后即可删除。归档失败导致这些WAL文件一直保留在pg_xlog目录，最终占满磁盘。

**确认根因**: C3-RC-01
**证据**: 1. `gsql -c "SELECT * FROM pg_stat_archiver;"` 显示 last_failed_wal 不为空，last_archived_time 严重滞后于当前时间。2. 手动执行 `cp` 归档命令到配置的目标路径失败，确认归档存储不可用。3. pg_xlog 目录中堆积了大量已切换但未删除的 `.ready` 状态WAL文件。

### 修复措施

1. 紧急清理：临时清理其他日志文件，释放少量磁盘空间。2. 修复归档：联系存储团队修复NFS存储，恢复/mnt/archive目录的可用性。3. 手动触发归档：在数据库单用户模式或低负载时，使用 `gs_ctl archive` 命令手动触发归档，清理积压的WAL文件。4. 启动集群：磁盘空间释放后，使用 `cm_ctl start` 启动集群。5. 预防措施：a) 监控归档状态和last_archived_time延迟。b) 设置磁盘空间使用率告警阈值（如85%）。c) 考虑配置多个归档路径或增加wal_keep_segments作为缓冲。

**修复操作**:

- 清理临时文件释放空间
- 修复NFS存储
- 手动执行 gs_ctl archive -D $PGDATA
- 使用 cm_ctl start 启动集群
- 配置归档状态监控
