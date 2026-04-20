# 周期性业务查询变慢，根因在于checkpoint期间full_page_writes引发的I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-02_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-02 — checkpoint期间full_page_writes致I/O突发 |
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
  - `max_connections` = `1000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`
  - `checkpoint_timeout` = `5min`
  - `full_page_writes` = `on`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-02 | RC | checkpoint期间full_page_writes致I/O突发 | root_cause |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C4-RC-02** → **OB-028**: checkpoint进程触发时，由于full_page_writes=on，需要将每个脏页的完整映像（包含首次修改后的内容）写入WAL日志，这导致大量额外的、顺序的I/O写入操作，使磁盘I/O队列深度增加，平均等待时间（await）显著升高。
- **OB-028** → **OB-031**: 磁盘I/O等待队列过长，导致每个I/O请求的完成时间（包括等待时间和服务时间）大幅增加，表现为存储读写延迟（如iostat中的await和svctm）周期性、突发性增高。
- **OB-031** → **OB-004**: 业务查询执行过程中需要读取数据页，当存储读写延迟突增时，数据页从磁盘加载到shared_buffers的时间变长，导致查询的I/O等待时间增加，整体响应时间异常升高，用户感知变慢。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用监控告警，显示核心交易查询的P99响应时间在每天固定时段（如10:00, 16:00）周期性出现尖峰，从平时的50ms飙升至2秒以上，导致部分前端请求超时，用户投诉增多。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA首先登录主库，使用gsql连接数据库，检查当前活动会话和慢查询。发现大量处于active状态的查询，其等待事件多为'DataFileRead'或'BufFileRead'，表明在等待I/O。同时，使用操作系统命令iostat观察磁盘指标。

**观察到的现象**: OB-004, OB-028, OB-031

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, wait_event_type, wait_event FROM pg_stat_activity WHERE state='active' AND wait_event IS NOT NULL ORDER BY query_start DESC LIMIT 10;"
```

```sql
iostat -x 1 10
```

**关键发现**: 1. pg_stat_activity显示大量活跃查询在等待I/O事件。2. iostat输出显示，数据盘（如/dev/sdb）的await指标周期性（约每5分钟）从正常的<5ms飙升至>200ms，同时%util接近100%。这种周期性规律与checkpoint间隔（checkpoint_timeout=5min）高度吻合。

**考虑的假设**: C4-RC-01, C4-RC-03, C4-RC-02
**排除的假设**: C4-RC-01: 检查pg_stat_statements未发现新上线或突增的、会导致大量随机读的SQL模式。, C4-RC-03: shared_buffers配置为32GB，相对于业务热数据集大小合理，且cache命中率（通过dbe_perf.statio_all_tables等视图估算）一直维持在较高水平（>98%），排除因cache miss频繁导致的I/O压力。

### 根因确认 [T+30m]

DBA将排查焦点锁定在周期性I/O高峰与checkpoint的关系上。通过查询数据库检查点统计信息和WAL生成速率，确认I/O高峰与checkpoint进程活动时间完全重叠。进一步分析，发现由于full_page_writes参数为开启状态（默认），在checkpoint后第一次修改页面时，需要将整个页面写入WAL，这极大地增加了checkpoint期间的I/O写入负载。

**确认根因**: C4-RC-02
**证据**: 1. 执行命令 `gsql -d postgres -c "SELECT checkpoints_timed, checkpoints_req, checkpoint_write_time, checkpoint_sync_time FROM pg_stat_bgwriter;"` 观察到checkpoints_timed规律增长，且checkpoint_write_time在问题时段异常高。2. 结合iostat的写吞吐量（wkB/s）在checkpoint期间激增，与读负载（rkB/s）不匹配，符合full_page_writes机制的特征。3. 查询参数确认 `gsql -d postgres -c "SHOW full_page_writes;"` 结果为on。

### 修复措施

为缓解checkpoint期间的I/O突发对业务查询的影响，采取以下优化措施：

**修复操作**:

- 1. 调整checkpoint相关参数，分散I/O压力：通过gs_guc reload命令将 `checkpoint_timeout` 从5min适当延长至15min，并显著增加 `max_wal_size`，让checkpoint基于WAL大小更平滑地触发。
- 2. 在存储层面，确保WAL日志存放在与数据文件不同的、高性能的独立磁盘或分区上，隔离写入影响。
- 3. 评估业务连续性要求，在可接受的数据恢复时间目标（RTO）前提下，于维护窗口尝试将 `full_page_writes` 设置为off（需确保底层存储具有掉电保护或采用其他防部分写机制，如双写），并密切监控。本例中，由于存储已具备防部分写能力，经评估后关闭了此参数，周期性I/O高峰消失。
