# 文件系统损坏与存储性能退化叠加导致集群不可用及复制延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-REP_L4` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
| 复杂度等级 | L3 (score=11) |
| 链路深度 | 5 |
| 涉及 OB 数 | 7 |
| 误导假设数 | 2 |
| 根因汇聚数 | 2 |

## 环境信息

- 集群类型: 分布式
- 节点数: 9
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `wal_sender_timeout` = `60s`
  - `heartbeat_timeout` = `10s`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-039 | OB | 多个DN心跳连续超时 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | intermediate |
| OB-042 | OB | 客户端连接全部被拒绝 | surface |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-07** → **OB-031**: 文件系统元数据损坏导致底层I/O路径异常，读写操作需要额外的检查和重试，表现为存储读写延迟显著增加。
- **C4-RC-05** → **OB-031**: 存储硬件（如SSD）性能退化，导致物理读写延迟升高，直接影响数据库进程的I/O响应时间。
- **OB-031** → **OB-035**: 主DN的WAL sender进程向备DN发送WAL日志时，因底层存储I/O延迟过高，导致发送超时或写入本地WAL文件失败，进程异常断开。
- **OB-035** → **OB-034**: WAL sender进程频繁断开，导致主备之间的WAL日志流传输中断，备库无法及时接收和应用日志，复制延迟持续累积并升高。
- **OB-031** → **OB-039**: CM（Cluster Manager）进程与DN之间的心跳检测依赖网络和本地I/O，存储I/O延迟过高导致心跳包无法在规定时间内被DN处理或响应，CM连续检测到心跳超时。
- **OB-039** → **OB-040**: CM在连续检测到多个DN心跳超时后，根据集群仲裁规则，判定这些DN节点已下线，更新集群状态。
- **OB-040** → **OB-041**: 由于多个DN（构成多数派）被CM判定下线，集群无法满足多数派存活的要求，CM将集群状态置为不可用（Unavailable），停止对外服务。
- **OB-041** → **OB-042**: 集群进入不可用状态后，CM会通知所有CN节点拒绝新的客户端连接请求，已建立的连接也可能被断开，导致客户端无法连接数据库。

## 误导假设

### 假设 1: A1-RC-01 — DN工作负载内存突增超出上限

- 支持该假设的 OB: OB-039, OB-040, OB-041
- 排除证据: 通过 gsql 连接到尚可访问的 CN，查询 `dbe_perf.session_memory` 和 `dbe_perf.session_stat` 视图，发现各 DN 节点的内存使用率（`process_memory`, `dynamic_used_memory`）均处于正常水位（~70%），未触发内存告警阈值。同时，操作系统 `free -m` 命令显示仍有可用内存，且 `/var/log/messages` 中无 OOM Killer 相关日志。排除了内存突增导致进程崩溃或心跳无响应的可能。

### 假设 2: A1-RC-02 — 网络分区致多数派DN失联

- 支持该假设的 OB: OB-035, OB-039, OB-040
- 排除证据: 在运维网络设备上检查交换机端口状态，未发现错误或丢包激增。在 CM 节点和问题 DN 节点上执行 `ping` 和 `mtr` 命令，网络双向连通性正常，延迟在基线范围内。使用 `cm_ctl query -Cvid` 查看集群拓扑，所有节点网络状态均显示为正常。此外，同一机架内其他非数据库服务的网络通信正常，排除了网络分区问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台连续告警：1）主备复制延迟持续升高（OB-034），延迟从几分钟迅速增长到超过1小时；2）随后出现集群状态异常告警。DBA尝试通过应用连接串连接数据库失败。

**观察到的现象**: OB-034, OB-042

### 排查过程 [T+5m]

DBA首先尝试通过gsql直连CN和DN，发现大部分连接被拒绝。通过运维跳板机登录到CM主节点，使用cm_ctl命令查看集群状态。

**观察到的现象**: OB-040, OB-041, OB-042, OB-005

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
cm_ctl check
```

```sql
gsql -h <cn_ip> -p <port> postgres -c "SELECT * FROM dbe_perf.global_thread_wait_status WHERE wait_status='active' LIMIT 10;"
```

**关键发现**: `cm_ctl query` 显示集群状态为 `Unavailable`，3个DN节点状态为 `Down`。`cm_ctl check` 报告与这些DN节点的心跳超时。gsql连接少数未宕机的CN成功，但执行查询极慢或超时。

**考虑的假设**: A1-RC-01, A1-RC-02
**排除的假设**: A1-RC-01 (通过内存查询排除), A1-RC-02 (通过网络测试排除)

### 排查过程 [T+25m]

排除内存和网络问题后，聚焦存储和DN进程本身。登录到状态为Down的DN节点，检查数据库进程和日志。

**观察到的现象**: OB-046, OB-035, OB-031, OB-037

**执行的命令**:

```sql
ps aux | grep gaussdb
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-*.log
```

```sql
iostat -xmt 1
```

```sql
dmesg | tail -50
```

**关键发现**: 发现gaussdb进程仍在运行但CPU使用率为0（OB-046）。数据库日志中有大量 `WARNING: could not write to file "pg_wal/...": No space left on device` 和 `FATAL: could not receive data from WAL stream` 错误（关联OB-035）。`iostat` 显示 `await` 指标持续超过500ms（OB-031）。`dmesg` 中发现大量文件系统错误：`EXT4-fs error (device sdb1): ext4_find_entry: reading directory #...` 以及块设备I/O错误。

**考虑的假设**: A1-RC-03, A1-RC-04, A1-RC-07, C4-RC-05

### 根因确认 [T+50m]

深入分析存储层。检查磁盘SMART状态，并对文件系统进行只读检查。

**执行的命令**:

```sql
smartctl -a /dev/sdb
```

```sql
fsck -n /dev/sdb1
```

```sql
cat /sys/block/sdb/queue/hw_sector_size
```

```sql
fio --name=randread --ioengine=libaio --rw=randread --bs=4k --numjobs=1 --size=1G --runtime=60 --time_based --filename=/gaussdb/data/test.fio --output-format=json
```

**关键发现**: 1) SMART检查显示磁盘重分配扇区计数（Reallocated_Sector_Ct）和硬件ECC恢复错误率极高，确认存储硬件性能严重退化（C4-RC-05）。2) `fsck -n` 检查报告文件系统存在严重的元数据不一致和目录项损坏，但系统从未在启动时完成完整的 `fsck` 修复（A1-RC-07）。3) FIO测试显示该磁盘的4K随机读延迟和IOPS远低于正常水平，印证了硬件退化。这两个根因共同导致I/O延迟暴增（OB-031）。

**确认根因**: A1-RC-07, C4-RC-05
**证据**: `dmesg` 中的EXT4文件系统错误日志和 `fsck -n` 的报告确认了文件系统损坏。SMART属性 `Reallocated_Sector_Ct: 500` 和 `Hardware_ECC_Recovered: 0x123456` 远超阈值，结合FIO基准测试的性能数据，确认为存储硬件性能退化。两者叠加导致数据库进程I/O阻塞。

### 修复措施

由于涉及硬件故障和数据损坏，采取紧急恢复措施。

**修复操作**:

- 1. 通过CM强制停止故障DN节点：`cm_ctl stop -n <node_name>`。
- 2. 将故障磁盘从服务器上物理隔离。更换新硬盘。
- 3. 在新硬盘上创建文件系统，并使用 `fsck -y /dev/sdb1` 对原硬盘进行强制修复（仅用于尝试挽救数据，修复后作为临时备份）。
- 4. 从最近的全量备份和归档WAL日志中，使用 `gs_basebackup` 和 `gs_restore` 在新存储上重建故障的DN实例。
- 5. 使用 `cm_ctl start -n <node_name>` 将新DN节点重新加入集群，并验证数据同步。
- 6. 对集群中其他节点磁盘进行SMART健康检查和预防性文件系统只读检查。
