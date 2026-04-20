# 主备切换因备库回放延迟检查未通过导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-01_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | E3-RC-01 — 前置环境条件检查未通过 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_size_for_xlog_replay` = `64GB`
  - `recovery_max_workers` = `4`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-01 | RC | 前置环境条件检查未通过 | root_cause |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E3-RC-01** → **OB-040**: 运维人员执行主备切换操作时，未检查备库WAL回放状态，导致备库因回放延迟过大（超过配置的max_size_for_xlog_replay）而无法满足接管条件。CM在启动切换流程的预检查阶段检测到备库不健康，因此判定该备DN下线。
- **OB-040** → **OB-041**: 在GaussDB主备集群中，CM检测到主DN下线后，若唯一可用的备DN也因健康检查不通过而被标记为下线，则集群将没有可用的数据节点（DN）来提供服务，导致整个集群进入不可用状态，所有客户端连接被拒绝。

## 诊断过程

### 告警触发 [T+0m]

DBA收到集群状态告警，显示集群状态为“不可用”。通过监控平台和客户端测试，确认数据库服务完全中断，无法建立任何新连接，现有业务查询全部失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先登录集群管理节点，使用cm_ctl工具检查集群状态。发现主DN状态为“Down”，备DN状态为“Unknown”，且CM日志显示正在进行主备切换但未成功。

**观察到的现象**: OB-040, OB-041

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /var/log/cm/cm_agent.log
```

**关键发现**: cm_ctl query结果显示集群状态为“Unavailable”。CM日志显示错误信息："DN standby1 health check failed, can not be promoted." 以及 "Switchover failed because no available standby DN."

**考虑的假设**: A2-RC-02, A3-RC-02
**排除的假设**: A2-RC-02 (少数派DN磁盘故障)：通过检查备DN操作系统日志（/var/log/messages）和磁盘SMART状态，未发现磁盘错误或I/O异常。, A3-RC-02 (备DN同步落后超阈值致接管被拒)：这是需要深入验证的方向，但需要确认是否是切换操作触发的，还是自发发生的。

### 根因确认 [T+20m]

进一步查询操作日志，发现故障前有手动执行主备切换的记录。检查备库的WAL回放状态，发现其回放延迟巨大。回顾切换命令的执行过程，发现未使用`-f`（force）参数，且未在命令执行前手动检查备库状态。CM的预检查逻辑因备库不健康而拒绝了切换请求，并导致备库被标记为下线。

**执行的命令**:

```sql
gsql -p 5432 -d postgres -c "select * from pg_stat_get_wal_receiver();"
```

```sql
gsql -p 5433 -d postgres -c "select pg_last_xlog_replay_location(), pg_current_xlog_location();"
```

```sql
cat /var/log/omm/gs_switch.log
```

**确认根因**: E3-RC-01
**证据**: 1. 操作日志（/var/log/omm/gs_switch.log）显示执行了 `gs_switchover -U omm -h standby_host` 命令。
2. 在备库（port 5433）上查询显示，`pg_last_xlog_replay_location()` 与 `pg_current_xlog_location()` 的差值换算成字节数超过70GB，远大于集群配置的 `max_size_for_xlog_replay`（64GB）。
3. CM代理日志明确记录："Health check failed for standby DN. replay_delay_size 73728MB exceeds max_size_for_xlog_replay 65536MB. Mark DN as down." 这直接对应了切换操作的前置条件检查失败。

### 修复措施

由于主DN已故障且备DN因检查不通过被标记下线，需先恢复备DN服务，然后强制提升备库为主库。

**修复操作**:

- 使用 `cm_ctl set --param --agent -D /path/to/dn_data -n standby1 --key restore_command --value 'gs_ctl restart -D /path/to/dn_data -M standby'` 尝试重启备DN为备机模式。
- 待备DN重启完成并追平部分WAL后（或评估后决定），使用强制切换命令：`gs_switchover -U omm -h standby_host -f`，忽略健康检查，强制提升备库为主库。
- 切换完成后，修复原主DN的故障原因，并将其重新搭建为新的备库。
- 制定运维规范，要求在执行主备切换前，必须手动检查备库的WAL回放延迟（`pg_stat_get_wal_receiver`）和同步状态，确保满足接管条件。
