# 主DN磁盘坏块导致进程崩溃及查询响应飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `synchronous_standby_names` = `ANY 1(dn_standby1, dn_standby2)`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: DN数据目录所在的磁盘出现物理坏块，导致数据库进程在读取或写入关键数据文件（如pg_control、数据页）时遭遇I/O错误，进程因无法继续运行而崩溃退出。
- **OB-056** → **OB-004**: 主DN进程异常退出后，集群协调器（CM）会触发故障切换流程，将备DN提升为新主。在此期间，集群处于短暂的不可用或降级状态，新的客户端连接和查询请求会被阻塞或重试，导致应用感知到的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示核心业务数据库的查询平均响应时间（P99）从正常的50ms内飙升至5秒以上，应用侧出现大量超时告警和用户投诉。通过gsql连接数据库执行简单查询（如 SELECT 1;）也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录数据库主机，首先检查集群状态和数据库活动会话。发现部分查询在pg_stat_activity中状态为‘active’但执行时间异常长。同时，通过cm_ctl查询集群状态，发现主DN（dn1）状态异常。

**观察到的现象**: OB-004, OB-056

**执行的命令**:

```sql
gsql -p 26000 -d postgres -c "SELECT datname, usename, application_name, state, now()-query_start AS duration, query FROM pg_stat_activity WHERE state='active' ORDER BY duration DESC LIMIT 10;"
```

```sql
cm_ctl query -Cvid
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

**关键发现**: 1. pg_stat_activity显示有多个活跃查询已运行超过30秒。2. cm_ctl query显示dn1状态为‘Down’，集群状态为‘Degraded’。3. 主DN（dn1）的日志文件末尾出现大量‘PANIC’错误，提示‘could not read block XXX in file "base/16384/12345": read only 0 of 8192 bytes’以及‘invalid page header in block XXX’。这表明数据文件读取失败。

**考虑的假设**: A1-RC-02, A1-RC-04, A1-RC-03
**排除的假设**: A1-RC-02（网络分区）：通过ping和ssh测试，主备节点间网络连通性正常，排除网络问题。, A1-RC-04（DN数据文件损坏）：虽然日志提示数据页损坏，但需要区分是逻辑损坏还是物理介质故障。

### 根因确认 [T+15m]

怀疑是底层存储硬件问题。登录到dn1所在物理主机，检查磁盘SMART状态和系统dmesg日志。

**确认根因**: A1-RC-03
**证据**: 1. 执行命令 `smartctl -a /dev/sdb`（假设数据盘为/dev/sdb），输出显示‘Reallocated_Sector_Ct’和‘Current_Pending_Sector’属性值非常高，且SMART整体健康评估为‘FAILED’。这明确指示磁盘存在大量重映射扇区和待处理坏块。2. 系统dmesg日志中同时段存在对应磁盘的I/O错误记录：‘blk_update_request: I/O error, dev sdb, sector XXXX’。结合数据库日志中的读页失败，根因确认为存储介质硬件故障（坏块）。

### 修复措施

立即启动应急恢复流程。由于是主备架构且备库健康，优先保障业务连续性，然后修复故障盘。

**修复操作**:

- 1. 确认cm_ctl query显示备DN（dn_standby1）已自动提升为新的主DN，集群状态恢复为‘Normal’。
- 2. 通知业务方连接串可能指向旧主IP，需确认应用是否支持自动重连或需更新配置。
- 3. 将故障节点（原dn1）从集群中隔离，防止其异常启动影响集群。使用 `cm_ctl set --param --agent --node-id=1 -D /gaussdb/data/dn1 --server-mode=stop` 强制停止其进程。
- 4. 联系硬件运维团队更换故障磁盘。
- 5. 在新磁盘上，使用 `gs_basebackup -D /gaussdb/data/new_dn1 -h <新主DN IP> -p 26000` 从当前主DN拉取全量备份进行数据重建。
- 6. 重建完成后，修改配置文件，使用 `cm_ctl set --param --agent --node-id=1 -D /gaussdb/data/new_dn1 --server-mode=start` 将新节点作为备DN重新加入集群。
