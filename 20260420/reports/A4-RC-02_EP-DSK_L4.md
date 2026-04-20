# CN节点磁盘满导致WAL归档失败引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-DSK_L4` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive_path/%f`
  - `autovacuum` = `on`
  - `autovacuum_vacuum_cost_delay` = `100ms`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| B1-RC-06 | RC | autovacuum清理速率追不上写入产生死元组速率 | root_cause |
| OB-007 | OB | 死元组比例超过阈值 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **B1-RC-06** → **OB-007**: 业务持续高并发写入，但autovacuum进程因配置不当（如autovacuum_vacuum_cost_delay过高）清理速度慢，导致表上死元组比例快速上升。
- **OB-007** → **OB-027**: 大量死元组占据物理空间，导致表文件持续膨胀，pg_database_size()查询结果显示数据库总大小快速增长。
- **OB-027** → **OB-024**: 数据库文件（包括表、索引）的持续膨胀，直接占用了大量磁盘空间，导致磁盘使用率超过告警阈值。
- **A4-RC-02** → **OB-025**: CN节点磁盘空间被占满，WAL日志文件无法被归档进程清理，新的WAL日志持续生成，导致pg_xlog/pg_wal目录大小异常增长，进一步加剧磁盘压力。
- **OB-025** → **OB-037**: 由于磁盘已满，归档进程（archive_command）尝试将WAL日志复制到归档目录时，因目标磁盘空间不足或无法创建文件而执行失败，在数据库日志中留下归档失败的错误信息。
- **OB-037** → **OB-042**: 当WAL归档持续失败，且未配置archive_mode=always时，数据库为防止数据丢失，会阻止所有新的客户端连接，以保护数据一致性。gsql连接会收到‘FATAL: could not archive WAL file’或连接被拒绝的错误。
- **OB-042** → **OB-041**: CN节点作为分布式集群的入口，其拒绝所有客户端连接，导致整个集群对外表现为不可用状态，业务完全中断。
- **OB-024** → **OB-041**: 磁盘满导致CN节点关键进程（如WAL writer）无法写入，节点功能异常，CM（Cluster Manager）检测到CN异常后，可能触发集群状态降级或标记为不可用，具体表现为cm_ctl query显示集群状态异常。

## 误导假设

### 假设 1: A4-RC-01 — CN进程OOM崩溃

- 支持该假设的 OB: OB-042, OB-041
- 排除证据: 通过 `top` 和 `ps aux | grep gaussdb` 检查，CN的gaussdb主进程PID仍然存在，且其RES内存使用量稳定，并未出现内存激增后消失的情况。同时，系统日志（/var/log/messages）中未发现OOM Killer杀死gaussdb进程的记录。使用 `gsql -d postgres -p 端口 -c 'SELECT * FROM pg_stat_activity;'` 虽然连接失败，但通过 `cm_ctl query` 查看CN状态为‘Normal’但‘DbState’异常，表明进程未崩溃，而是处于某种阻塞或异常状态。

### 假设 2: A4-RC-03 — CN与DN连接中断

- 支持该假设的 OB: OB-041, OB-042
- 排除证据: 登录到CN节点后台，使用 `cm_ctl query` 查看集群状态，显示所有DN节点状态均为‘Normal’，且CN与DN之间的网络心跳正常。通过 `netstat -anp | grep gaussdb` 检查，CN进程与各DN的TCP连接依然存在并处于ESTABLISHED状态。进一步，尝试在CN本地使用gsql连接本地数据库端口也失败，这排除了CN-DN网络问题，因为本地连接不涉及网络。问题定位在CN节点自身。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续触发两条告警：1) CN01节点磁盘使用率超过95%阈值（OB-024）。2) 集群状态告警，显示集群进入不可用状态（OB-041），业务应用大量报错连接数据库失败。

**观察到的现象**: OB-024, OB-041

### 排查过程 [T+5m]

DBA首先检查集群状态，并排查可能导致集群不可用的常见原因，如CN进程崩溃或网络分区。

**观察到的现象**: OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ps aux | grep -E '(gaussdb|omm)'
```

```sql
netstat -anp | grep gaussdb | head -20
```

```sql
tail -50 /var/log/messages
```

**关键发现**: cm_ctl显示集群状态为‘Unavailable’，CN01节点状态为‘Normal’但数据库状态异常。gaussdb进程存在。系统日志无OOM记录。CN与DN网络连接正常。初步排除进程崩溃和网络中断。

**考虑的假设**: A4-RC-01, A4-RC-03
**排除的假设**: A4-RC-01 (无OOM证据，进程存活), A4-RC-03 (网络连接正常，本地连接也失败)

### 排查过程 [T+15m]

聚焦CN01节点本身。尝试用gsql连接本地数据库失败，错误信息提示WAL归档相关。检查数据库日志和磁盘空间详情。

**观察到的现象**: OB-037, OB-025, OB-027, OB-007

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c 'select 1;'
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
df -h
```

```sql
du -sh /gaussdb/data/dn1/pg_xlog /archive_path
```

```sql
gsql -d postgres -p 25308 -c 'SELECT pg_database_size(datname), datname FROM pg_database;'
```

```sql
gsql -d postgres -p 25308 -c 'SELECT schemaname, relname, n_dead_tup, n_live_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;'
```

**关键发现**: gsql连接返回错误：'FATAL: could not archive WAL file "0000000100000001000000AB": return code 1'。数据库日志中大量相同归档失败记录（OB-037）。`df -h` 确认数据盘使用率100%。`du` 发现pg_xlog目录巨大（OB-025）。同时发现业务主库大小异常大（OB-027），且核心业务表的死元组比例极高（OB-007）。归档目录所在分区也已满。

**考虑的假设**: C3-RC-01, C3-RC-03, B1-RC-06

### 根因确认 [T+30m]

分析空间占用的根本原因。确认是表膨胀和归档停滞共同导致磁盘耗尽，进而引发WAL写入和集群不可用。

**确认根因**: A4-RC-02, B1-RC-06
**证据**: 1) 根因A4-RC-02：CN节点数据盘和归档盘均100%满，直接导致WAL归档命令（cp）执行失败（OB-037）。根据GaussDB机制，归档失败会阻止新连接（OB-042），最终导致集群不可用（OB-041）。2) 根因B1-RC-06：业务表死元组比例超过50%（OB-007），且autovacuum_vacuum_cost_delay配置为100ms，过于保守，导致autovacuum清理速度远低于业务写入速度，引起表空间持续膨胀（OB-027），这是磁盘空间被快速消耗的主要源头。两个根因共同作用，导致磁盘满（OB-024）。

### 修复措施

紧急清理磁盘空间并优化autovacuum配置。

**修复操作**:

- 1. 紧急清理：在归档目录（另一文件系统）清理过期备份文件，腾出空间。
- 2. 解除阻塞：空间释放后，归档进程自动恢复，WAL开始清理，CN节点逐渐接受新连接。
- 3. 立即优化：调整CN节点autovacuum参数，降低autovacuum_vacuum_cost_delay至10ms，并适当提高autovacuum_work_mem，加速死元组清理。
- 4. 长期规划：扩容CN节点磁盘，并设置更严格的磁盘使用率监控和自动清理任务。
