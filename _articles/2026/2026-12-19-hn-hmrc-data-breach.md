---
layout: post
title: >-
  2017 年的漏洞，HMRC 知道了也不修：850 万条记录被偷走，三年没人收到通知 — HN 讨论摘要
date: 2026-12-19
hn_id: 50955223
categories: [articles]
excerpt: >-
  HMRC 收到第三方漏洞报告、判定风险「可接受」不修，当年被攻破，850 万人的姓名与来电时间至今没被通知。399 分、76 条评论吵的不是漏洞，是这份数据算不算敏感，以及没人认账该怎么办。
tagline: >-
  漏洞公开第九年，850 万人还不知道自己被偷了。
---

> 来源：HN 讨论主帖 [British tax agency was hacked and never told 8.5M people their data was stolen](https://news.ycombinator.com/item?id=50955223)（399 分 / 76 条评论，2026-12-18 18:20 UTC 上线），外链为 The Record 报道 [British tax agency was hacked and never told 8.5 million people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)（正文抓取成功，6636 字符）。本篇为单帖模式：同关键词（HMRC／英国税务局／数据泄露）候选池中没有第二篇 active 且未成文的同话题帖。
>
> 归档快照：主帖与评论于 2026-12-19 04:16 UTC 入库，共 76 条评论（原始 76 条，全部入库）；原文正文于 2026-12-18 21:40 UTC 抓取入库。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

英国的税务海关总署 HMRC，在一台跑 Oracle WebLogic 的服务器上留着一个 2017 年就公开了的洞。这个洞有编号：CVE-2017-10271，监管机构 ICO 后来称它「容易被利用」。2023 年 3 月，一个第三方把漏洞报告给了 HMRC。HMRC 收到了，然后评估说风险「可以接受」——理由是它本来就打算把涉事服务器迁出那个数据中心，迁完就不用修了。迁移的截止日期滑了。

那一年晚些时候，黑客利用这个洞进了 HMRC 的服务器，HMRC 全程没有察觉。ICO 的训诫写明，攻击者「多次」从系统里提取数据，并一直活动到至少 2023 年 10 月 25 日。被拿走的是 HMRC 呼叫中心的记录：姓名、地址，以及打电话找 HMRC 的日期和时间。英文标题里的 8.5M，就是 850 万人。

后续的时间线是一串慢动作。2024 年 1 月，英国国家网络安全中心 NCSC 才把这次入侵通知 HMRC，那时攻击者最后一次被记录的活动已经过去三个月。HMRC 从 2024 年 2 月才开始打补丁，一直打到 2024 年 12 月才打完；事发前它既没扫描过受影响系统的漏洞，也没做过渗透测试。ICO 的结论是这次入侵「本可以避免」，并且认定 HMRC 从英国数据保护法 2018 年生效起、直到 2024 年都处于违规状态。12 月 18 日星期五，ICO 对 HMRC 下了训诫。

真正引爆评论区的是后半段：850 万人至今没有被告知。ICO 认定 HMRC 没有义务通知——数据是姓名加地址再加来电时间，敏感度低，通知反而可能让受害者「痛苦」。但监管自己也承认，不通知意味着人们「可能无法把任何伤害正确归因」于这次泄露，而且「没有投诉并不等于没有伤害」。HMRC 的表态是「客户不需要联系我们」，没有客户账户被访问，没有证据显示纳税人有经济损失；常任次官 John-Paul Marks 说机构「完全接受」ICO 的结论。至于那 850 万人，机构明确表示现在也不会联系他们，只提醒大家警惕自称 HMRC 的意外来电、邮件和短信。

还有几件事被写进了训诫，却没有出现在道歉里。ICO 早在 2022 年 1 月就训诫过 HMRC 一次，并要求它提交整改进度报告；直到 2023 年 8 月 25 日才停止要求——离攻击开始只差一周。HMRC 拒绝透露是谁拍板不补这个漏洞，也拒绝说明剩下的遗留数据中心里是否还有已知未修的洞，只说预计在 2028 年底前关停这些遗留数据中心。攻击者还尝试过第二个未修漏洞 CVE-2020-2555，HMRC 说这次尝试失败了。

399 分、76 条评论。主帖里的技术细节十分钟就被吃完了，剩下的是一场关于「姓名加地址加来电时间到底算不算敏感数据」以及「没人肯认账该怎么办」的争论，中间还夹着两条跑题的支线。

## 讨论焦点

### 一、姓名加地址加来电时间，怎么就成了「低敏感度」

监管和机构的整套说法都建立在一个前提上：被偷的数据敏感度低。第一个反驳来自对诈骗生态更熟悉的人。

> "&quot;[C]allers’ names, addresses and the dates and times they contacted the agency&quot; do not seem like &quot;low sensitivity&quot; data.  Instead, they seem like great metadata to use for scams impersonating HMRC, or for illegal targeted advertising.  It feels a bit like HMRC are thinking about data that is valuable to them, not data that would be valuable to a scammer.<br>To judge that disclosure should not be required because it might cause &quot;distress&quot; to the victims seems both patronizing and naive.  Might someone also be distressed if someone calls them to follow up on their call at some particular time, and then turns out to have not been from HMRC at all?  Especially if they haven&#x27;t been told that a scammer might have access to that data?" — cge [c:50955782]
> （译文：「来电者的姓名、地址以及他们联系 HMRC 的日期和时间」不像是「低敏感度」数据。相反，它们看起来非常适合用来冒充 HMRC 行骗，或者用于违法的定向广告。这感觉像是 HMRC 只在考虑「对自己有价值的数据」，而不是「对骗子有价值的数据」。因为可能让受害者「痛苦」就判定无需通知，这既居高临下又天真。也许有人接到一个电话说「回访您某天的咨询」，结果发现根本不是 HMRC 打的，也会很痛苦吧？尤其是在他们没被告知骗子可能已经拿到这些数据的情况下。）

一句话的评价被反复引用。

> "“Patronizing and naive” is very much the speed of the British political class." — EA-3167 [c:50956028]
> （译文：「居高临下又天真」，这就是英国政治阶层的速度。）

也有人对「这数据根本不存在」提出了质疑。

> "I call fake news on this. There&#x27;s no way HMRC has a list of people who they talked to on the phone, because they NEVER answer the phone. Like, ever." — dboreham [c:50961228]
> （译文：这条我直接当假新闻。HMRC 不可能有「跟它通过电话的人」的名单，因为它从来、从来不接电话。一次都没有。）

而更根本的判断来自对「政府与公民」关系的读法。

> "A government that despises its citizen not caring about their privacy? Big shocker." — SSchick [c:50960291]
> （译文：一个鄙视自己公民的政府不在乎他们的隐私？真是天大的意外。）

### 二、不通知的理由，是怕受害者难过，还是怕自己被查

评论区对「不通知」这件事的反应，激烈程度超过了对漏洞本身。有人的总结像一份公告。

> "Public Service Announcement: Your data has been stolen. Yes, you. Everyone, in fact. Everyone should live their life like their data has been stolen, because it most certainly has, and most certainly on multiple occasions. There, now no one else has to tell you." — stronglikedan [c:50956096]
> （译文：公告：你的数据被偷了。是的，是你。就是所有人。事实上每个人都该像自己的数据已经被偷了一样过日子，因为它确实被偷了，而且确实被偷过很多次。好了，现在不用别人来告诉你了。）

更激烈的一条要求的是刑责，不是罚款。

> "And with that I guess we can stop pretending like &quot;having to tell you&quot; is any sort of a consequence. People responsible should instead be imprisoned and their savings and property distributed among the affected." — pessimizer [c:50956866]
> （译文：说到底，我猜我们可以不再假装「必须告诉你」还算得上什么后果了。责任人应该被关进监狱，他们的积蓄和财产分给受影响的人。）

而最扎人的一句，是有人把整个事件的时间线摆出来。

> "Someone can tell me why keeping your data on-prem causes you to fail to patch Oracle WebLogic.<br>Glacially slow announcement - 2023 breach disclosed in 2025." — philipwhiuk [c:50957001]
> （译文：有谁能告诉我，为什么把数据放在自己机房就会导致你不去打 Oracle WebLogic 的补丁？慢得冰川一样的公告——2023 年的入侵，2025 年才披露。）

（他说的年份比实际早：ICO 的训诫是 2026 年 12 月 18 日，距 NCSC 在 2024 年 1 月发现这次入侵，已经过去近三年。）

程序上的追问也在评论区里来回。有人找训诫全文，找了一圈发现入口就贴在文章页上。

> "Is the full text of the reprimand available? I only found  <a href="https:&#x2F;&#x2F;ico.org.uk&#x2F;action-weve-taken&#x2F;enforcement&#x2F;2026&#x2F;12&#x2F;hm-revenue-customs&#x2F;" rel="nofollow">https:&#x2F;&#x2F;ico.org.uk&#x2F;action-weve-taken&#x2F;enforcement&#x2F;2026&#x2F;12&#x2F;hm-...</a>" — crtasm [c:50956336]
> （译文：训诫的全文有吗？我只找到了 [ICO 执法页面链接]。）

> "My adblock rules had hidden the PDF link - thanks." — crtasm [c:50957857]
> （译文：我的广告拦截规则把 PDF 链接挡掉了——谢了。）

还有一条把责任推到了政治结构上：出问题的人之所以从不挨罚，是因为他们自己不用受这个系统。

> "Half the problem with HMRC is that the politicos don&#x27;t know how bad the experience is for the average Joe taxpayer because members of both houses of Parliament get a special phone number to call if they need to ask HMRC about their own tax affairs where they get dealt with by a dedicated department, &quot;Public Department 1&quot;.<br>So I&#x27;m not surprised nothing ever gets done at HMRC when those responsible for it have a permanent rose-tinted spectacle experience." — traceroute66 [c:50956367]
> （译文：HMRC 一半的问题在于政客们根本不知道普通纳税人的体验有多糟——两院议员要问 HMRC 自己的税务事务时，有一条专线电话，由一个叫「Public Department 1」的专属部门接待。所以当负责 HMRC 的人永远戴着玫瑰色眼镜看事情时，我对 HMRC 什么都推不动毫不意外。）

### 三、真正危险的不是一次泄露，是拼图

讨论中最有实感的一段，是评论者讲自己被泄露的经历。单条记录都不算什么，凑起来就是一份完整的信用档案。

> "Earlier this week, Eve Online accounts were hacked, and mine - dormant for 20 years - had my name and date of birth (which I may or may not have given correctly at the time, I have no way of knowing).<br>This one (I assume I’m one of those names) connects my full name with phone number.<br>Individually, none of them seem important but combined they would form a complete profile capable of taking out credit, so I just assume all my details are out there now. Collating must be trivial with AI." — teamonkey [c:50956812]
> （译文：本周早些时候 Eve Online 的账号被黑了，我那个休眠了 20 年的账号里，姓名和出生日期都泄露了（当时填得对不对，我也没法确认）。这一条（我猜我就在那份名单上）把我的全名和电话号码连在了一起。单看每一条都不算什么，但合在一起就是一份足以拿去开通贷款的完整档案，所以我干脆假定自己的所有信息都已经流出去了。用 AI 拼凑这些 surely 是小菜一碟。）

对应的现实动作是英美两地的信用冻结。

> "&gt;In America freeze credit?<br>FWIW, I froze my kids credit within a year or so of each being born. And I keep mine and my spouses frozen as well. Paranoid? Maybe, but my kids won&#x27;t stumble into adulthood to find a creditor looking for them for a car they didn&#x27;t buy." — mrngld [c:50957789]
> （译文：「在美国冻结信用？」顺便说一句，我每个孩子出生一年左右我就把他们的信用冻了，我和我配偶的也一直冻着。偏执？也许吧，但至少我的孩子不会成年后才发现有个债主在找他们要一辆他们根本没买过的车的钱。）

> "This tracks with the number of scam calls I get these days." — drcongo [c:50956535]
> （译文：这跟我这些天收到的诈骗电话数量对得上。）

于是有了更根本的判断。

> "We really need to internalize that PII is sensitive and valuable, and that data breaches have Very serious real world repercussions." — CircuitSeuss [c:50956779]
> （译文：我们真的需要把「个人身份信息是敏感且有价值的」这件事刻进脑子，以及数据泄露在现实世界里有非常严重的后果。）

而这位评论者干脆开了一张政策清单，第一条就是让数据失去价值。

> "Stop relying on PII for identity verification. Do you actually need to know who someone is, or just that they&#x27;re the same person as last time, and that other people you trust also trust them?" — CircuitSeuss [c:50957061]
> （译文：停止依赖个人身份信息做身份验证。你真的需要知道「这个人是谁」吗，还是只需要知道「他和上次是同一个人」以及「你信任的人也都信任他」？）

同一份清单的末尾，是把问责从机构挪到具体的人身上。

> "Hold individuals accountable. Jail time for executives who cause harm by neglecting consumer data security. Failing that, fines of a minimum of 20% of annual revenue." — CircuitSeuss [c:50957061]
> （译文：追究个人责任。因忽视消费者数据安全而造成伤害的高管要坐牢。做不到的话，罚款至少要占年营收的 20%。）

也有人在门口和后门之间选边。

> "The amount of security on the front door is ridiculous. I need them to physically mail me a token maybe once a year when I get locked out for no clear reason.<br>But it gives me zero confidence that there aren’t unlocked back doors and open windows all over." — Waterluvian [c:50957684]
> （译文：正门上的安全措施多到离谱，我被莫名其妙锁在门外时，他们是不是该一年给我寄一次令牌？可这完全不能让我相信周围没有没锁的后门和开着的窗户。）

### 四、罚款没用，得让人丢饭碗

「怎么办」这个问题下，分歧最大的是处罚方式。最常见的一条判断是：罚款对政府机构无效。

> "The problem with fines&#x2F;payouts in this context is that governments (especially ones doing shoddy work in the first place) may be short on cash, and simultaneously can borrow&#x2F;print&#x2F;etc infinitely to come up with the money to pay any possible fines&#x2F;payouts. At the end of the day, some actual people need to see some actual repercussions (either for the transgression itself, or for the public cost of the fine&#x2F;payout) to back up that idea that they want to avoid fines&#x2F;payouts." — jacobgkau [c:50957940]
> （译文：在这个语境里，罚款／赔偿的问题是：政府（尤其是那些本来就干得糙的）可能手头紧，同时又可以无限地借债／印钞来凑出任何罚款／赔偿的钱。归根结底，得让一些真实的人看到一些真实的后果（要么为这次过错本身，要么为罚款／赔偿的公共成本），才能支撑起「他们会避免罚款／赔偿」这个设想。）

同一条线程里的讽刺更直接。

> "It’s ok they will just be fined for gdpr violations and pay themselves" — anurodhp [c:50956953]
> （译文：没事，他们会因为 GDPR 违规被罚，然后自己把罚款交了。）

> "The concept of a GDPR fine for a Government department is quite amusing though, although it should definitely be done if only to ensure the HMRC bosses do not get their full bonuses." — tokenping [c:50956294]
> （译文：给一个政府部门开 GDPR 罚款这个概念本身挺逗的，不过该做还是得做，哪怕只是为了确保 HMRC 的高管们拿不到全额奖金。）

于是出现了各种更狠的方案。

> "We need a way to penalise government agencies for being totally inept. This sort of thing keeps happening to HMRC, and it&#x27;s not like Brits can opt out of using HMRC like they could a private business. Obviously fines won&#x27;t work, but we need something or it&#x27;ll keep getting worse." — reorder9695 [c:50957552]
> （译文：我们需要一种惩罚「政府机构烂到极点」的办法。这种事在 HMRC 身上一再发生，而英国人又不能像躲开一家私企那样选择不用 HMRC。罚款显然没用，但我们得想出点什么，不然只会越来越糟。）

> "The only thing that they&#x27;d take seriously is if you implemented a pension reduction for those responsible for major incidents. They&#x27;d respond as if the end times had arrived." — fidotron [c:50957596]
> （译文：唯一能让他们认真对待的办法，是对重大事件的责任人扣养老金。他们会像世界末日来了那样反应。）

> "The fines have to hit the people working there not the agency itself." — blaaarg123 [c:50958408]
> （译文：罚款必须打在具体干活的人身上，而不是机构本身。）

> "I get the sense modern society doesn&#x27;t like firing people. Also, shame except for political thought transgressions seems to be viewed as inappropriate as well.<br>Fire those responsible or accountable. Never let them have senior civil servant positions again. No golden parachute, no protect retirement benefits, no allowing them to use up vacation or resign or retire. Fire them." — mrngld [c:50957714]
> （译文：我感觉现代社会不喜欢开除人。另外，除了政治思想上的越界，羞辱似乎也被认为不合适。开除那些负责或有连带责任的人。别再让他们当高级文官。不给黄金降落伞，不保护退休福利，不许他们休完年假、也不许辞职或退休。开除。）

而一位在企业里待过的人，把责任往组织结构上分。

> "There&#x27;s also widespread culture of &quot;good enough&quot;. If you don&#x27;t do do it, someone else will. Who&#x27;s really at fault here? The executives who don&#x27;t know anything about security? The managers who may not know? The engineers who may struggle to find jobs if they were all upstanding?" — Joakal [c:50957822]
> （译文：还有一种普遍存在的「差不多就行」的文化。你不做，总有人会做。这里到底谁该负责？对安全一无所知的高管？可能也不清楚的经理？那些如果都较真就可能找不到工作的工程师？）

### 五、这不是一个人的事：公共部门 IT 的结构性烂账

讨论一路从「谁该被罚」滑向「这套系统为什么会烂成这样」，几位自称在英国公共部门干过 IT 的人给出了第一手材料。

> "As someone who&#x27;s done IT work on and off within different public sector orgs for the last 15 years, the people you&#x27;d typically work with seems to have changed a lot since 2020. There was a time it was basically exclusive working class Brits. It&#x27;s mostly South Asians now." — kypro [c:50956138]
> （译文：作为一个过去 15 年在各种公共部门机构里断断续续做 IT 的人，2020 年之后你通常共事的那批人变化很大。以前基本上清一色是英国工薪阶层，现在主要是南亚裔。）

> "IT salaries in the public sector are quite low with larger pension payouts. As someone that worked in the public sector as a contractor, the work is often not a lot of fun and you are constantly having to deal with antiquainted systems or just flat-out rubbish." — IslandRebel [c:50956718]
> （译文：公共部门的 IT 工资相当低，养老金给得倒不少。作为一个在公共部门做过承包商的人，那活儿往往并不好玩，你得不断跟古董系统打交道，或者干脆是一堆垃圾。）

结构性的解释则来自预算机制。

> "Those responsible are regularly fired anyway. A large part of the inefficiency of civil services is due to them being subject to immediate policy decisions by the government-du-jour. There is little value in having a sound ten year investment&#x2F;improvement plan if the majority of your funding is only allocated one year in advance, like most government budgets are." — tremon [c:50959213]
> （译文：反正责任人也会经常被换掉。文官体系低效的很大一部分原因，在于它必须服从当届政府那些说改就改的政策决定。如果你的大部分资金像多数政府预算那样只按一年提前分配，那么一份像样的十年投资／改进计划就没有什么价值。）

而在 HMRC 打过交道的人的判断更短。

> "Anyone that has worked with HMRC will not be surprised.<br>Even for other Gov departments working with them is painful." — stuaxo [c:50959049]
> （译文：在 HMRC 干过的人都不会惊讶。即便是其他政府部门，跟他们打交道也很痛苦。）

> "In the UK, incompetence typically leads to failing upwards. Nobody gets fired, they get redeployed." — sscaryterry [c:50960141]
> （译文：在英国，无能通常意味着向上失败。没人被开除，他们只是被调岗。）

这条线索最后汇进了英国机构性掩盖的老账。

> "I had little illusions about the land of institutional arrogant ignorance, with Grenfell tower, Postoffice scandal, Rotherham children, ..., but hey, most nations learn from their mistakes! Not here." — mihaaly [c:50957835]
> （译文：对于这个「机构性傲慢无知」的国度，我本来就没抱什么期望——格伦费尔塔楼、邮政系统丑闻、罗瑟勒姆儿童案件……不过 hey，多数国家都会从自己的错误里学习！这里不会。）

### 六、跑题支线：IR35、「Asian」，以及税收算不算偷

评论区有三条几乎与主线无关的支线，却占了不少篇幅。第一条是 IR35（英国的自由职业者代扣税制度）——有人发现 HMRC 自己就在大量使用 IR35 之外的承包商，这成了这条支线的笑点。

> "My experience of public sector contracting rates is that they are roughly half the private sector contracting rates." — tokenping [c:50956271]
> （译文：按我的经验，公共部门的承包费率大约只有私营部门的一半。）

> "That is nonsense. HMRC loves the outside IR-35 contractors but just doesn&#x27;t like anyone else having them ;-)." — IslandRebel [c:50956685]
> （译文：那是胡说。HMRC 巴不得有 IR35 之外的承包商，只是不喜欢别人也有 ;-)。）

第二条是「Asian」这个词在英国到底指谁，一路吵到地域差异。

> "Geographical too I think, I’m from the north west and Asian meant Pakistani since they were by far the largest constituency of non white British. In the south, more likely to mean East Asian in my experience" — jaccola [c:50958955]
> （译文：我觉得还跟地域有关。我来自西北部，在那儿「Asian」指的是巴基斯坦人，因为他们是当地非白人英国人里最大的群体。在南部，按我的经验更可能指东亚人。）

> "I am 43 and was born in England and have lived here almost my entire life. It has only recently been used to mean &quot;Indian, Pakistani, Bangladeshi, or Sri Lankan&quot; in maybe the last ten years." — IslandRebel [c:50959005]
> （译文：我 43 岁，生在英格兰，几乎一辈子都住在这儿。「Indian, Pakistani, Bangladeshi, or Sri Lankan」这个含义，大概是最近十年才被这样用的。）

第三条支线更古老：税收到底算不算偷。这条线上有人用路的比喻解释多数人规则。

> "What a strange displacement of the problem.  They didn&#x27;t steal my money to build the road I rely on every day." — poes_caves [c:50957304]
> （译文：真是奇怪的问题转移。他们并没有偷我的钱去修我每天走的路。）

> "All tax agencies do is steal so someone stealing data was unremarkable to them." — snlwl [c:50957133]
> （译文：所有税务机构干的都是偷，所以有人来偷数据对他们来说并不新鲜。）

> "It’s nice to have words to refer to things. Plunder is the classic word used (differentiates from unlawful stealing)" — jaccola [c:50958988]
> （译文：有专门的词来指这些东西挺好的。经典的说法是「掠夺」（以区别于不合法的偷窃）。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 这数据敏感度不低 | cge | 姓名加地址加来电时间，正是冒充诈骗的好素材 |
| 不通知是居高临下 | EA-3167 | 「居高临下又天真」是英国政治阶层的速度 |
| 名单都不存在 | dboreham | HMRC 从来不接电话，不可能有通话名单 |
| 政府不尊重公民隐私 | SSchick | 一个鄙视公民的政府不在乎隐私，不意外 |
| 公告式吐槽 | stronglikedan | 现在不用别人告诉你数据被偷了 |
| 要刑责不要罚款 | pessimizer | 责任人该坐牢，财产分给受害者 |
| 时间线才是重点 | philipwhiuk | 2023 年的入侵，拖到几年以后才有公告 |
| 议员不受这套系统折磨 | traceroute66 | 他们有专线电话，所以 HMRC 推不动 |
| 数据拼图才危险 | teamonkey | 单条不重要，合起来就是能开贷的完整档案 |
| 从出生就冻信用 | mrngld | 孩子一岁前就把信用冻上，偏执但有用 |
| 诈骗电话已经变多 | drcongo | 这跟我这些天收到的诈骗电话数量对得上 |
| PII 有毒 | CircuitSeuss | 个人身份信息是敏感且有价值的 |
| 换掉身份验证 | CircuitSeuss | 少依赖 PII，少做没必要的身份核验 |
| 高管要坐牢 | CircuitSeuss | 忽视数据安全的高管应该坐牢，否则罚营收 20% |
| 大门上了锁，后门没锁 | Waterluvian | 正门安全到离谱，却让人不信任后门 |
| 罚款对政府无效 | jacobgkau | 政府可以无限印钞来交罚款 |
| 罚了也是自己罚自己 | anurodhp | 他们会为 GDPR 违规被罚，然后自己交了 |
| 该扣高管奖金 | tokenping | 给政府部门开 GDPR 罚款，为的是不让他们拿全额奖金 |
| 必须有非罚款的惩罚 | reorder9695 | 英国人没法不用 HMRC，得想别的办法 |
| 扣养老金才管用 | fidotron | 责任人扣养老金，他们会像末日来临一样反应 |
| 罚款要打到人头上 | blaaarg123 | 罚机构没用，得罚具体干活的人 |
| 该开除就开除 | mrngld | 不给黄金降落伞，不许辞职，开除 |
| 「差不多就行」是文化 | Joakal | 你不做总有人做，责任在高管、经理还是工程师？ |
| 公共部门 IT 换人了 | kypro | 2020 年之后共事的人完全变了样 |
| 公共部门 IT 工资低系统烂 | IslandRebel | 工资低、养老金高，系统全是古董 |
| 预算只按一年给 | tremon | 预算一年一给，十年改进计划就没价值 |
| 跟 HMRC 打过交道 | stuaxo | 干过的人都不会惊讶 |
| 无能只会向上失败 | sscaryterry | 没人被开除，只是被调岗 |
| 英国的老账 | mihaaly | 格伦费尔、邮政丑闻、罗瑟勒姆，这里不会从错误里学 |
| IR35 压低了公共部门承包费 | tokenping | 公共部门承包费率大约只有私营一半 |
| HMRC 自己爱用 IR35 外承包 | IslandRebel | 他们巴不得有别的承包商 |
| 「Asian」是地域差异 | jaccola | 西北部指巴基斯坦人，南部指东亚人 |
| 「Asian」这含义只有十年 | IslandRebel | 43 岁，生在英格兰，一直住这儿 |
| 修路不等于偷钱 | poes_caves | 他们没偷我的钱去修我走的路 |
| 税务机构本来就在偷 | snlwl | 所以有人偷数据对他们不新鲜 |
| 掠夺才是准确的词 | jaccola | Plunder 用来区别于不合法的偷窃 |

## 总体情绪

这帖最诚实的地方，是它几乎没有人在讨论 WebLogic。漏洞编号、补丁时间线、攻击者的活动窗口——这些技术细节在几小时内就被吃完了，剩下的全是愤怒，而愤怒的落点出人意料地统一：不是「你们怎么这么蠢」，而是「你们凭什么替我决定我知道不知道」。

最扎人的共识大概是这句：被偷的不是一个抽象的「8.5M 条记录」，而是某个具体的人某天打电话问了 HMRC 一件事，于是他的姓名、地址和那天的具体时间被存进了呼叫中心系统，然后被人拿走，用来拼出他能被冒充、能被诈骗、能被开贷的完整档案。有人已经为此冻掉了自己和孩子全部的信用，有人说这些数据「对骗子比对 HMRC 更有价值」，有人干脆说：别再假装「通知你」算什么后果了。

另一条情绪线是英国式的不信任，而且是老账。有评论者把这事接到格伦费尔、邮政系统丑闻、罗瑟勒姆儿童案件上；有人指出 ICO 早在 2022 年 1 月就训诫过 HMRC 一次，直到 2023 年 8 月 25 日才停止要求整改进度报告——离攻击开始只差一周；有人替政治人物开脱说他们有专线电话、有专属部门，从来不知道普通人跟 HMRC 打交道是什么体验。还有人概括了英国的处置逻辑：无能不会换来开除，只会换来调岗。

至于追责，评论区给出的方案从「给高管开 GDPR 罚款」一路升级到「扣养老金」「坐牢」「开除且不许辞职」，中间还夹着一句很清醒的话：罚款对政府无效，因为政府能无限印钞；所以必须有人看到真实的后果，而不是账面上的数字。另一句则把责任从个人推回组织——「你不做，总有人会做」，那么到底该罚谁，是不懂安全的高管、不清楚的经理，还是那些如果较真就找不到工作的工程师？

结尾时全场的态度其实并不一致：有人已经开始打电话给银行问怎么冻信用，有人说这种事「一直都在发生，只不过这次被抓到了」，也有人干脆说自己早就假定所有信息都泄露了。但有一条是所有人都同意的：不该由纳税人自己承担代价，更不该由纳税人自己承担「知道自己被偷了」这件事带来的那份难堪。漏洞公开了九年，850 万人的名字至今没有被通知——真正需要修的补丁，从来不在服务器上。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | British tax agency was hacked and never told 8.5M people their data was stolen（主帖，399 分 / 76 条评论） | <https://news.ycombinator.com/item?id=50955223> |
| 2 | The Record 原文：British tax agency was hacked and never told 8.5 million people their data was stolen | <https://therecord.media/british-tax-agency-hacked-and-never-told-victims> |
| 3 | 英国信息专员办公室（ICO）2026 年 12 月对 HMRC 的执法训诫 | <https://ico.org.uk/action-weve-taken/enforcement/2026/12/hm-revenue-customs/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 399 分 / 76 条评论，入库 76 条；主帖与评论于 2026-12-19 04:16 UTC 入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中漏洞编号、时间线、影响人数、监管结论与机构回应等事实来自 The Record 报道原文及其引述的 ICO 训诫。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
