# 主库shared_buffers配置过小引发磁盘I/O瓶颈导致业务查询变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C4-RC-03_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | C4-RC-03 — shared_buffers过小致cache miss频繁 |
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
  - `shared_buffers` = `128MB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C4-RC-03 | RC | shared_buffers过小致cache miss频繁 | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-031 | OB | 存储读写延迟突增 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C4-RC-03** → **OB-004**: shared_buffers配置过小，导致数据库无法缓存足够的热数据页。大量查询无法从内存中获取数据，必须从磁盘读取，物理I/O操作显著增加了查询的执行时间，表现为响应时间升高。
- **OB-004** → **OB-031**: 大量查询因等待磁盘I/O而堆积，并发请求对存储子系统产生持续且密集的随机读压力。存储设备的I/O队列深度增加，平均服务时间（svctm）和等待时间（await）随之上升，从数据库视角观测为存储读写延迟突增。
- **OB-031** → **OB-028**: 存储设备层面的读写延迟（svctm）升高，直接导致操作系统I/O统计中的平均等待时间（await）指标持续处于高位。这种延迟是系统级的，所有依赖该存储的进程（包括数据库）都会感知到I/O等待率高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）的磁盘平均等待时间（await）持续超过50ms（阈值20ms），且已持续15分钟。同时，业务侧反馈核心交易查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA首先登录主节点，使用操作系统命令（iostat）确认了磁盘await指标确实很高，且%util接近100%。随后连接数据库，检查当前活跃会话和慢查询。

**观察到的现象**: OB-004, OB-005

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM pg_stat_activity WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 5;"
```

**关键发现**: iostat显示磁盘await在40-80ms间波动，svctm约15ms，说明延迟主要来自排队。pg_stat_activity显示大量查询处于‘active’状态，但执行时间普遍较长。pg_stat_user_tables显示几个核心业务表存在大量的顺序扫描（seq_scan）。初步怀疑是大量全表扫描导致I/O压力。

**考虑的假设**: C4-RC-01, B1-RC-01
**排除的假设**: C4-RC-01: 排查业务日志和监控，未发现此时段有新的批量数据导入或报表任务，随机读负载并未‘突增’，而是持续高位。B1-RC-01: 检查相关表，发现必要的索引都已存在，且执行计划（通过EXPLAIN）显示查询确实走了索引，并非全表扫描。

### 根因确认 [T+30m]

排除负载突增和索引缺失后，DBA开始分析数据库内部缓存效率。检查缓冲区命中率和相关配置。

**确认根因**: C4-RC-03
**证据**: 执行命令 `gsql -d postgres -c "SELECT datname, blks_hit, blks_read, round(blks_hit*100/(blks_hit+blks_read+1),2) as hit_ratio FROM pg_stat_database WHERE datname='业务库名';"` 发现缓冲区命中率仅为75%，远低于健康值（>99%）。进一步检查配置 `gsql -d postgres -c "SHOW shared_buffers;"`，发现 shared_buffers 仅设置为128MB。结合实例总内存32G，此配置严重偏小，导致活跃数据集无法驻留内存，大量查询需要物理读，引发连锁I/O延迟。

### 修复措施

在业务低峰期，动态调整shared_buffers参数，并重启数据库使配置生效。

**修复操作**:

- 1. 评估可用内存，将shared_buffers从128MB调整为8GB（约为总内存的25%）。
- 2. 修改主节点配置文件 postgresql.conf 中的 shared_buffers 参数。
- 3. 通过 cm_ctl 执行主备切换，将主节点切换为备机。
- 4. 重启原主节点（现备机）的数据库进程使新配置生效：`gs_ctl restart -D /gaussdb/data/dn1 -M standby`。
- 5. 观察备机运行稳定后，再次切换回主机角色。
- 6. 监控调整后磁盘await下降至5ms以下，数据库缓冲区命中率提升至99.5%，业务查询响应时间恢复正常。
