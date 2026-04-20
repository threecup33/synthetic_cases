# 归档命令权限错误导致WAL堆积与主备延迟

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-REP_L2` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `gs_archive -X log -D /data/gaussdb/data/db1 -C "scp %p backup_server:/archive/%f"`
  - `wal_keep_segments` = `1024`
  - `max_size_for_xlog_prune` = `0`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 归档脚本配置的远程存储路径权限错误，导致每次执行归档命令（archive_command）时都因权限不足而失败，返回非零退出码。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已写满的WAL段文件（.xlog）无法被成功归档并删除。主库会持续生成新的WAL文件，但旧的WAL文件因未归档而堆积在pg_xlog目录下，导致该目录占用空间持续快速增长。
- **OB-025** → **OB-034**: WAL目录空间被未归档的旧文件占满，导致主库无法写入新的WAL日志。这阻塞了所有需要生成WAL的事务提交，进而导致WAL发送进程（WAL sender）无法获取新的WAL数据发送给备库。备库的replay_lsn因此停滞不前，与主库的sent_lsn差距（复制延迟）持续增大。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备集群间复制延迟（replay_lag）持续升高，已超过10分钟，且延迟曲线呈线性增长趋势。同时收到备库日志中关于等待WAL的告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

登录主库，首先检查主备复制状态和WAL发送进程。发现备库的replay_lsn长时间未变化，而主库的current_lsn仍在增长，但sent_lsn与replay_lsn的差值在持续扩大。检查WAL发送进程状态，发现进程存在但似乎处于等待状态。

**观察到的现象**: OB-034, OB-025, OB-024

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
du -sh /data/gaussdb/data/db1/pg_xlog/
```

```sql
df -h /data
```

**关键发现**: 1. WAL发送进程状态为‘streaming’，但sent_location与主库current_xlog_location差距不大，而备库replay_location远落后。2. pg_xlog目录占用空间异常，达到120GB，远超正常范围。3. 数据盘剩余空间不足5%。

**考虑的假设**: E1-RC-01, E1-RC-02, E1-RC-03
**排除的假设**: 1, .,  , 排, 除, E, 1, -, R, C, -, 0, 1, （, 网, 络, 带, 宽, 不, 足, ）, ：, 检, 查, 网, 络, 监, 控, ，, 主, 备, 间, 带, 宽, 使, 用, 率, 正, 常, ，, 无, 丢, 包, 。, 2, .,  , 排, 除, E, 1, -, R, C, -, 0, 2, （, 备, 库, I, /, O, 不, 足, ）, ：, 检, 查, 备, 库, I, /, O, 监, 控, 和, p, g, _, s, t, a, t, _, d, a, t, a, b, a, s, e, _, c, o, n, f, l, i, c, t, s, ，, 未, 发, 现, 明, 显, I, /, O, 瓶, 颈, 或, 冲, 突, 。, 3, .,  , 排, 除, E, 1, -, R, C, -, 0, 3, （, 大, 事, 务, ）, ：, 查, 询, p, g, _, s, t, a, t, _, a, c, t, i, v, i, t, y, 和, 当, 前, 长, 事, 务, ，, 未, 发, 现, 运, 行, 时, 间, 极, 长, 、, 产, 生, 大, 量, W, A, L, 的, 事, 务, 。

### 根因确认 [T+20m]

WAL目录异常增长是直接线索。检查数据库日志（pg_log），发现大量连续的归档失败错误。进一步检查归档命令的执行情况和配置。

**确认根因**: E1-RC-04
**证据**: 1. 主库日志（/data/gaussdb/data/db1/pg_log/postgresql-*.log）中持续出现错误：'archive command failed with exit code 1'，并伴随'scp: Permission denied'的详细错误。2. 手动执行归档命令 `gs_archive -X log -D /data/gaussdb/data/db1 -C 'scp /data/gaussdb/data/db1/pg_xlog/0000000100000001000000AA backup_server:/archive/0000000100000001000000AA'`，同样返回权限错误。3. 检查备份服务器（backup_server）上的/archive目录，发现属主和权限被意外修改，运行数据库的操作系统用户（例如omm）无写入权限。这导致归档命令长期失败，WAL无法清理。

### 修复措施

修复归档目标路径权限，并清理积压的WAL文件以恢复复制。

**修复操作**:

- 在备份服务器上，修正/archive目录的权限：`chown omm:dbgrp /archive && chmod 750 /archive`。
- 手动执行一次成功的归档测试：`gs_archive -X log -D /data/gaussdb/data/db1 -C 'scp %p backup_server:/archive/%f' -t`。
- 观察数据库日志，确认归档命令开始成功执行，旧的WAL段文件被逐步归档和删除。
- 监控显示pg_xlog目录大小开始下降，主库的WAL发送恢复，备库的replay_lsn开始追赶，复制延迟逐渐减少直至归零。
- 建议后续增加对归档成功率的监控，并设置合理的max_size_for_xlog_prune作为防护。
