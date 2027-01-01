# 090 — 2027 第一场演出，周二就有（单场演出安利）

**选题类型**：单场演出安利（周五轮换位，2027-01-01 生成）
**信源条目**：`data/events.json` → Rolling Donkey 中文喜剧开放麦(悉尼,每周二)（verified=true）

**选题决策**：未安利池仍为空，本轮**可用条目仍只有 1 条**。8 条 `verified=true`（全部
`added=2026-07-03`，近六个月零增量）逐条判：周杰伦墨尔本(10-17)/悉尼(11-21)、袁娅维两场
(08-20/08-22)、AKMU 两场(09-18/09-20)——6 条演出日全部已过（`status` 仍挂 `on_sale` 属字段
失真），写"安利"= 让读者去买一场已经结束的演出，触碰本号头号红线；候场喜剧 Loadingzone
自 09-14 挂 EXCEPTIONS OPEN，12-31 复核确认主办方页上的两场（The Capitol 墨 02-14 /
Wesley Conference Centre 悉 02-19 已售罄）**不是** JSON 那条「Club Voltaire 常驻开放麦」，
按红线既不能当该 verified 条目写、也不能当新演出写，整条仍不可写。**唯一可用仍是
Rolling Donkey**（`date=null` 的周期性条目，无过期风险，且 12-31 复核已确认复活在售）。
这是该条目**第九次换角度重讲**（此前 006/022/032/042/054/073/077/080）。

> 注：12-24／12-25／12-31 三次停做/顶替记录的背景是"可用条目 0–1 条"。本栏目（单场演出
> 安利）只需要 1 条干净条目即可成立，今日该条目经实时复核为在售（见核查表第 8/10/11 条），
> 故**本篇正常产出，不属于顶替稿，轮换表未改动**。「本周开票汇总」所需的 ≥2 条仍未满足，
> 与本篇无关。

**角度**：「2027 的第一场现场，就在新年后的第一个周二」。前八篇的角度是 006（为什么去：
梗不用翻译）、022（台上会发生什么：开放麦≠专场）、032（周更的确定性：每周都有）、042
（一个人也去得成）、054（带人去的那一场）、073（场子履历：主办方卡片三个数）、077（名字：
驴打滚）、080（怎么跟住：三个官方入口）——**没有一篇把它放在一个具体的时间节点上讲**。
今天是 2027-01-01（周五，元旦），读者当下的问题是"开年第一场看什么"，而官方票页今日挂出
的下一场正是**新年后的第一个周二**。本篇的落点不是"它每周都有"（032 的性质），而是"你今年
第一场现场可以是哪一场"这个**当下的选择**。

**与 032 的边界**：032 讲"每周二固定有"这个性质本身（所以不用抢、可以当固定节目）；本篇
讲的是**一个一次性的时间节点**（开年第一场），"每周二"在本篇里只是支撑"不用等"的依据之一，
不是主题。与 042/054 的边界：那两篇写"和谁去"，本篇不碰同行人设定，只写"什么时候去"。

**红线自查**：演出信息（名称/城市/场馆/每周二/时间/常驻周场/平台/状态/类别/厂牌名）逐字取自
`data/events.json` 的 `verified=true` 条目，并经官方 Eventbrite 售票页 + 主办方页 2027-01-01
当日 curl 实时复核（均 HTTP 200，非缓存）；`price=null` 故全文不出现任何票价数字（核查表
AMBER 行）；不引用任何其他条目的字段；**不印具体场次日历日期**，只写"新年后的第一个周二"
（沿 006–080 口径，见核查表第 10 条）；不写"每周二一定会有/不会停办"（见主动排除项）。

## 标题（14字）

2027第一场演出，周二就有

## 正文（发帖文案，无外链）

新年快乐🎉 2027 的第一个问题：今年第一场现场，看什么？

我们逐条核实过的条目里，今天（1 月 1 日）还能确认在售、而且新年后第一个周二就有场的，是悉尼这场——Rolling Donkey 中文喜剧开放麦，每周二 19:30，Chippo Hotel（Chippendale，悉尼），Eventbrite 订票，官方页面写的是常驻周场。

为什么它适合当开年第一场 👇

① **时间最近**：官方票页写的是每周二 19:30，新年后的第一个周二就有场，不用等。

② **地点省事**：Chippo Hotel，悉尼 Chippendale，中文喜剧开放麦——不是要专门飞一趟的那种大场。

③ **状态确定**：今天 1 月 1 日我又去官方票页复核了一遍，在售。票页是按场次挂的，想去哪周就在票页上选哪周。

票价以官方页面为准，"内部价""渠道价"一律别信。

评论区扣 1，私信发你订票页和后续演出提醒～ 澳华演出雷达帮你盯紧全澳华语演出，不再错过任何一场。

#悉尼脱口秀 #中文开放麦 #悉尼生活 #澳洲华人 #演出情报

## 卡片文案结构（4张，票根美学）

> 张数说明：4 张（封面 / 开年第一场 3 个条件 ledger / 票根 / CTA）。与 080 相比把"三个官方
> 入口"那张换成"开年第一场，3 个条件"——080 讲读者怎么跟住它，本篇讲它为什么适合当今年
> 第一场，不重复。P3 票根与 080/077/073/054/042/032 同组字段（同一条目、`date=null` 的
> 周期性场次），"票价"一栏维持 073 口径（"见官方页面，不写数字"）。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 演出情报 · 单场安利
- 大字标题: 2027 第一场 / 周二就有
- 副标题: Rolling Donkey 中文喜剧开放麦 · 悉尼
- 配图: 无（events.json 该条目 `image=null`，不外挂任何图）
- 说明: 每周二 19:30，Chippo Hotel，Eventbrite 订票。官方页面写的是常驻周场。
- 底部条: 每周二 · SYD — Eventbrite 售票中

**P2 开年第一场，3 个条件（ledger 3条）**
1. 时间最近 — 官方票页写每周二 19:30，新年后第一个周二就有场
2. 地点省事 — Chippo Hotel（悉尼 Chippendale），中文喜剧开放麦
3. 状态确定 — 2027-01-01 复核官方票页：在售
- 收尾: 开年第一场不用等大场，这周二就能去。
- 底部条: 字段逐条复核于 2027-01-01 官方票页 — 票价以官方页面为准

**P3 票根组件**
- 演出: Rolling Donkey 中文喜剧开放麦（悉尼）
- 大字: 周二 EVERY TUE ｜ 状态徽章: ON SALE 售票中
- 场馆: Chippo Hotel（Chippendale · 悉尼 Sydney）
- 时间: 19:30
- 票价: 见官方页面 / 副标「以官方页面为准」（不写任何数字）

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 今年第一场 / 别拖到三月
- 正文: 票价以官方页面为准，"内部价"一律别信。评论区扣 1，私信发你订票页和后续演出提醒。
- 底部条: Vol. 090 — 简介里有完整演出日历

## 事实核查表

本次事件字段来源为 `data/events.json` 的 `verified=true` 条目；外部复核全部来自两个一手页面，
均为 **2027-01-01 当日 curl 实时抓取（非缓存）**：
- **[A] 官方售票页**：`https://www.eventbrite.com/e/copy-of-rolling-donkey-tickets-1983189907399`
  （= JSON `ticket_url`，HTTP 301 → `https://www.eventbrite.com/e/rolling-donkey-tickets-1983189907399`，HTTP 200）
- **[B] 官方主办方页**：`https://www.eventbrite.com/o/rolling-donkey-114740412691`（HTTP 200）

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | 演出名「Rolling Donkey 中文喜剧开放麦(悉尼,每周二)」 | GREEN | `data/events.json` events[].title_zh（该条目 verified=true）；[A] `<title>`"Rolling Donkey 驴打滚每周二中文喜剧开放麦 Tickets, Multiple dates \| Eventbrite"。正文/卡片演出名取 JSON 写法，不采用"驴打滚"别名（077 已单独成篇） |
| 2 | 城市 悉尼 | GREEN | 同条目 events[].city="悉尼"；[A] venue.address `localizedMultiLineAddressDisplay` = ["87-91 Abercrombie Street","Chippendale, NSW 2008"] |
| 3 | 场馆 Chippo Hotel（Chippendale） | GREEN | 同条目 events[].venue="Chippo Hotel, 87-91 Abercrombie St, Chippendale"；[A] 页面正文原文"📍 地点：87-91 Abercrombie St （Chippo Hotel）"与英文段 "Location: 87-91 Abercrombie St (Chippo Hotel)"，venue.name="87-91 Abercrombie St" |
| 4 | 每周二 | GREEN | 同条目 events[].recurrence="每周二"；[A] 页面正文原文"🎤 时间：每周二 晚7:30"与 "Time: Every Tuesday, 7:30 PM"，`<title>` 亦含"每周二"；[B] 该场次 name="Rolling Donkey 驴打滚每周二中文喜剧开放麦" |
| 5 | 开演时间 19:30 | GREEN | 同条目 events[].time="19:30"；[A] 正文"晚7:30"/"7:30 PM"；[B] 该场次 `start_time="19:30:00"`、timezone="Australia/Sydney" |
| 6 | 常驻周场（票页按场次挂） | GREEN | 同条目 events[].notes="常驻周场;小红书/公众号/抖音同名账号"；[A] `<title>` 含 "Multiple dates"（全页 4 处）、`isSeries:true`、`seriesId:"1983189907399"` |
| 7 | 购票平台 Eventbrite | GREEN | 同条目 events[].ticket_platform="Eventbrite"；[A] 即其 Eventbrite 在售票务页，`ticketsBy:"Eventbrite"`。正文/卡片未放外链，仅写平台名 |
| 8 | 状态 on_sale（在售） | GREEN | 同条目 events[].status="on_sale"；[A] 今日 `salesStatus.salesStatus="on_sale"`（`salesEndedMessageData:null`）、`offersSchema[].availability="InStock"`、JSON-LD `offers[].availability` 同值 |
| 9 | 类别 开放麦 / 中文喜剧 | GREEN | 同条目 events[].category="开放麦"；[A] `<title>`/JSON-LD `name` 含"中文喜剧开放麦" |
| 10 | "新年后的第一个周二就有场" | GREEN | 同条目 events[].recurrence="每周二"；[A] 今日 `goodToKnow.highlights.nextAvailableSession="2027-01-05T19:30:00+11"`；[B] 今日唯一 upcoming 场次 `start_date="2027-01-05"`、`start_time="19:30:00"`、`is_cancelled:false`。2027-01-05 经 `python3 datetime` 校验为**周二**，且为 2027-01-01（周五）之后的第一个周二，与 `recurrence` 一致。**正文与卡片只写"新年后的第一个周二"，不印日历日期**——沿 006–080 既有口径（该条目 `date=null`，JSON 无具体场次日期字段） |
| 11 | 订票链接今日可访问（link_ok） | GREEN | 同条目 events[].link_ok=true；今日实测 [A] HTTP 301 → HTTP 200（非缓存）。未在正文/卡片放外链，仅用于内部核实 |
| 12 | 主办方页今日只挂 1 场，其后未挂新场次 | GREEN（仅记档，正文不据此断言） | [B] 今日 `upcomingEventsTotal:1`、`upcomingEventsFailed:false`、该场次 `additionalSessionsCount:0`；[A] 系列 JSON-LD `endDate="2027-01-05T21:00:00+11:00"`。**正因如此，全文不写"每周二一定会有/不会停办"，也不写"末班车/最后一场"**（12-25 曾据同类机器字段误判"已停办"，12-31 复核被推翻，见 EXCEPTIONS） |
| 13 | 厂牌名 Rolling Donkey 喜剧 | GREEN | 同条目 events[].artist="Rolling Donkey 喜剧"；[B] organizer 卡片 name="@Rolling Donkey喜剧   小红书/公众号/抖音"。只写 JSON 厂牌名，不复制页面 "@" 前缀与账号 ID |
| 14 | 票价：全文不出现任何数字 | **AMBER** | 同条目 events[].price=**null**，而 [A] 今日 `offersSchema` 为 AggregateOffer AUD `lowPrice="6.0"`/`highPrice="13.0"`——**字段漂移，已挂 EXCEPTIONS（12-03／12-31 两条）待用户更新 JSON**。按 072/073/077/080 口径：不写数字（红线禁止自行添 JSON 没有的字段值），只写"票价以官方页面为准" |

FACT-AUDIT-STATUS: RED=0 CHECKED=14 SOURCES-CITED=14

## 口径说明（非可核查断言，纯情绪价值 framing）

- "2027 的第一个问题：今年第一场现场，看什么？"——节日语境下的设问，不是对读者实际行程的陈述。
- "我们逐条核实过的条目里"——限定语，陈述的是**本号 `events.json` 中 `verified=true` 条目的
  复核结果**，不是"全澳只有这一场在售"的排他断言（全澳仍有大量本号未核实的演出）。
- "不是要专门飞一趟的那种大场"——对演出规模的相对描述（开放麦 vs 体育场大场），不含任何
  对其他具体演出的指涉，也不贬低任何场次。
- "别拖到三月"（P4 大字）——催促语气，不是对任何演出档期的断言。
- "不用等"——由第 4/10 条（每周二 + 下一场为新年后第一个周二）推出，不承诺此后每周都有。

## 主动排除项

- **不写票价数字**（第 14 条 AMBER：`price=null`，页面 AggregateOffer A$6–13 不在 JSON 字段里）
- **不印具体场次日历日期**（`date=null`；第 10 条已记 `nextAvailableSession=2027-01-05`，
  正文只写"新年后的第一个周二"）
- **不写"每周二一定会有／不会停办／最后一场／末班车"**——[B] 今日 `upcomingEventsTotal:1`、
  系列 `endDate=2027-01-05`，而 12-25 曾据同类机器字段误判"已停办"、12-31 即被推翻，该字段
  会滚动，据此做任何"会/不会继续"的断言都可能是事实错误
- **不写 `parking:"not_available"`**——该值是 [A] 的 parking **组件未配置**标记（页面可见文本
  里没有任何停车表述），不等于"场地没有停车位"，写出来即为错误推断；011/047 亦记该场馆无
  公开停车信息
- **不写退款条款与 14 岁以下需家长陪同**——011（Chippo Hotel 场馆攻略）已写透；且 [A] 今日
  可见文本为 "Refunds up to 7 days before event"，而机器字段 `refundPolicy.isRefundAllowed:false`
  与之相左，口径未一致前不碰（另记 EXCEPTIONS）
- 不复制页面 organizer 名字里的 "@" 前缀与微信联系 ID（社媒账号 ID）
- 不写"驴打滚"别名（077 已单独成篇）
- 不写同名账号（080 已单独成篇）
- 不写"唯一官方渠道／唯一在售"（JSON 只给 `ticket_platform=Eventbrite`，"唯一"属额外排他断言）
- 不写演员名单、笑点、时长、上座率（官方页无此信息，属编造）
- 不写页面自我宣传语"悉尼线下最火喜剧演出"（主办方营销表述，非可核查事实）
- 不外挂任何配图（该条目 `image=null`；账号已有两次海报张冠李戴事故）

## 渲染状态

- 模板: `cards/090/index.html`（复制自 `cards/080/index.html`——同一条目、同为 4 张
  "封面/ledger/票根/CTA" 结构、无配图，其 `<style>` 经 Python 校验与 `cards/001/index.html`
  逐字节一致（26896 字符 / 27000 字节），`<html data-theme="aushow">` 与 aushow 主题色 token 未改动，
  仅 `<title>` 同步改为 090）
- 输出: `cards/090/output/xhs-090-01.png` ~ `xhs-090-04.png`，均 1080×1440（由
  `run_daily_xhs.sh` 调 `render_card.py` 生成，本次运行不渲染）
- 说明: P1/P4 保留 `<canvas class="mag-bg" data-bg="ink-flow">` 装饰背景（assets 缺失时
  优雅降级，073/080 已实证不影响成图）；P2 沿用 080 的 `.ledger` 组件（ledger-title 控制在
  4 字以内：时间最近/地点省事/状态确定）；P3 沿用 080 的 `.ticket` 组件（大字位
  "周二 EVERY TUE"）。**相对 080 的一处修正**：P3 票价栏副标签在 080 里渲染成了
  "不写数字"——那本是文案规格里的内部备注，不应出现在给读者看的图上，本篇改为
  "以官方页面为准"（纯展示文案修正，不涉及任何事实字段）
- 渲染方式：本次会话按提示词第 0 节**未调用任何浏览器截图工具**；渲染交给
  `automation/render_card.py`（headless Chrome 逐张单独截图）由 `run_daily_xhs.sh` 在本任务
  结束后执行
