# work_mem配置过低引发并发排序I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `B1-RC-04_EP-DIO_L1` |
| 生成模式 | direct |
| 根因 | B1-RC-04 — work_mem不足致磁盘排序 |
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
  - `work_mem` = `4MB`
  - `shared_buffers` = `16GB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| B1-RC-04 | RC | work_mem不足致磁盘排序 | root_cause |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **B1-RC-04** → **OB-002**: 数据库实例的work_mem参数配置过低（如4MB），当并发执行多个包含排序（ORDER BY）或哈希连接（Hash Join）的复杂查询时，每个会话可用的工作内存不足以在内存中完成排序操作，导致数据库必须将中间结果写入磁盘临时文件（temp files）。
- **OB-002** → **OB-028**: 大量并发查询同时生成临时文件，对数据库数据目录下的临时文件存储位置（如`$GAUSSHOME/pg_tblspc`下的临时表空间或默认`base/pgsql_tmp`）产生密集的随机读写I/O请求。磁盘I/O子系统（特别是机械硬盘或高负载的SSD）无法及时处理这些突增的请求，导致I/O等待队列增长，表现为`iostat`命令中`await`指标持续处于高位。

## 诊断过程

### 告警触发 [T+0m]

DBA收到监控系统告警，显示数据库主节点（Primary）所在服务器的磁盘I/O等待时间（await）持续超过200ms，远高于正常基线（<20ms）。同时，业务方反馈多个报表查询响应时间变慢。

**观察到的现象**: OB-028

### 排查过程 [T+5m]

DBA首先登录数据库主节点，使用操作系统命令检查磁盘I/O状况，并连接到数据库检查当前活跃会话和资源消耗。

**观察到的现象**: OB-002, OB-028

**执行的命令**:

```sql
iostat -x 1 5
```

```sql
gsql -d postgres -c "SELECT pid, query, state, wait_event_type, wait_event FROM dbe_perf.session_stat WHERE state='active';"
```

```sql
gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database WHERE datname NOT LIKE 'template%';"
```

```sql
df -h $GAUSSHOME
```

**关键发现**: 1. `iostat`显示`await`持续在250ms左右，`%util`接近100%。2. `session_stat`视图显示大量`active`状态的查询，其`wait_event_type`为`IO`，`wait_event`为`DataFileRead`或`DataFileWrite`。3. `pg_stat_database`显示`temp_files`和`temp_bytes`在过去一小时内急剧增长。4. 数据库数据目录所在磁盘使用率正常（70%），未满。

**考虑的假设**: C4-RC-01, C4-RC-02, B1-RC-04
**排除的假设**: C4-RC-01 (随机读负载突增)：检查`pg_stat_statements`未发现大量新的全表扫描查询。, C4-RC-02 (checkpoint致I/O突发)：检查`pg_stat_bgwriter`，checkpoint写入频率和数量在正常范围内，且告警时间与checkpoint周期不匹配。

### 根因确认 [T+20m]

DBA进一步分析具体查询的执行计划和资源使用，确认根因。

**确认根因**: B1-RC-04
**证据**: 1. 使用`EXPLAIN (ANALYZE, BUFFERS)`分析几个慢查询，发现执行计划中出现了`Sort Method: external merge Disk: 10240kB`，明确指示了磁盘排序。2. 查询数据库参数`gsql -c 'SHOW work_mem;'`，结果显示`work_mem = 4MB`。3. 对比业务并发数（约200个活跃连接）和典型查询所需排序内存（估算需>10MB），确认4MB的全局`work_mem`配置严重不足，导致大量并发查询被迫使用磁盘临时文件进行排序，引发I/O争抢。

### 修复措施

动态调整work_mem参数并优化查询。

**修复操作**:

- 1. 在业务低峰期，通过`gsql`执行`ALTER SYSTEM SET work_mem TO '32MB';`并`SELECT pg_reload_conf();`动态生效。
- 2. 对于个别需要超大内存的复杂分析查询，在会话级别通过`SET work_mem = '256MB';`单独设置。
- 3. 建议应用层对部分报表查询增加`LIMIT`子句或优化排序条件，减少排序数据量。
- 4. 观察监控，磁盘`await`指标在参数调整后10分钟内逐步下降至正常水平，临时文件生成速率显著降低。
