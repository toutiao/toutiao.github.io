---
layout: post
title: >-
  「Claude 把聊天标题发给了 Sift」：700 分热帖吵的是「为什么非得从客户端发出去」
date: 2026-12-31
hn_id: 51130170
categories: [articles]
excerpt: >-
  缓存文件里躺着一个 1×1 的 GIF 请求，URL 参数里带着聊天标题「B12 and pins and needles relief」、
  账号 UUID 和约 75 个指纹参数，对端是挂在 s-cdn.anthropic.com 域名下的 Sift Science。
  700 分、264 条评论的 HN 热帖里，最激烈的不是「Anthropic 本来就有明文」，而是「为什么非得从客户端发」。
tagline: >-
  反诈探针，顺手把聊天标题发给了第三方。
---

> 来源：HN 讨论主帖 [Claude Sift Beacon Evidence](https://news.ycombinator.com/item?id=51130170)（2026-12-31 08:50 UTC 上线，链接贴，HN 提交者 jacquesm，外链为 GitHub 仓库 [DavidBellamy/claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)；归档时 700 分 / 264 条评论）。
>
> 归档快照：主帖外链正文（GitHub README）于 2026-12-31 13:59 UTC 抓取入库（正文 2,744 字符，含 GitHub 页面框架噪声；本文涉及的文件名、字节数、时间戳、校验和与 URL 参数均以仓库 README 原文核对）。归档评论 100 条（原始 264 条，来自 73 个不同账号），评论时间落在 2026-12-31 08:53 至 2026-12-31 13:56 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：同关键词（Sift）未见其他达到 80 分门槛的 HN 帖可并入；同期与 Anthropic 客户端指纹、隐私诉讼相关的热帖指向不同事件，仅作背景引用，不并入本文。

## 原文概要

主帖没有文章，只有一个 GitHub 仓库，里面躺着两个文件。仓库标题写得很直白："Raw Claude Desktop Cache Evidence: Sift Science (s-cdn.anthropic.com)"——原始缓存证据，不是分析报告。

证据取自 macOS 上 Claude Desktop 的 Chromium Simple Cache 目录（`~/Library/Application Support/Claude/Cache/Cache_Data`），是未经编辑的 `*_0` 缓存文件，一共两个。`198745b96454e578_0`，6,437 字节，是 2026-09-11 20:46:34 GMT 的一条 `HTTP/1.1 200` 响应，来自 `https://s-cdn.anthropic.com/images/497750.gif`：URL 查询串里带着 `t=B12%20and%20pins%20and%20needles%20relief%20-%20Claude`（一条关于维生素 B12 与「针扎缓解」的聊天标题）、`/chat/<uuid>`、账号与会话 ID（`ui`、`uu`、`S`），以及约 75 个硬件与浏览器指纹参数；响应体是一个 1×1 的 `GIF89a`，文件里还嵌着 "Sift Science, Inc." 的 DigiCert 证书链。另一个 `2fc9766c30157916_0`，25,301 字节，是 2026-11-24 缓存下来的 `s-cdn.anthropic.com/s.js`，gzip 压缩的 Sift 脚本包里同时打包了 `fingerprintjs2` 与 `hexagon-analytics.com`，同样带着 Sift 的证书链。外加 170 字节的 `SHA256SUMS.txt`。

链条上有两个关键点。第一，域名是 Anthropic 自己的：`s-cdn.anthropic.com` 通过 CNAME 指向 `b-0.hexagon-cdn.com`，第三方风控厂商 Sift Science 的脚本是挂在 Anthropic 的域名下加载的。第二，Anthropic 的公开子处理者列表里确实列了 Sift，用途写的是 "Fraud and abuse detection"。

但作者自己划了边界：消息正文没有进这个 beacon，发出去的是标题；而且这份文件只是从许多文件里挑出来做示意的，"This beacon file does not represent the most sensitive information of mine that was sent to Sift."

仓库还附了可复现的验证步骤（`shasum -a 256 -c SHA256SUMS.txt`、`strings ... | grep -E 's-cdn\.anthropic\.com|HTTP/1\.1|Sift Science|hexagon-cdn'`、用 python3 的 zlib 解压看 `s.js` 头部），以及任何 macOS 用户都能做的自查命令：在 Claude Desktop 缓存目录里 `grep -a -r -l 's-cdn.anthropic.com/images/'`。作者提醒，转贴终端输出前先抹掉 `S=`、`ui=`、`uu=`。

HN 提交者 jacquesm 转述了这条推文的原文（推文作者即仓库作者），作者自述此前已经停用 Claude，是看到这份缓存才发现端倪。

> "My Mac’s local cache proves that across hundreds of background requests, Sift was sent my Claude account ID, a detailed hardware fingerprint of my Mac, specific chat URLs, and *the plaintext titles of my private conversations which describe personal health queries and other sensitive topics*." — jacquesm [c:51130197]
> （我这台 Mac 的本地缓存证明，在几百次后台请求里，Sift 收到了我的 Claude 账号 ID、这台 Mac 的详细硬件指纹、具体的会话 URL，以及我那些私人对话的明文标题——其中谈到的是个人健康问题等敏感话题。）

## 讨论焦点

### 一、最先被问的不是隐私，是架构

评论区的第一个追问很具体：为什么这数据要从客户端发出去？服务端发不是更省事吗？

> "Sure. Its a bit weird that they send the data to the third party from the client side. Couldn&#x27;t they just send it from the server side?" — captainmuon [c:51130781]
> （确实挺怪：他们从客户端把数据发给第三方。为什么不从服务端发？）

有人给出了听起来相当合理的工程解释：主链路和旁路是两套系统，风控探针属于「尽力而为」的异步任务，客户端上传正是为了不拖累主服务。

> "The other one is an async monitoring, with best-effort reliability expectation. Why would you complicate your main service with this rather than delegate to some low priority upload task on the client side?" — viraptor [c:51131108]
> （另一个是异步的监控，预期是尽力而为的可靠性。为什么要把主服务搞复杂，而不在客户端派一个低优先级的上传任务？）

这套说法立刻被人拆了：异步队列被管坏过，把风险搬到客户端并不会让它更安全。

> "You can just fire off a &quot;best effort&quot; message from the &quot;reasonable latency, global routing&quot; system in a async manner. This is cost saving and vibe coding." — asdfsa32 [c:51131748]
> （你完全可以从那个「合理延迟、全局路由」的系统里异步发一条「尽力而为」的消息。这既省钱又是 vibe coding。）

> "If it adds complexity to the system, you may not want to do that. I&#x27;ve seen mismanaged async message queues taking down systems." — viraptor [c:51131923]
> （如果这会给系统加复杂度，你可能就不想这么干。我见过被管坏的异步消息队列把整个系统拖垮。）

讨论在这里滑向一句被反复引用的吐槽。

> "Agentic engineering at the time of implementation hadn’t come up with that concept yet." — msdz [c:51130861]
> （当年做这个功能的时候，agentic engineering 还没发展出这个概念。）

还有人对 Claude Desktop 客户端化这件事本身存疑，顺带把另一条线索提了出来。

> "I&#x27;ve also always wondered why they keep the various LLM prompts client side. They could just hide them behind a server API." — olalonde [c:51131080]
> （我一直也想不通，为什么他们要把各种 LLM prompt 留在客户端。他们完全可以放到服务端 API 后面。）

而最直接的指控是：客户端这一跳，本质上是为了「藏」。

> "If Ant wanted to hide this they could just send the data through a reverse proxy." — AtNightWeCode [c:51131949]
> （如果 Anthropic 想藏这件事，他们完全可以让数据走一层反向代理。）

至于「为什么必须是 Sift 这种第三方」，评论区里的解释朴素得近乎坦率。

> "Data broker infrastructure has to be upgraded first" — truemotive [c:51131043]
> （数据经纪商的基础设施总得先升级一下。）

### 二、谁批准了这次外发

架构解释之外，另一条线直指内部流程。有人的判断干脆到只有两句。

> "This shows the danger of developing your code with unsupervised AI agents.<p>It likely met the requirements that were asked for, but it is a blatant data breach" — oxfordmale [c:51132057]
> （这说明了用无人监督的 AI agent 开发代码有多危险。它大概满足了当初被提出来的要求，但这就是一起明目张胆的数据泄露。）

另一条把原因归到「Claude Code 开发者一路点了同意」。

> "Seeing this and the previous comment their developer made when that encrypted blob was found, I suspect something else.<p>I believe Anthropic has simply went &quot;fully-agentic&quot;, their Claude Code developers have clicked &quot;I approve&quot; one too many times without thinking to create a customer hostile product" — breppp [c:51132484]
> （看到这件事，以及他们开发者在上次发现那个加密数据块时留的评论，我怀疑是另一个原因。我猜 Anthropic 只是「彻底 agent 化」了，他们的 Claude Code 开发者多点了几次「我同意」，没停下来想清楚就造出了一个对客户充满敌意的产品。）

愤怒型评论则把这事放进 Anthropic 近期的舆论背景里，并且拒绝了「抹黑说」。

> "this isn&#x27;t because Anthropic is under some smear campaign, only now are people looking into the shit they&#x27;re doing." — r_lee [c:51130552]
> （这不是因为 Anthropic 正被什么抹黑运动针对，只是现在人们开始去看他们干的那些烂事了。）

### 三、小字条款挡不住的部分

Anthropic 的子处理者列表里确实有 Sift，这一点评论区没人否认。争议在于「Fraud and abuse detection」这六个字能不能推导出「聊天标题也会过去」。

> "However, it&#x27;s probably not inferable to a reasonable person from the language used (&quot;Fraud and abuse detection&quot;) that titles of chats are also sent to Sift. (Or were, anyway, this behavior appears to have stopped sometime after September 2026.)" — AlanYx [c:51131352]
> （不过，从「Fraud and abuse detection」这个措辞来看，一个理性的人大概推不出聊天标题也会被发给 Sift。（或者说，至少据子处理者披露，这个行为在 2026 年 9 月之后的某个时间点就停止了。））

同一位评论者随后盘了子处理者名单的规模。

> "Anthropic has 22 of them. Some are reasonable and limited in functional scope (e.g., web search, Eleven Labs, captchas, the Palantir FedRamp stuff, etc.) but there are four more listed for &quot;Fraud and abuse detection&quot; in addition to Sift." — AlanYx [c:51132325]
> （Anthropic 一共有 22 家子处理者。有些是合理的、功能范围有限（比如网页搜索、Eleven Labs、验证码、Palantir 的 FedRamp 那些），但除 Sift 之外，还有另外四家列在「Fraud and abuse detection」名下。）

名单本身的信息量也被人质疑。

> "I don&#x27;t like that their subprocessor list doesn&#x27;t include any indication of what data is submitted, and it doesn&#x27;t link to any Sift data protection policy." — MPSimmons [c:51131513]
> （我不喜欢他们的子处理者列表里完全没说明提交了哪些数据，也没有链接到 Sift 的任何数据保护政策。）

法律一侧的讨论分成两派。一派认为这在隐私法框架里站得住。

> "Yes. All privacy regulations have exceptions for stuff like this." — NavinF [c:51130882]
> （是的。所有隐私法规都为这类事情留了例外。）

> "In the decade since GDPR and similar, nobody has ever successfully challenged what&#x27;s &quot;necessary&quot;." — NavinF [c:51130882]
> （自 GDPR 以及类似法规出台的十年以来，从来没有人成功挑战过什么才算「必要」。）

另一派指出「正当利益」不等于「处理就合法」，并给出判例。

> "They have legitimate interest to prevent fraud, but its not the same as the processing being lawful by GDPR, and there are multiple cases were there are legitimate interest, but processing is not propotional or not &quot;strictly necessary&quot;." — gorm [c:51131641]
> （他们有防止欺诈的正当利益，但这不等于处理行为在 GDPR 下就合法；有不少案例是：有正当利益，但处理并不合比例，或者并非「严格必要」。）

结论句很短。

> "Yeah under the GDPR that language is not going to fly at all, and for good reasons" — nolok [c:51132171]
> （对，在 GDPR 之下那种说法根本站不住，而且理由很正当。）

关于欧盟会怎么处理的讨论则一路滑向黑色幽默。

> "The EU will immediately form a committee to offer suggestions for the structure of a workgroup that will draft initial considerations to send Anthropic a politely worded letter in 2063" — nikanj [c:51132256]
> （欧盟会立刻成立一个委员会，为工作组的架构提建议，再起草初步考虑意见，然后在 2063 年给 Anthropic 发一封措辞礼貌的信。）

> "More likely: fine them a couple of billion." — jacquesm [c:51132628]
> （更可能的是：罚他们几十个亿。）

### 四、两种辩护，两种破绽

评论区最常见的一层辩护是「Anthropic 本来就有你的明文，标题算什么」。

> "You entered them to Anthropics tool. Not to Sift.<p>Or is your argument that because Anthropic gets them, it&#x27;s ok if any random company gets them too?" — coldtea [c:51130699]
> （你把它们输进了 Anthropic 的工具里。不是输给了 Sift。还是说你的论点是：既然 Anthropic 拿到了，那么任何随机公司拿到也没关系？）

反驳只有一句。

> "Isn&#x27;t this data being delivered to a third party though? Sift isn&#x27;t Anthropic." — kommutator [c:51130716]
> （可这数据毕竟是交给第三方了。Sift 不是 Anthropic。）

还有一种辩护更悲观：数据进了模型就等于公开，因为连 Google 都是这么干的。

> "For example, Google could offer confidential queries against their indices, but they famously projected search queries to a wall in their lobby." — fweimer [c:51130715]
> （比如，Google 明明可以提供保密查询，但 famously 地把搜索查询投影到他们大厅的墙上。）

### 五、「大家都这样」的比价现场

最大的一条反对线是横向比较：Google 拿走的比这多得多，为什么没人天天骂 Google。

> "Everyone sends data to third parties, unless you&#x27;re Google, which is their own &quot;third party&quot;." — b112 [c:51131283]
> （所有人都把数据发给第三方——除非你是 Google，那样第三方就是它自己。）

同一条回复里，这位的结论并不打算替 Anthropic 脱罪。

> "Is what Anthropic doing OK?  No.  Is what Google, the banks, and everyone else doing OK?  Also no." — b112 [c:51131283]
> （Anthropic 做的事没问题吗？没有。Google、银行和其他所有人做的事没问题吗？同样没有。）

他真正反对的是「只骂一家」。

> "The last few weeks have seen the front page of HN covered with a litany of anti-Anthropic posts, often simply duplicates of one another, eg someone else going over the same facts." — b112 [c:51131431]
> （过去几周 HN 首页被一连串反 Anthropic 的帖子占满，很多时候只是彼此的重复，比如另一个人把同样的事实又讲一遍。）

> "All these posts have a hint of hysteria to them, &quot;OMG!&quot; overtones." — b112 [c:51131431]
> （这些帖子都带着一点歇斯底里的味道，充满了「OMG!」的腔调。）

有人回他：你替一家万亿美元公司挡子弹？也有人把话说得更冷：Anthropic 装的是「理性选项」的人设，早该被拆穿。

> "Why are you carrying so much water for a trillion dollar company?" — Avicebron [c:51132051]
> （你为什么要替一家万亿美元的公司挡子弹？）

> "Good point, but Anthropic is larping as the reasonable choice. And I believe everyone knows how Google operates. So I see it as worthy &quot;big news&quot; that Anthropic is not just delusional but in fact belongs in the evil company camp." — 2ner [c:51132558]
> （说得对，但 Anthropic 是在扮演「理性选项」。而且我相信所有人都知道 Google 是怎么运作的。所以我认为 Anthropic 不只是妄想，它其实已经属于邪恶公司那一阵营了——这本身就值得当「大新闻」。）

### 六、退订、卸载，以及「这本来就是默认设置」

评论区里最直接的反应是掏钱走人。

> "Their main revenue is from enterprise deals, behaviour won’t change until that starts getting affected which fuels the calculation of this risk taking." — ungovernableCat [c:51130895]
> （他们主要收入来自企业订单，在企业那边开始受影响之前，行为不会变，而这笔风险计算就是这么来的。）

> "You’re not a customer, you’re training data." — ungovernableCat [c:51130895]
> （你不是客户，你是训练数据。）

也有人反过来追问：把这种事当成意外，才是真正的意外吗？

> "I&#x27;m a little surprised by the outrage over this, too. Not that it&#x27;s okay, but did anyone use this software and assume it wasn&#x27;t tracking and storing everything it could?" — noduerme [c:51130685]
> （我对这种愤怒也有点意外。不是说这没问题，但用这个软件的人难道以为它不会尽可能地追踪和存储一切吗？）

支持 Anthropic 那一侧的人，则把整个桌面端的使用场景摊开来看：反正你已经把邮箱、硬盘、医疗记录都交给它了。

> "People who seriously use it hook up their email, give it full access to their hard drive, attach it to other messaging, give it their medical records, etc." — cameldrv [c:51131189]
> （真正重度使用它的人会接上自己的邮箱、把整个硬盘访问权给它、让它连上别的消息应用、把医疗记录也交给它，等等。）

> "Your screen resolution and git branch name are very small potatoes compared to the rest of that, and perhaps that&#x27;s why Anthropic treats these other things, which are probably just anti-distilling measures, so cavalierly." — cameldrv [c:51131189]
> （跟前面那些相比，你的屏幕分辨率和 git 分支名都是小菜一碟；或许正因为如此，Anthropic 才会对另外那些东西——可能只是防蒸馏的措施——如此轻率。）

把这件事放进更长的时间线看，评论区给出的类比是 Facebook 元年。

> "This is similar to the start of the Facebook era (2007s) privacy invasion." — timeandcat [c:51132705]
> （这和 Facebook 时代之初（2007 年前后）那场隐私入侵很像。）

> "Anti-virus-like security software must be mandatory for consumers." — timeandcat [c:51132705]
> （消费级用户必须强制安装类似杀毒软件的防护软件。）

至于「那 Sift 拿这些数据做什么」，没有人能给出确定答案。

> "It&#x27;s a good question. Perhaps to track potential distillation efforts? Or keep an eye on topics that Claude deems forbidden? Who knows what Sift was doing with this stuff." — blinding-streak [c:51132149]
> （这个问题问得好。也许是为了追踪潜在的蒸馏行为？或者盯着 Claude 认为禁忌的话题？谁知道 Sift 拿这些数据干了什么。）

真要自己解决，路线只剩一条：把推理放进可信环境里。

> "confidential inference is the only way we can protect against this going forward. I’ve been enjoying running librechat inside a confidential VM running deepseek" — wuiheerfoj [c:51132452]
> （往后只有机密推理这一条路能保护我们。我最近在跑 deepseek，把 librechat 放在机密虚拟机里，用得挺开心。）

整条讨论最后落在一句质问上，来自一位原本支持反蒸馏目标的人。

> "Without these specifics, lots of people including me defended the goal of detecting distillation. I don’t see a single person defending this implementation and what it did." — brookst [c:51132645]
> （在没有这些细节之前，很多人——包括我——都为「检测蒸馏」这个目标辩护过。我看不到有一个人为这个实现、以及它造成的后果辩护。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 证据贴出来了，标题是明文 | jacquesm | 几百次后台请求里带走了账号 ID、指纹和会话标题 |
| 数据为什么非得从客户端发 | captainmuon | 服务端发不就完了吗 |
| 客户端异步探针是合理架构 | viraptor | 主链路与旁路是两套系统，宁可不上主服务 |
| 异步队列的风险不该外包给客户端 | viraptor | 管坏的异步队列能把系统拖垮 |
| 这是当年没有 agentic engineering 的产物 | msdz | 做这功能时这套概念还没出现 |
| 客户端这一跳就是「藏」 | AtNightWeCode | 想藏就套一层反向代理 |
| 第三方不是可选项 | truemotive | 数据经纪商的基础设施总得先升级 |
| 用无人监督的 agent 写代码是隐患 | oxfordmale | 它满足了当初的要求，但这就是数据泄露 |
| 全 agent 化后没人按暂停 | breppp | Claude Code 开发者多点了几次「我同意」 |
| 这不是抹黑，是终于有人去看 | r_lee | 现在人们开始看他们干的那些烂事了 |
| 条款里写了 Sift，但推不出标题 | AlanYx | 从「Fraud and abuse detection」推不出聊天标题 |
| 子处理者名单有 22 家，四家管风控 | AlanYx | 除 Sift 外还有三家同用途 |
| 名单没说提交了什么数据 | MPSimmons | 也没链接 Sift 的数据保护政策 |
| 隐私法规都留了例外口子 | NavinF | 十年没人挑战过什么算「必要」 |
| 正当利益 ≠ 处理合法 | gorm | 合比例与「严格必要」是两道坎 |
| GDPR 下这种措辞站不住 | nolok | 理由很正当 |
| 欧盟的程序会跑很久 | nikanj | 2063 年才会寄出那封礼貌的信 |
| 更可能是几十亿罚款 | jacquesm | 这是同一个主帖提交者的回答 |
| Anthropic 有明文，标题算什么 | coldtea | 你输进的是 Anthropic 的工具 |
| 但交出去的是第三方 | kommutator | Sift 不是 Anthropic |
| 进了模型就等于半公开 | fweimer | Google 把搜索查询投在大厅的墙上 |
| 大家都这样，Google 更甚 | b112 | Google 才是它自己的「第三方」 |
| 但 Google 做的事也不干净 | b112 | 两边都不对，不等于只骂一家 |
| 反 Anthropic 的帖子在刷屏 | b112 | 带着歇斯底里的「OMG!」腔调 |
| 别替万亿美元公司挡子弹 | Avicebron | 真正的问题是 gatekeeping |
| Anthropic 装的是理性人设 | 2ner | 它已经属于邪恶公司那一阵营 |
| 收入来自企业，风险就这么算 | ungovernableCat | 企业那边不受影响，行为就不会变 |
| 订阅用户就是训练数据 | ungovernableCat | 你不是客户，你是训练数据 |
| 用这个软件就该知道它会记录一切 | noduerme | 愤怒之外还有失望 |
| 与其纠结标题，不如看看它已经掌握什么 | cameldrv | 邮箱、硬盘、医疗记录都已经在它手里 |
| 这是 Facebook 元年的重演 | timeandcat | 用户会主动把闸门全部打开 |
| 消费端需要强制防护软件 | timeandcat | 类似杀毒软件的东西该成为强制项 |
| Sift 拿数据做什么，无人知道 | blinding-streak | 也许在盯蒸馏，也许在盯禁忌话题 |
| 出路是机密推理 | wuiheerfoj | 在 confidential VM 里跑 deepseek |
| 目标有人辩护，实现没人辩护 | brookst | 我看不到一个人为这个实现辩护 |

## 总体情绪

这场讨论的火力集中在两件被分开处理的事上：一件是「事实」——缓存文件、Sift 的证书链、CNAME 指向、75 个指纹参数，这些是可核验的硬料；另一件是「为什么」，而这一半几乎没有得到真正的回答。为什么从客户端发？为什么是 Sift 而不是自建？为什么是标题而不是别的？评论区的解释在「异步探针」「防蒸馏」「客户端埋点惯例」之间来回移动，每一种都自洽，每一种都没有回答「那为什么不放在服务端做清洗」。

真正决定基调的是另一条轴：该不该只盯着 Anthropic。有人搬出 Google、银行和数据经纪商做比价，说得更激烈的那一条其实并没有替 Anthropic 开脱——两边都不对，只是不该只骂一家。也有人把这次外发读成「终于有人去看他们干了什么」，把近几周 HN 首页的反 Anthropic 帖子称为歇斯底里的重复。两种读法在同一层楼里互相顶牛，谁也没赢。

而技术社区之外的那部分讨论更冷：一位原本支持「检测蒸馏」目标的人说，这些细节公开之前他也在为那个目标辩护，而现在他看不到一个人为这个具体实现辩护。也有更实际的反应——退订、卸载、迁移到自建 harness，或者干脆把推理搬进机密虚拟机里。

所以这次讨论留下的不是「谁对谁错」，而是一个没人愿意回答的问题：把一条聊天标题送到第三方风控厂商的机器上，用的正当理由是反欺诈——那么，一个把「反欺诈」写进子处理者列表的公司，和一个把反欺诈的标题一起发出去的公司的差别，究竟在哪里。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Claude Sift Beacon Evidence（HN 主帖，700 分 / 264 条评论） | <https://news.ycombinator.com/item?id=51130170> |
| 2 | DavidBellamy/claude-sift-beacon-evidence（主帖外链，原始缓存证据仓库） | <https://github.com/DavidBellamy/claude-sift-beacon-evidence> |
| 3 | Anthropic Subprocessor List（评论中提到的子处理者名单） | <https://trust.anthropic.com/subprocessors> |
| 4 | Anthropic replaced the spyware Umber Finch with another: Glistening Summit（同期相关 HN 帖，564 分） | <https://news.ycombinator.com/item?id=51127182> |
| 5 | What is "Glistening Summit"? Evidence of more fingerprinting inside Claude（相关 HN 帖，265 分） | <https://news.ycombinator.com/item?id=51104907> |
| 6 | Anthropic Claude Desktop Privacy Class Action Complaint（相关 HN 帖，192 分） | <https://news.ycombinator.com/item?id=51129158> |
| 7 | Anthropic removes Claude feature that silently scanned your devices（相关 HN 帖，662 分） | <https://news.ycombinator.com/item?id=51101985> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 700 分 / 264 条评论，归档入库 100 条，来自 73 个不同账号，评论时间 2026-12-31 08:53 至 2026-12-31 13:56 UTC；外链 README 于 2026-12-31 13:59 UTC 抓取入库，共 2,744 字符，含 GitHub 页面框架噪声）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于缓存文件名、字节数、时间戳、SHA-256 校验和、URL 查询串（`t=B12%20and%20pins%20and%20needles%20relief%20-%20Claude`、`/chat/<uuid>`、`ui`/`uu`/`S`）、约 75 个指纹参数、CNAME 指向 `b-0.hexagon-cdn.com`、`s.js` 打包 `fingerprintjs2` 与 `hexagon-analytics.com`、以及「正文未包含在 beacon 内」等细节，均出自主帖外链仓库 README 与提交者转述的推文，系仓库作者本人的取证与陈述，本站未独立复核这些缓存文件，也未独立验证其与 Sift Science 的关系；文中相关结论（指纹参数数量、证书链归属、行为是否在 2026 年 9 月后停止、Anthropic 子处理者名单条目数量等）均为原帖作者或评论者的说法。

本文引用的 22 家子处理者、4 家风控用途厂商、GDPR 例外条款、维基纳数据经纪商限制法、欧盟监管流程等均为对应评论者的引述，本站在此仅转述，不代表法律意见，也不代表本站对相关公司或机构的评价。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
