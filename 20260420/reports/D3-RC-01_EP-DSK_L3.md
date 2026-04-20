# 归档目录权限错误导致WAL累积与磁盘空间告警

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D3-RC-01_EP-DSK_L3` |
| 生成模式 | direct |
| 根因 | D3-RC-01 — 权限配置错误 |
| 表象入口 | OB-024 — 磁盘使用率超过阈值 |
| 入口组 | EP-DSK |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `cp %p /nfs/archive_gaussdb/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D3-RC-01 | RC | 权限配置错误 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-027 | OB | pg_database_size突增 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | surface |

### 因果边

- **D3-RC-01** → **OB-037**: 归档命令（archive_command）配置的脚本或命令，其执行账户（如运行gaussdb的os用户）对归档目标目录（如NFS挂载点）没有写权限，导致每次归档尝试都失败。
- **OB-037** → **OB-025**: 归档失败导致WAL日志文件（在pg_xlog或pg_wal目录下）无法被成功清理。根据GaussDB的WAL管理机制，只有被成功归档的WAL段才能被回收或删除，因此WAL目录持续累积未归档的日志文件，大小异常增长。
- **OB-025** → **OB-027**: WAL日志是数据库物理存储的一部分，其大小计入pg_database_size函数返回的总数据库大小中。WAL目录的异常增长直接导致数据库整体占用存储空间（pg_database_size）突增。
- **OB-027** → **OB-004**: 数据库所在分区的磁盘空间因WAL累积而快速消耗，当可用空间极低时，文件系统I/O效率下降，甚至触发文件系统级别的同步写阻塞。同时，数据库后台进程（如checkpoint）在写入新数据或WAL时也可能因空间不足而变慢，这些因素共同导致用户查询的响应时间异常升高。
- **OB-004** → **OB-024**: 磁盘使用率持续超过阈值（如95%）是导致上述I/O性能下降和查询变慢的直接物理原因，也是监控系统最先告警的表象。查询响应时间升高是空间不足引发的性能后果，而磁盘满告警是触发DBA介入的入口。

## 误导假设

### 假设 1: D3-RC-02 — 目标对象被删除（表/序列/函数）

- 支持该假设的 OB: OB-004
- 排除证据: DBA使用gsql连接数据库，查询`dbe_perf.session_stat_activity`视图，发现大量活跃会话的状态为‘active’，其等待事件类型并非‘relation’或‘object’相关的等待，且查询的SQL文本指向正常的业务表。进一步使用`\dt+`和`SELECT * FROM pg_class WHERE relname = '可疑表名';`命令确认业务核心表均存在且未被删除。同时，检查数据库日志（pg_log）未发现‘relation \"xxx\" does not exist’或类似的对象不存在错误。因此排除目标对象被删除导致查询报错或变慢的假设。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警，显示数据库主节点（IP: 192.168.1.10）的根分区磁盘使用率达到96%，超过95%的告警阈值。同时，Zabbix监控图表显示该磁盘使用率在过去6小时内从70%线性增长至96%。

**观察到的现象**: OB-024

### 排查过程 [T+15m]

DBA登录数据库主节点，首先使用`df -h`确认根分区使用率96%。然后进入数据库数据目录，使用`du -sh *`发现`pg_xlog`目录异常巨大，占用约200GB空间。连接数据库使用gsql检查数据库大小和会话状态。

**观察到的现象**: OB-025, OB-027, OB-004

**执行的命令**:

```sql
df -h /
```

```sql
cd /gaussdb/data/db1; du -sh * | sort -rh
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_database_size('myapp_db');"
```

```sql
gsql -d postgres -p 26000 -c "SELECT COUNT(*) FROM dbe_perf.session_stat_activity WHERE state='active';"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM dbe_perf.session_stat_activity WHERE wait_event_type='IO' OR wait_event='WALWrite' LIMIT 5;"
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-2024-10-28_*.log | grep -E '(ERROR|FATAL|archive)'
```

**关键发现**: 1. `pg_xlog`目录占用200GB，远超正常范围（通常几十GB内）。2. `pg_database_size`显示数据库总大小约250GB，与磁盘占用吻合。3. 活跃会话数正常，但部分会话等待事件为‘WALWrite’。4. 数据库日志中频繁出现‘archive command failed with exit code 1’和‘could not archive file \"xxx\"’的错误，但后续没有‘relation does not exist’错误。

**考虑的假设**: D3-RC-02, D3-RC-01, C3-RC-01
**排除的假设**: D3-RC-02 (通过检查日志和系统视图未发现对象删除错误或访问异常)

### 根因确认 [T+40m]

聚焦于归档失败错误。DBA手动执行归档命令进行测试，并检查归档目标目录的权限。

**确认根因**: D3-RC-01
**证据**: 1. 执行`sudo -u gaussdb cp /gaussdb/data/db1/pg_xlog/0000000100000001000000A1 /nfs/archive_gaussdb/`，返回错误‘cp: cannot create regular file '/nfs/archive_gaussdb/...': Permission denied’。2. 检查归档目录权限：`ls -ld /nfs/archive_gaussdb`显示属主和组为`root:root`，权限为`drwxr-xr-x`。运行GaussDB的操作系统用户`gaussdb`对该目录只有读和执行权限，没有写权限。3. 核对`postgresql.conf`中`archive_command`配置，确认命令中使用的路径正是`/nfs/archive_gaussdb`。因此，根因是归档目标目录对`gaussdb`用户权限配置错误（缺少写权限），导致归档持续失败，WAL无法清理。

### 修复措施

修复归档目录权限，并清理积压的WAL日志（在确认备库同步正常后）。

**修复操作**:

- 临时方案：使用root权限修改归档目录属主：`chown -R gaussdb:gaussdb /nfs/archive_gaussdb`。
- 验证：手动执行归档命令成功，观察数据库日志中归档成功的信息。
- 监控：观察`pg_xlog`目录大小开始下降，磁盘使用率逐渐回落。
- 长期措施：将目录权限配置固化到运维规范中，并设置对归档目录的磁盘空间监控。
