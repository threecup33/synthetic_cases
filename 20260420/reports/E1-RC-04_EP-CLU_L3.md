# 归档脚本配置错误致磁盘写满引发集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `E1-RC-04_EP-CLU_L3` |
| 生成模式 | direct |
| 根因 | E1-RC-04 — 归档命令长期失败 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 6
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `archive_mode` = `on`
  - `archive_command` = `'/home/omm/scripts/archive_wal.sh %p %f'`
  - `wal_keep_segments` = `1024`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| E1-RC-04 | RC | 归档命令长期失败 | root_cause |
| OB-037 | OB | 归档命令执行失败 | intermediate |
| OB-025 | OB | WAL目录大小异常增长 | intermediate |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-040 | OB | CM检测到DN下线 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **E1-RC-04** → **OB-037**: 由于归档脚本中使用了错误的远程存储凭据，导致每次执行归档命令（archive_command）时都因认证失败而返回非零退出码，数据库日志中持续记录归档失败。
- **OB-037** → **OB-025**: 归档命令持续失败，导致已切换的WAL段文件（pg_xlog/pg_wal）无法被成功归档并删除。WAL文件在本地目录中不断累积，目录大小持续快速增长。
- **OB-025** → **OB-024**: WAL目录位于数据库数据盘上，其大小异常增长直接占用了大量磁盘空间。由于数据盘本身空间有限，最终导致整个数据盘的使用率超过95%的告警阈值，并持续上升。
- **OB-024** → **OB-040**: 当数据盘使用率达到100%时，主DN进程尝试写入新的WAL文件或数据文件时发生I/O错误，进程因无法写入关键文件而异常退出（crash）。集群管理器（CM）通过心跳检测发现主DN进程消失，将其标记为下线。
- **OB-040** → **OB-041**: 在分布式部署中，主DN下线后，CM尝试触发备DN升主流程。但由于备DN在追赶WAL时也因磁盘满问题出现I/O错误，健康检查不通过，拒绝接管。CM无法选出新的主DN，导致该分片（shard）无可用主节点，整个集群进入不可用状态（部分数据无法访问）。

## 误导假设

### 假设 1: E1-RC-01 — 网络带宽不足致同步延迟

- 支持该假设的 OB: OB-034
- 排除证据: DBA在初期观察到备库复制延迟（OB-034）升高，怀疑是网络问题。但通过 `gsql -d postgres -c "SELECT local_role, peer_role, sync_state, sync_priority FROM pg_stat_get_wal_senders();"` 检查WAL发送进程状态，发现连接正常，未断开。进一步使用 `iftop` 或 `nethogs` 监控主备间网络流量，发现带宽使用率远未达到上限，且网络延迟（ping）正常。排除了网络带宽不足导致延迟并最终引发故障的可能性。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发集群状态告警，显示集群进入不可用状态（Red）。业务应用反馈连接部分数据库分片失败，报错“无法连接到服务器”。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

DBA登录OM管理节点，使用cm_ctl检查集群状态。发现其中一个分片（例如group_1）的主DN状态为Down，备DN状态为Normal但未升主。检查该分片主DN所在物理节点的系统资源。

**观察到的现象**: OB-024, OB-040, OB-037

**执行的命令**:

```sql
cm_ctl query -Cvd
```

```sql
ssh db_node1 "df -h /data/gaussdb"
```

```sql
ssh db_node1 "tail -100 /data/gaussdb/pg_log/postgresql-*.log"
```

**关键发现**: 1. cm_ctl显示 group_1 的 primary DN (dn_6001) 状态为“Down”，standby DN (dn_6002) 状态为“Normal”，但集群状态为“Unavailable”。2. 主DN节点（db_node1）的 /data 分区使用率为100%。3. 主DN日志最后显示大量“PANIC: could not write to file "pg_xlog/...": No space left on device”错误，随后进程终止。同时，日志中更早时间开始持续出现“archive command failed with exit code 1”、“archiving write-ahead log file ... failed too many times, will try again later”的警告。

**考虑的假设**: E1-RC-01, E1-RC-04, C3-RC-01
**排除的假设**: E1-RC-01 (通过检查网络流量和WAL sender状态排除)

### 根因确认 [T+25m]

聚焦于归档失败和磁盘满的因果关系。检查归档脚本和配置，并验证归档命令。

**确认根因**: E1-RC-04
**证据**: 1. 手动执行归档脚本测试：`sudo -u omm /home/omm/scripts/archive_wal.sh pg_xlog/0000000100000001000000DE 0000000100000001000000DE`，脚本返回错误“ssh: connect to host backup_storage port 22: Connection timed out”。2. 检查脚本内容，发现其中使用 `scp` 命令将WAL文件拷贝到远程备份服务器 `backup_storage`，但该服务器的主机名解析失败（DNS配置错误或主机已下线）。3. 查询数据库配置确认：`gsql -p 6001 -d postgres -c "SELECT name, setting FROM pg_settings WHERE name LIKE '%archive%';"`，确认 `archive_command` 依赖此脚本。由于该命令自一周前配置变更后一直失败，导致WAL无法清理，最终写满磁盘。

### 修复措施

清理磁盘空间，修复归档配置，恢复集群。

**修复操作**:

- 1. 在db_node1上，临时移动或清理部分非核心日志文件，释放少量磁盘空间（如5%）。
- 2. 启动主DN进程：`cm_ctl start -n db_node1 -D /data/gaussdb/dn1`。
- 3. 主DN启动后，立即修改归档命令为临时本地目录，确保归档成功：`gsql -p 6001 -d postgres -c \"ALTER SYSTEM SET archive_command TO 'cp %p /tmp/archive_wal/%f';\"`，并重载配置。
- 4. 观察WAL开始归档和清理，磁盘空间逐渐释放。
- 5. 修复归档脚本中的远程主机连接问题（更正主机地址或使用IP）。
- 6. 将归档命令改回修复后的脚本，并测试成功。
- 7. 清理临时归档目录，并设置磁盘空间监控告警。
