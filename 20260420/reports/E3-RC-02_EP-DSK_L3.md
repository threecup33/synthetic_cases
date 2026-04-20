# 因网络中断导致备份任务僵死，进而引发WAL堆积和磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-02_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-02 — 网络中断致运维操作中断 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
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
  - `archive_command` = `cp %p /archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-02 | RC | 网络中断致运维操作中断 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-02** → **OB-039**: 运维操作（如gs_basebackup）启动后，因网络中断，操作进程与目标DN之间的TCP连接断开，导致CM（Cluster Manager）无法收到该DN的心跳响应，表现为心跳连续超时。
- **OB-039** → **OB-040**: CM在连续多个心跳周期内未收到DN的响应，根据集群仲裁规则，判定该DN节点已下线，并更新集群状态。
- **OB-040** → **OB-043**: 在分布式集群中，一个DN下线导致该分片（shard）的副本数不足，集群自动进入降级运行状态，该分片上的部分数据暂时不可写，但其他分片仍可提供服务。
- **OB-043** → **OB-025**: 集群降级后，由于部分分片不可写，主DN上产生的WAL日志无法同步到已下线的备DN。根据GaussDB的复制保护机制，主DN会保留这些未同步的WAL日志，导致pg_xlog（或pg_wal）目录大小持续增长。
- **OB-025** → **OB-024**: WAL日志目录的异常增长持续消耗磁盘空间，最终导致该数据盘的使用率超过告警阈值（如90%）。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-024, OB-025
- 排除证据: DBA检查了运维操作（gs_basebackup）的日志，发现备份任务已成功启动并运行了一段时间，日志中未出现‘检查失败’、‘权限不足’或‘路径不存在’等前置条件错误。同时，使用 `gsql -d postgres -c "SELECT * FROM pg_catalog.pg_stat_get_backend_activity(pid);"` 查询到备份进程的backend状态为‘active’，说明操作已通过初始检查并进入执行阶段，排除了E3-RC-01。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示集群中某个DN节点（dn1）所在的数据盘使用率达到95%，超过90%的阈值。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录告警节点，首先检查磁盘空间占用详情，发现pg_xlog目录异常巨大。同时，通过cm_ctl查询集群状态，发现该DN已被标记下线，集群处于降级状态。

**观察到的现象**: OB-025, OB-040, OB-043

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/data/dn1/pg_xlog
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.gs_total_memory_detail;"
```

```sql
gsql -d postgres -c "SELECT slot_name, active, restart_lsn, confirmed_flush_lsn FROM pg_catalog.pg_replication_slots;"
```

**关键发现**: 1. /data/gaussdb/data/dn1/pg_xlog 目录占用超过200GB。2. cm_ctl显示dn1状态为‘Down’，集群状态为‘Degraded’。3. 系统内存使用正常，无OOM迹象。4. 存在物理复制槽，但sent_lsn与flush_lsn差距巨大。

**考虑的假设**: E3-RC-01, C3-RC-06, E3-RC-02
**排除的假设**: E3-RC-01：检查备份任务日志和进程状态，确认备份任务已启动并运行，非前置检查失败。

### 根因确认 [T+45m]

进一步排查dn1下线原因。检查CM日志和操作系统网络连接状态，发现备份进程与远端存储的网络连接在特定时间点中断，且未恢复。

**确认根因**: E3-RC-02
**证据**: 1. CM日志（/data/gaussdb/log/cm/cm_agent-xxx.log）显示，在备份开始后约10分钟，dn1的心跳开始超时，连续失败后触发下线。2. 使用 `netstat -anp | grep gs_basebackup` 发现备份进程的TCP连接状态为‘CLOSE_WAIT’或‘FIN_WAIT2’，指向一个不可达的远程IP。3. 操作系统dmesg或网络设备日志确认在相应时间点发生了网络链路闪断。网络中断导致gs_basebackup进程僵死（未退出但无进展），进而阻塞了DN进程的某些资源，导致心跳无法响应。

### 修复措施

1. 立即终止僵死的gs_basebackup进程。2. 修复网络链路。3. 手动清理部分已归档的WAL日志以释放磁盘空间。4. 通过cm_ctl手动启动下线的dn1节点，使其重新加入集群。5. 优化备份策略，增加网络超时和重试机制，并考虑使用更稳定的网络路径。

**修复操作**:

- kill -9 <gs_basebackup_pid>
- systemctl restart network
- rm /data/gaussdb/data/dn1/pg_xlog/archive_* (已确认归档的日志)
- cm_ctl start -n dn1
- 修改备份脚本，添加 `--timeout` 和 `--checkpoint=fast` 参数
