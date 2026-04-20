# 备份文件堆积致磁盘空间耗尽引发查询性能雪崩

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-04_EP-QRY_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-04 — 备份文件未定期清理 |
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
  - `work_mem` = `64MB`
  - `temp_file_limit` = `-1`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-04 | RC | 备份文件未定期清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-002 | OB | 磁盘排序/Hash溢出（temp files生成） | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-04** → **OB-024**: 备份脚本配置了每日全量备份，但清理策略失效（如保留天数设置为0或脚本逻辑错误），导致备份文件在数据盘上无限累积，占用了大量磁盘空间。
- **OB-024** → **OB-002**: 磁盘可用空间极低（例如低于5%）时，文件系统写入性能急剧下降。当查询需要执行排序或Hash操作，且work_mem不足时，数据库尝试在临时表空间（默认在数据目录的pg_tblspc或pg_tmp下）生成临时文件，由于磁盘空间紧张，临时文件的创建和写入变得极其缓慢，甚至可能因空间不足而失败。
- **OB-002** → **OB-004**: 原本可以在内存中快速完成的排序或Hash操作，因磁盘I/O瓶颈而被迫在磁盘上进行，生成大量临时文件并等待缓慢的I/O，导致查询执行时间从毫秒级增长到分钟甚至小时级，表现为查询响应时间异常升高。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个核心业务查询响应时间（P95）从平时的200ms内飙升至30秒以上，部分查询超时，导致用户操作卡顿和投诉。

**观察到的现象**: OB-004

### 排查过程 [T+10m]

DBA登录主库，首先检查是否有锁等待或慢查询堆积。通过gsql连接数据库，查询当前活动会话和慢SQL。

**观察到的现象**: OB-002

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, query_start, state, query FROM dbe_perf.session_history WHERE state='active' AND now() - query_start > interval '10 seconds' ORDER BY query_start;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.statement WHERE query like '%ORDER BY%' OR query like '%GROUP BY%' ORDER BY total_time DESC LIMIT 10;"
```

**关键发现**: 发现多个会话长时间处于‘active’状态，执行的SQL包含ORDER BY或GROUP BY子句。进一步查看这些语句的执行计划（EXPLAIN ANALYZE），发现大量‘Sort Method: external merge Disk’和‘HashAgg Batches: 2’等提示，表明存在磁盘排序和Hash溢出。

**考虑的假设**: B1-RC-04, C4-RC-01
**排除的假设**: B1-RC-04：检查work_mem配置为64MB，对于常规查询是足够的，且近期未修改。C4-RC-01：检查系统iostat，发现磁盘utilization并不持续高，但await值在查询执行期间异常高，提示可能是磁盘空间问题导致I/O排队。

### 根因确认 [T+25m]

怀疑磁盘空间不足。检查数据库数据目录所在分区的使用情况，并定位占用空间大的文件。

**确认根因**: C3-RC-04
**证据**: 执行 `df -h /gaussdb/data` 发现使用率高达99%。进入数据目录的上级目录，使用 `du -sh * | sort -rh | head -20` 发现一个名为 `backup_full_` 的目录占用超过500GB空间。检查该目录，发现其中按日期存储了数百个全量备份文件（.tar.gz格式），最早的备份文件日期在一年前。检查备份脚本和crontab，发现备份脚本中的清理逻辑（`find /path/to/backup -mtime +7 -name '*.tar.gz' -delete`）因路径变量错误而未执行，导致备份文件从未被清理。磁盘空间耗尽导致临时文件I/O性能骤降，进而引发依赖磁盘排序/Hash的查询性能退化。

### 修复措施

紧急清理过期备份文件以释放磁盘空间，并修复备份脚本。

**修复操作**:

- 1. 立即手动清理7天前的备份文件：`find /gaussdb/backup_full_ -mtime +7 -name '*.tar.gz' -delete`。
- 2. 监控磁盘使用率，确认释放后降至70%以下。
- 3. 观察业务查询响应时间，在几分钟内逐渐恢复正常。
- 4. 修正自动化备份脚本中的清理逻辑路径错误，并添加清理后的磁盘空间检查告警。
- 5. 考虑优化备份策略，例如采用增量备份或定期将备份文件转移到对象存储。
