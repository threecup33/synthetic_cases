# shared_buffers配置过高引发OS cache耗尽导致磁盘I/O风暴

## 案例元信息

| 字段 | 值 |
|------|-----|
| 案例 ID | `C2-RC-01_EP-DIO_L3` |
| 生成模式 | direct |
| 根因 | C2-RC-01 — shared_buffers配置过高挤占OS cache |
| 表象入口 | OB-028 — 磁盘I/O等待率高（await持续高） |
| 入口组 | EP-DIO |
| 复杂度等级 | L2 (score=7) |
| 链路深度 | 4 |
| 涉及 OB 数 | 5 |
| 误导假设数 | 1 |
| 根因汇聚数 | 1 |

## 环境信息

- 集群类型: 主备
- 节点数: 2
- 数据库版本: openGauss 5.0.0
- 关键配置:
  - `shared_buffers` = `64GB`
  - `work_mem` = `64MB`
  - `max_connections` = `1000`

## 因果图

### 节点

| ID | 类型 | canonical_name | 角色 |
|-----|------|---------------|------|
| C2-RC-01 | RC | shared_buffers配置过高挤占OS cache | root_cause |
| OB-023 | OB | 共享内存使用率接近上限 | intermediate |
| OB-020 | OB | OS swap使用率持续上升 | intermediate |
| OB-004 | OB | 查询响应时间异常升高 | intermediate |
| OB-001 | OB | 全表扫描（Seq Scan） | intermediate |
| OB-028 | OB | 磁盘I/O等待率高（await持续高） | surface |

### 因果边

- **C2-RC-01** → **OB-023**: shared_buffers参数设置为物理内存的80%（64GB），导致数据库进程启动时即申请并锁定大量内存，共享内存段使用率接近系统上限，留给操作系统文件缓存（OS cache）的内存严重不足。
- **OB-023** → **OB-020**: 由于OS cache内存被严重挤占，当数据库需要读取不在shared_buffers中的数据页时，操作系统无法利用缓存加速，频繁触发缺页中断，物理内存压力剧增，导致内核开始将不活跃的内存页交换（swap）到磁盘，swap使用率持续上升。
- **OB-020** → **OB-004**: 内存页频繁交换导致I/O路径变长，数据库进程在等待内存页换入时被阻塞，查询的整体响应时间显著升高。
- **OB-004** → **OB-001**: 响应时间升高引发业务监控告警，DBA介入分析慢查询，通过dbe_perf.statement_history发现大量查询的执行计划从索引扫描退化为全表扫描，因为优化器估算的I/O成本因缓存缺失而变得异常高。
- **OB-001** → **OB-028**: 大量并发查询进行全表扫描，产生巨大的物理I/O需求。由于OS cache几乎失效，所有数据页都需要从磁盘读取，导致磁盘队列深度激增，I/O等待时间（await）持续处于高位，磁盘利用率达到100%。

## 误导假设

### 假设 1: C2-RC-02 — work_mem过大致并发内存消耗

- 支持该假设的 OB: OB-004, OB-028
- 排除证据: 通过gsql连接数据库，查询`pg_stat_activity`视图，未发现大量进行排序或哈希操作的会话。进一步查询`dbe_perf.session_memory`和`dbe_perf.session_memory_detail`，统计当前所有会话的work_mem使用总量，发现其远低于系统总内存。同时，检查`postgresql.conf`，`work_mem`参数设置为默认的64MB，并非异常高值。因此排除work_mem配置问题。

## 诊断过程

### 告警触发 [T+0m]

监控平台触发磁盘I/O延迟告警，显示主库数据盘await指标持续超过200ms，利用率100%。同时，业务侧反馈多个核心应用查询响应缓慢。

**观察到的现象**: OB-028

### 排查过程 [T+10m]

DBA登录主库节点，首先检查操作系统资源。使用`iostat -x 1`确认磁盘await指标异常高。使用`free -h`和`vmstat 1`发现可用内存极低，swap分区使用率在缓慢增长。初步怀疑是内存不足导致缓存失效，引发I/O瓶颈。

**观察到的现象**: OB-020, OB-001, OB-004

**执行的命令**:

```sql
iostat -x 1
```

```sql
free -h
```

```sql
vmstat 1
```

```sql
gsql -d postgres -c "SELECT * FROM dbe_perf.session_memory;"
```

```sql
gsql -d postgres -c "SELECT query, query_plan FROM dbe_perf.statement_history WHERE start_time > now() - interval '30 minutes' ORDER BY duration DESC LIMIT 10;"
```

**关键发现**: 1. 系统总内存80G，可用内存仅剩几百MB，swap已使用5GB且持续增长。2. 慢查询历史显示大量全表扫描。3. 会话内存监控显示work_mem总使用量不高。

**考虑的假设**: C2-RC-02, C2-RC-01
**排除的假设**: C2-RC-02 (通过检查会话内存使用和work_mem配置排除)

### 根因确认 [T+25m]

排除work_mem问题后，聚焦于shared_buffers配置。检查数据库内存分配，并与系统总内存对比。

**确认根因**: C2-RC-01
**证据**: 执行命令 `gsql -d postgres -c 'SHOW shared_buffers;'` 显示 shared_buffers = 64GB。系统物理内存总大小为80GB。计算得出，64GB / 80GB = 80%，此配置比例过高。同时，通过 `ipcs -m` 查看共享内存段，确认数据库占用的共享内存大小与配置相符。结合之前观察到的OS cache几乎为零（`free -h`中buff/cache列值异常低），确认根因为shared_buffers配置过高，侵占了操作系统文件缓存所需的内存，导致所有未缓存在shared_buffers中的数据访问都必须进行物理磁盘I/O，在业务高峰并发全表扫描时引发I/O风暴。

### 修复措施

动态调整shared_buffers参数，并规划低峰期重启生效。

**修复操作**:

- 1. 评估业务内存需求，将shared_buffers从64GB调整为32GB（约占物理内存40%）。
- 2. 使用 `gs_guc reload -D /gaussdb/data/dn1 -c "shared_buffers=32GB"` 动态调整（部分版本支持，否则需重启）。
- 3. 在预定的维护窗口重启GaussDB主库实例，使新配置完全生效。
- 4. 重启后监控显示OS cache恢复正常，磁盘await指标回落至正常水平（<20ms），业务查询响应时间恢复。
