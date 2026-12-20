---
layout: post
title: >-
  把 Anthropic 挡在门外：一份 19 条 IP 的名单和 380 条反对意见
date: 2026-12-21
hn_id: 50976255
categories: [articles]
excerpt: >-
  一个仓库把 Anthropic 的 5 个 ASN 与 19 条 IP 段写进 nftables 和 Cloudflare 规则。
  HN 上 911 分、380 条评论争的却不是规则怎么写，而是只封 Anthropic 不封 OpenAI 算什么。
tagline: >-
  名单上只有 Anthropic：这既是它诞生的理由，也是它最大的争议。
---

> 来源：HN 讨论主帖 [Block Anthropic traffic from your websites](https://news.ycombinator.com/item?id=50976255)（发稿时 911 分 / 380 条评论，2026-12-20 12:37 UTC 上线），外链为 GitHub 仓库 [LEXUGE/robotic](https://github.com/LEXUGE/robotic)（README 与规则文件抓取成功）。
>
> 归档快照：主帖与评论于 2026-12-20 16:58 UTC 入库，入库 100 条评论（原始 380 条，归档侧按互动量筛选，非全量）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段原样保留，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 20 日 11:23 UTC，GitHub 上多了一个仓库：LEXUGE/robotic，描述一句话写完——Block known Anthropic source networks。一个半小时后主帖上线，标题 Block Anthropic traffic from your websites。到抓取时，主帖 911 分、380 条评论，仓库 313 星、4 个 fork、1 个未关闭的 issue。仓库一共 9 个文件，其中没有 LICENSE。

工具本身很小，做的是一件很具体的事：把 Anthropic 的来源地址从你的服务器访问里摘掉。两条落地路径。

一条是 nftables。`anthropic.nft` 由 `data/anthropic.json` 生成，结构是 `table inet block_anthropic`，两个 set：`source_ipv4` 塞 17 条 IPv4、`source_ipv6` 塞 2 条 IPv6；链挂在 input 上，`type filter hook input priority -10; policy accept;`，命中即 `counter drop`。文件开头先 `add table inet block_anthropic` 再 `delete table inet block_anthropic`，所以重载时只替换这一张表，机器上其他 nftables 表不受影响。流程是先 `sudo nft --check --file anthropic.nft` 验语法，再 `sudo nft --file anthropic.nft` 生效；持久化则把文件拷到 `/etc/nftables.d/anthropic.nft`，在主配置里 include；卸载是 `sudo nft delete table inet block_anthropic`。

另一条是 Cloudflare。可以把 `cloudflare/rule-inline.txt` 整段贴进 WAF 自定义规则的 Expression Editor，动作选 Block；也可以建账号级自定义 IP 列表 `anthropic_sources`，用 `cloudflare/sources.csv` 导入，再配 `cloudflare/rule.txt`。规则本体很短：ip.src.asnum in {4167 60808 399358 400243 401551} or ip.src in $anthropic_sources。README 提醒三件事：CSV 导入只增不删，撤下的地址得手动清；列表配额看套餐；inline 规则超长就退回列表版。

名单本身有明确来路。`data/anthropic.json` 的 schema_version 是 1，updated_at 是 2026-12-20T12:01:20Z，记着四个来源：ARIN RDAP 的实体 AP-2440、ARIN 的 autnum 页、RIPE Stat 的 announced-prefixes（参数 min_peers_seeing=10）、claude.com 的爬虫清单 bots.json（创建时间 2026-12-19T23:26:35Z），以及 platform.claude.com 的 API IP 文档。AP-2440 这个实体在 RDAP 里挂着组织 handle ANTHR5-ARIN，名字就是 Anthropic；它名下 5 个 ASN（4167、60808、399358、400243、401551）在 ARIN 的注册名统一是 AP-2440-xxxx，其中 4167 登记于 2026-03-03、60808 登记于 2026-04-08。从 ASN 反查回来的前缀有 4 条：209.249.57.0/24、160.79.104.0/23、2607:6bc0::/48、2607:6bc0:11::/48。再加上爬虫与服务地址，明文名单 `data/ips.txt` 一共 19 条。`data/update.py` 用 Python 3.10+ 加 curl 抓取刷新，且拒绝非公网或过宽的前缀（IPv4 短于 /8、IPv6 短于 /12 一律报错）；仓库里还有一个 GitHub Actions 定时任务，每周一 03:17 UTC 跑一次更新并提交。

动机写在 README 的 Why This Exists 段，来源是另一个仓库 the-shop/mitnc（MIT + NO CLAUDE License）：2026 年 12 月 18 日，Anthropic 宣布从下一代 Opus 起阻止公开用户做 LLM 预训练研究（预训练数据、tokenizer、模型架构、优化器、scaling，所有尺寸），并限制已发布模型的 AI 研发能力，内部研究模型不受限。README 的结论是一句话——公开的构建者不该把自己的代码、研究、benchmark 和文字捐给一家限制公众 AI 研发、却让自己内部模型不受限的实验室。

911 分、380 条评论里，几乎没人讨论 nftables 语法。真正在吵的是三件事：为什么名单上只有 Anthropic、封了到底有没有用、以及被 AI 引用对站长到底是好事还是坏事。仓库自己的 issue 区也收到了同类质疑，issue #2 的标题很直接：这个项目除了博 popularity 之外没有明确目标，是 virtue signaling。

## 讨论焦点

### 一、为什么只封 Anthropic

最早跳出来的是一个反问。

> "Why block Anthropic and not OpenAI?" — Yajirobe [c:50976661]
> （译文：为什么封 Anthropic 而不封 OpenAI？）

这一问几乎出现在每一个相关讨论的开头，而且往往没有人直接回答。有一个说法把它归到「大家都做，凭什么单挑一个」的逻辑上。

> "Most people can walk and chew bubble gum. There&#x27;s no need to single one out for something they are all doing" — Larrikin [c:50977722]
> （译文：大多数人都是边走边嚼口香糖的。没必要因为大家都在做的事，单挑一个出来。）

也有人指出这批帖子本身的分布就有问题。

> "Huge flood of anti-anthropic posts these past couple days on hn, which inexplicably spares OpenAI the same criticisms.<p>As far as I&#x27;m concerned both of them can go fuck themselves." — andrepd [c:50978129]
> （译文：HN 上这几天冒出一大波反 Anthropic 的帖子，却莫名其妙地放过了 OpenAI，同样的话一句都没挨着说。<p>就我关心，两家一起滚蛋才好。）

另一种解读更功利：不是双标，是排期。

> "Sure, but OpenAI is on the verge of bankruptcy already while Anthropic is the dominant player, so the public enemy is clear at that point, we can fight OpenAI again later if needed." — stymaar [c:50976811]
> （译文：当然，不过 OpenAI 已经在破产边缘，而 Anthropic 是主导玩家，所以眼下的公敌很明确，OpenAI 以后再收拾也不迟。）

### 二、Anthropic 的道德高地：是原则，还是营销

支持封禁的人把理由指向 Anthropic 自身的行为——尤其是它在 12 月 18 日那次公告里，一边限制公众做 AI 研发，一边让自己的内部模型不受限。

> "Anthropic is currently unpopular because they branded themselves as a moral authority on AI-centric issues, but now many people are surprised that this may have been just marketing, and that they are actually acting purely out of self-interest.<p>As such, people would like to punish them for subverting their expectations.<p>It sounds like you are not the target audience." — throwaway132448 [c:50976409]
> （译文：Anthropic 现在不受欢迎，是因为他们在 AI 相关议题上把自己包装成道德权威；现在很多人意外地发现这可能只是营销，他们其实完全出于自身利益在行事。<p>所以人们想惩罚他们，把他们的预期掀翻了。<p>听起来你不是目标受众。）

同一个方向上更完整的一份判断是：Anthropic 的道德姿态本身就是策略的一部分。

> "There is a perception that ANT was enforcing moral standards.<p>Another perception is that ANT has been pursuing a strategy of regulatory capture, and that a false moral high ground were a part of this.<p>6 months ago the former view prevailed. Now, I would say the latter." — OrvalWintermute [c:50978644]
> （译文：一种看法是 ANT 在执行道德标准。<p>另一种看法是 ANT 一直在推进监管俘获，虚假的道德高地只是其中一环。<p>六个月前前一种看法占上风；现在我会说是后一种。）

同一条评论里还有更重的后半句：Anthropic 的新条款对开源哲学和围绕通信的社会契约来说又黏又刺眼（leechy and repugnant），所以它比竞争对手更糟。

最不留情面的一句是这样：

> "I think it&#x27;s well understood that OpenAI is poisoned by dishonest, venal and self-serving leaders. That is the norm for corporate America.<p>There is something different and uniquely insidious about Anthropic. It is not so much that Anthropic was poisoned, but rather: Anthropic is the poison." — leventhorizon [c:50978581]
> （译文：我认为大家都明白，OpenAI 是被不诚实、贪婪、自利的领导者带坏的，这在美国公司里是常态。<p>但 Anthropic 有某种不一样、格外阴险的东西。与其说 Anthropic 被毒化了，不如说：Anthropic 就是那剂毒药。）

### 三、反过来问：谁说他们一定错了

讨论里也有一条明确的反向线索：把 Anthropic 当成唯一罪人，本身也可能是错的。

> "How are you so sure Anthropic is not right?" — natch [c:50978195]
> （译文：你怎么这么确定 Anthropic 是错的？）

同一位读者把话说完：

> "People say things (scary headlines) all the time. Do we just believe anything that is said now?<p>I mean, it&#x27;s interesting, for sure, to see how science and technology advancement is changing radically, but demonizing companies involved is not going to stop it." — natch [c:50978241]
> （译文：人们一直在说事，尤其是那些耸人听闻的大标题。现在我们说什么都信吗？<p>我的意思是，看科学与技术的推进方式被彻底改变当然有意思，但把涉事的公司妖魔化，不会让这件事停下来。）

另一个人把程序理顺了：先让人把理由摆出来，再判断。

> "They are free to present those reasons to us, and make their case for why they think their opinions are best. Then, having listened to their arguments, we judge if they are right.<p>Until then, they are wrong. &quot;Maybe they have reasons&quot; doesn&#x27;t itself count as a reason. So far they&#x27;ve only presented bad reasons and pretexts." — ImPostingOnHN [c:50978594]
> （译文：他们完全可以把这些理由摆出来，向我们论证为什么他们认为自己的意见最优。然后我们听完他们的论证，再判断他们是否正确。<p>在那之前，他们就是错的。「也许他们有理由」本身不算理由。到目前为止他们只拿出了糟糕的理由和托词。）

还有一个更冷静的观察，指向的是舆论机制本身。

> "When OpenAI follows suit, there won&#x27;t be a news article and you won&#x27;t know it. People get outraged about what the news tells them to get outraged about, not about companies and other entities that actually transgress their morals." — dotancohen [c:50978352]
> （译文：等 OpenAI 也这么做的时候，不会有新闻报道，你也不会知道。人们只会对新闻让他们愤怒的事发怒，而不会对真正越界的公司或机构发怒。）

### 四、封了到底成不成：IP 会换，门锁只挡诚实人

技术侧的共识比政治侧冷得多。

> "I think you are fighting an uphill battle. There must be better ways than implementing a solution where nobody wins." — amelius [c:50976765]
> （译文：我认为你是在打一场逆风战。一定有更好的办法，而不是做一个谁都不赢的方案。）

反驳立刻跟上，而且指出了「谁都不赢」这个说法本身的问题。

> "You don’t have to use it on your website? If the author wants to fight the battle, let them.<p>What do you mean by “nobody wins”? They don’t want Anthropic accessing their website, so they win. Or do you mean that Anthropic will trick their blocker and bypass it anyway." — rdtsc [c:50977216]
> （译文：你又没规定非得在自己网站上用？作者想打这场仗就让他打。<p>你说的「谁都不赢」是什么意思？他们不想让 Anthropic 访问自己的网站，所以他们赢了。还是说你的意思是 Anthropic 会骗过拦截器、照样绕进来？）

被更多人引用的是关于长期有效性的判断。

> "I understand that feeling, the problem is that blocking will likely not succeed long term as nothing stops companies from just getting new IP address ranges or use other methods to access it. And they are indeed data hungry" — pheggs [c:50977209]
> （译文：我理解那种心情，但问题在于封禁长期看多半不会成功——没有任何东西能阻止一家公司直接拿到新的 IP 段，或者换别的访问方式。而且他们确实对数据饥渴。）

由此引出这句关于公平性的判断。

> "Agreed. For parent to say &quot;nobody wins&quot; completely misses the point. My concern is how many proxy networks Anthropic is currently abusing to their advantage. This feels to me like a common door lock really only designed to keep honest people out.  Anthropic isn&#x27;t an honest player in the market." — windexh8er [c:50977351]
> （译文：同意。父评论说「谁都不赢」完全没说到点子上。我担心的是 Anthropic 现在在滥用多少代理网络来给自己行方便。这在我看来就是一把普通门锁，而且只被设计来把诚实的人挡在门外。Anthropic 在市场上不是一个诚实的玩家。）

### 五、ASN 级封禁的误伤：$5 的 SIM 卡

`anthropic.nft` 把 drop 挂在 input 链上，不区分来者是谁。有人立刻算起了误伤成本。

> "But a SIM card is $5. Will you block the whole networks of T-Mobile and Verizon?<p>2&#x2F;5" — mitxela [c:50977615]
> （译文：可是一张 SIM 卡才 5 美元。你打算把 T-Mobile 和 Verizon 的整个网络都封掉吗？<p>2/5）

（那个 2/5 是原文自带的评分。）

另一个问题更关键：用户主动发起的请求会不会被一起拦掉。

> "Does this block user-initiated fetches too, or just the training crawler? Seems like ASN-level blocking would hit both." — waffle_0 [c:50977808]
> （译文：这个也拦用户主动发起的抓取吗，还是只拦训练爬虫？看起来 ASN 级别的封禁会两边都打到。）

按仓库的实现，命中 `source_ipv4` 与 `source_ipv6` 的入站流量一律丢弃，不问来意。训练爬虫和真人读者如果共用同一批地址段，走的是同一条规则。

### 六、被 AI 引用，是收益还是损失

反对封禁的理由很朴素。

> "why would i want that? I want AI to find my content so it gets recommended to people" — holyknight [c:50976361]
> （译文：我为什么要那个？我希望 AI 能找到我的内容，这样它才能被推荐给更多人。）

反对者的理由则是内容被抽走、被转述、作者消失。

> "For people like me who prefers organic users visiting my site, seeing LLM storing my content and passing it to the end users as its own is annoying. It drives people away from my site. People would never know about who wrote it and the majority of them won&#x27;t bother checking the source." — trungto [c:50976459]
> （译文：对像我这样更希望有真实用户来我站点的人来说，眼睁睁看 LLM 存下我的内容，再当成它自己的东西转手给终端用户，很烦。这会把人赶离我的站点。人们永远不会知道是谁写的，而且大部分人也不会去查来源。）

最实际的方案不是封，而是让模型好好标注来源。

> "I would want Claude to be upgraded so that if it does this, it properly references it&#x27;s source." — ChocolateGod [c:50976458]
> （译文：我希望 Claude 升级一下：如果它要这么做，那就好好标注来源。）

而「AI 流量」到底算不算收益，有人给了一个干脆的判据。

> "If all you get is AI traffic with no users clicking, it is very much your win not wasting your resources by bots" — InsidiousWombat [c:50977065]
> （译文：如果你只得到 AI 流量、没有人点击，那不让机器人白白消耗你的资源，对你来说完全是赚的。）

也有人认为正确的姿势不是对抗而是接入。

> "It&#x27;s a new digital world, and if you want to make money online, you can&#x27;t rely on just having brochure-style informational dump websites.<p>You should be building things where these AI tools can source and recommend you, but your product gives the reader a reason to actually go to your website and interact with your product. Not just stop at the answer.<p>Example: AllTrails. They will show up for many different hiking queries, and the reader is encouraged to use their app and track your hike and log it and all sorts of other stuff, not just go to their website." — rob [c:50976591]
> （译文：这是个新的数字世界，如果你想在网上赚钱，就不能只做那种宣传册式的信息堆砌网站。<p>你该做的是那种 AI 工具能引用你、推荐你，同时你的产品又让读者有理由真的来你站点动手用的东西，而不是停在答案就结束。<p>例子：AllTrails。他们会在各种不同的徒步问题上被引用，而读者被引导去用他们的 app、记录自己的徒步、做各种事，而不是只是访问一下网站。）

最极端的版本是全都封掉。

> "Yep if I was starting a website today, the first thing I&#x27;d do is block traffic from Amazon, Google, Microsoft, Anthrophobic, OpenSI, and CloudFlare. Folks be abusive as hell, in more ways than just ddos but that alone is enough for me to justify the block." — NewJazz [c:50978452]
> （译文：没错，如果我今天新做一个网站，第一件事就是封掉来自 Amazon、Google、Microsoft、Anthropic、OpenAI 和 CloudFlare 的流量。这帮人糟透了，招式远不止 DDoS，但光是这一条就足够让我把封禁说得过去。）

（原文里的 Anthrophobic 与 OpenSI 就是把 Anthropic、OpenAI 打错了两个字母。）

### 七、绕道、替代方案与工程细节

名单只覆盖直接来源，绕路是现成的。有人第一时间想到 archive.org。

> "I’m all in favor, but wouldn’t you have to block the archive.org bot as well, otherwise Anthropic will just fetch it from there?" — microtonal [c:50977480]
> （译文：我完全赞成，但你是不是还得把 archive.org 的爬虫也封了，不然 Anthropic 从那儿取就行了？）

反驳的角度是：能做的做了就有意义，间接路径本来就管不住。

> "Let them. archive.org can block them the same way if they want to." — Brian_K_White [c:50977779]
> （译文：随他们去。archive.org 想封，也可以照样封。）

至于封禁是否有效，还有人提出了一条完全相反的路子。

> "@catab in my opinion, instead of blocking the agents, you should feed false&#x2F;wrong information to AI agents that misbehave, which would be much more effective than blocking them" — pheggs [c:50976879]
> （译文：@catab，在我看来，与其去封 agent，不如给那些不守规矩的 AI agent 喂错误信息，这比封它们有效得多。）

同一位读者把这条路线的成立条件列了出来。

> "well, in order for it to be effective it should have three things:<p>1. it must not easily be distinguishable from true facts, which means it can not originate from something that has SynthID or similar or be obviously false" — pheggs [c:50977015]
> （译文：好，那么要让这条路有效，它得满足三个条件：<p>1. 它不能容易被与真实事实区分开，也就是说它不能来自带 SynthID 之类水印的东西，也不能明显是假的。）

另外两条他没截进这段引文：规则要写清楚，让 AI 公司知道满足什么条件才不会收到假信息；以及要有足够大的采用规模，否则不起作用。

工程侧的反馈更具体，直接指向托管环境的限制。

> "Maybe add a way to directly convert&#x2F; export the data into .htaccess block rules for Apache (and similar for nginx too). Useful when your sites are hosted with a cheaper webhoster where you only have limited access to things." — binaryturtle [c:50976954]
> （译文：也许可以加个功能，把数据直接导出成 Apache 的 .htaccess 屏蔽规则（nginx 也同理）。这在站点托管在便宜主机、权限有限的时候特别有用。）

帖子的第一条评论里，一位自称作者的人现身，还顺带推荐了另一个 GPL 项目。

> "Hello!<p>(Full disclosure: I am the author. No AI used to create this post. No AI used to create AI-drop.)<p>Or use AI-drop (GPL) and block all misbehaving crawlers." — catab [c:50976340]
> （译文：你好！<p>（完全披露：我是作者。这篇帖子没用 AI，AI-drop 也没用 AI。）<p>或者用 AI-drop（GPL），它能屏蔽所有不守规矩的爬虫。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 只封 Anthropic 不公平 | Yajirobe | Why block Anthropic and not OpenAI? |
| 大家都做，别单挑 | Larrikin | 大多数人边走边嚼口香糖 |
| 放过了 OpenAI | andrepd | 这几天全是反 Anthropic 的帖子 |
| 现在打 Anthropic 划算 | stymaar | OpenAI 快破产了，公敌明确 |
| 道德权威只是营销 | throwaway132448 | 他们其实只顾自己利益 |
| 监管俘获路线 | OrvalWintermute | 虚假道德高地只是其中一环 |
| Anthropic 就是毒药 | leventhorizon | 不是被毒化，是它本身是毒药 |
| 得先听对方论证 | natch | 你怎么这么确定 Anthropic 错了 |
| 反对比新闻更滞后 | dotancohen | OpenAI 跟进时不会有新闻 |
| 封禁是逆风战 | amelius | 谁都不赢的方案 |
| 封锁方已经赢了 | rdtsc | 他们不想让 Anthropic 访问就成了 |
| 长期无效，换 IP 就行 | pheggs | 公司换新 IP 段就能绕过去 |
| 只挡诚实人 | windexh8er | 一把普通门锁 |
| 误伤真人用户 | mitxela | 一张 SIM 卡才 5 美元 |
| 用户请求也拦 | waffle_0 | ASN 级封禁两边都打 |
| AI 流量是收益 | holyknight | 我希望 AI 找到我的内容 |
| 抽走内容赶走读者 | trungto | 它会把人赶离我的站点 |
| 要引来源而不是封 | ChocolateGod | 让 Claude 好好标注来源 |
| 没有点击就是白赚 | InsidiousWombat | 不让机器人耗资源就是赚 |
| 该顺着 AI 走 | rob | 做 AI 会推荐、用户会动手用的产品 |
| 干脆全都封 | NewJazz | Amazon、Google、CloudFlare 都封 |
| archive.org 是绕路 | microtonal | 得连 archive.org 的爬虫一起封 |
| archive.org 不必封 | Brian_K_White | 想封让他们自己封 |
| 喂假数据更有效 | pheggs | 与其封 agent 不如喂错信息 |
| 要 .htaccess 导出 | binaryturtle | 便宜主机权限有限 |
| 这帖子没用 AI 写 | catab | 帖子和 AI-drop 都没用 AI |

## 总体情绪

这场讨论最后没有变成一份技术评审，倒像一次针对 Anthropic 的公开审判：名单上只有它这一件事，比 nftables 规则本身更能解释那 911 分。有人把它读成对 12 月 18 日公告的反击，有人读成彻头彻尾的双标，还有人只是看不惯那种先把自己立成道德标杆、再去限制别人的做派。也有人始终盯着另一件事：真正的对手在名单外面，而 HN 的愤怒只跟着新闻走。

技术侧的判断更冷。ASN 级的封锁对训练爬虫有效，对其他访问路径几乎无效——换 IP 段、用代理、从 archive.org 取，都是现成的绕过方式，误伤的却是同一批地址里的真人读者。所以这个仓库真正的产出可能不是那份防火墙规则，而是把一个问题摆到了台面上：既然 Anthropic 有权决定谁能拿它的模型做研究，站长凭什么不能用同一套逻辑决定谁能访问自己的服务器。

封住 19 条 IP 段不难，难的是名单上出现第二家公司之前，先解释清楚为什么只有它进了名单。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Block Anthropic traffic from your websites（主帖，911 分 / 380 条评论） | <https://news.ycombinator.com/item?id=50976255> |
| 2 | GitHub 仓库 LEXUGE/robotic（规则文件与数据原文） | <https://github.com/LEXUGE/robotic> |
| 3 | MITNC-1.0 仓库（README 引用的动机来源） | <https://github.com/the-shop/mitnc> |
| 4 | AI-drop（帖内自荐的同类工具，GPL） | <https://rocketgit.com/user/catalinux/ai-drop> |
| 5 | ARIN RDAP 实体 AP-2440（Anthropic 的 ASN 归属） | <https://rdap.arin.net/registry/entity/AP-2440> |
| 6 | Anthropic 爬虫 IP 清单（仓库数据源之一） | <https://claude.com/crawling/bots.json> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 911 分 / 380 条评论，入库 100 条；2026-12-20 16:58 UTC 入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段原样保留，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中仓库侧数据（5 个 ASN、19 条 IP 段、nftables 规则、Cloudflare 表达式、每周一 03:17 UTC 的更新定时任务、313 星与 4 个 fork）取自仓库文件与 GitHub 公开接口，抓取时点为 2026-12-20 17:03 UTC；ARIN RDAP 实体 AP-2440 的组织 handle 为 ANTHR5-ARIN，名称为 Anthropic。Anthropic 2026-12-18 公告（Expanding our safeguards on AI research）的内容转述自该仓库 README 引用的段落，本站未另行抓取 Anthropic 官方博客正文。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。封禁特定网络来源属于各站点运营者自己的合规与商业判断，本文不构成任何操作建议。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
