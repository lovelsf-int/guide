---
title: 支付中台数据库冷热归档操作手册
category: 面试准备
tag:
  - MySQL
  - 数据归档
  - 支付架构
---

# 支付中台数据库冷热归档操作手册

配套：[Cell 单元化与动态分库分表](./payment-cell-sharding.md)。本文为设计及 SOP 模板，未验证生产表结构，不可直接执行示例 SQL 删除生产数据。

## 1. 数据分层与保留

| 层级 | 建议周期 | 存储 | 用途 |
| --- | --- | --- | --- |
| Hot | 0～180 天 | 交易 MySQL | 实时交易 |
| Warm | 180 天～2 年 | 历史 MySQL | 查询、迟到退款和拒付 |
| Cold | 2 年以上 | 加密对象存储 / Parquet | 审计与恢复 |

期限为示例，须由财务、法务、安全和 PSP 规则确认；法律保留优先。活跃订阅不按年龄归档。不得保存禁止留存的敏感认证数据；归档也需访问控制、加密、审计与删除策略。数仓不是交易恢复的唯一依据。

| 表 | 热保留建议 | 条件 |
| --- | --- | --- |
| order / attempt / transaction | 180 天 | 聚合满足归档资格 |
| refund / chargeback | 按生命周期 | 无未决事项 |
| subscription | 生命周期 | 已终止且满足保留规则 |
| callback / schedule | 30～90 天 | 已处理、无补偿 |
| status log / reconciliation | 90～180 天 | 审计、对账要求满足 |
| outbox | 7～30 天 | 已可靠投递、重放窗口满足 |
| idempotency / route index | 按重试与交易定位期限 | 不允许重复扣款或失去定位 |

## 2. 归档资格

订单年龄超过阈值、交易状态稳定、无未完成退款或拒付、对账完成、无未执行补偿或 Outbox、无法律保留。成功支付仍可能收到迟到事件，Warm 应支持受控交易写入或可靠恢复。归档时迁移完整交易聚合，不按各表独立时间条件删除关联记录。

```mermaid
flowchart TD
  A[候选扫描] --> B{满足生命周期条件}
  B -->|否| C[跳过]
  B -->|是| D[复制聚合]
  D --> E[校验]
  E --> F[源端写入屏障]
  F --> G[最终同步和校验]
  G --> H[切换存储路由]
  H --> I[观察期]
  I --> J[审批后分批清理]
```

## 3. 元数据与路由

archive_task 保存 task_id、cell_id、shard_id、cutoff、cursor_time、cursor_id、status、scanned/copied/verified/deleted_count、retry_count、error、操作者与时间。archive_manifest 保存批次订单 ID、聚合版本、校验摘要、目标位置和清理状态。payment_storage_index 保存 order_id、tenant_id、cell_id、shard_id、storage_tier、location、archive_version。

订单逻辑 Cell 不变，存储层级可变。查询直接定位 HOT/WARM/COLD，不依赖逐库碰运气。索引更新采用 CAS 版本控制，旧路由必须被写入屏障拒绝。Cold 查询通过受控历史服务；需要交易写入时先恢复到可写层。

## 4. 上线前检查

- DBA 确认备份及 PITR 恢复演练、Binlog 保留、目标容量、复制延迟、索引及执行计划。
- 支付负责人确认退款、拒付、对账、补偿、订阅及回调归档资格。
- 安全与财务确认数据保留和访问策略。
- 先在非生产环境演练复制、并发退款、切换、失败恢复、删除；生产首批仅小范围灰度。
- 确认源端所有写入路径均受 fencing 约束，目标端接管前禁止业务写入。

## 5. 操作步骤

| 阶段 | 操作 | 验收 |
| --- | --- | --- |
| SCANNING | 固定 cutoff，按索引游标扫描 | 候选资格与范围正确 |
| COPYING | 幂等复制完整聚合，记录版本 | 关联记录完整 |
| VERIFYING | 比较行数、主键、分段摘要、金额、状态 | 按币种核对，差异为零 |
| FENCING | 锁定聚合写入归属，排空事务 | 旧写入无法提交 |
| CUTOVER | 同步最终变化，复核资格，CAS 切换路由 | 唯一可写归属 |
| OBSERVING | 保留源副本 7～14 天（示例） | 查询、退款、回调正常 |
| PURGING | 审批后按已验证 manifest 删除 | 无漏删或误删 |
| COMPLETED | 保存审计与容量报告 | 可追溯 |

切换前失败保持 Hot 权威，重试复制；切换后失败不得直接恢复旧路由，须暂停目标写入、同步目标增量、校验后再切换。删除后恢复依赖已验证归档及备份，必须演练。

## 6. SQL 与限速示例

建议索引 (archive_eligible_at, id)。首次游标从最小值开始，固定 UTC cutoff，避免深 OFFSET。

```sql
SELECT id, order_id, version, archive_eligible_at
FROM payment_order_00
WHERE archive_eligible_at <= :cutoff
  AND (archive_eligible_at > :last_time
       OR (archive_eligible_at = :last_time AND id > :last_id))
ORDER BY archive_eligible_at, id
LIMIT 1000;
```

扫描游标仅用于发现候选；归档资格变化的订单通过后续周期重新扫描。复制采用唯一键与版本保护，禁止旧快照覆盖新版本。清理仅使用已验证 manifest 的主键集合，在源端本地事务再次确认归档版本及不可写状态，按依赖顺序删除子表与主表；不使用单纯时间范围 DELETE。批次提交后更新任务进度，重试必须幂等。

初始参数：每批 500～1000 行，每实例 1～2 个归档 worker，间隔 100～500ms，按实时负载调整。CPU 持续超过 70%（示例）、P99 超 SLO、复制延迟超阈值、锁等待增长、磁盘不足时暂停；金额或摘要不一致立即停止对应任务并报警。实时支付优先。

## 7. 迟到退款与并发控制

COPYING/VERIFYING 阶段 Hot 仍权威，退款导致聚合版本变化时重新复制或取消归档。CUTOVER 阶段可靠持久化回调并重试，不能丢弃。Warm 接管后退款在 Warm 执行，保留原支付尝试、渠道及幂等键。Cold 先恢复到可写层再执行。归档不能导致重复调用 PSP。

## 8. 磁盘回收

InnoDB DELETE 通常只释放可复用页，不立即归还操作系统空间。Hash 表分批清理后可复用；独立表空间 DROP TABLE 或 DROP PARTITION 通常可回收文件空间，但必须证明整表或分区无未归档记录。OPTIMIZE TABLE 可能重建表并需要额外磁盘、IO 和元数据锁，禁止高峰期批量执行。MySQL 原生分区要求分区键出现在所有唯一键中，不能盲目应用到核心交易表。

## 9. 容量验收

日订单 1000 万、2KB/行（含索引），90 天主表约 1.8 TB，180 天约 3.6 TB，365 天约 7.3 TB，730 天约 14.6 TB。仅主表，不含关联表、副本、备份。若 5 Cell、10 主库、320 表，180 天平均每表 562.5 万行、11.25 GB。归档吞吐长期必须覆盖到期新增量，并预留积压追赶能力。

## 10. 故障演练与验收记录

演练复制中断、重复任务、并发退款、旧路由写入、目标故障、CDC 落后、校验失败、清理中断、冷数据恢复。记录任务 ID、范围、源/目标行数、金额摘要、最终位点、路由版本、审批人、异常及恢复结果。归档前后对比 P99、IOPS、复制延迟、表空间可复用量和恢复时间。

参考：[MySQL 8.4 Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)。
