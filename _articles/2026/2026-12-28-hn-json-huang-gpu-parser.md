---
layout: post
title: >-
  JSON Huang：GPU 解析 JSON 的第一步——三状态有限状态机、monoid 与一次前缀扫描
date: 2026-12-28
hn_id: 51075712
categories: [articles]
excerpt: >-
  把「这个字节是不是在字符串里」写成三个状态之间的转移函数，再用一次 Brent–Kung 前缀扫描在 GPU 上算完，
  核心代码四行。437 分、85 条评论的 HN 热帖里，争议不在算法：PCIe 往返一次，小 JSON 就白折腾；
  全场唯一的硬数据是别人贴的 3.48 GB/s 对 131 GB/s，作者自己的 simdjson 基准还在后面几篇。
tagline: >-
  名字先赢一半：JSON Huang。算法那一半，还锁在作者没发的那张基准表里。
---

> 来源：HN 讨论主帖 [JSON Huang: an algorithm for parsing JSON on GPUs](https://news.ycombinator.com/item?id=51075712)（归档时 437 分 / 85 条评论，2026-12-27 16:51 UTC 上线），原文是 chunkofcoal.com 的《JSON Huang: an algorithm for parsing JSON on GPUs — Part 1: maps, monoids, and prefix scans》，作者 friendlymatthew，2026-12-27 发布。
>
> 归档快照：主帖与评论于 2026-12-28 00:42 UTC 入库，入库 88 条评论（主帖记录原始 85 条），评论时间落在 2026-12-27 17:30 至 2026-12-28 00:31 UTC。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，未跨段落，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

帖子是《JSON Huang: an algorithm for parsing JSON on GPUs》的第一部分，副标题 "Part 1: maps, monoids, and prefix scans"，作者是 GitHub 用户 friendlymatthew，12 月 27 日发在自己的博客 chunkofcoal.com。他在编者按里先认了个怂：已经收到很多「为什么不和 simdjson 对比」的请求，他正在本地努力让这个解析器在原始吞吐和能效上都超过 simdjson，「而且看起来相当有希望（我保证）」；为了指导优化，他用 `graph.profile()` 看计算图每个阶段吃掉多少 GPU 时间。计划是每个阶段写一篇，后面再写优化、profiling 和与 simdjson 的基准。顺便，他也在推销自己的 Rust 库 `pleasant`——把 Rust 迭代器的写法搬到 GPU 上。

问题出在解析是个看着串行的活。作者举的例子是 `["hello, world", 28]`：这串里有 2 个逗号，但只有第二个分隔两个值。给每个逗号派一个 GPU 线程，两个线程看到的是同一个字节，却各自需要知道「前面发生了什么」才能判断自己是不是在字符串里。Raph Levien 把这类问题叫 "humblingly parallel"，作者自称 "blushingly parallel"。目标是把字节序列变成一条 tape——扁平数组，装着 JSON 的所有 token（字符串、数字、true/false/null 和 `{ } [ ] : ,`）。整个算法 6 步：先判断每个字节是否落在字符串里，再靠邻居找出 token 的起止，再算嵌套深度，再用深度反查所属的括号或花括号，然后组装 tape，最后按 RFC 8259 的语法验证。第一步就是那个有限状态机，状态只有三个：Outside、Inside、Escaped。

背景铺垫是 GPU 的 SIMT 模型——你以「一个线程」的视角写 shader，几千个线程跑同一份代码，线程编成 workgroup，靠共享内存和 barrier 协作。两个并行原语：map（每个元素独立算）和 prefix scan（算前缀累积，比如前缀和 [1,2,3,4,5] → [1,3,6,10,15]）。前缀和看着天生串行，但用 Brent–Kung 的归约树可以拆成 up-sweep 和 down-sweep 两趟：1 到 8 求和的例子一共 11 次加法、5 轮并行，总工作量 O(n)、并行深度 O(log n)，作者称之为 work-efficient——和串行扫描的工作量渐近相同。

关键的一步是：前缀和其实几乎不依赖「加法」本身，只要结合律（作者记成「括号不要紧」）和单位元（他举的例子是《谍影重重》海报，"the Bourne Identity"）就够了。这两条把并行前缀扫描推广到一整类代数结构——monoid。原文列了四个例子：整数加 0、整数乘 1、布尔或 false、字符串拼接接空串。工程上的意义是：一次 work-efficient 的并行前缀扫描写好，对任意 monoid 都能复用。

回到字符串识别。最朴素的做法是把引号映射成 1、其他映射成 0，然后求前缀和——某个字节前面如果有奇数个引号，它就在字符串里。这招在遇到转义引号之前都对。原文的杀手例子是 `["6\"", 28]`：逗号前面数到 3 个引号，于是那个真正分隔两个值的逗号被当成了字符串内部，从中间那个引号起后面全错。解决办法是把状态机本身变成可复合的代数：给每个字节配一个转移函数 f_b : S → S（S = {outside, inside, escaped}）；字节只分三类（引号、反斜杠、其他），所以一个转移函数只要记三个出口状态（from_outside / from_inside / from_escaped）。代价是每个线程多算一点冗余——它不知道自己的真实来向状态，干脆三种来向各算一遍。

然后是最漂亮的收尾：一个字节序列的转移函数，就是各字节转移函数的复合；而函数复合是结合的（不交换，但按输入顺序应用就没问题），单位元是恒等函数 id(s) = s——于是「所有字节序列的转移函数」在复合下构成一个 monoid。对这串转移函数做一次 exclusive prefix scan：p_i = f_{i-1} ∘ … ∘ f_0，真实来向状态 s_i = p_i(outside)（文档总是从字符串外开始）。整件事在 `pleasant` 里长这样：

```rust
let string_state = input
    .iter()
    .map(transition)
    .exclusive_prefix_scan(ComposeTransitions)
    .map(|prefix| prefix.from_outside);
```

对 `["6\"", 28]`，输出缓冲区是 0 0 1 1 2 1 0 0 0 0 0，作者解读为：E I O——第一个引号被转义，第二个闭合字符串，逗号真的分隔了两个数组元素。原文最后说，这套办法跟 JSON 没关系：任何确定性有限状态机的转移函数在复合下都是 monoid，代价只是状态空间越大、函数的表示与复合越贵，3 个状态挺划算。下一篇预告：用字符串状态找 token 边界，再引入一个新原语 stream compaction。

## 讨论焦点

### 名字先赢了一半

标题里的 "Huang" 一半指黄仁勋，一半是「JSON + 人名」的命名梗。评论区第一条就在问这个：

> "Ok, the name, is that a play on Jensen Huang?" — gmmachine [c:51076103]
> （这名字是在玩黄仁勋的梗吗？）

立刻有人要求续杯：

> "Now do an ASN.1 parser called Alice Huang." — tedchs [c:51076149]
> （那再来一个 ASN.1 解析器，叫 Alice Huang。）

名字本身被单独抬了一票：

> "the name itself deserves my upvote" — nasso_dev [c:51076138]
> （光这个名字就值我一票。）

还有人想把这个系列做成名人堂：

> "It would be funny to continue the theme with all the famous JSONs with each one taking on the personality of their namesake: Bateman, Statham, Voorhees, etc. I know I&#x27;ve run into some JSON files that I swear were trying to kill me" — dylan604 [c:51077543]
> （要是这个系列把那些有名的 JSON 按同名人设续下去，会很好笑：Bateman、Statham、Voorhees 之类。我遇到过一些 JSON 文件，总觉得它们在试图杀我。）

也有把主题拧回原点的反讽：

> "A missed opportunity for this algorithm to be not very faithful." — zeroq [c:51077405]
> （这个算法没能做到「不忠实」，可惜了。）

作者本人那套自嘲式的文风（自称「a chunk of coal」，把单位元比作《谍影重重》海报）也被接住了：

> "I used to use a little JSON library called Bourne actually! And well, GPUs are also von Neumann architecture ;)" — pixelpoet [c:51076508]
> （我以前还用过一个叫 Bourne 的 JSON 库呢！另外，GPU 也是冯·诺依曼架构 ;)

### 真正的对手不是 simdjson，是 PCIe

第一波反对意见只有一个词：搬数据。bob1029 先算了一笔账：

> "Fun name but the latency of communication with the GPU ruins this idea for most JSON documents. Even if the GPU can do it instantly you&#x27;d need documents beyond 10kb in size for this show uplift." — bob1029 [c:51076204]
> （名字是好名字，但跟 GPU 通信的延迟会让这个想法对大多数 JSON 文档失效。就算 GPU 瞬间算完，你也得要 10kb 以上的文档才划算。）

nvme0n1p1 把开销说成一道算术题：

> "By overhead GP means the cost of moving data to&#x2F;from the GPU. If it takes 5ms just to send your 500 byte buffer to the GPU, it doesn&#x27;t matter how fast the actual parsing is, you&#x27;ll never come out ahead." — nvme0n1p1 [c:51076575]
> （所谓开销，主要指数据搬进搬出 GPU 的成本。要是光把 500 字节的缓冲区送进 GPU 就要 5ms，解析本身多快都没用，你永远赚不回来。）

resarytrew 把它改写成一道可验证的题：

> "For small documents, GPU is unlikely to help: the overhead costs will eat up all the gains. It’s more interesting to see where the threshold lies for large files and batches, especially if the result remains on the GPU. Without measurements that take data transfer into account, this is still a nice demonstration of parallel scan (and a great name)." — resarytrew [c:51076317]
> （小文档上 GPU 大概帮不上忙：开销会吃掉全部收益。更有意思的是阈值在哪——大文件、批量，尤其是结果能留在 GPU 上的时候。在把数据传输算进去的测量出来之前，这仍然是一个漂亮的并行扫描演示（外加一个 great name）。）

反驳立刻到位：谁说一定要一次送 500 字节？

> "Yeah, you obviously don’t try to process 500 bytes at a time on a massively parallel processor. You buffer the streaming data a bit and send a big batch. If the stream is big enough it won’t take long to fill the buffer." — oivey [c:51076674]
> （你当然不会在超大并行处理器上一次处理 500 字节。你可以缓冲一小段流式数据，然后发一个大批次。流够大的话，填满缓冲区花不了多久。）

硬件层面的解法是统一内存：

> "With nvlink or unified memory you can reach transfer rates similar to main memory access." — amelius [c:51076688]
> （用 NVLink 或者统一内存，传输速率能接近主存访问的速度。）

cmrdporcupine 说得更实在：

> "There are really quite a few machines now that have integrated memory where GPU and CPU share the same memory, and it makes things like this quite compelling... even if the bandwidth on that memory is usually lower." — cmrdporcupine [c:51078331]
> （现在确实有不少机器是集成内存，GPU 和 CPU 共用同一块内存，这让这类东西变得相当有吸引力……哪怕那块内存的带宽通常低一些。）

最狠的一刀来自 octoberfranklin：数据根本到不了 VRAM 里。

> "Yes but nothing <i>generates</i> JSON in VRAM at gigabyte&#x2F;sec speeds." — octoberfranklin [c:51079178]
> （是啊，但没有任何东西能以 GB/秒的速度在 VRAM 里「生成」JSON。）

> "The only way you end up with JSON in VRAM is (a) you copied it there or (b) an LLM generated it at speeds that a 386 could parse." — octoberfranklin [c:51079178]
> （JSON 出现在 VRAM 里只有两种可能：(a) 你把它拷进去了；(b) 一个 LLM 用 386 都能解析的速度生成它。）

DoctorOetker 把这个二分法拆了：fuzzer 就能造 JSON，而且「在 GPU 上生成」不等于「LLM 生成」。

> "why wouldn&#x27;t a fuzzer be capable of generating JSON at GB&#x2F;s speeds?" — DoctorOetker [c:51079454]
> （为什么 fuzzer 不能以 GB/秒的速度生成 JSON？）

> "You are <i>pushing</i> theorems without proof." — DoctorOetker [c:51079454]
> （你这是无凭无据地强推命题。）

### 全场唯一的硬数据：3.48 GB/s 对 131 GB/s

带具体数字的实测来自 StringZilla 的作者 ashvardanian。他的库 v6 RC 同时有 SIMD CPU 与 GPU（NVIDIA、AMD、Apple）后端，他自己的 UStore 引擎用它把行式自由格式 JSON 经 io_uring/SPDK/cuFile 搬进 GPU 常驻内存，解析成列再暴露成 Apache Arrow 容器。他贴的 StringWars 在 GH Archive 数据上的数字是：

| | JSON Pointer | JSONPath |
|---|---|---|
| Intel Granite Rapids（1 核） | 3.48 GB/s | 1.40 GB/s |
| NVIDIA RTX PRO 6000 Blackwell（188 SM） | 131.00 GB/s | 16.00 GB/s |

> "Some numbers from StringWars [2] on GH Archive data, in GB&#x2F;s:" — ashvardanian [c:51077113]
> （下面是 StringWars 在 GH Archive 数据上的数字，单位 GB/秒：）

> "Both benchmarks locate matching spans for 3 paths in a single pass, the latter involving wildcards, recursive descent and filters. That&#x27;s <i>excluding</i> data transfers." — ashvardanian [c:51077113]
> （两个基准都是单次扫描定位 3 条路径的匹配区间，后者还带通配符、递归下降和过滤。这是<i>不含</i>数据传输的。）

SIMD 那一侧的数字也在同一段讨论里：simdjson 号称 5GB/s 的解码速度，而 PCIe 开销基本让阈值够不着。

> "i doubt you&#x27;ll ever hit this threshold in real world scenarios if at all due to the pcie overhead. simdjson claims 5GB&#x2F;s of decode speed." — blaaarg123 [c:51076815]
> （因为 PCIe 开销，现实场景里你恐怕永远碰不到那个阈值——如果能碰到的话。simdjson 号称解码速度 5GB/s。）

有人直接问了那句该问的：

> "How much faster is this than just using SIMD ops?" — pmarreck [c:51076751]
> （这比直接用 SIMD 指令快多少？）

同一思路的 CPU 侧实践也有人在做：

> "very cool! i have a conceptually similar set of tools that let me hit roughly 1gb&#x2F;s parsing speeds for decoding json, cbor and step cad files." — carterschonwald [c:51079209]
> （很酷！我有一套思路相近的工具，解码 json、cbor 和 step cad 文件能跑到大约 1gb/s 的解析速度。）

而「GPU 上读 JSON」这件事本身早就有人做过了：

> "just in case people were not aware, nvidia&#x27;s cudf (i.e. gpu dataframes) has had a json reader for a while" — winwang [c:51077237]
> （以防有人不知道，NVIDIA 的 cuDF（GPU dataframe）早就有 JSON reader 了。）

### 什么时候 GPU 才对：批量，不在延迟路径上

真要用，什么时候用得上？评论里给出的场景有一个共同点：数据本来就是成堆的，而且不在乎单条的延迟。

NDJSON 可以打包：

> "True for single docs. For NDJSON, you could pack lines into one buffer and reset the string state on raw newlines so a bad quote stays contained." — bitmask7 [c:51076680]
> （对单个文档成立。NDJSON 的话，可以把多行打包进一个缓冲区，遇到裸换行就重置字符串状态，这样一个坏引号的影响范围就关住了。）

API 服务器攒批：

> "You could even use it for API servers by coalescing all JSON inputs within 500ms to 1000ms, and sending the batch to the GPU." — true_religion [c:51078708]
> （甚至可以用在 API 服务器上：把 500ms 到 1000ms 内的所有 JSON 输入合并起来，攒成一批送给 GPU。）

吞吐还是延迟：

> "Highest throughput, or lowest latency? I think you&#x27;d have a chance with highest throughput, maybe, using the gpu, but probably not latency." — bagels [c:51079046]
> （追求最高吞吐，还是最低延迟？我想用 GPU 或许在最高吞吐上有点机会，但在延迟上恐怕不行。）

本地 LLM 应用里那段闲置的 GPU 也能顺带用上：

> "Also, the GPU sits idle even with an LLM loaded if it&#x27;s not inferencing. For local LLM apps, there&#x27;s actually down-time on that GPU that could also be leveraged." — senor_digimon [c:51076353]
> （另外，就算 LLM 已经加载好，只要不在推理，GPU 就是闲着的。对本地 LLM 应用来说，那台 GPU 确实有闲置时间可以用。）

最扎心的追问来自 localix，他要的正是那两个还没公布的数字：

> "When you get to the simdjson benchmarks, will the throughput and energy numbers include copying the data to the GPU and the results back? It would also be useful to see the document size where the GPU starts to win." — localix [c:51078060]
> （等你做 simdjson 基准的时候，吞吐和能耗的数字里会包含把数据拷进 GPU、再把结果拷回来的开销吗？另外，能看到 GPU 从多大的文档开始赢，也是有用的。）

dotancohen 补了一层隔离性顾虑，最后还是给了一个漂亮的收束：

> "I just don&#x27;t see the real world use case. That said, many interesting technologies did not have a use case, but rather paved the way for other things to come later. With that in mind, I do believe that while parsing JSON on the GPU is worthless, the lessons learned while developing techniques to parse JSON on the GPU may be priceless." — dotancohen [c:51079866]
> （我看不出真实场景下的用武之地。不过话说回来，很多有趣的技术一开始也没有使用场景，而是给后面的东西铺路。想到这点，我确实相信：在 GPU 上解析 JSON 这件事本身没什么价值，但为了在 GPU 上解析 JSON 而摸索出的那些技术，可能价值连城。）

### 这更像一份教材，而不是一个产品

SoftTalker 一句话就把定位说清了：

> "I didn&#x27;t read this as being offered as anything practical, more just a fun way to apply a parallel approach to something that&#x27;s normally done sequentially, and a simple teaching example of something that can be generalized." — SoftTalker [c:51077057]
> （我没把它当成一个要用的东西来读，更像是把并行方法用在一件通常串行处理的事情上的有趣玩法，一个可以推广开来的简单教学例子。）

> "I actually, finally got an idea of what a monoid is from reading this. Seems like he&#x27;d make a good Professor of Logic at the University of Science." — SoftTalker [c:51077057]
> （我读这篇，终于真正搞懂了 monoid 是什么。他大概能去「科技大学」当个逻辑学教授。）

ncruces 说他来这里就是为了读这种东西：

> "This is the kind of stuff I come here to read, and I liked it." — ncruces [c:51077686]
> （这正是我来这儿读的东西，我很喜欢。）

halflife 补上了前缀扫描那一课：

> "This is a very good explanation of prefix sum, for parallel computation, which I never knew about. And applying it to monads for a state machine is pretty cool!" — halflife [c:51078625]
> （这是我对并行前缀和非常好的解释，我以前完全不知道这东西。把它用到状态机的 monad 上也很酷！）

aetherspawn 夸的是另一件事：

> "I love that you used real computer science for this, and that the result was like 20 lines of code." — aetherspawn [c:51079879]
> （我就喜欢你用真正的计算机科学来做这件事，而且结果只有二十行代码那么长。）

不认同的也有，而且说得很硬：

> "I am sad this project needs to exist..." — londons_explore [c:51079166]
> （这个项目的存在让我很难过……）

> "If something is performance critical and many gigabytes, it probably should have used some kind of packed binary format in the first place..." — londons_explore [c:51079166]
> （如果某样东西对性能至关重要、而且是几十 GB 量级，那它一开始就该用某种打包二进制格式……）

johnnyanmac 则怀疑作者是遇上了什么怪物：

> "I&#x27;m a bit afraid of what kind of demon scripts this developer encountered to have a need to throw a GPU at it." — johnnyanmac [c:51076679]
> （我有点害怕，得遇上什么恶魔脚本，才需要往上面扔 GPU。）

### 从 work-efficient 跑到劳动报酬：一条彻底跑题的支线

zackmorris 从 Amdahl 定律出发，一路把话题推远了：

> "However, the equation hand-waves away what sequential fraction means. Sometimes a data transformation can vastly reduce the sequential fraction to some small number that makes seemingly sequential algorithms (like JSON parsing) highly paralellizable." — zackmorris [c:51077610]
> （可是这个式子把「串行占比」到底指什么给糊弄过去了。有时候一次数据变换能把串行占比压到一个很小的数，从而让看似串行的算法（比如 JSON 解析）高度可并行。）

> "I didn&#x27;t know that &quot;work-efficient&quot; is the term for that when the workload becomes a roughly constant multiple of a sequential scan, even for large data." — zackmorris [c:51077610]
> （我以前不知道，当工作量变成串行扫描的常数倍时（哪怕数据很大），这个说法叫 work-efficient。）

再往后就是「转译设计文档的工作在 AI 时代价值趋零」「还该不该围绕劳动报酬来组织经济」「把人整体拉高教育水平（Star Trek）还是继续留在无知里（Star Wars）」。sublinear 一句话把跑偏的支线精准切了回去：

> "Of course Amdahl&#x27;s law doesn&#x27;t apply! You&#x27;re changing the task being measured. You&#x27;re conflating &quot;how quickly can I get to the desired results?&quot; with &quot;how quickly does this task run?&quot;." — sublinear [c:51077896]
> （Amdahl 定律当然不适用！你在改被测量的任务本身。你把「我能多快拿到想要的结果」和「这个任务跑起来有多快」混为一谈。）

TheJoeMan 接着这根线往经济哲学里走了半步：

> "I was following your analysis in the beginning, but it took a weird turn with “whether it makes sense to continue organizing economies around labor compensation”." — TheJoeMan [c:51077741]
> （我一开始是在跟着你的分析看的，但到「是否还应该围绕劳动报酬来组织经济」这里，话题拐了个奇怪的弯。）

BoiledCabbage 反驳了他：

> "Fair markets must be enforced - they are not, never have been and never will be a natural state." — BoiledCabbage [c:51078148]
> （公平市场必须靠强制维持——它不是自然状态，从来不是，也永远不会是。）

### 文本本身：像 Claude 写的，还有两处硬伤

后半场的话题转向了作者自己的行文。PopsicleOrpheus 点名了那句被引用最多的句子：

> "I understand using Claude or GPT or whatever to polish text, we all do that to speed things up, but certain sentences are unreadable... &#x27;Both threads see exactly the same byte, and yet each needs to know what came before it to determine whether it’s inside a string.&#x27;" — PopsicleOrpheus [c:51078588]
> （我理解用 Claude 或者 GPT 之类润色文字，大家都是为了提速，但有些句子真的没法读……「两个线程看到的是同一个字节，可每个都得知道自己前面是什么，才能判断它在不在字符串里。」）

true_religion 的遭遇更具体：

> "I used to have the same issue with creative writing before I defined a personal style. Every short story I wrote would be in the style of the last book I read." — true_religion [c:51078737]
> （在我定义好自己的个人风格之前，写创意写作时我也有同样的毛病：我写的每一篇短篇，风格都跟着最近读的那本书走。）

于是有人回了一句更不留情面的：

> "my friend, the post you&#x27;re responding to is obvious LLM slop, the LLM does not and cannot care about your opinions" — 12_throw_away [c:51077084]
> （朋友，你回复的那条帖子明显是 LLM 垃圾，LLM 不会也不可能在乎你的意见。）

quasiperson 替原文辩护：那句话其实完全讲得通。

> "Two GPU threads both see the same byte, that is they both see a comma. However, they both need to see the preceding bytes to determine if that comma is inside or outside of a string." — quasiperson [c:51079463]
> （两个 GPU 线程看到的是同一个字节，也就是说都是同一个逗号。但它们俩都需要看前面的字节，才能判断这个逗号在字符串里还是不在。）

作者本人 matthewmatthew 也在评论区露了面——他把自己的编者按原样贴了一遍，并在下面回了一句：

> "good lord" — matthewmatthew [c:51077713]
> （天哪。）

技术细节上还有一处挑错：转义不止反斜杠加一个字符。

> "The explanation of JSON escapes misses that unicode escapes exist, which are multiple characters following a single backslash (\uXXXX)" — LoganDark [c:51078889]
> （关于 JSON 转义的解释漏了 unicode 转义的存在——反斜杠后面跟的是多个字符（\uXXXX）。）

codenaught 认为这不影响算法本身：

> "Unicode escapes are not relevant for doing inside&#x2F;outside string determination.  They only need to be distinguished when verifying the string or interpreting its contents." — codenaught [c:51079024]
> （做「在/不在字符串」的判定时，unicode 转义无关紧要。只有在校验字符串或解释其内容时才需要区分。）

LoganDark 澄清自己挑的是另一处：

> "Yes, I just didn&#x27;t expect the article to claim that all escapes are single bytes." — LoganDark [c:51079403]
> （是的，我只是没想到文章会声称所有转义都是单字节。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 名字本身值一票 | nasso_dev | 光 JSON Huang 这个名字就值一票 |
| PCIe 往返吃掉一切 | nvme0n1p1 | 送 500 字节进 GPU 要 5ms，怎么快都赚不回来 |
| 小文件没戏，阈值在大文件/批量 | resarytrew | 没有把传输算进去的测量，这仍是漂亮的演示 |
| 流式要攒批再送 | oivey | 缓冲一段流式数据，发一个大批次 |
| 统一内存机器上就不一样了 | cmrdporcupine | GPU 与 CPU 共用内存，这类玩法就有吸引力 |
| VRAM 里不会有 JSON | octoberfranklin | JSON 进 VRAM 只有拷进去或 LLM 生成两条路 |
| fuzzer 就能造 GB/s 的 JSON | DoctorOetker | 「在 GPU 上生成」不等于「LLM 生成」 |
| GPU 路径已有成熟实现 | ashvardanian | 131 GB/s（Blackwell 188 SM）对 3.48 GB/s（单核 Granite Rapids），不含传输 |
| simdjson 号称 5GB/s | blaaarg123 | PCIe 开销下那个阈值现实里够不着 |
| 现实场景在吞吐不在延迟 | bagels | 用 GPU 或许在吞吐上有机会，延迟上没戏 |
| NDJSON 可以打包成一批 | bitmask7 | 裸换行处重置字符串状态，坏引号关得住 |
| 本地 LLM 的闲置 GPU 顺便用上 | senor_digimon | 不推理时 GPU 闲着，那段时间可以拿来解析 |
| 这是教材不是产品 | SoftTalker | 读这篇才第一次真正搞懂 monoid |
| 同类思路在 CPU 侧也有人做 | carterschonwald | 自己那套工具跑到大约 1GB/s |
| 该项目不该存在 | londons_explore | 几十 GB 级的东西一开始就该用打包二进制格式 |
| 通用性才是价值 | dotancohen | 在 GPU 上解析 JSON 没用，摸索出的技术可能价值连城 |
| Amdahl 定律在这里不适用 | sublinear | 你改的是被测量的任务本身 |
| 文本有 Claude 味 | PopsicleOrpheus | 有些句子真的没法读 |
| 转义讲漏了 unicode | LoganDark | 反斜杠后面可能是多个字符 |

## 总体情绪

这场讨论的分歧点其实不在算法。帖子给的是一套干净的东西：把「这个字节在不在字符串里」翻译成三个状态之间的一次复合，再用一次前缀扫描算完，数学上无懈可击，四行代码落地。反对者的火力全部集中在两个数字之间——PCIe 往返要花多少时间，simdjson 已经能跑到多少 GB/s。这两个数字帖子都没给，作者说基准在后面几篇；全场唯一一张硬数据表，还是别人贴出来的。

而评论区最热闹的部分，居然是名字。JSON Huang 这个谐音让讨论在算法之外开出了一整条支线：ASN.1 的 Alice Huang、名人堂 JSON、冯·诺依曼架构的 GPU、叫 Bourne 的 JSON 库，以及一条从 work-efficient 一路跑到「劳动报酬还算不算数」的哲学岔路。有人在这里第一次读懂 monoid，有人说这个项目压根不该存在，有人说那段文字有 Claude 的味道，作者本人回了一句「good lord」。

所以现在能给的诚实结论只有一个：这篇证明了解析 JSON 里那个「顺序」的部分可以被拆成并行；至于 GPU 能不能赢，答案还锁在作者没写出来的那张基准表里——连同它要不要包含 PCIe 的往返。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | JSON Huang: an algorithm for parsing JSON on GPUs（主帖，归档时 437 分 / 85 条评论） | <https://news.ycombinator.com/item?id=51075712> |
| 2 | 原文：JSON Huang Part 1 — maps, monoids, and prefix scans（chunkofcoal.com，作者 friendlymatthew，2026-12-27） | <http://chunkofcoal.com/posts/gpu-json/> |
| 3 | pleasant：把 Rust 迭代器风格带到 GPU 的库（原文作者） | <https://github.com/friendlymatthew/pleasant> |
| 4 | pleasant 的 JSON 示例（原文给出的计算流水线） | <https://github.com/friendlymatthew/pleasant/blob/main/examples/json/main.rs> |
| 5 | GPU Gems 3：Parallel Prefix Sum (Scan)（原文推荐的 Brent–Kung 实现） | <https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda> |
| 6 | Monoids Without Tears（原文推荐的 monoid 入门） | <https://fsharpforfunandprofit.com/posts/monoids-without-tears/> |
| 7 | StringZilla v6（ashvardanian，SIMD + GPU 后端的字符串库） | <https://github.com/ashvardanian/StringZilla> |
| 8 | StringWars：subdocuments 基准（ashvardanian 贴出的 3.48 / 131 GB/s 数据） | <https://github.com/ashvardanian/StringWars/tree/main/subdocuments> |
| 9 | UStore（ashvardanian 用 StringZilla 搭的 DBMS 引擎） | <https://github.com/unum-cloud/UStore> |
| 10 | How I cut GTA Online loading times by 70%（评论者引用的 JSON 解析经典案例） | <https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/> |
| 11 | V8 JSON parser 提交（CVE-2026-143945 相关，评论者引用） | <https://github.com/v8/v8/commits/c00d450dc6098c50b94569ec8ae8a5c0ca77cb7f/src/json/json-parser.cc> |
| 12 | CUDA grep with regular expressions（评论者推荐的 GPU 字符串入门帖） | <https://news.ycombinator.com/item?id=20295339> |
| 13 | Amdahl's law（评论者引用的维基条目） | <https://en.wikipedia.org/wiki/Amdahl%27s_law> |
| 14 | go-sqlite3 的 combiner.go（ncruces 用 monoid 串起窗口聚合的实现） | <https://github.com/ncruces/go-sqlite3/blob/main/util/sql3util/combiner.go> |
| 15 | NVIDIA cuDF（评论者提到它早就有 GPU JSON reader） | <https://github.com/rapidsai/cudf> |

<div class="disclaimer">

本摘要基于 HN 归档评论与原文正文整理（主帖归档时 437 分 / 85 条评论，归档入库 88 条评论，入库时间 2026-12-28 00:42 UTC，评论时间 2026-12-27 17:30 至 2026-12-28 00:31 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，未跨段落，首尾空白已去除，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文正文：归档抓取时正文截断在 8000 字符处，生成时经 `scripts/hn-fetch.rb --fetch-article-url` 与页面抓取补全（Part 1 全文，含 monoid 定义、状态转移函数与 Rust 实现），本文只采用 Part 1 的内容。原文发表于 2026-12-27，作者 friendlymatthew（`pleasant` 库作者）；文中提到的 `pleasant`、`graph.profile()`、Brent–Kung、monoid、RFC 8259 等技术细节，以及「正在本地尝试超过 simdjson」的说法，均引自原文与评论者所述，本站未做独立核实；原文未给出与 simdjson 的实测基准。

文中关于 GPU 解析 JSON 的可行性、传输开销、场景适用性的判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
