# 网络分区引发脑裂致数据分叉，最终导致物理备份失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-02_EP-BKP_L3` |
| 生成模式 | direct |
| 根因 | D2-RC-02 — 脑裂致主备数据分叉 |
| 表象入口 | OB-050 — 备份进程退出码非0 |
| 入口组 | EP-BKP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_data_replicate` = `on`
  - `replication_type` = `1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-02 | RC | 脑裂致主备数据分叉 | root_cause |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-045 | OB | 集群进入无主状态 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | intermediate |
| OB-053 | OB | 备份文件大小异常（过小或为空） | intermediate |
| OB-050 | OB | 备份进程退出码非0 | surface |

### 因果边

- **D2-RC-02** → **OB-039**: 网络分区导致集群内部分DN之间无法正常通信，CM（Cluster Manager）检测到心跳包连续丢失，记录心跳超时告警。
- **OB-039** → **OB-045**: 由于心跳超时，CM无法准确判断主DN状态，导致选主流程无法达成共识，集群在一段时间内没有有效的主DN，进入无主状态。
- **OB-045** → **OB-048**: 在无主状态下，网络分区两侧的DN可能都认为自己是主库并接受写入，导致数据分叉。当网络恢复，集群重新选主并强制同步时，备库回放来自新主的分叉WAL日志，会与本地已提交的数据产生冲突，在物理页层面表现为checksum校验失败（因为页内容与WAL日志预期不符）。
- **OB-048** → **OB-053**: 执行物理备份（gs_basebackup）时，备份进程需要读取数据文件。当遇到checksum校验失败的损坏数据页时，备份进程会因无法安全读取而提前终止，导致生成的备份文件不完整，大小远小于正常值或为空。
- **OB-053** → **OB-050**: 备份进程（gs_basebackup）因遇到数据页错误而异常退出，返回非0的退出码，表示备份任务失败。

## 误导假设

### 假设 1: D2-RC-01 — 硬件故障致数据页损坏

- 支持该假设的 OB: OB-048
- 排除证据: DBA检查了存储硬件的SMART日志（通过`smartctl -a /dev/sdX`命令），未发现任何介质错误或坏道告警。同时，使用`gs_check -i CheckDisk`工具对数据库数据目录进行磁盘健康检查，也未报告I/O错误。这表明数据页损坏并非由底层存储硬件故障直接引起。

## 诊断过程

### 告警触发 [T+0m]

夜间定时备份任务告警，备份脚本日志显示gs_basebackup命令执行失败，退出码为1。

**观察到的现象**: OB-050

### 排查过程 [T+10m]

登录备份服务器，检查备份日志和输出。尝试手动执行备份命令复现问题，并检查备份生成的文件。

**观察到的现象**: OB-053

**执行的命令**:

```sql
tail -100 /var/log/backup_gaussdb.log
```

```sql
gs_basebackup -D /backup/test_$(date +%s) -h primary_ip -p 5432 -U backup_user -W
```

```sql
ls -lh /backup/
```

**关键发现**: 备份日志显示错误信息："could not read from file \"base/16384/12345\": read 8192 of 8192 at offset 0 failed"。手动执行备份也立即失败。生成的备份目录几乎为空，仅包含备份标签文件，数据文件缺失。

**考虑的假设**: D2-RC-01, D2-RC-02
**排除的假设**: D2-RC-01 (通过检查硬件和磁盘健康状态排除)

### 根因确认 [T+45m]

连接到数据库主CN，检查集群状态和历史告警日志，追溯备份失败时间点附近的集群事件。

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.gs_total_node_info;"
```

```sql
cm_ctl query -Cvid
```

```sql
cat /gaussdb/log/cm/cm_agent/run.log | grep -A5 -B5 'ERROR\|WARN' | grep -i 'heartbeat\|split\|elect'
```

```sql
gsql -d postgres -c "SELECT * FROM pg_catalog.pg_stat_get_backend_activity(pid) WHERE query LIKE '%checksum%';"
```

```sql
gsql -d postgres -c "SELECT datname, age(datfrozenxid) FROM pg_catalog.pg_database ORDER BY 2 DESC;"
```

```sql
cat /gaussdb/log/pg_log/postgresql-$(date +%Y-%m-%d)_*.log | grep -i 'checksum'
```

**确认根因**: D2-RC-02
**证据**: 1. CM日志显示，在备份失败前约30分钟，有持续约2分钟的`DN heartbeat timeout`告警（OB-039），涉及两个DN。2. 紧随其后，日志中出现`cluster has no primary DN`的告警（OB-045）。3. 数据库日志（pg_log）在心跳恢复后，出现了多条`invalid page in block %u of relation %s`的错误记录，即数据页checksum失败（OB-048）。4. 检查XID age（OB-049）远低于危险阈值，排除wraparound问题。这些证据链表明，短暂的网络分区导致集群脑裂，部分DN在无主期间接受了写入，网络恢复后数据强制同步时产生冲突和页损坏，最终导致备份进程读取失败。

### 修复措施

修复数据不一致并加强网络监控。

**修复操作**:

- 1. 使用gs_ctl工具在受影响的数据节点上执行`gs_ctl build -D /gaussdb/data/dn1 -b full`，从当前主DN重建备DN，以获取一致的数据副本。
- 2. 修复完成后，重新执行备份任务，验证成功。
- 3. 与网络团队协同，排查并加固交换机配置，避免网络分区再次发生。
- 4. 在CM配置中微调`heartbeat_timeout`和选举超时参数，使其对短暂抖动更鲁棒，但同时设置更严格的网络监控告警。
