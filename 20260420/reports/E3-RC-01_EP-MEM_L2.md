# 磁盘扩容前置检查缺失导致磁盘满与OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `archive_command` = `cp %p /new_disk/pg_archivedir/%f`
  - `data_directory` = `/data/openGauss/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-01** → **OB-024**: 运维人员在执行在线扩容（增加数据盘）操作前，未检查目标磁盘的挂载点是否已存在且被其他进程占用。扩容脚本直接向一个已挂载且正在被系统使用的目录写入大量数据，导致该磁盘空间被迅速占满。
- **OB-024** → **OB-025**: 磁盘使用率达到100%后，数据库的WAL（Write-Ahead Logging）日志无法被正常归档和清理。由于归档命令因磁盘满而失败，WAL日志在pg_xlog目录下持续堆积，导致WAL目录大小异常增长，进一步加剧了磁盘空间压力。
- **OB-025** → **OB-019**: WAL日志无法写入，导致数据库后端进程（如backend、checkpointer）在尝试分配内存进行WAL缓冲或处理时，因系统内存压力过大而触发Linux内核的OOM Killer。OOM Killer选择并终止了占用内存较多的数据库进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出主机内存告警，随后数据库主节点出现连接中断。登录服务器后，在/var/log/messages中发现内核日志记录“Out of memory: Killed process xxx (gaussdb)”。数据库服务进程被OOM Killer终止，导致集群主节点宕机，触发主备切换。

**观察到的现象**: OB-019

### 排查过程 [T+10m]

首先检查备库状态，确认备库已成功升主。然后登录原主节点，尝试重启数据库。使用gs_ctl start命令启动失败，日志显示无法创建新的WAL文件。检查系统资源。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
df -h
```

```sql
du -sh /data/openGauss/data/pg_xlog/
```

```sql
tail -100 /data/openGauss/data/pg_log/postgresql-*.log
```

```sql
grep -i 'archive' /data/openGauss/data/postgresql.conf
```

**关键发现**: 发现/data分区使用率为100%。其中，/data/openGauss/data/pg_xlog目录大小异常，占用了数十GB空间。数据库日志中频繁出现“could not archive file "xxx": No space left on device”错误。同时注意到，/new_disk目录（配置的归档路径）也显示100%使用率。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01：归档进程阻塞通常表现为单个WAL文件无法归档，但不会导致整个归档目标盘被写满。检查发现归档命令本身并未挂起。, C3-RC-06：主备复制延迟确实会导致WAL保留，但当前备库已升主，原主库为独立节点，不存在复制关系，因此该原因不成立。

### 根因确认 [T+30m]

调查/new_disk磁盘被写满的原因。发现该磁盘在约1小时前执行过在线扩容操作，以增加数据库存储空间。检查扩容脚本和操作记录。

**确认根因**: E3-RC-01
**证据**: 查阅运维操作日志，发现执行扩容的脚本中，在将新的物理磁盘分区挂载到/new_disk之前，未检查该路径是否已被占用。实际上，/new_disk是数据库配置文件postgresql.conf中指定的archive_command的目标路径，且一直处于被归档进程使用的状态。扩容脚本直接格式化并挂载新分区到/new_disk，覆盖了原有的文件系统，但并未迁移或清理原归档目录下的历史WAL文件。随后，数据库持续产生WAL并尝试归档，与扩容脚本写入的数据共同迅速耗尽了该磁盘空间，最终引发连锁反应。这就是典型的前置环境条件（挂载点检查）未通过导致的故障。

### 修复措施

1. 紧急清理磁盘空间：首先在/new_disk上清理出部分空间（移走扩容测试数据）。2. 修正归档路径：临时修改原主库的archive_command，指向一个有足够空间的新目录。3. 启动数据库：使用gs_ctl start启动原主库，使其作为备库重新同步数据。4. 规范运维流程：修订扩容脚本，强制增加前置检查步骤，包括目标挂载点是否空闲、目标目录是否被关键进程使用等，并在操作前进行备份和确认。

**修复操作**:

- 清理/new_disk上的非归档文件
- 修改postgresql.conf中的archive_command为临时路径
- 执行gs_ctl start -D /data/openGauss/data -M standby
- 审核并更新运维自动化脚本的检查清单
