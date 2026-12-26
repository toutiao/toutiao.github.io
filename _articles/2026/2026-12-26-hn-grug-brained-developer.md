---
layout: post
title: >-
  Grug 大脑程序员：把开发法则写成原始人英语，2022 年的老文今天冲到 610 分
date: 2026-12-26
hn_id: 51049398
categories: [articles]
excerpt: >-
  复杂度是恶魔，「不」是最强武器，测试要写集成测试而不是单元测试——
  这套法则 2022 年就写好了，作者是 htmx 的 Carson Gross，全文用 grug 语体写成。
  610 分、186 条评论里，一半在骂这坨英语难读，另一半在争 simple、complicated、complex 到底怎么分，
  还有人在问：都 2026 年了，LLM 能替你画图了，grug 那套还算数吗？
tagline: >-
  复杂度 very, very bad。但到底有多 bad，评论区吵出了另一个复杂度。
---

> 来源：HN 讨论主帖 [The Grug Brained Developer (2022)](https://news.ycombinator.com/item?id=51049398)（提交者 tosh，2026-12-25 13:35 UTC 上线；归档时 570 分 / 186 条评论，写本文时 HN 已到 610 分），指向原文 [grugbrain.dev](https://grugbrain.dev/)（作者 Carson Gross，htmx 与 hyperscript 作者，全文用 grug 语体写成）。同一上午 14:59 UTC 出现了同主题续篇 [The Grug Brained AI-Developer: An LLM Appendix (2025)](https://news.ycombinator.com/item?id=51050198)（提交者 st_goliath，73 分，原文 [blog.remote-mcp.com](https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a)）。
>
> 归档快照：正文抓取于 2026-12-25 18:26 UTC，评论于 2026-12-26 00:57 UTC 合并更新，入库 109 条评论（主帖记录原始 186 条），评论时间落在 13:54 至 23:55 UTC。归档正文按 8000 字符上限截断（止于「Testing」一节中途），本篇「原文概要」中该节之后的章节（重构、Chesterton's Fence、微服务、工具、类型系统、表达式复杂度、DRY、SoC、闭包、日志、并发、过早优化、API、解析、Visitor Pattern、前端、潮流、FOLD、冒名顶替综合症、书单等）依据 grugbrain.dev 原文页面补齐。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

2022 年，有人把软件开发经验写成了一篇网页，句子全是原始人英语：主语能省就省，动词放句首，抽象名词一律换成 grug、grug brain 这类拟人说法。文章的自我定位是「the self-aware smol brained」，开头第一句就是「grug brain developer not so smart, but grug brain developer program many long year and learn some things although mostly still confused」。作者是 Carson Gross——就是后来做 htmx 和 hyperscript 的那个。

真正的主张其实只有一条：复杂度是恶魔。原文写「apex predator of grug is complexity」，然后像念经一样重复——complexity bad，say again：complexity very bad。其余章节基本是一本反复杂度的操作手册：能说「不」就说「不」，不能说不就退一步说「ok」，然后做 80/20 方案；别太早抽象，等代码自己长出切口（cut point），把复杂度恶魔关进晶体里；单元测试和端到端测试两头不讨好，甜点在中间的集成测试；DRY 要克制，重复的简单代码常常比复杂的 DRY 方案更好；关注点分离（SoC）不如行为局部性（LoB）；日志要覆盖所有主要分支、跨机器带 request id、日志级别可动态开关还能按用户开；并发要怕；过早优化是万恶之源，先有真实性能剖析再动手；API 设计者应该按使用者的心智模型而不是实现细节来设计；结尾两节讲 Fear of Looking Dumb 和冒名顶替综合症——senior 说一句「这个对 grug 太复杂」，比硬撑有用得多。

2026 年 12 月 25 日 13:35 UTC，这篇老文以「The Grug Brained Developer (2022)」为题重新提交到 HN，标题里的 2022 是作者自己加的，像是提醒读者这是旧文。巧的是同一个上午 14:59 UTC，另一个帖子《The Grug Brained AI-Developer: An LLM Appendix (2025)》也出现在 HN 上——那是别人照着 grug 语体给原文写的 AI 附录，2025 年 8 月就发在博客上，补的是「LLM 时代怎么写代码」这一段。于是四年前的散文被推到了 2026 年 LLM 话题的最前线。

评论区的第一条岔路就摆在那里：有人当场宣布「这些道理现在都不适用了」，理由是复杂度失控时直接让 Claude 画张图；有人则把 LLM 写成 grug 语体里的「猴子」，怀疑这帮猴子只是把复杂度恶魔藏进了灌木丛，还顺手发明了一套「教猴子做事的说明手册」。另一条线是「复杂度到底是什么」：grug 说它 very very bad，却没给定义，评论区于是把它拆成 simple、complicated、complex 三份，用词源（折叠 vs 编织）、用 Cynefin、用一/二/三体问题、用 Talend 那种低代码管道，各说各话。

最终 610 分、186 条评论，没有共识，只有把「复杂度」这个词本身拆得更细。

## 讨论焦点

### grug 语体：把聪明话装进原始人嘴里

最先跳出来的是元层面的讨论：这到底算什么文体？

> "I am grug.<br>&gt; grug understand all programmer platonists at some level wish music of spheres perfection in code. but danger is here, world is ugly and gronky many times and so also must code be<br>this is this grug&#x27;s hardest and most useful lesson of all this grug&#x27;s 30 years." — jeffrallen [c:51049609]
> （我就是 grug。<br>> grug 理解所有程序员里的柏拉图主义者多少都希望代码有音乐球般的完美。但危险在于，这个世界经常是丑陋的、gronky 的，所以代码也必须是。<br>这是 grug 三十年职业生涯里最难、也最有用的一课。）

有人给这种文体当场命名。

> "I call this pattern &quot;Comedian.&quot; Telling people smart things in a dumb voice is a way to amuse your neighbors. People like to hear smart things so much, and they hate to feel dumb so much that if you can thread this needle, they will giggle." — singleshot_ [c:51049999]
> （我把这种模式叫作「Comedian」。用傻乎乎的声音讲聪明话，是逗邻居开心的一种办法。人们太爱听聪明话了，又太怕自己显得傻，所以只要你能把这根针穿过去，他们就会咯咯笑。）

> "Is there a name for this conceit where everything is hard-earned wisdom but it&#x27;s phrased in &quot;grug voice&quot;?  I&#x27;ve seen it in other places but never seen a name for it." — nixon_why69 [c:51049802]
> （这种「所有来之不易的智慧都用 grug 语气说出来」的套路有个名字吗？我在别处也见过，但一直不知道这叫什么。）

> "Fairly sure it&#x27;s an old trope going back to at least Nasreddin Hodja&#x2F;Efendi&#x2F;Afanti, likely thousands of years old." — oblio [c:51049961]
> （我敢肯定这是老套路了，至少能追到纳斯鲁丁霍加／阿凡提那里，可能有几千年历史。）

也有人直接把它当成工程规范。

> "This should be the obligatory AGENTS.md file everywhere" — baxuz [c:51049891]
> （这个应该成为每个项目强制附带的 AGENTS.md。）

而支持者给的并不是「道理对」，而是「姿态对」。

> "The struggle between shiny rock and grug is real" — estetlinus [c:51049818]
> （闪亮石头和 grug 之间的斗争是真实存在的。）

> "Probably the only post about programming you&#x27;ll ever need.<p>It&#x27;s the first thing any junior programer should read when starting to work at a company." — vanyle [c:51049722]
> （这可能是你这辈子唯一真正需要的编程帖子。<br>它应该是每个刚进公司的初级程序员第一篇读的东西。）

也有人提醒：这文是四年前的。

> "This was really good at the time and I appreciate you sharing it. In fact I think some of its wisdom still applies. Please consider making an updated version! Myself and I am sure many others would love to read it." — redsymbol [c:51051263]
> （这篇当年就很好，我很感谢你把它翻出来。事实上我觉得里面一部分智慧现在还适用。请考虑出一个更新版！我自己，还有 surely 很多人，都会很想读。）

### 复杂度到底指什么：simple、complicated、complex 三分

grug 说复杂度 very very bad，但评论区第一刀就砍在定义上。

> "Complexity is bad. But what is complexity really? Most spaghetti codebases I&#x27;ve seen look like too many straightforward simple grug-brained incremental moves layered on top of one another; too little abstraction and architecture, rather than too much." — vnorilo [c:51050003]
> （复杂度不好。可复杂度到底是什么？我见过的大多数意大利面代码库，看起来都是太多简单直接的、grug 式的增量动作一层层叠上去；是抽象和架构太少，而不是太多。）

有人干脆把 grug 的判断翻过来。

> "Is <i>complicated</i> that is trouble (what people actually mean with spaghetti code, absurd things and such).<br>Complexity (like a cell, a combustion engine) CAN be understood, is just intellectual effort. But a complicated thing is more about acceptance, patience, resilience is more moral fortitude..." — mamcx [c:51050214]
> （trouble 的是 complicated——也就是人们说意大利面代码、荒唐设计时真正指的那个东西。<br>Complexity（像一个细胞、一台内燃机）是可以被理解的，只是要费智力。但 complicated 更多讲的是接受、耐心、韧性，那是另一种更接近道德坚毅的东西……）

有人顺手指出 Python 之禅把两者说反了。

> "It’s unfortunate that the Zen of Python got complex and complicated backwards.<br>The progression is: simple, complicated, complex<br>You can see Cynefin, OECD, HBR, and other sources." — halfcat [c:51050657]
> （可惜 Python 之禅把 complex 和 complicated 说反了。<br>正确的顺序是：simple、complicated、complex。<br>你可以去看 Cynefin、OECD、HBR 这些来源。）

还有人是靠词源说事的。

> "“pli” is a fold (plywood is layers of wood, pliers fold&#x2F;bend things, explicit is unfolded, implicit is folded in)<br>“plex” is a braid, perplex is thoroughly woven, duplex is two things woven together<br>If you unfold something complicated, you can trace every crease. It’s a pain, but trivial<br>If you pull on a thread in a complex braid, the other threads will move — it’s adaptive (even emergent). I associate it with many agents (different sense of the word) interacting in a system." — stoorafa [c:51051349]
> （「pli」是折叠（plywood 是一层层木片，pliers 折叠／弯折，explicit 是摊开的，implicit 是折起来的）。<br>「plex」是编织（perplex 是织得很密，duplex 是两样东西缠在一起）。<br>把 complicated 摊开，每道折痕都能追踪到——麻烦，但琐碎。<br>而在复杂的编织里拽一根线，其他线也会跟着动；它是自适应的（甚至涌现式的）。我把这个联想用在了很多 agent（另一个意思的 agent）相互作用的系统上。）

最见血的一条判断是：判断什么是复杂，本身就是图灵完备的。

> "In simple terms, complexity is complex.<br>What this means is that knowing what is complex or not is kind of Turing-complete; there are no simple heuristics that will apply all the time." — prmph [c:51050456]
> （说白了，复杂度是复杂的。<br>意思是：判断什么算复杂、什么不算，这事有点图灵完备；不存在能一直管用的简单启发式。）

往下就是抽象层的分歧：太少、太多、还是选错。

> "Yes, a lack of abstraction where needed is as bad as an unnecessary one, or the wrong abstraction.<p>IME, however, too many abstractions and wrong abstractions are something like 10x more prevalent than missing ones." — jmull [c:51050746]
> （是的，该抽象时没抽象，和不必要抽象、抽象选错，一样糟。<br>不过在我看来，多余的抽象和错误的抽象，大概比缺失的抽象多十倍。）

> "I think that one of the ways that complexity enters the code is when the right abstraction becomes the wrong one, and nobody notices.  You can&#x27;t see it.  But, as Grug says, you can feel it." — AnimalMuppet [c:51050497]
> （我认为复杂度进入代码的一种方式，就是本来正确的抽象变成了错的抽象，而没有人察觉。你看不见它。但正如 grug 说的，你能感觉到它。）

> "Complicated is unnecessary complexity. For example, if you implement a full blown sorting algorithm that gets called once a day on a container which never exceeds 10 items." — mertd [c:51050809]
> （complicated 是没必要存在的复杂度。比如你为一个永远不超过 10 个元素的容器实现了一整套完整排序算法，而它一天只被调用一次。）

> "Too little abstraction can certainly get you. The other evil is picking the wrong abstraction." — msla [c:51050296]
> （抽象太少肯定会坑到你。另一个邪恶是选错了抽象。）

### LLM 来了：grug 的「猴子」与不会说「不」的模型

2026 年的评论区绕不开 AI，最响的一句就是「这些还适用吗」。

> "Not sure any of this applies anymore.<br>Complexity is getting out of hand right now, but what&#x27;s the problem? Just ask Claude to do a diagram for you - or something." — renegade-otter [c:51049801]
> （不太确定这些还适不适用。<br>现在复杂度确实有点失控，可问题在哪？让 Claude 给你画张图不就完了——或者类似的东西。）

反驳也立刻跟上。

> "This works until it doesn&#x27;t. Ime what we end up is a whole wiki written in LLMish, painful to read." — shlewis [c:51049840]
> （这招在它失效之前一直好用。结果我们得到的是一整本用 LLM 话写的 wiki，读起来很痛苦。）

写得最好的是把 LLM 塞进 grub 语体的那两段：猴子只会把复杂度藏进灌木丛，而 grug 认得出自己的错误。

> "grug wary of new fangled LLM (lots n lots o monkeys). grug know this not good for grug shiney rock collection but grug cannot shake feeling of bad juju." — fwlr [c:51049847]
> （grug 提防那些新鲜花哨的 LLM（一大堆又一堆的猴子）。grug 知道这对 grug 的闪亮石头收藏不利，但 grug 挥之不去那种不祥的预感。）

> "monkey man not perfect. me still like. me getting to know monkey man better, it get easier. throw more spear, get better at hunt." — 0xbadcafebee [c:51052221]
> （猴子人并不完美。我还是喜欢它。我越了解猴子人，事情就越容易。多扔几支矛，狩猎就越来越熟练。）

grug 法则最核心的一条是「说不」，这里也被拿来打趣。

> "In 2027 the LLM say no for us!" — Buttons840 [c:51049823]
> （2027 年，LLM 替我们说不！）

> "This is fine, but LLMs never say &quot;no&quot;." — jeffrallen [c:51049866]
> （这倒是不错，但 LLM 从来不说「不」。）

同日出现的 AI 附录也被翻了出来。

> "I wrote an AI appendix in Aug 25 which offers a snapshot into LLM coding at the time" — joshwarwick15 [c:51049724]
> （我 2025 年 8 月写了一份 AI 附录，记录了当时 LLM 编程的一个快照。）

> "August! How quaint!" — jstummbillig [c:51049774]
> （八月！真雅致。）

有人已经把这套思路用在自己家的 agent 上——把 grug 的语体换成标准技术英语。

> "I’ve included a “only talk to me using ASD-STE100” instruction to my agents à la Karpathy and, while I can’t say if they actually comply to the standard or not, I can say it cranks down the verbosity dial." — owenmarshall [c:51051047]
> （我给自己的 agent 加了一条「只用 ASD-STE100 跟我说话」的指令，仿 Karpathy 的做法。我不能说它们是否真的遵守了这个标准，但可以说，它确实把啰嗦度拧小了。）

> "Also, I never achieved to train ChatGPT out of saying yes, but Claude usually says &quot;I don&#x27;t know, we could try finding more on this, but to be fair, I have no idea if it will work.&quot;" — a3w [c:51050282]
> （另外，我从来没成功把 ChatGPT 训练成不说「是」；但 Claude 通常会说「我不知道，我们可以再找点资料，不过说实话，我完全不知道这会不会有用」。）

最直接的一刀来自「旧办法和新办法谁更便宜」。

> "If Fable is solving the frontier of mathematics, it can probably solve any problem in your codebase<br>The only real question is how much you’re willing to pay, and is that cheaper than the alternative (sticking to “grug” principles, eschewing AI tools, etc)." — shepherdjerred [c:51051602]
> （如果 Fable 在解数学的前沿问题，它大概能解你代码库里的任何问题。<br>唯一真正的问题是：你愿意付多少钱，以及这比另一个选项（坚持「grug」原则、不用 AI 工具之类）更便宜吗。）

### grug 的法则和现实：三条路、裁员与「复杂度的正确顺序」

另一条线很现实：一个 senior 到底能不能照 grug 那套活。

> "My experience in software employment has shown me only three paths to success:<br>* promote out of software. This is the safest and most lucrative.<br>* retain employment via averages. Be as average as possible, in the middle of the bell curve, and follow trends. The goal is not to be good at software. The goal is to remain employed.<br>* be excellent at software and seek promotion to executive principal or senior fellow. This is extremely high risk because these positions are rare and everything in software is highly subjective. Essentially you have to be smarter than everyone else and less than half that smartness has anything to do with software" — austin-cheney [c:51050130]
> （我在软件行业干下来，只见过三条成功路径：<br>* 升到软件之外去管人。这条最稳，也最赚。<br>* 靠「平均」保住饭碗：尽可能平庸，待在钟形曲线中间，跟着趋势走。目标不是把软件做好，而是保住这份工作。<br>* 把软件做到极致，然后去争 executive principal 或 senior fellow。这条风险极高，因为这类岗位极少，而软件里的一切都非常主观。说白了，你得比所有人都聪明，而这份聪明有一半以上跟软件本身无关。）

反对者的回敬也很直接。

> "Warning: take these to heart, you risk becoming unhireable. The corporate world <i>really</i> doesn&#x27;t like a grug-brained developer, let alone hammock-driven development when we have KPIs to hit this quarter.<br>The solution is not to skip these lessons, is to fuck off and be your own boss ASAP." — sph [c:51051074]
> （提醒一句：把这些当真的人有失业风险。企业界真的不喜欢 grug 脑子开发者，更别说在这季度还得冲 KPI 的时候搞什么 hammock-driven 开发。<br>解法不是跳过这些道理，而是赶紧滚出去给自己当老板。）

而 grug 那句「复杂度 very very bad」，在现实里常被更年轻的人顶回来。

> "I had other people yell at me &quot;WHAT COMPLEXITY ARE YOU TALKING ABOUT, IT IS JUST ONE MORE GLOBAL STATE!&quot;." — soon_to_be_sb [c:51049894]
> （我曾被人冲我喊：「你在谈什么复杂度，这不过是一个全局状态而已！」）

> "The thing is that is right most of the time until it has been wrong for a very long time and how could you have been building this way for so long." — hashmap [c:51050018]
> （问题在于，这个道理大部分时候都对，直到它错了很久都没人发现——而你居然能这样写这么久。）

不过也有人把它当成长期读物，而不是行为准则。

> "I think it’s much like PEP20. You read it occasionally and over time you slowly understand it from experience." — Waterluvian [c:51050625]
> （我觉得它很像 PEP20。你偶尔读一下，然后随着时间过去，慢慢从经验里理解它。）

讨论里还夹着两段真实经历：一条是裁员后的自述，一条是「我宁愿失业」。

> "Until either of those happening I am so much happier being poor." — austin-cheney [c:51051306]
> （在它们之一发生之前，我宁可穷着也更开心。）

> "Pursuing this strategy - the goal of remaining employed, and achieving that by being as average as possible, sounds like torture to me. I&#x27;d rather be unemployed." — mayhemducks [c:51050941]
> （追求这种策略——靠「足够平庸」来保住工作——对我来说像受刑。我宁愿失业。）

### 这坨英语到底该不该这么写

文体本身也挨了骂，而且骂得很细。

> "Yeah I can&#x27;t be arsed reading it because of the effort required and it seems to be some rant about developers not knowing anything.<br>Anyone have a tldr?" — pipes [c:51049885]
> （说实话我懒得读，因为要费不少劲，而且看起来就是一篇抱怨开发者什么都不懂的 rant。<br>有人给个 TL;DR 吗？）

> "I know the caveman speech is intended for humorous effect but I wonder if something like a simple English Wikipedia style [0] would actually be less mentally taxing to read through." — ungovernableCat [c:51049858]
> （我知道这种原始人语体是为了幽默，但我怀疑像简易英语维基百科那样的写法，读起来是不是反而没那么费脑子。）

> "if effort required for article, grug life already living" — jkahrs595 [c:51050580]
> （如果读篇文章都要费劲，那 grug 的日子已经在过了。）

而求 TL;DR 的人得到的回复，基本还是 grug 语体。

> "is tldr already, complexity too high for you. hope you already have enough shiny rocks." — jacquesm [c:51050596]
> （TL;DR 就是：你复杂度太高了。希望你闪亮石头已经够多。）

> "apex predator of grug is complexity<br>complexity bad" — nonethewiser [c:51049898]
> （grug 的头号天敌是复杂度。<br>复杂度不好。）

> "ask LLM?" — codesnik [c:51050111]
> （问 LLM？）

> "There are some standards like ASD-STE100 Simplified Technical English" — vitalnodo [c:51049907]
> （其实有现成的标准，比如 ASD-STE100「简化技术英语」。）

### 一个具体到能吵起来的例子：Visitor Pattern 到底该不该用

grug 原文里有一节只写了两个词：Visitor Pattern，bad。评论区就为这两个词吵出了整条支线。

> "&gt; The Visitor Pattern<br>&gt; bad<br>Huh?" — on_the_train [c:51049949]
> （> The Visitor Pattern<br>> bad<br>啥？）

> "Visitor just application of double dispatch in traversal.  Visitor nothing special.  Slavish adherence to Design Pattern for own sake bad.<br>Ugh, I really can&#x27;t stand doing that voice for long." — chuckadams [c:51052222]
> （Visitor 说到底就是在遍历里用双分派。Visitor 没什么特别的。为了设计模式本身而教条地照搬，很糟。<br>唉，我真受不了长时间说这种腔调了。）

> "i would rather embed the recursive algo in the tree itself (e.g. AST evaluation) or write a stand-alone recursive algorithm (esp if you have sealed types)<br>i see very little benefit given the weight of the visitor pattern" — recursivedoubts [c:51052830]
> （我宁愿把递归算法直接嵌进树本身（比如 AST 求值），或者写一个独立的递归算法（尤其当你有 sealed types 的时候）。<br>考虑到 visitor pattern 的分量，我看不出它带来多少好处。）

> "Was also wondering if &quot;making it a rule, forcing you to keep the code adhere not just accidentally but always to visitor pattern&quot;, was the part that is a bad idea." — a3w [c:51050274]
> （我也在想，「把它定成规矩，强迫代码不是偶然而是始终符合 visitor pattern」这一条，是不是才是坏主意所在。）

### 复杂度的正确顺序

最后压轴的，是把上面所有分歧收成一句话的那条。

> "If there is one rule that would seem to apply all the time (albeit complex to apply most of the time), it would be this: complexity arises from not picking the right level of abstraction. Too much, too little, and the wrong abstraction can make things very complex indeed.<br>This is one reason why, if we require agents to architect &quot;good&quot; code, they are still a long way off from that." — prmph [c:51050456]
> （如果有一条规则似乎永远适用（尽管大多数时候用起来很复杂），那就是：复杂度来自没有选对抽象的层次。抽象太多、太少、或者选错，都能让东西变得非常复杂。<br>这也是为什么，如果我们要让 agent 去设计「好」的代码，它们离那条还差得远。）

而讨论本身也有人看得比作者更远。

> "The Grug Brained and Programming Sucks pieces seem silly and fun. I don&#x27;t take them very seriously. I know what I&#x27;m making, who I&#x27;m making it for, and why." — xtiansimon [c:51050783]
> （Grug Brained 和 Programming Sucks 这两篇看起来傻乎乎又好玩。我不会太当真。我知道自己要做什么、为谁做、为什么做。）

> "Simple Made Easy made a lot more sense after learning clojure, and coming back to it a few times. The first time I watched it I did not know what the heck he was talking about. Now I think about it constantly in my day to day work." — chamomeal [c:51055318]
> （学了 Clojure 之后、又回头看了几遍，《Simple Made Easy》才变得有意义得多。第一次看的时候，我完全不知道他在说什么。现在我几乎每天干活都在想它。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 语体是一种喜剧人模式 | singleshot_ | 用傻瓜声音讲聪明话，是让邻居咯咯笑的技术 |
| 这是老 trope | oblio | 至少能追到纳斯鲁丁霍加／阿凡提，几千年历史 |
| 该写进 AGENTS.md | baxuz | 这个应该成为每个项目强制附带的 AGENTS.md |
| 复杂度是抽象不足 | vnorilo | 意大利面代码多是增量动作叠出来的，抽象太少而非太多 |
| complex 好事，complicated 才坏 | mamcx | 麻烦的是 complicated，complex 只是要动脑 |
| Python 之禅说反了 | halfcat | 正确顺序是 simple、complicated、complex |
| 词源解释 | stoorafa | pli 是折叠，plex 是编织 |
| 判断复杂是图灵完备的 | prmph | 没有永远管用的启发式，复杂度来自选错抽象层次 |
| 错的抽象比缺的常见 | jmull | 多余和错误的抽象大概比缺失的抽象多十倍 |
| 抽象会悄悄变错 | AnimalMuppet | 对的抽象变错时没人察觉，但代码会变脆 |
| complicated 是多余的复杂度 | mertd | 给 10 个元素的容器写完整排序算法 |
| 旧文今天仍成立 | redsymbol | 有些智慧现在还适用，该出个更新版 |
| LLM 让法则过时 | renegade-otter | 让 Claude 画张图就行了 |
| LLM 产出 LLM 话的 wiki | shlewis | 这招在它失效之前一直好用 |
| LLM 是藏着复杂度的猴子 | fwlr | 猴子只会把复杂度恶魔藏进灌木丛 |
| LLM 不会说不 | jeffrallen | 那倒是不错，但 LLM 从来不说「不」 |
| 2027 年 LLM 替你说 | Buttons840 | 2027 年，LLM 替我们说不 |
| 用标准压啰嗦 | owenmarshall | 给 agent 加 ASD-STE100 指令，啰嗦度确实降了 |
| 只有三条成功路径 | austin-cheney | 升出软件、保持平庸、做到极致 |
| 照 grug 干会失业 | sph | 企业界不喜欢 grug 脑子开发者 |
| grug 语体难读 | pipes | 懒得读，求 TL;DR |
| 简易英语维基更好 | ungovernableCat | 简易英语维基那种写法可能更省脑力 |
| Visitor 只是双分派 | chuckadams | 为设计模式本身教条照搬很糟 |
| 强制 visitor 规则才坏 | a3w | 问题出在强迫代码始终符合 visitor pattern |

## 总体情绪

这场讨论最反常的地方，是主角其实是文体而不是内容。有人给 grug 语体当场命名（Comedian），有人说它是几千年老 trope，有人说它该写进每个项目的 AGENTS.md，也有人真的读不下去，公开求 TL;DR，然后收到一句「TL;DR 就是你复杂度太高了」。一篇文章能同时收到「这个应该成为强制附带的 AGENTS.md」和「懒得读，求摘要」两条回复，本身就说明它真正想传达的东西不是语法，而是姿态：你可以不懂，但别假装懂；你可以拒绝，但要说清楚为什么。

真正没解决的是「复杂度」这个词。grug 说它 very very bad，却从头到尾没定义它；评论区于是把它拆成 simple、complicated、complex 三份，用词源（折叠 vs 编织）、用 Cynefin、用一／二／三体问题、用 Talend 那种低代码管道，各说各话。最后还是那句最扎人的：真正伤人的不是抽象太多，而是当初对的抽象在环境变化之后悄悄变错——代码不会报错，只会在一个月前还好好的、今天改这里坏那里。这条判断被顺手延伸到了 AI：要求 agent 去设计「好」的代码，离这条还差得远。

讨论散场时被引最多的其实不是复杂度，而是那句「你没法把丑陋抽象掉，要忠于你的题目」。原文自己也没打算给答案：它只是把三十年的笨办法写成一种口音，让你在读不懂的时候先别急着换架构、别急着加抽象。至于复杂度——grug 说它 very, very bad，这句没人反对；至于它到底有多 bad，四年、186 条评论，最后只换来一个更细的分级表。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The Grug Brained Developer (2022)（HN 主帖，610 分 / 186 条评论） | <https://news.ycombinator.com/item?id=51049398> |
| 2 | The Grug Brained Developer（原文，作者 Carson Gross） | <https://grugbrain.dev/> |
| 3 | The Grug Brained AI-Developer: An LLM Appendix (2025)（同日 HN 帖，73 分） | <https://news.ycombinator.com/item?id=51050198> |
| 4 | The Grug Brained AI-Developer（附录原文，joshwarwick15 2025 年 8 月所作） | <https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a> |
| 5 | Working with AI（htmx 官网文章，评论区贴出） | <https://htmx.org/essays/working-with-ai/> |
| 6 | The Grug Brained Developer（纸质书，原文页脚链接） | <https://www.lulu.com/shop/carson-gross/the-grug-brained-developer/paperback/product-2m47wqg.html> |

<div class="disclaimer">

本摘要基于 HN 归档评论与原文页面整理（主帖 610 分 / 186 条评论，归档入库 109 条评论，入库时间 2026-12-25 18:26 UTC 至 2026-12-26 00:57 UTC，评论时间 13:54 至 23:55 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

归档正文按 8000 字符上限截断（止于「Testing」一节中途），本篇「原文概要」中该节之后的章节依据 grugbrain.dev 原文页面补齐；文中关于作者身份（htmx、hyperscript 作者）、书籍与周边链接的信息均取自原文页面本身。

关于复杂度的定义、AI 是否让旧法则失效、职业路径与裁员等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
