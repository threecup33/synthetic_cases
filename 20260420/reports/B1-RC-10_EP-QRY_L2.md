# 应用连接池配置不当导致数据库CPU饱和与查询响应变慢

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-10_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-10 — 连接数过高致资源争抢 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L1 (score=4) |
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
| OB-016 | OB | CPU使用率持续超过90% | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **B1-RC-10** → **OB-018**: 应用层连接池配置不当，导致大量并发连接涌入数据库，每个连接都执行查询，使得pg_stat_activity视图中活跃会话数激增。
- **OB-018** → **OB-016**: 大量活跃查询同时执行，争抢CPU资源进行解析、优化、执行等计算密集型操作，导致数据库进程的CPU使用率持续处于高位。
- **OB-016** → **OB-004**: CPU资源饱和，查询任务在CPU调度队列中等待时间变长，每个查询的实际执行时间被拉长，最终表现为应用端感知的查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

DBA收到应用团队告警，多个核心业务接口响应时间（P99）从平时的100ms内飙升至5秒以上，用户投诉激增。通过监控大盘初步观察，数据库主节点查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

登录问题数据库主节点，首先检查当前数据库负载和活动会话。

**观察到的现象**: OB-018, OB-016

**执行的命令**:

```sql
gsql -d postgres -c "SELECT count(*), state FROM pg_stat_activity WHERE pid <> pg_backend_pid() GROUP BY state;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, application_name, state, query FROM dbe_perf.session_stat_activity WHERE state = 'active' ORDER BY query_start LIMIT 10;"
```

```sql
top -c -u omm -b -n 1 | head -20
```

**关键发现**: 1. `pg_stat_activity`显示有超过800个状态为'active'的会话，远超平时水平（约50个）。2. 这些活跃会话执行的均为业务相关的简单SELECT或UPDATE语句。3. 操作系统层面显示`gaussdb`进程的CPU使用率持续在95%以上。

**考虑的假设**: B1-RC-01, B1-RC-04, B1-RC-10
**排除的假设**: B1-RC-01：检查了几个慢查询的执行计划（`EXPLAIN ANALYZE`），发现它们都使用了合适的索引，并非全表扫描。, B1-RC-04：检查了`temp_files`目录，没有发现大量临时文件生成，且`work_mem`配置（64MB）对于当前查询规模是充足的。

### 根因确认 [T+15m]

聚焦于异常高的连接数。进一步分析连接来源和配置。

**确认根因**: B1-RC-10
**证据**: 1. 执行 `gsql -d postgres -c "SELECT client_addr, count(*) FROM pg_stat_activity GROUP BY client_addr ORDER BY count DESC LIMIT 5;"`，发现绝大部分连接来自少数几个应用服务器IP。2. 与应用团队确认，他们在近期发布中，错误地将应用连接池的`maximumPoolSize`从50修改为了500，且未设置合理的连接超时和回收策略。这导致在业务高峰时段，大量应用线程创建了数据库连接并同时发起请求，瞬间压垮数据库CPU资源。数据库配置的`max_connections`为5000，并未达到上限，但活跃工作负载的连接数已远超系统处理能力。

### 修复措施

紧急联系应用团队回滚连接池配置，并优化数据库参数以应对短期压力。

**修复操作**:

- 应用团队立即重启服务，将连接池`maximumPoolSize`恢复为50，并增加了`connectionTimeout`和`idleTimeout`配置。
- 数据库层面，作为临时缓解措施，使用 `gsql -d postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle' AND application_name = '应用服务名' AND now() - state_change > interval '5 min';"` 清理部分空闲过久的连接。
- 建议应用和DBA团队建立连接池配置变更的联动评审机制，并部署数据库连接数实时监控告警。
