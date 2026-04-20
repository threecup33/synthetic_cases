# 并发数据导出与业务查询争抢I/O导致业务语句Hang

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B2-RC-02_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B2-RC-02 — 存储子系统被并发任务挤占致I/O排队 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `work_mem` = `64MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B2-RC-02 | RC | 存储子系统被并发任务挤占致I/O排队 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B2-RC-02** → **OB-028**: 并发执行的多个数据密集型任务（如全表扫描、数据导出、备份）同时向存储设备发起大量I/O请求，超出存储设备的处理能力，导致I/O队列深度增加，平均等待时间（await）持续升高。
- **OB-028** → **OB-004**: 磁盘I/O等待时间（await）持续高位，意味着所有需要读写磁盘的查询操作（包括读取数据页、写入WAL日志等）都必须长时间排队等待I/O资源，导致查询的整体响应时间（RT）显著升高。
- **OB-004** → **OB-005**: 当查询响应时间因I/O等待而异常升高时，部分原本应在秒级完成的查询会长时间处于‘active’状态，从用户或监控视角看，这些语句表现为‘长时间running无进展’，因为其大部分时间在等待I/O，而非CPU计算。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主机，通过iostat命令观察到数据库数据盘（/dev/sdb）的await指标持续在200ms以上，远高于平时的5-10ms。同时，业务监控显示多个核心接口的响应时间（P99）从平时的200ms飙升至10秒以上。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

DBA首先怀疑是数据库内部锁竞争或慢查询导致。使用gsql连接数据库，查询dbe_perf.session_stat视图，发现大量会话状态为‘active’，但等待事件并非‘Lock’，而是‘DataFileRead’或‘DataFileWrite’。同时，执行`SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start;`，观察到多个长时间运行的查询，既有业务SELECT语句，也有`gs_dump`相关的进程。

**观察到的现象**: OB-005, OB-028

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active' ORDER BY query_start LIMIT 20;"
```

**关键发现**: 1. 磁盘/dev/sdb await持续>200ms，util接近100%。2. 数据库中有大量活跃会话，等待事件多为`DataFileRead`。3. 活跃会话中包含多个`gs_dump`进程和业务复杂查询。

**考虑的假设**: B2-RC-01, B1-RC-01
**排除的假设**: B2-RC-01：排查锁等待视图`pg_locks`和`pg_stat_activity`，未发现明显的行锁或对象锁阻塞链。, B1-RC-01：检查长时间运行的业务查询执行计划，发现其确实使用了全表扫描，但这是已知设计，且历史性能正常，非本次突变原因。

### 根因确认 [T+15m]

DBA将注意力转向并发任务。通过`ps aux | grep gaussdb`和`ps aux | grep gs_dump`，确认运维人员在业务高峰时段启动了多个全库`gs_dump`备份任务。结合`iostat`和`iotop`命令，观察到`gs_dump`进程和数据库`gaussdb`进程的合并读吞吐量达到了磁盘的极限带宽。确认是并发的高I/O负载任务（业务全表扫描查询 + 多个`gs_dump`全量导出）挤占了存储子系统的所有I/O能力，导致I/O队列堆积，所有依赖磁盘的数据库操作均被拖慢。

**确认根因**: B2-RC-02
**证据**: 1. `iotop`显示`gs_dump`和`gaussdb`进程的磁盘读速率之和持续接近磁盘最大吞吐量。2. 停止`gs_dump`进程后，`iostat`显示磁盘await在1分钟内迅速下降至正常水平，业务查询响应时间同步恢复。3. 时间线吻合：业务响应时间恶化与`gs_dump`任务启动时间完全一致。

### 修复措施

立即与运维团队沟通，暂停正在进行的非紧急`gs_dump`全量备份任务。制定运维规范，将大数据量备份、导出等重I/O操作安排在业务低峰期进行，并考虑使用增量备份或从备库进行备份以减轻主库压力。

**修复操作**:

- 使用`kill`命令终止所有`gs_dump`备份进程。
- 调整备份策略，将全量备份时间窗口移至凌晨2点至5点。
- 评估使用`gs_basebackup`从备库进行物理备份的可行性。
