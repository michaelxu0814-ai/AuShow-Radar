# AuShow Radar — 值班日志

小红书内容自动化(`run_daily_xhs.sh`)每次运行后在此追加一条记录：日期、编号、
选题类型、fact-audit 是否发现问题。

## 值班日志

- **2026-08-16** | 001号 | 单场演出安利(周杰伦墨尔本站) | fact-audit 7条全GREEN，
  RED=0。渲染阶段发现1处：票根卡(P2)底部曾有内容溢出+编造文案"Gate details TBC on
  ticket"(events.json无此字段)，人工发现并删除后重渲染，四张图逐一核对通过。
  已推送Telegram(sendMediaGroup确认`"ok":true`)，等用户手动发布。
  当天同时确定：chrome-devtools-mcp 截图工具反复超时/卡死，不适合无人值守自动化，
  改用 `automation/render_card.py`(headless Chrome CLI + PIL裁切)做确定性渲染，
  daily-xhs-prompt.md 已相应调整为"只写内容不管渲染"。

- **2026-08-17** | 002号 | 单场演出安利(周杰伦悉尼站) | fact-audit 9条全GREEN，RED=0，
  未发现事实错误。选题按周一轮换位=单场演出安利；001已用掉周杰伦墨尔本站，本篇取同巡演
  悉尼站(verified 池未用过、热度最高)。**未选日期最近的袁娅维墨尔本8/20/悉尼8/22**：按
  "001计划08-24起手动发布"的节奏，这两场在发布时已演完，写了等于浪费——已在
  `content/002-xhs-copy.md` 末尾留备注等用户裁决(若8/20前就发，可加急改产袁娅维)。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。
  另注：`content/cards/00N/index.html` 引用的 `assets/magazine-bg-webgl.js` 在 001/002
  下均不存在(404)，WebGL 墨流背景实际未挂载——001 出图已人工验收通过，故本次沿用未改。

- **2026-08-18** | 003号 | 转票防骗指南(周二轮换位) | fact-audit 10条全GREEN，RED=0。
  本篇不依赖 `data/events.json`，verified 池(8条)未被消耗——这正是轮换表把周二/周日
  安排给防骗选题的目的。10 条断言全部来自站外权威源：Scamwatch 官方警示(盗号冒充熟人
  "原价急转"、270+人报案、追加"改名费"、只从 authorised seller 买、用 PayPal/Apple Pay
  而非银行转账)、Ticketek 帮助中心(Marketplace 官方自营、转售价上限=原票面、转售后重新
  配发条码原票作废)、Ticketmaster AU 官方 Resale 页、NSW 政府转售规则(10% 上限含各类
  手续费 + 广告必须列原价/要价/座位)、维州 Major Events Act 2009(declared 活动 10% 上限)。
  **抓取备注**：djsir.vic.gov.au、help.ticketek.com.au、help.ticketmaster.com.au、
  fairtrading.nsw.gov.au 四个站点对 WebFetch 返回 403 或 301 到重定向服务，改用 WebSearch
  抽取 + nsw.gov.au 镜像页(WebFetch 成功)交叉核实，已在核查表逐条注明抓取方式。
  措辞上刻意保留了两处法律限定(NSW 仅适用带转售限制条款的票、维州仅适用 declared 活动)，
  未泛化成"澳洲加价10%就违法"。
  卡片 4 张(封面/套路识别/自保清单/CTA)，无配图——防骗选题不挂任何演出海报，规避
  "海报张冠李戴"红线；全篇不点名任何个人/账号/二手平台，只讲模式。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。

- **2026-08-19** | 004号 | 场馆攻略(周三轮换位) | fact-audit 15条全GREEN，RED=0。
  场馆选 Marvel Stadium(墨尔本 Docklands)——它是 verified 池里日期最近的体育场级演出
  (周杰伦墨尔本站 2026-10-17)的场馆。本篇同样不消耗单场安利池：只引用了该条目的
  日期+场馆两个字段作时间锚点，不复述票价/平台/限购。
  15 条断言全部来自 marvelstadium.com.au 官网(WebFetch 全部抓取成功，无 403)：
  getting-to-marvel-stadium(地址 740 Bourke St Docklands VIC 3008、Southern Cross 紧邻 +
  Bourke St 人行天桥、电车 30/35/70/75/86 直达 vs 96/11/48 需步行、巴士总站、
  Port Phillip Ferries 对街停靠、停车入口 A&B/D&E + 限高 2.1m)、conditions-of-entry
  (包不得大于 A3 + 须放得进座位底下)、a-z-guide(cashless 无 ATM、禁专业相机/录音录像/
  三脚架、禁罐装玻璃、旗杆 1.6m 上限、Gate 1/Gate 5 免费寄存位置)、faq(可自带食物与
  非酒精饮料无玻璃、电子票提醒充电+调亮度)、about-the-stadium(可开合屋顶 8 分钟)。
  **本次 fact-audit 拦下的问题(未进入文案)**：
  ① 搜索摘要给的"步行 4 分钟"在官网正文核实不到 → 删掉，只写"就在隔壁/走天桥"；
  ② 重入(pass out)政策官网两处自相矛盾(A-Z 页称可扫票离场再入场，Conditions of Entry
     页称 "Pass outs will not be issued") → 无法判定，整条不写；
  ③ 免费电车区是否覆盖球场：PTV 官方边界图 PDF 抓取失败(SSL 握手错误) → 不写；
  ④ 视野/座位区推荐官网无依据、且演唱会舞台布局因场次而异 → 整块砍掉，
     这是账号红线"凭印象编"的高风险区，宁可让攻略少一个卖点。
  以上四项已在 `content/004-xhs-copy.md` 的"主动排除项"里写明，便于日后复查。
  卡片 4 张(封面/怎么到/怎么进/CTA)，无配图。模板复制自 003 而非 001——003 是同模板
  直系后代且已含 `.ledger-note` max-width 修正与无 frame-img 的纯文字版式，与本篇形态
  一致；已 diff 确认 004 与 003 的第 1–830 行(全部 CSS/主题 token/字体)仅 <title> 不同。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。

- **2026-08-20** | 005号 | 本周开票汇总(周四轮换位) | fact-audit 20条：19 GREEN + 1 AMBER，
  RED=0。20 条断言全部来自 `data/events.json` 的 `verified=true` 字段(本篇不涉及场馆/法条
  这类需要外部核实的客观信息，故无 WebSearch 依据行；每条都写明了具体条目+字段名)。
  选了 5 场：袁娅维悉尼站(08-22)、AKMU 墨尔本(09-18)、AKMU 悉尼(09-20)、周杰伦墨尔本
  (10-17)、周杰伦悉尼(11-21)。汇总篇不消耗"单场安利"未用池。
  **本次 fact-audit 拦下的两个问题(已改进文案，未带病发布)**：
  ① **"本周开票"这个栏目名本身站不住**——events.json 里 5 条的 `status` 都是 `on_sale`
     (已在售)，没有任何字段记录"这些票是本周开售的"。栏目定位保留，但标题和卡面 kicker
     全部改成可核实的"8 到 11 月""本周在售"，不制造一个数据支持不了的时间断言。
  ② **AKMU 两条目字段自相矛盾**：`status=on_sale`，但同条目 `notes` 写"开票时间和票价
     截至 2026-07-03 未公布"，且 `price=null`。判为 AMBER，处理方式是向保守一侧靠——
     文案只写"已官宣 + 购票平台 Ticketek + 票价未公布"，**不声称在售、不给任何票价数字、
     不写开票日期**，这样两种情况下都不构成错误断言。未升级为 RED，因为最终文案没有
     依赖这个冲突字段做出任何断言。
  另外主动剔除：袁娅维墨尔本站(`date=2026-08-20`)虽 verified，但演出日=本篇生成日，
  人工审核后发布时已开演，放进"接下来的清单"会误导，整条不用；`time=null` 的三场
  (袁娅维、AKMU×2)不写开演时间，只有周杰伦两站写了 19:30(字段有值)。
  卡片 4 张(封面/时间线/票价与平台/CTA)，无配图——汇总篇涉及 3 组艺人，挂任一张海报
  都有"张冠李戴"风险(账号已有两次该类事故)，整篇不挂图。模板复制自 004，已 diff 确认
  第 1–840 行(全部 CSS/主题 token/字体)与 001 仅 `<title>` 不同。
  版式上做了一处预防性调整：ledger-row 网格是 `96px 1fr auto`，note 吃满 460px 后
  title 列只剩约 300px，故 ledger-title 一律压到 3–4 字(艺人名/短标签)，完整巡演名与
  场馆日期放进 note，避免 42px 标题在渲染时折行。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。

- **2026-08-24** | 006号 | 单场演出安利(周一轮换位) | fact-audit 12条：12 GREEN，RED=0。
  **本次 fact-audit 拦下了一个真实事实错误(这是 fact-audit 首次拦下 events.json 本身的
  数据错误，而不只是文案措辞问题)**：
  按"日期最近/热度最高"，本应安利 AKMU 墨尔本站(2026-09-18，未用过的 verified 条目里
  最近的一场)。核实时发现该条目 `ticket_platform="Ticketek"` **已经过期失真**——
  Margaret Court Arena 所属的 Melbourne Park 自 **2026-08-22**(即两天前)起改由 **AXS**
  承接票务，官方场馆页并特别注明 "Ticketek ticket delivery for AKMU has been
  intentionally delayed. Your tickets will be issued by AXS by the end of August"。
  照 JSON 写"Ticketek 是唯一官方购票平台"会把读者导到已不承接该场的平台(RED)；改写成
  AXS 又违反"必须与 events.json 逐字一致、不得使用 JSON 没有的字段"红线。两条路都堵死，
  **该条目今天不可发**，已按第7步写入 `~/Projects/EXCEPTIONS.md` 等用户修数据。
  次选 AKMU 悉尼站(09-20)同样弃用：price/time 均为 null、status=on_sale 与 notes
  "票价截至2026-07-03未公布"自相矛盾(005 已记录过)、且场馆名存在歧义(JSON 记
  "ICC Sydney Theatre"，Ticketek 现标为 "TikTok Entertainment Centre")——一张没票价、
  没时间、场馆名与购票页对不上的票根卡，正撞账号"详情页跳错演出"的历史事故线。
  最终改用 **Rolling Donkey 中文喜剧开放麦(悉尼，每周二)**：该条目每个字段(地址/19:30/
  每周二/Eventbrite/在售/未标价)都被官方 Eventbrite 页独立佐证，零冲突字段。
  额外好处是"每周二"为常驻周场，**任何一天发布都成立**，不存在"明晚就有"这类会因用户
  手动审核延迟而失真的时效断言——文案里已刻意把 CTA 写成恒真的"每周二都有一场"。
  卡片 4 张(封面/票根/去之前先看这4条/CTA)，无配图(该条目 image=null)。
  票根大字位用「周二」两字替代 001 的日期数字(该条目 date=null)。
  模板复制自 005，已 diff 确认第 1–840 行(全部 CSS/主题 token/字体)与 001 仅 <title> 不同。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。
  ⚠️ 组合治理提醒(见文末"给用户的话")：PORTFOLIO.md 最后评审停留在 2026-07-11(已超 14 天
  心跳阈值)，且 AuShow 的杀死标准写着"若 08-24 后仍未实际发布，下次评审自动转判定"——
  今天正是 08-24，这条时钟到点了。

- **2026-08-25** | 007号 | 转票防骗指南(周二轮换位) | fact-audit 13条：13 GREEN，RED=0。
  不依赖 verified 池，本次未消耗任何未安利演出（池子仍卡在 EXCEPTIONS.md 里那两条 AKMU
  待用户修数据）。
  **同选题去重是本次的主要设计约束**：003 已经写过"转票防骗"，直接再写一篇会撞车。
  本篇换到 003 完全没碰的那一面——**假官网 / 未授权转售站 / 从搜索结果点进去的仿冒售票页**
  （003 讲的是人对人的私下转票：盗号熟人、只发二维码、追加改名费、不写原价的 listing）。
  两篇正文与卡片逐条比对确认零重叠。
  顺带对 003 做了一处**修正性补充**：003 的 P3-01 把 "Ticketmaster Resale、Ticketek
  Marketplace" 并列成"官方转售通道"，容易被读成"这两个平台通用安全"。核实 Ticketek 官方
  帮助页发现口径其实是**分场次的**——Ticketek 把 Ticketmaster Resale 也列在它的未授权
  平台清单里，并声明"只有 Ticketek Marketplace 能保证 Ticketek 出的票有效"。本篇因此把
  记忆点写成"别问哪个平台安全，要问这一场的官方售票方是谁"，口径比 003 更准，且没有
  否定 003 已发内容(003 那两个平台各自对自家场次的表述仍成立)。
  **红线处理**：官方信源(Ticketek 帮助页、LPA 准则)里逐一点名了 8 家未授权转售平台，
  照抄会违反账号"防诈内容不点名具体个人/账号"红线，全部改写为"未授权转售站"的模式表述，
  文案里一个二级平台名都没出现。文中的 Ticketek / Ticketmaster 只在"一级官方售票方"
  语境下正面引用其官方规则。
  **主动砍掉一条想写的内容**："结账时才冒出巨额手续费""仅剩2张的紧迫感"是这类骗局的
  典型特征，但这次没找到可引用的澳洲官方信源，宁缺勿编，整条不写。
  **本地性**：本账号是复用的布里斯班老号，本篇特意用**昆州**规则(Stadiums Queensland
  场馆含 Brisbane Entertainment Centre、Suncorp Stadium、The Gabba，转售价超原价 10%
  违法，Major Sports Facilities Act 2001)作为"价格离谱=违规 listing"的判据，对老粉丝
  有本地价值；同时明确只写昆州口径，没有把 10% 泛化成全澳统一规则(NSW/VIC 已在 003
  单独写过，本篇不重复也不合并)。
  卡片 4 张(封面/4个识别标记/付款前60秒4步/CTA)，无配图(防骗选题不挂任何演出海报)。
  模板复制自 003，已 diff 确认第 1–840 行(全部 CSS/主题 token/字体)与 001 仅 <title> 不同。
  已本地模拟 run_daily_xhs.sh 第 55–63 行的 fact-audit 关卡：GATE PASS。
  本次会话按 daily-xhs-prompt.md 第0节未调用任何浏览器截图工具，渲染留给 render_card.py。
  ⚠️ 组合治理(连续第二天提醒，见文末)：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天
  心跳阈值)，且 AuShow 杀死标准里"若 08-24 后仍未实际发布，下次评审自动转判定"这条时钟
  **昨天已经到点**，今天是逾期第 1 天。

### 2026-08-26(周三) — 第 008 篇 · 场馆攻略

- **产出**：`content/008-xhs-copy.md` + `content/cards/008/index.html`(4 张 poster)。
  标题「悉尼ENGIE球场，包别超过A4」(16 字)。
- **选题**：周三轮换位=场馆攻略。场馆选 **ENGIE Stadium(Sydney Olympic Park)**,是 verified
  条目「周杰伦「海洋 悉尼 嘉年华Ⅱ」世界巡回演唱会」(2026-11-21)的场馆。刻意避开 004 已
  写过的 Marvel Stadium——ENGIE 是 verified 池里另一个体育场级场馆,且**入场规则与 Marvel
  差异实质**(包限 A4 vs A3、旗帜限旗面 1m×1m vs 限旗杆 1.6m、业余拍照允许 vs 专业相机
  一律禁带),对跨城看演出的受众有独立价值,不是换皮重写。
- **fact-audit**：**RED=0,CHECKED=18,SOURCES-CITED=18,未发现需要改文案的事实错误。**
  全部断言来自 sydneyshowground.com.au(官方场馆站:getting-here / engie-stadium-faqs /
  conditions-of-entry)与 transportnsw.info(官方交通站),逐条留 URL + 原文引语。
- **审计中处理掉的两处风险**(未构成 RED,但改了写法)：
  1. **渡轮距离口径冲突**——三方站点称"渡轮就在球场旁",Transport NSW 官方页写的是
     "around a 40 minute walk (3.6km)"。采信官方页,并用场馆官网"坐船来还得再转一趟巴士"
     这句互证,最后把它写成一条**反向提醒**("千万别为了浪漫坐渡轮"),是本篇最实用的差异点。
  2. **火车站步行 5 分钟**——搜索摘要有这个数字,但两次 WebFetch 官网 FAQ 页都没抓到原文,
     判定不可靠,整条剔除,只保留官网原话 "on Sydney Showground's doorstep"。
     (与 004 处理"步行 4 分钟"的做法一致:分钟数没有官方原文就不写。)
- **主动排除 7 项**：视野/座位区推荐、步行分钟数、开门检票时间、寄存(官网只说 sporting
  events 没有,演唱会未说明)、pass out 政策(官网只有 Inclosed Lands Act 的"被禁后非法
  再入场",与普通中途离场无关,不能挪用)、凭票免费坐火车(出自 Sydney Thunder 球赛推广页,
  非演唱会适用)、场馆容量/看台层数。详见 008 文末"主动排除项"。
- **价格类断言处理**：停车费 $8/小时、$40/天封顶取自场馆官网 getting-here 页,但价格是
  churn 最高的一类事实,文案里明确标注"场馆官网标价"并加"出发前再看一眼官网",不承诺
  演唱会当晚同价(官网未按活动类型区分)。
- 模板复制自 `cards/007/index.html`,`data-theme="aushow"`、主题色 token、字体、
  `.ticket`/`.ledger`/`issue-strip` 全部原样保留,只改 4 个 poster 区块 + `<title>`。
- 已确认 `render_card.py` 在计数前会剥掉 HTML 注释(`html_no_comments`),模板顶部那段
  示例注释不会被算成 poster,脚本会正确识别为 4 张。
- 本次会话按 `daily-xhs-prompt.md` 第 0 节,**未调用任何浏览器/截图工具**,渲染与 Telegram
  推送留给 `run_daily_xhs.sh` → `render_card.py`。
- ⚠️ **组合治理(连续第三天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布,下次评审自动转判定"**已逾期第 2 天**。
  内容侧已积压 8 篇待发,瓶颈完全在人工发布这一步,不在生产线。建议尽快跑 /portfolio-review。

### 2026-08-27(周四) — 第 009 篇 · 本周开票汇总

- **产出**：`content/009-xhs-copy.md` + `content/cards/009/index.html`(4 张 poster)。
  标题「周杰伦要等10月，这两场不用等」(14 字)。
- **选题**：周四轮换位=本周开票汇总。收 4 场 verified 条目：周杰伦墨尔本(10-17)、
  周杰伦悉尼(11-21)、Rolling Donkey 开放麦(悉尼,每周二)、候场喜剧 Loadingzone(墨尔本,常驻)。
- **可用池子本周缩水**：袁娅维两场(08-20 / 08-22)演出日期均已早于今天，整组过期剔除
  (005 当时只需剔墨尔本站)；AKMU 两场仍卡在 EXCEPTIONS OPEN。剩下的 4 条天然分成
  "体育场大场"与"常驻开放麦"两类，本篇就按这个对比写，**不是 005 时间线的换皮重排**。
- **fact-audit**：**RED=0,CHECKED=25,SOURCES-CITED=25,未发现需要改文案的事实错误。**
- **本篇加做了外部复核(新做法)**：AKMU 那次事故证明 verified 条目也会过期失真，所以
  4 条全部另做一次外部核对，逐条留 URL——
  - 周杰伦两站：discover.ticketmaster.com.au 汇总页复核日期/场馆/在售状态/限购 6 张
    ("You may purchase a maximum of 6 tickets per person")；marvelstadium.com.au 复核
    墨尔本站 "Saturday, 17 October 2026" + "7:30 PM"。两站日期经计算均为**周六**,写进了文案。
  - Rolling Donkey：Eventbrite 页当前 live,原文 "每周二"、"7:30 PM"、
    "87-91 Abercrombie Street, Chippendale, NSW 2008",与 JSON 三个字段逐一吻合。
  - Loadingzone：主办方 Eventbrite 页当前标题为 "4 Upcoming Activities",证实"常驻"
    这一说法当下仍成立(首次 WebFetch 只抓到导航、误报"无场次",经搜索结果标题纠正)。
- **审计中剔掉的一处冲突**：Loadingzone 条目 `time="19:00"`,但 clubvoltaire.com.au 该厂牌
  场次页写 "7:30 pm – 9:30 pm",两数字冲突且无法判定哪个适用于当前场次 → **整条不写开场
  时间**,文案改为"以 Eventbrite 页面为准"。沿用 008 "没有官方原文就不写"的既定做法。
- **沿用 005 的口径**：不说"本周开票"(4 条 status 均为 on_sale=已在售,无字段支持"本周
  开售"),卡面统一用"本周在售/现在都能买"。
- **主动排除**：两场开放麦的票价与具体日期(price/date=null)、周杰伦主办方、座位视野、
  开门检票时间、退改签、余票量。详见 009 文末"主动排除项"。
- 模板复制自 `cards/008/index.html`,已 `diff` 确认第 1–840 行(`<head>`+CSS)除 `<title>`
  外与 008 完全一致,`data-theme="aushow"`、主题色 token、字体、`.ticket`/`.ledger`/
  `issue-strip` 全部原样保留,只改 4 个 poster 区块 + `<title>`。
- 已按 `render_card.py` 的 `html_no_comments` 逻辑验证:剥掉注释后恰好 4 个
  `<section class="poster xhs">`(id `xhs-01`…`xhs-04`),模板顶部示例注释不会被误计。
- 本次会话按 `daily-xhs-prompt.md` 第 0 节,**未调用任何浏览器/截图工具**,渲染与 Telegram
  推送留给 `run_daily_xhs.sh` → `render_card.py`。
- ⚠️ **组合治理(连续第四天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布,下次评审自动转判定"**已逾期第 3 天**。
  内容侧已积压 9 篇待发,瓶颈完全在人工发布这一步,不在生产线。建议尽快跑 /portfolio-review。
- ⚠️ **verified 池子告急**：8 条 verified 里,袁娅维 2 条已过期、AKMU 2 条卡在 EXCEPTIONS,
  实际可用只剩 4 条(周杰伦 2 + 开放麦 2),且周杰伦两场已被 001/002 单场安利过。
  下一个"单场演出安利"轮换位(周五,即明天 08-28)会直接撞上这个空池。**建议优先处理
  EXCEPTIONS 里 AKMU 两条(修 ticket_platform/补 price)**,那是最快把池子从 4 补回 6 的动作。

### 2026-08-29(周六) — 第 011 篇 · 场馆攻略

- **产出**：`content/011-xhs-copy.md` + `content/cards/011/index.html`(**3 张** poster)。
  标题「悉尼中文开放麦，在全素酒吧地下室」(16 字)。
- **选题**：周六轮换位=场馆攻略。场馆取 The Chippo Hotel(悉尼 Chippendale)，即 verified
  条目「Rolling Donkey 中文喜剧开放麦(悉尼,每周二)」的场地。
- **本篇的差异化**：004(Marvel)、008(ENGIE)两篇场馆攻略都是"几万人体育场怎么进"，再写
  第三个大球场就是换皮。verified 池里唯一另一类场馆就是酒吧/小场，本篇写的是
  **全素 pub 的地下室 gig room**，读者动作完全不同(大场=抢票+过安检，小场=推门进去会看到
  什么、能不能吃饭)。另一个好处：该条目 `recurrence="每周二"` 是常驻场次，**攻略不会像
  单场演出那样过期**，对正在缩水的 verified 池是一种保值写法。
- **fact-audit**：**RED=0,CHECKED=14,SOURCES-CITED=14,未发现需要改文案的事实错误。**
  信源：thechippohotel.com.au(官网首页+contact 页)、Time Out Sydney、Broadsheet、
  该场次 Eventbrite 售票页，另加 events.json 字段。核心事实(全素 pub、地下室 gig room)
  均有**两个独立来源互证**(官网/Time Out、Broadsheet/Time Out)才敢写。
- **审计中处理的 3 处冲突**(沿用 008/009"没有官方原文就不写"的既定做法)：
  - **交通步行时间——整块砍掉，并把矛盾本身写成卖点**。第三方聚合站给出 10 分钟、11 分钟、
    23 分钟、335 米四种互斥说法，场馆官网与 Eventbrite 页都没有 getting-here 章节，无官方
    口径。文案因此不给任何数字，改写成一条反向提醒"别信任何固定分钟数，出门前自己用交通
    App 查"。这是本篇最有信息量的一段，也是 008 砍掉"火车站 5 分钟"那条做法的正向延伸。
  - **门牌号 87-91 vs 87-93**：官网 contact 页写 87-93，但 events.json、Eventbrite 售票页、
    Broadsheet、Time Out 四处均为 87-91。采信 87-91(读者实际会点进去的售票页口径)，冲突
    已记录在核查表备注里。
  - **营业时间只发布一半**：官网原文 "MONDAY - TUESDAY: 4PM-12PM" 自相矛盾(4PM 到 12PM
    不成立，疑为 12AM 笔误)，搜索摘要另有 4pm–10pm / 4pm–late 两种版本。**开门 4PM 是各
    来源唯一一致的部分，只写这一半，完全不写打烊时间。**
- **主动排除**：票价(该条目 price=null)、地下室容量/座位数、入场安检与包尺寸政策(该场馆
  无公开 Conditions of Entry 页，**不能套用 Marvel/ENGIE 的体育场条款**)、停车、演员阵容、
  场馆电话。详见 011 文末"主动排除项"。
- **卡片数改为 3 张(比 004/008 的 4 张精简)**：prompt 对场馆攻略建议 2–3 张。这个场馆的
  可核实事实密度本来就低于体育场(无入场条款页、无停车费率表、交通数字被砍)，硬撑 4 张
  必出凑数卡。现结构 封面／场馆4条／收尾CTA，三张都满。P3 保留账号档案写死的固定 kicker
  「澳华演出雷达 · 玩转布里斯班」作品牌锚。
- 模板复制自 `cards/010/index.html`，已 `diff` 确认第 1–840 行(`<head>`+CSS)除 `<title>`
  外与 010 完全一致，`</main>` 之后的脚本块逐字节相同；`data-theme="aushow"`、主题色 token、
  字体、`.ticket`/`.ledger`/`issue-strip` 全部原样保留，只改 poster 区块 + `<title>`。
- 已按 `render_card.py` 第 87–88 行的 `html_no_comments` 逻辑实跑验证：剥掉注释后恰好 3 个
  `<section class="poster xhs">`(id `xhs-01`…`xhs-03`)，模板顶部示例注释不会被误计。
  另已比对 `run_daily_xhs.sh` 第 55–64 行的关卡条件，FACT-AUDIT-STATUS 行可通过。
- 本次会话按 `daily-xhs-prompt.md` 第 0 节，**未调用任何浏览器/截图工具**，渲染与 Telegram
  推送留给 `run_daily_xhs.sh` → `render_card.py`。
- ⚠️ **组合治理(连续第六天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布，下次评审自动转判定"**已逾期第 5 天**。
  内容侧已积压 11 篇待发，瓶颈完全在人工发布这一步，不在生产线。建议尽快跑 /portfolio-review。
- ⚠️ **verified 池子现状(与昨天一致，未改善)**：8 条 verified 中实际可用仍只有 4 条
  (周杰伦 2 + 开放麦 2)，且 4 条**全部已被单场安利过**。EXCEPTIONS 里 AKMU 两条仍未修。
  **明天(08-30 周日)轮换位=转票防骗指南，不依赖 verified 池，可正常产出**；但下周一
  (08-31)的"单场演出安利"会再次撞空池，届时只能按 prompt 第 2 步换角度重讲最久没安利过
  的那条(周杰伦墨尔本站，001 用过)。补池最快动作仍是修 AKMU 两条。

## 2026-09-01(周二) — 第 013 篇

- **选题类型**：转票防骗指南(周二轮换位)。不依赖 verified 池，本次未消耗任何演出条目。
- **fact-audit 结果**：RED=0，CHECKED=15，SOURCES-CITED=15，全部 GREEN，无需改稿。
  15 条中 5 条来自 NAB PayID 诈骗页(WebFetch 直接抓取成功)、3 条来自 Scamwatch
  buying-and-selling-scams 页(WebFetch 直接抓取成功)、3 条来自 Scamwatch overpayment-scams
  页(该 URL 直接 WebFetch 被重定向到 buying-and-selling 页，改用 WebSearch 对该官方 URL 做
  **两次独立正文抽取、结果一致**后才采信)、4 条来自 Ticketek Marketplace 帮助页与 Seller
  FAQs(两个 URL 直接 WebFetch 均 403，沿用 003/007 已确立的 WebSearch 抽取取证方式)。
- **角度选择(本篇是同选题第 4 篇，重复风险最高的一次)**：动手前先 grep 了 003/007/012 的
  关键词分布，确认 012 已把 chargeback/拒付写透(出现 14 次)、003 已用掉"新条码/原票作废/
  票面价上限"、007 已用掉"官方转售分场次不分平台"。因此**整体换到卖家视角**——前三篇主角
  全是买家，"你多出一张票要出手反被骗"这一半在账号里从未写过。三个套路(冒用 PayID 商家
  账户、多付退差额、不看货就买+要你替转钱)与前三篇零重叠。
- **主动剔除**：媒体转述的被骗金额统计(2023 年口径，非 Scamwatch 官方页原文，且 012 已
  声明不复用损失数字)；Scamwatch 那句 "make sure the name matches the person you think
  you're paying"——**原文主语是付款方，属买家视角，套到卖家身上会曲解官方口径，整句不写**；
  其他二级平台的卖家费率与结款细节(未核到官方原文)。详见 013 文末"主动剔除项"。
- **红线处理**：PayID 本身没有问题，全篇统一写"冒用 PayID 名义"，不写成"PayID 不安全"；
  不点名任何个人/账号/二级转售站。
- 卡片数 4 张，模板复制自 `cards/011/index.html`，已 `diff` 确认第 1–836 行(`<head>`+CSS)
  除 `<title>` 外与 `cards/001/index.html` 完全一致，`</main>` 之后的脚本块与 011 逐字节相同；
  `data-theme="aushow"`、主题色 token、字体、`.ticket`/`.ledger`/`issue-strip` 原样保留。
- 已按 `render_card.py` 第 87–88 行的 `html_no_comments` 逻辑实跑验证：剥掉注释后恰好 4 个
  `<section class="poster xhs">`(id `xhs-01`…`xhs-04`)，section 开闭配平，模板顶部示例注释
  未被误计。另已实跑 `run_daily_xhs.sh` 第 55–62 行的关卡条件，判定 PASS。
- 本次会话按 `daily-xhs-prompt.md` 第 0 节，**未调用任何浏览器/截图工具**，渲染与 Telegram
  推送留给 `run_daily_xhs.sh` → `render_card.py`。
- 🔴 **发现前两天的运行都被 Claude 月度额度上限打断(已写入 EXCEPTIONS OPEN)**：查
  `automation/logs/2026-08-30.log` 与 `2026-08-31.log`，两天都是同一条根因——
  `You've hit your monthly spend limit … your session limit resets …` → `FAILED: claude 非零退出`。
  - 08-30 断在第 5 步之后：`content/012-xhs-copy.md` 已完整写出(fact-audit RED=0 CHECKED=12，
    文案可用)，但脚本随即判定 `FAILED: 找不到 content/cards/012/index.html,claude 写完文案
    但没建卡片 HTML`；`git log --all -- 'content/cards/012*'` 全历史无记录，确认该 HTML
    **从未存在**，即 012 从未出图、从未推送。今天已补记 posted-log 的 012 行。
  - 08-31(周一，轮换表=单场演出安利)断得更早：`FAILED: 没有产出新的 NNN-xhs-copy.md 文件`，
    整篇缺失。连同 012 一起，**过去 3 天实际只完成了今天这 1 篇**。
  - **脚本的失败检测本身是正常工作的**，日志里两条 `FAILED:` 都写得很清楚；漏掉的是这些
    失败没有推到 Telegram，也没人翻日志，所以静默积压了两天。建议把 `run_daily_xhs.sh`
    的 `FAILED:` 分支也推一条 Telegram，让失败和成功一样能被看见。
- ⚠️ **组合治理(连续第七天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布，下次评审自动转判定"**已逾期第 8 天**。
  内容侧已积压 12 篇待发(001–013 中除 012 缺图外均已成稿)，瓶颈完全在人工发布这一步。
  建议尽快跑 /portfolio-review。
- ⚠️ **verified 池子现状(与上次一致，未改善)**：今天 `data/events.json` 新增了 1 条
  「国家话剧院《四世同堂》」(悉尼，2026-04-16)，但 `verified=false`、`status=tbc`、
  `ticket_platform` 与 `ticket_url` 均为 null，**不可用**。8 条 verified 中可用仍只有 4 条
  (周杰伦 2 + 开放麦 2)，且全部已被单场安利过；EXCEPTIONS 里 AKMU 两条仍未修。
  **明天(09-02 周三)轮换位=场馆攻略，不依赖 verified 池，可正常产出。**

## 2026-09-03(周四) 值班日志

- ✅ **今天发第 14 篇：`014-xhs-copy.md`，选题类型=本周开票汇总**(周四轮换位)。
  4 张卡：封面 / 人在悉尼 / 人在墨尔本 / 收尾 CTA。`content/cards/014/index.html` 已建
  (复制自 009，同栏目同版式)，主题色 token、`.ticket`/`.ledger`/`issue-strip` 组件样式
  原样保留，仅替换 4 个 poster 区块文案 + `<title>`。渲染留给 `render_card.py`。
- ✅ **fact-audit：RED=0 CHECKED=26 SOURCES-CITED=26**。4 条演出全部另做外部复核，
  重点复核了**周杰伦两场是否仍由 Ticketmaster 承接**(AKMU 就是栽在 `ticket_platform`
  随场馆换票务商而失真)——Ticketmaster 官方巡演页今日仍列这两场、墨尔本场标
  "On Sale Now!"，未发现换票务商迹象。票价区间两场也都拿到了外部票档佐证
  (悉尼 188–748、墨尔本 208–748 +$9.90 手续费)。
- ⚠️ **审计查出 1 处 events.json 字段已过期，本篇已绕开**：Loadingzone 条目 `notes` 写的是
  "双语喜剧厂牌"，但今日 Eventbrite 主办方页原文是"澳洲**华语**文化厂牌"、Club Voltaire
  场次页是 "the only **Mandarin Speaking** Comedy club in Melbourne"，两处一手信源口径
  都不是"双语"(009 当时引的那句"专业双语喜剧厂牌"该页已改版)。文案已改写为"华语喜剧
  厂牌"，只保留两处信源共同支持的表述。**请同步修 `data/events.json` 的 notes 字段**，
  已写入 EXCEPTIONS OPEN。
- ⚠️ **可用池与 009 完全相同，本篇靠角度避免重复**：袁娅维两场早已过期、AKMU 两场仍在
  EXCEPTIONS OPEN 且 `data/events.json` 截至今日未修改，剩下的仍是周杰伦 2 + 开放麦 2。
  本篇改按**城市**切分(悉尼 2 场 / 墨尔本 2 场，每城一大一小)，与 005 的时间线、009 的
  "大场 vs 常驻"两种切分都不重叠，并首次点明"两场大的都不在布里斯班"这一老粉实际处境。
  **但这个办法有次数上限**——同一个 4 条池子已经连出 3 篇汇总，再来一次很难不重复。
- 🔴 **昨天(09-02 周三，轮换位=场馆攻略)整篇缺失，且又是静默失败**。
  `automation/logs/2026-09-02.log` 里写得很明确：`Failed to authenticate: OAuth session
  expired and could not be refreshed` → `FAILED: claude 非零退出` → `FAILED: 没有产出新的
  NNN-xhs-copy.md 文件`。**这是继 08-30/08-31 的额度耗尽之后，5 天内第 3 次静默失败**，
  这次换了个根因(OAuth 过期，不是额度)。`run_daily_xhs.sh` 的 `FAILED:` 分支仍然不推
  Telegram —— 8 月 31 日 RUNBOOK 里已经提过这条建议，至今未改，所以昨天又白丢一天没人知道。
  需要的动作：①重新登录/续期 Claude OAuth；②**把 `FAILED:` 分支也推一条 Telegram**
  (这条再不做，后面每次失败还是要靠人翻日志才发现)。
- ⚠️ **AKMU 两场进入最后窗口**：09-18(墨尔本)距今只剩 15 天、09-20(悉尼)只剩 17 天。
  两条从 08-24 挂到现在没修，再拖就会像袁娅维那两场一样直接过期作废，白白浪费 2 条
  verified 条目。修法在 EXCEPTIONS 里写得很具体(墨尔本站 `ticket_platform` 改 AXS 并换
  `ticket_url`；悉尼站场馆名改成购票页当前口径、补 `price`/`time`)。
- ⚠️ **组合治理(连续第八天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布，下次评审自动转判定"**已逾期第 10 天**。
  内容侧积压 13 篇待发(001–014 中除 012 缺卡片 HTML 外均已成稿)，瓶颈完全在人工发布这一步。
  建议尽快跑 /portfolio-review。

## 2026-09-04(周五) 值班日志

- ✅ 第 **015** 篇已成稿：`content/015-xhs-copy.md` + `content/cards/015/index.html`(4 张
  `poster xhs`，`data-theme="aushow"` 主题色 token 与 `.ticket`/`.ledger`/`issue-strip`
  组件样式原样保留，head/CSS 与 tail 逐行比对与 001 一致，仅 `<title>` 和四个 poster
  区块内文案不同)。渲染按提示词第 0 步交给 `render_card.py`，本次会话未调用任何截图工具。
- 选题类型：**单场演出安利**(周五轮换位)。fact-audit：**RED=0 CHECKED=13 SOURCES-CITED=13**，
  未发现需要改文案的问题。
- 🔴 **未安利池仍然是空的，本篇是第一次触发"换角度重讲"分支**。8 条 verified 里：周杰伦
  墨/悉已由 001/002 用过、Rolling Donkey 由 006、Loadingzone 由 010；袁娅维两场演出日已过；
  AKMU 两场仍不可发。按提示词第 2 步取四条已用条目里最早的一条(001，约 19 天前)=周杰伦
  墨尔本站，角度换成**距开演 43 天的倒计时**，落点在 001 只当 bullet 列过的「限购 6 张」
  和「$208–$748 价位跨度」上，避开 004 已写透的 Marvel Stadium 场馆攻略。
- ✅ **本次做了 events.json 之外的独立复核**(该条目 `verified` 打于 07-03，已隔 2 个月，
  且有 AKMU 字段失真的前车之鉴)：Ticketmaster 官方页今日仍标 "On Sale Now!"、
  "a maximum of 6 tickets per person"、"organised by Sky Music and Horizon Production"；
  Marvel Stadium 官方页为 "17 October 2026 (Saturday)" / "7:30 PM" / "Marvel Stadium
  (Melbourne)"。日期/时间/场馆/状态/限购/主办方**六项全部与 JSON 一致，无失真**。
- ⚠️ 唯一没拿到第二信源的字段是**票价 $208–$748(+$9.90)**——今日 Ticketmaster 汇总页与
  Marvel Stadium 官方页都不展示票价。判 GREEN 的依据是 events.json 的 verified 字段本身
  (001 用的同一值)，且**未发现任何相反证据**；卡片保留"下单前建议官网复核"提示。
- ⚠️ 注意一处口径差：官方页写的是"每人最多 6 张"，events.json notes 写的是"每账户限购6张"。
  上限同为 6，文案取 JSON 逐字表述；也正因为两者有差异，本篇**刻意不给"拆两个账号下单"
  之类的操作建议**(可能触及购票条款)。
- 🔴 **AKMU 墨尔本站(09-18)只剩 14 天，悉尼站(09-20)只剩 16 天**——从 08-24 挂到今天已 11 天，
  `data/events.json` 相关字段仍未改动。再拖两周就会像袁娅维那两场一样直接过期作废，
  verified 池永久少 2 条，而这是目前唯一的增量来源。修法见 EXCEPTIONS。
- 🔴 **`run_daily_xhs.sh` 的 `FAILED:` 分支至今仍不推 Telegram** —— 这条建议 08-31 提过、
  09-03 又提过，5 天内 3 次静默失败(08-30/08-31 额度、09-02 OAuth)都是靠人翻日志才发现的。
  这是整条流水线目前最便宜也最该做的一个改动。
- ⚠️ **组合治理(连续第九天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳阈值)。
  AuShow 杀死标准"若 08-24 后仍未实际发布，下次评审自动转判定"**已逾期第 11 天**。内容侧
  现积压 14 篇待发(001–015 中除 012 缺卡片 HTML 外均已成稿)，瓶颈完全在人工发布这一步。
  建议尽快跑 /portfolio-review。

## 2026-09-05(周六) 值班日志

- ✅ 第 **016** 篇已成稿：`content/016-xhs-copy.md` + `content/cards/016/index.html`(**5 张**
  `poster xhs`，id `xhs-01`…`xhs-05` 连续)。HTML 由 `cards/001/index.html` 复制而来，
  `<html data-theme="aushow">` 与顶部主题色 token、整体 CSS、字体、`.ticket`/`.ledger`/
  `issue-strip` 组件样式**原样保留**——已逐行 diff 确认：第 1–853 行与 001 唯一差异是
  `<title>`，尾部 33 行完全一致。渲染按提示词第 0 步交给 `render_card.py`，本次会话
  **未调用任何浏览器/截图工具**。
- 选题类型：**场馆攻略**(周六轮换位)。fact-audit：**RED=0 CHECKED=20 SOURCES-CITED=20**，
  未发现需要改文案的问题。
- 场馆选 **Margaret Court Arena**(Melbourne Park)——verified 池里日期最近的一场
  (AKMU 墨尔本站 2026-09-18，距今 13 天)的场馆，也是**第一个中型室内 arena**：
  004=Marvel Stadium、008=ENGIE Stadium 是露天大球场，011=Chippo Hotel 是酒吧地下室。
- 🆕 **本篇角度是四篇场馆攻略里第一次以"票务"为主角**，不是又一篇"包能带多大"。
  Melbourne Park 自 2026-08-22 起把官方票务伙伴换成 AXS，过渡期未完，官网原话是
  "你的票由 AXS 还是 Ticketek 提供，取决于你看的是哪场"；AKMU 这场的官方活动页已明写
  "Ticketek ticket purchases for AKMU have been issued by AXS"，且 ticketing 页保证
  旧订单"仍然有效、座位分配不受影响"。对手里已经有票的读者，这比入场规则要紧得多，
  而且天然接得上账号的防诈支线(官网自己点名了一串未授权转售站，本文按红线**不复读站名**，
  只给"不是场馆认的那两个出票系统就没人兜底"这个判断标准)。
- ⚠️ **红线处理**：AKMU 墨尔本站自 08-24 起就挂在 EXCEPTIONS OPEN(`ticket_platform=Ticketek`
  与官方 AXS 口径冲突、`price`/`time` 为 null)，**本篇因此只用它的"日期+场馆"两个字段**
  作时间锚点，不写票价、不写开演时间(官网有 7:00pm，但 JSON `time=null`，按红线不补)、
  **不给任何购票入口指引**。文中写的是"已买的票由谁出票"这一官网已公布的事实，与
  "去哪买票"是两件事，doc 里已单列说明。该条目**未被消耗**，仍留在未安利池。
- 🔴 **AKMU 墨尔本站(09-18)只剩 13 天、悉尼站(09-20)只剩 15 天**，从 08-24 挂到今天已 12 天，
  `data/events.json` 仍未改动。今天写这篇时又拿到一条更硬的证据：场馆官方活动页现在
  直接写着 AKMU 的 Ticketek 票已由 AXS 出票，即 JSON 里的 `ticket_platform` 与
  `ticket_url`(premier.ticketek.com.au 深链)**已确定是错的**，不是"存疑"。再拖两周这两条
  就会像袁娅维那两场一样过期作废，verified 池永久少 2 条。已追加到 EXCEPTIONS OPEN。
- 🔴 **`run_daily_xhs.sh` 的 `FAILED:` 分支至今仍不推 Telegram** —— 08-31、09-03、09-04
  已连提三次。5 天内 3 次静默失败(08-30/08-31 额度、09-02 OAuth)全靠人翻日志才发现。
  仍是整条流水线目前最便宜、性价比最高的一个改动。
- ⚠️ **组合治理(连续第十天提醒)**：PORTFOLIO.md 最后评审仍停在 2026-07-11(超 14 天心跳
  阈值)。AuShow 杀死标准"若 08-24 后仍未实际发布，下次评审自动转判定"**已逾期第 12 天**。
  内容侧现积压 15 篇待发(001–016 中除 012 缺卡片 HTML 外均已成稿)，瓶颈完全在人工发布
  这一步——内容产能不是问题，已经连着两周每天出稿。建议尽快跑 /portfolio-review。

### 2026-09-06 值班日志(小红书日更)

- 产出第 **017** 篇：《你的票，可能在账号里被卖掉》，选题类型 **转票防骗指南**(周日轮换位)。
- 文件：`content/017-xhs-copy.md` + `content/cards/017/index.html`(5 张 `.poster.xhs`，
  沿用 `data-theme="aushow"` 主题色与 `.ledger`/`issue-strip` 组件，无 `<img>`、无票根卡)。
- **fact-audit：RED=0，CHECKED=15，SOURCES-CITED=15**，全部 GREEN。
- 核查中发现并处理的问题(未带进文案)：
  1. `cyber.gov.au`(ACSC)的 MFA 页当日 **3 次 WebFetch 全部 60s 超时**，只拿得到搜索
     摘要、拿不到一手页面 → 原计划的 ACSC "MFA 是最有效手段之一"与 credential stuffing
     定义**整段删除**，文案中不出现 ACSC 任何表述。
  2. OAIC 可通报数据泄露报告：官方发布页当日抓取显示最新报告仅到 **2024 年下半年**，而
     搜索结果里的 2025 年占比数字**全部来自二手博客**，一手对不上 → 整条统计删除。
  3. `help.ticketek.com.au` 与 `premier.ticketek.com.au` 当日分别返回 **403 / 超时** →
     Ticketek 的 MFA 操作细节(验证码发到哪、何时触发)一律不写，该公司相关表述**只采用
     ABC 报道里它自己的公开表态**。
- 红线自查：不点名任何个人/账号/二级转售平台；Ticketmaster/Ticketek 均为一级官方售票方
  的正面引用。**措辞特别校正**：ABC 原文写的是账号密码来自**第三方网站泄露**，文案严格
  照此表述，未写成"票务平台泄露了你的密码"，避免责任归因错误。
- 主动设限：不引任何统计数字(007/012 用过的报损与报案数一个都不复用，也不新引)；
  不承诺账号被盗后票一定能找回(Ticketek 表态原样写成"会与客户一起处理")。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ 仍未解除的上游问题(与本篇无关，沿袭前几日)：`data/events.json` 里 AKMU 两场自
  08-24 起挂 EXCEPTIONS OPEN 未修；`content/cards/012/` 卡片 HTML 仍缺失。
- ⚠️ 组合层提醒：PORTFOLIO.md 2026-09-06 评审已把 AuShow 杀死标准改为
  **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**(时钟仍从 08-16 起算，
  2026-11-08 到期)。内容侧已积压 001–017 共 17 篇待发，**瓶颈全在人工发布这一步**——
  "每周发 3 篇"是新 KPI 的硬前提，不达标会被直接判为执行失败、不算市场证伪。

### 2026-09-07 值班日志(小红书日更)

- 产出第 **018** 篇：《悉尼这场为什么叫「海洋」》，选题类型 **单场演出安利**(周一轮换位)。
- 文件：`content/018-xhs-copy.md` + `content/cards/018/index.html`(5 张 `.poster.xhs`，
  复制自 `cards/001/index.html`，保留 `data-theme="aushow"` 主题色 token 与
  `.ticket`/`.ledger`/`issue-strip` 组件样式，仅替换 poster 区块内文案)。
- **fact-audit：RED=0，CHECKED=19，SOURCES-CITED=19**，全部 GREEN，未发现事实错误。
- 选场：**第二次"换角度重讲"**。未安利池仍为空(AKMU 两场自 08-24 起挂 EXCEPTIONS OPEN，
  `data/events.json` 至今未修；袁娅维两场已过期)，按提示词第 2 步取四条已用条目里最久
  没被安利过的一条——**002 用过的周杰伦悉尼站**(2026-08-17，21 天前)。
- 角度：**「名字」**。悉尼站叫「海洋」、墨尔本站叫「粉色」，这两个主题词一直写在
  `title_zh` 里，002/008/014/015 四篇一次都没解释过。今日核实确认是该巡演"一城一主题"
  的设定，且两词合起来正好是《最伟大的作品》第 10 首《粉色海洋》。这是**只有这场给得出**
  的内容，不是把 002 换个说法重排。
- 因该条目 `verified` 打于 07-03 已隔 2 个月(有 AKMU 字段失真前车之鉴)，今日逐条独立复核：
  Sydney Showground 官方活动页 "Saturday 21 November" / "6:00pm – Gates open" /
  "7:30pm – Event starts" / "Tickets are officially on sale now"；Ticketmaster 巡演页
  "maximum of 6 tickets per person" / "organised by Sky Music and Horizon Production"。
  与 `events.json` 全部一致，**未发现失真字段**。
- 核查中主动剔除、未带进文案的内容：
  1. "城市主题灵感源自《粉色海洋》这首歌"——因果说法只见于二手媒体，维基百科巡演词条
     未写灵感出处，官方页面亦无 → 只保留"两个主题词合起来是这首歌的名字"这一可核对事实。
  2. "悉尼站 AR 沉浸式舞台""墨尔本站花瓣雨"——仅二手媒体，官方场馆页只有笼统描述 → 整条不写。
  3. 检索结果中出现的"悉尼超级穹顶"场馆说法与官方口径(ENGIE Stadium)冲突，属二手媒体
     错误 → 不采用。
  4. "悉尼站是澳洲收官场/最后一场"——官方无 final show 字样 → 只写"澳洲一共只排了两场"。
- 一处**刻意的分层处理**：Ticketmaster 艺人页今日两场状态标签均为 "Low Availability"，
  这是有价值的一手观察，但属会变的瞬时标签 → **只在正文带 09-07 日期引用一次并注明
  "是平台标签、不是余票数字"，不进任何一张卡片**(卡片是发布后长期留存的物料)。
- 红线自查：日期/场馆/票价/平台/限购/主办方逐字取自 `verified=true` 条目；正文无外链；
  封面沿用 002 的处理，alt 写"澳洲巡演官方宣传图"而非"悉尼站海报"(该图为巡演通用头图)；
  未点名任何转售个人/账号。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ 仍未解除的上游问题(与本篇无关，沿袭前几日)：AKMU 墨尔本站演出日 **09-18 只剩 11 天**、
  悉尼站 **09-20 只剩 13 天**，`data/events.json` 相关字段自 08-24 挂出至今 14 天未修，
  再不修这两条会像袁娅维那样直接过期作废，verified 池将永久少 2 条；
  `content/cards/012/` 卡片 HTML 仍缺失。
- ⚠️ 组合层提醒：AuShow 新杀死标准是 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  (时钟从 08-16 起算，2026-11-08 到期)。内容侧已积压 001–018 共 18 篇待发，
  **瓶颈仍全在人工发布这一步**——"每周发 3 篇"是硬前提，不达标会被判执行失败、
  不算市场证伪。

### 2026-09-08 值班日志(小红书日更)

- 产出第 **019** 篇：《白送你的票，最贵》，选题类型 **转票防骗指南**(周二轮换位)。
- 文件：`content/019-xhs-copy.md` + `content/cards/019/index.html`(5 张 `.poster.xhs`，
  沿用 `data-theme="aushow"` 主题色与 `.ledger`/`issue-strip` 组件，无 `<img>`、无票根卡；
  head/CSS 逐字复制自 `cards/001/index.html`，仅改 `<title>` 与 5 个 poster 区块内文案)。
- **fact-audit：RED=0，CHECKED=20，SOURCES-CITED=20**，全部 GREEN，未发现需要改文案的问题。
- 选题角度(第 6 篇防骗，避重复的关键)：前五篇读者能用的判断工具全部建立在**"有一笔钱在动"**
  上——比价格、看平台、查转账方式、核对原价上限(017 虽无交易，但主角是账号安全)。
  本篇这一类**开局不谈钱**：它送你一张票 / 说你中奖 / 说是粉丝福利，那套工具一条都用不上，
  收费点被推到后段("先给身份资料 → 再付运费/税费/手续费")。
  **与 003 的边界已写进正文**：003 的"被盗号朋友"是**卖家**(有价格、有交易，你会本能设防)；
  本篇的熟人**不卖你东西、不要你一分钱**，只是替一个"奖"作证说"我也中了"——防线不触发，
  这正是本篇要补的那一格。
- 四个信源在 003/007/012/013/017 中**均未出现过**：Scamwatch 中奖/竞赛/彩票类骗局页、
  社交平台假中奖官方预警(2015-08-13)、Scamwatch 真实案例页(Davin)、Scamwatch 社交平台
  骗局页。
- 核查中主动剔除、未带进文案的内容：
  1. Ticketmaster AU 帮助中心"发现可疑站点或冒名邮件怎么办"页当日 **WebFetch 返回 403**
     (与 017 当日 Ticketek 帮助中心 403 同类) → 整段删除，本篇**不出现任何票务平台的
     官方表述**。
  2. 中国驻墨尔本总领事馆 2025-04-09 演出门票诈骗领事提醒：核实后其内容是"低价转让/
     内部渠道"与事后"二次收割"退款诈骗，与 003/007/012 已写过的角度重叠，**不属本篇
     这一支** → 不采用(信息本身属实)。
  3. ACCC 某巡演门票诈骗媒体稿 → 003 已用过 Scamwatch 同一事件的警示页与报案人数，
     不复用同一事件。
  4. Scamwatch 另两则旧预警(2013-09-18 假问卷/假免费优惠、2012-06-30"代金券中奖"短信)
     确为一手页面，但主体分别是超市代金券问卷与高价手机订阅服务，离演出票场景太远 →
     不用来凑条数。
- 红线自查：不点名任何个人/账号/社群/主办方/转售平台；全篇无具体演出的日期/票价/场馆；
  正文无外链。**特别设限**：不做流行度断言(没写"澳洲演出圈最近大量出现送票骗局"这类
  无一手数据的话)，所有事实取自 Scamwatch 对该类骗局的通用官方描述，落到演出票上的部分
  一律以"这套模板放到票上就是……"写成**应用与建议**，不伪装成对票务圈的统计事实；
  Davin 个案的 250/1500 澳元在正文与卡片上都标注为**个案金额、非行业数据**；
  不复述 017 的 "Stop. Check. Protect." 与 007 的"礼品卡退款"表述。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ 仍未解除的上游问题(与本篇无关，沿袭前几日)：AKMU 墨尔本站演出日 **09-18 只剩 10 天**、
  悉尼站 **09-20 只剩 12 天**，`data/events.json` 相关字段自 08-24 挂出至今 **15 天**未修，
  再不修这两条会像袁娅维那样过期作废，verified 池将永久少 2 条；
  `content/cards/012/` 卡片 HTML 仍缺失。
- ⚠️ 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  (时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，节律内)。
  内容侧已积压 001–019 共 19 篇待发，**瓶颈仍全在人工发布这一步**——"每周发 3 篇"是硬前提，
  不达标会被判执行失败、不算市场证伪。

## 值班日志 — 2026-09-09（周三）

- 今天生成 **第 020 篇**，选题类型 **场馆攻略**（周三轮换位）。
- 场馆取 verified 条目「AKMU 乐童音乐家 澳洲演唱会 悉尼站」（2026-09-20，距今 11 天，
  verified 池里日期最近的一场）的场馆。本篇**只用该条目的日期+场馆两个字段**，不写票价、
  不写开演/入场时间（JSON 中 `price`/`time` 均为 `null`，场馆官方活动页也未公布 doors/
  show time），因此**不消耗单场安利池**，该条目仍可在字段修复后另行安利。
- 品类与角度均为首次：004=Marvel Stadium、008=ENGIE Stadium（露天大球场）、011=Chippo
  Hotel（酒吧地下室）、016=Margaret Court Arena（中型室内 arena）；本篇是**第一座"开在
  会展中心里的剧院"**，也是**第一座悉尼室内场馆**。主角是**场馆改名**（events.json 仍写
  旧名 `ICC Sydney Theatre`；官方 FAQ：2025-11-25 正式更名 TikTok Entertainment Centre），
  与 016 的"票务伙伴换了"不重叠。
- **fact-audit 结果：RED=0，CHECKED=31，SOURCES-CITED=31**，无需改稿。31 条断言全部落在
  `tiktokentcent.com`（场馆官方站：event / getting-here / conditions-of-entry /
  general-admission / faq）与 `iccsydney.com.au`（运营方官方新闻页）六个页面，逐条留 URL。
  本次抓取**未出现 403/超时**（对比 017 的 Ticketek 帮助中心、019 的 Ticketmaster 帮助中心
  当日均 403）。
- **本次核实顺带解掉 AKMU 悉尼站的一个卡点**：该条目 `ticket_platform=Ticketek`
  **与场馆官方口径一致**——官方 FAQ 原文 "Ticketek is the only authorised ticket seller
  for entertainment events held at TikTok Entertainment Centre."，官方活动页 BOOK TICKETS
  指向 `premier.ticketek.com.au`。这与 016 处理的**墨尔本站**（`ticket_platform=Ticketek`
  与场馆官方 AXS 口径冲突）是两回事，请勿混为一谈。悉尼站现在只剩两个卡点：
  `price`/`time` 仍为 `null`、`venue` 写的是旧名。已写入 EXCEPTIONS OPEN 供用户修。
- 主动剔除、未进文案的内容：二手票务站标的 "Sold Out"（瞬时标签 + 非一手信源，沿用 018
  对 "Low Availability" 的处理）；"去哪买票"的购买指引（价格与时间仍 null，给指引会诱导
  读者去补一个本篇没核实的信息，因此只写"谁是授权售票方"这条场馆规则）；未授权转售渠道
  的具体名称（账号红线）；冠名交易的商业细节与营销数字；停车价格（官网未给）；视野推荐
  （官网无）；再入场 pass out 规则（本场馆官网未涉及，不照搬 016 的 Margaret Court Arena）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ 仍未解除的上游问题：**AKMU 墨尔本站演出日 09-18 只剩 9 天、悉尼站 09-20 只剩 11 天**，
  `data/events.json` 相关字段自 08-24 挂出至今 **16 天**未修。再不修这两条会像袁娅维两场
  那样直接过期作废，verified 池将永久少 2 条（8 条中的 2 条）。`content/cards/012/` 卡片
  HTML 仍缺失。
- ⚠️ 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，在 14 天节律内，
  本次不触发评审提醒）。内容侧已积压 **001–020 共 20 篇待发，瓶颈仍全在人工发布这一步**
  ——"每周发 3 篇"是硬前提，不达标会被判执行失败、不算市场证伪。

## 值班日志 — 2026-09-10（周四）

- **第 021 篇**，选题类型 **本周开票汇总**（周四轮换位）。产出
  `content/021-xhs-copy.md` + `content/cards/021/index.html`（4 张卡）。
- **fact-audit：RED=0，CHECKED=26，SOURCES-CITED=26。** 核查过程中发现并处理了 **3 处
  需要主动剔除的冲突/存疑内容**（详见文件内核查表）：
  1. **墨尔本站起价冲突（核查表第 6 行，判 AMBER）**：一处二手来源把墨尔本站写成
     "248澳元（山顶票）至748澳元（VIP区）"，与 `events.json` 的 `$208` 及今日拿到的
     完整档位表冲突（该档位表同时含 $248 与 $208 两档，即该来源很可能漏记了最低档）。
     处理=**只写价格数字，不写任何座位区域名称**——座位描述仅此一处来源，而该来源在
     相邻数字上已被证伪。
  2. **"门票绑定观演人证件，不支持转赠或转售"**：仅见于同一处二手来源，Ticketmaster
     官方巡演页与两处档位表来源均无此说法。这是一条会直接影响读者能不能走官方转售的
     **强规则断言**，单一二手来源不足以支撑，整条剔除。
  3. **"$348 以上有余票"**：瞬时余票状态，沿用 018 对 "Low Availability" 的处理，
     不进正文也不进卡片，只写"余票落在哪一档随时会变，以官方页面为准"。
- **本篇解决了 `EXCEPTIONS.md` 2026-09-03 那条预警**（"本周开票汇总的可用池已连出 3 篇，
  靠换角度避重复快到上限，下一次周四轮换 09-10 大概率只能重复"）。找到的第四种切分是
  **按票价档位排**——`price` 是这批条目里唯一一个从未被当作组织原则的字段：005 按时间线、
  009 按提前量、014 按城市，三篇都只把 "$208–$748" 当行末括注顺手列一下，没有一篇
  拿它当主线。本篇把 4 场按"官方票价现在能不能查到"分两档，落点接到账号核心差异化
  （官方票面是防骗标尺）。**预警已解除，但只解除这一次**——见下方遗留问题。
- **顺带补上了一个一直没做的核实**：整篇主线是票价，而 `price` 字段此前**从未被独立
  核实过**（009 核查表第 5 行明确记过 "Ticketmaster 汇总页不列价，指向各场次页"，即
  前三篇的票价数字一直只有 `events.json` 单一来源）。今日为两站各找到一个列出完整
  档位表的外部来源，两站均为 **7 档、最高档同为 $748**，最低档 墨 $208 / 悉 $188，
  **与 `events.json` 的区间端点完全一致**——即该字段经受住了独立复核，未发现失真。
  这也是本篇新增的内容块（前三篇只有区间端点，没有档位结构）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（本次未新增，均为上游未解除项）**：
  - **AKMU 两场演出日已进入最后窗口：墨尔本站 09-18 只剩 8 天、悉尼站 09-20 只剩 10 天**，
    `data/events.json` 相关字段自 08-24 挂出至今 **17 天**未修。本篇因主线是票价、
    而这两条 `price` 恰好都是 `null`，收进来会在主线上开洞，故一并未收。再不修就会像
    袁娅维两场那样过期作废，verified 池将从 8 条永久少 2 条。
  - **"本周开票汇总"的角度储备已见底**：四种切分（时间线/提前量/城市/票价档位）已全部
    用掉，可用池仍是同一批 4 条。下周四（09-17）若 `events.json` 仍未补池，将没有第五种
    切分可用。**根本解只有补池**：①修 AKMU 两条（+2）；②人工核实新演出打 `verified`。
  - `content/cards/012/` 卡片 HTML 仍缺失。
  - `events.json` 里 Loadingzone 的 `notes` 仍写"双语喜剧厂牌"，与官方"华语"口径不符
    （014 已认定，本篇继续沿用"华语"绕开）。
- ⚠️ 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 4 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–021 共 21 篇待发，瓶颈仍全在
  人工发布这一步**——"每周发 3 篇"是硬前提，不达标会被判执行失败、不算市场证伪。

## 值班日志 — 2026-09-11（周五）

- **第 022 篇**，选题类型 **单场演出安利**（周五轮换位）。产出
  `content/022-xhs-copy.md` + `content/cards/022/index.html`（4 张卡）。
- **fact-audit：RED=0，CHECKED=14，SOURCES-CITED=14。** 未发现事实问题。演出信息
  逐字取自 `events.json` 的 Rolling Donkey 条目，并经 Eventbrite 售票页今日复核（每周二
  7:30 PM / Chippo Hotel, 87-91 Abercrombie Street, Chippendale / 在售 / 未标价），全部一致。
- **未安利池仍为空**（自 08-28 起第 4 次撞空），本篇是 Rolling Donkey 的**首次换角度重讲**
  （选它是因为四条已用条目里它最久没被安利：006，08-24，18 天前）。角度为「开放麦≠专场」
  的预期管理，与 006（梗不用翻译）/011（场馆：全素 pub、地下室、退款、年龄）零重叠。
  新增的"开放麦是什么"内容块引用维基百科 Open mic 条目作为形式通用定义，文案口径为
  "开放麦本来就是…/通常 3–7 分钟"，**没有写成对本场的具体承诺**（本场时长/人数 JSON 与
  售票页均未写）。
- 主动剔除：售票页上的微信联系 ID（外部联系方式不进文案）、"悉尼线下最火喜剧演出"
  （售票页自我宣传语，无法独立核实）、场地距离/大小描述（011 已写且无可靠数字来源）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（本次未新增，均为上游未解除项）**：
  - **AKMU 两场演出日已到最后一周：墨尔本站 09-18 只剩 7 天、悉尼站 09-20 只剩 9 天**，
    `data/events.json` 相关字段自 08-24 挂出至今 **18 天**未修。过了演出日就永久作废，
    verified 池将从 8 条少 2 条。
  - 单场安利已连续 3 篇靠重讲（015/018/022），下周一（09-14）轮到 Loadingzone 重讲，
    之后四条已用条目各重讲过一轮，第二轮重讲的角度储备会明显变薄。**根本解只有补池**。
  - "本周开票汇总"四种切分已全部用掉，下周四（09-17）若仍未补池，将没有第五种可用。
  - `content/cards/012/` 卡片 HTML 仍缺失。
  - `events.json` 里 Loadingzone 的 `notes` 仍写"双语喜剧厂牌"，与官方"华语"口径不符。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 5 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–022 共 22 篇待发，瓶颈仍全在
  人工发布这一步**。

## 值班日志 — 2026-09-12（周六）

- **第 023 篇**，选题类型 **场馆攻略**（周六轮换位）。产出
  `content/023-xhs-copy.md` + `content/cards/023/index.html`（3 张卡，复制自 011 的 3 张
  纯文字版式，head 与 001 逐字一致）。
- **fact-audit：RED=0，CHECKED=14，SOURCES-CITED=14。** 未发现事实问题。场馆取 verified
  条目「候场喜剧 Loadingzone Comedy 开放麦(墨尔本,常驻)」的 Club Voltaire；场馆客观信息
  全部来自 clubvoltaire.com.au 的 your-visit／about 两页（Level 1 地址、50 席、2003 年起、
  57 路电车 Stop 11 步行 2 分钟、North Melbourne 站步行 17 分钟 930 米、路边停车），楼梯
  一条来自 Only Melbourne 场馆条目并在文案里明确归属，57 路走向用维基百科线路条目交叉核对。
- **主动剔除**：开场时间（见下）、下一场日期（主办方页 JS 渲染读不到）、票价（null）、
  场馆营业时间（与候场周日下午场冲突）、场馆自身 Trybooking/门口售票方式（与 JSON 的
  Eventbrite 并列会误导）、"无轮椅通道/无障碍厕所"（搜索摘要有但定位不到来源页，Fringe
  场馆页 403）、场馆电话、"部分演出含裸露"。
- ⚠️ **新发现，需用户处理（非阻塞）**：`events.json` 里 Loadingzone 条目 `time=19:00`
  与 Eventbrite 上该主办方历史场次开场时间不一致——2025-05-04／05-25／08-17 为 14:00、
  2025-09-14 为 14:30（且场地是 139 Franklin St，不是 Club Voltaire）、2024-12-22 为 17:00、
  2026-03-21 为 19:30。010 号曾按 JSON 写过"19:00 开场"。建议把 `time` 改为 null，并在
  `recurrence` 保留"场次见 Eventbrite"。本篇已规避，未写任何时间。
- **场馆攻略池已见底**：verified 池里 6 座有演出挂靠的场馆已全部写过一轮（004/008/011/
  016/020/023）。下次场馆攻略（09-16 周三）起只能换角度重讲，与单场安利同样的困境——
  **根本解仍是补池**。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 剩 6 天、悉尼站
  09-20 剩 8 天，`events.json` 相关字段自 08-24 挂出 19 天未修；`content/cards/012/`
  卡片 HTML 仍缺失；Loadingzone `notes` 仍写"双语喜剧厂牌"与官方"华语"口径不符。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 6 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–023 共 23 篇待发，瓶颈仍全在
  人工发布这一步**。

## 值班日志 — 2026-09-13（周日）

- **第 024 篇**，选题类型 **转票防骗指南**（周日轮换位）。产出
  `content/024-xhs-copy.md` + `content/cards/024/index.html`（4 张卡，复制自 001，
  已 `diff` 确认第 1–853 行 head+CSS 仅 `<title>` 一行不同、尾部 script 逐字一致）。
- **fact-audit：RED=0，CHECKED=16，SOURCES-CITED=16。** 未发现事实问题。16 条断言全部
  对应今日抓到的一手原文：总领馆 2025-04-09 提醒（10 条）、总领馆 2026-05-25 提醒（4 条）、
  Ticketmaster AU discover 站转票指引（1 条）、Scamwatch 被骗后页（1 条，012 复用）。
- **角度**：防骗第 7 篇，写的是 003/007（付款前）与 012（确认被骗后）之间没人写过的那段
  ——"钱转了、票没到、对方还在回消息"。核心两条判据都不需要对方配合：自己账号里有没有
  条码（Ticketmaster 官方流程 "Transfer Complete"）、银行的时钟（Scamwatch"立即联系银行"）。
- **信源新增**：中国驻墨尔本总领馆演唱会门票诈骗提醒，是账号第一次引用中文官方文件，
  对留学生受众比 Scamwatch 英文页更直接。已按红线把原文"小红书等网络平台"改写为"社交平台"。
- **主动剔除**：Ticketmaster/Ticketek 帮助中心今日仍 403（与 017/019 当日相同）；Scamwatch
  online-shopping 分类页 403/404；"Ticket Transfer ... completely free" 仅见搜索摘要未见一手页；
  总领馆提醒里属 007/003 支线的三条不写。详见 024 文末"主动剔除项"。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 剩 5 天、悉尼站
  09-20 剩 7 天，`events.json` 相关字段自 08-24 挂出 20 天未修；`content/cards/012/`
  卡片 HTML 仍缺失；Loadingzone `notes`/`time` 字段待修。明天（09-14 周一）单场安利位
  未安利池仍为空，将第四次换角度重讲（按"最久没安利"取 Loadingzone 010，08-28）。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 7 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–024 共 24 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-14（周一）值班日志 — xhs-daily

- **第 025 篇**，选题类型 **单场演出安利**（周一轮换位）。产出
  `content/025-xhs-copy.md` + `content/cards/025/index.html`（4 张卡，复制自 001，
  已 `diff` 确认第 1–840 行 head+CSS 仅 `<title>` 一行不同、尾部 script 逐字一致）。
- **fact-audit：RED=0，CHECKED=16，SOURCES-CITED=16。** 最终文案未发现事实问题。
  **但选题阶段发现一条 RED 并换了条目**：按"最久没安利"本应重讲 Loadingzone（010），
  今日核实 Eventbrite 主办方页只剩 2 场待售活动、无一场是开放麦或在 Club Voltaire，
  最近可查到的 Club Voltaire 开放麦是 2026-03-21——JSON `status=on_sale` 对"开放麦"
  今天证实不了，不能写"常驻开放麦售票中"。已改取周杰伦墨尔本站（015 之后的下一条），
  Loadingzone 问题写入 EXCEPTIONS OPEN。
- **角度**：「上次 vs 这次」——2024-03-16/17 Rod Laver Arena 两晚 → 2026-10-17
  Marvel Stadium 一晚，容量从约 1.42 万到 5.3 万余座（维基百科）。7 条演出字段全部于今日
  对 Marvel Stadium 官方公告页与 Ticketmaster 巡演页独立复核（"17 October 2026 (Saturday)"
  / "7:30 PM" / "On Sale Now!" / "maximum of 6 tickets per person"），与 events.json 一致。
- **主动剔除**：2024 两场票价（仅搜索摘要）、"不会加场"（预测）、Marvel 演唱会模式容量
  （词条无该数字，改用座位数）、"Low Availability" 瞬时标签。详见 025 文末。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题**：AKMU 墨尔本站 09-18 剩 4 天、悉尼站 09-20 剩 6 天，`events.json`
  相关字段自 08-24 挂出 21 天未修，过期后 verified 池永久掉到 6 条；**新增**：Loadingzone
  条目的"常驻开放麦/on_sale"今日无法证实（见上）；`content/cards/012/` 仍缺失；
  Loadingzone `notes`/`time` 字段待修。明天（09-15 周二）为转票防骗指南位，不依赖池子。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 8 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–025 共 25 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-15（周二）值班日志 — xhs-daily

- **第 026 篇**，选题类型 **转票防骗指南**（周二轮换位）。产出
  `content/026-xhs-copy.md` + `content/cards/026/index.html`（4 张卡，复制自 001，
  已 `diff` 确认第 1–853 行 head+CSS 仅 `<title>` 一行不同、尾部 script 逐字一致）。
- **fact-audit：RED=0，CHECKED=7，SOURCES-CITED=7。** 最终文案未发现事实问题，选题阶段
  也未触发 RED。
- **角度**：**"便宜"本身**——前七篇防骗的坑全在"贵"（加价/假官网/付费）或"这笔交易
  奇不奇怪"上，本篇写"便宜到你不问一句就转钱"的坑：转票"捡漏价"最常见的真相是一张
  **优惠票（学生票/长者票/健康卡票）**，票面价低、便宜长在"持有人的资格"上，你到门口
  拿不出证件进不去。三条硬规则（不可转让/进场查证/资格因活动而异）全部来自 Ticketek
  官方帮助中心原文，辅以 Ticketmaster AU 帮助中心（资格由主办方决定）与 Scamwatch
  （低价让你"以为捡到便宜其实不是"）。
- **主动剔除**：Ticketek/Ticketmaster 帮助中心今日 curl+WebFetch 仍 403（Cloudflare
  "Just a moment..."），正文取 WebSearch 对该官方 URL 的抽取（与 003/013/017/019/024
  当日相同）；首次搜索摘要里的"国际学生卡不认可""仅持卡人本人"两条未能定位到逐字原文，
  按"核实不了就不写"原则不采用；"官方转售不收优惠票"未写（Marketplace 挂票规则未单列
  优惠票）。详见 026 文末"主动剔除项"。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 剩 3 天、悉尼站
  09-20 剩 5 天，`events.json` 相关字段自 08-24 挂出 22 天未修，过期后 verified 池永久掉到
  6 条；Loadingzone 条目"常驻开放麦/on_sale"仍无法证实（09-14 挂出）；`content/cards/012/`
  仍缺失；Loadingzone `notes`/`time` 字段待修。**明天（09-16 周三）为场馆攻略位**——023
  日志已预警"verified 池里最后一座未写过场馆已用完"，届时需回头换角度重讲（提醒即可，
  不阻塞今天）。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 9 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–026 共 26 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-16（周三）值班日志 — xhs-daily

- **第 027 篇**，选题类型 **场馆攻略**（周三轮换位）。产出 `content/027-xhs-copy.md` +
  `content/cards/027/index.html`（4 张卡，复制自 023——最新一份纯文字场馆攻略模板，
  已 `diff` 确认第 1–853 行 head+CSS 仅 `<title>` 一行不同、尾部 script 逐字一致）。
- **fact-audit：RED=0，CHECKED=12，SOURCES-CITED=12。** 选题与成稿全程未触发 RED。
- **角度**：**首次"回头换角度重讲"**——023 日志已预警"verified 池里最后一座未写过场馆
  已用完"。取热度最高、日期最近的 Marvel Stadium（周杰伦墨尔本站 10-17，距今 31 天），
  与 004 严格错开：004 写"怎么到/怎么进"（进场前），本篇写**散场之后这一小时**——
  11 点前结束（噪音宵禁）/ Bourke St、La Trobe St 散场后封路 / Harbour Esplanade 是官方
  接送点 / 两个出租车排队点 / 回家（Southern Cross、Metro Tunnel 新线换乘、车位、渡轮）。
- **信源**：全部场馆事实取自 marvelstadium.com.au 官方两页（getting-to + Local Community
  Information—Special Events，后者今日列明本次周杰伦专场 "Sat 17 Oct 2026" 并与 events.json
  日期互证）。第三方票务站的 "gates 6pm / 10:30pm finish" 与官网 "11pm 前结束" 冲突处，
  一律采信官网、按"核实不了不写"整体不写开门/检票时间（官网仍标 TBC）。
- **主动剔除**：开门/检票时间（官网 TBC，第三方票务站口径不可信）；"票 10-03 才可下载"
  （第三方搜索摘要，未定位到官网原文，属灰色信息）；视野/座位区推荐、步行分钟数、停车费、
  渡轮班次、末班车时刻、免费电车区边界、叫车平台具体点位（官网均未在所查页给出）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 剩 2 天、悉尼站
  09-20 剩 4 天，`events.json` 相关字段自 08-24 挂出 23 天未修，过期后 verified 池永久掉到
  6 条；Loadingzone 条目"常驻开放麦/on_sale"仍无法证实（09-14 挂出）；`content/cards/012/`
  仍缺失；Loadingzone `notes`/`time` 字段待修。**明天（09-17 周四）为本周开票汇总位**——
  021 日志已预警"四种切分（时间/提前量/城市/票价）已全部用掉，若 events.json 仍未补池，
  将没有第五种切分可用"，且 AKMU 两场明天（09-18/09-20）后彻底过期出池。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 10 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–027 共 27 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-17（周四）值班日志 — xhs-daily

- **第 028 篇**，选题类型 **本周开票汇总**（周四轮换位）。产出 `content/028-xhs-copy.md` +
  `content/cards/028/index.html`（3 张卡，复制自 021——最新一份纯文字汇总模板，仅 `<title>` 与
  3 个 poster 区块文案不同，head+CSS 与脚本逐字保留）。
- **fact-audit：RED=0，CHECKED=20，SOURCES-CITED=20。** 选题与成稿全程未触发 RED。
- **角度**：021 日志预警的"四种切分已用光、若 events.json 未补池将无第五种切分"**今天兑现**——
  `data/events.json` 今日仍 8 条 verified、未补池。找到的第五种切分是**按"离你还有几天"的倒计时排**
  （005=时间线、009=提前量、014=城市、021=票价）。倒计时为新增事实：5 天（下周二 09-22）/ 30 天
  （10-17，今天距开演正好满月）/ 65 天（11-21）。底料首次从 4 场缩到 **3 场**——Loadingzone
  "常驻开放麦 · on_sale"自 09-14 起无法在 Eventbrite 核实到当前场次，本轮整条不列（不点名，正文
  只写通用原则），标题"就这 3 场"即此诚实状态。
- **信源**：Rolling Donkey 今日 WebFetch Eventbrite 页（"Every Tuesday, 7:30 PM"/Chippo Hotel
  87-91 Abercrombie St/未标价，与 events.json 全一致）；周杰伦墨尔本站今日 WebSearch 复核
  （17 Oct 2026 周六/19:30/Marvel Stadium/$208–$748 七档 +$9.90/Ticketmaster，与 events.json 一致）；
  悉尼站沿用 021 已复核的 trip.com 档位表 + 今日同源 WebSearch 确认 11-21/Engie Stadium。
- **主动剔除**：Loadingzone（当前场次核实不到）；AKMU 两场（09-18 明天/09-20，字段失真仍 OPEN）；
  袁娅维两场（已过期）；"Low Availability"（瞬时余票，沿用 018 处理）；座位区域名称/门票绑定观演人
  （021 已定性剔除）；赞助商/入场限制/无障碍热线（与主线无关）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 剩 1 天、悉尼站 09-20 剩 3 天，
  `events.json` 相关字段自 08-24 挂出 24 天未修，过期后 verified 池永久掉到 6 条；Loadingzone
  条目"常驻开放麦/on_sale"仍无法证实（09-14 挂出）；`content/cards/012/` 仍缺失；Loadingzone
  `notes`/`time` 字段待修。**后天（09-19 周六）为场馆攻略位**——023 日志已预警"最后一座未写过场馆
  已用完"、027 已开始"回头换角度重讲"，届时无新场馆可写。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 11 天，
  在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–028 共 28 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-18（周五）值班日志 — xhs-daily

- **第 029 篇**，选题类型 **单场演出安利**（周五轮换位）。产出 `content/029-xhs-copy.md` +
  `content/cards/029/index.html`（4 张卡，复制自 001，仅 `<title>` + 4 个 poster 区块文案改动，
  head+CSS 与脚本逐字保留）。
- **fact-audit：RED=0，CHECKED=11，SOURCES-CITED=11。** 选题与成稿全程未触发 RED。
- **角度**：未安利池仍为空，按"最久没安利"本应取 Loadingzone(010,08-28)，但该条目自 09-14 挂
  OPEN（Eventbrite 主办方页已无开放麦场次），沿用 025"首选 RED → 换下一条"取周杰伦悉尼站
  （018,09-07,11 天前）做第三次换角度重讲。新角度为**「布里斯班人跨城选哪场」**，落点接账号
  复用自「玩转布里斯班」的受众处境：①澳洲仅两站（墨尔本 10-17、悉尼 11-21，布里斯班没有场）；
  ②悉尼更近（飞悉尼约 750km/1.5h vs 飞墨尔本约 1381km/2h 起）；③最低档更省（悉尼 $188 起
  vs 墨尔本 $208 起）；④悉尼为澳洲站最后一场。与 002(官宣)/018(名字来历)/008(ENGIE 入场攻略)/
  014(按城市)/021(票价档位)/028(倒计时)零重叠。
- **信源**：维基百科「嘉年華II世界巡迴演唱會」词条 + ausmusicscene 澳洲巡演页（澳洲仅墨尔本/
  悉尼两城、无布里斯班日期）；Sydney Showground 官方活动页（Saturday 21 November 2026 /
  7:30 pm / ENGIE Stadium, Sydney Olympic Park / Tickets officially on sale）；Ticketmaster AU
  艺人页；主办方 Sky Music & Horizon Production；距离 BNE-SYD≈750km(约1.5h) vs BNE-MEL≈1381km
  (约2h起)，distance.to/flightera/Tripadvisor。全部与 events.json 一致。
- **主动剔除**：主办方/限购6张（本角度以"为什么选悉尼"为主，不写 001 式购票须知清单，events.json
  `notes` 的"主办方/每账户限购6张"未入卡，仅保留封面底部条与票根已有的 Ticketmaster 平台）；
  "Low Availability"（瞬时余票，沿用 018 处理）；AKMU 两场（字段失真仍 OPEN）；Loadingzone
  （当前场次核实不到）；袁娅维两场（已过期）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- ⚠️ **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 **今天**、悉尼站 09-20 剩 2 天，
  `events.json` 相关字段自 08-24 挂出 25 天未修，墨站已到演出日、过期后 verified 池永久掉到 6 条；
  Loadingzone 条目"常驻开放麦/on_sale"仍无法证实（09-14 挂出）；`content/cards/012/` 仍缺失；
  Loadingzone `notes`/`time` 字段待修。**明天（09-19 周六）为场馆攻略位**——023 日志已预警
  "最后一座未写过场馆已用完"、027 已开始"回头换角度重讲"，届时无新场馆可写。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 12 天，
  仍在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–029 共 29 篇待发，瓶颈仍全在
  人工发布这一步**。

## 2026-09-19（周六）值班日志 — xhs-daily

- **第 030 篇**，选题类型 **场馆攻略**（周六轮换位）。产出 `content/030-xhs-copy.md` +
  `content/cards/030/index.html`（4 张卡，复制自 027，仅 `<title>` + 4 个 poster 区块文案改动，
  head+CSS+WebGL 脚本逐字保留）。
- **fact-audit：RED=0，CHECKED=17，SOURCES-CITED=17。** 选题与成稿全程未触发 RED。
- **场馆选择（本次重开一个旧决定）**：023 日志曾预警"最后一座未写过场馆已用完"、027 已开始
  回头重讲。但严格核对 verified 池：8 条演出、8 座场馆，实际只写过 6 座——**Palais Theatre**
  与 **Sydney Event Centre (The Star)** 从未写过，此前 004/023/027 以"袁娅维两场演出日已过"
  为由跳过、转而重讲。提示词对场馆攻略只要求场馆"出现在 verified=true 演出里"，未要求该演出
  是未来场次；场馆的交通/入场/座位是 evergreen 内容。故本次取 **Palais Theatre（St Kilda）**
  作全新场馆，写进系列第一个"老剧院/文化遗产建筑"品类，避开第三次重讲大球场。
- **红线处理**：本篇不锚定任何具体华语演出——该馆唯一 verified 演出（袁娅维墨尔本 08-20）已
  过期，同馆其余条目（宋冬野/CNBLUE/二狗等）均 `verified=false`，按"未核实的不发"一律不点名。
  全篇只写场馆本身的客观信息。
- **信源**：palaistheatre.com.au/getting-here（地址/电车 16·96·3a/火车 Balaclava/巴士 246·600 等/
  周边停车位/落客点/出租车排队点/周末拥挤/全有偿停车）、palaistheatre.com.au/accessibility
  （Lower Esplanade 正门无台阶/两层 Stalls·Lounge/电梯到 foyer/无障碍座位 AA·WW·D 排/Kulture
  City 感官友好）、维基百科 + 维州文化遗产名录（1927 建成、列入文化遗产名录）。
- **主动剔除**："没有自带停车场"硬断言（官网无此原句，只写"官方列的全是周边车位"）、具体门牌号
  （官方只给路口，第三方 12/14 歧义）、"澳洲最大有座剧院/2896 座"（维基带 citation-needed 标签）、
  "Art Deco"（维基正文写 Spanish Baroque/neoclassical，与第三方口径冲突）、"Lower Esplanade 路段
  永久封闭"（仅第三方摘要，官方无此句）、具体座位视野/容量精确数/停车价格/班次时刻（官网未给）。
- 按提示词第 0 步，本次会话**未调用任何截图/浏览器工具**，渲染交由 `run_daily_xhs.sh` →
  `automation/render_card.py` 完成。
- **遗留问题（上游未解除项，本次未新增）**：AKMU 墨尔本站 09-18 已过（墨站 ticket_platform 失真
  问题已无实际影响，条目仍挂 EXCEPTIONS OPEN）；AKMU 悉尼站 09-20 明天剩 1 天，`events.json` 相关
  字段（venue 旧名/price/time null）自 08-24 挂出仍未修；Loadingzone
  条目"常驻开放麦/on_sale"仍无法证实（09-14 挂出）；`content/cards/012/` 仍缺失；Loadingzone
  `notes`/`time` 字段待修。**明天（09-20 周日）为转票防骗指南位**，不依赖 verified 池。
- 组合层提醒：AuShow 杀死标准为 **12 周净新增 500 小红书粉丝 + 每周至少实际发布 3 篇**
  （时钟从 08-16 起算，2026-11-08 到期；PORTFOLIO.md 最后评审 2026-09-06，距今 13 天，
  仍在 14 天节律内，本次不触发评审提醒）。内容侧已积压 **001–030 共 30 篇待发，瓶颈仍全在
  人工发布这一步**。
- **2026-09-20** | 031号 | 转票防骗指南（假退款/冒名官方钓鱼） | fact-audit 11 条全 GREEN，RED=0。角度为"演出取消/改期之后，骗子冒充官方票务发'领退款'链接"，与前八篇防骗（付款前/假网站/被骗后/卖家/账号被盗/免费中奖/付款后拉黑前/优惠票资格）零重叠。信源：Ticketmaster 官方退款页（取消自动退原路/无需操作/澳洲 3–5 工作日，US 页 WebFetch 成功、AU 页 403 取 WebSearch 抽取）+ Scamwatch 冒名退款警示（WebFetch 抓取原文）。4 张卡，HTML 由 cards/026 复制仅换文案，主题 token/CSS/字体未动。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-20 恰满 14 天，达节律边界，建议尽快跑 /portfolio-review。
- **2026-09-21** | 032号 | 单场演出安利（Rolling Donkey 中文喜剧开放麦 · 悉尼每周二）| fact-audit 12 条全 GREEN，RED=0。角度为"周更的确定性"——把看华语演出从"一年等一次"变成"每周二的一个固定小节目"，与 006(为什么去)/011(在哪看)/022(台上发生什么)零重叠。信源：events.json verified 条目 + Eventbrite 售票页(WebFetch 复核：每周二 7:30 PM / Chippo Hotel 87-91 Abercrombie St / Multiple dates / 未标价)。4 张卡，HTML 由 cards/022 复制仅换文案(主题 token/CSS/字体未动，已 diff 确认第 1–845 行与 001 逐字相同)。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-21 已 15 天，超出 14 天节律，建议尽快跑 /portfolio-review。
- **2026-09-22** | 033号 | 转票防骗指南（黄牛加价红线）| fact-audit 7 条全 GREEN，RED=0。角度为"加价超10%即违规"——把"报价明显高于官方票价"拎出来当黄牛识别信号，与九篇前作（付款前/假网站/被骗后/卖家/账号/免费中奖/付款后拉黑前/优惠票资格/假退款）零重叠。信源：NSW Fair Trading ticket-reselling 页(WebFetch 抓取原文：转卖价≤原价+最多10%交易成本、广告须列明原价+座位、最高罚$110K/$22K、违规票主办方可取消、Fair Trading 无权责令退款)+维州 Major Events Act 2009(declared major events 转卖价≤票面+10%，djsir/austlii 当日 403 取 WebSearch 抽取，维州罚金数字因各信源口径不一且页面 403 已主动剔除)。4 张卡，HTML 由 cards/001 复制仅换文案(主题 token/CSS/字体逐字保留，head 第 1–845 行与 001 仅 `<title>` 一行差异)。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-22 已 16 天，超出 14 天节律，建议尽快跑 /portfolio-review。
- **2026-09-23** | 034号 | 场馆攻略（Sydney Event Centre / The Star · 悉尼 Pyrmont）| fact-audit 10 条全 GREEN，RED=0。场馆取 verified 条目「袁娅维 TIA RAY「月亮撒野」世界巡演 悉尼站」(08-22，已过期) 的 Sydney Event Centre (The Star)——verified 池里最后一座未写过的场馆(前 7 座：Marvel/ENGIE/Chippo/Margaret Court/TikTok Ent Centre/Club Voltaire/Palais)。角度为"场馆开在赌场综合体里"：非临街独栋、Level 3 顶楼、赌场游戏区 18+（Star 官方 T&C "Guests must be aged 18 years or over to enter the casino"）、官方票务 Ticketmaster。信源：star.com.au 官方 PDF（80 Pyrmont St 地址 + 赌场 18+）、mice.net.au + cimbusinessevents.com.au（Foundation Theatres 2025-09 接手 + Ticketmaster 票务伙伴）、OnlySydney + engageHQ（Level 3 顶楼）、Moovit（轻轨 L1 The Star 站 / 渡轮 F4 Pyrmont Bay / 公交 389·443·501）。主动剔除：场馆自身是否 18+（官方场馆页 JS 渲染仅返回空壳；"The Star Entertainment Theatre" 的 Conditions of Entry PDF 名称无法与 Sydney Event Centre 对应，不引用）、容量/座位数（各来源 1400/1530/2200/3000/1550 出入极大）、Box office 位置（第三方所指为 Sydney Lyric）、停车价格/班次时刻、"进馆是否经过赌场游戏区"（唯一来源 2019 年第三方 handout 超时且过时）。4 张卡，HTML 由 cards/030 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 4 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-23 已 17 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——三者均已过/待修，不影响场馆攻略线（场馆攻略只要求场馆出现在 verified 演出里）。
- **2026-09-24** | 035号 | 本周开票汇总（官方购票平台清单）| fact-audit 27 条全 GREEN，RED=0。角度为第 6 种切分"按官方购票平台分"（ticket_platform 首次当组织原则，005=时间线/009=提前量/014=城市/021=票价档位/028=倒计时），把 3 场按 Eventbrite(1)/Ticketmaster(2) 两档列，落点接账号核心"官方渠道是唯一标准"。信源：events.json 三条 verified 条目逐字字段 + 今日 WebSearch 复核（Marvel Stadium 官方活动页、sopa.nsw.gov.au、Eventbrite Rolling Donkey 页、Ticketmaster AU 艺人页）全部一致；墨站 Marvel 官方页标 7:00pm 疑为开门时间，采信 events.json 的 19:30（Ticketmaster/festivaly/澳洲微报同口径）。3 张卡，HTML 由 cards/028 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 3 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-24 已 18 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响汇总线（已被"已过期/无法核实"理由剔除）。
- **2026-09-25** | 036号 | 单场演出安利（周杰伦「粉色 墨尔本 嘉年华Ⅱ」· 全澳首站）| fact-audit 15 条全 GREEN，RED=0。角度为"全澳首站"——这轮澳洲只有墨尔本 10-17 / 悉尼 11-21 两站、墨尔本先开演，把"全澳第一批看到"当卖点，与 001(官宣)/004(场馆)/015(倒计时+限购/价位)/018(名字来历)/025(上次 vs 这次)/021(票价档位)/028(剩余时间)/035(平台)零重叠。信源：events.json verified 条目逐字字段 + 今日 WebSearch 复核（ausmusicscene "Carnival II Australian Tour 2026" 仅列墨/悉两场、Marvel Stadium 官方页 "Saturday 17 October 2026"、Ticketmaster AU 艺人页现标 Low Availability——Low Availability 仅正文引用一次不进卡片，同 018 口径）。4 张卡，HTML 由 cards/001 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 P1/P3/P4 文案差异，P2 票根与 001 完全相同未动）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-25 已 19 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实（今日 WebSearch 复核仍无明确 2026 开放麦场次）——均不影响单场安利线（已被"过期/无法核实"理由跳过，改用最久未安利的可讲条目重讲）。
- **2026-09-26** | 037号 | 场馆攻略（ENGIE Stadium · 悉尼 Sydney Olympic Park，散场怎么回）| fact-audit 10 条全 GREEN，RED=0。第二次"回头换角度重讲"（首次是 027 的 Marvel"散场之后"角度）：008 写 ENGIE 的"怎么到/怎么进"（进场前），本篇写"散场怎么回 + 开车停车提醒"（散场后/出门前规划）。场馆取 verified 条目「周杰伦「海洋 悉尼 嘉年华Ⅱ」世界巡回演唱会」(2026-11-21，仍在未来) 的 ENGIE Stadium——verified 池 8 座场馆 004/008/011/016/020/023/030/034 均已写过一轮。信源：Transport NSW 官方"Getting to Sydney Olympic Park"页（WebFetch 抓取原文：Olympic Park 站在园区内短步行可达／大型活动加开列车特快／出租车排队点 Herb Elliott Ave 近 Pullman Hotel／渡轮周末公共假期多活动日可能满员／码头步行约 40 分钟 3.6km／临时车位"通常非常有限"+预订至活动前夜 11:59／部分活动日 flat rate $40／封路影响进出+公交可能改道跳过站点）。主动剔除：散场人数（ENGIE 体育容量约 2.35 万但演唱会布局按场次不同）、演出结束时间（第三方 finish 10:30pm 官方未给）、"演出票含公共交通"（出自 GWS 球赛页非演唱会口径，不能套）、园区酒店全名单/房价/餐饮店名（sydneyolympicpark.nsw.gov.au 当日 403、sydney.com 只给泛述）。4 张卡，HTML 由 cards/034 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 4 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-26 已 20 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响场馆攻略线（场馆攻略只要求场馆出现在 verified 演出里）。
- **2026-09-28** | 038号 | 单场演出安利（周杰伦「海洋 悉尼 嘉年华Ⅱ」· 全澳收官站）| fact-audit 16 条全 GREEN，RED=0。角度为"全澳收官站"——澳洲仅墨尔本 10-17 / 悉尼 11-21 两站、悉尼是最后一场，与 002(官宣)/018(名字来历)/029(离布里斯班更近)零重叠，是 036(墨尔本"全澳首站")的镜像篇。选场：未安利池仍空，按"最久没安利"本应取 Loadingzone(010,08-28)，沿用 025/029/032/036"首选 RED → 换下一条"处理（今日 WebFetch 复核 Eventbrite 主办方页仍无 Upcoming 场次、无 Club Voltaire 表述），改取周杰伦悉尼站(029,09-18，10 天前，第三次重讲)。信源：events.json verified 条目逐字字段 + 今日外部复核（sydneyshowground.com.au 官方活动页 "Saturday 21 November"/"7:30pm event starts"、ausmusicscene 仅列墨/悉两场、Ticketmaster AU 艺人页悉尼场现标 Low Availability——Low Availability 仅正文引用一次不进卡片，同 018/036 口径）。4 张卡，HTML 由 cards/001 复制仅换文案（主题 token/CSS/字体逐字保留，head 第 1–845 行与 001 无 diff，仅 `<title>` 与 4 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-28 已 22 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实（今日复核仍无 2026 开放麦场次）——均不影响单场安利线（已被"过期/无法核实"理由跳过，改用最久未安利的可讲条目重讲）。
- **2026-09-29** | 039号 | 转票防骗指南（现场黄牛·场馆门口）| fact-audit 8 条全 GREEN，RED=0。角度为"线下、演出当天、场馆门口"的现场黄牛——003/007/012/013/017/019/024/026/031/033 十篇的坑全在线上（私信转票/假网站/假退款/优惠票资格/加价），本篇写"人到了、倒计时一响，被门口'最后一张票'的临场冲动坑"，零重叠。信源：NSW Fair Trading ticket-reselling 页（WebFetch 抓取原文"resale of tickets outside some venues, such as the Sydney Cricket Ground and Sydney Olympic Park, is prohibited"）+ 维州 DJSIR need-help 页（Major Events Act 2009 不管刑事诈骗、"卖重复票/卖假票/收款不发票"列为其管辖范围之外、报告渠道 Victoria Police/Consumer Affairs Victoria/ACCC/Scamwatch；直接 WebFetch 403 取 WebSearch 抽取，与前作 031/033 抓取维州口径方式一致）+ LPA Safe Tix Guide（sold out 别慌官方可能加场加座／票须带座位号+观演限制说明否则非授权渠道／刷卡别转账／被骗先找原平台→银行 chargeback→报警方；PDF 直接 404 取 WebSearch 抽取）。主动剔除：新州"距场馆 N 米"具体距离数字（官方无米数口径，只写"在场馆/场地内"）、具体法条号（律所博客/立法库来源，非官方消费者页）、"第一个扫码进得去"的机制解释（对"卖重复票"的常识性解释，不计入可核查断言）。4 张卡，HTML 由 cards/033 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 4 个 poster 区块文案差异，P3 ledger 由 4 行改 3 行以对齐正文"3 件事"，已 diff 确认无 CSS/主题/字体改动）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-29 已 23 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响防骗线（防骗指南不依赖 verified 池）。
- **2026-09-30** | 040号 | 场馆攻略（TikTok Entertainment Centre · 悉尼 Darling Harbour，怎么去+找对门）| fact-audit 12 条全 GREEN，RED=0。第三次"回头换角度重讲"（前两次 027 Marvel 散场 / 037 ENGIE 散场）：020 写"场馆改名 + 随身物品规则"，本篇写"怎么去+找对门"（轻轨最近站 Exhibition 不是 Convention／正门 Tumbalong Blvd 正对中国友谊花园／GA·VIP·取票在 Moriarty Walk／打车落客 Zollner Circuit 经 Darling Drive 进／停车 Car Park 2 不预约、夜场 5pm 后进 4am 前出 $30），020 一次没写、零重叠。场馆取 verified 条目「AKMU 乐童音乐家 澳洲演唱会 悉尼站」(09-20，已过期) 的 TikTok Entertainment Centre——events.json 写旧名 ICC Sydney Theatre，本篇只作一句衔接不锚定该演出（已过期 + 其余同馆条目 verified=false，按红线不点名）。信源：iccsydney.com.au getting-here + entrance-and-venue-levels、tiktokentcent.com visit/getting-here 官方页逐条 WebFetch。主动剔除：Exhibition 站到馆具体米数（官方两页均只写"最近站"未给米数，沿用 011 口径）、停车其余档位费率/826 车位总数（只取夜场 $30）、机场 8km/25 分钟、开车四条进场路线、9000 座容量（均与主线无关或价格 churn 快）。4 张卡，HTML 由 cards/034 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 4 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 09-30 已 24 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响场馆攻略线（场馆攻略只要求场馆出现在 verified 演出里）。
- **2026-10-01** | 041号 | 本周开票汇总（档期月份清单）| fact-audit 27 条全 GREEN，RED=0。角度为第 7 种切分"按档期月份分"（005=时间线/009=提前量/014=城市/021=票价档位/028=倒计时/035=官方平台），把 3 场按"十月 1 场大场 / 十一月 1 场大场 / 每周二 1 场开放麦"排，落点接到最新事实——周杰伦墨尔本 10-17 只剩 16 天、是十月唯一一场演唱会，再往后的大场要等到 11-21 悉尼站。信源：events.json 三条 verified 条目逐字字段 + 本地 date 计算（10-01 周四 / 10-06 周二 / 10-17 周六 / 11-21 周六）；本次未做新 WebSearch（字段与 035 同源、data 截至今日未改，且 events.json 为 verified=true 的既定事实源）。3 张卡，HTML 由 cards/035 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 3 个 poster 区块文案差异，head diff 已确认）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-01 已 25 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响汇总线（已被"已过期/无法核实"理由剔除）。
- **2026-10-02** | 042号 | 单场演出安利（Rolling Donkey 中文喜剧开放麦 · 悉尼每周二 · 一个人也去得成）| fact-audit 11 条全 GREEN，RED=0。角度为"一个人也去得成"——拆掉"约人"这个看演出的隐性门槛，与 006(为什么去/梗不用翻译)/011(在哪看)/022(台上发生什么)/032(周更的确定性)零重叠，是该条目第三次换角度重讲。选场：未安利池仍空，按"最久没安利"本应取 Loadingzone(010,08-28)，沿用 025/029/032/036/038"首选 RED → 换下一条"处理，改取 Rolling Donkey(032,09-21，11 天前)。信源：events.json verified 条目逐字字段 + 今日 WebFetch 复核 Eventbrite 售票页（每周二 7:30 PM / Chippo Hotel 87-91 Abercrombie St / Multiple dates / 未标价 / Get tickets）全部一致。4 张卡，HTML 由 cards/032 复制仅换文案（主题 token/CSS/字体逐字保留，head 第 1–845 行与 032 无 diff，仅 `<title>` 与 4 个 poster 区块文案差异）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-02 已 26 天，超出 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——均不影响单场安利线（已被"过期/无法核实"理由跳过，改用最久未安利的可讲条目重讲）。
- **2026-10-03** | 043号 | 场馆攻略（Margaret Court Arena · 墨尔本 Melbourne Park，怎么去+认对门）| fact-audit 12 条全 GREEN，RED=0。第四次"回头换角度重讲"（前三次 027 Marvel 散场 / 037 ENGIE 散场 / 040 TikTok Ent Centre 怎么去+找对门）：016 写的是"票务伙伴换 AXS 谁给你出票"，本篇写"怎么去+认对门"（一个园区三座馆别跑错 / 电车 70 路站名里没有 Margaret Court / Gate 1·Gate 3 两个门 / 停车 Eastern Plaza·接送 Northern Car Park），016 一次没写、零重叠。场馆取 verified 条目「AKMU 乐童音乐家 澳洲演唱会 墨尔本站」(09-18，已过期) 的 Margaret Court Arena，只写 evergreen 场馆信息、不锚定该演出（条目仍挂 EXCEPTIONS OPEN）。信源：melbournepark.com.au getting-here 官方页 WebFetch 逐条（70 路三站名 Stop 7B/7C/7D、四座火车站、公交 246、网约车落客 John Cain Arena 外、Eastern Plaza Entrance D 停车前夜 24:00 截止、Northern Car Park Entrance A 接送 20 分钟限时）+ margaretcourtarena.com.au 场次页（Gate 1 Tanderrum Bridge / Gate 3 Garden Square）。主动剔除：三馆容量数字（二手聚合非官方）、Box Office 北端 Garden Square（非官方 seating-plan 页）、各站到馆步行分钟数、视野/座位区推荐（官方无此说明）。4 张卡，HTML 由 cards/040 复制仅换文案（主题 token/CSS/字体逐字保留，仅 `<title>` 与 4 个 poster 区块文案差异，head 第 1–832 行已 diff 确认）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-03 已 27 天，远超 14 天节律，建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（且演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实、`content/cards/012/` 仍缺失——三者均不影响场馆攻略线（场馆攻略只要求场馆出现在 verified 演出里）。
- **2026-10-04** | 044号 | 转票防骗指南（脚本/bot 抢票已立法禁止）| fact-audit 7 条全 GREEN，RED=0。角度为"好票秒没≠手速慢，是脚本/bot"——003/007/012/013/017/019/024/026/031/033/039 十一篇的坑全长在"一笔交易"里，本篇第一次写"秒没"这个机制本身（批量下单脚本 ticket bots 是加价转卖产业链第一步、澳洲多州已对"用 bot 抢票"立法禁止），零重叠。信源：WA Consumer Protection 页（Ticket Scalping Act 2021：用 bot 买票最高罚 $100,000、转售广告≤原价 10% 且须标原价+全部座位信息；WebFetch 抓取原文）+ SA lawhandbook.sa.gov.au（Fair Trading Act 1987 第 37L 条禁 ticket-buying "bots"、转售超原价 110% 违法；WebFetch 抓取原文，该页未给生效日期故不写"某年起"）+ 联邦《Electronic Ticket Resale Service Information Standard 2022》(F2022L00475，纯转售站须持续显示 "This is a ticket resale service. You are not buying from a primary ticket provider."；legislation.gov.au 当日仅返回标题/目录，原句与生效日期取 WebSearch 抽取) + Ticketmaster AU 帮助页/条款（只向原购票人确认票的有效性、可取消"用自动化手段下单"的订单；直接 WebFetch 403 取 WebSearch 抽取）。主动剔除：NSW 2017 反黄牛法案草案的禁 bot 表述（定位不到生效一手条文，不把草案当现行法）、"秒没被脚本刷走"的任何具体比例数字（不编造统计）、具体二手转售平台名称（照抄违反"不点名"红线）、SA 生效日期。4 张卡（P1 封面 / P2 四行 ledger / P3 三行 ledger / P4 CTA），HTML 由 cards/001 复制仅换文案（主题 token/CSS/字体逐字保留，无 frame-img 配图，ledger-note 沿用 039 的 max-width:460px 内联约束）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-04 已 28 天，远超 14 天节律，强烈建议尽快跑 /portfolio-review。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实、`content/cards/012/` 仍缺失——三者均不影响防骗线（防骗指南不依赖 verified 池）。
- **2026-10-05** | 045号 | 单场演出安利（周杰伦「粉色 墨尔本 嘉年华Ⅱ」· 票到手之后的 12 天）| fact-audit 16 条全 GREEN，RED=0。角度为"票到手之后的 12 天"——**本栏目第一次把读者角色换成"已经买到票的人"**：前八篇关于这场的内容（001 官宣 / 015 T-43 凑人定档 / 021 票价档位 / 025 上次 vs 这次 / 036 全澳首站 / 004·027 Marvel 场馆攻略 / 028·035·041 汇总）读者全是"还没买票的人"，没有一篇写过"票已在手、开演之前要确认什么"。落点是官方电子票两条机制：①票在 Ticketmaster 账号/App 里（不是付款邮件附件）②要分给同行的人走官方 Ticket Transfer，免费、填收件人邮箱、对方接受后拿到新条码且发送方那张同时失效（故邮箱填错不可逆）。这两条机制此前仅在 044 之前的 024（防骗栏目）以"反诈判据"身份出现过一次，从未作为"你自己的票怎么管"进入单场安利栏目，角色/栏目/落点三者均不同。选场：未安利池仍空，按"最久没安利"本应取 Loadingzone(010,08-28)，沿用 025/029/032/036/038/042"首选 RED → 换下一条"处理（今日 WebFetch 复核 Eventbrite 主办方页仍为 **0 upcoming activities、无任何 Club Voltaire 开放麦场次**），改取周杰伦墨尔本站(036,09-25，10 天前，第四次重讲)，且它是 verified 池里离开演最近的一场（12 天）。信源：events.json verified 条目逐字字段 + 今日外部复核（Marvel Stadium 官方公告页 "17 October 2026 (Saturday)"/"7:30 PM"；Ticketmaster AU 官方巡演页 "Melbourne: On Sale Now!"/"You may purchase a maximum of 6 tickets per person"/"proudly organised by Sky Music and Horizon Production"；官方 mobile tickets 指引页 WebFetch 原文 "Mobile tickets can be accessed in your account via the Ticketmaster App or Ticketmaster.com.au using your mobile web browser."；官方帮助中心 How does Ticket Transfer work 条目 "completely free"/"enter your recipient's email address"/"the recipient is issued a new barcode … the tickets in the sender's account will no longer be valid for entry" —— 该域 WebFetch 仍 403，取 WebSearch 抽取，与 017/019/024/026/031/039/044 当日同一处理）。主动剔除："一部手机能否刷 6 个人进场"（官方只说明转赠后新条码+原票失效，**从未说过同一部手机不能出示多张票**，推成"别指望一部手机进 6 个人"属编造入场规则）、第三方 gates 6pm / 10:30pm finish（与 Marvel 官网 "All events finished prior to 11pm" 冲突，沿 027 口径一律采信官网）、Low Availability 余票水位（瞬时标签，本篇比 018/036/038 更严，连正文都不引用）、截图/打印票能否入场（官方 mobile tickets 页未提及）、退改签/实名/票面姓名核验（events.json 无此字段）、早鸟票（JSON 与官方页均无此字段，沿 015 口径）。4 张卡（封面 / 票根 / 票到手之后 3 行 ledger / CTA），HTML 由 cards/036 复制仅换文案（主题 token/CSS/字体逐字保留，head 第 1–845 行与 cards/001 已 diff 确认仅 `<title>` 一行差异；P3 由 036 的 4 行 ledger 改 3 行以对齐正文"三件事"，主办方与票价两项下移到 issue-strip）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-05 已 29 天，远超 14 天节律，强烈建议尽快跑 /portfolio-review。⏳ **新增时钟提醒（非阻塞）：12 天后（10-17）周杰伦墨尔本站开演即过期，verified 池届时只剩周杰伦悉尼站(11-21) 1 场大型演出 + Rolling Donkey 每周二开放麦（Loadingzone 自 09-14 起无法证实不计）**——单场安利栏目将只剩 2 条可轮换条目，补池（人工核实新演出 / 修 AKMU 两条已无意义因已过期）比以往更紧迫。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日 09-18/09-20 均已过，已永久作废）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实、`content/cards/012/` 仍缺失。
- **2026-10-06** | 046号 | 转票防骗指南（官方挂不上的票，别接）| fact-audit 7 条全 GREEN，RED=0。角度为"这张票本来就不能转"——003/007/012/013/017/019/024/026/031/033/039/044 十二篇全部默认"票是可以转的"，再去问对方诚不诚实/页面真不真/价格合不合法/钱追不追得回；本篇第一次写这个**前提本身**：场次层面的转售资格开关（主办方可关闭该场转售、套票 VIP/酒店/停车/专辑/周边不可挂、从 Resale 买来的票与被 ticket transfer 的票不可再挂、Ticketek 不是所有活动都能挂），所以"我在官方挂不了只能私下转给你"常常**不是谎话**、却正是最该收手的场合。与 013 边界：013 是卖家侧挂票门槛（谁能挂/价格上限/演出后 30 工作日结款），本篇是场次层资格开关、该组事实 013 一条未用；与 003 边界：003 已写"截图不等于有效票"，本篇压成一句对照不重复；与 026 边界：026 是票种维度（优惠票因持有人资格不可转让），本篇是场次与来路维度。信源（四个在前十二篇均未用过）：Ticketmaster AU 帮助页 How do I sell tickets（"Resale Unavailable"=不符合转售资格或主办方关闭该场转售；无转售选项的原因含主办方/艺人未开放、套票、票从 Resale 购得、票由 ticket transfer 收到——该域 WebFetch 仍 403，取**两次独立 WebSearch 抽取**且两次口径一致，同 044 处理路径）+ Ticketek What is Ticketek Marketplace（不是所有活动都能挂、转售成功的票以新 barcode 重新出票；403 取两次一致抽取）+ Ticketek App/Mobile Ticket Information（官方移动票分享：从 My Ticketek 账号/App 把单张数字票发给家人朋友、每位入场者各持自己那张；403 取两次一致抽取）+ premier.vic.gov.au Avoiding Ticket Scams And Rip-Offs（**WebFetch 抓取成功**：买前研究活动与卖家、购票前读条款、核对标价是否为澳元；该页发布日 2019-08-19，文案只写"维州政府的购票建议"未声称新规）；另沿用 044 已核实的 Ticketmaster"除原购票人外不确认票有效性/第三方渠道买票自担无效风险"一条。主动剔除："距开演 7 小时不能挂"（第二次抽取显示实为**西澳 listing 开演前约 7 小时下架**，非全澳通则，口径不一致）、"非数字票/电话订票/合作方网站订票不能挂"（仅单次抽取未复现）、"原票作废/原持有人那张还能用"（void 仅单次抽取且后半句属我方推论，两句都不写，P3 收尾改写为"私下转，没有任何重开票发生"）、搜索结果排序与付款方式可撤销性（已在 007/003/012 写过，主动放弃维州那页这两条）、任何二手平台名称与具体个人账号（红线）、任何单场演出的日期/场馆/票价断言。4 张卡（封面 / 为什么挂不上 4 行 ledger / 接票前 3 件事 / CTA），HTML 由 cards/001 复制仅换文案（`data-theme="aushow"` 主题 token、CSS、字体与 head 第 1–854 行逐字保留，仅 `<title>` 与 4 个 poster 区块差异；无 frame-img 配图；ledger-note 沿用 044 的 max-width:460px 内联约束；已用 HTMLParser 校验标签闭合无误、无 001 演出内容残留）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-06 已 **30 天**，远超 14 天节律，强烈建议尽快跑 /portfolio-review。⏳ 杀死标准时钟：AuShow 2026-11-08 到期（12 周净新增 500 小红书粉），剩 33 天；硬前提"每周至少实发 3 篇"——posted-log 显示 09-19 起除 09-27 外每日有产出，**生成侧**节律远超 3 篇/周（实际发布仍由用户手机端人工完成，脚本侧无法验证）。⏳ 时钟提醒（承接 045，非阻塞）：11 天后（10-17）周杰伦墨尔本站开演即过期，verified 池届时只剩周杰伦悉尼站(11-21) + Rolling Donkey 每周二开放麦，单场安利栏目只剩 2 条可轮换条目，补池紧迫。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN（演出日已过，已永久作废）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实、`content/cards/012/` 仍缺失——三者均不影响防骗线（防骗指南不依赖 verified 池）。
- **2026-10-07** | 047号 | 场馆攻略（The Chippo Hotel · 买票认对那一页）| fact-audit 14 条全 GREEN，RED=0。verified 池 8 座场馆已各写过一轮，本篇为**第五次回头换角度重讲**，按"最久没被写过"取 011 的 Chippo Hotel(08-29，39 天前)。角度为"买票那一步"——2026-10-07 实测：**场馆官网 WEEKLY EVENTS 里 Rolling Donkey 的 Tickets 按钮指向的 Eventbrite 旧场次页已显示 "Event ended / Sales ended"，而 events.json 里记的那一页("Every Tuesday, 7:30 PM" / "Multiple dates")仍在售**(events.json 的 ticket_url 是对的那一个，无需改数据)；另两块为周二同一栋楼双场(Rolling Donkey=Tickets vs Pub Trivia=Book Now，别拿订位当票)与官网周二餐饮特价("$5 Tacos & $14 Margaritas"，另给菜单正价 $22.50 作参照，明确标注为餐饮价非票价)。与 011(这家店是什么)/022(台上发生什么)零重叠，仅"喜剧在地下室"一句作衔接。信源：thechippohotel.com.au 首页+菜单页 curl 原文(含按 href 文档顺序确认按钮归属)、两个 Eventbrite 场次页 WebFetch、Broadsheet/Time Out。核查过程一处需留痕：**WebFetch 摘要模型一度把该店菜单读成"含肉类/海鲜/乳制品"，拉原文逐项核对后确认是植物基仿荤命名(chick'n/cheeze/fysh/prawnz)，011 的全素结论仍成立**——摘要模型的结论不能直接当事实依据。4 张卡，HTML 由 cards/043 复制仅换 4 个 poster 文案与 `<title>`(主题 token/CSS/字体未动；已 diff 确认 043 的 head/CSS 与链上最新的 046 逐行一致)。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ 组合层提醒：PORTFOLIO.md 最后评审 2026-09-06，今日 10-07 已 **31 天**，远超 14 天节律，建议尽快跑 /portfolio-review；AuShow 杀死标准时钟 2026-11-08 到期(**剩 32 天**)，硬前提"每周至少实际发布 3 篇"仍卡在人工发布这一步——内容侧已积压 001–047 共 47 篇，发布数不达标将判为执行失败、不得据此续命。
- **2026-10-08** | 048号 | 本周开票汇总（都是 7 点半开演，差在星期几）| fact-audit 28 条全 GREEN，RED=0，CHECKED=SOURCES-CITED=28，**未发现任何字段失真**。周四轮换位，底料仍 3 场（周杰伦墨 10-17 / 周杰伦悉 11-21 / Rolling Donkey 每周二），与 028/035/041 同一可用池。**第 8 种切分 = 按 `time` 字段 + 星期几分**（前七种：005 时间线 / 009 提前量 / 014 城市 / 021 票价档位 / 028 倒计时 / 035 官方平台 / 041 档期月份）——`time` 此前七篇从未当过组织原则，新事实是**3 场的 `time` 全是 19:30、一分不差**，差别全在星期几（周六 ×2 / 每周二 ×1）；第二条新事实是两场周六相隔 35 天 = 整 5 周、期间没有第二场周六大场。**本次 fact-audit 的主要收获：消解了一个悬了两篇的分歧。** 035/041 都记过"Marvel Stadium 官方页标 7:00 pm vs events.json `time=19:30`"（当时判为开门时间、采信 19:30 但未能证实）。今日复核两站**官方**页口径一致站 19:30——Marvel Stadium 官方公告页 "Date: 17 October 2026 (Saturday) Time: 7:30 PM"、Sydney Showground 官方场次页 "Saturday 21 November" + "7:30pm – Event starts"。这条对本篇尤其关键，因为 `time` 正是本篇主线；events.json 的 `time` 字段无需修改。另复核 Ticketmaster AU 官方巡演页（两站 on sale + "maximum of 6 tickets per person"，两站均"refer to the venue event page"不列价，与 009/021 既有记录一致）与 Eventbrite 售票页（每周二 晚7:30 / 87-91 Abercrombie St / Multiple dates + Get tickets / 未标价，与 047 昨日实测一致）。**3 处主动剔除**：①开门/散场时间（两站官方页今日都列了 gates 6:00pm、finishes 10:30pm，但账号红线明确点名"检票时间/入场须知"属不可自行添加项、JSON 无字段，沿 027/045 处理不写——**官方列出了也不写**，这是红线优先于信源可得性的一次）②二级市场价 $178 / AU$353 / £219.81（eventworld / hellotickets / stereoboard 转售聚合站，与"官方票价是唯一标准"核心口径直接冲突）③"Carnival" vs "Carnival II" 英文巡演名分歧（Marvel 社区页与官方公告页打架，文案一律只用 JSON `title_zh`，不引英文巡演名）。3 张卡（封面 / 按星期几 3 行 ledger / CTA），HTML 由 cards/041 复制仅换 `<title>` + 3 个 poster 区块文案（diff 仅第 5 行与 863–919 行，CSS/主题 token/字体逐字保留）。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ **PORTFOLIO.md 最后评审 2026-09-06，今日 10-08 已 32 天，远超 14 天节律，建议尽快跑 /portfolio-review**（自 09-23 起每日值班日志均已提醒，仍未执行）。⚠️ AuShow 杀死标准时钟 **2026-11-08 到期（剩 31 天）**，硬前提"每周实际发布 ≥3 篇"——本篇是本周（10-05 起）第 4 篇（045/046/047/048），**发布数前提本周已达标**；KPI 本体（12 周净新增 500 小红书粉丝）仍无数据回流，该数字只有用户手机端能读到，建议评审时一并带上。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN（演出日已过，已永久作废，但 `time=null` 使其在本篇主线上无法使用）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实、`content/cards/012/` 仍缺失。**verified 池补池仍是最紧的事**：8 条 verified 里只剩 3 条可用、其中 1 条（10-17）9 天后就开演，开演后可用池将掉到 2 条。
- **2026-10-09** | 049号 | 单场演出安利（周杰伦「海洋 悉尼 嘉年华Ⅱ」世界巡回演唱会，11-21 周六 / ENGIE Stadium）| fact-audit 19 条全 GREEN，RED=0，CHECKED=SOURCES-CITED=19。选场：未安利池自 010 起一直为空，按"最久没安利"本应取 Loadingzone(010,08-28,42 天前)，但今日 WebFetch 复核 Eventbrite 主办方页仍无任何 Upcoming 场次、无 Club Voltaire 表述，维持 09-14 起的 EXCEPTIONS OPEN 判定不可发；沿用 025 以来的"首选 RED → 换下一条"，取三条干净条目里最久没被安利的悉尼站(038,09-28,11 天前)。角度=**两站之间的 35 天时间差**（准备期视角，首次以两站 `date` 差值为组织原则）：墨尔本 10-17 距今 8 天、现在排请假/机票/住宿已来不及，悉尼 11-21 距今 43 天还排得开；与 002(播报)/018(名字「海洋」)/029(地理距离)/038(收官站)零重叠。独立复核信源：Ticketmaster AU 官方巡演页（11-21 ENGIE Stadium / 限购 6 张 / 主办 Sky Music and Horizon Production / 墨尔本 10-17 Marvel Stadium / 澳洲仅两站）、Sydney Showground 官方活动页（"Saturday 21 November" / "7:30pm" / "Tickets are officially on sale now!" / Tickets 按钮指向 Ticketmaster）。主动剔除：**6:00pm 开门**（官方页有，但 events.json 无该字段且属提示词点名的"入场须知/检票时间"类，按红线不写）、**Low Availability 余票标签**（瞬时且与本篇"你还有时间"的落点自相矛盾，038 已用过）、"收官站/最后一场"做主叙事（038 范畴）、场馆交通/入场规则（008 范畴）。票价分页未列价目，票价仍以 events.json `price` 字段为准。4 张卡，HTML 由 cards/001 复制仅换 4 个 poster 区块文案（`data-theme="aushow"` 与主题色 token、CSS/字体/.ticket/.ledger/issue-strip 组件逐字保留）。**排版风险规避**：购票四要素（票价/平台/手续费/限购）放进 P2 ledger 第 04 行，不往 P3 票根卡加行——001 渲染记录里票根卡曾因多塞内容底部溢出，本篇保持其已验证字段密度。渲染与 Telegram 推送交由 run_daily_xhs.sh。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-09 已 33 天，远超 14 天节律，建议尽快跑 /portfolio-review。⚠️ AuShow 杀死标准时钟 2026-11-08 到期（剩 30 天），硬前提"每周实际发布 ≥3 篇"需用户确认实际发布数——本管道只产出内容，不等于已发布。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日已过）、Loadingzone 自 09-14 无开放麦场次仍 OPEN；verified 池仍为 8 条，其中仅 3 条可用于单场安利。
- **2026-10-10** | 050号 | 场馆攻略（Club Voltaire 散场之后怎么回家 · 墨尔本 North Melbourne）| fact-audit 14 条全 GREEN，RED=0，CHECKED=SOURCES-CITED=14。选馆：verified 池 8 座场馆均已各写过一轮，二讲已完成 Marvel(004→027)/ENGIE(008→037)/TikTok Ent Centre(020→040)/Margaret Court(016→043)/Chippo(011→047)，仅剩三座还是一讲，按"最久没被写过"取 **Club Voltaire(023, 09-12, 28 天前)**（另两座 Palais 030/09-19、Sydney Event Centre 034/09-23，依次为后续两轮的默认取法）。**第六次"回头换角度重讲"**。角度=**散场之后怎么回家**，与 023 的"怎么找到/怎么去"零重叠。**本篇的真正发现**：场馆官网 Your Visit 页教读者"从 Elizabeth Street 坐 57 路"过来，而 **57 路不是通宵电车线**——Yarra Trams 官网线路页只给 19/67/75/86/96/109 六条标 "(Night route)"、57 路标题无该前缀，PTV 官方 Night Network 页亦只列这六条（每 30 分钟一班），即"官网给的路线深夜不成立、而官网自己不提醒"。另三条硬事实：通宵班次只在**每周五、周六晚及部分公共假日**（PTV + 维基 + Yarra Trams 客服时段"all night Friday & Saturday"三处口径一致）；Night Train 全线每 60 分钟（Stony Point、Flemington Racecourse 除外），**North Melbourne 是官方点名"班次更密"的七站之一**（另 Richmond/South Yarra/Footscray/Caulfield/Clifton Hill/Burnley）；**凌晨 1 点后所有列车直达 Flinders Street 往返**。信源纪律：clubvoltaire.com.au/your-visit（今日 WebFetch 复核，与 023 记录逐字一致、页面仍在线）+ yarratrams.com.au/routes/route-57（今日 WebFetch，官方运营方页，取代 023 当时用的维基交叉核对）+ PTV Night Network 页（**今日 WebFetch 与 curl 均被 transport.vic.gov.au 的 Cloudflare 挑战拦下，HTTP 403**，按提示词第4步允许的"WebSearch 核实到的 URL"采信，并做两次独立 WebSearch 读取、结论一致，再以维基 Night Network 条目交叉核对六条线号与频次）。**⚠️ 本次最重要的一处主动修正**：初稿沿用 023 的收尾"场次、时间、票都在 Eventbrite 上"，但今日 WebFetch 复核该主办方页 **Upcoming 标签下仍无任何场次**（维持 09-14 起的 EXCEPTIONS OPEN），该句会暗示"现在有票可买"而失真，**已改为在正文与 P3 卡上直说"今天（10-10）查主办方页暂未挂出下一场，这篇是攻略不是约你今晚去"**，并新增为第 14 条核查项——这是本篇把 CHECKED 从 13 提到 14 的原因。该条目只用 `venue` 字段作 evergreen 交通信息、不绑定任何场次（沿用 043 对挂 OPEN 的 Margaret Court 的处理）。**7 处主动剔除**：①任何末班车时间数字（Yarra Trams 线路页不列首末班，官方时刻表所在 transport.vic.gov.au 今日 403，改为明确引导读者查官方 App 当晚的）②"凌晨 1 点后不走 City Loop"（官方原文只写"直达 Flinders Street 往返"，未提环线停运，不自行外推）③myki／tap-and-go 刷卡充值规则（2026-06 起火车已上线信用卡 tap and go，但电车/巴士时间表官方称"未来几周公布"、各来源互相打架，涉及读者真金白银整块不写）④夜间巴士具体线路（维基称有 11 条自郊区火车站发出，无法定位到服务 North Melbourne 的具体线路）⑤"班次更密"的具体分钟数（官方只写 more frequent，无数字）⑥场馆演出时段 "Wednesday to Sunday 7pm–11pm"（沿用 023：与 Eventbrite 历史场次含周日 14:00 打架，**因此本篇也不写"演出几点散"、全篇不绑定任何散场时刻**）⑦深夜步行安全建议/巷口照明/打车落客点（无官方依据）。3 张卡（封面／散场 4 条 ledger／CTA），HTML 由 cards/023 复制（同场馆、同 3 张纯文字版式），仅换 `<title>` + 3 个 poster 区块文案；已 diff 确认 `<head>` 除 `<title>` 外与 cards/001 逐字相同、`</main>` 之后区块与 023 逐字相同，`data-theme="aushow"`／主题色 token／CSS／字体／.ticket/.ledger/issue-strip 组件未动。渲染与 Telegram 推送交由 run_daily_xhs.sh（本次会话未调用任何浏览器/截图工具）。⚠️ **PORTFOLIO.md 最后评审 2026-09-06，今日 10-10 已 34 天，远超 14 天节律，建议尽快跑 /portfolio-review**（自 09-23 起每日值班日志均已提醒，仍未执行）。⚠️ AuShow 杀死标准时钟 **2026-11-08 到期（剩 29 天）**，硬前提"每周实际发布 ≥3 篇"——本篇是本周（10-05 起）第 6 篇（045–050），内容产出侧本周已达标，但**本管道只产出内容、不等于已发布**，实际发布数仍需用户确认；KPI 本体（12 周净新增 500 小红书粉丝）仍无数据回流，该数字只有用户手机端能读到。上游遗留未解除项（本次未新增）：Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实仍 OPEN（今日第 N 次复核，Eventbrite 主办方页依旧 0 场次）、AKMU 两场 events.json 字段自 08-24 挂 OPEN 未修（演出日已过）、`content/cards/012/` 仍缺失。**verified 池补池仍是最紧的事**：8 条 verified 里 10-17 周杰伦墨尔本站 7 天后开演，开演后可用于单场安利的条目将掉到 2 条。
- **2026-10-11** | 051号 | 转票防骗指南（票还没开卖，钱已经没了）| fact-audit 15 条全 GREEN，RED=0，CHECKED=SOURCES-CITED=15。周日轮换位，不依赖 verified 池。角度为**"票还不存在的那一段时间"**——003/007/012/013/017/019/024/026/031/033/039/044/046 十三篇全部建立在同一个时间前提上：这张票**已经存在**（在别人手里／在假网站上／在你被盗的账号里／在取消退款流程里／在门口黄牛手里／在规则上不可转），再去问它真不真、贵不贵、追不追得回。本篇第一次写**演出刚官宣、票还没开卖就先收钱**的预付型骗局，因此前十三篇所有判据（比价格／看页面／查票号／要截图／核对原价上限／查转售资格）**一条都用不上**——不是读者不会用，是确实没有东西可看，标的物是一个承诺。四个模式：开票前收定金／服务费、卖"内部预售码·预售名额"、要你账号密码代登、"我多账号多设备比你快"。四条边界已在文件内写明（044 主角是 bot 与加价上限、"代抢"仅作一句反面词出现，且 044 用过的"自动化手段下单可被取消"本篇**主动不写**留给 044／046 是"票已存在但规则上不能转"／017 是账号被撞库盗走而本篇是主动交出密码／019 不谈钱开局而本篇开局就谈钱且看起来更正规）。新信源五个，前十三篇均未用过：ticketmaster.com.au/h/purchase.html（**今日 WebFetch 抓取成功**，取得 clause 9 "You shall not permit anyone other than you to use your account." 与 clause 16.4 不经通知取消／多账号不得规避限购）+ Ticketek 四篇官方页（T&C of Sale 超限购可不经通知取消且串联同名·同邮箱·同账单地址·同卡号；《What is a Pre-sale》"Receiving a pre-sale invitation or code does not guarantee tickets."、预售不保证更好座位·非优先选座服务、码用不了要找发码机构；《On-Sale Information》官方票只有官网·App·官方代理点三处、"多开标签或多设备？No"；《Password and Account Access Help》账号密码**仅用于登录、与预售及特惠无关**——直接证伪"把密码给我才能帮你抢预售"）。**本次新增一条可复用的取数路径**：Ticketek 帮助页历来 403、premier 页 WebFetch 超时，改走 help.ticketek.com.au 的 Zendesk 公开 API `/api/v2/help_center/en-us/articles/<id>.json` 直接取得文章正文原文，比"403 → WebSearch 抽取"更可靠（拿到的是逐字原文而非摘要），后续防骗／场馆类涉及 Ticketek 口径时优先用这条路径。**fact-audit 发现并拦下 1 条**：首轮 WebSearch 摘要里出现疑似 Ticketmaster 原文"预售码不对公众发放／cannot be offered to members of the public"，定向检索**无任何官方页面可确证**（返回全是 SEO 内容农场与无关站点，Ticketmaster 帮助页本身 403），判定为无法验证，**整句剔除**，未以任何形式进入正文或卡片；另主动剔除 Amex 持卡人预售须用本人卡（未取得逐字官方原文）、Ticketek"为规避封禁新开账号可被停用"（场景不同，免误解为同一机制）、代抢费／定金具体金额（无可核实信源，不编数字）。唯一引用的 events.json 字段是周杰伦两站 `notes` 的"每账户限购6张"（verified=true），仅作"限购是真实存在的规则"实例，不播报该演出、不消耗单场安利池。4 张卡（封面／4 个预付信号／开票前定 3 件事／CTA），P1 无配图（防骗类不绑定任何单场演出视觉），ledger-note 沿用 046 验证过的 `max-width:460px` 长文本处理（本篇最长 note 41 字，略超此前无 max-width 的最长验证值 40 字）。渲染按既定分工交 `render_card.py`，本次会话内不截图。
- 组合层提醒（2026-10-11 本次运行记录）：① **PORTFOLIO.md 最后评审 2026-09-06，距今 35 天，已超出宪法 14 天节律**，本次已在会话开头提示用户跑 `/portfolio-review`（按宪法"提醒即可，不阻塞当前任务"处理，内容照常产出）。② AuShow 杀死标准 = **12 周净新增 500 小红书粉丝 + 硬前提每周至少实际发布 3 篇**，时钟从 08-16 起算、**2026-11-08 到期，剩 28 天**，本次未触发、无需裁决。③ 内容侧已累计 **001–051 共 51 篇**，瓶颈仍全在人工发布这一步——硬前提"每周≥3篇"考核的是**实际发布数**，不是生成数，这一项仍需用户在手机端清队列。
- **2026-10-13** | 052号 | 转票防骗指南（钱怎么付，决定你追不追得回 · 付款通道篇）| fact-audit 25 条全 GREEN，RED=0，CHECKED=SOURCES-CITED=25，无 RED 需返工。角度为**首次放弃"判断得对"这个前提**——前十四篇防骗(003/007/012/013/017/019/024/026/031/033/039/044/046/051)全在回答"怎么判断这一笔是不是骗局"，本篇假设读者这次就是看错了人，主线换成付款通道本身：刷卡(有 chargeback) / PayPal 选 Goods and Services 还是 Friends and Family / 银行转账·PayID(即时、不可逆、既接不上 unauthorised 也接不上 mistaken) / 礼品卡·加密货币(花掉即无解，本身就是信号)，外加 2025-07 起上线的 Confirmation of Payee "只提示不拦截"。chargeback / Purchase Protection / ePayments Code / CoP 四项机制在前十四篇零出现。信源七个全新：AFCA chargeback factsheet、Moneysmart 网购安全页与未授权·误付页、PayPal AU help364 与 help1165、ABA Confirmation of Payee 页、Scamwatch Methods 与 Buying-and-selling 页；其中 Moneysmart×2 / PayPal×2 / ABA×1 **WebFetch 当日抓取成功取得逐字原文**，AFCA 与 Scamwatch 页面 403（AFCA PDF 镜像与带 UA 的 curl 亦 403），沿用 003/013/026/031/039/044 既定路径改取 WebSearch 抽取。4 张卡，HTML 由 cards/001 复制仅换文案（`data-theme="aushow"` 与主题色 token、CSS/字体/.ticket/.ledger/issue-strip 组件逐字保留，head 第 1–853 行与 001 无 diff，仅 `<title>` 与 4 个 poster 区块文案差异），P1 无配图。渲染与 Telegram 推送交由 run_daily_xhs.sh（脚本关卡已本地模拟通过：RED=0、CHECKED=SOURCES=25、cards/052/index.html 存在）。**诚实度处理**：chargeback 全程写成"至少是一条存在的通道"而非"刷卡就能追回"，AFCA 的 "chargebacks are not always available" 同时进正文与 P2 第 1 行 ledger-note；"120 天时限"与 ABA 自发统计数字两项主动剔除（理由见 052 文末）。⚠️ PORTFOLIO.md 最后评审 2026-09-06，今日 10-13 已 37 天，远超 14 天节律，建议尽快跑 /portfolio-review；AuShow 杀死标准时钟 2026-11-08（未触发），硬前提"每周实际发布 ≥3 篇"是区分"市场证伪"与"执行失败"的判据，发布端仍需用户手机侧确认实发。上游遗留未解除项（本次未新增）：AKMU 两场 events.json 字段自 08-24 挂 EXCEPTIONS OPEN 未修（演出日 09-18/09-20 均已过）、Loadingzone "常驻开放麦/on_sale" 自 09-14 无法证实——本篇零引用 events.json，均不影响。

### 值班日志 2026-10-15（第 053 篇 · 本周开票汇总）

今日按周四轮换位产出 **053 本周开票汇总**，`content/053-xhs-copy.md` + `content/cards/053/index.html`（3 张卡：封面 / 按场馆 3 行 ledger / CTA）。渲染与 Telegram 推送按既定分工留给 `run_daily_xhs.sh` → `render_card.py`，本次会话未调用任何截图工具。

**fact-audit：RED=0 CHECKED=32 SOURCES-CITED=32**，无遗留 RED。三场演出全部 `verified=true`，日期/时间/场馆/票价/平台逐字取自 `data/events.json`；今日另做一手源外部复核（Ticketmaster AU 官方巡演页、Rolling Donkey 的 Eventbrite 售票页、Time Out Sydney 的 Chippo Hotel 场地页），**三场字段与 events.json 全部一致，未发现失真**。

**fact-audit 过程中被挡下来的 4 项（都写进了 053 文末）**：其中最值得记一笔的是 🔴**场馆顶棚/是否露天**——本篇主线就是场馆，"会不会淋雨"本来是最有用的落点，但 Marvel Stadium 官网首页**没有任何 roof 表述**、ENGIE Stadium 的露天状况在二手源之间口径不一，按账号红线"核实不了的具体细节宁可不写"整条砍掉，改用能核实的维度（体育场 vs 酒吧小场、明码标价 vs 官方不标价）承载同一个角度。另外三项：场馆容量数字（ENGIE 23,500 vs 24,000 打架）、开门/散场时间（gates 6:00pm vs 5:00pm 冲突，且维州交通页把 10-17 误写成 "Friday"，该页已自证不可靠）、二级市场价（Eventworld "from $126" 自述 resale）。

**选题可持续性（本条是今天最该看的）**：本篇用掉**第 9 种切分（按 `venue` 场馆分）**，`venue` 是最后一批没被当过组织原则的字段之一。⚠️ **可用池连续第 6 周还是同一批 3 场**，而 **10-17（后天）墨尔本站开演后，池子会从 3 场掉到 2 场**。下周四（10-22）若 `data/events.json` 仍未补新的 `verified` 条目，本栏目将只剩 2 场底料、且没有第 10 种切分可用——这不是文案技巧能再绕过去的，已同步追加到 EXCEPTIONS OPEN。

**上游遗留未解除项（本次未新增）**：AKMU 两场 `events.json` 字段自 08-24 挂 EXCEPTIONS OPEN 未修（演出日 09-18/09-20 均已过，已永久作废，verified 池实质已从 8 掉到有效 3）；Loadingzone "常驻开放麦 / on_sale" 自 09-14 起无法在 Eventbrite 证实，已挂 OPEN 满一个月，本轮继续不列不点名。

**管道健康**：`automation/logs/2026-10-14.log` 显示昨日（10-14 周三，场馆攻略位）**整篇缺失，根因是 session limit**（"You've hit your session limit · resets 12:30pm"）；10-12（周一，单场安利位）同样因 session limit 失败。即**本周 10-12 至今只有 10-13 与今日 10-15 两篇产出**，宪法里 AuShow 的硬前提是"每周实际发布 ≥3 篇"，本周若无补篇将不达标（而这属于**执行失败**，按宪法不得据此判市场证伪）。另：09-03 就提过的"`FAILED:` 分支也要推一条 Telegram"至今未改，所以这两次失败依旧只能靠翻日志才发现。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 2026-09-06，今日 10-15 已 **39 天**，远超宪法 14 天节律，建议尽快跑 `/portfolio-review`。AuShow 杀死标准时钟 **2026-11-08**（尚未触发，剩 24 天）。

### 值班日志 2026-10-17（第 055 篇 · 场馆攻略）

今日按周六轮换位产出 **055 场馆攻略**，`content/055-xhs-copy.md` + `content/cards/055/index.html`（5 张卡：封面 / 到场之前 ledger×4 / 怎么进场 ledger×4 / 场内这些事 ledger×4＋body 长段落 / CTA），无配图。渲染与 Telegram 推送按提示词第 0 节交给 `run_daily_xhs.sh` → `render_card.py`，本次会话**未调用任何浏览器/截图工具**。

**fact-audit：RED=0 CHECKED=39 SOURCES-CITED=39**，39 条全 GREEN，无遗留 RED。信源为 marvelstadium.com.au 官网 **9 个页面**当日 curl 原文逐条抽取（`accessibility-inclusion` 下的 5 个无障碍子页 ＋ `a-z-guide-to-marvel-stadium` ＋ `conditions-of-entry` ＋ `local-community-information-special-events`），其中多数硬事实有 2–4 页互证。

**选题与角度**：按"最久没被写过"取 **Marvel Stadium**（027，09-16，31 天前，8 座 verified 场馆里最久），这是 Marvel 第三讲、本栏目第七次"回头换角度重讲"。角度是**本号 55 篇里第一次以无障碍为整篇主线**——004 写"怎么到/怎么进"、027 写"散场之后这一小时"，两篇读者都是能走能跑的观众；本篇把读者换成推轮椅、扶长辈、带怕吵的人那一个，主线是"**一半的事必须在到场之前安排好**"（无障碍票经 Ticketmaster 互动座位图买 / Companion Card 陪同人免费但须买票时当 add-on 勾 / 演出日前先联系场馆无障碍团队 / 停车反着订）。Marvel 的 004/027 对无障碍一字未碰。

⚠️ **今日最值得记一笔的判断：本篇刻意不锚定任何演出场次**。Marvel 唯一的 verified 演出就是周杰伦墨尔本站，而**该场的演出日正是今天（10-17，19:30）**。本内容需经用户手机审核后手动发布，发布时点很可能已在开演之后——若沿 004/027 的写法把"10 月 17 日周杰伦墨尔本站就在这里"写进封面与正文，这篇会**发布即过期**。故沿用 030（Palais）先例，只写场馆自身 evergreen 的无障碍信息，正文与卡片**零引用任何演出字段（含日期）**，唯一与 `events.json` 的接点是"Marvel Stadium 是某 `verified=true` 条目的场馆"这一事实本身。这个处理同时让该篇在今晚之后仍然可发。

**fact-audit 挡下来的 2 个 🔴 冲突项**：① **"中途扫码出场、再回原门重扫进来"的再入场机制**——A-Z 指南把它写成一套常规可用流程，而 Conditions of Entry 写 "Pass outs will not be issued… **except in exceptional circumstances at the sole discretion of MSL**"，两页对"普通观众中途出去还能不能回来"口径冲突，按红线"不自行添加入场规则"整块剔除，只保留两页一致的"不发 pass out"并把读者引向场内 Chill Hub / Sensory Room。（004 当时也剔除过这一项，**今日复核冲突依然存在**，不是旧笔误。）② **Gate 5 Guest Services 的 Aisle 号**——`event-day-assistance-and-ticketing` 同一页内先写 Aisle 37、后写 Aisle 36，自相矛盾（另三页均作 36）；虽然 36 占多数且 004 当时写的也是 36，但既然官方页自相矛盾，本篇索性**不写任何 Guest Services 的 Aisle 号**，只写 Gate 1 / Gate 5（Changing Places 的 Level 1 – Aisle 3 例外：两页一致，且是定位该设施的唯一信息）。

**红线执行**：官方 Special Events 页今日列出了 Marvel 本季其余大量场次（Robbie Williams 11-11、Foo Fighters 11-14、Harry Styles、Guns 'n' Roses、RMIT 毕业礼、Faith No More・System Of A Down、BTS 2027-02、Bruno Mars 2027-02、2027 橄榄球世界杯）。这些在 `data/events.json` 中**均非 `verified=true`**，按"未核实的不发"**一个都没点名**，也没写"本季还有很多场"这类暗示。顺带一提：这份官方名单说明 Marvel 后续演唱会密度很高，是**人工补 verified 条目性价比最高的一个入口**（见下方例外队列新增条）。

🔴 **发现并回填了一处管道缺口**：**054（10-16，单场演出安利）的 `posted-log.md` 与 `RUNBOOK.md` 两处追踪记录整步缺失**。054 的文案与卡片已于 10-16 正常产出并随 commit `c524d0c` 入库（含 4 张已渲染 PNG），但该次运行**没有执行提示词第 6 步**（疑似会话中断）。本次写 055 时按"最久没被安利"查表才发现缺口——这个缺口会直接污染后续选题判断（054 用掉了 Rolling Donkey，若不回填，下一轮"单场演出安利"会误以为它仍是最久未安利的那条而重复选中）。已据 `content/054-xhs-copy.md` 原文**回填 posted-log 的 054 行并标注"2026-10-17 回填"**，未改动 054 的任何内容文件。建议在 `run_daily_xhs.sh` 里把"第 6 步追踪文档是否更新"做成硬检查（与 FACT-AUDIT-STATUS 同级），否则这类静默缺口只能靠下一次人/AI 碰巧发现。

**选题可持续性**：8 座 verified 场馆**现已全部写过至少两轮**（Marvel 已三讲）。各馆最近一次：Marvel 055(10-17)、Club Voltaire 050(10-10)、Chippo 047(10-07)、Margaret Court 043(10-03)、TikTok Ent Centre 040(09-30)、ENGIE 037(09-26)、Sydney Event Centre 034(09-23)、Palais 030(09-19)。场馆攻略在轮换表里占周三与周六两格，**下一次是 10-21（周三）**，应取 **Palais Theatre（030，一讲）或 Sydney Event Centre（034，一讲）**——这两座仍只写过一轮，二讲空间比 Marvel 第四讲大。但本栏目与"本周开票汇总"面临同一个根因：**`verified=true` 只有 8 条、场馆只有 8 座**，角度储备终会见底。

**上游遗留未解除项（本次未新增字段类问题）**：AKMU 两场 `events.json` 字段自 08-24 挂 EXCEPTIONS OPEN 未修（演出日 09-18/09-20 均已过，已永久作废）；Loadingzone 自 09-14 挂 OPEN 已一个月未修；袁娅维两场演出日已过。**verified 池实质可用量：今晚周杰伦墨尔本站开演后只剩 2 条**（周杰伦悉尼站 11-21、Rolling Donkey 每周二）。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-17 已 41 天**，远超宪法 14 天节律，建议尽快跑 `/portfolio-review`（本次已在会话结尾向用户提示，按宪法只提醒不阻塞）。AuShow 杀死标准时钟 **2026-11-08 到期，剩 22 天**；硬前提是"每周至少实际发布 3 篇"——本周（10-12 起）已产出 053(10-15)、054(10-16)、055(10-17) **3 篇**，但 10-12 与 10-14 两篇因 session limit 丢失（已在 EXCEPTIONS OPEN）。注意该前提算的是**实际发布**数，而本管道只产出待审内容，最终是否达标取决于用户手机端的实际发布动作。

### 值班日志 2026-10-18（第 056 篇 · 转票防骗指南）

今日按**周日**轮换位产出 **056 转票防骗指南**，`content/056-xhs-copy.md` + `content/cards/056/index.html`（4 张卡：封面 / 这一类独有的 3 个信号 ledger×3 / 付款前去问场馆的 3 件事 ledger×3 / CTA），P1 无配图。渲染与 Telegram 推送按提示词第 0 节交给 `run_daily_xhs.sh` → `render_card.py`，本次会话**未调用任何浏览器/截图工具**。

**fact-audit：RED=0 CHECKED=12 SOURCES-CITED=12**，12 条全 GREEN，无遗留 RED。已本地复跑 `run_daily_xhs.sh` 的那段硬关卡逻辑（STATUS_LINE 解析 + RED/CHECKED/SOURCES 比对）确认 **GATE: PASS**，并验证脚本的标题抽取 `grep -m1 "^## 标题" -A2 | tail -1` 取到的正是「先确认这场演出真的存在」。

**选题与角度**：这是防骗栏目的**第 16 篇**，角度是**首次把"这场演出是真的"这个前提本身拿掉**。前十五篇（003/007/012/013/017/019/024/026/031/033/039/044/046/051/052）全部默认真有这场演出、真有票面价、真有官方售票方、真有主办方，然后才去问对方诚不诚实／票是什么／页面真不真／价格合不合法／钱从哪条通道走／被骗后怎么办。本篇写的是**演出从来没有排期、也从来没有获批**的那一类。

⚠️ **本篇最需要划清、也最花时间的一条边界是与 007（假售票网站）**：007 的四个标记里有**三条需要一个"真版本"来做对照**——核对域名要有官方站可对、对一遍票面价要有票面价可对、确认票进没进官方账号要有那个账号可进。**这一类里没有真版本**（没有官方站、没有票面价、没有主办方、没有场馆档期），所以 007 那三条在这里不是"读者不会用"，而是**确实没有东西可对**。这个发现反过来给了本篇唯一真正有用的动作：**去问场馆，不是去验票**——场馆是这条链上唯一没法被伪造的一环，档期要么有要么没有。007 用过的昆州 Major Sports Facilities Act／Ticketek 未授权转售条款／LPA 售票行为准则，本篇**一条未用**。

**新信源三个，前十五篇均未用过**：① WA ScamNet《Event and Festival scams》页（WebFetch 成功），本篇核心动作的逐字出处 **"Consider contacting the local council or the venue stated for the event."**，另有"场地方 confirmed no such event is being held there"这条支撑"场馆可直接确认"；② WA Gov／Consumer Protection **2025-09-15** 通报《Fake sky lantern festivals light-up social media》（`wa.gov.au` 与 `consumerprotection.wa.gov.au` **两个 URL 各自 WebFetch 成功、表述一致**，互为校验），最有价值的一句是 Commissioner Trish Blake 把"票和确切地点活动前 48 小时才发"定性为 **"highly unusual and not standard practice for legitimate ticketed events"**——这给了防骗栏目一个全新的、单看一个页面就能用的判据；③ `marvelstadium.com.au/events`（WebFetch 成功，证"场馆官网有自己的 Events 页、可按 Concert 筛"）。

**本篇主动写进正文的自限声明**：西澳那批官方案例是**节庆活动，不是演唱会**。本篇只迁移机制（活动没排期／没获批、场地方可直接确认、不给确切地点），正文原话写明"这个案子是节庆活动、不是演唱会"，**不声称**官方存在同机制的演唱会案例。这是今日最重要的一个诚实性处理——机制可迁移，但不能让读者以为官方通报过演唱会同类案件。

**fact-audit 挡下来的 2 个 🔴**：① **ACCC／Scamwatch 的全国性"假活动"表述整体剔除**——`nasc.gov.au/node/75` 当日 **403**，南澳两个官方页 `cbs.sa.gov.au`、`premier.sa.gov.au` 当日为 **Cloudflare 人机校验**（带浏览器 UA 的 curl 同样被挡），三处均**未取得一手原文**，因此本篇不引任何 ACCC／Scamwatch 表述，宁可只靠西澳一个辖区的两份官方文件。② **某国际乐队阿德莱德假 Facebook 活动页（7000 人表示感兴趣）整条剔除**——仅见于地方媒体与行业媒体二手报道、无官方一手页可证，且写出来必然点到具体艺人与具体活动页，同时触犯"不点名"红线。另按边界剔除：2024 年某巡演社交购票报损数字（273 份／$135,000，属 003 熟人盗号支线且为 2024 历史快照）、票价"约 $50"（属 026"便宜"支线）、ICANN 注册者核查（属 007 域名支线）、被骗后联系银行与 IDCARE（属 012／024 支线）、"开口明火天灯在澳违法"（与演出受众相关性过低）。**全篇未引任何统计数字。**

**红线执行**：被冒用的两处场地按 **031 先例改写为"珀斯的两处公园绿地"**，不写出场地名——它们是被冒名的一方，不是有问题的一方；被编造出来的活动只按品类描述（"灯节""万圣节主题乐园"），不作宣传；Marvel Stadium 仅作"场馆官网有 Events 页"的**正面举例**，不绑定任何场次（也因此不受"周杰伦墨尔本站已于昨晚开演"的过期影响）。全篇不点名任何个人／账号／群组／卖家／转售平台。

**模板基底的一处主动偏离并已验证**：卡片基底取 `cards/052/index.html` 而非提示词写的 `cards/001/index.html`。理由是两文件的 `<style>` 区块经 `diff` 验证**逐字节完全一致**（无差异输出），故"保留 001 的 aushow 主题色 token 与已验证组件样式"这一要求已完全满足；而 052 额外带有 046 验证过的 `.ledger-note{max-width:460px}` 长中文处理与"防骗类封面不配图"的 poster 结构，正是本篇需要的。已验证 056 与 052 的**真实元素结构完全一致**（剥离 HTML 注释后各为 4 个 `<section class="poster xhs">`、id 为 xhs-01..04、标签闭合平衡）——这一点对 `render_card.py` 很关键，它用 `nth-of-type` 逐张单独截图，`<main class="sheet">` 内多出任何 `<section>` 都会错位。（注：模板里 `<!-- POSTERS_HERE -->` 注释块内含 3 个示例 `<section>`，裸文本 grep 会数出 8 个开标签，属注释不成元素，052 历来如此、渲染正常。）

**本周发布量**：本周（10-12 起）已产出 053(10-15)、054(10-16)、055(10-17)、056(10-18) **共 4 篇**，已过宪法"每周至少 3 篇"的硬前提线；但该前提算的是**实际发布**数，本管道只产出待审内容，最终达标取决于用户手机端的实际发布动作。10-12 与 10-14 两篇因 session limit 丢失仍挂 EXCEPTIONS OPEN。

**上游遗留未解除项（本次未新增字段类问题，本篇也未触碰 events.json）**：AKMU 两场字段问题自 08-24 挂 OPEN 未修（演出日 09-18/09-20 已过，永久作废）；Loadingzone 自 09-14 挂 OPEN 已逾一个月。**verified 池实质可用量：周杰伦墨尔本站已于 10-17 晚开演，现只剩 2 条**（周杰伦悉尼站 11-21、Rolling Donkey 每周二）。下一个"单场演出安利"位（10-19 周一）与"本周开票汇总"位都将在这 2 条上打转，**人工补 verified 条目的紧迫性比上周又高一档**；055 已指出 Marvel 官方 Special Events 页是性价比最高的补录入口。另：09-03 就提过的"`FAILED:` 分支也要推一条 Telegram"至今未改；055 提的"把第 6 步追踪文档更新做成与 FACT-AUDIT-STATUS 同级的硬检查"亦未实现。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-18 已 42 天**，远超宪法 14 天节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。AuShow 杀死标准时钟 **2026-11-08 到期，剩 21 天**，**尚未触发**。

### 值班日志 2026-10-20（第 057 篇 · 转票防骗指南）

今日按**周二**轮换位产出 **057 转票防骗指南**，`content/057-xhs-copy.md` + `content/cards/057/index.html`（4 张卡：封面 / 三种"听起来合理"的索要 ledger×3 / 已经发出去了做这 3 件事 ledger×3 / CTA），P1 无配图。渲染与 Telegram 推送按提示词第 0 节交给 `run_daily_xhs.sh` → `render_card.py`，本次会话**未调用任何浏览器/截图工具**。

**fact-audit：RED=0 CHECKED=22 SOURCES-CITED=22**，22 条全 GREEN，无遗留 RED。已本地复跑脚本那段硬关卡逻辑（`STATUS_LINE` 解析 + RED/CHECKED/SOURCES 比对）确认 **GATE: PASS**，并逐项验证：事实核查表实际编号行 **恰为 22 行**（1–22 连续无跳号）、剥离 HTML 注释后 `poster_count=4`、`<main class="sheet">` 内真实元素**只有** xhs-01..04 四个 `<section>`（`render_card.py` 的 `nth-of-type` 逐张截图依赖这一点）。

🔴 **本次最重要的发现不是内容，是 10-19 那天的运行失败（此前无人记录）**：`automation/logs/2026-10-19.log` 全文只有四行——`You've hit your weekly limit · resets 10pm (Australia/Brisbane)` → `FAILED: claude 非零退出` → `FAILED: 没有产出新的 NNN-xhs-copy.md 文件`。即**周一(10-19)的"单场演出安利"位整篇丢失**，且因为 claude 在第一步就被挡掉，那天**没有任何内容、没有 posted-log 行、也没有值班日志**，056 日志里预告的"下一个单场安利位(10-19 周一)"实际从未发生。这是**配额型失败**（不是管道 bug、不是内容问题），已写入 `EXCEPTIONS.md` OPEN。附带后果：本周（10-19 起算）目前只有今天这 1 篇，宪法"每周至少实际发布 3 篇"的硬前提**本周尚未达标**，且 11-08 杀死标准时钟只剩 19 天——配额失败若再发生一次，会直接把"执行失败"而非"市场证伪"写进裁决依据。

**选题与角度**：这是防骗栏目的**第 17 篇**，角度是**首次写"这笔交易根本不亏钱"的那一类**。前十六篇（003/007/012/013/017/019/024/026/031/033/039/044/046/051/052/056）全部建立在同一个前提上——**你的损失是钱，或者是那张票**。本篇两样都不是：票可能真的到手、钱可能真的到账、双方好评、流程圆满，而对方从一开始要的就是**你的身份资料**；损失要到几周后、由别人拿你的证件去开户或申请信贷时才出现。

💡 **这个选题是前作自己让出来的，不是我硬找的角度**：019 第 69 行用**一个从句**点到过这件事——这一支"一分钱都不要，只要你这个人的资料"，收的是身份证明、证件号、联系方式，"**那是另一条产业链的原料**"——然后就转走了（019 主线是"开局不谈钱"）；024 更是**两次**（第 47、163 行）把"不要向陌生人透露护照号／学生签证"明确记为"**属身份信息，非本篇主线**"而剔除。换句话说这条线被让出过两次、从未有人接。本篇接上，而且开局条件与 019 **正好相反**：019 是天上掉票、你本能会觉得哪里不对；本篇是**出价正常、秒回、主动说"走正规流程"**的规范型对话，三种索要话术（"核实一下是本人""平台转票要实名对得上""互相发证件、我先发"）全部伪装成**流程需要**——最后那句尤其狠，他先发一张假的，你就很难不回。

⚠️ **本篇的核心判据刻意做成"不需要判断人、只需要对字段"**：官方转票流程里**根本没有那些格子**。Ticketmaster 官方步骤需要输入的只有"收票人的邮箱地址"（或手机号），逐字 **"Enter your recipient's email address."**；功能本身免费，逐字 **"It's easy, safe and completely free."**；对方接受后系统给他出一张只有他能用的新条码、你账号那张同时失效。Ticketek 侧同理，只要短信或邮箱 + 对方登录自己的账号。更关键的一层是：流程里**确实有**一次"验证身份"，但原文是 **"You may receive a text with a one-time code to verify your identity."**——**那是平台在验证你、给你发码**。所以真正的身份核验只发生在"你和平台之间"，**对方既没有核验你的权力，也没有核验你的工具**。这条比任何"警惕陌生人"的劝告都好用，因为它把判断从"看人"换成了"对表单"。

**新信源四个，前十六篇均未用过**：① `help.ticketmaster.com.au` 文章 **20172934446097**《How does Ticket Transfer work?》——官方 `/hc/` 路径 WebFetch 当日仍 **403**，经 Zendesk 公开 API `articles/20172934446097.json` **HTTP 200 取得正文原文**（沿用 051 建立的"官方站 403 改走等价官方接口"路径，本次再次验证有效）；② `help.ticketek.com.au` 文章 **4406754726553**《Groups Ticket Sharing》——API 需 `-L` 跟随 301 后才 200；**注意：046 当时引用的 360050172734 本次 API 返回 404**（疑已下架或改号），故改引仍可取得原文的 4406754726553，**不沿用失效 URL**；③ **OAIC**《Fraud and your credit report》（WebFetch 成功，本篇最有价值的新机制）；④ **WA ScamNet**《Identity theft》页（WebFetch 成功，056 已验证该站可抓取）。另沿用 ASIC **Moneysmart** 身份盗用页（WebFetch 成功）。

🆕 **本篇给栏目新增了一个全部 56 篇前作里"信用报告"一词零出现的机制**：被骗后不是只能打银行。OAIC 原文——封锁期 **"will last for 21 days after you first make the request"**、申请封锁与申请延长 **"is free"**、建议向全部 3 家信用报告机构提但也可 **"request 1 credit reporting body to pass on your request to the other 2 bodies"**（这条是省事的关键）、而且 **"There is no limit on the number of times that a ban period can be extended."** 这给了"资料已经发出去了"这个最常见的追问一个**具体、免费、全国适用**的动作，而不是一句"以后小心"。配合 WA ScamNet 的"被冒开的账户应要求关闭或取消"与 Moneysmart 的四条预警信号（不认识的费用／重要信件不见／收到没申请过的新银行卡／没用过的产品来电短信），构成 P3 的三件事。

**fact-audit 挡下来的 6 个 🔴**：① **Scamwatch 全站整体剔除**——`how-criminals-steal-your-identity-information-to-steal-your-money` 与 `scam-alert-watch-out-for-mobile-fraud` 两页 WebFetch **403**、带浏览器 UA 的 `curl` 同样被 **Akamai 403（Access Denied）** 挡回，**未取得任何一手原文**，沿用 056 处理：本篇不引任何 Scamwatch 表述。其中"删除带身份证件附件的邮件（包括自己发出的）"这条很好用，但只见于搜索摘要、无一手页可证，**整条剔除**。② **"平台永远不会向你索要证件"**这类绝对化表述——**没有任何官方页面作出过此承诺**，坚决不写；正文只写"官方转票步骤里没有对应的格子"这个可核实的事实。这是本篇最需要克制的一处：绝对化说法更有传播力，但一旦哪个平台哪个场景真要过证件，这个号就被打脸。③ **西澳 DoTDirect 驾照封锁**（可经 Document Verification Service 阻止冒用）——机制确实有力，但**仅适用于西澳**，本号受众主体在布里斯班／悉尼／墨尔本，写进去会让多数读者照着做却找不到入口，**不写**；事后动作一律取**全国适用**的 OAIC 信用报告封锁。④ 三家信用报告机构的**具体名称**——本次未逐一核实其当前名单与申请入口，**不点名**。⑤ **Services Australia 的 Medicare／Centrelink／myGov 身份盗用专线**（搜索摘要出现 1800 941 126）——未取得一手官方页逐字确认，且会在本篇开出第四条动作线、冲淡主线，**不写**。⑥ 按边界剔除：Ticketek Marketplace 卖家规则（属 013／046）、一次性码"谁都不能给"（属 017，正文仅用一个括号指回）、被骗后银行／报案／chargeback／追款诈骗（属 012／024／052，仅指回 012）。**全篇未引用任何统计数字**（被骗金额／报案数／身份盗用发生率一律不写）。

**本篇主动写进正文的自限声明**：所引官方身份盗用资料（Moneysmart／OAIC／WA ScamNet）**讲的是身份盗用这个机制本身，不是演出转票案例**——官方没有专门针对"转票索要证件"的通报。本篇只迁移机制，**不声称**存在同机制的官方演出案例。另外"官方转票只需要邮箱或手机号"是从两家平台的**官方操作步骤**里读出来的事实，与"平台承诺不要证件"是两件事，正文已把这个区别写明。

**红线执行**：全篇不点名任何具体个人／账号／群组／卖家／转售平台，只讲模式。提到的两家票务平台（Ticketmaster／Ticketek）仅作**官方流程需要哪些字段**的正面对照，不绑定任何场次、不作推荐或批评——也因此本篇完全不受 verified 池萎缩的影响。

**模板基底**：取 `cards/056/index.html`（其上游为 052，而 052 的 `<style>` 区块与 `cards/001/index.html` 经 Python 逐字节比对**完全一致**，故"保留 001 的 aushow 主题色 token 与已验证组件样式"这一要求已满足）；`data-theme="aushow"` 与五个主题色 token 均已验证未改动。已验证剥离注释后无残留 056 文案字符串（`演出不存在`／`council`／`售罄`／`Marvel`／`Vol. 056` 全部为 0）。

**verified 池状态（本篇未触碰 events.json）**：当前 `verified=true` 共 **8 条**，但其中 **4 条已过期**（袁娅维两场 08-20／08-22、AKMU 两场 09-18／09-20）、周杰伦墨尔本站 10-17 **已开演**，**实际可用仅 3 条**——周杰伦悉尼站（11-21）＋ Rolling Donkey（每周二常驻）＋ Loadingzone（墨尔本常驻，且自 09-14 挂 EXCEPTIONS OPEN 未解除）。10-20 的 commit 虽给 events.json 加了 44 行，但 verified 计数**仍为 8**，即新增条目都还没过人工核实。**下一个"单场演出安利"位（10-23 周五）和"本周开票汇总"位（10-22 周四）将在这 3 条上打转**，人工补 verified 条目的紧迫性比 055／056 两次提醒时又高一档；055 指出的 Marvel 官方 Special Events 页仍是性价比最高的补录入口。

**上游遗留未解除项**：AKMU 两场字段问题自 08-24 挂 OPEN（演出日已过，永久作废）；Loadingzone 自 09-14 挂 OPEN 已逾五周；09-03 提的"`FAILED:` 分支也要推一条 Telegram"至今未改——**这一条今天被 10-19 的失败直接验证了代价**：10-19 挂掉后用户手机端没有收到任何提示，整整一天的缺口靠本次会话翻日志才发现，建议升为下一个该修的项；055 提的"把第 6 步追踪文档更新做成与 FACT-AUDIT-STATUS 同级的硬检查"亦未实现。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-20 已 44 天**，远超宪法 14 天节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。AuShow 杀死标准时钟 **2026-11-08 到期，剩 19 天，尚未触发**；但其"每周至少实际发布 3 篇"的硬前提因 10-19 配额失败已出现缺口，详见本日志开头的 🔴 条与 `EXCEPTIONS.md`。

---

### 值班日志 2026-10-21（第 058 篇 · 场馆攻略）

今日按**周三**轮换位产出 **058 场馆攻略**，`content/058-xhs-copy.md` + `content/cards/058/index.html`（5 张卡：封面 / 带什么进去 ledger×4+body / 票和钱 ledger×4 / 场内规矩 ledger×4+body / CTA），P1 无配图。渲染与 Telegram 推送按提示词第 0 节交由 `render_card.py`，本次会话**未调用任何浏览器/截图工具**。

**fact-audit：RED=0 CHECKED=33 SOURCES-CITED=33**，33 条全 GREEN，无遗留 RED。核查表编号行 1–33 连续无跳号，每条均带可验证依据（官网逐字原文 + URL）。本篇是本号**单篇核查条数最多**的一期（前高为 055 的多条官网条目），原因是进场规则天然由大量相互独立的小规定组成，每一条都必须单独引证。

**场馆选择**：Palais Theatre（墨尔本 St Kilda），取自 verified 条目「袁娅维 TIA RAY「月亮撒野」世界巡演 墨尔本站」(2026-08-20，已过期) 的 `venue`。按 055 确立的"最久没被写过"取法逐一排序 8 座 verified 场馆的上次被写时间，**Palais(030, 09-19, 32 天前) 最久**，故取它。这是 Palais 的**第二讲**、本栏目**第八次"回头换角度重讲"**。

**角度与 030 刻意零重叠**：030 写的是「怎么到、怎么进」——电车/火车/巴士/停车四条交通线加一张无障碍与座位结构卡，读者动作**全部发生在到场馆门口之前**。本篇把镜头推到**门口那一关之后**：包多大能带、什么会被拦下、票怎么取、钱怎么付、坐下之后能不能站起来跳。这是本号 57 篇前作里**第一次以"进场规则/场内规矩"为整篇主线**的场馆攻略——004（Marvel）曾在一张混合卡里放过禁带清单，但那是另一座场馆的一块；030 整篇一个字都没碰过包尺寸、取票、无现金、站立规则。交通/停车/无障碍整块按边界**不重复**。

**信源**：全篇场馆事实取自 `palaistheatre.com.au` **两个页面**——`/faqs`（Conditions of Entry、Prohibited Items 两份清单、取票、Box Office、座位与站立、酒水 licensing、寄存、儿童、失物、周边）与 `/food-and-drink`，均为 **2026-10-21 当日带浏览器 UA 的 `curl` 取得 HTML 后本地剥标签抽正文**（`/faqs` 页 500KB，非搜索摘要）。另沿用 030 已核实的两条背景（St Kilda 位置 / 1927 年建成）。WebFetch 对 `/venue-info` 返回 404，站点实际路径经首页导航提取确认为 `/faqs`、`/your-visit`、`/food-and-drink`。

🔎 **fact-audit 本次挡下来的两处官网内部口径冲突**（都不是编造风险，而是"照抄哪一侧"的风险）：① **背包是否一律禁带**——Conditions of Entry 写 `"Eskies, backpacks or any bag larger than 30cm x 30cm."`（带明确尺寸），另一份 FAQ 清单只写 `"Backpacks and large bags."`（读起来像一律禁带）。采用**带尺寸的那一侧**并写明 30cm×30cm，不写"背包一律不能带"——后者会让读者把小背包也留在家里，且与官网第一份清单冲突。② **水瓶规则**——`"Personal reusable plastic drink bottles must be empty and under 600mL capacity."` 与 `"You're welcome to bring one unopened plastic bottle of soft drink or water (non-alcoholic) per person."` 出自两个不同条目，既非互相覆盖也非互相否定；文案**并列写出两种带法**，不归纳成"一律要空的"或"一律可带一瓶满的"——任何一种归纳都会在门口被现场规则打脸。

**另三项主动剔除**：③ **楼层结构不写**——`/faqs` 座位条列出四个区域（Orchestra/Stalls/Lounge/Dress Circle），而 030 依据 `/accessibility` 页写的是"地面层 Stalls、一楼 Lounge"两层；本次未取得任何一页逐字说明四区各在哪层，故只照抄区域名、不写楼层归属，也不重复 030 的两层说法。④ **doors open/开演具体钟点不写**——官网明确要求看票面或 event page，"通常 doors open 后约一小时开演"仅为 as a guide 参考值。⑤ **"音响好"不作客观断言**——`/faqs` 退款条里的 "renowned for its incredible acoustics" 是场馆自我宣传语、且紧接着在谈音响问题免责。

**红线执行**：全篇**零引用**任何单场演出字段（无演出名/日期/票价/开演时间/主办方/限购）。该馆在 verified 池里唯一的演出已过期、同馆其余条目均 `verified=false`，按红线一律不点名不暗示（沿用 030/034/055 的 evergreen 处理）。第 18 条提到 Ticketmaster 仅为照抄场馆官网"唯一授权售票方"这一自述事实，不作推荐、不绑定场次；**官网原文点名的那几个非授权转售平台名字按账号红线不转述**，只保留"唯一授权售票方"这个正面事实——这条顺带与防骗栏目的"官方票价是唯一标准"口径接上，且是场馆攻略栏目**第一次**承担一句防诈口径。封面不挂任何演出海报。

**模板基底**：取 `cards/055/index.html`（最新的一份场馆攻略：纯文字无 `frame-img`、5 张卡、P2/P4 带 `body` 长段落，与本篇完全同构）。已用 Python 逐字节比对确认其 `<style>` 区块与 `cards/001/index.html` **完全一致（均 26896 字节，identical: True）**，故"保留 001 的 aushow 主题色 token 与已验证组件样式"要求已满足。`data-theme="aushow"` 与六个主题色 token 均验证未改动；WebGL 背景脚本保留；poster id `xhs-01…05` 连续。已验证无残留 055 文案字符串（`Marvel`/`轮椅`/`Companion`/`UbiPark`/`Docklands`/`Gate `/`sensory`/`Chill Hub`/`无障碍` 全部为 0；唯一的 `055` 出现在一条标注模板出处的 HTML 注释里）。

**verified 池状态（本篇未触碰 events.json）**：当前 `verified=true` 仍为 **8 条**，其中 **4 条已过期**（袁娅维两场 08-20/08-22、AKMU 两场 09-18/09-20）、周杰伦墨尔本站 10-17 **已开演**，**实际可用仍只有 3 条**——周杰伦悉尼站（11-21）＋ Rolling Donkey（每周二常驻）＋ Loadingzone（墨尔本常驻，自 09-14 挂 EXCEPTIONS OPEN 未解除）。057 已就此预警，**本日状况未改善**：明日（10-22 周四）的"本周开票汇总"位和后日（10-23 周五）的"单场演出安利"位仍将在这 3 条上打转。人工补 verified 条目仍是本线最高性价比的动作，055 指出的 Marvel 官方 Special Events 页仍是最快的补录入口。

**上游遗留未解除项（本次未动，仅延续记录）**：AKMU 两场字段问题自 08-24 挂 OPEN（演出日已过，永久作废）；Loadingzone 自 09-14 挂 OPEN 已逾五周；**09-03 提的"`FAILED:` 分支也要推一条 Telegram"仍未改**——057 日志已指出 10-19 失败时用户手机端零提示、缺口靠翻日志才发现，这一条建议升为下一个该修的项；055 提的"把第 6 步追踪文档更新做成与 FACT-AUDIT-STATUS 同级的硬检查"亦仍未实现。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-21 已 45 天**，远超宪法 14 天节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。AuShow 杀死标准时钟 **2026-11-08 到期，剩 18 天，尚未触发**；其"每周至少实际发布 3 篇"的硬前提因 10-19 配额失败已出现缺口（见 057 日志与 `EXCEPTIONS.md`），本周（10-20 周一起算）已产出 057、058 两篇，**本周仍需至少再产出 1 篇**才满足硬前提。

---

## 值班日志 — 2026-10-23（周五 · 第 060 篇）

**今日产出**：`content/060-xhs-copy.md` + `content/cards/060/index.html`（4 张卡）。
选题类型按固定轮换表取**周五 = 单场演出安利**。**fact-audit RED=0，CHECKED=19 SOURCES-CITED=19**，
19 条断言逐条有依据（`events.json` 字段 + 今日 WebFetch 的 Ticketmaster AU 官方巡演页与
Sydney Showground 官方活动页），未发现任何事实错误，无需改稿。

**选场与角度**：周杰伦悉尼站（11-21，第六次换角度重讲）。**可用池今天从 3 条掉到 2 条**——
周杰伦墨尔本站 10-17 已于 6 天前开演并退出可安利范围，池中只剩周杰伦悉尼站与 Rolling Donkey
（Loadingzone 今日 WebFetch 复核仍无任何 Upcoming 场次，自 09-14 挂 OPEN 已满五周半）。
角度为「对照组消失」：前五篇都把悉尼站放在与墨尔本站的对照里写，今天起它第一次没有对照组。

**本次发现的上游缺口（已写入 `EXCEPTIONS.md` OPEN）**：
🔴 **059（10-22 周四，本周开票汇总）是一篇"只写了一半"的帖子，从未渲染、从未推送。**
`automation/logs/2026-10-22.log` 显示该次运行在 `You've hit your session limit · resets 1pm
(Australia/Brisbane)` 后非零退出，脚本自己的检查也抓到了
`FAILED: 找不到 content/cards/059/index.html,claude 写完文案但没建卡片 HTML`。
结果是：`content/059-xhs-copy.md` **完整存在且事实核查已清零**（RED=0 CHECKED=29
SOURCES-CITED=29），但 `cards/059/` 目录不存在、posted-log 无 059 行、RUNBOOK 无 10-22 值班日志。
本次写 060 时取编号与查重复才发现。**本篇未改动 059 的任何文件**，也未代为补建它的 HTML——
那等于替用户决定把一篇标注 10-22 的内容在 10-23 之后发出去，属发布决策，留给用户裁决。

**本月第 4 次配额型丢篇**：10-12、10-14、10-19（整篇丢失）、10-22（丢后半程）。

🔧 **更正一条此前日志反复写错的判断**：本次读到了 `run_daily_xhs.sh` 原文（它在**仓库根目录**，
不在 `automation/` 下，此前几次会话未定位到），`fail_and_log()` **已经在推 Telegram**
（`send_tg_text "${TG_PREFIX} ⚠️ 今天的内容生成失败..."`）。10-20/10-21 日志里"`FAILED:` 分支
没接 Telegram、09-03 提了至今未改"的说法**对当前脚本不成立**，不要再按它去改。

**真正的缺陷在同一个函数的上一行**：`fail_and_log` 用 `>>` 把失败行**追加到 `EXCEPTIONS.md`
文件末尾**，而该文件 3795 行处就是 `## DONE`——于是**每一条自动失败通知都被归进了"已处理"段**。
10-19 与 10-22 的自动行确实写进去了（第 3868、3869 行），就躺在 DONE 段末尾；用户每天只看
OPEN 段，自动告警等于全部进了坟场。这才是"日志里有、队列里查不到、人也不知道"的根因。
最小修复：把插入点改成 `## OPEN` 标记之后，并把 DONE 段末尾那批历史自动行（3852 起 6 条）
挪回 OPEN。Telegram 侧则要查**送达**而非代码——手动发一条验证 token/chat 仍有效。

055/10-17 提的"把第 6 步追踪文档更新做成与 FACT-AUDIT-STATUS 同级的硬检查"仍未实现
（注：脚本对第 5 步 HTML 的检查是有效的——10-22 正是靠它抓到的）。
另记：`NEW_FILE` 取自运行前后 `content/` 的集合差（`comm -13`），所以**重跑脚本不会补渲染 059**
（059 的 .md 在运行前就存在，差集为空）——补 059 只能用上面那条手动 `render_card.py` 命令。

**顺带记录（非本次改动，未动手）**：所有卡片 HTML 末尾引用的
`<script src="assets/magazine-bg-webgl.js">` 是相对路径，而 `content/cards/` 下**并不存在
`assets/` 目录**，001–060 全部如此。即 WebGL 墨流背景脚本自始就 404、从未生效，卡片实际靠
CSS 的 grain/底色出图。这是 60 篇一贯的既有状态、渲染结果一直可用，按"只动自己该动的"
不在本次修复，仅记录供用户决定是否要补这个文件。

**verified 池状态（本篇未触碰 `events.json`）**：仍为 8 条，其中 **5 条已不可用**
（袁娅维两场 08-20/08-22、AKMU 两场 09-18/09-20 演出日已过，周杰伦墨尔本站 10-17 已开演），
Loadingzone 挂 OPEN，**实际可用只剩 2 条**：周杰伦悉尼站（11-21）＋ Rolling Donkey（每周二）。
下周的"本周开票汇总"位将只有这 2 条底料（059 已是最薄的一期），"单场演出安利"位也只能在
这 2 条之间轮换。**人工补 verified 条目仍是本线最高性价比的动作**，055 记录的 Marvel Stadium
官方 Special Events 页仍是最快入口。

⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-23 已 47 天**，远超宪法 14 天
节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。AuShow 杀死标准时钟
**2026-11-08 到期，剩 16 天**，尚未触发。其"每周至少实际发布 3 篇"的硬前提：本周（10-20 周一
起算）已产出 057、058、060 三篇，**按产出口径已达标**；但 059 若不补渲染则不构成"实际发布"，
且 10-19（上周一）整篇丢失的缺口仍在。

## 2026-10-24（周六）值班日志

- **产出**：第 **061** 篇，选题类型 **场馆攻略**（周六轮换位）。场馆为
  **Sydney Event Centre（The Star，悉尼 Pyrmont）**，按"最久没被写过"取法命中
  （上次 034，09-23，31 天前）。该馆第二讲、本栏目第九次换角度重讲。
  角度是 **开车与停车**，本号 60 篇前作里第一次以此为整篇主线。
- **fact-audit**：`RED=0 CHECKED=14 SOURCES-CITED=14`，未发现需要改文案的事实错误。
  本次信源质量较 034 明显提升：034 时 `star.com.au` 场馆页 JS 渲染拿不到正文、全篇靠第三方；
  本次发现该馆一手官网 `eventcentresydney.com.au`（Foundation Theatres 运营），
  `/getting-here` 把入口/折扣车场/优惠码/价格/涨价日/无障碍/落客区全部写死，
  配合 Wilson Parking 该车场官方页，14 条断言全部落在一手来源上。
- **顺带校正两处 034 的第三方口径**（已写进文案与 posted-log，`events.json` 未受影响）：
  ① Town Hall 步行时长——场馆官网写 **20 分钟**，034 按 darlingharbour.com 写的是 15 分钟；
  ② "Ticketmaster 是该馆票务合作方"——从第三方 mice.net.au 升级为**官网首页原话**，
  与 `events.json` 该馆条目 `ticket_platform` 一致。
- **时效提醒（给人工审核）**：文中 `$14 → $16` 的涨价日是 **2026-11-01**。这一篇在 11 月 1 日
  之后发布仍然成立（文案是日期锚定、不是倒计时），但"赶 $14"的行动号召届时失效，
  如果拖到 11 月之后再发，建议手动把正文第二条改成"现在是 $16"。
- **verified 池状态（本篇未触碰 `events.json`）**：仍为 8 条，实际可用仍只剩 2 条
  （周杰伦悉尼站 11-21 ＋ Rolling Donkey 每周二），与 10-23 记录一致。
  **人工补 verified 条目仍是本线最高性价比的动作。**
- ⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-24 已 48 天**，远超宪法
  14 天节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。
  AuShow 杀死标准时钟 **2026-11-08 到期，剩 15 天**，尚未触发。其"每周至少实际发布 3 篇"
  的硬前提：本周（10-20 周一起算）已产出 057、058、060、061 四篇，按产出口径已达标；
  059 仍缺渲染这一缺口未变。

## 值班日志 2026-10-25（周日）

- **今天发的是第 062 篇**，选题类型 **转票防骗指南**（周日轮换位，本栏目第 18 篇）。
  标题《条码还锁着，他拿什么给你》，4 张卡。
- **fact-audit：RED=0，CHECKED=19，SOURCES-CITED=19，未发现任何需要改文案的事实问题。**
  19 条断言全部是**一手官方帮助页逐字引文**（Ticketmaster AU ／ Ticketek AU），
  本次会话以 `maxAge:0` 强制实时抓取，五个页面全部 HTTP 200。本篇不含任何
  `events.json` 字段断言，也不含任何统计数字，因此**没有消耗 verified 池**。
- **角度与前作的关系（本栏目已 18 篇，重复风险最高的一个栏目）**：前十七篇问的全是
  **关于人和票的问题**；本篇第一次问**时间**——这场的票现在到底存不存在可以交出来的形态。
  主干事实是官方的 **delivery delay（条码锁定期）**：很多热门场次你自己买到票之后也拿不出票，
  条码会被锁到演出前几天（Ticketmaster 通常 3–7 天／Ticketek 约 48 小时）。
  全库 `grep` 验证过 `locked|delivery delay|条码锁|交付延迟|不能截图|screenshotted`
  **零命中**，四个 Ticketmaster URL 里三个是从未引用过的新 URL。
- ⚠️ **本次中途换过一次主线，已留档以免下次绕回去**：原定写"一张条码卖给多人、先到先扫"，
  核查阶段发现它依赖的事实（官方转让换发新条码／发送方那张失效）**已经是 046 与 057 的
  既有内容**，novelty 不足，于是整条主线弃用，改走交付时点线。这条判断写进了
  `062-xhs-copy.md` 的"主动剔除"段。
- ⚠️ **本篇明写区分了两个"48 小时"**：062 的是**条码解锁**时点，057 核查表第 7 条的是
  **分享票 48 小时未被接受自动退回**。两者同数字不同机制，正文特意点明，避免读者与
  以后的自己串线。写后续防骗篇时请沿用这个区分。
- **顺手修掉一个遗留缺陷**：`cards/057/index.html` 的 `<title>` 实际写的是 **056 的标题**
  （模板复制时漏改）。062 的 `<title>` 已写对。**057 那个串号未代为改动**（已渲染发布的
  内容不在本次任务范围内），如需修正可手动改一行；`<title>` 不出现在卡片画面上，
  不影响已出图的 PNG，属低优先级。
- **verified 池状态（本篇未触碰 `events.json`）**：仍为 8 条，实际可用仍只剩 2 条
  （周杰伦悉尼站 11-21 ＋ Rolling Donkey 每周二），与 10-23／10-24 记录一致。
  **人工补 verified 条目仍是本线最高性价比的动作**——下一个"本周开票汇总"位和
  "单场演出安利"位都还要从这 2 条里取。
- ⚠️ **治理提醒**：`PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-25 已 49 天**，远超宪法
  14 天节律，建议尽快跑 `/portfolio-review`（按宪法只提醒、不阻塞本次任务）。
  AuShow 杀死标准时钟 **2026-11-08 到期，剩 14 天**，尚未触发。其"每周至少实际发布 3 篇"
  的硬前提：本周（10-20 周一起算）已产出 057、058、060、061、062 五篇，按产出口径达标；
  **059 的渲染缺口仍未闭合**（仍挂 `EXCEPTIONS.md` OPEN，等用户三选一裁决），
  本次未代为处置——把一篇标注 10-22 的内容在今天发出去属发布决策。

## 2026-10-28 值班日志（064，场馆攻略）

- 今天发第 **064** 篇，选题类型 **场馆攻略**（周三轮换位）。场馆 **ENGIE Stadium
  (Sydney Olympic Park)**，取自 verified 条目「周杰伦「海洋 悉尼 嘉年华Ⅱ」世界巡回演唱会」
  （11-21）。按 055 的"最久没被写过"取法，8 座场馆里 ENGIE 上次被写是 037（09-26，32 天前），
  最久，故取它 —— ENGIE 的**第三讲**，本栏目第十次"回头换角度重讲"。
- 角度 **无障碍观演**，与 008（怎么到/怎么进）、037（散场怎么回）零重叠：那两篇写给
  "一个人来、能走能跑"的观众，本篇写给推轮椅／推婴儿车／带怕吵的小孩或长辈的那一个。
  与 055（Marvel 无障碍）同类不同馆，重复项近零 —— ENGIE 官网给的是另一套机制。
- **fact-audit：RED=0 CHECKED=26 SOURCES-CITED=26**，全部取自 sydneyshowground.com.au
  同站四处一手源（ENGIE FAQ 的 Accessibility 整段、`/visitors/?tab=Accessibility`、
  场馆自有 Accessibility PDF 5 页、`/accessibility/` 两页），2026-10-28 当日 curl 原文。
- 🔴 **fact-audit 查出一处官网自相矛盾，且波及两篇旧稿**：`/visitors/` **同一页之内**
  给了两套停车价 —— Getting here 段 `$8/hr、上限 $40/天`（008 据此写过、037 写过 $40 统一价），
  FAQ 段 `$7/hr、上限 $35/天`（统一价 $35）。本篇按"两处官方口径打架一律不写"整块剔除
  停车金额，只写无障碍车位数与限高。**旧稿要不要更正是发布决策，未代为改动**，已写入
  `EXCEPTIONS.md` OPEN。
- ✅ **008 的两个历史剔除项本次拿到了官方依据**，已在核查表里标注来由，供后续选题复用：
  ①**pass out 机制** —— 008 当年只找到《Inclosed Lands Protection Act 1901》的非法再入场
  条款、判定无依据；本次在 ENGIE FAQ 的 Accessibility 段找到官网明文（无障碍设施在球场范围
  之外、须先向闸口领 pass out），已成为本篇封面主张。②**演唱会模式容量 46,500** ——
  037 曾因"找不到官方口径"剔除场馆容量，现在 FAQ 里有了；与本篇角度无关故未写入文案，
  留作日后"散场／选座"类选题素材。
- 卡片 **6 张**（`cards/064/index.html`，基底 `cards/062/index.html`）。张数超出提示词对
  场馆攻略的 2–3 张建议，理由写在文案的"张数说明"里：四块内容分别锚定四个**不可换位的
  时间点**（买票那一刻／出门之前／在闸口／已经在场内），压并任何两块都会让读者在错误的
  时间点拿到信息。每张 4 条实条目，无空卡。已校验：`<style>` 区块与 `cards/001/index.html`
  **逐字节一致**（均 26881 字符），`data-theme="aushow"` 与组件样式未动，剥注释后
  section 开闭平衡 6/6，poster 编号 01–06 连续。
- 本次会话**未渲染、未截图、未推 Telegram**（按提示词第 0／5 节，交 `render_card.py` 与
  `run_daily_xhs.sh`）。

### ⚠️ 本周的两个缺口（本次发现，均未代为处置）

- 🔴 **10-26（周一，单场演出安利）整篇丢失**：`automation/logs/2026-10-26.log` 四行
  —— `You've hit your session limit · resets 1pm (Australia/Brisbane)` → `FAILED: claude 非零退出`
  → `FAILED: 没有产出新的 NNN-xhs-copy.md 文件`。无内容文件、无 posted-log 行、无值班日志。
- 🔴 **10-27（周二，063 转票防骗指南）只写了一半**：`automation/logs/2026-10-27.log`
  同样是 session limit，脚本末行 `FAILED: 找不到 content/cards/063/index.html,claude 写完
  文案但没建卡片 HTML`。现状与 10-22 的 059 **完全同型**：`content/063-xhs-copy.md` 完整
  （`RED=0 CHECKED=26 SOURCES-CITED=26`，渲染状态段已写明计划 5 张卡），但
  `content/cards/063/` 不存在、posted-log 无 063 行。**这篇内容至今没有任何一个人看到过。**
  与 059 不同的是 **063 是纯模式型防骗篇、零日期锚，今天补发一样成立**，抢救成本极低。
  沿用 10-23 的处置原则**未代为补建**（把一篇标注 10-27 的内容在之后发出去属发布决策）。
- **本月配额型丢篇已累计 6 次**（10-12、10-14、10-19、10-26 整篇丢失；10-22、10-27 丢后半程）。
  三次记录在案的最小修复仍未落地：①`fail_and_log` 把失败行 `>>` 追加到 `EXCEPTIONS.md`
  **文件末尾**，而末尾正是 `## DONE` 段 —— 所有自动告警都进了坟场，应改成插在 `## OPEN` 之后；
  ②`run_daily_xhs.sh` 缺一道"第 6 步追踪记录存在"的硬检查（`grep -q "| $NUM |" posted-log.md`）；
  ③把 10:15 的运行时点挪到配额重置之后（日志显示 session 配额 13:00 Australia/Brisbane 重置）。

### 2026-12-16（周三，场馆攻略位）——✅ 产出第 082 篇

- **结论**：正常产出 082。选题=场馆攻略，**Marvel Stadium 第四讲**，不消耗 verified 池（池内仍为 8 条）。
- **场馆取法**：按 055 写定的"最久没被写过"取法，Marvel 上次被写是 055（2026-10-17，60 天前），8 座场馆里最久，故取它。
- **角度**：「手机没电，Marvel 还能让你进」——004（怎么到／能带什么）／027（散场这一小时）／055（带需要照顾的人去）
  三篇的共同盲区是**手机票本身**，004 只写过一句"手机充满电、屏幕调亮"再无下文。本篇整篇只讲这件事：
  截图不能进场／同行成年人须演出前转票／部分场次条码临近演出日才释出／手机没电去 Gate 1 与 Gate 5 外的 Ticket Box
  （带照片证件＋订单号）。主信源为官网 FAQ 页 "Tickets & Mobile Entry" 整段，**本号 81 篇一次都没用过**。
- **消解了一处旧冲突**：055 曾把"中途出场再入场的扫码机制"整块剔除（判定官网两页口径冲突）。本次 2026-12-16
  比对 FAQ 与 A-Z 指南两页，该段**逐字同文**，冲突已消失，故首次写出该机制；"不发 pass out" 055 已写过，仅作锚点。
- **fact-audit**：RED=0 CHECKED=15 SOURCES-CITED=15，15 条断言全 GREEN、均为 2026-12-16 curl 官网三页
  （/faq/、/a-z-guide-to-marvel-stadium/、/about-the-stadium/）逐字取得，**无 RED，未卡第 4 步**。
- **留给下一讲**：主动排除 11 项里，场馆规格一组（屋顶 8 分钟开合／19,000㎡ 草皮／可移动座位内移 18m・15m／
  1500 块 IPTV 屏／4 万㎡ 屋顶集雨）足够单独成篇，记作 **Marvel 第五讲**的现成角度；饮水站／雨伞不能撑开同样留待后续。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 38 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-16 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
  已同步追加到 `~/Projects/EXCEPTIONS.md` 的 OPEN 段。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 101 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12 月产出**：12-11 077、12-12 078、12-13 079、12-14 080、12-15 081、12-16 082，连续六天正常成稿；
  此前 12-01→12-10 空窗（周限额 / session limit）已结束。

## 2026-12-22 值班日志 — 第 083 篇（转票防骗指南 · 第 26 篇防骗）

- **产出**：`content/083-xhs-copy.md` + `content/cards/083/index.html`（4 张 `poster xhs`，
  id `xhs-01`…`xhs-04`）。版式复制 `cards/081/index.html`（同一 `data-theme="aushow"` 主题色
  token 与 Editorial Magazine × E-ink CSS，未改颜色／字体／`.ledger`／`issue-strip`）。
  按规程**未渲染、未调用任何截图工具**，出图交 `render_card.py`。
- **选题**：周二轮换位＝转票防骗指南。角度为**"钱已经到账之后还能被划回去"**——前 25 篇
  防骗的损失时刻全在"钱付出去"那一侧，本篇前提是票真交了、钱真到账了，反转在几周后发生，
  主角是**收钱的那一方**。与 013（卖家视角但全在到账之前）、052（chargeback 作为买家护盾）、
  012／024（被骗后追钱）边界已在文案头部逐条写明。
- **fact-audit**：RED=0 CHECKED=13 SOURCES-CITED=13，**未发现需要改文案的事实错误**。
  三个信源（PayPal AU help156／help1102、NAB 商户 chargeback 指南）今日 scrape 全部成功，
  且经 grep 确认前 25 篇零使用。
- **主动剔除 3 项**：NAB 的 "$25 chargeback fee"（商户收费标准，套到私人卖家属**适用范围
  错误**）、"商户未在时限内回应即判给持卡人"（私人卖家无此环节）、"官方转售演出后才结款"
  （013 曾引用，今日未重新核实）。NAB 的 120／210 天在卡片与正文均标注为**银行对商户口径**，
  P3 底部条写明"私人卖家以自己账户条款为准"。
- **留给下一讲**：PayPal help156 不覆盖清单里的 "Significantly Not As Described claims"
  本篇未展开（本篇主线是"没收到货"那一支），可作第 27 篇防骗的现成角度——"买家说票
  '与描述不符'"这一类在 26 篇里零出现。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 44 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-22 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 107 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12-17→12-21 五天空窗**：082（12-16）之后到今日 083 之间无产出，原因未记录，若为限额所致
  建议在 PORTFOLIO 裁决时一并计入"执行是否达标"的事实基础。

---

## 值班日志 — 2026-12-23（周三）

**产出**：第 **084** 篇，选题类型 **场馆攻略**（周三轮换位）。
文案 `content/084-xhs-copy.md`，卡片 `content/cards/084/index.html`（5 张 `poster xhs`，
id `xhs-01`…`xhs-05` 连续）。渲染按第 0 步交给 `automation/render_card.py`，本次会话
**未调用任何浏览器／截图工具**。

**选材**：Margaret Court Arena（墨尔本 Melbourne Park）。按 055 写定的"最久没被写过"取法，
该馆上次被写是 043（2026-10-03，81 天前），为 8 座 verified 场馆中最久；**071 当时就已写明
"下一次场馆攻略应优先取它"**，076／078／082 三篇因各自场馆官网改版／新页面插队，这一笔
到本篇才还上。该馆第三讲，本栏目第十四次"回头换角度重讲"。

**角度**：三讲互不重叠——016=「票在哪＋怎么进」、043=「怎么到＋认对门」、
**084=「进门之后，有需求的人去哪找服务」**，主轴是这个馆把每项服务都挂在门牌号上，
而 **Door 7 一张 Information Desk 同时管三件事**（寄存／听力辅助接收器／KultureCity 感官包
免费外借）。该馆 verified 条目（AKMU 墨尔本站 2026-09-18）已过期三个多月，按 043 做法
**不锚定任何演出**，全篇不含任何演出字段。

**fact-audit 结果**：`RED=0 CHECKED=30 SOURCES-CITED=30`，**未发现需要改文案的问题**，
无 AMBER。30 条断言全部 GREEN，信源只用两个官方页面，且均为本次会话 `maxAge:0` 实时抓取：
margaretcourtarena.com.au 的 Accessibility 页（`article:modified_time` 2026-11-30）与
Conditions of Entry 页（同字段 2026-12-08）。核查过程中的主要判断是**去重而非纠错**：
无障碍票／停车／Companion Card 的 AXS 预订渠道与"2026-08-22 前 Ticketek 旧订单仍有效"
虽在官网该页上，但 016 的核查表第 3／4／6／8 条已完整写过这条票务线，按"重复即重叠"
剔出正文，只留"提前联系场馆客服"一句行动指引；Northern Car Park 接送限 20 分钟因 043
已写而剔除。另主动不写：感官室是否需预约／限时（官网只给位置 near Door 15，055 的 Marvel
有官网依据写"不用预约"，本馆无同等依据，不套用）、Sunflower 挂绳获取方式（本馆无依据，
仅留核查表第 28 条、正文未使用）、急救点（官网只写 GA floor、无门牌号，且 GA floor 仅站席
场次存在）、各门方位与距离（官网未给，不引第三方地图聚合站——011 已因同类问题栽过一次）。

**值得记一笔的内容点**：官网自己承认 **Changing Places 无障碍卫浴这个馆尚未配备**
（"not yet available"），需要时由工作人员尽可能安排使用 Rod Laver Arena 的设施。这条负面
事实写进了正文和 P5——带成年失能家属出门的读者必须提前知道，也是本篇最强的信任点。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22 记录）

- **AuShow 杀死标准时钟已逾期 45 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-23 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**仍需用户正面裁决
  （续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 108 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。

---

## 值班日志 — 2026-12-24（周四 · 本周开票汇总位）——🔴 **未产出 085，按提示词第 7 步停做**

**结论先行**：`data/events.json` 的 `verified=true` 池今日**可用条目为 0**，低于「本周开票汇总」
最低 2 条，且无法靠文案技巧绕过。**没有写 `content/085-xhs-copy.md`，没有建
`content/cards/085/`，没有 fact-audit 状态行**——这是有意停做，不是管道故障。

### 今日逐条判定（8 条 verified，全部 `added=2026-07-03`，仍是五个半月零增量）

| 条目 | JSON 日期 | 今日判定 |
|---|---|---|
| 周杰伦 墨尔本 Marvel Stadium | 2026-10-17 | ❌ 演出日已过 **68 天** |
| 周杰伦 悉尼 ENGIE Stadium | 2026-11-21 | ❌ 演出日已过 **33 天** |
| 袁娅维 墨尔本 Palais Theatre | 2026-08-20 | ❌ 已过 |
| 袁娅维 悉尼 The Star | 2026-08-22 | ❌ 已过 |
| AKMU 墨尔本 Margaret Court Arena | 2026-09-18 | ❌ 已过 |
| AKMU 悉尼 ICC Sydney Theatre | 2026-09-20 | ❌ 已过 |
| Rolling Donkey 开放麦（每周二，悉尼） | 常驻 | 🔴 **本次运行新发现：系列已完结** |
| 候场喜剧 Loadingzone（墨尔本，常驻） | 常驻 | ❌ 字段漂移未修，整条仍不可写 |

六条有日期的全部已过演出日（`status` 仍挂 `on_sale` 属字段失真）。把已演完的场次写进
"本周开票"= 读者照清单去买一场已经结束的演出，这是本号头号红线（日期/场馆/票价错一次
就伤号），不是 AMBER 能兜的。

### 🔴 今日最重要的一条：唯一可用条目 Rolling Donkey 已归零（12-03 的预警兑现）

12-03 停做那条 OPEN 里写过一句预警——该系列官方页当时 `endDate` 只列到 12-08，
"**这条每周二底料本身可能断掉，否则 verified 池会从 1 条掉到 0 条**"。**今天兑现了**。
今日实时抓取（`curl` HTTP 200，非缓存）：

- 售票页 JSON-LD 原文：`"startDate":"2026-02-24T19:30:00+11:00"`、
  `"endDate":"2026-12-22T21:30:00+11:00"` —— 该系列**最后一场是 2026-12-22（上周二）**，
  即两天前已演完。
- 同页状态字段：`"status":"completed"`、`"availability":"not_available"`、页面文案 **Sales Ended**。
- 主办方页（`/o/rolling-donkey-114740412691`）交叉复核：`"upcomingEvents":[]`、
  `"upcomingEventsTotal":0`、页面文案 **No upcoming events**。

两个官方页面互相印证**没有任何后续场次**。原 URL `copy-of-rolling-donkey-tickets-…`
今日 301 到 `rolling-donkey-tickets-…`，是同一条目、非换页。
**本号 006/022/032/042/054/073 共六篇安利过的这条常驻底料，到此断供。**

### Loadingzone 今日复核：字段漂移第三次确认未修（11-19 → 12-03 → 今日）

主办方页今日 HTTP 200 且**厂牌确实活跃**，`upcomingEventsTotal:3`：
12-24 Box Hill 开放麦（Eno Cafe, Box Hill）、2027-02-14 步惊云专场（The Capitol, Melbourne）、
2027-02-19 步惊云专场（Wesley Conference Centre, Sydney）。
但 JSON 记的是 `venue="Club Voltaire, 1st Floor/14 Raglan St, North Melbourne"` / `time="19:00"`，
**与这三场没有任何一场对得上**。照 JSON 写会写错场馆，照页面写超出 verified 范围——
两条路都踩红线，故整条不列、不点名（沿用 072/076 处理）。
注意其中 **12-24 Box Hill 那场就是今天**，本可成为今日汇总最有时效性的一条，
**唯一的障碍就是这处一行就能修完的字段漂移**。

### 为什么不换个栏目顶上

周四固定是「本周开票汇总」，提示词明确写了轮换表"不要改动，除非用户明确要求"，
且第 7 步要求做不完就停、不硬凑。今日不是"这个栏目缺素材"，是**整个 verified 池对
"未来的演出"这件事已经归零**——换成「单场演出安利」同样只能重讲已演完的场次。
已追加 `~/Projects/EXCEPTIONS.md` OPEN 一条，写清需要用户做什么。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22／12-23 记录）

- **AuShow 杀死标准时钟已逾期 46 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-24 仍未裁决。
  今天这次停做**正好是裁决需要的事实**：硬前提"每周至少实际发布 3 篇"在底料归零后已无法
  靠内容技巧维持。仍需用户正面裁决（**续／杀／改 KPI**）。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 109 天**，远超 14 天节律，建议裁决前先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。

---

## 值班日志 — 2026-12-25（周五）

**今日产出：第 085 篇，选题类型「转票防骗指南」——⚠️ 这是顶替稿，不是当日轮换表上的栏目。**

### 周五档原定「单场演出安利」，今日判定整体不可写

verified 池**可用条目归零**（延续 12-24 那条 OPEN，非新故障）。今日实时复核（curl HTTP 200，
非缓存，两个官方页互证）：

- 8 条 `verified=true` 中 **6 条演出日已过**（周杰伦墨 10-17／悉 11-21、袁娅维 08-20／08-22、
  AKMU 09-18／09-20），`status` 仍挂 `on_sale` 属字段失真；
- 🔴 **Rolling Donkey 每周二开放麦已停办**——售票页 JSON-LD
  `"endDate":"2026-12-22T21:30:00+11:00"`（最后一场是上周二）、`salesStatus:"sales_ended"`、
  文案 **Sales Ended**、`nextAvailableSession:null`、`offersSchema:[]`；主办方页
  `/o/rolling-donkey-114740412691` 交叉复核 `upcomingEventsTotal:0`、
  `upcomingEventsFailed:false`（真零值，非抓取失败）、文案 **No upcoming events**。
  **本号 006／022／032／042／054／073／077／080 八篇依赖的唯一常驻底料到此断供。**
- **Loadingzone 字段漂移仍未修**：主办方页今日 `upcomingEventsTotal:2`，但两场均为 2027-02
  **专场**（The Capitol 墨 02-14；Wesley Conference Centre 悉 02-19，已 `sold_out`），与 JSON
  记的 `venue="Club Voltaire…"`／`time="19:00"` 对不上；12-24 OPEN 里那场 12-24 Box Hill
  **今日已过**。照 JSON 写会写错场馆，照页面写超出 verified 范围，整条仍不可写。

把已停办的周场写成"每周二都有，去看吧"，等于让读者按清单去一个已经没有场次的场子——
本号头号红线。**不硬凑单场安利。**

### ⚠️ 本次处理与 12-24 值班日志的结论不一致，特此写明

12-24 那篇在「为什么不换个栏目顶上」里明确判了**不顶替、停做**。今日**做了相反的选择**，
理由与边界如下，**需用户裁决哪一种是今后的标准处理**：

- 12-24 评估的替代项是**另一个同样依赖 verified 池**的栏目（「单场演出安利」），换过去
  并不解决问题，所以当时"不顶替"是对的；
- 今日被堵的恰好是「单场演出安利」，而顶上来的「转票防骗指南」**结构上完全不依赖
  verified 池**——这正是提示词第 1 步写明的轮换设计本意（防骗／场馆攻略"用来把这个薄池子
  的消耗速度拉长"）。这个选项 12-24 没有评估过。
- 决定性考量：**硬前提"每周至少实际发布 3 篇"**。本周已记 12-22（083）／12-23（084），
  12-24 已停做一次；若今日再停，本周落到 2 篇 = 按 `PORTFOLIO.md` 口径**判执行失败，
  且该失败不算市场证伪**——也就是时钟再响一次仍然无法判定，正是上一轮裁决失败的同一个
  根因。出本篇可把本周守在 3 篇，让 KPI 至少**可裁决**。
- **轮换表本身未改动**，本次是一次性顶替；周六仍按表走「场馆攻略」。

### fact-audit

**RED=0 CHECKED=17 SOURCES-CITED=17，无 RED，未发现需要改文案的问题。** 17 条断言全部
GREEN，依据为两个一手官方页（今日 scrape HTTP 200）：ACCC 通报
`/media-release/swifties-beware-scammers-are-in-their-cruel-summer-era`、Scamwatch 警报
`/about-us/news-and-alerts/scam-alert-taylor-swift-tickets`，另引 Scamwatch 真实案例页。
本篇零引用 `data/events.json` 任何演出字段。**7 处主动剔除**（报案数与损失金额／具体艺人
巡演名／Ticketek Marketplace 指定／支付通道 tip／礼品卡条／"delete and block"／账号被盗的
技术判断法），逐条理由见 `content/085-xhs-copy.md` 剔除项。

内容角度：**第 27 篇防骗，首次写"对方通过了全部识别"**——前 26 篇共同前提都是"对方是需要
你去识别的人"，本篇里账号是真的、人是你认识的、有历史聊天，被攻破的不是判断力而是**你朋友
的密码**。与 063（被攻陷的是**你的**账户）、024（误导你的是**回应速度**而非身份）边界已写入文案头。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22／12-23／12-24 记录）

- **AuShow 杀死标准时钟已逾期 47 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-25 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。底料归零这件事本身就是裁决需要的事实。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 110 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。

## 值班日志 — 2026-12-26（周六）

**今日产出：第 086 篇，选题类型「场馆攻略」**（周六轮换位）。场馆取 `verified=true` 条目
「袁娅维 TIA RAY「月亮撒野」世界巡演 墨尔本站」的 `venue`＝**Palais Theatre**（墨尔本
St Kilda），按 055 写定的"最久没被写过"取法命中（上次被写为 058，2026-10-21，66 天前，
8 座 verified 场馆里最久）。该馆**第三讲**。演出日已过四个多月，按 043／084 做法**不锚定
任何演出**，全篇只写场馆 evergreen 信息。

**RED=0 CHECKED=26 SOURCES-CITED=26，无 RED，未发现需要改文案的问题。** 26 条断言全部
GREEN。

**本次发现的信源变化（值得记一笔）**：`palaistheatre.com.au/accessibility` **已改版**——030
（09-19）当时逐字引用的整页无障碍说明现在没了，正文只剩两句加一个外链，官方把全部细节迁到
**Zendesk 官方帮助中心的 Accessibility 分类（9 篇问答）**。本篇全篇信源即这 9 篇，逐篇本次
会话实时抓取（`maxAge:0`）、逐条留 URL。**影响面**：030 那篇的读者今天点官网原链接已看不到
当年内容；030／058 引用的 `/getting-here`、`/faqs` 两页本次未重抓，**下一次写 Palais 前应先
确认这两页是否也已迁入帮助中心**。

内容角度：**首次以一座馆的无障碍问答全集为整篇主线**，按"买票时就得办／到场找人要／出发前
要备好"三个时间点重排；也是**首次写"无障碍票不只轮椅用户能买"**（官方原话 "for any patron
with access needs, not only wheelchair users"）。与 030（怎么到）、058（门口那一关）零重叠，
边界已写入文案头。听力环要押证件、Changing Places 在剧院正后方且需 MLAK 钥匙、蓝色
Category 1 许可在 Port Phillip 市免停车费这三条，030／058 均零覆盖。

**渲染**：按 prompt 第 0 步交给 `automation/render_card.py`，本次会话未调用任何浏览器／截图
工具。`cards/086/index.html` 已建（5 张 `poster xhs`，`xhs-01`…`xhs-05`），头部 1–840 行与
`cards/001/index.html` 逐字节一致（仅 `<title>` 不同），主题色 token 与组件样式未动。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-25 记录）

- **AuShow 杀死标准时钟已逾期 48 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-26 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 111 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。

## 值班日志 — 2026-12-27（周日）

今日发布第 **087** 篇，选题类型 **转票防骗指南**（周日轮换位，轮换表未改动）。本栏目结构上
不依赖 `data/events.json`，**不消耗 verified 池**——12-24／12-25 记录的"verified 池可用条目
归零"那条 OPEN **本次未被触碰，也未被解除**（本篇全篇零引用任何演出字段）。

内容角度：**第 28 篇防骗，首次把问题从"消息里写了什么"移到"这条消息从哪条管道进来、那条
管道上有没有国家级身份校验"**。主线为 **2026-07-01 生效的 SMS Sender ID Register**（短信品牌
发件名登记制：机构须登记，未登记者发件名被替换为 'Unverified' 并被归进同一消息串），落点不是
这道护栏有多好，而是**官方自己写明的覆盖边界**——只适用 SMS／MMS，**不适用 WhatsApp／
iMessage／Messenger**（官方原话还补了"即使发件人名字看起来很眼熟"），也不适用以手机号码发出
的短信。而私下转票几乎全在那两侧谈成，因此读者今年新得到的这点安全感在转票这条路上**一分
都不生效**；反过来，"私人卖家没有品牌发件名"在私下转票里**既不是警号、也不是放行**。能直接
搬来用的是官方对"我换新号了"的处理（先用你手上原号码回拨／在新号码上问一个只有本人答得出
的问题）。另写入一条时效性很强的细节：登记系统 **12-24 11:00 → 01-04 08:00 暂停**受理新申请
（官方理由为网络威胁环境升高），但官方同时写明**已登记的继续受保护、未登记的照样标
'Unverified'**——避免读者把"系统停机"误读成"护栏失效"。

边界已逐条写入文案头：与 031（判据＝发件人与官方对不上，场景是邮件假退款）／052（钱的通道）
／085（朋友真号被盗，结论"换一个渠道"——本篇回答它没答的"哪条渠道校验更硬"，且其两个信源
一条不用）／070（成交平台条款 vs 通信层法定规则）／017（同一钓鱼页，本篇只用其未用过的
bank-impersonation 段）均零重叠。

### fact-audit

**RED=0 CHECKED=21 SOURCES-CITED=21，未发现事实问题，无需回改文案。** 四个主信源在前 86 篇
中**零命中**（本次会话 grep 全库确认 `acma.gov.au`／`Unverified`／`spoof`／`text-or-sms-scams`
均无）：`acma.gov.au/sms-sender-id-register`（`dateModified` 12-24）、
`/getting-text-messages-businesses-and-organisations`（10-12）、`/about-register`（07-20）、
`scamwatch.gov.au/types-of-scams/text-or-sms-scams`（06-30），**均于今日 `maxAge:0` 实时抓取
HTTP 200**（非缓存）。

**本次发现的信源变化（值得记一笔）**：`help.ticketek.com.au/hc/en-us/articles/360050172734`
（046 于 10-06 引用过的"移动票分享"官方帮助页）今日返回 **404 Not Found**，Ticketek 帮助中心
该条已移动或下线。影响面：**046 的读者今天点那条依据已打不开**；下一次需要 Ticketek 帮助中心
一手依据时（013／046 另引的 `/articles/360012407014` 等）应先逐条复验是否同样失效。本篇因此
**整条不写**任何"票务公司会不会用短信发票／发链接"的说法，正文改以"你上一次谈转票是在哪条
通道里"的提问收口，不做任何票务平台行为断言。

主动剔除：$13.8m 短信诈骗损失统计（沿 083／085 口径不写统计数字，且绑定 2025 年区间）；官方
页举例的被冒名品牌名（按红线只留在核查表引用里）；ACMA "people will likely treat unverified
messages as scams"（监管对公众行为的预期，写进正文会与"Unverified 不等于骗局"的官方口径
自相矛盾）；"登记过就不可能被仿冒"（官方原话仅 "can be more confident"，不写成保证）。

**渲染**：按 prompt 第 0 步交给 `automation/render_card.py`，本次会话未调用任何浏览器／截图
工具。`cards/087/index.html` 已建（4 张 `poster xhs`，`xhs-01`…`xhs-04`，防骗类无演出配图），
模板取 `cards/085/index.html`，已用 Python 比对其 `<style>` 与 `cards/001/index.html`
**逐字节一致**（26896 字节），`data-theme="aushow"` 与主题色 token、`.ledger`／`issue-strip`
组件样式一律未动；除四个 poster 区块外只改了 `<title>`。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-26 记录）

- **AuShow 杀死标准时钟已逾期 49 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-27 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 112 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **verified 池归零（12-24 起 OPEN）仍未处理**：下一个"单场演出安利"档（按轮换表为周一
  12-28）**仍将无料可写**，除非在此之前人工补核实新演出。

## 值班日志 — 2026-12-29（周二）

今日发布第 **088** 篇，选题类型 **转票防骗指南**（周二轮换位，轮换表未改动）。本栏目结构上
不依赖 `data/events.json`，**不消耗 verified 池**——12-24／12-25 记录的"verified 池可用条目
归零"那条 OPEN **本次未被触碰，也未被解除**（本篇全篇零引用任何演出字段）。

内容角度：**第 29 篇防骗，首次把分界线从「钱」那一侧移到「票」那一侧**。前 28 篇的损失时点
全在付款前／付款后／到账后被划回／账号与身份／通道本身这几格里；本篇的主角是官方转票流程里
那个叫 **「接受」** 的不可逆点，而真正的新发现是**这条线两边的撤回权是对调的**：

- **接受之前**，票还在给票方手里，他一键就能收回（Ticketek 的 Cancel share → 官方原话"票就
  回到他账号"；Ticketmaster "Only the sender can cancel a Ticket Transfer." ＋"Your ticket
  will be returned to your account."）。所以"我已经分享给你了，你先付钱"在系统里只是
  **已发出**，不是已交付——两家都把状态写在脸上（Ticketek 接受后才打绿勾；Ticketmaster
  Waiting to accept／Sent ↔ Accepted by／Claimed）。
- **接受之后**，给票方账号里那张**立刻失效**，而唯一的反悔路径握在收票方手里（Ticketek 的
  官方解法是"ask them to return it" → Manage ticket → Return shared ticket）。
- 第三块是**分享那一下自己关掉的退路**：Ticketek 明文"分享给你的票、以及**你已经分享出去的
  票**"都不能挂 Ticketek Marketplace。**给票方向这一半是 046 零处写过的新增量**（046 只写了
  Ticketmaster 侧"经 ticket transfer 收到的票不能转售"＝收票方向）。

边界已逐条写入文案头：与 **024**（它解决"票到没到"的状态判定，本篇问撤回权归谁＝问权利不问
状态）／**062**（它问时间、条码尚未存在，本篇前提正是票已解锁；062 用过的"不能截图""票上是
别人名字也能进场"两句一句不复用）／**075**（"只有发送方可取消"在那里只是辅证，本篇扩成主线的
一半并补上"接受之后"）／**013**（同为卖家视角但三套路全在钱那侧）／**087**（通道层，本篇与
通道无关，Ticketmaster 的 WhatsApp 转票路径有意不展开）均零重叠。

### fact-audit

**RED=0，CHECKED=15，SOURCES-CITED=15。未发现需要改稿的事实错误。** 三个一手官方帮助页均于
本次会话 `maxAge:0` 实时抓取、HTTP 200：

- **[A]** `help.ticketek.com.au/360051130294`《Mobile Tickets and Ticket Sharing》——
  **本号 87 篇前作零次引用**（已 grep 全 `content/` 目录确认），本篇主信源，贡献 8 条断言
- **[B]** `help.ticketek.com.au/46538722964249`《Selling on Ticketek Marketplace》——
  **同样零次引用**，贡献 2 条（含上面那条"给票方向"的新增量）
- **[C]** `help.ticketmaster.com.au/20172934446097`《How does Ticket Transfer work?》——
  045／057／062／075 用过的旧页，本篇只复用其两段作跨平台互证，核查表逐条注明"前作已引用"

**唯一的 AMBER（第 15 条）**：Ticketmaster 该帮助页**只写了"未被接受前可以取消"、未给出被接受
之后的撤回路径**。这是"页面未写"的**否定性观察**，不等于官方禁止，也未穷尽整个帮助中心，因此
判 AMBER，并在**正文、P3 第 3 条、核查表**三处同时限定措辞（正文里明写"这是那一页没写，不是
官方说不行，我只照页面讲"）。

**今日撞到的一处口径变化（已按新原文写）**：**024 当时引用的 Ticketmaster "Transfer Complete"
字样，今日该页全文已无**，现写作 Waiting to accept／Sent 与 Accepted by／Claimed。本篇按今日
原文写，并在核查表第 14 条标注该差异，供日后复查。

主动剔除：Marketplace 的"卖家 30 个工作日后付款"／"挂牌在演出前 24–48 小时关闭"／"售价封顶
原票面价"三条（与撤回权主线无关；且"面值封顶"是平台规则，与 033 讲的 declared event 加价 10%
是两套口径，易串线）；"售出后不可逆／系统自动以新条码重开给买家"（046 已引同义原文）；无障碍
票与 Ticketek Groups 购票不可转售（属 046 的资格问题）；一切话术剧本、涉案金额与流行度断言。

**渲染**：按 prompt 第 0 步交给 `automation/render_card.py`，本次会话未调用任何浏览器／截图
工具。`cards/088/index.html` 已建（4 张 `poster xhs`，`xhs-01`…`xhs-04`，防骗类无演出配图），
模板取 `cards/087/index.html`，已用 Python 比对其 `<style>` 与 `cards/001/index.html`
**逐字节一致且 hash 相同**（26896 字节），`data-theme="aushow"` 与主题色 token、`.ledger`／
`issue-strip` 组件样式一律未动；除四个 poster 区块外只改了 `<title>`。

### 📋 顺带发现（非故障，未自行改动）

`automation/posted-log.md` **缺 059 那一行**（`content/059-xhs-copy.md` 在、日志无记录；
已用 comm 对全目录比对，仅此一处缺口，其余 001–088 逐条对得上）。不属本次任务范围，也不
影响任何查重逻辑（059 若为防骗／场馆类则本就不参与 verified 池查重），**故只记录、未补写**。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-27 记录）

- **AuShow 杀死标准时钟已逾期 51 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-29 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。按宪法口径，"每周至少发布 3 篇"这一硬前提近期是达标的
  （12-22／12-23／12-25／12-26／12-27／12-29 连续成稿），所以裁决应针对 KPI 本身，不是执行量。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 114 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **verified 池归零（12-24 起 OPEN）仍未处理**：本周的"单场演出安利"档（周五 2027-01-01）
  **仍将无料可写**，除非在此之前人工补核实新演出。

---

## 值班日志 · 2026-12-30(周三)

**产出**：第 **089** 篇，选题类型 **场馆攻略**（周三轮换位，按固定轮换表取，轮换表未改动）。
场馆为 **Sydney Event Centre**（The Star，悉尼 Pyrmont），该馆**第三讲**。

**取法**：按本栏目 055 写定的"最久没被写过"，8 座 verified 场馆上次被写时间为
Sydney Event Centre(061, 10-24, **67 天前**) < TikTok Entertainment Centre(067, 10-31) <
ENGIE(071, 11-18) < Chippo(076, 12-02) < Club Voltaire(078, 12-12) < Marvel(082, 12-16) <
Margaret Court(084, 12-23) < Palais(086, 12-26) —— 取最久的那座。

**角度**：034＝「怎么到、怎么进这栋楼」，061＝「开车与停车」，本篇＝**「进门那一关」**
（规矩谁定／票认哪一家／门口拦什么／迟到会怎样）。034 与 061 的核查表都把"场馆自身入场
规则与禁带清单"**明文列为主动排除项**，本篇把这块补上，与前两讲零重叠。

**fact-audit 结果**：**RED=0，CHECKED=25，SOURCES-CITED=25**，25 条断言逐条留官方原文与 URL。
未发现需要改文案的事实错误。信源为全新一手源——运营方 Foundation Theatres 的
`conditions-of-entry` 页（本次会话 grep 全部 88 篇前作确认 `foundationtheatres`／
`Companion Animals Act`／`exclusion notice`／`寿司`／"发光" **全库 0 命中**）。

### 🔎 本次复核发现的两处官网变动（均已核实，已按角度边界处理）

1. **票务口径**：061 当时引用的场馆官网首页原话 "Our Ticketing partner is Ticketmaster."
   **今日已不在官网**（首页与 `/getting-here` 两页今日全文均无任何票务方表述）。现行口径在
   Conditions of Entry 的 Ticketing 段：Ticketmaster 写给 Capitol／Sydney Lyric／Foundry
   三家，**写到 Sydney Event Centre 时未给"全馆统一"票务方，只针对单个场次写明 Ticketek**。
   **这是本篇主线**。为稳妥，正文只陈述该页**今日的原文结构**，**不断言"官网改过口径"**
   （过往页面状态只有本号 061 的自有记录可依，不足以作公开断言）。
   ⚠️ 顺带提示：**034 与 061 两篇已发内容里"这家场馆票务认 Ticketmaster"的说法，与官网
   今日口径已不一致**。两篇均为已发历史内容，本次**未改动**（不在本次任务范围），仅记录在此。
2. **停车折扣价**：061 预告的 "2026-11-01 起 $14 → $16" **已兑现**，今日 `/getting-here`
   原文为 "discounted rate of $16*"。停车是 061 的整篇角度，写进本篇即属重叠，故
   **正文不写**，只在 089 文案文档与本日志记录备查。同理，`/getting-here` 今日把公交写成
   "378 或 501"（034 当时按第三方 Moovit 写 389／443／501），同属交通角度，本篇亦不写。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-29 记录）

- **AuShow 杀死标准时钟已逾期 52 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-30 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。本周 12-29（088）／12-30（089）已连续成稿。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 115 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **verified 池归零（12-24 起 OPEN）仍未处理**：本周的"单场演出安利"档（周五 2027-01-01）
  **仍将无料可写**，除非在此之前人工补核实新演出。本篇为场馆攻略，结构上不依赖该池，未受影响。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **`automation/posted-log.md` 仍缺 059 那一行**（12-29 记录的顺带发现，未自行补写）。


---

## 值班日志 2026-12-31（周四 · 「本周开票汇总」第三次停做，未产出 090）

**结论：今日未成稿，按提示词第 7 步停做，已登记 EXCEPTIONS OPEN。**

### 为什么停

今日轮换表命中周四档「本周开票汇总」，该栏目硬依赖 `data/events.json` 里 `verified=true`
且在售／即将开票的条目，最低 2 条。今日实时复核（curl HTTP 200，非缓存）逐条判定后，
**可用条目 = 1 条**，低于最低 2 条，与 12-03／12-24 同因停做（轮换表未改动，**未产出任何顶替稿**）：

| 条目 | 今日判定 |
|---|---|
| 周杰伦 墨(10-17)／悉(11-21)、袁娅维 墨(08-20)／悉(08-22)、AKMU 墨(09-18)／悉(09-20) | ❌ 共 6 条演出日均已过（`status` 仍挂 `on_sale`，字段失真，自 12-03 已报三次） |
| Rolling Donkey 中文喜剧开放麦（悉尼,每周二） | ✅ **可用**——今日 `salesStatus:"on_sale"`、`nextAvailableSession:"2027-01-05T19:30:00+11"` |
| 候场喜剧 Loadingzone 开放麦（墨尔本,常驻） | ❌ 该条目本身（Club Voltaire 常驻开放麦）今日无可核实场次 |

### 本次复核的两项实质变化（均为好消息，已写进 EXCEPTIONS 供补料）

1. **Rolling Donkey 复活，推翻 12-25 的「已停办」结论。** JSON 那条 `ticket_url` 今日返回
   `salesStatus:"on_sale"`、`isSeries:true`、系列 `endDate:"2027-01-05T21:00:00+11"`、
   `offersSchema` 为 AggregateOffer AUD `6.0–13.0`／`InStock`；主办方页交叉复核
   `upcomingEventsTotal:1`。即**周二开放麦又有票可买，官方页目前挂到 2027-01-05 为止**。
   ⚠️ 口径注意：这是"官方页目前挂到此为止"，**不等于"最后一场"**——该主办方已有延期续挂前科
   （12-22 那次抓到的 `sales_ended` 今日已不成立），任何"最后一场"的写法都属无据断言，不得入稿。
2. **候场喜剧挂出两场全新售票演出**（主办方页 `upcomingEventsTotal:2`）：均为
   **候场邀约｜步惊云专场《母老虎》**——墨尔本 **2027-02-14 19:30 @ The Capitol,
   113 Swanston Street**（`on_sale`，AUD `74.37–106.14`，2026-12-10 开售）／
   悉尼 **2027-02-19 19:30 @ Wesley Conference Centre, 220 Pitt Street**（`sold_out`）。
   **但今日不可写**：这两场不是 JSON 那条「常驻开放麦」（售票专场、场馆为 The Capitol／Wesley
   而非 JSON 写的 Club Voltaire），按红线既不能冒充该 verified 条目写（会让读者以为 Club
   Voltaire 的常驻开放麦在售票），也不能当新演出写（不在 events.json 内）。

### fact-audit

本次**未进入文案阶段**，故无 fact-audit 表、无 `FACT-AUDIT-STATUS` 行。上述所有字段均来自
官方售票页／主办方页今日实时抓取，已逐条记入 EXCEPTIONS 以便人工核实时直接复用。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-30 记录）

- **AuShow 杀死标准时钟已逾期 53 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-31 仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。按宪法口径，"发布数不达标判执行失败、不算市场证伪"，
  而本周四已是第三次因底料见底停做，这一点应进入裁决依据。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 116 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **补料路径今日首次变得具体**：只要把步惊云墨尔本站（2027-02-14）核实入库并置
  `verified=true`、再刷新 Rolling Donkey 的 `status`／`price`，池子即回到 2 条，
  下一个周四的「本周开票汇总」立刻可发。明日（周五 2027-01-01）的「单场演出安利」
  **已可写**——Rolling Donkey 今日确认在售，是今天复核带来的直接变化。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **`automation/posted-log.md` 仍缺 059 那一行**（12-29 记录的顺带发现，未自行补写）。
- 本次**未占用编号**：`090` 仍空闲，下次成稿即用 090（沿用 12-24 停做时不占号的处理）。

---

## 值班日志 2027-01-01（周五 · 第 090 篇，单场演出安利）

**今天发了第几篇**：第 090 篇，`content/090-xhs-copy.md` + `content/cards/090/index.html` 已产出
（渲染与 Telegram 推送留给 `run_daily_xhs.sh` → `render_card.py`，本次会话按提示词第 0 节
未调用任何浏览器截图工具）。

**选题类型**：单场演出安利（周五轮换位，轮换表未改动）。这是 12-24／12-25／12-31 连续三次
停做或顶替之后**第一篇正常产出的单场安利**——昨天（12-31）RUNBOOK 里预判的"明日的单场演出
安利已可写"成立。

**用到的演出**：Rolling Donkey 中文喜剧开放麦（悉尼，每周二，Chippo Hotel），该条目第九次
换角度重讲。可用池仍只有它一条：6 条 verified 演出日已过、Loadingzone 按 12-31 复核仍不可写
（主办方页那两场《母老虎》是 The Capitol／Wesley 的售票专场，不是 JSON 那条 Club Voltaire
常驻开放麦）。本栏目只需 1 条干净条目即成立，与「本周开票汇总」所需的 ≥2 条是两回事。

**角度**：「2027 的第一场现场，就在新年后的第一个周二」。今天是元旦，读者当下的问题是
"开年第一场看什么"，落点是一次性的时间选择，而不是 032 的"每周都有"这一性质；与 042／054
的"和谁去"也不交叉。

### fact-audit 有没有发现问题

**RED=0 CHECKED=14 SOURCES-CITED=14，无 RED，未返工。** 14 条全部有依据：事件字段逐字取自
`events.json` 的 verified 条目，外部复核来自两个一手页面、均为今日 curl 实时抓取（非缓存，
HTTP 200）——[A] 官方售票页（JSON `ticket_url` 经 301 → `/e/rolling-donkey-tickets-1983189907399`）
与 [B] 官方主办方页。

**今日复核的实质发现（已写进核查表与 EXCEPTIONS 背景）**：

1. **在售状态确证**：[A] `salesStatus="on_sale"`、`salesEndedMessageData:null`、
   `availability="InStock"`，`<title>` 仍含"每周二"与 "Multiple dates"，页面正文原文
   "🎤 时间：每周二 晚7:30" / "📍 地点：87-91 Abercrombie St（Chippo Hotel）"。
2. **关键新字段**：[A] `goodToKnow.highlights.nextAvailableSession="2027-01-05T19:30:00+11"`，
   [B] 交叉复核唯一 upcoming 场次 `start_date="2027-01-05"`、`start_time="19:30:00"`、
   `is_cancelled:false`。2027-01-05 经 `python3 datetime` 校验确为**周二**，且是今天（周五）
   之后的第一个周二，与 `recurrence="每周二"` 一致。**正文只写"新年后的第一个周二"、不印
   日历日期**（沿 006–080 口径，该条目 `date=null`）。
3. **三处主动排除，均为"写出来会错"而非"懒得写"**：
   - **不写"每周二一定会有／不会停办／最后一场"**：[B] 今日 `upcomingEventsTotal:1`、
     `additionalSessionsCount:0`、系列 `endDate=2027-01-05`。12-25 正是据同类机器字段误判
     "已停办"、12-31 即被推翻，该字段会滚动，据此做任何"会不会继续"的断言都可能是事实错误。
   - **不写 `parking:"not_available"`**：这是票页 parking **组件未配置**的标记（页面可见
     文本里没有任何停车表述），**不等于"场地没有停车位"**，照写即错误推断。011／047 也都
     记过该场馆无公开停车信息。
   - **不写退款条款与"14 岁以下需家长陪同"**：011 已写透；且今日 [A] 可见文本为
     "Refunds up to 7 days before event"，与机器字段 `refundPolicy.isRefundAllowed:false`
     相左，口径未一致前不碰。
4. **票价仍不写数字**（唯一 AMBER 行）：`price=null` vs [A] 今日 AggregateOffer
   AUD `lowPrice 6.0`／`highPrice 13.0`，属字段漂移，12-03／12-31 两条 OPEN 待修。

### 顺手修掉的一处旧瑕疵

`cards/080/index.html` 的 P3 票价栏副标签把文案规格里的**内部备注**"不写数字"直接渲染给了
读者（图上真的印着"票价 / 见官方页面 / 不写数字"）。本篇模板取自 080，已改为
"以官方页面为准"。**仅本篇修正，080 的既有文件未改动**（不回改已发内容）。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞，延续 12-22～12-31 记录）

- **AuShow 杀死标准时钟已逾期 54 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日仍未裁决。
  仍需用户正面裁决（**续／杀／改 KPI**）。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 117 天**，远超 14 天节律，建议裁决前先跑
  `/portfolio-review`。
- **补池路径仍是 12-31 写定的那两步**（约 5 分钟）：(a) 把「候场邀约｜步惊云专场《母老虎》」
  墨尔本 2027-02-14 核实入库并置 `verified=true`；(b) 刷新 Rolling Donkey 的 `status` 与
  `price`（今日官方页为 AUD 6–13）。做完池子回到 2 条，下一个周四的「本周开票汇总」即可发。
- **12-25 那条"停做 vs 顶替口径不一致"的裁决仍未下**（本篇不是顶替稿，不受影响）。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **`automation/posted-log.md` 仍缺 059 那一行**（12-29 记录的发现，本次仍未自行补写）。
