# 分布式GaussDB集群因DN数据文件损坏导致复制延迟告警及集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `wal_level` = `logical`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: DN进程在尝试读取或写入损坏的数据文件时，遇到无法处理的I/O错误或校验失败，导致进程崩溃并异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN进程状态。当DN进程异常退出后，CM连续多次心跳检测失败，判定该DN节点下线。
- **OB-040** → **OB-041**: 在分布式（CN/DN）架构下，多数派DN下线导致集群无法满足数据一致性要求（如多数派写入），CM将集群状态标记为不可用，阻止新的读写请求。
- **OB-041** → **OB-035**: 集群进入不可用状态后，主DN上的WAL sender进程可能因内部状态机错误或主动停止复制流程而断开与备DN的连接。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库产生的WAL日志无法发送到备库，备库的replay_lsn停止增长，而主库的sent_lsn持续前进，复制延迟（sent_lsn - replay_lsn）因此持续升高。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查DN进程退出前的系统日志（/var/log/messages）和GaussDB日志（pg_log/），未发现OOM Killer记录或内存不足的告警。同时，查询系统历史监控（如sar -r）显示，在DN崩溃前，系统可用内存充足，内存使用率曲线平稳，未出现突增。使用gs_ctl query命令查询崩溃DN的最后一个检查点信息，也未发现因内存不足导致的检查点异常。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：集群主备复制延迟持续升高，且延迟值已超过阈值（10GB）。同时，应用侧反馈部分查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主CN节点，首先检查复制状态。发现其中一个DN（dn_6002）的WAL sender进程状态异常。进一步检查集群整体状态，发现集群已不可用。

**观察到的现象**: OB-035, OB-041, OB-040

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM pg_stat_get_wal_senders();"
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.global_replication_status;"
```

**关键发现**: 1. 查询pg_stat_get_wal_senders发现，发往备集群对应DN的sender进程状态为‘NULL’，连接已断开。2. cm_ctl query显示集群状态为‘Unavailable’，且DN节点‘dn_6002’状态为‘Down’。3. 全局复制状态显示，备集群的replay_lsn远落后于主集群的flush_lsn。

**考虑的假设**: A1-RC-01, A1-RC-04
**排除的假设**: A1-RC-01：检查了系统日志和内存监控，排除了内存突增导致OOM崩溃的可能。

### 根因确认 [T+25m]

聚焦于已下线的dn_6002节点。登录该节点服务器，检查GaussDB日志。发现进程在崩溃前有数据页读取错误。尝试手动启动该DN进程失败，报错指向特定数据文件。使用gs_check工具进行数据文件校验，确认文件损坏。

**执行的命令**:

```sql
tail -n 100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

```sql
gs_ctl start -D /gaussdb/data/dn_6002 -Z datanode
```

```sql
gs_check -i CheckDataFile -U omm -L
```

**确认根因**: A1-RC-04
**证据**: 1. DN日志中存在关键错误：'PANIC: could not read block 41943 in file "base/16384/123456.1": read only 0 of 8192 bytes' 和 'invalid page in block 41943 of relation base/16384/123456'。2. 手动启动DN时，日志重复上述错误并启动失败。3. gs_check工具报告数据文件'/gaussdb/data/dn_6002/base/16384/123456.1'存在校验和错误或物理损坏。结合日志和检查结果，确认为DN数据文件损坏。

### 修复措施

由于是单DN文件损坏且集群已不可用，采取从健康备DN重建故障DN的策略。

**修复操作**:

- 1. 使用cm_ctl工具将损坏的dn_6002节点从集群中删除：`cm_ctl set --param --agent --node=node2 --datanode=dn_6002 --operation=delete`。
- 2. 清理损坏节点旧数据目录：`rm -rf /gaussdb/data/dn_6002/*`。
- 3. 使用gs_basebackup从当前健康的主DN（dn_6001）进行全量备份，恢复到dn_6002的数据目录：`gs_basebackup -D /gaussdb/data/dn_6002 -h <primary_ip> -p <port> -U omm --nodename=dn_6002 -c fast`。
- 4. 使用cm_ctl将重建后的dn_6002重新加入集群：`cm_ctl set --param --agent --node=node2 --datanode=dn_6002 --operation=add`。
- 5. 监控集群状态恢复至‘Normal’，并确认复制延迟降为0。
