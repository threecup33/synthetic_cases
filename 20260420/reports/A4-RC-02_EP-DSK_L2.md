# CN节点磁盘满导致WAL写入失败，集群连接被拒

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-02_EP-DSK_L2` |
| 生成模式 | direct |
| 根因 | A4-RC-02 — CN磁盘满致WAL写入失败 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_level` = `hot_standby`
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /archive/%f`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-02 | RC | CN磁盘满致WAL写入失败 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-02** → **OB-025**: CN节点磁盘空间耗尽，导致WAL日志文件无法被归档进程清理或回收，新的WAL日志持续写入，但由于空间不足，文件系统可能无法正常扩展WAL文件或记录元数据，造成WAL目录下文件大小异常增长或无法写入新日志。
- **OB-025** → **OB-042**: WAL写入失败（空间不足）会触发数据库进入只读或保护状态，以防止数据不一致。在GaussDB中，这可能导致CN进程拒绝新的客户端连接，以避免处理可能无法持久化的新事务。
- **OB-042** → **OB-024**: 运维监控系统检测到CN节点无法连接（客户端连接被拒绝），触发对节点状态的深度检查，通过SSH登录节点后执行`df -h`命令，发现CN节点的数据盘使用率达到100%，从而直接观测到磁盘使用率超过阈值的现象。

## 诊断过程

### 告警触发 [T+0m]

监控平台收到告警，显示业务应用无法连接到数据库集群，大量连接超时错误。同时，集群管理平台显示其中一个CN节点（cn1）状态为“未知”。

**观察到的现象**: OB-042

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接问题CN节点（cn1），连接被拒绝。转而使用cm_ctl查询集群状态，发现cn1状态异常。登录cn1服务器进行排查。

**观察到的现象**: OB-024, OB-025

**执行的命令**:

```sql
gsql -h cn1 -p 5432 -d postgres -U omm
```

```sql
cm_ctl query -Cvid
```

```sql
ssh omm@cn1
```

```sql
df -h /gaussdb/data
```

```sql
ls -lh /gaussdb/data/pg_xlog/ | head -20
```

```sql
tail -100 /gaussdb/data/pg_log/postgresql-*.log
```

**关键发现**: 1. gsql连接cn1失败，提示'Connection refused'。2. cm_ctl显示cn1节点状态为'down'。3. 登录cn1后，发现数据盘`/gaussdb/data`使用率为100%。4. WAL目录`/gaussdb/data/pg_xlog`下存在大量未归档的WAL文件，且最近日志文件大小为0或异常小。5. 数据库日志（pg_log）中频繁出现'could not write to file "/gaussdb/data/pg_xlog/xxx": No space left on device'和'FATAL:  could not open file "pg_xlog/xxx" (log file 0, segment 0): No such file or directory'错误。

**考虑的假设**: A4-RC-03, A4-RC-01
**排除的假设**: A4-RC-03 (CN与DN连接中断)：检查网络连通性（ping, telnet）及cm_ctl中DN状态，均正常，排除网络问题。, A4-RC-01 (CN进程OOM崩溃)：检查系统日志（/var/log/messages）和进程列表，未发现OOM Killer记录，且gaussdb进程仍在运行但状态异常，排除OOM。

### 根因确认 [T+15m]

结合磁盘空间耗尽、WAL写入错误日志以及CN进程拒绝连接的现象，确认根因。

**确认根因**: A4-RC-02
**证据**: 1. 磁盘使用率100%是直接证据。2. 数据库日志明确显示因磁盘空间不足导致WAL文件写入失败（'No space left on device'）。3. WAL写入失败后，数据库进入保护状态，拒绝新的客户端连接，这与观测到的OB-042现象吻合。4. 检查归档目录`/archive`，发现其所在分区也已满，导致配置的`archive_command`长期失败，WAL日志无法被清理，最终占满数据盘。

### 修复措施

紧急清理磁盘空间，恢复CN节点服务。

**修复操作**:

- 1. 临时清理归档目录`/archive`下的历史备份文件，释放空间。
- 2. 手动执行归档命令，清理积压的WAL日志：`find /gaussdb/data/pg_xlog -name "*" -exec cp {} /archive/ \;` (确保有空间后)。
- 3. 使用`gs_ctl`重启cn1节点的数据库进程：`gs_ctl restart -D /gaussdb/data`。
- 4. 重启后，验证gsql连接和cm_ctl节点状态恢复正常。
- 5. 长期措施：优化归档策略，增加归档目录的磁盘空间或配置定期清理策略；设置更严格的磁盘空间监控告警阈值。
