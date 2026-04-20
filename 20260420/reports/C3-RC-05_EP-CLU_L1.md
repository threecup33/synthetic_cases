# 主DN日志文件无限增长占满磁盘致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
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
  - `log_directory` = `pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_age` = `1d`
  - `log_rotation_size` = `100MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 数据库日志文件（pg_log）因配置不当（log_filename未包含时间戳，log_rotation_age=0）而未被轮转清理，持续写入导致其所在磁盘分区的使用率迅速达到100%。
- **OB-024** → **OB-041**: 主DN所在节点的数据盘被日志文件占满，导致数据库进程无法写入新的WAL日志和临时文件，数据库进程因I/O错误而异常退出。CM（Cluster Manager）检测到主DN下线，但由于备DN同步状态不满足接管条件，集群无法选出新的主节点，从而进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为“不可用”。通过gs_ctl query命令查询集群状态，确认集群无主节点，业务连接全部失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录原主DN节点，尝试启动数据库进程失败。首先检查磁盘空间，发现数据盘使用率为100%。进一步定位占用空间最大的目录。

**观察到的现象**: OB-024

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/* | sort -rh | head -10
```

**关键发现**: 数据盘（/gaussdb）使用率100%。/gaussdb/data/pg_log目录大小超过200GB，远超正常水平。该目录下仅有一个巨大的日志文件（postgresql.log），且文件修改时间就在几分钟前。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01：检查WAL目录（pg_xlog）大小正常，且归档状态正常。, C3-RC-03：检查主要业务表大小，未发现异常膨胀。

### 根因确认 [T+15m]

检查数据库日志配置，发现导致日志文件无限增长的根本原因。

**确认根因**: C3-RC-05
**证据**: 使用gsql连接备库（因主库已宕机），查询日志相关配置：`SELECT name, setting FROM pg_settings WHERE name LIKE 'log%' AND name IN ('log_directory', 'log_filename', 'log_rotation_age', 'log_rotation_size');` 结果显示 log_filename='postgresql.log'，log_rotation_age=0。这表明日志文件未按时间或大小进行轮转，所有日志持续写入同一个文件，最终占满磁盘。进一步核查发现，该配置是在一次错误的参数调整后未重启生效，而后续的一次计划外重启使错误配置生效。

### 修复措施

清理磁盘空间，修正配置，恢复集群。

**修复操作**:

- 1. 临时清理：在原主DN节点，备份并删除过大的pg_log/postgresql.log文件以释放磁盘空间。
- 2. 修正配置：在备库（此时已通过cm_ctl手动切换为主库）上使用gs_guc set命令，将log_filename修改为'postgresql-%Y-%m-%d_%H%M%S.log'，log_rotation_age修改为'1d'。
- 3. 重启新主库使配置生效：`gs_ctl restart -D /gaussdb/data`。
- 4. 验证：观察新的日志文件按天生成，磁盘空间使用率恢复正常。集群状态通过`cm_ctl query`查询显示为'Normal'。
- 5. 制定规范：将日志轮转配置纳入部署检查清单，并设置日志目录的磁盘使用率监控告警。
