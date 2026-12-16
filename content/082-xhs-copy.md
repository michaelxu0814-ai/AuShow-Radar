# 082 — 手机没电，Marvel 还能让你进（场馆攻略）

**选题类型**：场馆攻略（周三轮换位，2026-12-16 生成）
**场馆选择**：Marvel Stadium（墨尔本 Docklands）——`data/events.json` 中 `verified=true`
条目「周杰伦「粉色 墨尔本 嘉年华Ⅱ」世界巡回演唱会」的 `venue`。

**取法**：按本栏目 055 写定的"最久没被写过"取法，8 座 verified 场馆上次被写的时间依次为
**Marvel Stadium(055, 2026-10-17, 60 天前)**、Palais Theatre(058, 10-21)、
Sydney Event Centre(061, 10-24)、TikTok Entertainment Centre(067, 10-31)、
ENGIE Stadium(071, 11-18)、Margaret Court Arena(074, 11-21)、Chippo Hotel(076, 12-02)、
Club Voltaire(078, 12-12)——**Marvel 最久，故取它**。这是该馆的**第四讲**。

**角度（与 004／027／055 零重叠）**：004 写"怎么到／能带什么"（进场前的交通与禁带清单），
027 写"散场之后这一小时"（结束时间／封路／接送点／打车点），055 写"带着需要照顾的人去"
（无障碍票／停车／电梯／感官房）。三篇的共同盲区是：**那张票本身在你手机里，这件事会怎么
出问题**。004 只写过一句"手机充满电、屏幕调亮"，再没有下文——**手机真的没电了怎么办、
一行都没写**。本篇整篇只讲这一件事，信源是场馆官网 FAQ 页"Tickets & Mobile Entry"整段，
该页**本号 81 篇一次都没用过**。

- **与 062／081（转票防骗）的边界**：062 讲"条码还锁着"是**骗子用来拖延的话术**，081 讲
  二手票**没人能替你验真假**；本篇的"条码临近才放出"是**场馆官网自己写的正常机制**，
  立场相反——前两篇教你别信这句话，本篇告诉你官方确实这么运作，所以别自己吓自己。
  本篇不讲任何诈骗模式、不教识别套路，只写场馆规则。
- **与 004 的边界**：004 的"手机充满电／屏幕调到最高"是已写过的锚点，本篇只作一句衔接，
  新增的是官网"截图不能用／同行要提前转票／条码可能临近才放／没电去票箱"四条，004 一条未碰。
- **与 055 的边界**：055 正文写过"官网明确写了场馆不发 pass out"，但把**扫出／扫回的具体
  机制**整块剔除（055 当时判定官网两页口径冲突）。**本次复核：2026-12-16 A-Z 指南与 FAQ
  两页该段文字已完全一致**（逐字同文，见事实核查表），冲突已消失，故本篇首次写出该机制；
  "不发 pass out"本身作已写过的锚点一句带过。

**信源纪律**：场馆事实全部取自场馆官网（2026-12-16 curl 原文：/faq/、/a-z-guide-to-marvel-stadium/、
/about-the-stadium/ 三页），逐条留 URL + 英文原句。**官网没写的一律不替它认**——到场时间、
开门时间、哪个门、票价一律不给数字，官网自己就是让你看活动页和票面。

**红线自查**：涉及单场演出的断言只有"Marvel Stadium 是某 `verified=true` 条目的场馆"
与"该条目的售票平台是 Ticketmaster"两条，逐字取自 `events.json`；**不写日期／票价／限购／
主办方／开演时间**（沿用 055 的减面处理，避免"发布即过期"）。官网 Special Events 页上
其余场次在 `events.json` 中均非 `verified=true`，一处不点名、不暗示。未点名任何个人／账号。

## 标题（16字）

手机没电，Marvel还能让你进

## 正文（发帖文案，无外链）

去 Marvel Stadium 看演唱会，怎么去、能带什么、散场怎么走，我都写过了。今天补最后一块、也是最容易翻车的一块：**那张票在你手机里，手机要是掉链子怎么办。**

这些全是官网 FAQ 页自己写的，很多人到门口才知道 👇

📵 **截图进不去。** 官网原话 "Screenshots cannot be used for entry"——要在 Ticketmaster app 或手机浏览器里打开那张**活的票**，或者存进手机钱包，到闸口扫。截图存相册这招，这里不行。

👥 **同行的成年人，票要提前转给他。** 官网写明：一个订单里如果还有别的成年人，**在演出之前**就把他们的票转过去，让每个人自己手里有自己那张。别指望到场再一张一张翻给闸机看。

⏳ **条码还没出现，先别慌。** 官网说：有些场次的手机票条码**是临近演出日才放出来的**。查你自己的 Ticketmaster 账号和那场的活动信息；还是不放心，官网让你去找 Ticketmaster，不是找黄牛问。

🔋 **手机没电／丢了／摔坏了——这才是重点。** 官网给了明确出路：**到场直接去还开着的 Ticket Box**，带好**带照片的证件**和**订单号**。Ticket Box 在 **Gate 1 和 Gate 5 外面**，活动日开放——但官网也提醒，各场的开放安排可能不一样。

🚬 **中途想出去透口气的注意**：Marvel **不发 pass out**（这条我写过）。真要出去，得用**进场那张票扫出去**，回来还得**在票上写的那个门重新扫进来**。也就是说，整晚你都得拿得出那张票——又绕回第一条，截图不行。

两条补充：场馆有**免费 WiFi**，在 Wi-Fi 列表里找 **Marvel Stadium FREE WiFi** 就行，官网说是给所有人用的（这馆装了 704 个高密度接入点）。另外**全场无现金、场内没有 ATM**，所以手机不只是票，还是你的钱包——更该充满电。

⚠️ **到几点、走哪个门，我照旧不给数字**——官网自己就一句话：看那场的活动页和你的票。每场不一样，我不替你定。

评论区扣 1，私信发你这份 Marvel Stadium 手机票清单，还有后续开票提醒～ 澳华演出雷达帮你盯紧全澳华语演出。

#澳洲华人 #墨尔本 #演唱会 #MarvelStadium #墨尔本演唱会 #看演出攻略 #电子票

## 卡片文案结构（4张，票根美学）

> 张数说明：prompt 建议场馆攻略类 2–3 张。本篇取 **4 张**，与 004／027（同场馆前两讲）
> 一致：封面／「票在手机里」4 条 ledger／「手机靠不住时」4 条 ledger／收尾 CTA。
> 两块各自饱满、互不重叠——前一张是"票本身的规矩"，后一张是"票出事之后的动作"，
> 压成一张会让 ledger 挤成 8 行不可读。四张都满，无空卡、无凑数卡。
> P4 保留账号档案里写死的固定 kicker 作品牌锚。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 场馆攻略 · Marvel Stadium
- 大字标题: 手机没电 / 还能让你进
- 副标题: 墨尔本 Docklands · 手机票篇
- 说明: 截图进不去 · 同行要提前转票 · 条码临近才放 · 没电去 Gate 1／5 的票箱。全部取自场馆官网 FAQ。
- 底部条: Docklands · MEL — 票在你手机里
- 配图: 无（场馆攻略不挂任何演出海报，沿用 004／027／055 做法）

**P2 票在手机里（ledger 4条）**
1. 截图进不去 — 官网原话 "Screenshots cannot be used for entry"；要开 app 或手机钱包里那张活票去扫
2. 同行人提前转票 — 官网：订单里还有别的成年人，演出前就把票转过去，各拿各的
3. 条码临近才放 — 官网：部分场次的手机票条码临近演出日才释出，查 Ticketmaster 账号
4. 屏幕调到最高 — 官网：开票、调亮、扫闸口那张活票（004 已写过，此处衔接）
- 收尾: 四条串起来就一句话：这张票是"活"的，不是一张图。截图、别人账号里的票、还没出条码的票，闸机都不认。
- 底部条: 来源 marvelstadium.com.au — FAQ / Mobile Entry

**P3 手机靠不住的时候（ledger 4条）**
1. 去 Ticket Box — 没手机／丢了／坏了／没电，到场找还开着的 Ticket Box
2. 带照片证件 + 订单号 — 官网指定的两样东西，缺一样办不了
3. Gate 1 与 Gate 5 外 — 票箱位置；活动日开放，官网提醒各场开放安排可能不同
4. 中途出去要扫两次 — 不发 pass out；用进场那张票扫出，回来在票上写的那个门重新扫进
- 收尾: 场馆有免费 WiFi（列表里找 Marvel Stadium FREE WiFi，全馆 704 个接入点）；但全场无现金、场内没 ATM——手机既是票也是钱包，出门前充满。
- 底部条: 来源 marvelstadium.com.au — FAQ / A-Z Guide

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 票在手机里 / 手机在你手里
- 正文: 截图不行、同行要提前转、没电去 Gate 1／5 的票箱——官网全写着。
- 补充: 到几点、走哪个门，官网只说看活动页和你的票，每场不一样，我不替你定。评论区扣 1，私信发你这份 Marvel Stadium 手机票清单，还有后续开票提醒。
- 底部条: VOL. 082 — 简介里有完整演出日历

## 事实核查表

| 断言 | 判定 | 依据 | 备注 |
|---|---|---|---|
| Marvel Stadium 是 `verified=true` 条目的场馆 | GREEN | `data/events.json` events[].venue = "Marvel Stadium"，该条目（周杰伦墨尔本站）verified=true | 逐字复制；本篇不写该场日期/票价/限购/主办方 |
| 城市 墨尔本（Docklands） | GREEN | 同上 events[].city = "墨尔本"；Docklands 为 004 已核实的官网地址 740 Bourke St, Docklands VIC 3008 所在区 | 逐字复制 |
| 该条目售票平台 Ticketmaster | GREEN | 同上 events[].ticket_platform = "Ticketmaster" | 正文不放外链；与下一条官网表述一致 |
| Ticketmaster 是 Marvel Stadium 的官方授权票务 | GREEN | 官网 FAQ 原文 "Ticketmaster is Marvel Stadium's authorised ticketing agency. Only purchase tickets through Ticketmaster or the authorised ticketing agent identified in official event communications." — https://www.marvelstadium.com.au/faq/ (2026-12-16 curl) | 本篇只在"找 Ticketmaster 不是找黄牛"一句里用到 |
| 手机票要在 Ticketmaster app 或手机浏览器打开、或存进手机钱包，调高亮度扫闸口的活票 | GREEN | 同上 FAQ 原文 "Open your ticket in the Ticketmaster app or your mobile browser before arriving, or save it to your phone's wallet. Turn up your screen brightness and scan the active ticket at the gate." | "调亮"是 004 已写过的锚点，此处衔接 |
| 截图不能用于入场 | GREEN | 同上 FAQ 原文 "Screenshots cannot be used for entry." | 逐字引用英文原文 |
| 同一订单里的其他成年人，须在演出前把票转给本人 | GREEN | 同上 FAQ 原文 "If your booking includes other adults, transfer their tickets before the event so each person can access their own ticket." | 逐字 |
| 没手机／手机丢失损坏没电：到场去还开着的 Ticket Box，备好带照片的证件与订单号 | GREEN | 同上 FAQ 原文 "Visit an open Ticket Box on arrival and have your photo identification and booking order number ready." | 逐字 |
| Ticket Box 位于 Gate 1 与 Gate 5 外，活动日开放，各场开放安排可能不同 | GREEN | 同上 FAQ 原文 "Ticket Boxes are located outside Gates 1 and 5 and operate on event days; although note that opening arrangements may vary by event." | 逐字；"可能不同"这半句一并写进卡片，不省略 |
| 部分场次手机票条码临近演出日才释出 | GREEN | 同上 FAQ 原文 "For some events, mobile ticket barcodes are released closer to event day. Check your Ticketmaster account and the relevant event information." | 与 062／081 的立场差异已在开头"边界"段写明 |
| 场馆不发 pass out；中途离场须用入场票扫出，再于票上所列闸门重新扫入 | GREEN | 官网两页**逐字同文**："Please be advised that pass outs are not issued at Marvel Stadium. Should patrons wish to leave the venue, it is a requirement to scan out using the ticket used for entry. Upon re-entry, patrons are required to re-scan in at the gate listed on the ticket." — https://www.marvelstadium.com.au/faq/ 与 https://www.marvelstadium.com.au/a-z-guide-to-marvel-stadium/ (Scan Out / Pass Out Policy 段)（均 2026-12-16 curl） | **055 当时判定的两页冲突已消失**，本次两页比对一致，故首次写出机制 |
| 到场时间与入场闸门以活动页和票面为准（官网不给统一数字） | GREEN | 同上 FAQ 原文 "Check the relevant event page and your ticket for gate opening times and entry information." | 据此全文不给任何到场时间/闸门数字 |
| 场馆提供免费 WiFi，网络名 "Marvel Stadium FREE WiFi"，面向所有人 | GREEN | 同上 FAQ 原文 "The Marvel Stadium FREE WiFi is available for everyone to use. Find Marvel Stadium FREE WiFi in your Wi-Fi settings on your device." | 网络名逐字 |
| 全馆装有 704 个高密度 WiFi 接入点 | GREEN | 官网 About The Stadium 页原文 "A total of 704 high density WiFi access points have also been installed to provide fast, and free, internet connections to each and every fan." — https://www.marvelstadium.com.au/about-the-stadium/ (2026-12-16 curl) | 逐字数字 |
| 无现金场馆，场内无 ATM | GREEN | 官网 A-Z 指南 Cashless 段原文 "Marvel Stadium is a cashless venue. No ATMs are available on site."；FAQ 页同义句 "Marvel Stadium is a cashless venue and there are no ATMs on site." — https://www.marvelstadium.com.au/a-z-guide-to-marvel-stadium/ (2026-12-16 curl) | 004 已写过，本篇作"手机也是钱包"的收口，非新断言但仍留源 |

FACT-AUDIT-STATUS: RED=0 CHECKED=15 SOURCES-CITED=15

**口径说明（非独立断言，不计入 CHECKED）**：
- "这张票是活的，不是一张图"／"手机既是票也是钱包"：是对官方规则的通俗概括与情绪化
  表达，非可独立核查的事实断言。
- "别自己吓自己"／"不是找黄牛问"：是对官网"查账号、联系 Ticketmaster"这一动作的口语化
  转述，不构成新增事实。

## 主动排除项（查到了但不写）

- **本场演出的日期／票价／限购／主办方／开演时间**：沿用 055 的减面处理——Marvel 唯一的
  verified 演出是周杰伦墨尔本站，其演出日 2026-10-17 已过，写进正文会"发布即过期"，
  故本篇不绑定任何场次。
- **开门时间／该到几点／走哪个门**：官网自己只说"看活动页和你的票"，不给统一数字，
  因此一个数字都不替它编（004 当时即列为剔除项，本次复核仍然如此）。
- **官网 FAQ 里的 AFL 相关问答（General Admission 怎么坐、能不能换座位、Standing Room
  在 Level 1 内 concourse 后方）**：是球赛场景，与华语演唱会观众无关，整块不写。
- **场内饮水站／自带食物饮料／A3 包／雨伞不能撑开**：饮水站与雨伞是新信息，但本篇主线是
  手机票，塞进来会把两张 ledger 冲散；自带食物与 A3 包 004 已写满。留作后续角度。
- **Sensory Room／祈祷室／急救室／无障碍洗手间／Changing Places／轮椅陪同**：055 整篇已写，
  本篇一条不重复。
- **反社会行为举报短信号码 0427 767 768 与失物招领表单**：小红书文案不放外部联系方式
  （沿用 022／023／050／078）；举报号码另涉现场处置，不在本篇范围。
- **Super-Store 营业时间与店铺电话 (03) 9969 2682**：零售信息与观演无关，且不放外部
  联系方式。
- **禁烟禁电子烟政策（须扫票出场到场馆外 4m 以外吸烟）**：与"扫出／扫回"同源，但写进去
  会让 P3 那条从"票的机制"滑成"吸烟指引"，且涉及酒精不得带出的额外条款，整块不写。
- **场馆规格（屋顶 8 分钟开合／19,000㎡ 草皮／可移动座位内移 18m・15m／1500 块 IPTV 屏／
  4 万㎡ 屋顶集雨）**：屋顶 8 分钟 004 已写过一句；其余是一组完整的"场馆有多大"素材，
  足够单独成篇，本篇不挪用、留作 Marvel 第五讲的角度。
- **无障碍咨询邮箱 accessibility@marvelstadium.com.au**：055 已定"不落字面地址"，沿用。
- **官网 Special Events 页当日列出的其余场次**：在 `events.json` 中均非 `verified=true`，
  一处不点名、不暗示，连其场馆也不提。

## 渲染状态

- 模板: `cards/082/index.html`，复制自 `cards/001/index.html`（prompt 指定基准模板；
  本篇 4 张的结构与 001 一致，可逐块替换）。`<html data-theme="aushow">`、顶部 aushow
  主题色 token、整体 CSS 结构、字体、`.ticket`／`.ledger`／`issue-strip` 等组件样式
  全部原样保留，仅替换 `<title>` 与四个 `<section class="poster xhs">` 区块内文案；
  P2 由 001 的票根组件改为 ledger（场馆攻略不挂演出字段，沿用 004／027 做法）。
- 卡片数: 4 张 `<section class="poster xhs" id="xhs-01…04">`
- 渲染: 交由 `automation/render_card.py`（headless Chrome 逐张截图 + PIL 校验 1080×1440）。
  本次会话按 daily-xhs-prompt 第 0 节要求，未调用任何浏览器/截图工具。
