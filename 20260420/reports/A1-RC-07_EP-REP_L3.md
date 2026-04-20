# 文件系统损坏导致DN异常退出引发集群不可用与复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-REP_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: 文件系统损坏导致DN进程在尝试读取或写入关键数据文件（如pg_xlog, pg_control）时遇到I/O错误，进程因无法继续运行而异常退出。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳检测机制发现该DN节点无响应，连续超时后将其标记为下线状态。
- **OB-040** → **OB-041**: 在分布式（CN/DN）架构下，多数派DN下线导致集群无法满足数据一致性要求，CM触发集群状态切换，整个集群进入不可用状态，拒绝所有读写请求。
- **OB-041** → **OB-035**: 集群进入不可用状态后，主DN上的WAL sender进程因无法与备DN建立有效连接或内部状态异常而主动断开，停止发送WAL日志。
- **OB-035** → **OB-034**: WAL sender进程断开导致主库产生的WAL日志无法传输到备库，备库的replay_lsn停滞不前，而主库的sent_lsn持续增长，复制延迟持续升高直至无限大。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过查询系统视图 `dbe_perf.session_memory` 和 `dbe_perf.session_stat`，未发现故障前DN有异常的内存使用高峰。检查操作系统日志（`/var/log/messages`）和GaussDB日志（`pg_log/`），均未记录OOM Killer触发或进程因内存不足被终止的信息。`gs_ssh -c "free -m"` 命令显示故障发生时，服务器仍有充足的可用内存。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示生产集群主备复制延迟持续升高，已超过30分钟。同时，应用侧反馈部分查询超时。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，使用gsql检查复制状态。发现WAL sender进程状态异常。尝试连接备库失败，提示集群状态异常。使用cm_ctl工具检查集群状态。初步怀疑是某个DN节点故障。

**观察到的现象**: OB-035, OB-041, OB-040

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -h standby_ip -d postgres -c "SELECT 1;"
```

```sql
cm_ctl query -Cvd
```

```sql
cm_ctl check
```

**关键发现**: 主库查询显示WAL sender进程状态为`NULL`或已消失。连接备库被拒绝。`cm_ctl query` 显示集群状态为 `Unavailable`，且有两个DN节点状态为 `Down`。`cm_ctl check` 报告多数派DN失联。

**考虑的假设**: A1-RC-01, A1-RC-02, A1-RC-07
**排除的假设**: A1-RC-01：内存监控和日志无OOM证据。A1-RC-02：初步网络检查（ping, traceroute）显示DN节点间网络连通性正常，排除网络分区。

### 根因确认 [T+25m]

DBA登录到状态为Down的DN节点所在服务器。首先检查DN进程，发现已不存在。尝试手动启动DN进程失败。检查操作系统日志发现关键线索。最终定位到文件系统问题。

**确认根因**: A1-RC-07
**证据**: 1. 执行 `gs_ctl start -D /gaussdb/data/dn1` 启动DN，进程短暂出现后立刻退出，日志报错 `"could not open file \"/gaussdb/data/dn1/global/pg_control\": Input/output error"`。2. 检查操作系统日志 `/var/log/messages`，发现多条关于该数据目录所在磁盘的 `EXT4-fs error` 和 `journal commit I/O error` 记录。3. 执行 `dmesg | grep -i error` 也显示相关块设备I/O错误。4. 询问系统管理员得知，该服务器前一日异常断电后未进行文件系统一致性检查（fsck）。

### 修复措施

在确保有完整备份的前提下，进行故障恢复。

**修复操作**:

- 协调运维团队，将受影响的DN节点服务器下线。
- 在维护窗口，对故障磁盘执行完整的 `fsck -y /dev/sdX` 文件系统检查与修复。
- 修复后，使用 `gs_basebackup` 从健康的主DN重新拉取数据，重建故障DN的数据目录。
- 使用 `cm_ctl start -n node_name` 将修复后的DN节点重新加入集群。
- 监控集群状态直至恢复 `Normal`，并验证数据一致性与复制延迟恢复正常。
