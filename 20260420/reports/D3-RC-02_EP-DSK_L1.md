# 函数被删除引发WAL日志风暴导致磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-02_EP-DSK_L1` |
| 生成模式 | direct |
| 根因 | D3-RC-02 — 目标对象被删除（表/序列/函数） |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `wal_level` = `logical`
  - `max_wal_size` = `64GB`
  - `checkpoint_timeout` = `15min`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-02 | RC | 目标对象被删除（表/序列/函数） | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-02** → **OB-025**: 一个关键的应用程序函数被意外删除，导致依赖该函数的批量数据处理作业失败并不断重试。每次重试都会启动新的事务，产生大量WAL日志，但由于函数缺失，事务最终回滚，回滚信息也记录在WAL中，导致WAL目录空间被快速消耗。
- **OB-025** → **OB-024**: WAL日志文件（位于pg_xlog目录）的持续、高速增长，迅速占用了数据库实例所在分区的磁盘空间，最终触发了磁盘使用率超过阈值的告警。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库主节点（IP: 192.168.1.10）的 `/data` 分区磁盘使用率在30分钟内从75%飙升至95%。

**观察到的现象**: OB-024

### 排查过程 [T+10m]

DBA登录主节点，首先检查数据库总体大小和表空间使用情况，未发现异常增长。接着检查数据库日志目录和WAL目录。

**观察到的现象**: OB-025, OB-018

**执行的命令**:

```sql
df -h /data
```

```sql
gsql -p 26000 -d postgres -c "SELECT pg_database_size('prod_db')/1024/1024/1024 as db_size_gb;"
```

```sql
du -sh /data/gaussdb/data/pg_xlog
```

```sql
ls -lh /data/gaussdb/data/pg_xlog | head -20
```

```sql
gsql -p 26000 -d prod_db -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' AND query LIKE '%process_batch%' ORDER BY query_start DESC LIMIT 5;"
```

**关键发现**: 1. `/data/gaussdb/data/pg_xlog` 目录大小超过50GB，远超正常范围（通常<10GB）。2. 发现大量名为 `process_batch_data` 的查询处于 `active` 状态，但启动时间都很新，且查询内容相同。3. 应用日志显示批量作业因“函数 process_core_logic 不存在”错误而不断重试。

**考虑的假设**: C3-RC-03, C3-RC-06, D3-RC-02
**排除的假设**: C3-RC-03（表/索引膨胀）：检查表大小未发现明显膨胀。, C3-RC-06（主备复制延迟）：检查备库同步状态 `gs_ctl query -D /data/gaussdb/data` 显示 `streaming` 状态正常，延迟很小。

### 根因确认 [T+25m]

DBA连接到数据库，验证应用报错信息，确认关键函数已被删除。

**确认根因**: D3-RC-02
**证据**: 执行命令 `gsql -p 26000 -d prod_db -c "\df process_core_logic"` 返回“未找到任何关系”，确认函数 `process_core_logic` 已被删除。进一步查询 `pg_proc` 系统表确认该函数记录已消失。结合应用日志的报错和WAL目录的异常增长，确认根因为函数被删除导致事务循环失败并产生海量WAL日志。

### 修复措施

1. 立即停止所有相关的批量作业应用。2. 从备份或开发环境获取函数定义脚本并重建函数。3. 清理WAL日志（通过触发checkpoint和必要时调整wal_keep_segments）。4. 审查运维流程，防止未经审核的对象删除操作。

**修复操作**:

- 通知应用团队停止批量作业服务。
- 使用gsql执行函数重建脚本：`gsql -p 26000 -d prod_db -f /tmp/restore_process_core_logic.sql`。
- 执行检查点加速WAL回收：`gsql -p 26000 -d prod_db -c 'CHECKPOINT;'`。
- 监控磁盘空间释放情况。
