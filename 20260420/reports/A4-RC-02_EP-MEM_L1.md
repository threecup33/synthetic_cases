# CN节点磁盘满引发OOM Killer，导致集群查询响应异常

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_log_directory` = `/gaussdb/data/dn1/pg_xlog`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点的数据盘（包含WAL目录）被大量临时文件或日志占满，导致磁盘使用率迅速达到100%。
- **OB-024** → **OB-019**: 磁盘满导致数据库进程（如WAL writer）无法写入新的WAL日志，进程因I/O错误而频繁重试并申请内存，同时操作系统因无法将内存页交换到磁盘而内存耗尽，最终触发OOM Killer强制终止进程以释放内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中一个CN节点的内存使用率急剧下降，并伴随有OOM Killer事件日志。同时，从该CN节点发起的业务查询大量超时或连接被拒绝。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA首先登录告警CN节点，检查系统日志确认OOM Killer杀死了数据库关键进程。随后检查数据库进程状态和资源使用情况。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE state != 'idle';"
```

```sql
df -h /gaussdb
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog/* | sort -rh | head -20
```

**关键发现**: 1. 系统日志确认postgres进程因OOM被kill。2. gsql连接失败，提示无法连接到服务器。3. `df -h`显示`/gaussdb`挂载点使用率为100%。4. `du`命令发现`pg_xlog`目录下存在大量未归档的WAL日志文件，且`pg_xlog`子目录`archive_status`中存在大量`.ready`文件，表明归档命令长期失败，导致WAL无法被清理。

**考虑的假设**: A4-RC-01, C2-RC-02
**排除的假设**: A4-RC-01 (CN进程OOM崩溃)：虽然现象是OOM，但根本诱因是磁盘满导致进程行为异常和内存回收失败，而非单纯的进程内存泄漏或配置错误。, C2-RC-02 (work_mem过大致并发内存消耗)：检查数据库参数`work_mem`配置为默认值，且当时并无异常大量复杂查询运行，排除了该原因。

### 根因确认 [T+15m]

进一步排查磁盘满的原因，发现是配置的WAL归档命令因存储端故障长期执行失败，且未设置归档超时或失败告警，导致WAL日志在`pg_xlog`目录下无限堆积，最终写满磁盘。

**确认根因**: A4-RC-02
**证据**: 1. 检查`postgresql.conf`中`archive_command`配置，其指向一个已失效的NFS路径。2. 查询`pg_stat_archiver`视图（通过在其他正常节点连接），确认`last_failed_time`持续有值且`failed_count`巨大。3. 磁盘满后，尝试手动创建小文件失败，确认无可用空间。CN节点作为协调节点，其WAL写入失败直接影响事务提交和进程运行，进而引发内存连锁反应。

### 修复措施

紧急清理磁盘空间，修复归档配置，重启CN节点服务。

**修复操作**:

- 1. 临时清理`pg_xlog`目录中较早的、已确认在备库完成回放的WAL日志文件（在评估可清理范围后操作）。
- 2. 修复`archive_command`配置，指向正确的可用归档存储，并设置合理的超时。
- 3. 调整`postgresql.conf`中的`wal_keep_segments`参数，防止未归档日志过快积累。
- 4. 使用`cm_ctl`命令重启故障CN节点：`cm_ctl restart -n cn1`。
- 5. 验证CN节点重启后状态及归档恢复情况：`gsql -c 'SELECT * FROM pg_stat_archiver;'`。
- 6. 建立对归档失败和磁盘使用率的常态化监控告警。
