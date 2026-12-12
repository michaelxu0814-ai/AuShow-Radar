# 078 — Club Voltaire 50 座的剧场到底有多小（场馆攻略）

**选题类型**：场馆攻略（周六轮换位，2026-12-12 生成）
**场馆选择**：Club Voltaire（墨尔本 North Melbourne）——`data/events.json` 中
`verified=true` 条目「候场喜剧 Loadingzone Comedy 开放麦(墨尔本,常驻)」的 `venue`。

**取法**：按本栏目 055 写定的"最久没被写过"取法，8 座 verified 场馆上次被写的时间依次为
**Club Voltaire(050, 2026-10-10, 63 天前)**、Marvel Stadium(055, 10-17)、
Palais Theatre(058, 10-21)、Sydney Event Centre(061, 10-24)、
TikTok Entertainment Centre(067, 10-31)、ENGIE Stadium(071, 11-18)、
Margaret Court Arena(074, 11-21)、The Chippo Hotel(076, 12-02)——**Club Voltaire 最久，故取它**。
这是该馆的**第三讲**（023=怎么找到/怎么去，050=散场怎么回家，本篇=进去之后场内/视野）。

**角度（与 023／050 零重叠）**：023 写"进场前怎么找到/怎么去"（巷子楼上／50 席／57 路
Stop 11／火车站 17 分钟／路边停车），050 写"散场之后怎么回家"（57 路非通宵线／通宵只在
周五六／走去 North Melbourne 站／凌晨 1 点直达 Flinders Street）。两篇都没写过**这间房本身
有多大**。本篇用场馆官网 HIRE 页 DIMENSIONS 段第一次公开的四个数字（50 座＋吧台／房间
50㎡／舞台 6.5m×3m／层高 3-4m）回答"进去之后会看到什么、坐哪儿视野都好、到底有多小"，
"50 座"是 023 已写过的锚点，但**四个具体尺寸是首次写**。

**信源纪律**：场馆事实全部取自场馆官网（2026-12-12 curl 原文：首页／about／hire／
your-visit／contact 五页），逐条留 URL；主办方场次现状取自 Eventbrite 主办方页
（2026-12-12 curl）。**官方没写的一律不替它认**，官方自相矛盾的数字也不采信（见
"主动排除项"）。

**红线自查**：演出相关断言（演出名／场馆与地址／城市／售票平台／场次不固定）逐字取自
`events.json` 的 `verified=true` 条目；`date=null`、`price=null`、`time=19:00` 与
Eventbrite 历史场次打架，故**全文不给票价、不给开场时间、不给具体日期**，引导看
Eventbrite（沿用 023／050 处理）。未点名任何个人／账号，主办方社交账号 ID 不写。

## 标题（12字）

50座的剧场，到底有多小

## 正文（发帖文案，无外链）

在墨尔本看中文开放麦的朋友，Club Voltaire 这地方我写过两篇——一篇**怎么找到它**（North Melbourne 巷子里的楼上、50 席小剧场），一篇**散场怎么回家**（57 路深夜收车的事）。今天写最后一块拼图：**进去之后，那间房到底有多大。**

这些数字其实一直挂在官网的 HIRE 页上，只是没人当回事 👇

🪑 **50 座 + 一个吧台。** 官网原话 "intimate bar and 50 seat theatre space"——这家小剧场从 2003 年就开在这条 Raglan St 巷子里。
📐 **整间房 50㎡。** 官网 FLOOR DIMENSIONS / 50m²。
🎭 **舞台 6.5m × 3m。** 官网 STAGE MEASUREMENTS / 6.5m x 3m。
🏠 **层高 3–4m。** 官网 CEILING HEIGHT / 3-4m。

四个数字放一起，你大概就有画面了：**50㎡ 差不多就是一间大客厅，最后一排离舞台也就几米。** 这种小场基本没有"被前面挡住"这回事——全场都算"前排"。

⚠️ 但反过来，位子是真的少。官网自己写着：**"没售罄的场次，门口可以买票"**——反过来的意思就是，售罄了门口就没票。50 个位子，热门场次说没就没，别踩着开场时间去赌门口那几张。

🚫 具体开场时间照旧不写——这场的时间看 Eventbrite 上你那一场写几点，我不替你定一个"几点到"。

📍 也照旧说清楚：**今天（12-12）我查候场喜剧的 Eventbrite 主办方页，暂时没挂出在 Club Voltaire 的下一场开放麦。** 所以这篇是攻略，不约你今晚去——等场次重新挂出来，再按上面这套走。

评论区扣 1，私信发你候场喜剧的 Eventbrite 主办方页，有新场次我提醒你～ 澳华演出雷达帮你盯紧全澳华语演出。

#澳洲华人 #墨尔本 #脱口秀 #中文脱口秀 #开放麦 #墨尔本生活 #看演出攻略 #NorthMelbourne

## 卡片文案结构（3张，票根美学）

> 张数说明：prompt 建议场馆攻略类 2–3 张。本篇取 **3 张**，与 023／050（同场馆前两讲）
> 一致：封面／场内 4 条 ledger／收尾 CTA，三张都满，无空卡。四个尺寸是一组刚好 4 条的
> 清单，压成 2 张会把 ledger 挤成 8 行不可读。P3 保留账号档案里写死的固定 kicker
> 作品牌锚（与 050 完全一致）。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 场馆攻略 · Club Voltaire
- 大字标题: 50 座的剧场 / 到底有多小
- 副标题: 墨尔本 North Melbourne · 场内篇
- 说明: 官网把尺寸写出来了：50㎡ · 50 座 · 舞台 6.5×3m · 层高 3–4m。全部取自场馆官网。
- 底部条: North Melbourne · MEL — 进去之后的事
- 配图: 无（场馆攻略不挂任何演出海报，沿用 004／008／011／023／050 做法）

**P2 场内规格（ledger 4条）**
1. 50 座 + 吧台 — 官网原话 "intimate bar and 50 seat theatre space"；这家 2003 年就开在 Raglan St 巷子里
2. 房间 50㎡ — 官网 FLOOR DIMENSIONS / 50m²
3. 舞台 6.5m × 3m — 官网 STAGE MEASUREMENTS / 6.5m x 3m
4. 层高 3–4m — 官网 CEILING HEIGHT / 3-4m
- 收尾: 四个数字放一起：整间房就一个客厅大小，最后一排离舞台也就几米，基本没有"被前面挡"这回事；真正要防的是没座——官网自己写"没售罄的场次门口可买"，反过来说售罄就没门口票。
- 底部条: 来源 clubvoltaire.com.au — HIRE / DIMENSIONS

**P3 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 位子不多 / 早到才稳
- 正文: 50㎡、50 座、舞台 6.5×3m——官网把尺寸都写出来了。
- 补充: 开场时间照旧不给数字，看 Eventbrite 上你那一场写几点。今天(12-12)查候场喜剧主办方页，暂没挂出在 Club Voltaire 的下一场开放麦。评论区扣 1，私信发你候场喜剧的主办方页，有新场次我提醒你。
- 底部条: VOL. 078 — 简介里有完整演出日历

## 事实核查表

| 断言 | 判定 | 依据 | 备注 |
|---|---|---|---|
| 演出名「候场喜剧 Loadingzone Comedy 开放麦(墨尔本,常驻)」 | GREEN | `data/events.json` events[].title_zh，该条目 verified=true | 逐字复制 |
| 场馆 Club Voltaire，地址 1st Floor/14 Raglan St, North Melbourne | GREEN | 同上 events[].venue = "Club Voltaire, 1st Floor/14 Raglan St, North Melbourne" | 逐字复制；文案"巷子里的楼上"为 023 已核实事实的回指，非新增断言 |
| 城市 墨尔本 | GREEN | 同上 events[].city = "墨尔本" | 逐字复制 |
| 售票平台 Eventbrite | GREEN | 同上 events[].ticket_platform = "Eventbrite" | 正文不放外链 |
| 场次不固定（常驻,场次见Eventbrite） | GREEN | 同上 events[].recurrence = "常驻(场次见Eventbrite)" | 故全文不给任何日期，只给"看 Eventbrite 写几点"这个动作 |
| 50 座 + 吧台（"intimate bar and 50 seat theatre space"） | GREEN | 场馆官网 /about、/home、/hire 三页同一句原文 "Our intimate bar and 50 seat theatre space is located down the Raglan St laneway ..." — https://www.clubvoltaire.com.au/about (2026-12-12 curl) | 逐字引用英文原文；"吧台"为 intimate bar 的翻译 |
| 位于 Raglan St 巷子、自 2003 年运营至今 | GREEN | 同上 /about 页原句 "located down the Raglan St laneway ... since 2003" (2026-12-12 curl) | 023 已写过"巷子"，本篇仅作衔接 |
| 房间 50㎡ | GREEN | 场馆官网 /hire 页 DIMENSIONS 原文 "FLOOR DIMENSIONS / 50m²" — https://www.clubvoltaire.com.au/hire (2026-12-12 curl) | 逐字 |
| 舞台 6.5m × 3m | GREEN | 同上 /hire 页 "STAGE MEASUREMENTS / 6.5m x 3m" | 逐字 |
| 层高 3–4m | GREEN | 同上 /hire 页 "CEILING HEIGHT / 3-4m" | 逐字 |
| 官网写"没售罄的场次门口可买票" | GREEN | 场馆官网 /your-visit 页 Ticket Information 原文 "Tickets for shows that have not sold out will be available at the door for purchase." — https://www.clubvoltaire.com.au/your-visit (2026-12-12 curl) | 文案据此推出"售罄就没门口票"，是原文的等价反向读法 |
| 2026-12-12 候场喜剧 Eventbrite 主办方页未挂出在 Club Voltaire 的下一场开放麦 | GREEN | https://www.eventbrite.com/o/loadingzone-comedy-75417874333 (2026-12-12 curl：Upcoming 区仅两场，均非 Club Voltaire、均非开放麦；全页无 "Voltaire"/"Raglan" 字样) | 因此正文/P3 卡直说"暂没挂出下一场开放麦"，不暗示现在有票可买 |

FACT-AUDIT-STATUS: RED=0 CHECKED=12 SOURCES-CITED=12

**口径说明（非独立断言，不计入 CHECKED）**：
- "50㎡ 差不多一间大客厅／最后一排离舞台也就几米／全场都算前排"：是对官方尺寸的通俗
  换算与情绪化表达，非可独立核查的事实断言，故不计入 CHECKED、也不在正文里当成"官方数字"。

## 主动排除项（查到了但不写）

- **票价**：`events.json` 该条目 `price=null`，全文不给任何票价/入场费数字；开放麦的
  入场方式与费用以 Eventbrite 为准，超出 verified 范围不写。
- **开场时间／具体日期**：`time=19:00` 与 Eventbrite 历史场次（含下午场）打架（023／050
  已核），`date=null`，故全文不给"几点到／哪一天"数字，只给"看 Eventbrite"这个动作。
- **官网自述演出时段 "Wednesday to Sunday 7pm–11pm"**：页脚各页一致，但 /contact 页正文
  写的是 "7pm–10.30pm"，官网自己两个版本，且与候场喜剧历史场次冲突——沿用 050 处理，
  一处不写。
- **无障碍／电梯**：沿用 023／050，官网未提，不写。
- **交通细节（57 路 Stop 11／火车站 17 分钟 930 米／路边停车）**：023 已写满，本篇不重复。
- **场馆自营演出的订票渠道 Trybooking**（/your-visit ONLINE 段："through Trybooking"）：
  候场喜剧走 Eventbrite（events.json `ticket_platform`），Trybooking 针对场馆自营场次，
  为免与 verified 口径冲突，本篇不写 Trybooking。
- **官网 /shows 页正在卖的场次（12 Dec 起 Shyam Rangeela、Sunday Night Comedy 等）与
  候场喜剧主办方页的步惊云两场**：全部非 verified，一处不写，连它们用的场馆也不提。
- **场馆电话 0438 001 391／邮箱 marketing@clubvoltaire.com.au**：小红书文案不放外部
  联系方式（沿用 022／023／050）。
- **场馆 owner／团队人名（Lindsay Saddington、Mikki Michelle）**：不写具体人名。

## 渲染状态

- 模板: `cards/078/index.html`，复制自 `cards/050/index.html`（同场馆、同为 3 张纯文字
  版式，且 `<head>` 与 `cards/001/index.html` 逐字一致、仅 `<title>` 不同——050 生成时
  已 diff 确认，本次沿用同一结论）。`<html data-theme="aushow">`、主题色 token、字体、
  `.ledger`／`issue-strip` 等组件样式全部原样保留，仅替换 `<title>` 与三个
  `<section class="poster xhs">` 区块内文案。
- 卡片数: 3 张 `<section class="poster xhs" id="xhs-01…03">`
- 渲染: 交由 `automation/render_card.py`（headless Chrome 逐张截图 + PIL 校验 1080×1440）。
  本次会话按 daily-xhs-prompt 第 0 节要求，未调用任何浏览器/截图工具。
