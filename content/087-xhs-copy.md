# 087 — 新规管得住短信，管不住私信（转票防骗指南）

**选题类型**：转票防骗指南（周日轮换位，2026-12-27）
**信源条目**：不依赖 `data/events.json`——本篇只讲**通道规则与官方口径**，全篇**零处**引用任何
单场演出的日期／场馆／票价／平台／主办方，因此不消耗 verified 池。

**与 27 篇前作的差异（避免同选题重复）**：
前 27 篇（003／007／012／013／017／019／024／026／031／033／039／044／046／051／052／056／
057／062／063／068／069／070／075／079／081／083／085）问的全部是**这条消息里的内容**——
对方是谁、票是什么、页面真不真、价格合不合法、钱走哪条通道、钱怎么追回、账号安不安全、
他真正要什么、是不是那一张、来路干不干净、谁能替你验、到账后会不会被划回、是不是朋友的真号。

本篇第一次问**这条消息是从哪条管道进来的**，以及**那条管道上有没有国家级的身份校验**。
2026-07-01 起澳洲上线了 **SMS Sender ID Register**（短信品牌名登记制）：机构发短信顶上那行
名字必须登记，没登记的被替换成 **'Unverified'**。本篇的落点不是这道护栏有多好，而是
**官方自己写明的覆盖边界**——它只进 SMS／MMS，**不进 WhatsApp／iMessage／Messenger**，而
私下转票几乎全在后者里谈成。读者今年新得到的那点安全感，在转票这条路上一分都不生效。

- **与 031 的边界（最接近的一篇）**：031 的判据是"**发件人名／邮箱／网址与官方对不上**"，
  场景是邮件里的假退款。本篇写的是这条判据在**短信**上已被一套国家登记制接管（顶上那行
  名字现在可以当证据用了）、在**私信**里则根本不存在可看的东西。031 零处提及 sender ID
  登记制、'Unverified' 标签或 ACMA（本次会话 grep 全部 86 篇确认：`acma.gov.au` 零命中、
  `Unverified` 零命中、`spoof` 零命中）。
- **与 052 的边界**：052 问**钱走哪条通道**（刷卡／PayPal／PayID／礼品卡），主体是支付机构；
  本篇问**话走哪条通道**（SMS／手机号／聊天 App），主体是通信监管。本篇**不写**任何支付
  通道与追回机制，整条留给 052。
- **与 085 的边界**：085 写朋友的真号被盗，结论是"**换一个渠道**去找你朋友本人"；本篇紧接
  着回答 085 没回答的那半句——**哪条渠道的身份校验更硬**。085 的主角是身份，本篇的主角是
  管道规则，且 085 的两个信源（ACCC 通报／Scamwatch 警报）本篇一条不用。
- **与 070 的边界**：070 是**成交平台**的保障条款（钱有没有走站内结账）；本篇是**通信**层的
  法定规则，两者主体与救济路径不同，本篇不碰平台保障。
- **与 017 的边界（必须说清的一条）**：⚠️ 017 引用过 Scamwatch 钓鱼页（旧址
  `/types-of-scams/phishing`）的 "Never share your personal information…" 那一句。本篇引用
  **同一页的另一段**（bank impersonation 段的"短信能出现在与真实消息同一个消息串里"、以及
  "留意发件人 ID 的细微变体"），017 零处使用该段；本篇**不复用** 017 那句。

**红线自查**：全篇不点名任何具体个人、账号、卖家或二级转售平台。官方页面里被冒名举例的
具体品牌名（政府服务／邮政／银行类）**一律不写进正文与卡片**（沿 085 口径：写出来会被读成
"这些品牌的短信都是假的"），只在下方核查表的原文引用里出现。提到的机构只有 ACMA（通信
监管机构）与 Scamwatch（国家反诈），均为正面指路性质。

**主动设限**：
- 不写被骗金额统计（ACMA 页有 "$13.8 million / 2025 前 9 个月" 一句）——沿 083／085 口径不写
  统计数字，且该数字绑定 2025 年区间，今日引用会被读成当下量级。
- 不写"聊天 App 不安全、不要在私信里转票"这种绝对化结论——官方只写了规则**覆盖范围**，
  没有说私信不能用；超出官方口径的话不写。
- 不写"登记过的品牌名就不可能被仿冒"——官方原话是"**可以更有信心**"（more confident），
  不是保证，照原话写。
- 不写被骗后的处置顺序（012／024 的题）、不写支付通道（052 的题）。
- 不写任何票务公司"会不会用短信发票／发链接"的说法——今日 `help.ticketek.com.au` 旧址
  (`/articles/360050172734`，046 曾用) 已 **404**，无一手依据，整条不写。

## 标题（13字）

新规管得住短信，管不住私信

## 正文（发帖文案，无外链）

今年 7 月 1 日起，你手机上的短信已经换了一套规则——只是没人告诉你它**管不到哪里**。

规则本身是好事：机构给你发短信，顶上那行品牌名（官方叫 sender ID）必须先登记；**没登记的，
名字会被直接替换成 'Unverified'**，而且这些消息会被归进同一个消息串里。官方的说法是，
从 7 月 1 日起，带品牌名的短信**"可以更有信心"**确实来自那个名字所指的机构；这件事自动
生效，你什么都不用做。

它要堵的洞，官方也写得很直白：骗子用和知名机构**一样的 sender ID**，于是那条假消息**会出现
在你跟真机构的同一个消息串里**——看起来就像真的。

好，那接下来是对转票的人最要紧的部分。**这道护栏的边界，是官方自己写明的**：

它不管用**手机号码**（而不是品牌名）发来的短信。
它**只管短信（SMS／MMS）**，不管 WhatsApp、iMessage、Facebook Messenger 这类聊天 App。
官方原话还补了一句：在这些 App 上你**仍然可能收到诈骗消息，即使发件人的名字看起来很眼熟**。

你上一次谈转票，是在短信里，还是在某个私信框里？

所以别把"顶上没写 Unverified"当成一次通过——在私信那一侧，**根本没有这套标签可看**。反过来
也一样：私人卖家用手机号给你发短信，本来就不在新规范围内，"没有品牌名"在私下转票里**既不是
警号、也不是放行**。这套标签解决的是机构冒名，解决不了你和卖家之间的那笔交易。

那私信这边有什么能用？官方给"对方说自己换了新号码"的那条做法，拿过来就能用：**先用你手上
原来那个号码打过去**；或者**在新号码上问一个只有本人答得出的问题**。另外两条跨通道通用：
**不点消息里的链接、不回拨消息里给的号码**，要核实就自己去账单上、官网上找联系方式。

最后补一个很多人这几天会撞上的细节：那个登记系统 **12 月 24 日起暂停到 1 月 4 日早上 8 点**
（官方说法是网络威胁环境升高），期间不能提交新申请。但官方同时写明：**已登记的品牌名照常
受保护，没登记的照样被标成 'Unverified'**。所以别被"系统停了"吓住，也别拿它当放松的理由。

想要这份"转票消息通道自查表"的，评论区扣 1，私信发你，顺便帮你盯着后面的开票提醒～

#澳洲演唱会 #转票防骗 #澳洲华人 #留学生避坑

## 卡片文案结构（4张，票根美学）

**P1 封面**（防骗类不使用任何演出海报）
- kicker: 防骗指南 · 通道篇
- 大字标题: 新规管得住短信 / 管不住私信
- 副标题: 7 月 1 日起短信多了一道护栏 · 官方写明它不进聊天 App
- 说明: 澳洲短信品牌名登记制已生效：没登记的发件名被替换成 'Unverified'。但官方自己写明——这套规则只管 SMS／MMS，不管 WhatsApp、iMessage、Messenger。而私下转票，几乎都在后者里谈成。
- 底部条: 只讲模式 不点名 — 依 ACMA／Scamwatch 官方页

**P2 新规到底做了什么（ledger 4条）**
1. 顶上那行名字要登记 — 官方：机构须在 2026 年 7 月 1 日前登记其 sender ID
2. 没登记就写 Unverified — 官方：未登记的发件名会被替换成 'Unverified'，这些消息被归进同一个消息串
3. 可信度提高了"一点" — 官方原话：7 月 1 日起带 sender ID 的短信可以"更有信心"来自该名字所指的机构，且自动生效
4. Unverified ≠ 一定是骗子 — 官方：可能是骗局，也可能是还没登记的真商家；存疑就不回、不点链接、不给资料、不给钱
- 底部条: 国家级登记制 — 属政府 Fighting Scams 行动

**P3 它不管哪里（转票正好在那儿）（ledger 4条）**
1. 手机号码发来的短信 — 官方：规则不适用于以手机号码、而非品牌名发出的短信
2. 聊天 App 一律不管 — 官方：新规只适用短信（SMS／MMS），不适用 WhatsApp／iMessage／Messenger
3. "名字眼熟"不作数 — 官方原话：在这些 App 上仍可能收到诈骗消息，即使发件人名字看起来很眼熟
4. 能直接搬来用的那一条 — 官方对"我换新号了"的做法：先用你手上原来的号码打过去，或在新号码上问一个只有本人答得出的问题
- 收尾: 私下转票几乎都发生在没有标签的那一侧。那里不是"没标 Unverified 所以安全"，是根本没有这套标签。
- 底部条: 要核实自己找联系方式 — 账单上、官网上，不用消息里给的

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 护栏只到 / 短信为止
- 正文: 评论区扣 1，私信发你这份"转票消息通道自查表"，还有后续开票提醒。
- 底部条: VOL. 087 — 简介里有完整演出日历

## 事实核查表

本篇不引用 `data/events.json` 任何演出字段。外部依据为四个一手官方页，均于 **2026-12-27
当日 scrape 成功（HTTP 200，`maxAge:0` 实时抓取，非缓存）**：
- **ACMA 登记制总览**（下表简称"ACMA 总览"）：`https://www.acma.gov.au/sms-sender-id-register`
  （页面 `dateModified` 2026-12-24）
- **ACMA 收件人指南**（下表简称"ACMA 收件指南"）：`https://www.acma.gov.au/getting-text-messages-businesses-and-organisations`
  （页面 `dateModified` 2026-10-12）
- **ACMA 关于登记制**（下表简称"ACMA 关于页"）：`https://www.acma.gov.au/about-register`
  （页面 `dateModified` 2026-07-20）
- **Scamwatch 短信诈骗页**（下表简称"Scamwatch 短信页"）：`https://www.scamwatch.gov.au/types-of-scams/text-or-sms-scams`
  （页面 `dcterms.modified` 2026-06-30）
- **Scamwatch 钓鱼页**（下表简称"Scamwatch 钓鱼页"）：`https://www.scamwatch.gov.au/types-of-scams/phishing-scams`
  （页面 `dcterms.modified` 2026-01-26；⚠️ 017 曾引用该页旧址的另一句，本篇只用它**未用过**的两段）

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | sender ID 就是机构发来的短信顶部那行品牌名 | GREEN | ACMA 关于页原文 "A sender ID is the name at the top of text messages from businesses or organisations. It tells you who the message is from" |
| 2 | 机构须在 2026 年 7 月 1 日前登记其 sender ID | GREEN | ACMA 关于页原文 "Businesses and organisations must register their sender IDs before 1 July 2026." |
| 3 | 自该日起，未登记的 sender ID 会被替换成 'Unverified' | GREEN | ACMA 关于页原文 "text messages sent with unregistered sender IDs will have the sender ID replaced with the word 'Unverified'"；Scamwatch 短信页同义 "Text messages sent using unregistered sender IDs will show as 'Unverified'." |
| 4 | 被标为 'Unverified' 的消息会被归进手机上的同一个消息串 | GREEN | ACMA 关于页原文 "These messages will be grouped together in a single message thread on a phone."；Scamwatch 短信页同义句 |
| 5 | 2026-07-01 起，带 sender ID 的 SMS／MMS"可以更有信心"来自该名字所指的机构，且变化自动生效、用户无需操作 | GREEN | ACMA 收件指南原文 "From 1 July 2026, you can be more confident that any SMS or MMS messages you receive with a sender ID is from the organisation or business named in the sender ID."／"These changes will happen automatically – you do not need to do anything." |
| 6 | 'Unverified' 既可能是骗局，也可能是尚未登记的真实商家／机构 | GREEN | ACMA 收件指南原文 "It may be a scam, or it may be from a real business or organisation that hasn't registered their sender ID yet." |
| 7 | 存疑时官方要求：不回复、不点链接、不给个人资料、不给钱 | GREEN | ACMA 收件指南原文 "If you're in doubt: don't reply, don't click on links, don't give personal details and don't give money." |
| 8 | 可疑时自己去找官方联系方式（例如账单上或机构官网） | GREEN | ACMA 收件指南原文 "If a text looks suspicious, find the official contact details yourself – for example, on a bill or the organisation's website." |
| 9 | 新规**不适用**于以手机号码（而非品牌发件名）发出的短信 | GREEN | ACMA 收件指南原文 "The rules do not apply to text messages from phone numbers instead of a branded sender ID. Treat messages from unknown numbers with caution." |
| 10 | 新规**只适用**短信（SMS／MMS），不适用 WhatsApp／iMessage／Facebook Messenger 这类聊天 App | GREEN | ACMA 收件指南原文 "The new rules only apply to text messages (SMS/MMS). They do not apply to messaging apps such as WhatsApp, iMessage and Facebook Messenger." |
| 11 | 在这些聊天 App 上仍可能收到诈骗消息，"即使发件人名字看起来很眼熟" | GREEN | ACMA 收件指南原文 "You may still receive scam messages on these kinds of messaging apps, even if the sender name looks familiar." |
| 12 | 骗子使用与知名品牌／政府机构相同的 sender ID | GREEN | ACMA 关于页原文 "They use the same sender IDs as well-known brands and government agencies…"（被冒名的具体品牌名按红线不写进正文／卡片） |
| 13 | 这类诈骗短信"会出现在你收到过真机构消息的同一个消息串里"，因而显得真实可信 | GREEN | ACMA 关于页原文 "They appear in the same message thread as messages you've received from the real organisation. This makes them seem genuine and trusted"；Scamwatch 钓鱼页（bank impersonation 段）同义 "They can even send you text messages that appear in the same chain as other genuine messages."（017 零处使用该段） |
| 14 | 该登记制属政府 *Fighting Scams* 行动的一部分 | GREEN | ACMA 关于页原文 "The register is part of the government's Fighting Scams initiative…" |
| 15 | 登记系统自 2026-12-24 11:00 暂停至 2027-01-04 08:00，期间无法提交或确认新申请（官方理由为网络威胁环境升高） | GREEN | ACMA 总览原文 "the register will be unavailable from 11am 24 December 2026 to 8am 4 January 2027"／"In response to the heightened and evolving cyber threat environment"／"you cannot submit or confirm any new applications" |
| 16 | 暂停期间已登记的 sender ID 继续受保护，未登记的仍被标为 'Unverified' | GREEN | ACMA 总览原文 "Registered sender IDs continue to be protected and unregistered sender IDs will still be labelled as 'Unverified' during this time." |
| 17 | 官方：不要点消息里的链接，自己搜官网或用机构的安全 App／门户核实 | GREEN | Scamwatch 短信页原文 "Never click on links in messages — Search for the website yourself or use the organisations secure, authenticated app or portal to see if it is real." |
| 18 | 官方：不要用消息里提供的号码回复／回拨，要用自己找到的号码回拨核实 | GREEN | Scamwatch 短信页原文 "Don't respond to a text message using the phone number provided."／"Call the organisation or person back on a phone number you have found yourself… to check if the message was real." |
| 19 | 对方声称"换了新号码"时的官方做法：先用你手上原有号码打过去；或在新号码上问一个只有本人答得出的问题 | GREEN | Scamwatch 短信页原文 "try to call them on the existing number you have for them if someone says they have a new number"／"message them on the new number with a question only they would know the answer to check they are who they say they are." |
| 20 | 诈骗短信常冒充政府、你常打交道的商家、甚至家人朋友，语气急迫并常附一个通往诈骗网站的链接 | GREEN | Scamwatch 短信页原文 "Scam messages look like they are from the government, businesses you deal with or even your own family or friends…They sound urgent to get you to act quickly. They often have a link which will take you to a scam website." |
| 21 | 本篇零引用 `data/events.json` 演出字段 | GREEN | 自查：正文与四张卡片均不含任何演出名／日期／场馆／票价／购票平台／主办方；不消耗 verified 池 |

**剔除项（未写入文案）**：
- 🔴 **短信诈骗损失金额**（ACMA 关于页原文 "Australians lost more than $13.8 million to text
  message scams in the first 9 months of 2025"）——沿 083／085 口径不写统计数字；且该数字
  绑定 2025 年区间，今日引用会被读成当下量级。
- 🔴 **被冒名的具体品牌名**（ACMA 两页举例的政府服务／邮政／银行类名称）——按账号红线与 085
  先例，正文与卡片一律写成"知名机构／真机构"，具体名称只留在本表的原文引用里。
- 🔴 **"People will likely treat unverified messages as scams"**（ACMA 关于页）——这是监管机构
  对公众行为的预期，不是对读者的指引，写进正文会被读成"看到 Unverified 就等于骗局"，与第 6
  条官方口径冲突，整句不写。
- 🔴 **Scamwatch 钓鱼页"留意发件人 ID 的细微变体（点、特殊字符、数字）"**——该句属**邮件/来电**
  侧判据，且与 031 的"发件人与官方对不上"同类，为守住与 031 的边界本篇不写。
- 🔴 **"Hi Mum"家人冒充类**（Scamwatch 钓鱼页）——与转票无关，且其"假冒熟人"内核已由 085
  占位，不写。
- 🔴 **被骗后的处置顺序 / IDCARE / 报案**（两份 Scamwatch 页页尾均有）——属 012／024 支线，
  本篇一条不重讲。
- 🔴 **票务公司是否用短信发票或发取票链接**——今日核查 `help.ticketek.com.au/hc/en-us/articles/360050172734`
  （046 曾引用）返回 **404 Not Found**，无一手依据可引，整条不写，正文改以"你上一次谈转票
  是在哪条通道里"的提问收口，不做任何票务平台行为断言。
- 🔴 **任何"登记过就不可能被仿冒"的推论**——官方原话仅为 "can be more confident"，不写成保证。

FACT-AUDIT-STATUS: RED=0 CHECKED=21 SOURCES-CITED=21

## 渲染状态

- 模板：复制 `cards/085/index.html`（本次会话用 Python 比对其 `<style>` 与 `cards/001/index.html`
  **逐字节完全一致**，26896 字节；`<html lang="zh-CN" data-theme="aushow">` 与 aushow 主题色
  token 原样保留，`.ledger`／`issue-strip`／字体／配色一律未动）。四张 `poster xhs` 均无演出
  配图，正合本篇"零引用演出字段"的要求；除 `id="xhs-01"～"xhs-04"` 四个区块内的文案外，
  只另改了文件头的 `<title>`（085 的标题→本篇标题），其余一字未动。
- 已知且**有意不改**：模板引用的 `assets/magazine-bg-webgl.js` 在 `content/cards/` 下不存在
  （全部卡片套件均如此），封面 canvas 背景静默不渲染——脚本自带
  `if (!window.MagazineBg…) return;` 守卫，不报错、不影响出图。属既有已验证状态，本次不动。
- 输出：`cards/087/output/` 由 `automation/render_card.py` 生成（本次会话按规程**不做渲染、
  不调用任何截图工具**）。
