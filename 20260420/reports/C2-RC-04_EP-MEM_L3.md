# GaussDB主库进程内存泄漏触发OOM导致服务中断

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-04_EP-MEM_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-04 — 进程动态内存持续增长未释放 |
| 表象入口 | OB-019 — OOM Killer触发 |
| 入口组 | EP-MEM |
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
  - `shared_buffers` = `16GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-04 | RC | 进程动态内存持续增长未释放 | root_cause |
| OB-022 | OB | 进程other内存使用率高 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-005 | OB | 语句长时间running无进展 | intermediate |
| OB-019 | OB | OOM Killer触发 | surface |

### 因果边

- **C2-RC-04** → **OB-022**: GaussDB主库进程（gaussdb）内部存在内存泄漏或动态内存管理缺陷，导致其私有内存（非shared_buffers）持续增长，无法被正常释放或回收，表现为进程的‘other’内存占用不断攀升。
- **OB-022** → **OB-020**: 进程私有内存持续增长，逐渐耗尽物理内存。操作系统为了维持系统运行，开始将部分内存页交换（swap）到磁盘，导致swap使用率持续上升。
- **OB-020** → **OB-004**: 频繁的内存页交换（swap in/out）导致磁盘I/O等待增加，系统整体响应变慢。数据库查询需要访问的数据页可能被换出，访问时产生严重的I/O延迟，导致查询响应时间异常升高。
- **OB-004** → **OB-005**: 由于内存严重不足和频繁的I/O等待，正在执行的SQL语句处理速度极慢，长时间处于‘active’状态但几乎没有进展，表现为语句长时间running。
- **OB-005** → **OB-019**: 随着泄漏进程内存占用达到物理内存极限，且swap空间也即将耗尽，操作系统内核的OOM Killer被触发，选择并杀死占用内存最高的进程（通常是gaussdb进程本身），以释放内存保护系统。

## 误导假设

### 假设 1: C2-RC-01 — shared_buffers配置过高挤占OS cache

- 支持该假设的 OB: OB-020, OB-004
- 排除证据: 通过 gsql 连接数据库，查询 `SHOW shared_buffers;` 显示配置为 16GB。检查系统总内存为 64GB，shared_buffers 占比约25%，属于合理范围。进一步使用 `top` 命令观察，发现 gaussdb 进程的 RES（常驻内存）远大于 SHR（共享内存），且 RES 持续线性增长，而 SHR 保持稳定。这表明内存增长主要来自进程私有部分，而非 shared_buffers 配置过高导致的操作系统缓存被挤压。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发告警：主机内存使用率超过95%，swap使用率超过80%，随后收到‘数据库主节点连接失败’的告警。登录服务器发现 GaussDB 主库进程已消失，/var/log/messages 显示内核 OOM Killer 在几分钟前杀死了 gaussdb 进程。

**观察到的现象**: OB-019

### 排查过程 [T+10m]

手动启动主库进程后，首先检查近期是否有配置变更或大量数据导入。查看监控历史趋势，发现内存使用率在事发前数小时内呈稳定线性增长，直至触发OOM。初步怀疑是静态内存配置不当或存在内存泄漏。

**观察到的现象**: OB-019, OB-020

**执行的命令**:

```sql
gsql -d postgres -c "SHOW shared_buffers; SHOW work_mem;"
```

```sql
free -h
```

```sql
grep -i 'killed process' /var/log/messages
```

**关键发现**: shared_buffers=16GB，work_mem=64MB。系统总内存64G，shared_buffers配置合理。messages日志确认gaussdb进程被OOM Killer杀死。监控图显示内存增长曲线平滑，非突发性。

**考虑的假设**: C2-RC-01, C2-RC-04
**排除的假设**: C2-RC-01：通过对比进程RES与SHR内存，以及shared_buffers配置占比，排除此假设。

### 根因确认 [T+45m]

为了定位内存增长点，在业务低峰期重启主库，并开启详细内存监控。使用gsql定期查询`dbe_perf.session_memory`和`dbe_perf.session_memory_detail`视图，同时使用`top`和`ps`命令监控进程内存。发现即使在没有活跃复杂查询的情况下，gaussdb进程的RES内存仍在以约100MB/小时的速度稳定增长，且增长部分主要归类于‘process_other’上下文。结合`dbe_perf.session_memory`未发现异常会话内存占用，判断问题出在数据库后端进程自身的动态内存管理上，可能由特定内核模块（如逻辑解码、自定义函数内存上下文管理）的缺陷引起。

**确认根因**: C2-RC-04
**证据**: 1. 进程内存监控图显示 gaussdb 进程 RES 内存呈单调线性增长，与业务负载波动无关。2. 查询 `SELECT * FROM dbe_perf.session_memory ORDER BY totalsize DESC LIMIT 10;` 显示所有会话内存总和远小于进程总增长内存。3. 使用 `ps aux --sort=-rss | head -5` 持续观察，确认内存增长是 gaussdb 主进程自身行为，而非子进程或会话导致。这符合‘进程动态内存持续增长未释放’的特征。

### 修复措施

由于是疑似代码级内存泄漏，短期解决方案是设置定时重启以释放累积的内存。长期需要升级修复版本。

**修复操作**:

- 1. 编写监控脚本，当 gaussdb 进程内存（RES）增长达到物理内存的70%时，在业务低峰期自动执行 `gs_ctl restart -D /gaussdb/data` 进行优雅重启。
- 2. 联系华为技术支持，提供监控数据及时间点，确认是否为已知内存泄漏Bug，并申请对应的补丁或升级到已修复的版本（如 GaussDB 6.1）。
- 3. 临时增加备库的巡检频率，确保在主库意外重启时备库状态健康，可快速接管。
