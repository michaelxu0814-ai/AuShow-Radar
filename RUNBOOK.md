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

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- `PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-28 已 52 天**，远超 14 天节律，
  建议尽快跑 `/portfolio-review`。
- AuShow 杀死标准时钟 **2026-11-08 到期，剩 11 天**，尚未触发。其硬前提"每周至少**实际
  发布** 3 篇"：本周（10-26 周一起算）**实际可发布的只有今天这 1 篇** —— 10-26 整篇丢失、
  063 无图不构成"实际发布"。剩下 10-29（本周开票汇总）／10-30（单场安利）／10-31（场馆攻略）
  ／11-01（防骗）四个位，**全部正常跑完才够 3 篇**；补发 063 可直接把本周垫到 2 篇。
  宪法明文"发布数不达标则判为执行失败，不算市场证伪，不得据此续命"。
- **verified 池状态（本篇未触碰 `events.json`）**：仍 8 条，实际可用仍只有 2 条
  （周杰伦悉尼站 11-21 ＋ Rolling Donkey 每周二），与 10-23→10-25 记录一致。
  人工补 verified 条目仍是本线最高性价比的动作。

## 值班日志 2026-10-29（周四，本周开票汇总位）

- **产出 065「一场还拿不到票，一场已不能退」**（本周开票汇总，本栏目第 11 篇）。
  文案 `content/065-xhs-copy.md`、卡片 `content/cards/065/index.html`（3 张，基底
  `cards/053/index.html` —— 059 的 HTML 从未建成）。渲染/推送按既定分工留给
  `run_daily_xhs.sh` → `render_card.py`，本次会话未调用任何截图工具。
- **fact-audit：RED=0 CHECKED=35 SOURCES-CITED=35，无需改稿即清零。**
  唯一一条降级为 AMBER 的是 #27（"11-03 那场的可退窗口已于 10-27 关闭"）—— Eventbrite 只给了
  "Refunds up to 7 days before event" 一句，未定义截止时点/时区，故按字面推导、文案已加
  "以 Eventbrite 页面为准"，不作绝对断言。
- **两条过程中发现并自行修正的问题（记录在案）**：
  ① 核查表起草时把 `verified=true` 写成 9 条，程序化枚举后确认是 **8 条**（160 条总量，5 条
  演出日已过，Loadingzone 挂 OPEN，实际可用 2 条），已改正核查表 #31/#32 与 posted-log 同一处；
  ② 渲染状态段原写"同步复制 `assets/`"，实查 `content/cards/` 下**任何一期都没有 assets 目录**
  —— `assets/magazine-bg-webgl.js` 自 001 起一直 404、`mag-bg` canvas 留空，053 的 3 张 PNG
  就是在这个状态下渲染出来的，属已验证既有状态，已改写该段、本期不动。
- **选题角度（第 11 种切分，不再切 JSON 字段）**：池子只剩 2 条、字段维度上周（059）已切到
  `date`/`recurrence` 对立面为止，本篇改切**两个官方页面今天各自印着的一句时间规则**：
  Ticketmaster 官方巡演页 "Tickets will become available in your account 2 weeks prior to the
  event date."（→ 悉尼站的票 11-07 才进账号，距今 9 天）＋ Eventbrite 售票页 Refund Policy
  "Refunds up to 7 days before event"（→ 下一场 11-03 往前 7 天 = 10-27，前天）。
  这两句话经 grep 确认**此前 64 篇一次都没用过**，凑成"票还没到任何人手上／退款窗口已经关上"
  这组相反状态，并把防诈口径接上（今天有人发"票的截图"，官方时间线本身对不上）。
- 📌 **留给"场馆攻略"位的素材（本篇按红线主动没写）**：Sydney Showground 官方场次页今日
  **确实**印着 `6:00pm – Gates open` / `8:30pm - Final Entry` / `10:30pm – Event finishes`，
  以及入场年龄限制、禁带物品（不许非官方灯牌／自拍杆／大于 A3 的灯牌海报）、Hidden
  Disabilities Sunflower 安静室、停车须前一晚 23:59 前预订等。来源是**场馆官方一手页**、可核实，
  但账号红线把"检票时间/入场须知"列为不可自行添加项、且"本周开票汇总"前十篇一律不写，
  本篇保持同口径。**这批信息更适合放进场馆攻略位并注明"以场馆页为准"**，比再写一遍 ENGIE
  交通视野更有新意（064 刚写过无障碍，注意错开）。
  源：https://www.sydneyshowground.com.au/whats-on/jay-chou-carnival--world-tour/

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- `PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-29 已 53 天**，远超 14 天节律，
  建议尽快跑 `/portfolio-review`。
- AuShow 杀死标准时钟 **2026-11-08 到期，剩 10 天**，尚未触发。硬前提"每周至少**实际发布**
  3 篇"：本周（10-26 周一起算）**算今天这篇只有 2 篇产出**（064 + 065），其中 10-26 整篇丢失、
  063 无图不构成"实际发布"。**剩 10-30（单场安利）／10-31（场馆攻略）／11-01（防骗）三个位，
  至少再跑成 1 个才够 3 篇**；补发 063 可立刻把本周垫到 3 篇。宪法明文"发布数不达标则判为
  执行失败，不算市场证伪，不得据此续命"。
- **verified 池状态（本篇未改动 `events.json`，该文件 `updated` 字段今日为 2026-10-29，
  由 run_daily 管道维护）**：共 **8 条**（非此前日志沿用的"8 条/9 条"口径混用，今日已程序化
  核定为 8），实际可用仍只有 2 条（周杰伦悉尼站 11-21 ＋ Rolling Donkey 每周二）。
  **11-21 一演完，本栏目就只剩"每周二"一条底料**——人工补 verified 条目仍是本线最高性价比动作，
  10-17 日志里记的 Marvel Stadium 官方 Special Events 页仍是最省力的入口。

### 2026-10-30（周五）值班日志

- 今日发布**第 066 篇**，选题类型 **单场演出安利**（周五轮换位）。
- 条目：候场喜剧 Loadingzone Comedy 开放麦（墨尔本，常驻，Club Voltaire，Eventbrite）。
  按"最久没被安利过"取法选中——上次讲它是 **010（2026-08-28），距今 63 天**，是三条可用条目里
  最久的（周杰伦悉尼站 060/10-23 距 7 天；Rolling Donkey 054/10-16 距 14 天）。第二个理由：它是
  唯一 `date=null` 的条目，不会因人工审核延迟而过期。
- **fact-audit：RED=0 CHECKED=18 SOURCES-CITED=18**，但**出现 1 条 AMBER，是本月第一次**：
  `status=on_sale` 来自 JSON，而今日**三条路径都无法独立枚举当周场次**——Eventbrite organizer 页
  事件列表为 JS 渲染（curl 200 / 154KB 正文内 `startDate`、`Club Voltaire`、`开放麦` 零命中）、
  `/org/75417874333/showmore/?type=future` 今日返回 **403 CloudFront**、Club Voltaire 的 Eventbrite
  聚合页今日列出 7 场喜剧但**无中文/开放麦场次**。处置是把不确定性写进文案而不是藏起来：全篇
  **不写"现在就有场次"**，只写"常驻、场次见 Eventbrite、出发前自己看当周"，这反而正好是本篇的
  卖点。已另记一条 EXCEPTIONS OPEN 请人工复核该条目是否仍在运营。
- **顺带查到一处官方口径漂移（已整块剔除）**：`events.json` notes 写"**双语**喜剧厂牌"，但
  organizer 页今日自述已是"以喜剧内容为核心的澳洲**华语文化**厂牌"——010（08-28）当时抓到的是
  "专业双语喜剧厂牌"。两处打架 → 按本号纪律全篇只写两者交集"喜剧厂牌"，不写"双语"。
- 第 5 步按提示词第 0 节**未调用任何浏览器截图工具**；`content/cards/066/index.html` 已建（4 张卡，
  基底 `cards/001/index.html`，已 diff 确认第 1–845 行 CSS/主题色 token 与 001 逐字相同，仅
  `<title>` 不同；section 计数 8/7 与 001 基线一致）。渲染留给 `run_daily_xhs.sh`。
- **时钟与硬前提**：AuShow 杀死标准 **2026-11-08 到期，剩 9 天**。本周（10-26 周一起算）产出
  064 + 065 + **今天这篇 066 = 3 篇**，按产出口径**本周已达"每周至少 3 篇"硬前提**（注意口径：
  10-26 整篇丢失、063 无图仍不构成"实际发布"；若严格按"实际发布"计，需要这三篇都真的发出去）。
- `PORTFOLIO.md` 最后评审 **2026-09-06，今日 10-30 已 54 天**，远超 14 天节律，建议尽快跑
  `/portfolio-review`。
- **verified 池状态（本篇未改动 `events.json`）**：仍 8 条，实际可用 3 条——周杰伦悉尼站（11-21）、
  Rolling Donkey（每周二）、本条（常驻）。**本条今日已转为 AMBER 待复核**，若复核发现它已停更，
  可用池会掉到 2 条、且"单场演出安利"将只剩 11-21 一个带日期的锚。人工补 verified 条目仍是本线
  最高性价比动作。

- **2026-10-31**：第 067 篇，选题类型「场馆攻略」（周六轮换位）。场馆 TikTok Entertainment
  Centre（悉尼 Darling Harbour，ICC Sydney 剧院馆），角度「带娃观演」——18 篇场馆攻略里
  第一次写这个人群，与该馆前两篇 020（改名＋随身物品）、040（怎么去＋找对门）零重叠。
  fact-audit：19 条断言全部 GREEN，RED=0，信源为 iccsydney.com.au 官方 Event FAQs 与
  getting-here 页、tiktokentcent.com，当日抓取逐条留 URL；未发现需要改文案的问题。
  主动排除：改名日期（020 引用的那句官方原文已不在现版 FAQ 页上，不复述今天复核不到的
  数字）、座位容量（二手来源互相打架）、儿童票价/折扣、婴儿车寄存具体位置（官网明写每场
  不同）、ATM。卡片 4 张，HTML 基底取 061。渲染与 Telegram 推送交 run_daily_xhs.sh。

- **2026-11-01**：第 068 篇，选题类型「转票防骗指南」（周日轮换位）。角度「演出一改期，退款
  不退给你」——19 篇防骗里**第一次把时间轴拉到演出之后**：前 18 篇全部停在付钱那一刻前后，
  本篇问的是「票已经到手、也进得去场，可演出一改期或取消，官方系统里到底有没有你这个人」。
  主线依据是 Ticketmaster AU 购买政策 **clause 5（Ticket Forward）与 clause 6（Cancelled and
  Rescheduled Events）**，核心原话 "only the original purchaser of a forwarded ticket will be
  entitled to any available refund"，以及帮助页那句 "must refund payment to the **account
  holder** and the payment method used at the time of purchase"。
  fact-audit：**19 条断言全部 GREEN，RED=0，CHECKED=SOURCES-CITED=19，未发现需要改文案的
  问题**。4 个信源页（ticketmaster.com.au/h/purchase.html、help.ticketmaster.com.au 文章
  43006802273169、help.ticketek.com.au 文章 360044955693 与 360044428414）今日经 Firecrawl
  `maxAge:0` 实时抓取**均 HTTP 200**，引文逐字，**四个页面全部为 18 篇前作零次引用**
  （051 只用过 purchase.html 的 clause 9 与 16.4，与本篇 clause 5／6 无交集）。
- **与 031 的接续（这次最值得记的一条）**：031（2026-09-20）的核查表末尾曾**主动把「演出改期／
  延期的退款规则」整条剔除并挂起**，理由是会与它「取消自动退」的主线混淆。本篇就是回去把那条
  线补完的，并且**零次触碰 031 的 Scamwatch 钓鱼主线、假退款链接与「3–5 个工作日」**。
  → 这说明「主动剔除」栏目正在按设计发挥作用：被挂起的线日后能被准确捡回来，不用重新找角度。
- **两家规则不合并**：Ticketek 的改期页与取消页**没有**「退款只给原购票人」这句话，因此全篇
  Ticketmaster／Ticketek 分开陈述，Ticketek 侧只写其页面实际写了的（卡购取消自动退、改期须
  自行申请、邮箱过期票仍对新日期有效）。沿用 062 建立的两平台分写纪律。
- 主动剔除：Hyperwallet 退款操作流程（属原购票人自己的事，对「退款归谁」无增量）、同页的可疑
  邮件提示（属 031）、clause 12.4(a) 机票住宿连带损失（相邻但分散主线，**留给未来一篇**）、
  clause 6.2／clause 8、clause 16.3（属 007／046）、clause 9／16.4（051 已占用）、Ticketek
  Marketplace 买家保障（属 026／046）、以及「所以永远别接转票」这类一刀切结论。全篇零统计数字。
- 第 5 步按提示词第 0 节**未调用任何浏览器截图工具**；`content/cards/068/index.html` 已建
  （4 张卡，基底复制 `cards/062/index.html`，已用 Python 确认其 `<style>` 区块与
  `cards/001/index.html` **逐字节相同（均 27000 字节，== 为 True）**，`<title>` 已改为 068、
  无串号；剥掉 HTML 注释后 `poster_count` 正好 4，`<main>` 内无其它兄弟 `<section>`，
  `render_card.py` 的 `nth-of-type` 逐张截图前提成立）。渲染与 Telegram 推送交
  `run_daily_xhs.sh`。
- **P2 是本篇唯一的 4 行 ledger**（前作防骗类多为 3 行）。四行均沿用既有
  `.ledger-note{max-width:460px}` 约束、未新增内联样式；若渲染出图后发现第 4 行挤压或溢出，
  处置方式是把第 3 行「钱退到哪」的括注句移到卡片底部 `.body` 一行，而不是改 CSS。
- **时钟提醒（不阻塞，但已到期）**：AuShow 杀死标准 **2026-11-08 到期，今日 11-01 剩 7 天**。
  本周（10-26 周一起算）产出 064／065／066／067／**今天 068 = 5 篇**，按产出口径已远超
  「每周至少 3 篇」硬前提；仍需注意口径差异——若严格按「实际发布」计，要这些都真的发出去。
- `PORTFOLIO.md` 最后评审 **2026-09-06，今日 11-01 已 56 天**，远超 14 天节律，**建议尽快跑
  `/portfolio-review`**（本条自 10-30 起连续第三次出现在值班日志，仍未跑）。
- **verified 池状态（本篇未改动 `events.json`）**：本篇不消耗池子，池子状态与 067 日志一致
  （8 条、实际可用约 3 条，其中 067 复核中转 AMBER 的那条仍待人工裁决）。人工补 verified
  条目仍是本线最高性价比动作。
- **2026-11-18**：第 071 篇，选题类型「场馆攻略」（周三轮换位）。场馆 **ENGIE Stadium**，
  角度「**你查到的那页规矩，不是写给这场的**」——场馆官方 FAQ 页上 **8 个答案逐字写着
  "For concerts and special events, please contact the venue."**（热饮／外带食物／保温箱／
  周边／祈祷室／急救／育婴室／寄存），pass out 那条另写 "vary per event"，**合计 9 个问题
  对演唱会一概不作答**；可查到的答案基本是球赛模式（24,000 座）写的，而周杰伦这场是
  演唱会模式（46,500 座）。真正管这场的是场馆**为本场单开的官方活动页**，其中两条与
  FAQ 球赛版**正好相反**。写进文案的硬信息：**最后入场 8:30pm**（6:00 开闸／7:30 开演／
  10:30 结束，官方自注可能调整）、**不给 pass out**、**6 岁以下不得入场**（6 岁以上每人
  一票、无儿童票；14 岁及以下须监护人陪同）、**包 A4／标语海报 A3／非官方灯牌／自拍杆**、
  **安静空间改设 Members Stand 后方外围 concourse**（Gate A & D 内可免费领向日葵挂绳）。
  fact-audit：**26 条断言全部 GREEN，RED=0，CHECKED=SOURCES-CITED=26**。4 个信源页
  （本场活动页／FAQ 页／conditions-of-entry／What's On 列表）今日经 Firecrawl `maxAge:0`
  实时抓取**均 HTTP 200**，引文逐字；演出日期／场馆／开演时间同时与 `events.json`
  `verified=true` 条目逐字比对一致（19:30 ＝ 官方 "7:30pm – Event starts"，两源不打架）。
- **轮换偏离（有意，已留欠账）**：按 055 的「最久没被写过」取法轮到 **Margaret Court
  Arena**（043, 10-03, 46 天前），本篇取了排倒数第二的 ENGIE（064, 10-28, 21 天前）。
  理由：**周杰伦悉尼站就在 3 天后（11-21 周六），是 8 条 verified 里唯一演出日仍在未来
  的一场**；11-21 一过整个池子全成 evergreen，**这是最后一次能发"三天后那场"的场馆攻略**。
  → **下次场馆攻略优先取 Margaret Court Arena。**
- **补上了 060／065 两次主动挂起的入场时间**：那两篇查到同样这几行却主动剔除，理由记为
  "入场须知类、JSON 无字段"——在**安利／汇总**选题下是对的（纪律＝只用 JSON 字段）；但
  **场馆攻略**的纪律是"官方页上可核实的客观信息即可写"（008 据此写过包限 A4／cashless／
  旗帜尺寸并通过核查）。红线禁的是"**编**"，不是禁"官方页逐字查到的"。被挂起的线再一次
  被准确捡回（上一次是 068 捡回 031 的改期退款线）。
- 🔴 **核查发现 064 的建议对 11-21 这场已失效**：064 写"安静室在 Grand Parade、出去之前
  先拿 pass out"（依据 FAQ，球赛模式），而本场活动页写的是安静空间在 **Members Stand
  后方外围 concourse** 且 **"Pass outs are not permitted"**。按 064 去领 pass out 的读者
  **这场会被卡在门外**。已记 EXCEPTIONS，由用户裁决是否给 064 追注。
- 第 5 步按提示词第 0 节**未调用任何浏览器截图工具**；`content/cards/071/index.html` 已建
  （4 张卡，基底复制 `cards/001/index.html`，已用 Python 确认 `<style>` 区块与 001
  **逐字节相同（均 26888 字节，== 为 True）**，`data-theme="aushow"` 保留，`<title>` 已改
  为 071、无串号；剥掉注释后 `<main>` 内正好 4 个 `<section>`、id 为 xhs-01…xhs-04 连续，
  `render_card.py` 的 `nth-of-type` 前提成立）。P2 新增的时间轴行复用既有
  `.tk-field-lbl`／`.tk-field-val`，**未新增任何 CSS 规则**。渲染与推送交 `run_daily_xhs.sh`。
- 🔴 **值班发现（本次最重要的不是内容，是管道）**：
  ① **11-05 → 11-16 连续 12 天自动化全失败**，每日日志均为
     `Failed to authenticate: OAuth session expired and could not be refreshed`，
     **12 天零产出**，直接冲击宪法"每周至少实际发布 3 篇"的硬前提。
  ② **070 是孤儿件**：11-17 写出了完整且已过审的文案（RED=0 CHECKED=20），但撞 session
     limit 未建卡片 HTML，`content/cards/070/` 不存在、**从未渲染推送**。因脚本只渲染
     "本次运行新增的文件"，**今天这次运行不会捡起它**，需人工补建后手动渲染。
  ③ posted-log 原先缺 063／069／070 三行，本次已补登。
- **时钟提醒（已逾期）**：AuShow 杀死标准 **2026-11-08 到期，今日 11-18 已逾期 10 天**，
  尚未裁决。叠加①的 12 天空窗，"发布数不达标即判执行失败"这一条需要用户正面裁决。
- `PORTFOLIO.md` 最后评审 **2026-09-06，已 73 天**，远超 14 天节律，**强烈建议先跑
  `/portfolio-review` 再决定本线去留**。
- **verified 池状态（本篇未改动 `events.json`）**：仍 8 条，**11-21 之后将无任何演出日在
  未来的条目**——人工补 verified 条目已从"最高性价比动作"升级为**本线继续运转的前提**。

### 2026-11-19（第 072 篇，本周开票汇总）

- **本篇**：072「还有两天，票该在你账号里」，周四轮换位 = 本周开票汇总。清单 2 场（周杰伦
  悉尼站 11-21、Rolling Donkey 每周二），**连续第三期只有 2 场、连续第三期单城（全悉尼）**。
  文案 `content/072-xhs-copy.md`，卡片 `content/cards/072/index.html`（3 张，基底
  `cards/065/index.html`，渲染器实测可见 3 个 poster）。**卡片 HTML 本次已建成**——这是
  059／063／070 三次翻车的那一步，本次没有再漏。
- **fact-audit**：`RED=0 CHECKED=38 SOURCES-CITED=38`，RED 清零。3 条 AMBER，均为"按官方原文
  字面推导"而非平台明示结论，文案已就地加限定语：
  ① 已购票者现在账号里应能看到票（官方只承诺"演出前两周起可取得"，未承诺个别账号状态，文案
     紧接"万一账号里是空的，这两天正是该去官方渠道问清楚的时候"）；
  ② 11-24 那场退款线 11-17 已过（官方未定义截止时点/时区，文案写"按字面"+"以页面为准"）；
  ③ Rolling Donkey 票价口径（见下）。
- 🔴 **fact-audit 当场抓到两处 `data/events.json` 字段漂移（今日新发现，已记 EXCEPTIONS）**：
  ① **Rolling Donkey `price=null` 已失真**：065（10-29）复核时 Eventbrite 页确实无票价字样，
     **今日该页已显示 "From A$6"**。若照 065 的"官方不标价"复制粘贴，今天就是一条明确的错话
     ——这正是栏目口径必须每期重新复核一手源、不能沿用上期结论的实例。本篇处理为两头取交集：
     不写数字（JSON 无此字段，红线禁止自行添字段）、也不再写"官方不标价"，只写"票价以官方页面
     为准"。**需用户更新 JSON 该字段**。
  ② **候场喜剧 Loadingzone 的旧 OPEN 表述已过期**：挂了两个多月的"无法在主办方页核实到当前
     场次"**今日已不成立**（页面 HTTP 200，列有 Eno Cafe / Library at The Dock / SOAZ 22 /
     Fringe Common Rooms 等多场在售）。真实问题是**字段漂移**——JSON 记 `venue="Club
     Voltaire…"` / `time="19:00"`，今日无一场落在这两个字段上。照 JSON 写会写错场馆和时间，
     照页面写会超出 `verified` 字段范围，两头违红线，故整条不列且不点名。**这条是汇总栏目
     连续三期只有 2 场、连续三期单城的直接原因——修好它墨尔本才回得到清单上。**
- **verified 池状态（本篇未改动 `events.json`）**：仍 8 条。**11-21 演完之后，池子里将不再有
  任何演出日在未来的条目**，唯一仍可用的是 Rolling Donkey（每周二）这一条重复型条目。
  也就是说**下一期汇总（周四位）将只有 1 场可写，单场安利位则无新演出可用**。人工补 verified
  条目已不是"性价比最高的动作"，而是**本线下周还能不能正常出内容的前提**。
- **轮换欠账（承 11-18 条）**：071 为时效原因跳过了"最久没被写过"的 Margaret Court Arena
  （至今 47 天未写），下次场馆攻略位应优先取它。
- **时钟提醒（已逾期）**：AuShow 杀死标准 **2026-11-08 到期，今日 11-19 已逾期 11 天**，仍未
  裁决；11-05→11-16 的 12 天空窗按宪法"每周至少 3 篇，否则判执行失败、不得据此续命"口径属
  执行失败，需用户正面裁决（续／杀／改 KPI）。
- `PORTFOLIO.md` 最后评审 **2026-09-06，已 74 天**，远超 14 天节律，**建议先跑
  `/portfolio-review` 再决定本线去留**。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在，今天这次运行不会捡起它，处置二选一
  见 EXCEPTIONS 11-18 条，本次仍未代为补建（把标注 11-17 的内容在之后发出去属发布决策）。

### 2026-12-02（第 076 篇，场馆攻略）

- **本篇**：076「悉尼开放麦那栋楼，最大只站225人」，周三轮换位 = 场馆攻略。场馆 **The Chippo
  Hotel**（悉尼 Chippendale），该馆第三讲。文案 `content/076-xhs-copy.md`，卡片
  `content/cards/076/index.html`（4 张，基底 `cards/001/index.html`，head+CSS 与模板逐字节
  一致、仅换 `<title>`，`data-theme="aushow"` 与 aushow 色值 token 未动）。**卡片 HTML 本次
  已建成**——059／063／070 翻车的那一步没有再漏。
- **取法无偏离**：按 055 写定的"最久没被写过"取法，Chippo（047，10-07，56 天前）为最久，
  直接取它；下一个才是 Club Voltaire（050，10-10）。071 的轮换欠账已由 074 清掉。
- **fact-audit**：`RED=0 CHECKED=25 SOURCES-CITED=25`，RED 清零，**无 AMBER**——本篇断言全部
  落在"官网原文逐字"或"events.json 字段逐字"两类上，没有需要加限定语的推导型断言。
- **本次新发现：场馆官网整站改版**（Squarespace 站点 ID 已换），新增 FUNCTIONS 页，**首次公开
  四个空间的人数上限**（The Den 坐 80/站 225、Sports Bar 40/60、Beer Garden 30/50、
  The Nook 9/15）。这给了 011 那句"位置是真的少"第一个官方数字，也是本篇的主卡。
  营业时间也首次挂到每一页页脚（周一二 16:00 开门 / 周三至周六 12PM-12AM / 周日 12PM-10PM）。
- **主动不写的三处（都是"官方没写就不替它认"）**：① 官网未写哪个房间是楼下那间演出厅
  （FUNCTIONS 页 grep 核实无 basement／gig room 字样），故不画 "The Den = 演出厅" 这个等号；
  ② 周二打烊时间——官网写成 "4PM-12PM"，4PM 开门、中午打烊，时序不成立，正文明确提示读者
  别拿这行掐末班车；③ 交通步行时间，自 011 起一直没有官方口径。
- 🟡 **数据漂移（旧账未清，本次复核仍在）**：Rolling Donkey 的在售 Eventbrite 页今日显示
  **"From A$6"**，而 `data/events.json` 该条目 `price=null`。这正是 11-19（072）记下的同一处
  漂移，**13 天后仍未修**。本篇按红线不写票价数字。**需用户把 price 补进 JSON。**
- ⚠️ **发布节律缺口（本次发现）**：上一条值班日志是 11-19（072），其后 073／074／075 虽已
  生成（11-20／11-21／11-22）但**三篇都漏登 posted-log**，本次已一并补登；而 **11-23 → 12-01
  共 9 天没有任何内容产出**。按宪法"每周至少实际发布 3 篇"的硬前提，这段空窗属执行缺口，
  不是市场信号。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 24 天**：`PORTFOLIO.md` 第 22 行记 2026-11-08 到期，今日 12-02
  仍未裁决。叠加上面那段 9 天空窗，按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"
  的口径，**需用户正面裁决（续／杀／改 KPI）**，Claude 不代为判定。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 87 天**，远超 14 天节律，建议先跑
  `/portfolio-review` 再决定本线去留。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在，本次运行未捡起它（把标注 11-17 的
  内容在之后发出去属发布决策，不代为处置），处置二选一见 EXCEPTIONS 11-18 条。

### 2026-12-03（周四，本周开票汇总位）——🔴 **未产出，已按第7步停做**

- **结论：今天没有第 077 篇。**「本周开票汇总」要求 2–4 条 verified 演出，**今天实际可用只剩
  1 条**，低于栏目最低条数，按提示词第 7 步停做并写入例外队列，**没有硬凑**。
- **底料算术（今天 12-03 逐条判）**：`data/events.json` 仍是 8 条 `verified=true`，全部
  `added=2026-07-03`，**五个月零增量**。其中**演出日已过的有 6 条**——周杰伦墨（10-17，过 47 天）、
  周杰伦悉（11-21，**过 12 天**，072 当时还是"只剩 2 天"的主角）、袁娅维墨／悉（08-20／08-22）、
  AKMU 墨／悉（09-18／09-20）；这 6 条 `status` 仍挂 `on_sale`，属字段失真。候场喜剧
  Loadingzone 字段漂移未修、整条不可写。**只剩 Rolling Donkey 一条。**
- **为什么不降格成 1 条发**：把已演完的场次列进"本周开票"＝读者按清单去买一场已经结束的演出，
  撞的是本号头号红线（日期/场馆/票价错一次就伤号），不是 AMBER 能兜的；而 1 条的"汇总"不成立。
  10-15 那条预警写过"这已经不是文案技巧能绕的了"，**今天是它真正到期的那天**。
- **今日做了的事（复核两条底料，证据已留给用户）**：
  - **Rolling Donkey 仍在跑**：官方售票页今日 curl HTTP 200，JSON-LD 原文
    `lowPrice 6.0 / highPrice 13.0 / AUD / InStock`，`每周二 晚7:30`、`87-91 Abercrombie St
    (Chippo Hotel)`、"Multiple dates"、`eventStatus:EventScheduled` 均与 JSON 一致。
    🟡 **`price=null` 的漂移（11-19 记、12-02 复核仍在）今天第三次确认未修**，官方已明码 **A$6–13**。
    🔴 **新发现**：该页 `endDate` 为 **2026-12-08T21:00:00+11:00**，官方这期只列到**下周二 12-08**，
    再往后页面看不出有无场次——**这条底料本身可能在 12-08 后断掉，届时 verified 可用池归零。**
  - **Loadingzone 厂牌活着，坏的只是 JSON 字段**：12-05 三周年专场官方页今日 HTTP 200，JSON-LD
    `startDate 2026-12-05T19:30+11:00`、`Fringe Common Rooms, Victoria Street, Carlton VIC 3053`、
    `lowPrice 69 / highPrice 89`、`performer 吴鼎／张灏喆`。即旧 OPEN 里"页面核实不到"早已不成立，
    真实问题只是 JSON 那条锁死在 `Club Voltaire`／`19:00` 这个已不使用的场地上。
- **最省时的解已写进 EXCEPTIONS（约 5 分钟，非 20 分钟）**：`events.json` 里 12-05 那场的
  `title_zh/city/venue/date/time/price/ticket_platform/ticket_url` **已全齐且与官方页逐字对得上**
  （现 `verified:false`），人工**只需复核一处**——页面正文出现 "Sold out" 而 JSON-LD 写 `InStock`，
  两处打架，**亲眼确认还有票再打 `verified`**。改好即同时救回墨尔本、让汇总回到 2 条以上、
  并解掉挂了 81 天的旧 OPEN。
- **fact-audit**：本次**未生成文案，故无核查表、无 FACT-AUDIT-STATUS 行**。停做发生在第 2 步
  （备素材）而非第 4 步。`run_daily_xhs.sh` 会因"没有新 NNN 文件"自行写一条通用失败并推 Telegram，
  **那条的真因即本条**，请勿按管道故障排查。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 25 天**：`PORTFOLIO.md` 第 22 行记 2026-11-08 到期，今日仍无裁决。
  11 月实际成稿仅 071／072 两篇，远低于宪法"每周至少 3 篇"硬前提；按"发布数不达标则判执行失败、
  不算市场证伪、**不得据此续命**"的口径，**需用户正面裁决（续／杀／改 KPI）**，Claude 不代为判定。
  ⚠️ 今天这次停做是**底料断供**（输入侧），与上述**执行失败**（产能侧）是两件事，裁决时别混为一谈。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 88 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在，本次运行未捡起它。

### 2026-12-11（周五，单场演出安利位）——✅ 产出第 077 篇

- **结论**：今天正常产出 077。选题=单场演出安利，条目=Rolling Donkey 中文喜剧开放麦（悉尼，
  每周二），角度=「名字里藏着一道北京小吃」（官方票页标题里的中文名"驴打滚"）。
- **底料算术（今天 12-11 逐条判，与 12-03 相比没有改善）**：`data/events.json` 仍是 8 条
  `verified=true`、全部 `added=2026-07-03`（五个月零增量）。6 条演出日已过（周杰伦墨 10-17、
  周杰伦悉 11-21、袁娅维 08-20/08-22、AKMU 09-18/09-20，`status` 仍挂 on_sale 属字段失真）；
  Loadingzone 字段漂移未修、整条不可写。**唯一干净条目仍是 Rolling Donkey**，这是它第七次
  换角度重讲（此前 006/022/032/042/054/073）。未安利池仍为空，但按提示词第 2 步"池子空了
  就选最久没被安利过的重讲"不跳过，取它并换全新切口（名字）。
- **🟢 12-03 EXCEPTIONS 的"是否续期"之问有正面答案**：今日复核官方票页，JSON-LD `endDate`
  已从 12-03 记的 `2026-12-08` 滚到 `2026-12-15`，即**系列仍在续期、没有断供**。但该值属
  机器元数据、会滚动前移，全篇**不做**"最后一场/末班车"断言（073 早已确立此纪律）。
- **🟡 票价漂移仍在（第 4 次确认未修）**：官方票页仍显示 "From A$6"（JSON-LD `lowPrice 6.0 /
  highPrice 13.0 / AUD / InStock`），而 JSON `price=null`。本篇按红线全文不写票价数字，
  核查表第 13 条记 AMBER。**需用户把 price 补进 JSON。**
- **fact-audit**：RED=0 CHECKED=14 SOURCES-CITED=14（13 GREEN + 1 AMBER=票价字段漂移）。
  "驴打滚"=北京传统小吃（糯米卷裹黄豆面）、名字由来（裹黄豆面像驴打滚）经 WebSearch 当日
  核实（百度百科 + 中国烹饪协会）。无 RED，未卡第 4 步。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 33 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-11 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 96 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12-01 → 12-10 连续多日无产出**：`automation/logs/` 与 EXCEPTIONS 尾部显示 12-01 起多日
  "没有产出新的 NNN-xhs-copy.md"（周限额 / session limit 等），今天 077 是 12 月该线第一篇
  成稿，请知悉此前空窗非选题问题、非底料问题。

### 2026-12-12（周六，场馆攻略位）——✅ 产出第 078 篇

- **结论**：今天正常产出 078。选题=场馆攻略，场馆=Club Voltaire（墨尔本 North Melbourne，
  verified 条目「候场喜剧 Loadingzone Comedy 开放麦(墨尔本,常驻)」的 venue），该馆第三讲，
  角度=「进去之后场内/视野——50 座的剧场到底有多小」，用官网 HIRE 页 DIMENSIONS 的四个
  尺寸（50 座+吧台 / 房间 50㎡ / 舞台 6.5m×3m / 层高 3-4m）成稿。
- **取法**：按"最久没被写过"取 Club Voltaire（050, 2026-10-10，63 天前），8 座场馆排序
  无偏离；前两讲 023（怎么找到/怎么去）、050（散场怎么回家）均未写过场内尺寸，角度零重叠。
- **底料算术（12-12 与 12-11 相同，无改善）**：`data/events.json` 仍是 8 条 `verified=true`、
  全部 `added=2026-07-03`（五个月零增量）。6 条演出日已过、Loadingzone 字段漂移未修、
  AKMU 平台失真。本选题不消耗单场安利池、只取 venue 字段，故不受上述问题影响，可正常成稿。
- **🟢 场馆官网今日仍在线，五页口径核对**：DIMENSIONS（FLOOR 50m² / STAGE 6.5m x 3m /
  CEILING 3-4m）与 "intimate bar and 50 seat theatre space ... since 2003" 逐字取自
  hire/about 页；"没售罄的场次门口可买"取自 your-visit 页。官网演出时段页脚 "7pm–11pm"
  与 contact 页 "7pm–10.30pm" 两个版本自相矛盾，故全文不写时间（沿用 050）。
- **🟡 Loadingzone 主办方页现状**：Eventbrite 主办方页今日(12-12) Upcoming 仅步惊云两场
  （The Capitol / Wesley Conference Centre），均非 Club Voltaire 开放麦、均非 verified，
  一处不写；正文/P3 卡直说"暂没挂出在 Club Voltaire 的下一场开放麦"，不暗示有票。
- **fact-audit**：RED=0 CHECKED=12 SOURCES-CITED=12（全 GREEN，无 AMBER/RED）。无 RED，
  未卡第 4 步。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 34 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-12 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 97 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12 月产出恢复中**：12-11 产出 077、12-12 产出 078，连续两天正常成稿；此前 12-01→12-10
  空窗（周限额 / session limit）已结束。

### 2026-12-13（周日，转票防骗位）——✅ 产出第 079 篇

- **结论**：正常产出 079。选题=转票防骗指南（第 24 篇），角度=**「这张票当初是谁付的钱」**——
  前 23 篇全在问这张票本身，本篇第一次问**来路**：票是真的、条码是真的、连"原购票确认"
  都有，但骗子要么"用偷来的信用卡完成原购票"、要么"同一张票卖给好几名消费者"，官方发现即
  不通知、直接作废、不退款、持票人在入场那一刻被拒。
- **取法**：转票防骗不依赖 events.json、不消耗 verified 池，无"取法"排序；按轮换表周日
  落防骗位。角度选"来路/赃票"这一新缺口，与最近五篇（062 条码锁定期 / 068 演出之后 /
  069 不是那张 / 070 平台外交易 / 075 远程访问）零重叠，边界在文案内逐条写明。
- **底料算术**：`data/events.json` 仍为 8 条 `verified=true`（今日未复核，防骗选题不触碰
  该池，故未阻塞）。
- **🟢 两处一手信源当日 WebFetch 成功**：QTIX 官方购票指南（qtix.com.au/the-safest-way-to-buy，
  四条原文逐字取得）+ Ticketmaster AU Purchase Policy clause 9（ticketmaster.com.au/h/purchase.html，
  欺诈取消/作废句为 051 之后首次引用）。ACCC「Buying tickets to events」页当日 403（沿用历年
  政府站 403 常态），故全文**不写** chargeback/银行止付细节（该线留给 052），零 AMBER/RED。
- **红线自查**：全篇零引用单场演出字段、不点名个人/账号/二级转售平台（QTIX 点名的
  Viagogo/Ticket Merchant/eBay/Gumtree 刻意不写进文案，沿用 007 纪律）。
- **fact-audit**：RED=0 CHECKED=8 SOURCES-CITED=8（全 GREEN，无 AMBER/RED）。未卡第 4 步。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 35 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-13 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 98 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12 月产出恢复中**：12-11 产出 077、12-12 产出 078、12-13 产出 079，连续三天正常成稿；
  此前 12-01→12-10 空窗（周限额 / session limit）已结束。

### 2026-12-14（周一，单场安利位）——✅ 产出第 080 篇

- **结论**：正常产出 080。选题=单场演出安利，条目=Rolling Donkey 中文喜剧开放麦(悉尼,每周二)，
  该条目**第八次换角度重讲**。未安利池仍为空（8 条 `verified=true` 里 6 条演出日已过、
  Loadingzone 字段漂移挂 OPEN，唯一干净条目仍是 Rolling Donkey），按"最久没被安利"落到
  唯一可用条目，无跳过。
- **角度**：「怎么不错过——就认这 3 个官方入口」：①时间（每周二 19:30）②订票（Eventbrite）
  ③同名账号（主办方在 Eventbrite 上的名字直接写着"小红书/公众号/抖音"）。第③点取自 JSON
  `notes` 里唯一没被当主题用过的字段，与 032（"每周都有"的性质）零重叠。
- **fact-audit**：RED=0 CHECKED=13 SOURCES-CITED=13（12 GREEN + 1 AMBER=票价 `price=null`
  字段漂移，沿用"不写数字、只写以官方页面为准"口径）。今日(12-14) Eventbrite 票页 curl 复核
  全部字段一致，无 RED，未卡第 4 步。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 36 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-14 仍未裁决。
  按"发布数不达标则判执行失败、不算市场证伪、不得据此续命"口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 99 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12 月产出**：12-11 077、12-12 078、12-13 079、12-14 080，连续四天正常成稿；
  此前 12-01→12-10 空窗（周限额 / session limit）已结束。

### 2026-12-15（周二，转票防骗位）——✅ 产出第 081 篇

- **结论**：正常产出 081。选题=转票防骗指南，**第 25 篇防骗**。不依赖 events.json，不消耗 verified 池（池内仍为 8 条）。
- **角度**：「二手票，验不出真假」——首次问“这张票真不真，谁能替你验”（**背书维度**），前 24 篇问的全是票本身。
  主信源两个、均前 24 篇未用过：Ticketmaster 帮助页 9670365865873（“唯一知道票是真的办法，就是直接跟官方买”
  ／“这些票永远 100% 真”／“第三方买的票，我们没法帮你验”）与 9642225509009（“never charge a fee for a name
  change or to transfer event tickets”）。与 062/069/079/007/070 的边界已在文案“与 24 篇前作的差异”段写清。
- **fact-audit**：RED=0 CHECKED=4 SOURCES-CITED=4，4 条断言全 GREEN、均为 2026-12-15 WebFetch HTTP 200 逐字取得，
  无 RED，未卡第 4 步。

### ⚠️ 治理提醒（按宪法只提醒、不阻塞）

- **AuShow 杀死标准时钟已逾期 37 天**：`PORTFOLIO.md` 记 2026-11-08 到期，今日 12-15 仍未裁决。
  按“发布数不达标则判执行失败、不算市场证伪、不得据此续命”口径，**需用户正面裁决（续／杀／改 KPI）**。
- **`PORTFOLIO.md` 最后评审 2026-09-06，已 100 天**，远超 14 天节律，建议先跑 `/portfolio-review`。
- **070 孤儿件仍未处理**：`content/cards/070/` 仍不存在（文案在、HTML 未建、从未渲染推送）。
- **12 月产出**：12-11 077、12-12 078、12-13 079、12-14 080、12-15 081，连续五天正常成稿；
  此前 12-01→12-10 空窗（周限额 / session limit）已结束。
