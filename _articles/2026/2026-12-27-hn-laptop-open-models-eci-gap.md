---
layout: post
title: >-
  11 个月还是 18 个月：Epoch 的「笔记本级开源模型」曲线被评论区当场重算
date: 2026-12-27
hn_id: 51062875
categories: [articles]
excerpt: >-
  Epoch AI 说：能塞进 48GB MacBook Pro 的最强开源权重模型，平均要 11.2 个月才追上前沿能力。
  559 分、229 条评论的 HN 热帖里，评论区当场重算成 18¾ 个月，顺手质疑了 ECI 这把聚合尺子，
  再分成三派：已经能干活、其实还差得远、可靠性其实是 harness 的锅。
tagline: >-
  厂商说落后 11 个月，评论区自己算出 18 个月，还顺手把量尺子的那只手拆了。
---

> 来源：HN 讨论主帖 [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://news.ycombinator.com/item?id=51062875)（559 分 / 229 条评论，2026-12-26 16:19 UTC 上线），外链为 Epoch AI 的 data insight [Laptop-sized open models match frontier 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)。本篇为单帖模式，同窗口内无同主题的其它高分帖。
>
> 归档快照：主帖抓取于 2026-12-26 21:29 UTC（首次抓取 17:26 UTC），入库 118 条评论（主帖记录原始 229 条），评论时间落在 16:29 至 21:27 UTC。原文正文于 17:26 UTC 抓取成功，成文前已用同一脚本重新抓取核对，内容一致。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 26 日 16:19 UTC，Epoch AI 的一篇 data insight 在 HN 上线，标题直接把结论写在了标题栏里：前沿 AI 会以大约 11 个月的滞后，出现在笔记本大小的开源模型里。核心指标是 Epoch Capabilities Index（ECI）——从 2024 年 1 月算起，那些「能塞进 48GB MacBook Pro」的最强开源权重模型，平均需要 11.2 个月，才能把能力追平同时期的前沿模型。这篇文章里「小」有明确定义：参数量低于 400 亿。

Epoch 不满足于只画一条曲线。他们用 ECI 上分数最高的三款模型，在一台 48GB 的 MacBook Pro 上真跑了一遍 coding agent 任务，确认「能跑」不是纸面结论。原文的表述是：现在用户可以在本地跑 agent 完成编码任务和其他高级推理流程，其能力水平相当于一年前还只存在于云端大模型上的水平，而且全程不需要连接任何 API 供应商。

差距在不同维度上并不均匀。小开源模型在 agentic coding 和 STEM 推理上离前沿更近，在离线世界知识上离得更远。原文把这种推进归因于三件事：multi-token prediction（Meta 的 Muse Glimmer 走这条路）、weight compression（Google 的 Gemma 4 用 quantization-aware training），以及 memory-efficient architectures。

最后是一个外推：趋势若延续，大概在 2027 年年中，笔记本大小的开源模型会达到 Claude Fable 5 的能力水平，90% 置信区间落在 2027 年 5 月到 11 月之间。

## 讨论焦点

### 11.2 个月是怎么来的：评论区当场重算了算法

最先动手的不是夸的人，是算账的人。

> "Indeed; I don&#x27;t understand why they picked this methodology.<br>Averaging since January 2024 gives about a year worth of useful data. The current gap is 177.4 (GPT-Ada) versus 156.3 (Muse Glimmer 1.5), or 21.1 points. At a pace of 13.5 points&#x2F;year, it would take about 18¾ months to catch up rather than 11.2 months." — entrope [c:51064901]
> （说真的：我不明白他们为什么选这种测算方法。<br>从 2024 年 1 月开始平均，也就只有大约一年的可用数据。当前差距是 177.4（GPT-Ada）对 156.3（Muse Glimmer 1.5），也就是 21.1 分。按每年 13.5 分的速度，追平需要大约 18¾ 个月，而不是 11.2 个月。）

这条把「11.2 个月」的三个前提全摆开了：样本区间只有约一年、当前实际差距是 21.1 分、年化速度是 13.5 分。21.1 ÷ 13.5 约等于 1.56 年，也就是 18¾ 个月。差别出在问法上——11.2 个月是「过去两年多各项追赶记录的平均值」，而这位要问的是「按眼下这个差距、按眼下这个速度，还要多久」。两个问题的答案本来就不该相同，而标题只给了前者。

> "The graph shows that the time gap is increasing, however. At least as long as RAM configurations aren’t going up on laptops.<br>(It’s difficult to predict the future, of course. This is just a comment on what that graph is showing.)" — layer8 [c:51063037]
> （不过图上显示，时间差距是在拉大的——只要笔记本的内存配置不涨。<br>（当然，未来很难预测。这只是对图上内容的一点评论。））

这条提的是结构性的：能力差距未必缩小，但「能跑多大模型」的上限被内存卡死。48GB 是原文选定的分界线，笔记本内存不涨，这条曲线就不该被读成「开源会一直追上来」。

### ECI 这把尺子，评论区自己也不信

原文其实留了限定语，被人单独拎了出来。

> "“While ECI captures overall capability, individual benchmarks diverge sharply from this trend.”" — ryeguy_24 [c:51063328]
> （「ECI 捕捉的是整体能力，但单项基准与这个趋势的背离相当剧烈。」）

这句话在评论区被反复引用，因为它是 Epoch 自己说的：ECI 是聚合指标，落到具体某一项基准上，趋势可能完全相反。评论要抓的就是这条缝。

> "The chart here suggests that GPT-5 and Qwen 3.8 27b are roughly equivalent, and that sort of comparison is what backs up the assertion in the title. That&#x27;s just...not right. Qwen 3.8 27b isn&#x27;t bad, but it&#x27;s a long stretch from what GPT-5 gave us: smaller context window, more prone to context collapse, fiddly function calling, getting caught in loops, etc." — bastawhiz [c:51063265]
> （图上暗示 GPT-5 和 Qwen 3.8 27B 大致等价，而标题里那个论断正是靠这类比较撑起来的。这……不对。Qwen 3.8 27B 不差，但和 GPT-5 给我们的东西差得远：上下文窗口更小、更容易上下文崩溃、函数调用别扭、容易陷进循环。）

这条点出聚合分数最容易被忽略的地方：把多项基准压成一个数，压掉的恰恰是「长任务里会不会崩」这种体验层的东西。

更有杀伤力的是另一条——它直接去查了基准本身。

> "We matched 1,197 questions against official Bulgarian state examination papers and found 229 incorrect answer keys.<br>What surprised us most was the impact on BgGPT 4. In physics and chemistry, its score went from 132&#x2F;360 (36.7%) to 357&#x2F;360 (99.2%) simply by correcting the answer keys. Same model, same questions, same model outputs.<br>We also traced at least 440 incorrect answer keys into the Bulgarian portion of INCLUDE-2.0.<br>This raises another question about aggregate benchmarks. If several evaluation datasets inherit the same underlying errors, how much independent evidence are we actually aggregating?" — StudioPronta [c:51063825]
> （我们把 1,197 道题与保加利亚官方考试卷逐题比对，找到了 229 道答案标错的题。<br>最让人意外的是这对 BgGPT 4 的影响。物理和化学两科，它的分数从 132/360（36.7%）变成 357/360（99.2%），仅仅因为把答案键改对了。同样的模型，同样的题目，同样的模型输出。<br>我们还在 INCLUDE-2.0 的保加利亚语部分追出了至少 440 道答案标错的题。<br>这也引出关于聚合基准的另一个问题：如果好几个评测数据集继承了同一批底层错误，我们究竟聚合了多少相互独立的证据？）

「同样的模型、同样的题目、同样的输出，只改答案键，分数从 36.7% 跳到 99.2%」——这是整个帖子里最硬的一段事实：聚合指标里混进去的误差不会自己显示出来，只会让一个分数看起来更可信。

至于误差从哪来，还有一层社区视角。

> "These kinds of comparisons seem to be extremely common on the various Local-LLM subreddits. People want it to be true so they start exaggerating and claiming some smallish model is <i>great</i> rather than merely good." — frou_dh [c:51063810]
> （这类比较在各个 Local-LLM 论坛上似乎极其常见。大家希望它是真的，于是开始夸大，把某个不算小的模型说成 great，而不只是 good。）

### 本地模型到底能不能干活：亲测派

另一边不纠缠数字，直接报使用体感。

> "I have been very impressed by Glimmer 1.5, particularly with the amount of world knowledge encoded in the model. I had it analyze a low-detailed watercolor of Baltimore&#x27;s Washington Monument (which looks very similar to many other obelisks) and it successfully figured out where and what it was, after running through many possible candidates. No tools, all introspection." — tylermw [c:51063222]
> （我对 Glimmer 1.5 印象很深，尤其是模型里塞进去的世界知识量。我拿一幅细节很少的水彩画让它看巴尔的摩的华盛顿纪念碑（长得跟很多别的方尖塔很像），它过了一遍候选之后，成功说出了这是哪里、是什么。没用任何工具，纯靠内省。）

没调工具、只靠内省认出地点——这是「世界知识还在落后」这条结论的一次反证。

> "The past like 6 months have been absolutely insane for local AI. Qwen 3.6&#x2F;8 27b dense were insane for the size back in August&#x2F;Sept. This last month alone similar sized models have basically blown that out of the water, it&#x27;s honestly insane." — hasteg [c:51063236]
> （过去差不多 6 个月，本地 AI 简直疯了。Qwen 3.6/8 27B 稠密模型在八九月的时候对那个尺寸来说已经是疯了；光是上个月，同尺寸的模型基本就把这个成绩远远甩开了，说真的，挺疯的。）

> "I own a pretty powerful 128gb RAM M3 Max Macbook Pro, but running Mistral 5 Nano through omlx has been a real game changer. Definitely as powerful, or even more so than GPT-6 Luna. Here are some benchmarks on how the model runs on my machine [1]. I&#x27;m currently using it through Opencode." — mjorgers [c:51063761]
> （我有一台内存相当能打的 128GB M3 Max MacBook Pro，但用 omlx 跑 Mistral 5 Nano 真是改天换地。绝对够强，甚至比 GPT-6 Luna 还强。这是我机器上的跑分。我现在是拿它配 Opencode 用的。）

> "A more fun benchmark: I built 3 different mobile minigolf games with Opus 5.6, Glimmer 1.5, and Qwen4 35B. You can see a big difference between them but the Glimmer one was closer to Opus than I expected. And I didn&#x27;t have to guide it to fix bugs like I did with Qwen4." — ariwilson [c:51063389]
> （还有个更好玩的对比：我用 Opus 5.6、Glimmer 1.5、Qwen4 35B 各做了一款手机上的迷你高尔夫。差别一眼看得出来，但 Glimmer 那个比预期更接近 Opus。而且不像 Qwen4，我不用手把手引导它去修 bug。）

同一款游戏、同一段提示、三个模型——这是全场唯一一个「同题对照」的实测，比任何聚合分数都直观。

### 还在差着什么：分数之外的差距

反对派的说法集中在「实际用起来」，而不是分数。

> "Meh. While I am impressed with open weight models, having used several paid tier frontier models, they are still way behind. The benchmarks may score high for open weight models, but I believe the practical implementation and usage is not up to most tasks when compared to the paid closed weight frontier solutions available." — jas- [c:51063402]
> （嗯。开源权重模型我确实佩服，但用过了好几款付费档前沿模型之后，它们还是差得远。开源权重模型在基准上分数可能很高，但我认为跟那些能买到的闭源前沿方案相比，实际实现和实际使用在大多数任务上还是不够格。）

然后是一个直接冲着标题来的反驳。

> "Yes, but at q8 it&#x27;s no longer laptop-sized, which does undermine the headline somewhat." — regularfry [c:51065922]
> （是啊，但到了 q8 它就不再是笔记本级别了，这多少削弱了这个标题。）

这句话把「笔记本大小」这个前提拆成了两层：8 bit 量化能让模型稳定不循环，但按 regularfry 的说法，8 bit 的权重已经装不进 48GB 了。精度和尺寸在同一个位置互相挤。

> "Yes, I have to say the loops are brutal. Qwen seems to come with a big asterisk on reliability. However, I have not been able to use anything better than a 4 bit quant and that’s true for a lot of people commenting on it." — boutell [c:51065684]
> （是啊，我得说那些循环很折磨人。Qwen 似乎自带一个可靠性星号。不过我除了 4 bit 量化之外没法用更好的了，评论区里很多人也这样。）

> "It hallucinated a lot about the code it was working on and the work it had&#x2F;was doing. It felt like a year ago hallucination problems on agentic work.<br>I&#x27;d double check its work. I didn&#x27;t pay enough attention and I paid for it later." — verdverm [c:51065909]
> （它对自己正在改的代码、以及自己已经做过哪些工作，大量编造。那感觉像一年前 agentic 任务上的幻觉问题。<br>所以我得复核它的产出。我当时没盯紧，后来是付出了代价的。）

「一年前的幻觉问题」这句话是全帖的时间锚点：一年前它还犯这种错，现在它还在犯——那这 11 个月到底兑现了什么？

### 世界知识到底要不要

有一整条线在争论「离线世界知识」这项落后算不算真落后。

> "there&#x27;s a distinction between &quot;agentic&quot; performance (how to call tools and manage work), abstract measures of &quot;intelligence&quot;, factual knowledge, and actual capabilities (a combination of all of those)<br>local ai has caught up reliably (so far) on the first two but the third seems to ultimately be a factor of size and how low a perplexity you can achieve at a certain model size" — tensegrist [c:51063221]
> （这里有个区分：「agentic」表现（怎么调工具、怎么管理任务）、对「智力」的抽象度量、事实性知识，以及实际能力（前面几者的组合）。<br>到目前为止，本地 AI 在前两项上可靠地追上了，但第三项最终取决于规模，以及在某个模型尺寸下你能把困惑度压到多低。）

四分法是关键：能力不是一根轴。「本地模型追上了前沿」这句话只在 agentic 那一轴上成立。

> "Intelligence without facts is far less useful (so long as the facts are up to date). You need facts to reason about." — tehjoker [c:51064385]
> （没有事实的智力要没用得多（前提是那些事实是最新的）。你需要事实来推理。）

> "I’ve had the best luck sticking to reasoning and avoiding touching on world knowledge. It isn’t a tweaker digging a hole to find gold, it’s more of a stoned friend talking about their favorite podcast and filling in the filled in details." — bahmboo [c:51065095]
> （我运气最好的时候，是只搞推理、绕开世界知识。它不像一个挖洞找金子的淘金者，更像一个嗑嗨了的朋友在聊自己最喜欢的播客，顺手把细节编圆了。）

「嗑嗨了的朋友」这个比喻比任何百分比都说明问题：编造不是随机噪声，是有具体形状的——它会顺着你的话题补细节。

而反方干脆说：一年的差距对多数人无所谓。

> "The way I see most regular people use AI is as a sort of search engine replacement, to find out answers to simple questions, often even ones that could be guessed with a bit of (un)common sense.<br>Smaller models are usually good enough, so if you can set one up for friends or family it protects them from having all their queries harvested by Microsoft &amp; co. Being a year behind what frontier models can do makes no difference to many users in the majority of use cases." — trombuance [c:51064025]
> （在我看来，多数普通人用 AI 就是拿它当个搜索引擎的替代品，找些简单问题的答案——有些答案靠一点常识其实也能猜出来。<br>小模型通常够用了，所以你可以给朋友或家人装一个，让他们的问题不至于全被 Microsoft 之类 harvest 走。落后前沿一年，对大多数用户的大多数使用场景来说没差别。）

这条把「能力差距」换了一个单位：不换算成任务成功率，换算成「数据要不要出本机」。

### 「笔记本大小」这个前提：内存、量化与扩展卡

> "Aren&#x27;t laptops just a stand in for &quot;resource constrained hardware&quot;.   Presumably these models would run quite fast on a server with a more powerful GPU and more memory (but still far less than an AI data center), and that&#x27;s likely how most of them would be getting deployed." — danans [c:51063339]
> （笔记本不就是「受限硬件」的替身吗。这些模型放到一台 GPU 更强、内存更多的服务器上（但仍然远小于 AI 数据中心）应该跑得很快，而那多半才是它们真正的部署方式。）

如果部署形态是「便宜的小服务器」而不是笔记本，那「笔记本大小」就只是个方便叙事的单位。

硬件本身也在动。

> "And progress is already being made there given AMD acquired Taalas just last month for burning LLMs into custom silicon" — jordand [c:51063408]
> （而且这条路线已经在推进了——AMD 上个月刚收购了做「把 LLM 烧进定制芯片」的 Taalas。）

> "I&#x27;m no expert but probably the cheapest one that has a 5000-series Nvidia gpu with 16gb VRAM. But running LLM on the laptop you&#x27;re working on isn&#x27;t that pleasant in the long run due to heat and noise (and heat over time damaging the battery)" — steinvakt2 [c:51063668]
> （我不是专家，但大概是带 5000 系 Nvidia 显卡、16GB 显存的机器最便宜。不过在你自己办公的这台笔记本上跑 LLM，长时间并不舒服：发热、噪音（还有长期发热对电池的损耗）。）

最实际的反对意见其实不是「落后」，而是「不值」。

> "I keep psyching myself out of buying a local machine on the basis that it’s probably cheaper to rent one in a colo, and actually it’s probably cheaper to buy inference from a US provider who I trust with my data — you’d have to be very paranoid for Bedrock inference not to work for you." — petesergeant [c:51063417]
> （我一直在劝自己别买本地机器：租一台机房的可能更便宜；其实，直接向一家数据在我信任范围内的美国供应商买推理可能更便宜——除非你 paranoid 到连 Bedrock 的推理都用不了。）

### 20W 的人脑 vs 硅

这条线插进来只有几句，但很扎眼。

> "Human brain runs on 20W" — medlazik [c:51063394]
> （人脑跑在 20W 上。）

> "Yes, but very slowly, only trivially parallel, for very limited periods of time, and only under rigid environmental condiitons.<br>Silicon wins." — quesera [c:51063576]
> （是啊，但非常慢、几乎不能并行、只能维持很短的时间、而且环境条件相当苛刻。<br>硅赢。）

> "Find me an LLM that has end-to-end reaction latency of under 200ms to complex visual input, then maybe we can talk about the performance of silicon." — avianlyric [c:51063957]
> （那你找一个端到端反应延迟低于 200ms、输入还是复杂视觉的 LLM，我们再来谈硅的性能。）

这三句加起来说的是另一件 ECI 量不到的事：它衡量的是「在有答案的问题上答对多少」，而不是「在一个持续运转的身体里维持多少智能」。前者可以靠压缩和检索追平，后者连比较的口径都没有。

### 可靠性是模型的锅，还是 harness 的锅

最后一条线把话题从「模型多强」挪到了「怎么跑它」。

> "The right harness and connectors solves that IMO<br>or solves it enough<br>claude and openai’s harnesses were not what we’ve become accustomed to now. Codex didn’t exist 11 months ago. Claude code was pretty bad compared to 9 months ago" — yieldcrv [c:51065802]
> （依我看，合适的 harness 和连接器能解决那个问题。<br>或者至少能解决到够用的程度。<br>Claude 和 OpenAI 那些 harness，跟我们现在习惯的这套不是一回事。11 个月前 Codex 还不存在；Claude Code 跟 9 个月前比要差得多。）

> "At 8 bits I’ve yet to see it loop. Anything under that and it’s prone to loop." — plasticchris [c:51065885]
> （到 8 bit 我还没见过它循环。再往下就很容易循环了。）

> "I&#x27;ve used a lot of Qwen 3.8 27B at various quant sizes (EXL3 4bpw-6bpw) and have never ever suffered looping issues.<br>When I&#x27;ve suffered looping issues with other models in the past, it&#x27;s been caused by a bug in the inference stack. And when I see others complain about looping issues, it&#x27;s usually revealed to be caused by bad non-recommended sampler settings (e.g. greedy or near-greedy sampling)." — cuylerstuwe [c:51066525]
> （我在各种量化尺寸（EXL3 4bpw 到 6bpw）下用过很多 Qwen 3.8 27B，从来没遇到过循环问题。<br>我以前在其他模型上遇到循环，原因都是推理栈的 bug。而当我看到别人抱怨循环，通常最后发现是采样器设置不对（比如贪心采样或接近贪心采样）。）

这几条把「Qwen 会循环」这个指控拆成了几层：量化精度、采样器配置、harness 兜底。混在一起谈，就永远谈不清。

还有一句把账算到了别处。

> "i think we&#x27;re a long ways from that being economically viable in a laptop.  datacentre customers are going to be willing to pay <i>way</i> more for that than consumers are." — notatoad [c:51063702]
> （我觉得离「在笔记本上经济可行」还差得远。数据中心客户愿意为此付的钱，和消费者愿意付的完全不是一个量级。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 11.2 个月算错了 | entrope | 当前差 21.1 分、年化 13.5 分，追平要 18¾ 个月 |
| 差距在拉大 | layer8 | 只要笔记本内存不涨，这条曲线就不该当成好消息 |
| 聚合分数掩盖差异 | bastawhiz | 图上 GPT-5 ≈ Qwen 3.8 27B，体感上差得远 |
| 基准本身可能带错 | StudioPronta | 改掉 229 道答案键，分数从 36.7% 跳到 99.2% |
| 社区希望它是真的 | frou_dh | 小模型被吹成 great，而不只是 good |
| 本地模型已经能用 | tylermw | Glimmer 1.5 靠内省认出了巴尔的摩的华盛顿纪念碑 |
| 进步快得反常 | hasteg | 27B 稠密模型一个月就把上个月的成绩顶掉了 |
| 本机 128GB 就够 | mjorgers | Mistral 5 Nano 跑在 M3 Max 上，比 GPT-6 Luna 还强 |
| 同题对照 | ariwilson | 三个迷你高尔夫版本，Glimmer 的那个最接近 Opus |
| 差距仍在 | jas- | 分数高不等于实际能用，闭源前沿还领先很多 |
| 8-bit 就不算笔记本级 | regularfry | 量化越精越不循环，但 q8 已经装不进 48GB |
| loop 是真问题 | boutell | Qwen 自带可靠性星号，多数人只能跑 4 bit |
| 会编造自己干过什么 | verdverm | 它把自己做过的事也编了，代价是后来补的 |
| 世界知识要拆开看 | tensegrist | agentic 能力追上了，知识储备仍受规模限制 |
| 无事实即无推理 | tehjoker | 事实要推理，光有智力不够 |
| 检索可以替代记忆 | bahmboo | 别碰世界知识，它会像嗑嗨的朋友一样顺手补细节 |
| 落后一年无所谓 | trombuance | 多数人拿 AI 当搜索框，小模型够用，数据还能不出本机 |
| 笔记本只是受限硬件的替身 | danans | 同样的模型放到小服务器上跑得快得多 |
| 烧模型进扩展卡 | jordand | AMD 上月收购 Taalas，专用硅已经在路上 |
| 本机跑的代价 | steinvakt2 | 16GB 显存的 5000 系卡，噪音、发热、掉电池 |
| 信任比自建便宜 | petesergeant | 买信得过的供应商推理，比自己买机器省事 |
| 人脑 20W | medlazik | 一句话把能耗这条支线打开 |
| 脑子的后台开销 | avianlyric | 找一个端到端延迟低于 200ms 的 LLM 再谈硅 |
| harness 决定可靠性 | yieldcrv | 11 个月前 Codex 还不存在，Claude Code 比现在差得多 |
| loop 多半是采样器 | cuylerstuwe | 贪心采样或推理栈 bug，不是模型本身 |
| 笔记本还谈不上划算 | notatoad | 数据中心客户付的钱和消费者不是一个量级 |

## 总体情绪

这场讨论的分歧，不在「开源有没有追上来」，而在「拿什么口径说追上了」。Epoch 给的是一条聚合曲线，评论区把它拆成了三样东西：算法（11.2 个月是过去时，不是将来时）、尺子（ECI 压平了长任务里会不会崩这种体感）、单位（48GB、q8、4 bit，每个人的「笔记本大小」都不一样）。这几条线上都有人给出了可核查的数字——21.1 分、13.5 分每年、18¾ 个月、229 道答案键、132/360 到 357/360、8 bit 与 4 bit——所以这场讨论虽然吵，却几乎不靠情绪推进。

真正剩下的是一层更朴素的分歧：本地模型到底是不是「已经能用」。亲测派给的是具体场景（认出一座纪念碑、三款同题小游戏、128GB 机器上跑 Mistral 5 Nano），怀疑派给的是具体事故（循环、编造、上下文崩溃）。两边其实说的是同一件事的不同侧面：能跑起来和能交付，是两件事，而决定它们的是量化精度、采样器配置和 harness——全都不在 ECI 里。

11.2 个月是一个能被引用、也能被重算的数字。但更有用的问题也许不是还差几个月，而是那把尺子量的是什么：它量的是在有答案的问题上答对多少，不是维持多少智能，也不是这些模型在你的机器上会不会崩。这三件事，ECI 一个都没算。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Frontier AI arrives in laptop-sized open models approximately 11 months later（HN 主帖，559 分 / 229 条评论） | <https://news.ycombinator.com/item?id=51062875> |
| 2 | Laptop-sized open models match frontier 11 months later（Epoch AI 原文） | <https://epoch.ai/data-insights/laptop-open-models-eci-gap> |
| 3 | Epoch Capabilities Index（原文引用的 ECI 图表页） | <https://epoch.ai/eci?view=graph&tab=release-date> |
| 4 | Introducing Muse Glimmer（Meta，multi-token prediction） | <https://research.meta.ai/blog/introducing-muse-glimmer-open-agentic-model> |
| 5 | Quantization-aware training for Gemma 4（Google，weight compression） | <https://blog.google/innovation-and-ai/technology/developers-tools/quantization-aware-training-gemma-4/> |
| 6 | arXiv 2505.06708（原文引用的 memory-efficient architectures 论文） | <https://arxiv.org/abs/2505.06708> |
| 7 | EXAMS / INCLUDE-2.0 答案键审计数据（StudioPronta 公布） | <https://doi.org/10.5281/zenodo.25621158> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖正文整理（主帖 559 分 / 229 条评论，归档入库 118 条评论，主帖抓取于 2026-12-26 21:29 UTC，评论时间落在 16:29 至 21:27 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文为 Epoch AI 的 data insight，页面正文于 2026-12-26 17:26 UTC 抓取成功，成文前已重新抓取核对。文中 11.2 个月、48GB MacBook Pro、400 亿参数以下、2027 年年中等数字出自原文；18¾ 个月、21.1 分、13.5 分每年等数字出自 HN 评论者 entrope 的自行测算，本站未做独立核实。

评论中提到的模型版本、量化位宽、机器配置与个人使用体验均来自评论者自述，本站未做独立核实。

关于开源模型与前沿模型的差距、ECI 聚合指标的可靠性、本地部署的经济性等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
