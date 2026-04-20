# 因autoanalyze配置不当导致统计信息滞后，引发全表扫描风暴及磁盘I/O饱和

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-02_EP-DIO_L2` |
| 生成模式 | direct |
| 根因 | B1-RC-02 — autoanalyze被禁用或阈值过高致analyze长期未执行 |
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
  - `autovacuum` = `on`
  - `autovacuum_analyze_threshold` = `1000000`
  - `autovacuum_analyze_scale_factor` = `0.5`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-02 | RC | autoanalyze被禁用或阈值过高致analyze长期未执行 | root_cause |
| OB-006 | OB | 统计信息严重滞后 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-02** → **OB-006**: 由于autoanalyze被禁用，数据库无法自动更新表的统计信息。即使autoanalyze启用，如果autovacuum_analyze_threshold和autovacuum_analyze_scale_factor设置过高，也可能导致表的数据变化量长期达不到触发analyze的阈值，从而造成统计信息严重过时。
- **OB-006** → **OB-001**: 优化器在生成执行计划时，依赖统计信息来估算不同访问路径的成本。当统计信息严重滞后时，优化器会严重低估全表扫描的成本，或者误判索引扫描的成本，从而错误地选择全表扫描作为查询的执行计划。
- **OB-001** → **OB-028**: 全表扫描需要从磁盘顺序读取大量数据页。当大量查询并发执行全表扫描时，会向存储系统发起密集的I/O请求，导致磁盘I/O队列深度增加，I/O等待时间（await）持续升高，表现为磁盘I/O饱和。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发磁盘I/O等待率（await）持续高于50ms的告警，持续超过15分钟。通过iostat命令确认主库数据盘await指标异常高，同时观察到数据库查询响应时间普遍变慢。

**观察到的现象**: OB-028, OB-004

### 排查过程 [T+10m]

登录主库，首先检查当前活跃会话和慢查询，发现大量查询处于活跃状态且执行时间较长。使用gsql连接到数据库，查询dbe_perf.session_stat_activity视图，发现多个会话的wait_event为'DataFileRead'，表明正在等待数据文件I/O。进一步查看这些慢查询的执行计划。

**观察到的现象**: OB-005, OB-001

**执行的命令**:

```sql
iostat -x 1
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event FROM dbe_perf.session_stat_activity WHERE state='active' AND wait_event IS NOT NULL ORDER BY query_start;"
```

```sql
gsql -d postgres -c "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM order_detail WHERE create_date > '2024-01-01';" # 以一个典型慢查询为例
```

**关键发现**: 1. iostat显示数据盘await持续在80ms以上。2. 多个活跃会话的wait_event为'DataFileRead'。3. 对几个典型慢查询执行EXPLAIN ANALYZE，发现其执行计划均使用了Seq Scan（全表扫描），且实际行数（actual rows）远大于优化器估算的行数（rows）。

**考虑的假设**: B1-RC-01, C4-RC-01
**排除的假设**: B1-RC-01: 检查相关表发现已存在索引，但优化器未使用。, C4-RC-01: 存储硬件近期无变更，且历史I/O性能正常，排除硬件退化。

### 根因确认 [T+30m]

怀疑统计信息不准确导致优化器选择了错误的执行计划。检查表的统计信息最后更新时间，并与表的数据变化量进行对比。同时检查autoanalyze相关配置。

**确认根因**: B1-RC-02
**证据**: 1. 查询pg_stat_all_tables，发现核心业务表order_detail的last_analyze时间是一周前，而n_mod_since_analyze（自上次analyze后的修改行数）已超过800万行。2. 查询数据库参数：SHOW autovacuum_analyze_threshold; SHOW autovacuum_analyze_scale_factor; 结果显示阈值分别为1000000和0.5。3. 计算触发analyze的阈值：1000000 + 0.5 * (表大小约1亿行) ≈ 5100万行。而实际修改量800万行远未达到此阈值，因此autoanalyze一直未触发。这导致统计信息严重滞后，优化器基于一周前的旧统计信息，严重低估了符合查询条件的数据量，错误地选择了全表扫描。

### 修复措施

立即手动更新滞后表的统计信息，并调整autoanalyze触发阈值，建立定期统计信息检查机制。

**修复操作**:

- 对order_detail等核心表执行手动ANALYZE: gsql -d postgres -c "ANALYZE VERBOSE order_detail;"
- 动态调整autoanalyze阈值，降低触发门槛: gsql -d postgres -c "ALTER SYSTEM SET autovacuum_analyze_threshold TO 50000; ALTER SYSTEM SET autovacuum_analyze_scale_factor TO 0.05;"
- 重启数据库使参数生效（或使用ALTER SYSTEM SET PERSISTENT）。
- 在监控系统中增加对表last_analyze时间的巡检告警。
