# 日志文件无限增长导致磁盘写满，进而引发DN进程退出与集群不可用

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-CLU_L2` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-041 — 集群进入不可用状态 |
| 入口组 | EP-CLU |
| 复杂度等级 | L2 (score=4) |
| 链路深度 | 3 |
| 涉及 OB 数 | 3 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 3
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `log_directory` = `pg_log`
  - `logging_collector` = `on`
  - `log_rotation_age` = `0`
  - `log_truncate_on_rotation` = `off`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-056 | OB | 单DN进程异常退出 | intermediate |
| OB-041 | OB | 集群进入不可用状态 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 由于日志文件（如 pg_log 下的运行日志、审计日志等）无限增长，持续占用磁盘空间，导致数据库所在分区的磁盘使用率快速上升并超过告警阈值。
- **OB-024** → **OB-056**: 当磁盘使用率达到100%时，数据库进程（DN）无法再向数据目录写入任何数据，包括WAL日志、临时文件等，导致进程因I/O错误而异常退出。
- **OB-056** → **OB-041**: 在分布式GaussDB集群中，一个或多个DN进程异常退出，导致CM（Cluster Manager）检测到节点下线。如果退出的DN数量达到或超过多数派，集群将无法维持仲裁，从而进入不可用状态，拒绝所有读写请求。

## 诊断过程

### 告警触发 [T+0m]

监控平台发出集群状态告警，显示GaussDB集群状态为“不可用”。通过gs_om -t status --detail命令确认，集群状态为Unavailable，多数DN节点状态为Down。

**观察到的现象**: OB-041

### 排查过程 [T+5m]

首先尝试通过cm_ctl工具查看集群详细状态，发现DN1和DN2进程已退出。登录到DN1所在服务器，检查数据库进程和日志。

**观察到的现象**: OB-056

**执行的命令**:

```sql
cm_ctl query -Cvid
```

```sql
ssh node1 "ps aux | grep gaussdb"
```

```sql
ssh node1 "tail -100 /gaussdb/data/dn1/pg_log/postgresql-2024-*.log"
```

**关键发现**: DN1和DN2的gaussdb进程不存在。DN1的数据库日志最后几行显示大量 'could not write to file "pg_log/postgresql-2024-xx-xx_xxxxxx.log": No space left on device' 错误，随后进程终止。

**考虑的假设**: C3-RC-01, C3-RC-03, C3-RC-05
**排除的假设**: C3-RC-01: 检查WAL归档状态和pg_xlog目录大小，未发现异常积压。, C3-RC-03: 检查主要业务表大小，近期无异常增长。

### 根因确认 [T+15m]

检查服务器磁盘空间使用情况，发现数据库数据目录所在分区使用率为100%。进一步分析占用空间最大的目录。

**确认根因**: C3-RC-05
**证据**: 执行 `du -sh /gaussdb/data/dn1/*` 发现 pg_log 目录大小超过 200GB。检查日志配置 `gsql -p 25308 -c 'show log_directory; show log_rotation_age; show log_truncate_on_rotation;'`，发现 log_rotation_age 设置为 0（禁用按时间滚动），且 log_truncate_on_rotation 为 off。结合日志文件命名，确认是同一个日志文件无限增长，直至写满磁盘。

### 修复措施

清理磁盘空间，调整日志配置，恢复集群。

**修复操作**:

- 1. 临时清理：在DN1和DN2服务器上，备份并删除过大的历史日志文件（如 `mv /gaussdb/data/dn1/pg_log/postgresql-2024-*.log /tmp/`）。
- 2. 启动进程：使用 `cm_ctl start -n node1 -D /gaussdb/data/dn1` 和 `cm_ctl start -n node2 -D /gaussdb/data/dn2` 分别启动DN进程。
- 3. 验证集群：使用 `cm_ctl query -Cvid` 确认集群状态恢复为 Normal。
- 4. 配置修正：通过 gsql 连接数据库，执行 `ALTER SYSTEM SET log_rotation_age = '1d'; ALTER SYSTEM SET log_truncate_on_rotation = on;` 并重启生效，配置日志按天滚动并覆盖。
- 5. 设置监控：增加对 pg_log 目录大小的监控告警。
