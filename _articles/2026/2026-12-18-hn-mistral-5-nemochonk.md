---
layout: post
title: >-
  Mistral 5 Nano 与 Flash：NemoChonk 开箱，磁力链先于官网 — HN 讨论摘要
date: 2026-12-18
hn_id: 50940325
categories: [articles]
excerpt: >-
  Mistral 联合 NVIDIA 放出 NemoChonk 双模型：Nano 95B 单卡可跑、Flash 在 Artificial Analysis 智能指数上 40.4 分，输入价压到每百万 token 一毛钱。三个帖子归档 129 条评论吵出三条线——名字像社区梗、跑分可不可信、DeepSeek 到底多大。
tagline: >-
  官网还在写公告，258GB 的种子已经传完了。
---

> 来源：HN 讨论主帖 [Mistral 5 Nano and Flash](https://news.ycombinator.com/item?id=50940325)（200 分 / 117 条评论，2026-12-17 18:33 UTC 上线），外链为 Mistral 官方博客 mistral.ai/news/mistral-5/。本篇为集群模式，纳入同一天发布的两个相关帖：huggingnews 报道帖 [Mistral 5 Flash and Nano](https://news.ycombinator.com/item?id=50937919)（302 分 / 9 条评论，16:05 UTC 上线，下文标 `[thread 2]`）与 Mistral 官方推文帖 [New Mistral Model](https://news.ycombinator.com/item?id=50937281)（117 分 / 20 条评论，15:30 UTC 上线，标 `[thread 3]`）。
>
> 归档快照：三帖均于 2026-12-17 19:33 UTC 入库；主帖入库 100 条评论（原始 117 条），thread 2 入库 9 条（原始 9 条），thread 3 入库 20 条（原始 20 条）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

发布顺序反常得像个笑话。12 月 17 日 15:30 UTC，Mistral 官方推文落地的是磁力链，不是博客：文件名 `NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL`（63GB）与 `NemoChonk.2026.Flash.422BA24B.MXFP4-MiSTRAL`（258GB），附带一份 scene release 风格的 NFO 说明。16:05 UTC，huggingnews 先发了报道，拿到 302 分；官方博客 [mistral.ai/news/mistral-5](https://mistral.ai/news/mistral-5/) 到 18:33 UTC 才上线，对应的 HN 主帖拿到 200 分和 117 条评论。

模型本身是 Mistral 5 家族的「NemoChonk」系列，两个尺寸。Mistral 5 Nano 总参 95.2B、激活 6.7B；Mistral 5 Flash 总参 422.1B、激活 24.1B。两者都是 MXFP4 原生格式，Flash 的 1M token 上下文、工具调用与图像输入能力由 huggingnews 报道，NFO 里也标着 CONTEXT 1M。官方口径是：Nano 可以在单张 NVIDIA Hopper 上跑起来，Flash 在 Artificial Analysis Intelligence Index 上拿 40.4 分，自称与 DeepSeek、GLM、Qwen 的最新模型相当而体积明显更小，「把欧洲和美国拉到与中国开源前沿齐平或至少并驾齐驱的位置」。训练方式是与 NVIDIA 及 Nemotron Coalition 在 DSX AI Factory Platform 上联合预训练，后训练由 Mistral 自己完成。

价格是另一个重点。Flash 每百万 token 输入 $0.21、缓存输入 $0.025、输出 $0.60；Nano 对应 $0.105、$0.0125、$0.30。许可证是 Mistral Ecosystem Open-Weight 5，一份改过的 MIT——博客的说法是：除非你靠它赚很多钱（托管模型的公司或大公司），否则随便用，测试和跑基准都允许。

安全口径给得也满：多个网络安全基准上的恶意请求拒绝率初步值为 97.7% 到 100%，持平或高于 Kimi K3.1 Pro 与 DeepSeek V4.1 Flash 1214；在 Artificial Analysis Cyber Index 上，Nano 与一个 28 倍大的模型并列开源最高分，官方说法是「别的开源模型需要一机柜 GPU，Nano 一张卡就行」。外部红队测试还在进行，更多安全结果预计 2027 年 1 月初公布。名字是玩笑的延续——Large 4 叫 Le Chonk，这一代叫 NemoChonk。

HN 上流传的对比表来自主帖评论的汇总：

| 模型 | 总参 / 激活 | AA 智能指数 | 输入 / 缓存输入 / 输出（每百万 token） |
|------|------------|------------|------------------------------------|
| Mistral 5 Flash | 422.1B / 24.1B | 40.4 | $0.21 / $0.025 / $0.60 |
| Mistral 5 Nano | 95.2B / 6.7B | 35.7 | $0.105 / $0.0125 / $0.30 |
| DeepSeek V4.1 Flash 1214 | 552B / 16B | 40.6 | — |

## 讨论焦点

### 一、先下种子，后看公告

Mistral 的发布像盗版站开新章：先磁力链，后官网，中间还夹了一个第三方新闻站。

> "lol just dropping magnet links" — slipshady [c:50937336] [thread 3]
> （译文：笑死，直接扔磁力链。）

种子文件名直接带上了合作方的名字。

> "Torrent Files:<br>- NemoChonk.2026.Flash.422BA24B.MXFP4-MiSTRAL, 258GB<br>- NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL, 63GB" — ghrl [c:50937673] [thread 3]
> （译文：种子文件：NemoChonk.2026.Flash.422BA24B.MXFP4-MiSTRAL，258GB；NemoChonk.2026.Nano.95BA7B.MXFP4-MiSTRAL，63GB。）

配上那份 NFO，社区一眼就认出了路数。

> "Heh, the nfo and MiSTRAL at the end are reminiscent of a scene release." — adem [c:50938101] [thread 3]
> （译文：嘿，那个 nfo 和结尾的 MiSTRAL，让人想起 scene release。）

主帖里有人把这件事读成了对抗信号。

> "Excited about nano - curious where it’s gonna land on the benchmarks.<br>Also love the subtext of just dropping torrent links while the major labs are pushing for a ban on open models." — kamranjon [c:50938051]
> （译文：对 nano 挺期待，好奇它在基准上落在哪。也喜欢这里面的潜台词：主流实验室正在推动禁掉开放模型的时候，他们直接扔种子。）

被抢跑的不只是博客，还有 Mistral 自家 API 的模型列表。

> "I had it in Vibe about an hour ago, and then i opened a new session and it is gone. Mistral moment.<br>e: checked again, now its back. idk man, its french you just let them cook and sometimes it ends up working out." — xy334493 [c:50939136] [thread 3]
> （译文：一小时前我在 Vibe 里还能用到它，接着开了个新会话就没了，Mistral 时刻。补：又查了一次，现在又回来了。得了，法国人嘛，你就让他们先做着，有时候最后确实能成。）

### 二、名字：chonk 是梗，flash 是档位

讨论最密集的一块是命名。各家模型的型号名早就没人记得住了，Mistral 干脆接上了自己的社区梗。

> "This is, what, the fourth llm provider naming a model &quot;flash&quot;?" — mdemare [c:50938003]
> （译文：这是第几家给模型起名带「flash」的大模型厂商了？）

支持方认为这反而是进步：档位化的命名比每家自造一套好记。

> "It&#x27;s more like a class of model than a proper name, it means it&#x27;s intended for speed over raw performance. It&#x27;s kind of useful actually rather than each provider having bespoke orders (I can never remember if Luna&gt;Terra or vice versa)." — suddenlybananas [c:50938162]
> （译文：这更像一个档位而不是正式名字，意思是它主打速度而不是绝对性能。其实挺有用的，总比每家都有自己一套排序强（我到现在都记不清是 Luna 比 Terra 大还是反过来）。）

> "I like it. You kinda know what you are going to get. Well not exactly, but you will not expect a large opus like model.<br>No need to remember Haiku and Luna." — Mashimo [c:50938121]
> （译文：我喜欢。你大致知道会拿到什么。也不能说完全知道，但你至少不会指望它是 opus 那种大模型。不用再记 Haiku 和 Luna 谁大了。）

吐槽集中在别家。

> "I think that Gemini has the most absurd names, followed by Claude." — amunozo [c:50938955]
> （译文：我觉得 Gemini 的名字最离谱，其次是 Claude。）

真正让开发者头疼的是版本号的断层。Mistral 的产品线一直是大/小/中/大，Flash 和 Nano 5 插进来之后，谁也说不清它们属于哪一代。

> "I&#x27;m very confused by the naming conventions with Mistral. Major releases have been:<br>large 3 → small 4 → medium 3.5 → large 4 → flash&#x2F;nano 5" — barrell [c:50940159] [thread 3]
> （译文：Mistral 的命名规范把我搞糊涂了。主要版本一直是：大 3 → 小 4 → 中 3.5 → 大 4 → flash/nano 5。）

有人顺着这条线往下猜 Mistral 和 NVIDIA 的从属关系。

> "So Mistral is the company behind NVIDIA Nemotron?" — oblio [c:50941169]
> （译文：所以 Mistral 就是 NVIDIA Nemotron 背后的公司？）

### 三、Nano 打赢 Qwen 4 35B A3B，有多值得说

官方基准摆出来后，Nano 在 AA 智能指数 35.7 的成绩被反复解读：它压过了 Qwen 4 35B A3B 和 Qwen 3.8 Flash-Next。

> "i didn&#x27;t expect these new Mistral models to be that good honestl.<br>Looking at the benchmarks:<br>- Nano is performing better than Qwen4 35B A3B and Qwen3.8-Flash-Next<br>- Flash is performing better than Amazon Ergo and is almost on par with latest DeepSeek Flash.<br>Baguette powered LeChat" — guybedo [c:50939524]
> （译文：说实话我没料到这批新 Mistral 模型能这么好。看基准：Nano 强过 Qwen4 35B A3B 和 Qwen3.8-Flash-Next；Flash 强过 Amazon Ergo，几乎追平最新的 DeepSeek Flash。法棍驱动的 LeChat。）

泼冷水的立刻跟上：95B 打 35B 本来就该赢，赢了不算新闻。

> "That part isn&#x27;t impressive is it? I&#x27;d be concerned if a 95B A7B model doesn&#x27;t perform better than a 35B A3B one..." — kpw94 [c:50939787]
> （译文：这部分谈不上亮眼吧？要是 95B A7B 的模型赢不了 35B A3B，我才会担心……）

> "At about 3x parameters and 2x active parameters." — sva_ [c:50939897]
> （译文：参数约 3 倍，激活参数 2 倍。）

也有人认为放在同尺寸的坐标系里，这成绩是开源里的真突破。

> "No non-Chinese open model of that size has outperformed Qwen 4 35B A3B, so, yeah, I think it&#x27;s impressive." — SwellJoe [c:50940657]
> （译文：这个尺寸上还没有哪个非中国的开放模型跑赢过 Qwen 4 35B A3B，所以我觉得确实不错。）

> "Nano benchmarks are looking impressive. (Almost SotA on AA Cyber lol, behind only its big brother and Sol 6 Daybreak Blue, and only slightly.)" — daemonologist [c:50938775]
> （译文：Nano 的基准看着挺唬人。（AA Cyber 上基本是 SotA 了，笑，只落后它大哥和 Sol 6 Daybreak Blue 一点点。））

而 Mistral 的官方 API 已经有人实测了。

> "Those are some impressive numbers. Seems to beat QFN. If so that&#x27;s quite a leap for Mistral." — UncleOxidant [c:50939591] [thread 3]
> （译文：这些数字挺唬人。看起来比 QFN（Qwen Flash-Next）还强，要真是这样，对 Mistral 来说是相当大的一跳。）

### 四、DeepSeek 到底多大：engram 与参数口径

Flash 是不是「追平 DeepSeek」，取决于你把 DeepSeek 的哪部分算进去。engram 记忆参数成了整场争论的焦点。

> "DeepSeek V4.1 Flash is 763B total parameters. The 196B engram memory parameters that you&#x27;re ommitting are mandatory to get good results with DeepSeek, removing them collapses quality." — simjnd [c:50940047]
> （译文：DeepSeek V4.1 Flash 总参数是 763B。你们略去的 196B engram 记忆参数是 DeepSeek 拿到好结果的必需品，去掉它质量就塌了。）

> "DeepSeek V4.1 Flash is &gt;700B total parameters<br>Mistral 5 Flash is &gt;400B total parameters<br>A bit more than half the size and close to the 1214 DeepSeek checkpoint. Get your numbers right" — simjnd [c:50939898]
> （译文：DeepSeek V4.1 Flash 总参数超过 700B，Mistral 5 Flash 总参数量级是 400B 出头。大约一半多一点，和 1214 那个 DeepSeek 检查点接近。数字对一下。）

有人真的去量了磁盘。

> "deepseek v4.1 flash is not 700B.  The full weight on disk is 476gb.  The engram is about 190gb.   So 190gb can be streamed from NVME or RAM while the remaining goes into GPU.   I have it loaded in 440gb of vram with 20millon tokens of KV cache.   So I can have 20 concurrent sessions at 1million context each." — segmondy [c:50940319]
> （译文：deepseek v4.1 flash 不是 700B。磁盘上的完整权重是 476GB，其中 engram 大约 190GB。所以 190GB 可以从 NVME 或内存里流式读取，剩下的进 GPU。我把它装在 440GB 显存里，配了 2000 万 token 的 KV 缓存，可以同时开 20 路 1M 上下文的会话。）

量化格式又成了第三个变量：Mistral 的 95B 是 MXFP4 原生，Qwen 的 35B 是 BF16，磁盘体积不能直接比。

> "And? DeepSeek 4.1 Flash excluding engram is still a ~500B-parameter model. Mistral 5 Flash is ~440B-parameter model. Both are using MXFP4 as native format for their routed experts." — liuliu [c:50940440]
> （译文：那又怎样？DeepSeek 4.1 Flash 就算不算 engram 也还是 500B 级模型，Mistral 5 Flash 是 440B 级。两者路由专家都用 MXFP4 作为原生格式。）

> "If we compare native weights, we have 95B MXFP4 vs. 35B BF16. <br>So the 60GB download of Nano 5 amounts more to the FP8 quantized version of Qwen&#x27;s model." — frunkp [c:50941059]
> （译文：要比原生权重的话，我们这边是 95B MXFP4，那边是 35B BF16。所以 Nano 5 那个 60GB 下载量，其实约等于 Qwen 模型的 FP8 量化版。）

> "they use 4 bit weights for a lot of the parameters, so roughly divide the weights by two to get disk size (minus engrams)<br>on the hf page it says 763b" — fzzzy [c:50940802]
> （译文：他们很大一部分参数用的是 4 bit 权重，所以磁盘体积大概除以二算（不含 engram）。HF 页面上写的是 763B。）

结论散落在各处：Mistral 这次能压住同尺寸对手，瓶颈未必是数据。

> "Mistral&#x27;s data is very good, the bottleneck is compute. This is why the Nano model is so good, fast to train at this size." — simjnd [c:50940007]
> （译文：Mistral 的数据非常好，瓶颈在算力。这也是 Nano 这个尺寸能训练得这么快、表现这么好的原因。）

### 五、Mistral 的老账：跑分可不可信

另一条线是老账：Mistral 前几个模型的 benchmark 兑现率。

> "Their last 4 models I have downloaded have been not lived up to their benchmark.  I hope the nano is true tho.  The flash loses to the latest deepseek despite being larger, deepseek is faster, cheaper and smarter.  However the nano beats inkling2small, qwen3.8flashNext.   so seems like a good replacement if benchmark lives up to it, qwen4-35b still beats it for the GPU poor.  I&#x27;m rooting for Mistral, hope they get a solid foot back in the game, EU needs at least 1 solid player." — segmondy [c:50939587]
> （译文：我下载过的他们最近 4 个模型都没达到 benchmark 说的水平。不过希望 Nano 是真的。Flash 体积更大却输给最新的 deepseek，deepseek 更快、更便宜也更聪明；Nano 赢过 inkling2small 和 qwen3.8flashNext。所以如果 benchmark 靠谱的话，它算是个不错的替代，GPU 穷的话 qwen4-35b 还是更强。我支持 Mistral，希望他们能重新在牌桌上站稳，欧洲至少需要 1 个 solid player。）

> "this is preview, so if the benchmark is true, then they should match or beat deepseek in the final form.  however, experience tells me that this benchmark is BS.  I&#x27;m not downloading any of the models unless I see folks go nuts and sing praises non stop.  LeChonk was such a disappointment, and so was devstral2-123b, etc despite their benchmark looking solid." — segmondy [c:50939619]
> （译文：这是 preview 版本，所以如果 benchmark 是真的，最终形态应该能追平甚至超过 deepseek。但经验告诉我这个 benchmark 靠不住。除非看到大家疯了似的吹捧，否则我不会下载。LeChonk 太令人失望了，devstral2-123b 也是，benchmark 看着都挺漂亮。）

反对的一方认为下结论太早。

> "AFAICT flash 5 is smaller, comparable in speed, and comparable in price. The latter two are going to be task dependent (deepseek still looks to win on cache heavy workloads). Hard to determine the &quot;intelligence&quot; of a model in a few hours.<br>Not saying it&#x27;s better by any means but seems a little early to claim it&#x27;s losing, especially so unilaterally. My first impression is that it&#x27;s pretty close." — barrell [c:50940799]
> （译文：据我所知 flash 5 更小，速度相当，价格相当。后两项要看任务（deepseek 在缓存密集的场景看起来还是赢）。几个小时内很难判断一个模型的「智能」。我不是说它一定更好，但说它单方面落后好像太早了，尤其这么一边倒。我的第一印象是相当接近。）

有人把差距换算成了工具与代际。

> "Your screwdriver is at least 6 month behind SOTA jackhammers." — kergonath [c:50939883]
> （译文：你的螺丝刀至少落后 SOTA 电锤 6 个月。）

> "bold assumption, I&#x27;ve actually been distilling the SOTA jackhammers into my screwdriver, so they&#x27;re pretty close imo" — faixon [c:50940144]
> （译文：这假设挺大胆的，我其实一直在把 SOTA 电锤蒸馏进我的螺丝刀里，所以我觉得两者挺近的。）

也有人在具体基准上给出了差距。

> "Mistral seems to be at least 6 months behind the frontier for some specific benchmarks, for example in Terminal-Bench 4.1 Fable 5 max achieves 44.8% [1] while Mistral 5 Flash Preview (Max) is 44.1% [2]. Wishing them the best to catch up, 6 months sounds like an eternity in today&#x27;s AI world, but I&#x27;m optimistic they&#x27;ll eventually get closer next year." — Lucasoato [c:50939626]
> （译文：在某些具体基准上，Mistral 似乎至少落后前沿 6 个月，比如 Terminal-Bench 4.1，Fable 5 max 拿到 44.8%，而 Mistral 5 Flash Preview（Max）是 44.1%。祝他们好运追上来，6 个月在今天的 AI 世界听起来像一辈子，但我乐观他们明年会靠近些。）

「preview」两个字给了双方台阶。

> "Yes, and these are labeled &quot;preview&quot; -- I hope this means that we will see further checkpoints with more training.  It&#x27;s reassuring that these are coming from Western developers.  I know what I&#x27;m doing (or having Claude do) for the next few days." — entrope [c:50939599]
> （译文：对，而且它们标的是「preview」——我希望这意味着后面还会有训练更多的检查点。来自西方开发者这一点让人安心。接下来几天我知道自己在干什么（或者让 Claude 替我干什么）。）

还有一种解释：不是能力问题，是大模型本来就难训。

> "Another explanation might be that very large models are difficult. Even DeepSeek struggled with its Pro model and went back to smaller Flash models. OpenAI&#x27;s (supposedly huge) GPT-4.5 was not very popular either. Might just have been the price though." — gpugreg [c:50940382]
> （译文：另一种解释可能是超大模型本来就难。DeepSeek 自己的 Pro 模型也很吃力，最后还是退回去做小一号的 Flash。OpenAI 那个（据称巨大的）GPT-4.5 也没多受欢迎。不过也可能只是价格问题。）

> "Mistral&#x27;s been...odd...for a couple years now.<br>One thing that&#x27;d explain everything: they don&#x27;t have enough GPUs to keep up, and when they do these Nemo*-branded models, they&#x27;re getting GPUs from Nvidia." — refulgentis [c:50939339]
> （译文：Mistral 这几年……一直有点怪。一个能解释所有事的说法是：他们的 GPU 不够用，所以每次做这种 Nemo* 品牌的模型，都是在拿 NVIDIA 的 GPU。）

### 六、许可证与价格：免费，但不是 MIT

许可证是第二条明确的争议线：改版 MIT 的开放权重许可，门槛不在使用，而在规模。

> "Eurgh, that license is a pain." — crimsoneer [c:50939440]
> （译文：呃，这许可证真麻烦。）

> "that is not what the license says. you need a commercial license if you earn 1B OR you serve models. anyone that serves the model needs a commercial license." — oofdere [c:50940974]
> （译文：许可证不是这么写的。你要么年收入过 10 亿，要么提供模型托管服务，都需要商业许可。任何托管这个模型的人都需要商业许可。）

价格讨论则落在一个具体的 agentic 任务账单上。有人拿一次由 DeepSeek 跑完的真实任务，换算成其他模型的价格。

> "PS: I didn&#x27;t actually test a task with different models. I just took the numbers from a task completed by DeepSeek and calculated if the other two models were to work exactly same, how much they would cost." — Rodmine [c:50940648]
> （译文：补充：我并没有真的用不同模型跑同一个任务。我只是拿了一个由 DeepSeek 完成的任务的数字，算了一下如果另外两个模型做完全一样的事要花多少钱。）

那次任务的 token 账单是：总计 13,496,141 token（其中约 94% 命中缓存），未缓存输入 848,752、缓存输入 12,553,664、输出 93,725。换算结果：

| 模型 / 档位 | 输入 | 缓存 | 输出 | 合计 |
|-------------|------|------|------|------|
| Mistral 5 Nano | $0.0891 | $0.1569 | $0.0281 | $0.2742 |
| Mistral 5 Flash | $0.1782 | $0.3138 | $0.0562 | $0.5483 |
| DeepSeek V4.1 Flash 1017 | $0.2546 | $0.0879 | $0.1125 | $0.4550 |

> "Depends on the task, for small predictable ones smaller models that do the job are much more cost efficient." — sofixa [c:50940701]
> （译文：看任务。对于小而可预期的任务，能把活干完的小模型成本效率高得多。）

> "Unlike the Chinese labs Mistral actually has a b2b business that earns them a lot of money.<br>I am sure nobody here earns over 1B$&#x2F;year on serving models anyway" — throwa356262 [c:50939631]
> （译文：跟那些中国实验室不同，Mistral 真的有一门能挣大钱的 B2B 生意。反正我敢肯定在座没人靠托管模型年入 10 亿。）

### 七、本地部署的甜点区

95B 这个尺寸最被看重的地方在本地：Flash 那 422B 普通机器吃不下，Nano 的 95B 恰好落在「不算疯狂但也够强」的区间。

> "Agree - this might be the sweet spot for reasonably-but-not-crazily powerful home hardware - 64GB+ Macs, Strix Halo, RTX&#x2F;DGX Spark, etc." — mft_ [c:50939116]
> （译文：同意——这可能是「够强但不至于离谱」的家用硬件的甜点区：64GB 以上的 Mac、Strix Halo、RTX/DGX Spark 之类。）

> "95B parameters is a really compelling size, looks like this will be great under stuff like strata" — baoooooooooooo [c:50940794]
> （译文：95B 参数是个非常诱人的尺寸，看起来在 strata 这类东西下面会很不错。）

先买硬件的人已经按捺不住了。

> "I hope they add support for Strix Halo. I found a 48 GB 388+ for only $1550. Not an ad, I am just mentioning it because I want to believe I got a good deal. I keep telling myself I did." — ilaksh [c:50939676]
> （译文：希望他们能支持 Strix Halo。我找到一台 48GB 的 388+，只要 1550 美元。不是广告，我只是说出来，因为我想相信自己捡到了便宜。我一直在这么告诉自己。）

也有本地玩家把期待压得很低。

> "I hope the 95b7a is good. There is a dearth of models of that size nowadays, the flash models moved to 500b+ which puts it out of reach for normal consumer hardware and the 30b moes like qwen 4 are dumb as rocks in my experience.<br>Its closest competitior is qwen flash next, but that one&#x27;s almost 3 months old (so like a full year in ai years), so there&#x27;s a good chance the 95b will be better despite being ~20% smaller in parameter count.<br>What does seem missing is engrams. It seems like the obvious addition to heavily hardware constrained models, with essentially no downside. It&#x27;s mxfp4 native, too, which might be rough for code - I try to stay on q5-6, if I can squeeze it in.<br>The .nfo in the torrent is a great touch" — revolvingthrow [c:50937800] [thread 3]
> （译文：希望 95b7a 能打。这个尺寸现在很少见了，flash 那一档已经涨到 500B+，普通消费级硬件够不着，而 30B 的 MoE（比如 qwen 4）在我体验里蠢得像石头。它最接近的对手是 qwen flash next，但那个已经快 3 个月了（按 AI 年算差不多一整年），所以 95b 很可能更好，尽管参数少约 20%。看起来确实缺的是 engram——对硬件受限的模型来说这是显而易见的补充，几乎没有副作用。而且它是 mxfp4 原生的，写代码可能有点吃力，我尽量挤得下的话会停在 q5-6。种子里的那份 .nfo 是个绝妙的小细节。）

推理框架的选择也跟着成了话题。

> "What is the allure of Strata? Llama.cpp can spread an MoE model across VRAM and RAM as well.<br>Seriously, sell me on it. I ask to learn." — dotancohen [c:50940937]
> （译文：Strata 的魅力到底在哪？llama.cpp 也能把 MoE 模型摊在显存和内存之间。说真的，你说服我，我求知。）

> "Strata runs faster on my hardware (at least the default settings do).<br>Also, I like the interface better." — nfriedly [c:50941144]
> （译文：在我的硬件上 Strata 跑得更快（至少默认设置下是这样）。而且我更喜欢它的界面。）

### 八、蹭 Hugging Face 流量的相似设计

thread 2 的那条帖子在 HN 拿到 302 分却几乎没人讨论模型本身，讨论全在 huggingnews 这个站名上。

> "I&#x27;d assume its intentional (given the name alone makes no sense) - and they&#x27;re trying to benefit off that deception." — darren_develer [c:50938367] [thread 2]
> （译文：我姑且认为这是故意的（单看名字本来就说不通）——他们是在利用这种误导获利。）

> "Plus they spell it HN like Hacker News!" — clarus [c:50938856] [thread 2]
> （译文：而且他们还把 HN 拼得跟 Hacker News 一样。）

> "This is almost genius; they are trying to piggyback on both Huggingface AND Hacker News!" — msikora [c:50938764] [thread 2]
> （译文：这几乎算天才了，他们在蹭 Hugging Face 和 Hacker News 两边。）

误会的源头是 logo 和配色太像。

> "figured out that they&#x27;re two unrelated _business_ entities" — alasr [c:50938351] [thread 2]
> （译文：最后才搞清楚这是两家毫不相干的商业公司。）

讨论顺势拐到了 HN 首页的整体生态。

> "I&#x27;ve noticed a lot of links to slop websites getting to the front page in the last few weeks..." — sunaookami [c:50939851] [thread 2]
> （译文：最近几周我发现首页上多了很多指向垃圾内容网站的链接……）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 发布方式：先种子后公告 | kamranjon | 开放模型被禁的当口，他们直接扔种子 |
| 场景化发行 | adem | 那个 nfo 让人想起 scene release |
| 名字当档位用 | suddenlybananas | 这是一个档位不是正式名字，比各家自造排序好记 |
| 命名吐槽 | amunozo | 最离谱的是 Gemini，其次 Claude |
| 版本号断层 | barrell | 大 3 → 小 4 → 中 3.5 → 大 4 → flash/nano 5，说不清哪一代 |
| 对 Mistral 的归属猜想 | oblio | 所以 Mistral 就是 NVIDIA Nemotron 背后的公司 |
| 认可 Nano 跑分 | SwellJoe | 这个尺寸上还没有非中国开放模型赢过 Qwen 4 35B A3B |
| 跑分不算惊喜 | kpw94 | 95B A7B 赢不了 35B A3B 才该担心 |
| 参数倍数提醒 | sva_ | 参数 3 倍，激活 2 倍 |
| engram 才是关键 | simjnd | 去掉 196B engram，DeepSeek 的质量就塌了 |
| 磁盘实测 | segmondy | 权重 476GB，其中 engram 190GB，可从 NVME 流式加载 |
| 量化口径 | frunkp | 95B MXFP4 对 35B BF16，60GB 约等于 FP8 版 |
| 瓶颈在算力 | simjnd | Mistral 数据很好，瓶颈是算力，所以 Nano 训得快 |
| 跑分不可信 | segmondy | 最近 4 个模型都没兑现 benchmark，除非见人吹捧否则不下 |
| 下结论太早 | barrell | 说它单方面落后太早，我的第一印象是相当接近 |
| 代际差距 | Lucasoato | Terminal-Bench 4.1 上 44.1% 对 44.8%，落后约 6 个月 |
| preview 留了余地 | entrope | 标着 preview，意味着后面还有训练更多的检查点 |
| 大模型难训 | gpugreg | 连 DeepSeek 做 Pro 都很吃力，退回去做小号 Flash |
| 显卡不够 | refulgentis | 做 Nemo* 的时候用的是 NVIDIA 的 GPU |
| 许可证是坑 | crimsoneer | 呃，这许可证真麻烦 |
| 许可边界 | oofdere | 年入 10 亿或托管模型都需要商业许可 |
| 真实成本 | Rodmine | 同一任务换算：Nano $0.2742、Flash $0.5483、DeepSeek $0.4550 |
| 小任务用小模型 | sofixa | 小而可预期的任务，小模型成本效率高得多 |
| 本地甜点区 | mft_ | 64GB Mac、Strix Halo、RTX/DGX Spark 刚好 |
| 硬件先行 | ilaksh | 48GB 的 388+ 只要 1550 美元，希望它支持 Strix Halo |
| 期待 95B 补齐空白 | revolvingthrow | 这个尺寸的模型稀缺，30B MoE 又蠢得像石头 |
| 框架之争 | dotancohen | Strata 的魅力在哪，llama.cpp 也能跨显存与内存摊开 |
| 站点蹭流量 | darren_develer | 这名字明显是故意的，在利用误导获利 |
| 首页 slop 化 | sunaookami | 最近几周首页上垃圾网站链接变多了 |

## 总体情绪

分歧的形状很清楚：跑分能不能信，和 DeepSeek 到底多大，是同一条战线上的两个问题。Mistral 这次的数字看着漂亮，可评论区没人愿意只凭 benchmark 下结论——过去四个模型的账单还摆在那里。反过来，支持者手里也有硬数据：同尺寸里还没有哪个非中国开放模型跑赢过 Qwen 4 35B A3B，35.7 的 AA 智能指数配上单卡可跑的 95B，换算成真实任务的账单里 Nano 比 DeepSeek 便宜四成、Flash 反而更贵。争到最后，双方其实都同意同一件事：这批模型值得等评测落地，而不是等发布会。

另一条情绪线是玩笑。chonk 是社区梗，磁力链和那份 scene release 风格的 NFO 是老玩家才会懂的仪式感，连 Hugging Face 和 huggingnews 的相似设计都能变成一场关于 HN 首页生态的吐槽。发布方式、命名、许可证，每一项都有人不满意，但吐槽的方式是笑着的——这种发布本身就像一个梗，把它当正事 diss 反而没意思。

真正的分歧藏在最后一句：欧盟需要至少一个能打的玩家，而算力永远不够。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Mistral 5 Nano and Flash（主帖，200 分 / 117 条评论） | <https://news.ycombinator.com/item?id=50940325> |
| 2 | Mistral 5 Flash and Nano（thread 2，302 分 / 9 条评论） | <https://news.ycombinator.com/item?id=50937919> |
| 3 | New Mistral Model（thread 3，117 分 / 20 条评论） | <https://news.ycombinator.com/item?id=50937281> |
| 4 | Mistral 官方博客：Mistral 5. Nano and Flash | <https://mistral.ai/news/mistral-5/> |
| 5 | Hugging Face 模型卡：NemoChonk-Nano-95B-A7B-Preview | <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 200 分 / 117 条评论，thread 2 为 302 分 / 9 条评论，thread 3 为 117 分 / 20 条评论；三帖均于 2026-12-17 19:33 UTC 入库，主帖入库 100 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中参数、跑分、价格、许可证与发布方式的事实来自 Mistral 官方博客原文与归档评论；token 成本换算表与模型对比表为 HN 评论者提供的数据，已标注来源。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
