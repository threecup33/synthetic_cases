# 备库执行gs_basebackup时因目标磁盘空间不足触发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-MEM_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `64`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-03** → **OB-024**: 运维操作（如gs_basebackup）的目标节点磁盘空间不足，导致数据文件写入时磁盘使用率迅速达到或超过预设阈值。
- **OB-024** → **OB-025**: 磁盘空间不足导致WAL日志无法被正常归档或清理，WAL发送进程持续生成新WAL日志，但旧的WAL日志因空间不足无法删除，造成WAL目录大小异常增长。
- **OB-025** → **OB-019**: WAL目录异常增长持续消耗文件系统缓存（page cache），同时数据库进程（如WAL sender）因I/O阻塞可能申请更多内存。在磁盘已满的情况下，系统无法通过交换（swap）缓解内存压力，最终触发OOM Killer杀死占用内存最多的进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出告警，显示备库（Standby）节点操作系统内存不足，并触发了OOM Killer。随后，备库上的gs_basebackup进程异常终止，主备复制状态显示异常。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA登录备库节点，首先检查系统日志（/var/log/messages）确认OOM事件，发现被杀死的是gs_basebackup进程。随后检查数据库进程状态和磁盘空间。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
tail -100 /var/log/messages | grep -i "killed process"
```

```sql
df -h /data /archive
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, application_name, state, query FROM pg_stat_activity WHERE application_name LIKE '%basebackup%';"
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_replication;"
```

**关键发现**: 1. 系统日志确认gs_basebackup进程因OOM被杀死。2. `/data`目录（数据库数据目录）使用率已达99%，`/archive`目录（WAL归档目录）使用率100%。3. pg_stat_activity中无活跃的gs_basebackup进程。4. 主备复制连接存在，但备库replay_lsn落后。

**考虑的假设**: C2-RC-02, C3-RC-01
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗)：检查数据库参数work_mem配置为默认值，且当时并无高并发复杂查询运行，内存使用模式不符合。, C3-RC-01 (归档进程长期阻塞致WAL无法释放)：检查发现archive_command配置正确，但归档目录`/archive`已满，导致命令执行失败，WAL无法被清理，这是磁盘满导致的结果，而非阻塞的原因。

### 根因确认 [T+20m]

深入分析磁盘空间消耗的来源。发现运维人员在执行gs_basebackup创建新的备库实例时，未检查目标路径`/data`的剩余空间。备份进程开始后，大量数据文件写入迅速耗尽了本已紧张的磁盘空间。

**确认根因**: E3-RC-03
**证据**: 1. 通过`du -sh /data/pg_xlog`和`ls -lh /archive/`命令确认，WAL目录和归档目录因磁盘满而堆积了大量文件。2. 查询备份日志`/data/pg_log/`，发现gs_basebackup在失败前报错"could not write to file \"/data/base/...\": No space left on device"。3. 运维记录显示，执行`gs_basebackup -D /data/new_standby -h primary_host -p 26000 -U replica`命令前，未对`/data`文件系统进行剩余空间检查。

### 修复措施

清理磁盘空间，重新规划备份存储，并完善运维检查清单。

**修复操作**:

- 1. 紧急清理`/archive`目录下已确认同步到磁带库的早期WAL归档文件，释放部分空间。
- 2. 扩容`/data`文件系统或迁移部分历史数据至其他存储。
- 3. 在运维操作手册中增加强制步骤：执行gs_basebackup等占用大量磁盘空间的操作前，必须使用`df -h`命令确认目标路径有充足空间（建议大于源库数据目录大小的1.2倍）。
- 4. 重新执行gs_basebackup操作，并监控磁盘空间使用情况。
