# 分布式集群因文件系统损坏导致多数派DN异常退出，集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `enable_xlog_prune` = `on`
  - `wal_level` = `hot_standby`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: 文件系统损坏导致DN进程在尝试读取或写入数据文件时遭遇I/O错误，进程无法继续运行而异常退出。
- **OB-056** → **OB-041**: 在分布式集群中，多个DN节点（构成多数派）因文件系统损坏相继异常退出，导致集群无法满足多数派存活要求，CM（Cluster Manager）判定集群不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统发出严重告警，显示GaussDB分布式集群状态为不可用（Unavailable）。所有业务应用连接数据库均失败，返回连接被拒绝的错误。通过CM管理界面查看，集群状态显示为“Degraded”并快速变为“Unavailable”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA立即登录到集群管理节点，使用cm_ctl工具检查集群状态。发现三个DN节点中，有两个（DN1和DN2）状态为“Down”，仅剩一个DN（DN3）状态为“Normal”。尝试通过gsql连接DN1和DN2均失败。检查DN1和DN2的数据库日志（pg_log）。

**观察到的现象**: OB-056

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gsql -h <DN1_IP> -p <port> postgres -c "select 1;"
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-*.log
```

```sql
tail -100 /gaussdb/data/dn2/pg_log/postgresql-*.log
```

**关键发现**: cm_ctl查询确认DN1和DN2已下线。gsql连接DN1和DN2超时。DN1和DN2的数据库日志末尾均显示大量类似的错误信息："PANIC: could not read block 8192 in file \"base/16384/123456\": read only 0 of 8192 bytes" 和 "FATAL:  the database system is not accepting connections"，随后进程终止记录。这表明DN进程在访问数据文件时遇到了严重的I/O错误并崩溃。

**考虑的假设**: A1-RC-02, A1-RC-03, A1-RC-04, A1-RC-07
**排除的假设**: A1-RC-02 (网络分区致多数派DN失联)：通过ping和ssh测试，DN1、DN2的管理网络和数据网络均可达，排除网络分区。, A1-RC-03 (存储介质硬件故障)：检查服务器硬件告警，未发现磁盘控制器或RAID卡告警。初步排除硬件故障。, A1-RC-04 (DN数据文件损坏)：这是一个可能的方向，但需要进一步定位是单一文件损坏还是更广泛的问题。

### 根因确认 [T+25m]

为了确定I/O错误的范围，DBA登录到DN1和DN2所在物理机，尝试直接读取数据库目录外的其他文件，并检查操作系统日志。

**确认根因**: A1-RC-07
**证据**: 在DN1服务器上执行 `dd if=/dev/zero of=/gaussdb/test bs=1M count=100` 命令失败，报错“Input/output error”。检查操作系统日志 `/var/log/messages`，发现大量内核报错：“EXT4-fs error (device sdb1): ext4_find_entry: reading directory lblock 0” 和 “Buffer I/O error on device sdb1”。这表明承载数据库数据目录的文件系统（/dev/sdb1）已经损坏。进一步询问系统管理员得知，该服务器在前一天非正常断电后，未按要求执行fsck检查文件系统。DN2服务器检查后发现了相同的文件系统损坏错误。因此，根本原因是文件系统损坏未修复，导致DN进程无法正常进行I/O操作而崩溃，进而使集群多数派失效。

### 修复措施

由于文件系统损坏，无法在原盘直接恢复。采取以下紧急恢复措施：1. 从备份中恢复数据。2. 修复文件系统。

**修复操作**:

- 协调系统管理员，将损坏的数据库数据目录所在磁盘从服务器上卸载。
- 使用备用服务器，挂载新的干净磁盘，创建文件系统。
- 从最近的物理备份（gs_basebackup）中，使用gs_restore将数据恢复到新的磁盘上。
- 更新CM配置，将DN1和DN2指向新的数据目录和服务器IP（或主机名）。
- 启动新的DN1和DN2节点，并加入集群。
- 启动集群，验证数据一致性和业务连接。
- 制定运维规范，强制要求服务器异常关机后必须进行fsck检查，并加强监控。
