---
layout: post
title: >-
  Ladybird 上了 Windows：642 分热帖围观第四个浏览器引擎，和它还没算清的账
date: 2026-12-31
hn_id: 51120999
categories: [articles]
excerpt: >-
  Ladybird alpha 出了 Windows 原生版：Direct3D 渲染、GPU 解码、沙箱跑网页内容，只支持 x64。
  642 分、226 条评论的 HN 帖里，有人当天装上、直接在 Ladybird 里回了帖，也有人报出 2–4GB 内存、
  YouTube 播一分钟就停；真正吵起来的是这浏览器靠什么活下去。
tagline: >-
  第四个引擎上了 Windows，安全承诺还是那句「欢迎来黑我们」。
---

> 来源：HN 讨论主帖 [Ladybird is now available for Windows](https://news.ycombinator.com/item?id=51120999)（642 分 / 226 条评论，2026-12-30 16:50 UTC 上线，链接贴），外链为 Ladybird 官方博客 [Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/)（正文抓取成功，1592 字符）。
>
> 本篇为集群模式：同一主题（Ladybird 从 alpha 走向大众）在归档中可并入另外五帖——11 月 23 日的 [Ladybird is now in alpha](https://news.ycombinator.com/item?id=50614249)（2492 分 / 656 条评论，下文标 `[thread 2]`）、Ars Technica 的 [Ladybird browser's first downloadable alpha is surprisingly capable](https://news.ycombinator.com/item?id=50663666)（91 分 / 80 条评论，`[thread 3]`）、The Register 的 [Indie web browser Ladybird enters alpha testing](https://news.ycombinator.com/item?id=50664104)（88 分 / 3 条评论，`[thread 4]`）、12 月 16 日的 [Ladybird 2026.51.0 (alpha) released with browser extension support](https://news.ycombinator.com/item?id=50922999)（115 分 / 11 条评论，`[thread 5]`）、12 月 25 日的 [Ladybird 2026.52.0 (alpha); password manager improvements, among others](https://news.ycombinator.com/item?id=51049698)（215 分 / 62 条评论，`[thread 6]`）。
>
> 归档快照：主帖外链正文于 2026-12-30 21:05 UTC 抓取入库（正文 1592 字符），归档入库 100 条评论（原始 226 条，来自 79 个不同账号），评论时间 2026-12-30 16:59 至 20:52 UTC；thread 2 入库 139 条（原始 656 条，102 个账号）；thread 3 入库 80 条（原始 80 条，48 个账号）；thread 4 入库 3 条；thread 5 入库 11 条；thread 6 入库 75 条（帖内计数 62 条，53 个账号）。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 30 日，Andreas Kling 在 Ladybird 官方博客宣布 Windows alpha 上线，版本号 2026.53.0。他的开场白解释了为什么比原计划早了：「We were originally going to do this much later. But so many of you kept asking for it that we made it a priority, and here we are.」这是原生 Windows 构建，和 macOS、Linux 版共用同一套引擎：页面用 Direct3D 绘制，视频在 GPU 上解码，网页内容跑在沙箱里；还接进了 Windows 自带的拼写检查、媒体控制等服务，新版本可以自动下载安装。目前只支持 x64。

他把话说得很实在：Windows 版是三端里最年轻的，「expect some bugs that macOS and Linux don't have」；alpha 阶段对安全不作任何承诺——「If you break into Ladybird on Windows, please tell us how so we can fix it.」（如果你能黑进 Windows 版 Ladybird，请告诉我们，我们好修。）报 bug 的流程也已经产品化：浏览器内直接报告坏掉的网站，崩溃后可以先读崩溃报告，再决定要不要发出去。

背景要交代清楚。Ladybird 是从 SerenityOS 项目分出来的独立浏览器，11 月 23 日刚发布第一个可下载 alpha（当时只有 macOS 和 Linux），那次 HN 帖拿到 2492 分。它的引擎是从零自研的：「The engine is our own, built from the ground up, and not a fork.」——不基于 Chromium 的 Blink，也不基于 Firefox 的 Gecko，是 web 上的第四个引擎实现。Ars Technica 的实测（2026.47.8，机器是 Ryzen 7 8745HS / 16GB DDR5 / Fedora 44 / KDE Plasma 6.8.3）给出的评价是它「几乎不像 alpha」：多标签切换是瞬间的，选项菜单意外地齐全，默认搜索引擎是 "None"，还自带可自定义列表的内容拦截器。项目本体是 501(c)(3) 非营利组织，靠企业赞助与个人捐赠，官网明确写着不接默认搜索分成、赞助方不参与路线图。

迭代节奏也值得记一笔：12 月 16 日的 2026.51.0 加入浏览器扩展支持（115 分），12 月 25 日的 2026.52.0 带来密码管理器改进（215 分），12 月 30 日的 2026.53.0 直接把 Windows 摆上台面。所以这 642 分不是一次「新浏览器发布」，而是第四个引擎第一次走到最大的一块用户市场门口。

## 讨论焦点

### 一、装机实测：当天就有人在 Ladybird 里回了帖

第一条回帖就是现场直播。

> "Finally! Congratulations to the Ladybird team on the wonderful release, I&#x27;m commenting this from Ladybird on Windows right now, and haven&#x27;t encountered any issues so far." — macic [c:51121208]
> （终于！恭喜 Ladybird 团队发布这么棒的东西，我这条评论就是现在在 Windows 上的 Ladybird 里发的，暂时没遇到任何问题。）

紧接着的是问题清单。

> "So far browsing is fast. Youtube doesn&#x27;t work. Stops after a minute or so." — pks016 [c:51123567]
> （目前浏览速度很快。YouTube 用不了，播一分钟左右就停。）

uBlock 的情况比 YouTube 好。

> "Surprisingly usable for an alpha and very fast. uBlock Origin works reasonably well. Most of the sites that I frequent render reliably. Good stuff." — microflash [c:51121540]
> （对一个 alpha 来说出乎意料地好用，而且很快。uBlock Origin 工作得相当不错，我常去的大部分站点渲染都很稳。东西不错。）

但马上有人问了一个更硬的技术问题，而且问的是 Windows 版特有的那部分。

> "Wonder if 2026.53.0 uses AppContainer and Job Objects for the sandbox. Locking down Direct3D and GPU video decode is a separate problem from the Linux and macOS builds." — jwu94 [c:51121402]
> （不知道 2026.53.0 的沙箱用的是不是 AppContainer 和 Job Objects。把 Direct3D 和 GPU 视频解码锁住，跟 Linux、macOS 版完全是两个不同的问题。）

这个疑问的更具体版本在 11 月的 alpha 帖里已经出现过一次。

> "I tested a Windows build earlier this year. It was using 127.0.0.1 sockets for IPC between processes, you can&#x27;t even assign an ACL to secure a socket. Not sure if that&#x27;s changed since then." — Randor [c:50616309] [thread 2]
> （我今年早些时候测过一个 Windows build，它用 127.0.0.1 socket 做进程间 IPC，连给 socket 设 ACL 都做不到。不知道现在改了没有。）

两条合起来说明「原生 Windows 版」的真实分量：渲染和日常浏览确实快，但沙箱隔离在 Windows 上要另起炉灶，而这恰好是官方明确不承诺的那一块。

### 二、第四个引擎：不是谁的 fork，但也不是什么都自己造

先确认一件事：这个浏览器跟 Chromium 和 Firefox 没有血缘关系。

> "No way! Been waiting for this for a long time. For those who don&#x27;t know, Ladybird is an independent browser implementation, not using the chrome or firefox engines." — Feathercrown [c:51121152]
> （不会吧！我等这个等了很久。给不了解情况的人补一句：Ladybird 是独立实现的浏览器，不用 Chrome 或 Firefox 的引擎。）

引擎独立，但项目并没有拒绝现成零件。

> "Ladybird ditching a bunch of self developed libraries for production grade ones (like sqlite or skia) helped them immensely improve their browser.<p>But I can&#x27;t help but feel nostalgic at the original hacker spirit of LB+SerenityOS." — kvuj [c:50614419] [thread 2]
> （Ladybird 把一批自研库换成生产级库（比如 sqlite、skia），这对浏览器是巨大的提升。不过我还是怀念当年 LB + SerenityOS 的黑客精神。）

「独立」的边界于是立刻变成一个立场问题：住在大厂代码托管里的组件，算不算沾了别人的血缘。

> "Skia and especially ANGLE are the ones I have the most moral contention to :D<p>More generally if it&#x27;s a big component and it lives under chromium.googlesource.com I think it&#x27;s kind of cheating IMO." — sorrywhat [c:50615012] [thread 2]
> （Skia 尤其是 ANGLE 是我道德上最在意的两个。一般说来，如果某个大件住在 chromium.googlesource.com 里，我觉得这多少算作弊，至少我是这么看。）

另一边的读法更朴素，也更接近这个项目存在的理由。

> "While we can debate the merit of AI’s impact on society generally, one thing that seems unequivocally positive is the ability to undo de facto software monopolies like Chromium.  The rate of progress that Ladybird has seen recently would never have been possible a couple of years ago.  Quite impressive, even if you have no plans to switch away from Firefox or whatever." — cyanmagenta [c:50926616] [thread 5]
> （AI 对社会的影响好坏可以另说，但有一件事看起来无可争议地好：它有可能瓦解 Chromium 这样的事实软件垄断。Ladybird 最近的进展速度，几年前是不存在的。即便你不打算离开 Firefox，也挺了不起。）

顺带一提「怎么造得这么快」这个话题：评论区有人援引维基百科条目称，2026 年 2 月 Ladybird 开始把 JavaScript 解析器和字节码生成器从 C++ 迁到 Rust，Kling 用了 Claude Code 和 Codex 辅助，规模约 25,000 行 Rust（该数字来自评论者引用的维基百科条目，本站未独立核实）。更值得注意的是有人把它当成一种方法论样本。

> "I think that the Ladybird project may be a good example of judicial use of AI coding.  It seems to be staying at the sweet spot of gaining a large productivity boost while avoiding the obvious flaws of excessive vibe-coding.<p>How to find and stay at that spot seems like something that should be studied." — kbelder [c:50927501] [thread 5]
> （我觉得 Ladybird 项目可能是「明智使用 AI 写代码」的一个好例子：它拿到了巨大的生产力提升，同时避开了过度 vibe-coding 那些明显的坑。怎么找到并守在那个位置，本身就值得研究。）

### 三、性能与内存：老账本被翻了出来

第一个实测者的兴奋点不是新功能，是快。

> "I&#x27;m very impressed too. I&#x27;ve got a few simple websites which weigh less than 100k and have no Javascript, and modern browsers still take half a second to display them.<p>I&#x27;ve got my old Pentium 3 here running IE5 and that can load the same sites almost instantaneously. Ladybird is up there with the same level of performance." — amiga-workbench [c:51121296]
> （我也印象很深。我有几个不到 100k、没有 JavaScript 的简单站点，现代浏览器还是要半秒才显示出来。我手边这台老 Pentium 3 跑着 IE5，几乎是瞬间打开同样的站点。Ladybird 和它是同一个性能水平。）

但同一个帖子里立刻有人报出内存数字，把这份兴奋压回去一半。

> "Wow! And what&#x27;s perhaps as remarkable is that even with only a few tabs open, it uses 2-4Gb RAM!" — the__alchemist [c:51121599]
> （哇！也许更惊人的是，哪怕只开几个标签页，它也要吃 2–4GB 内存！）

而早在 11 月的 alpha 帖里，就有人把这个问题问得更完整。

> "Apart from the independence from Google, are there any big differences compared to other engines? Is it faster? Does it use less RAM? I really wish there was a browser engine focused on a different area of the CPU vs. RAM tradeoff. Like a browser engine focused on using very little RAM or maybe even an engine that lets me configure whether I want more speed or lower RAM usage." — user142 [c:50616740] [thread 2]
> （除了不依赖 Google，还有什么跟别的引擎不一样？更快吗？更省内存吗？我真希望有个浏览器引擎专门在 CPU 与内存之间做另一种取舍——比如一个主打极低内存的引擎，或者至少让你自己配置要速度还是要内存。）

三个说法凑在一起才是完整答案：渲染确实快，内存确实不省，而「省内存」在今天的内存价格下恰恰是最现实的需求。

### 四、扩展与 uBlock：从「求个默认」到「能用，但有性能损耗」

11 月 alpha 帖里的第一诉求就是广告拦截，而且要求默认开启。

> "Awesome! one thing I think would be super useful is uBlock Origin or ad blocking enabled by default.<p>If we can get this in Ladybird then this would be my default browser as I can&#x27;t browse the web without it." — colesantiago [c:50614499] [thread 2]
> （太棒了！有一件事我觉得会非常有用：默认启用 uBlock Origin 或者广告拦截。如果 Ladybird 能做到，这就会成为我的默认浏览器，因为没有它我没法上网。）

回答出现在 12 月 16 日的 2026.51.0 帖子里。

> "Yes, uBlock Origin works. You might notice some performance issues with it, but more improvements are coming in the next releases." — trflynn89 [c:50927841] [thread 5]
> （能，uBlock Origin 可以用。你可能会注意到它带来一些性能问题，但后续版本还会继续改进。）

但「支持哪些扩展 API」至今没人说明。

> "There’s no mention of which extension APIs are supported." — TedDoesntTalk [c:50927734] [thread 5]
> （没有提到支持哪些扩展 API。）

Windows 版上的实测更具体一点，代价也更具体。

> "Been loving Ladybird, amazing browser, had to create a wireproxy though and use flatpak&#x27;s network wrapper to run ladybird through a local proxy just to use my wireguard (I don&#x27;t always use system level). it doesn&#x27;t have any native socks5 or the ability to bind an interface which was a bummer.<p>other than that, ff addons &#x27;work&#x27; for the most part, but it has everything needed other than ublock, you still get cookie banners even with the setting to disable cookie banners in ladybird&#x27;s options.<p>I&#x27;ll switch to it fully once its out of alpha" — mrinf1nity [c:51121203]
> （一直很喜欢 Ladybird，这浏览器很棒；不过为了用我的 WireGuard（我不总是用系统级代理），我得搭一个 wireproxy，用 flatpak 的网络包装把 Ladybird 走本地代理，它没有原生 socks5，也不能绑定网卡，这点比较遗憾。除此之外，Firefox 的附加扩展大部分能用，但缺了 uBlock 就不算齐；而且即使在 Ladybird 的设置里关掉 cookie banner，cookie banner 还是会照样出现。等 alpha 结束我就完全切过去。）

### 五、安全：那句「欢迎来黑」，是路线还是免责声明

11 月 alpha 帖里有人把官方原文摘了出来。

> "There&#x27;s this paragraph in TFA:<p>&gt; <i>We want security nerds to hack it! A new browser gets hacked, over and over, and that’s part of the process, so we make no promises about security today. When you pwn us, please tell us how so we can harden Ladybird!</i><p>So yeah, better avoid sending credentials with it, for now." — thrance [c:50614650] [thread 2]
> （TFA 里有这么一段：「我们希望安全极客来黑它！一个新浏览器被黑一次又一次，这本身就是流程的一部分，所以我们今天不对安全作任何承诺。当我们被黑穿，请告诉我们，我们好加固 Ladybird！」所以现阶段最好别拿它登重要账号。）

Windows 版把同一个问题又提了一遍，问的是沙箱。

> "Out of curiosity, do you have any extra sandboxing in place just in case Ladybird&#x27;s security turns out to be lacking? They themselves make no guarantees on that area while in the alpha, and I&#x27;d be a bit scared to visit random websites..." — wofo [c:51121793]
> （好奇问一句：万一 Ladybird 的安全性不够，你们有没有额外的沙箱？他们在 alpha 阶段自己就不对这块作保证，我会有点不敢去逛陌生网站……）

有人选择等 beta。

> "Don&#x27;t you worry about security? I was planning on waiting until the beta given the current &#x27;no promises about security&#x27; language accompanying the alpha" — caminanteblanco [c:51121933]
> （你不担心安全问题吗？鉴于 alpha 附带的「对安全不作承诺」这句话，我本来打算等到 beta 再说。）

也有人认为这局面下有便宜可占。

> "Given the nature of the product they can probably ride on security through obscurity for a while. There’s little ROI in finding an exploit for Ladybird." — NetMageSCW [c:51123385]
> （就这个产品现在的体量，他们大概还能靠「安全靠 obscurity」（靠不透明兜底）撑一阵子，因为针对 Ladybird 挖漏洞的投资回报率并不高。）

四种态度并存：欢迎安全极客来黑、自己心里发怵、等 beta、以及干脆赌漏洞难找。这不是谁对谁错的问题，而是 alpha 阶段一个还没有答案的问题。

### 六、需求与账本：Arc 死了之后，谁来接这个位置

先看需求端。Arc 关停后，浏览器市场又空出一个位置。

> "I&#x27;ve recently switched from Arc (since it died), and it&#x27;s been my main browser for a couple weeks now. Most things work perfectly. Only a couple things made me temporary bring up Firefox: (1) Video DRM for Netflix, and (2) a handful of bank&#x2F;govt sites that doesn&#x27;t play well with it.<p>Hope we get more browser diversity." — hnfong [c:51121649]
> （Arc 死了之后我最近换过来了，这两三周它一直是我的主力浏览器，大部分事情都完美。只有两件事让我临时切回 Firefox：一是 Netflix 的视频 DRM，二是有一批银行和政府网站跟它相处不好。希望浏览器能多点多样性。）

再看账本端，这是本帖里最冷的一段。

> "I’m concerned about Ladybird because I don’t see a viable business model, and they’re shunning one of the few models that does work: default search deals. Not saying that’s the only solution, but I don’t see Ladybird doing anything new to stay alive. They have 7 staff and need ~$500k&#x2F;year, and their own founder acknowledged that sponsorships are partly hype-dependent (youtube.com&#x2F;watch?v=-2K4OPYI3Ho). During the Log4j fiasco, Ralph Goers’ GitHub sponsors went from 3 to 58 within days and now it’s down to 11.<p>What happens when the hype dies and Ladybird is no longer on the HN front page regularly? Either Ladybird is done, or it’s maintained by an underfunded team (see xz, Heartbleed, xkcd.com&#x2F;2347)." — sxg [c:51122095]
> （我担心的是 Ladybird，因为我看不到一个可行的商业模式，而它恰好拒绝了少数几个可行的模式之一：默认搜索分成。不是说这只能是唯一解，但我不觉得 Ladybird 做了什么新的事来活下去。他们有 7 名员工，每年需要约 50 万美元，而他们自己的创始人承认赞助有相当一部分是跟着热度走的（youtube.com/watch?v=-2K4OPYI3Ho）。Log4j 事件期间 Ralph Goers 的 GitHub 赞助者几天内从 3 个涨到 58 个，现在只剩 11 个。等热度退去、Ladybird 不再天天挂在 HN 首页，会发生什么？要么 Ladybird 就此结束，要么它由一支资金不足的团队维护（参见 xz、Heartbleed、xkcd.com/2347）。）

对手方的反驳是：这恰恰是「无附加条款」的问题。

> "This is a fully independent engine funded by no-strings-attached sponsorships.<p>They claim this frequently, but isn&#x27;t a sponsorship inherently &quot;strings attached&quot;? A major sponsor (e.g. Shopify) can easily influence the browser developers by threatening to pull funding, especially when developers&#x27; full-time jobs depend on that funding.<p>It seems like a very naive view of how funding works." — csb6 [c:50616859] [thread 2]
> （这是一个完全独立、由「无附加条款」赞助支撑的引擎。他们经常这么说，但赞助本身不天然就带着附加条款吗？一个大赞助方（比如 Shopify）完全可以靠撤资来影响开发者，尤其是在开发者的工作就靠这笔钱的情况下。这看起来是对资金运作方式非常天真的理解。）

而赞助结构本身，评论者看得比官方宣传更清楚。

> "They are primarily funded by corporate sponsorships. But they claim to be staunchly “no strings attached”.<p>If they got enough funding from individual donations, they might consider dropping sponsorships.<p>The project lead seems to be motivated by the joy of creating the product without business aspirations. I think he likes freedom from corporate control for personal reasons. As long as he remains at the helm, it will probably stay independent." — LeFantome [c:51121996]
> （他们主要靠企业赞助。但他们宣称自己坚决「无附加条款」。如果个人捐赠能撑起足够资金，他们或许会考虑放弃赞助。这个项目负责人似乎是出于做产品本身的乐趣，而不是商业野心；我觉得他个人上就想要不受企业控制。只要他还掌舵，它大概就会保持独立。）

具体的赞助方名字也被点到了。

> "Clouflare is a sponsor, whom I suspect isn&#x27;t strapped for cash.<p>If Ladybird proves successful to Cloudflare&#x27;s mission, it seems reasonable to hope they&#x27;d continue to be a major supporter." — swed420 [c:51122552]
> （Cloudflare 是赞助方，我猜他们不缺钱。如果 Ladybird 能证明自己对 Cloudflare 的使命有用，那么指望他们继续做主要支持者是合理的。）

至于「目标用户是谁」，12 月 25 日的 2026.52.0 帖里有人替项目说了一句反话。

> "They don&#x27;t sell ads so I don&#x27;t think that&#x27;s the objective." — Pooge [c:51051916] [thread 6]
> （他们不卖广告，所以我不认为「拉更多用户」是目标。）

这句话背后是另一条路线：有人认为该把资源花在浏览器该有的功能上，而不是扩用户。

> "It might be scope creep, but if they want adoption by more people, features that are in all browsers are expected to be in this browser." — oidar [c:51051674] [thread 6]
> （这可能算范围蔓延，但既然他们想被更多人用，那所有浏览器都有的功能，这个浏览器也该有。）

### 七、开发者本人把评论区撕成了两半

真正让这条帖子跑偏的，不是浏览器。Arc 死讯带来的需求讨论、赞助模式的经济学、安全承诺的边界，这些都还在技术范围内；直到有人把 Ladybird 创造者 Andreas Kling 的立场搬进来，讨论就换了赛道。

在这条分支的起点，有人给出了一条最直白的理由。

> "amazing to see the progress. if only their creator wasn&#x27;t on drew devaults weird guys in tech list, I could actually use it." — slopinthebag [c:51121236]
> （看到这些进展真是惊人。要是这位创造者不在 Drew Devault 的「weird guys in tech」名单上，我还真会用它。）

这个名单的由来，在 11 月 27 日 Ars Technica 那条讨论里被翻得更清楚（`[thread 3]`）：文章开头就加了一句脚注，说明作者写作时并不知道针对 Kling 公开言论的批评，并把 Kelson Vibber 与 Drew DeVault 的两篇文章链接挂在前面。名单的原始出处是 Kling 早年在 SerenityOS 项目里拒绝一份文档改动时说过的话。

> "“This project is not an appropriate arena to advertise your personal politics.”" — rdwrrr [c:50664062] [thread 3]
> （「这个项目不是用来宣扬你个人政治主张的合适场合。」说得对。）

有人给出了那句话的具体语境。

> "„[…] someone pointed out an issue in SerenityOS where a new contributor offered to update the documentation to include gender-neutral language instead of always assuming the person building the project was a man. Kling rejected it with the statement: “This project is not an appropriate arena to advertise your personal politics.””" — pprotas [c:50664229] [thread 3]
> （完整背景，自己判断：「……有人在 SerenityOS 里指出一个问题：一位新贡献者想更新文档，加入性别中立措辞，而不是默认认为构建项目的人是男性。Kling 拒绝了，并说：「这个项目不是用来宣扬你个人政治主张的合适场合。」」）

也有人指出这件事的起点本身可能是误读。

> "The documentation <i>already</i> used gender-neutral language. The male pronouns are also the gender-neutral pronouns in English, depending on context. So not only was that a case of someone trying to start a fight about identity politics, the argument was not well-founded in the first place." — bigstrat2003 [c:50664323] [thread 3]
> （那份文档<b>本来</b>就用的是性别中立措辞。英语里的 he 其实在很多语境下也是性别中立的。所以这不只是有人拿身份政治挑事那么简单，这个论点从一开始就站不住。）

于是主帖里出现了「关联之罪」这种反击。

> "This comment sounds so absolutely insane to me. Who in tech isn&#x27;t a little bit weird? I had a peek through the list and it really is just guilty by association." — acheong08 [c:51121530]
> （这条评论在我看来简直不可思议。技术圈里谁还没点怪癖？我看了一眼那个名单，说到底这就是关联之罪。）

另一边则主张：买产品不等于认同创造者。

> "Basically, if the political views of your product supplier matter, you might not want to use Ladybird depending on your political views.  OTOH, it&#x27;s possible to consume a product without respecting the creator (see e.g., Harry Potter or Yakuza fandoms) or even respect a creator despite their political views (e.g. Ronald Reagan).<p>AK doesn&#x27;t get paid if you use Ladybird, so it basically boils down to whether you think that AK&#x27;s political views matter more than his technology ideological views." — gamblor956 [c:51124126]
> （说到底，如果你觉得产品供应者的政治立场重要，那你可能不该用 Ladybird——具体取决于你自己的立场。当然了，消费一个产品并不等于尊重其创造者（比如《哈利·波特》或者《如龙》粉丝），反过来也一样，在不认同一个人政治立场的同时仍然尊重他（比如罗纳德·里根）。你用 Ladybird 不会让 AK 拿到钱，所以归根结底就是：你认为 AK 的政治立场比他那套技术理念更重要吗。）

还有一条把这类软件的通病说透了。

> "Want opinionated software... deal with outspoken people.<p>That&#x27;s the unfortunate bargain." — stravant [c:51123346]
> （想要有主见的软件？那就得接受有主见的人。这就是这笔不划算的交易。）

代价也已经有人付出了。

> "I followed SerenityOS and Ladybird since their inception and I liked to watch the Ladybird releases videos on Kling&#x27;s yt channel. This ruins everything." — wpwpwpw [c:51123021]
> （我从 SerenityOS 和 Ladybird 诞生起就在关注，也一直喜欢看 Kling 在 YouTube 上的发布视频。这下全毁了。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 当天装上就在 Ladybird 里回帖，没遇到问题 | macic | 暂未发现毛病 |
| 快是真的快，YouTube 是真的不行 | pks016 | 播一分钟就停 |
| uBlock Origin 可用，但有性能损耗 | trflynn89 | 能用，后续版本继续改 |
| 扩展支持哪些 API 没人说 | TedDoesntTalk | 文档没提 |
| Windows 沙箱要单独解决，Direct3D 与 GPU 解码是难点 | jwu94 | 和 Linux/macOS 是两回事 |
| 引擎独立，但用 skia/sqlite 算不算作弊有争议 | sorrywhat | 住在 chromium 仓库里就算作弊 |
| Ladybird 的意义是打破 Chromium 的事实垄断 | cyanmagenta | 几年前的进度不可能 |
| AI 辅助写代码的「甜点区」值得研究 | kbelder | 拿到提效又不变成 vibe coding |
| 渲染性能对标老 IE | amiga-workbench | Pentium 3 跑 IE5 都能秒开 |
| 只开几个标签页就吃 2–4GB 内存 | the__alchemist | 内存才是硬账 |
| 引擎该在 CPU 与内存之间做另一种取舍 | user142 | 想配置速度还是内存 |
| 默认开启广告拦截才敢当主力 | colesantiago | 没它没法上网 |
| alpha 阶段别拿它登重要账号 | thrance | 官方明说不承诺安全 |
| 等 beta 更稳 | caminanteblanco | 先用 Firefox 顶着 |
| 漏洞难找，短期能混过去 | NetMageSCW | 挖 Ladybird 的 ROI 太低 |
| Arc 死后，Ladybird 接了需求，但 DRM 和银行站仍不行 | hnfong | 多点浏览器多样性 |
| 7 人、50 万美元/年，热度退潮后谁养 | sxg | 赞助跟着 hype 走 |
| 赞助天然带附加条款 | csb6 | 撤资就是影响力 |
| 靠企业赞助但可能真能保持独立 | LeFantome | 只要掌舵人还在 |
| Cloudflare 是赞助方，有钱也有动机 | swed420 | 符合其使命就会继续投 |
| 扩用户不是目标，他们不卖广告 | Pooge | 目标另有其事 |
| 该把资源花在浏览器该有的功能上 | oidar | 范围蔓延也是成本 |
| 创造者的立场与自己无关 | gamblor956 | 用产品不等于认同创造者 |
| 想要有主见的软件，就得接受有主见的人 | stravant | 这就是不划算的交易 |
| 名单逻辑是关联之罪 | acheong08 | 技术圈谁没点怪癖 |
| 原本是 SerenityOS 时期的一次文档争执 | pprotas | 完整语境自己判断 |
| 拒绝文档改动本身可能是误读 | bigstrat2003 | 文档本来就是中性措辞 |
| 关注了这么多年，这下全毁了 | wpwpwpw | 立场污染了产品 |

## 总体情绪

这场讨论最后落在一种奇怪的双重心情上。技术面其实相当乐观：装机实测快、扩展能用、引擎独立、更新自动、内存偏大但渲染够快，Ars Technica 的实测甚至说它「几乎不像 alpha」。真正压着这份乐观的是两个数字——7 名员工、每年约 50 万美元——和一个所有人都绕不开的判断：热度退去之后，谁来付账单。

而讨论之所以跑偏到政治去，不是因为有人跑题，而是因为在这个案例里两件事缠在了一起：一个浏览器引擎的生存依赖赞助与关注度；而这个浏览器的创造者恰好是一个在科技圈立场鲜明、且已经因此在 11 月被 Ars Technica 专门加脚注的人。这两件事本来无关，可一旦有人把「我不用他的浏览器」和「他的政治立场」绑定，讨论就再也回不到技术频道。

多数人在这一点上其实相当清醒：名单有误读的成分，立场与产品可以分离，赞助的账迟早要算。清醒本身就是这场讨论里最值得记下的一笔——社区对「用不用」这件事给出的答案高度一致，但对「这浏览器能不能长期活下去」的答案高度分歧。

所以这场讨论留下的不是「Ladybird 会不会取代 Chrome」的结论，而是一份更精确的处境说明：技术上它已经可以上场，商业上它还完全押在赞助者的热情上，而它创造者本人的立场又让一部分人提前退出了用户池。三条线交叉的位置，恰好是第四个浏览器引擎最难走的那一段路。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Ladybird is now available for Windows（HN 主帖，642 分 / 226 条评论） | <https://news.ycombinator.com/item?id=51120999> |
| 2 | Ladybird is now available for Windows（官方博客，Windows alpha 公告） | <https://ladybird.org/posts/windows-alpha/> |
| 3 | Ladybird is now in alpha（HN，2492 分 / 656 条评论） | <https://news.ycombinator.com/item?id=50614249> |
| 4 | Ladybird is now in alpha（官方博客，alpha 公告与安全声明原文） | <https://ladybird.org/posts/alpha/> |
| 5 | Ladybird browser's first downloadable alpha is surprisingly capable（HN，91 分 / 80 条评论） | <https://news.ycombinator.com/item?id=50663666> |
| 6 | Ladybird browser's first downloadable alpha is surprisingly capable（Ars Technica 实测，作者 Nick Indge） | <https://arstechnica.com/gadgets/2026/11/ladybirds-new-alpha-shows-theres-life-beyond-chromium/> |
| 7 | Indie web browser Ladybird enters alpha testing（HN，88 分 / 3 条评论） | <https://news.ycombinator.com/item?id=50664104> |
| 8 | Indie web browser Ladybird enters alpha testing（The Register 报道） | <https://www.theregister.com/software/2026/11/26/indie-web-browser-ladybird-enters-alpha-testing/5311914> |
| 9 | Ladybird 2026.51.0 (alpha) released with browser extension support（HN，115 分 / 11 条评论） | <https://news.ycombinator.com/item?id=50922999> |
| 10 | Ladybird 2026.51.0 release（GitHub Release，扩展支持） | <https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.51.0> |
| 11 | Ladybird 2026.52.0 (alpha); password manager improvements, among others（HN，215 分 / 62 条评论） | <https://news.ycombinator.com/item?id=51049698> |
| 12 | Ladybird 2026.52.0 release（GitHub Release，密码管理器改进） | <https://github.com/LadybirdBrowser/ladybird/releases/tag/2026.52.0> |
| 13 | Ladybird 官网赞助方列表（thread 2 评论引用的地址） | <https://ladybird.org/#sponsors> |
| 14 | Adopting Rust（Ladybird 官方博客，Rust 迁移说明） | <https://ladybird.org/posts/adopting-rust/> |
| 15 | Ladybird Inclusivity（Kelson Vibber，Ars Technica 文章开头链接的背景材料之一） | <https://kvibber.com/reviews/software/ladybird-inclusivity/> |
| 16 | Cloudflare and Fascists（Drew DeVault，Ars Technica 文章开头链接的背景材料之一） | <https://drewdevault.com/blog/Cloudflare-and-fascists/> |
| 17 | UpdateCheck.cpp（Libraries/LibWebView，thread 1 评论引用的更新检查代码位置） | <https://github.com/LadybirdBrowser/ladybird/blob/d2dfc5c822c90a932d80e8b2153c1c79def243be/Libraries/LibWebView/UpdateCheck.cpp> |

## 免责声明

<div class="disclaimer">

本文为 Hacker News 讨论的中文摘要，所有引文归原作者所有，本文仅作整理。⚠ Review recommended. ⚠ 本文后半部分涉及开发者本人的公开政治立场与相关争议，观点性内容建议自行核对原文。

文中转述的事实全部来自 Ladybird 官方博客两篇公告（2026-11-23 的 alpha 公告与 2026-12-30 的 Windows alpha 公告）、Ars Technica 与 The Register 的报道、Ladybird 的 GitHub Release 页面及对应 HN 归档评论，包括 2026.53.0 的版本号与仅支持 x64、Direct3D 渲染、GPU 视频解码、沙箱运行网页内容、接入 Windows 拼写检查与媒体控制服务、可自动下载安装、alpha 阶段不承诺安全、默认搜索引擎为 "None"、内置可自定义列表的内容拦截器、501(c)(3) 非营利组织且不接默认搜索分成与赞助方不参与路线图等描述。这些信息均未经独立核实，转述可能遗漏限定条件或已随事态发展而变化，请以原文和官方公告为准。

文中涉及的数字与说法均出自对应评论者本人，包括「7 名员工、每年约 50 万美元」「Ralph Goers 的 GitHub 赞助者从 3 涨到 58 再跌到 11」「2–4GB 内存」「YouTube 播一分钟即停」「2026 年 2 月起用 Claude Code 与 Codex 辅助迁移、约 25,000 行 Rust」（后者援引维基百科条目）、「Cloudflare 是赞助方」等，本站未独立核实。

关于开发者本人公开言论的部分，本文只转述各评论者之间的指控、反驳与事实争议本身，包括「weird guys in tech」名单的出处与语境、SerenityOS 时期文档措辞争议的两种读法，以及赞助者名单与项目治理的讨论。所引评论中对具体个人的指控性表述均为引文作者本人观点，不代表本站立场；名单所涉人物及其言论的真实性、本站未作独立核实，读者应自行判断。

引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。归档评论分数字段均为 0，引文选择依据为内容本身与讨论价值而非评论分数。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
