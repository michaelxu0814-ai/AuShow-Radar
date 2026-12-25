# 085 — 骗你的人，用的是你朋友的号（转票防骗指南）

**选题类型**：转票防骗指南（**⚠️ 临时顶替周五「单场演出安利」档，非轮换表变更**）
**信源条目**：不依赖 `data/events.json`——本篇只讲**模式与官方口径**，全篇**零处**引用任何
单场演出的日期／场馆／票价／平台／主办方，因此不消耗 verified 池。

## ⚠️ 本篇为顶替稿：周五档原定「单场演出安利」今日无法成立

按轮换表，2026-12-25（周五）应出「单场演出安利」。**今日核实后判定该栏目整体不可写**，
原因是 verified 池可用条目已归零（**延续 12-24 那条 OPEN，非新故障**）：

- `data/events.json` 仍为 8 条 `verified=true`，**6 条演出日已过**（周杰伦墨 10-17／周杰伦悉
  11-21／袁娅维 08-20、08-22／AKMU 09-18、09-20），`status` 仍挂 `on_sale` 属字段失真；
- **Rolling Donkey 每周二开放麦已停办**——本号 006／022／032／042／054／073／077／080 八篇
  依赖的唯一常驻底料。今日实时抓取（curl HTTP 200，非缓存）：售票页 JSON-LD
  `"endDate":"2026-12-22T21:30:00+11:00"`（最后一场为上周二），页面状态
  `salesStatus:"sales_ended"`、文案 **Sales Ended**、`nextAvailableSession:null`、
  `offersSchema:[]`；主办方页 `/o/rolling-donkey-114740412691` 交叉复核
  `upcomingEventsTotal:0`、`upcomingEventsFailed:false`、文案 **No upcoming events**。
  两个官方页互证**无任何后续场次**；
- **Loadingzone 开放麦字段漂移仍未修**：该厂牌主办方页今日 `upcomingEventsTotal:2`，但两场
  均为 2027-02 的**专场**（The Capitol, Melbourne 02-14／Wesley Conference Centre, Sydney
  02-19，后者已 `sold_out`），与 JSON 记的 `venue="Club Voltaire…"`／`time="19:00"` 对不上；
  12-24 那条 OPEN 里时效性最强的 12-24 Box Hill 场次**今日已过**。照 JSON 写会写错场馆，
  照页面写超出 verified 范围，整条仍不可写。

把已停办的周场写成"每周二都有，去看吧"，等于让读者按清单去一个已经没有场次的场子——
是本号头号红线。故**不硬凑单场安利**，改出本栏目（结构上不依赖 verified 池）保住当周发布量。
**此为一次性顶替，轮换表未改动**；需用户裁决是否认可该处理。已记 EXCEPTIONS.md OPEN。

**与 26 篇前作的差异（避免同选题重复）**：
前 26 篇（003／007／012／013／017／019／024／026／031／033／039／044／046／051／052／056／
057／062／063／068／069／070／075／079／081／083）**全部建立在一个共同前提上：对方是需要你
去识别的人**——他诚不诚实、页面真不真、票能不能转、价格合不合法、钱走哪条通道、账号安不
安全、他要什么、是不是那一张、来路干不干净、谁能替你验、钱到账后会不会被划回。

本篇第一次写**对方通过了全部识别**：账号是真的，不是仿号也不是新号；人是你认识的，往上
翻有历史聊天。前 26 篇教的方法在这里**一条都用不上**，因为被攻破的不是你的判断力，
**是你朋友的密码**。

- **与 063 的边界（最接近的一篇）**：063 写骗子要的是**你的**账户，你是被攻陷的目标；本篇
  里被攻陷的是**第三方**（你朋友），你是名单上的下一个，自己的账号自始至终安全。
- **与 024 的边界**：024 写"对方还在回你消息 ≠ 没被骗"，让人误判的是**对方的回应速度**；
  本篇让人误判的是**对方的身份**，而且这个身份是真的——不是伪装通过了检验，是检验对象本身
  就是真的。
- **与 069／081 的边界**：069／081 的争点都是**票**（是不是那一张／验不验得出真假），本篇的
  票根本不存在，官方原文写明"tickets don't exist"。
- **与 007／056 的边界**：007／056 让你去核页面与演出是否真实存在；本篇的演出是真的、
  票页是真的，假的只有"手上有票的那个人"。

**红线自查**：全篇不点名任何具体个人、账号、卖家或二级转售平台；被攻陷账号一律写成"你朋友
的号"这一**模式**，不举任何实例。提到的机构只有 ACCC／Scamwatch（国家反诈中心）的**公开
官方页**，均为正面指路性质。**不写"社交媒体不安全"**，只写官方原文写明的那条路径。原始
官方警告绑定某次大型巡演澳洲站，**正文一律不写该艺人／巡演名**（避免让读者读成"某艺人的票
都是假的"），仅在下方核查表中标明出处 URL。全篇不含任何演出的日期／场馆／票价断言。

**主动设限**：不写被骗金额统计、报案数、发生概率（沿 083 口径，且原始数字为 2024-01、绑定
单一巡演，今日引用会被读成当下量级）。不写"怎么从技术上判断一个账号是否被盗"（无官方依据）。
不写支付通道该用哪个（那是 052 的题；且 083 已写明"到账仍可能被 reversal"，并列会自相矛盾）。
不承诺"换渠道核实过就 100% 安全"，只写官方规则本身。

## 标题（13字）

骗你的人，用的是你朋友的号

## 正文（发帖文案，无外链）

前二十六篇防骗，我们教的全是"怎么看对方"：页面真不真、价格合不合法、钱走哪条通道、账号安
不安全。这一篇要讲的情况，上面那些方法**一条都用不上**——因为对方没有问题。

账号是真的，不是仿号也不是新注册的号。人是你认识的，往上翻聊天记录，去年你们还一起吃过饭。

国家反诈中心（National Anti-Scam Centre）在一次大型巡演澳洲站之前发出的警告，把这条路径写
得很直白：骗子**攻陷社交媒体账号，然后把假票卖给这个账号的好友列表**。ACCC 副主席在同一份
通报里说得更重——买社媒上的票要三思，"**即便它来自一个你信任的朋友或社群页面**"。

官方对这套话术的描述，熟悉得让人心里一紧：你收到一条消息，来自"**一个你以为你认识的人**"；
对方有个去不成演出的理由，票"按原价"转给你；再用"需求很高、很多人在问"催你马上转钱。有时
还会多要一笔——官方原话是"与**把票改成你的名字**相关的额外费用"。

钱转过去之后，票不会来，人也不会再回你。然后你才知道，朋友的号被盗了，票**从一开始就不
存在**。

被攻破的不是你的判断力，是你朋友的密码。

所以官方给的那一步，不是"再看看对方靠不靠谱"，而是**换一个渠道去找你朋友本人**——打电话、
当面问、走另一个 App。别在那个对话框里确认，因为那个对话框现在不归你朋友管。官方那句
"Think"问得很好：你真的知道你在跟谁说话吗？你朋友的号，会不会已经被盗了？

还有一句，官方在两个页面上各写了一遍：**买票最安全的方式，是通过官方授权的售票方**。

想要这份"朋友转票核验三步"的，评论区扣 1，私信发你，顺便帮你盯着后面的开票提醒～

#澳洲演唱会 #转票防骗 #澳洲华人 #留学生避坑

## 卡片文案结构（4张，票根美学）

**P1 封面**（防骗类不使用任何演出海报）
- kicker: 防骗指南 · 熟人篇
- 大字标题: 骗你的人 / 用的是你朋友的号
- 副标题: 前二十六篇都在教你看对方 · 这篇的对方没有问题
- 说明: 国家反诈中心官方警告：骗子攻陷社交媒体账号，把假票卖给这个账号的好友列表——账号是真的，人是你认识的，被攻破的是你朋友的密码。
- 底部条: 只讲模式 不点名 — 依 ACCC／Scamwatch 官方页

**P2 官方原文（ledger 4条）**
1. 卖给"好友列表" — 官方：骗子攻陷社交媒体账号，向该账号的好友列表兜售假票
2. 真账号才显得可信 — 官方：骗子攻陷真实账号以显得合法，骗走信任他们的朋友与熟人
3. 连"你信任的"也要三思 — ACCC 副主席：买社媒上的票要三思，即便它来自你信任的朋友或社群页面
4. 冒充的是"你以为你认识的人" — 官方描述：你收到一条消息，或看到一个帖子，来自一个你以为你认识的人
- 底部条: 国家反诈中心通报 — 原文逐条对照

**P3 套路三件套 + 唯一有用的一步（ledger 3条）**
1. 去不成的理由 + 原价转 — 官方：对方有个去不成演出的理由，票"按原价"转让
2. 催你 — 官方：以"需求很高"制造紧迫、催你马上转钱；官方 Stop 一条写着别急着行动
3. 改名费 — 官方：骗子可能再要一笔"与把票改成你的名字相关的额外费用"
- 收尾: 官方给的那一步是——换一个渠道独立联系你朋友本人核实。别在那个对话框里确认，它现在不归他管。
- 底部条: 最安全的方式 — 通过官方授权的售票方购票

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 被攻破的 / 不是你的判断
- 正文: 评论区扣 1，私信发你这份"朋友转票核验三步"，还有后续开票提醒。
- 底部条: VOL. 085 — 简介里有完整演出日历

## 事实核查表

本篇不引用 `data/events.json` 任何演出字段。外部依据为两个一手官方页，均于 **2026-12-25
当日 scrape 成功（HTTP 200）**：
- **ACCC 通报**（下表简称"ACCC 通报"）：`https://www.accc.gov.au/media-release/swifties-beware-scammers-are-in-their-cruel-summer-era`
- **Scamwatch 警报**（下表简称"Scamwatch 警报"）：`https://www.scamwatch.gov.au/about-us/news-and-alerts/scam-alert-taylor-swift-tickets`
- **Scamwatch 真实案例页**（下表简称"案例页"）：`https://www.scamwatch.gov.au/protect-yourself/real-life-stories/scam-victims-tell-us-their-stories/unusual-payment-scam-i-lost-300-to-a-facebook-ticket-seller`

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | 骗子攻陷社交媒体账号，把假票卖给该账号的"好友列表" | GREEN | ACCC 通报原文 "a recent spike in reports of scammers compromising social media accounts to sell fake Taylor Swift tickets to the hacked account's friends list" |
| 2 | 该警告由国家反诈中心（National Anti-Scam Centre）发出 | GREEN | ACCC 通报原文 "The National Anti-Scam Centre's warning follows…" |
| 3 | 官方提醒"即便来自一个你信任的朋友或社群页面"也要三思 | GREEN | ACCC 通报 ACCC 副主席引语原文 "think twice before seeking to buy a ticket on social media, even if it's from a friend or community page you trust" |
| 4 | 骗子攻陷"真实账号"以显得合法，骗的是信任他们的朋友与熟人 | GREEN | ACCC 通报原文 "scammers have been hacking genuine accounts to appear legitimate and are tricking trusting friends or connections into buying … tickets that don't exist" |
| 5 | 消息来自"一个你以为你认识的人" | GREEN | Scamwatch 警报 How to spot 原文 "You receive a social media message or see a post offering … tickets for sale from someone you think you know." |
| 6 | 骗子已接管你认识的那个人的社媒档案，并使用其联系人列表 | GREEN | Scamwatch 警报 How the scam works 原文 "Scammers have taken over the social media profile of the friend or person you know. They are now pretending to be the friend or acquaintance."／"the scammer has used their contact list" |
| 7 | 话术含"去不成演出的理由 + 按原价转" | GREEN | Scamwatch 警报原文 "They might have a story about why they can't go to the concert and are selling the tickets 'at cost'."；ACCC 通报同义段 "includes a story about why the person can't go to the concert and is offering to sell the tickets \"at cost\"" |
| 8 | 话术含"以高需求催你快点转钱" | GREEN | Scamwatch 警报原文 "They may try to rush you to buy the tickets and transfer them money, referring to the high demand for tickets."；ACCC 通报同义段 "Scammers may try and rush you to purchase the tickets and transfer money by referring to the high demand for the tickets." |
| 9 | 可能加收"与把票改成你的名字相关的额外费用" | GREEN | ACCC 通报原文 "The scammer may ask you to pay an additional fee related to changing the ticket to your name."；Scamwatch 警报同义段 "the scammer may ask for extra fees to change the name on the ticket" |
| 10 | 付款后收不到票、对方失联，事后才得知朋友账号被盗 | GREEN | Scamwatch 警报原文 "Once you've paid the money, you don't receive a ticket or any more contact from the scammer. You find out your friend or acquaintance's social media profile has been hacked…" |
| 11 | 票从一开始就不存在 | GREEN | Scamwatch 警报原文 "The tickets don't exist."；ACCC 通报 "tickets that don't exist" |
| 12 | 官方给的核实动作是"换一个渠道独立联系你朋友本人" | GREEN | ACCC 通报原文 "Independently contact your friend – via a different channel – and check it's legit."；Scamwatch 警报同义段 "Independently contact your friend through a different channel to check it's real." |
| 13 | 官方 Think 一条即"你真的知道在跟谁说话吗／朋友的号会不会被盗" | GREEN | ACCC 通报原文 "Think – ask yourself if you really know who you are communicating with? Could the social media post or message be fake? Could your friends account be hacked?" |
| 14 | 官方 Stop 一条提醒"别急着行动"，骗子会制造紧迫感 | GREEN | ACCC 通报原文 "Stop – take your time before giving money or personal information. Scammers will create a sense of urgency … Don't rush to act." |
| 15 | 买票最安全的方式是通过官方授权的售票方（官方在两个页面各写一遍） | GREEN | ACCC 通报原文 "The safest course is to buy tickets from an authorised ticket seller."；Scamwatch 警报原文 "The safest way to buy tickets is from an authorised ticket seller."；案例页另写 "Buy tickets from an authorised retailer — this is the safest option." |
| 16 | 官方不建议在社交媒体上买票 | GREEN | ACCC 通报原文 "If you are considering an offer on social media (and we don't advise you do)…"；案例页 "Be cautious about purchasing tickets online through social media from people you don't know." |
| 17 | 本篇零引用 `data/events.json` 演出字段 | GREEN | 自查：正文与四张卡片均不含任何演出名／日期／场馆／票价／购票平台／主办方；不消耗 verified 池 |

**剔除项（未写入文案）**：
- 🔴 **报案数与损失金额**（ACCC 通报原文 "273 reports"、"over $135,000"、NSW "114 reports,
  $54,645"、VIC "96 reports, $53,607"）——沿 083 口径不写统计数字；且该组数字为 2024-01、
  绑定单一巡演，今日引用会被读成当下量级。
- 🔴 **具体艺人／巡演名**——原始警告绑定该巡演澳洲站，正文写出会让读者读成"某艺人的票都是
  假的"。仅在核查表 URL 中出现。
- 🔴 **"the authorised reseller, Ticketek Marketplace"**（ACCC 通报原文）——该指定只针对该次
  巡演，不可推广成"所有演出的官方转售入口"，文案只写"官方授权的售票方"。
- 🔴 **"用 PayPal 或 Apple／Google Pay 更安全"这条官方 tip**——属支付通道题（052 已写），且
  083 已依 PayPal 官方页写明"到账仍可能被 reversal"，两处并列会自相矛盾，本篇整条不写。
- 🔴 **案例页的"礼品卡付款即诈骗"**——同属支付通道题（052），且与本篇"身份"主线无关。
- 🔴 **"delete and block／never click the link"**（Scamwatch 警报）——本篇的消息来自朋友真账号，
  "删除并拉黑"套用过去会让读者去拉黑真朋友，适用范围错误，不写。
- 🔴 任何"如何从技术上判断账号是否被盗"的说法——无官方依据，不写。

FACT-AUDIT-STATUS: RED=0 CHECKED=17 SOURCES-CITED=17

## 渲染状态

- 模板：复制 `cards/083/index.html`（已 Python 比对其 `<style>` 与 `cards/001/index.html`
  **逐字节完全一致**，26881 字节；`<html lang="zh-CN" data-theme="aushow">` 与 aushow 主题色
  token 原样保留，`.ledger`／`issue-strip`／字体／配色一律未动）。四张 `poster xhs` 均无演出
  配图，正合本篇"零引用演出字段"的要求；只替换 `id="xhs-01"～"xhs-04"` 区块内的文案。
- 已知且**有意不改**：模板引用的 `assets/magazine-bg-webgl.js` 在 `content/cards/` 下不存在
  （84 套卡片均如此），封面 canvas 背景静默不渲染——脚本自带
  `if (!window.MagazineBg…) return;` 守卫，不报错、不影响出图。属既有已验证状态，本次不动。
- 输出：`cards/085/output/` 由 `automation/render_card.py` 生成（本次会话按规程**不做渲染、
  不调用任何截图工具**）。
