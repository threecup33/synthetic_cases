# 容灾倒换因主集群残留进程导致集群不可用及复制延迟告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-04 — 倒换时主集群未完全停止 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `synchronous_standby_names` = `'ANY 1(node_standby)'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-04 | RC | 倒换时主集群未完全停止 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-04** → **OB-035**: 执行容灾倒换脚本时，脚本逻辑缺陷或网络中断导致未能成功停止主集群的数据库进程。主集群的WAL sender进程因数据库进程仍在运行而继续尝试向备集群发送WAL日志，但由于网络路由已切换或防火墙策略变更，连接被中断，导致WAL sender进程断开连接。
- **OB-035** → **OB-041**: 主集群的WAL sender进程断开后，集群管理器（CM）检测到主备复制链路异常。CM尝试进行故障恢复，但由于主集群数据库进程仍在运行并持有锁，CM无法正常接管或停止该节点，导致集群状态仲裁失败，整个集群进入不可用状态，无法提供读写服务。
- **OB-041** → **OB-034**: 集群进入不可用状态后，监控系统在状态切换前采集的最后一批指标显示，在故障发生瞬间，由于主备连接中断且主库可能仍在产生WAL，sent_lsn停止更新而replay_lsn停滞，计算出的复制延迟值（sent_lsn - replay_lsn）在告警系统中呈现为持续升高（或达到一个异常高值并持续），触发了延迟告警。这是故障发生后的一个结果表象。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续触发"主备复制延迟持续升高"告警，延迟值在几分钟内从正常毫秒级跃升至数GB，并且仍在增长。同时，业务应用报告数据库连接失败。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接主库和备库查看状态，但连接主库超时，连接备库成功但显示其为只读状态。通过备库查询`pg_stat_replication`，发现对应主库的WAL sender进程状态为`NULL`，即连接已断开。使用`cm_ctl query`查看集群状态，发现集群状态为`Unavailable`。

**观察到的现象**: OB-035, OB-041

**执行的命令**:

```sql
gsql -h 192.168.1.10 -p 5432 -d postgres -c "select * from pg_stat_replication;"
```

```sql
gsql -h 192.168.1.11 -p 5432 -d postgres -c "select pg_is_in_recovery();"
```

```sql
cm_ctl query -Cvid all
```

**关键发现**: 1. 无法连接原主库（192.168.1.10）。2. 备库（192.168.1.11）处于恢复模式。3. `pg_stat_replication`中无发送进程信息。4. CM显示集群状态为`Unavailable`，原主库DN状态为`Unknown`，备库DN状态为`Standby`。

**考虑的假设**: A5-RC-01, A5-RC-03, A5-RC-04
**排除的假设**: A5-RC-01 (容灾网络中断)：检查网络设备日志和集群节点间ping测试，未发现网络分区迹象。, A5-RC-03 (备集群数据未追齐)：在倒换前，监控显示复制延迟为0，且备库`pg_last_xlog_replay_location()`与主库`pg_current_xlog_location()`一致，数据已追平。

### 根因确认 [T+25m]

登录原主库物理服务器，发现数据库进程（gaussdb）仍然在运行，但监听端口不通。检查系统日志和数据库日志，发现约在告警时间点，有执行容灾倒换脚本的记录，但脚本日志显示在停止主库服务时遇到错误（返回码非0），然而脚本并未终止而是继续执行了后续的切换流程。

**确认根因**: A5-RC-04
**证据**: 1. 原主库服务器上`ps aux | grep gaussdb`显示数据库进程仍在运行。2. 数据库日志`/gaussdb/data/pg_log/postgresql-*.log`显示在倒换时刻之后，仍有事务提交记录，但随后出现`could not connect to server`的WAL sender错误。3. 容灾倒换脚本的日志文件显示`Stopping primary database... FAILED (exit code 1)`，但紧接着输出了`Proceeding with switchover...`。这证实了倒换时主集群未完全停止。

### 修复措施

强制停止原主库残留进程，清理集群状态，然后重新执行完整的倒换流程。

**修复操作**:

- 在原主库服务器执行 `gs_ctl stop -D /gaussdb/data -m immediate` 强制停止数据库进程。
- 使用 `cm_ctl set --mode=manual` 将集群设置为手动模式。
- 使用 `cm_ctl switchover --node=node_standby` 指定备库升主。
- 验证新主库可读写，新备库复制状态正常后，将集群模式改回自动。
- 修复容灾倒换脚本，增加对`gs_ctl stop`命令返回码的严格检查，失败则中止脚本并告警。
