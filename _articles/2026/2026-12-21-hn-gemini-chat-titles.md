---
layout: post
title: >-
  权限写错一个词，Gemini 的聊天标题变成公共订阅流 — HN 讨论摘要
date: 2026-12-21
hn_id: 50980867
categories: [articles]
excerpt: >-
  研究者在 gemini.google.com 上做常规 IDOR 检查，发现 Punctual 的 watch 不登录也能订阅：Gemini 逐用户通知的 owner 被写成 is_public，事件路径里直接带着自动生成的聊天标题和稳定的假名用户 ID。$31,337 赏金，70 天修复，评论区吵的是赏金够不够。
tagline: >-
  本来只给你看的标题，被改成了谁都能订阅的通知。
---

> 来源：HN 讨论主帖 [I Got a Live Feed of Everyone's Gemini Chat Titles](https://news.ycombinator.com/item?id=50980867)（568 分 / 153 条评论，2026-12-20 19:52 UTC 上线），外链为 Paul Koeck 的复现记录 [How I Got a Live Feed of Everyone's Gemini Chat Titles](https://paul.koeck.dev/writeups/gemini-chat-titles)（正文抓取成功，归档 6884 字符，未触及 8000 字符截断上限）。本篇为单帖模式。
>
> 归档快照：主帖与评论于 2026-12-21 04:27 UTC 入库，入库 100 条评论（原始 153 条，归档侧按互动量筛选，非全量）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段原样保留，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 20 日 19:52 UTC，Paul Koeck 把一篇越权读取的复现记录发到 HN。他做的事情很常规：在 `gemini.google.com` 上做 IDOR 检查，想搞清楚「如果我知道你的某个 Gemini 会话 ID，能拿它做什么」。结论是，连那个 ID 都不用知道——Gemini 会主动把会话标题连同任务更新一起推给他，而且是在任务还标着 `in_progress` 的时候推过来的。

链条的起点是 Google 内部叫 Punctual 的服务：浏览器告诉它自己对哪些变更感兴趣，它再把这些变更流回来，这种订阅被称作 watch。关键细节是，每一次变更都带一条 object path，也就是一串带类型的值构成的路径，而 watch 只需要匹配路径的开头。Koeck 在自己浏览器发出的请求里，看到了自己那条 user ID 就躺在路径中间。他想弄明白一件事：自己只看到自己的更新，是因为只被允许看到，还是因为只被允许请求。于是他把请求里针对自己账户的过滤条件去掉。

watch 照常打开，更新开始涌进来，里面是别人的会话。他又往前推了一步：同一套流程在完全登出的状态下重跑，没有 cookie，没有 OAuth token，拿到的是同一条流。整份 PoC 只有四个 HTTP 请求——开 session 拿 session token、开 WebChannel 拿 channel ID、注册 watch、读 stream。前两步只证明「我在这些请求里是同一个客户端」，真正把订阅范围放大的是第三步：watch 注册本身。

访问检查并不是没有。Punctual 给每个对象带一个 owner，登出状态去请求私有对象会拿到 `[16] UNAUTHENTICATED`。问题出在 Gemini 的逐用户通知上：这类通知的 owner 被设成了 `is_public`。路径里的 user ID 只是用来匹配事件，它并没有把这些事件标成私有。事件路径里的 `parts[2].string`，就是 Gemini 根据提示词自动生成的聊天标题原文；`parts[0]` 则是一个稳定的假名标识符。Koeck 举的例子是侧边栏里的三条标题：*Vienna to Zurich by Train*、*Zurich Salary After Tax*、*Notice Period in Austria*——同一个 `parts[0]` 把它们串成同一个人。他拿不到名字，但这些标题已经足以说明对方在关心什么：一次维也纳到苏黎世的火车行程、一份苏黎世的税后工资、以及奥地利的离职通知期。

流里没有完整提示词，也没有 Gemini 的回复，他无法从这条流里拉出别人的完整聊天记录。但 Gemini 本来就是要给每个会话生成标题，让你不用点开就知道自己聊过什么。修复过程同样有细节：Google 在 11 月 19 日标记这个问题已修复，Koeck 在 11 月 28 日用最初那套测试重跑，登出状态下 watch 依然被接受——只是没有会话事件流进来。他自己写下了一句关键的话：如果由他来写这个回归测试，还得再开一个浏览器，会话所有者的那个，否则你根本不知道这条更新到底该发给谁。

时间线照作者的披露流程走，用的是相对天数：报告后第 3 天被受理并转给产品团队立项，从受理起第 70 天（11 月 19 日）标记修复，再 9 天后（11 月 28 日）复测确认，5 天后赏金确认，9 天后通知 Google 自己准备发文，12 月 20 日公开发文。赏金 $31,337，评论区认定 31337 是 leetspeak 里的 "eleet"。作者说明，他只写了脚本统计进来的事件条数，没有逐条读别人的标题，也没有打开过别人的会话。

## 讨论焦点

### 一、$31,337 到底算多算少

HN 上第一个被讨论的数字是赏金，而不是漏洞本身。

> "&gt; $31,337<p>I know why this number was selected, obviously, but can we just pause for a moment and consider why these numbers are not adjusted for the times? I mean this seems relatively low for a very consequential issue that could have been a PR nightmare for Google. They could easily reward their bounties like $31,337 + $10,000 or something to keep the fun numbers, but appropriately scaled up. It has been a long time for this to be one of their highest awards." — Shank [c:50980927]
> （译文：>$31,337<p>我当然知道这个数字是怎么选出来的，但能不能先停一下，想想为什么这些数字没有跟上时代。我觉得对一个可能让 Google 陷入公关灾难的严重问题来说，这个数相当低。他们完全可以把奖金写成 $31,337 + $10,000 之类，既保留好玩的数字，又把量级提上去。这个数已经很久没进他们的最高档奖励了。）

紧接着就有人把这条评论解读成了敲诈，于是评论区分成两派。

> "Reward is symbolic, finding the bug and being named as the one who found it, is its own reward.<p>If you start arguing that they should pay more because &quot;very consequential issue that could have been a PR nightmare for Google&quot; you are stepping into a grey area or very dark area where are people that shouldn&#x27;t be paid at all and should go to jail.<p>Don&#x27;t forget there is a very thin line between researcher wanting to be compensated and extortionist." — ozim [c:50981908]
> （译文：奖励本身就是象征性的，找到这个 bug、并被记名是发现者，这本身就是回报。<p>如果你以「这是个可能让 Google 陷入公关灾难的严重问题」为理由开始主张他们该多付钱，你就在往灰色地带、甚至非常黑暗的地带走——那里有些人压根不该拿钱，该进监狱。<p>别忘了，研究者想要补偿与敲诈之间只有一条很细的线。）

反驳者立刻指出，这两件事根本不是一回事。

> "<i>If you start arguing that they should pay more because &quot;very consequential issue that could have been a PR nightmare for Google&quot; you are stepping into a grey area or very dark area where are people that shouldn&#x27;t be paid at all and should go to jail.</i><p>Those have nothing to do with each other. If Google wants to set a policy of: &quot;$X additional for PR disaster bugs&quot; that&#x27;s their right. It doesnt suddenly become extortion just because its embarrassing for Google.<p>Extortion is not: &quot;{Fact} is damaging&quot;.. it requires additional action on the part of the security researcher." — rgbrenner [c:50982219]
> （译文：<i>如果你因为「这是个可能让 Google 陷入公关灾难的严重问题」就开始主张他们该多付钱，你就在往灰色地带、甚至非常黑暗的地带走——那里有些人压根不该拿钱，该进监狱。</i><p>这两件事根本不是一回事。如果 Google 想定个「公关灾难级漏洞额外付 $X」的政策，那是他们的权利。不会因为让 Google 难堪就变成敲诈。<p>敲诈的定义不是「{事实} 很难看」……它要求安全研究者额外做出某种动作。）

被指出的另一层是：帖子的作者并没有开口要钱，要钱的是用户。

> "You&#x27;re arguing against a position you made up.<p>OP hasn&#x27;t demanded more money.<p>We, customers of the company, are urging them to better reward researchers in order to encourage more research. We do this because the company holds our data, and we&#x27;d like it to be safe." — markdown [c:50982794]
> （译文：你在反对一个你自己编造出来的立场。<p>楼主并没有要求多拿钱。<p>我们这些公司用户是在呼吁他们用更好的奖励留住研究者，好让更多人愿意做这类研究。我们这么做的原因是公司手里握着我们的数据，我们希望它安全。）

赏金金额到底算多算少，取决于你站在哪个坐标系。有网络安全从业者按当地薪资折算，认为它其实不算低。

> "It&#x27;s a pretty nice reward IMO. It&#x27;s like half a year&#x27;s salary here." — wolvoleo [c:50983748]
> （译文：在我看来这奖金挺不错的，差不多相当于我这里半年的工资。）

也有人指出，比金额更该问的是大公司那套赏金制度到底买到了什么。

> "The purposes of a bug bounty program are almost universally:<p>* to redirect exploits away from being hoarded or 0day disclosed, not to compete with any gray market." — bri3d [c:50983014]
> （译文：赏金计划的目的几乎总是这么几条：<p>* 把漏洞从「囤着」或「直接当 0day 公开」这两条路上引开，而不是去跟什么灰色市场竞争。）

### 二、这到底算不算大事

反对抬高赏金的一派，理由是这类漏洞本身价值有限——毕竟泄露的不是聊天正文。

> "They don’t have to pay anything, there is no preexisting contract with the reporter. It’s a voluntary submission, and a voluntary payout.<p>The researcher is also free to go sell the vuln somewhere else if they feel the vendor’s public pledge to pay is insufficiently attractive.<p>Most bug bounties pay peanuts, compared to an experienced security research salary.<p>Honestly, this bug isn’t that big of a deal.  Chat content would have been." — sneak [c:50982296]
> （译文：他们没有义务付任何钱，跟报告者之间并不存在既存合同。这是一次自愿提交，也是一次自愿支付。<p>如果研究者觉得厂商公开承诺的报酬不够有吸引力，他也可以把这个漏洞卖到别处去。<p>比起资深安全研究员的工资，多数赏金给的都是零头。<p>说真的，这个漏洞没多大。聊天正文才会是大事。）

但把标题流当回事的人，给出了一个更具体的理由：一条实时更新的标题流本身就是信息资产。

> "How willing would you be to post a continuous ongoing feed of all your chat titles?" — tedd4u [c:50981656]
> （译文：你愿意在公开场合挂一条持续更新的、包含你所有聊天标题的信息流吗？）

评论里甚至有人现场演示了标题能泄露什么。

> "&quot;find &lt;competitor&gt; available jobs page&quot;<p>&quot;Does X mean cancer?&quot;<p>&quot;I hate my manager, what to do?&quot;<p>&quot;Private detective nearby&quot;<p>Ideas are endless" — yuvalr1 [c:50981670]
> （译文：「找 <某竞争对手> 的招聘页」<p>「X 是不是代表癌症？」<p>「我恨我的老板，该怎么办？」<p>「附近的私家侦探」<p>点子太多了。）

真正让讨论转向的，是去匿名化这条线。一个老案例被翻了出来——2006 年 AOL 泄露的分组搜索日志，只带用户 ID，但那批数据最后被媒体逐个认出了真实身份。

> "Remember the AOL search scandal? That&#x27;s how much someone could do with a couple of words in a search." — jacquesm [c:50983124]
> （译文：还记得 AOL 搜索那桩丑闻吗？两个词能被人做出来多少事，那次已经演示过了。）

> "Deanonymizing users by their grouped history is shockingly easy, and probably getting easier in the world of LLMs.<p>There was a famous case in 2006 where AOL released grouped web searches (but identified only with a user ID, just like in this case), and the NYTimes ran a whole investigation identifying some of the users in the data" — hn_throwaway_99 [c:50984329]
> （译文：靠成组的历史把用户去匿名化，惊讶地容易，而且在 LLM 的世界里大概还会越来越容易。<p>2006 年有个著名的案例：AOL 放出了分组的网页搜索记录（同样只标用户 ID，和这次一样），纽约时报为此做了一整篇调查，把其中一些用户认了出来）

不过也有人给这个漏洞划了边界：能订阅到的只是 Gemini 用户，不是所有人。

> "He did not get a feed of _everyone_&#x27;s Gemini chat titles - only those people who _use_ Gemini.<p>Don&#x27;t give up your privacy by using Google&#x2F;Alphabet&#x27;s services." — einpoklum [c:50983105]
> （译文：他拿到的不是_所有人_的 Gemini 聊天标题流——只有那些_用_ Gemini 的人。<p>别再用 Google／Alphabet 的服务来放弃你的隐私。）

而最尖锐的一句反问，把这个漏洞的性质说清楚了：这些标题在没有身份的情况下到底能干什么。

> "except you don&#x27;t know who the user is other than it&#x27;s the same user?" — ShinyLeftPad [c:50984003]
> （译文：可除了「这是同一个人」，你并不知道这个用户是谁，不是吗？）

### 三、这个 bug 是谁写的：AI 写的代码和空转的评审

第二个大主题是它为什么会发生。评论区几乎一致指向 AI 参与的开发流程，但分歧在于：AI 是主因，还是只是背了组织的锅。

> "You know how AI is finding these bugs? AI is also making these bugs. Code review has turned into an automation and a dev mindlessly scrolling changed files to make it look like they’re still checking." — dawnerd [c:50982833]
> （译文：你知道这些 bug 是怎么被 AI 找到的吗？这些 bug 也是 AI 写出来的。代码评审已经变成了自动化流程，开发者机械地刷着改动过的文件，让自己看起来还在检查。）

评审环节被吐槽成了走过场。

> "The review process is &quot;hey Gemini, does it work?&quot;" — 0c3ca83 [c:50981502]
> （译文：评审流程就是「嘿 Gemini，能用吗？」）

> "How does this even happen? Their own frameworks, review process, and AI should be flagging when private data is exposed to a larger scope of users." — charcircuit [c:50983125]
> （译文：这到底怎么发生的？他们自己的框架、评审流程和 AI，本该在私有数据被暴露给更大范围的用户时发出警报。）

而这个 bug 的形状，很像一句「需求写得含糊 + 判断稀里糊涂」的经典错误。

> "Totally the type of bug I would expect an intern or AI agent to make. It reads as a simple case of poor judgement interpreting a loose requirement." — robertclaus [c:50982345]
> （译文：这完全就是实习生或 AI agent 会犯的那类 bug。读起来就是一个简单的例子：把一条含糊的需求理解错了，判断力不足。）

也有人说，问题不在技术，在人——只要有人推一把，AI 就能把这种事做出来。

> "It’s good at doing them if you have a human give it even the smallest nudge. This isn’t a technology issue." — bathtub365 [c:50983233]
> （译文：只要有人稍微推它一把，它很擅长干这种事。这不是技术问题。）

反对把锅全甩给 AI 的声音则更冷静：这是经验问题，跟模型水平关系不大。

> "Are we assuming that the fix took months because AI is not good enough at programming to solve this particular problem? Wouldn&#x27;t a more likely explanation be organizational negligence and incompetence?" — fasterik [c:50982527]
> （译文：我们是不是在假设，因为 AI 编程水平还不够高，所以这个修复才拖了几个月？更可能的解释难道不是组织上的疏忽与无能吗？）

> "Essentially, this is an empirical question about the average rate of bugs per line of code. In the absence of data, I think anyone who claims to know the answer one way or another is making things up to suit their biases." — fasterik [c:50983691]
> （译文：本质上这是个经验问题——平均每行代码会出多少 bug。在没有数据的情况下，我认为任何声称知道答案的人都是在编造，好让自己的偏见站得住脚。）

### 四、70 天修复期，和披露的红线

修复耗时本身引来了一轮质问。

> "It took OVER A MONTH to fix this?? And that&#x27;s excusing the fact that it was possible in the first place. Someone please explain to me how software is solved again. Just one more time; I swear I&#x27;ll believe you this time." — ashkankiani [c:50981472]
> （译文：这花了超过一个月才修好？？而且这还排除了「它一开始就不可能发生」这个前提。请有人再给我解释一遍软件是怎么被解决的。再一次就好，我发誓这次我会信的。）

有读者从时间线截图里读出报告日期是 9 月 7 日，于是重新算了一遍：9 月 7 日报告，11 月 19 日才标记修复，中间是两个多月。

> "Let&#x27;s not give them too much credit, it was over two months.<p>&gt; please explain to me how software is solved again." — anonymous908213 [c:50981587]
> （译文：别给他们太多 credit，实际是两个多月。<p>> 请再给我解释一遍软件是怎么被解决的。）

于是有人要求的是流程而不是金额：可避免的安全问题，应该有根因分析。

> "Should we demand root cause analysis or something like that for these avoidable security issues? Google and others produce them when the service is down or degraded. If the public has interest in knowing how these happened, presumably there would be (maybe even more interest) how Google could fuck up that badly, and what they will change so that a similar issue doesn&#x27;t happen in the future?" — wereHamster [c:50982325]
> （译文：对这类可以避免的安全问题，我们是不是该要求一份根因分析？Google 他们在服务降级或宕机时会产出这种问题。如果公众有权知道这些是怎么发生的，那么大概更有兴趣知道的是：Google 怎么会错得这么离谱，以及他们打算改什么，好让类似问题不再发生？）

而真正刺痛评论区的是另一件事：研究者的测试方式本身，可能越了线。

> "It is generally considered a violation of the CFAA, with the only safe habor being Google&#x27;s own policies that expressly allow vulnerability testing when your behavior meets certain conditions[0]. This is really just a &quot;trust me bro&quot; type thing, though, since there are many things in here that can quickly turn authorized testing into a violation and thus jail time.<p>&gt; When investigating a vulnerability, please, only ever target your own accounts.<p>OP already violated this. They should&#x27;ve only done an unauthenticated request against their own UID or another account UID they owned." — judge2020 [c:50982520]
> （译文：一般认为这构成对 CFAA 的违反，唯一的安全港是 Google 自己明确允许在满足特定条件时做漏洞测试的政策[0]。不过这基本是「相信我 bro」式的说法，因为这里面有很多做法能把「授权测试」迅速变成违法、进而变成牢狱年限的事情。<p>> 调查漏洞时，请永远只针对你自己的账户。<p>楼主已经越界了。他本来只该拿自己或自己拥有的账户 UID 发一个未认证请求。）

反对者立刻指出，Google 自己就干过类似的事——密苏里州那位因为发现了暴露政府数据的漏洞而被威胁起诉的记者。

> "They have gone after people for things as basic as pointing their browser at pages that weren’t meant to be accessed." — plasticchris [c:50984490]
> （译文：他们连「浏览器指向了本来不该被访问的页面」这种程度的事都追着人打过。）

### 五、修复之后，watch 仍然能被注册

作者在复测段落里留下的那一点最关键：watch 依然被接受，只是没有事件流进来。他的判断是——如果由他来写这个回归测试，还得再开一个浏览器，会话所有者的那个，否则你无法确认这条更新到底该发给谁。评论区把这一点放大成了整个事件的注脚。

> "It&#x27;s quite trivial to obtain a live feed of Gemini chat titles from everyone who doesn&#x27;t use Gemini. In fact, this very comment contains a live, dynamically-updating feed of their chat titles:" — NobodyNada [c:50983131]
> （译文：拿到一条属于所有不用 Gemini 的人的聊天标题实时流，是相当容易的事。事实上，这条评论本身就包含着一份实时更新的、属于他们的聊天标题流：）

> "my bet, this was by design. it was probably being sent to nsa or something and now they will have to implement a proper channel" — iririririr [c:50983094]
> （译文：我猜这本来就是设计成这样的。它大概是被发去 NSA 之类的地方了，现在他们得再实现一条正规通道。）

而真正被这次事件放到台面上的问题，不是「能不能读到标题」，而是「去匿名化迟早会发生」。

> "Assuming deanonymization never becomes a thing. I personally wouldn’t bet on it." — kulahan [c:50983046]
> （译文：前提是去匿名化永远不会成为现实。我个人不押这个注。）

评论区里还有人没搞清状况，顺手问出了围观群众最想问的那句。

> "How are you doing that?! Are you injecting JS into my browser somehow?!" — mrln [c:50984384]
> （译文：你这是怎么做到的？！你该不会往我的浏览器里注入了什么 JS 吧？！）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 赏金太低 | Shank | 这个数配不上一个公关灾难级问题 |
| 这是敲诈吗 | ozim | 研究者与敲诈者之间只有一条很细的线 |
| 不是敲诈 | rgbrenner | 事实难看不等于敲诈，要额外的要挟动作 |
| 楼主没要钱 | markdown | 用户在呼吁提高奖励，楼主没开口 |
| 半年工资不少了 | wolvoleo | 换算到当地薪资，这钱挺好 |
| 赏金的真正目的 | bri3d | 把漏洞从囤 0day 的路上引开 |
| 漏洞本身不算大 | sneak | 真泄露聊天正文才是大事 |
| 标题流就是资产 | tedd4u | 你愿意公开自己所有聊天标题的实时流吗 |
| 两个词就能认人 | jacquesm | AOL 搜索那次已经演示过了 |
| 去匿名化会越来越容易 | hn_throwaway_99 | 2006 年 AOL 泄露后媒体把人认了个遍 |
| 只影响 Gemini 用户 | einpoklum | 别再用 Google 的服务放弃隐私 |
| 拿不到身份就难用 | ShinyLeftPad | 除了「是同一个人」，你什么都不知道 |
| AI 在写 bug 也在找 bug | dawnerd | 评审已变成机械刷 diff |
| 评审就是走过场 | 0c3ca83 | 评审流程是「嘿 Gemini，能用吗」 |
| 像是实习生犯的错 | robertclaus | 含糊需求 + 判断力不足 |
| 这不是技术问题 | bathtub365 | 人推一把，AI 就能做出来 |
| 更像组织失职 | fasterik | 该问的不是模型水平，是组织无能 |
| 修复慢得离谱 | ashkankiani | 请再解释一遍软件是怎么被解决的 |
| 该做根因分析 | wereHamster | 可避免的问题该有 RCA |
| 调查只用自己的账户 | judge2020 | 楼主已经越界了 |
| Google 也曾追诉举报者 | plasticchris | 连指向不该访问的页面都有人被追 |
| 修复后订阅端仍是通的 | NobodyNada | 这条评论本身就是一份实时标题流 |
| 可能是故意设计的 | iririririr | 大概本来就在往别处送 |
| 去匿名化挡不住 | kulahan | 我不押这个注 |

## 总体情绪

这场讨论最后没有落在「Google 该罚多少钱」，而是分成三条线并行：一条算赏金与敲诈之间的法律边界，一条追查这 bug 是 AI 写的还是人放过的，一条则对着披露流程本身发难——研究者的测试范围、七十天的修复期、以及修复之后订阅端仍然畅通无阻这个事实。三个方向都指向同一个感觉：这是一件「每个人都知道该更小心、但没人能说清到底哪一步失守」的事。

作者在文章里留了一句最要紧的判断：Google 标记修复之后，watch 依然能被接受，只是没有事件流进来——除非你同时开着会话所有者的那个浏览器，否则你无法确认这条更新到底该发给谁。HN 上的读者把这句话读成了整件事的注脚：真正被写错的不是那个订阅接口，而是「这条通知属于谁」这个判断本身。

赏金 $31,337 发下来了，31337 是评论区认定的 leetspeak 写法（"eleet"）。而那些被订阅过的标题，仍然在每个人的侧边栏里排着队。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | I Got a Live Feed of Everyone's Gemini Chat Titles（主帖，568 分 / 153 条评论） | <https://news.ycombinator.com/item?id=50980867> |
| 2 | How I Got a Live Feed of Everyone's Gemini Chat Titles（作者原文：复现步骤、四个 HTTP 请求、字段结构与披露时间线） | <https://paul.koeck.dev/writeups/gemini-chat-titles> |
| 3 | Google and Alphabet Vulnerability Reward Program 规则（评论中引用的官方授权范围） | <https://bughunters.google.com/about/rules/google-friends/google-and-alphabet-vulnerability-reward-program-vrp-rules> |
| 4 | AOL search log release（2006 年分组搜索泄露事件，维基条目） | <https://en.wikipedia.org/wiki/AOL_search_log_release> |
| 5 | Missouri gov calls journalist who found security flaw a hacker（评论区提到的「举报漏洞被当作黑客威胁」旧案） | <https://arstechnica.com/tech-policy/2021/10/missouri-gov-calls-journalist-who-found-security-flaw-a-hacker-threatens-to-sue/> |
| 6 | F12 isn't hacking（另一则被援引的旧案报道） | <https://techcrunch.com/2021/10/15/f12-isnt-hacking-missouri-governor-threatens-to-prosecute-local-journalist-for-finding-exposed-state-data/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 568 分 / 153 条评论，入库 100 条）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段原样保留，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中技术细节（`gemini.google.com` 上的 IDOR 检查、Punctual 服务与 watch 订阅、object path 的前缀匹配、四个 HTTP 请求的流程、登出状态下拿到同一条事件流、owner 被设为 `is_public`、私有对象返回 `[16] UNAUTHENTICATED`、`objectPath.parts[2].string` 为聊天标题原文、`parts[0]` 为稳定假名标识符、*Vienna to Zurich by Train* / *Zurich Salary After Tax* / *Notice Period in Austria* 三个标题示例、11 月 19 日标记修复与 11 月 28 日复测、赏金 $31,337、作者只统计事件条数未读取他人标题）均取自作者原文；披露时间线的报告日期 2026 年 9 月 7 日取自评论区对时间线截图的转述，作者原文只给出相对天数。文中涉及 CFAA 与授权测试范围的判断为 HN 评论者个人观点，作者是否越界目前无官方结论，本站不做认定。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。涉及越权访问与订阅接口复现的内容仅用于讨论本文所引事件，不构成任何操作建议。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
