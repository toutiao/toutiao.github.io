---
layout: post
title: >-
  为什么所有人都在做同一款游戏：配额到期、提示词撞车与 3.5 亿次游玩
date: 2026-12-30
hn_id: 51110905
categories: [articles]
excerpt: >-
  一篇博客逐字比对提示词，证明全世界正在做同一款游戏，起点是订阅额度到期前必须烧完。
  420 分的 HN 讨论里，争得最凶的不是游戏质量，而是 Astrocade 那 3.5 亿次游玩——留存数据一项都查不到。
tagline: >-
  铲子卖得比矿热闹：Astrocade 有 3500 万月活、3.5 亿次游玩，和 0 个留存数据。
---

> 来源：HN 讨论主帖 [Why is everyone making the same game?](https://news.ycombinator.com/item?id=51110905)（2026-12-29 22:09 UTC 上线，外链 hkattelu.com；归档时 420 分 / 277 条评论）。
>
> 归档快照：主帖与 101 条评论抓取于 2026-12-30 05:28 UTC，评论时间落在 2026-12-29 22:41 至 2026-12-30 05:20 UTC，来自 82 个不同账号。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

外链是 Himanshu 博客上的一篇长文，标题《Why is everyone making the same game?》。文章从作者自己的观察开始：这两周他在各个社交 feed 里刷到大量浏览器游戏作品，频率高到前所未有。但他认为这跟人们对电子游戏兴趣回升无关，真正的原因是 AI 订阅额度到期前必须花光——用不完的额度会清零，而浏览器游戏是最容易消耗它的地方。OpenAI 的 Tibo 宣布假期额度重置，Claude 推出 2 倍用量促销，Devin、Stanley 等公司挂出高额推荐奖金。作者补充说，当你明知 Codex 的额度每天都会重置，你就有动机每天把额度全部烧掉；而人一旦闲下来，最省事的烧法就是让模型做一个 three.js 浏览器游戏加一堆好看的画面，这种东西在社交 feed 上的互动数据又特别好看。

然后是证据部分。第一组是赛博朋克赛车：Token Gremlin 和 Ali Romman 各自做了自己的版本，两人的提示词里有连续 23 个词完全一样，作者认为这已经不只是巧合。第三组更彻底：Token Gremlin 的两条提示词与 August 的一条提示词，在去掉标签后 234 个词全部匹配，而这三条都存放在 Jason Zhu 的提示词档案里。作者的方法学也写了出来：取 AgentPlugins 的 Astra 与 Opus 两个图库在 12 月 27 日的快照，其中 43 条带提示词文本，比较全部 903 种配对（忽略大小写，按字母数字串切词），有三对共享至少 10 个连续词；其中两对来自同一个账号，真正跨账号撞车的只有上面那两辆赛车。第二组是城市游戏：asadbek 做了 Ride Around SF，garfield_007_ 做了 Fly Around SG，作者认为两人都看过 Bike Around NYC，然后各写了一个自己的版本。

接下来是「周五夜晚的配额」这一节。两个模型发布相隔十天：12 月 11 日 OpenAI 宣布 GPT-6.3 Astra 在 ChatGPT Plus、Pro、Business 上用量是 GPT-6.2 Astra 的三倍；12 月 21 日 Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，并启动假期促销，符合条件的 Claude 方案用量翻倍，持续到 1 月 3 日，部分订阅者还额外拿到一次一次性重置，必须在太平洋时间 12 月 24 日 23:59 前用完。作者说，假设现在是周五晚上，你这个周期的额度已经用掉 42%，离重置还有 11 小时——那就排一个长任务吧，做个游戏。于是有了这些实例：Endless Surf 的 README 里作者 Ritesh Pokharel 写着「claude gave everyone 2x tokens for christmas so I had to burn them all lol」；有人做了个叫 burn-my-usage 的 Claude Code 插件；High Sierra Labs 列了 18 个「用不完额度」项目，包括一个可交互多面体和一次宇宙射线模拟；英国 IT 公司 Reformed IT 用两天做了 24 款街机游戏充当圣诞降临日历，最多只消耗了一周额度的 22%，他们给这一周标价 4.57 英镑；12 月 25 日夜里的一个 Ask HN 帖，额度有一次性重置、周期重置也快到了，他排的队列里有一项是打磨一个已经完成 80% 的 3D 浏览器游戏。

标题撞车是第二组证据。Fall Line 有两个，Frostline 和 Frostline Wildrun 是两个作者各自交出的答案，Dead Signal 撞上 Dead Signal: Tokyo Crossing，Low Sun 3.0 与另一辆 Low Sun 都是夕阳下的四轮车，Dusk Patrol 的两个版本连按键表都一样（F 发射、Shift 加速、R 重启或翻滚），两个 Neon Breaker 分处两种语言，Emberdeep 撞 Emberdeep: The Last Light，两款连标题字体和副标题小字都一样，Mothlight 则撞上 Mothlight: Lantern Leap。为了解决冲突，NeonGameWall 给其中一个改名为 Longback——作者说，改名的那辆车赢了，原作者本来就发得更早，第二条只是更新。作者还统计了「no game engine」这句话：GTA 6 用了 Rockstar 13 年，有人说「我用了 ChatGPT Astra 6.3 和 58 分钟」，另一个版本写 47 分钟；而这两句「不用游戏引擎」的原话，在两个帖子和两个 README 里一字不差地重复出现。作者的判断很不留情面：任何能执行代码并渲染图形的东西都是游戏引擎，浏览器几十年来一直是游戏引擎，所以这句话只可能出自完全不懂游戏或前端的人，或者是 AI 在写这篇帖子。

文章接着问：为什么它们看起来都一模一样？康奈尔大学研究者 Sil Hamilton 与 David Mimno 的论文《Elias in the Lighthouse, Again?》用 4 个模型、5 个提示词生成了 2 万篇故事，其中 88.3% 至少包含十一个词之一，包括 Mara、Elias、lighthouse、clockmaker，超过一半的篇目有灯塔。而《Lantern Cove: The Borrowed Light》第一句是「The lighthouse has gone dark」，主角就叫 Mara。作者在 Frontier Games 12 月 13 日版本的 635 个标题上做了统计：含 rain 的 9 个、neon 8 个、ember 6 个、tide 6 个、lantern 5 个、wave 2 个、solar 0 个；ember 那一组里一半是 Emberdeep 的变体。作者据此给出自己的假设：极低质量的提示词会在大规模上造成想法的收敛。

最后是文章最长的一节，关于平台方。作者找出 30 个能让编码助手直接把浏览器游戏搬上线的站点，19 个首页主打「来玩个游戏」，6 个主打「来做个游戏」，5 个两边都有。他去数 AIGameShare 的账号：11 月 2 日到 29 日新增 57 款游戏，11 月 30 日到 12 月 27 日新增 547 款，其中 490 款增量里有 463 款来自同一个账号——Nil Ni，也就是这个站点作者的本人；别的账号从 8 个涨到 30 个，假日期间共上传 71 款。12 月 11 日 Thomas Ricouard 发了 Métro Paris，第二天 Nil Ni 发了 Paris Metro Driver，两款都能开 16 条巴黎地铁线。而 Astrocade 这边：12 月 23 日 Techbro Kombat 的发布帖拿到 2,059,104 次浏览，回复里的游戏链接 216,676 次；12 月 25 日那条引用 Sam Altman 9 月旧话再推同一款游戏的帖子只有 1,934 次浏览，链接回复 464 次；12 月 22 日关于 OceanBound 的帖子 1,349,836 次浏览，链接回复 11,997 次。Sequoia 与 Peak XV 联合领投 6,000 万美元，累计融资 1.25 亿美元；Gamesbeat 称 Astrocade 10 月有 1,000 万月活。Astrocade 12 月 9 日的融资公告给出的两个月对比是：5 月约 500 万月活、1.4 亿次游玩、人均约 28 次；10 月超过 1,500 万月活、3.5 亿次游玩、人均不足 23 又 1/3 次。作者说他花了大量时间找留存数据，一个都没找到，创始人也明确拒绝向 TechCrunch 提供留存数据。而按 AppBrain 的数字，Android 应用累计安装 700 多万、每天约 5.9 万，iOS 只有 279 条评分——即便每个安装用户每天都玩，也不到官方数字的一半。

## 讨论焦点

### 一、这些不是游戏，是能跑的玩具

最先冒出来的一层，是对这批作品本身的不信任。

> "They are not making games. They are making some vertical slices at best and toys at worst." — dude250711 [c:51111326]
> （他们做的不是游戏。最好的情况是一些垂直切片，最差的情况就是玩具。）

> "Welp, if you ask the Great Language Averaging Machine for something, I guess you get an average product in return." — afry1 [c:51111823]
> （行吧，如果你向「通用语言平均机」要点什么，我猜你拿回来的就是个平均水平的产物。）

这两句的共同点是：批评的对象不是模型能力，而是提问方式。评论者没有说「AI 做不出游戏」，而是说「问平均机会得到平均物」。sublinear 说得更尖：

> "Because LLMs are just copypasta with many extra steps and unnecessary computation involved." — sublinear [c:51111439]
> （因为 LLM 就是多了几步额外计算和不少无用功的复制粘贴。）

原文概要里那些 23 个连续词、234 个词全匹配的提示词，在这里被换成了一个更简洁的说法：模型给出的不是设计，是它训练语料里的众数。dude250711 提到的「effort to outcome ratio」（投入产出比）成了这层讨论的关键词——评论区里不断有人回到同一个疑问：这么多时间砸进去，换回来的到底是什么。

### 二、作者把因果说反了：这不是沉没成本

原文概要最核心的因果链是「额度到期前必须烧掉，所以全世界开始做游戏」。这条链子被直接质疑：

> "The author doesn&#x27;t understand the sunk cost fallacy." — rustyhancock [c:51111836]
> （作者不懂沉没成本谬误。）

rustyhancock 的理由是：沉没成本指的是你的年度订阅还没到期、即使它对你不好用你也继续留着，因为那笔钱已经花出去、收不回来了；把额度用掉换东西，跟「别把钱留在桌上」是两回事，未必是谬误，也未必有害。同一篇评论的后半段还带着一点辩护的意思：

> "The idea of using your quota because it resets is more of a not leaving money on the table endeavour. And it&#x27;s not necessarily a fallacy, or harmful or in any way toxic." — rustyhancock [c:51111836]
> （因为额度会重置而把它用掉，这更像是「别把钱留在桌上」这种心态。它未必算谬误，也未必有害，更谈不上有毒。）

另一边则是把整个现象归因到另一件事上的人：

> "I&#x27;m calling this &quot;the illusion of productivity&quot; because you think you&#x27;re doing something useful one week, and the next you&#x27;re going over it again and reworking most of what you did." — varun_chopra [c:51111643]
> （我把这叫作「生产力的错觉」：你以为这一周做的是有用的事，下一周却要把它翻出来重做一遍，大部分东西推倒重来。）

varun_chopra 还把这批游戏作者直接归为 paid shills——发帖说「我做了 X」，却没有任何证据表明 X 真的存在、能玩。他顺带把整个 LLM 订阅生意也拉进来：模型很擅长「在没有任何证明的情况下宣称」（yes, I checked、you got me），实验室发表的数学证明和假说在他看来更像营销。这两个人的共同点是都不接受「这是因为额度要过期」这个解释：一个说是用户自己算错了账，另一个说这是平台有意设计的沉迷回路。

### 三、为什么是同一款：模型返回的是分布均值

问到「为什么全世界的作品都长一个样」，评论区给出的解释比原文概要更偏向模型侧。

> "I bet it’s because when the new model came out, everybody told the model “give me some ideas of what game you can build for me”, and it gave back fairly similar ideas." — Dr_Birdbrain [c:51111541]
> （我猜是因为新模型发布时，大家都在模型面前说「给我几个你能做的游戏点子」，而它给出的点子相当雷同。）

> "They are just reproducing the RL environment, the models were trained with something very close to these examples." — airesQ [c:51111570]
> （它们只是在复现强化学习环境，模型就是拿非常接近这些样本的东西训出来的。）

airesQ 还补了一句时间上的判断：

> "This has been going for almost a year now; even the loading screen is a tell." — airesQ [c:51111570]
> （这事已经持续将近一年了，连加载画面都是个线索。）

djeastm 把「撞标题」这件事解释成提示词长度问题：

> "Well, yes. When they put in these one-shot (possibly only one-paragraph) prompts they likely did not specify the name of the game and so the agent just came up with one from its distribution." — djeastm [c:51112212]
> （是的。他们在用一次性的（可能只有一段话的）提示词时，很可能没有指定游戏名字，于是 agent 就从自己的分布里随手取了一个。）

他在同一段里给出了反向验证：如果你把一份 80 页的游戏设计文档当提示词发过去，作品根本不会长得像典型的 AI 游戏——但那也意味着它在被灌满的市场里同样未必卖得动。thih9 则用一个免费版 ChatGPT 的实验把这件事演示了一遍：让它为一款类似 Ski Free 的 3D 下滑滑雪游戏起五个名字，第一轮给出 Powder Rush、Downhill Mayhem、Slope Escape、Alpine Dash 3D、Ski Havoc，第二轮前三个名字一模一样。

> "So yes, identical titles can be explained." — thih9 [c:51112061]
> （所以，是的，标题撞车可以解释了。）

arjie 的说法比机制解释更进一步，落到了人的资质上：

> "And I suspect that is the case for all the others criticized by the article. We&#x27;re all making the same game because that&#x27;s the limit of our game inventiveness." — arjie [c:51112151]
> （我怀疑被文章批评的其他所有人也是这样。我们都在做同一款游戏，因为那就是我们游戏创造力的上限。）

userbinator 给了同一现象的另一个版本：绝大多数用户会不加思考地接受软件给出的默认值，而现在人们接受的是 AI 给的默认值。这条链子把原文概要里的「想法收敛」推到了人群侧——不是因为模型笨，而是因为提问的人心里本来就没有一个可用的具体答案。

### 四、人类早就在做仿作：一半是旧传统的回声

评论区里有一整层不同意「这是 AI 带来的新问题」。

> "I was in a RPG Maker developer community when I was a teenager over 20 years ago and most every game there was also kind of the same Final Fantasy ripoff, and 90% of them were limited to the creator posting a few demo screenshots and then never updating ever again." — gyomu [c:51111737]
> （我十几岁的时候混过一个 RPG Maker 开发者社区，那里大部分游戏也都是同一个 Final Fantasy 仿作，90% 只是作者发几张 demo 截图然后再也没更新过。）

> "So those proportions haven&#x27;t changed much. I think it&#x27;s inherent to the act of creation, regardless of the tools used." — gyomu [c:51111737]
> （所以这些比例没怎么变。我觉得这是创作这件事本身决定的，跟用什么工具无关。）

plastic-enjoyer 用自己的经历做了呼应：

> "I was one of those that developed a Final Fantasy ripoff that never saw the light, except for demo screenshots. But the RPG Maker scene back then was incredibly fun." — plastic-enjoyer [c:51112093]
> （我当年就是那种做了 Final Fantasy 仿作却始终没面世的作品，除了 demo 截图之外什么都没有。不过那时的 RPG Maker 圈子确实非常好玩。）

> "I was in a MMORPG community man years ago where it seemed everyone was making a Naruto game for some reason. Every second post in the help forum would have something to do with implementing chakras." — manuskript [c:51114148]
> （很多年前我在一个 MMORPG 社区里，那时候好像所有人都在做 Naruto 游戏，论坛里每两条帖子就有一条跟「实现查克拉」有关。）

Joel_Mckay 把这条线拉到产业层面：

> "The days of a AAA title launching out of a garage have been over for decades. Perhaps LLM porting made it easier to produce shovel-ware, but it is hardly a new issue." — Joel_Mckay [c:51113569]
> （从车库里推出 3A 游戏的日子几十年前就结束了。也许 LLM 让 shovel-ware 更容易生产，但它根本不是个新问题。）

他提到的时间点是《堡垒之夜》超过《PUBG》之后——每个独立工作室立刻明白，做一个衍生克隆比承担未知制作风险更安全。这一层的落点是：AI 让供给端更便宜，但需求端的偏好分布一直那样。tonyhart7 把这层算得更直接：

> "Yeah but 1% of 10.000 vs 1% of 100.000 is still 10x times differences" — tonyhart7 [c:51113986]
> （是啊，但 1 万里的 1% 和 10 万里的 1%，仍然是 10 倍的差别。）

### 五、认真做的人走的是另一条路

另一批评论者是那些真的在用模型做游戏的人。他们的共同点是：做得慢，而且不打算跟「一键出货」的那批人比较。

> "I have no idea how these people are making games so quickly. My subscription utilization efficiency is 93%, I fully consume nearly every reset every single time." — matheusmoreira [c:51111824]
> （我完全搞不懂这些人怎么能做得这么快。我的订阅额度利用率是 93%，每一次重置我几乎都用得干干净净。）

> "It&#x27;s just crazy to watch people one shot entire games and ship. I must be fucking this up somehow." — matheusmoreira [c:51111824]
> （看着别人一次成整个游戏还能发布，这太离谱了。我一定是哪里搞错了。）

他补充的细节是：他的游戏做了几个月，今天才完成第一次试玩；即便如此，因为物理 bug，他当天还得用 Astra 现场修。NateEag 把这种差距归因到测试强度上：

> "Based on my experience with my coworkers, you are testing the LLM output about a hundred times more thoroughly than anybody who&#x27;s willingly using the bots for anything." — NateEag [c:51111921]
> （按我跟同事打交道的经验，你测试 LLM 输出的细致程度，大概是那些随手用 bot 干活的家伙的一百倍。）

而差异化被归到「有没有想法」这件事上：

> "The something right is probably having a vision. The LLM is just the tool to get there, not the tool to make up a vision." — herpdyderp [c:51111784]
> （做对的那件事大概是有一个愿景。LLM 只是通往那里的工具，不是替你编造愿景的工具。）

这一层还顺带打了一场 agent 使用方法的架。matheusmoreira 抱怨自己给的规则太多太细，评论者直接回：

> "You might be micromanaging the agent too much, or have way too many (conflicting) rules in AGENTS.md." — iagooar [c:51112042]
> （你可能对 agent  micromanage 过头了，也可能是你的 AGENTS.md 里规则太多还互相冲突。）

> "Don&#x27;t micromanage. You&#x27;re causing your agents to go way too slow, creating bottlenecks, and probably interjecting yourself into the middle constantly." — dontmicromanage [c:51112087]
> （别 micromanage。你这样让 agent 慢得要死、到处堵瓶颈，而且自己不停地横插一脚。）

noduerme 则给认真做的人发了个位置定义：

> "And if you&#x27;re actually reviewing any code at all, that makes you a unicorn as far as this new hobby goes." — noduerme [c:51112686]
> （如果你真的在逐行看代码，那在这个新爱好里你就是独角兽了。）

### 六、算不算艺术：点菜与下厨、Pollock 与 Guggenheim

「AI 做的算不算艺术」是这场讨论里最热闹也最分裂的一段。

> "Yes. However you are not doing anything when you let an LLM do all the work. It&#x27;s like ordering food and claiming you made dinner. This does not need to be praised but should be shamed." — cardanome [c:51112192]
> （是的。不过当你把全部工作都交给 LLM 时，你其实什么也没做。这就像点了菜然后说自己做了晚饭。这不值得被赞美，但应该被羞耻。）

bluefirebrand 沿着「点菜」的比喻往下推了一步：

> "It doesn&#x27;t matter if you invented some new dish that turns out amazing that no one had ever thought to make before you still didn&#x27;t cook it, you commissioned it to be cooked for you" — bluefirebrand [c:51113004]
> （就算你发明了一道前无古人的、惊艳全场的菜，你仍然没有做这道菜——你是委托别人做给你吃。）

反过来的一派则认为区别在创意而非代码：

> "The <i>art</i> of indie games has 99% to do with mechanics, narrative, culture, and theme and rarely anything to do with programming" — swatcoder [c:51113141]
> （独立游戏的「艺术」99% 取决于机制、叙事、文化和主题，跟编程几乎无关。）

swatcoder 还补了一句读者熟悉的区分：玩家喜欢的游戏（那是另一回事）和艺术不是一回事，很多被喜欢的游戏写得很糟糕、bug 很多、甚至完全由素材和即插即用引擎拼成；但游戏设计者完全有权用任何工具去实现自己的愿景，并正当地把它称作艺术。bakugo 的态度更二元：

> "Games made by people are art. Games generated by AI are not art." — bakugo [c:51113050]
> （人做的游戏是艺术，AI 生成的游戏不是。）

他给出的理由和原文概要的标题撞车正好扣在一起：一款独立游戏能冒头，通常是因为它从同类里脱颖而出；你花再多时间告诉 Claude 别犯错，也无法制造出那种效应，因为有一千个人在做一模一样的游戏，你的东西不是你自己想法、经验的有效反映。

这场争论里最热闹的一次交锋借用了波洛克：

> "Jackson Pollock became a famous artist by literally throwing paint at a canvas and letting gravity and paint drying decide the outcome. Why is that art and using LLMs not?" — jhbadger [c:51113902]
> （波洛克成为著名艺术家，靠的就是把颜料往画布上扔，让重力和干燥决定结果。为什么那是艺术，用 LLM 就不是？）

defrost 立刻把反驳接了回来：

> "Jackson Pollack became a famous artist due to being hooked up by Peggy Guggenheim." — defrost [c:51113940]
> （波洛克成为著名艺术家，是因为他搭上了 Peggy Guggenheim。）

他补的那段更狠：paint 得比他差得多的许多人没能成为著名艺术家，因为他们缺一位有钱人家的赞助人；Guggenheim 的赞助保证了至少有一位谄媚的评论人存在，去为波洛克的产物编出一套理论来。

### 七、平台数字：3.5 亿次游玩与 0 个留存数据

原文概要把「平台在卖铲子」写在最后，评论区也主要在这里交锋。

> "I simply cannot fathom that Astrocade is truly reaching the player counts that is says they are, especially when they are clearly incentivized to lie." — fermentation [c:51111552]
> （我实在无法想象 Astrocade 真的能触达它宣称的那种玩家数量，尤其考虑到他们有充分的动机去撒谎。）

作者列出的那组数字（5 月 500 万月活、1.4 亿次游玩；10 月 1,500 万月活、3.5 亿次游玩；人均游玩次数反而从 28 降到 23 ⅓）在评论区里被反复引用，争议点也集中在一处：人均次数下降可以有两种读法——玩家质量下降，或者根本就是同一批人反复刷。原文概要里那句「找不到任何留存数据」因此成了整篇文章最扎眼的地方。

也有人给出更宽松的读法：

> "Yeah, to be honest though, these city games do often get traction from people living there" — g-b-r [c:51112124]
> （不过说实话，这些城市类游戏确实常在住在当地的人那里拿到流量。）

他补的那句更实在：尽管他很讨厌 slop，自己也花了不少时间玩一款本地游戏。g-b-r 的观点其实是把「有没有人玩」和「有多少留存」拆成两件事——原文概要追问的是后者，前者其实早就有答案。

另一层则把矛头指向噪音本身：

> "Only difference now is we have a gas turbine at a datacenter cooking to produce throwaway demos for Twitter" — Gigachad [c:51112092]
> （现在唯一的区别是，我们有了一台数据中心里的燃气轮子，在批量生产给 Twitter 的一次性 demo。）

> "On Reddit at least 200 new slop games per day get posted about, almost all with 0 upvotes or comments." — zug_zug [c:51111821]
> （在 Reddit 上，每天至少有 200 款新的 slop 游戏被发帖讨论，几乎全是 0 赞 0 评论。）

### 八、披露、标注，以及到底该不该做

最后一层是实操问题：要不要标注 AI，以及值不值得入局。

> "For the love of God please disclose that in your game listing. I think a lot of people are fine with AI use in games but you will get burned so hard if people feel like you were opaque or otherwise dishonest about it" — Forgeties79 [c:51112370]
> （看在上帝的份上，请在你的游戏页面里披露这件事。我觉得很多人对游戏里用 AI 没什么意见，但如果你不透明或者让人觉得你在隐瞒，你会烧得很惨。）

batshit_beaver 从另一个角度给同样的问题找解法：

> "Shouldn’t the quality of the end product matter more than which tools were used in its making?" — batshit_beaver [c:51113640]
> （成品质量难道不比它是用什么工具做出来的更重要吗？）

他追问的细节也很有代表性：不显式标记的话，你根本没法判断一段源码是不是 AI 生成的，更没法判断项目管理、调试、分析数据这些环节有没有用上 AI。

至于要不要参与，一派是「想参与的人趁现在」：

> "What I said is that if you’re going to be an eternal pessimist and do nothing you are guaranteed nothing. Trying, trying anything is a start and chance at something." — chaostheory [c:51113645]
> （我的意思是：如果你永远做个悲观的实干派、一个动作都不做，那你必然一无所有。试试看，任何尝试都是一个开始，也是一个机会。）

swatcoder 用另一种行业打比方回答了「做出来没人看怎么办」：

> "Ask a sculptor, large-scale realist painter, or novelist." — swatcoder [c:51112780]
> （去问一个雕塑家、一个写实大画画家，或者一个小说家。）

marcus_holmes 则把「第一个作品必然是 slop」当成正常流程：

> "The first game will be slop, obviously, because the first thing anyone makes using any tool is a bit wonky." — marcus_holmes [c:51112904]
> （第一款游戏肯定是 slop，这很显然，因为任何人用任何工具做出来的第一个东西都有点歪。）

他继续说：做浏览器游戏真正实现的是「原来我能做这个」这个感觉，他把自己也算在内；工具既然存在了，第一款必然粗糙，之后会慢慢进入更有创造性的部分，可能做到第 50 个才够好、才拿到观众——但那也不是重点。另一派则把这整件事直接归类：

> "Well, at least you said the quiet part out loud. It&#x27;s not about creating a memorable game that people will enjoy, it&#x27;s just another techbro get rich quick scheme." — bakugo [c:51113061]
> （好吧，至少你把不该说的那部分说出来了。这不是要做一个人们会喜欢的难忘游戏，这只是又一个 techbro 快速致富的套路。）

还有一条少见的视角，落在社区而不是作品上：

> "It was ultimately socially driven, people would collaborate with music and art and formed one off creative teams." — doawoo [c:51114589]
> （它归根结底是社交驱动的，人们会跟音乐、美术合作，组成一次性的创作小队。）

doawoo 说，如今产出的东西多半是孤身一人对着两家公司的大模型敲提示词，社区感消失了——这是比「游戏像不像」更难量化的一种损失。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 这不是游戏，是垂直切片或玩具 | dude250711 | 最好叫垂直切片，最差叫玩具 |
| 问平均机会得到平均物 | afry1 | 通用语言平均机给你平均水平的产物 |
| LLM 是多了无用功的复制粘贴 | sublinear | 没别的，就是 copypasta |
| 作者不懂沉没成本 | rustyhancock | 用掉会重置的额度是「别把钱留在桌上」 |
| 这是生产力的错觉 | varun_chopra | 一周做有用的事，下周推翻重来 |
| 这批发帖者可能都是 paid shills | varun_chopra | 没有任何证据表明 X 存在且能玩 |
| 大家都让模型出点子，所以点子雷同 | Dr_Birdbrain | 模型给出的相似点子 |
| 模型在复现训练分布 | airesQ | 连加载画面都是线索 |
| 一次性提示词必然带来撞名 | djeastm | 名字是从模型自己的分布里取的 |
| 免费版也能复现撞名 | thih9 | 两轮五个名字，前三个一模一样 |
| 同款游戏的根因是人而非模型 | arjie | 我们都做到我们创造力的上限 |
| 人们只是在接受 AI 的默认值 | userbinator | 多数人本就没有原创念头 |
| 二十年前 RPG Maker 就是这样 | gyomu | 90% 只发 demo 截图然后不更新 |
| 比例没变，是创作本身决定的 | gyomu | 与用什么工具无关 |
| 我当年也做过没面世的仿作 | plastic-enjoyer | 那时的 RPG Maker 圈子非常好玩 |
| 以前人人都在做 Naruto 游戏 | manuskript | 论坛里每两条帖子就有一条讲查克拉 |
| 仿作不是新问题 | Joel_Mckay | 从车库推出 3A 的时代早结束了 |
| 基数变大，比例不变也够呛 | tonyhart7 | 1% 的 1 万和 1% 的 10 万差 10 倍 |
| 认真做的人要几个月 | matheusmoreira | 我的额度利用率 93%，今天才第一次试玩 |
| 测试强度差一百倍 | NateEag | 你测 LLM 输出比随手用的人细一百倍 |
| 关键是有愿景 | herpdyderp | LLM 是工具，不是替你编愿景的工具 |
| 你 micromanage 过头了 | iagooar | 规则太多还互相冲突 |
| 别 micromanage | dontmicromanage | 让 agent 慢成瓶颈还一直横插一脚 |
| 逐行看代码就是独角兽 | noduerme | 在这行新爱好里算稀有物种 |
| 点菜不等于做饭 | cardanome | 这该被羞耻而不是被赞美 |
| 委托别人做，不等于你做了 | bluefirebrand | 你只是委托别人做给你吃 |
| 独立游戏的艺术不在编程 | swatcoder | 99% 在机制、叙事、文化和主题 |
| 人做的才是艺术 | bakugo | AI 生成的游戏不是艺术 |
| 你无法制造「脱颖而出」的效应 | bakugo | 一千人在做一模一样的游戏 |
| 波洛克也是靠随机 | jhbadger | 扔颜料为什么算艺术 |
| 波洛克靠的是 Guggenheim | defrost | 缺赞助人的人再会甩也成不了艺术家 |
| Astrocade 的数字不可信 | fermentation | 有充分动机撒谎 |
| 本地城市游戏确实有人玩 | g-b-r | 我自己也玩了很久一款 |
| 这就是数据中心里的燃气轮子 | Gigachad | 批量生产给 Twitter 的一次性 demo |
| Reddit 每天 200 款 slop | zug_zug | 几乎全是 0 赞 0 评论 |
| 必须披露 AI 使用 | Forgeties79 | 不透明的话你会被烧得很惨 |
| 工具不重要，品质重要 | batshit_beaver | 你根本没法判断源码是不是 AI 写的 |
| 别当悲观的实干派 | chaostheory | 不做就必然一无所有 |
| 去问雕塑家和小说家 | swatcoder | 单件作品的期望回报无限趋近于零 |
| 第一个作品本来就是 slop | marcus_holmes | 可能做到第 50 个才够好 |
| 失去的是社区 | doawoo | 如今是一个人对着两家公司的大模型 |
| 这只是 techbro 快速致富套路 | bakugo | 不是要做一个人们会喜欢的难忘游戏 |

## 总体情绪

这场讨论最锋利的地方，是它把原文概要的两条线撞到了一起。一条是「所有人都在做同一款游戏」，另一条是「平台声称有 3.5 亿次游玩，却找不到任何留存数据」。评论区里的读法几乎一致：作品雷同不必归咎于 AI，它是创作行为本身的分布；平台数字倒是不必先信，因为一次「游玩」的时长可以低于 30 秒，而 5.9 万的日安装量撑不起 3.5 亿次游玩。两句话合起来，主帖标题里的「同一款游戏」就不只是一个审美问题——它同时是供给过剩的证据，而供给过剩的另一面正是那些没人玩的东西被灌进平台。

另一边的分歧则更微妙，也更接近日常。有人主张必须披露 AI 使用，否则会被烧；有人反问，除了显式标记，你根本无法判断一段源码是不是 AI 生成的，更别提项目管理、调试、分析数据这些环节。同一场讨论里，还有人把「人做的是艺术、AI 生成的不是」和「独立游戏的艺术 99% 在机制和叙事」摆在一起，等于承认这场争论根本没有共同的问题可以回答。于是它滑向另一件事：值不值得入局。回答也是两半——「不做一个动作就必然一无所有」，和「这只是又一个 techbro 快速致富套路」。

最让人记住的细节反而来自最不像总结的那条：作者在文章末尾承认，他做这件事是因为被这些蹩脚浏览器游戏烦到了；他也不排除自己只是看走眼，应该去加入这场淘金潮。而 doawoo 那句「归根结底是社交驱动的，人们会跟音乐、美术合作，组成一次性的创作小队」，把整场争论从作品质量拉回到了一件更早丢失的东西：这些游戏原本不是一个人对着模型敲提示词做出来的。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Why is everyone making the same game?（HN 主帖，420 分 / 277 条评论） | <https://news.ycombinator.com/item?id=51110905> |
| 2 | Why is everyone making the same game?（原文，Himanshu's Blog） | <https://hkattelu.com/blog/why-is-everyone-making-the-same-game/> |
| 3 | AgentPlugins 的 GPT-6.3 Astra 游戏图库（43 条带提示词的条目快照） | <https://agentplugins.pro/ai-games/gpt-6-3-astra/> |
| 4 | Jason Zhu 的提示词档案（234 词全匹配的三条赛车提示词） | <https://jasonzhu.ai/en/prompts> |
| 5 | NeonGameWall（Ride Around SF / Fly Around SG / Bike Around NYC） | <https://neongamewall.com/> |
| 6 | Introducing GPT-6.3 Astra（12 月 11 日，Plus/Pro/Business 三倍用量） | <https://openai.com/index/introducing-gpt-6-3-astra/> |
| 7 | Claude Opus 5.6 and Sonnet 5.6（12 月 21 日发布） | <https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6> |
| 8 | Claude 假期 2026 用量促销（用量翻倍，至 1 月 3 日） | <https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion> |
| 9 | Endless Surf 的 README（claude gave everyone 2x tokens for christmas） | <https://github.com/RiteshPokharel/endless-surf> |
| 10 | Reformed IT：用 Claude Code 两天做 24 款街机游戏 | <https://reformed-it.co.uk/how-we-built-advent-arcade-with-claude-code/> |
| 11 | High Sierra Labs End of week challenge（18 个用不完额度的项目） | <https://highsierralabs.github.io/End_of_week_challenge/> |
| 12 | Ask HN：额度重置与周期重置排队中（3D 浏览器游戏已 80%） | <https://news.ycombinator.com/item?id=51055923> |
| 13 | Elias in the Lighthouse, Again?（Hamilton 与 Mimno，arXiv） | <https://arxiv.org/abs/2605.26492> |
| 14 | Frontier Games 的 635 个标题（12 月 13 日版本） | <https://github.com/theolundqvist/frontier-games/blob/13118d66ba0c4af2dd5aefaceb5caaa3e3d1f8ae/data/games.yaml> |
| 15 | AIGameShare（新增游戏与账号统计） | <https://www.aigameshare.com/> |
| 16 | Astrocade 官方站 | <https://www.astrocade.com/> |
| 17 | Astrocade 1.25 亿美元融资公告（12 月 9 日，两个月运营数据） | <https://www.astrocade.com/blog/astrocade-125-million-funding> |
| 18 | Astrocade's $125M funding round（PlayToEarn，10 月数据与用户画像） | <https://playtoearn.com/news/astrocade-triples-to-15-million-monthly-users-and-raises-60-million-usd-as-the-race-for-ai-made-games-heats-up> |
| 19 | Astrocade hits 10M monthly players（Gamesbeat） | <https://gamesbeat.com/astrocade-hits-10m-monthly-players-for-its-ai-assisted-ugc-casual-games-platform/> |
| 20 | The Painted Word（defrost 引用的维基条目） | <https://en.wikipedia.org/wiki/The_Painted_Word> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖元数据整理（主帖归档时 420 分 / 277 条评论，101 条归档评论抓取入库时间 2026-12-30 05:28 UTC，评论时间 2026-12-29 22:41 至 2026-12-30 05:20 UTC，来自 82 个不同账号）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于提示词撞车、标题重名、平台数量与融资的数据（23 个连续词与 234 词全匹配、635 个标题的词频统计、AIGameShare 账号与新增游戏数、Astrocade 的月活与游玩次数、Sequoia 与 Peak XV 的 6,000 万美元领投及累计 1.25 亿美元融资、Techbro Kombat 各帖浏览数、AppBrain 安装数）均转述自 hkattelu.com 原文及其所引 CSV、平台公告与媒体报道，本站未做独立核实；平台运营数据与融资信息应以各平台与机构的官方公告为准。

关于沉没成本、AI 是否构成艺术、是否应当披露 AI 使用、以及是否值得进入 AI 游戏开发等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
