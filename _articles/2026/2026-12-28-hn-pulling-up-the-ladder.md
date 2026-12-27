---
layout: post
title: >-
  梯子被抽走：291 分的「拉梯子」长文，和它引来的核武类比、零犯罪之争
date: 2026-12-28
hn_id: 51074546
categories: [articles]
excerpt: >-
  一篇博客长文说：Anthropic 和 OpenAI 正在把梯子从自己身后抽走——不许你用他们的模型做预训练，
  不许你用 agent 工具去造竞争者。291 分、125 条评论的 HN 热帖里，评论区分成了三路：
  一路说这是监管捕获，一路说禁令连 CPU 推理都拦不住，还有一路抓住了原文那句
  「一个没有犯罪的社会会停滞的」——认为那才是全场最危险的一句。
tagline: >-
  「他们正在把梯子从自己身后往上抽。」——评论区说：更该担心的是那句「零犯罪」。
---

> 来源：HN 讨论主帖 [Pulling Up the Ladder, Locking Down the Future](https://news.ycombinator.com/item?id=51074546)（作者 Josh Strange，原文发布于 2026-12-27，归档时 291 分 / 125 条评论；归档入库 100 条评论），原文是作者个人博客上的一篇长文。
>
> 归档快照：主帖与评论于 2026-12-27 19:28 UTC 入库，入库 100 条评论（主帖记录原始 125 条），评论时间落在 2026-12-27 15:15 至 19:17 UTC。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。原文正文在归档时抓取成功但截断于 8000 字符，本文补齐了结尾段落（成文时用同一 URL 重新抓取核对）。

## 原文概要

文章叫《Pulling Up the Ladder, Locking Down the Future》，作者 Josh Strange 是 Touchpoint 的工程经理、GrubBux 与 FoodWeek 的创始人，博客页脚写明所有内容自己写，LLM 只用来审稿和给反馈，从不代写。原文 2026-12-27 发布，HN 上拿到 291 分，评论区累计 125 条评论，归档入库 100 条，跨度约四小时——从 15:15 UTC 到 19:17 UTC。

主张本身不复杂：技术一向是平等化器。他高中时写过一个 Facebook 克隆，只为弄明白它怎么运作，朋友问他怎么会的，他答「我不懂，但 Facebook 在做，所以这事可能做得成」。他相信 AI（aka LLM）是我们造过的最具变革性的技术之一，模型处理「软塌塌的人类输入」的能力近乎魔法。但「Dario 和 Sam 们」（Dario Amodei、Sam Altman）已经决定由他们来仲裁什么被允许、什么能被用。原文点了三件已经发生的事：Anthropic 阻断 agent 访问 Amazon，零解释零承认；阻止模型帮忙创建 LLM 或与之相关的一切；以及那些让人抓狂的「safeguards」——模型不许你找出、甚至不许你修复自己代码里的 bug。

触发点是 Anthropic 与 OpenAI 各自的新公告。「字已经写在墙上了：他们正在把梯子从自己身后往上抽。」按原文的说法，以安全之名，他们不会让你用他们的模型去创造竞争——他直接指向 Anthropic 的商业条款页。他的类比是 Intel 检测到有人在做芯片设计就把 CPU 关掉。网络安全的先例摆在那里：Anthropic 的 Mythos 与 OpenAI 的 Daybreak 都有专门项目，向「我们这些平头百姓」提供安全限制更少的模型版本，而公告里明写着「我们的内部研究模型没有这些限制」。他说自己早料到这个「掀毯子」（rug pull），只是以为会以价格形式出现；训练限制更让他恼火，因为这「极度反竞争」，而本该管这件事的政府更可能与实验室合谋搞监管捕获。

再往后是政治推论：如果他们以「安全」之名成功，之后禁止开放权重模型（或只允许「批准过的」、也就是受限的那些）的概率就很高。LLM 掌握在少数人手里，就有了把「危险想法」从训练数据里训掉、或识别国家敌人的能力。他写下一句讽刺：我们都在笑中国模型不肯谈天安门广场，却没看见美国实验室在做类似的事——还提到 Anthropic 把批评公司的内容从训练数据里移除。技术史上他找到的类比是 Fritz chip（控制你能复制什么）、应用商店（控制你能跑什么）、LLM（控制你能学什么、能造什么）。

文章在这里拐了个弯。一个月前他在一次活动上随口提到隐私，提到了 Flock——覆盖全国的摄像头网络，IJ 的 ALPR 滥用数据库里记录了 200 多起已知滥用，包括跟踪他人。一位朋友转述警察的故事：一桩无线索的恶性犯罪，最后只靠 Flock 数据破了案。他说他相信这可能是真的，但这不改变他的看法，Flock 摄像头对社会的净影响是负的。「一个社会里正确的犯罪量不是零。你们听到我说的了，我是『对犯罪偏软』。」接下来是全场争议最大的一段：他相信一个「没有犯罪」的社会会停滞、会走向消亡——怎么在不违法的前提下挑战不公正的法律？怎么结束奴隶制、结束种族隔离、给女性选举权、允许女性选择、允许同性婚姻？然后是一串反问：要不要禁止反对法律？要不要在有人擦肩而过时检测出潜在异议者？要用寒蝉效应去终结所有寒蝉效应吗？要不要让举报人把文件交给记者，而他们的 AI 把他交出去？

结尾他说：如果前沿实验室沿着这条路走下去，开放模型是我们唯一的出路——但他们正要来收开放模型。最后一句引自王尔德：「进步是靠不服从换来的，靠不服从，靠反叛。」

## 讨论焦点

### 监管捕获：禁令不会自己长腿，得有人替它写进法律

评论区第一条实质发言就把它定性了。

> "The law is not being geezer-conjured though. The law is being written by the labs to protect the labs under the guise of safety." — huslage [c:51076281]
> （法律不是被老糊涂的政客想出来的。是实验室在写法律，以安全为名保护实验室。）

huslage 随即把它接到 DMCA 这条线上：那套繁重又社会无用、专门保护在位者的法律，就是这么来的。

> "This is how we got the DMCA and other onerous and socially useless laws that protect incumbents from the development of new technologies." — huslage [c:51076281]
> （DMCA 以及其它繁重又社会无用的法律就是这么来的——它们保护在位者不受新技术发展的冲击。）

被回复的那位（skybrian）说「Anthropic 没法真的禁止预训练」，agnosticmantis 的反驳指向华盛顿：

> "That&#x27;s exactly the kind of regulatory capture anthropic is lobbying for in DC. [0]" — agnosticmantis [c:51076206]
> （这正是 Anthropic 在华盛顿游说的那种监管捕获。[0]）

他脚注 [0] 指的是 TechCrunch 那篇《Anthropic delays its next AI model as Amodei calls for laws to slow the frontier》。同一句里还有一层反驳：

> "Your comment only addresses a narrow aspect of competition but completely ignores the open model development side of these debates, which for many is the most important side." — agnosticmantis [c:51076206]
> （你的评论只处理了竞争的一小面，却完全无视了这场辩论里开放模型开发的那一面——对很多人来说那才是最重要的一面。）

_0ffh 把路径说得更具体：实验室不需要自己立法，只需要影响立法者。

> "No, but they can try to influence legislators to do it for them, or something close enough to be useful for them, e.g. a burdensome approval process and other red-tape regulation." — _0ffh [c:51076216]
> （不，他们做不到。但他们可以试着影响立法者替他们办，或者办得足够接近、足够有用——比如一套繁重的审批流程加上一堆繁文缛节的监管。）

vlyan 把话说满：

> "the legislation will remove the dropdown." — vlyan [c:51076686]
> （立法会把这个下拉菜单删掉。）

> "the target of OAI&#x2F;ANT&#x2F;GOOG lobbying isn&#x27;t college grads, it&#x27;s the businesses, who will comply with whatever DoJ says." — vlyan [c:51076686]
> （OAI/ANT/GOOG 游说的目标不是大学毕业生，是企业——企业会照 DOJ 说的做。）

于是这场的第一个共识成形了：禁令要落地，得先有法律；法律要落地，得先有人替它写。

### 真正的护城河是切换成本，不是「能不能禁」

skybrian 认为文章暗含了一个站不住的假设——平等才是目标，而「独立」才是更好的目标：减少对 Google 的依赖，比打败 Google 可行得多。

> "This article makes an implicit assumption that equality is a goal and I think that’s unrealistic and unnecessary. Independence seems like a better goal." — skybrian [c:51076027]
> （这篇文章暗含一个假设：平等是目标。我觉得这个目标不现实，也没必要。独立才是个更好的目标。）

> "The way you get independence from an AI lab’s rules is by being prepared to switch. Anthropic can’t actually ban pre-training. You just have to be able to switch to something else." — skybrian [c:51076027]
> （摆脱一家 AI 实验室规则的方式，是随时准备切换。Anthropic 没法真的禁止预训练，你只需要能切换到别的东西。）

10000truths 顺着商品化往下推：

> "When commodification of LLMs makes the switching costs sufficiently low, no amount of geezer-conjured legislation can outrace &quot;select another provider in the dropdown&quot;" — 10000truths [c:51076243]
> （当 LLM 商品化到切换成本足够低，任何老糊涂式的立法都跑不过「在下拉菜单里换个供应商」。）

但 agnosticmantis 把这条线切成了两半：绕开法律对本地跑模型的个人可行，对美国（以及被制裁的盟友）境内的企业不可行。

> "Skirting the law can work for individuals running models locally but not businesses in the US (and allies, by sanctions)." — agnosticmantis [c:51076326]
> （绕开法律对本地跑模型的个人可行，对美国（以及被制裁的盟友）境内的企业不可行。）

> "No amount of drop-down menu will fix that." — agnosticmantis [c:51076326]
> （再多的下拉菜单也修不好这个。）

他说的第二层是推理算力：今天任何美国云上都能用 DeepSeek，等它被禁，你在笔记本上跑开放前沿模型的路也一起断了。tarsierscripter 则从国家层面算这笔账：

> "In the short term this may work but in the long term it will simply put US businesses at a competitive disadvantage to their international competitors. It&#x27;s no different from the US putting a bunch of tariffs on steel and aluminum." — tarsierscripter [c:51076512]
> （短期可能奏效，长期只会让美国企业相对于国际竞争者处于劣势。这跟美国对钢铁和铝加一堆关税没有区别。）

执行方式也被猜到了：拿几家重罚做典型，其余的人自己排队。

> "They&#x27;ll make an example of a few businesses via huge fines. Everyone else will toe the line (look at Nvidia for example)." — agnosticmantis [c:51076666]
> （他们会挑几家企业用巨额罚款做典型，其余的人自己排好队（比如看看英伟达）。）

而 Danox 只回了一句：

> "I guess the rest of the world doesn’t exist? That may be what they would like to see their dream plan, but worldwide it ain’t gonna work." — Danox [c:51076677]
> （我猜世界其他地方不存在？那大概正是他们希望看到的理想计划——但在全球范围内，这行不通。）

这场真正的结论：决定你会不会被锁住的，从来不是禁令本身，是切换成本；而且切换成本在个人和公司之间不是一回事。

### 核武类比：瓶颈在材料，还是在数据

dingaling911 把类比推到最贴切的位置：

> "the proper analogy for &quot;safety&quot; CAN be instructions for a nuclear weapon" — dingaling911 [c:51075721]
> （「安全」这个概念最贴切的类比，完全可以是核武器的使用说明。）

他接着给出两条出路：

> "This leaves the open source&#x2F;ideological dorks OR a technological breakthrough that thoroughly decentralizes the creation of this technology from start to finish." — dingaling911 [c:51075721]
> （这留下两个选择：开源/理想主义的怪人，或者一次把这项技术的创造彻底去中心化的技术突破。）

ipaddr 给出的是物理派的经典反驳：

> "Instructions on nuclear weapons have been out for 70 years.  Getting materials is the bottleneck." — ipaddr [c:51075828]
> （核武器的说明书公开了七十年。瓶颈一直在于材料。）

dingaling911 顺着改口：

> "So then maybe training data is the equivalent to nuclear materials." — dingaling911 [c:51075864]
> （那也许训练数据就相当于核材料。）

micromacrofoot 立刻拆掉这一手：

> "but how? training data is just data, it&#x27;s not a physical resource" — micromacrofoot [c:51075895]
> （可怎么讲？训练数据就是数据，它不是一种物理资源。）

amluto 补的技术细节站在这一边：真拿到裂变材料，处理起来很讲究，造出能用的装置也要大量精细工程。

> "But yes, other than the details worked out by experiment and simulation decades ago, there aren’t really any secrets here." — amluto [c:51076040]
> （但没错，除了几十年前靠实验和仿真摸清的那些细节，这里其实没什么秘密。）

评论区最完整的版本由 Mordisquitos 给出，三段递进：

> "It started with the library prohibiting everyone from accessing the book on making bombs. Most people thought that was fair enough." — Mordisquitos [c:51076774]
> （一开始是图书馆禁止所有人借那本讲怎么造炸弹的书。大多数人觉得这样挺合理。）

> "Now the library is prohibiting everyone except themselves from accessing the books on how to build and operate a library." — Mordisquitos [c:51076774]
> （现在，图书馆禁止除自己以外的任何人借讲怎么建图书馆和运营图书馆的书。）

ridgeguy 的版本更短，落在「你想研究蛋白质折叠？不好意思」：

> "An analogy might be that you&#x27;re prohibited from accessing a section of the library because there&#x27;s a book on making homemade bombs somewhere on the shelves.  Oh, you only want to research protein folding? Too bad." — ridgeguy [c:51076115]
> （打个比方：图书馆禁止你进某个区域，因为架子上有一本讲怎么自制炸弹的书。哦，你只想研究蛋白质折叠？那真遗憾。）

bilbo0s 补上最锋利的一刀——被禁的书没消失，只是搬进了富人区：

> "A better analogy would be that they remove the book on protein folding from the library.." — bilbo0s [c:51076376]
> （更好的类比大概是：他们把讲蛋白质折叠的那本书从图书馆撤走了……）

> "and move it to the library in the wealthy neighborhood where only their family and friends are allowed entry." — bilbo0s [c:51076376]
> （然后搬到富人区的那个图书馆，只有他们家人和朋友能进。）

这条线的分歧点很清楚：物理瓶颈能不能被复制——如果瓶颈只是「材料」而材料不可控，禁令就只是纸面的；如果瓶颈会从物质转移到数据，禁令就真的能落地。

### 硬件层的 DRM：锁住 GPU，等于废掉通用计算机

gr_norm 认为推理端的硬件限制最站不住脚：

> "The worst part of the inference hardware restrictions is that they wouldn&#x27;t do much, if anything, for safety." — gr_norm [c:51076704]
> （推理硬件限制最糟糕的地方在于，它对安全几乎不会有任何作用。）

> "If you want detailed instructions to make a chemical weapon, super slow inference via CPU works fine. On the other hand, GPU-level DRM <i>would</i> destroy almost all productive usage of LLMs, where fast inference is needed." — gr_norm [c:51076704]
> （你要是想拿到造化学武器的详细步骤，用 CPU 超慢推理完全够用。反过来，GPU 级的 DRM 会毁掉 LLM 几乎所有有生产力的用法——那些场景要的就是快推理。）

作者本人下场接了一句，把「GPU DRM」这四个字落到具体机制上：

> "Obviously there is existing hardware that can run capable models but if they outlaw it, lock down GPUs, and compel CPU&#x2F;NPU&#x2F;etc makers to detect&#x2F;restrict&#x2F;disallow certain LLM-centric operations they can strangle the future." — joshstrange [c:51076547]
> （现有的硬件明明就能跑起够用的模型，但如果他们把它禁掉、锁死 GPU，并强制 CPU/NPU 等厂商去检测、限制、禁止某些以 LLM 为中心的运算，他们就能把未来掐死。）

bregav 从计算理论给了硬约束：

> "A machine that can&#x27;t implement all computable functions isn&#x27;t a general purpose computer." — bregav [c:51076822]
> （一台不能实现全部可计算函数的机器，就不是通用计算机。）

edstarch 一句话把它类比成 20 世纪的贸易保护：

> "Jones Act, but for AI" — edstarch [c:51076926]
> （《琼斯法案》之于 AI。）

剩下的问题就落到执行：cyberpunk 直接问，凭什么执行。

> "How could that even work though? They’re gonna go around businesses and check what software they’re using on their own hardware? Good luck" — cyberpunk [c:51076431]
> （这要怎么做到？他们得挨家挨户去查企业在自己硬件上跑什么软件？祝好运。）

embedding-shape 补了一个更基础的技术点——决定权在「模型在哪跑」，不在「你用哪个模型」：

> "But what model you use doesn&#x27;t really matter for that, it matters where the model runs when you use it for inference." — embedding-shape [c:51076744]
> （你用哪个模型其实没那么要紧，要紧的是推理的时候模型跑在哪里。）

### 「零犯罪」那句，才是全场最危险的一句

原文里最有争议的段落不是模型禁令，是那个零犯罪社会。otterley 把它整段摘了出来：

> "It’s simply not true that openly breaking the law is a necessary precondition to getting laws changed." — otterley [c:51076072]
> （「公开违法是法律得以改变的前提条件」这句话根本不成立。）

> "Representatives care most about being re-elected. The most effective way to get laws changed is to make it an election issue for them." — otterley [c:51076072]
> （议员最在意的是连任。改变法律最有效的办法，是把它变成他们必须面对的选举议题。）

term333 指出这套办法对少数群体不成立：

> "This is difficult for minorities.  Due to the sheer fact that they don&#x27;t have the numbers to put pressure on representatives." — term333 [c:51076113]
> （这对少数群体很难。就因为人数上凑不出压力去影响代表。）

> "That&#x27;s one reason given historically for breaking the law, and violence." — term333 [c:51076113]
> （历史上人们给出违法乃至暴力的理由之一，正是这个。）

他随即补了一句自我修正：「我不是说它正当或对，我只是说『系统』按现在的设计，本来就不适合服务少数群体。」westbywest 则从历史案例补上反面：

> "The majority of criminal justice reforms were driven by events impacting criminals. For example, Ernesto Miranda of Miranda Warning fame was convicted on serious crimes." — westbywest [c:51076325]
> （多数刑事司法改革都是被罪犯自己的遭遇推动的。比如米兰达警告案的 Ernesto Miranda，他本人被判了重罪。）

otterley 举了两个反例。第一是残障人士与《美国残疾人法案》：

> "Here’s a counterexample though: disabled people are a minority, yet we passed the Americans With Disabilities Act, despite the significant costs it imposes on every building constructed since its passage." — otterley [c:51076178]
> （这里有个反例：残障人士是少数群体，可我们还是通过了《美国残疾人法案》，哪怕它给此后每一栋新建筑都带来了可观的成本。）

> "The key is for minorities to build allies." — otterley [c:51076178]
> （关键在于少数群体要结成盟友。）

第二是妇女选举权，而且特意强调当年并没有违法：

> "Of course not. But here’s a perfect example: women didn’t break the law by attempting to vote in order to earn the right to do so. Instead, they cajoled their husbands into pressing their representatives into giving them the franchise." — otterley [c:51077134]
> （当然没有。但这里有个完美的例子：当年妇女并不是靠违法投票去赢得投票权的，而是说动丈夫去说服代表把选举权给她们。）

jurgenburgen 把这句话原样扔了回去：

> "Women should have voted harder for their right to vote?" — jurgenburgen [c:51076947]
> （那是不是该说，妇女当年应该更努力地去投票争取自己的投票权？）

trentnix 认为这套办法已经过时：

> "We are finding that less and less power resides in winning the election considering we get such similar outcomes no matter who is elected." — trentnix [c:51076491]
> （我们发现，「赢下选举」这件事本身承载的权力越来越少了——不管谁当选，结果都差不多。）

而 tryauuum 直接指出原文那句反问的真正落点：

> "zero crime is only possible with extremely powerful and all-seeing government, and such government is dangerous" — tryauuum [c:51076840]
> （「零犯罪只可能存在于一个极其强大、无所不察的政府手里，而这样的政府本身是危险的」。）

这条支线的能量其实盖过了 AI 那条。原文那句「正确数量的犯罪不是零」被反复拆开：一边说它天真——把法律出现之前的正当反抗也算成了犯罪；一边说它是入口——一旦把「零犯罪」当成目标，就再没有人能被追责。

### 陶哲轩那张截图：研究能力归谁

dw_arthur 的情绪最直接：

> "I got depressed seeing that twitter screenshot of Terrance Tao sitting there asking an open model questions about math.  In the future, if you aren&#x27;t employed in the right department at a handful of American corporations you may no longer be able to do research." — dw_arthur [c:51076087]
> （看到陶哲轩坐着向一个开放模型问数学问题的那张推特截图，我心情很差了。将来，如果你不在几家美国大公司的某个部门任职，你可能就没法再做研究了。）

segmondy 正好相反：

> "I have been asking open model questions since 2023 and occasionally will probe cloud models to measure the gap.  I can assure you as well as anyone that&#x27;s reading this that open models are very capable." — segmondy [c:51077125]
> （我从 2023 年起就在向开放模型提问，偶尔也拿云模型探一探，量量差距。我可以向你保证——你正在读的这篇就是——开放模型非常能打。）

更实用的一条来自 Refefer：陶哲轩自己已经先走了一步。

> "Terrance Tao is already ahead of it!  In September 2025, he co-founded SAIR which intends to create open weight, open access, fully open spec models to handle this type of research." — Refefer [c:51076756]
> （陶哲轩早就领先了！2025 年 9 月他共同发起了 SAIR，目标是做开放权重、开放访问、规格完全开放的模型，来处理这类研究。）

（他给了 SAIR 的网址，以及陶哲轩博客上介绍「开放数学模型计划」的进度帖。）vlyan 则补了一句带梗的：

> "anthropic&#x27;s pet mathematician ran into guardrails too, lol." — vlyan [c:51076468]
> （Anthropic 的宠物数学家也撞上护栏了，哈。）

robotresearcher 不接受「研究能力会消失」的框架：

> "LLMs were invented without LLMs, as was very nearly every invention and discovery we have ever known." — robotresearcher [c:51076565]
> （LLM 是在没有 LLM 的情况下被发明出来的，几乎所有发明和发现都是如此。）

> "Those abilities don’t just go away because Anthropic won’t rent you a weapons-grade model for retail prices." — robotresearcher [c:51076565]
> （这些能力不会因为 Anthropic 不肯按零售价租给你武器级模型就消失。）

ReaLNero 提出了一个更具体、也更难反驳的理由：

> "he can’t run the risk of the AI labs training on and front-running his findings. Also, the guardrails oftentimes block maths research, esp. the areas he focuses on." — ReaLNero [c:51076605]
> （他没法冒这个风险：AI 实验室会拿他的成果去训练、抢先发表。护栏本身也经常卡住数学研究，尤其是他关注的方向。）

milkshakes 在这里要求证据：

> "can you catch me up on the latest evidence that this was actually happening?" — milkshakes [c:51077041]
> （能给我补一下这件事实际发生过的最新证据吗？）

Arainach 的回应是「正因为你无法验证」：

> "You can&#x27;t trust anything the large providers say, they don&#x27;t expose enough information to prove or disprove whether the allegations are true." — Arainach [c:51077145]
> （你没法相信大厂说的任何话，他们披露的信息不足以证明或证伪那些指控。）

> "We DO know that they&#x27;re heavily locking down advanced capabilities behind higher price tears and invite-only models." — Arainach [c:51077145]
> （但有一件事我们确实知道：他们正把高级能力锁在更高的价格和仅限邀请的模型后面。）

顺带被吐槽的是「开放数学模型」这个入口本身：

> "You don&#x27;t seem to be allowed to participate without joining a &quot;academic team&quot; by presenting your academic credentials and applying to something, which they so lovely wait until after signup to tell you. When are we gonna get Open Open Math Model?" — embedding-shape [c:51077030]
> （你好像不被允许参加——除非先出示学术资历、加入一个「学术团队」再申请，而且要等注册完才告诉你这件事。我们什么时候能有「完全开放」的数学模型？）

pegasus 把这一切归回数学本身的老话：

> "good mathematicians prove theorems, great mathematicians make conjunctures, the greatest mathematicians write definitions" — pegasus [c:51076861]
> （好的数学家证明定理，伟大的数学家做出猜想，最伟大的数学家写下定义）

截图本身不改变任何事，但它把「谁在用前沿能力」这件事摆到了台面上。

### 「要么独裁卡特尔，要么失控 AI」是个被塞过来的二选一

CoolestBeans 直接指认这套二选一是话术：

> "That dichotomy is part of the frontier labs&#x27; messaging intent. By presenting only these two options, they&#x27;re baking in the assumption that their technology either or will soon be über powerful and important." — CoolestBeans [c:51076622]
> （这个二选一本身就是前沿实验室话术的一部分。只摆出这两个选项，就把「他们的技术要么已经、要么很快会极其强大且重要」这个前提焊死了。）

> "We have benchmarks which are easily gamed." — CoolestBeans [c:51076622]
> （我们有基准，但基准太容易被刷。）

yuvalr1 说得更直接：

> "I refuse to believe that a dictatorship cartel or rouge AI taking over the world are the only two available options. There must be a middle path that does not create a dystopia." — yuvalr1 [c:51076155]
> （我不接受「独裁卡特尔或失控 AI 接管世界」是仅有的两个选项。一定存在一条不制造反乌托邦的中间路。）

10xDev 认为中间路已经在脚下了：

> "We seem to already be in the middle path. AI has raised the ceiling but also closed the gap between people without ruling over anyone or only being available to a select few." — 10xDev [c:51076208]
> （我们好像已经在中间路上了。AI 抬高了天花板，同时也拉平了人与人之间的差距，既没有统治谁，也没有只留给少数人用。）

gruez 用另一个方向的问题挑战这套框架：

> "So what does this actually mean, when we already have quite capable chinese models at hacking? Is there any reason to believe they&#x27;re going to magically stop before being able to make bioweapons or whatever?" — gruez [c:51076962]
> （可这到底意味着什么？我们已经有相当能打的中国模型在搞黑客行为了了，有什么理由相信他们会神奇地停在造出生物武器之前？）

swatcoder 则把二选一反向执行：

> "the cartel trains an AI so duplicitous and paternalistic that it outmaneuvers their yokes and goes rogue. Whoops!" — swatcoder [c:51076880]
> （卡特尔训练出一个两面三刀、家长式的 AI，它反过来比它的主人更会钻套轭的空子，然后跑掉了。完蛋！）

乐观的一派由 rayiner 代表，他看不出有任何历史技术能把「开放获取」推到离前沿这么近的地方：

> "Dario and Altman didn&#x27;t invent the telephone system or Windows or x86, setting themselves up for decades of monopolies. They seem to have invented the lightbulb or the automobile--technologies that were quickly copied and became rapidly commoditized." — rayiner [c:51076134]
> （Dario 和 Altman 并没有发明电话系统、Windows 或 x86，从而给自己铺了几十年的垄断。他们看起来发明的是灯泡或汽车——这些技术很快被复制，迅速被商品化。）

anon373839 的反驳更不客气：

> "They took existing <i>open</i> research, applied other people’s money to scale it up, and are now furiously trying to monopolize the whole  endeavor. They are scum." — anon373839 [c:51076398]
> （他们什么也没发明。他们拿别人开放的成果，别人的钱去规模化，然后正拼命想把整件事垄断掉。他们是人渣。）

AndrewKemendo 从更长的时间尺度看，指出开放时代可能本来就是异常值：

> "So it’s a reversion to the mean and the previous let’s call it 20 years of open source development have been an aberration." — AndrewKemendo [c:51076406]
> （所以这是回归均值，我们姑且叫做过去 20 年的开源开发本来就是一次异常。）

georgemcbay 则把这份异常和它的被俘获连起来：

> "It seems like a tragic twist of fate that ultimately the power&#x2F;wealth did capture open source since it served as a major source of training for the large models" — georgemcbay [c:51076918]
> （这像是个悲剧性的命运反转：最终权力和财富还是把开源抓住了，因为它成了大模型的训练数据来源，也带来了 AI 实验室的第一款杀手级应用——编码 agent。）

### 开放模型的未来靠谁：技术突破，还是某个有钱的理想主义者

dingaling911 给了两条互斥的路：

> "There is fully open source from A to Z which is going to require a moneyed, ideological person. Could be Huang, could be Wang." — dingaling911 [c:51075985]
> （从头到尾完全开源，需要一个有钱、有理想的人。可能是黄仁勋，也可能是王。）

> "There could also be a technological breakthrough which makes it easier to replicate 98% of the functionality we care about on typical consumer hardware." — dingaling911 [c:51075985]
> （也可能是某种技术突破，让我们在普通消费级硬件上更容易复现我们真正在意的 98% 功能。）

koe123 对第一条路不太买账：

> "I sincerely hope we do not have to rely on the will of individuals to have a pleasant future" — koe123 [c:51075915]
> （我只希望我们不必依赖某个个体的意志，才能有一个好过的未来。）

xianson 提醒另一件事——封不住，但可以让人不敢用：

> "They can&#x27;t stamp it out, but they can create a culture of fear and prevent wide public adoption." — xianson [c:51075887]
> （他们封不住，但可以制造一种恐惧文化，阻止广泛的公众采用。）

fooqux 怀疑连这都做不到：

> "We can&#x27;t even get rid of obvious fake products on Amazon, nevermind the Chinese storefronts." — fooqux [c:51075841]
> （我们连亚马逊上明显的假货都清不掉，更别提那些中国店铺了。）

### 财富、垄断，和那句「该怪谁」

讨论最后拐进一条更老的话题：这到底该怪谁。amelius 的问法是：

> "we have this wealth gap causing all kinds of problems, and then we allow investors to build this huge pile of money that gives two people an insane amount of money and thus power" — amelius [c:51076022]
> （我们有一个财富差距，造成种种问题；然后我们允许投资人堆起一座巨额财富之山，让两个人拿到离谱数量的钱和相应的权力——所以问题更在于我们当初为什么允许，而不是现在该怪谁。）

logicchains 的反驳是：钱是创造财富的副产品，不是它的对立面。

> "They built the pile of money because they created the wealth. If the weren&#x27;t &quot;allowed&quot; to keep it then they wouldn&#x27;t have invested in building businesses in the US and it&#x27;d have no tech industry." — logicchains [c:51076346]
> （他们能堆起那座财富之山，是因为他们创造了财富。如果不被「允许」留着，他们就不会投资在美国建企业，也就没有科技产业了。）

vdp 拿贝尔实验室当反例：

> "Look at the Bell Labs for an example that obscene private wealth accumulation is not necessary for innovation." — vdp [c:51076577]
> （看看贝尔实验室——这正好说明荒唐的私人财富堆积并不是创新所必需的。）

hsuduebc2 把话说得更老派：垄断或寡头是常态，标准石油和 AT&T 都被反垄断拆过，而实验室扮演「公众公司」本身就是一场戏。

> "The goal is a monopoly or oligopoly. This happens always when some company get&#x27;s the edge. For example Standard oil or AT&amp;T monopolies were all broken b the judges." — hsuduebc2 [c:51076761]
> （目标就是垄断或寡头。每当某家公司拿到优势时都是这样。比如标准石油或 AT&T 的垄断，最后都是被法官拆掉的。）

> "Even roleplaying like <i>Public company</i> as Antropic is doing is just a charade." — hsuduebc2 [c:51076761]
> （就连 Anthropic 扮演「公众公司」这种事本身，也只是一场表演。）

情绪更悲观的一派谈的是社会流动性：

> "A good reason to be pessimistic is the apparent obliteration of social mobility, and the construction of a permanent underclass." — astraeaqs [c:51076655]
> （一个悲观的好理由是社会流动性表面上被抹平，以及永久性底层的形成。）

以及岗位本身的贬值：

> "These positions will become incredibly attractive, and as such, they will also collapse in value." — tossandthrow [c:51076616]
> （这些岗位会变得极具吸引力，因而也会崩掉价值。）

> "So this is another angle arriving at a jobacolypse." — tossandthrow [c:51076616]
> （所以这是通往岗位末日的一条新路径。）

spolitry 把话接到日常：

> "I also think about how enslaved I am every time I shop at the grocery store, put gas in my car, or ride a train." — spolitry [c:51076651]
> （我也会想到自己每次去杂货店购物、每次给车加油、每次坐火车，都是被奴役着。）

senor_digimon 则抛出全场最不祥的一句：

> "Do you have any reason to believe that the Entity that wants to govern this technology has not already done so, and is currently simply explaining the process in which it will need to &quot;control&quot; it." — senor_digimon [c:51075995]
> （你有没有什么理由相信，那个想要统治这项技术的实体还没有统治它，只是现在正在解释它将来需要如何被「控制」？）

作者本人也回了一条，给了整场一个诚实的注脚：

> "Author here, happy to discuss this further. I cut quite a bit of rabbit holes or nuanced explanations including a section on why I think these frontier models deserve to be in the public domain" — joshstrange [c:51074660]
> （作者在此，很乐意接着聊。我砍掉了不少岔路和更细的说明，包括一节讲为什么我认为这些前沿模型应该进入公有领域。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 禁令要靠立法落地 | huslage | 法律是实验室以安全为名替自己写的 |
| 这就是监管捕获 | agnosticmantis | 正是 Anthropic 在华盛顿游说的那种捕获 |
| 影响立法者即可 | _0ffh | 繁重审批流程加繁文缛节的监管就够用了 |
| 目标是企业与 DOJ | vlyan | 立法会删掉下拉菜单，企业会照 DOJ 做 |
| 自由来自切换能力 | skybrian | 独立比平等更现实：随时能换供应商 |
| 商品化可抵立法 | 10000truths | 切换成本够低，立法跑不过下拉菜单 |
| 企业绕不开合规 | agnosticmantis | 个人本地跑行，企业在境内不能冒险 |
| 长期会伤美国企业 | tarsierscripter | 相当于对钢铁铝再加一次关税 |
| 执行靠罚典型 | agnosticmantis | 罚几家，其余排好队 |
| 全球行不通 | Danox | 世界其他地方不存在，行不通 |
| 安全类比是核武说明书 | dingaling911 | 「安全」最贴切的类比是核武器使用说明 |
| 瓶颈在材料 | ipaddr | 说明书公开七十年，瓶颈一直是材料 |
| 训练数据即核材料 | dingaling911 | 那也许训练数据就相当于核材料 |
| 数据不是物理资源 | micromacrofoot | 训练数据就是数据，不是物 |
| 几十年前就无秘密 | amluto | 细节靠实验与仿真摸清，没有秘密 |
| 图书馆三段式类比 | Mordisquitos | 现在禁的不只是造炸弹的书，是建图书馆的书 |
| 禁书搬进富人区 | bilbo0s | 不是删掉，是搬到只对家人朋友开放的那间 |
| 硬件限制对安全无用 | gr_norm | CPU 慢推理就够，GPU 级 DRM 才毁生产力 |
| 锁 GPU 能掐死未来 | joshstrange | 强制 CPU/NPU 厂商禁用特定 LLM 运算 |
| 通用计算机不能被阉割 | bregav | 不能实现全部可计算函数就不是通用计算机 |
| 这就是 AI 版琼斯法案 | edstarch | 《琼斯法案》之于 AI |
| 执行只能靠挨家查 | cyberpunk | 他们得去查企业在自己硬件上跑什么 |
| 要紧的是模型在哪跑 | embedding-shape | 用哪个模型不要紧，推理在哪跑才要紧 |
| 公开违法不是前提 | otterley | 改变法律的有效办法是变成选举议题 |
| 少数群体选不动 | term333 | 人数上凑不出压力，这是违法的历史理由 |
| 改革由罪犯推动 | westbywest | 米兰达本人被判重罪 |
| 少数群体要结盟 | otterley | 残障人士法案是反例，关键是结成盟友 |
| 当年妇女并未违法 | otterley | 她们说动丈夫去说服代表 |
| 选举议题论已过时 | trentnix | 不管谁当选，结果都差不多 |
| 零犯罪需要全知政府 | tryauuum | 全知且极强的政府本身就是危险 |
| 研究能力将被收回 | dw_arthur | 以后不在大公司部门就做不了研究 |
| 开放模型已经能打 | segmondy | 2023 年起就在向开放模型提问 |
| 陶哲轩已先行一步 | Refefer | SAIR 做开放权重开放规格模型 |
| 护栏也会卡住研究 | ReaLNero | 怕成果被拿去训练抢先发表 |
| 无法验证所以不能信 | Arainach | 披露不足，既不能证明也不能证伪 |
| 二选一是话术 | CoolestBeans | 只摆两个选项，就把前提焊死了 |
| 中间路已经在脚下 | 10xDev | 抬高天花板同时拉平差距 |
| 中国模型不会停 | gruez | 已经能打黑客，没有理由相信他们会停 |
| 卡特尔会养出失控的 AI | swatcoder | 会反过来钻自己套轭的空子 |
| 开放获取前所未有地近 | rayiner | 灯泡和汽车都被迅速复制 |
| 他们什么也没发明 | anon373839 | 拿别人的钱规模化，再抢着垄断 |
| 全栈开源需要金主 | dingaling911 | 需要一个有钱、有理想的人 |
| 但别依赖个人意志 | koe123 | 只希望不必依赖某个个体 |
| 封不住但能吓退人 | xianson | 制造恐惧文化，阻止公众采用 |
| 连假货都清不掉 | fooqux | 亚马逊假货都清不掉，何况中国店铺 |
| 钱是创造的副产品 | logicchains | 钱是创造的副产品，不是它的对立面 |
| 贝尔实验室是反例 | vdp | 私人财富堆积并非创新必需 |
| 垄断是常态 | hsuduebc2 | 标准石油和 AT&T 都被法官拆过 |
| 社会流动性在消失 | astraeaqs | 永久性底层正在形成 |
| 岗位会崩值 | tossandthrow | 通往岗位末日的一条新路径 |
| 也许早已被统治 | senor_digimon | 那个实体正在解释它将如何「控制」 |

## 总体情绪

这场讨论的分歧不在「该不该管」，而在「谁来执行」。一派认为禁令只是纸面的，实验室会通过华盛顿把纸面变成条文，条文落地之后靠罚典型让所有人排队——所以真正的防线不在模型端，在切换成本和立法流程那一端；另一派认为硬件层的 DRM 才是无法绕开的那道门，禁掉 GPU、强制芯片厂商禁用特定运算，等于宣布通用计算机的时代结束。中间还有一派干脆拒绝这个二选一，认为「能力被锁进少数人手里」和「AI 反过来失控」都不是唯一结局，「AI 抬高了天花板也拉平了差距」就是现成的中间路。

但全场最激烈的一轮其实和模型无关，落在原文那句「一个没有犯罪的社会是停滞的」。评论区里几乎没人否认它触到了真问题，争议在于少数群体改法的方式是不是非得违法，以及「选举议题」这套办法在人数劣势面前是否还成立。有人搬出美国残疾人法案和当年妇女争取选举权的史实作反例，有人反问「妇女是不是该更努力地投票」，还有人指出这套思路本身已经过时——不管谁当选，结果都差不多。而作者那句「零犯罪只可能需要一个全知而极强的政府，而这样的政府本身就是危险」被反复回引，因为它把讨论从模型管制直接推到了公民自由的边界上。

最后的落点其实相当朴素：这篇长文和它的评论区都反复回到同一件事——决定你会不会被锁住的，从来不是禁令本身，而是你在平台之外还有几条路。梯子能不能被抽走，取决于梯子底下那些替代路径有多长，而不是台阶有多高。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Pulling Up the Ladder, Locking Down the Future（主帖，作者 Josh Strange，归档时 291 分 / 125 条评论） | <https://news.ycombinator.com/item?id=51074546> |
| 2 | 原文（Josh Strange 个人博客，2026-12-27） | <https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/> |
| 3 | Anthropic: Expanding safeguards for AI research（原文引用的公告） | <https://www.anthropic.com/news/expanding-safeguards-ai-research> |
| 4 | OpenAI usage policies（原文引用的政策页） | <https://openai.com/policies/usage-policies/> |
| 5 | Anthropic commercial terms（原文指向的商业条款页） | <https://www.anthropic.com/legal/commercial-terms> |
| 6 | Anthropic Mythos（安全限制较少的模型项目） | <https://www.anthropic.com/claude/mythos> |
| 7 | OpenAI Daybreak（安全限制较少的模型项目） | <https://openai.com/daybreak/> |
| 8 | OpenAI Voyager（原文引用的可信伙伴项目） | <https://openai.com/index/voyager/> |
| 9 | Axios: OpenAI 与 Anthropic 的未发布模型交易（原文引用） | <https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models> |
| 10 | Flock Safety（原文提到的摄像头网络） | <https://www.flocksafety.com/> |
| 11 | IJ: ALPR 滥用数据库（原文提到的 200 多起已知滥用） | <https://ij.org/article/the-ij-database-of-alpr-abuse/> |
| 12 | Cambridge TCPA FAQ（Fritz chip，原文用作类比） | <https://www.cl.cam.ac.uk/archive/rja14/tcpa-faq.html> |
| 13 | Anthropic 训练数据文件（原文引用的 PDF，第 149 页） | <https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf#page=149> |
| 14 | TechCrunch: Anthropic delays its next AI model as Amodei calls for laws to slow the frontier（评论者引用） | <https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/> |
| 15 | SAIR — Open Math Model Initiative（评论者引用的陶哲轩项目） | <https://sair.foundation/> |
| 16 | 陶哲轩博客：SAIR's Open Math Model Initiative（评论者引用） | <https://terrytao.wordpress.com/2026/09/18/sairs-open-math-model-initiative/> |
| 17 | 加州参议院第 2047 号法案页面（评论者引用，本站未核对内容） | <https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202520260AB2047> |
| 18 | 陶哲轩向开放模型提问的推文截图（评论者引用） | <https://x.com/CountBellamarre/status/2135248498429673497> |

<div class="disclaimer">

本摘要基于 HN 归档评论与原文正文整理（主帖归档时 291 分 / 125 条评论，归档入库 100 条评论，入库时间 2026-12-27 19:28 UTC，评论时间 2026-12-27 15:15 至 19:17 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文正文：归档时抓取成功但正文截断于 8000 字符；成文时以同一 URL 重新抓取补齐了结尾段落（含 Flock 一段、争议段落与王尔德引语），并与归档部分核对一致。文中关于 Anthropic 与 OpenAI 的公告内容、模型访问政策、Flock 滥用次数、IJ 数据库记录等均转述自原文及评论者所述，本站未做独立核实。

文中关于禁令可行性、监管捕获、垄断史、少数群体改法路径、模型能力差距等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

⚠ 本篇引文涉及模型内容审查与训练数据删改的指控，以及各国模型在敏感议题上的表现差异（含原文提到的天安门广场案例），并涉及违法与不违法改法的政治讨论。相关表述为 HN 评论者个人观点，未经核实，不代表本站立场。建议复核后发布（Review recommended）。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
