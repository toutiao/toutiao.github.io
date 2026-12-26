---
layout: post
title: >-
  人人都在造，没有人在用：360 分的「软件过剩」现场
date: 2026-12-27
hn_id: 51061881
categories: [articles]
excerpt: >-
  造软件的成本塌到了零，用软件的人却没变多。360 分、267 条评论的 HN 主帖把这叫作供需失衡，
  评论区却分成两派：一派说这就是泡沫与失败，另一派搬出 me-ware 这个新词——
  我造我用，用得开心，你没需求是你的问题。
tagline: >-
  别人写的软件在 enshitify，我自己写的只有一个人用——那个人是我。
---

> 来源：HN 讨论主帖 [Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881)（提交者 thelamer，2026-12-26 15:10 UTC 上线，纯文本帖，无外链原文；归档时 360 分 / 267 条评论）。
>
> 归档快照：主帖与评论抓取于 2026-12-26 17:33 UTC（首次抓取 17:26 UTC），入库 103 条评论（主帖记录原始 267 条），评论时间落在 15:26 至 17:29 UTC。主帖正文取自 HN Algolia item 接口。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 26 日 15:10 UTC，thelamer 在 HN 发了一个纯文本帖，没有外链，标题本身就是结论：Everyone is building something and no one is using anything。正文只有三段，但每一段都戳在当下最疼的地方。

第一段是供需失衡：软件领域现在有严重的供给与需求问题。每天都有成千上万个「不是 fire and forget 那种 slop」（AI 批量产出的垃圾）的项目发布出来，却没有人真的去安装、去使用它们。

第二段给出了一个更精确的画面：那些身处细分社区、或者曾经就是「受众」的人，现在把全部时间花在给自己的社区造东西上；而他们的用户也不去用，因为所有人都在造自己的东西。供给和需求在同一时间萎缩。

第三段是他给出的方向：所有这些代码需要方向，我们正在被代码淹没，却没有人扮演「领航员」；很多 agent 更该做的事，是给用户一份多选项清单，让用户决定 token 花在哪，再让大型组织去定义任务——那样至少另一头还能产出点有价值的东西。

主帖很快被追问「你到底在说哪种东西」，thelamer 补了一句边界说明：他说的不是 slop，而是整个公司用几个月的 effort 重写既有项目、不背旧技术债的 ground-up Rust 重写，跑到「几乎不可想象的性能和资源占用」——但因为没人宣传，最后只是一个 0 star、没人下载的 GitHub 仓库。

360 分、267 条评论。归档入库的 103 条评论分成两个世界：一半在晒自己造的东西（自制 Android launcher、自定义 Chromium fork、给音乐节做的定制表盘、一个 1.5 小时重写的 SaaS 投资组合追踪器），另一半在算账（价值会跌 90–95%、软件不再能赚钱、维护者被 91 个 fork 和一堆没人接的 PR 淹没、注意力上限 15 秒）。主帖那句「需要领航员」，几乎被评论区逐条拆开回答了一遍。

## 讨论焦点

### 这到底是不是个问题：主帖和评论区先互相拆台

主帖的立场是「供需失衡」，评论区第一个动作是把这个前提拆掉。

> "Is this a bad thing? I&#x27;m not in software because I have some innate desire for millions to use my thing. I&#x27;m in software because I enjoy building things that solve real problems...even if those problems are just my own. I think it&#x27;s awesome that everyone is empowered to make software just for them, their family, or their niche community. A world where &quot;ringleaders&quot; and larger scale orgs have way less influence over how we use our computers sounds pretty good to me.<br>People who are building things and expecting them to be the next $1B unicorn are largely delusional, but if your expectation is &quot;I have a problem and now I can build something to fix it,&quot; this is a great time!" — ryanhecht [c:51062657]
> （这算坏事吗？我做软件不是因为内心深处想让几百万人用我的东西。我做软件是因为我喜欢做能解决真问题的东西……哪怕那些问题只是我自己的。我觉得每个人都能为自己、为家人、为自己的小社区造软件，这太棒了。一个「领航员」和大型组织对我们如何使用电脑的影响力变小的世界，听起来相当不错。<br>那些造东西、并指望它成为下一个 10 亿美元独角兽的人基本是妄想；但如果你的预期是「我有个问题，现在我能造个东西解决它」，那这正是好时候！）

注意这条回复把主帖的词原样借了回来：主帖要「领航员」，这位说领航员权力变小才是好事。两边其实在说两件不同的事——主帖谈的是「谁来分配注意力」，这位谈的是「谁来定义值得解决的问题」，而后者从来就不在供给侧。

也有人直接把主帖拉回史上最著名的供给过剩案例。

> "This reminds of the video game crash of 1983¹. AI has caused a saturation of cheap, marginally useful software that is driving the value of software down. And it&#x27;s only going to get worse (or better, depending on how you look at it)." — khaledh [c:51062739]
> （这让我想起 1983 年的电子游戏崩盘¹。AI 造成了廉价、仅仅有点用处的软件的饱和，把软件的价值压了下去。而且只会更糟（或者更好，取决于你怎么看）。）

1983 年那次崩盘的参照系是「低成本把供给复制出来 → 单个产品价值归零 → 一大批中小发行商倒闭，货架上只剩少数几个牌子」。类比的说服力在于机制相同：产出成本骤降、消费者注意力固定，于是价值全被压到极少数幸存者身上。但也有反着看的。

> "The word &quot;democratize&quot; is a tech bro word and actually the net effect is the opposite.<br>Building software used to be meritocratic but now it&#x27;s turning into money based (i.e. you need dollars to spend on tokens in order to build software) and most people don&#x27;t have dollars. Sure most people didn&#x27;t have access to the prerequisite knowledge either but still there used to be programmers emerging even from poor countries. That is now over." — samiv [c:51063073]
> （「民主化」是个 tech bro 词，实际效果恰恰相反。<br>过去造软件靠的是能力（meritocratic），现在正在变成靠钱（也就是你得有美元去烧 token 才能造软件），而大多数人没有美元。当然大多数人以前也没有那些前置知识，但过去确实有程序员从穷国冒出来。现在不行了。）

这一刀切在「平权」这个词上：如果造软件的门槛从「会不会写」变成「付不付得起 token 费」，那么供给端看起来人人和以前一样热闹，需求端的分层反而比 2020 年更硬。

### me-ware：我造我用，用得开心

另一半评论根本不接「供需失衡」这个词，他们换了指标：造出来的东西有人用就行，一个人用也算数。

> "Im having so much fun making software that only I will use. I&#x27;ve been doing that for 20 years now. I&#x27;ve spent so much time working around quirks of third party software.<br>I&#x27;m currently building an Android launcher that&#x27;s 100% how I want it while playing Bioshock 2. In one day I had something that I can start dogfooding and works better than the one I used to use.<br>I&#x27;m applying a suckless&#x2F;gentoo philosophy where there&#x27;s almost no configuration." — simlevesque [c:51062725]
> （我玩得特别开心：造只有我自己会用的软件。这事我干了 20 年了。第三方软件的各种毛病，我花了太多时间去绕开它们。<br>我现在一边玩 Bioshock 2，一边做一个 100% 合我心意的 Android 启动器。一天时间就做出了一个能自己 dogfood 起来的东西，而且比我之前用的那个更好用。<br>我用的是 suckless／gentoo 那套哲学，几乎没有配置项。）

「只有我用」在这位嘴里不是失败，是二十年的老习惯——AI 只是把它的前置条件从「有整块时间」换成了「有一下午」。真正的变化不在成品，在过程：从「想做什么」到「能自己用起来」之间的时间差被压缩到了天级。

顺着这个思路往下，项目清单会让人怀疑主帖描述的「没人用」到底说的是谁。

> "Some of it are android apps: a launcher, custom Chromium fork, a termux fork, custom keyboard inspired by gBoard. The goal is to have a frictionless interface that works like my brain does.<br>I also work on an hockey prediction model to help me win a pool with friends, an application to enable PiP on my Android TV that doesn&#x27;t enable PiP using the Android overlay protocol, a kind of PuckDoku clone to teach how to watch hockey, an alternative interface for GnuCash, and 2 research projects: one where I want to make a playlist of every music made in Quebec in the 60s, and another I&#x27;m not ready to talk publicly about yet." — simlevesque [c:51063534]
> （其中一些是 Android 应用：一个启动器、一个定制的 Chromium 分支、一个 termux 分支、一个受 gBoard 启发的定制键盘。目标是一个像自己大脑一样运作的无摩擦界面。<br>我还做了一个用来和朋友赢冰球竞猜池的预测模型，一个能在 Android TV 上启用画中画的应用（走 Android overlay 协议，而不是系统自带的那个画中画）、一个教人看懂冰球的 PuckDoku 克隆、一个 GnuCash 的替代界面，以及两个研究项目：一个是整理魁北克 60 年代全部音乐的播放列表，另一个我还没准备好公开谈。）

每个项目的用户基数都是个位数到几十人，但这套清单本身是主帖最好的反证：造出来的东西被用了，只是用的不是「市场」意义上的人。

社区里甚至已经给它起了名字。

> "I was trying out the term &quot;me-ware&quot; for the rise of software built just for one person." — placeybordeaux [c:51063491]
> （我在试一个词：me-ware，形容为一个人造的软件正在兴起。）

配套的还有一份自述：这位的 Android 启动器自己用了几个月，最近才打算公开；他把配置全部挪进代码里（ala st），同时把一套通用的启动器骨架开源出来，让别人能直接 fork。

> "Exactly, it’s the age of personal software! I’m happy building tools that suit my needs exactly.<br>For instance, in the past I liked using Logseq for notes and as a scratchpad and Sunsama for task management. But there were some annoyances, I also only used a specific subset (10%) of each tool, and sunsama is paid and cloud-based.<br>So… I built my own. Discussed my requirements with Claude for a while, and then it built it in two shots (+ additional specific features).<br>In my case that’s a MacOS-native local-first outliner with sunsama-style task management, references and backlinks across it all.<br>It works like a charm, and I’ve been using it daily for a couple months now. It’s more or less perfect for me." — cube2222 [c:51062959]
> （没错，这就是个人软件的年代！我乐于造完全贴合自己需求的工具。<br>比如我以前用 Logseq 记笔记、当草稿纸，用 Sunsama 做任务管理。但它们都有些烦人的地方，我只用到每个工具 10% 左右的功能，而 Sunsama 还是收费的、基于云端的。<br>所以……我自己造了一个。先跟 Claude 聊了一会儿需求，然后它两轮就造出来了（外加一些额外功能）。<br>我的版本是 macOS 原生、local-first 的大纲工具，带 Sunsama 风格的任务管理，还有贯穿全文的引用和反向链接。<br>它用起来很顺手，我已经每天用了好几个月。对我来说，它基本就是完美的。）

注意这个人的前提：每个工具他只用 10% 的功能，而为了这 10% 他要下载全部、登录云端、忍受其余 90%。个人软件的价值不在功能，在减法。

也有更朴素的回答：用户基数是 1。

> "This. I&#x27;m building my own Hermes+ChatGPT client right now for my phone and it feels akin to building my own lightsaber, crafting it in as bespoke a fashion as I can imagine, and I never got far enough in mobile dev to be able to accomplish this in a million years.<br>Similarly with setting up a beautiful home assistant setup. Never would have bothered in the past.<br>These apps have user bases of one (me) or a few (family). That is fine and arguably a net good thing." — shostack [c:51063523]
> （没错。我现在在给自己手机造一个 Hermes＋ChatGPT 客户端，感觉就像在打一把自己的光剑，按我能想象的最定制的方式打磨——而我在移动端开发上从未深入到能在百万分之一的时间里完成这种事的程度。<br>布置一套漂亮的 home assistant 也一样。以前我肯定不会费这个劲。<br>这些应用的用户基数就是 1（我）或几个（家人）。这没问题，甚至可以说是一件好事。）

另一种说法更彻底：连「吸引用户」这个目标都可以直接丢掉。

> "Agreed. I have built the system I&#x27;ve wanted for so many years.  When I started, I had planned to sell it. But I no longer care about attracting users.<br>Some people will probably love it.<br>All others can make their own." — stray [c:51063031]
> （同意。我把自己想要的那个系统做了很多年了。刚开始的时候，我本来打算把它卖掉。但我现在已经不在乎吸引用户了。<br>可能会有人很喜欢它。<br>其他人可以自己做一个。）

而在 LLM 之前，这种「只有自己能跑」的程序早就有人在写，只是没人擦亮它们。

> "Yeah, same. I had dozens and dozens of &quot;barely works for me&quot; programs before LLMs. Now I can polish them to the point where they&#x27;re useful for others. None of my apps have thousands of users, but many have a few dozen that they did not have before, which is great." — InsideOutSanta [c:51062671]
> （我也是。在 LLM 之前，我就有几十个几十个「勉强能给我自己用」的程序。现在我能把它们打磨到对别人也有用的程度。我的应用没有一个有几千用户，但很多多了几十个以前没有的用户，这已经很棒了。）

### 造出来的东西到底好不好用

me-ware 阵营最容易被攻击的地方，是「造得出来」不等于「造得对」。评论区里这段话被反复引用。

> "I am noticing that there is a lot of solo devs who build highly customized software for themselves or a very small group of people. Whereas software used to be difficult and expensive to build, it is now cheap and accessible.<br>The problem, of course, is that those custom software are nowhere close to good software. Even though they have a ton of features (&#x27;cause AI dev is highly additive), they have many bugs, terrible user experience, and probably has a ton of security problems lying dormant. Building good software is still expensive and require highly specialized skills." — ruler88 [c:51062609]
> （我注意到现在有很多独立开发者在给自己、或者给很小的一群人做高度定制的软件。以前软件又难又贵，现在便宜且人人可得。<br>问题当然在于，这些定制软件离「好软件」差得远。虽然功能一大堆（因为 AI 开发是高度加法式的），但它们 bug 很多、用户体验糟糕，很可能还潜伏着一大堆安全问题。造好软件依然昂贵，依然需要高度专业的技能。）

「AI dev 是高度加法式的」是关键指控：模型倾向于把你要的功能都加上，而不是把它砍到你真正需要的那 10%。质量因此不是变差，而是变得更随机。

也有人直接贴出账单。

> "Bespoke slop. Illegible default.png on the background is 2.16MB. As I keep scrolling every new image is 1-2MB in size. After scrolling to the end I have 84 MiB transferred." — nopurpose [c:51062680]
> （定制的 slop。背景那张根本看不清的 default.png 有 2.16MB。我一直往下滚，每张新图都是 1–2MB。滚到最后一共传了 84 MiB。）

而「我自己造」的动机，在这一段里说得很直白：不是为了功能，是为了躲开别人的产品决策。

> "And being held hostage at other people&#x27;s whims. Just look at how much enshitification is occurring in software and devices. Features being removed, things going behind paywalls, ads, things getting moved around.<br>So ya, I understand why people would want their own software." — pixl97 [c:51063020]
> （还总是被人家的任性挟持。看看软件和设备里有多少东西被搞坏了（enshitification）：功能被删掉、东西被挪到付费墙后面、塞广告、界面元素被搬来搬去。<br>所以，是的，我理解为什么人们会想要自己的软件。）

还有人的动机干脆是「嫌 Excel 难用」，他给这件事的总结是：「AI i want that or this, just do it」。

> "Me too. I&#x27;m about to make my own excel&#x2F;calc, cause i did not need &gt;90% of their functionality and the things I need are incredibly complicated to set up. Add simple js-scripting and i did not need to learn other garbage languages, that are sh..t since over 30 years.<br>End of seeking endless documentation, ask questions on stackoverflow or reddit, get silly not working answers, wasting endless time... all this is the past." — progx [c:51062722]
> （我也是。我正要自己做一个 excel／calc，因为我用不到它 90% 的功能，而真正需要的那部分设置起来又极其麻烦。加一点简单的 js 脚本，我就不用去学那些垃圾语言了，它们从我 30 多年前就烂透了。<br>不用再翻无穷无尽的文档、去 stackoverflow 或 reddit 提问、拿到一堆愚蠢的、根本不工作的答案、白白浪费无尽的时间……这些都过去了。）

站在对面的则是小软件供应商的视角：自造潮对他们的杀伤最大。

> "Good for them, I guess. At least they can build something they themselves are going to use.<br>This is going to be bad for Indies or small SaaS companies that produce non-critical services&#x2F;software -- now everyone can build their diary&#x2F;todo&#x2F;schedule&#x2F;whatever, and every company can build their own internal software.<br>This is going to be good for established names and critical software providers. As a bonus since people are using AI to pentest everything, cyber-defense (how about a fancy name?) companies are getting a boom." — ferguess_k [c:51062384]
> （那对他们来说也许是好事吧。至少他们能做出自己会用的东西。<br>这对做非关键服务的独立开发者或小 SaaS 公司很糟——现在人人可以自己写日记／待办／日程之类的东西，每家公司也能自己写内部软件。<br>这对老牌厂商和关键软件供应商是好事。附带好处是：既然大家都在用 AI 到处做渗透测试，网络安全公司（换个好听的名字？）正迎来一波繁荣。）

### 为什么没人用：注意力、发现与维护者

主帖的方案是找一个领航员；评论区的回答是，问题出在别处——发现机制本身塌了。

> "he did not even try it, do you see what I am saying? You get 15 seconds max of someones attention now no matter what you have achieved." — thelamer [c:51062666]
> （他甚至都没试，你懂我意思吗？现在不管你做成了什么，最多只能拿到别人 15 秒的注意力。）

这条 OP 补充把「为什么没人用」从供给端挪到了注意力端：项目没问题，是没人会看到第二眼。于是有了下面这条生命周期描述。

> "For the most part, not really. The lifecycle for most of these projects is vibe code in a weekend -&gt; post on social media (HN included) -&gt; nobody notices or cares -&gt; person who built it gives up. If you search for show HN more than 2 or 3 months old, the vibeslop codebases have already been largely abandoned." — mjr00 [c:51062996]
> （大部分情况下不是这样。这些项目的典型生命周期是：周末 vibe code → 发到社交媒体（HN 也算）→ 没人注意、也没人在乎 → 作者放弃。如果你去搜两三个月前的 Show HN，那些 vibeslop 的代码库基本已经被弃置了。）

发现机制的另一端是维护者。自造的人多了，往上游提交 PR 的人也跟着多了。

> "You can read articles on HN about maintainers who are overwhelmed because people are doing just that. A few open source projects I use have recently become inundated with PRs from people who can finally build the feature they want, and offer it back upstream. But, if the maintainer is overwhelmed, you end up with 91 forks and PRs that just sit there. I&#x27;m hesitant to even open the PR anymore because I know that the maintainers are this close to quitting. So now there are 92 forks..." — ryandrake [c:51063230]
> （你可以在 HN 上读到那些维护者被压垮的报道，原因就是大家在做这种事。我用的几个开源项目最近被 PR 淹没了——人们终于能自己实现想要的功能，然后回馈上游。可要是维护者被压垮了，结果就是 91 个 fork 加一堆干躺着的 PR。我现在连 PR 都不太敢提了，因为我知道维护者离撂挑子只差一点。所以现在是 92 个 fork……）

这是主帖没提到的那一半成本：自造软件把维护者的供给也一起消耗掉了。造得越多，越没人愿意维护别人的东西。

### 软件的价格正在归零

另一条线不讨论用不用，只讨论值多少。

> "The value of pure software is trending towards zero. Software that usefully integrates with the real world has more utility and value." — tmountain [c:51062581]
> （纯软件的价值正在趋向零。能真正与现实世界发生作用的软件，才有用、才有价值。）

> "While I agree with you to a point, I only recently realized that the value of software is going to drop by 90-95%. The friction for making new software has become so low that something you were paying $100 a year for you would now only pay for if it was $7&#x2F;year or so.<br>I did exactly this recently. I was using a SaaS stock portfolio tracker app that I paid around $100 a year for and last week one-shot a portfolio tracker that antigravity deployed to my existing Cloudflare account that not only works better and faster, it does exactly what I want without the friction that the SaaS offering had. It took me an hour and a half to do." — Nemi [c:51063578]
> （我在某种程度上同意你，但我最近才意识到，软件的价值会下跌 90–95%。造新软件的摩擦已经低到：你原本每年付 100 美元的东西，现在你只愿意付 7 美元一年。<br>我最近正好干了一次。我之前在用一个 SaaS 股票组合追踪器，每年大约 100 美元；上周我一次成型的组合追踪器（antigravity 直接部署到了我现有的 Cloudflare 账号上）不但更快更好用，还完全按我要的方式工作，没有 SaaS 那个方案自带的摩擦。总共花了我一个半小时。）

注意这里有个反直觉的细节：自造软件的动机正在从「好玩」转向「省钱」——$100/年的订阅，值 1.5 小时的工作，外加托管成本归零。价格归零一旦发生，被杀的不只是小工具的利润，还有「维护一份别人愿意付费的软件」这门生意本身。

> "Software can&#x27;t make you rich any more, at least not by selling it, as this thread says. Software has no value any more, and barely any cost." — stavros [c:51063485]
> （软件现在没法让你发财了，至少靠卖它没法，正像这个帖子说的。软件已经没有价值了，而且几乎没有成本。）

有人提醒，软件昂贵是历史偶然，不是常态。

> "Has it been forgotten that programming started as a discipline so unbelievably expensive every programmer was backed by a large employer or institution to pay their hourly computer bills?" — poslathian [c:51063308]
> （是不是忘了，编程最初是一门贵得离谱的学科，每一个程序员背后都得有雇主或机构替他付机器机时费？）

还有工程管理者给出了工时侧的估算。

> "Part of my job at work is schedule planning for software projects, coming up with line by line time estimates for all the various stuff that has to get done in order to ship. Unless it is a very, very complex feature that requires actual novel research, we are almost at the point where I can mark down 0 for the &quot;software development&quot; effort estimate. It&#x27;s not actually zero, but it&#x27;s a rounding error when compared to the other &quot;human toil&quot; work (design reviews, cross-functional reviews like security and privacy, multi-team alignment, executive stakeholder approval, manual QA, staging soak time, beta soak time, and so on) that has to get done." — ryandrake [c:51062925]
> （我工作的一部分是给软件项目做排期，为上线要做的各种事情逐条估工时。除非是非常非常复杂、需要真正新研究的功能，我们几乎已经到了可以把「软件开发」这项工时估成 0 的地步。它其实不是 0，但和其余那些「人力苦役」（设计评审、安全与隐私这类跨职能评审、多团队对齐、高管签字、人工 QA、预发 soak、beta soak 等等）相比，它只是四舍五入的误差。）

这句把主帖的「供需失衡」翻译成了管理层语言：写代码不再是瓶颈，剩下的是那些没法让 agent 干的活。供给过剩的责任于是不全在 AI 身上，一部分在流程本身。

### 编程还算不算手艺

最后一条线是身份问题：如果软件的价值塌了，那「会造软件」这件事还剩什么。

> "For me it just wouldn&#x27;t generate the feeling of pride I get when designing and coding &#x2F; building my own software or hardware. Working through problems and solving them is something I need to get enjoyment and satisfaction in my work.<br>Prompting to me sounds like you&#x27;re telling someone else how you&#x27;d like something to look or work. There&#x27;s no skill in that." — hn_submit [c:51063566]
> （对我来说，提 prompt 不会带来我自己设计、自己写／造软件或硬件时的那种成就感。钻研问题、把它们解决掉，是我从工作里获得乐趣和满足感的来源。<br>对我来说，prompting 听起来就像是在告诉别人东西该长什么样、该怎么工作。那里面没有技艺。）

> "Yeah, I agree 100%. When you get an LLM to make software, you haven&#x27;t made anything. There&#x27;s no skill involved. It is like you hired someone off Fiverr and went back and forth with them until they delivered what you want - potentially useful, but not deserving of any pride or credit." — bigstrat2003 [c:51063599]
> （对，我 100% 同意。你让 LLM 造软件的时候，你其实什么也没造。里面没有技艺。这就像你在 Fiverr 上雇了个人，然后跟他来回沟通，直到他交出你想要的东西——可能有用，但不值得任何骄傲或功劳。）

反方给出的不是辩护，而是一种更老的快乐。

> "As I said, I&#x27;ve been building things for 20 years and so often I wouldn&#x27;t have enough time to finish them because life happens. I get so much enjoyment from actually seeing my ideas and vision get executed. I still code by hand pretty often, on side projects and at my day job." — simlevesque [c:51063617]
> （我前面说过，我造东西已经 20 年了，所以常常因为生活这回事而没时间做完。我从亲眼看到自己的想法和愿景被执行出来这件事里得到极大的乐趣。即便是现在，在业余项目和工作日的工作里，我还是很常手写代码。）

而最接近和解的语气，来自一个把话说得比谁都平的人。

> "I did actually start building stuff for myself, and my friend sent me his video game. This is actually &quot;golden age&quot; stuff to me, where tinkering on a bunch of side projects and getting them to a &quot;usable for a little while&quot; state is feasible. And I&#x27;m a SWE, so it&#x27;s not like Opus 5.5 democratized coding to me as a non-coder, it just sped up my learning on so many small hurdles that it became less like learning faster, and more like doing more stuff." — artico_chewy [c:51062521]
> （我确实是开始给自己造东西了，我朋友还给我发了他的电子游戏。对我来说这就是「黄金时代」：把一堆业余项目折腾到「能用上一阵子」的程度是可行的。而且我是工程师，所以 Opus 5.5 对我来说并不是把编程民主化给非程序员，它只是在我学习路上的那些小障碍上提速，让这件事从「学得更快」变成「做得更多」。）

这段话把前面两派的对立化解了一半：民主化是假的，但「做得更多」是真的——前提是你本来就会。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 这不是问题，是好事 | ryanhecht | 造给自己用，不需要领航员 |
| 1983 年游戏崩盘重演 | khaledh | 廉价而边际无用的软件饱和，把价值压下去 |
| 「民主化」是 tech bro 词 | samiv | 造软件从看能力变成看有没有钱烧 token |
| 只有我用，用了二十年 | simlevesque | 自造软件反而最好用，第三方毛病太多 |
| 自造软件离好软件很远 | ruler88 | AI 开发高度加法式：bug 多、体验差、安全隐患潜伏 |
| Bespoke slop 的代价 | nopurpose | 一张 2.16MB 的 default.png，滚一遍 84 MiB |
| 造软件会干掉小 SaaS | ferguess_k | 非关键服务的小供应商最先受伤 |
| 想要自己的软件是因为被厂商恶心 | pixl97 | 功能被删、进付费墙、塞广告、界面乱搬 |
| 注意力只有 15 秒 | thelamer | 做得再好也没人看第二眼 |
| Show HN 的典型死法 | mjr00 | 周末 vibe code → 发帖 → 没人理 → 作者放弃 |
| 维护者被 fork 淹没 | ryandrake | 91 个 fork 加一堆没人接的 PR |
| 纯软件的价值趋向零 | tmountain | 有价值的是能接进现实世界的软件 |
| 软件价值会跌 90–95% | Nemi | $100/年的 SaaS 只值 $7，1.5 小时自己重写 |
| 软件不再能赚钱 | stavros | 价值几乎为零，成本也几乎为零 |
| 软件曾经本来就贵 | poslathian | 编程起步时，机器机时费得有人付 |
| 开发工时可以估成 0 | ryandrake | 剩下的全是设计评审、合规、人工 QA 这类人力苦役 |
| 编程需要手艺 | hn_submit | 提 prompt 像在吩咐别人，没有技艺 |
| 让人造软件等于什么都没造 | bigstrat2003 | 像在 Fiverr 雇人来回改需求 |
| 我还是手写 | simlevesque | 看到自己的想法变成现实才有成就感 |
| 对工程师是黄金时代 | artico_chewy | 不是民主化，是把学习速度变成产出速度 |

## 总体情绪

这场讨论真正的分歧，不在「有没有泡沫」，而在「成功」怎么定义。主帖把「被使用」当成唯一指标，因此他要一个领航员来分配注意力；评论区的一半同意他——Show HN 的死亡曲线、15 秒注意力上限、91 个 fork 淹死维护者，这些都是真实成本。但另一半用 me-ware 这个词把指标换掉了：造出来的东西有人用，哪怕只有一个人用，就不算失败。simlevesque 的项目清单、placeybordeaux 的 me-ware 博客、cube2222 那个只用掉 Logseq 和 Sunsama 各自 10% 功能的自制工具、Nemi 一半小时重写的组合追踪器，都是这个换指标之后的实证。

更扎人的是第三层：当供给和成本同时塌下来，被重新定价的不只是软件，还有「会造软件」这件事本身的价值。软件几乎不值钱了，代码几乎不值钱了，那剩下的是什么？剩下的是手艺、品味，和「我造的东西我自己用」时那种确认感。有人因此退到「提 prompt 不算做东西」，有人因此更快乐——「我仍然经常手写代码」，因为二十年来真正让他上瘾的一直是那个过程，而不是产物的用户数。

267 条评论，没有一个人主张回到「软件只能由别人来做」的那个世界。供给塌了，价格塌了，最后塌掉的是「造出来的东西得有人用」这个前提——而没人想把它装回去。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Everyone is building something and no one is using anything（HN 主帖，360 分 / 267 条评论） | <https://news.ycombinator.com/item?id=51061881> |
| 2 | me-ware（placeybordeaux 的博客，讨论中给出的新词） | <https://peter.laceybordeaux.com/blog/posts/me-ware/> |
| 3 | generic-launcher（placeybordeaux 放出的 Android 启动器骨架） | <https://github.com/placeybordeaux/generic-launcher> |
| 4 | Video game crash of 1983（Wikipedia，khaledh 的类比出处） | <https://en.wikipedia.org/wiki/Video_game_crash_of_1983> |
| 5 | Show HN（mjr00 提到的项目发布页） | <https://news.ycombinator.com/show> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖正文整理（主帖 360 分 / 267 条评论，归档入库 103 条评论，入库时间 2026-12-26 17:26 至 17:33 UTC，评论时间 15:26 至 17:29 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖为纯文本帖、无外链原文，正文取自 HN Algolia item 接口；文中出现的项目名（me-ware、generic-launcher 等）与个人经历均来自评论者自述，本站未做独立核实。

关于软件价值归零、软件能否赚钱、维护者生态等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
