---
layout: post
title: >-
  Opus 5.6 默认留 30 天：Anthropic 把「零留存」变成了一场采购谈判
date: 2026-12-23
hn_id: 51009951
categories: [articles]
excerpt: >-
  官方说法是留存 30 天只为抓跨会话攻击，评论区看到的是「自家 API 默认把你的代码留 30 天」。真正疼的也不是订阅用户，而是把 API 从 Anthropic 搬走的那批人——以及同一天上线的 OpenRouter Verified ZDR。
tagline: >-
  Anthropic 解释为什么 Opus 5.6 必须留存 30 天：为了抓住那些看起来人畜无害的请求。
---

> 来源：HN 讨论主帖 [Claude Opus 5.6 requires data retention by default](https://news.ycombinator.com/item?id=51009951)（发稿时 618 分 / 265 条评论，2026-12-22 17:21 UTC 上线），外链为 Anthropic 官方更新日志 [Claude Opus 5.6 and data retention](https://claude.com/changelog/claude-opus-5-6-data-retention)（正文抓取成功，归档 2202 字符）。本篇为集群模式，纳入同主题（数据留存 / ZDR）候选池中另一篇 active 且未成文的帖子：[OpenRouter Introduces "Verified ZDR"](https://news.ycombinator.com/item?id=51012951)（328 分 / 144 条评论，2026-12-22 20:33 UTC 上线，下文标 `[thread 2]`）。
>
> 归档快照：主帖与评论于 2026-12-23 01:06 UTC 入库，入库 107 条评论（原始 265 条，归档侧按互动量筛选，非全量）；thread 2 同批入库 100 条（原始 144 条，非全量）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 21 日，Anthropic 在更新日志里放了一篇标题平淡的说明：《Claude Opus 5.6 and data retention》。正文第一句就把边界划清：消费级套餐没有变化，Claude Free、Pro、Max、Ultra 全部照旧，包括 Claude Code。真正有变化的是 Opus 5.6 在 Claude Platform 上的留存规则：企业客户如果走 Claude Platform，或走与 Anthropic 及其合作方有关系的云平台，仍可用零数据留存（ZDR）；而自助开通 Claude Platform 的用户，Opus 5.6 默认带留存——数据由 Anthropic 或你的云厂商保存 30 天，到期删除，仅限定的例外情形除外。12 月 22 日又补了一版更新，官方说明是「澄清了影响范围并补充了细节」。

留存的官方理由是安全，不是训练：Anthropic 写明，留存能让他们识别并打断那些跨多次会话展开的复杂攻击——单独看每一次请求，它都像无害的。文中同时保证，未经商业客户明确许可，他们不用商业客户的数据训练 Claude。但客户自己也常有法律、合同或内控要求，不允许外部厂商保存数据，于是 Anthropic 抛出了 EFS（Enterprise Frontier Safeguards）：客户自己加密并存放数据，Anthropic 的自动化系统只做滥用监控，Anthropic 的人和云厂商的人都碰不到你的输入输出。官方建议客户实施 EFS，但对 Opus 5.6 并非强制。还没有客户团队的司，则被指向一个 Verification Portal 去申请 ZDR。

把这篇说明放到 HN 上之后，点火的是「自助用户默认留存」这半句。发稿两小时不到 618 分，评论数一路冲过 265 条。评论里最尖锐的追问只有一个词：为什么。更要命的是几个具体细节的叠加——公告最初版本甚至没写留存多久，是 12 月 22 日的更新才补上的；Opus 5.6 恰好是当周最受关注的新旗舰；护栏话题还悬在上一轮讨论里没散。讨论迅速分裂成两条线：一条说留存 30 天在 API 时代是常识，吵的是细节；另一条说的是采购——把公司的代码默认交给一家「什么都可能定义为危险」的公司审核，这事过不了法务。

同一天晚上 20:33 UTC，第三方路由器 OpenRouter 发布了 Verified ZDR：一层新的零留存门槛，首日覆盖 127 个模型。两条路可以拿到这个标记——要么通过独立审计（每季度一次，对照 OpenRouter 自己的 ZDR 定义，Modal 是第一家），要么通过 Stripe 的供应商安全评估（Google Vertex、Amazon Bedrock、OpenAI 走这条路）。审计由供应商直接付钱给审计机构，OpenRouter 不收审核费与上架费，但完整报告会同时送到 OpenRouter；审计方须披露过去 24 个月里与供应商的其他付费关系。除此之外，OpenRouter 对所有端点持续跑金丝雀测试，需要硬件级隔离的还有跑在硬件飞地里的 `:tee` 端点。定义写得很细：不落持久存储、不进日志/追踪/指标/崩溃转储、不用于训练评估微调或人工复核，任何被允许的例外（比如法律要求的滥用留存）必须写明期限并显示在端点上。

于是这周的图景有点讽刺：旗舰模型默认开启留存的同一天，市场上正在热卖「可验证的不留存」。

## 讨论焦点

### 一、「为什么？」——一个词就能概括的信任崩塌

讨论的前十分钟基本只有同一个问句在回响。

> "But ... _why_?" — ethagnawl [c:51010107]
> （译文：可是……为什么？）

> "hehehe ... it&#x27;s pretty obvious, no?" — vb-8448 [c:51010127]
> （译文：嘿嘿……这不是很明显吗？）

有人给出了这个问句最坏的答案。

> "evidence to be used against you in a court of law" — micromacrofoot [c:51010163]
> （译文：在法庭上被用来当作对你不利的证据。）

失望的人并不觉得这只是一次政策失误，而是一整段关系的清算。

> "How do go from being a favorite with a loyal following and do so many things in a short period of time to lose all that good will?<br>Always amazing seeing defeat snatched from the jaws of victory." — WhitneyLand [c:51010144]
> （译文：一个有忠实拥趸的宠儿，怎么能在这么短的时间里做了这么多事，就把所有好感败光？<br>眼看胜利被从嘴边夺走，总是很惊人。）

> "Is Anthropic intentionally speedrunning into irrelevance? Do they really think they&#x27;re so unique that they can do anything they want? Thank god there&#x27;s competition." — jrg_ [c:51010154]
> （译文：Anthropic 是在故意速通到无关紧要吗？他们真以为自己独特到可以为所欲为？感谢上帝还有竞争对手。）

也有人把这看成一场公关事故，而不是价值取向的转向。

> "I wonder what the plan here is from a public relations perspective. Drop all the bad changes on users at one time and hope everyone forgets in a month or two?" — AlexandrB [c:51010156]
> （译文：我好奇从公关角度看这步棋是怎么想的。把所有糟糕的改动一次性砸给用户，然后指望大家一两个月后就忘了？）

### 二、30 天：留存的到底是什么

最实际的疑问是：留存的到底是什么数据，用来做什幺。有几位读者把它和「训练」严格区分开。

> "Data retention is not necessarily &#x27;used for training&#x27;, is it? If I am using Claude Code &#x2F; App I wonder, what is really the difference? My conversations are stored there anyway." — _ink_ [c:51010443]
> （译文：数据留存不一定是「用来训练」的吧？如果我用的是 Claude Code／App，我想知道到底有什么区别？我的对话反正都存在那儿。）

同一串追问里，更悲观的版本把「匿名化后再训练」这条路也算上了。

> "It might not be used for training, it might be used for &quot;safety&quot;, it might be &quot;synthesized&quot; in a lame attempt to anonymize it, and then synthesized versions of private chats maybe do get used for training specific or general parts of the system." — j45 [c:51011840]
> （译文：它可能不是用来训练的，可能被用于「安全」，可能为了匿名化而「被合成」了一下，然后私聊的合成版本可能真的会被拿去训练系统的某些部分——或者整个系统。）

另一批人质疑的是这份公告本身：留存的期限、范围，一句都没说清。

> "Was this part of the original announcement?<br>It sounds like the context of opting out of training on your data keeps needing to be double checked more and more often." — j45 [c:51010224]
> （译文：这属于原始公告的一部分吗？<br>听起来，「退出用你的数据训练」这个前提需要被反复确认的次数越来越多了。）

> "This is wild, it doesn&#x27;t say how long it will be retained for?" — j45 [c:51010366]
> （译文：这太离谱了，它压根没说会留多久？）

而当日晚些时候更新的公告补上了「30 天」，于是有了这样一句不咸不淡的确认。

> "It&#x27;s easy enough to refer to the 30 days, if it&#x27;s 30 days." — j45 [c:51011845]
> （译文：如果是 30 天的话，提到 30 天就够容易了。）

还有人说这不是新事，只是这回轮到了旗舰。

> "'This was already the case for Mythos, it was a safe bet that they&#x27;d apply it to Opus 5.6 as well" — nightpool [c:51010476]
> （译文：「Mythos 早就是这个情况了，他们把同样的规则套到 Opus 5.6 头上只是十拿九稳。」）

### 三、「为了防止恶意行为」——这句辩解本身成了靶子

官方给出的留存理由只有一条：安全。评论区对这条理由的分歧，比对 30 天这个数字的分歧更大。

> "Guys it&#x27;s to prevent malicious activity" — ankshilp [c:51010191]
> （译文：各位，这是为了防止恶意行为。）

这句辩解立刻被抓了字眼。

> "I think you had a few extra words slip into your reply - specifically, &#x27;to prevent&#x27; there in the middle." — k0dyn [c:51010450]
> （译文：我觉得你的回复里不小心多滑进去几个词——具体说，是中间那个「防止」。）

> "This does nothing to prevent malicious activity after the fact. The &quot;bad guys&quot; don&#x27;t care about data retention." — altcognito [c:51010526]
> （译文：这对事后阻止恶意行为毫无用处。「坏人」才不在乎你留不留数据。）

> "Malicious as in anything Anthropic doesn&#x27;t like?" — Tepix [c:51010277]
> （译文：所谓恶意，是指任何 Anthropic 不喜欢的东西吗？）

> "What is the threat model?" — Seattle3503 [c:51013244]
> （译文：威胁模型是什么？）

还有一条更具体的猜测：留存的真实用途是防蒸馏。

> "It&#x27;s to help them combat distillation attacks." — varenc [c:51010339]
> （译文：这是为了帮他们对付蒸馏攻击。）

而更刺人的是这个组合：一个号称什么都可能算「危险」的模型，被要求把所有人的输入都留下来复查。

> "Funny requirement when the model won&#x27;t work on anything considered dangerous." — wolttam [c:51010043]
> （译文：当这个模型连被认为危险的事都不肯干的时候，要求留数据就挺可笑的。）

> "It&#x27;s those retroactive classification of what is &quot;dangerous&quot; you have to watch out for." — Avicebron [c:51010102]
> （译文：要提防的是那种事后才把某些东西归类为「危险」的做法。）

### 四、企业客户：真正的伤口在采购与法务

订阅用户吵得最凶，但讨论里被反复强调的是另一批人：企业。他们的痛点不是隐私，是合同。

> "my company spends a billion dollars on claude and we dont have access to fable because the data retention policy makes it impossible to turn on. i think enterprises can still get opus 5.6 with zero data retention, but this sort of policy is exactly the thing that would stop enterprise usage. it&#x27;s the most important thing for an enterprise user. it&#x27;s been a month since claude has been my model of choice, i lately use astra 6.3 or gemini neon. i don&#x27;t know if we will get opus 5.6" — rp- [c:51011055]
> （译文：我们公司在 Claude 上花了十亿美元，却因为数据留存政策开不了 Fable。我觉得企业还是能拿到零留存的 Opus 5.6，但这种政策恰恰会阻止企业使用——这是企业用户最要紧的事。一个月前 Claude 还是我的首选模型，最近我用的是 astra 6.3 或 gemini neon。不知道我们还能不能拿到 Opus 5.6。）

> "Corporate customers will very much care about forced data retention." — eloisant [c:51010831]
> （译文：企业客户会非常在意被强制的数据留存。）

现实派的回复则很冷静：企业会抱怨，但不会改行为。

> "They will care but they will do nothing to change it" — thatsabadlook [c:51012933]
> （译文：他们会在意，但不会为此做任何改变。）

理由也一点都不新鲜——研发 IP 外泄。

> "This depends very much on the corporation.<br>Plenty of very large multinational companies, are extremely paranoid about R&amp;D IP leaking. As are plenty of small ones in patent-sensitive industries." — moregrist [c:51012434]
> （译文：这非常取决于公司本身。<br>大量超大型跨国公司对研发 IP 外泄极度警惕，专利敏感行业里的小公司也一样。）

> "No, this is the sort of thing that founders post on slack about the week before Christmas. You do not want IP walking out the door." — micahcc [c:51010470]
> （译文：不，这正是创始人在圣诞前一周会在 Slack 上说的话。你不希望 IP 自己走出门。）

至于采购周期，另一条现实规律挡住了「用户要跑」的故事。

> "I imagine the bulk of enterprise AI spend was already locked in earlier in Q4." — neuronexmachina [c:51010310]
> （译文：我猜企业 AI 支出的大头在 Q4 更早的时候就锁定了。）

> "Enterprise spending is driven by individual preference. If the devs and the directors all hate your product for being sleazy and abusive it&#x27;s not going to go well in the long term." — mapontosevenths [c:51010605]
> （译文：企业支出由个人偏好驱动。如果开发者和高管都因为你的产品油滑、霸凌而不待见它，长期不会有好结果。）

### 五、用户在往哪走：Codex、Gemini 和开源权重

讨论里最具体、最不像情绪话的部分，是账户迁移。

> "I never thought I&#x27;d switch to OpenAI because Altman is just straight up sociopathic, but here we are. I canceled my Claude subscription today and moved to codex. This is temporary until there&#x27;s a viable alternative since I&#x27;m sure OpenAI will also engage in extremely anti-competitive, anti-user, anti-freedom behavior, but nothing tops Dario&#x27;s psychotic maneuvers into the abyss as of late." — unitedfirmware [c:51010095]
> （译文：我从没想过自己会因为「Altman 简直就是个反社会人格」而换到 OpenAI，但你看，今天我就退订了 Claude 转到 codex。这只是权宜之计，直到有可行的替代——我敢肯定 OpenAI 也会搞出极端反竞争、反用户、反自由的那一套，但比起 Dario 最近那些疯狂往深渊里冲的操作，还是差远了。）

> "I mean, why would you still use Anthropic&#x27;s models (and their malware agent harness) when they are openly admitting to using your data for spurious reasons (including potentially to building a competing software product that makes $$$) that is completely hostile towards you.<br>You have open weight models such as Qwen, DeepSeek, Inkling and Kimi that are just as good." — rvz [c:51010151]
> （译文：我的意思是，当 Anthropic 公开承认要用你的数据去做莫名其妙的事（甚至可能拿去开发跟你抢钱的产品）时，你为什么还要用它的模型（还有它那套恶意软件般的 agent harness）？<br>你有 Qwen、DeepSeek、Inkling、Kimi 这样的开源权重模型，好用程度一样。）

> "DeepSeek&#x2F;Kimi&#x2F;GLM hosted by a provider you trust is a good third option. Just scroll the list in openrouter, find one you feel comfortable with, then make an account directly with that provider<br>At least for implementation work. For planning, Anthropic and OpenAI still hold a considerable edge" — wongarsu [c:51010161]
> （译文：把 DeepSeek／Kimi／GLM 放在你信得过的 provider 上托管，是个不错的第三选项。在 OpenRouter 的列表里翻一翻，挑一个你觉得放心的，直接去那家 provider 开账号。<br>至少在实现层面是这样。做规划的话，Anthropic 和 OpenAI 仍然有明显优势。）

> "This. I&#x27;m moving my team off Claude and onto Gemini models" — nsbk [c:51010776]
> （译文：+1。我正把团队从 Claude 迁到 Gemini 模型上。）

> "Cancelling the subscription is dumb, subscriptions are probably loss leaders anyways.<br>Switch all the API rate usage to other oroviders if you want to hit them where it hurts. Use regular A&#x2F;B testing with different models to avoid vendor lock in." — happosai [c:51010533]
> （译文：退订订阅是很蠢的做法，订阅多半本来就是亏本赚吆喝。<br>想真正打疼他们，就把所有 API 用量切到别的 provider。定期用不同模型做 A／B 测试，避免被厂商锁定。）

> "You should switch to a third party harness to reduce the cost of switching. Gotta keep these companies honest (to the Almighty dollar)" — bagacrap [c:51010296]
> （译文：你应该换到第三方 harness 上，降低切换成本。得让这些公司老实点（为了那个万能的美元）。）

真正让讨论转向乐观的，是关于「护城河」的判断：他们没有。

> "The problem for all the labs is there is no moat at all and with many models being &quot;good enough&quot; at this point, it&#x27;s trivial to switch providers for any reason. Anthropic has just given people quite a few reasons." — vitaflo [c:51010507]
> （译文：所有实验室的问题是根本没有护城河，而如今很多模型都「够用」了，换 provider 现在对任何理由来说都是小事一桩。Anthropic 刚刚给了大家相当多的理由。）

> "There&#x27;s no network effect = no lock-in. Everyone has trained their models to support off-boarding from Claude Code to their harness. I don&#x27;t think switching costs will ever become higher, instead I think they&#x27;ll continue to decrease." — kakugawa [c:51010589]
> （译文：没有网络效应就没有锁定。大家都把自己的模型训练成支持从 Claude Code 迁到自己的 harness 上。我不认为切换成本会变高，恰恰相反，它会继续下降。）

至于新旗舰本身，一位刚续费的用户没给出多少热情。

> "I plan to cancel my subscription after the current billing period.<br>But using Opus 5.6 I don&#x27;t really notice any difference vs 5.5." — ferrouswheel [c:51010650]
> （译文：我打算等当前计费周期结束后退订。<br>不过用起 Opus 5.6，我真没觉得跟 5.5 有什么区别。）

### 六、「OpenAI 也这样」——责任不专属于 Anthropic

有一票人立刻指出：留存在这行不是 Anthropic 的专利。

> "Doesn&#x27;t OpenAI do the same thing? I saw a post on HN that indicated that data retention is on for certain Codex usages." — jadar [c:51010128]
> （译文：OpenAI 不也这么干吗？我在 HN 上看到一个帖子，说某些 Codex 用法是开着数据留存的。）

> "Lol<br>You&#x27;re kidding right?<br>OpenAI was destroying ZDR defaults before it was cool. Probably before anthropic was even born." — adverbly [c:51010167]
> （译文：哈<br>你在开玩笑吧？<br>OpenAI 早就在毁掉 ZDR 默认值了，比这玩意儿变时髦还早，大概在 Anthropic 出生之前。）

甚至有人翻出 OpenAI 被法院要求保留对话的旧账。

> "'Don&#x27;t know if they still are but at one point they were under court order to retain conversations" — joshheitzman [c:51014585]
> （译文：「不知道现在还算不算，但有一段时间他们被法院命令保留对话。」）

而选择迁移的人里，有一位把新东家和旧东家放在一起比：论好用程度，Gemini 已经追上来了。

> "I&#x27;m taking them at their word, and finding Neon to be my favorite model to work with. It&#x27;s just really pleasant. Not condescending, fast, speaks plain English rather than the pidgin English Opus speaks, and does a good and thorough job on just about every task." — SwellJoe [c:51010394]
> （译文：我姑且信他们的话，并且发现 Neon 是我最喜欢用来干活的模型。用起来非常舒服。不端着，速度快，说的是人话而不是 Opus 那种支离破碎的英语，而且几乎每件任务都做得又扎实又彻底。）

### 七、这是事故还是战略：PR 时间点、订阅收入和「不在技术圈」

讨论里还有一整条线在拆解「用户愤怒」这件事本身的可信度。

> "This is the first Anthropic release I&#x27;ve seen where 90% of the buzz is negative, despite the model being better.<br>I remember really enjoying Midjourney for months, until one day my normal generations were hit with the error &quot;your prompt was safe, but we think the image that was generated goes against our guidelines&quot;. I spent 0 seconds wondering what they meant and canceled my account, never looking back. This feels like that moment for me with Anthropic." — ceroxylon [c:51010253]
> （译文：这是我见过的第一个 90% 讨论都是负面、而模型明明更好的 Anthropic 版本。<br>我还记得自己曾经连续几个月很喜欢 Midjourney，直到某天我的常规出图被一条错误挡住：「你的提示词是安全的，但我们认为生成的图像违反我们的准则」。我花了 0 秒去弄明白那是什么意思，直接注销了账号，再也没回头过。对 Anthropic 来说，我觉得就是这一刻。）

> "I think we&#x27;re at a point that they don&#x27;t care. This is kind of a rug pull. Opinions of small users like us do not matter in the grand scheme of things. They have a very strict corporate strategy that they are following no matter what." — thaway7388 [c:51010495]
> （译文：我觉得他们已经到了不在乎的地步。这有点像是撤资跑路。像我们这种小用户的意见，在大局里根本不算数。他们有一套非常严格的战略，无论如何都会照着执行。）

> "This has already happened with them before twice lol. Sentiment shifts both ways fast" — weird-eye-issue [c:51010202]
> （译文：这在他们身上已经发生过两次了呗。舆论转向快得很，两边都快。）

而反方的一条判断，把矛头指向了订阅收入结构。

> "Yes real but no, not large enough imo. Most of the outrage is from solo, subscription users. Ant makes 79% of their revenue from not-subscriptions.<br>There was a blog post posted here a couple days ago that made a compelling case for Anthropic intentionally trying to shed subscription users with these recent moves, given they likely lose money on a lot of them. It also sets them up as the serious, responsible company which can make corporate buyers feel more safe using them." — drewbeck [c:51010460]
> （译文：愤怒是真的，但依我看规模不够。绝大多数愤怒来自个人订阅用户，Anthropic 79% 的收入并不来自订阅。<br>几天前这里有个帖子很有说服力地论证：Anthropic 近期这一连串动作是在故意甩掉订阅用户，因为他们在这大多数人身上是亏钱的；这同时也把他们包装成严肃、负责任的公司，好让企业买家觉得用起来更放心。）

至于「愤怒到底有多大」，判断分歧更直接。

> "Surely stock price is a bigger factor? As I said in another comment, I don&#x27;t think the backlash is very widespread outside of tech." — m4tthumphrey [c:51010298]
> （译文： Surely 股价才是更大的因素吧？就像我在另一个评论里说的，我不认为这波反弹在技术圈之外有多广泛。）

一条在节日期间观察亲戚的评论，把「用户」的边界划了出来。

> "- They’ve never heard of Anthropic, Claude, Dario or Sam Altman" — pixelready [c:51010679]
> （译文：- 他们从没听说过 Anthropic、Claude、Dario 或 Sam Altman。）

> "No one in corporate even understands this even less gives a shit, and they are the ones spending most" — hbcdbff [c:51010386]
> （译文：企业里没人真正搞懂这回事，更没人当回事，而他们恰恰是花得最多的那批人。）

也有人把这归到政府压力上。

> "Hard to tell what is coming from anthropic and what might be from government pressure.<br>But either way, this is a very Trump-esque way of destroying demand and relationships by seemingly intentionally sabotaging your self.<br>Strange seeing this pattern repeating itself." — adverbly [c:51010124]
> （译文：很难分清哪些是 Anthropic 自己的意思，哪些来自政府压力。<br>但不管是哪种，这都是一种非常「特朗普式」的做法：通过看似故意搞砸自己来毁掉需求和关系。<br>看着这个模式重复出现，很怪。）

> "Ah yes, the ol &quot;the govt is forcing me to do what I lobbied for&quot; defense" — bagacrap [c:51010271]
> （译文：啊对，经典的「政府逼我做自己游说过的事」式辩解。）

财务口径上，则有人算出了这条政策生效的时间点。

> "regarding b), i got a message about 2x usage on the 5.6 models at 6am MT through Jan 3<br>correlation doesn&#x27;t imply causality, but the timing is something" — The_Blade [c:51010493]
> （译文：关于 b)，我收到一条消息，说 5.6 系列模型从 MT 时间凌晨 6 点起额度翻倍到 1 月 3 日。<br>相关性不等于因果性，但时间点确实有点意思。）

> "I suspect there&#x27;s a huge chunk of subscribers who barely scratch the surface of the $20 plan. Folks who are using AI to design flyers, or automate document processing, can get a lot of value out of a small number of tokens. Coding is heavyweight in comparison." — StilesCrisis [c:51010995]
> （译文：我猜有相当大一部分订阅用户几乎没把 $20 套餐用满。那些拿 AI 做海报设计、或者把文档处理自动化的人，用很少的 token 就能拿到很大价值。相比之下，写代码是重负载。）

### 八、OpenRouter 的 Verified ZDR：谁来给「零留存」背书

同一天的另一条消息，恰好是这场争论的反面教材。

> "Very useful, though this should have been how it always was.<br>I was maintaining a list of ZDR providers that I perceived as &quot;more trustworthy,&quot; this effectively solves that for me." — Fergusonb [c:51013164] [thread 2]
> （译文：非常有用，不过这本该是一贯的做法。<br>我以前在维护一份「更可信」的 ZDR provider 清单，现在这件事基本替我解决了。）

立刻有人指出名字里的悖论。

> "Ah, so now we have &quot;ZDR Lite&quot; (with occasional ads^W retention) and &quot;ZDR Pro&quot;?" — drdaeman [c:51013173] [thread 2]
> （译文：啊，所以现在有了「ZDR 入门版」（附带偶尔保留）和「ZDR 专业版」？）

> "Okey, isn&#x27;t _Zero_ Data Retention not Zero Data Retention? Just asking for a friend." — Aldipower [c:51013276] [thread 2]
> （译文：好吧，_零_ 数据保留不就是不是零数据保留吗？替朋友问一下。）

> "They shouldn&#x27;t call it zero if sometimes it retains data. Call it Minimal Data Retention. Or call it, Training Prohibited." — charcircuit [c:51013728] [thread 2]
> （译文：有时候还是留数据的话，就不该叫零。叫「最小数据留存」吧，或者叫「禁止训练」。）

> "Let&#x27;s call it &quot;Occasional Data Retention&quot;. ODR" — londons_explore [c:51013958] [thread 2]
> （译文：那就叫「偶尔数据留存」吧。ODR。）

支持方则把话说在制度上：季度审计不是「相信我」。

> "They audit, quarterly. It&#x27;s not just &quot;trust me, bro&quot;." — cromka [c:51014029] [thread 2]
> （译文：他们每季度审一次。这可不是「相信我，哥们儿」。）

但审计本身也有人不认。

> "ZDR is &quot;trust me bro&quot;, no matter how you word it on your blog post. Confidential Computing (Tinfoil, Privatemode) is what you want." — traceroute66 [c:51013556] [thread 2]
> （译文：不管你在博客上怎么措辞，ZDR 就是「相信我，哥们儿」。你真正要的是机密计算（Tinfoil、Privatemode）。）

最扎人的反驳来自 ZDR 定义里的例外条款。

> "Any allowed exception, such as legally required abuse retention, is listed explicitly<br>So, no ZDR." — egorfine [c:51013220] [thread 2]
> （译文：「任何被允许的例外，比如法律要求的滥用留存，都会明确列出」<br>所以，这不算 ZDR。）

关于这条例外，评论区把它拆成了两个完全不同的动作。

> "There’s a difference between “run it through a classifier and reject requests that are flagged” and “run it through a classifier and store the results that are flagged”.<br>This is especially problematic given that there’s been cases where wrongly flagged contents are personal medical information." — ande-mnoc [c:51014357] [thread 2]
> （译文：「让分类器过一遍然后拒掉被标记的请求」和「让分类器过一遍然后把被标记的结果存下来」，这两件事是有区别的。<br>尤其考虑到已经有案例显示，被误判的内容是个人医疗信息。）

> "ZDR™ and automated content screening aren&#x27;t mutually exclusive though. It&#x27;s just a guarantee that unless retained by an automated content screening system, your data won&#x27;t otherwise be retained." — josephh [c:51013663] [thread 2]
> （译文：ZDR™ 和自动化内容筛查并不互斥。它只是保证：除非被自动化内容筛查系统留存，否则你的数据不会被以别的方式留存。）

被要求给出更细边界的，是审计范围。

> "Being able to create blocklists by legal jurisdiction would be a nice feature. That plus verified ZDR would probably as close as you can get to true ZDR without buying your own hardware or forming your own business relationships with providers." — Seattle3503 [c:51013319] [thread 2]
> （译文：如果能按司法辖区建黑名单会是个不错功能。再加上 Verified ZDR，大概就是你不用自己买硬件、不用自己和 provider 谈业务关系所能达到的最接近真 ZDR 的状态。）

还有人不满足于「没人提过」，直接去做了实验。

> "Correct. Recently some researchers found that some providers that claimed ZDR were not. They put essentially honeypot URLs in their prompts, and were not expecting them to be accessed, however, they were accessed." — figmert [c:51013344] [thread 2]
> （译文：没错。最近有研究者发现，一些声称 ZDR 的 provider 并不是。他们在提示词里放了相当于蜜罐的 URL，本来没指望有人访问，结果被访问了。）

真正想解决留存问题的，最后落在硬件飞地上。

> "They have a fully attested[0] open source stack. You can point any frontier model at their proxy that runs locally and have it validate the full attestation chain (and all the intermediate hops to the GPU which are also attested&#x2F;open source). This local proxy encrypts your messages locally and should only be visible to this chain and shouldn&#x27;t leak.<br>I&#x27;ve done this with a few providers and Tinfoil frequently comes ahead with the least caveats &#x2F; nits." — nwlieb [c:51014077] [thread 2]
> （译文：他们有一整套完全可验证的开源栈。你可以让任何前沿模型指向本地运行的代理，由它校验完整的证明链（包括到 GPU 的每一跳，那些也都是可验证／开源的）。这个本地代理在本地加密你的消息，理论上只该对这条链可见，不该泄漏。<br>我跟几家 provider 这么用过，Tinfoil 往往是最少例外／最少毛病的那个。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 一句话总结 | ethagnawl | 「可是……为什么？」 |
| 留存即罪证 | micromacrofoot | 留存的对话会在法庭上成为证据 |
| 护城河清零 | vitaflo | 模型都「够用」了，换 provider 如今是小事 |
| 切换成本只会更低 | kakugawa | 没有网络效应就没有锁定 |
| 转投 Codex | unitedfirmware | 「我从没想过会为这个换到 OpenAI」 |
| 开源权重同样好用 | rvz | Qwen、DeepSeek、Inkling、Kimi 不比它差 |
| 第三方托管是第三选择 | wongarsu | 找个你信得过的 provider 直接开户 |
| 团队整体迁到 Gemini | nsbk | 正在把团队从 Claude 迁到 Gemini |
| 别退订，要切用量 | happosai | 订阅是亏本买卖，切 API 用量才疼 |
| 换第三方 harness | bagacrap | 降低切换成本 |
| 新旗舰没感觉 | ferrouswheel | 5.6 和 5.5 用起来没区别 |
| 企业合同是硬约束 | rp- | 公司花十亿美元，却因留存开不了 Fable |
| 企业会在意但不改 | thatsabadlook | 「他们会在意，但不会为此做任何改变」 |
| IP 外泄是硬理由 | moregrist | 超大跨国与专利行业都极度警惕 |
| 采购早就锁定 | neuronexmachima | 企业 AI 支出大头在 Q4 就定了 |
| 安全理由不成立 | altcognito | 「坏人」才不在乎你留不留数据 |
| 官方理由被逐字挑错 | k0dyn | 你的回复里多滑进了一个「防止」 |
| 威胁模型是什么 | Seattle3503 | 一句话的追问 |
| 防蒸馏是真实动机 | varenc | 留数据是为了打蒸馏攻击 |
| 危险是事后定义的 | Avicebron | 要提防事后归类「危险」 |
| 安全与能力自相矛盾 | wolttam | 模型什么都不肯干，却要留你的数据 |
| 公告本身说不清 | j45 | 「它压根没说会留多久？」 |
| 合成数据仍可能进训练 | j45 | 匿名化的私聊合成版可能用于训练 |
| OpenAI 也开着留存 | jadar | 某些 Codex 用法本来就开着留存 |
| 更早被毁掉的是 OpenAI 的默认值 | adverbly | 「OpenAI 早在毁掉 ZDR 默认值了」 |
| Gemini 条款已改 | SwellJoe | Neon 说的是人话，不是支离破碎的英语 |
| 90% 讨论都是负面 | ceroxylon | 模型更好也没用，Midjourney 那次就是这样 |
| 战略性甩掉订阅用户 | drewbeck | 79% 收入不来自订阅 |
| 他们已经不在乎了 | thaway7388 | 「这有点像是撤资跑路」 |
| 舆论转向很快 | weird-eye-issue | 同样的事他们身上发生过两次 |
| 反弹主要在技术圈 | m4tthumphrey | 圈外并不广泛 |
| 用户边界比想象窄 | pixelready | 他们从没听说过 Anthropic |
| 愤怒会变成长期账单 | anthonymcc | 没人管过他们，直到国会替他们管 |
| ZDR 终于有人背书 | Fergusonb | 「这本该是一贯的做法」 |
| 名字里的悖论 | Aldipower | 零留存，不就是「不是零留存」吗 |
| 改叫最小留存 | charcircuit | 或者叫「禁止训练」 |
| 叫「偶尔数据留存」 | londons_explore | ODR |
| 季度审计不是「相信我」 | cromka | 每季度审一次 |
| ZDR 永远还是「相信我」 | traceroute66 | 你要的是机密计算 |
| 例外条款让 ZDR 破产 | egorfine | 既然有法定留存例外，那就不是 ZDR |
| 筛查与存储是两件事 | ande-mnoc | 拒掉被标记的 ≠ 存下被标记的 |
| 两者并不互斥 | josephh | ZDR™ 只保证「除非被筛查系统留存」 |
| 蜜罐实验 | figmert | 声称 ZDR 的 provider 被蜜罐 URL 访问到了 |
| 真正的答案是硬件飞地 | nwlieb | Tinfoil 的例外最少 |

## 总体情绪

这场讨论的形状很清楚：主帖爆的不是「30 天」这个数字，而是「默认」两个字。官方公告讲的是一次安全机制升级——留存是为了抓跨会话的复杂攻击，训练仍然需要明确许可，EFS 让企业自己拿钥匙——但对绝大多数在 Claude Platform 上按 API 买额度的人来说，得到的实际结论是「你的输入默认会被拿走 30 天」。而这条公告发布的时间点，正好叠在上一轮护栏争议、上一代旗舰「已经没有存在理由」的榜单、开发者社区的集体记忆之上，于是每一个问句都自带前情。

被讨论反复拆解的还有愤怒本身的可信度。有人在算 Anthropic 79% 的收入不来自订阅，得出「这是有意的结构性调整」；有人在节日期间问了亲戚，才知道圈外的用户连 Anthropic 是谁都不知道；有人干脆说这不是第一次，风向两年前就变过两次。而真正被点名的是企业：合同、IP、法务，以及一个具体的场景——十亿美元的采购，却因为一条策略开不了某个模型。

另一边，同一天上线的 OpenRouter Verified ZDR 提供了整场讨论缺的那块拼图：当「零留存」变成商品，就有第三方愿意为它背书——每季度独立审计、供应商直付审计费、完整报告交给平台、持续金丝雀测试、硬件飞地端点。但评论区同样把这个背书拆到了底：ZDR 定义里写着「法律要求的滥用留存」这个例外，例外期限必须公开；分类器可以拒掉被标记的请求，也可以把被标记的内容存下来，而误判的代价可能是一条私人医疗信息；有人干脆在提示词里埋了蜜罐 URL，去验证那些声称 ZDR 的 provider 到底存没存。

两边都在同一件事上打转：承诺不算数，审计才算数；而且连审计也还在被人用蜜罐试。这场讨论真正的结论，或许不是「该不该留存」，而是留存这件事从此必须被当成一份要签进合同、能被第三方查账的条款——而不是一句藏在更新日志第三段里的产品说明。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Claude Opus 5.6 requires data retention by default（主帖，618 分 / 265 条评论） | <https://news.ycombinator.com/item?id=51009951> |
| 2 | Anthropic 更新日志：Claude Opus 5.6 and data retention | <https://claude.com/changelog/claude-opus-5-6-data-retention> |
| 3 | 数据留存实践说明（covered models） | <https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models> |
| 4 | Enterprise Frontier Safeguards（ZDR with EFS） | <https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards> |
| 5 | ZDR 申请入口（Verification Portal） | <https://portal.anthropic.com/programs/efs-application> |
| 6 | OpenRouter Introduces "Verified ZDR"（thread 2，328 分 / 144 条评论） | <https://news.ycombinator.com/item?id=51012951> |
| 7 | OpenRouter 公告：Introducing Verified ZDR | <https://openrouter.ai/blog/announcements/verified-zdr/> |
| 8 | 相关帖：Ask HN: Are you going to stop using Claude at work? | <https://news.ycombinator.com/item?id=51010756> |
| 9 | 相关帖：I'm canceling my Anthropic Max subscription | <https://news.ycombinator.com/item?id=51002983> |
| 10 | 相关帖：Ask HN: Where did you move to from Claude Code | <https://news.ycombinator.com/item?id=51002896> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 618 分 / 265 条评论，2026-12-23 01:06 UTC 入库 107 条；thread 2 为 328 分 / 144 条评论，同批入库 100 条）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中引用的官方数据（消费级套餐 Free／Pro／Max／Ultra 及 Claude Code 留存政策不变、企业客户可通过 Claude Platform 或有合作关系的云平台获得 ZDR、自助用户默认留存 30 天后删除但限例外、未获明确许可不使用商业客户数据训练、EFS 机制与「建议实施但不强制」、12 月 22 日更新澄清影响范围、OpenRouter Verified ZDR 首日覆盖 127 个模型、Modal 为首家通过独立审计的 provider、通过 Stripe 供应商安全评估的 Vertex／Bedrock／OpenAI、季度复审、供应商直付审计费且 OpenRouter 不收上架费、审计方须披露过去 24 个月的其他付费关系、审计结论分为 Compliant／Non-Compliant／Not Determined、持续金丝雀测试与 `:tee` 硬件飞地端点、ZDR 定义中的「法律要求的滥用留存」例外须写明期限并显示在端点上）均来自 Anthropic 更新日志与 OpenRouter 公告原文。

文中出现的部分数字与说法来自评论者本人而非官方，包括「Anthropic 79% 收入不来自订阅」（drewbeck）、「5.6 模型额度翻倍至 1 月 3 日」（The_Blade）、「Opus 5.6 与 5.5 用起来没区别」（ferrouswheel）、以及关于有研究者用蜜罐 URL 发现部分声称 ZDR 的 provider 实际留存的说法（figmert）。HN 评论者对留存时长、适用范围与例外的理解可能与官方口径不同，本文照录其原文，不代表本站核实。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何国家、政策或企业的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
