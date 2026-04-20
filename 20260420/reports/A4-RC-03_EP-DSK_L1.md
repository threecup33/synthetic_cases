# CN节点网络中断导致WAL堆积触发磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-03_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-03 — CN与DN连接中断 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_keep_segments` = `1024`
  - `max_connections` = `1000`
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -a %p`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-03 | RC | CN与DN连接中断 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **A4-RC-03** → **OB-025**: CN节点与所有DN节点的网络连接中断，导致CN无法向DN发送查询请求和接收结果。CN上的事务无法正常提交或回滚，大量事务处于挂起状态，持续产生WAL日志，但由于连接中断，这些WAL日志无法被正常清理或归档，导致WAL目录（pg_xlog）大小持续异常增长。
- **OB-025** → **OB-024**: WAL目录（pg_xlog）的异常增长持续消耗磁盘空间，最终导致该CN节点所在的数据盘使用率超过告警阈值（例如95%），触发磁盘空间告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示生产环境GaussDB集群中一个CN节点的数据盘使用率达到97%，超过95%的告警阈值。

**观察到的现象**: OB-024

### 排查过程 [T+5m]

DBA登录告警CN节点，首先检查磁盘空间占用详情，发现pg_xlog目录占用异常巨大。同时，通过gsql连接本地数据库检查集群状态和活动会话，发现大量查询处于‘idle in transaction’状态，且无法执行任何涉及DN的查询。

**观察到的现象**: OB-025, OB-005

**执行的命令**:

```sql
df -h /data/gaussdb
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
gsql -p 5432 -d postgres -c "SELECT pid, state, query, application_name FROM dbe_perf.session_statistics WHERE state='idle in transaction' LIMIT 10;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT * FROM pgxc_node;"
```

```sql
gsql -p 5432 -d postgres -c "SELECT count(*) FROM t1;"
```

**关键发现**: 1. /data/gaussdb/data/pg_xlog目录占用超过200GB，远超正常范围（通常几十GB）。2. session_statistics视图显示有数百个会话处于‘idle in transaction’状态。3. 执行简单的跨DN查询（如SELECT count(*) FROM t1;）长时间无返回，最终报错‘connection to DN failed’。4. pgxc_node视图显示所有DN状态为‘Unknown’，而非‘Normal’。

**考虑的假设**: C3-RC-03, C3-RC-05, A4-RC-03
**排除的假设**: C3-RC-03（表膨胀）：检查主要业务表大小无异常突增。, C3-RC-05（日志无限增长）：检查pg_log目录大小正常，且日志轮转配置正确。

### 根因确认 [T+20m]

进一步排查网络连通性。在CN节点上尝试使用gsql直连各个DN的端口，均失败。检查CN节点网络配置和防火墙规则，发现因运维操作失误，误将CN节点业务网卡的防火墙规则设置为拒绝所有出站连接，导致CN与所有DN的TCP连接中断。

**确认根因**: A4-RC-03
**证据**: 1. 在CN节点执行 `telnet <DN1_IP> <DN_PORT>` 命令全部超时。2. 执行 `iptables -L -n` 发现OUTPUT链存在一条错误的REJECT规则，阻止了所有到DN网段的出站连接。3. 由于连接中断，CN上的事务无法推进，持续持有快照并产生WAL，但WAL发送和清理流程依赖与DN的协调，因此WAL在CN本地不断累积。

### 修复措施

修复网络配置，恢复CN与DN的连接，并清理积压的WAL。

**修复操作**:

- 在CN节点上，使用root权限执行 `iptables -D OUTPUT <规则编号>` 删除错误的防火墙规则。
- 重启CN的GaussDB进程以重建与所有DN的连接：`gs_ctl restart -D /data/gaussdb/data -Z coordinator`。
- CN重启后，观察WAL目录（pg_xlog）大小开始下降，磁盘使用率恢复正常。
- 通知应用侧检查并重试因连接中断而失败的事务。
