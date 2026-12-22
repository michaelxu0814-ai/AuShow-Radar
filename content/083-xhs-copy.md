# 083 — 票转出去了，钱被划回去（转票防骗指南）

**选题类型**：转票防骗指南（周二轮换位）
**信源条目**：不依赖 `data/events.json`——本篇只讲**模式与官方口径**，全篇**零处**引用任何
单场演出的日期／场馆／票价／平台／主办方，因此不消耗 verified 池。

**与 25 篇前作的差异（避免同选题重复）**：
前 25 篇（003／007／012／013／017／019／024／026／031／033／039／044／046／051／052／
056／057／062／063／068／069／070／075／079／081）不管切哪个角度，**损失发生的时刻都在
"钱付出去"那一侧**：对方诚不诚实、页面真不真、票能不能转、价格合不合法、钱走哪条通道、
账号安不安全、对方要什么、是不是那一张、来路干不干净、谁能替你验。

本篇第一次写**钱已经到账之后还能被划回去**：票你交出去了，钱确确实实进了账，这笔转票
看起来圆满结束——几周后款项被反转。主角是**收钱的那一方**。

- **与 013 的边界（最接近的一篇）**：013 也是卖家视角，但三个套路（冒用 PayID 商家账户、
  多付要你退差额、不看货就买要你替转钱）全部发生在**钱到账之前**，判据是"这笔还没成的
  交易奇不奇怪"。本篇的前提是**钱真的到了、票也真的交了**，骗局在那之后才收口。
- **与 052 的边界**：052 写付款通道决定**买家**能不能把钱追回来，chargeback 是买家的护盾；
  本篇写同一个机制反过来**对着卖家**用——同一个词，攻守易位。052 用的是 PayPal 买家侧
  页面（help364／help1165）与 moneysmart／ABA／Scamwatch，本篇三个信源前 25 篇**零使用**。
- **与 012／024 的边界**：012／024 的主角是被骗走钱、要去追回的人；本篇的主角是**账上多
  了一笔钱、却不知道这笔钱还不算自己的**人，动作方向完全相反。

**红线自查**：全篇不点名任何具体个人、账号、卖家或二级转售平台。提到的机构只有 PayPal
与 NAB 的**公开官方说明页**，均为正面指路性质。**PayPal 本身没有问题**，文案统一写"到账
不等于这笔钱已经是你的"，不写成"PayPal 不安全"。NAB 的天数与费用是**银行给商户
（merchant）的口径**，文案与卡片均注明"银行给商户的 chargeback 指南"，不套用到私人卖家
身上。全篇不含任何演出的日期／场馆／票价断言。

**主动设限**：不写任何被骗金额统计、成功率、发生概率。不承诺"走官方通道就 100% 不会
出事"，只写官方规则本身。不写"官方转售演出后才结款"这类对照（今日未重新核实，宁可不写）。

## 标题（10字）

票转出去了，钱被划回去

## 正文（发帖文案，无外链）

转票这件事，大家都在盯"对方是不是骗子"。但还有一种结局很少有人讲：票你交出去了，钱也
确确实实到账了，你以为这笔交易圆满结束——几周之后，钱被划走了。

PayPal 官方自己把话说得很直白：卖家保护，是用来防"claims、chargebacks、reversals"让你
丢钱的。也就是说，**钱到账之后被拿回去，是这个系统里本来就存在的一种结局**，不是意外。

而且这层保护比想象中窄。官方写明只适用两类投诉：经 Resolution Centre 提的"没收到货"，
和"未授权付款"。买家绕过平台、用借记卡或信用卡付的钱、直接向自己的发卡行报告问题——
这一类就躺在官方的"不覆盖"清单里。2024 年 2 月 20 日之后更明确：买家经发卡行 chargeback
成功导致的"没收到货"反转，卖家保护不再适用。

最难受的是举证。官方要求实体商品"寄到交易详情页上的那个地址"并提供有效的寄送或送达
证明；无形商品则要"满足整合要求"。一张私下转的票，这两样你一样都交不出来。最后拍板的
也不是平台：官方写着发卡行的决定适用于这次反转，判卖家输，款项就退回买家，卖家还可能
被加收一笔 chargeback 费。

时间也不站在你这边。按银行给商户的 chargeback 指南，持卡人向银行提争议的窗口是**按月
算**的（Visa、Mastercard 列 120 天，eftpos 列 210 天）。等争议找上门，演出早就散场了。

所以收款那一刻不是终点。想要这份"转票收款自查卡"的，评论区扣 1，私信发你，顺便帮你盯
着后面的开票提醒～

#澳洲演唱会 #转票防骗 #澳洲华人 #留学生避坑

## 卡片文案结构（4张，票根美学）

**P1 封面**（防骗类不使用任何演出海报）
- kicker: 防骗指南 · 收款篇
- 大字标题: 票转出去了 / 钱被划回去
- 副标题: 前二十五篇都在问票 — 这篇问那笔钱是不是真的你的
- 说明: PayPal 官方：卖家保护，是用来防"claims、chargebacks、reversals"让你丢钱的——钱到账之后被拿回去，是本来就存在的一种结局。
- 底部条: 只讲模式 不点名 — 依 PayPal／NAB 官方说明页

**P2 官方原文（ledger 4条）**
1. 到账不等于你的钱 — PayPal 官方：卖家保护用来防"claims、chargebacks 和 reversals"造成的损失
2. 只保两类投诉 — 官方列明只适用两类：经 Resolution Centre 提的"没收到货"、"未授权付款"
3. 发卡行那条路不保 — "不覆盖"清单里逐条写着：买家直接向发卡行提的"没收到货"
4. 2024-02-20 起更明确 — 官方：买家经发卡行 chargeback 成功导致的反转，卖家保护不再适用
- 底部条: PayPal 澳洲官方帮助页原文

**P3 这笔钱为什么追不回（ledger 3条）**
1. 转票交不出"寄送证明" — 官方要求实体商品寄到交易详情页上的地址并提供有效寄送／送达证明；无形商品要"满足整合要求"。私下转的票，两样都交不出
2. 拍板的不是平台 — 官方：发卡行的决定适用于这次反转；判卖家输，款项退回买家，卖家还可能被收一笔 chargeback 费
3. 窗口按月算，不是按天 — 银行给商户的 chargeback 指南里，持卡人向银行提争议的窗口：Visa、Mastercard 列 120 天，eftpos 列 210 天
- 收尾: 到账只是"钱先放在这儿"，不是这笔交易已经结清。
- 底部条: 天数与费用为银行对商户口径 — 私人卖家请以自己账户的条款为准

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 收款那一刻 / 不是终点
- 正文: 评论区扣 1，私信发你这份"转票收款自查卡"，还有后续开票提醒。
- 底部条: VOL. 083 — 简介里有完整演出日历

## 事实核查表

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | PayPal 卖家保护是用来防"claims、chargebacks、reversals"造成的损失 | GREEN | PayPal AU 帮助页 help156，2026-12-22 scrape 成功，原文 "Our Seller Protection helps guard against losing money to claims, chargebacks, and reversals." https://www.paypal.com/au/cshelp/article/what-is-paypal-seller-protection-help156 |
| 2 | 卖家保护只适用两类投诉：经 Resolution Centre 提的 Item not received、Unauthorised payment | GREEN | 同上 help156，原文 "Our Seller Protection applies to 2 types of complaints: Item not received issues filed through PayPal's Resolution Centre. Unauthorised payment issues." https://www.paypal.com/au/cshelp/article/what-is-paypal-seller-protection-help156 |
| 3 | 实体商品需寄到交易详情页上的地址，并提供有效的寄送或送达证明 | GREEN | 同上 help156，原文 "Ship the item to the address on the Transaction Details page."／"Provide us with valid proof of shipment or delivery." https://www.paypal.com/au/cshelp/article/what-is-paypal-seller-protection-help156 |
| 4 | 无形商品需"满足整合要求"（meet integration requirements） | GREEN | 同上 help156，原文 "For intangible goods: Meet integration requirements." https://www.paypal.com/au/cshelp/article/what-is-paypal-seller-protection-help156 |
| 5 | 买家直接向发卡行提的"没收到货"不在卖家保护覆盖范围内 | GREEN | 同上 help156 不覆盖清单，原文 "Item Not Received claims filed by a buyer directly with their card issuer." https://www.paypal.com/au/cshelp/article/what-is-paypal-seller-protection-help156 |
| 6 | 2024-02-20 之后，买家经发卡行 chargeback 成功导致的"Item Not Received"反转不再适用卖家保护 | GREEN | PayPal AU 帮助页 help1102，2026-12-22 scrape 成功，原文 "After 20 February 2024, Seller Protection will no longer apply to 'Item Not Received' claims from buyers in relation to transactions that are reversed because of a successful card issuer chargeback by a buyer." https://www.paypal.com/au/cshelp/article/does-seller-protection-include-item-not-received-chargebacks-from-buyers-help1102 |
| 7 | "发卡行 chargeback"指买家用借记卡／信用卡付款并直接向发卡行报告问题 | GREEN | 同上 help1102，原文 "A card issuer chargeback is where a buyer funds their payment using a debit or credit card and reports an issue directly to their card issuer." https://www.paypal.com/au/cshelp/article/does-seller-protection-include-item-not-received-chargebacks-from-buyers-help1102 |
| 8 | 发卡行的决定适用于该次反转；判卖家输则款项退回买家 | GREEN | 同上 help1102，原文 "The card issuers' decision will apply to the reversal. Where the issuer finds against a seller, the funds will be reversed to the buyer." https://www.paypal.com/au/cshelp/article/does-seller-protection-include-item-not-received-chargebacks-from-buyers-help1102 |
| 9 | 发卡行判给买家时，卖家可能被收一笔 chargeback 费 | GREEN | 同上 help1102，原文 "In cases where the card issuer decides the chargeback in the buyer's favour, sellers may be subject to a chargeback fee." https://www.paypal.com/au/cshelp/article/does-seller-protection-include-item-not-received-chargebacks-from-buyers-help1102 |
| 10 | chargeback 是持卡人通过其银行发起、按卡组织规则走的时间敏感流程 | GREEN | NAB 商户 chargeback 指南，2026-12-22 scrape 成功，原文 "A chargeback is a dispute initiated by a Cardholder through their bank to recover funds relating to a card transaction. It is a Scheme rules based and time-sensitive process…" https://www.nab.com.au/business/payments-and-merchants/merchant-support-centre/merchant-chargebacks |
| 11 | 裁定对持卡人有利时，该笔交易会从收款方账户划回 | GREEN | 同上 NAB，原文 "If the chargeback is resolved in favour of the Cardholder, the transaction will be debited ('charged back') to their account. This will result in the loss of the full sale proceeds of the transaction…" https://www.nab.com.au/business/payments-and-merchants/merchant-support-centre/merchant-chargebacks |
| 12 | Visa 与 Mastercard 的持卡人争议发起窗口列为 120 天（按 reason code 可能不同） | GREEN | 同上 NAB，原文 Mastercard／Visa 两段均为 "Cardholders have up to 120 days from the transaction date to raise a dispute with their bank (timeframes may vary depending on … reason code)."；卡片与正文已注明此为**银行对商户口径** https://www.nab.com.au/business/payments-and-merchants/merchant-support-centre/merchant-chargebacks |
| 13 | eftpos 的持卡人争议发起窗口列为 210 天 | GREEN | 同上 NAB，原文 "Cardholders have up to 210 days from the transaction date to raise a dispute with their bank."；同样注明为银行对商户口径 https://www.nab.com.au/business/payments-and-merchants/merchant-support-centre/merchant-chargebacks |

**剔除项（未写入文案）**：
- 🔴 NAB 的 "$25 chargeback fee" 具体金额——该数字是 NAB 对**其商户**的收费标准，套到私人
  转票卖家身上属于适用范围错误，整个数字剔除，卡片只写"可能被收一笔 chargeback 费"（此句
  依 PayPal help1102 的 "may be subject to a chargeback fee"）。
- 🔴 "商户未在时限内回应即判给持卡人"——同属商户流程细节，私人卖家并无"商户回应窗口"
  这一环，不写。
- 🔴 "官方转售平台要等演出结束后才给卖家结款"——013 曾引用，今日未重新核实，不写。

FACT-AUDIT-STATUS: RED=0 CHECKED=13 SOURCES-CITED=13

## 渲染状态

- 模板：复制 `cards/081/index.html`（与 `cards/001/index.html` 同一套 `data-theme="aushow"`
  主题色 token 与 Editorial Magazine × E-ink CSS；081 是防骗类最近一次成功渲染的版式，
  四张 `poster xhs` 均无演出配图，正合本篇"零引用演出字段"的要求），只替换
  `<section class="poster xhs" id="xhs-01"…04">` 区块内的文案，颜色／字体／`.ledger`／
  `issue-strip` 组件样式一律未动。
- 输出：`cards/083/output/` 由 `automation/render_card.py` 生成（本次会话按规程**不做渲染、
  不调用任何截图工具**）。
