# 主DN根分区被临时文件占满导致集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-02_EP-CLU_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-02 — 大量临时文件未清理 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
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
  - `temp_tablespaces` = ``
  - `temp_file_limit` = `-1`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-02 | RC | 大量临时文件未清理 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-02** → **OB-024**: 数据库在`/tmp`目录下生成的大量临时文件（如排序、hash溢出文件）未被操作系统或数据库进程自动清理，持续累积，占用了数据盘根分区的可用空间。
- **OB-024** → **OB-041**: 根分区磁盘使用率达到100%，导致数据库进程（gaussdb）无法写入新的WAL日志、元数据文件或临时文件，进程因I/O错误而异常退出。集群管理器（CM）检测到主DN进程退出且无法重启，判定集群不可用。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示数据库集群状态为不可用。通过gsql连接主节点失败，返回'could not connect to server: Connection refused'错误。集群管理工具cm_ctl显示主DN状态为Down，备DN状态正常但无法自动升主，集群处于无主状态。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

登录主节点服务器，首先检查数据库进程状态和日志。发现gaussdb进程已不存在。检查数据库日志（`/var/log/gaussdb/pg_log/dn_6001/postgresql-*.log`），发现大量'could not write to temporary file: No space left on device'和'PANIC: could not write to file pg_xlog/...: No space left on device'错误，随后进程终止。

**观察到的现象**: OB-024

**执行的命令**:

```sql
ps -ef | grep gaussdb
```

```sql
tail -100 /var/log/gaussdb/pg_log/dn_6001/postgresql-2024-*.log
```

```sql
df -h
```

```sql
du -sh /tmp/* 2>/dev/null | sort -rh | head -20
```

**关键发现**: 根分区（`/`）使用率为100%。`/tmp`目录占用异常巨大，超过50GB。`/tmp`目录下存在大量名为`pgsql_tmp*`的文件，文件大小从几MB到几百MB不等，创建时间跨度数天。数据库参数`temp_tablespaces`为空，表示临时文件默认创建在`/tmp`目录。

**考虑的假设**: C3-RC-03, C3-RC-05, C3-RC-02
**排除的假设**: C3-RC-03（表/索引膨胀）：使用`gsql -d postgres -p 26000 -c "SELECT pg_database_size('postgres');"`连接备库查询，数据库总大小正常，与历史相比无突增，排除。, C3-RC-05（日志文件无限增长）：检查`pg_log`和`gs_profile`目录，大小在正常范围内，排除。

### 根因确认 [T+15m]

进一步分析`/tmp`目录下的文件属性和数据库配置。确认这些临时文件由已退出的gaussdb进程遗留，操作系统未自动清理。检查数据库参数`temp_file_limit`为-1（无限制）。结合日志中早期的'could not write to temporary file'错误，推断在磁盘满之前，已有大量并发复杂查询（如大表排序、hash join）生成了海量临时文件。磁盘写满后，数据库关键操作（如WAL写入）失败，导致进程PANIC退出。

**确认根因**: C3-RC-02
**证据**: 1. 根分区100%已用，`/tmp`目录占用超过50GB，其中绝大部分为`pgsql_tmp*`文件。2. 数据库日志明确记录了因磁盘空间不足导致临时文件和WAL文件写入失败。3. 数据库配置`temp_tablespaces`为空且`temp_file_limit`为-1，为临时文件无限累积创造了条件。

### 修复措施

清理临时文件释放空间，调整配置防止复发，并恢复集群。

**修复操作**:

- 在操作系统层面，谨慎清理`/tmp/pgsql_tmp*`文件：`rm -f /tmp/pgsql_tmp*`。
- 使用`cm_ctl start`命令启动集群，CM自动恢复主备关系。
- 数据库恢复后，修改GaussDB配置：设置`temp_tablespaces`指向一个独立且有足够空间的分区，并合理设置`temp_file_limit`限制单个查询的临时文件总大小。
- 在操作系统层面，配置`tmpwatch`或`systemd-tmpfiles`服务，定期清理`/tmp`目录下过期文件。
