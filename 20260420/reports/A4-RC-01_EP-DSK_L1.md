# CN节点OOM崩溃导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `32GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或work_mem配置不当，导致其内存使用量持续增长，最终超过操作系统物理内存限制，触发Linux内核的OOM Killer机制。
- **OB-019** → **OB-024**: OOM Killer强制终止CN进程后，CN节点异常退出，导致其管理的WAL日志（pg_xlog）和临时文件（pg_tblspc）等无法被正常清理，这些残留文件持续占用磁盘空间，使得磁盘使用率超过告警阈值。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中CN-01节点的磁盘使用率达到95%，超过设定的90%阈值。告警信息显示为`/data/gaussdb`目录空间不足。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录CN-01节点，首先检查磁盘空间占用情况，发现`/data/gaussdb/pg_xlog`和`/data/gaussdb/pg_tblspc`目录下存在大量未清理的文件。尝试连接CN-01的数据库端口失败。通过`cm_ctl query`命令查看集群状态，发现CN-01状态为`Down`。

**观察到的现象**: OB-024, OB-056

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/pg_xlog /data/gaussdb/pg_tblspc
```

```sql
gsql -p 25308 -d postgres -c "select 1;"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. `/data/gaussdb`分区使用率95%。2. `pg_xlog`目录下存在大量时间戳为昨天的WAL文件。3. `pg_tblspc`目录下存在大量临时文件。4. 无法连接到CN-01的数据库。5. `cm_ctl`显示CN-01状态为`Down`，其他节点正常。

**考虑的假设**: C3-RC-05, A4-RC-02
**排除的假设**: C3-RC-05 (日志文件无限增长)：检查`pg_log`目录大小正常，且CN已宕机，非日志滚动问题。A4-RC-02 (CN磁盘满致WAL写入失败)：磁盘满通常是WAL无法写入的结果，但本案例中CN已宕机，且残留WAL文件时间戳早于宕机时间，表明是宕机后WAL未被清理，而非写入失败导致宕机。

### 根因确认 [T+25m]

检查操作系统日志`/var/log/messages`，发现CN-01进程被OOM Killer终止的记录。进一步分析CN-01宕机前的内存监控，发现其RSS内存使用量在宕机前半小时内从10GB持续线性增长至接近节点物理内存上限(64GB)。

**确认根因**: A4-RC-01
**证据**: 1. 操作系统日志中存在条目：`kernel: Out of memory: Kill process 12345 (gaussdb) score 999`。2. 历史监控图表显示CN-01进程内存使用量在崩溃前持续异常增长，而其他CN节点内存使用平稳。3. 结合`pg_tblspc`下大量临时文件，推测是某个复杂查询或并发查询消耗了大量`work_mem`，导致进程总内存超限。

### 修复措施

1. 临时清理CN-01节点残留的WAL和临时文件，释放磁盘空间。2. 调整CN节点的`work_mem`参数，从64MB降低至32MB，并设置`statement_mem`限制单个语句内存。3. 重启CN-01节点（`cm_ctl start -n CN-01`）。4. 对业务侧进行慢SQL审计，优化消耗大量内存的查询语句。

**修复操作**:

- rm -f /data/gaussdb/pg_xlog/0000* (谨慎操作，确认为旧文件后执行)
- gs_guc reload -Z coordinator -N CN-01 -I all -c "work_mem=32MB"
- cm_ctl start -n CN-01
- 使用dbe_perf.statement_history分析历史SQL
