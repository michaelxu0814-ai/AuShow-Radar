# 076 — Chippo Hotel 最大的房间站 225 人（场馆攻略）

**选题类型**：场馆攻略（周三轮换位，2026-12-02 生成）
**场馆选择**：The Chippo Hotel（悉尼 Chippendale）——`data/events.json` 中 `verified=true`
条目「Rolling Donkey 中文喜剧开放麦(悉尼,每周二)」的 `venue`。

**取法**：按本栏目 055 写定的"最久没被写过"取法，8 座 verified 场馆上次被写的时间依次为
**Chippo Hotel(047, 2026-10-07, 56 天前)**、Club Voltaire(050, 10-10)、
Marvel Stadium(055, 10-17)、Palais Theatre(058, 10-21)、Sydney Event Centre(061, 10-24)、
TikTok Entertainment Centre(067, 10-31)、ENGIE Stadium(071, 11-18)、
Margaret Court Arena(074, 11-21)——**Chippo 最久，故取它**。这是该馆的**第三讲**。

**角度（与 011／047 零重叠）**：011 写"这家店是什么"（全素 pub／演出在地下室／4 点开门／
退款／年龄条款），047 写"买票那一步"（官网 Tickets 按钮落在已结束的旧页／周二同楼双场／
周二餐饮特价）。本篇写**这栋楼的容量和钟点**——2026-12-02 复查发现场馆官网**已整站改版**
（新增 FUNCTIONS 页，首次公开四个空间的人数上限；页脚首次把三段营业时间挂在每一页）。
"最大的房间站着也就 225 人"是 011 那句"位置是真的少"第一次有官方数字，011／047 都没有。

**信源纪律**：场馆事实全部取自场馆官网（2026-12-02 curl 原文：首页／FUNCTIONS 页／
CONTACT 页／RESERVATIONS 页），逐条留 URL。**官方没写的一律不替它认**——最典型的是
"哪个房间是楼下那间演出厅"：FUNCTIONS 页全文（grep 核实）没有 basement／gig room 字样，
所以本篇只给四个空间的名字和人数，不声称 The Den 就是演出厅（详见"主动排除项"）。
官网自相矛盾的数字也不采信（营业时间的收档那一半）。

**红线自查**：演出相关断言（星期／开场时间／场馆／城市／售票平台／在售状态）逐字取自
`events.json` 的 `verified=true` 条目；`price=null` 故全文不给任何票价数字——**在售
Eventbrite 页今日已显示 "From A$6"，但该数字超出 verified 条目范围，本篇不写**（已记入
主动排除项，留给每周人工核实流程）。官网同期挂着的 12 月 live 场次与周一／周三／周四
喜剧场次均非 verified，**一处不写**，连它们用的售票平台也不提（提了等于带出场次信息）。
未点名任何个人／账号，主办方社交账号 ID 不写。

## 标题（18字）

悉尼开放麦那栋楼，最大只站225人

## 正文（发帖文案，无外链）

在悉尼看中文开放麦的，这篇是讲**那栋楼本身**的。

Rolling Donkey 的中文喜剧开放麦，**每周二 19:30**，场地在 Chippendale 的 The Chippo Hotel——这个一直没变。变的是场馆官网：这两天整站改版，多了一页 FUNCTIONS，**第一次把每个空间能装多少人写了出来**。

🪑 **四个空间，最大的那间站着也就 225 人。**

官网 OUR SPACES 原文：

- **The Den**：坐 80 人 / 站 225 人
- **Sports Bar**：坐 40 人 / 站 60 人
- **Beer Garden**：坐 30 人 / 站 50 人
- **The Nook**：坐 9 人 / 站 15 人

我以前写过这里"位置是真的少"，当时没有数字，现在有了——**整栋楼最大的一间，站满也就 225 个人**。对比一下大球场几万人的量级，你就知道为什么这种小场"晚到只能站着"不是客套话。

⚠️ 但有一件事我不替官网认：**官网没写哪个房间是楼下那间演出厅**。FUNCTIONS 页只给了名字和人数，一个字都没提演出。喜剧在地下室这件事是 Broadsheet 和 Time Out 写的，但"地下室 = The Den"这个等号官方没画，我也不画。进门往下走就对了，别对着房间名找。

🕓 **第二件事是钟点。官网页脚现在每一页都挂着营业时间：**

- 周一、周二：**下午 4 点**开门
- 周三至周六：中午 12 点开门
- 周日：中午 12 点到晚上 10 点

开放麦是周二 19:30——也就是说**下午 4 点就能进门**，中间三个多小时，够你在楼上慢慢吃个饭再下去，比 7 点 25 冲进来舒服得多。

🚫 **同一行里有个数字我建议你别信**：官网把周一、周二写成 "4PM-12PM"——下午 4 点开门、中午 12 点打烊，这个时间顺序本身就不成立。所以**这家店周二几点收档，以官网现在的写法是推不出来的**。想掐末班车的，别拿这行当依据，当天问一句店里。

📍 **第三件事，门牌号有两个版本，别被它搞晕。**

场馆官网页脚写的是 **87-93 Abercrombie St**，而售票页和我们库里记的是 **87-91 Abercrombie Street**。同一栋楼、同一条街，两个写法。所以**认街名 Abercrombie St + Chippendale 就行**，不用纠结尾号是 91 还是 93，到了门口看那块绿色招牌。

🔗 最后补一条**两个月前的坑今天仍然在**：官网那个 Rolling Donkey 的「Tickets」按钮，点进去还是一个已经结束的旧页面，上面明写着 **"Event ended"**、**"Tickets are no longer available"**。

**但场次没取消。** 那个旧页面自己会在下面挂出主办方的 **"Next event"**，写着**周二 19:30**——顺着它点过去，就是真正在售的那一页。10 月 7 日我写过这个坑，今天（12/2）复查一次，还是老样子。

🥦（顺带提醒第一次来的：这是全澳第一家 100% 全素的 pub，官网首页自己这么写的。整个厨房没有肉，别抱着看完点炸鸡翅的念头来。）

评论区扣 1，私信发你这场开放麦的在售订票页，还有后续演出提醒～ 澳华演出雷达帮你盯紧全澳华语演出。

#澳洲华人 #悉尼 #脱口秀 #中文脱口秀 #开放麦 #悉尼生活 #看演出攻略 #素食

## 卡片文案结构（4张，票根美学）

> 张数说明：prompt 建议场馆攻略类 2–3 张。本篇用 4 张的理由与 043／067／074 相同且成立：
> 「四个空间的人数上限」与「钟点+门牌+票链接」是两组互不重叠的清单，各自 4 条已饱满，
> 压成一张会变成 8 行 ledger 不可读；封面与 P4 收尾 CTA 是账号档案写死的品牌结构
> （P4 固定 kicker 作品牌锚，不可省）。无空卡、无凑数卡。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 场馆攻略 · The Chippo Hotel
- 大字标题: 最大的那间 / 站满 225 人
- 副标题: 悉尼 Chippendale · 全素 pub + 地下室演出厅
- 说明: 官网这两天改版，第一次写出每个空间能装多少人。全部取自场馆官网。
- 底部条: 悉尼 Chippendale — 每周二 19:30 中文开放麦
- 配图: 无（场馆攻略不挂任何演出海报，避免"海报张冠李戴"复发）

**P2 四个空间的人数上限（ledger 4条）**
1. The Den — 坐 80 人 / 站 225 人；这是官网列出的四个空间里最大的一间
2. Sports Bar — 坐 40 人 / 站 60 人
3. Beer Garden — 坐 30 人 / 站 50 人；官网把夏天的下午归给这个院子
4. The Nook — 坐 9 人 / 站 15 人；四个里最小，坐满也就一桌多
- 收尾: 官网只给了名字和人数，**没写哪个房间是楼下那间演出厅**——喜剧在地下室是 Broadsheet／Time Out 的说法，这个等号官方没画，本篇也不画。
- 底部条: 来源 thechippohotel.com.au — FUNCTIONS / OUR SPACES

**P3 出门前的钟点与门牌（ledger 4条）**
1. 周二下午 4 点开门 — 官网页脚营业时间；开放麦 19:30，中间三个多小时够先吃饭
2. 打烊时间别信 — 官网把周一周二写成 "4PM-12PM"，时间顺序不成立；要掐末班车当天问店里
3. 门牌两个版本 — 官网页脚 87-93 Abercrombie St，售票页 87-91；认街名 + Chippendale 就行
4. 官网票按钮仍是旧页 — 点进去写 "Event ended"；顺着那页的 "Next event"（周二 19:30）才是在售页
- 收尾: 周三至周六中午 12 点开门、周日 12 点到 22 点——同一份官网页脚，顺手记一下。
- 底部条: 2026-12-02 复查 — 10/07 写过的旧页坑今天仍在

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 小场的位置 / 比你想的少
- 正文: 最大一间站满 225 人、周二 16:00 开门、门牌号有两个版本、官网票按钮还是旧页——出门前先把这四条存好。
- CTA: 评论区扣 1，私信发你这场开放麦的在售订票页，还有后续演出提醒。
- 底部条: VOL. 076 — 简介里有完整演出日历

## 事实核查表

| 断言 | 判定 | 依据 | 备注 |
|---|---|---|---|
| 演出名「Rolling Donkey 中文喜剧开放麦(悉尼,每周二)」 | GREEN | `data/events.json` events[].title_zh，该条目 verified=true | 逐字复制 |
| 每周二（星期） | GREEN | 同上 events[].recurrence = "每周二" | 逐字复制 |
| 开场 19:30 | GREEN | 同上 events[].time = "19:30" | 逐字复制 |
| 场馆 Chippo Hotel（Chippendale） | GREEN | 同上 events[].venue = "Chippo Hotel, 87-91 Abercrombie St, Chippendale" | 逐字复制 |
| 城市 悉尼 | GREEN | 同上 events[].city = "悉尼" | 逐字复制 |
| 售票平台 Eventbrite | GREEN | 同上 events[].ticket_platform = "Eventbrite" | 逐字复制 |
| 在售状态 on_sale | GREEN | 同上 events[].status = "on_sale"；经在售 Eventbrite 页复核 | 正文不放外链 |
| 全澳第一家 100% 全素 pub | GREEN | 场馆官网首页标题原文 "AUSTRALIA'S FIRST 100% VEGAN PUB" — https://thechippohotel.com.au/ (2026-12-02) | 011 已写过，本篇仅一句衔接 |
| The Den 坐 80 / 站 225 | GREEN | 官网 FUNCTIONS 页 OUR SPACES 原文 "The Den — Seated 80 pax \| Standing 225 pax" — https://www.thechippohotel.com.au/functions (2026-12-02 curl) | 逐字换算成中文 |
| Sports Bar 坐 40 / 站 60 | GREEN | 同上 "Sports Bar — Seated 40 pax \| Standing 60 Pax" | 同上 |
| Beer Garden 坐 30 / 站 50 | GREEN | 同上 "Beer Garden — Seated 30 pax \| Standing 50 pax" | 同上 |
| The Nook 坐 9 / 站 15 | GREEN | 同上 "The Nook — Seated 9 pax \| Standing 15 PAX" | 同上 |
| 四个空间里 The Den 最大 | GREEN | 同上四行人数比较（225 > 60 > 50 > 15） | 仅做大小比较，未声称用途 |
| 官网未写哪个空间是演出厅 | GREEN | FUNCTIONS 页原文 grep 核实：全文无 basement／gig room／comedy 字样 — 同上 URL | 排除性核查，故正文明确不画等号 |
| 演出在地下室演出厅（一句衔接） | GREEN | 沿用 011 已核信源：Broadsheet Sydney／Time Out Sydney 对 basement gig room 的记载 | 旧核查项，未新增断言 |
| 周一、周二 16:00 开门 | GREEN | 官网页脚营业时间原文 "MONDAY - TUESDAY: 4PM-12PM" — /contact、/reservations、/functions、/home 四页一致 (2026-12-02) | 只采信开门那一半，见下一行 |
| 周二打烊时间不可采信 | GREEN | 同上原文 "4PM-12PM"：4PM 开门、12PM(中午) 打烊，时序不成立 | 官网自相矛盾，正文明确提示别用 |
| 周三至周六 12PM-12AM | GREEN | 同上页脚原文 "WEDNESDAY - SATURDAY: 12PM-12AM" | 逐字 |
| 周日 12PM-10PM | GREEN | 同上页脚原文 "SUNDAY: 12PM - 10PM" | 逐字 |
| 官网门牌写 87-93 Abercrombie St | GREEN | 官网页脚 location 原文 "87-93 abercrombie St. Chippendale NSW 2008 aus" — https://www.thechippohotel.com.au/contact (2026-12-02) | 与下一行冲突，正文如实并列 |
| 售票页／库内门牌写 87-91 | GREEN | `events.json` events[].venue 原文 + 在售 Eventbrite 页 "87-91 Abercrombie Street, Chippendale, NSW 2008" | 047 已采信 87-91，口径未变 |
| 官网 Rolling Donkey「Tickets」按钮指向旧 Eventbrite 页 | GREEN | 官网首页 WEEKLY EVENTS 区 href = https://www.eventbrite.com/e/rolling-donkey-tickets-1783418686299 (2026-12-02 抓取) | 与 047 同一坑，两个月未修 |
| 该旧页显示 "Event ended" / "Tickets are no longer available" | GREEN | 上述 Eventbrite 页原文 (2026-12-02)；页面 meta event:start_time=2025-10-14 为 2025 年旧系列 | 逐字引用英文原文 |
| 旧页的 "Next event" 写周二 19:30，落地页即库内 ticket_url | GREEN | 该页 "Next event … Tue … 7:30 PM" 区块 href = https://www.eventbrite.com/e/rolling-donkey-tickets-1983189907399 = `events.json` events[].ticket_url | 故正文教读者顺着 Next event 走 |
| 全文不出现任何票价数字 | GREEN | `events.json` events[].price = null；在售页今日显示 "From A$6"，超出 verified 范围故剔除 | 排除性核查，见主动排除项 |

FACT-AUDIT-STATUS: RED=0 CHECKED=25 SOURCES-CITED=25

## 主动排除项（查到了但不写）

- **票价 A$6**：在售 Eventbrite 页今日显示 "From A$6"，但 `events.json` 该条目 `price=null`，
  写它等于超出 verified 范围。**这是一处数据漂移，建议下次人工核实时把 price 补进 JSON**。
- **在售页上"下一场"的具体日期**：Eventbrite 写的是具体某个周二，`events.json` 该条目
  `date=null` / `recurrence="每周二"`，故正文只写"每周二 19:30"。
- **官网 12 月的 live 场次（4 场）与周一／周三／周四的喜剧场次**：全部非 verified，一处不写；
  **连它们各自用的售票平台也不提**——提了等于把非 verified 场次信息带出来。
- **"The Den 就是地下室演出厅"**：官网未写，不替它认。
- **周二打烊时间**：官网写法自相矛盾（4PM-12PM），不采信。
- **交通／步行时间**：自 011 起一直没有官方口径，第三方数字互相打架（10–23 分钟都有），仍不写。
- **Pub Trivia（周二同楼第二场）**：047 已写满，本篇不重复。
- **酒类执照号 LIQH400114362**：官网页脚有，对读者无动作价值，不写。
- **主办方社交账号 ID**：账号红线（不点名个人／账号）。
- **第三个 Rolling Donkey Eventbrite 页**（…2002987902736，同样显示周二 7:30 PM）：来源与
  在售页的关系无法从官方口径确认，不引导读者去，正文只教"顺着官网旧页的 Next event 走"。

## 渲染状态

- 模板: `cards/076/index.html`（复制 `cards/001/index.html`，保留 `data-theme="aushow"`
  主题色 token 与 `.ticket`／`.ledger`／`issue-strip` 等已验证组件样式，仅替换四个
  `<section class="poster xhs">` 内的文案）
- 预期输出: `cards/076/output/xhs-076-01.png` ~ `xhs-076-04.png`，均 1080×1440
- 渲染方式：由 `automation/render_card.py`（headless Chrome 逐张单独截图）在本次会话结束后
  执行——按 2026-08-16 的决定，对话内不调用 chrome-devtools-mcp 截图工具（会超时卡死）
