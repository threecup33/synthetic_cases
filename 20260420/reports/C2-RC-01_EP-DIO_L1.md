# 主库查询响应慢，根因在于shared_buffers配置过高挤占OS文件缓存

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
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
  - `shared_buffers` = `64GB`
  - `work_mem` = `4MB`
  - `maintenance_work_mem` = `2GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-01** → **OB-004**: shared_buffers 配置过高（如 64GB），导致操作系统文件缓存（OS cache）可用内存严重不足。当数据库需要读取不在 shared_buffers 中的数据页时，无法利用高效的 OS cache，必须从磁盘读取，导致查询响应时间显著升高。
- **OB-004** → **OB-028**: 大量查询因无法命中缓存而转为物理磁盘I/O，导致磁盘队列深度增加，I/O等待时间（await）持续处于高位，表现为磁盘I/O等待率高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O延迟告警。DBA登录主库节点，通过 iostat -x 1 命令观察到数据库数据盘（/dev/sdb）的 await 指标持续在 50ms 以上，远高于正常基线（<10ms）。同时，业务侧反馈多个核心查询响应时间从平时的毫秒级上升至数秒。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+5m]

DBA首先怀疑是存储硬件问题或存在高I/O消耗的慢查询。

**观察到的现象**: OB-018

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session WHERE state='active' ORDER BY query_start;"
```

```sql
gsql -d postgres -c "SELECT datname, usename, client_addr, state, backend_start, xact_start, query_start, query FROM pg_stat_activity WHERE state='active';"
```

**关键发现**: iostat显示磁盘util接近100%，await高。但通过gsql查询活跃会话，并未发现明显的长时间运行的慢查询或全表扫描。活跃查询多为简单的点查和范围查询，理论上应很快。

**考虑的假设**: C4-RC-01, C4-RC-05
**排除的假设**: C, 4, -, R, C, -, 0, 1, （, 随, 机, 读, 负, 载, 突, 增, ）, ：, 检, 查, p, g, _, s, t, a, t, _, s, t, a, t, e, m, e, n, t, s, 和, 历, 史, 监, 控, ，, 未, 发, 现, 查, 询, 模, 式, 有, 突, 变, 。, C, 4, -, R, C, -, 0, 5, （, 存, 储, 硬, 件, 性, 能, 退, 化, ）, ：, 联, 系, 存, 储, 管, 理, 员, 检, 查, 存, 储, 阵, 列, ，, 反, 馈, 阵, 列, 健, 康, 状, 态, 正, 常, ，, 无, 告, 警, ，, 同, 阵, 列, 其, 他, 业, 务, 磁, 盘, I, /, O, 正, 常, 。

### 根因确认 [T+20m]

排除了查询负载和硬件问题后，DBA将注意力转向数据库和操作系统内存配置。怀疑是缓存命中率低导致物理I/O压力过大。

**确认根因**: C2-RC-01
**证据**: 1. 检查数据库内存配置：`gsql -d postgres -c 'SHOW shared_buffers;'` 显示为 64GB。
2. 检查服务器总内存：`free -g` 显示总内存为 128GB。
3. 计算内存分配：64GB shared_buffers + 其他进程内存（约10GB）后，留给操作系统文件缓存（OS cache）的内存已不足总内存的一半。
4. 检查缓存命中率：`gsql -d postgres -c "SELECT blks_hit, blks_read, round(blks_hit*100.0/(blks_hit+blks_read+1),2) as hit_ratio FROM dbe_perf.statio_all_tables WHERE schemaname='public' AND relname='core_business_table';"` 显示该核心表的缓冲区命中率从平时的99.9%下降至85%。
5. 检查操作系统缓存：`cat /proc/meminfo | grep -E '^(Cached|Buffers|MemTotal)'` 显示 Cached 值远低于预期（仅约20GB），表明OS文件缓存被严重挤压。
结论：shared_buffers 配置为 64GB 过高，在 128GB 总内存的机器上，严重侵占了操作系统文件缓存的空间，导致数据库无法利用高效的OS cache来缓存额外的数据页，大量查询被迫进行物理磁盘I/O，引发高I/O等待和查询延迟。

### 修复措施

动态调整 shared_buffers 参数，并规划在业务低峰期重启生效。

**修复操作**:

- 根据最佳实践（通常为总内存的1/4），将 shared_buffers 从 64GB 调整为 32GB。命令：`gsql -d postgres -c "ALTER SYSTEM SET shared_buffers TO '32GB';"`
- 重载配置使部分参数生效：`gsql -d postgres -c 'SELECT pg_reload_conf();'`
- 由于 shared_buffers 是静态参数，需要重启数据库。在获得变更窗口后，通过 `gs_ctl restart -D /gaussdb/data/dn1` 重启主库实例。
- 重启后，持续监控磁盘 await 和查询响应时间，确认指标恢复正常（await < 10ms，核心查询响应时间恢复毫秒级）。
