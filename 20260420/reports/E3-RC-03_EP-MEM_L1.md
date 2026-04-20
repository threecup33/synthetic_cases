# 物理备份操作触发OOM，根因为目标节点内存资源不足

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-03_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-03 — 目标节点资源不足（磁盘/内存） |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `maintenance_work_mem` = `2GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-03 | RC | 目标节点资源不足（磁盘/内存） | root_cause |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-03** → **OB-020**: 在执行 gs_basebackup 进行物理备份时，该工具需要在内存中缓存和压缩数据页，导致数据库进程内存需求激增。由于目标节点物理内存总量不足，操作系统被迫将大量内存页交换（swap）到磁盘，以腾出物理内存空间，从而引发 swap 使用率持续上升。
- **OB-020** → **OB-019**: 持续的高 swap 使用率导致系统 I/O 负载剧增，内存访问性能急剧下降。当系统内存压力达到极限，且无法通过 swap 进一步缓解时，Linux 内核的 OOM Killer 被触发，选择并终止占用内存最多的进程（通常是 gaussdb 主进程或 gs_basebackup 进程），以释放内存防止系统完全僵死。

## 诊断过程

### 告警触发 [T+0m]

DBA 在凌晨执行数据库物理备份任务后不久，收到操作系统告警，提示节点内存耗尽，OOM Killer 被触发。同时，监控显示数据库主节点连接中断，业务应用报错。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

DBA 登录故障节点，首先检查数据库进程状态，发现 gaussdb 进程已消失。查看系统日志 /var/log/messages，确认了 OOM Killer 的 kill 记录。随后检查备份任务日志，发现 gs_basebackup 进程在 OOM 发生前仍在运行。

**观察到的现象**: OB-019

**执行的命令**:

```sql
tail -100 /var/log/messages | grep -i oom
```

```sql
ps aux | grep gaussdb
```

```sql
cat /path/to/backup_log/gs_basebackup_*.log
```

**关键发现**: 系统日志显示 'Out of memory: Killed process XXXX (gaussdb)'。备份日志显示 gs_basebackup 进程在报错前正在执行数据页的读取和压缩。

**考虑的假设**: C2-RC-02, C2-RC-05
**排除的假设**: C2-RC-02 (work_mem过大致并发内存消耗): 通过 gsql 连接备库查询 dbe_perf.session_memory，未发现异常高的 work_mem 使用会话。, C2-RC-05 (大量并发hash join同时持有内存): 检查 dbe_perf.session_stat 和 pg_stat_activity，备份时段业务负载很低，没有大量复杂查询。

### 根因确认 [T+15m]

DBA 进一步分析 OOM 发生前的系统资源监控历史数据，发现关键线索。

**执行的命令**:

```sql
sar -r -s "02:00:00" -e "02:30:00"
```

```sql
free -h
```

```sql
df -h /path/to/backup
```

**确认根因**: E3-RC-03
**证据**: sar 历史数据显示，在 OOM 发生前约 10 分钟，即 gs_basebackup 启动后，swap 使用率从接近 0% 开始直线上升直至 80% 以上（OB-020），随后物理内存使用率触及 100%。同时，检查备份目标路径磁盘空间充足，排除磁盘满问题。结合备份进程的内存需求（需缓存和压缩大量数据页）和该节点总物理内存仅为 64GB（其中 shared_buffers 已配置 32GB），确认根因是执行 gs_basebackup 这一运维操作时，目标节点的物理内存资源不足以支撑该操作的内存峰值需求，导致系统内存耗尽并触发 OOM Killer。

### 修复措施

修复措施

**修复操作**:

- 1. 重启数据库主节点进程：使用 `gs_ctl start -D /gaussdb/data -Z primary` 恢复数据库服务。
- 2. 调整备份策略：将物理备份任务调度到拥有更大内存（如 128GB）的专用备份服务器上执行，使用 `gs_basebackup -h <primary_ip> -p <port> -D /backup/path` 进行远程备份。
- 3. 优化备份参数：在内存受限的环境中，为 gs_basebackup 命令增加 `-c fast` 选项以使用快速压缩（减少CPU和内存开销），或使用 `-F tar` 格式减少内存中的缓存。
- 4. 加强监控：在运维操作执行前，增加对目标节点内存、swap 使用率的预检查脚本。
