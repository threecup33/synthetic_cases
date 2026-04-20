# 备份文件累积致磁盘满，引发主DN异常退出与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_directory` = `/data/gaussdb/data`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /data/backup/wal/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份脚本配置了每日全量备份，但未配置清理旧备份的逻辑，导致备份目录（/data/backup/）下累积了超过30天的备份文件，占用了大量磁盘空间，最终使数据盘使用率达到100%。
- **OB-024** → **OB-041**: 数据盘（/data）使用率达到100%后，数据库进程无法写入新的WAL日志、临时文件或更新数据文件，导致主DN（Data Node）进程因I/O错误而异常退出。集群管理器（CM）检测到主DN下线且无法自动恢复，将整个集群状态置为不可用。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。通过gs_om工具查看集群状态，确认集群已停止服务，所有CN（Coordinator Node）均无法连接。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先尝试通过cm_ctl查询集群详细状态，发现主DN（dn_6001）状态为“Down”。登录主DN所在服务器，检查GaussDB进程和日志。

**观察到的现象**: OB-024, OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh node1 "tail -100 /data/gaussdb/data/pg_log/postgresql-2024-*.log"
```

**关键发现**: 主DN日志最后显示大量 'could not write block xx of temporary file: No space left on device' 和 'PANIC: could not write to file "pg_xlog/...": No space left on device' 错误，随后进程终止。使用df -h命令检查磁盘空间，发现/data分区使用率为100%。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-04
**排除的假设**: C3-RC-03（表膨胀）：通过gsql连接备DN（因主DN已挂）查询dbe_perf.stat_user_tables，未发现异常膨胀的表。C3-RC-05（日志无限增长）：检查pg_log目录大小正常，且日志已按策略轮转。

### 根因确认 [T+15m]

定位占用/data分区空间的主要目录。发现备份目录/data/backup/体积异常庞大。

**确认根因**: C3-RC-04
**证据**: 执行 `du -sh /data/backup/*` 发现该目录下存在大量以日期命名的全量备份文件（如 basebackup_2024-01-01.tar.gz），最早的文件可追溯到60天前。检查备份脚本（/opt/scripts/backup.sh），发现脚本只执行 `gs_basebackup -D /data/backup/basebackup_$(date +%Y-%m-%d)` 和打包操作，但没有任何删除旧备份文件的逻辑。结合磁盘空间耗尽的时间点与每日备份任务执行时间，确认是备份文件累积导致磁盘空间耗尽。

### 修复措施

1. 紧急清理过期的备份文件以释放磁盘空间。2. 启动主DN进程，恢复集群服务。3. 修改备份脚本，增加保留策略（如只保留最近7天的备份）。

**修复操作**:

- ssh node1 "find /data/backup -name 'basebackup_*.tar.gz' -mtime +7 -delete"
- ssh node1 "cm_ctl start -n dn_6001"
- 修改 /opt/scripts/backup.sh，在备份命令后添加清理旧文件的命令
