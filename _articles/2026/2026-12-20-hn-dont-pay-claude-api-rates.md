---
layout: post
title: >-
  别按 Claude 的 API 价买单 — 一张成本-智能帕累托图引发的争论
date: 2026-12-20
hn_id: 50971112
categories: [articles]
excerpt: >-
  工程师 Lukas Schwab 把 Artificial Analysis 的 Intelligence Index 换算成「每任务成本」重画了一遍：除了 Fable 5.2，Claude 全系被同时在价格和智能上击败。544 分、249 条评论吵的不是那张图，是这成本口径能不能代表你手头的工作。
tagline: >-
  $100 的订阅能换 $1500 的用量，这不是福利，是让企业替个人买单。
---

> 来源：HN 讨论主帖 [Don't Pay Claude API Rates](https://news.ycombinator.com/item?id=50971112)（544 分 / 249 条评论，2026-12-19 22:47 UTC 上线），外链为作者博客 [Don't Pay Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)（2026-12-15 发布，正文抓取成功，正文加脚注共 7413 字符）。本篇为单帖模式，未并入同关键词候选（Artificial Analysis 指数榜相关帖多为已成文或不同主线）。
>
> 归档快照：主帖与评论于 2026-12-20 03:58 UTC 入库，入库 115 条评论（原始 249 条，归档侧按互动量筛选，非全量），其中顶层评论 14 条。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 15 日，工程师兼写作者 Lukas Schwab 在自己的博客上发了《Don't Pay Claude API Rates》，开篇第一句就是：如果你在按 Anthropic 的 API 价付费，你确定他们不是在宰你？他的论据只有一张图，但那张图重新定义了「贵」。

数据来自 Artificial Analysis 的 Intelligence Index——一个把大量窄任务基准聚合起来的元基准。官网默认画的是散点图，横轴是跑完整套评测面板的成本，纵轴是 Index 分数。这张默认图上，Anthropic 的模型集体躺在右上角：价格贵，分数还不是最高。

Schwab 的第一个动作是把横轴拆了。原始横轴是对数刻度——模型基准图里的常规做法，代价是「便宜模型」和「贵得离谱的模型」被压进同一个视觉尺度，决策者根本读不出差价。他改成两张新图：横轴换成「每任务成本」并线性化，同时按供应商上色分带——因为真正谈合同、买订阅的时候，买的是供应商，不是某几个模型。

结论落在一个具体的数上：如果你要为「一个 Intelligence-Index 形状的任务」准备 0.25 到 25 美元的预算，OpenAI 的模型是同价位里 int 最多的；越过这个点，Claude Fable 5.2 多花 4.3 倍的钱，只多换到 +0.74 分。原图上还留着同一张表：要用 Sonnet 5.5（high）的地方，换 GPT-6.3 Sol（max）能多 20 分 int、便宜 38%。

更扎人的是 token 这一层。OpenAI 和 Anthropic 现在的单价其实一样——Fable 和 Astra 都是每百万输入 40 美元、输出 8 美元。差价不在单价，在 token 数：Claude 完成同样的活要烧多得多的 token。作者的结论很直接：谈能力时看基准可以，谈钱的时候必须看每任务成本，单看 token 价格或单看 token 数量都没意义。

文章末尾作者给了三条建议，第二条是给 Anthropic 同事的：Anthropic 的 API「不是按平台定价的」——在固定能力下，每任务成本的差距大到构成范畴错误；如果你们想建的是平台而不是一个应用，那就先把最像产品经理的技术员工找出来摇一摇。第三条是给做基准的人：别强迫读者看对数轴，把原始 rollout 数据放出来让大家自己画。

脚注里他留了退路：也许被讨论的竞争对手才是被补贴压低价格的那一方，Anthropic 的定价反而更接近真实推理成本；也许真正的亏损领导者是订阅套餐，而不是 API；换一个指数（比如 Vals Index）结论也可能反过来——他写这句话时刚遇上一位 Artificial Analysis 的研究员，坦承选这个基准不是刻意冲着 Anthropic 来的。还有一条更有意思的观察：随着 RL 训练把「拒绝」也训成了一种行为，模型正在分化——Claude 拒绝？「让中国那个版本去做。」通用意义上的「智能」这个概念本身，可能就不均匀了。

544 分，249 条评论。图只花了十分钟被吃光，剩下的时间全在一件事上：这份价目表到底算不算数。

## 讨论焦点

### 一、同一份模型，两套价格：订阅是补贴，API 是利润

评论区第一条共识来得比想象中快：文章算的是 API 价，但绝大多数人根本不用 API 价。

> "The truth is Claude is already at 10% of the public price when you have an individual subscription. But they managed to sell at big companies the public price so as long as there is no churn that have no reason to change it" — polote [c:50971342]
> （译文：事实是，有个人订阅时 Claude 的成本只有公开价的 10%。但他们成功让大公司按公开价买单，只要没有流失，他们就没有理由改动。）

于是评论区开始分享各自的套利姿势。最典型的是同时开多份月度订阅。

> "The price difference between the monthly plans and the usage pricing is insane. I burn through my account’s Fable usage so fast and I’ve looked at the usage pricing, but it’s a non-starter. I’ve just signed up for multiple monthly plans instead, I pay WAY less than I would paying for the usage, my monthly spend is predictable, and I just have to spend a little effort juggling tasks across the accounts." — kylec [c:50971450]
> （译文：月度套餐和按量计费之间的价差离谱。我额度里的 Fable 烧得飞快，看过按量价格之后直接放弃——根本不可能接受。所以我改成了同时开多份月度套餐：花的钱比按量计费少得多，每月支出可预测，代价只是费点心思在多个账号之间分配任务。）

把订阅额度接到第三方 harness 里用，补贴倍数被报到了 10 到 20 倍。

> "You can use Claude subscriptions in third party harnesses with claude -p<br>The subsidy on it is insane, like 10-20x" — Alexander9 [c:50971335]
> （译文：你可以在第三方 harness 里用 `claude -p` 跑你的 Claude 订阅额度。这上面的补贴是疯了，10 到 20 倍。）

数字被一路报得更极端。

> "On clodhost I have an option to just use your own anthropic subscription because it’s 1&#x2F;30th the cost of the api. However I also now am mostly just using deepseek v4.1 flash 1214 because it’s more like 1&#x2F;300th the cost and I can’t see a performance difference!" — zhoujianfu [c:50971397]
> （译文：在 clodhost 上我可以选用自己的 Anthropic 订阅，因为那是 API 成本的 1/30。不过我现在主要用 DeepSeek v4.1 Flash 1214 了，因为那大概是 API 成本的 1/300，而我看不出性能上有差别。）

企业端的账算出来是另一个量级：一份每月 200 美元的 ultra 套餐，额度相当于每周一千美元的 Opus 或一千五百美元的 Sonnet。

> "Yeah, my employer pays for the $200&#x2F;month ultra plan for me and I&#x27;ve been tracking my quota. I get about $1000&#x2F;week in Opus usage or $1500&#x2F;week Sonnet." — post-it [c:50971529]
> （译文：我雇主给我付每月 200 美元的 ultra 套餐，我一直盯着额度算，大概是每周 1000 美元的 Opus 用量，或者 1500 美元的 Sonnet。）

反过来买 API 的也被点名了：90 美元 tokens 连一天都不够，而同样钱买订阅能用一整周。

> "I purchased $90 worth of Claude tokens - didn&#x27;t last me through a day of my usual usage comparing to standard £90 subscription that I&#x27;m running weekly. Not worth it - better go with a new subscription + cancel if you no longer need it." — eithed [c:50971486]
> （译文：我买了 90 美元的 Claude tokens——按我平时的用量，连一天都没撑到；而每周 90 英镑的标准订阅我一直在用。完全不划算——还是买份新订阅吧，不用的时候再取消。）

真正扎人的提问来自一个追问：这笔生意到底靠谁。

> "Why do big companies &quot;fall&quot; for that public price then?" — AznHisoka [c:50971575]
> （译文：那大公司为什么会「上当」按公开价买单呢？）

### 二、「每任务成本」这个口径本身可不可信

文章的立论地基是 Artificial Analysis 的每任务成本，而这个地基一开始就被质疑。

> "I&#x27;m a bit mistrustful of Artificial Analysis&#x27;s plot. It says GPT-6.1 Terra (high) is relatively low cost, but it&#x27;s costing me a lot!" — BeetleB [c:50971232]
> （译文：我对 Artificial Analysis 那张图有点不信任。它说 GPT-6.1 Terra（high）相对便宜，可它花我钱花得多了去了！）

最完整的一份反驳来自 seizethecheese，他直接把「任务」这个单位拆了。

> "Good analysis but it’s based on Artificial Analysis’s cost per task metric. What is a “task”? It’s a benchmark question. So the cost metric here doesn’t reflect reality for at least four reasons:<br>1. Models have “benchmark awareness” and will try harder if the question looks like a benchmark.<br>2. Models are post trained on questions that are very much like popular benchmarks. Cost performance will be different the more out of sample you get.<br>3. Real world tasks are heavily multi turn and variable with some very short tasks and other very long ones. (Famously, artificial analysis doesn’t even support compaction.)<br>4. Benchmarks are calibrated for performance which leaves their cost signal noisy.<br>I have data on cost per task from people doing real work using an open source coding harness here: <a href="https:&#x2F;&#x2F;agentduel.com&#x2F;leaderboard" rel="nofollow">https:&#x2F;&#x2F;agentduel.com&#x2F;leaderboard</a>, and it sort of runs counter to the article. It shows that Opus’s cost per task ($2.08) is not really that much more expensive than Neon ($1.54) and is cheaper than Astra ($2.65).<br>Fable is definitely an outlier, but nobody is forcing you to use Fable.  Also, all of the above data is on default reasoning, but I think if you’re using “max” you’re not really worried about cost." — seizethecheese [c:50971540]
> （译文：分析是不错，但它建立在 Artificial Analysis 的每任务成本这个指标上。「任务」是什么？就是一个基准题。所以这里的成本指标至少在四个方面不反映现实：一、模型有「基准意识」，看出题目像基准就会更用力；二、模型的后训练数据里有大量和热门基准很像的题，越出样本外，性价比就不同；三、真实任务大量多轮且长度差异巨大（众所周知，Artificial Analysis 连上下文压缩都不支持）；四、基准是按性能校准的，留给成本的信号就是噪声。我这里有真实工作中用开源 coding harness 跑出来的每任务成本数据（agentduel.com/leaderboard），结论和文章正好相反：Opus 的每任务成本（2.08 美元）并没有比 Neon（1.54 美元）贵多少，反而比 Astra（2.65 美元）便宜。Fable 确实是个离群点，但没人逼你用 Fable。另外以上数据都是默认推理档，如果你在用「max」，你大概本来就不太在乎成本。）

另一派从「真实代码库」的经验出发，给出的是相反的体感。

> "I suspect the author is comparing solely on benchmark performance and not on real-world usage, at least for coding. Any model can work well on a benchmark or a test producing a one-off deliverable. I&#x27;ve found Claude, whether it be the models, the harness or a combination of both, tends to perform much better at real-world work on existing codebases." — somerandom2407 [c:50971564]
> （译文：我怀疑作者只比了基准成绩，没比真实使用，至少在写代码这件事上。什么模型都能在基准或者一次性交付的测试里表现不错。但我发现 Claude——无论是模型本身、harness，还是两者叠加——在既有代码库的真实工作上明显更好。）

于是争论的焦点从「贵不贵」滑到了「谁的数更真」：基准分是给谁看的、真实任务长什么样、token 到底该怎么折算，每个人的经验都不在一个坐标系里。

### 三、「那就本地跑吧」——然后是硬件账

最省事的建议出现在讨论很早的位置。

> "It is very easy to not pay API rates: use local models.<br>Tada!" — DiabloD3 [c:50971225]
> （译文：不付 API 价其实很简单：用本地模型。<br>鼓掌。）

配图是一辆兰博基尼。

> "Good one. It&#x27;s very easy not to pay Lamborghini prices: order a kit car.<br>Why worry about competing in the same races when you can say you built your own version." — wfme [c:50971307]
> （译文：说得好。不付兰博基尼的价很简单：订个套件车。<br>既然你可以说这是你自己造的版本，何必操心跟人跑同一场比赛。）

但立刻有人把账摊开：本地推理的硬件、电费、机房、运维，摊到四年也不是「零成本」。

> "Errr... to get frontier like intelligence (DeepSeek v4.1 Flash on the low end, Kimi K3.1 Pro on the high end) you need anywhere between tens to hundreds of thousands of dollars of hardware, plus electricity, colocation costs, etc.<br>Even if you just want to run it on consumer hardware, you need to get at least one or more high end macbook studios or dgx sparks, and that does not factor in the time of managing it, failures, troubleshooting, etc. If you amortize this cost over 4 years you&#x27;re still talking about potentially thousands of dollars a month.<br>So just saying &quot;use local models&quot; is overlooking a lot of operational complexity, and ignoring the economies of scale that large providers get (lock-in for volume pricing, etc)" — leourbina [c:50971347]
> （译文：呃……想要 frontier 级别的智能（低端 DeepSeek v4.1 Flash，高端 Kimi K3.1 Pro），硬件投入得在几万到几十万美元之间，还要加上电费和机房成本。就算你只想跑消费级硬件，也至少得弄一台高端 MacBook Studio 或者 DGX Spark，这还没算管理、故障、排错的时间成本。就算按 4 年摊销，每个月也可能是几千美元。所以光说「用本地模型」，是忽略了大量运维复杂度，也忽略了大规模供应商的规模经济。）

DiabloD3 接着回了一轮，核心是「大多数人根本不需要 frontier」。

> "Most people only need something like Qwen 27B or similar sized models.<br>If this was satire, congrats, you Poe&#x27;s Law&#x27;d me." — DiabloD3 [c:50971557]
> （译文：大多数人其实只需要 Qwen 27B 这个量级的模型。<br>如果这是讽刺，那恭喜你，你成功用 Poe 法则把我绕进去了。）

他还顺着兰博基尼的比喻，把「大部分人要的是丰田」补完了。

> "That is a pretty good analogy, but not for the reason you think: most people need a Toyota to get them to work every day. It is inexpensive, keeps its Kelly Blue Book value, is easy to maintain, rarely breaks down, and can often live to 200k miles without showing its age too much.<br>A Lamborghini is sad if you take it out of the garage, is very expensive to maintain (or impossible if you don&#x27;t live near one of the few licensed mechanics  in the country), and is very rarely driven." — DiabloD3 [c:50971603]
> （译文：这个类比其实挺好，只是理由和你想的不同：大多数人每天上班需要的是丰田。便宜、保值、好养、少坏，开到 20 万英里都不显老。兰博基尼则不然——停在车库里就是落灰（而且保养极贵，或者干脆做不到，如果你不住在少数几个有牌照的维修点附近），开得也极少。）

还有一条更冷静的经济学判断：本地推理对个人不成立，对公司或大学可能成立，因为大部分时间机器是闲着的。

> "The economies for local inference really don&#x27;t make sense for an individual. But they might make sense for say, a company or a university. Local models idle most of the time, and idle your cores unless requests are batched. So you need volume to get return on your dollar. But I&#x27;m sure things will improve in time." — hellohello2 [c:50971991]
> （译文：本地推理的成本结构对个人来说根本不合理，但对一家公司或者一所大学可能就说得通。本地模型大部分时间是闲着的，闲的时候核心全在空转，除非请求能批处理。所以你需要足够的量才能把钱赚回来。不过我相信以后会好起来的。）

### 四、体感投票：Gemini 已经追平甚至更好

如果把「谁更值」从图表拉回日常，讨论立刻分化成两派。

> "I&#x27;ve found the newest Gemini models much better (and cheaper) than Antrophic models. Astra 6.3 is also great." — zsoltkacsandi [c:50971336]
> （译文：我发现最新的 Gemini 模型比 Anthropic 的模型好得多（也便宜得多）。Astra 6.3 也很棒。）

> "This was true in 2025. They are currently being beaten by Google and OpenAI." — zukofan [c:50971386]
> （译文：那是 2025 年的事。现在他们正被 Google 和 OpenAI 击败。）

> "Opus 5.5 is great, but it’s certainly not in a league of its own. Codex 6.3 Astra has better browser control, and Neon is close enough. For work like what you’re describing, they’d be even less distinguishable." — ralusek [c:50971333]
> （译文：Opus 5.5 很棒，但它绝不是独一档。Codex 6.3 Astra 的浏览器控制更好，Neon 也够接近了。像你说的那种活儿，它们之间的差别会更小。）

反方也有一条相当硬的实测。

> "ChatGPT models [astra and sol] just dont feel as good as Claude in my experience.<br>I use ChatGPT daily at work because its what they give us; and it feels as if it goes around and around dof a task,  chasing its tail. Even the latest models.<br>Meanwhile Claude, which i use for my personal projects,  is crazy good. It is the only one that has been productive after leaving it working a whole night, independently.<br>I wish ChatGPT was like that." — xtracto [c:50971849]
> （译文：以我的体验，ChatGPT 的模型（astra 和 sol）就是没有 Claude 感觉好。我上班天天用 ChatGPT，因为公司只给这个；它做一件事的感觉是绕来绕去、原地打转，连最新模型也一样。而 Claude 我拿来做个人项目，好用到离谱，它是唯一一个丢下让它自己干一整夜、第二天真的有产出的。我希望 ChatGPT 也能这样。）

于是「迁移成本」成了新的分歧点：不是模型不够好，而是换过去要丢掉一整套东西。

> "But what to use instead?<br>If I had Opus 5.5 level quality + Work App (to access local&#x2F;cloud data) + Gmail access and browser control I’d switch immediately." — baxtr [c:50971314]
> （译文：那到底该用什么替代？<br>要是有 Opus 5.5 这个档的质量，加上 Work App（能访问本地/云端数据）、Gmail 访问和浏览器控制，我立刻就换。）

本地派则完全不买账。

> "Why are we carrying on like we cannot navigate the world suddenly without frontier level inference? Qwen4 local is pretty amazing and the shortfall can easily be covered by people going back to actually thinking for once." — wasabinator [c:50971791]
> （译文：我们凭什么还得像离不开 frontier 级推理一样活着？Qwen4 本地模型已经相当惊艳了，剩下的差距靠人自己动脑子就能补上。）

### 五、另一种愤怒：不是贵，是不让你用

文章谈的是价目表，但评论区跑得最远的那条线根本不在价目表上：这半年 Anthropic 的动作是收紧限制、锁死用途，评论区把账算到了「不让你用」上。

> "Or simply don’t use Anthropic services at all because of their anti-competitive and unethical behavior." — nicce [c:50971181]
> （译文：或者干脆别用 Anthropic 的服务，因为他们既反竞争又不道德。）

这条立刻被追问了。

> "Do you think Sam Altman is more ethical?" — amelius [c:50971708]
> （译文：你觉得 Sam Altman 更道德吗？）

情绪最重的一条把这件事接到了选举上。

> "So why should we even have AI? Why shouldn&#x27;t we all just vote to throw Anthropic executives in prison for life and nationalize the company?<br>Look what they did to Aaron Swartz for alleged copyright violations. Clearly the legal system can find reason to lock them up forever if that becomes politically popular.<br>I&#x27;ve been pro-AI, but if you&#x27;re going to prevent me from having access, then I change my mind and my vote." — Buttons840 [c:50971322]
> （译文：那我们到底为什么要 AI？为什么不投票把 Anthropic 的高管终身关进监狱、把公司国有化？<br>看看他们对一个被指控版权侵权的 Aaron Swartz 做了什么。显然只要民意转向，法律系统有的是理由永远锁住他们。<br>我一直是支持 AI 的，但如果你要阻止我使用它，那我改主意，也改投票。）

还有一条把「涨价」重新解释成「翻脸」。

> "Are we now beginning to realize that when Anthropic was giving out discounts and heavily subsidized tokens 6 months ago, everyone was happy that they did that and was also &quot;tokenmaxxing&quot; at the Anthropic casino, they always were the winners?<br>Quite different to this time a year ago, they were giving presents to their users for cheaper models and tokens and little restrictions.<br>This Xmas, they are now the grinch who stole all your research, code, books and data and reselling it back to you and have restricted Claude and telling what you can and can&#x27;t do.<br>Now they are kicking the ladder from you and shutting everyone out.<br>The house (Anthropic) wins." — rvz [c:50971465]
> （译文：我们是不是现在开始意识到：半年前 Anthropic 打折、送重度补贴 token 的时候，大家都高兴得很，还在 Anthropic 赌场里「tokenmaxx」——赢家永远是庄家？<br>跟一年前完全不一样，那时候他们给用户送便宜模型、便宜 token，几乎没限制。<br>今年这个圣诞，他们成了那个「偷走你所有研究、代码、书和数据再卖回给你」的绿怪，还限制了 Claude，告诉你什么能干、什么不能干。<br>现在他们在抽掉你脚下的梯子，把所有人关在门外。<br>庄家（Anthropic）赢麻了。）

也有人不掺政治，只算自己的账。

> "Some people will pay much more overall to not pay a company they dislike, just like some people will work 100 hours per week for their own company instead of working 40 hours per week for someone else, even if the pay is the same." — WJW [c:50971377]
> （译文：有些人宁可多花更多的钱也不给不喜欢的公司付，就像有些人宁愿给自己的公司干 100 小时一周，也不愿意给别人干 40 小时一周，哪怕薪水一样。）

最系统的一份「不是贵，是不让你用」陈词来自 TheOtherHobbes，它把锁定效应讲得比文章本身还完整。

> "Anthrophic will not let you work on certain kinds of projects. If you want local training - which is a perfectly reasonable thing to want - Anthropic won&#x27;t let you build that. If you want text that isn&#x27;t watermarked - likewise.<br>It&#x27;s not just anticompetitive. If you lock yourself into the ecosystem and Anthrophic can shut you down if they decide they don&#x27;t like what you&#x27;re doing, for any reason." — TheOtherHobbes [c:50972333]
> （译文：Anthropic 不让你做某些类型的项目。你想本地训练——这完全是个合理需求——Anthropic 不让你做；你想要不带水印的文本——同样不行。<br>这不只是反竞争的问题。一旦你把自己锁进了这个生态，Anthropic 随时可以因为任何原因关停你。）

后半段是那句更实际的推论。

> "With AI dev you can either on-prem your own hardware and models, or you&#x27;re dependent on the whims of large corporations with a questionable ethical record, a history of frankly bizarre public pronouncements, and a general aura of weirdness and shadiness." — TheOtherHobbes [c:50972333]
> （译文：做 AI 开发，你要么自己 on-prem 部署硬件和模型，要么就依赖那些伦理记录可疑、公开言论古怪、整体气质诡异的大公司的心情。）

讨论最后滑向了一个更麻烦的维度：真正让人不安的不是账单，是「会不会哪天被关掉」。有人的答案很实在。

> "It boils down to trust issues then. I had the same, but truth is after half a year letting claude take over ssh sessions and local commands, it never screwed up for me.<br>And if it will some day, you have to ask if that one screwup outweighs the productivity benefit of all those months." — littlecranky67 [c:50972325]
> （译文：那说到底就是信任问题。我以前也一样，但事实是，让 Claude 接管了半年的 SSH 会话和本地命令，它一次都没把我坑了。<br>如果将来真坑了，你得问一句：那一次失误，抵不抵得上这半年带来的生产力提升。）

### 六、作者亲自下场

作者 lukasschwab 在讨论中途回了一句，立刻被顶成热门。

> "I wrote this with my human fingers, and I&#x27;m glad I could introduce you to the word &quot;galoot&quot; (rare pull)" — lukasschwab [c:50971604]
> （译文：这篇是我用手指头写的。很高兴能让你们认识一下「galoot」这个词（稀有掉落）。）

这句背后是上一层争论：这篇文章到底是不是 LLM 写的。有评论顺带刺了文章里的用词。

> "One thing I will note about the article - whatever model was used to produce that word soup is not a model I would want to be using personally." — somerandom2407 [c:50971564]
> （译文：有一点我得提一下——不管那堆文字汤是用什么模型生成的，那都不是我想自己在用的模型。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 个人订阅只要公开价 10% | polote | 大公司按公开价买单，没理由改 |
| 多开月度套餐更划算 | kylec | 支出可预测，代价是多账号分配任务 |
| 订阅额度接到第三方 harness | Alexander9 | 补贴 10 到 20 倍 |
| 订阅额度 = API 的 1/30 | zhoujianfu | DeepSeek 甚至是 1/300，看不出差别 |
| 企业额度约合每周 $1000 Opus | post-it | 雇主付 $200/月 ultra |
| 买 API tokens 不如买订阅 | eithed | $90 的 tokens 连一天都没撑到 |
| 大企业为何吃这个价 | AznHisoka | 追问谁在为补贴买单 |
| 不信 AA 的图 | BeetleB | 它说 Terra 便宜，可它花我钱花得多 |
| 每任务成本不反映现实 | seizethecheese | 「任务」就是基准题，Opus $2.08 vs Neon $1.54 |
| 真实代码库里 Claude 更强 | somerandom2407 | 基准和一次性测试不代表真实工作 |
| 本地模型一键解决 | DiabloD3 | 鼓掌 |
| 本地推理的隐性账单 | leourbina | 硬件、电费、运维摊到每月几千美元 |
| 大多数人只需要 Qwen 27B | DiabloD3 | 大部分人要的是丰田不是兰博基尼 |
| 本地推理对公司/大学才成立 | hellohello2 | 机器大部分时间闲着，需要量 |
| Gemini 更好也更便宜 | zsoltkacsandi | Astra 6.3 也很棒 |
| 2025 年的结论已过期 | zukofan | 现在被 Google 和 OpenAI 击败 |
| 迁移卡在生态不在模型 | baxtr | 要 Work App、Gmail、浏览器控制才行 |
| ChatGPT 体感反而更差 | xtracto | Claude 是唯一丢下能自己干一晚的 |
| 不用 Claude，用 Qwen4 本地 | wasabinator | 差距靠人动脑子补 |
| 贵是次要的，锁死才要紧 | TheOtherHobbes | on-prem，或者看大公司的心情 |
| 半年前是送糖，今年是抽梯子 | rvz | 庄家赢麻了 |
| 为讨厌的公司多花钱也值 | WJW | 有些人宁多花钱也不买单 |
| 我一向支持 AI | Buttons840 | 你不让我用，我就改选票 |
| 文章作者亲自回帖 | lukasschwab | 「这是我用手指头写的」 |
| 一手体感：Claude 没坑过我 | littlecranky67 | 那一次失误抵得上半年生产力吗 |

## 总体情绪

这篇博客最狠的地方不是那张图，是那张图后面的一句话：Anthropic 的 API「不是按平台定价的」。评论区把这句话读成了两种完全不同的意思。一种读法是纯商业的：同一家公司、同一批 token，零售走补贴的订阅、大客户走原价，差价就是毛利——所以结论只是「别按 API 价买单，去谈订阅，或者换供应商」。另一种读法是政治性的：贴了半年补贴、把人养成习惯，突然收紧限制、关掉入口，那份价目表只是最后一张账单。

而方法论那一层始终没被说服。文章把对数轴换成线性、把模型换成供应商、把成本换成每任务，看起来很严谨，但每一步都引入了新的口径争议——「任务」是什么、token 该怎么折算、基准能不能代表你手头那个烂摊子。seizethecheese 拿自己的每任务成本数据做出相反结论，somerandom2407 拿真实代码库做出相反结论，BeetleB 干脆不信那张图本身。所以到结尾，249 条评论其实没有统一的价格答案，只统一了一件事：Anthropic 的订阅额度是全网最被低估的生产资料。

最扎人的其实是那句「我以前也一样，但让 Claude 接管了半年的 SSH 会话，它一次都没把我坑了」——所有人都同意切换成本比想象中小，难的是相信下一个供应商不会在半年后也改一次规则。价目表可以算，信任算不了。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Don't Pay Claude API Rates（主帖，544 分 / 249 条评论） | <https://news.ycombinator.com/item?id=50971112> |
| 2 | 作者博客：Don't Pay Claude API Rates（2026-12-15） | <https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html> |
| 3 | Artificial Analysis Intelligence Index（原文引用的元基准） | <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index> |
| 4 | Artificial Analysis：每任务 token 用量（原文「token 数差异」出处） | <https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index?&eval-token-usage=score-vs-output-tokens-per-task#token-usage> |
| 5 | OpenRouter 模型价格对比（$40/M 输入、$8/M 输出） | <https://openrouter.ai/compare/anthropic/claude-fable-5.2/google/gemini-4-carbon/openai/gpt-6.3-astra> |
| 6 | Vals Index（原文脚注提到的另一套指数） | <https://www.vals.ai/benchmarks/vals_index?log=off&models=all> |
| 7 | agentduel 每任务成本榜（评论区反驳引用的数据） | <https://agentduel.com/leaderboard> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 544 分 / 249 条评论，2026-12-20 03:58 UTC 入库 115 条，其中顶层评论 14 条）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中 Intelligence Index、每任务成本口径、$40/M 输入与 $8/M 输出的单价、0.25–25 美元预算区间、Fable 5.2 的 +0.74 int / 4.3× 价格、Sonnet 5.5（high）对应 GPT-6.3 Sol（max）的 +20 int / 便宜 38%、以及三条结论与三条脚注（补贴与真实推理成本、订阅才是亏损领导者、模型专门化与 Vals Index）均来自作者博客原文；评论区的每任务成本数字（Opus $2.08、Neon $1.54、Astra $2.65）来自评论者 seizethecheese 所引的 agentduel 排行榜。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
