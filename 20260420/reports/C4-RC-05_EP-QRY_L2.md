# 因存储硬件性能退化导致业务查询响应时间突增

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-05_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-05 — 存储硬件性能退化 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-05 | RC | 存储硬件性能退化 | root_cause |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-05** → **OB-031**: 存储硬件（如SSD/NVMe）因老化、磨损或固件问题，其内部处理单元性能下降，导致对数据库发出的读写请求响应时间（latency）显著增加。
- **OB-031** → **OB-028**: 存储读写延迟的突增，导致操作系统层面观测到的磁盘I/O队列等待时间（await）持续处于高位，因为每个I/O请求都需要更长时间才能完成。
- **OB-028** → **OB-004**: 高磁盘I/O等待时间直接导致依赖磁盘读取数据页（如全表扫描、索引扫描）或写入WAL/脏页的SQL查询执行时间变长，从而表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务监控系统触发告警，多个核心应用的数据库查询平均响应时间较基线上升了3倍以上，部分用户操作超时。通过gsql连接到主库，执行简单查询也感觉明显卡顿。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

首先怀疑是数据库内部资源争抢或执行计划问题。检查数据库内部状态。

**观察到的现象**: OB-001, OB-003

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read FROM dbe_perf.stat_all_tables WHERE seq_scan > 1000 ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.statement ORDER BY total_time DESC LIMIT 5;"
```

```sql
gsql -d postgres -c "SHOW shared_buffers; SHOW work_mem;"
```

**关键发现**: 活跃会话中确实存在一些全表扫描查询，但并非全新现象。执行计划未发现突变。shared_buffers和work_mem配置正常，未发现明显内存不足迹象。CPU使用率（通过top查看）并未饱和。初步排除执行计划突变和内存配置问题。

**考虑的假设**: B1-RC-01, B1-RC-14, C2-RC-02
**排除的假设**: B1-RC-01（缺少索引）：全表扫描一直存在，非本次性能突变的唯一原因。, B1-RC-14（优化器行为变更）：近期未进行数据库版本升级。, C2-RC-02（work_mem过高）：配置值合理，且未观测到大量临时文件生成（OB-002）。

### 根因确认 [T+25m]

将排查重点转向I/O子系统。在数据库服务器操作系统层面执行I/O性能诊断。

**确认根因**: C4-RC-05
**证据**: 1. 使用 `iostat -x 1` 命令观察，发现数据盘（/dev/nvme0n1）的 `await` 指标持续在100ms以上，远高于正常的1-5ms，确认存在OB-028现象。
2. 使用 `fio --name=randread --ioengine=libaio --iodepth=1 --rw=randread --bs=4k --direct=1 --size=1G --numjobs=1 --runtime=60 --time_based` 进行基准测试，测得4K随机读延迟高达150ms，而历史基准数据为0.2ms，确认存在OB-031现象，且是硬件层面问题。
3. 检查存储设备SMART信息（`smartctl -a /dev/nvme0n1`），发现`Media and Data Integrity Errors`计数增加，`Available Spare`阈值告警，明确指示NVMe SSD硬件已出现性能退化。
因果链清晰：硬件性能退化(C4-RC-05) -> 存储延迟突增(OB-031) -> 磁盘I/O等待率高(OB-028) -> 查询响应慢(OB-004)。

### 修复措施

由于是硬件问题，需安排更换存储设备并迁移数据。

**修复操作**:

- 1. 联系基础设施团队，申请更换故障NVMe SSD硬盘。
- 2. 在业务低峰期，使用 `gs_basebackup -D /new_data_dir -h primary_ip -p port -U replication_user` 从当前主库拉取一份新的基础备份到新硬盘。
- 3. 修改新备库的`recovery.conf`配置指向主库，启动新备库追同步。
- 4. 待新备库同步完成后，通过`cm_ctl switchover`执行主备切换，将业务流量切至新主库（运行在新硬盘上）。
- 5. 下线原主库节点，更换故障硬盘。
