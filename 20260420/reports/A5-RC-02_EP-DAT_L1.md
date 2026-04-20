# 容灾倒换脚本参数错误导致备库拒接且原主库数据页损坏

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `data_replicate_buffer_size` = `16MB`
  - `wal_log_backup_count` = `16`
  - `enable_double_write` = `on`
  - `enable_data_replicate` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-02** → **OB-055**: 容灾倒换脚本中错误配置了备DN的启动参数（如错误的`gaussdb.conf`路径或`-D`参数），导致备DN在尝试以主库模式启动时，无法正确加载或识别其数据目录，从而拒绝接管并报错。
- **OB-055** → **OB-048**: 备DN拒绝接管导致主备切换失败，应用流量仍指向原主库。原主库在经历短暂的网络隔离后重新加入集群，但其部分内存中的脏页在隔离期间可能因异常断电或进程崩溃而未能刷盘，导致磁盘上的数据页与WAL日志不匹配，后续读取时触发checksum校验失败。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，生产集群的DN1节点出现数据页checksum校验失败错误。同时，应用日志反馈连接到DN1的查询间歇性报错“invalid page header”或“checksum verification failed”。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA登录故障节点DN1，通过gsql连接并查询`dbe_perf.local_active_session`和`pg_log`目录下的最新日志。发现错误集中在特定的数据文件上。检查集群状态，发现DN1当前是主库，但其备库DN1_standby状态异常。回顾事件时间线，发现约30分钟前曾因机房网络抖动触发过一次自动容灾倒换演练（由运维脚本执行）。

**观察到的现象**: OB-048, OB-055

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.local_active_session WHERE query LIKE '%checksum%' OR state='active' ORDER BY sample_time DESC LIMIT 10;"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(checksum|invalid page|PANIC|FATAL)'
```

```sql
cm_ctl query -Cvid
```

```sql
cat /var/log/ha_switch.log | grep -A5 -B5 "$(date -d '30 minutes ago' '+%H:%M')"
```

**关键发现**: 1. DN1日志确认存在数据页checksum错误。2. `cm_ctl query`显示DN1_standby状态为“Down”，且最近一次状态变更是“Standby Failed”。3. 容灾演练日志显示，倒换脚本在尝试将DN1_standby提升为主时失败，报错“failed to start GaussDB process”。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-02, D2-RC-01
**排除的假设**: A5-RC-01：检查网络监控，倒换期间主备间网络连通性正常，WAL发送无中断。, A5-RC-03：查询`pg_stat_get_wal_senders()`历史记录，倒换前备库回放LSN与主库发送LSN一致，数据已追齐。, D2-RC-01：硬件巡检报告显示磁盘SMART状态全部正常，无坏块告警。

### 根因确认 [T+45m]

重点审查失败的容灾倒换脚本。脚本中通过`gs_ctl failover`命令指定备库接管，但用于启动新主库的命令行参数`-D`指向了一个错误的、非标准的数据目录路径（/gaussdb/data/dn1_standby_bak而非/gaussdb/data/dn1_standby）。

**确认根因**: A5-RC-02
**证据**: 在备库DN1_standby上检查其启动失败时的日志`/gaussdb/data/dn1_standby/pg_log/postgresql-*.log`，发现明确的错误：“could not open directory "/gaussdb/data/dn1_standby_bak/pg_xlog": No such file or directory”。此路径与脚本中错误的`-D`参数完全匹配。此错误导致备库拒绝启动和接管。同时，原主库DN1在脚本触发`gs_ctl stop`后，因备库启动失败，脚本又错误地尝试将其重新启动。这个短暂的停止与重启过程，在当时的负载压力下，可能导致了部分未持久化的数据页损坏。

### 修复措施

1. 立即停止使用有问题的容灾倒换脚本。2. 对DN1受损的数据页，通过查询`pg_class`和错误日志定位具体表和块，使用`gs_dump`导出完好数据，重建受损表。3. 修正倒换脚本中的`-D`参数配置，并在测试环境进行全流程演练验证。4. 加强脚本的预执行检查和日志审计。

**修复操作**:

- 1. 备份并停用原倒换脚本。
- 2. 对报错的具体表执行：`gs_dump -t schema.table_name --data-only -f /tmp/table_data.sql dbname`，然后在原库中`DROP/CREATE`该表并`gsql -f`导入数据。
- 3. 修改脚本，将`-D`参数变量设置为从`cm_ctl query`动态获取的正确数据目录。
- 4. 将修复后的脚本在测试集群执行三次倒换演练，全部成功。
