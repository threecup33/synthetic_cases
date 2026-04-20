# 版本不兼容的gs_ctl工具导致备DN接管失败引发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E3-RC-04_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | E3-RC-04 — 版本兼容性问题 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 5.0.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E3-RC-04 | RC | 版本兼容性问题 | root_cause |
| OB-055 | OB | 备DN拒绝接管 | intermediate |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **E3-RC-04** → **OB-055**: 运维人员使用新版本（6.0）的gs_ctl工具对旧版本（5.0）的备DN执行failover命令，由于工具与数据库内核版本不兼容，备DN无法正确解析或执行接管指令，导致接管失败。
- **OB-055** → **OB-043**: 备DN拒绝接管后，集群无法恢复完整的HA能力。CM（Cluster Manager）检测到主DN单点运行，将集群状态标记为降级（Degraded），以保护数据一致性。
- **OB-043** → **OB-005**: 集群降级后，所有写入请求仍由唯一的主DN处理，但部分依赖备DN进行读负载均衡或特定路由的查询，因无法连接到备DN而长时间等待连接或响应，在pg_stat_activity中显示为running状态。
- **OB-005** → **OB-025**: 大量长时间运行的查询（包括被阻塞的写入事务）会持续产生WAL日志。由于集群降级，主DN产生的WAL无法被备DN正常接收和消费，导致WAL在pg_xlog目录下持续堆积，无法被归档或清理，目录大小异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）的异常增长迅速消耗了数据盘的空间，最终触发操作系统级别的磁盘使用率告警。

## 误导假设

### 假设 1: E3-RC-01 — 前置环境条件检查未通过

- 支持该假设的 OB: OB-055
- 排除证据: DBA检查了运维操作日志，发现gs_ctl failover命令已成功执行并返回了‘success’提示，排除了命令因环境检查（如磁盘空间、内存、网络连通性）失败而退出的可能。进一步检查备DN的pg_log，发现错误日志指向‘invalid message format’或‘protocol version mismatch’，而非环境检查失败的错误码。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（DN1）所在服务器的数据盘使用率达到95%，超过85%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录服务器，首先使用df -h确认/data目录使用率确实超过95%。然后定位到占用空间最大的目录是数据库的pg_xlog。检查集群状态，发现集群处于降级模式。

**观察到的现象**: OB-025, OB-043

**执行的命令**:

```sql
df -h /data
```

```sql
du -sh /data/gaussdb/data/dn1/pg_xlog/
```

```sql
cm_ctl query -Cvd
```

```sql
gsql -p 15400 -c "select * from pg_stat_get_wal_senders();"
```

**关键发现**: /data/gaussdb/data/dn1/pg_xlog/目录大小超过200GB。cm_ctl显示集群状态为‘Degraded’，DN2（备）状态为‘Unknown’。pg_stat_get_wal_senders显示到DN2的sender进程状态异常。

**考虑的假设**: E3-RC-01, E3-RC-04
**排除的假设**: E3-RC-01：检查操作日志未发现环境检查失败记录，备DN日志提示协议错误。

### 根因确认 [T+45m]

DBA深入分析备DN（DN2）的日志，并回顾了近期运维操作。发现约在磁盘开始增长前，曾尝试对DN2进行手动故障切换（failover）以进行维护。执行该操作的运维人员使用了另一台已升级至GaussDB 6.0环境中的gs_ctl工具。

**执行的命令**:

```sql
tail -n 100 /data/gaussdb/data/dn2/pg_log/postgresql-*.log
```

```sql
cat /var/log/operation.log | grep 'gs_ctl failover'
```

```sql
/opt/gaussdb/6.0/bin/gs_ctl --version
```

```sql
/data/gaussdb/data/dn1/bin/gs_ctl --version
```

**确认根因**: E3-RC-04
**证据**: 1. DN2的日志文件显示在尝试接管时出现错误：‘FATAL: invalid message format from primary’。2. 操作日志确认使用了/opt/gaussdb/6.0/bin/gs_ctl工具。3. 版本检查确认生产数据库版本为5.0.0，而使用的gs_ctl工具版本为6.0.0。版本不兼容的客户端工具发送了备DN（5.0内核）无法正确解析的指令，导致接管流程中断，备DN进入异常状态。

### 修复措施

1. 紧急清理部分旧WAL文件释放空间。2. 使用与数据库同版本（5.0）的gs_ctl工具，在备DN上执行正确的恢复流程。3. 重建主备复制关系。4. 制定规范，要求运维操作必须使用与目标集群同版本的客户端工具，并在跳板机上部署统一的工具集。

**修复操作**:

- pg_archivecleanup清理部分WAL（评估可清理范围后）
- 使用5.0版本的gs_ctl在DN2执行：gs_ctl build -D /data/gaussdb/data/dn2 -b full
- cm_ctl start -n dn2
- 验证主备同步状态恢复正常
