# 分布式GaussDB集群因CN节点磁盘满导致WAL写入失败引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -a %p`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘空间被WAL日志、数据文件等占满，导致磁盘使用率监控告警触发。
- **OB-024** → **OB-025**: 磁盘满的直接原因是WAL日志目录（pg_xlog/pg_wal）因归档失败或复制延迟而持续积累，无法被清理，占用大量空间。
- **OB-025** → **OB-056**: 当CN节点（在分布式架构中，CN也承担部分数据存储角色，可视为逻辑DN）的磁盘完全写满时，数据库进程尝试写入新的WAL日志失败，导致数据库进程（gaussdb）因I/O错误而异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳检测发现该CN/DN进程已不存在，连续多次心跳超时后，CM将其标记为下线状态。
- **OB-040** → **OB-041**: 在分布式部署中，若下线的节点是关键多数派成员或导致法定人数不足，CM会判定集群无法提供正常服务，从而将集群状态置为不可用（Unavailable）。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查操作系统日志（/var/log/messages）未发现OOM Killer杀死gaussdb进程的记录。同时，使用gsql连接尚存活的节点，查询dbe_perf.session_memory视图，未发现异常的内存泄漏会话。在故障CN节点上，检查/proc/<pid>/status中进程退出前的VmPeak值，未接近节点物理内存上限。主要证据是df -h显示数据盘使用率为100%，而内存使用率在进程退出前监控显示正常。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控平台告警，显示GaussDB集群状态为“不可用”。所有业务应用连接数据库均失败，返回连接被拒绝错误。CM管理界面显示集群服务异常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl查询集群状态，确认集群进入不可用状态。然后登录各节点，检查数据库进程和资源情况。

**观察到的现象**: OB-040, OB-056, OB-024

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -p 25308 -d postgres -c "select * from pg_stat_activity;"
```

```sql
ps -ef | grep gaussdb
```

```sql
df -h /data/gaussdb/data
```

**关键发现**: cm_ctl显示Node2（CN/DN角色）状态为Down。在Node2上，gaussdb进程不存在。使用df命令发现Node2的/data分区使用率为100%。在尚存活的Node1上，gsql查询显示大量连接处于idle状态，但无活跃业务查询。

**考虑的假设**: A4-RC-01, A4-RC-02
**排除的假设**: A4-RC-01：检查系统日志和内存监控后排除了OOM。

### 根因确认 [T+20m]

聚焦Node2磁盘满问题，深入检查是什么文件占用了空间，以及为何数据库进程会退出。

**确认根因**: A4-RC-02
**证据**: 1. 执行 `du -sh /data/gaussdb/data/pg_xlog/*` 发现WAL目录占用超过200GB，远超正常范围。2. 检查 `pg_log/postgresql-*.log`，发现大量错误日志 'could not write to file "pg_xlog/xxx": No space left on device' 和 'database system is shut down'。3. 检查归档日志，发现 archive_command 配置的远程存储路径在一周前已满，导致归档持续失败，WAL日志无法被清理。4. 在此期间业务产生大量WAL日志，最终耗尽磁盘空间，数据库进程在尝试写入必要WAL时失败并崩溃。

### 修复措施

清理磁盘空间，恢复节点，修复归档问题。

**修复操作**:

- 1. 在Node2上，清理旧的日志文件（pg_log）和临时文件，释放部分空间。
- 2. 联系存储管理员，扩容远程归档存储并清理旧备份，确保archive_command可执行成功。
- 3. 手动执行归档命令，将积压的WAL日志归档。
- 4. 使用cm_ctl start -n Node2启动故障节点。
- 5. 监控集群状态恢复为Normal，并验证业务连接。
- 6. 设置更严格的磁盘空间监控告警，并定期检查归档状态。
