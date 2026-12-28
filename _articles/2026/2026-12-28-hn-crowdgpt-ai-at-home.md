---
layout: post
title: >-
  CrowdGPT：把 1B 模型拆到各家显卡上训——601 分的「全民 AI」提案，评论区先算了一笔电费
date: 2026-12-28
hn_id: 50705136
categories: [articles]
excerpt: >-
  一个宣称 $0、无数据中心、100% 开源的协作训练项目拿到 601 分。评论区争论的不是模型架构，
  而是电费、显存、交叉验证的冗余和投毒成本：作者说在家训 1B transformer，反对者说连续大内存才是门槛。
tagline: >-
  想法先上线，数字等加载。首页的计数器是破折号，评论区的电费单已经算起来了。
---

> 来源：HN 讨论主帖 [CrowdGPT – A Collaboratively Trained AI](https://news.ycombinator.com/item?id=50705136)（归档时 601 分 / 237 条评论，2026-11-30 19:48 UTC 上线），原文是 crowdgpt.net 首页，作者 HN 用户 Vxtzq（GitHub 同名）。
>
> 归档快照：主帖与评论于 2026-12-28 05:45 UTC 抓取入库，入库 106 条评论（主帖记录原始 237 条），评论时间落在 2026-11-30 20:17 至 2026-12-13 09:18 UTC。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，未跨段落，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

CrowdGPT 首页的第一句话就把口号拉满：要做世界第一个 $0、无数据中心（datacenterless）、100% 开源的 AI，办法是「在你的电脑上运行这个应用，模型就会变得更好」。页面把项目拆成几块讲：一张「电脑都在哪里」的世界地图，用绿色标出此刻有人正在训练的国家；一段「什么是 CrowdGPT」的解释，说它就是一个语言模型，别人在数据中心训，它用大家家里已有的电脑训，代码、模型和训练文本全部公开。

客户端方面，官网说应用支持 Windows、macOS 和 Linux，还能看到自己的电脑正在算哪部分、大概要多久、模型在猜什么；另有终端版本，可以跑在服务器上，随时可停。页面还用一个小演示解释「模型怎么写字」：反复猜下一个词，让访客自己挑词，页面展示的模型猜测和百分比标注为「2026 年 12 月 25 日保存」；配文很直白——「它还在学习。句子大多通顺，事实常常不对。」关于进度，页面写「Loss 衡量模型猜得有多偏，越低越好。之前是 9.13，现在是 –」，以及计划这一版训练 5000 亿 token，「截至今天完成了 – 十亿」。

抓取时官网 HTML 里的实时数字全是破折号，要靠前端脚本填充：地图上的国家数、已完成 token 数、Epoch、活跃 GPU、已处理 token、Held-out loss 都没有静态数值。归档正文 2281 字符，足够看清产品叙事，但没有任何可核验的训练进度。HN 上线后作者 Vxtzq 在评论区补充了关键规格：现在训的是一个 1B 参数的 transformer，只做预训练（pretraining），接受 2 倍冗余来防恶意客户端；微调和 RL 留给 Crowd-v2，浏览器内训练的轻量版本也在计划里，还半开玩笑说要是被 OpenAI 起诉就改名叫 AI@Home。

## 讨论焦点

### 「更环保」三个字先被围攻

首页把「More ecological」「用已经开着的消费级 GPU 训练」「不需要新建数据中心和额外硬件制造」当作卖点，评论区第一条高赞反对就冲这块来：

> "That&#x27;s such BS. Not only does power scale with what&#x27;s actually done, concentrating the training to dedicated devices saves power compared to distributing it." — viraptor [c:50706151]
> （这纯属扯淡。功耗取决于实际做了多少计算，把训练集中到专用设备上比分散训练省电。）

pama 建议作者直接删掉环保段，免得连累项目本身：

> "Please remove that part to increase credibility." — pama [c:50707156]
> （把那一段删掉，可信度还能高点。）

> "The levels of optimization for data-center level hardware are impossible to achieve at home and same training effort will require hundreds of times more resource (energy&#x2F;CO2&#x2F;silicon) at home than in a center." — pama [c:50707156]
> （数据中心级硬件的优化水平在家里不可能达到，同样的训练量在家里要多花几百倍的资源（能源／CO2／硅）。）

作者 Vxtzq 的回应是换一条账：就算电不干净，少造新 GPU 也是环保。

> "You&#x27;re right, and even if the power-source is bad, it remains more ecological (somewhat), because CrowdGPT does not require a huge ammount of new GPUs to be produced, leading to the extractions of rare-earth elements." — Vxtzq [c:50706351]
> （你说得对。就算电源不干净，它多少还是更环保，因为 CrowdGPT 不需要造一大堆新 GPU，也就少了稀土开采。）

lukeify 把电的来源摆在功耗效率之前：

> "That is going to be a rounding error compared to which source of energy is used for training." — lukeify [c:50706304]
> （比起训练用的是哪种电，这点差异只是个舍入误差。）

另一派则从硬指标上判死刑——内存容量，而不是总显存：

> "It also doesn&#x27;t make any sense, because the limiting factor for training models is the amount of memory you have, and having a bunch of people train the same tiny model with tiny GPUs isn&#x27;t the same as having a cluster with 2TB of memory." — MisterMunchkin [c:50706683]
> （而且根本讲不通，训练模型的瓶颈是内存容量；一群人拿小 GPU 训同一个小模型，跟拥有一台 2TB 内存的集群不是一回事。）

> "This is useless. In order to train these models, you need to have contiguous very large memory that is not replaceable by lots of very little memory." — dyauspitr [c:50706992]
> （这没用。训练这类模型需要连续的超大内存，一大堆很小的内存替代不了。）

为家用场景辩护的人给出的理由更生活化：热量别浪费，电网压力也不同。

> "Using a little bit of energy in a lot of places has a very different impact than using a lot of energy in one place." — swatcoder [c:50706735]
> （在很多地方各用一点电，和在同一个地方集中用大量电，影响完全不同。）

> "Most GPUs at home don&#x27;t use drinking water for cooling though. It&#x27;s not only for energy." — wolvoleo [c:50707148]
> （而且家里大多数 GPU 不用饮用水冷却。环保不只是能源问题。）

> "I also did folding at home for a long while. I needed the heat, they needed protein folding, my PC was idling anyway." — ehnto [c:50709289]
> （我也跑过很久 Folding@home。我需要热量，他们需要蛋白质折叠，我的 PC 反正闲着。）

### 投毒、交叉验证与租显卡的人

viraptor 的第二发质疑落在安全模型上：项目只说防服务器收到坏输入，没说防客户端交上来的批次被替换。

> "Also, they don&#x27;t address poisoning nodes." — viraptor [c:50706151]
> （而且他们没讲节点投毒。）

numeri 翻出文档里的「power-solo」条款和交叉验证规则，质疑信任成本：

> "Seems like I could poison the project by winning your trust and being consistent?" — numeri [c:50707036]
> （看起来我只要赢得你们的信任、一直表现一致，就能毒化这个项目？）

> "I could also just buy 24 GPUs sets of identical hardware and wait until I can detect that they&#x27;re all in a pool together." — numeri [c:50707036]
> （我还可以直接买 24 套同型号硬件，等到能探测出它们进了同一个池子。）

viraptor 把攻击成本再往下压：

> "That means I could inject an invalid batch from a pool of rented GPUs for fairly cheap. I don&#x27;t need to continue running it. And if there&#x27;s a chance of ROI larger than a few hundred $, that&#x27;s a simple choice for a bad person." — viraptor [c:50707920]
> （这意味着我花很便宜的钱租一批 GPU，就能注入一个无效批次。我不用一直跑下去。只要潜在回报超过几百美元，对坏人来说就是个简单选择。）

作者的回答带着玩笑，也顺手承认了门槛：

> "Ok, then you will have to use VPNs and spend 20000$ in GPUs to ruin a 0$ community project :D" — Vxtzq [c:50707128]
> （好吧，那你得用 VPN，还得花两万美元的 GPU 来毁掉一个零成本社区项目 :D）

而交叉验证本身又被算进了能耗账：

> "Also if you cross check x2, then you&#x27;re doing more than x2 energy use per batch compared to a centralised solution." — viraptor [c:50707920]
> （而且如果做两倍交叉验证，每个批次用的电就是集中式方案的两倍多。）

### 「1B 参数」：是起点，还是天花板

fhn 的质疑很直接：目标只是个 1B 模型，为什么非要分布式？

> "You&#x27;re goal is a 1B model, you can&#x27;t do that on a home machine?" — fhn [c:50706926]
> （你的目标是个 1B 模型，这在家里机器上做不了？）

作者的定位倒是很诚实：

> "Don&#x27;t worry... We&#x27;re not close at all of reaching that level of intelligence with CrowdGPT, we&#x27;re training a 1B parameters transformer." — Vxtzq [c:50706363]
> （别担心……CrowdGPT 离那种智能程度还差得远，我们训练的只是个 1B 参数的 transformer。）

> "Right now we&#x27;re experimenting with almost toy-level architecture to see if it actually learns." — Vxtzq [c:50706400]
> （现在我们还在拿接近玩具级的架构做实验，看它到底学不学得会。）

刚装上客户端的 Otterly99 一边夸一边提规格：

> "Having tried several &quot;mini&quot; models, there seems to be a huge step between the 9B and the below 9B models (althought the v3 of LFM by Liquid AI is getting quite good)." — Otterly99 [c:50726278]
> （试过好几个「mini」模型，9B 和 9B 以下之间好像有个巨大的台阶——虽然 Liquid AI 的 LFM v3 已经相当不错了。）

> "It might be worth pushing for a slightly bigger model, or try a looped transformer once the project grows!" — Otterly99 [c:50726278]
> （等项目长大一点，或许值得推个稍大的模型，或者试试 looped transformer！）

> "I just installed it by the way, I think it&#x27;s an amazing idea." — Otterly99 [c:50726278]
> （顺便说我刚装上，我觉得这是个很棒的点子。）

也有人用历史下注支持它：latentsea 提醒，连 Geoffrey Hinton 都没料到进展这么快。

> "Geoffrey Hinton wasn&#x27;t worried either. He never thought things would progress as fast as they have." — latentsea [c:50710532]
> （Geoffrey Hinton 当初也不担心。他也没想到会进展得这么快。）

> "You can tailor the model architecture to be a better match for this kind of distribution." — jacquesm [c:50713788]
> （可以调整模型架构，让它更适合这种分布式训练。）

### 「AI at home」：命名梗、社区热情与 Folding@Home 回忆

讨论里最轻松的一支是名字和梗。有人提醒 OpenAI 会怎么想：

> "Too bad the name Open AI is already taken haha" — ingen0s [c:50706522]
> （可惜 Open AI 这名字已经被占了哈哈）

作者接梗：

> "Yeah  i might rebrand it into AI@Home if openAI sues the project" — Vxtzq [c:50706589]
> （是啊，要是 OpenAI 告这个项目，我可能就改名叫 AI@Home。）

> "like &quot;mom, can we have AI?&quot;... &quot;no, we have AI at home&quot;" — imafish [c:50707442]
> （就像「妈，我们能要 AI 吗？」……「不行，我们家里就有 AI」。）

> "My first thought was &quot;Twitch plays LLM&quot;." — cestith [c:50707674]
> （我第一反应是「Twitch 玩 LLM」。）

也有人认真解释自己为什么加入：

> "I recently joined because I think it&#x27;s important that such learned experience and power exist in the community. We don&#x27;t want the corporate world only directing the AI around us." — karoltheguy [c:50706560]
> （我最近刚加入，因为我觉得这种经验和能力属于社区很重要。我们不想让企业世界单独决定我们身边的 AI。）

> "I like this idea a lot, I don&#x27;t see why a wikipedia like UX for agent training couldn&#x27;t work." — mysterEFrank [c:50706236]
> （我很喜欢这个想法，看不出为什么不能用类似 Wikipedia 的界面来训练 agent。）

开源动机也被重新算成节能理由：

> "I think open-sourcing and crowd-sourcing is more energy-favorable in aggregate because it suffocates the profit motive for competition in the first place." — NoidFonsense [c:50706793]
> （我认为从总量看，开源加众包更省能源，因为它从一开始就掐掉了竞争带来的逐利动机。）

> "I would look to collaborate with some non-profit that it&#x27;s doing a lot of TRULY open source model development, like AllenAI." — disperso [c:50712660]
> （我会考虑去跟做真正开源模型开发的非营利组织合作，比如 AllenAI。）

项目被反复类比成上一代分布式计算：distributed.net、SETI@home、Folding@home。

> "I don&#x27;t disagree with you on the physics of the efficiency, but this project is broadly similar to the historical distributed.net project." — walrus01 [c:50707311]
> （效率的物理层面我不反对，但这个项目大体上像当年的 distributed.net。）

> "There is the issue of putting hours on your expensive components, before GPUs were so expensive it wasn&#x27;t so much of a risk but now I would genuinely be set back by a GPU failure." — ehnto [c:50709289]
> （还有让昂贵硬件跑时长的问题：以前 GPU 没这么贵，风险不大，现在要是烧了张卡我真的会肉疼。）

> "The good old seti@home times. I miss the screensaver!" — SeriousM [c:50709316]
> （怀念 SETI@home 的好日子。我想念那个屏保！）

> "Folding@home has made multiple useful discoveries, but sure, go off" — desterothx [c:50713352]
> （Folding@home 做出过多项有用发现，不过你继续喷吧。）

对满屏泼冷水，Aachen 的总结带点无奈：

> "This is why we can&#x27;t have nice things. Make an improvement, people will try to shoot it down and, if that fails, say it&#x27;s not <i>enough</i> of an improvement to be worth doing, so we just keep everything as it was" — Aachen [c:50716067]
> （这就是我们过不上好日子的原因。有人做了改进，大家先想办法打掉；打不掉，就说这点改进<i>不够</i>，不值得做，于是我们保持原样。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 分摊训练不如集中供电高效 | viraptor | 功耗随实际计算量走，专用设备集中训练比分散省电 |
| 环保段该删掉 | pama | 家里达不到数据中心级优化，同样训练量多花几百倍资源 |
| 少造新 GPU 也算环保 | Vxtzq | 不要求生产大量新 GPU，就少了稀土开采 |
| 关键看电从哪来 | lukeify | 跟用电来源相比，效率差异只是舍入误差 |
| 瓶颈是连续大内存 | MisterMunchkin | 一群小 GPU 训同一个小模型，不等同于 2TB 集群 |
| 这在物理上没用 | dyauspitr | 训练要连续超大内存，很多小块内存替代不了 |
| 家用余热和电网压力另算 | swatcoder | 大量地方各用一点电，与集中用大量电影响不同 |
| 家用 GPU 不用饮用水冷却 | wolvoleo | 环保不只是能源问题 |
| 冬天训练等于顺便取暖 | ehnto | 需要热量、项目需要算力，PC 反正闲着 |
| 节点投毒没解答 | viraptor | 只防坏输入，没防别人替换训练批次 |
| 信任可以被刷出来 | numeri | 表现一致赢信任即可投毒，或自购同型号卡 |
| 租卡成本很低 | viraptor | 租一批 GPU 就能注入坏批次，CAPEX 只要几百美元回报 |
| 作者：门槛没这么低 | Vxtzq | 得用 VPN 还得花两万美元 GPU 才毁得掉零成本项目 |
| 交叉验证翻倍能耗 | viraptor | 两倍冗余就是每批次两倍多的电 |
| 1B 模型在家也能训 | fhn | 目标是 1B，为什么非分布式不可 |
| 现在是玩具级实验 | Vxtzq | 没有危险智能，只是 1B transformer，还在看它学不学得会 |
| 9B 以下有台阶 | Otterly99 | mini 模型里 9B 和 9B 以下差距很大，但项目很棒 |
| 进展总超预期 | latentsea | Hinton 也没想到会这么快 |
| 名字梗：AI@Home | ingen0s / Vxtzq | Open AI 已被占；被起诉就改名 AI@Home |
| 想要社区掌握 AI | karoltheguy | 不想让企业世界单独决定身边的 AI |
| 开源掐掉逐利动机 | NoidFonsense | 贡献主线化不重复造轮子，总量更省能源 |
| 建议找 AllenAI 合作 | disperso | 非营利做真正开源模型开发更合适 |
| 像上一代分布式计算 | walrus01 | 类似 distributed.net；SETI/Folding@home 回忆被翻出 |
| 别对改进只会泼冷水 | Aachen | 先打掉，再说不值得做，于是什么都不变 |

## 总体情绪

601 分和 237 条原始评论说明，「把 AI 留在社区手里」这个愿望确实击中了很多人：有人刚装上客户端就称赞点子，有人把它类比 Linux、Wikipedia、SETI@home 和 Folding@home，也有人认真讨论怎么跟 AllenAI 这类非营利合作、怎么用类似 Wikipedia 的界面收集反馈。对这些支持者来说，项目哪怕现在只有 1B 参数、架构接近玩具，也比完全交给企业方向更值得试一次。

但这场讨论最响的声音不是技术，而是账本。反对者没否认「想法有趣」，他们计算的是另一套数字：家用 GPU 的单位能耗、2 倍交叉验证的冗余、连续大内存与显存容量的差别、租几张显卡就能投毒的防御成本。作者一边承认「离那种智能还差得远」「还在看它学不学得会」，一边把「更环保」改写成「不需要造新 GPU」；页面上的实时计数器则要等前端脚本加载，抓取下来的静态 HTML 里，Epoch、活跃 GPU、已完成 token 和 loss 全是破折号。

于是这场讨论留下了一个还很空的进度条：600 多分证明了注意力已经到位，1B 目标、双倍冗余和一条「在家训」的环保叙事也都摆上了桌；至于电费、显存和时间到底能不能把模型推过「它确实学会了」那条线，官网那一排破折号还没有给出答案。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | CrowdGPT – A Collaboratively Trained AI（主帖，归档时 601 分 / 237 条评论） | <https://news.ycombinator.com/item?id=50705136> |
| 2 | 原文：CrowdGPT 官网 | <https://www.crowdgpt.net/> |
| 3 | CrowdGPT GitHub 仓库（原文安装区链接） | <https://github.com/Vxtzq/CrowdGPT> |
| 4 | CrowdGPT Discord（原文安装区链接） | <https://discord.gg/2Shwqj3Xpx> |
| 5 | 作者 GitHub（评论者 krzysiek 贴出） | <https://github.com/Vxtzq> |

<div class="disclaimer">

本摘要基于 HN 归档评论与原文首页整理（主帖归档时 601 分 / 237 条评论，归档入库 106 条评论，入库时间 2026-12-28 05:45 UTC，评论时间 2026-11-30 20:17 至 2026-12-13 09:18 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，未跨段落，首尾空白已去除，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文首页抓取时由 `scripts/hn-fetch.rb --fetch-article-url` 获取静态 HTML 转 Markdown（2281 字符）；页面上的实时计数、地图与模型演示依赖前端脚本，静态抓取时显示为破折号，本文未对其做独立核实。文中「1B 参数 transformer」「只做预训练」「2 倍冗余」等规格引自作者 Vxtzq 在 HN 评论区的回复；项目是否真的能在家用 GPU 上完成训练、其环保与安全主张是否成立，本站未做独立核实。

文中所有引文均为归档评论原文，未作改写。文中关于能耗、投毒、分布式训练可行性的判断，均为 HN 评论者本人观点，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：deepseek/deepseek-flash</em>
</div>
