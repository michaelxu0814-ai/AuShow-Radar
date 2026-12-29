# 088 — 他一按接受，撤回键就没了（转票防骗指南）

**选题类型**：转票防骗指南（周二轮换位，2026-12-29 生成）
**信源条目**：不依赖 `data/events.json`——本篇只讲**模式**，全篇**零处**引用任何单场演出的
日期／场馆／票价／平台／主办方，因此**不消耗 verified 池**（池内仍为 8 条，且据 12-25 复核
已全部不可用于安利类，与本篇无关）。

**与 28 篇前作的差异（避免同选题重复）**：003／007／012／013／017／019／024／026／031／033／
039／044／046／051／052／056／057／062／063／068／069／070／075／079／081／083／085／087
二十八篇，**分界线一律画在「钱」那一侧**——付款前（003／007／013／026／033／039／044／046／
051／056／079／081）、付款后到拉黑前（024）、已确认被骗之后（012）、钱走哪条通道（052）、
到账之后还会被划回去（083）、账号与身份那一侧（017／057／063／075／085）、通道本身（070／087）、
演出变动之后退款归谁（068）、票是不是那一张（069）、条码什么时候才存在（062）。

本篇第一次把线画在**票**那一侧，并且第一次指出：**这条线两边，撤回的主动权是对调的。**
官方转票有一个硬的不可逆点，名字就叫「接受」。接受之前，票还在给票方手里，他一键就能
收回；接受之后，给票方账号里那张立刻失效，而想反悔，开关只在收票方手里。

- **与 024 的边界（最接近的一篇）**：024 解决的是**「票到没到」的状态判定**（客观标准：
  你自己账号里的条码、你银行的时钟），用途是识别"对方还在回消息"的拖延期。本篇问的是
  **撤回权归谁**——即便状态一路在动，"谁还能把这张票拿回去"在接受前后完全换手。一个问
  **状态**，一个问**权利**。另：024 当时引的是 Ticketmaster 的 "Transfer Complete" 措辞，
  **今日该页已无此字样**，现写作 Waiting to accept／Sent 与 Accepted by／Claimed，本篇按
  今日原文写（见核查表 13）。
- **与 062 的边界**：062 问**时间**——条码在解锁前根本不存在可交出的形态。本篇的前提正好是
  票已解锁、分享功能可用，问的是交接这一下的**可逆性**。062 引过的"手机票不能打印不能截图"
  与"票上是别人名字也能入场"两句，本篇**一句不复用**。
- **与 046 的边界（必须说清的一条）**：046 讲**能不能挂官方转售**，列的是 Ticketmaster 侧
  "没有转售选项"的原因（主办方未开放／属套票／从 Resale 购得／**经 ticket transfer 收到的**）
  ——方向全是**收票方向**。本篇新增的是 Ticketek 侧的**给票方向**：**你自己分享出去的那张，
  你也不能再上架**。046 零处写过这一半。046 引过的"转售成功后系统以新 barcode 重新出票"，
  本篇不复用。
- **与 075 的边界**：075 的主线是远程访问（对方在你屏幕上操作），"只有发送方可以取消"仅作
  核查表里的一条辅证。本篇把这条官方原话**扩成主线的一半**，并补上 075 完全没有的另一半：
  被接受之后发生了什么、谁还有按钮。
- **与 013 的边界**：013 同为卖家视角，三个套路全在**钱**那一侧（冒用 PayID／多付退差额／
  不看货就买）。本篇卖家的损失发生在**票**那一侧，且发生在他自以为"随时能撤回"的时候。
- **与 087 的边界**：087 讲消息从哪条**通道**进来。本篇与通道无关，只讲票务系统内部的交接
  时序。Ticketmaster 的 WhatsApp 转票路径**有意不展开**，避免与 087 串线。

**红线自查**：全篇不点名任何具体个人、账号、群组、卖家或二级转售平台。Ticketek／Ticketmaster
两家**仅作官方规则的正面引用**（引其公开帮助页原文），不绑定任何场次、不作推荐或批评。
不写任何统计数字、涉案金额或流行度断言，不写任何演出的日期／场馆／票价。

**本篇主动声明的局限（写进正文，不藏）**：
① **"接受之后撤不回"这句话我不说。** Ticketek 明确给了一条路（请对方自己点 Return shared
   ticket）；Ticketmaster 的帮助页则是**只写了"未被接受前可以取消"、没有给出接受之后的
   撤回路径**——这是**页面未写**，不等于官方禁止，正文与卡片都限定成"这一页只写了……"的
   描述句（核查表判 AMBER）。
② **分享／转让不是每场都有。** Ticketek 原话 "Sharing isn't available for every event"，票仍
   锁定时也看不到 Share ticket。所以本篇给的不是一刀切判定，是一个可以先去查的问题。
③ 两家平台的按钮名、状态字样**分开写**，不混用，也不替没写的那家推论。

**主动剔除（与主线无关或已被前作用过，一律不写）**：
1. Ticketek Marketplace 的**卖家 30 个工作日后付款**、**挂牌在演出前 24–48 小时关闭**、
   **售价封顶原票面价**三条——与"撤回权归谁"无关；且"面值封顶"是平台规则，与 033 讲的
   declared event 加价 10% 法规是两套口径，容易串线，整篇不写。
2. "售出后不可逆／系统自动以新条码重开给买家"——046 已引同义原文，不复用。
3. 无障碍票不可转售、Ticketek Groups 购票不可转售——属资格问题（046 的地盘），不写。
4. 任何具体话术剧本、涉案金额、案件数——无一手来源，不编。

## 标题（12字）

他一按接受，撤回键就没了

## 正文（发帖文案，无外链）

防骗写到第 29 篇，我回头数了一遍：前 28 篇的分界线，**全画在"钱"那一侧**——付款前、付款后、拉黑之后，甚至钱到账几周后还能被划回去。

今天把线画在**票**那一侧。

官方转票有一个很硬的不可逆点，名字就叫**「接受」**。而它两边的主动权，是**对调**的。

**接受之前，票还在他手里。** Ticketek 的分享功能，给票的人在对方点接受之前随时可以取消，官方原话：票**就回到他账号**。Ticketmaster 写得更直白——"**只有发送方可以取消**"，未被接受前取消，"你的票会回到你的账号"。

所以"我已经分享给你了，你先把钱付了"这句话，在系统里只是**已发出**，不是已交付。两家都把状态写在脸上：Ticketek 的票面会显示分享给了谁、**被接受后才打上绿勾**；Ticketmaster 那边是 Waiting to accept／Sent，对 Accepted by／Claimed。**没到后面那一档，这张票随时能被收回去。**

**接受之后，撤回键换了人拿。** 票一被接受，给票方账号里那张**立刻失效**（Ticketmaster 原话：发送方账号里的票不再具备入场效力）。而想反悔——Ticketek 给的唯一办法是"**请对方自己点退还**"（Manage ticket → Return shared ticket）；Ticketmaster 那一页，从头到尾只写了"未被接受前可以取消"，**没有给出接受之后的撤回路径**（这是那一页没写，不是官方说不行，我只照页面讲）。

**还有一条退路，是在点下分享的那一秒自己关掉的。** Ticketek 白纸黑字：**分享给你的票、以及你已经分享出去的票，都不能挂上 Ticketek Marketplace。** 所以"先分享过去让他放心，不成我再挂官方卖"——这句话的后半截，分享那一下就没有了。

顺带两条，可以直接当筛子用：官方分享是**一张一张**来的（不存在"一次性打包四张发你"）；收票方**必须有 App 和账号**才能接受——所以"你直接发图给我就行"，不是官方分享流程里的任何一步。

评论区扣 1，私信发你这份"转票交接时点自查表"，还有后续开票提醒。澳华演出雷达帮你盯紧全澳演出，也帮你少踩坑。

#澳洲演唱会 #转票防骗 #澳洲华人 #留学生避坑

## 卡片文案结构（4张，票根美学 · 防骗类不使用任何演出海报）

**P1 封面**
- kicker: 防骗指南 · 交接篇
- 大字标题: 他一按接受 / 撤回键就没了
- 副标题: 前 28 篇的线都画在钱那侧 · 这篇画在票那侧
- 说明（lead）: 官方转票有一个硬的不可逆点，叫"接受"。接受之前，票还在给票方手里，他一键就能收回；接受之后，他账号里那张立刻失效，而想反悔，开关只在收票方手里。
- 底部条: 只讲模式 不点名 — 依 Ticketek／Ticketmaster 官方帮助页

**P2 接受之前：谁能动这张票（ledger 4条）**
- kicker: 官方原文 · 接受之前
- 大字标题: "已分享"不是"已到手"
1. 他随时能收回 — Ticketek：被接受前可取消分享，官方原话"票就回到他账号"
2. 只有发送方能取消 — Ticketmaster 原话：只有发送方可以取消转让；未被接受前取消，"你的票会回到你的账号"
3. 绿勾之前都不算 — Ticketek：票上显示分享给了谁，被接受后才打上绿勾
4. 状态写在脸上 — Ticketmaster：Waiting to accept／Sent ↔ Accepted by／Claimed
- 底部条: 不是每场都能分享 — 票仍锁定时看不到分享按钮

**P3 接受之后：撤回键换了人拿（ledger 4条）**
- kicker: 官方原文 · 接受之后
- 大字标题: 后悔的按钮，不在你这边
1. 你那张立刻失效 — Ticketmaster 原话：发送方账号里的票不再具备入场效力
2. 唯一的办法是求对方 — Ticketek：若已接受，请对方点 Manage ticket → Return shared ticket
3. 那一页没有这一条 — Ticketmaster 该页只写"未被接受前可取消"，未给出接受之后的撤回路径（页面未写，非官方禁止）
4. 官方转售这条退路也关了 — Ticketek：分享给你的票、你已分享出去的票，都不能挂 Marketplace
- 收尾: 分享不是"先给他看看"。它是一次单向交接，开关在"接受"那一秒换手。
- 底部条: 一张一张分享 — 收票方须有 App 和账号才能接受

**P4 收尾 CTA**
- kicker: 澳华演出雷达 · 玩转布里斯班
- 大字: 线画在 / "接受"那一秒
- 正文: 评论区扣 1，私信发你这份"转票交接时点自查表"，还有后续开票提醒。
- 底部条: Vol. 088 — 简介里有完整演出日历

## 事实核查表

本篇不引用 `data/events.json` 任何演出字段。外部依据为三个一手官方帮助页，均于
**2026-12-29 本次会话实时抓取（`maxAge:0`，非缓存，HTTP 200）**：

- **[A]** `help.ticketek.com.au` 文章 **360051130294**《Mobile Tickets and Ticket Sharing》
  https://help.ticketek.com.au/hc/en-us/articles/360051130294-Mobile-Tickets-and-Ticket-Sharing
  —— **本号 87 篇前作零次引用**（已 grep 全目录确认），为本篇主信源
- **[B]** `help.ticketek.com.au` 文章 **46538722964249**《Selling on Ticketek Marketplace》
  https://help.ticketek.com.au/hc/en-us/articles/46538722964249-Selling-on-Ticketek-Marketplace
  —— **本号 87 篇前作零次引用**
- **[C]** `help.ticketmaster.com.au` 文章 **20172934446097**《How does Ticket Transfer work?》
  https://help.ticketmaster.com.au/hc/en-au/articles/20172934446097-How-does-Ticket-Transfer-work
  —— 045／057／062／075 引用过（各取不同段落），本篇复用其两段作跨平台互证，逐条注明

| # | 断言 | 判定 | 依据 |
|---|---|---|---|
| 1 | Ticketek：分享被接受前，发送方可取消分享，票回到其账号 | GREEN | [A] 逐字 "You can cancel a share before it's accepted. Open the ticket, tap **Manage ticket**, then **Cancel share**. The ticket comes back to you." |
| 2 | Ticketek：若对方已接受，官方给出的办法是请对方自己退还 | GREEN | [A] 逐字 "If they've already accepted it, ask them to return it. They open the ticket, tap **Manage ticket**, then **Return shared ticket**." |
| 3 | Ticketek：收票方退还后，该票从其账号移除且不能再使用 | GREEN | [A] 逐字 "Yes. Open the ticket, tap **Manage ticket**, then **Return shared ticket**. The ticket is removed from your account and you can no longer use it." |
| 4 | Ticketek：票上显示分享给了谁，被接受后显示绿勾 | GREEN | [A] 逐字 "Open the ticket in **Tickets**. It shows who it was shared with, and a green tick once it's been accepted." |
| 5 | Ticketek：票一次只能分享一张，每人需各走一遍流程 | GREEN | [A] 逐字 "No. Tickets are shared one at a time, so repeat the steps for each person in your group." |
| 6 | Ticketek：接受分享必须有 Ticketek App 和 Ticketek 账号 | GREEN | [A] 逐字 "No. You need the Ticketek app and a Ticketek account to accept a shared ticket." |
| 7 | 推论：「你直接发图给我就行」不是官方分享流程里的任何一步 | GREEN | [A] 官方分享流程四步（Manage ticket → Share ticket → 填对方资料 → Share ticket）与接受流程三步（装 App → 登录／注册 → 开链接接受）全文未出现任何"发送图片"路径，且由 #6 封死；正文据此只写"不是官方流程里的任何一步"，未写"发图一定是骗子" |
| 8 | Ticketek：不是每场都支持分享；票仍锁定时看不到分享按钮 | GREEN | [A] 逐字 "Sharing isn't available for every event. If you can't see **Share ticket**, it may not be available for that event, or your ticket may still be locked." |
| 9 | Ticketek：被分享来的票不能挂 Ticketek Marketplace | GREEN | [A] 逐字 "No. Shared tickets can't be listed on Ticketek Marketplace." |
| 10 | Ticketek Marketplace：不能卖"分享给你的票"，也不能卖"你已经分享出去的票" | GREEN | [B] 逐字 "You also can't sell tickets that were shared to you, or tickets you've already shared to someone else."（**给票方向这一半为 046 零处写过的新增量**） |
| 11 | Ticketek Marketplace："unavailable for listing" 的原因清单含同一条 | GREEN | [B] 逐字 bullet "the tickets were shared to you, or you've shared them to someone else" |
| 12 | Ticketmaster AU：只有发送方可以取消转让；未被接受前取消，票回到其账号 | GREEN | [C] 逐字 "Only the sender can cancel a Ticket Transfer. If your Ticket Transfer hasn't been accepted by your recipient yet, you can cancel the transfer…" 与 "Your ticket will be returned to your account."（**075 核查表引用过同句**，本篇复用并扩为主线，结论不同） |
| 13 | Ticketmaster AU：接受后收票人获得只有他能用的新条码，发送方账号内的票不再具备入场效力 | GREEN | [C] 逐字 "the recipient is issued a new barcode that only they can use. The tickets in the sender's account will no longer be valid for entry."（**062／075 引用过同句**，本篇复用作"接受之后"的后果） |
| 14 | Ticketmaster AU：发出后状态为 Waiting to accept／Sent，成功后为 Accepted by／Claimed | GREEN | [C] 逐字 "_Waiting to accept_ or _Sent:_ your friends haven't accepted the transferred tickets yet." 与 "_Accepted by_ or _Claimed:_ the transfer has been successful."（前作零次引用。⚠️ **024 当时引的 "Transfer Complete" 字样，今日该页全文已无**，本篇按今日原文写） |
| 15 | Ticketmaster AU：该帮助页只写了"未被接受前可以取消"，未给出被接受之后的撤回路径 | AMBER | [C] 今日 `maxAge:0` 全文抓取后通读，"How do I cancel a Ticket Transfer?" 整节只覆盖未被接受的情形，全页无接受后撤回路径。**属否定性观察（页面未写 ≠ 官方禁止），亦未穷尽整个帮助中心**，故判 AMBER；正文与 P3 第 3 条均已限定为"这一页只写了……没有给出"，并明写"不是官方说不行" |

**RED 清零说明**：无 RED。唯一的 AMBER（#15）为"官方页面未写"的否定性观察，已在正文、
卡片、核查表三处同时限定措辞，未升级为事实断言；其余 14 条均为官方帮助页逐字原文或
（#7）对官方流程全文的封闭性描述。

FACT-AUDIT-STATUS: RED=0 CHECKED=15 SOURCES-CITED=15

## 渲染状态

- 模板：复制 `cards/087/index.html`（本次会话用 Python 比对其 `<style>` 与
  `cards/001/index.html`**逐字节完全一致**，26896 字节、同一 hash；
  `<html lang="zh-CN" data-theme="aushow">` 与 aushow 主题色 token 原样保留，
  `.ledger`／`issue-strip`／字体／配色一律未动）。四张 `poster xhs` 均无演出配图，
  正合本篇"零引用演出字段"的要求；除 `id="xhs-01"～"xhs-04"` 四个区块内的文案外，
  只另改了文件头的 `<title>`，其余一字未动。
- 已知且**有意不改**：模板引用的 `assets/magazine-bg-webgl.js` 在 `content/cards/` 下不存在
  （全部卡片套件均如此），封面 canvas 背景静默不渲染——脚本自带
  `if (!window.MagazineBg…) return;` 守卫，不报错、不影响出图。属既有已验证状态，本次不动。
- 输出：`cards/088/output/` 由 `automation/render_card.py` 生成（本次会话按规程**不做渲染、
  不调用任何截图工具**）。
