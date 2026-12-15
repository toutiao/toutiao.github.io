---
layout: post
title: >-
  DeepSeek V4.1 Flash 1214：2206 分讨论里最热的三件事，都不是模型本身
date: 2026-12-15
hn_id: 50889013
categories: [articles]
excerpt: >-
  官方说英伟达和昇腾 950DT 联合训练，评论区立刻追问华为卡占几成；RL 蒸不出来，
  单价便宜也不等于每个任务便宜，510 GB 权重还要塞进消费级机器——一场比发布本身更热闹的算账。
tagline: >-
  鹈鹕骑车冲上榜首时，510 GB 权重正躺在别人家的内存条上。
---

> 来源：HN 热门榜（`/best`）。主帖 [DeepSeek-v4.1-Flash-1214](https://news.ycombinator.com/item?id=50889013)（2206 分，926 条评论），指向 DeepSeek 官方更新日志 [DeepSeek-V4.1-Flash-1214 更新](https://api-docs.deepseek.com/zh-cn/updates/)（2026-12-14）。本篇为集群模式，关联两帖：[DeepSeek v4.1 Flash 1214 after an hour of use](https://news.ycombinator.com/item?id=50890044)（176 分，69 条评论）与 [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://news.ycombinator.com/item?id=50751970)（404 分，106 条评论）。
>
> 归档快照 2026-12-15 11:52 UTC：主帖入库 100 条评论（主帖原始评论数 926 条，最新快照 931 条），两帖分别入库 69 条与 105 条。主帖原文正文未入库——归档抓取的可打印字符门槛没过（页面压缩比过高），本文的发布事实改由 DeepSeek 官方更新日志页面核取；两帖原文正文均抓取成功（8000 字符上限截断）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> ⚠ Review recommended：本文含中美芯片管制相关讨论（昇腾与英伟达的训练配比、矿卡改固件、国会宣传预算等），相关引文均为 HN 评论者原话，属个人观点，未经证实，不代表本站立场。

## 原文概要

2026 年 12 月 14 日，DeepSeek 更新日志挂出新版本 DeepSeek-V4.1-Flash-1214。网页端、APP 与 API 同步切成新模型，调用方式与价格不变——仍然用 `deepseek-flash` 这个模型名访问最新版本。官方给出的对比是：Terminal Bench 4.1 得 61.1，Terminal Bench Science 0.1 得 46.5，SWE-sweep 13.1，OSWorld V2.1 得 83.3（带星号那项跑在 82 题的官方无网子集上），THU-ResearchMath 得 65.7（清华的 65 道研究级数学题私有测试集）。其中 coding agent 的分数是用 Claude Code 框架测的。

官方对「为什么更快」的解释只有一句：在总输出长度与前代 1017 相近的情况下，新模型靠并行工具调用大幅减少了等待工具返回的次数和时间，端到端耗时因此明显缩短。同一份更新还把自动电脑操作（CUA）摆上台面——给足权限和指令，模型可以在后台操作电脑、读屏、连续执行一串操作；官方点名可在 DeepSeek Harness、Codex、Claude Code、OpenCode 里调用，适配 DSH CUA、Trycua、Codex CUA 等后端组合。另外提到它从零搭完整项目的能力在涨（3D 建模、视频动态场景重建），以及模型自我训练所需的算子编写、基础设施与框架设计能力。

模型本身的参数来自 OpenRouter 的模型页：稀疏 MoE，DeepSeek 第一个 CED（Causal Encoder-Decoder）架构，552B 骨干、输入激活 8B、输出激活 16B 的非对称切分，图像理解原生混在预训练里而非事后追加，压缩 KV cache 把缓存内存压到上一代 Flash 的约四分之一。发布几小时后，有用户在 OpenRouter 的 Apps 面板上读出「已经服务了超过 4000 亿 token」。

关联帖一是发布后一小时写下的实测：核心感受是并行工具调用与长程任务的改善，还贴了一张与 Claude Opus 5.5 的对比表——Terminal-Bench 4.1 是 61.1 对 66.4，SWE-sweep 13.1 对 10.1，OSWorld 2.1 是 83.3 对 87.2，THU-ResearchMath 是 65.7 对 81.3。也就是说，Opus 只在 SWE-sweep 上被反超，数学和终端任务还差着距离。作者自己在同一帖里补了一刀：这是 DeepSeek 自报的数据、用 Claude Code 框架测的，而且「绝对没有人用 DeepSeek 跑 Claude Code」。

另一份独立跑分画的是另一张脸：DeepSeek V4.1 Flash 1214 拿 127.5/135，耗时 43 分 16 秒、312 次工具调用；同榜的 1017 是 123.5/135、18 分 42 秒、220 次工具调用；排第一的是 Gemini 4 Neon，133.0/135。分数涨了 4 分，墙钟时间翻倍多，工具调用多了四成。

关联帖二跟发布本身无关，是十一天前的一篇工程实录：Axel Labs 用单张 24GB RTX 4090 加一颗 AMD EPYC 9534，跑起了未经删减的 748B DeepSeek-V4.1-Flash——官方发布体积 510.3 GB，常驻内存占用 468.1 GiB。他们录下来的是一只背着 4090 的鹈鹕骑自行车的动画 SVG：6862 个输出 token、91.61 秒，解码 78.76 tok/s，首 token 等了 4.50 秒；另一次 127,993 token 的日志检索测试，首 token 用了 196.9 秒；换成 18 个短请求，平均只有 42.81 tok/s。而评论区认定，DeepSeek 这次官方配图里那只骑车的鹈鹕，正是这个梗的出处。

## 讨论焦点

### 一、昇腾 950DT 到底参与了多大比例的训练

官方更新日志里最扎眼的一句不是分数，是「通过英伟达 GPU 和昇腾 950DT 联合训练」。有人立刻追问：训练里到底有多少跑在华为的卡上？

> "I wonder how much of the training was on the Huawei&#x27;s GPU" — BiraIgnacio [c:50890139]
> （译文）我想知道这次训练里有多少是跑在华为 GPU 上的。

> "This isn&#x27;t how it works.<br>DeepSeek uses Huawei&#x27;s Flex:AI middleware, which is responsible for virtualizing hardware AI resources, making them unified and transparent to the model and allocating them as necessary for optimal performance." — skrellm [c:50890522]
> （译文）事情不是这么运作的。DeepSeek 用的是华为的 Flex:AI 中间件，它负责把硬件 AI 资源虚拟化，对模型统一透明，并按需分配以获得最佳性能。

> "The ratio between Huawei GPUs and NVIDIA GPUs used by DeepSeek is certainly not determined by design, but by how many GPUs of each kind they were able to purchase.<br>They certainly buy as many GPUs as they can, regardless of their provenience.<br>For the future, they hope to use only Huawei GPUs, as soon as Huawei will produce enough of them for the new datacenter that DeepSeek is building in Inner Mongolia" — adrian_b [c:50894258]
> （译文）DeepSeek 训练里华为卡与英伟达卡的比例肯定不是设计出来的，而是取决于他们各自能买到多少卡。他们显然不管来源，能买多少买多少。往后他们希望只用华为卡——等华为产能上来，够填上 DeepSeek 在内蒙古正在建的那个数据中心。

于是这条线被引到了采购上：矿场退役的卡、改固件的显存。

> "There were masses of CMP 170HX&#x27;s offered online (from former bit coin mining farms) through Ali and other vendors. Overnight they disappeared because it turned out these were far more powerful than they seemed to be" — jacquesm [c:50901081]
> （译文）此前大量 CMP 170HX（来自倒闭的比特币矿场）通过阿里等渠道在售，一夜之间全部消失，因为人们发现它们的实际能力比看上去强得多。

> "Yes, they had many times more memory on the board than exposed by the firmware, so hacking the firmware provides access to the whole memory, making them suitable for AI training and inference." — adrian_b [c:50902700]
> （译文）是的，这些卡板载的内存远多于固件暴露出来的，改固件就能访问全部内存，因此适合拿来做 AI 训练和推理。

结论直接跳到了地缘政治：

> "Huawei has been more truthful than any American company. The only reason why it is not trustworthy is the $500 million that the US congress allocated to do propaganda against Huawei and China." — zrn900 [c:50899144]
> （译文）华为比任何一家美国公司都诚实。它之所以不可信，唯一的原因是美国国会批了 5 亿美元去做针对华为和中国的宣传战。

### 二、RL 蒸不出来，这次的提升从哪来

第二个问题更尖：分数涨了，方法是什么？会不会是蒸馏来的？

> "Does it include some new sources of distillation?" — dude250711 [c:50889140]
> （译文）这次的蒸馏数据源有新增吗？

> "You can&#x27;t distill RL, which provides most gains. Well, OPL is technically distillation but you need to control bigger model for it" — GuuD [c:50889563]
> （译文）你没法蒸馏 RL，而增益大部分来自 RL。严格说 OPL 也算蒸馏，但你得有一个更大的模型来控制它。

> "Probably just post training with good usage data from their massive userbase of highly skilled people who are not trying to one shot vibeslop games with it." — Alwayshasbeeb [c:50892405]
> （译文）大概就是拿他们那个庞大用户群里高手的真实使用数据做后训练——那些人不是拿它一把梭去玩 vibe slop 的。

> "As long as they don&#x27;t also distill the nerfing Anthropic puts in its models, I really hope they get to keep distilling." — pmdr [c:50889476]
> （译文）只要蒸馏的不是 Anthropic 往模型里加的那些削弱性限制，我就希望他们能一直蒸下去。

> "Based and free (as in freedom) pilled" — nozzlegear [c:50891262]
> （译文）有根据、而且是自由（freedom 的那个 free）——我信了。

### 三、便宜不等于省钱：单价、缓存与订阅怎么换算

第三块是账单。发布当天就有人发现自己其实在为一堆不同的「便宜」付钱。

> "For completing a small, compartmentalized task from scratch, start to finish? Sure. Maybe. For making changes to an existing project, reading in a ton of context, and iterating back and forth with a human developer over many turns? Absolutely not. No comparison. DeepSeek is just <i>too</i> cheap, especially for cached reads. Those will kill you on a large context over many turns with any frontier model." — bscphil [c:50894590]
> （译文）从零起手做一个小的、封闭的任务，一次做完？当然，也许可以。但要在一个已有项目里改东西、读进大量上下文、再跟人类开发者来回迭代很多轮？完全不行，没有可比性。DeepSeek 只是太便宜了，尤其是缓存读取那部分——在长上下文、多轮任务上，任何前沿模型都会因此被拖垮。

> "It&#x27;s very exciting to have API pricing that is cheaper and equivalent to some of the cheap frontier models, but for many of us we&#x27;re comparing deepseek per-task API pricing to frontier subscription per-task monthly pricing." — qwerpy [c:50895240]
> （译文）API 价格比某些便宜的前沿模型更便宜、效果又相当，这确实让人兴奋；但对很多人来说，我们拿 DeepSeek 的单任务 API 价格去比的，是前沿订阅摊到每个任务上的月费价格。

> "If you actually care about cost, why would you use OpenRouter? The direct DeepSeek API is both cheaper and faster, and you can get a sub (opencode go or others) that effectively cuts the cost by another 50%" — aleqs [c:50891827]
> （译文）如果你真的在乎成本，为什么要用 OpenRouter？直接调 DeepSeek API 又便宜又快，再配一个订阅（比如 opencode go 之类），成本还能再砍掉一半。

> "OpenRouter is like the least cost effective option there is, which starts to matter a lot when you get past non-trivial usage." — aleqs [c:50894744]
> （译文）OpenRouter 其实是成本效率最低的选项，一旦用量超过不痛不痒的规模，这就开始很要命。

> "Opencode Go is 10x the API rates at $10 a month (I don&#x27;t claim to understand their business model)." — bscphil [c:50896350]
> （译文）OpenCode Go 每月 10 美元，是 API 价格的 10 倍（我不声称理解他们的商业模式）。

也有用户不认这个账本，只认一种体验：

> "Deepseek Flash has a indescribable &quot;tenacity&quot; that will grind relentlessly until solving whatever task it&#x27;s given" — qlte [c:50895141]
> （译文）DeepSeek Flash 有一种难以形容的「韧性」，会一直磨下去，直到解决交给它的任何任务。

### 四、510 GB 塞进消费级机器：显存、内存和「到底谁在跑」

评论区最热闹的技术线，是把 510 GB 这个数字拆开。

> "Easily. All it requires is like 650GB of GPU ram." — Gasp0de [c:50889717]
> （译文）轻松。需要的大概就是 650GB 显存。

> "The unquantized version of 1214 is 510 GB on Huggingface and that includes the engram tables, which if I read the file list correctly are 204 GB of that.  It definitely doesn&#x27;t need 650 GB VRAM." — entrope [c:50890047]
> （译文）1214 的未量化版本在 HuggingFace 上是 510 GB，其中包含 engram 表——如果我读文件列表没读错的话，那部分占 204 GB。它肯定不需要 650 GB 显存。

> "No, it&#x27;s 552B weights so at their quantization it&#x27;s more like 320GB RAM, perhaps 350GB.<br>For example 2 Gorgon Halo 192GB machines or 3 Strix Halo 128GB (likely the cheapest option) or 3 Nvidia DGX Spark 128GB." — Tepix [c:50890459]
> （译文）不是，权重是 552B，按他们的量化算大概要 320GB 内存，也许 350GB。比如 2 台 192GB 的 Gorgon Halo，或者 3 台 128GB 的 Strix Halo（大概是最便宜的方案），或者 3 台 128GB 的 Nvidia DGX Spark。

而关联帖二那套「一张 4090 跑 748B」的做法，被看得更透：

> "It&#x27;s basically not running on the 4090. Only 24GB &#x2F; 748GB (3% of experts) is, right? The EPYCs have memory bandwidth closer to video card bandwidth than normal PC bandwidth, like Apple Silicon does." — cjbprime [c:50755086] [thread 3]
> （译文）严格说它并不是跑在 4090 上的。真正待在 4090 里的只有 24GB / 748GB，也就是 3% 的专家吧？EPYC 的内存带宽更接近显卡，而不是普通 PC 的带宽，跟 Apple Silicon 差不多。

> "DS4.1F does not slow down very much as a function of its context depth because its context is so small: under 1 KB&#x2F;token, so under 1 GB for a full million-token context. The dense experts are almost 7 GB, and routed experts add another 3-4 GB during decode -- so a gigabyte of context adds about 10% of additional memory traffic." — entrope [c:50754151] [thread 3]
> （译文）DS4.1F 随上下文深度变慢得并不多，因为它的上下文本身就很小：每 token 不到 1 KB，满 100 万 token 的上下文也不到 1 GB。稠密专家约 7 GB，解码时路由专家再加 3-4 GB——所以每多 1 GB 上下文，大概只多 10% 的访存流量。

剩下的都是账单：一张消费级显卡背后是几万块钱的主机。

> "12-channel RAM CPU, so more like $26000 USD these days if we&#x27;re looking at market rates for something like 12 * 48GB DDR5 ECC Registered.<br>Considering the GPU, cost of the CPU, motherboard, one basic NVME SSD to hold the model, we&#x27;re looking at a minimum of $30,000 to $35,000 of hardware here at full market prices" — walrus01 [c:50752444] [thread 3]
> （译文）12 通道内存的 CPU，按现在 12 条 48GB DDR5 ECC RDIMM 的市价算，光内存就 26000 美元左右。再算上显卡、CPU、主板和一块装模型的普通 NVMe SSD，按市价这套硬件最少 3 万到 3.5 万美元。

> "Yes, one consumer GPU... and 20000€+ of RAM. Also a few thousand more for the Epyc board and CPU etc. and you are quickly at 25-30000€+. Thats the part no one wants to write in the headlines." — Azantys [c:50753170] [thread 3]
> （译文）是啊，一张消费级显卡……外加两万欧以上的内存。EPYC 主板和 CPU 还要几千欧，很快就是 2.5 万到 3 万欧。这正是没人愿意写进标题里的部分。

> "the number is good theoretically. Practically it&#x27;s unusable imho." — blaaarg123 [c:50754341] [thread 3]
> （译文）这个数字理论上很漂亮，但实话说没法用。

> "A full 748B model running unmodified on a single 4090 is a genuinely impressive result" — antoinegirard [c:50754956] [thread 3]
> （译文）让完整的 748B 模型未经改动就跑在一张 4090 上，是实打实令人印象深刻的结果。

### 五、跑分一小时之后：vibes 之辩

关联帖一发布后，最先挨骂的不是模型，是发帖人。

> "The improvements in parallel tool calling are particularly noticeable. What&#x27;s interesting is that DeepSeek reports roughly the same total output token count as the previous model, but substantially less time spent waiting for failed tool calls. It just gets confused less. Period." — adamisnotroman [c:50890045] [thread 2]
> （译文）并行工具调用的提升尤其明显。有意思的是 DeepSeek 说总输出 token 数和上一版差不多，但等失败的工具调用返回的时间大幅减少了。它就是不容易懵。就这么简单。

> "You used it for one hour _total_ and you think it shines at long running tasks.." — lerouxb [c:50894273] [thread 2]
> （译文）你总共才用了一小时，就敢说它在长程任务上出彩？

> "Friends, there is no good quantitative benchmark <i>at all</i> for LLMs, so your gut feeling on this has near zero information content." — andrepd [c:50894270] [thread 2]
> （译文）朋友们，对 LLM 来说根本不存在好的量化基准，所以你的直觉在这件事上的信息量接近于零。

> "It&#x27;s always been vibes, all the way down." — oblio [c:50895135] [thread 2]
> （译文）一直靠感觉判断，从头到尾都是。

> "Weird, 1017 doesn&#x27;t seem to respond with mandarin characters when the prompt is in english very often. I checked 778 prompt &#x2F; responses pairs and found only two cases." — seizethecheese [c:50894288] [thread 2]
> （译文）奇怪，1017 在英文提示下并不经常冒出中文。我查了 778 组提示/回复，只有两例。

> "#7    DeepSeek V4.1 Flash (1214)   127.5 &#x2F; 135   43m 16s         312" — jklmnopqrstuvw [c:50895315] [thread 2]
> （译文）这份独立跑分里，DeepSeek V4.1 Flash（1214）拿 127.5/135，耗时 43 分 16 秒、312 次工具调用。

> "Claude Code assumes it has a model that supports cache breakpoints (basically segmented caching), while deepseek only functions as a prefix cache." — neuronexmachina [c:50897246] [thread 2]
> （译文）Claude Code 假定模型支持缓存断点（本质是分段缓存），而 DeepSeek 只能当作前缀缓存来用。

而跑分的另一端，价格战已经开始：

> "Crazy that within an hour of announcement someone is offering it at nearly a 1&#x2F;10 of the actual DS endpoint...(on input anyway)" — Havoc [c:50895169] [thread 2]
> （译文）离谱，发布才一个小时，就有人报出接近 DeepSeek 官方端点十分之一的价格（至少输入价是这样）。

### 六、AI 毁灭世界？一条老支线又开张

> "Someone destroy the world with LLM AI?<br>I really can&#x27;t see how this can happen.<br>Hack every agency and company? NSA can do it 10 years ago.<br>Build nuclear bomb? We have many of them already." — caidehen [c:50889491]
> （译文）用 LLM 人工智能毁灭世界？我真看不出这怎么可能。攻破所有机构和公司？NSA 十年前就能做到。造核弹？我们已经有很多了。

> "That&#x27;s a truly bizarre strawman. Who said humanoid?  A weaponized drone swarm is something an AI could use to cause chaos." — knodi123 [c:50891134]
> （译文）这真是个奇怪的稻草人。谁说是人形机器人了？武装无人机蜂群才是 AI 能用来制造混乱的东西。

> "How could anybody believe one, or a group of evil person with AI can destroy the world?" — caidehen [c:50892613]
> （译文）怎么会有人相信一个坏人、或者一帮坏人，带着 AI 就能毁灭世界？

> "Much more likely that humanity ends up in some form of enslavement. Meat bags are just too efficient to give up entirely, and having semi intelligent disposable meat bags to clean your solar panels and maintain your reactors is more rational than killing them and using precious rare earths to replace them." — jmvoodoo [c:50889481]
> （译文）更可能的是人类以某种形式被奴役。肉袋太划算了，舍不得彻底扔掉；留着半聪明的、一次性的肉袋去擦太阳能板、维护反应堆，比杀了他们再拿稀土去替代更划算。

> "A single individual can now create Bioweapons." — Tepix [c:50890417]
> （译文）现在一个人就能做出生物武器了。

> "On paper yes. On paper an individual could also design a nuclear bomb. But you can&#x27;t manufacturer them." — blaaarg123 [c:50890449]
> （译文）纸面上是的。纸面上一个人也能设计核弹，但你造不出来。

### 七、针对 Anthropic 的仇恨、鹈鹕梗，和「谁在发帖」

这场讨论的情绪底色，是一场针对 Anthropic 的、几乎不讲道理的快活。

> "Amazing! This is Dario&#x27;s nightmare coming to fruition." — abybaddi009 [c:50889145]
> （译文）太强了，这就是 Dario 的噩梦成真。

> "Man, how long can Anthropic sustain this level of (justified) hatred" — redanddead [c:50899578]
> （译文）天哪，Anthropic 还能撑多久这种（合情合理的）仇恨？

> "Until they&#x27;re gone." — jacquesm [c:50903636]
> （译文）直到他们消失为止。

> "Dario: Mr.President can we expedite TRACE ACT please<br>POTUS: it might cost you some more...." — throwaw12 [c:50889158]
> （译文）Dario：总统先生，能加快一下 TRACE 法案吗？总统：那你得多花点钱……

而那只鹈鹕成了本帖的表情包：官方配图里背着显卡骑车的鸟，被玩成了 pelicanmaxxed。另一条支线则开始怀疑榜首的情绪是被安排的：

> "did you just copy and paste this from reddit lmao" — xiangzhuo [c:50890614]
> （译文）你这是直接从 reddit 复制粘贴来的吧

> "Generous interpretation is that it&#x27;s the same person that copied their post from reddit, a not-so-generous one is that it&#x27;s planted HN-bait for positive sentiment at the top of this thread. Also interesting that it was posted the second the post went up." — jrflo [c:50890856]
> （译文）宽容一点的解释是：这就是同一个人，他把自己在 reddit 发的帖子搬了过来；不宽容一点的解释是：这是提前埋在 HN 里的水军帖，专给本帖顶端造正面舆论。还有意思的是，它是在主帖上线后第二秒就发出来的。

### 八、开放权重：给西方 AI 融资拧一把螺丝

最后一层，把这次发布放回地缘与资本的账本里。

> "make no mistake in understanding why they do these openweight releases though. It&#x27;s the only way they can throw a wrench into western AI tech financing." — blaaarg123 [c:50890276]
> （译文）但别搞错了，他们之所以做这些开放权重发布，是因为这是他们能给西方 AI 科技融资拧一把螺丝的唯一方式。

> "This is not wrong, but the current AI <i>financing</i> bubble is just that, a bubble, it&#x27;s crazy. The only way the valuation figures could be nominally matched by real sales figures would be colossal USD inflation." — nine_k [c:50890330]
> （译文）这说法没错，但当下 AI 的融资泡沫就是泡沫，疯得可以。那些估值数字要能被真实销售额「名义上」对上，只能靠极其离谱的美元通胀。

> "US AI companies are more &quot;crazed with greed and hype&quot; than evil imo. I was working in blockchain companies in the boom years and we had basically the same thing where we were building an NFT marketplace without thinking about if it was something useful" — ozgrakkurt [c:50889722]
> （译文）依我看，美国 AI 公司与其说邪恶，不如说「被贪婪和炒作冲昏了头」。我当年在区块链泡沫里干过差不多的事：根本没想这东西有没有用，就先把 NFT 市场建起来了。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 芯片比例看采购不看设计 | adrian_b | 华为卡与英伟达卡的比例由能买到多少卡决定，不是有意安排 |
| Flex:AI 抹平硬件差异 | skrellm | 资源被中间件虚拟化，模型看不见物理卡 |
| 矿卡改固件成 AI 库存 | jacquesm / adrian_b | CMP 170HX 改固件能访问全部显存，一夜从矿场货架消失 |
| 华为比美国公司诚实 | zrn900 | 不信任华为只因为国会批了 5 亿美元做宣传 |
| RL 蒸不出来 | GuuD | 增益大头在 RL，蒸馏只能拿到 OPL 那部分 |
| 提升来自真实使用数据 | Alwayshasbeeb | 高手用户群的使用数据做后训练，不是新的蒸馏源 |
| 只要不蒸 Anthropic 的削弱就行 | pmdr | 蒸馏可以继续 |
| 小模型便宜但任务不便宜 | bscphil | 缓存读取才是长上下文多轮里的账单所在 |
| 单价便宜不等于每任务便宜 | qwerpy | 对比的是 API 单任务价与订阅月费摊销 |
| OpenRouter 是最不划算选项 | aleqs | 直连 API 再配订阅，成本能再砍一半 |
| 便宜模型靠「韧性」取胜 | qlte | Flash 有种咬住问题不放的韧性 |
| 650GB 显存是虚数 | entrope | 510GB 权重里 204GB 是 engram 表 |
| 量化后约 320-350GB 内存 | Tepix | 三台 128GB 的 Strix Halo 就够 |
| 一张 4090 只装了 3% 专家 | cjbprime | 真正在跑的是 EPYC 的内存带宽 |
| 长上下文几乎不减速 | entrope | 每 token 不到 1KB 上下文，百万 token 也不到 1GB |
| 硬件成本 3 万到 3.5 万美元 | walrus01 | 光 12 条 48GB DDR5 ECC 就 2.6 万美元 |
| 标题不会写内存的价格 | Azantys | 「消费级显卡」后面是 2.5 万到 3 万欧 |
| 数字漂亮但没法用 | blaaarg123 | 理论数字与实用体验是两回事 |
| 一小时不足以谈长程任务 | lerouxb | 「总共才一小时」 |
| 直觉与跑分都不可靠 | andrepd / oblio | 没有好的量化基准，直觉信息量近乎为零 |
| 工具调用次数才是关键 | seizethecheese | 查了 778 组样本，说中文只有两例 |
| 前缀缓存 vs 缓存断点 | neuronexmachina | Claude Code 假定模型支持分段缓存，DeepSeek 不支持 |
| AI 毁灭不了世界 | caidehen | 人类连伊朗的电力结构都打不动 |
| 但无人机蜂群可以 | knodi123 | 稻草人错了，武装无人机才是 AI 能用的东西 |
| 更可能的结局是奴役 | jmvoodoo | 肉袋太划算，人类会被留着擦太阳能板 |
| 一人可造生物武器 | Tepix / blaaarg123 | 纸面可行，但核弹造不出来 |
| 开放权重是金融武器 | blaaarg123 | 唯一能给西方 AI 融资拧螺丝的方式 |
| AI 融资就是泡沫 | nine_k | 估值要对上销量只能靠美元通胀 |
| 美国 AI 公司贪婪胜过邪恶 | ozgrakkurt | 和当年 NFT 泡沫一个剧本 |
| 鹈鹕骑车 | est / nicce | pelicanmaxxed |
| 榜首可能是水军 | jrflo | 主帖上线第二秒就有人从 reddit 抄帖发言 |

## 总体情绪

这场讨论的主轴不是「1214 有多强」，而是「便宜的东西到底便宜在哪」。官方给出的是一份漂亮的基准表——Terminal Bench 4.1 61.1、SWE-sweep 13.1、THU-ResearchMath 65.7——机制解释是并行工具调用把等待时间砍掉。但评论区一开口，问的全是别的东西：训练卡从哪来、RL 怎么蒸、缓存读取怎么算账、650GB 显存是不是真要 650GB。一个刚发布的模型，开箱第一天就被拆成了采购、蒸馏、显存和订阅摊销四本账——这大概是开放权重时代特有的待遇：模型可以免费，审问不行。

情绪底色则是针对 Anthropic 的、几乎不讲道理的快活。Dario 的噩梦成真、TRACE 法案、总统先生、pelicanmaxxed，这些玩笑把一次本该严肃的技术更新变成了一场集体释放；连「鹈鹕骑自行车」都能被玩成梗，因为官方配图恰好就是那只背着 4090 的鸟。分歧也真实存在：一派认为一小时实测不足为凭，另一派认为「vibes 也算证据」；一派算的是每任务成本，一派算的是每 token 单价，谁也没说服谁。而当话题滑向 AI 毁灭世界，那条支线立刻跑偏成了「人类是被灭绝还是被奴役」的辩论。

模型每两周换一个版本号，而显存、账单和那些关于末日与自由的争论，都还在原地等人来算。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | DeepSeek-v4.1-Flash-1214（主帖，2206 分 / 926 条评论） | <https://news.ycombinator.com/item?id=50889013> |
| 2 | 原文：DeepSeek-V4.1-Flash-1214 更新 — DeepSeek 官方更新日志（2026-12-14） | <https://api-docs.deepseek.com/zh-cn/updates/> |
| 3 | 英文版更新日志（同页） | <https://api-docs.deepseek.com/updates/> |
| 4 | 关联讨论：DeepSeek v4.1 Flash 1214 after an hour of use（176 分 / 69 条评论） | <https://news.ycombinator.com/item?id=50890044> |
| 5 | 关联讨论：Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090（404 分 / 106 条评论） | <https://news.ycombinator.com/item?id=50751970> |
| 6 | 原文：Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090 — Axel Labs（2026-12-03） | <https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090> |
| 7 | 模型页：DeepSeek V4.1 Flash 1214 — OpenRouter | <https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214> |
| 8 | 权重：DeepSeek-V4.1-Flash-1214 — Hugging Face | <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214> |
| 9 | 华为 Flex:AI 中间件介绍（评论引用） | <https://www.huaweicentral.com/huawei-introduces-flexai-software-tech-to-enhance-ai-chips/> |
| 10 | DeepSeek Harness 官方页（评论引用） | <https://www.deepseek.com/en/harness/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 2206 分 / 926 条评论，归档快照 2026-12-15 11:52 UTC，入库 100 条评论；两帖分别为 176 分 / 69 条评论与 404 分 / 106 条评论，归档分别入库 69 条与 105 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖原文（DeepSeek 更新日志页面）未通过归档抓取的可打印字符门槛而未入库，本文涉及的发布事实与官方基准数字改由 DeepSeek 官方更新日志页面直接核取；关联帖原文正文均抓取成功，但受 8000 字符上限截断。文中 Terminal Bench 4.1 61.1、Terminal Bench Science 0.1 46.5、SWE-sweep 13.1、OSWorld V2.1 83.3、THU-ResearchMath 65.7 等数字出自 DeepSeek 官方自报（coding agent 分数以 Claude Code 为评测框架，OSWorld 该项为 82 题无网子集，THU-ResearchMath 为 65 题私有测试集）；与 Claude Opus 5.5 的对比表出自关联帖一作者 adamisnotroman 自测；127.5/135、43 分 16 秒、312 次工具调用等出自关联帖一评论者 jklmnopqrstuvw 的第三方跑分帖；「超过 4000 亿 token」出自关联帖一评论者对 OpenRouter Apps 面板的读数。以上均未经本站独立核实。

748B 总参数、552B 骨干、510.3 GB 发布体积、468.1 GiB 常驻内存、78.76 tok/s 解码速度、91.61 秒、196.9 秒首 token 等数字，分别出自 Axel Labs 文章与 OpenRouter 模型页，两种口径（748B 与 552B）互不一致，未经核实。官方仅说明「通过英伟达 GPU 和昇腾 950DT 联合训练」，训练卡比例、矿卡改固件、内蒙古数据中心等细节均为评论者推测，未经证实。

本文涉及中美半导体与算力管制相关讨论，包括昇腾与英伟达卡的训练配比、矿场显卡改固件后流入国内数据中心、以及评论者对美方对华宣传预算的指控。这类内容均为 HN 评论者的个人观点与推测，不构成事实认定，不应作为信息来源引用；官方口径仅为「英伟达 GPU 与昇腾 950DT 联合训练」一句。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「模型可以免费，审问不行」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
