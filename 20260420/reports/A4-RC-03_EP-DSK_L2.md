# CN网络中断致WAL堆积触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `archive_mode` = `on`
  - `archive_command` = `'cp %p /archive/%f'`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-03** → **OB-025**: CN节点与所有DN节点的网络连接中断，导致CN无法向DN发送查询请求。CN节点上所有需要访问DN的会话（包括后台进程）均被阻塞，无法正常提交或回滚事务。这些被阻塞的事务会持续持有其产生的WAL日志，导致WAL日志无法被归档或清理，从而在CN节点的pg_xlog目录下持续累积。
- **OB-025** → **OB-027**: WAL日志是数据库变更的记录，其大小计入数据库总大小。当WAL目录因日志无法清理而异常增长时，通过pg_database_size()函数查询到的数据库大小也会随之突增，因为该函数统计的是数据目录下所有文件的总大小。
- **OB-027** → **OB-024**: 数据库文件（主要是WAL日志）的持续增长，直接占用了所在磁盘分区的存储空间。当增长速率超过磁盘容量或监控阈值时，就会触发磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群中一个CN节点（cn1）的根分区磁盘使用率超过90%阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录cn1节点，首先检查是哪个目录占用了大量空间。发现是数据库数据目录下的pg_xlog子目录异常巨大。随后检查数据库大小和WAL日志状态。

**观察到的现象**: OB-025, OB-027

**执行的命令**:

```sql
df -h /gaussdb/data
```

```sql
du -sh /gaussdb/data/db1/pg_xlog
```

```sql
gsql -p 25308 -d postgres -c "SELECT pg_database_size('db1');"
```

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_stat_archiver;"
```

```sql
gsql -p 25308 -d postgres -c "SELECT count(*) FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 25308 -d postgres -c "SELECT pid, state, query FROM pg_stat_activity WHERE state = 'active' AND application_name != 'WALSender';"
```

**关键发现**: 1. /gaussdb/data/db1/pg_xlog目录占用超过200GB。2. pg_database_size显示db1大小约220GB，远超正常数据量。3. pg_stat_archiver显示last_failed_wal和last_failed_time有值，但当前正在归档的WAL文件正常。4. pg_stat_activity显示大量活跃会话，其查询状态为'active'但无进展，查询内容均为涉及DN的SQL。5. 尝试执行一个简单查询如`SELECT 1;`可以成功，但任何涉及业务表的查询（需要访问DN）均挂起。

**考虑的假设**: C3-RC-01, C3-RC-06
**排除的假设**: C3-RC-01: 归档进程长期阻塞致WAL无法释放。证据：检查pg_stat_archiver，发现归档命令近期有成功记录，且当前无失败，进程状态正常。, C3-RC-06: 主备复制延迟致主库保留WAL无法回收。证据：此节点是CN，不产生需要同步到备库的WAL，且查询pg_stat_get_wal_senders()返回0行，说明它不是主DN。

### 根因确认 [T+20m]

怀疑是CN与DN的网络问题。使用cm_ctl工具检查集群状态，并尝试在CN节点上直接连接DN端口。

**确认根因**: A4-RC-03
**证据**: 1. 执行`cm_ctl query -Cvid`显示所有DN状态为'Normal'，但CN状态显示为'Unknown'或'Abnormal'。2. 在cn1节点上执行`telnet <dn1_ip> <dn_port>`和`ping <dn1_ip>`，发现到所有3个DN节点的网络连接均超时或无法建立。3. 检查操作系统日志`/var/log/messages`，发现在告警触发前有网络设备端口`eth0` link down的记录。确认根因是CN节点与DN集群之间的物理网络链路中断，导致CN与DN连接中断。

### 修复措施

修复网络连接，并清理积压的WAL日志。

**修复操作**:

- 1. 联系网络团队，修复cn1节点到DN子网的网络链路。2. 网络恢复后，CN上被阻塞的会话陆续完成或超时退出。3. 等待一段时间，观察WAL日志是否被正常清理。4. 确认pg_xlog目录大小恢复正常后，清理监控告警。
