# 080 — 悉尼每周二中文开放麦，就认这 3 个入口（单场演出安利）

**选题类型**：单场演出安利（周一轮换位，2026-12-14 生成）
**信源条目**：`data/events.json` → Rolling Donkey 中文喜剧开放麦(悉尼,每周二)（verified=true）

**选题决策**：未安利池仍为空，且本轮可用条目只剩 1 条。8 条 `verified=true`（全部
`added=2026-07-03`，五个月零增量）逐条判：周杰伦墨尔本(10-17)/悉尼(11-21)、袁娅维两场
(08-20/08-22)、AKMU 两场(09-18/09-20)——6 条演出日全部已过，`status` 仍挂 `on_sale`
属字段失真，写"安利"= 让读者去买一场已经结束的演出，触碰本号头号红线；候场喜剧 Loadingzone
自 09-14 挂 EXCEPTIONS OPEN、且 12-03 复核确认是**字段漂移**（JSON `venue="Club Voltaire…"`
/`time="19:00"` 锁死在一个已不使用的场地上，照 JSON 写会写错场馆时间、照页面写超出 verified
范围），整条不可写。**唯一可用仍是 Rolling Donkey**（`date=null` 的周期性条目，无过期风险）。
这是该条目**第八次换角度重讲**（此前 006/022/032/042/054/073/077）。

**角度**：「怎么不错过——就认这 3 个官方入口」。前七篇的角度是 006（为什么去：梗不用翻译）、
022（台上会发生什么：开放麦≠专场）、032（周更的确定性：每周都有）、042（一个人也去得成）、
054（带人去的那一场）、073（场子履历：主办方卡片三个数）、077（名字：驴打滚）——**没有一篇
把"读者怎么跟住这场"当主题**。本篇把三个"官方入口"单独拎出来：①时间（每周二 19:30，JSON
`recurrence`/`time`）②订票（Eventbrite，JSON `ticket_platform`）③同名账号（主办方名字里直接
写着"小红书/公众号/抖音"，JSON `notes`）。其中第③点是该条目 `notes` 里唯一从没被当主题用过
的字段——前七篇每次都在"主动排除项"里写明"不写页面社媒账号后缀"，本篇正是把它单独拎出来讲。

**与 032 的边界**：032 的落点是"它每周都有"这个**性质**（所以可以当固定节目、不用抢），本篇
的落点是读者**自己的动作**（怎么记、怎么订、怎么跟进每周场次）。032 全篇未提"同名账号"三个字
（其"每周都有"来自 `recurrence="每周二"`，本篇第③点来自 `notes` 里的同名账号），来源不同。

**红线自查**：演出信息（名称/城市/场馆/每周二/时间/常驻周场/平台/状态/类别/厂牌名/同名账号）
逐字取自 `data/events.json` 的 `verified=true` 条目，并经官方 Eventbrite 售票页 2026-12-14 当日
curl 复核（HTTP 200，经 301 至 `/e/rolling-donkey-tickets-1983189907399`）；`price=null` 故全文
不出现任何票价数字（见核查表 AMBER 行）；不引用任何其他条目的字段；不写任何具体场次日期
（`date=null`）；不复制页面上的 "@" 社媒账号 ID 与微信联系 ID，只写 JSON `notes` 里的"小红书/
公众号/抖音 同名账号"这个事实本身。

## 标题（18字）

悉尼每周二中文开放麦，就认这3个入口

## 正文（发帖文案，无外链）

悉尼有个每周二的中文喜剧开放麦——Rolling Donkey 中文喜剧开放麦，每周二 19:30，Chippo Hotel（Chippendale，悉尼），Eventbrite 订票，官方页面写的是常驻周场。

这种每周一次的小场，最怕的不是不好笑，是"这周还有没有、几点在哪"一下子想不起来。所以想跟住它，就认这 3 个官方入口 👇

① **时间记死**：每周二 19:30，场地是 Chippo Hotel（悉尼 Chippendale）。

② **票在哪订**：Eventbrite。票价以官方页面为准，"内部价""渠道价"一律别信。

③ **想盯当周场次**：主办方把「小红书/公众号/抖音」直接写进了自己在 Eventbrite 上的名字里——意思是这三个平台都有同名账号（Rolling Donkey 喜剧），搜名字就能找到，顺手关注上。

评论区扣 1，私信发你订票页和后续演出提醒～ 澳华演出雷达帮你盯紧全澳华语演出，不再错过任何一场。

#悉尼脱口秀 #中文开放麦 #悉尼生活 #澳洲华人 #演出情报

## 卡片文案结构（4张，票根美学）

> 张数说明：4 张（封面 / 三个官方入口 ledger / 票根 / CTA）。与 077 相比把"名字的来历"
> 那张换成"三个官方入口"——077 讲的是名字从哪来，本篇讲的是怎么跟住它，不重复。
> P3 票根与 077/073/054/042/032 同组字段（同一条目、`date=null` 的周期性场次），"票价"一栏
> 维持 073 口径（"见官方页面，不写数字"）。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 演出情报 · 单场安利
- 大字标题: 每周二的中文场 / 就认这 3 个入口
- 副标题: Rolling Donkey 中文喜剧开放麦 · 悉尼
- 配图: 无（events.json 该条目 `image=null`，不外挂任何图）
- 说明: 每周二 19:30，Chippo Hotel，Eventbrite 订票。官方页面写的是常驻周场。
- 底部条: 每周二 · SYD — Eventbrite 售票中

**P2 三个官方入口（ledger 3条）**
1. 时间 — 每周二 19:30，Chippo Hotel（悉尼 Chippendale）
2. 订票 — Eventbrite，票价以官方页面为准
3. 同名账号 — 主办方名字里写着"小红书/公众号/抖音"，三平台同名
- 收尾: 跟住这三个官方入口，每周二的这场就不会错过。
- 底部条: 主办方名字截自 2026-12-14 官方票页 — 三平台同名账号

**P3 票根组件**
- 演出: Rolling Donkey 中文喜剧开放麦（悉尼）
- 大字: 周二 EVERY TUE ｜ 状态徽章: ON SALE 售票中
- 场馆: Chippo Hotel（Chippendale · 悉尼 Sydney）
- 时间: 19:30
- 票价: 见官方页面（不写数字）

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 三个入口 / 记在手机里
- 正文: 票价以官方页面为准，"内部价"一律别信。评论区扣 1，私信发你订票页和后续演出提醒。
- 底部条: Vol. 080 — 简介里有完整演出日历

## 事实核查表

本次事件字段来源为 `data/events.json` 的 `verified=true` 条目；外部复核全部来自同一一手页面
——官方 Eventbrite 售票页（2026-12-14 当日 curl HTTP 200，经 301 至
`https://www.eventbrite.com/e/rolling-donkey-tickets-1983189907399`，下表简称"官方售票页"）。

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | 演出名「Rolling Donkey 中文喜剧开放麦(悉尼,每周二)」 | GREEN | `data/events.json` events[].title_zh（该条目 verified=true）；官方售票页 `og:title`/JSON-LD `name` "Rolling Donkey 驴打滚每周二中文喜剧开放麦"。正文/卡片演出名取 JSON 写法，不采用"驴打滚"别名（沿 077 之外的既有口径） |
| 2 | 城市 悉尼 | GREEN | 同条目 events[].city="悉尼"；官方售票页 JSON-LD address "Chippendale, NSW 2008" |
| 3 | 场馆 Chippo Hotel（Chippendale） | GREEN | 同条目 events[].venue="Chippo Hotel, 87-91 Abercrombie St, Chippendale"；官方售票页 JSON-LD `location.name="87-91 Abercrombie St"`、`streetAddress="87-91 Abercrombie Street, Chippendale, NSW 2008"` |
| 4 | 每周二 | GREEN | 同条目 events[].recurrence="每周二"；官方售票页 `og:title`/JSON-LD `name` 含"每周二"（全页"每周二"15 处） |
| 5 | 开演时间 19:30 | GREEN | 同条目 events[].time="19:30"；官方售票页 JSON-LD `startDate="2026-02-24T19:30:00+11:00"`（全页"19:30"4 处） |
| 6 | 常驻周场 | GREEN | 同条目 events[].notes="常驻周场"；官方售票页 "Multiple dates"（全页 4 处） |
| 7 | 购票平台 Eventbrite | GREEN | 同条目 events[].ticket_platform="Eventbrite"；该售票页即其 Eventbrite 在售票务页。正文/卡片未放外链，仅写平台名 |
| 8 | 状态 on_sale（售票中） | GREEN | 同条目 events[].status="on_sale"；官方售票页 JSON-LD `eventStatus:EventScheduled`、`offers[].availability:InStock` |
| 9 | 主办方在 小红书/公众号/抖音 三平台有同名账号 | GREEN | 同条目 events[].notes="常驻周场;小红书/公众号/抖音同名账号"；官方售票页 JSON-LD `organizer.name="@Rolling Donkey喜剧   小红书/公众号/抖音"`（2026-12-14 抓取）、`og:description` 亦含 "Eventbrite - @Rolling Donkey喜剧   小红书/公众号/抖音 presents…" |
| 10 | 同名账号 = Rolling Donkey 喜剧（厂牌名） | GREEN | 同条目 events[].artist="Rolling Donkey 喜剧"；官方售票页 `organizer.name` 含 "Rolling Donkey喜剧"。正文只写 JSON 厂牌名，不复制页面上的 "@" 前缀与具体账号 ID |
| 11 | 类别 开放麦 / 中文喜剧 | GREEN | 同条目 events[].category="开放麦"；官方售票页 `og:title`/JSON-LD `name` 含"中文喜剧开放麦" |
| 12 | 票价：全文不出现任何数字 | **AMBER** | 同条目 events[].price=**null**，而官方售票页 JSON-LD `lowPrice=6.0/highPrice=13.0`（即 A$6–13）——**字段漂移，已挂 EXCEPTIONS（12-03 条）待用户更新 JSON**。按 072/073/077 口径：不写数字（红线禁止自行添 JSON 没有的字段值），只写"票价以官方页面为准" |
| 13 | link_ok=true（订票链接可访问） | GREEN | 同条目 events[].link_ok=true；今日实测该 URL HTTP 200（经 301 至 `/e/rolling-donkey-tickets-1983189907399`）。未在正文/卡片放外链，仅用于内部核实 |

FACT-AUDIT-STATUS: RED=0 CHECKED=13 SOURCES-CITED=13

## 口径说明（非可核查断言，纯情绪价值 framing）

- "这种每周一次的小场，最怕的不是不好笑，是'这周还有没有、几点在哪'一下子想不起来"——
  读者心里那个念头的设定，不是对本场或任何场子的陈述。
- "顺手关注上"——通用建议动作，不断言主办方账号会发布什么内容（JSON 只写了"同名账号"
  这一事实，未写其发布节奏/阵容预告），也不承诺关注后一定不错过。
- "搜名字就能找到"——由第 9/10 条（三平台同名账号）推出的建议，不含"唯一/最全"排他断言。
- "三个官方入口"——本篇对时间/订票平台/同名账号这三件事的归纳命名，不构成对主办方
  官方渠道范围（是否还有其他渠道）的排他断言。

## 主动排除项

- **不写票价数字**（第 12 条 AMBER：`price=null`，页面 JSON-LD "From A$6 / A$13" 不在 JSON 字段里）
- **不用 JSON-LD 的 `startDate=2026-02-24`/`endDate=2026-12-15` 做任何"首场/末场/倒计时/是否
  续期"断言**——机器元数据、非页面可见文本，且 073/077 记录显示该 `endDate` 会滚动前移
  （12-03 为 12-08、12-11 为 12-15），据此写"列到几号/最后一场"会是事实错误，全篇不碰
- 不复制页面 organizer 名字里的 "@Rolling Donkey喜剧" 前缀与微信联系 ID（社媒账号 ID）
- 不写"驴打滚"别名（077 已单独成篇，本篇不重复）
- 不写任何具体场次日期（`date=null`）
- 不写"唯一订票口/唯一官方渠道"（JSON 只给 `ticket_platform=Eventbrite`，"唯一"是额外排他断言）
- 不写主办方账号会发什么内容（阵容/预告/开票时间——JSON 与页面均未写）
- 不写"会不会停办/续期"（073 已写履历，且今日 `endDate` 机器字段不构成页面可见断言）
- 不写演员名单、笑点、时长（官方页无此信息，属编造）
- 不外挂任何配图（该条目 `image=null`；账号已有两次海报张冠李戴事故）

## 渲染状态

- 模板: `cards/080/index.html`（复制自 `cards/077/index.html`——同一条目、同为 4 张
  "封面/ledger/票根/CTA" 结构、无配图，CSS 与 001 同源已多次验证，`<html data-theme="aushow">`
  与 aushow 主题色 token 未改动）
- 输出: `cards/080/output/xhs-080-01.png` ~ `xhs-080-04.png`，均 1080×1440（由
  `run_daily_xhs.sh` 调 `render_card.py` 生成，本次运行不渲染）
- 说明: P1/P4 保留 `<canvas class="mag-bg" data-bg="ink-flow">` 装饰背景（assets 缺失时
  优雅降级，073 已实证不影响成图）；P2 沿用 077 的 `.ledger` 组件（ledger-title 控制在
  4 字以内：时间/订票/同名账号）；P3 沿用 077 的 `.ticket` 组件（大字位"周二 EVERY TUE"）
- 渲染方式：本次会话按提示词第 0 节**未调用任何浏览器截图工具**；渲染交给
  `automation/render_card.py`（headless Chrome 逐张单独截图）由 `run_daily_xhs.sh` 在本任务
  结束后执行
