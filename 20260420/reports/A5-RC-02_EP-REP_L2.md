# 容灾倒换脚本IP配置错误导致主备复制中断与集群降级

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A5-RC-02_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | A5-RC-02 — 倒换脚本配置错误 |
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
  - `synchronous_standby_names` = `'ANY 1 (node_standby)'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A5-RC-02 | RC | 倒换脚本配置错误 | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A5-RC-02** → **OB-035**: 容灾倒换脚本中错误配置了主库的IP地址，导致脚本执行时，主库的WAL sender进程尝试向一个错误的备库地址发送WAL日志，网络连接失败，进程被终止。
- **OB-035** → **OB-043**: WAL sender进程断开后，主备复制链路中断。集群管理器（CM）检测到主备数据同步失败，为了保护数据一致性，自动将集群状态从‘正常’切换为‘降级’，备库不再提供读服务。
- **OB-043** → **OB-034**: 集群进入降级状态后，虽然主库WAL sender进程尝试重建连接，但由于脚本配置的地址错误，连接持续失败。从监控视角看，备库的replay_lsn与主库的sent_lsn差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产主备集群的复制延迟（replication lag）持续升高，已超过10分钟，且延迟值仍在不断增长。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，首先检查主备复制状态和集群状态。

**观察到的现象**: OB-035, OB-043

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.replication_slots;"
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -E '(sender|receiver|fatal|error)'
```

**关键发现**: 1. `pg_stat_replication`视图为空，表明没有活跃的WAL sender进程。2. `cm_ctl query`显示集群状态为‘Degraded’。3. 主库日志中发现大量错误：`FATAL: could not connect to the primary server: could not translate host name "192.168.2.99" to address: Name or service not known` 和 `LOG: terminating walsender process due to replication timeout`。日志显示WAL sender进程在尝试连接一个不存在的IP（192.168.2.99）后超时退出。

**考虑的假设**: A5-RC-01, A5-RC-03
**排除的假设**: A5-RC-01（容灾网络中断）：检查主备节点间网络（ping, telnet），网络连通性正常，排除物理网络问题。, A5-RC-03（备集群数据未追齐）：当前问题是主库无法发送WAL，而非备库回放慢，且备库日志显示未收到任何WAL数据，排除此原因。

### 根因确认 [T+20m]

根据日志中反复出现的错误IP地址（192.168.2.99），DBA怀疑是配置问题。检查与主备复制相关的配置文件，最终定位到容灾管理目录下的自动倒换脚本。

**确认根因**: A5-RC-02
**证据**: 检查容灾倒换脚本 `/opt/ha_switchover.sh`，发现其中硬编码了备库的IP地址为 `standby_ip="192.168.2.99"`，而实际的备库IP是 `192.168.2.2`。该脚本在最近一次维护后被错误修改，并在定时任务中执行，触发了主库复制配置的变更，导致主库使用错误的IP地址尝试连接备库。

### 修复措施

修正倒换脚本中的配置错误，并手动恢复主备复制。

**修复操作**:

- 1. 停止错误的定时倒换脚本任务。
- 2. 编辑 `/opt/ha_switchover.sh`，将 `standby_ip` 变量的值更正为正确的备库IP `192.168.2.2`。
- 3. 在主库上执行 `gs_ctl reload` 重新加载配置（如果配置在postgresql.conf中）。由于是脚本硬编码问题，更直接的方法是重启WAL sender进程。
- 4. 在备库上执行 `gs_ctl restart -D /gaussdb/data/` 以干净的重新建立复制连接（或在主库上通过修改`recovery.conf`/`standby.signal`并触发备库重启）。
- 5. 验证：使用 `cm_ctl query` 确认集群状态恢复为‘Normal’，并使用 `pg_stat_replication` 视图确认复制流已建立且延迟逐渐清零。
