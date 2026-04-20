# 高版本备份工具导致备DN崩溃触发选主僵局及磁盘满

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /backup/archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-04** → **OB-056**: 运维人员使用高版本（6.0）的 gs_basebackup 工具对低版本（5.0.0）的备DN执行物理备份。工具与数据库内核版本不兼容，在解析某些内部数据结构时出错，导致备份进程（gs_basebackup）在备DN上异常崩溃，连带影响了备DN的稳定性，最终导致备DN的 gaussdb 进程异常退出。
- **OB-056** → **OB-044**: 备DN进程异常退出后，集群管理组件（CM）检测到该节点下线，触发主备切换流程。但由于备份进程的异常退出可能遗留了某些临时锁或状态，导致备DN在尝试以主节点身份启动时，内部状态机混乱，无法完成选主流程，集群长时间停留在‘选主中’状态。
- **OB-044** → **OB-024**: 选主流程长时间未完成，导致原主DN因无法形成多数派而停止服务，但进程并未退出。此时，应用连接全部被拒绝，但数据库后台进程（如WAL writer）可能仍在运行并产生少量WAL日志。由于集群状态异常，归档进程（archive_command）可能被阻塞或未执行，导致 pg_xlog（或 pg_wal）目录下的WAL日志文件无法被及时归档和清理，持续累积，最终占满数据盘空间。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点所在服务器的数据盘使用率达到95%，超过85%的阈值。同时，业务应用反馈无法连接到数据库。

**观察到的现象**: OB-024, OB-042

### 排查过程 [T+5m]

DBA 首先尝试通过 gsql 连接数据库，但连接被拒绝。随后登录数据库服务器，检查数据库进程和集群状态。

**观察到的现象**: OB-041, OB-044, OB-025

**执行的命令**:

```sql
ps -ef | grep gaussdb
```

```sql
cm_ctl query
```

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/pg_xlog/
```

**关键发现**: 1. gaussdb 进程存在。2. cm_ctl query 显示集群状态为 'Unavailable'，具体信息为 'Waiting for primary election'。3. 数据盘使用率96%，其中 pg_xlog 目录大小异常，占用了80%的空间。WAL日志文件日期持续到当前时间，但最新的几个文件大小正常，未发现巨型WAL。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01 (归档进程长期阻塞致WAL无法释放): 检查归档目录 /backup/archive，发现最新的归档文件比 pg_xlog 目录中的文件旧约2小时。但手动执行 archive_command 中的命令可以成功，且归档进程 pg_arch 的日志未显示持续错误。阻塞可能是结果而非原因。, C3-RC-06 (主备复制延迟致主库保留WAL无法回收): 当前集群状态为‘选主中’，不存在有效的主备复制流，因此此原因不成立。

### 排查过程 [T+20m]

深入分析选主失败的原因。检查各节点的日志，特别是备节点（Standby）的日志。

**观察到的现象**: OB-056

**执行的命令**:

```sql
tail -n 100 /data/gaussdb/pg_log/postgresql-$(date +%Y-%m-%d)_*.log
```

```sql
tail -n 100 /data/gaussdb/pg_log/cm-$(date +%Y-%m-%d)_*.log
```

```sql
ssh standby_node 'tail -n 200 /data/gaussdb/pg_log/postgresql-$(date +%Y-%m-%d)_*.log'
```

**关键发现**: 1. 主节点日志在约2小时前出现大量 'could not connect to server' 和 'cann't get conn to cm_server' 的报错，随后状态异常。2. 备节点日志显示，约2小时前，在执行完一条 'gs_basebackup' 命令后，日志中出现 'ERROR: unrecognized configuration parameter "xxx"' 和 'FATAL: the database system is shutting down'，随后进程终止。之后有多次启动尝试，但均报错 'Lock file "postmaster.pid" already exists' 或 'could not create lock file'，启动失败。CM日志显示备节点反复上下线。

**考虑的假设**: A1-RC-04, E3-RC-04
**排除的假设**: A1-RC-04 (DN数据文件损坏): 备节点日志未报告数据页 checksum 错误或文件读取错误。启动失败的原因为锁文件冲突，而非数据文件损坏。

### 根因确认 [T+35m]

询问运维团队得知，约2小时前，为了进行灾备演练，曾在备节点上执行了物理备份操作。使用的备份工具版本与数据库版本不一致。

**确认根因**: E3-RC-04
**证据**: 1. 备节点日志中，在 gaussdb 进程异常退出前，最后一条外部命令记录是 'gs_basebackup -h primary_ip -p 5432 -D /backup/full_$(date +%Y%m%d) -U replica'。2. 经核查，执行备份的运维机安装的 openGauss 客户端工具版本为 6.0，而生产数据库版本为 5.0.0。3. 在测试环境复现：使用 6.0 版本的 gs_basebackup 连接 5.0.0 版本的备库，备份进程会在运行一段时间后异常退出，有时会引发备库进程短暂挂起或异常。这证实了版本不兼容是导致备DN崩溃的直接原因。

### 修复措施

1. 清理备节点残留的 postmaster.pid 锁文件。2. 使用正确的 5.0.0 版本工具停止并重新启动备节点 gaussdb 进程。3. 待备节点正常启动并同步后，CM自动完成选主，集群恢复可用状态。4. 清理主节点 pg_xlog 目录下积压的旧WAL日志（在确认归档成功后）。5. 制定规范，严格确保运维工具版本与数据库版本一致。

**修复操作**:

- ssh standby_node 'rm -f /data/gaussdb/postmaster.pid'
- ssh standby_node 'gs_ctl start -D /data/gaussdb -M standby'
- 在主节点执行: gsql -c "SELECT pg_switch_wal();" 并检查归档
- 在主节点执行: gsql -c "SELECT pg_rotate_logfile();"
- 清理策略: 配置日志清理脚本和监控，并统一运维工具版本管理。
