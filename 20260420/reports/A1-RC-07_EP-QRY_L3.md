# 分布式GaussDB集群因文件系统损坏导致多数派DN下线引发查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `cstore_buffers` = `256MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-07** → **OB-054**: 文件系统元数据损坏导致数据库进程在启动时尝试读取或写入数据目录（如pg_xlog、base目录）时，底层文件系统调用（如open、read、write）返回I/O错误，进程日志中记录相关错误。
- **OB-054** → **OB-056**: 由于无法从损坏的文件系统中正确读取数据文件或WAL日志，DN进程在启动阶段或运行中遇到致命I/O错误，进程无法继续运行，触发异常退出（如SIGABRT或直接崩溃）。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN进程状态。DN进程异常退出后，CM无法收到该DN的心跳响应，连续多次超时后，CM判定该DN节点下线，并更新集群状态。
- **OB-040** → **OB-041**: 在分布式部署（如3副本）中，当CM检测到超过半数（多数派）的DN因同一根因（文件系统损坏）相继下线后，集群无法满足数据一致性和可用性要求，CM将集群状态标记为不可用（Unavailable），拒绝所有读写请求。
- **OB-041** → **OB-004**: 集群进入不可用状态后，客户端发起的任何查询请求都无法被正常处理。CN节点要么无法连接到可用的DN，要么收到来自CM的集群不可用指令，导致所有查询请求要么连接失败，要么在等待集群恢复时超时，从应用视角看就是响应时间异常升高直至超时失败。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查操作系统日志（/var/log/messages）和数据库日志（pg_log/），未发现OOM Killer记录或进程因内存不足（Out of memory）被终止的日志。使用gsql连接尚存的DN，查询dbe_perf.session_memory视图，未发现异常高的内存使用会话。CM日志显示DN是快速异常退出，而非内存缓慢增长后触发限制。

## 诊断过程

### 告警触发 [T+0m]

应用监控告警显示核心业务接口平均响应时间从50ms飙升至5秒以上，大量请求超时。用户投诉无法完成交易。DBA尝试通过gsql执行一个简单的SELECT COUNT(*) FROM transaction_log; 查询也长时间无返回，最终超时。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先检查集群状态和数据库连接。发现部分业务查询卡在‘idle in transaction’状态，但更严重的是新的连接建立缓慢。使用cm_ctl query命令查看集群状态。

**观察到的现象**: OB-041, OB-040

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -h localhost -p 25308 -d postgres -c "SELECT * FROM pg_stat_activity WHERE state <> 'idle';"
```

```sql
gsql -h localhost -p 25308 -d postgres -c "SELECT nodename, node_port, state FROM pgxc_node;"
```

**关键发现**: cm_ctl query显示集群状态为‘Unavailable’。pgxc_node视图显示3个DN中的2个状态为‘Down’。pg_stat_activity显示大量活跃查询状态为‘fastpath function call’，这通常是CN在等待DN响应。初步判断是DN节点故障导致集群不可用。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-07
**排除的假设**: A1-RC-01：检查了操作系统和数据库日志，无内存不足证据；A1-RC-02：通过ping和ssh测试，网络连通性正常，且故障DN与正常DN不在同一物理机或交换机下，非典型网络分区。

### 根因确认 [T+25m]

DBA登录到两个故障DN所在服务器，尝试手动启动DN进程并检查日志。首先检查数据库进程是否存在，然后尝试查看数据库日志。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

```sql
sudo systemctl status gaussdb@dn1
```

```sql
sudo journalctl -u gaussdb@dn1 --no-pager -n 50
```

```sql
ls -la /gaussdb/data/dn1/base/
```

**确认根因**: A1-RC-07
**证据**: 1. 故障DN进程不存在。2. 数据库日志最后几行显示‘PANIC: could not open file "/gaussdb/data/dn1/pg_xlog/0000000100000001000000A5": Input/output error’。3. 操作系统日志（journalctl）显示更早时间有内核报错‘EXT4-fs error (device sdb1): ext4_find_entry: reading directory lblock 0’。4. 尝试执行‘ls -la /gaussdb/data/dn1/’命令时，部分目录列表卡住，使用‘strace ls’发现卡在‘getdents64’系统调用。这明确指向文件系统损坏。进一步得知，该服务器在前一天非正常断电后，未进行文件系统检查（fsck）。

### 修复措施

由于是文件系统损坏且涉及多数派DN，需停机修复。遵循高可用流程，在确认备份可用后，进行修复。

**修复操作**:

- 1. 通过CM强制停止整个集群：cm_ctl stop。
- 2. 卸载损坏的文件系统：umount /gaussdb/data。
- 3. 在单用户模式下对损坏的磁盘分区执行文件系统检查与修复：fsck -y /dev/sdb1。
- 4. 重新挂载文件系统：mount /dev/sdb1 /gaussdb/data。
- 5. 由于文件系统修复可能导致部分数据文件不一致，从最近的全量备份（gs_basebackup生成）和归档WAL日志进行PITR恢复损坏的DN数据目录。
- 6. 使用cm_ctl start启动集群，并密切监控数据同步状态。
- 7. 验证业务查询恢复正常。
