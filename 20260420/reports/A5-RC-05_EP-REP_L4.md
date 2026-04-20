# 容灾倒换因备集群资源不足与数据延迟双重问题失败，引发主集群复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-05_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A5-RC-05 — 备集群资源不足无法启动 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `max_process_memory` = `32GB`
  - `recovery_min_apply_delay` = `0`
  - `sync_standby_names` = `ANY 1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-05 | RC | 备集群资源不足无法启动 | root_cause |
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-044 | OB | 选主流程启动未完成 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | surface |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-05** → **OB-055**: 容灾倒换时，备集群DN节点因内存不足，无法成功启动数据库进程，导致其拒绝接管主角色。
- **A5-RC-03** → **OB-055**: 备集群DN节点因长期复制延迟，数据落后主集群过多，未达到设定的同步阈值，因此在倒换时拒绝接管，以避免数据丢失。
- **OB-055** → **OB-044**: 备DN拒绝接管，导致集群管理器（CM）无法完成选主流程，选主流程持续启动但无法选出新的主节点。
- **OB-044** → **OB-045**: 选主流程长时间无法完成，导致整个集群进入无主状态，没有任何一个DN节点可以提供读写服务。
- **OB-045** → **OB-041**: 集群无主状态直接意味着集群不可用，无法处理任何读写请求。
- **OB-041** → **OB-042**: 集群不可用，CN节点无法连接到任何可用的DN，因此拒绝所有新的客户端连接请求。
- **OB-055** → **OB-035**: 备DN拒绝接管或无法启动，导致主DN上的WAL sender进程无法找到有效的备库连接目标，连接被断开。
- **OB-035** → **OB-034**: WAL sender进程断开，主DN生成的WAL日志无法发送到备DN，导致主备复制延迟从某个时间点开始持续升高并保持在高位。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-034, OB-035
- 排除证据: 使用 `ping` 和 `traceroute` 命令检查主备集群间网络，确认网络连通性正常，无丢包和延迟突增。使用 `gsql -d postgres -p 端口 -c 'SELECT * FROM pg_stat_replication;'` 在主DN查询，发现 `state` 为 'startup' 或 'catchup' 后很快变为 'down'，而非持续的 'streaming' 中断，表明问题在于备库进程状态异常，而非网络链路问题。

### 假设 2: A5-RC-02 — 倒换脚本配置错误

- 支持该假设的 OB: OB-044, OB-045
- 排除证据: 检查倒换脚本的日志和配置文件，确认CM的仲裁节点IP、端口、DN实例路径等配置与当前环境一致。手动执行 `cm_ctl query` 查看集群状态，CM服务本身运行正常，并能正确识别所有节点，但显示备DN状态为“Unknown”或“Down”。这表明问题出在DN节点自身，而非CM或脚本的配置错误。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产主集群（Cluster-A）的某个DN与其同城容灾备集群（Cluster-B）对应DN之间的复制延迟持续升高，且无恢复迹象。

**观察到的现象**: OB-034

### 排查过程 [T+10m]

DBA登录主集群CN，检查复制状态。发现WAL sender进程状态异常。同时，收到应用团队报告，部分业务连接容灾集群失败。

**观察到的现象**: OB-034, OB-035, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication WHERE application_name LIKE '%Cluster-B%';"
```

```sql
gsql -d postgres -c "\! ping -c 5 <备集群DN_IP>"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 主DN的 `pg_stat_replication` 视图中，目标为Cluster-B备DN的WAL sender进程状态（state）频繁在 'catchup' 和 'down' 之间切换，`sent_lsn` 与 `flush_lsn` 差值巨大且持续增长。网络连通性测试正常。CM查询显示Cluster-B的备DN状态为“Down”。

**考虑的假设**: A5-RC-01, A5-RC-02
**排除的假设**: A5-RC-01 (网络检查正常), A5-RC-02 (CM配置与脚本检查无误)

### 排查过程 [T+45m]

DBA尝试登录容灾备集群Cluster-B进行检查。发现无法通过CN连接，直接登录备DN物理节点。发现数据库进程未运行，尝试手动启动失败。检查系统资源与日志。

**观察到的现象**: OB-056, OB-019, OB-020, OB-055

**执行的命令**:

```sql
ssh <备DN节点>
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -Z datanode
```

```sql
dmesg | tail -50
```

```sql
free -h
```

```sql
df -h /gaussdb
```

```sql
cat /gaussdb/data/dn1/pg_log/postgresql-*.log | grep -E '(FATAL|ERROR|PANIC|could not|rejecting connection)' | tail -20
```

**关键发现**: 1. 手动启动DN进程失败，日志报错 "FATAL:  could not map anonymous shared memory: Cannot allocate memory"。2. 系统可用内存极低，接近0。`free` 显示大量内存被缓存/缓冲占用，但仍有大量进程因OOM被杀死的历史记录。3. 数据目录磁盘空间充足。4. 进一步查看更早日志，发现倒换触发前，该备DN的 `replay_lsn` 就持续落后主DN `sent_lsn` 数GB。

**考虑的假设**: A5-RC-05, A5-RC-03

### 根因确认 [T+75m]

综合分析，确认根因是容灾倒换失败，且由两个独立根因汇聚导致：备集群DN节点资源不足（内存耗尽）无法启动，以及倒换前备集群数据已严重落后。

**确认根因**: A5-RC-05, A5-RC-03
**证据**: 1. 备DN节点系统内存耗尽，导致数据库进程因无法分配共享内存而启动失败（A5-RC-05）。证据：启动错误日志、`dmesg`中的OOM记录、`free`命令输出。2. 备DN在倒换前已存在严重的复制延迟，数据未追齐（A5-RC-03）。证据：主DN历史监控中 `sent_lsn` 与 `replay_lsn` 的差值曲线，以及备DN旧日志中缓慢的apply进度记录。这两个原因共同导致备DN在倒换指令下达时‘拒绝接管’（OB-055），进而引发后续一系列集群状态异常和主集群复制延迟告警。

### 修复措施

1. 紧急清理备DN节点非数据库关键进程，释放内存。2. 调整备DN的 `max_process_memory` 参数为更合理值（低于物理内存）。3. 在备DN节点，先以只读模式启动数据库，追赶数据。4. 待数据追齐且系统资源稳定后，重新执行容灾倒换流程。5. 建立对容灾集群节点资源（内存、磁盘）和复制延迟的常态化监控与预警。

**修复操作**:

- 在备DN节点执行 `sync; echo 3 > /proc/sys/vm/drop_caches` (评估后谨慎操作)
- 修改备DN `postgresql.conf` 中 `max_process_memory='24GB'`
- 使用 `gs_ctl start -D /gaussdb/data/dn1 -Z datanode -M standby` 启动备库追数据
- 监控 `pg_stat_replication` 直到 `replay_lsn` 接近 `sent_lsn`
- 通过CM执行计划内的倒换操作
