# 分布式集群因DN数据文件损坏导致查询大面积超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: DN进程在读取损坏的数据文件时，无法正常解析或修复数据页，导致进程因内部错误（如 PANIC）而崩溃退出。
- **OB-056** → **OB-004**: DN进程异常退出后，集群管理器（CM）会尝试重启该DN。在重启期间，该DN负责的数据分片不可用，导致路由到该分片的查询请求失败或超时，整体响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

应用监控系统告警，显示核心交易接口响应时间从平均50ms飙升至5秒以上，大量请求超时。DBA收到用户投诉。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先通过gsql连接到协调节点（CN），查询当前活跃会话和慢SQL。发现大量查询状态为‘active’，但执行时间远超正常。进一步检查集群状态。

**观察到的现象**: OB-004, OB-056

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT datname, usename, application_name, client_addr, state, query_start, now()-query_start as duration, query FROM dbe_perf.session_statistics WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
gs_om -t status --detail
```

**关键发现**: 发现大量查询卡在‘active’状态，等待时间超过10秒。gs_om状态显示，其中一个数据节点（DN1）的状态为‘Unknown’，CM正在尝试重启它，但日志显示重启后很快又异常退出。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-04
**排除的假设**: A1-RC-01 (DN工作负载内存突增超出上限): 检查DN1崩溃前的监控，内存使用率平稳，未触发OOM。, A1-RC-02 (网络分区致多数派DN失联): 检查集群网络和CM日志，其他DN与CN、CM之间心跳正常，未出现网络分区告警。

### 根因确认 [T+25m]

登录到故障DN1所在主机，检查其数据库日志（pg_log）。发现进程在崩溃前反复报出数据页校验错误（checksum失败）或读取特定文件时发生I/O错误。

**确认根因**: A1-RC-04
**证据**: 在DN1的日志文件（/gaussdb/data/dn1/pg_log/postgresql-2024-*.log）中，发现连续多条类似错误：'PANIC: invalid page in block 12345 of relation base/16384/54321' 和 'FATAL: could not read block 12345 in file "base/16384/54321": read only 0 of 8192 bytes'。这表明表文件（OID为54321）的特定数据块已损坏，导致进程无法启动。使用gs_check检查磁盘硬件SMART状态，未发现异常，初步判断为软件或文件系统层导致的静默损坏。

### 修复措施

由于是单个DN故障且集群为三副本，采用从健康副本（DN2）重建故障DN（DN1）的方式恢复。

**修复操作**:

- 1. 通过CM将故障DN1设置为不可用状态，防止其反复重启：`cm_ctl set --param --agent --node=node1 --key="DN1_status" --value="down"`。
- 2. 清理DN1损坏的数据目录：`rm -rf /gaussdb/data/dn1`。
- 3. 使用gs_basebackup从当前健康的备DN（DN2）进行全量重建：`gs_basebackup -D /gaussdb/data/dn1 -h node2 -p 15400 --progress --write-recovery-conf`。
- 4. 修改重建后DN1的配置文件（postgresql.conf, pg_hba.conf）以匹配集群配置。
- 5. 通过CM重新将DN1加入集群并启动：`cm_ctl start --node=node1 --dn`。
- 6. 监控DN1启动后的数据同步状态，确认其追平主DN。
- 7. 对损坏的表文件对应的业务表执行数据完整性校验（如count(*), 关键字段查询）。
