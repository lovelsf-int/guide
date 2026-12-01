---
title: 后端关键指标与缩写速查
description: QPS、TPS、P99、SLI、SLO、SLA、RTO、RPO 等指标的定义、计算和面试误区
category: 面试准备
tag:
  - 可观测性
  - 系统设计
---

**报一个指标，要同时说清对象、分母、统计窗口、取样点和单位。** “系统 99.9% 可用”要追问：哪个链路？按请求还是按分钟？正常拒付和超时怎么计？

相关阅读：[压测实战手册](./load-testing-handbook.md) · [容灾方案与演练手册](./disaster-recovery-playbook.md) · [大厂实践案例](./reliability-case-studies.md) · [演练题与观测示例](./performance-reliability-lab.md)

## 流量、延迟、错误与饱和

| 缩写 / 指标 | 全称或定义 | 怎么用／常见误区 |
| --- | --- | --- |
| QPS / RPS | Queries / Requests Per Second，每秒查询数／请求数 | 写清是面向用户、网关、单接口还是数据库。重试会增大尝试次数，不代表用户变多 |
| TPS | Transactions Per Second，每秒事务数 | 明确是 DB 提交、成功订单，还是端到端成功履约；不能直接拿它替代 QPS |
| VU / 并发 | Virtual User，虚拟用户；并发是同时在途的工作 | 活跃用户、VU、线程数、连接数都不是在途请求数 |
| DAU / MAU | Daily / Monthly Active Users，日／月活跃用户 | 用户规模指标，需用流量曲线和行为次数换算峰值 |
| RT / E2E | Response Time，响应时间；End-to-End，端到端 | 区分客户端、网关、服务端及业务完成耗时；分别统计成功、失败与超时 |
| P50/P95/P99/P99.9 | 第 50／95／99／99.9 百分位 | P99=300 ms 表示约 99% 样本不超过该值；它不是最大值，也不能把机器的 P99 做算术平均 |
| Error rate | 技术失败数 / 合格请求数 | 写清超时、拒绝、HTTP 200 内业务失败、正常拒付是否计入；分母包含失败尝试 |
| Saturation | 资源逼近容量上限的程度 | 看 CPU throttling、线程池队列、连接等待、磁盘 I/O 等，不只看 CPU 使用率 |
| Goodput | 单位时间真正完成的有效工作 | 去重后已确认履约的订单/秒；重试、空成功、异步受理不计为业务完成 |
| Lag / age | 积压数量／最老待处理项年龄 | Kafka 需看分区与组；Lag 的条数不能代替积压时间，热点分区不能被平均掩盖 |
| TTFB | Time To First Byte，首字节时间 | 不是完整响应时间；慢传输、大返回包和业务异步完成要另看 |
| GC / STW | Garbage Collection，垃圾回收；Stop-The-World，暂停应用线程 | 联看 GC 暂停分位、分配速率、堆回收后水位和业务尾延迟；GC 次数多不一定故障 |
| CPU / IOPS | Central Processing Unit，中央处理器；Input/Output Operations Per Second，每秒 I/O 操作数 | 对照实际限额和等待时间；IOPS 不等于 MB/s |
| APM / Trace | Application Performance Monitoring；分布式调用追踪 | 从慢请求定位依赖或排队，关注采样偏差；Trace ID 不做监控标签 |

同一边界、同一稳定窗口可用 Little 定律估算平均在途数：`L = λ × W`。例如 800 请求/秒 × 平均 0.125 秒 ≈ 100 个平均在途请求。不能用 P99 替代均值，也不能把 100 直接设为连接池大小。

多实例聚合经典 Prometheus histogram：先按 `le` 与需要保留的服务维度汇总桶速率，再算 `histogram_quantile`；桶需兼容，结果受桶宽与样本量影响。不要平均实例分位数。关键阈值附近应有合适的桶，且同时看样本量与超时数量。

## 服务目标和故障恢复

| 缩写 / 概念 | 英文与中文 | 实际口径 |
| --- | --- | --- |
| SLI | Service Level Indicator，服务水平指标 | 例：30 天内，300 ms 内正确完成的合格请求 / 全部合格请求 |
| SLO | Service Level Objective，服务水平目标 | 例：上述 30 天 SLI 至少 99.9%，写清窗口、范围和排除项 |
| SLA | Service Level Agreement，服务水平协议 | 对外协议，通常含适用条件与违约补偿；不等于内部 SLO |
| Error budget / burn rate | 错误预算／消耗速率 | SLO 99.9% 允许 0.1% 坏事件；100 万合格请求对应 1,000 次。某窗口坏事件率 1%，消耗速率为 10 倍 |
| HA / DR | High Availability，高可用；Disaster Recovery，灾难恢复 | HA 降低常见故障影响；DR 处理站点灾难等更大故障域，不要混为一谈 |
| RTO | Recovery Time Objective，恢复时间目标 | 故障后允许多久恢复到约定服务水平；分“恢复接单”和“履约补齐” |
| RPO | Recovery Point Objective，恢复点目标 | 可容忍丢失多久的已提交数据；按订单、幂等记录、配置等声明边界 |
| MTTD / MTTR | Mean Time To Detect，平均发现时长；Mean Time To Recover / Repair 等 | MTTR 有多种用法，先约定起止；平均值不是单次演练目标 |
| MTBF | Mean Time Between Failures，平均故障间隔 | 常用于可修复系统，明确故障定义、测量对象和统计周期 |
| AZ / Region | Availability Zone，可用区；地域 | 多 AZ 不等于跨 Region；检查网络、权限、控制面、密钥等是否仍共用单点 |
| PITR / CDC | Point-in-Time Recovery，时间点恢复；Change Data Capture，变更数据捕获 | PITR 用于回到指定时间点；CDC 用于复制变更，不替代独立备份 |
| GTID / DLQ | Global Transaction Identifier，全局事务标识；Dead-Letter Queue，死信队列 | GTID 检查复制位点与事务集合；DLQ 仍需处理责任、告警和可重放方案 |
| TTL / GSLB / KMS | Time To Live，存活时间；Global Server Load Balancing，全局负载均衡；Key Management Service，密钥管理服务 | DNS TTL 不是切流保证；跨区域还要验证旧密钥解密、权限和轮换 |

**RTO/RPO 例子：** 10:00 入口失效，10:07 备站恢复到约定的接单目标，实测恢复耗时 7 分钟。若订单库最后确认完整、连续的提交水位是 09:59:40，复制缺口时间窗约 20 秒；不能据此宣称确实丢了 20 秒所有订单，也不能把对账补齐后无缺单说成切换瞬间 RPO 为零。

**面试回答模板：** 我们用【业务事件/对象】定义【指标】，在【采集点和窗口】按【分母与排除项】统计；目标是【阈值】，峰值实际是【测得值】，失效时通过【监控或账本核验】判断，未测过的不写成保证。

## 业务和数据链路补充

| 指标 / 缩写 | 含义 | 建议同时报告 |
| --- | --- | --- |
| Payment success rate | 成功支付 / 符合口径的唯一支付尝试 | 按渠道、国家、首购与续费拆；拒付和技术错误另列，重试不能重复记成功 |
| Approval rate | 渠道批准 / 提交到授权环节的尝试 | 与 checkout 转化率分开，标明渠道返回口径及授权后是否完成扣款 |
| Fulfillment SLI | 用户是否在约定时限内收到正确权益 | 以已确认应履约的订单为分母，统计延迟、未发、重发和差异金额 |
| UNKNOWN age | 外部操作结果不明的持续时间 | 按来源、重试和超时阈值看最老年龄；超时不等于失败 |
| TPS vs goodput | DB 事务吞吐 vs 有效业务完成 | 用唯一业务键去重，分开看 accepted、completed、reconciled |
| RED / USE | Rate、Errors、Duration；Utilization、Saturation、Errors | RED 看服务请求，USE 看资源；不要把 CPU 利用率当全系统饱和度 |
| HPA / CPU throttling | Horizontal Pod Autoscaler；容器 CPU 限额节流 | 看扩容反应、启动时间、容器 throttling 与长尾 |
| Event time / watermark | 事件发生时间／流水处理水位 | 水位代表已覆盖到哪，不等于最新收到一条就是之前无缺口 |
| MBCO / RTA | Minimum Business Continuity Objective，最低业务连续性目标；实际恢复耗时可写 Recovery Time Actual | 描述备站最低能力，例如仅支付接单和查询。RTA 等非通用缩写先写全称与起止 |

**一页看板的顺序：** 顶层 SLO/燃烧速率 → 各路由请求和有效完成 → P50/P99/超时 → CPU、池等待、队列分区/年龄 → 业务对账与欠账。先识别影响面，再往依赖和实例下钻。

## 参考资料

- [Google SRE：监控分布式系统](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE：SLO 与告警](https://sre.google/workbook/alerting-on-slos/)
- [Prometheus：直方图与摘要](https://prometheus.io/docs/practices/histograms/)
- [AWS：可用性和恢复目标](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-availability-and-recovery-objectives.html)
