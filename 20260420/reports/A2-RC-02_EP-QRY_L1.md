# 分布式集群因单DN磁盘故障降级导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A2-RC-02_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A2-RC-02 — 少数派DN磁盘故障 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `replication_num` = `2`
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A2-RC-02 | RC | 少数派DN磁盘故障 | root_cause |
| OB-043 | OB | 集群进入降级运行状态 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A2-RC-02** → **OB-043**: 少数派DN（例如，一个备DN）的磁盘发生物理故障（如坏道），导致该DN进程无法正常读写数据文件或WAL日志，进程异常退出。集群管理器（CM）检测到该DN下线，但由于多数派DN仍健康，集群进入降级运行状态，数据分片副本数减少，冗余度下降。
- **OB-043** → **OB-004**: 集群降级后，原本由故障DN承载的部分数据分片变为单副本或副本数不足。当查询路由到这些分片时，无法利用备库进行负载分担或并行读取，所有读写压力集中到剩余的健康主DN上，导致该DN的CPU、I/O资源成为瓶颈，进而引起涉及该分片的查询响应时间普遍升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用告警，多个核心业务查询响应时间（P99）从平时的100ms内飙升至5秒以上，部分查询超时。通过gsql连接到CN节点，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查CN和DN的负载。通过gsql在CN上查询dbe_perf.session_stat视图，发现大量活跃查询状态为‘active’，且等待事件多为‘DataFileRead’和‘CPU’。检查集群状态是首要任务。

**观察到的现象**: OB-043, OB-018

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, status, build_info FROM pgxc_node;"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -c "SELECT * FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 10;"
```

**关键发现**: pgxc_node视图显示所有节点状态均为‘Normal’，但cm_ctl query命令输出显示，DN2实例的状态为‘Down’，且集群状态显示为‘Degraded’。dbe_perf.session_stat显示大量查询在等待I/O。

**考虑的假设**: B1-RC-01, C4-RC-01
**排除的假设**: B1-RC-01 (缺少必要索引)：检查慢查询的执行计划，发现其计划并未发生突变，且相关表索引存在。排除索引问题。, C4-RC-01 (磁盘I/O时延高)：虽然观测到I/O等待，但这是结果而非原因。需要定位导致I/O等待和DN下线的根本原因。

### 根因确认 [T+20m]

聚焦于DN2下线原因。登录DN2所在物理主机，检查GaussDB进程和日志。

**确认根因**: A2-RC-02
**证据**: 1. 使用ps命令发现GaussDB进程不存在。2. 检查DN2的pg_log日志，发现大量‘could not read block XXX in file "base/XXX/XXX": Input/output error’错误，随后进程崩溃退出。3. 检查操作系统日志（/var/log/messages），发现对应磁盘设备报告‘I/O error’和‘medium error’的SCSI错误。4. 使用smartctl检查该磁盘，确认SMART状态失败，存在不可修复的扇区。这表明是少数派DN（DN2）的磁盘硬件故障导致其进程异常退出，进而触发集群降级。

### 修复措施

由于是少数派故障，集群仍可读写，但性能受损。采取以下措施：

**修复操作**:

- 1. 联系基础设施团队，申请更换故障磁盘。
- 2. 在CM管理界面，将故障DN2标记为不可用，防止自动拉起失败。
- 3. 待新磁盘就位后，使用gs_ctl工具结合gs_basebackup从健康的主DN1重建DN2实例。
- 4. 重建完成后，通过cm_ctl工具将DN2重新加入集群，恢复副本数。
- 5. 监控集群状态和查询性能，确认恢复正常。
