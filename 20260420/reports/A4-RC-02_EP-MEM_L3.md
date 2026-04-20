# CN节点磁盘满引发WAL写入阻塞，间接导致系统OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /backup/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **A4-RC-02** → **OB-024**: CN节点数据盘被WAL日志、临时文件等占满，导致磁盘使用率监控告警。
- **OB-024** → **OB-025**: 磁盘满的直接原因是WAL目录（pg_xlog）持续增长，无法被归档或清理，占用了大量空间。
- **OB-025** → **OB-020**: 磁盘满导致数据库进程无法写入新的WAL日志，进程I/O阻塞，系统开始将内存中的脏页交换到swap分区，swap使用率持续上升。
- **OB-020** → **OB-022**: 大量内存页被换出，进程的常驻内存（RSS）下降，但虚拟内存（VSZ）仍高，表现为进程的‘other’内存（如页表、内核数据结构）使用率相对升高，系统整体内存压力巨大。
- **OB-022** → **OB-019**: 系统内核因内存压力过大，触发OOM Killer，选择并终止占用内存较大的进程以释放内存，通常包括数据库后台进程或应用连接。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-019, OB-020
- 排除证据: 通过检查操作系统日志（/var/log/messages）和数据库日志（pg_log），发现OOM Killer杀死的进程是随机的高内存进程（如gs_clean），而非CN主进程（gaussdb）。CN主进程在OOM事件后仍在运行，但状态异常。同时，检查CN进程内存使用（通过top和gsql查询pg_stat_activity的query_mem字段）并未发现单个查询或进程内存异常暴涨，排除了应用层内存泄漏或大查询导致OOM的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1) CN-01节点触发OOM Killer事件；2) 该节点swap使用率在10分钟内从5%飙升至85%。应用反馈连接该CN节点的业务查询大量超时（OB-004）。

**观察到的现象**: OB-019, OB-020, OB-004

### 排查过程 [T+10m]

DBA登录故障CN节点进行排查。首先怀疑是数据库进程内存泄漏或大查询导致OOM（A4-RC-01）。

**观察到的现象**: OB-005

**执行的命令**:

```sql
grep -i 'killed process' /var/log/messages
```

```sql
top -c -p `pidof gaussdb`
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, query_start, state, query_mem/1024/1024 as mem_mb, query FROM dbe_perf.session_statistics ORDER BY query_mem DESC LIMIT 10;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_activity WHERE state != 'idle';"
```

**关键发现**: 1) 系统日志显示OOM Killer杀死的是`gs_clean`进程和几个Java应用进程，gaussdb主进程仍在。2) CN主进程CPU使用率很低，但`top`显示其VIRT很高，RES较低。3) 数据库内未发现异常占用内存的活跃查询。这初步排除了A4-RC-01。同时发现通过gsql执行简单查询（如`SELECT 1;`）也异常缓慢，甚至超时。

**考虑的假设**: A4-RC-01
**排除的假设**: A4-RC-01 (证据：OOM未杀死CN主进程，且无异常内存查询)

### 排查过程 [T+25m]

排除内存问题后，转向检查I/O和存储。发现简单的`ls`命令在数据目录下执行都很慢，怀疑磁盘故障或已满。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
df -h
```

```sql
du -sh /gaussdb/data/db1/pg_xlog/
```

```sql
ls -la /backup/archive/ | tail -20
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

**关键发现**: 1) 数据盘`/gaussdb`使用率100%。2) WAL目录`pg_xlog`大小超过300GB，远超正常范围。3) 归档目录`/backup/archive`最近24小时无新文件，且该目录所在磁盘并未满。4) 数据库日志中有大量"WARNING: could not write to file \"pg_xlog/...\": No space left on device"和"WAL writer process"等待写入的报错。

### 根因确认 [T+40m]

综合所有证据，确认根因。归档命令因目标存储网络或权限问题早已失败（但未配置监控），导致WAL日志在`pg_xlog`目录下无限堆积。磁盘被写满后，数据库任何需要写WAL的操作（包括用户查询）都被阻塞。系统将内存换出到swap，最终触发OOM Killer。

**确认根因**: A4-RC-02
**证据**: 1) 磁盘使用率100%与WAL目录异常增长直接关联。2) 数据库日志明确记录因磁盘空间不足导致WAL写入失败。3) 归档目录无新文件证实归档失败是WAL堆积的起点。4) OOM是磁盘I/O阻塞引发内存换出的最终结果，而非初始原因。

### 修复措施

1. 紧急清理：临时移动或删除部分较早的、已归档确认的WAL文件（在确保有备份的前提下），释放部分空间。2. 修复归档：检查并修复归档命令（`archive_command`）的执行环境（网络、权限、目标磁盘空间）。3. 重启CN服务：空间释放后，重启该CN节点的数据库服务，恢复WAL正常写入和归档。4. 加强监控：添加对归档成功与否、WAL目录大小、数据盘使用率的监控告警。

**修复操作**:

- 手动清理部分旧WAL文件释放空间
- 修复archive_command配置并测试成功
- 使用`cm_ctl restart -n cn1`重启CN节点
- 配置归档失败和磁盘使用率>90%的告警
