# 归档失败致WAL堆积引发磁盘满，最终导致GaussDB主备集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-01_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | C3-RC-01 — 归档进程长期阻塞致WAL无法释放 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `scp %p backup_server:/archive/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-01 | RC | 归档进程长期阻塞致WAL无法释放 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-054 | OB | DN启动时数据目录I/O错误 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-01** → **OB-037**: 归档命令因网络或存储问题执行失败，导致归档进程持续重试或挂起，无法将已写满的WAL文件归档并标记为可删除。
- **OB-037** → **OB-025**: 由于归档进程阻塞，WAL文件无法被及时清理，pg_xlog/pg_wal目录下的WAL文件持续累积，目录大小快速增长。
- **OB-025** → **OB-024**: WAL目录位于数据盘，其异常增长直接消耗磁盘空间，导致数据盘使用率迅速达到或超过设定的阈值（如95%）。
- **OB-024** → **OB-054**: 当磁盘使用率达到100%时，数据库进程尝试写入新的WAL文件或数据文件时，会因磁盘空间不足而遭遇I/O错误，导致DN进程启动失败或异常退出。
- **OB-054** → **OB-041**: 主DN因磁盘I/O错误无法启动，CM（Cluster Manager）检测到主DN下线，但由于备DN可能也受磁盘空间影响或复制延迟，无法成功接管，最终导致整个集群进入不可用状态。

## 误导假设

### 假设 1: C3-RC-02 — 大量临时文件未清理

- 支持该假设的 OB: OB-024, OB-026
- 排除证据: DBA通过 `gsql -d postgres -c "SELECT datname, temp_files, temp_bytes FROM pg_stat_database;"` 查询发现，各数据库的temp_files和temp_bytes指标正常，且通过 `du -sh $GAUSSHOME/pg_temp* 2>/dev/null` 检查临时文件目录占用空间极小，与磁盘使用率激增的规模不匹配。磁盘空间的主要占用者是 `pg_xlog` 目录。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示数据库集群状态为“不可用”。应用侧反馈所有数据库连接均失败。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA首先通过cm_ctl检查集群状态，发现主DN状态为“Down”。尝试登录主节点，发现gsql连接超时。通过SSH登录主节点服务器，检查GaussDB进程，发现gaussdb主进程已退出。检查数据库日志（$GAUSSLOG/pg_log/dn_6001/postgresql-*.log），发现大量“could not write to file "pg_xlog/...": No space left on device”错误，随后进程终止。

**观察到的现象**: OB-054, OB-024

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ps aux | grep gaussdb
```

```sql
tail -100 $GAUSSLOG/pg_log/dn_6001/postgresql-*.log
```

**关键发现**: 主DN因磁盘空间不足导致I/O错误而退出。集群因主DN失效且自动切换可能失败而不可用。

**考虑的假设**: C3-RC-01, C3-RC-02, C3-RC-03
**排除的假设**: C3-RC-02: 检查临时文件占用情况，排除此原因。C3-RC-03: 检查数据库表大小增长趋势平稳，排除短期内表膨胀导致空间爆满。

### 根因确认 [T+25m]

DBA聚焦于磁盘空间被谁占用。使用 `du -sh $GAUSSDATA/*` 发现 `pg_xlog` 目录占用超过300GB（而该盘总容量为500GB）。进一步检查WAL归档状态：1. 查看归档命令配置。2. 检查近期归档日志。发现归档命令已配置但近期无成功记录。手动执行归档命令失败，提示网络连接超时。检查归档目标服务器，发现其网络防火墙策略变更，阻塞了来自数据库服务器的SCP端口。

**执行的命令**:

```sql
du -sh $GAUSSDATA/*
```

```sql
gsql -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE 'archive%';"
```

```sql
ls -l $GAUSSDATA/pg_xlog/archive_status/ | grep ready
```

```sql
scp $GAUSSDATA/pg_xlog/0000000100000001000000DE backup_server:/archive/ 2>&1
```

**确认根因**: C3-RC-01
**证据**: 1. `pg_xlog` 目录异常巨大，存在大量状态为 `.ready` 的WAL文件，表明它们等待归档。2. `pg_stat_archiver` 视图（通过备库或历史快照）显示 last_failed_time 持续为当前时间，last_failed_wal 不断更新，last_archived_wal 停滞不前。3. 手动执行 `archive_command` 失败，确认归档路径网络不通。归档进程因命令执行失败而阻塞，导致WAL无法循环使用，写满磁盘。

### 修复措施

1. 紧急清理：在确保备库同步正常后，于主节点临时将 `archive_mode` 设置为 `off`，并执行 `pg_switch_wal()` 切换WAL文件后，重启主DN以释放部分空间。2. 修复根因：协调网络团队修复归档服务器的防火墙策略，恢复SCP连接。3. 恢复归档：将 `archive_mode` 改回 `on`，并触发归档。4. 设置监控：增加对 `pg_stat_archiver` 视图的监控，对归档失败进行告警。5. 预防措施：考虑设置 `archive_command` 的超时和重试机制，并监控归档目标存储的可用性。

**修复操作**:

- 临时修改postgresql.conf设置archive_mode=off并重启
- 修复网络防火墙策略
- 恢复archive_mode=on并检查归档恢复
- 配置归档失败和pg_xlog目录大小的监控告警
