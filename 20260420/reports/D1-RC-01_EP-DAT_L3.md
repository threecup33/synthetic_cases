# 主备切换后数据页checksum校验失败故障诊断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-01_EP-DAT_L3` |
| 生成模式 | direct |
| 根因 | D1-RC-01 — 主备切换旧主未完全停止（脑裂） |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_standby_names` = `'*'`
  - `wal_log_hints` = `on`
  - `data_checksums` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-01 | RC | 主备切换旧主未完全停止（脑裂） | root_cause |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-01** → **OB-035**: 主备切换过程中，旧主节点因网络抖动或进程hang未完全停止，导致其WAL sender进程与备库的连接异常断开，但旧主自身可能仍在运行。
- **OB-035** → **OB-034**: WAL sender进程断开后，主备复制链路中断，备库无法接收新的WAL日志，导致备库的replay_lsn与主库的sent_lsn差距持续拉大，表现为复制延迟持续升高。
- **OB-034** → **OB-004**: 由于主备复制延迟过高，应用通过读写分离中间件连接到备库的读请求，可能读到过期的数据，当应用逻辑依赖最新数据时，会触发重试或等待，导致查询响应时间异常升高。
- **OB-004** → **OB-005**: 部分关键业务查询因等待数据一致性或锁资源，在响应时间升高后，最终表现为长时间处于running状态，无法完成。
- **OB-005** → **OB-048**: DBA为了排查长时间运行的查询，尝试对相关表执行VACUUM或ANALYZE操作以释放锁或更新统计信息。这些操作需要读取数据页，触发了GaussDB的数据页checksum校验机制，发现旧主节点在脑裂期间写入的、未被同步到新主的数据页，其checksum与新主集群的WAL日志流不匹配，从而报出checksum校验失败错误。

## 误导假设

### 假设 1: D1-RC-02 — 读写分离路由错误读到高延迟备库

- 支持该假设的 OB: OB-004, OB-005
- 排除证据: DBA检查了读写分离中间件的路由日志和配置，确认读请求确实被正确路由到了备库。但进一步检查发现，即使将应用连接直接指向主库执行相同查询，响应时间依然异常且最终出现checksum错误。这表明问题根源不是路由错误导致的读取延迟数据，而是数据本身存在不一致。同时，检查备库的`pg_stat_replication`视图，发现`state`字段为`'streaming'`，但`sent_lsn`与`replay_lsn`差距巨大且不再变化，说明复制已中断，而非单纯延迟。这排除了D1-RC-02。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控告警，显示在业务表`t_order`上执行`ANALYZE`操作时，数据库日志(pg_log)中报出"invalid page in block XXX of relation base/XXX/XXX"错误，提示数据页checksum校验失败(OB-048)。同时，业务侧反馈部分订单查询响应极慢。

**观察到的现象**: OB-048

### 排查过程 [T+15m]

DBA首先登录数据库，检查当前集群状态和慢查询。使用`gsql`连接后，查询`dbe_perf.session_stat_activity`视图，发现大量查询处于`active`状态且执行时间超过5分钟(OB-005)。检查系统负载，CPU和IO均正常。怀疑是锁竞争或统计信息问题。尝试对相关表执行`VACUUM VERBOSE t_order;`，同样触发checksum错误。同时，业务反馈查询响应时间普遍升高(OB-004)。考虑到业务使用了读写分离，DBA首先怀疑是否读流量被路由到了延迟很高的备库(D1-RC-02)。

**观察到的现象**: OB-005, OB-004, OB-048

**执行的命令**:

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, state, query_start, query FROM dbe_perf.session_stat_activity WHERE state='active' AND now() - query_start > interval '5 min' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "VACUUM VERBOSE t_order;"
```

**关键发现**: 发现多个活跃长查询；执行VACUUM时在日志中确认了checksum错误。

**考虑的假设**: D1-RC-02
**排除的假设**: D1-RC-02 (通过检查路由日志和直接连接主库测试排除)

### 根因确认 [T+45m]

排除路由问题后，DBA检查主备复制状态。发现备库的复制延迟极大且不再增长。进一步检查系统日志，发现约在1小时前，因主机房网络抖动，触发了高可用组件`cm_ctl`执行了一次主备切换。但旧主节点的`gs_ctl stop`命令因进程hang住未能完全停止。旧主在未完全停止的情况下，仍然接受了少量写请求（来自未及时断开连接的客户端），这些写入产生了WAL日志，但由于WAL sender已断开(OB-035)，并未同步到新主（即原备库）。这就导致了旧主和新主的数据分叉（脑裂）。新主晋升后，其WAL流是连续的。当在新主上读取那些在脑裂期间被旧主修改过的数据页时，由于`wal_log_hints`为on，GaussDB会使用WAL日志中的完整页映像来覆盖数据页，但脑裂期间旧主产生的WAL不在新主的WAL流中，因此校验失败。

**执行的命令**:

```sql
gsql -h standby_ip -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -h primary_ip -d postgres -c "SELECT pid, application_name, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"
```

```sql
ssh primary_host "tail -100 /var/log/messages | grep -E '(cm_ctl|gs_ctl|failover)'"
```

```sql
ssh old_primary_host "ps aux | grep gaussdb"
```

**确认根因**: D1-RC-01
**证据**: 1. `cm_ctl`日志确认了1小时前执行了switchover。2. 在当前备库（原主）的`pg_stat_replication`视图中，`state`为`'streaming'`但`replay_lsn`远落后于`sent_lsn`且长时间不变(OB-034)。3. 在旧主服务器上，发现`gaussdb`进程仍然存在，但`cm_ctl query`显示其状态为`Unknown`。4. 对比旧主和新主上`t_order`表特定数据页的page header信息（通过`gs_dump --table=t_order --section=pre-data`和直接读取page工具），发现LSN不一致，证实数据分叉。

### 修复措施

立即停止旧主节点上的`gaussdb`进程。由于脑裂期间写入的数据量很少且可识别，采用从新主全量重建备库的方式恢复数据一致性。修复后，重新建立主备复制关系。

**修复操作**:

- ssh old_primary_host "cm_ctl stop -n <old_primary_node_id> -D $GAUSSDATA -m immediate" (强制停止)
- 在新主库执行：`gs_basebackup -D /path/to/new_standby_data -h <new_primary_ip> -p <port> -U repluser`
- 配置新备库的recovery.conf，启动备库
- 监控主备复制状态直至延迟为0
- 对业务表执行全面的`VACUUM`和`ANALYZE`
