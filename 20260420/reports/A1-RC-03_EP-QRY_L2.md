# 分布式集群因存储坏块导致DN异常退出引发查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-03_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | A1-RC-03 — 存储介质硬件故障（SMART/坏块） |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `enable_thread_pool` = `on`
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-03 | RC | 存储介质硬件故障（SMART/坏块） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-03** → **OB-056**: 存储介质出现物理坏块，当DN进程尝试读取或写入损坏的数据页时，会触发I/O错误，导致数据库进程（gaussdb）因无法处理该错误而异常崩溃退出。
- **OB-056** → **OB-040**: DN进程异常退出后，集群管理器（CM）通过心跳机制检测到该DN节点不再响应，CM会更新集群状态，将该DN标记为下线（Down）。
- **OB-040** → **OB-004**: 在分布式架构下，一个DN下线导致其负责的数据分片不可访问。当应用查询路由到CN，CN需要访问该分片数据时，会因无法连接到目标DN而超时或等待重试，最终表现为整个查询的响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警，多个核心业务查询响应时间从毫秒级飙升至数十秒，大量请求超时，用户投诉服务卡顿。通过gsql连接CN节点，执行简单查询也感觉明显延迟。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

首先检查CN节点负载和连接池。使用gsql连接CN，查询dbe_perf.session_stat视图，发现大量查询状态为‘active’，但等待事件并非锁等待，而是‘CN wait for response from DNs’。同时，使用cm_ctl query命令查看集群状态。

**观察到的现象**: OB-040, OB-004

**执行的命令**:

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, state, detail_information FROM pgxc_node WHERE node_type='D';"
```

```sql
cm_ctl query -Cvid
```

```sql
gsql -d postgres -p 25308 -c "SELECT query, waiting, wait_event FROM dbe_perf.session_stat WHERE state='active' AND application_name NOT LIKE '%gs_clean%' LIMIT 10;"
```

**关键发现**: 1. 查询pgxc_node发现，其中一个DN（dn_6002）的状态为‘Down’。2. cm_ctl query确认该DN已被CM标记为故障下线。3. session_stat中大量查询在等待DN响应，且目标DN正是dn_6002。

**考虑的假设**: A1-RC-02, A1-RC-05
**排除的假设**: A1-RC-02（网络分区）：通过ping和ssh测试，到故障DN的网络是通的，且同节点其他服务正常，排除网络问题。, A1-RC-05（内存泄漏）：登录故障DN主机，检查系统日志/var/log/messages和GaussDB日志pg_log/，未发现OOM Killer记录或内存耗尽告警。

### 根因确认 [T+20m]

登录故障DN主机，尝试手动启动DN进程失败。检查GaussDB的pg_log日志，发现进程在崩溃前有大量I/O错误日志，指向特定的数据文件。进一步检查操作系统日志和磁盘SMART信息。

**确认根因**: A1-RC-03
**证据**: 1. 在故障DN的pg_log/postgresql-2024-xx-xx_xxxxxx.log中，发现关键错误："PANIC: could not read block xx in file \"base/16384/12345\": read only 0 of 8192 bytes"，随后进程终止。2. 检查操作系统日志/var/log/messages，发现对应时间点有磁盘驱动报错："sdX: device block yyyy, sector zzzzz: I/O error"。3. 使用smartctl -a /dev/sdX命令检查疑似故障磁盘，SMART属性‘Reallocated_Sector_Ct’和‘Current_Pending_Sector’计数异常高，确认存在物理坏块。

### 修复措施

由于是存储硬件故障，且已导致数据页损坏，需更换磁盘并从备份恢复数据。

**修复操作**:

- 1. 通过cm_ctl set --mode single -D /path/to/data -n dn_6002 将故障DN设置为单机模式，防止CM干扰。
- 2. 协调硬件团队更换故障磁盘。
- 3. 使用最新的物理备份（gs_basebackup生成）和连续的WAL归档日志，在新磁盘上重建该DN数据目录。
- 4. 使用gs_ctl启动重建后的DN为备机，等待其追平数据。
- 5. 通过cm_ctl switchover或failover将其重新加入集群，恢复数据分片服务。
- 6. 对恢复后的数据进行完整性校验（如使用gs_check工具）。
