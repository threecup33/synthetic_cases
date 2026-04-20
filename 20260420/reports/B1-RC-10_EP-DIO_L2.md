# 应用连接池配置错误引发连接风暴，并发全表扫描导致磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=5) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `max_connections` = `5000`
  - `shared_buffers` = `32GB`
  - `work_mem` = `64MB`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-10 | RC | 连接数过高致资源争抢 | root_cause |
| OB-018 | OB | pg_stat_activity显示大量active查询 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用层连接池配置不当，导致短时间内向数据库建立了远超正常业务需求的连接。每个连接都执行查询，使得活跃会话数激增，在 pg_stat_activity 视图中表现为大量 active 状态的查询。
- **OB-018** → **OB-001**: 大量并发活跃查询同时执行，竞争数据库的共享资源（如 shared_buffers）。当缓冲区被频繁换出，或查询本身因资源争抢而无法高效利用缓存时，即使原本可以使用索引的查询，也可能因优化器成本估算变化或缓冲区压力而退化为全表扫描，以更直接但低效的方式获取数据。
- **OB-001** → **OB-028**: 大量并发查询同时进行全表扫描，需要从磁盘读取大量数据页。这种密集的、随机的I/O请求超出了存储子系统的处理能力，导致I/O队列深度增加，每个I/O请求的平均等待时间（await）显著升高，表现为磁盘I/O等待率持续高位。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警。DBA登录主机，使用 iostat -x 1 命令观察，发现数据盘（/dev/sdb）的 await 指标持续在 150ms 以上，远高于平时的 5-10ms，%util 接近 100%。数据库整体响应变慢，业务方报告大量查询超时。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先怀疑是数据库内部有大量磁盘排序或写入操作。使用 gsql 连接数据库，检查当前活动会话和资源消耗。

**观察到的现象**: OB-018, OB-001

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, application_name, client_addr, state, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 20;"
```

```sql
gsql -d postgres -c "SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan FROM pg_stat_user_tables ORDER BY seq_tup_read DESC LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```

```sql
gsql -d postgres -c "SHOW shared_buffers;"
```

**关键发现**: 1. pg_stat_activity 显示有超过 800 个 active 状态的会话，远超平日水平（约100）。2. 这些活跃会话执行的 SQL 五花八门，但很多是针对同一张大表的简单查询。3. 该大表的 seq_scan 计数在短时间内急剧上升，而 idx_scan 增长缓慢。4. 数据库总大小和 shared_buffers 配置未见异常。

**考虑的假设**: B1-RC-01, C4-RC-01, B1-RC-10
**排除的假设**: B1-RC-01（缺少必要索引）：虽然观察到全表扫描，但检查表结构发现相关查询字段上存在索引。且历史监控显示该索引一直有效，性能突变与索引缺失的特征不符。, C4-RC-01（随机读负载突增）：确实是随机读负载高，但需要找到源头。直接原因是大并发全表扫描，而非某个特定业务模块的负载模式改变。

### 根因确认 [T+20m]

DBA将排查重点转向为何突然出现如此多并发查询。与应用团队沟通后发现，不久前某应用服务重启，其连接池配置参数（maxPoolSize）被误配置为一个极大值（如1000），且该服务有多个实例。重启后，所有实例同时建立到数据库的大量连接并开始处理积压请求，导致数据库瞬间承受远超设计容量的并发查询压力。

**确认根因**: B1-RC-10
**证据**: 1. 通过 `SELECT count(*) FROM pg_stat_activity WHERE application_name = '问题应用名称';` 确认来自该应用的连接数异常高（>1500）。2. 与应用团队核对，确认其连接池配置错误。3. 问题发生时间点与应用服务重启时间完全吻合。大量并发连接争抢有限的 shared_buffers 和 CPU 资源，导致许多本应走索引的查询因资源紧张和优化器评估变化退化为全表扫描，最终压垮磁盘I/O。

### 修复措施

紧急降低数据库并发压力，并修正应用配置。

**修复操作**:

- 通过运维平台，分批重启问题应用实例，并在重启前将连接池 maxPoolSize 参数修正为合理的数值（如50）。
- 在数据库层面，使用 `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE application_name = '问题应用名称' AND state = 'idle';` 清理部分空闲连接，快速缓解压力。
- 观察 iostat 和数据库活跃会话数，确认指标逐渐恢复正常。
- 与开发团队制定规范，对连接池等关键配置进行评审和监控告警。
