---
layout: post
title: >-
  没有第二个首页，但已经有了三个过滤器：HN 的「非 AI 页面」之争 — HN 讨论摘要
date: 2026-12-22
hn_id: 51004044
categories: [articles]
excerpt: >-
  一个 593 分的提问：能不能给 HN 加一个过滤掉 AI 帖的额外首页？两百多条评论里，方案已经落地了三个，争论却早就换了题——不是要不要 AI 帖，而是首页该由投票决定，还是由读者的耐心决定。
tagline: >-
  用 AI 过滤 AI：这场自救，最后还是得有模型来干。
---

> 来源：HN 讨论主帖 [Ask HN: Any way we could have an additional, non-AI frontpage?](https://news.ycombinator.com/item?id=51004044)（归档记录 593 分 / 231 条评论，2026-12-22 09:36 UTC 上线），主帖为 Ask HN 文本帖，无外链正文，正文只有一句：「Just to filter AI-related discussions off and go back to the variety we used to enjoy on this site.」（把 AI 相关的讨论滤掉，回到这个站以前那种多样性的状态）。本篇为单帖模式。
>
> 归档快照：主帖与评论于 2026-12-22 13:38 UTC 入库、13:44 UTC 刷新，入库 103 条评论（原始 231 条，归档侧按互动量筛选，非全量）；归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 22 日 09:36 UTC，HN 用户 pif 发了一个 Ask HN，标题是《Ask HN: Any way we could have an additional, non-AI frontpage?》，正文只有一句话：「Just to filter AI-related discussions off and go back to the variety we used to enjoy on this site.」（把 AI 相关的讨论滤掉，回到这个站以前那种多样性的状态）。帖子最后停在归档记录里的 593 分、231 条评论。

楼主要的其实很克制：不是要改现有首页，而是想要一个「额外的」（additional）页面。他在评论里专门解释了这个用词——原来的标题写的是 alternative（替代），后来改成 additional（附加），为的是澄清自己不是在提议动现在的首页。为了这一个词的差别，评论区来回辩了好几轮。

背景数字先摆出来。当天首页 30 条里有 18 条是 AI 帖（ptx 的数法），前十里有 7 条关于 Claude、另有 1 条是非 Anthropic 的 AI（egorfine），还有人说得更直白：一半的帖子根本不是 AI，是 Anthropic。有人说自己睡前在 HN 和 Duo 上刷，六个链接都跟 Anthropic 有关。

讨论很快分成两拨。一拨认为这是「自己建去」的事——想要什么就自己造一个；另一拨认为 HN 首页被 AI 淹没只是当下技术热点的正常投影。而在两拨之间，还挤着一批人：他们干脆在帖子里贴出了自己刚写好的过滤器——一个用 Gemma 4 26B 打标签的 Chrome 扩展、一个自己微调模型做的过滤站、一个非 AI 版 HN 的镜像。帖子发出不到一小时，三个方案已经排在评论里了。

## 讨论焦点

### 一、首页被淹成了什么样：四个人各数各的

最朴素的证据来自当天首页的清点。

> "Looking at the current front page, 18 out of 30 articles are about AI, not including this one. That&#x27;s a lot of manual clicking to hide them all, so I think automating it would be worthwhile." — ptx [c:51004965]
> （译文：看现在的首页，30 篇文章里有 18 篇是关于 AI 的，还不算这个帖。要手动点掉这么多挺费劲的，所以我觉得值得自动化。）

> "This is getting totally insane. Of top 10 articles today, 7 are about claude and 1 more about non-anthropic AI.<br>Can we breathe a bit?" — egorfine [c:51004437]
> （译文：这已经离谱到头了。今天前十里有 7 条是关于 Claude 的，还有 1 条是非 Anthropic 的 AI。我们能喘口气吗？）

但立刻有人指出，问题其实不在 AI，在 Anthropic。

> "Seriously half of the posts are not even AI, it&#x27;s just Anthropic." — _ache_ [c:51004645]
> （译文：说真的，一半的帖子根本不是 AI，就是 Anthropic。）

> "In bed scrolling HN and in my Duo, six links are Anthropic-related. I scroll and there’s more. Good grief!" — NetOpWibby [c:51004540]
> （译文：睡前在 HN 和 Duo 上刷，六个链接都跟 Anthropic 有关。我往下划，还更多。天哪！）

这四条加起来其实给出了两个不同的抱怨对象：一个是话题（AI），一个是公司（Anthropic）。这个区分在后面的讨论里越来越关键。

### 二、楼主只要一个「额外」的页面，而这一页为什么还是难

楼主自己先把话说清楚了。

> "I modified &quot;alternative&quot; to &quot;additional&quot; in the question to clarify that I&#x27;m not proposing to tweak the current homepage." — pif [c:51004241]
> （译文：我把问题里的「alternative」改成了「additional」，是想说清楚我不是提议去调整现在的首页。）

可评论区第一反应不是讨论怎么做，而是解释为什么首页会变成这样。最有代表性的一种解释是结构性归因。

> "HN is owned by YC but they don&#x27;t hold any editorial control. A much more likely explanation is that them being owned by YC just makes it much more popular among YC founders and startup-adjacent people, which mostly care about AI nowadays" — flexagoon [c:51004786]
> （译文：HN 由 YC 持有，但 YC 并不掌握编辑权。更可能的解释是：被 YC 持有只是让它在 YC 创始人和与创业圈相邻的人中更受欢迎，而这些人大多如今只关心 AI。）

> "I wouldn&#x27;t go so far as to say it&#x27;s intended, but it is inevitable simply given the nature of the industry, SV and HN being a hub for YCombinator and startups.<br>There isn&#x27;t much one can actually do when most people here genuinely no longer care about anything but AI." — krapp [c:51004807]
> （译文：我不敢说这是故意的，但考虑到这个行业的性质，这几乎不可避免——硅谷和 HN 本来就是 Y Combinator 和创业公司的枢纽。当这里大多数人真的已经不再关心 AI 以外的任何事，你也做不了什么。）

面对这种解释，楼主直接顶了回去：他说这些话的人跟他一样清楚首页现状，问题不是「站点在正常运作」，而是「我要另一个选择」。

> "&gt; the site working as expected<br>Which nobody is contesting. This is a request for an alternative." — pif [c:51004821]
> （译文：> 站点在正常运作——没人有异议。我这个请求，是想要一个替代选项。）

> "&gt; AI-related posts are relevant to the interests of many<br>And that&#x27;s perfectly fine. But how could they be negatively affected by an additional page covering more than one topic?" — pif [c:51004232]
> （译文：> AI 相关的帖子对很多人来说是切题的——这完全没问题。但一个覆盖不止一个话题的额外页面，怎么会反过来损害它们呢？）

而「站点在正常运转」这个说法本身也不是稻草人，它是讨论里最扎实的一派意见。

> "Well that’s right, this is a site about tech (ok, more properly anything that’s interesting to us nerds, but largely tech) and at the moment, this is the main thing in tech. People are interested. This amount of discussion at moments like this is the site working as expected." — Chance-Device [c:51004792]
> （译文：没错，这是个技术站（好吧，更准确地说，是我们这些书呆子感兴趣的任何东西，但基本是技术），而眼下技术圈最热的就是这个。大家关心。这种时刻出现这种讨论量，正是这个站在正常运转。）

### 三、「你要就自己建」：投票即兴趣的旧账

最快的一种回应是：这种页面早就有，缺的只是你的动手能力。

> "If you want it, you have to create it. Venture capitalists won&#x27;t." — bonehurtjuice [c:51004151]
> （译文：你想要的话，就自己建。风投不会替你建。）

> "Upvoted as the right answer - this is all customisable and if OP wants a different experience, they can build it, or use someone else&#x27;s solution." — marcus_holmes [c:51005043]
> （译文：投成正确答案——这些都是可自定义的，楼主如果想要不一样的体验，自己建一个，或者用别人的方案就行。）

支撑这套说法的，是 HN 最老的一条共识：首页的位置是投票和评论买来的。

> "If something gets to the front page, it means people are interested in that something, because they vote and comment.<br>You propose to display on front page stuff that is more interesting to you but less interesting for most folks?" — rawsyn [c:51004461]
> （译文：一个东西能上首页，就说明人们对它感兴趣，因为他们投票、评论。你是想在首页放一些对你更有趣、但对大多数人没那么有趣的东西？）

反对最省事做法的是另一种顾虑：过滤一旦做成用户自定义，每个人看到的首页就都不一样了。

> "It might be nice if we could just have a list of keywords to filter out on our profiles. But I guess that would cause everybody to get a different frontpage and defeat the point of the site a little." — hcaz [c:51004253]
> （译文：要是在个人资料里放一份关键词过滤列表就好了。不过那样每个人看到的首页都不一样，多少有点违背这个站的初衷。）

### 四、方案已经落地：三个过滤器，以及它们的误伤

楼主还在提问时，评论区已经开始贴成品了。

第一个是 Chrome 扩展，用 Gemma 4 26B 给帖子打标签。

> "It uses Gemma 4 26B to tag stories and generate tl;drs. It also highlights new stories and busy comment threads, but everything can be toggled off in the settings if you only want the filtering." — olalonde [c:51004212]
> （译文：它用 Gemma 4 26B 给帖子打标签并生成 tl;dr。也会高亮新帖和评论热闹的帖，但这些都可以在设置里关掉，只留过滤功能。）

第二个是自建微调模型的过滤站，顺带把第一个方案的误伤率算了出来。

> "unslop.news hides too many non-ai stories (about 25 of the 106 it hid from today&#x27;s frontpage are false positives)." — postalcoder [c:51004391]
> （译文：unslop.news 藏掉的非 AI 帖太多了（它今天从首页藏掉的 106 条里，大概 25 条是误伤）。）

对这件事最省事的评价只有一句。

> "used the AI to kill the AI posts... very nice... gemma 4&#x27;s pretty good model for its size." — anshumankmr [c:51004307]
> （译文：用 AI 来杀 AI 帖……不错……gemma 4 以这个体量来说算是个好模型了。）

也有人干脆不用模型，只用手工维护的提交页。

> "Doing what I can: 23 of past 30 posts here non-AI" — bookofjoe [c:51005610]
> （译文：我尽力了：我这儿过去 30 条里有 23 条是非 AI 的。）

而用上之后的第一反应，是惊喜。

> "A bit of a boiling frog realisation for me after using this and instantly finding several links I was interested in. Something that almost never happens using this site anymore." — MDTHLN [c:51004956]
> （译文：用了之后我有点「温水煮青蛙」的感觉——一下子翻出好几条我感兴趣的链接。这种事在这个站上已经几乎不会发生了。）

而最先把这个讽刺说破的，正是那些自己也在造 AI 工具的人。

> "The irony is not lost on me that i have to use a AI developed tool for Visual Testing to filter Hackernews according to my interests." — srid68 [c:51004476]
> （译文：这讽刺性我没法忽视：我得用一个 AI 开发的工具来做视觉测试，才能按我的兴趣过滤 Hacker News。）

### 五、也许比过滤更省事：分组、标签，以及 Lobsters 的教训

讨论里出现的替代方案不止一种。出现频率最高的一个是：不要过滤，把同话题的帖子归堆。

> "Rather than having a separate front page, just group the multiposts that are about the same damn exact same topic. Might actually get some breathing room for other news rather than the same topic regurgitated with different seasoning just for the sake of content." — northernsausage [c:51004808]
> （译文：与其另开一个首页，不如把讲同一个话题的多篇帖子归到一起。这样别的新闻大概能喘口气，而不是同一个话题换个调味料反复端上来。）

这个方案被进一步看好，理由很实际：分组不需要就「什么算 AI 帖」达成共识。

> "yeah grouping makes more sense than a filter. a lot of today&#x27;s front page is the same anthropic news over and over. and with grouping nobody has to agree on what counts as an ai post" — miguelangelxram [c:51005354]
> （译文：对啊，分组比过滤更合理。今天首页很多内容就是同一条 Anthropic 新闻翻来覆去。而且分组的话，就没人需要就「什么算 AI 帖」达成一致了。）

还有人对同一话题的重复给出了更具体的数字。

> "on edit: as an example, right now there are 3 Opus 5.6 posts on the front page." — bryanrasmussen [c:51004185]
> （译文：补充一句：举个例子，现在首页上有 3 篇 Opus 5.6 的帖子。）

如果走标签路线，难题就换了一个：不是代码，是共识。

> "It shouldn&#x27;t but if you look at Lobsters attempt to implement a vibe-code tag you&#x27;ll see that people have very different takes on the meaning.<br>I&#x27;d guess that adding a tagging system to HN would have the same problem. It&#x27;s not the code needed to support tagging that&#x27;s the problem, it&#x27;s tagging posts consistently and for users to agree on what it means. E.g. Should all posts about Nvidia and OpenAIs finances be tagged &quot;AI&quot;, should a project that happens to use Claude to generate 80% of its code be tagged AI, despite the project itself being unrelated to AI?" — mrweasel [c:51004486]
> （译文：本来不该这样，但你看看 Lobsters 想做 vibe-code 标签时的情况，就会发现大家对这词的理解差别很大。我猜 HN 要加标签系统也是同样的问题。难的不是支撑标签的代码，而是给帖子一致地打标签、并让用户对标签含义达成共识。比如：关于 Nvidia 和 OpenAI 财务的帖子都该打「AI」吗？一个用 Claude 生成了 80% 代码的项目，该打 AI 吗，尽管这个项目本身跟 AI 无关？）

对标签这件事，还有一份更细的方案。

> "I would tag the Nvidia and OpenAI finances post as AI-related and a post on project that used Claude to generate 80% of its code as AI or &quot;somewhat AI&quot; if there were three options: AI, somewhat AI and &quot;to my understanding barely or no AI&quot;.<br>It wouldn&#x27;t matter if there are differences in interpretation. In any interpretation those two filters would be better than no filter." — khahlsvr [c:51004930]
> （译文：关于 Nvidia 和 OpenAI 财务的帖子我会打成 AI 相关；一个用 Claude 生成 80% 代码的项目，在有三档标签（AI、有点 AI、以及「据我理解基本没 AI 或完全没 AI」）的情况下，我会打成 AI 或「有点 AI」。就算大家理解有分歧也没关系——不管怎么解释，这两个过滤器都比没有过滤器强。）

而 Lobsters 恰好是一个现成的对照组：它一直被当成「有标签所以能过滤」的样板。典型说法是，去 Lobsters 看真正的软件工程文章——

> "Even if AI is on there, it&#x27;s tagged so you can easily filter it out." — ashkankiani [c:51004667]
> （译文：就算上面有 AI 帖子，也打了标签，所以很容易过滤掉。）

> "Articles that would previously receive a tag due to their heavy AI usage are no longer tagged as such, so you can not have a non-AI frontpage anymore." — bramhaag [c:51004855]
> （译文：以前那些因为大量使用 AI 而被打上标签的文章，现在不再被打标了，所以你已经没法拥有一个非 AI 首页。）

HN 自家的 /classic 也救不了场：它在投稿上只统计老账号的 upvote，一直是不少人偏爱的版本。

> "I used to prefer it, but older accounts seem to be quite preoccupied with AI as well." — layer8 [c:51006174]
> （译文：我以前更偏爱它，但老账号好像也都满脑子 AI。）

### 六、这不是 AI 疲劳，是 Anthropic 疲劳

讨论到后半段，出现了这场讨论里最锋利的一句判断。

> "There’s your answer: you’re not tired of AI, you’re just tired of Anthropic. A large share of the recent wave of posts have actually been discussing reasons to <i>stop</i> using Anthropic." — odyssey7 [c:51005738]
> （译文：答案在这儿：你不是厌倦 AI，你只是厌倦 Anthropic。最近这波帖子里有很大一部分，其实讨论的就是怎么停用 Anthropic。）

如果这句成立，那么「非 AI 首页」就不只是一份阅读偏好，更像是针对同一家公司的记账。楼主之外，也有人把这种情绪描述得相当具体。

> "I’m adding my name to the request because the number of posts about AI has exceeded some virtual limit. So it would be great if we could simply filter out (some switch, maybe?) those AI-related posts.<br>I am interested in AI. But sometimes I’d like to read something other than people showing off what they’ve vibecoded (most of cases), or how amazing the new LLM model is…" — sixtyj [c:51004979]
> （译文：我来加个名，因为关于 AI 的帖子数量已经超过某个虚拟上限了。要是能有个开关把这些 AI 相关的帖子滤掉就太好了。我对 AI 是感兴趣的。但有时候我想看点别的，不是大家在展示自己 vibe coding 出来的东西（大多数时候），也不是新的 LLM 模型有多惊艳。）

> "It&#x27;s just a bit boring I guess. Especially because it&#x27;s a work tool by and large, it&#x27;s like HN has turned from a fun tech curiosities site into a bulletin board for the shifting landscape of my job specifically. I should be reading on company time, it&#x27;s that laser focused." — ehnto [c:51006116]
> （译文：我猜就是有点无聊吧。尤其因为它基本上是个工作工具：HN 已经从一个有意思的技术奇闻站，变成了我这份工作的格局变动的公告板。我应该在上班时间读它的，它聚焦得厉害。）

而针对这种情绪，另一派人开始反击，方式是把它定性为表演。

> "God, this performative hatred is exhausting. I beg of y&#x27;all: please, <i>please</i> look up. This isn&#x27;t a fad, this isn&#x27;t an annoying little detail in the news. Your career is over. Your life plans are completely invalid -- <i>all</i> of them. Please look up.<br>We need y&#x27;all over here with us in reality :(" — bbor [c:51004828]
> （译文：天哪，这种表演式的憎恨真让人疲惫。我求求你们：拜托，拜托去查一查。这不是一时风潮，这不是新闻里一个烦人的小细节。你的职业生涯结束了。你的人生计划全部作废——全部。请去查一查。我们需要你们回到现实里来 :( )

> "Bigger irony is a tech community digging their heads into the sand due to what&#x27;s one of the greatest leap forward in the history of our species." — bikvfeee [c:51004516]
> （译文：更大的讽刺是，一个技术社区正把头埋进沙子里，因为眼前这件事是本物种历史上最伟大的一次跃迁之一。）

反击的论点最后落在「历史尺度」上：AI 到底有多重要，取决于你用多长的尺子量。

> "It seems to me that the most consequential technology in human history will have its course set in the next few months. It&#x27;s no wonder that a tech-savvy group likes to talk about it a lot." — Buttons840 [c:51004773]
> （译文：在我看来，人类历史上最有颠覆性的技术，将在接下来几个月里定下它的走向。一群技术圈的人爱聊它，这有什么奇怪的。）

> "controlling fire and electricity and agriculture has done significantly more than cutting cancer and similarly impactful problems, and those two are just the beginning of the list. &quot;AI is the most consequential tech&quot; is only true if you think inside decades, not &quot;in human history&quot;. you can&#x27;t see into future, pretending otherwise is buying into marketing and hype." — ShinyLeftPad [c:51006121]
> （译文：掌控火和电、发明火药、搞农业，这些对人类做的事，比治愈癌症之类有影响力的问题多得多，而且那两件还只是这份名单的开头。「AI 是最有颠覆性的技术」这句话，只有在你把尺度放在几十年内、而不是「人类历史」内的时候才成立。你看不见未来，装作看得见就是在买营销和炒作。）

当然，也有人拒绝把所有原因都算到 AI 头上。

> "I wouldn&#x27;t leap to conspiracy theories off the jump, right now I&#x27;m relying on HN as the source of AI news, as I&#x27;m sure many other technologists are.  That&#x27;s why there&#x27;s so many AI posts." — fouc [c:51004614]
> （译文：我现在还不想一下子跳到阴谋论：我正在把 HN 当作 AI 新闻的来源，我想很多技术人也是这样。这就是 AI 帖子这么多的原因。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 首页已被 AI 淹没 | ptx | 30 条里 18 条是 AI，手动点掉太费劲 |
| 问题其实是 Anthropic | `_ache_` | 一半帖子不是 AI，是 Anthropic |
| 只要一个额外页面 | pif | 改的是 alternative 还是 additional，不动现在的首页 |
| 站点行为正常 | Chance-Device | AI 就是当下技术圈最热的事，讨论多正说明站点在运转 |
| 结构性原因 | flexagoon | YC 持股让它在创始人群体里更受欢迎，那批人现在只关心 AI |
| 行业必然 | krapp | 硅谷和 HN 是 YC 枢纽，大部分人不再关心别的 |
| 你要就自己建 | bonehurtjuice | 想要的东西自己建，风投不会替你建 |
| 首页该由投票决定 | rawsyn | 上首页说明大家关心，你只是对自己更感兴趣 |
| 过滤会因人而异 | hcaz | 每人一份关键词过滤，首页就各不一样了 |
| 方案已经存在 | olalonde | 帖子发出十几分钟就贴出用 Gemma 4 26B 打标签的扩展 |
| 过滤会误伤 | postalcoder | unslop.news 今天藏掉的 106 条里约 25 条是误判 |
| 分组比过滤更省事 | northernsausage | 把同话题的帖子归堆，就不用争什么算 AI 帖 |
| 难的是标签共识 | mrweasel | 难的不是代码，是一致打标签并让用户认同含义 |
| 标签可以分档 | khahlsvr | AI / 有点 AI / 基本没 AI，三档足够 |
| Lobsters 也退化了 | bramhaag | 现在只有 AI 研发本身打标签，非 AI 首页已经做不成 |
| /classic 救不了 | layer8 | 老账号也满脑子 AI |
| 不是 AI 疲劳 | odyssey7 | 你只是厌倦 Anthropic，这波帖子在讨论如何停用 Anthropic |
| 疲劳是表演 | bbor | 这不是一时风潮，你们的人生计划全部作废，去查一查 |
| 尺度之争 | ShinyLeftPad | 以「人类历史」为尺，控火控电比治癌更有影响力 |

## 总体情绪

这场讨论最有意思的地方，是它几乎没有变成一场关于 AI 的讨论。楼主提的是一个产品问题——要不要多一个页面；评论区交出来的答案却是一串已经跑起来的代码：Gemma 4 26B 打标签的浏览器扩展、自己微调模型的过滤站、非 AI 版 HN 的镜像。人不愿意改的不是自己的耐心，是自己的浏览器书签。

另一条暗线更狠：疲劳的对象根本不是 AI，是 Anthropic。这解释了为什么「非 AI 首页」这个需求会在这个时间点爆掉——它与其说是一份阅读偏好，不如说是对同一家公司反复占用首页的一种记账方式。而反对者那边也没错：投票和评论就是兴趣的表达，首页被填满就是兴趣的结果。两种说法都能自洽，所以这场架从一开始就没有裁判。

真正落地的只有一种解法：过滤器可以用模型写，但愿意为「我只想要一半的首页」付出点击成本的，永远是那批真的还想读点别的人。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Ask HN: Any way we could have an additional, non-AI frontpage?（主帖，归档记录 593 分 / 231 条评论） | <https://news.ycombinator.com/item?id=51004044> |
| 2 | unslop.news（评论区多处提到的现成过滤器） | <https://www.unslop.news/> |
| 3 | better-hn：用 Gemma 4 26B 打标签的 Chrome 扩展 | <https://github.com/alpha21/better-hn> |
| 4 | hcker.news（自建微调模型过滤站） | <https://hcker.news/?view=frontpage&ai=exclude> |
| 5 | non-ai-hacker-news（帖子发出四十多分钟时贴出的第三个方案） | <https://non-ai-hacker-news.maxharrison.me> |
| 6 | HN classic（投稿只统计老账号 upvote 的列表页） | <https://news.ycombinator.com/classic> |
| 7 | Lobsters：AI/LLM 标签规则变更公告 | <https://lobste.rs/s/h0eate/updates_site_guidelines_ai_llm_tags> |
| 8 | 相关帖：It's already too late（归档记录 910 分 / 842 条评论） | <https://news.ycombinator.com/item?id=50978627> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖归档记录 593 分 / 231 条评论，实际入库 103 条；归档侧按互动量筛选，非全量）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖为 Ask HN 文本帖，正文只有一句「Just to filter AI-related discussions off and go back to the variety we used to enjoy on this site.」，无外链文章；本文的原文概要与事实细节取自主帖本身、归档评论，以及评论区引用的第三方过滤器与列表页。

文中出现的过滤器站点与工具（unslop.news、better-hn、hcker.news、non-ai-hacker-news、Lobsters 标签规则、/classic）均来自评论者本人的陈述，其分类效果、误伤率与「使用 Gemma 4 26B 打标签」等说法未经本站独立验证；「30 条里 18 条是 AI」「106 条里约 25 条误伤」「首页 3 篇 Opus 5.6 帖」等数字为相应评论者当时的主观统计，随首页刷新会变化。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
