---
layout: post
title: >-
  自定义 emoji ÷ √人数：有人给公司文化算了个公式，评论区报出了 57,000 — HN 讨论摘要
date: 2026-12-14
hn_id: 50659640
categories: [articles]
excerpt: >-
  一篇博客提议用「自定义 Slack emoji 数量 ÷ √用户数」衡量公司文化，还给参与率划了 20% 的红线。
  评论区当场报出 378、4,500、35,000、57,000 四种真实存量，然后指出：公式能量化 emoji，量化不了文化。
tagline: >-
  不用填问卷，不用开 all-hands，数 emoji 就能验收文化。
---

> 来源：HN 讨论主帖 [Company Culture = Slack Emoji ÷ √Headcount](https://news.ycombinator.com/item?id=50659640)（590 分，301 条评论），原文是 Liam Galvin 于 2026-11-26 发在个人博客上的 [Company Culture = Slack Emoji ÷ √Headcount](https://lia.mg/posts/measuring-company-culture-with-slack-emoji/)（HN 用户 liamg）。本篇为单帖模式。
>
> 归档快照 2026-12-13 05:51 UTC，入库 136 条评论（主帖原始评论数 301 条），原文正文抓取成功（8000 字符，触顶截断，正文主体完整，其后为站点导航）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

Liam Galvin 的帖子要回答一个老问题：怎么衡量公司文化。他的办法出奇地简单——把工作区里自定义 emoji 的数量，除以用户数的平方根。C = E_custom / √U。他解释为什么要开方：emoji 是共享资源，一个 `:this-is-fine:` 能供整个工程部用好几年，所以 1 万人的公司不该有 10 倍于 10 人公司的 emoji，「那会不成比例」。作者管这个数叫「Emoji 系数」。

第二个指标是参与率。P = U_uploaders / U × 100，即上传过至少一个 emoji 的用户占比。作者说低于 20% 就「不太妙」：文化被少数几个人扛着，他们一走，emoji 还留着，但没人记得 `:fire-extinguisher-thumbsup:` 是干什么用的；高于 20%，才算有「基因池」。他顺手把传统做法数落了一遍：engagement survey、pulse check、eNPS、团建时让人形容公司像哪种动物，以及他自己当年应聘被问「你最认同哪种厨房餐具」——他选了切肉刀，然后拿到了那份工作。

原文举的例子都来自 slackmojis.com：`:a_big_lump_with_knobs:`（一根玉米棒）、`:austin_capmetro_bus_back:`（奥斯汀 2300 号公交车的后视图，画得极其精确）、`:cat-roomba-matrix-fast:`（Roomba 猫系列的「极速」）、`:cauliflower_surprise_veg_shock:`（一颗被吓到的花椰菜，还有整套花椰菜情绪）。

作者自己写了两条漏洞。其一是指标可被操纵：「一个足够有干劲的中层」可以在绩效面谈前上传 600 个公司 logo 的变体来抬分——而那个面谈的结果早在 3 月就定了；作者说这种行为应被当作「求助的呐喊」，好在参与率会立刻暴露它。其二是看变化率：`:rip:`、`:press-f:`、`:linkedin:` 突然变多通常对应一次重组，该和用户数交叉核对，因为用户数马上就要降——裁员会提升这个分数。

最后一段火力全开冲着微软 Teams：「如果你们公司用微软 Teams，那就没有对应的公式。也不需要有。如果你在用 Teams，你缺乏文化这件事大概是你所有问题里最小的一个。」作者也承认这一节存在的唯一理由是骂 Teams。

## 讨论焦点

### 一、公式本身：没人反对玩法，但有人提醒古德哈特定律

帖子本身没人说不好玩。kikoreis 是全场最清醒的一句提醒。

> "This is fun and actually well thought through, but remember Goodhart&#x27;s law comes for all advertised metrics, silly or not." — kikoreis [c:50661334]
> （译文：这既好玩又确实想得很周全，但别忘了古德哈特定律对所有公开出来的指标都成立，管它严不严肃。）

另一处质疑更具体：两个指标到底怎么合起来用，文章没写。

> "The article doesn’t explain how these two metrics are combined." — kccqzy [c:50662538]
> （译文：文章没有解释这两个指标是怎么合并使用的。）

而最实际的反驳来自「怎么数」：eclipticplane 认为存量必须按实际使用量来算。

> "Nah you have to measure them based on actual usage.<br>Someone in my Slack bulk loaded like 500 party parrot variations - basically a party version of almost every core emoji. Only 5-10 get real usage.<br>But I love this as a metric." — eclipticplane [c:50662467]
> （译文：不，你得按实际使用量来衡量。<br>我见过有人在 Slack 里一口气批量上传了大约 500 个派对派对鹦鹉的变体——基本上是把每个核心 emoji 都做成了派对版。真正有人用的只有五到十个。<br>但我还是喜欢这个指标。）

### 二、评论区报出了四家公司的真实存量

讨论最扎实的一段是现场报数，而且数量级惊人。steve_adams_86 顺手给出了查法。

> "Go to <a href="https:&#x2F;&#x2F;{org}.slack.com&#x2F;customize&#x2F;emoji" rel="nofollow">https:&#x2F;&#x2F;{org}.slack.com&#x2F;customize&#x2F;emoji</a><br>It should say exactly how many (378 in my org&#x27;s case)<br>If you&#x27;ve got a slack app with emoji:read privileges, you could cd into that directory and run:<br><pre><code>    slack api emoji.list | jq &#x27;.emoji | length&#x27;</code></pre>" — steve_adams_86 [c:50661040]
> （译文：去 https://{org}.slack.com/customize/emoji 这个页面，<br>它会直接写明有多少个（我那家公司是 378 个），<br>如果你有带 emoji:read 权限的 Slack 应用，可以进到那个目录里跑：<br>`slack api emoji.list | jq '.emoji | length'`）

另一家公司的数字大出三个数量级。

> "My day job is &gt;1,000.  Over 57,000 emoji.  There are entire alphabets in there in multiple styles including kanji.  There are plenty that are used in a passive aggressive manner." — Washuu [c:50661563]
> （译文：我这份工作的人数是 1,000 多。emoji 超过 57,000 个。里面有一整套字母表，好几种风格，还带汉字。其中相当一部分是被用来阴阳怪气的。）

第三家把 emoji 变成了性能问题。

> "35,000 here.<br>We were embedding our entire Slack emoji set in some internal web-based tools and realized we could save a real chunk of TTFB and LCP by not loading them in all contexts." — walth [c:50662406]
> （译文：我这儿是 35,000 个。<br>我们把整套 Slack emoji 嵌进了几个内部 web 工具里，后来发现不在所有场景都加载它们能省下一大块 TTFB 和 LCP。）

第四家最清醒：数字是真的，但绝大多数没人用过。

> "Ouch, 4,500+ for me (though skimming through I think a lot are from a migration during the last acquisition&#x2F;spin-off). I suspect the vast majority has never been used." — jamesfinlayson [c:50661445]
> （译文：哎，我这儿是 4,500 多（不过粗看我觉得很多是上次收购/分拆时迁移进来的）。我怀疑其中绝大部分从来没被用过。）

### 三、怎么数：一张 IT 工单，还是一行命令

整个讨论里最像体制内流程的一段，是关于「谁来给你这个数字」的。zaps 用 Globex 员工的身份提了个问题。

> "That’s great but how do I, as an employee of Globex Corporation, determine how many custom emojis our company has? Submit a ticket to IT? Yup that will go over well." — zaps [c:50660695]
> （译文：挺好，但我要是个 Globex 公司的员工，怎么知道我们公司有多少个自定义 emoji？给 IT 提工单？这肯定很受欢迎。）

答案直接变成了文化指标。

> "If you need to submit a ticket  to IT you don’t need to run the test, the culture is bad." — MeetingsBrowser [c:50661938]
> （译文：如果你连这个都得给 IT 开工单，那这测试不用做了，你们文化已经完蛋了。）

### 四、Teams：这篇文章真正的目标

作者那句「用 Teams 的公司没有文化」被全场复读。munk-a 是标准复读机。

> "This rule holds true for companies that use Teams, too.  They have no slack emojis and thus no culture." — munk-a [c:50660245]
> （译文：这条规则对用 Teams 的公司同样成立。他们没有 Slack emoji，所以也就没有文化。）

但也有人当场纠正事实：Teams 是支持自定义 emoji 的。

> "While I appreciate the blast (Teams is indeed bad), you can have custom emojis in Teams. It’s enabled as an admin setting somewhere.<br>Source: I added a custom emoji to our Teams last week." — wakamoleguy [c:50661888]
> （译文：虽然这一通骂我挺受用（Teams 确实烂），但 Teams 是可以自定义 emoji 的。某个管理员设置里就能开。<br>来源：上周我往我们公司的 Teams 里加了一个自定义 emoji。）

反驳者顺手补上了上限。

> "Contrary to the article, I think this can apply to Teams too. They support custom emoji but there is a limit of 5000 of them. So culture caps out pretty quickly." — pastel8739 [c:50662502]
> （译文：跟文章相反，我觉得这个公式对 Teams 也成立。他们支持自定义 emoji，但上限是 5000 个。所以文化很快就封顶了。）

而 jen20 把话题从工具推到了决策——这大概是全帖最清醒的一句。

> "Teams is atrocious software certainly, but the real cultural indicator is the kind of decision-making process that allows the idea of Teams to take hold in an organization in the first place.<br>I now use it as a bright red flag for places I absolutely do not want to work." — jen20 [c:50663463]
> （译文：Teams 当然是烂软件，但真正的文化指标，是那种能让「上 Teams」这个念头在组织里生根的决策流程。<br>我现在把它当成红灯，绝对不去那种地方上班。）

结论被压缩成一句判词。

> "MS Teams is where company culture goes to die" — red-iron-pine [c:50667856]
> （译文：MS Teams 是公司文化咽气的地方。）

但也有人根本不买账，反过来问一句。

> "What&#x27;s so bad about teams? Or more accurately, what&#x27;s so good about slack? I&#x27;ve had it for all jobs I&#x27;ve worked at and it frankly just.. works? You have messages, can make a group chat and good enough." — Azurealistic [c:50663308]
> （译文：Teams 到底有什么不好？或者更准确地说，Slack 到底有什么好？我干过的每一份工作都在用它，说真的它就是……能用而已？有消息、能建群聊，差不多够了。）

### 五、语境：同一个笑脸，可以是不友善

后半程讨论掉进了 emoji 语义学。第一个引爆点是「微笑表情居然算被动攻击」。

> "Which ones are passive aggressive? A Gen Alpha coworker shocked me by saying that the simple smiley face emoji was considered passive aggressive" — derwiki [c:50661926]
> （译文：哪些算被动攻击？一个 Z 世代同事震住了我，说那个普通的笑脸 emoji 被视为被动攻击。）

hirsin 把这套逻辑推到了 👍 上。

> ":thumbs-up: is also considered passive aggressive, which I can get in the context of a high emoji context, where it becomes &quot;sure, whatever&quot;, &quot;knock yourself out&quot;, &quot;great, kid&quot; by virtue of not choosing a more expressive emoji to signal agreement.<br>As with all things, context makes the meaning :shrug:" — hirsin [c:50662357]
> （译文：👍 同样被认为是被动攻击，在一个 emoji 密度很高的环境里我能理解——因为你没有选一个更有表现力的 emoji 来表示赞同，它就变成了「行吧随便你」「你请便」「干得漂亮小朋友」。<br>万物皆如此，语境决定了含义 :shrug:）

反对「无视语境」的是 tharkun__。

> "That&#x27;s a too simplistic approach to emojis. What you&#x27;re writing amounts to saying there is no context in emoji use." — tharkun__ [c:50662214]
> （译文：这种对待 emoji 的方式太简单粗暴了。你这段话等于说，emoji 的使用里没有语境这回事。）

raydev 提供了时间维度的证据。

> "I&#x27;m an elder millennial who spent the 00s on many message boards&#x2F;forums, and it&#x27;s tough to recall a time when even the ascii &quot;:)&quot; wasn&#x27;t used sarcastically or as a non-genuine smile." — raydev [c:50663445]
> （译文：我是个在 00 年代泡过无数留言板和论坛的中年千禧一代，我很难回忆起还有哪个时代，连 ASCII 的 `:)都不是被用来讽刺或者当成假笑的。）

而 nixpulvis 的经历，是这条线上最荒诞的落点。

> "Craziest feedback I&#x27;ve ever gotten from a manager is that I respond (not react) to messages too quickly." — nixpulvis [c:50662424]
> （译文：我从主管那里听过的最离谱反馈是：我回消息（不是发表情）回得太快了。）

### 六、删 emoji 的 HR：公司的死亡日

讨论里最愤怒的一段是关于禁令的。horticulturist 讲了一件他称之为「公司死亡日」的事。

> "at my job a new HR leader was hired and ordered the removal of emojis, resulting in the loss of thousands, including many very popular bufo ones. that’s the day the company died." — horticulturist [c:50662300]
> （译文：我公司新来了个 HR 负责人，上任就下令删除 emoji，结果丢了几千个，其中还包括很多很受欢迎的 bufo。那天就是公司的死亡日。）

jpgvm 遇到的是同一种事的温和版本。

> "Company I was at hired new HR leader and their first (visible to me) action was to archive #memes.<br>I have to say I lost all respect for aforementioned leader immediately." — jpgvm [c:50663421]
> （译文：我待过的那家公司新来了个 HR 负责人，他做的第一件（我能看见的）事就是归档 #memes 频道。<br>我得说，我当场就完全不尊重这位负责人了。）

### 七、也许该量的是反应，而不是存量

最后有人提出换指标：不看存量，看反应。redloon 的版本最完整。

> "It feels like you could extend this in another direction, and measure culture within a team&#x2F;org by the amount &amp; variety of emoji reactions to messages (on average).<br>The best teams I&#x27;ve been on would have incredibly high response rate % average.<br>In contrast, when I see an announcement go out to an 800 person org and all it gets is 4 generic emojis, the silence feels deafening (at least in my mind)." — redloon [c:50662397]
> （译文：我觉得这个思路可以往另一个方向延伸：用一个团队/组织里消息收到的 emoji reaction 的数量与多样性（取平均）来衡量文化。<br>我待过的最好的团队，平均回应率会高得离谱。<br>反过来，如果一条公告发到 800 人的组织里只换来 4 个千篇一律的表情，那份沉默是震耳欲聋的（至少在我心里是。）

vigilantpuma 指出 reaction 本身也不是回答。

> "This is interesting, because (and maybe I’m dating myself here) I feel like slack response emojis are a poor substitute for actual responses. When I send a message but the only response I get are reaction emojis, that also feels like deafening silence. It’s better than no response at all, but just barely.<br>Back in my day people actually used to talk to each other!" — vigilantpuma [c:50662419]
> （译文：这话题有意思，因为（也许我是在暴露年龄）我觉得 Slack 的回复表情是真实回复的很差替代品。当我发出一条消息，得到的回应只有几个表情时，那同样是一种震耳欲聋的沉默。它比完全没有回复好一点，但也只好一点点。<br>想当年大家是真会互相说话的！）

dannyboland 则把时间维度加进来。

> "I think the more interesting measure would be looking at this over time. Is your company past its cultural peak?" — dannyboland [c:50661096]
> （译文：我觉得更有意思的度量方式是看它随时间的变化。你的公司是不是已经过了文化巅峰？）

真正被拿来当证据的，其实是些 emoji 背后的故事，而不是 emoji 本身。moomin 报了自己的库存构成。

> "My last firm was deeply into the late stage. We had over twenty variants of parrot alone. Ironically, my own major contribution was an extremely boring gRPC logo. I would add it to conversations to indicate “We wouldn’t have this problem if we’d adopted gRPC but I can’t be bothered going over this again.”" — moomin [c:50660943]
> （译文：我上一家公司已经深度晚期了，光是鹦鹉就有二十多个变体。讽刺的是，我自己的主要贡献是一个无聊透顶的 gRPC logo。我会往对话里丢它，意思是「要早当初上了 gRPC 就没这问题，但我懒得再说一遍了」。）

throwaway173738 的那个 emoji，理由比公式复杂得多。

> "I added a “Lennart” emoji because we use a lot of stuff from FreeDesktop and we once got hit by a bug that would’ve been easy to fix with a feature in Systemd that he thought was unimportant. It’s a symbol of our love-hate relationship with Systemd and Avahi and similar. For the record both have made my life significantly easier." — throwaway173738 [c:50662377]
> （译文：我加了个「Lennart」emoji，因为我们用了 FreeDesktop 的东西，而且我们曾经被一个 bug 坑过，那个 bug 如果有 Systemd 的某个功能本来很好修，可他觉得那功能不重要。这个 emoji 是我们和 Systemd、Avahi 之类又爱又恨关系的象征。顺便说一句，这两个东西都让我的生活轻松了很多。）

而 locallylinear 的观察，恰好把话题从 emoji 拉回「闲聊频道」这个老指标。

> "In all seriousness, a related way I’ve observed culture differences in tech companies is in the presence, or lack thereof, of slack channels for random non work topics<br>At one company i worked there were dozens of slack channels for just talking about sports to tv shows to pets and more; and very active. To the point where I genuinely questioned how some people could be so active at risk of the perception that would leave for ability to get actual work done<br>And at my current company, sure there’s a #pets channel but probably gets one post every 6 months.<br>And if you’re curious, yes the company with less non-work slacks is the (far more) successful one." — locallylinear [c:50662624]
> （译文：认真说，我观察到的科技公司文化差异，还有一种相关的看法是看有没有那些跟工作无关的闲聊 Slack 频道<br>我待过的一家公司有几十个这种频道，从体育聊到电视剧再到宠物，而且非常活跃。活跃到我都认真怀疑过，有些人怎么能这么活跃，同时冒着被认为「影响干活」的风险。<br>而我现在这家公司倒是有个 #pets 频道，但大概六个月才发一条。<br>你要是好奇的话：对，非工作闲聊 Slack 越少的那家公司，是（成功得多得多的）那家。）

cwnyth 给这个反直觉的结论补上了因果方向。

> "It makes sense if you switch cause and effect. A more successful company probably has more people who don&#x27;t need to work as hard (or appear to work as hard) as a struggling company would." — cwnyth [c:50663112]
> （译文：把因果关系倒过来就说得通了。更成功的公司，可能有更多不需要（也不需要显得）那么拼命工作的人，而挣扎中的公司做不到这一点。）

而 robenheimer 提到的那个 cohort，其实才是这个指标想测的东西。

> "management is always complaining about the cost of Slack and threatening Teams. i don&#x27;t think they realize that there&#x27;s a cohort of devs that would find a new job if they had to use Teams." — robenheimer [c:50661318]
> （译文：管理层一直在抱怨 Slack 的成本，还扬言要换 Teams。我不认为他们意识到，有一批开发者只要被逼着用 Teams 就会去找下一份工作。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 提醒古德哈特 | kikoreis | 好玩也周全，但公开出来的指标都会变成目标 |
| 公式不完整 | kccqzy | 两个指标怎么合并使用，文章没写 |
| 得按使用量算 | eclipticplane | 有人批量灌了 500 个派对鹦鹉版本，真正有人用的只有五到十个 |
| 存量真实 | Washuu | 我这儿 1,000 人、57,000 个 emoji，还有整套汉字表 |
| 存量真实 | walth | 我这儿 35,000 个，渲染它们还拖慢内部工具的首屏 |
| 存量真实 | jamesfinlayson | 我这儿 4,500+，大多是并购迁移留下的，估计没人用过 |
| 怎么数 | steve_adams_86 | Slack 页面直接写明数量，我那家公司是 378 个 |
| 怎么数 | zaps | 我一个 Globex 员工，得给 IT 开工单才能知道 |
| 反指标 | MeetingsBrowser | 连查数量都得开工单的公司，文化已经完了 |
| 反 Teams | munk-a | 用 Teams 的公司没有 emoji，所以没有文化 |
| 事实纠正 | wakamoleguy | Teams 其实支持自定义 emoji，上周我还加了一个 |
| 反 Teams | pastel8739 | Teams 自定义 emoji 上限 5000，文化很快就封顶 |
| 选型即文化 | jen20 | 真信号是「什么样的决策流程能让 Teams 立项」 |
| 一句话判词 | red-iron-pine | MS Teams 是公司文化咽气的地方 |
| 不买账 | Azurealistic | Teams 到底有什么不好？Slack 到底有什么好？ |
| 语境依赖 | derwiki | 有同事说普通笑脸 emoji 属于被动攻击 |
| 语境依赖 | hirsin | 👍 在高 emoji 环境里等于「随便你」 |
| 语境依赖 | raydev | 我是泡过留言板那代，:) 早就是反讽 |
| 管理者荒诞 | nixpulvis | 主管说我回消息回得太快了 |
| HR 禁令 | horticulturist | 新 HR 上任就删 emoji，那天就是公司的死亡日 |
| HR 禁令 | jpgvm | 新 HR 做的第一件事是归档 #memes 频道 |
| 换指标 | redloon | 该量反应的多样度：800 人公告只换来 4 个表情，安静得震耳 |
| 换指标 | vigilantpuma | 表情回复是真实回复的很差替代品 |
| 换指标 | dannyboland | 该看时间序列，公司是不是过了文化巅峰 |
| 闲聊频道 | locallylinear | 非工作闲聊 Slack 越少的那家，反而成功得多 |
| 因果方向 | cwnyth | 更成功的公司有更多不需要那么拼命的人 |
| 人才流失 | robenheimer | 被逼用 Teams 就会走人的那批开发者是存在的 |

## 总体情绪

这场讨论最特别的地方，是它几乎全程在报数字。57,000、35,000、4,500、378、5,000 的上限、二十多个鹦鹉变体——HN 用户用最朴素的方式（打开 Slack、翻一次 API、回忆同事的聊天）把一个博客公式填成了实录。没有人反对这个公式，反对的是它的用法：能不能这么除、要不要看参与率、谁来数、什么时候算。

分歧最深的其实是两件事。一，emoji 存量能不能代表文化——答案显然是不能，但评论区还是认真讨论了为什么它至少有价值：免费、不需要任何人配合、不会像问卷那样被 HR 改写。二，同一个 emoji 到底是什么意思——👍 在一个满是 emoji 的频道里等于「随便你」，笑脸在一代年轻人眼里是伪善的 ASCII 假笑。没人真的在测文化，大家在测自己公司。

他们算出了 378、4,500、35,000、57,000，唯一没人算得出来的是这些 emoji 最后一次被人用是什么时候。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Company Culture = Slack Emoji ÷ √Headcount（主帖，590 分 / 301 条评论） | <https://news.ycombinator.com/item?id=50659640> |
| 2 | 原文：Company Culture = Slack Emoji ÷ √Headcount — Liam Galvin | <https://lia.mg/posts/measuring-company-culture-with-slack-emoji/> |
| 3 | slackmojis.com（文中举例 emoji 的来源） | <https://slackmojis.com/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 590 分 / 301 条评论，归档快照 2026-12-13 05:51 UTC，入库 136 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中「自定义 emoji 数 ÷ √用户数」与「参与率 20% 红线」两条指标、5,000 个 Teams 自定义 emoji 上限、以及 slackmojis.com 的 emoji 举例，均出自原文；57,000、35,000、4,500、378 等 emoji 存量数字、TTFB/LCP 加载耗时、非工作闲聊频道数量等，全部来自 HN 评论者的个人陈述，未经独立核实，不同公司差异极大，不构成任何文化度量或管理依据。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「大家在测自己公司」「唯一没人算得出来的是这些 emoji 最后一次被人用是什么时候」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
