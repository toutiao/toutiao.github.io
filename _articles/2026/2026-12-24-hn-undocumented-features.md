---
layout: post
title: >-
  HN 未公开功能清单：501 karma 才能点踩，31 karma 才能给死帖翻案
date: 2026-12-24
hn_id: 51022690
categories: [articles]
excerpt: >-
  HN 把权力藏进 karma 门槛：攒够 501 karma 才能给别人的评论点踩，31 karma 才能给一条被杀的评论背书。这份每年被重新贴上首页的清单，把网站那套隐形的等级制度摆到了台面上。
tagline: >-
  HN 的宪法没公开，门槛却写得很清楚：501 karma 才能点踩，31 karma 才能复活。
---

> 来源：HN 讨论主帖 [Undocumented Hacker News Features](https://news.ycombinator.com/item?id=51022690)（542 分 / 159 条评论，2026-12-23 13:18 UTC 上线），外链为 minimaxir（Max Woolf）维护的清单仓库 [github.com/minimaxir/hacker-news-undocumented](https://github.com/minimaxir/hacker-news-undocumented)。本篇为单帖模式，候选池中无同主题的其它高分帖。
>
> 归档快照：主帖与评论于 2026-12-24 01:13 UTC 入库，入库 112 条评论（主帖记录原始 159 条，其中顶层评论 23 条），最后一条落在 2026-12-24 00:01。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 23 日，HN 首页出现了一份「网站说明书」：《Undocumented Hacker News Features》。它其实是一个 GitHub 仓库，标题《A List of Hacker News's Undocumented Features and Behaviors》，作者 minimaxir，仓库开头写明「与 Hacker News、Y Combinator 及任何 YC 支持的公司无隶属关系」。清单收集的是 HN 的 Guidelines 和 FAQ 里没有写、但确实生效的东西——权限门槛、降权算法、以及一批没走正门的入口。主帖在 HN 拿到 542 分、159 条评论。

门槛数字是最硬的部分。评论初始 1 分，且分数只对作者本人可见（防从众），最低可以掉到 -4 分，再往下点踩仍会扣作者 karma，但分数不再下降；想点踩别人，你得先有 501 karma。31 karma 才能给提交加 flag，flag 相当于「超级点踩」，足以把帖子压死；同一个 31 karma 门槛也用来给被判死的帖或评论背书（vouch），被 vouch 的帖子排名会恢复，甚至更好。251 karma 则能改顶栏颜色，默认是 #ff6600，YC 的 logo 会跟着一起变色。站点只有两位全职版主，Dan Gackle（dang）和 Tom Howard（tomhow），他们的评论回复被形容为「一份伪版主日志」，而 hn@ycombinator.com 是所有申诉的正门。

再往下是算法层。按 FAQ 的说法，HN 用投票环检测器拦下被判定为操纵投票的提交；FAQ 还提到「软件会压低过热讨论的排名」，清单把它写成「火焰战检测器」——一个经验规则是评论数超过分数时就降权，版主可以为正常的非火焰战讨论推翻这个降权。归档正文的目录部分还列着：对政治类、话题类、无 URL 帖、YC 公司帖和教程帖的隐式降权，投票影子封禁，隐藏回复链接，新用户绿用户名，以及 YC 创始人之间互见橙色用户名。

还有些是纯粹的功能彩蛋。`/latest?id=` 端点能让整个线程的评论倒序显示，也能单独把某个子线程倒序；12 月 25 日 UTC，HN 首页会换上圣诞主题——深红顶栏，排名数字红绿交替。按 UTC 算，明天就是。另外，网站会悄悄改你的标题：「10 Ways to use AI」会被改成「Ways to use AI」，标题里的「&」会被换成「and」，于是 Johnson & Johnson 变成 Johnson and Johnson。

这份清单本身不是新东西。作者说，最初做它是因为 dang 加了一个有趣的功能却没有写进文档，于是他记了下来；此后每隔一段时间，这个仓库就会被重新贴一次到 HN 上讨论。2026 年 12 月 23 日是又一次重贴，开场第一句就是抱怨「每年都有人把这个帖子再发一遍」。评论区随即分成两派：一派把它当成新人入门材料，一派认为标题误导——它更像一份「怎么操纵投票系统的说明书」，而且里面不少条目已经过时。

## 讨论焦点

### 一、一份每年重贴一次的清单

开场就是一句抱怨。

> "Maybe they should be documented, so we don’t have someone posting this story every year." — hk__2 [c:51022711]
> （译文：也许它们应该被写进文档，这样我们就不用每年都有人把这个帖子再发一遍。）

提交者本人的解释有点委屈。

> "In my defense, I was asked to post it..." — matheusmoreira [c:51022743]
> （译文：替我辩解一句，是别人让我发的……）

有人把往期讨论翻了出来。

> "Previous discussions in the past years of this github repo:" — HelloUsername [c:51023239]
> （译文：这个 GitHub 仓库在过去几年里的往期讨论：）

这条评论后面挂着 7 个链接，最早一个的帖子 ID 是 16437973，与本次主帖的 51022690 差着三百万量级。评论者自己写的是「过去几年里的往期讨论」——「每年重贴」不是修辞，而是一个已经持续多年的仪式。

真正把这份清单的来历说清楚的是清单作者本人。

> "Author of the list here: I contest the &quot;arrogant&quot; assertion. The main reason I made the list years ago in the first place was because there was a legit fun feature dang added (IIRC it was the HN-at-any-date feature and it wasn&#x27;t documented so I documented). Even after iteration, these features are not covered in either the Guidelines or FAQ." — minimaxir [c:51026546]
> （译文：清单作者在此。我反对「傲慢」这个说法。我最初做这份清单的原因，是 dang 加了一个正经有趣的功能（我记得是那个「HN 任意日期」的页面，它没有文档，于是我给它写了文档）。即便经过多轮修订，这些功能在 Guidelines 和 FAQ 里依然没有覆盖。）

起点是一个「文档员随手补文档」的小动作，十年后长成了一份把网站暗面全翻出来的档案。

### 二、藏在 karma 门槛后面的三种权力

先看最具体的一条：权限会被人悄悄收走。

> "I can still vouch, I just can&#x27;t vote or flag - close as I can figure, I flagged too many trollish, low-quality political comments from one side of the spectrum and not enough from the other, so now I am cast out forever, with no appeal.<br>I mean, I can still vote or flag, and I still do for some reason it just doesn&#x27;t do anything." — CommieBobDole [c:51026491]
> （译文：我还能 vouch，但没法投票也没法 flag——至少我是这么判断的：我从光谱的一侧 flag 了太多 trollish、质量低下的政治评论，从另一侧 flag 的不够，于是我现在被永久放逐，也没法申诉。<br>我的意思是，我还能投票、还能 flag，而且我也还在这么做，只是它不再起任何作用。）

机制层面的解释由一位安全研究员给出。

> "I believe it&#x27;s the case that for both flagging and vouching, the things you choose to promote or flag can impact whether the system continues to take your input. You aren&#x27;t really promised that a flag will kill something (in fact it rarely does) or that a vouch will restore it. But you should probably be pretty selective in what you flag and vouch!<br>There may also be hard kills that can&#x27;t be vouched for; I think this code (I don&#x27;t work for YC and am just guessing) is changing a lot lately, for instance with the automated LLM spam detector." — tptacek [c:51024143]
> （译文：我认为 flag 和 vouch 都是这样：你选择推广或标记的东西，会影响系统是否继续接收你的输入。没人保证你的 flag 就能杀掉什么（实际上很少能），也没人保证你的 vouch 能把它恢复回来。所以你 flag 和 vouch 的时候大概应该挑剔一点！<br>另外可能还存在无法被 vouch 救回的硬性击杀；我觉得这部分代码（我不为 YC 工作，只是猜）最近变化很大，比如那个自动化的 LLM 垃圾内容检测器。）

于是「你为什么突然没权限了」有了两个候选解释：立场用得过头，或者被判定为滥用。

> "Speaking of, I think automated LLM detection deserves a pull request to this repo, alongside what I suspect is the system shadow-disabling your ability to flag&#x2F;vouch&#x2F;downvote if you&#x27;re determined to be abusing it." — z2 [c:51025164]
> （译文：说到这个，我觉得自动 LLM 检测值得给这个仓库提一个 PR，同时我怀疑系统会影子禁用你 flag／vouch／点踩的能力——如果你被认定在滥用的话。）

门槛本身则是很多人完全没听说过的部分。

> "The 31 karma threshold for vouching is the part I had no idea about. It also explains a lot of threads where a perfectly reasonable comment shows up as dead and nobody seems to know why.<br>I wonder how many people ever find the vouch link at all. I only learned it existed from this thread." — qikeng222 [c:51024537]
> （译文：vouch 需要 31 karma 门槛这件事，是我完全不知道的部分。它也解释了很多帖子——一个完全合理的评论显示成 dead，却没人知道为什么。<br>我好奇到底有多少人见过那个 vouch 链接。我也是从这个帖子里才知道它存在。）

甚至连 vouch 本身都带配额。

> "I&#x27;m not sure if this is true or just my perception, but I&#x27;ve noticed that the more I vouch, my &#x27;vouching power&#x27; decreases. For example, if it&#x27;s the first time I&#x27;m vouching something in the past couple of weeks, the dead comment is immediately restored, but if I&#x27;ve already vouched that week, the comment stays dead." — vulcan01 [c:51030222]
> （译文：我不确定这是真的还是我的错觉，但我注意到我 vouch 得越多，我的「vouch 力」就越弱。举个例子：如果过去几周里我第一次 vouch 某个东西，那条 dead 评论会立刻被恢复；但如果我这周已经 vouch 过了，评论就仍然是 dead。）

把这几条拼起来，是一套完整的暗权力结构：501 karma 打开点踩，31 karma 打开 flag 与 vouch，251 karma 打开顶栏换色；而这些能力都可能因为「用得太多」而被系统悄悄收回，收回之后没有解释，也没有申诉通道。清单里写的是「谁有权限做什么」，评论区补上的是「权限会怎么消失」。

### 三、你的标题会被人悄悄改掉

最没有争议的一条功能，恰好是最容易让人受害的一条。

> "The system also modifies some submission headlines automatically. For instance leading numbers are dropped, eg “10 Ways to use AI” becomes “Ways to use AI”" — United857 [c:51023053]
> （译文：系统还会自动修改某些投稿的标题。例如开头的数字会被去掉，比如「10 Ways to use AI」会变成「Ways to use AI」。）

符号也会被替换。

> "Also you can&#x27;t use &amp;, it will be always replaced with and, so you can&#x27;t have Johnson &amp; Johnson in title, it will become Johnson and Johnson, Marks and Spencer, etc." — Markoff [c:51023961]
> （译文：另外你不能用「&」，它总是会被替换成「and」，所以标题里不能有 Johnson & Johnson，会变成 Johnson and Johnson、还有 Marks and Spencer 之类。）

清单作者自己也踩过另一个坑。

> "A fun title edit that always hit me is the first letter of a title will be uppercased: fine for headlines but bad for software library names." — minimaxir [c:51026888]
> （译文：有个总让我中招的标题改写是，标题首字母会被改成大写：对新闻标题来说没问题，对软件库名来说就麻烦了。）

问题不在于改写本身，而在于没有任何提示。

> "And because this feature has never been announced, and because HN offers no warning, affordance or feedback, 99% of people here don&#x27;t even know that&#x27;s a possibility and won&#x27;t notice until they see comments about it, and by then the edit window will likely have passed.<br>What would be better is if the forum showed you the changes it wanted to make beforehand and you had to approve them, rather than just expecting you to notice something afterwards.<br>edit: also, because this happens so often, actually check that the canonical URL points to the article and isn&#x27;t just the site&#x27;s domain, as it often is for SEO purposes." — krapp [c:51025499]
> （译文：因为这个功能从未被公布过，又因为 HN 不给任何警告、提示或反馈，这里 99% 的人甚至不知道它有可能发生，等看到别人评论里提起时才发现，而那时编辑窗口多半已经过了。<br>更好的做法应该是：论坛先把它想做的改动显示出来、让你确认，而不是指望你事后自己发现。<br>编辑：另外，因为这种事经常发生，顺便检查一下 canonical URL 指向的是文章本身，而不是像 SEO 用途那样只指向站点域名。）

一句话概括这条功能的荒诞：网站在你不知情的情况下修改你的文字，改完不告诉你，也不告诉你该怎么改回来。

### 四、second chance pool：被改写的时间戳

清单里最有价值的一项功能，是版主给冷帖第二次机会。

> "Yes, I literally learned about this in the last week.<br>I made my first Show HN post [0] for an HN tool that I built, and after emailing dang to give them a heads up on HN Firebase API load, he added my post to the second chance pool, and it went from 4 upvotes to 40+ and got fantastic feedback. :)<br>Second chance pool is awesome!" — abixb [c:51024319]
> （译文：是的，我真的是上周才知道这件事。<br>我为自己的一个 HN 工具发了第一条 Show HN 帖子，给 dang 发邮件提醒了一下 HN Firebase API 的负载之后，他就把我的帖子放进了 second chance pool，票数从 4 涨到 40+，还收到了很好的反馈。:)<br>Second chance pool 太棒了！）

被救回来的帖子的作者也确认了这种体验。

> "Ah, that &quot;second chance pool&quot; explains how a submission of mine had suddenly caused an influx of visitors days after I posted!" — bitrotlab [c:51023194]
> （译文：啊，那个「second chance pool」解释了我一个投稿为什么在我发出好几天后突然涌进一批访问者！）

代价是时间戳。

> "A great idea, but what I don&#x27;t like is that it changes the timestamps of the commrnts, which is not cool." — rationalist [c:51023272]
> （译文：好主意，但我不喜欢的是它会改评论的时间戳，这可不妙。）

这被说得更直白。

> "I agree those are legitimate concerns (and thank you for quoting them), but it&#x27;s rewriting history a la 1984.<br>To address those concerns, the first could be as simple as adding a &quot;Second chance&quot; label to the thread with an expandable explanation saying it might cause comments to appear with earlier timestamps.<br>The second would be a bit more work om the backend: have a hidden new&#x2F;altered timestamp for algorithm purposes, but a visible historical timestamp for when it was actually written." — rationalist [c:51024532]
> （译文：我同意那些顾虑是合理的（也谢谢你引用它们），但这就像 1984 那样在重写历史。<br>要回应这些顾虑，第一件事可以很简单：给帖子加一个「Second chance」标签，配一段可展开的说明，讲清楚它可能让评论显示成更早的时间戳。第二件则需要在后端多干点活：保留一个隐藏的新时间戳供算法使用，同时对外显示评论真正写下时的历史时间戳。）

而版主自己的说法被转述了出来。

> "For what it&#x27;s worth, dang says the alternative has (among other things) led to more confusion in the mods&#x27; experience [0]:<br>&gt; I relativized the timestamps for 2 reasons:<br>&gt; (1) if we didn&#x27;t do that, commenters would start asking &quot;why are there a bunch of comments here older than the OP they&#x27;re commenting on?&quot; - and our experience is that this leads to more confusion than the other way around; plus<br>&gt; (2) it seems unfair to have all the comments on the earlier thread plummet to the bottom of the new thread because they&#x27;re so much older." — aw1621107 [c:51023399]
> （译文：值得一提的是，dang 说另一种做法（除别的之外）反而在版主那边造成了更多混乱：<br>我之所以要相对化时间戳，有两个原因：<br>（1）如果不这么做，评论者会开始问「为什么这里有一堆评论比它们评论的那个 OP 还早？」——我们的经验是，这带来的混乱比反过来更大；<br>（2）让旧帖的所有评论因为时间过早而全部沉到新帖底部，似乎也不公平。）

两种说法都指向同一件事：这个池子不只是一个流量入口，它同时是一个排序工具——为了让老评论不沉底，版主顺带改写了它们的时间戳。

### 五、十二年老用户也不知道的功能

最常见的反应是「我早该知道」。

> "I&#x27;ve been reading HN for 15 years and didn&#x27;t know about most of this stuff.<br>I appreciate it immensely, and bookmarked it next to my main Hacker News bookmark. Now I know where to dig on &quot;slow news days.&quot;" — gwbas1c [c:51023570]
> （译文：我读 HN 已经 15 年了，里面大部分东西我都不知道。<br>我非常感激，已经把它收藏在主 HN 书签旁边。现在我知道「闲日」该去哪里淘货了。）

更老的一位给出了比例。

> "Ah, to be honest I’ve been on HN for 12 or 13 years now and I still found it useful.<br>I’d say at least 30% of the features listed in that repo are ones I didn’t know about, and probably another 30% I’d forgotten about or had only a hazy recollection of.<br>So let the haters hate: even as a relatively longstanding user I appreciated the post." — bartread [c:51023648]
> （译文：说实话我在 HN 待了 12 或 13 年，这份清单依然让我觉得有用。<br>我估计那个仓库里至少 30% 的功能是我完全不知道的，另外大概还有 30% 是我忘了、或者只有模模糊糊的印象。<br>所以就让他们恨去吧：即便作为一个相对长期的用户，我也欣赏这个帖子。）

有人是前一天才发现自己连一个页面都没听过。

> "After all these years of active participation, I also found out about &#x2F;active just yesterday." — Brajeshwar [c:51023729]
> （译文：参与这么多年，我昨天才知道还有 `/active` 这个页面。）

而新人把这份清单当成入门材料。

> "There are many not overly positive comments. I get it if you are experienced on the platform. I could see how it could get tiresome.<br>I&#x27;m new to HN - within days. I actually found this effort quite a helpful bootstrap. Perhaps you could re-frame this as a beginner aid - something to go over once in addition to the welcome post?" — paulmarkster [c:51023236]
> （译文：有很多不太正面的评论。如果你是平台上的老手，我能理解，这确实可能让人腻。<br>我是 HN 新人，才来几天。我倒觉得这份整理相当有引导作用。也许你可以把它重新定位成一份新手辅助材料——像欢迎贴那样通读一遍的东西？）

老用户对新用户的排斥，倒是被一句话说透了。

> "The only thing HN users hate more than other HN users is other <i>new</i> HN users. I dont think that will defend the post from the grumpy old men." — idiotsecant [c:51023548]
> （译文：HN 用户最讨厌的东西，比别的 HN 用户更讨厌的，就是别的<i>新</i> HN 用户。我不觉得这能替这个帖子挡住那帮爱发牢骚的老家伙。）

### 六、批评、时效，以及被 AI 淹没的首页

最系统的一条反对意见是：标题误导。

> "Title is misleading: this is not merely a list of site technical features (which are largely shown in the footer’s lists link) but also a great deal more of implied and direct moderation topics that are of little relevance to ongoing participants. I’m not contesting any of the claims made by it as I don’t intend to evaluate them, but for those who want just the features and don’t much care about minmaxing the voting systems, the footer Lists link has you covered:" — altairprime [c:51023029]
> （译文：标题有误导性：这不只是网站技术功能的清单（这类内容大部分在页脚的 Lists 链接里都有），它还包含大量隐式和显式的版主操作，对持续参与讨论的人来说意义不大。我不反驳其中任何说法，因为我并不打算去评估它们；但如果你们只想要功能、不太在乎怎么把投票系统玩到极致，页脚的 Lists 链接已经够了：）

他后面还补了一段关于帖子的两种死法。

> "(As a reminder against a particularly predictable conspiracy theory, if this post ends up [flagged], that’s a state that exclusively <i>user</i> flags cause, after which either user vouches or mod intervention can restore a [flagged] post to the homepage. Only post state [dead] represents either site defenses and&#x2F;or direct mod actions against a post.)" — altairprime [c:51023029]
> （译文：（提醒一下，免得某个特别可预测的阴谋论成立：如果这个帖子最后变成 [flagged]，那完全是<i>用户</i> flag 造成的状态，之后用户 vouch 或版主介入都能把它恢复到首页。只有 [dead] 这个状态，才代表站点自身的防御机制或版主的直接操作。）

也有人认为这份清单早就过时了。

> "Some of these no longer work.<br>For example, HN Classic (only posts from accounts created before February 2008) used to be my go-to, but the current top post on <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;classic">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;classic</a> is one from an account created 20 days ago.<br>As an old-head myself (account created in November 2008), I found it useful to see what other HN ancients found interesting, but it hasn&#x27;t worked as advertised in some time." — jperras [c:51024276]
> （译文：其中一些已经不能用了。<br>比如 HN Classic（只显示 2008 年 2 月之前注册的账号发的帖）以前是我最爱逛的，但 <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;classic">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;classic</a> 现在排第一的帖子，出自一个 20 天前才注册的账号。<br>我自己也算老骨头（2008 年 11 月注册），当年觉得看看其他 HN 老古董都在关注什么挺有用，但这东西有一段时间没按宣传的那样工作了。）

而最直接的一枪来自另一个方向：现在 HN 首页根本被 AI 帖占满了。

> "Is there an undocumented feature to remove all AI related posts, that are now 80% of the links here?" — Betelbuddy [c:51023155]
> （译文：有没有哪个未公开的功能可以清掉所有 AI 相关的帖子？现在这里的链接 80% 都是 AI。）

有人直接把这个需求做进了客户端。

> "Developer of HACK (iOS and Android) here. Yes, I&#x27;ve integrated each and everyone of these unknown pages to the app.<br>I recently updated the app to natively support iPhone Duo. Things like Split View (posts on left and comments on right) work.<br>There&#x27;s also a toggle to hide AI related posts from the feed." — busymom0 [c:51024670]
> （译文：我是 HACK（iOS 和 Android）的开发者。是的，这些没人知道的页面我全都集成进 App 了。<br>我最近更新了 App，原生支持 iPhone Duo，像分屏（左边帖子、右边评论）这样的功能都能用。<br>另外还有一个开关，可以把 AI 相关的帖子从信息流里隐藏掉。）

第三方 RSS 服务早就在做同一件事。

> "Lately I&#x27;ve been using hcker.news for feeds since it lets you filter out stuff like ai topics, post types and specific urls (hn just feels super oversaturated on ai lately so I&#x27;m taking a nice break):" — rdmuser [c:51023801]
> （译文：最近我在用 hcker.news 的 RSS，因为它能过滤掉 AI 话题、帖子类型和指定域名之类的内容（HN 最近在 AI 上实在过饱和了，所以我在休息一下）：）

当然，反方向的意见同样明确：不公开本身就是功能。

> "Keeping some features undocumented seems to be pretty effective at reducing their abuse. While it can be confusing at times, I like this solution by HN." — hootz [c:51022871]
> （译文：让一些功能保持不公开，似乎能有效减少滥用。虽然有时会让人困惑，但我喜欢 HN 的这个方案。）

> "security by obscurity ;)" — dorianmariewo [c:51022926]
> （译文：靠隐藏实现安全 ;)）

那么问题就绕回来了：清单本身让这些功能更可用，评论区的回答是「可用不等于可用得好」——投票权、复活权、标题权，每一项都有暗规则，而暗规则不写下来，就只能靠互相猜。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 该写进文档 | hk__2 | 写下来，就不用每年有人重贴一遍 |
| 不公开是反滥用手段 | hootz | 不写下来反而没人滥用 |
| 这就是隐藏式安全 | dorianmariewo | 「security by obscurity ;)」 |
| 权限会被系统悄悄收走 | CommieBobDole | 还能点，但点了不起作用，也没法申诉 |
| flag/vouch 影响系统是否听你说 | tptacek | 用得太凶，输入就会被降权忽略 |
| 可能是 LLM 检测误伤 | z2 | 怀疑系统会影子禁用滥用者的 flag/vouch/点踩 |
| 31 karma 是隐藏门槛 | qikeng222 | 合理评论变 dead，原来卡在积分门槛 |
| vouch 有配额 | vulcan01 | 这周已经 vouch 过，后面就救不活了 |
| 标题会被自动改写 | United857 | 「10 Ways to use AI」变成「Ways to use AI」 |
| 改写没有任何提示 | krapp | 99% 的人不会察觉，编辑窗口已经过去 |
| 首字母会被大写 | minimaxir | 新闻标题无妨，软件库名就麻烦了 |
| second chance pool 能救帖 | abixb | 4 票变 40+ 票 |
| 时间戳被改写等于改历史 | rationalist | 「像 1984 那样重写历史」 |
| 版主认为利大于弊 | aw1621107 | dang 说相对化时间戳是为了减少混乱 |
| 老用户也会受益 | bartread | 至少 30% 的条目此前完全不知道 |
| 参与多年才听说 /active | Brajeshwar | 昨天才发现还有这个页面 |
| 这是版主手段清单，标题误导 | altairprime | 大量篇幅在讲怎么把投票系统玩到极致 |
| 清单已过时 | jperras | HN Classic 首页已是 20 天前的新账号 |
| 需要隐藏 AI 帖的功能 | Betelbuddy | 「有没有未公开功能能干掉所有 AI 帖？」 |
| 客户端自己实现 | busymom0 | HACK App 里加了隐藏 AI 帖的开关 |
| 这帖子对新人有用 | paulmarkster | 建议改写成一份新手入门材料 |
| 老用户不爱新用户 | idiotsecant | HN 用户最讨厌的，是新的 HN 用户 |

## 总体情绪

这场讨论没有吵起来，但两派人看的是同一份清单的两面：一派把它当工具书——12 年老用户里至少三成条目是第一次见；另一派把它当「怎么操纵投票系统的说明书」，认为标题骗人、条目过时。两种读法其实都成立，因为这份清单同时是功能表和权限表。

真正被反复咀嚼的是那些数字。501 才能点踩、31 才能 flag 与 vouch、251 才能换顶栏颜色——这些不是彩蛋，是一道道实打实的门槛；再往下，flag 与 vouch 会因为「用得太多」被悄悄收回，收回之后没有解释、没有申诉、按钮还在但按下去不生效；标题会在你不知情的时候被改写；帖子被救回首页，代价是评论的时间戳被改写。清单把「谁有权限做什么」写清楚了，评论区则补齐了「权限会怎么消失」——两半拼起来，是 HN 这二十年实际运行的一整套等级制度。

所以这份每年重贴一次的 GitHub README，价值不在于它新，而在于它把一件众所周知的事做成了可查证的表格。HN 花了二十年把权力藏进积分里；这份清单把它们摆出来之后，大家才发现，最没被文档化的不是功能，是积分。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Undocumented Hacker News Features（主帖，542 分 / 159 条评论） | <https://news.ycombinator.com/item?id=51022690> |
| 2 | A List of Hacker News's Undocumented Features and Behaviors（清单仓库） | <https://github.com/minimaxir/hacker-news-undocumented> |
| 3 | HN Lists（页脚入口，altairprime 所指的官方功能列表） | <https://news.ycombinator.com/lists> |
| 4 | second chance pool | <https://news.ycombinator.com/pool> |
| 5 | HN Classic | <https://news.ycombinator.com/classic> |
| 6 | dang 关于 relativized timestamps 的旧讨论（aw1621107 引用） | <https://news.ycombinator.com/item?id=37771892> |
| 7 | 本次往期讨论之一（2014 年） | <https://news.ycombinator.com/item?id=16437973> |
| 8 | hnrss（第三方 RSS 集合，含 second chance pool） | <https://hnrss.github.io/> |
| 9 | hcker.news（可过滤 AI 话题的 RSS） | <https://hcker.news/feeds> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 542 分 / 159 条评论，2026-12-24 01:13 UTC 入库 112 条评论，其中顶层评论 23 条，最后一条评论落在 2026-12-24 00:01）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 karma 门槛（点踩 501、flag 与 vouch 31、顶栏换色 251、评论分数下限 -4）、算法层机制（投票环检测、火焰战检测器、隐式降权、影子封禁、用户名配色）以及圣诞主题（12 月 25 日 UTC）等条目，均来自清单仓库正文与目录，本站未做独立复现验证；HN 从未公开这些规则，其实际行为也可能已经变化。归档正文抓取被脚本上限截断在 8000 字符，second chance pool 之后的若干条目（含 Unvote Time Limits、Comment Collapsing、Shadowbanning、Hidden Reply Links、Green Usernames、Thin Black Bar、隐式降权与附加项）未纳入本文正文，仅在目录中可见。

关于 flag 与 vouch 权限被悄悄收回、vouch 存在配额、评论时间戳被相对化等说法，均为 HN 评论者本人的个人经验与推测，本站未据此作任何事实认定。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
