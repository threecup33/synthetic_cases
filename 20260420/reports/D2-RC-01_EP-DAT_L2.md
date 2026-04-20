# 主备集群备DN因磁盘坏块导致启动失败并报checksum错误

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D2-RC-01_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D2-RC-01 — 硬件故障致数据页损坏 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `data_checksums` = `on`
  - `page_verification` = `checksum`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D2-RC-01 | RC | 硬件故障致数据页损坏 | root_cause |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D2-RC-01** → **OB-054**: 存储介质（如SSD/HDD）出现物理坏块或固件错误，导致数据库进程在读取或写入数据文件时，底层文件系统或驱动返回I/O错误。
- **OB-054** → **OB-056**: GaussDB DN进程在启动或运行中，尝试读取损坏的数据页以进行恢复或正常查询，遭遇不可恢复的I/O错误，导致进程保护性崩溃（panic）并退出。
- **OB-056** → **OB-048**: DN进程崩溃后，集群管理组件（CM）或运维人员尝试重启该DN。在启动的恢复阶段，数据库会读取WAL日志并重放以应用更改，同时会校验数据页的checksum。当读取到硬件故障损坏的页面时，checksum校验失败，阻止数据库完成启动，并在日志中报错。

## 诊断过程

### 告警触发 [T+0m]

监控系统告警显示，集群备节点（Standby）状态异常，由“Normal”变为“Unknown”。同时，数据库日志巡检脚本捕获到备节点pg_log中有大量“invalid page in block”的PANIC级别错误日志。

**观察到的现象**: OB-048

### 排查过程 [T+5m]

DBA登录到管理节点，使用cm_ctl查询集群状态，确认备DN已下线。尝试通过gs_ctl手动启动备库，启动过程很快失败。检查备库最新的启动日志（pg_log）。

**观察到的现象**: OB-056, OB-048

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M standby
```

```sql
tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log
```

**关键发现**: 1. cm_ctl显示备DN状态为Down。2. gs_ctl启动命令迅速返回失败。3. 日志末尾显示：`PANIC: invalid page in block 41943 of relation base/16384/52001` 和 `page verification failed, calculated checksum 12345 but expected 67890`。这表明在数据页恢复或读取时checksum校验失败。

**考虑的假设**: D2-RC-01, D2-RC-04
**排除的假设**: D2-RC-04 (存储层静默错误)。虽然症状类似，但静默错误可能在无I/O错误的情况下发生。后续排查发现了明确的I/O错误日志，指向硬件故障。

### 根因确认 [T+25m]

为了定位问题根源，DBA进一步搜索了在备DN进程首次异常退出前的系统日志（/var/log/messages）和数据库日志。

**确认根因**: D2-RC-01
**证据**: 在备DN首次崩溃时间点附近的数据库日志中，发现早于checksum错误的日志条目：`ERROR: could not read block 41943 in file "/gaussdb/data/dn1/base/16384/52001": Input/output error`。同时，操作系统日志（/var/log/messages）中在同一时间戳附近有磁盘驱动报错：`sd 0:0:0:0: [sda] Uncorrectable sector error`。这明确将数据页损坏与底层磁盘硬件故障关联起来。损坏发生在主库数据同步到备库的过程中或备库自身写入时，被损坏的页面在后续读取时触发了I/O错误（OB-054），导致进程退出（OB-056），最终在重启恢复时被checksum机制捕获（OB-048）。

### 修复措施

确认故障盘后，进行硬件更换和数据重建。

**修复操作**:

- 1. 联系硬件运维团队，根据系统日志定位故障磁盘并安排更换。
- 2. 由于是备节点，采用重建方式恢复：a) 在更换新盘后，清理原备DN数据目录。b) 使用gs_basebackup工具从当前主节点拉取一份全新的全量备份：`gs_basebackup -D /gaussdb/data/dn1_new -h <primary_ip> -p <port> -U replica -W`。c) 配置新的recovery.conf并启动备库。
- 3. 监控主备复制延迟直至追平，集群恢复一主一备正常状态。
- 4. 建议对生产环境磁盘增加更频繁的SMART健康检查。
