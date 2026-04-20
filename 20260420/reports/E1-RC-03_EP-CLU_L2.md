# 大事务耗尽WAL空间导致GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-03_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-03 — 大事务致WAL日志量突增 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `wal_segment_size` = `16MB`
  - `max_wal_size` = `20GB`
  - `data_directory` = `/gaussdb/data/dn1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-03 | RC | 大事务致WAL日志量突增 | root_cause |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-03** → **OB-025**: 应用执行了一个包含数千万行数据更新的未提交大事务，该事务产生的WAL日志持续写入pg_xlog目录，导致该目录空间占用急剧增长。
- **OB-025** → **OB-024**: WAL日志目录（pg_xlog）位于数据盘分区，其空间被大事务日志快速填满，导致整个数据盘分区的使用率超过95%的告警阈值。
- **OB-024** → **OB-041**: 数据盘空间耗尽后，数据库进程无法继续写入新的WAL日志或数据文件，导致主DN进程因I/O错误而异常退出。CM（Cluster Manager）检测到主DN下线后，尝试启动备DN接管，但备DN启动时同样因磁盘满无法写入而失败，最终整个集群进入不可用状态。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群状态为“不可用”。通过gs_ctl query命令查询集群状态，确认主备DN均无法提供服务，业务连接全部失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主机，首先检查集群管理状态。使用cm_ctl查询集群状态，发现主DN状态为“Down”，备DN状态为“Unknown”。尝试手动启动主DN失败。检查操作系统日志（/var/log/messages）发现数据库数据目录所在磁盘的‘No space left on device’错误。

**观察到的现象**: OB-024

**执行的命令**:

```sql
cm_ctl query -Cvid all
```

```sql
gs_ctl start -D /gaussdb/data/dn1 -M primary
```

```sql
df -h /gaussdb
```

```sql
tail -n 20 /var/log/messages
```

**关键发现**: 数据盘（/gaussdb）使用率达到100%。主DN日志（pg_log）最后报错为‘could not write to file "pg_xlog/...": No space left on device’。

**考虑的假设**: C3-RC-03, C3-RC-05, E1-RC-03
**排除的假设**: C3-RC-03：表膨胀通常是一个缓慢的过程，不会在短时间内导致磁盘爆满。检查pg_database_size未发现单个库异常暴增。, C3-RC-05：日志轮转配置正常，pg_log目录大小在可控范围内。

### 根因确认 [T+15m]

聚焦于WAL目录（pg_xlog）的空间使用。发现该目录下堆积了大量未归档的WAL段文件。通过pg_stat_activity视图发现一个长时间运行的事务，其对应的SQL是一个涉及全表更新的UPDATE语句。结合WAL生成速率和事务开始时间，推断正是这个未提交的大事务产生了海量WAL日志，耗尽了磁盘空间。

**执行的命令**:

```sql
du -sh /gaussdb/data/dn1/pg_xlog
```

```sql
ls -lh /gaussdb/data/dn1/pg_xlog | head -20
```

```sql
gsql -p 26000 -d postgres -c "SELECT pid, state, query_start, query FROM pg_stat_activity WHERE state='active' AND query NOT LIKE '%pg_stat_activity%';"
```

**确认根因**: E1-RC-03
**证据**: 1. pg_xlog目录占用超过100GB，远超max_wal_size配置（20GB）。2. pg_stat_activity中存在一个运行超过2小时的事务，执行`UPDATE large_table SET col = ...;`。3. 在清理出部分空间后，手动执行CHECKPOINT并终止该事务后，WAL目录空间开始被正常回收。

### 修复措施

紧急清理磁盘空间，终止异常事务，恢复集群服务。

**修复操作**:

- 1. 临时清理其他日志文件释放少量空间。
- 2. 使用`gsql -c 'SELECT pg_terminate_backend(pid);'`终止产生大事务的会话。
- 3. 等待autovacuum清理或手动执行CHECKPOINT以触发WAL回收。
- 4. 磁盘空间释放后，使用`cm_ctl start`启动集群。
- 5. 后续优化：对批量更新操作进行分批提交（使用LIMIT和循环），并加强大事务监控与拦截。
