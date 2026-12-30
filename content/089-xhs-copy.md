# 089 — Sydney Event Centre 进门那一关（场馆攻略）

**选题类型**：场馆攻略（周三轮换位，2026-12-30 生成）
**场馆选择**：Sydney Event Centre（The Star，悉尼 Pyrmont）——它是 `data/events.json` 中
`verified=true` 条目「袁娅维 TIA RAY「月亮撒野」世界巡演 悉尼站」的 `venue`
（`"Sydney Event Centre (The Star), Pyrmont"`）。按本栏目 055 写定的"最久没被写过"取法，
8 座 verified 场馆上次被写的时间依次为：**Sydney Event Centre(061, 2026-10-24, 67 天前)**、
TikTok Entertainment Centre(067, 10-31)、ENGIE Stadium(071, 11-18)、
Margaret Court Arena(084, 12-23，第二次为 074, 11-21)、Chippo Hotel(076, 12-02)、
Club Voltaire(078, 12-12)、Marvel Stadium(082, 12-16)、Palais Theatre(086, 12-26)——
**Sydney Event Centre 最久，故取它**。这是该馆的**第三讲**（前两讲 034、061）。

**角度（与 034／061 零重叠）**：
- 034 ＝「**怎么到、怎么进这栋楼**」：轻轨／渡轮／公交／步行四条线，加"场馆在 Level 3 顶楼、
  赌场区 18+、出票认 Ticketmaster、先找对大楼"。
- 061 ＝「**开车与停车**」：折扣车场、优惠码、牌价对比、限高、无障碍停车、落客区。
- **089 ＝「进门那一关：这馆的规矩谁定、票认哪一家、什么会被门口拦下、迟到会怎样」**。
  034 与 061 的核查表里都把"场馆自身的入场规则／禁带清单"**明文列为主动排除项**（034 因
  `star.com.au` 场馆页 JS 渲染拿不到，061 因角度在车上不展开），本篇把这块补上。

**本篇信源为全新一手源（88 篇前作零命中）**：本次复核发现该馆的入场规则不在场馆站点上，而在
运营方 **Foundation Theatres** 的 `conditions-of-entry` 页；场馆站点新增的 `/visit` 页正是
指向该页（"When visiting our venue, you will comply by the Conditions of Entry current at the
time of the performance you are attending."）。本次会话 grep 全部 88 篇确认：
`foundationtheatres`、`Companion Animals Act`、`exclusion notice`、`寿司`、"发光"
**全库 0 命中**——这一页此前从未被本号任何一篇使用过。全篇场馆事实逐条取自该页原文
（2026-12-30 当日 `maxAge:0` 实时抓取，非缓存）＋场馆官网首页/Visit 页。

**本次复核发现的两处官网变动（均已核实，处理见下）**：
1. **票务口径变了**：061 当时引用场馆官网首页原话 "Our Ticketing partner is Ticketmaster."，
   **今日该句已不在官网首页**（首页与 `/getting-here` 两页今日全文均无任何票务方表述）。
   现行口径在 Conditions of Entry 的 Ticketing 段：Capitol／Sydney Lyric／Foundry 三家统一写
   Ticketmaster，**写到 Sydney Event Centre 时只针对单个场次写明授权方是 Ticketek**，
   未给该馆"全馆统一"的票务方。**这是本篇的主线**。为稳妥，正文只陈述该页**今日的原文结构**
   （哪几家写 Ticketmaster、本馆按场次写），**不断言"官网改过口径"**（过往页面状态只有本号
   061 的自有记录可依，不足以作公开断言），历史对比只留在本核查文档里。
2. **停车折扣价已按预告上调**：061 写的 "$14、2026-11-01 起涨到 $16" 今日已兑现——
   `/getting-here` 现行原文为 "promo code LYRIC and receive a discounted rate of $16*"。
   该事实**不写进正文**：停车是 061 的整篇角度，写进来就是重叠。仅记录在此备查。
   （另：`/getting-here` 今日把公交写成 "378 或 501"，034 当时按第三方 Moovit 写的是
   389／443／501，同属 061 角度范围，本篇一并不写。）

**红线自查**：
- 全篇**零引用**任何单场演出的字段：不写任何演出名／日期／开演时间／票价／主办方／限购。
  该馆在 verified 池里唯一的演出（袁娅维悉尼站 2026-08-22）**已过期**，按 030／034／043／
  061／084／086 已确立的先例，**不锚定任何演出**，只写场馆自身 evergreen 规则。
- **关于 Ticketek 那一句的处理**：Conditions of Entry 原文是把授权票务方挂在该馆一个具体
  在售场次上的。该场次在 `data/events.json` 中**不是 `verified=true`**，因此正文
  **不写它的名字、不写日期、不写票价、不作任何推荐或暗示**，只陈述"官网没有给本馆写全馆
  统一票务方，而是针对单个场次写明授权方是 Ticketek"这一**场馆票务规则结构**。读者拿到的
  动作是"认你那一场的官方售票页"，不是任何一场演出的信息。
- 文中出现的 Capitol Theatre／Sydney Lyric／Foundry Theatre 是**场馆名**（引自官网对运营方
  在营场馆的列举），不是演出名。
- 不点名任何个人／账号；防诈口径沿用账号档案"官方渠道的票价和出票方式永远是唯一标准"。
- 034 已写过的"赌场区 18+""场馆在 Level 3 顶楼"**本篇不重复、也不改写**。

## 标题（12字）

这馆的官方票务，按场次定

## 正文（发帖文案，无外链）

悉尼 The Star 里的 Sydney Event Centre，有件事很多人搞反了——**这馆的入场规矩不在 The Star 那边，在运营方 Foundation Theatres 手上**（同一家还运营 Capitol Theatre、Sydney Lyric、Foundry Theatre）。今天把官方那一页 Conditions of Entry 从头读完，捡出最容易踩的几条 👇

🎟️ **票务别照着"场馆"记，要照着"场次"记**
官方这一页写得很明白：Capitol Theatre、Sydney Lyric、Foundry Theatre 三家，唯一授权票务方统一写 **Ticketmaster**；但写到 Sydney Event Centre 时，官网**没有给"全馆统一"的票务方**，而是针对单个场次写明授权方是 **Ticketek**。
所以来这馆看演出，**别默认整馆认哪一家，认你那一场自己的官方售票页**。

⚠️ 同一页还有一句很硬的话：**不是从场馆官方票务方那里买的票，场馆没有义务认**（原话 no obligation to honour）。而且**因违规被拒绝入场、或被请出场馆的，票不退不换**（法律另有要求的除外）。老规矩——官方渠道的票价和出票方式，永远是唯一标准。

🎒 **门口会拦下什么**
· 观众厅**只准带小包**；大包、婴儿车、推车要么放在场外，要么寄存。
· 寄存丢了**场馆不负责**；遗留物品只保管 **30 天**，过期处理掉。
· 门口**可能查包**，**拒绝查包就可能被拒绝入场**。
· 明令禁带：专业相机与录影设备（含三脚架、无人机）、激光笔、刀具枪械等武器、违法物质、会挡住过道与出口的东西。

✨ **会发光的东西，进场得关掉**
官方原话：会发光的衣服、首饰、配饰、鞋子，在馆内**必须关掉或取下**，并建议**干脆别穿来**。准备发光应援物的提前看这条。另外演出中**帽子要摘**；发型或头饰挡住旁边观众视线的，可能被请去换个座位。

🍜 **吃喝这一关最细**
· 全场**无现金**，只收信用卡／借记卡。
· **热食一律不准**：派、薯条、热狗、外带餐都在内。
· 有味道或容易弄脏的冷食也不行——官网**点名寿司和沙拉**。
· **热饮不行**；没有盖紧盖子的饮料不行，**有盖的可以带进去**。
· 观众厅**不准玻璃**，所以你的酒会先**被倒进塑料杯**再带进场。
· 酒不能自带、只能现场买现场喝、不能带走；官网还写了**每人最多供应 4 杯酒精饮料**（这句官网写到 "per person per" 就断了，是每场还是每轮没写明，以现场为准）。

⏰ **迟到最惨，这条最该记**
官方写明：迟到的观众**先在前厅等**，由工作人员判断合适时机才放进观众厅；**座位可能因此被调换**；**票面开演时间还没就座的，有可能直接被拒绝入场**。另外必须坐票面指定的那个座位，不肯回座的会被请出去。

两条冷知识收尾：
① 动物只认导盲犬、助听犬与服务犬（官方按 NSW《Companion Animals Act 1998》定义），且**要佩戴识别背心或牵引带**。
② 持 Companion Card 的免费陪同票，要**演出当天**到场馆 Box Office 领，**持卡人本人须到场并出示卡**。

评论区扣 1，私信发你这份 Sydney Event Centre 进场清单，还有后续开票提醒～ 澳华演出雷达帮你盯紧全澳华语演出。

#澳洲华人 #悉尼 #看演出 #TheStar #Pyrmont #悉尼演出 #演唱会攻略 #入场须知

## 卡片文案结构（5张，票根美学）

> 张数说明：场馆攻略类建议 2–3 张，本篇用 5 张的理由与 086 同构且成立：官方那一页本身分
> 「票务／包与禁带／馆内行为／吃喝／入场与迟到」五段，本篇按读者动线压成四块实体内容
> （票这一关／门口拦什么／门里四条／迟到那一关并入门里块）——**每块都是满的、互不重叠**，
> P1 封面与 P5 CTA 是账号档案里写死的品牌结构（P5 固定 kicker 作品牌锚）。无空卡、无凑数卡。

**P1 封面**
- issue-row: AuShow · 澳华演出雷达
- kicker: 场馆攻略 · Sydney Event Centre
- 大字标题: 这馆的官方票务 / 按场次定
- 副标题: 悉尼 Pyrmont · 官方入场条款篇
- 说明: 入场规矩不在 The Star 那边，在运营方 Foundation Theatres 的 Conditions of Entry 上。
  官网三家姐妹剧院统一写 Ticketmaster，写到这馆只按场次写。
- 底部条: 悉尼 Pyrmont — 官方那一页逐条读完
- 配图: 无（场馆攻略不挂任何演出海报，避免"海报张冠李戴"复发）

**P2 票这一关（ledger 4条）**
1. 规矩谁定 — 这馆的入场条款由运营方 Foundation Theatres 发布；官网写明同一套条款同时管 Capitol Theatre、Sydney Lyric、Foundry Theatre 和 Sydney Event Centre
2. 票务按场次认 — 官网：Capitol／Sydney Lyric／Foundry 三家唯一授权票务方统一写 Ticketmaster；写到本馆时未给"全馆统一"票务方，只针对单个场次写明授权方是 Ticketek
3. 非官方票务方的票不保证认 — 官网原话：场馆没有义务承认从官方票务方以外的卖家买到的票（no obligation to honour）
4. 被拒入场不退票 — 官网：因违反入场条款被拒绝入场或被请出场馆的，票不退不换（法律另有要求的除外）；买优惠票的须能出示优惠资格证明
- body: 结论只有一句：别按"场馆"记票务方，按你那一场的官方售票页认。官方渠道的票价和出票方式永远是唯一标准。
- 底部条: 来源 foundationtheatres.com.au/conditions-of-entry

**P3 门口会拦下什么（ledger 4条）**
1. 观众厅只准小包 — 官网：大包、婴儿车、推车放场外，或寄存到 cloakroom
2. 寄存不担责 · 只存 30 天 — 官网：寄存物品丢失或损坏场馆不负责；遗留物保管 30 天，过期未取即处理
3. 拒绝查包＝可能被拒入场 — 官网：所有入场观众都可能被查包，拒绝查包可被拒绝入场
4. 明令禁带 — 专业相机与录影设备（含三脚架、无人机）、激光笔、刀具枪械等武器、违法物质、会挡住过道与出入口的物品
- body: 带常用药（肾上腺素笔、胰岛素笔、注射器一类）或体内有起搏器等植入装置的，官网要求**到场时主动告知工作人员**。
- 底部条: 来源 Conditions of Entry · Bags & Personal Belongings

**P4 门里这 4 条最容易踩（ledger 4条）**
1. 发光的要关掉 — 官网：会发光的衣服、首饰、配饰、鞋子进馆必须关闭或取下，并建议别穿来；演出中帽子要摘，发型或头饰挡住他人视线可能被请去换座
2. 无现金 — 官网：场馆全面无现金，只收信用卡／借记卡
3. 吃喝清单 — 禁热食（派／薯条／热狗／外带）；禁有味或易弄脏的冷食，官网点名寿司和沙拉；禁热饮；无紧盖饮料不可带入、有盖可以；观众厅禁玻璃，酒会被倒进塑料杯；酒不得自带、只能现场买现场喝、不得带离；每人最多供应 4 杯酒精饮料
4. 迟到先在前厅等 — 官网：迟到者先在前厅等候，由工作人员判断时机才放入观众厅；座位可能因此被调换；票面开演时间未就座的可能被拒绝入场；且必须坐票面指定座位
- body: "4 杯"那句官网写到 "per person per" 就断了，是每场还是每轮未写明，以现场为准。另：官网提示演出可能含烟雾、频闪灯光、强烈噪音与明暗变化。
- 底部条: 来源 Conditions of Entry · Food and Beverage / Admission

**P5 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 票认对那一家 / 门才进得去
- 正文: 票务按场次认、非官方渠道的票不保证认、迟到可能被拒入场、发光应援物进场要关掉。
- body: 官方那一页写明"以你所看那一场演出当时生效的版本为准"——条款会改，出发前再上官方核一次。协助犬只认导盲／助听／服务犬且要佩戴识别背心；Companion Card 的免费陪同票要演出当天到 Box Office 领、持卡人须到场出示卡。评论区扣 1，私信发你这份 Sydney Event Centre 进场清单，还有后续开票提醒。
- 底部条: Vol. 089 — 简介里有完整演出日历

## 事实核查表

| 断言 | 判定 | 依据 | 备注 |
|---|---|---|---|
| 场馆名 Sydney Event Centre，位于 The Star，悉尼 Pyrmont | GREEN | `events.json` 袁娅维悉尼站 `venue`="Sydney Event Centre (The Star), Pyrmont"；场馆官网首页（https://www.eventcentresydney.com.au/ ，"Sydney Event Centre at The Star Sydney…80 Pyrmont Street, Pyrmont NSW"，2026-12-30 实时抓取） | 与 `events.json` 逐字一致 |
| 运营方为 Foundation Theatres，同一家在营场馆还有 Capitol Theatre、Sydney Lyric、Foundry Theatre | GREEN | Conditions of Entry（https://www.foundationtheatres.com.au/conditions-of-entry ，"Our current venues are the Capitol Theatre, Sydney Lyric, Foundry Theatre and Sydney Event Centre (Venues)"）；场馆官网首页（"Operated by Foundation Theatres"） | 两页互证 |
| 该馆入场规则适用 Foundation Theatres 的 Conditions of Entry，且以观演当时生效版本为准 | GREEN | 场馆官网 Visit 页（https://www.eventcentresydney.com.au/visit ，"When visiting our venue, you will comply by the Conditions of Entry current at the time of the performance you are attending."）＋ CoE 页同义原话 | 场馆站点直接指向该页 |
| Capitol Theatre／Sydney Lyric／Foundry Theatre 的唯一授权票务方是 Ticketmaster | GREEN | CoE · Ticketing 原话："The only authorised ticketing partner for the Sydney Lyric, Capitol Theatre and Foundry Theatre is Ticketmaster." | 原话逐字；该句**未包含** Sydney Event Centre |
| 官网未给 Sydney Event Centre 写"全馆统一"票务方，而是针对单个场次写明授权方是 Ticketek | GREEN | CoE · Ticketing 原话：该页为本馆只写了一条场次级的授权票务方，写明为 Ticketek（"…at the Sydney Event Centre is Ticketek."），全页再无本馆的馆级票务方表述；场馆首页与 `/getting-here` 今日全文亦无票务方表述 | 正文只陈述该页**今日原文结构**，不断言"官网改过口径"；该场次非 `verified=true`，正文不写其名称/日期/票价 |
| 非场馆官方票务方处购得的票，场馆没有义务承认 | GREEN | CoE · Ticketing 原话："The Venues have no obligation to honour tickets that are purchased via ticket sellers other than the official ticketing partner of the Venue." | 与账号档案"官方渠道是唯一标准"口径一致 |
| 因违反入场条款被拒入场或被请出，票不退不换（法律另有要求除外） | GREEN | CoE · Admission 原话："If you are refused entry to or asked to leave the Venue, as a result of a breach of our conditions of entry, tickets will not be refunded or exchanged except as required by Law." | 原话逐字 |
| 买优惠票须能出示优惠资格证明，否则可被拒入场 | GREEN | CoE · Admission 原话："You cannot produce proof of your concession entitlement where a concession ticket has been purchased" | 原话逐字 |
| 观众厅只准带小包；大包／婴儿车／推车须放场外或寄存 | GREEN | CoE · Bags 原话："only small bags are permitted in the auditorium. Larger bags, strollers, prams, or other larger items should be left offsite, or if not possible, may be cloaked in the cloakroom." | 原话逐字；本篇不替官网补写任何尺寸数字（官网未给尺寸） |
| 寄存物品丢失／损坏场馆不负责；遗留物保管 30 天后处理 | GREEN | CoE · Bags 原话："the Venue will not be responsible for any loss or damage of the items. Any items that are left behind will be held for 30 days. If they remain uncollected after 30 days, they will be disposed of." | 原话逐字 |
| 可能对所有入场观众查包，拒绝查包可被拒入场 | GREEN | CoE · Bags 原话："Bag checks may be performed for all patrons entering the Venues. Refusal of bag check may result in denial of entry." | 原话逐字 |
| 禁带：专业相机与录影设备（含三脚架、无人机）、违法物质、刀枪等武器、激光笔、阻挡过道出入口的物品 | GREEN | CoE · Bags 禁带清单五条原话（professional cameras and recording devices…tripods, drones or similar／illegal or illicit substances／knives, guns and all other weapons／lasers and laser pointers／items that could impede or block aisles entrances and exits…） | 五条逐条对应，无增删 |
| 携带必备药品（肾上腺素笔／胰岛素笔／注射器）或有起搏器等植入装置的，须到场时告知工作人员 | GREEN | CoE · Bags 原话："If you have a medical condition that requires you to carry medication (i.e. Epi-Pens, insulin pens, syringes etc.) or if you have a medical insert such as a pacemaker, please let Venue staff know upon arrival." | 原话逐字 |
| 会发光的衣服／首饰／配饰／鞋子在馆内必须关闭或取下，官方建议别穿来 | GREEN | CoE · General 原话："Light emitting clothing, jewellery, accessories, or footwear must be switched off or removed in the Venue. We suggest such items are not worn to the theatre." | 原话逐字；88 篇前作"发光"零命中 |
| 演出中须摘帽；发型或头饰挡住他人视线可能被要求换座 | GREEN | CoE · General 原话："Hats must be removed during performances. If hairstyles or head dresses obstruct the view of surrounding patrons, you may be requested to relocate to a suitable seat…" | 原话逐字 |
| 场馆无现金，只收信用卡／借记卡 | GREEN | CoE · General 原话："Foundation Theatres Venues are cashless and only credit or debit cards will be accepted onsite." | 该条此前只对别的场馆写过（016 Margaret Court／058 Palais），本馆为首次 |
| 禁热食（派／薯条／热狗／外带餐）；禁有味或易弄脏的冷食，官网点名寿司与沙拉；禁热饮；无紧盖饮料不可带入、有盖可以 | GREEN | CoE · Food and Beverage 禁带清单原话（All hot food items…pies, chips, hot dogs, take-away food／Cold foods that have an odour or smell or are likely to cause a large mess, including sushi or salads／Hot drinks／Other drinks such as milkshakes or juices if they do not have a firm lid. If they have a lid they can be taken inside.） | 原话逐条；"寿司"88 篇前作零命中 |
| 观众厅不准玻璃，饮料会被转移到塑料杯后才能带入 | GREEN | CoE · Food and Beverage 原话："Our Venues do not allow glass within the auditorium. Therefore, your drink will be transferred to plastic before it can be taken to the auditorium." | 原话逐字 |
| 酒水不得自带，须现场购买、现场饮用，不得带离场馆 | GREEN | CoE · Food and Beverage 原话："All alcoholic beverages must be purchased and consumed on site. No alcoholic beverages can be brought into the Venue or taken offsite." | 原话逐字 |
| 每人最多供应 4 杯酒精饮料（官网原句在 "per person per" 处中断，未写明计量周期） | GREEN | CoE · Food and Beverage 原话："A maximum of four alcoholic drinks will be served per person per"（页面原文即在此处截断） | **官网原文不完整这一点已在正文与 P4 中显式标明**，不替官网补写"每场／每轮"，并写"以现场为准" |
| 迟到者先在前厅等候，由工作人员判断时机才入场；座位可能被调换；票面开演时间未就座可能被拒入场 | GREEN | CoE · Admission 原话："Any patron who is late for the performance will be asked to wait in the foyers and will only be permitted to the auditorium at a time deemed suitable by the Venue staff. Seating may be relocated as a result of late entry. You may be refused entry if you are not seated at the commencement time stipulated on your ticket." | 原话逐字 |
| 必须坐票面指定座位，不肯回座可被请离 | GREEN | CoE · Admission／Ticketing 原话："You refuse to remain in the seat designated on your Ticket"；"Patrons must only occupy the seat that is specified on their ticket." | 两处互证 |
| 动物仅限 NSW《Companion Animals Act 1998》定义的导盲犬、助听犬与服务犬，须佩戴识别背心或牵引带 | GREEN | CoE · General 原话："Animals, other than guide, hearing and service animals as defined under the Companion Animals Act 1998 (NSW) are not permitted at the Venue. Service animals must display a companion vest/lead for ease of identification." | 原话逐字；该法名 88 篇前作零命中 |
| 持 Companion Card 的免费陪同票须于演出当天到场馆 Box Office 领取，持卡人须到场并出示卡 | GREEN | CoE · Ticketing 原话："Patrons who have been issued with a complimentary companion card ticket must collect the ticket from the Venue's Ticket Box Office on the day of the event. The holder of the Government issued Companion Card must be in attendance. The holder must present their Companion Card at the Box Office…" | 原话逐字；与 086（Palais／墨尔本，当晚于 Box Office 出示）为不同场馆不同口径，本篇按本馆原文写"演出当天" |
| 演出可能含烟雾、频闪灯光、强烈噪音与明暗变化 | GREEN | CoE · General 原话："Many of the productions presented within our Venues include smoke, strobe lighting, strong language, loud noises and varying lighting levels." | 原话逐字（"strong language"属内容提示，正文未写，不作断言） |

**主动排除项（查不到官方依据／属别篇角度／触红线，一律不写）**：

- **停车折扣已从 $14 涨到 $16**——今日 `/getting-here` 原文为 "discounted rate of $16*"，
  061 预告的 2026-11-01 涨价已兑现。**属 061 的整篇角度，写进来就是重叠，正文不写**，
  仅在本文档"官网变动"段记录备查。
- **公交线路今日官网写 378／501**——034 当时按第三方 Moovit 写 389／443／501。同属交通角度
  （034／061 已覆盖），本篇不写、也不在正文更正。
- **"官网改过票务口径"这一历史断言**——过往页面状态只有本号 061 的自有记录可依，不足以作
  公开断言；正文只写该页**今日的原文结构**。
- **那一个被官网写明由 Ticketek 出票的场次本身**——在 `data/events.json` 中非 `verified=true`，
  按红线**不写名称／日期／票价／不作推荐或暗示**。
- **场馆自身入场年龄、容量、座位区、视野**——沿用 034／061 的排除（官方无统一口径；034 已
  写过的"赌场区 18+"本篇不重复）。
- **寄存费用、Box Office 位置与营业时间、门禁开放时间**——CoE 页未写，别处仅第三方转述，不写。
- **包的具体尺寸上限**——官网只写 "small bags"，未给任何数字，不替官网补一个。
- **"The Star 发出的 exclusion notice 持有人不得入场"**——CoE 页确有此条，但涉及个人禁入身份，
  与本号防诈红线"不点名具体个人"相邻，且对普通读者无可执行动作，正文不写。
- **Ticketmaster／Ticketek 各自的 Purchase Policy 细则**——CoE 页只给外链，细则属票务方页面，
  本篇不展开（046／088 等防骗篇已另行覆盖转票条款）。
- **任何具体华语演出的名称／日期／票价**——该馆在 verified 池里唯一的演出已过期，其余同馆
  条目均非 `verified=true`，按红线一律不写。

FACT-AUDIT-STATUS: RED=0 CHECKED=25 SOURCES-CITED=25

## 渲染状态

- 模板: `cards/089/index.html`，复制自 `cards/086/index.html`。选 086 而非 001 作为基底的
  原因：086 是同一模板链上最新的一份场馆攻略（纯文字、无 `frame-img` 演出海报、5 张卡），
  已带全部已验证修正；本篇同为无海报的纯文字选题、同样 5 张卡，只需替换 poster 区块内的
  文案。`<html data-theme="aushow">`、主题色 token、字体、`.ticket`/`.ledger`/`issue-strip`
  组件样式、WebGL 背景脚本全部原样保留，仅替换 5 个 poster 区块内的文案与 `<title>`。
- 卡片数: 5 张 `<section class="poster xhs" id="xhs-01…05">`，编号从 01 起连续。
- 渲染: 交由 `automation/render_card.py`（headless Chrome 逐张截图 + PIL 校验 1080×1440）。
  本次会话按 daily-xhs-prompt 第 0 节要求，未调用任何浏览器/截图工具。
