# 备库物理备份网络中断引发OOM

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-MEM_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **E3-RC-02** → **OB-005**: DBA在备库执行gs_basebackup进行物理备份时，网络突发中断导致备份进程（gs_basebackup）无法从主库读取WAL流，进程卡在等待网络恢复的状态，表现为长时间running无进展。
- **OB-005** → **OB-019**: 卡住的gs_basebackup进程持续占用大量内存（用于接收和缓存WAL数据），且无法正常退出释放内存。随着备份进程内存占用不断累积，最终触发操作系统OOM Killer，强制终止数据库或其他进程以回收内存。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示备库节点内存使用率超过95%，随后触发OOM Killer告警，系统日志（/var/log/messages）记录内核终止了进程。

**观察到的现象**: OB-019

### 排查过程 [T+5m]

登录备库节点，首先检查数据库进程状态和内存使用情况。

**观察到的现象**: OB-005

**执行的命令**:

```sql
top -c -o %MEM
```

```sql
ps aux | grep gaussdb
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, query, state, query_start, now()-query_start as duration FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC;"
```

**关键发现**: top命令显示一个名为'gs_basebackup'的进程占用内存高达20GB，状态为'S'（睡眠）。数据库会话查询未发现异常长时间运行的SQL。进一步检查发现该gs_basebackup进程已运行超过2小时，而正常情况下备份应在30分钟内完成。

**考虑的假设**: C2-RC-04, B4-RC-02
**排除的假设**: C2-RC-04（进程动态内存持续增长未释放）：检查数据库主进程（gaussdb）内存稳定，无泄漏迹象。, B4-RC-02（大量慢查询长期占用线程）：数据库内无长时间运行的业务查询。

### 根因确认 [T+20m]

聚焦于异常的gs_basebackup进程。检查其启动命令、日志和网络连接状态。

**确认根因**: E3-RC-02
**证据**: 1. 执行 `netstat -anp | grep <gs_basebackup_pid>` 发现该进程与主库IP的TCP连接状态为 `ESTABLISHED` 但长时间无数据收发。
2. 检查备份命令日志 `tail -f /path/to/backup.log`，发现日志停止在 'streaming replication successfully connected to primary' 之后，再无进度更新。
3. 尝试从备库 `ping` 和 `telnet` 主库的备份端口（例如26000），发现网络不通，确认了主备间网络存在中断。网络中断导致gs_basebackup进程阻塞在读取网络流的状态，无法完成也无法退出，内存占用量锁定在高位，最终诱发OOM。

### 修复措施

恢复网络并清理异常进程，优化备份策略。

**修复操作**:

- 1. 联系网络团队修复主备库之间的网络链路。
- 2. 使用 `kill -9 <gs_basebackup_pid>` 强制终止卡住的备份进程以释放内存。
- 3. 网络恢复后，重新执行备份操作。
- 4. 在备份脚本中增加超时机制和网络健康检查，避免类似情况发生。
