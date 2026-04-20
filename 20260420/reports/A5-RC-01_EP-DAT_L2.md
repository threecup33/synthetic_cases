# 容灾网络中断导致备库数据落后，强制切换后引发数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `'ANY 1 (node_standby)'`
  - `wal_level` = `logical`
  - `data_replicate_buffer_size` = `1GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **A5-RC-01** → **OB-034**: 主集群与容灾备集群之间的网络中断，导致WAL日志无法通过网络传输到备集群，备集群的接收位置（receive_lsn）停滞不前，而主集群的发送位置（sent_lsn）持续增长，从而表现为复制延迟持续升高。
- **OB-034** → **OB-035**: 由于网络中断，主集群的WAL sender进程在尝试向备集群发送数据时，会因TCP连接超时或持续重传失败而最终断开连接。在pg_stat_replication视图中，该备库对应的sender进程状态会变为`async`或消失。
- **OB-035** → **OB-048**: 容灾网络中断后，主集群在发生故障切换时，备集群因数据未同步（WAL sender已断开）而拒绝接管。运维人员强制启动备集群为独立主库后，其数据状态落后于原主库。当应用流量切回原主库后，原主库上已提交的事务在备库（现为独立主库）上不存在，导致后续从备库读取数据时，内存中的页与磁盘上的页内容不一致，触发checksum校验失败告警。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统触发告警，显示主库（node_primary）上出现数据页checksum校验失败错误，错误信息为“invalid page in block XXX of relation base/XXX/XXX”。同时，应用侧报告部分查询返回异常数据或报错。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA登录主库，首先检查数据库日志（pg_log）确认checksum错误详情。随后检查集群状态和复制链路。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.check_observer();"
```

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT slot_name, plugin, slot_type, database, active, restart_lsn, confirmed_flush_lsn FROM pg_replication_slots;"
```

```sql
cm_ctl query -Cvid
```

**关键发现**: 1. `pg_stat_replication`视图中，备库（node_standby）对应的记录状态为`async`，但sent_lsn与flush_lsn的差值极大且不再变化，replay_lsn也停滞。2. `cm_ctl query`显示集群状态为Normal，但备库的同步状态异常。3. 进一步检查备库近期日志，发现存在大量网络超时错误“could not receive data from WAL stream: Connection timed out”，以及后续的“terminating walsender process due to replication timeout”。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01（硬件故障致数据页损坏）：检查主备库磁盘SMART信息及操作系统dmesg日志，未发现硬件错误报告。, D2-RC-04（存储层静默错误）：仅主库出现checksum错误，且与特定时间点后的数据相关，不符合静默错误的随机性特征。

### 根因确认 [T+45m]

深入排查网络和历史操作记录。联系网络团队并检查主备库之间的防火墙/交换机日志。同时，回顾故障时间线。

**确认根因**: A5-RC-01
**证据**: 1. 网络团队确认，在T-24h至T-12h期间，主备库数据中心之间的专线因施工意外中断。2. 检查备库的pg_wal目录，发现WAL文件序列在中断时间点出现巨大断层。3. 查询备库的pg_last_xact_replay_timestamp()，显示最后回放的事务时间戳与网络中断开始时间吻合。4. 运维记录显示，在网络中断期间，曾因业务压力尝试进行容灾切换，但备库因数据差距过大告警，随后被强制以`gs_ctl start -D $PGDATA -M standby`启动为独立只读库，并短暂承接了部分读流量。网络恢复后，主备复制重建，但强制启动期间备库写入的数据与主库分叉，导致内存页与磁盘页不一致，最终在主库触发checksum校验。

### 修复措施

修复数据不一致并重建容灾链路。

**修复操作**:

- 1. 暂停主库相关业务。
- 2. 使用gs_dump从主库导出数据不一致的相关schema。
- 3. 在备库上停止数据库服务，清空数据目录。
- 4. 使用gs_basebackup从主库重新搭建备库。
- 5. 重新配置主备复制参数并启动备库。
- 6. 协调网络团队加固容灾链路，并设置更严格的复制延迟监控与切换审批流程。
