# 容灾倒换因备库数据延迟未追齐失败并引发数据页校验告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-03_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-03 — 备集群数据未追齐主集群 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -a -f %p`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-03 | RC | 备集群数据未追齐主集群 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-03** → **OB-034**: 备集群因自身资源或处理能力问题，无法及时应用从主集群接收到的WAL日志，导致备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。
- **OB-034** → **OB-035**: 主库的WAL sender进程需要等待备库确认接收并应用WAL日志。当备库复制延迟过高，主库的WAL发送缓冲区可能被积压的WAL日志填满，或主库等待超时，最终导致WAL sender进程与备库的连接断开。
- **OB-035** → **OB-037**: 在GaussDB主备架构中，WAL日志通常需要先归档才能被清理。WAL sender进程断开导致主备同步中断，主库会持续生成WAL日志但无法发送给备库，归档进程尝试归档这些积压的WAL时，可能因归档目标存储空间不足、权限问题或网络问题而执行失败。
- **OB-037** → **OB-055**: 当主集群因故障触发容灾倒换流程时，需要备集群的DN接管服务。但备DN在启动前会进行数据一致性检查，发现自身数据（LSN）与主集群最后可用的归档或流复制位点存在巨大差距（数据未追齐），且无法通过流复制补齐，因此拒绝执行接管操作。
- **OB-055** → **OB-048**: 备DN拒绝接管后，容灾倒换失败。运维人员尝试手动修复或检查备集群状态时，使用gs_check工具或查询系统表进行数据页校验，发现由于长时间复制中断和归档失败，备库部分数据页可能处于不完整或陈旧状态，导致checksum校验失败。

## 误导假设

### 假设 1: A5-RC-01 — 容灾网络中断致数据未同步

- 支持该假设的 OB: OB-035, OB-034
- 排除证据: DBA检查了主备集群间的网络状态，使用`ping`和`gs_ctl query -D <data_dir>`命令验证网络连通性和复制连接状态，发现网络链路正常，主备IP可以互通，且历史监控显示在复制延迟开始升高前网络并无中断告警。排除了网络作为根本原因。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示容灾演练中，备集群在接管时失败。随后，日常巡检脚本报告在备集群的某个DN上发现数据页checksum校验失败。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先登录备集群，尝试手动触发倒换并查看日志。使用`cm_ctl switchover -n <node_id> -D <data_dir>`命令失败。查看备DN的`pg_log`日志，发现大量"standby cannot accept the switchover request due to inconsistent LSN"的报错。同时，检查主集群历史监控，发现告警前存在复制延迟。

**观察到的现象**: OB-055, OB-034

**执行的命令**:

```sql
cm_ctl switchover -n 2 -D /gaussdb/data/dn1
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log | grep -E '(switchover|LSN|reject)'
```

```sql
gsql -p 26000 -d postgres -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
gsql -p 26000 -d postgres -c "SELECT now() - pg_last_xact_replay_timestamp() AS replication_lag;"
```

**关键发现**: 1. 备DN日志明确拒绝接管，原因为LSN不一致。2. 查询主库`pg_stat_get_wal_senders`视图，发现对应备库的`sent_lsn`与`flush_lsn`差距巨大，且`state`曾一度为`stopped`。3. 历史监控图表显示，在约12小时前，主备复制延迟（OB-034）开始从秒级持续增长至小时级。

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01 (通过检查网络连通性和历史网络监控记录排除)

### 根因确认 [T+45m]

DBA深入分析延迟开始升高时间点的日志。检查主库`pg_log`，发现约12小时前开始持续出现`archive command failed`的ERROR日志。检查备库`pg_log`，发现在相近时间点，WAL receiver日志显示连接正常，但应用速度缓慢。进一步检查备库所在服务器的资源历史记录，发现当时因其他业务进程导致磁盘IO利用率持续100%，CPU负载过高。这导致备库回放WAL的速度远低于主库产生WAL的速度，数据严重未追齐。当主库WAL sender因缓冲区满或超时断开后（OB-035），备库彻底失去了追齐数据的机会。

**确认根因**: A5-RC-03
**证据**: 1. 主库归档日志（`pg_log`）中连续出现`archive command failed`错误（OB-037），对应时间点与复制延迟开始暴增的时间点吻合。2. 备库服务器资源监控历史记录显示，在问题发生时磁盘IO等待时间（await）和CPU负载（load average）异常高，证实备库处理能力不足。3. 通过`gs_ctl query -D <备库数据目录>`查询备库当前回放位点，与主库故障时刻的WAL归档位点比较，存在数十GB的WAL差距，证实数据未追齐。

### 修复措施

1. 紧急清理备库服务器上无关的高IO进程，释放资源。2. 由于主备差距过大且归档失败，无法通过流复制快速追平。采用从主库执行`gs_basebackup`重新搭建问题备DN的方式。3. 修复归档配置，确保归档命令可靠执行。4. 加强备集群服务器的资源监控与隔离，避免资源争抢。5. 对报checksum错误的数据页，在重建备库后自动修复。

**修复操作**:

- 在备库服务器排查并终止非数据库高IO进程。
- 在主库使用`gs_basebackup -D /new_backup -h <primary_ip> -p <port> -U replication`获取全量备份。
- 停止问题备DN，替换数据目录，修改配置文件后重启。
- 检查并修正`archive_command`，测试归档成功。
- 配置服务器级别的cgroup，限制数据库进程的资源使用。
