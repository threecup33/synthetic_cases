# 分布式集群DN因存储静默错误导致进程崩溃及启动校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-04_EP-DAT_L1` |
| 生成模式 | direct |
| 根因 | D2-RC-04 — 存储层静默错误（silent corruption） |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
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
  - `data_checksums` = `on`
  - `shared_buffers` = `32GB`
  - `max_connections` = `5000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-04 | RC | 存储层静默错误（silent corruption） | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-04** → **OB-056**: 存储硬件（如磁盘或RAID卡）发生静默错误，导致写入或读取的数据位发生翻转。当数据库进程（如DN）访问到这些损坏的数据页时，可能触发内部保护机制（如SIGBUS/SIGSEGV）或遇到无法解析的数据结构，从而导致进程崩溃。
- **OB-056** → **OB-048**: DN进程异常退出后，集群管理组件（CM）会尝试重启该DN。在启动过程中，数据库会进行数据页完整性检查（checksum验证）。当读取到之前因静默错误而损坏的数据页时，checksum校验失败，导致启动日志中记录相关错误，并可能阻止DN正常启动。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群中一个DN（dn_6002）进程异常退出，CM正在尝试重启。同时，该DN的启动日志中持续报出数据页checksum校验失败的错误，导致DN无法正常加入集群。

**观察到的现象**: OB-056, OB-048

### 排查过程 [T+5m]

DBA登录到故障DN所在主机进行排查。首先检查集群状态和DN日志。

**观察到的现象**: OB-048

**执行的命令**:

```sql
gsql -p 25308 -d postgres -c "SELECT * FROM pg_catalog.gs_get_cluster_status();"
```

```sql
cm_ctl query -Cvd
```

```sql
tail -100 /gaussdb/data/dn_6002/pg_log/postgresql-*.log
```

```sql
grep -i 'checksum' /gaussdb/data/dn_6002/pg_log/postgresql-*.log | tail -20
```

**关键发现**: 集群状态显示dn_6002处于'Down'状态。CM日志显示其进程因收到SIGSEGV信号而终止。DN启动日志中反复出现类似'page verification failed, calculated checksum X but expected Y'的错误，指向同一个数据文件（如base/16384/12345.1）的特定数据块。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-01: 硬件故障致数据页损坏。初步怀疑是硬件故障，但检查操作系统日志（/var/log/messages）和磁盘SMART信息（smartctl -a /dev/sdX）未发现明确的硬件告警或坏道报告。同时，同一存储卷上的其他文件系统及非数据库文件读写正常，排除了大面积、明显的硬件故障。

### 根因确认 [T+30m]

为了进一步定位，尝试使用gs_dump导出损坏表的数据，并检查底层数据块。

**执行的命令**:

```sql
gsql -p 25308 -d mydb -c "SELECT pg_relation_filepath('corrupted_table');"
```

```sql
dd if=/gaussdb/data/dn_6002/base/16384/12345 of=/tmp/page_block bs=8192 count=1 skip=100
```

```sql
hexdump -C /tmp/page_block | head -20
```

```sql
gs_dump -p 25308 -d mydb -t corrupted_table --data-only --verbose 2>&1 | head -50
```

**确认根因**: D2-RC-04
**证据**: 1. gs_dump在读取到特定数据块时进程卡住并最终失败，错误信息指向数据读取异常。2. 使用dd命令直接读取文件系统上对应的数据块，并与同一表在另一个健康DN（通过逻辑复制或备份）上的相同数据块进行二进制对比，发现存在位级差异，但文件系统I/O无报错。3. 结合之前排除了明确的硬件告警，符合'静默错误'的特征：数据在存储层（可能是磁盘介质、RAID卡缓存或驱动）被无声地损坏，操作系统和文件系统未感知，但数据库的checksum机制在读取时能检测到不一致。

### 修复措施

由于是静默错误导致的局部数据损坏，需要从健康副本恢复数据并排查存储系统。

**修复操作**:

- 1. 确认集群其他副本（如该DN的其他备机或逻辑备份）数据完整。
- 2. 停止故障DN：`cm_ctl stop -n dn_6002`。
- 3. 从健康的备DN使用gs_basebackup重建故障DN的数据目录：`gs_basebackup -D /gaussdb/data/dn_6002_new -h healthy_standby_ip -p port --progress`。
- 4. 更新CM配置，指向新的数据目录，并启动DN：`cm_ctl start -n dn_6002`。
- 5. 监控集群同步状态，确保数据一致。
- 6. 联系存储管理员，对故障DN使用的物理磁盘/SSD和RAID控制器进行深度诊断和更换，以防错误再次发生。
