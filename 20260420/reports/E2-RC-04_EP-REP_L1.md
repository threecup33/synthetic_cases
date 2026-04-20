# 网络中断导致远程归档失败并引发主备复制延迟升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E2-RC-04_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | E2-RC-04 — 网络中断致远程备份失败 |
| 表象入口 | OB-034 — 主备复制延迟持续升高 |
| 入口组 | EP-REP |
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
  - `archive_mode` = `on`
  - `archive_command` = `scp %p backup_server:/archive_path/%f`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E2-RC-04 | RC | 网络中断致远程备份失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **E2-RC-04** → **OB-037**: 数据库配置了远程归档（archive_command），将WAL日志通过scp命令传输到远程备份服务器。由于主库与备份服务器之间的网络链路发生中断，导致归档命令（scp）执行失败，返回非零退出码。
- **OB-037** → **OB-034**: 归档命令持续失败导致已生成的WAL日志无法被成功归档和清理。根据GaussDB的WAL保留机制，未成功归档的WAL日志会一直保留在pg_xlog目录中。这导致主库的WAL发送进程（WAL Sender）无法及时清理和推进WAL发送位置，而备库的WAL接收和回放进程（WAL Receiver/Startup）仍在追赶，但由于主库WAL清理受阻，客观上表现为备库的replay_lsn持续落后于主库的sent_lsn，复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示备库的复制延迟（replay lag）持续升高，已超过5分钟，且延迟曲线呈线性增长趋势。同时，告警平台也收到备库健康状态检查告警。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录备库，通过gsql连接数据库，查询复制状态。发现sent_lsn与replay_lsn的差距确实在不断扩大。检查主库WAL发送进程和备库WAL接收进程状态，进程均存在，但备库的replay速度正常。初步怀疑问题出在主库的WAL生成或清理环节。

**观察到的现象**: OB-034, OB-025

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, state, sent_location, write_location, replay_location FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -c "SELECT pg_current_xlog_location();"
```

```sql
ssh primary_node "du -sh /gaussdb/data/db1/pg_xlog"
```

**关键发现**: 1. 主库sent_location与备库replay_location差距持续拉大。2. 主库pg_xlog目录大小异常，已超过100GB，远超正常范围。3. 备库WAL接收进程状态正常，无报错。

**考虑的假设**: E1-RC-02, E2-RC-05
**排除的假设**: E1-RC-02（备库I/O能力不足）：通过iostat检查备库磁盘I/O使用率和await值，均在正常范围内，排除备库自身I/O瓶颈。

### 根因确认 [T+15m]

DBA将排查重点转向主库的WAL归档。检查主库的数据库日志（pg_log），发现大量连续的归档失败错误日志。手动测试归档命令，发现scp命令卡住后超时失败。进一步检查网络，发现主库到备份服务器的特定路由节点出现故障，导致网络包丢失率100%。

**确认根因**: E2-RC-04
**证据**: 1. 主库数据库日志（/gaussdb/data/db1/pg_log/postgresql-*.log）中持续出现 'archive command failed with exit code 1', 'could not archive file' 等错误。2. 在主库服务器手动执行配置的archive_command（如 scp /gaussdb/data/db1/pg_xlog/某个文件 backup_server:/archive_path/），命令长时间无响应后失败。3. 网络团队确认，主库所在主机到备份服务器IP段的网络路由存在中断。

### 修复措施

修复网络中断问题，并临时清理积压的WAL日志以快速恢复复制。

**修复操作**:

- 联系网络团队修复主库到备份服务器之间的路由故障。
- 网络恢复后，观察归档命令是否自动重试成功。
- 为快速释放主库空间和推进复制，在确认近期备份完整且归档目标服务器已有部分WAL后，谨慎地在主库执行 `gs_ctl checkpoint` 并手动清理部分已生成但未归档的旧WAL日志（需评估数据丢失风险）。
- 考虑后续优化：在archive_command中添加超时和重试机制；或设置备用的本地归档路径作为缓冲。
