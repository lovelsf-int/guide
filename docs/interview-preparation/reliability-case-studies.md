---
title: 大厂压测与容灾案例：Google、阿里巴巴、AWS、Netflix
description: 公开工程案例、适用边界和 Java 后端可复用的做法
category: 面试准备
tag:
  - 大厂实践
  - 高可用
  - 容量规划
---

这篇把**公开事实、工程推论和迁移建议**分开。厂商公开数字不是你的线上数据；也不能用同一个 QPS 比搜索、下单和扣款。

相关阅读：[压测手册](./load-testing-handbook.md) · [指标速查](./reliability-metrics-glossary.md) · [容灾手册](./disaster-recovery-playbook.md) · [演练题与观测示例](./performance-reliability-lab.md)

## 1. Alibaba 双 11：生产级全链路压测

**公开做法：** 阿里巴巴公开回顾提到，2014 年已把支付宝和物流纳入端到端压测体系；用流量染色辨认测试请求，写入影子表等隔离位置，防止污染业务数据。后续公开材料还强调分阶段验证、日志隔离和快速熔断。2020 年阿里云发布的 **58.3 万订单/秒** 是活动峰值，不能解读为持续支付 TPS，也不能拿它倒推试验阈值。[全链路压测回顾](https://www.alibabacloud.com/blog/unveiling-the-secrets-behind-alibabas-full-scale-stress-testing-for-double-11_595531) · [工程做法](https://www.alibabacloud.com/blog/constructing-a-comprehensive-stress-testing-system-for-double-11_598014) · [峰值披露](https://www.alibabacloud.com/en/press-room/magic-behind-the-worlds-largest-online-shopping-festival)

**怎么迁移：** 网关只接收可信压测身份，染色沿 HTTP/RPC、异步消息、定时任务和重试透传。对 MySQL、Redis、Kafka、搜索索引、数仓、通知和资金通道逐项写明隔离策略。标识丢失、路由未知或专用凭据不匹配时拒绝执行写请求，而不是回落到生产。只建影子表，挡不住真实扣费、短信、邮件、发货和风控副作用。数据隔离也不等于计算资源隔离；共享 DB、Kafka 或网卡仍要限速与监控。

**能问出水平的追问：** 一个异步 worker 消费到测试订单，但没看到染色标记，你的系统是默认写生产，还是拒绝并告警？怎样用账本证明确实没污染？

## 2. Google Search / SRE：失容压测和保护有效工作

**公开做法：** Google SRE 记载，搜索系统会在过载时缩小搜索范围或停止部分功能，并对超过标称容量的场景进行测试。其容量规划示例包含 N+2 思路：剩余容量必须能在故障与维护重叠时承接目标负载。书中也要求观察负载撤掉后系统能否恢复，不只看峰值。[Google SRE 服务实践](https://sre.google/sre-book/service-best-practices/) · [级联故障章节](https://sre.google/sre-book/addressing-cascading-failures/)

**怎么迁移：** 支付不可降级金额、验签和幂等，可以优先保证下单、回调持久接收和确定性查询；暂停报表、推荐与低优历史补偿，入口及各依赖有分级限流。压测分三轮：有全部容量、少一个故障域、流量撤回后的恢复。画 offered load 与 goodput 两条线，再叠加拒绝率和 P99。保护有效时，过量请求被便宜地挡住，而不是让已接受流量一同崩溃。

## 3. Google SRE：用错误预算管发布，用 DiRT 验证响应

**公开做法：** Google SRE 的示例错误预算策略在此前四周超预算时暂停普通发布，紧急和安全修复有例外。DiRT（Disaster Recovery Testing）构造受控故障，团队按真实事故响应并复盘；桌面角色演练 Wheel of Misfortune 成本更低，也适合先做。[错误预算策略](https://sre.google/workbook/error-budget-policy/) · [DiRT 和事故响应](https://sre.google/workbook/incident-response/)

**怎么迁移：** 为支付接单、回调持久化、履约时效分别定义 SLO。预算快速消耗触发值班和止损，耗尽触发发布决策。演练不要只考机器能否重启，还要考切换授权、对账职责、备用通信、备云权限和可用手册。先桌面推演，再预发故障演练，最后才考虑有审批和护栏的小范围生产演练。

## 4. 阿里云单元化与 Google Spanner：两种一致性取舍

- **阿里云公开架构：** 单元化按业务维度分流；核心数据按归属单元读写，全局强一致数据由中心单元处理，共享数据可在中心写、由其他单元读。这不是任意节点都写同一条记录。[阿里云应用多活设计](https://www.alibabacloud.com/help/en/well-architected/application-disaster-tolerance)
- **Google 公开资料：** Spanner 用一致复制和 TrueTime 支撑外部一致性。跨地域配置的写延迟、故障下法定人数和分区行为要按部署验证；不要把数据库事务承诺套用到第三方扣款与发货。[Google 原论文](https://research.google.com/archive/spanner-osdi2012.pdf) · [Spanner 读写路径](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes)

**怎么选：** 钱账场景若能按用户、商户或订单划定主写归属，优先设计同实体单写、独立的唯一性约束和可演练的任期交接。同时识别全局订单号、渠道交易认领、共享路由等跨单元对象。若业务确需跨站原子提交，再讨论共识数据库、写延迟、仲裁和故障域，不先默认两家云的 MySQL 就能解决冲突。

## 5. Amazon：重试、负载丢弃与队列回补

**公开做法：** Amazon Builders' Library 描述了分层重试放大、带随机抖动的退避、过载时尽早拒绝，以及通过反压、优先级和可控处理速率防止积压变得不可清空。[超时与重试](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) · [负载丢弃](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) · [积压治理](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)

**怎么迁移：** 把重试集中在一个明确的责任层，对瞬时异常限次、抖动和限速；业务拒绝不重试，未知扣款优先查询。恢复时新业务和历史补偿分别限额，先照顾即将超时或钱已扣未发货的订单。少看一个“队列总条数”，多看最老年龄、处理速率、重试放大及积压下降斜率。

## 6. Netflix Chaos Kong：故障域切走才算验证

**公开做法：** Netflix 公开介绍了模拟整个 AWS Region 不可用的 Chaos Kong 演练，并描述该能力在一次地区故障时帮助减少影响。这是历史案例，不是今天的可用性承诺。[Netflix 工程博客](https://netflixtechblog.com/chaos-engineering-upgraded-878d341f15fa)

**怎么迁移：** 无状态流量能切走还不够。支付演练要同时验证切换后剩余容量、写入隔离、渠道可达、重复消息和回切。不能确认副作用的交易保留 UNKNOWN、走查询/对账；不要学“关机房”这个表象而跳过控制面、止损和数据验证。

## 面试时怎么引用

> 公开案例说明【机制】可行，但我们的故障域是【自己的场景】。我先选成本最低、能达到【可验证目标】的方案；用【负载模型和故障注入】测【用户影响、资金不变量和恢复水位】。没做过的部分说成方案，不冒充实测。
