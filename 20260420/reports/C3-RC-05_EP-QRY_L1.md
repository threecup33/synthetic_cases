# 日志文件无限增长导致磁盘满，引发查询性能严重退化

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C3-RC-05_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | C3-RC-05 — 日志文件无限增长 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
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
  - `log_directory` = `pg_log`
  - `log_filename` = `postgresql-%Y-%m-%d_%H%M%S.log`
  - `log_rotation_age` = `1d`
  - `log_rotation_size` = `10MB`
  - `data_directory` = `/data/openGauss/data`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C3-RC-05 | RC | 日志文件无限增长 | root_cause |
| OB-024 | OB | 磁盘使用率超过阈值 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **C3-RC-05** → **OB-024**: 数据库日志文件（pg_log）因配置不当（log_filename未包含时间戳，log_rotation_age=0）而未被轮转清理，持续写入导致日志文件无限增长，最终占满数据盘空间。
- **OB-024** → **OB-004**: 数据盘（/data）使用率达到100%，数据库进程无法为查询操作分配新的临时文件或扩展数据文件，所有需要磁盘I/O的查询操作（如排序、Hash、写入）均因等待磁盘空间而阻塞，导致查询响应时间急剧升高。

## 诊断过程

### 告警触发 [T+0m]

上午业务高峰时段，DBA收到应用团队反馈，多个核心业务查询响应时间从平时的毫秒级骤升至数十秒甚至超时。监控平台显示数据库主节点（Primary）的查询平均响应时间曲线出现陡峭上升。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先登录主节点，使用gsql连接数据库，检查当前活跃会话和资源使用情况。发现大量会话状态为‘active’，但执行时间很长。初步怀疑是锁竞争或资源瓶颈。

**观察到的现象**: OB-005, OB-018

**执行的命令**:

```sql
gsql -d postgres -c "SELECT pid, query_start, state, query FROM dbe_perf.session WHERE state='active' ORDER BY query_start LIMIT 10;"
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.wait_events WHERE wait_status='waiting' LIMIT 10;"
```

**关键发现**: wait_events视图显示大量会话在等待‘DataFileExtend’和‘BufFileWrite’事件，这通常与磁盘I/O或空间不足有关。

**考虑的假设**: B2-RC-02, C4-RC-01
**排除的假设**: 检, 查, 系, 统, 级, I, /, O, 监, 控, （, i, o, s, t, a, t, ）, ，, 发, 现, 磁, 盘, u, t, i, l, i, z, a, t, i, o, n, 并, 不, 高, ，, 但, 磁, 盘, 使, 用, 率, （, d, f,  , -, h, ）, 显, 示, 数, 据, 盘, （, /, d, a, t, a, ）, 使, 用, 率, 已, 达, 1, 0, 0, %, 。, 排, 除, 了, 单, 纯, 的, I, /, O, 性, 能, 问, 题, （, C, 4, -, R, C, -, 0, 1, ）, 和, 存, 储, 子, 系, 统, 被, 挤, 占, （, B, 2, -, R, C, -, 0, 2, ）, ，, 将, 焦, 点, 转, 向, 磁, 盘, 空, 间, 不, 足, 。

### 根因确认 [T+15m]

确认磁盘满后，DBA需要定位是哪个目录或文件占用了大量空间。快速检查数据库相关目录大小，发现pg_log目录异常巨大。进一步检查日志配置和文件。

**执行的命令**:

```sql
du -sh /data/openGauss/data/pg_log
```

```sql
ls -lh /data/openGauss/data/pg_log | head -5
```

```sql
gsql -d postgres -c "SHOW log_filename; SHOW log_rotation_age; SHOW log_rotation_size;"
```

```sql
tail -n 5 /data/openGauss/data/pg_log/postgresql.log
```

**确认根因**: C3-RC-05
**证据**: 1. `du`命令显示pg_log目录占用超过200GB。2. `ls`命令显示只有一个巨大的postgresql.log文件（约200GB），没有按时间分割的日志文件。3. SQL查询显示log_rotation_age参数被错误设置为0（禁用基于时间的轮转），且log_filename配置中未包含时间戳变量（如%Y-%m-%d），导致日志始终写入同一个文件。4. 日志文件末尾内容显示为最近的日志，证明文件仍在被写入。综合判断，根因为日志轮转配置错误导致日志文件无限增长（C3-RC-05），最终占满磁盘（OB-024），引发查询性能问题（OB-004）。

### 修复措施

紧急清理磁盘空间以恢复业务，然后修正配置防止问题复发。

**修复操作**:

- 紧急操作：使用`truncate`命令清空巨大的日志文件（`truncate -s 0 /data/openGauss/data/pg_log/postgresql.log`），快速释放磁盘空间。操作后监控显示磁盘使用率下降，查询响应时间迅速恢复正常。
- 配置修正：通过gsql动态修改并持久化日志相关GUC参数：`ALTER SYSTEM SET log_filename='postgresql-%Y-%m-%d_%H%M%S.log'; ALTER SYSTEM SET log_rotation_age='1d'; ALTER SYSTEM SET log_rotation_size='10MB';`。然后重启数据库实例使配置生效（`gs_ctl restart -D /data/openGauss/data`）。
- 预防措施：将日志目录磁盘使用率纳入监控告警，并定期巡检数据库参数配置。
