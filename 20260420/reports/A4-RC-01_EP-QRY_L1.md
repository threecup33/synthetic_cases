# 分布式集群CN节点OOM崩溃导致查询响应时间飙升

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `A4-RC-01_EP-QRY_L1` |
| 生成模式 | direct |
| 根因 | A4-RC-01 — CN进程OOM崩溃 |
| 表象入口 | OB-004 — 查询响应时间异常升高 |
| 入口组 | EP-QRY |
| 复杂度等级 | L2 (score=3) |
| 链路深度 | 2 |
| 涉及 OB 数 | 2 |
| 误导假设数 | 0 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 分布式
- 节点数: 5
- 数据库版本: GaussDB 6.0
- 关键配置:
  - `max_process_memory` = `32GB`
  - `shared_buffers` = `8GB`
  - `work_mem` = `128MB`
  - `thread_pool_workers` = `128`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| A4-RC-01 | RC | CN进程OOM崩溃 | root_cause |
| OB-019 | OB | OOM Killer触发 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | surface |

### 因果边

- **A4-RC-01** → **OB-019**: CN进程因内存泄漏或并发大查询消耗内存超过节点物理内存上限，触发Linux内核OOM Killer机制，强制终止进程以释放内存。
- **OB-019** → **OB-004**: CN进程被OOM Killer杀死后，客户端连接中断，新的查询请求需要等待CN进程重启并重新建立连接，导致查询响应时间异常升高或连接超时。

## 诊断过程

### 告警触发 [T+0m]

业务应用监控告警显示，多个关键业务查询响应时间从平均100ms飙升至10秒以上，大量请求超时。应用日志显示连接GaussDB集群的CN节点时出现超时错误。

**观察到的现象**: OB-004

### 排查过程 [T+5m]

DBA首先尝试通过gsql连接集群CN节点，发现连接缓慢但最终成功。检查集群状态，发现一个CN节点状态异常。

**执行的命令**:

```sql
cm_ctl query -Cv
```

```sql
gsql -d postgres -p 25308 -c "SELECT node_name, node_type, node_state FROM pgxc_node;"
```

```sql
gsql -d postgres -p 25308 -c "SELECT count(*) FROM dbe_perf.session_stat;"
```

**关键发现**: cm_ctl查询显示集群中一个CN节点（cn_5002）状态为'Down'。pgxc_node视图确认该CN节点状态为'down'。当前连接数正常，但活跃查询数较少。

**考虑的假设**: A4-RC-03, A4-RC-04
**排除的假设**: A4-RC-03 (CN与DN连接中断): 检查其他正常CN节点与DN连接正常，且故障CN节点的DN连接日志无异常中断记录。, A4-RC-04 (CN配置参数错误): 故障CN节点配置文件与正常节点对比一致，且之前运行正常，排除配置变更导致。

### 根因确认 [T+15m]

登录故障CN节点所在服务器，检查操作系统日志和数据库日志，寻找CN进程异常退出的原因。

**确认根因**: A4-RC-01
**证据**: 1. 检查/var/log/messages，发现关键日志条目：'kernel: gaussdb invoked oom-killer: gfp_mask=0x201da, order=0, oom_score_adj=0'，后跟'killed process'信息，进程ID对应gaussdb的CN进程。
2. 检查数据库日志pg_log/postgresql-*.log，发现CN进程在OOM日志时间点附近异常终止，无正常关闭记录。
3. 结合故障前监控，该CN节点内存使用率在崩溃前持续接近100%，且存在大量并发复杂查询（涉及大表hash join），推测work_mem配置或查询计划导致单会话内存消耗过大，并发时触发OOM。

### 修复措施

重启CN进程并优化内存配置及查询。

**修复操作**:

- 使用cm_ctl start -n cn_5002 命令重启故障CN节点。
- 监控CN节点内存使用情况，确认重启后服务恢复正常。
- 临时调低CN节点的work_mem参数（从128MB降至64MB），限制单查询内存使用。
- 分析导致高内存消耗的TOP SQL，建议业务方增加索引或分批处理数据。
- 规划对CN节点进行内存扩容或增加CN节点数量以分散负载。
