# CN节点磁盘满导致DN进程反复崩溃，最终引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_connections` = `1000`
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点的数据盘（包含WAL目录）被业务数据、日志或临时文件占满，导致文件系统无可用空间。
- **OB-024** → **OB-056**: CN节点磁盘满后，其上的DN进程尝试写入WAL日志时失败（如PANIC日志 'could not write to file "pg_xlog/...": No space left on device'），导致该DN进程异常退出。
- **OB-056** → **OB-041**: 在分布式架构中，一个DN进程异常退出，CM（Cluster Manager）会尝试重启该DN。若重启后因磁盘空间问题再次快速失败，CM可能判定该节点故障。当故障的DN数量达到一定阈值（例如在多数派副本机制下），集群将无法提供读写服务，进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。通过gsql连接任意CN节点均失败，返回连接被拒绝的错误。CM管理界面显示集群状态异常。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录到CM主节点，使用cm_ctl检查集群状态。发现其中一个CN节点（同时也是DN节点）上的DN进程状态反复在“启动”和“停止”间切换，无法稳定运行。检查该节点的数据库日志（pg_log）。

**观察到的现象**: OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl query显示节点Node2（CN/DN角色）的DN实例状态为“Unknown”。该节点的数据库日志末尾频繁出现 'PANIC: could not write to file "pg_xlog/0000000100000001000000A1": No space left on device' 以及随后的进程终止记录。

**考虑的假设**: A4-RC-01, A4-RC-02, A1-RC-03
**排除的假设**: A4-RC-01 (CN进程OOM崩溃)：检查系统日志/var/log/messages，未发现OOM Killer记录。, A1-RC-03 (存储介质硬件故障)：初步磁盘健康检查（smartctl）未报告硬件错误。

### 根因确认 [T+15m]

聚焦于“No space left on device”错误，检查问题节点的磁盘空间使用情况。发现数据盘占用率100%。进一步分析空间占用，发现是WAL目录（pg_xlog）和业务表空间共同占满。

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
du -sh /gaussdb/data/dn1/base/* | sort -rh | head -10
```

**确认根因**: A4-RC-02
**证据**: 1. 命令 `df -h` 显示 `/gaussdb/data` 挂载点使用率100%。2. `du` 命令显示 `pg_xlog` 目录异常巨大（超过配置的max_wal_size），且存在大量未归档的旧WAL文件。同时，部分业务表数据文件也增长迅速。磁盘满直接导致DN进程无法写入新的WAL，触发PANIC并退出，CM反复重启均失败，最终导致集群因关键副本缺失而不可用。

### 修复措施

紧急清理磁盘空间，恢复DN进程，使集群恢复正常。

**修复操作**:

- 1. 临时清理：在问题节点，手动移除部分已确认可清理的旧备份文件和日志（非数据库核心文件）。
- 2. 解决WAL积压：检查归档配置，发现归档命令因目标存储问题已失败多日。修复归档目标存储问题，并手动执行归档命令清理积压的WAL。
- 3. 启动DN：磁盘空间释放后，使用 `cm_ctl start -n Node2` 启动该节点DN进程。
- 4. 监控确认：观察CM状态和集群状态恢复为“Normal”。
- 5. 长期措施：优化归档监控告警，设置磁盘使用率预警，并规划业务表空间扩容。
