---
title: 银行卡订阅风控与拒付处理
description: 首购认证和续费授权、预争议 PDR、Visa CE 3.0 举证、退款对账和 VAMP 监控
status: reviewing
baseline: Visa Core Rules 2026-10-24
last_verified: 2026-12-08
source: Visa、EMVCo、Verifi、Ethoca、Antom 和 PCI SSC 官方资料
author: guide 原创补充
category: 支付订阅
tag:
  - 支付风控
  - 拒付
  - CE 3.0
date: 2026-12-08
---

本篇讨论商户通过支付服务商（PSP）或收单机构接入的线上银行卡订阅。一笔续费已经扣款成功，持卡人仍可能因为盗用、认不出账单或取消后被扣款而向发卡行提出异议。先根据争议原因和当前阶段判断，可以采取补充交易信息、退款或提交证据等不同动作。

Apple／Google 商店内购的退款和撤销由商店处理。开发者依据商店通知与查单结果调整交易记录和权益。下文的预争议与银行卡组举证由相应收单链路处理。 [Apple 通知类型](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype) · [Google Play 实时开发者通知](https://developer.android.com/google/play/billing/rtdn-reference)

## 一笔订阅扣款会遇到哪些风控环节

```mermaid
flowchart TD
  A["首购：风控评估与持卡人认证"] --> B["续费：按授权扣款，记录账单和履约"]
  B --> C["持卡人向发卡行提出交易异议"]
  C --> D["渠道有预争议入口：展示订单或按规则退款"]
  D --> E["在拒付前解决"]
  D --> F["争议升级为正式拒付"]
  C --> F
  F --> G["按原因码接受或举证，核对资金与权益"]
```

| 常见情况 | 首先核对 | 处理方向 |
|---|---|---|
| 盗卡、试卡或账户被盗 | 设备、账户、付款尝试频率、认证结果 | 限速、提高验证强度或拦截。交易已经发生时按渠道处置 |
| 持卡人认不出账单 | 账单描述符、收据、商品和服务期 | 给持卡人展示订单详情，必要时按预争议流程处理 |
| 持卡人申报交易未经授权 | 对应卡组、原因码、历史交易和匹配字段 | Visa 线上欺诈 10.4 符合条件时可用 CE 3.0 |
| 已取消仍续扣、重复扣款、服务未交付 | 取消生效时间、账单和交易流水、履约记录 | 修复扣款或履约，按对应原因码退款或举证 |

争议可能先走预争议入口，也可能直接进入正式拒付。进入拒付后，渠道可能先扣回争议款并收取费用，商户需要在应答截止时间前选择接受或举证。 [Visa 争议处理](https://www.visa.com/en-us/support/business/dispute-resolution) · [Stripe 争议生命周期](https://docs.stripe.com/disputes/how-disputes-work)

## 首购与续费怎样降低风险

| 环节 | 可以做什么 | 应留下哪些事实 |
|---|---|---|
| 首购或绑卡 | 用账户、设备、地区、金额和尝试频率评估风险。按地区及渠道规则使用 3DS，发卡行可无感认证或发起挑战 | 下单信息、认证结果、支付服务商交易标识、风控决策 |
| 建立代扣授权 | 首购通常是持卡人发起交易（CIT）。建立离线续费授权时，明确价格或计价规则、扣费频率和取消方式 | 用户同意记录、条款版本、支付凭证引用及渠道要求的原交易关联标识 |
| 到期续费 | 有效授权下由商户发起交易（MIT）。按账期生成唯一账单，发送适用的续费提醒。结果未知时先查原尝试，明确失败后按渠道返回的重试建议处理 | 本期账单、扣款尝试及结果、续费通知、取消生效时间 |
| 付款成功后 | 提供可识别的账单描述、收据和易找的取消入口。把订单和每期权益关联起来 | 实付金额与币种、套餐、服务起止日、权益发放或撤销记录 |

3DS 处理持卡人认证，发卡行授权处理本次支付是否获批。涉及责任转移时，按当笔交易的认证结果、交易类型和卡组规则确认。续费需要用户参与补认证时，引导用户回到支付流程完成。 [EMVCo 3DS 挑战流程](https://www.emvco.com/dynamic/emv-3-d-secure-whitepaper-v2/challenge-flow/business-overview/) · [Stripe 3DS 认证](https://docs.stripe.com/payments/3d-secure/authentication-flow) · [Stripe 离线扣款授权](https://docs.stripe.com/payments/setup-intents)

## PDR 预争议处理

本文用 **PDR** 指预争议处理（Pre-Dispute Resolution）。接入时以 PSP 或收单机构实际开通的产品为准，核对覆盖范围、匹配字段、应答时限和资金处理方式。

| 产品或能力 | 收到异议后怎么处理 | 资金动作 |
|---|---|---|
| Visa／Verifi Order Insight | 向发卡行提供订单和服务详情。符合 CE 3.0 时可用匹配的历史交易证明持卡人参与 | 以解释交易或提供证据为主 |
| Visa／Verifi RDR | 按商户预先设置的规则自动解决符合条件的 Visa 预争议 | 由渠道处理款项退回，商户用渠道资金结果核销 |
| Verifi CDRN | 接收预争议，在渠道规定时限内核对原单、由商户发起退款并回报 | 退款结果由商户与渠道对账 |
| Mastercard Ethoca Alerts | 接收发卡行传来的欺诈或争议信号，核对履约、退款及处理结果 | 视个案停止未完成履约或发起退款，并回报结果 |

发卡行欺诈上报（例如 Visa TC40）也可能以预警形式到达。收到上报时单独记录欺诈信号和正式争议状态，退款成功后继续核对欺诈上报与预争议处理结果。 [Visa 预争议产品](https://www.visa.com/en-us/products/visa-dispute-resolution-network) · [Verifi RDR 与 CDRN](https://www.verifi.com/resolve-disputes.html) · [Ethoca Alerts](https://www.ethoca.com/ethoca-alerts) · [Antom 拒付预警配置](https://docs.antom.com/ac/merchant_service/dispute) · [Stripe 欺诈预警说明](https://docs.stripe.com/disputes/how-disputes-work#early-fraud-warnings)

处理一条预警时，先验签并按渠道事件 ID 去重，再用渠道交易号、收单参考号（ARN）等定位**原扣款流水**。同一笔钱可能同时收到预警、客服退款请求或正式拒付。处理前查询渠道已退金额和在途状态，按原交易串行决定资金动作，退款请求带幂等键。开通 RDR 自动处置后，按渠道约定确定退款的执行方。在途退款先挂起其他退款请求。收到 RDR 已处理的结果时，核销这笔资金变动。收到退款超时或状态未知时，先查单再决定是否重试。

## Visa CE 3.0 怎样举证

**Compelling Evidence 3.0** 是 Visa 面向 **10.4 非面对面交易欺诈争议**的举证规则。它利用持卡人过去的合格交易证明本次交易与既有购买行为一致。预争议阶段可经 Order Insight 返回数据，正式拒付后可按收单机构流程在预仲裁阶段提交。Visa 13.2 已取消的周期扣款应按该原因码提供取消与扣费时序等证据。 [Visa 规则 10.4 和 13.2](https://usa.visa.com/content/dam/VCOM/download/about-visa/visa-rules-public.pdf#page=705) · [Verifi CE 3.0 提交流程](https://verifi.review.visa.com/in-the-news/compelling-evidence-3-0-ce3-0-in-the-pre-dispute-and-pre-arbitration-environments.html)

1. **找两笔合格历史交易。** 由渠道核对同一张 Visa 卡或关联支付凭证、历史交易是否有发卡行欺诈记录，以及是否满足时间窗。历史交易应早于争议单。通常还须在争议提交前超过 120 个日历日，且距争议处理日不超过 365 个日历日。原始贷记交易（OCT）有最短时间例外。
2. **核对至少两类字段。** 从账户或登录 ID、收货地址、设备 ID／指纹、公开 IP 中找两类一致的值，至少一类是设备或 IP。设备 ID 和设备指纹算同一类。数字订阅可以用「登录 ID + 设备指纹」，并按渠道要求提供三笔交易的商品或服务描述。
3. **确认收单能使用哪些历史单。** 2026 年 10 月 24 日起，Visa 的相关条款允许符合条件的历史交易来自一个或多个商户。正式拒付后的预仲裁由收单方提交自己受理并处理的交易资料。适用范围与资格由收单渠道确认。第 11.8.5.3 节的跨商户条款对智利有例外。

规则依据为 Visa 2026 年 10 月公开版第 11.8.5.3 与 11.8.5.6 节。 [无效争议条件](https://usa.visa.com/content/dam/VCOM/download/about-visa/visa-rules-public.pdf#page=709) · [预仲裁材料要求](https://usa.visa.com/content/dam/VCOM/download/about-visa/visa-rules-public.pdf#page=714)

**例子。** 一笔视频月订阅收到 Visa 10.4。争议发生在扣费一周后。按争议提交及处理当天回看，210 天前和 150 天前各有一笔同卡交易，均未被发卡行报告为欺诈。两笔历史交易与争议单的登录 ID、设备指纹一致，且商户能提供每笔的套餐和服务期。这组记录可交给收单方核验 CE 3.0 资格。最近 60 天的一笔续费可以帮助解释账单，时间窗内仍需有两笔合格历史交易。

## 从争议到资金和权益对账

以原扣款流水为关联点，把风控事件接到业务单和受影响的权益。 [表结构与流水关系](./data-model.md)

| 事实 | 关键字段 |
|---|---|
| 支付及授权 | 原订单号、渠道交易号、ARN、商户号、金额币种、CIT／MIT、原授权关联、发生时间 |
| 预警及争议 | 渠道、事件和案件 ID、原因码、处理截止时间、渠道最终结果 |
| 证据快照 | 交易时的登录 ID、设备或 IP、商品与服务期、用户同意记录、取消与履约时间 |
| 资金及权益 | 实际退款或拒付流水、金额、最终确认时间、影响的账期与权益记录 |

证据中的设备、IP 和账号信息按收单要求采集，限制查看和导出权限，并按适用的保留期限清理。支付凭证优先引用 PSP 令牌。按 PCI DSS 要求在授权后清除 CVV 等卡校验码，包括日志和证据附件中的副本。 [PCI SSC 卡校验码要求](https://www.pcisecuritystandards.org/faqs/are-merchants-allowed-to-request-card-verification-codes-values-from-cardholders/)

退款和拒付资金事实确认后，用受影响的账期重算权益。在途退款、正式拒付和后续返款应各有流水可追踪。比如历史月费被退款时，如果当前账期仍有独立有效的权益来源，用户仍可按当前权益访问。 [生命周期与事务一致性](./lifecycle-consistency.md)

## 用哪些指标判断效果

| 指标 | 一个可复核的口径 |
|---|---|
| 风控拦截率 | 实际被规则拦截的去重尝试数 ÷ 进入风控的去重尝试数。配合人工抽检估计误拦 |
| 授权成功率 | 批准的银行卡授权请求数 ÷ 送往发卡行的授权请求数。首购与续费分别看 |
| 续费成功率 | 观察窗口内最终扣款成功的到期账单数 ÷ 同一批到期应扣账单数。重试归回原账单 |
| 预争议解决率 | 同一批可处理且已到观察截止的案件中，在预争议阶段已解决的案件占比。并列记录退款金额和无需退款的解决量 |
| 商户拒付率 | 一种运营口径是当期新建拒付数 ÷ 当期成功清算笔数。固定时间窗、商户号、网络和分子去重规则 |
| VAMP 比率 | Visa 对适用非面对面交易按「欺诈报告 TC40 笔数 + 争议 TC15 笔数」÷「清算交易 TC05 笔数」计算，排除项以渠道报表为准 |

Visa 的 VAMP 口径可排除通过预争议方案解决的争议，以及符合 CE 3.0 的 TC40 欺诈报告，实际排除受数据提取时点影响。比对报表时先对齐月份和商户号，再按渠道分开查看退款额、欺诈上报、正式拒付及费用。 [Visa VAMP 监控口径](https://corporate.visa.com/content/dam/VCOM/corporate/visa-perspectives/security-and-trust/documents/visa-acquirer-monitoring-program-fact-sheet-2025.pdf)
