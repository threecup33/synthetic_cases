# 备DN文件系统损坏导致主备复制延迟持续升高

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A1-RC-07_EP-REP_L1` |
| 生成模式 | direct |
| 根因 | A1-RC-07 — 文件系统损坏未完成fsck |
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
  - `synchronous_standby_names` = `*`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A1-RC-07 | RC | 文件系统损坏未完成fsck | root_cause |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-034 | OB | 主备复制延迟持续升高 | surface |

### 因果边

- **A1-RC-07** → **OB-056**: 备DN所在节点的文件系统（如XFS/EXT4）因异常断电等原因发生损坏（如元数据不一致），但未执行fsck修复。当备DN进程尝试读取或写入损坏的文件系统区域时，会触发I/O错误，导致进程崩溃并异常退出。
- **OB-056** → **OB-034**: 备DN进程异常退出后，主DN的WAL sender进程无法向其发送WAL日志，主备复制链路中断。虽然CM（Cluster Manager）会尝试重启备DN，但进程在启动过程中因再次访问损坏的文件系统而反复崩溃，导致备库长时间无法恢复回放，主库的sent_lsn与备库的replay_lsn差距持续拉大，表现为复制延迟持续升高。

## 诊断过程

### 告警触发 [T+0m]

监控系统触发告警，显示主备复制延迟（replay_lag）持续升高，已超过10分钟，且延迟值仍在不断增大。告警信息显示备库的WAL回放进度停滞。

**观察到的现象**: OB-034

### 排查过程 [T+5m]

DBA登录主库，通过gsql连接检查复制状态。发现备库状态为'disconnected'，WAL sender进程已不存在。登录备库节点，检查数据库进程和日志。

**观察到的现象**: OB-056, OB-034

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, application_name, client_addr, state, sync_state, sent_lsn, write_lsn, replay_lsn, sync_priority FROM pg_stat_replication;"
```

```sql
ssh standby_node 'ps aux | grep gaussdb'
```

```sql
ssh standby_node 'tail -100 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d)*.log'
```

**关键发现**: 主库pg_stat_replication视图中无备库记录，确认复制链路断开。备库节点上未找到gaussdb主进程。备库日志显示进程在启动过程中因'Input/output error'而反复崩溃，错误指向数据目录下的特定文件。

**考虑的假设**: A1-RC-03, A1-RC-04, A1-RC-07
**排除的假设**: A1-RC-03（存储硬件故障）：使用smartctl检查磁盘SMART状态，未发现硬件错误或坏道预警。, A1-RC-04（DN数据文件损坏）：尝试使用gs_ctl启动单机模式并指定数据目录，启动失败日志与之前一致，但错误信息更偏向于文件系统层面的I/O错误，而非具体数据页的checksum校验失败。

### 根因确认 [T+25m]

怀疑是文件系统层面问题。检查操作系统日志（/var/log/messages）并尝试对数据目录所在文件系统进行只读检查。

**确认根因**: A1-RC-07
**证据**: 在备库节点的/var/log/messages中发现大量关于文件系统元数据错误的日志条目，时间点与数据库进程首次崩溃时间吻合。执行`xfs_repair -n /dev/mapper/vg_data-lv_data`（假设为XFS文件系统）进行预检查，报告发现不一致的元数据，确认文件系统损坏。结合数据库日志中的'I/O error'，根因为文件系统损坏导致数据库进程无法正常访问数据目录而反复崩溃，进而使主备复制中断，延迟持续增长。

### 修复措施

修复文件系统并重建备库。

**修复操作**:

- 1. 协调停机窗口，卸载（umount）备库数据目录所在文件系统。
- 2. 使用`xfs_repair /dev/mapper/vg_data-lv_data`（实际命令根据FS类型调整）修复文件系统。修复过程报告修复了若干inode问题。
- 3. 重新挂载文件系统。由于不确认数据库文件在损坏期间的一致性，为安全起见，不直接启动原备库。
- 4. 在主库使用`gs_basebackup -D /tmp/new_standby -h primary_ip -p 5432 -U repl_user`获取新的基础备份。
- 5. 将新备份传输至备库节点，配置备库 recovery.conf 等参数，启动备库进程。
- 6. 观察主备复制状态恢复，延迟逐渐追平。
