# 分布式GaussDB集群因DN数据文件损坏导致集群不可用及查询超时

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-04_EP-QRY_L3` |
| 生成模式 | direct |
| 根因 | A1-RC-04 — DN数据文件损坏 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `enable_dcf` = `on`
  - `replconninfo1` = `localhost=192.168.1.11 localport=5433 localheartbeatport=5434 remotehost=192.168.1.12 remoteport=5433 remoteheartbeatport=5434`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-04 | RC | DN数据文件损坏 | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A1-RC-04** → **OB-056**: DN进程在尝试读取或写入损坏的数据文件时，遇到不可恢复的I/O错误或数据页校验失败，导致进程崩溃并异常退出。
- **OB-056** → **OB-040**: 集群管理器（CM）通过心跳机制监控DN状态。当DN进程异常退出后，CM无法收到该DN的心跳响应，连续超时后，CM会检测并标记该DN为下线状态。
- **OB-040** → **OB-041**: 在分布式部署中，多数派DN下线导致集群无法满足数据一致性和可用性要求，CM将集群状态切换为不可用（Unavailable），拒绝所有读写请求。
- **OB-041** → **OB-042**: 集群进入不可用状态后，CN节点（协调节点）会拒绝所有新的客户端连接请求，并断开现有连接，以保护数据一致性。
- **OB-042** → **OB-004**: 客户端应用无法建立新的数据库连接，所有查询请求在连接阶段即失败或超时，从应用视角表现为查询响应时间急剧升高直至完全不可用。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-056
- 排除证据: 通过检查DN进程退出前的系统日志（`/var/log/gaussdb/pg_log/dn_xxxx/postgresql-xxxx-xx-xx_xxxxxx.log`），未发现与内存不足（OOM）相关的内核日志或数据库的`Out of memory`错误。同时，检查操作系统监控历史，在DN崩溃前，节点的内存使用率并未达到峰值，且`/proc/meminfo`历史数据也未显示内存耗尽。排除了内存突增导致进程被OOM Killer终止的可能性。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，核心交易服务的数据库查询响应时间（P99）从正常的50ms内飙升至5秒以上，随后大量请求超时。应用日志中频繁出现数据库连接失败的错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA尝试通过gsql连接数据库，发现连接被拒绝。立即登录到集群管理节点，使用cm_ctl工具检查集群状态。

**观察到的现象**: OB-041, OB-042

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
gsql -h 192.168.1.10 -p 5432 -U monitor -d postgres -c "select * from pg_stat_activity;"
```

**关键发现**: `cm_ctl query`显示集群状态为`Unavailable`。`cm_ctl check`详细输出显示，DN实例`dn_6001`状态为`Down`，其他DN和CN状态正常。通过gsql连接CN失败，确认客户端连接被拒绝。

**考虑的假设**: A1-RC-01, A1-RC-04
**排除的假设**: A1-RC-01 (通过检查系统内存监控和DN日志，未发现OOM证据)

### 根因确认 [T+25m]

登录到运行`dn_6001`的物理节点，检查数据库进程和日志。发现gaussdb进程已不存在。检查数据库日志文件，发现关键错误信息。

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

```sql
dmesg | tail -20
```

**确认根因**: A1-RC-04
**证据**: 在DN日志中发现以下连续错误：`PANIC: invalid page in block 12345 of relation base/16384/54321`，随后进程终止。这表明数据库进程在访问特定数据文件（OID为54321的表或索引）的某个数据页时，遇到了页面头信息无效或校验和（checksum）错误，属于典型的数据文件损坏。操作系统dmesg中没有硬件I/O错误，初步排除存储硬件故障（A1-RC-03）。

### 修复措施

由于是单DN故障且集群已不可用，采取紧急恢复措施。

**修复操作**:

- 1. 使用cm_ctl停止整个集群：`cm_ctl stop`。
- 2. 从最近的物理备份中，恢复损坏的DN（dn_6001）的数据目录。
- 3. 启动集群：`cm_ctl start`。
- 4. 验证集群状态和数据一致性。
- 5. 事后分析：调查数据文件损坏的原因（如：异常断电、文件系统bug、备份恢复过程中的错误等）。
