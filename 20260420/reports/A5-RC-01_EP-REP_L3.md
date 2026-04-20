# 容灾网络中断导致主备复制延迟告警及集群降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-01_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A5-RC-01 — 容灾网络中断致数据未同步 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=7) |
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
  - `archive_command` = `scp %p backup_server:/gaussdb/archive/%f`
  - `synchronous_standby_names` = `ANY 1(dn_6001, dn_6002)`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-01 | RC | 容灾网络中断致数据未同步 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-01** → **OB-035**: 主集群与容灾备集群之间的物理网络链路中断，导致主库上的WAL sender进程无法与备库的WAL receiver进程建立TCP连接或维持心跳，连接被强制断开。
- **OB-035** → **OB-039**: WAL sender进程断开后，主备集群间的数据同步心跳也随之停止。集群管理器（CM）依赖这些心跳判断节点健康状态，连续多次心跳超时后，CM判定容灾备集群的DN节点失联。
- **OB-039** → **OB-043**: CM检测到容灾备集群的DN节点失联，但主集群内部节点（CN和主DN）仍健康。根据多数派原则，主集群无法与备集群形成多数派，因此集群状态从“可用”降级为“降级运行”，主集群继续对外提供读写服务，但容灾保护失效。
- **OB-043** → **OB-037**: 集群进入降级运行状态后，主库的归档进程（archiver）尝试将已写满的WAL日志文件通过配置的归档命令（如scp/rsync到远程容灾存储）进行归档。由于网络中断，归档命令执行失败，返回非零退出码。
- **OB-037** → **OB-034**: 归档命令持续失败，导致主库的pg_xlog/pg_wal目录下已写满的WAL日志文件无法被成功移除。主库必须保留这些WAL文件以备未来可能的同步，这阻止了备库落后的LSN位置之前的WAL被清理，从监控视角看，sent_lsn与flush_lsn的差值（复制延迟）会持续增大并告警。

## 误导假设

### 假设 1: A5-RC-02 — 倒换脚本配置错误

- 支持该假设的 OB: OB-043
- 排除证据: DBA检查了容灾倒换预案脚本和CM的配置文件（如cm_agent.conf, cm_server.conf），未发现语法错误或路径配置异常。通过手动模拟执行倒换脚本的预检查步骤（使用 `bash -n` 检查语法，并模拟执行关键命令如 `cm_ctl switchover -n node_name`），脚本逻辑和命令均能正常解析和执行，未报配置错误。因此排除脚本配置问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发“主备复制延迟持续升高”告警，显示主集群到容灾备集群的同步延迟已超过30分钟并持续增长。同时，集群状态监控显示状态为“Degraded”（降级）。

**观察到的现象**: OB-034, OB-043

### 排查过程 [T+10m]

DBA登录主集群的CN节点进行排查。首先检查集群状态和复制链路。

**观察到的现象**: OB-035, OB-039, OB-037

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT local_role, db_state, sync_state FROM pg_stat_get_stream_replications();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_archiver where last_failed_time > now() - interval '1 hour';"
```

```sql
ping -c 5 <disaster_recovery_dn_ip>
```

```sql
traceroute <disaster_recovery_dn_ip>
```

**关键发现**: 1. `cm_ctl query` 显示集群状态为 `Degraded`，容灾站点的两个DN节点状态为 `Unknown`。2. `pg_stat_get_stream_replications` 显示对应容灾备DN的WAL sender进程状态为 `disconnected`。3. `pg_stat_archiver` 显示最近1小时内有大量归档失败记录，last_failed_msg 显示“Network is unreachable”。4. 网络测试显示到容灾备DN IP的ping全部超时，traceroute在到达核心交换机后中断。

**考虑的假设**: A5-RC-01, A5-RC-02, A5-RC-03
**排除的假设**: A5-RC-02：检查倒换脚本和CM配置未发现错误（见red_herrings）。A5-RC-03：备集群数据未追齐通常表现为延迟稳定在某个值，而非无限增长，且当前问题是网络完全不通，而非同步慢。

### 根因确认 [T+30m]

联合网络团队进行排查，定位网络中断点。

**确认根因**: A5-RC-01
**证据**: 网络团队确认，连接主数据中心与容灾数据中心的光纤链路因市政施工被意外挖断，导致两个数据中心之间的路由完全中断。这直接解释了所有到容灾IP的网络测试失败、WAL sender断开、心跳超时以及依赖网络的归档命令失败。根本原因是物理网络中断导致数据同步停止。

### 修复措施

启动应急流程，优先恢复业务连续性，待网络修复后重建容灾。

**修复操作**:

- 1. 确认主集群运行正常，业务访问无影响。
- 2. 临时调整归档命令，将WAL归档到本地备用目录，防止pg_xlog目录撑满磁盘：`gs_guc reload -Z datanode -N all -I all -c "archive_command='cp %p /home/omm/archive_temp/%f'"`。
- 3. 联系运营商紧急修复光纤链路。
- 4. 网络恢复后，使用gs_rewind工具重建容灾备库，重新建立同步关系。
- 5. 恢复原有的远程归档配置。
