---
layout: post
title: >-
  River-1-Base：2.66 万亿参数、四个人、六十天，和一份说不上开放的许可证
date: 2027-01-01
hn_id: 51136885
categories: [articles]
excerpt: >-
  2.66 万亿参数，每 token 只激活 528 亿，2,304 张 GB300 上把 MFU 推到 57.3%，整轮训练折合约 750 万美元。
  River-1-Base 把开放权重的规模推到了新位置。但 731 分、175 条评论的 HN 热帖里，
  争论不在这些数字上：它到底是不是最大的开放权重模型，参数量算不算质量，2.66T 怎么跑，
  以及许可证第 11 条要求你「做个好人」算不算开放。
tagline: >-
  四个人六十天训出 2.66 万亿参数，许可证却要求使用者做个好人。
---

> 来源：HN 讨论主帖 [River-1-Base: 2.66T-parameter open-weight model](https://news.ycombinator.com/item?id=51136885)（2026-12-31 18:35 UTC 上线，链接贴，外链为 River AI 官方发布页 [river.ai/river-1-base](https://river.ai/river-1-base)；归档时 731 分 / 175 条原始评论）。
>
> 归档快照：主帖外链于 2026-12-31 21:14 UTC 抓取入库，抓取器 8000 字符上限使正文在「3:1 混合注意力与原生 100 万上下文」一节中途截断；本文另按同一路径取回完整发布页正文，核对架构规格、系统工程、评测、后训练 API 与许可证各节数据。归档评论 100 条（原始 175 条，来自 81 个不同账号），评论时间落在 2026-12-31 19:25 至 2027-01-01 04:36 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：同关键词（River）未见其他达到 80 分门槛的 HN 帖可并入；评论区反复用作对照的 Kimi K3.1 Pro、DeepSeek-V4-Pro-Base、MiniMax M4 指向的是各自不同的发布事件，只作对照引用，不并入正文。

## 原文概要

主帖是链接贴，指向 River AI 的官方发布页《Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency》，2026 年 12 月 31 日上线。第一段就把数字摆完：2.66 万亿参数的开放权重基础模型，每 token 激活 528 亿参数（50 倍稀疏），原生 100 万 token 上下文，由一支 4 人团队用约 60 天在 NVIDIA GB300 上端到端训出来，宣称「在 57% MFU 的训练效率下，胜过用了 2 倍到 10 倍更多预训练算力的基础模型和后训练模型」。页面写明两个目标：在美国做出最好的开放权重模型；做出能与前沿闭源模型竞争的开放权重模型。

架构部分的密度很高。全部 62 层都是同一种稀疏 Latent MoE，没有稠密层，隐藏维度 8,192，先压到 4,096 维的 latent 空间再送进专家，每层 1,536 个 SwiGLU 路由专家、每 token 只激活 16 个，外加每层 2 个全宽共享专家。路由不用辅助损失：每步结束后用全局 FP32 负载直方图更新专家偏置，第 0 层路由保持 FP32，避免 BF16 下的平局偏移。注意力是 3:1 混合——46 层窗口 W=2,048 的滑窗 GQA，配 16 层全局的 Projected MLA（共享 512 维隐向量，FP8 服务下每 token 只缓存 576 字节，比 32 KV 头 FP8 或 16 KV 头 BF16 GQA 少 14.2 倍）；为了在不做 YaRN 频率扭曲的前提下上到 100 万上下文，全局层去掉旋转位置编码（NoPE），改用 Clipped Scalable Softmax（SSMax）按长度平滑缩放查询 logits。残差走 4 条并行流，由 Doubly-Stochastic Hyper-Connections（DS-mHC，20 步 Sinkhorn-Knopp，FP32）稳定。第 1 层和第 30 层前置 Engram 条件记忆，两张查表合计约 235B 参数，按哈希后的 2/3/4-gram 索引，放在 Grace 主机内存里经 NVLink-C2C 流式送入。完整 checkpoint 是 4.96 TiB、254 个分片。

优化侧没有做全量超参搜索的预算，所有超参都在小 proxy 上调完再零样本迁移。Hyperball μP（MuonH 与 AdamH 配 μP）在宽度 512 到 3,072 的扫描里最优学习率几乎不漂，漂移指数 −0.0035，直接迁到宽度 8,192；Polar Express 用 6 步多项式替掉标准 5 步迭代，训练中途开启后 SwiGLU 神经元休眠率下降 40 到 70 倍；靠函数保持的精确拆分分四波复活了 269.6B 参数，把整体休眠率从 18.0% 压到 8.8%。上下文是分阶段课程：16K 训了 14.05T token，扩到 262K 再训 1.19T 长代码、STEM 与书籍 token，最后用 178B token 线性退火到原生 1M。

系统栈是自己写的 Rust 与 CUDA：Cork 把 62 层的前向、反向、优化器和集合通信编译成每 GPU 一张静态 CUDA graph，训练循环里没有 Python；RuCCL 把通信限制在 1 到 16 个线程块，在 CUDA graph 内做设备侧 All-to-All，跨 NVLink 与 4 条 RDMA 做流水化归约，跨机架 AllReduce 比 NCCL 2.29 快 1.30 倍、延迟低 1.92 倍；常驻 Blackwell MoE megakernel 加上热专家尾 token 的动态复制，把专家负载偏斜从 1.38× 压到 1.08×；第 0 到 50 层用 NVFP4、51 到 61 层转 MXFP8，Grace C2C 主机卸载让 100 万上下文那一阶段只跑在 1,728 张卡上且零重算，融合的激活梯度裁剪把每步从 1.55 秒压到 51 毫秒。训练中在 544,577 步里抓到过两次硬件 BF16 比特翻转，靠自动重放校验数值；每几步把内存快照镜像到 buddy 机架，22.3 TB 权重重载只要约 500 毫秒。

规模与成本：

| 项目 | 数值 |
|---|---|
| 预训练语料 | 15.42 万亿 token |
| 算力 | 2,304 张 NVIDIA GB300，持续 BF16 等效 MFU 57.3%（峰值 57.7%） |
| goodput | 稳态 24 小时中位 97.7%（峰值 99.7%；含在线换 kernel 与神经元复活的全程口径 89.7%） |
| 总消耗 | 约 138 万 GB300 GPU 小时，按 5.45 美元/小时的市场价约 750 万美元（稳态速度下约 600 万美元） |
| 对照 | 官方称算力约为 DeepSeek-V4-Pro-Base（33T token）的一半，约为 Kimi K3.1 Pro 的 1/7 到 1/13 |

评测用的是自建的 Private Eval Set（2026 年 12 月）：2,000 个新写的开源代码文件和 arXiv 论文，全部晚于被测模型的截止日期，再按 UTF-8 bits per byte 打分。下游对比是后训练之前的 base 对 base：

| 基准 | River-1-Base | DeepSeek-V4-Pro-Base | 差值 |
|---|---|---|---|
| SWE-bench Verified Func | 59.91% | 44.40% | +15.52 pp |
| Aider Polyglot（6 语言） | 50.22% | 48.44% | +1.78 pp |
| MATH（4-shot） | 82.18% | 71.24% | +10.94 pp |
| GPQA Diamond Base | 57.07% | 51.52% | +5.56 pp |
| MMLU-Pro（5-shot） | 74.34% | 71.98% | +2.36 pp |
| LongBench-v2 256K 超长子集 | 58.33% | 45.83% | +12.50 pp |

同一血统的 River-0-Base（23.35B 激活、6.50T token）到 River-1-Base 算力放大 5.4 倍，换来 SWE-bench +16.0 pp、Aider Polyglot +20.4 pp、GPQA Diamond +8.6 pp、MATH +6.6 pp。发布页也写明了局限：这是纯基础模型，没有经过后训练；前二十层仍有 25.5% 的 SwiGLU 单元处于休眠；15.4 万亿 token 的预算押在代码、STEM 和长文档上，闭卷常识和非英语网页回忆落后 33T 的 DeepSeek-V4-Pro-Base。权重以 River Open Model License 发布在 Hugging Face：商用、研究、微调、RL、蒸馏、再分发都不限，唯一要求是下游模型的名字里带「River」；River API 提供 SFT、异步 RL（AsyncTrainer）、on-policy 蒸馏和自定义损失，可以跑在 River Cloud，也可以部署进客户自己的 GPU 集群（River Cluster）。

## 讨论焦点

### 一、2.66T 是不是最大的开放权重模型

开头的问题很直接。

> "I don&#x27;t think I&#x27;ve seen any other models that are close to 2.66T - is this the largest open weight model out there?" — simonw [c:51137847]
> （我没见过别的模型接近 2.66T——这是最大的开放权重模型吗？）

当场就被否了。

> "No, Kimi K3 &amp; k3.1 are 2.8T" — Bolwin [c:51137881]
> （不是，Kimi K3 和 K3.1 都是 2.8T。）

有人直接回到发布页的那张稀疏度对照表里找证据。

> "The page shows:<p><pre><code>  Kimi K3.1 Pro 2.78T &#x2F; 104B</code></pre>" — tyingq [c:51137898]
> （页面里写着：Kimi K3.1 Pro 2.78T / 104B。）

更大的还有别的。

> "Among open-weights there is the slightly bigger Kimi K3&#x2F;K3.1 Pro<p>Minimax M4 is also slightly bigger and has been released to 3rd parties like American inference providers but not on HuggingFace yet." — 0o777 [c:51138468]
> （开放权重里稍大一点的有 Kimi K3／K3.1 Pro。MiniMax M4 也稍大一些，已经放给美国那几家推理服务商了，但还没上 HuggingFace。）

闭源那一侧也被顺手点了名。

> "In addition to what others said (re: Kimi), Minimax M4 is also 2.74T params<p>It&#x27;s very likely Carbon, Neon, Sonnet, Opus, Fable, Astra, and Sol, are <i>all</i> above 2T parameters" — pcthrowaway [c:51138234]
> （除了别人说的 Kimi，MiniMax M4 也是 2.74T 参数。Carbon、Neon、Sonnet、Opus、Fable、Astra、Sol 很可能全都在 2T 参数以上。）

讨论里还混进一条时间线：M4 的权重在 ModelScope 上挂着倒计时。

> "Apparently m4 will release in ~3 days, there&#x27;s a countdown page on modelscope (the cn equivalent of huggingface)" — NitpickLawyer [c:51138215]
> （据说 M4 还有三天左右发布，ModelScope（相当于国内版 HuggingFace）上有个倒计时页面。）

### 二、参数量本身是个坏指标

质疑的不是分数，是这份成绩单的计量方式。

> "Parameter count is like kloc: a threshold but not a valid metric for quality.<p>But VCs and labs certainly believe it is. AGI is just always another couple of billion parameters away." — cyanydeez [c:51138121]
> （参数量就像代码行数：是个门槛，却不是衡量质量的有效指标。但风投和实验室当然信它。AGI 永远还差那么几十亿参数。）

> "My immediate reaction is skepticism, obviously parameter count in itself is a gameable metric for quality." — TZubiri [c:51137969]
> （我的第一反应是怀疑，显然参数量本身就是个可以被做出来的质量指标。）

对照组的年代也被拎了出来。

> "But that is a pretty old model. It&#x27;s arguably only fair, since they&#x27;re comparing base models and afaik DeepSeek hasn&#x27;t released base models after this one. Still, it&#x27;s not all that impressive for such a big model so many months later, and presumably DeepSeek&#x27;s latest base model (which they haven&#x27;t released) is very competitive with this." — vintermann [c:51138733]
> （但那是个相当老的模型了。这么比也算公平，毕竟他们比的是基础模型，而据我所知 DeepSeek 在那之后就没再放基础模型。可对这么大的模型、隔了这么多个月，还是不算多亮眼；DeepSeek 最新那个还没放出来的基础模型想必也很有竞争力。）

反方则认为这条经验法则还没破产。

> "Insofar as scaling has been the main method of creating “smarter” models, parameter count is the proxy statistic for that. Certainly, there is a lot of fine print associated with each model, but “more parameters means smarter model” isn’t a bankrupt rule of thumb." — drob518 [c:51142744]
> （既然扩展一直是造出「更聪明」模型的主要方法，参数量就是它的代理统计量。每个模型当然都有一大堆附注小字，但「参数越多模型越聪明」这条经验法则还没到破产的地步。）

### 三、「开放权重」配了一份要改的许可证

发布页写着「宽松许可，唯一要求是下游模型保留 River 字样」，评论区却在读许可证全文。

> "Sigh. One more not-actually-open license, in this case for the purposes of advertising. Is this actually even a <i>problem</i>?" — JoshTriplett [c:51137873]
> （唉，又一份其实并不开放的许可证，这次还是为了打广告。这真的算问题吗？）

反驳者把「广告条款」和「做个好人」这两条拆开，指出问题在后者。

> "it&#x27;s not open but I&#x27;m not sure the advertising clause is actually a problem. The problem is the &quot;must use for good and not evil&quot; clause" — singpolyma3 [c:51138619]
> （它不算开放，但我不觉得广告条款真的是问题。问题在于「必须用来行善不作恶」这一条。）

拿 IBM 那个 JSON 许可证做类比的那位，给出了最实际的判断。

> "I can&#x27;t imagine most companies that want to be license-compliant would even consider using this model." — ericpruitt [c:51138197]
> （我想象不出哪家公司如果要求合规，会考虑用这个模型。）

把条款原文摆出来的是另一位。

> "The current license is a mess." — nixgeek [c:51141942]
> （现在这份许可证是一团糟。）

然后 River 自己的人回了话。

> "Agreed, the current license has a bunch of issues. We&#x27;re publishing a new license today." — ibab [c:51139756]
> （同意，现在这份许可证有一堆问题。我们今天会发布一份新许可证。）

还有更省事的总结。

> "With a not-open license" — singpolyma3 [c:51141509]
> （配一份不算开放的许可证。）

以及那句追问。

> "Any reason not to use one of the many existing licenses that have already been vetted for such issues?" — singpolyma3 [c:51140576]
> （为什么不直接用那些已经被人审过这些问题、现成可用的许可证？）

### 四、2.66T 怎么跑起来：答案是基本跑不动

发布页一个字的部署要求都没提，这成了另一条主线。

> "Why do these announcements never answer questions about requirements to run? A new model is great. Getting it into peoples hands before the frontier labs gets their open weights ban codified is better." — kylehotchkiss [c:51137859]
> （为什么这些发布公告从来不回答运行要求的问题？新模型当然很好，但在前沿实验室把开放权重禁令写进法条之前把它交到人们手里更重要。）

有人当场做了 napkin math。

> "required memory (bits) ≈ parameter count x bits per parameter. 2.66T ≈ 5.32 TB at 16 bit (unquantized), 2.66 TB at 8 bit (mostly lossless quantization), or 1.33 TB at 4 bit (okayish quantization)." — vlyan [c:51138258]
> （所需内存（比特）约等于参数量乘每参数字节数。2.66T 在 16 位（不量化）下约 5.32 TB，8 位（基本无损量化）约 2.66 TB，4 位（勉强可用的量化）约 1.33 TB。）

再补一句 KV cache 也是要算的。

> "there&#x27;s also the KV cache, which can also be quantized at runtime, but the numbers vary depending on the model." — vlyan [c:51138258]
> （还有 KV cache，同样可以在运行时量化，但具体数字取决于模型。）

被问「你手头有 H200 吗」的人给出了一个更现实的答案。

> "No, they need less VRAM as only the weights which are currently active really need to be on GPU, the rest could be in system ram. But you still need multiple terabytes of system RAM and around 100GB of VRAM. If you want it to be any fast (the only option in high volume multi user API serving) you need to put the model fully in VRAM anyway." — Azantys [c:51141187]
> （不用，因为只有当前激活的权重才必须待在 GPU 上，其余可以放在系统内存里。但你仍然需要几 TB 的系统内存和大约 100GB 显存。想要它跑得快（高并发多用户 API 服务只有这一条路），还是得把整个模型塞进显存。）

这个画面被形容得很直白。

> "possible but impractical - unless running about 20 inference streams at the same time youre massively wasting GPU capacity. Its like having a highway to ride a bike on it as single user. Yet you need all that GPU HBM to do even 1 inference!" — go_elmo [c:51140465]
> （理论上可行，实际上不实用——除非你同时跑大约 20 路推理，那样你会浪费掉大量 GPU 产能。那就像为了骑自行车而修一整条高速公路。可即便只做一路推理，你也需要那一整套 GPU 显存。）

结论直接落在钱上。

> "But &quot;locally&quot; no real way to run this unless you had a crazy expensive rig, which at that point renting would be cheaper." — blinded [c:51140575]
> （但「本地」确实没法跑，除非你有一台贵得离谱的机器；到那一步，租反而更便宜。）

于是有人提醒：这本来就不是拿来本地跑的。

> "It&#x27;s not about running this locally. This is a base model. You mostly would have no reason whatsoever to run this locally, because it&#x27;s just a next token prediction machine with a lot of raw &quot;intelligence&quot; behind those predictions. It does not output much of value to someone that wants to use it for say, writing code." — potsandpans [c:51140767]
> （问题本来就不在于本地跑不跑。这是基础模型。你基本没有任何理由在本地跑它，因为它只是一台下一词元预测机，预测背后压着大量原始「智能」。对想拿它写代码的人来说，它输出的东西没什么价值。）

真要个人折腾，也有人给出了折中方案。

> "For personal usage you can get away from having only a subset of all experts loaded in memory and read the rest from fast SSD." — mikeshi42 [c:51142462]
> （个人使用的话，可以让一部分专家常驻内存，其余从高速 SSD 读。）

### 五、base model 要不要评基准

有人在评论区问的第一句话就暴露了这层困惑。

> "it&#x27;s a base model, but still would be nice to see benchmark scores?" — DoctorOetker [c:51137587]
> （这是基础模型，不过还是想看看 benchmark 分数？）

回答是往下滚。

> "They&#x27;re there, just scroll down. They are averaging +5%-10% on DeepSeek&#x27;s base." — colingauvin [c:51137693]
> （就在页面里，往下滚。他们相对 DeepSeek 的基础模型平均高 5% 到 10%。）

但看完之后，评价转向参数量与收益的比例。

> "benchmark is on the page, read it.  they compare with deepseek v4 pro base.  generally beats it 5-10 points.  I&#x27;m not sure that&#x27;s great tho for being 2.66T." — segmondy [c:51137739]
> （benchmark 就在页面上，读一下。他们对比的是 DeepSeek V4 Pro Base，整体领先 5 到 10 个点。我不确定这对一个 2.66T 的模型算不算厉害。）

而反对给 base model 打分的人，给出的理由是这类数字测不到想要的东西。

> "I&#x27;m not sure I see the point of benchmarking a base model tbh, it tells more about how much post-training synthetic data ended up in the pretraining dataset than anything." — stymaar [c:51138259]
> （说实话我不觉得给基础模型打基准有什么意义。它更多反映的是预训练数据集里混进了多少后训练用的合成数据，而不是别的。）

还有人对某个单项结果感到困惑。

> "I was confused as to why the base model scored much lower than even 30B models like Glimmer3.5" — TZubiri [c:51138006]
> （我一开始没搞明白，为什么这个基础模型的分数比 Glimmer3.5 这种 30B 的模型还低那么多。）

### 六、四个人、六十天：智能爆发还是同一套配方

「4 个人 60 天」这组数字激起的反应，比 2.66T 更大。

> "If this was really built by just 4 people across 60 days, that’s the strongest indication yet that the “intelligence explosion” is very much here to stay and only going to keep ramping up." — wolttam [c:51138483]
> （如果这真是 4 个人在 60 天里做出来的，那就是「智能爆发」会一直存在并继续加速的最强证据。）

紧接着就有人举出同类案例。

> "Prime Intellect&#x27;s pretraining team is just 3 people, and took less than 60 days from formation!" — conradkay [c:51139051]
> （Prime Intellect 的预训练团队只有 3 个人，从组建到出结果不到 60 天。）

但立刻有冷水。

> "They say it was built in 60 days. AA hasn’t even been down that long, so I don’t know why you would not assume they trained on the same data everyone else did." — fn-mote [c:51139063]
> （他们说 60 天做出来。Artificial Analysis 到现在都没上线那么久，所以我不知道你凭什么认为他们没有和大家一样用同一批数据训练。）

数据来源的问题也被摆上台面。

> "I wonder where they got their pretraining corpus from.  Presumably not by buying it from Anna’s Archive…" — amluto [c:51137916]
> （我想知道他们的预训练语料是从哪来的。大概不是从 Anna's Archive 买的吧……）

技术派给出的判断更接近「大家都在跑同一个脚本」。

> "That&#x27;s the thing with these companies, they&#x27;re just running a python script which is the same as everyone else&#x27;s. The hard part is getting the hundreds of millions of dollars of hardware." — MisterMunchkin [c:51138845]
> （这些公司就是这样，它们跑的是一个和所有人一样的 python 脚本。难的是拿到那几亿美元的硬件。）

至于公司名字本身，评论区还挖出了一个科幻出处。

> "Is their company named after the superintelligent AI in the novel <i>The Metamorphosis of Prime Intellect</i> by Roger Williams?" — schoen [c:51139114]
> （这家公司是不是以 Roger Williams 的小说《The Metamorphosis of Prime Intellect》里那个超级智能命名的？）

结论则被说成了某种警告。

> "Best example I&#x27;ve seen of &quot;Don&#x27;t create the Torment Nexus&quot;" — rpmisms [c:51139212]
> （我见过「别造出折磨 Nexus」最好的例子。）

### 七、用 traces 换免费模型的生意

还有一条线其实和发布页无关，而是评论区里反复出现的 River Pilot 条款：免费用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，条件是分享你的 model traces。

> "That is a very interesting proposal, I figure many people (me included) will take it. Just having it known and out there means I get to consciously decide what traces I want to give to this company, and there are still conversations that I am ok to handover because the value of having the work done for me is better while not invading my privacy..." — knhash [c:51138264]
> （这是个非常有意思的提议，我想很多人（我也算）会去接受。光是它被摆出来，我就能有意识地决定要交给这家公司哪些 traces，而且仍有一些对话我愿意交出去——因为活儿替我干完的价值更大，同时不侵犯我的隐私……）

开源开发者里的接受度更高。

> "I’m happy to share all my traces for the mostly open source development I do. Wish there was a service you could attach to coding harnesses that would dump your traces for selected projects in an online warehouse for anyone to use." — chorizo [c:51138455]
> （我乐意分享我做的大部分开源开发的全部 traces。真希望有个服务能挂到编码 harness 上，把选定项目的 traces 倒进一个线上仓库，谁都能用。）

但「trace 到底包含什么」并没有定论。

> "All tokens - conversation, chain-of-thought, tool calls, file contents (the ones the model interacts with), etc." — judge2020 [c:51141362]
> （所有 token——对话、思维链、工具调用、文件内容（模型交互到的那些）等等。）

于是隐私问题浮上来：密钥和凭据会不会被剥掉。

> "In sharing traces is it expected there will be at least an attempt at stripping keys&#x2F;creds&#x2F;pii should they appear? Or is it typically anything goes, use at your own risk." — kylecazar [c:51141554]
> （分享 traces 的时候，会不会至少尝试剥掉里面出现的密钥／凭据／个人身份信息？还是说通常就是什么都拿走，你自己负责？）

关于「数据该不该属于公司」的辩论则更老派。

> "I don&#x27;t see much reason to respect licenses of LLMs, whether &quot;open&quot; or not. It&#x27;s not their data, they don&#x27;t get to own it any more than you do just because they compressed it a bit." — seba_dos1 [c:51138412]
> （我看不出有什么理由要遵守 LLM 的许可证，不管「开放」与否。那不是他们的数据，他们没有因为压缩了一下就比你有更多的所有权。）

还有一种更技术化的框架：把 traces 当成一件独立作品。

> "There&#x27;s some threshold where the work you&#x27;ve done on the data collection becomes transformative enough to be its own thing. You could argue where is it exactly, but it still applies somewhere between: phone book, internet search index, LLM, news article, Flightradar24 information, Bloomberg terminal." — viraptor [c:51138533]
> （存在某个门槛，过了这条线，你在数据收集上做的工作就 transformative 到足以自成一件事。门槛具体在哪可以争，但它确实落在某处：电话簿、互联网搜索索引、LLM、新闻文章、Flightradar24 的信息、彭博终端。）

而把 traces 当成工业原料的那位，指出了共享硬件上的死结。

> "All users you want to run on the same GPUs would need to be running the same model (sharing the same weights in GPU RAM). N users running N different models doesn&#x27;t solve the problem. So &quot;hardware isolation&quot; is not going to work, the isolation needs to be done at a higher level." — creato [c:51141692]
> （你想让所有用户共用同一批 GPU，那就必须让他们跑同一个模型（共用同一份 GPU 显存里的权重）。N 个用户跑 N 个不同的模型解决不了问题。所以「硬件隔离」行不通，隔离得在更高的层面做。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 2.66T 不是最大的开放权重 | Bolwin | Kimi K3 与 K3.1 都是 2.8T |
| 更大的还有 M4 | pcthrowaway | MiniMax M4 2.74T，闭源那批多半也都过 2T |
| 页面自己就写了 | tyingq | Kimi K3.1 Pro 2.78T / 104B |
| M4 快发布了 | NitpickLawyer | ModelScope 上挂着倒计时页面 |
| 参数量像代码行数 | cyanydeez | 是门槛，不是质量指标 |
| 这个指标可以被做出来 | TZubiri | 第一反应就是怀疑 |
| 对照组太老 | vintermann | DeepSeek 之后就没再放基础模型 |
| 但这条法则没破产 | drob518 | 参数量是代理统计量 |
| 又一份不开放的许可证 | JoshTriplett | 还是为了打广告 |
| 问题在「做个好人」那条 | singpolyma3 | 广告条款反而不是问题 |
| 合规公司不会用 | ericpruitt | 想合规就不会考虑这个模型 |
| 现在这份许可证一团糟 | nixgeek | 第 11 条才是要命的地方 |
| River 自己认了 | ibab | 我们今天会发一份新许可证 |
| 为什么不用现成许可证 | singpolyma3 | 那些早就被人审过 |
| 公告从不写运行要求 | kylehotchkiss | 在禁令写进法条前先拿到手更要紧 |
| 内存要 5.32 TB | vlyan | 8 位 2.66 TB，4 位 1.33 TB |
| 显存约 100GB，系统内存几 TB | Azantys | 想快就得整个塞进显存 |
| 像为骑自行车修高速公路 | go_elmo | 跑 20 路推理才不浪费产能 |
| 到那步租更便宜 | blinded | 除非你有一台贵得离谱的机器 |
| 本来就不是拿来本地跑的 | potsandpans | 它只是一台下一词元预测机 |
| 个人可以只常驻部分专家 | mikeshi42 | 其余从高速 SSD 读 |
| 先问 benchmark 在哪 | DoctorOetker | 基础模型也想看分数 |
| 往下滚就有 | colingauvin | 相对 DeepSeek 基础模型高 5% 到 10% |
| 领先 5 到 10 点不算多 | segmondy | 对 2.66T 而言 |
| 基础模型打基准没意义 | stymaar | 更多反映预训练里混了多少合成数据 |
| 分数低过 30B 模型 | TZubiri | 一开始完全没搞明白 |
| 4 个人 60 天 = 智能爆发 | wolttam | 还在继续加速 |
| Prime Intellect 3 个人 | conradkay | 从组建到出结果不到 60 天 |
| 60 天说明数据也一样 | fn-mote | AA 都没上线那么久 |
| 语料从哪来 | amluto | 大概不是从 Anna's Archive 买的 |
| 大家跑的是同一个脚本 | MisterMunchkin | 难的是那几亿美元硬件 |
| 名字来自那本小说 | schoen | 《The Metamorphosis of Prime Intellect》 |
| 别造出折磨 Nexus | rpmisms | 最好的例子 |
| 用 traces 换免费模型可行 | knhash | 可以有意识地决定交哪些 |
| 开源开发愿意全交 | chorizo | 希望有服务自动倒进公共仓库 |
| trace 包括思维链和文件内容 | judge2020 | 所有 token |
| 密钥凭据会不会被剥 | kylecazar | 站点上找不到说明 |
| 凭什么要守 LLM 的许可 | seba_dos1 | 那不是他们的数据 |
| 数据收集到一定程度自成一件作品 | viraptor | 从电话簿到彭博终端 |
| 共享 GPU 上的隔离无解 | creato | 得在更高层面隔离 |

## 总体情绪

这帖最有意思的地方，是三种情绪同时在场，而且彼此不打架。

一层是兴奋，而且兴奋点不在模型上，在「成本」上。138 万 GPU 小时、750 万美元、四个人、六十天——这组数字被反复拆开读，因为它们把「训一个前沿级基础模型」这件事的价格锚点整个挪动了。发布页顺手做的稀疏度对照表（River 1,536 个专家 top-16、50.4 倍稀疏、零稠密层、57.3% MFU，对面是 Kimi K3.1 Pro 的 26.9 倍、DeepSeek-V4 的 32.7 倍、公开 MoE 普遍的 10 到 35 倍）也成了讨论的锚点之一。有人把这解读成智能爆发在继续，有人解读成「大家跑的是同一个 python 脚本，难的只是拿到那几亿美元硬件」，两种读法指向同一组事实。

第二层是泼冷水，而且集中在两个地方。一个是参数量：2.66T 只是门槛不是质量，页面上跟 Kimi、Inkling 的差距在多数项上只有 5 到 10 个点，而对照组是 DeepSeek 早已不再更新的老基础模型。另一个是可用性：2.66T 在 16 位下要 5.32 TB 内存，8 位 2.66 TB，连本地跑起来的门槛都够不着——于是「下载权重」这件事对绝大多数人等于一句空话。对 base model 打多少分也在这里被说穿：给 base model 排名，更多测的是预训练数据里混了多少后训练合成数据。

第三层是最容易被当成花边、其实最要紧的一条：许可证。这份「宽松许可」要求使用者「做个好人」，评论区当天就翻出了 IBM 的 JSON 许可证做类比，并给出了「想合规的公司根本不会用」这个判断。River 自己的人随后承认许可证有问题、当天要换一份。对照组的说法也来自评论区：Inkling 等另外几个真正的开放模型走的是 Apache-2.0。这条线和「2.66T 有多大」其实是同一个问题的两面——发布页想主张的是「美国自己的、比闭源更好的开放权重模型」，而评论区追问的是：一个限制使用方式的权重，算不算开放？

最后是那个被单独拎出来讨论的交易——用 model traces 换免费调用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash。有人觉得这是有意识的数据交换，有人立刻问密钥和凭据会不会被剥掉，有人索性说「凭什么要守 LLM 的许可」，也有人指出在共享 GPU 上做硬件隔离根本无解。没人给出一致的答案，但把「谁拥有你的推理痕迹」这件事摆到了台面上——而这恰恰是发布页里唯一没有出现的一个问题。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | River-1-Base: 2.66T-parameter open-weight model（HN 主帖，731 分 / 175 条原始评论） | <https://news.ycombinator.com/item?id=51136885> |
| 2 | Introducing River-1-Base（主帖外链，River AI 官方发布页，2026-12-31） | <https://river.ai/river-1-base> |
| 3 | River-1-Base 权重（Hugging Face，River Open Model License） | <https://huggingface.co/riverai-org/River-1-Base> |
| 4 | River Pilot（评论区反复引用的免费模型换 traces 条款所在页，Apache-2.0 开源） | <https://river.ai/pilot> |
| 5 | Prime Intellect 预训练团队（评论中用作「3 个人 / 不到 60 天」对照案例） | <https://www.primeintellect.ai/pretraining> |
| 6 | IBM and the JSON license（评论区用作许可证类比的 HN 帖，4762107） | <https://news.ycombinator.com/item?id=4762107> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 731 分 / 175 条原始评论，归档入库 100 条，来自 81 个不同账号，评论时间 2026-12-31 19:25 至 2027-01-01 04:36 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖外链于 2026-12-31 21:14 UTC 抓取入库，因抓取器 8000 字符上限在「3:1 混合注意力与原生 100 万上下文」一节中途截断；本文另按同一路径取回完整发布页正文，核对架构规格、系统工程、评测、后训练 API 与许可证各节数据。文中关于 2.66 万亿总参数与 528 亿激活参数、50.4 倍稀疏、1,536 专家 top-16、62 层无稠密层、8,192 与 4,096 维、46 层滑窗 GQA 与 16 层 Projected MLA、每 token 576 字节 FP8 KV 缓存与 14.2 倍缩减、约 235B Engram 记忆、4.96 TiB 与 254 分片 checkpoint、μP 漂移指数 −0.0035、Polar Express 休眠率下降 40 到 70 倍、复活 269.6B 参数与休眠率 18.0% 至 8.8%、16K／262K／1M 课程与 14.05T／1.19T／178B token、2,304 张 GB300 与 57.3% 及 57.7% MFU、97.7% 与 99.7% goodput、138 万 GPU 小时与 750 万及 600 万美元、1.30 倍与 1.92 倍、1.38 倍至 1.08×、51 毫秒与 1.55 秒、544,577 步与两次比特翻转、22.3 TB 与约 500 毫秒，以及评测表格中的各项 bits per byte、SWE-bench 59.91% 与 44.40%、Aider Polyglot 50.22% 与 48.44%、MATH 82.18% 与 71.24%、GPQA Diamond 57.07% 与 51.52%、MMLU-Pro 74.34% 与 71.98%、LongBench-v2 58.33% 与 45.83%、以及 +16.0／+20.4／+8.6／+6.6 pp 等具体数字，均取自该发布页原文，系 River AI 官方自述，本站未独立复现其评测，也未独立核实其训练语料来源、所用数据与硬件规模。

文中关于许可协议条款的描述转述自评论区读者对发布页许可证文本的阅读，其中第 11 条「River's Acceptable Use Policy」的具体措辞以评论者所引为准；发布方代表在评论区表示当天会另发一份新许可证，本站未获得该新许可证文本，亦未核对其内容。文中关于 model traces 换免费调用的条款转述自 River Pilot 页面与评论区引用，其适用条件以官方条款为准，本站未核实其数据处理方式与凭据脱敏情况。

文中所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
