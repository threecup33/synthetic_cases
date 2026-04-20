# 应用缓存失效异常引发主备复制中断及备库数据页校验失败

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `D1-RC-04_EP-DAT_L2` |
| 生成模式 | direct |
| 根因 | D1-RC-04 — 应用层缓存未及时失效 |
| 表象入口 | OB-048 — 数据页checksum校验失败 |
| 入口组 | EP-DAT |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `synchronous_commit` = `on`
  - `wal_sender_timeout` = `60s`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| D1-RC-04 | RC | 应用层缓存未及时失效 | root_cause |
| OB-034 | OB | 主备复制延迟持续升高 | intermediate |
| OB-035 | OB | WAL sender进程断开 | intermediate |
| OB-048 | OB | 数据页checksum校验失败 | surface |

### 因果边

- **D1-RC-04** → **OB-034**: 应用层缓存未失效，导致大量读请求被路由到主库，主库负载升高，产生WAL日志的速度超过备库回放能力，复制延迟持续增加。
- **OB-034** → **OB-035**: 主备复制延迟过大，导致备库的接收缓冲区或网络连接超时，WAL sender进程因无法正常发送WAL日志而断开连接。
- **OB-035** → **OB-048**: WAL sender进程断开后，主备复制链路中断。主库后续的物理数据页修改（如HOT更新、索引分裂）产生的WAL日志无法同步到备库，导致备库数据页与主库不一致。当在备库上执行数据页checksum校验时，发现本地数据页的checksum值与基于本地WAL日志计算出的预期值不匹配，从而报出checksum错误。

## 诊断过程

### 告警触发 [T+0m]

数据库监控系统触发告警，显示备库节点（Standby）出现数据页checksum校验失败错误。告警信息来自定期的`gs_check`巡检脚本，具体错误为“Page verification failed, checksum mismatch”。

**观察到的现象**: OB-048

### 排查过程 [T+10m]

DBA登录备库，首先确认备库状态和复制延迟。使用`gsql`连接备库，查询复制状态和延迟。同时检查主库的WAL发送进程状态。

**观察到的现象**: OB-034, OB-035

**执行的命令**:

```sql
gsql -d postgres -p 26000 -c "SELECT pid, state, sent_location, write_location, flush_location, replay_location, sync_state FROM pg_stat_get_wal_senders();"
```

```sql
gsql -d postgres -p 26000 -c "SELECT * FROM pg_stat_replication;"
```

```sql
gsql -d postgres -p 26000 -c "SELECT pg_current_xlog_location() - '0/0' AS current_lsn, pg_last_xlog_replay_location() - '0/0' AS replay_lsn, (pg_current_xlog_location() - pg_last_xlog_replay_location()) AS lag_bytes;"
```

```sql
ps aux | grep -E 'wal sender|wal receiver'
```

```sql
tail -100 /gaussdb/data/db1/pg_log/postgresql-$(date +%Y-%m-%d).log | grep -i 'checksum\|disconnect'
```

**关键发现**: 1. `pg_stat_replication`视图为空，表明当前没有活跃的WAL发送进程。2. 备库的`replay_lsn`长时间未变化，且与主库当前LSN差距巨大（数十GB）。3. 主库的`pg_log`中约1小时前有日志“FATAL: terminating wal sender process due to replication timeout”。4. 备库日志中同时存在“checksum verification failed”和“disconnected from primary”的记录，时间点相近。

**考虑的假设**: D1-RC-01, D1-RC-02, D2-RC-01
**排除的假设**: D1-RC-01（脑裂）：检查集群管理工具`cm_ctl`的历史状态和切换记录，确认近期未发生主备切换，排除脑裂可能。, D2-RC-01（硬件故障）：使用`gs_check -i CheckDisk`和`gs_check -i CheckDataDir`对备库数据目录进行深度检查，未发现磁盘坏道或文件系统错误，硬件层面正常。, D1-RC-02（路由错误）：此现象为备库自身数据不一致，非查询结果临时不一致，且读写分离中间件日志显示在WAL sender断开前，大量读请求被正确路由到了备库。

### 根因确认 [T+45m]

进一步分析WAL sender断开前的系统负载。联系应用团队，排查在故障时间点附近的应用行为。检查应用层的缓存配置和失效策略。

**确认根因**: D1-RC-04
**证据**: 1. 查询历史监控，发现在WAL sender断开前约30分钟，主库的QPS和网络出口流量异常飙升，而备库的QPS几乎降为0。2. 与应用团队确认，当时进行了全局缓存（如Redis）的批量清理操作，但由于配置错误，缓存失效命令未生效。3. 这导致所有用户请求都无法命中缓存，直接穿透到数据库。由于读写分离策略，读请求本应发往备库，但应用连接池的健康检查机制因备库复制延迟升高而将其标记为“不健康”，遂将所有请求（包括读）都导向了主库。4. 主库承受了全部读写压力，产生WAL日志的速度（主要由写操作和大量读操作引发的buffer脏页写回导致）远超备库回放速度，最终触发`wal_sender_timeout`，WAL sender进程断开。复制中断后，备库数据页状态停滞，与主库分叉，导致checksum校验失败。

### 修复措施

修复应用层缓存失效机制，并重建备库以恢复数据一致性。

**修复操作**:

- 1. 修复应用层缓存服务的配置，确保缓存失效命令能正确执行。
- 2. 暂停流向主库的读业务，减轻主库压力。
- 3. 在备库使用`gs_ctl build -b full -D /gaussdb/data/db1 -h <primary_host>`命令，从当前主库执行全量重建，以获取一致的数据副本。
- 4. 重建完成后，验证主备复制状态`cm_ctl query -Cvd`和备库数据页checksum`gs_check -i CheckDataIntegrity`。
- 5. 恢复应用读写分离配置，并优化数据库连接池的健康检查逻辑，避免因短暂延迟而完全切走读流量。
