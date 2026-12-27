---
layout: post
title: >-
  生物学的苦涩教训：算力不总是赢，19,000 个基因只弄懂了 2,000 个
date: 2026-12-27
hn_id: 51061657
categories: [articles]
excerpt: >-
  一篇反驳「AI 十年内攻克所有疾病」的论文引出全帖共识：瓶颈不是 GPU，而是没人采集、没人测量、也没人等得起的湿实验。
tagline: >-
  苦涩教训讲算力，这篇讲的是钱和天数。
---

> 来源：HN 讨论主帖 [The bitter lesson of biology: Compute doesn’t always win](https://news.ycombinator.com/item?id=51061657)（320 分 / 342 条评论，2026-12-26 14:51 UTC 上线），原文是作者 Aaron Feller 在 Substack 上发表的一篇长文。
>
> 归档快照：主帖与评论于 2026-12-27 04:44 UTC 入库，入库 106 条评论（主帖记录原始 342 条），评论时间落在 2026-12-26 15:11 至 2026-12-27 02:03 UTC 之间。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

文章开篇就点出一桩正在发生的赌注：Dario Amodei 和 Demis Hassabis 最近提出，AI 可能在未来五到十年内把一个世纪的生物学压缩掉，攻克大部分、甚至全部人类疾病。TIME 2026 年 9 月 5 日那篇《We Need a Cure for AI Health Hype》里记着这个说法。作者 Aaron Feller 说，他很清楚这可能是自己「跑来做的那匹死马」，但他觉得这种执念有个来源：一段在机器学习圈里已经近乎宗教教义的机器学习传说——Rich Sutton 2019 年的《The Bitter Lesson》。

Sutton 的论证很简单：能吃算力的通用方法（搜索与学习），长期总能赢过手工塞进模型里的领域知识。它在象棋上奏效，在围棋上奏效，看起来在前沿 NLP 上也在奏效。对计算机科学家来说这是个让人安心的故事：多买几块 GPU，剥掉归纳偏置，把参数堆大，剩下的交给数据。但作者说，生物学不在乎你的教条。

然后是五个递进的论据。

**第一，我们连零件是干什么的都不知道。** 人类约有 19,000 到 20,000 个蛋白编码基因，而 PLOS Biology 的研究显示，科学家们主要只研究其中约 2,000 个；其余成千上万个基因，加上数以万计的非编码 RNA 基因，仍处在「表征不足」的状态。2000 年人类基因组测序还没完成时，「我们甚至不知道人身上有多少种蛋白」（《哈佛公报》Harvard Gazette 当时的说法）。现在有了 AlphaFold 和下一代测序，情况确实在加速，但作者强调：生物学不是一本规则已知的棋谱，指望基础模型在人类疾病上「涌现」出智能来补空白，前提是我们连零件清单都还没画完——哈佛医学院有个专门统计「我们甚至不知道存在哪些疾病」的 Undiagnosed Diseases Network。已知的部分则是一张巨大、复杂、且绕成环的图：代谢网络、细胞过程网络。

**第二，生物学不是一盘干净的游戏。** 在围棋里规则精确、自对弈免费，在 NLP 里你可以抓全人类文本的历史记录。生物学两样都不给：数据不只是稀缺，系统本身天生混乱、多尺度、且不容情面。在干净缓冲液里结合紧密的分子，进到细胞里就失效；能穿过脂双层的肽，会被蛋白酶嚼碎或困在内体里；让蛋白更稳定的突变，可能直接杀死它的功能。所有结论都随膜、pH、细胞系和检测方法而变。更麻烦的是「真值」本身就不稳：两个实验室做同一个实验，能得到不同的数字。深度突变扫描、DNA 编码库这类高通量手段，给出的是某个孤立属性的几百万条带噪代理指标；而真正的治疗药物得同时穿过十几个互相竞争的性质。如果目标是「在小鼠身上治好癌症」，我们几十年前就赢了——现实是临床前最有希望的肿瘤药物，能在人体里成功的不到 8%。细胞通透性、结合动力学、体内毒性，这些东西没法从互联网上抓；每一个真实数据点都得在湿实验室里被物理合成出来、被物理测量一次。把更多参数扔到小而嘈杂的数据集上，模型记住的是噪声。

**第三，仿真陷阱。** 既然缺数据，为什么不模拟？物理规律我们懂，跑分子动力学、DFT、自由能微扰，把几百万个合成数据点造出来训练基础模型，听上去很美。但一个在仿真数据上训练出来的模型，本质只是仿真器的摊销替身：你能拿到巨大的加速（这确实有用），但拿不到新的生物学。模型会继承仿真器的一切近似——糟糕的水模型、采样偏差、一次只能模拟少数小分子的能力上限。你没法规模化跑过一个不懂真实细胞长什么样的仿真器。

作者同时指出 ML 纯主义者在物理那边犯的是相反的错误：把物理约束当成可丢弃的人类启发式。在计算机视觉里，深度学习图片够多之后扔掉 SIFT 这类手工特征是合理的——那些是人类对视觉的猜测。但热力学和立体化学不是人类猜测，它们就是系统本身的规则。你没法靠模拟补上缺失的生物学，也没法把物理先验从模型里剥掉，指望规模从噪声数据里重新学出来。在低样本量（low-N）区间，领域先验不是阻碍规模的天花板，而是唯一把你的模型拴在现实附近的东西。

**第四，例外恰恰证明规则。** 规模化在生物学的两个角落里确实成功过：蛋白语言模型在数十亿条进化序列上学到了强表征；AlphaFold 3 用更通用的扩散架构替换掉 AlphaFold 2 的大部分等变机制，也成了。但作者说，这两件事都发生在数据早就躺在那里的地方——进化跑了一场三十亿年的实验，被下一代测序捕获下来；结构生物学家花了五十年填满了 PDB。规模化之所以有效，是因为数据已经就位，而且任务与数据匹配：建模进化统计量、预测静态结构。即便如此，最大的蛋白语言模型在真实世界的蛋白工程基准上仍然吃力；结构模型在孤儿蛋白和内在无序区上照样失灵。知道进化过去容忍了什么，不等于告诉你怎么造一台工业酶，或者设计出一个能在人体代谢中活下来的药。

**第五，真正的游戏是什么。** 在苦涩教训成立的每个领域里，研究者都能拿算力去换现实。在生物学里，现实总会把丑陋的头探出来——湿实验室仍然是唯一的真 oracle。作者的结论是：靠数据中心里再堆 H100，不可能在十年内治好所有疾病。生物学机器学习的真实进展，要靠更好的检测方法、费力的数据整理、把已有数据榨到极限（归档在第 5 节此处被截断）。

文章本身还埋着一条作者自己的前史：他引用了 Science 上一篇同名作者的文章「Stop it, just stop it」，也就是他自己几个月前在同一场争论里的发言；那篇在 HN 上拿到 1302 分（[item?id=50744748](https://news.ycombinator.com/item?id=50744748)），主题是「我真希望我们别再谈要怎么治愈癌症了」。

## 讨论焦点

### 数学和编程才是雪花，生物只是第一个被啃的靶子

最先冲上来反驳的，是把方向指回来的那一派。

> "You have this backwards." — slashdave [c:51063356]
> （你把关系弄反了。）

> "Math and programming are the special snowflakes." — slashdave [c:51063356]
> （数学和编程才是那几片特殊的雪花。）

> "Any other problem not amenable to computer testing at scale will be challenging. Biology is just an easy target and is being attempted first." — slashdave [c:51063356]
> （任何不能大规模用计算机做验证的问题都会很难。生物只是一个好下手的靶子，只是它排在最前面被啃。）

这是全场最锋利的一句：不是生物特殊，是能被自动测试验证的领域（数学、代码、形式语言）才是特殊的例外，因为它们有现成的验证器，所以才能「用算力换现实」。

被引申得更远的是 roughly：

> "Math and programming are easier to reason about because we made them up. Biology is 4 billion years of random permutation shaped by physical and chemical constraint." — roughly [c:51063662]
> （数学和编程之所以更好推理，是因为它们是我们自己发明的。生物学是四十亿年的随机排列，被物理和化学约束塑形。）

gf000 用了一个更工程化的比喻：

> "But math&#x2F;programming is more complex in that there are deliberately placed knots on otherwise straight lines." — gf000 [c:51065123]
> （而数学／编程之所以更复杂，是因为它在线是直的地方故意打了结。）

「线是直的所以难解，线缠成一团所以难解」，这两句放在一起，正好说明生物难在哪：它不是难在人类还没去解的那部分，而是难在解一个结会牵动别处的结。

RomanKornev 则提醒，别因为生物是被啃的第一个靶子就以为它会先被啃完：

> "Frontier will expand regardless of whether something is attempted first or last. It&#x27;s slowly consuming everything until entire industries can get swallowed overnight." — RomanKornev [c:51064322]
> （前沿的扩张与某件事先被尝试还是后被尝试无关。它正缓慢吞掉一切，直到整个行业可能一夜之间被吞掉。）

### 「苦涩教训终将适用于一切」

另一派不否认作者指出的所有困难，但认为困难不等于不可能。

> "No. I&#x27;m betting on &quot;the bitter lesson comes for all&quot; over &quot;biology is a unique and special snowflake field that&#x27;s immune to the big stick of compute&quot;." — ACCount39 [c:51062389]
> （不。我押的是「苦涩教训终将适用于一切」，而不是「生物学是一个独特而特别的雪花领域，免疫于算力这根大棒」。）

他的理由分两步：生物比数学难推理得多，但没有形式验证可以靠，「在不确定性下推理」仍然是推理，而「更难」不等于「不可能」。更关键的是那些「惰性数据」——散落在几百万份病历、成千上万篇论文里的观测，从没被充分利用的数据，埋在测量噪声深处、只有会推理的人才能看见的数据点。

> "We&#x27;re not there quite yet, but we&#x27;ve been getting closer for a while now. I don&#x27;t think there is any fundamental blocker in the way. Just more data, more compute, tighten the loop. Data data data go." — ACCount39 [c:51062389]
> （我们还没到，但已经靠近了一阵子。我不认为路上有什么根本性的障碍。只要更多数据、更多算力，把闭环收紧。数据，数据，数据往前走。）

bananaflag 把这个论证压缩成一句熊的故事：

> "Like we have &quot;I dont have to outrun the bear I just have to outrun the other guy&quot;, we also have &quot;AI doesnt have to outrun reality it just has to outrun humans&quot;" — bananaflag [c:51061950]
> （就像「我不用跑得比熊快，只要跑得比另一个人快」，我们也有「AI 不用跑得比现实快，只要跑得比人快」。）

而 pixl97 描述的是同一件事的另一边——每当 AI 跨过一道坎，门槛就会被再往前挪一次：

> "The AI effect is an amazing thing to watch. Something is impossible until AI does it, then it wasn&#x27;t ever a hard problem at all and the goal posts get moved even further." — pixl97 [c:51064603]
> （AI 效应是值得看的神奇景象。一件事在 AI 做到之前是不可能的，做到了之后它就从来不是难题，而目标线还会被再往前推。）

skydhash 把「数据不够」的反驳接住，同时指出缺的不只是数据，还有验证：

> "And I think that’s the weakness of the GP arguments. A model is only as good as the data that exists to determine its accuracy. AI can be useful for biology, but no one is giving an answer to the data collection problem." — skydhash [c:51067790]
> （我认为这就是通用派论证的弱点。模型的上限，就是那些用来判定它准确率的数据的上限。AI 可以对生物学有用，但没人给出数据采集这个问题的答案。）

这一句恰好是全帖的合流点：乐观派和谨慎派同意这里有一堵墙，乐观派认为墙会自己变矮，谨慎派认为墙是别的材料砌的。

### 瓶颈是数据与测量技术，不是算力

认同作者论点的评论者，把理由收得很紧：不是「别用算力」，而是「缺的是数据，更缺的是能测出数据的手段」。

> "We really don&#x27;t have the data, or more fundamentally, the measurement techniques. Nobody is saying &quot;we should stick to compute,&quot; the message is that the AI oligarchs don&#x27;t understand the lack of data when they claim biology will be solved in five or ten years." — epistasis [c:51063018]
> （我们真的没有那些数据，或者更根本地说，没有那些测量技术。没人说「我们就该守着手工技艺」，问题是那些 AI 寡头宣称生物学会在五到十年内被解决时，并不理解数据的匮乏。）

他随即泼了一盆冷水，说自己追了几十年的系统化「knockdown」实验：酵母双杂交做蛋白互作筛选，CRISPR 改造蛋白的每一个氨基酸去看下游功能效应；廉价 DNA 测序打开大量新测量手段，过去十年的单细胞与空间技术让测量精确得多——但缺口依然大到「我们甚至不知道自己还缺什么」。

> "But we are still missing so much, that we don&#x27;t even know what we are missing. It&#x27;s not at all like proteins structure where we knew the inputs and outputs and that the process was well defined and had tons of data." — epistasis [c:51063018]
> （但我们仍然缺了太多，多到我们甚至不知道自己还缺什么。这跟蛋白质结构完全不同：那边我们知道输入和输出，过程定义清楚，而且有海量数据。）

skywhopper 说得更短：

> "It’s not just that there’s too much data. It’s that we aren’t collecting most of the data necessary. AI tools can only work with data that has been collected. Collecting sufficient data from biological systems to model them accurately is the problem here." — skywhopper [c:51062502]
> （问题不只是「数据太多」。而是我们根本没采集到大部分必要的数据。AI 工具只能在已经被采集的数据上工作。问题在于从生物系统里采到足够的数据，好把它们建模准。）

做虚拟细胞的人被点名了：

> "Most people building &quot;virtual cells&quot; are working with expression data from cancer cells, HEK293, or immune cells. Maybe good for curing cancer but not much else." — Metacelsus [c:51062057]
> （大多数做「虚拟细胞」的人，用的是癌细胞、HEK293 或者免疫细胞的表达数据。也许对治癌症有用，别的就不好说了。）

他还在另一条评论里补了一个具体的坑：

> "Biology is weird. Simple models can flag &quot;hypothetical genes&quot; but there are a lot of false positives and false negatives." — Metacelsus [c:51063651]
> （生物学很怪。简单模型可以标出「假想基因」，但假阳性和假阴性都很多。）

2020 年一篇小鼠论文用质谱找到了由假想基因 Gm4969 编码的蛋白，人类同源基因是后来才发现的。基因清单本身都带噪声的时候，用它去训练「认识基因」的模型，只是在放大噪声。

### 湿实验室是唯一 oracle，但 oracle 本身也会骗人

作者那句「湿实验室仍然是唯一的真 oracle」，被当成了全场最乐观的一句来打。

> "A clinical trial, in humans, is the closest to a source of truth we have, and it’s still far from perfect." — amluto [c:51062102]
> （人体临床试验是我们离真值最近的东西了，而它离完美还差得远。）

> "All those 90%+ drugs that fail in the clinic?  Those are the ones that made it through the “wet lab” gauntlet and tests in other animals." — amluto [c:51062102]
> （那些在临床阶段失败的 90% 以上的药物？它们可都是过了湿实验室这一关、也过了其他动物实验的。）

换句话说：湿实验室不是神谕，只是一个筛选器。真正能区分「模型说得好」和「药真有效」的环节，还是临床，而临床的失败率是 90% 以上，而且有些失败连事后都说不清原因。

dekhn 补上了实验室之间那层不可复现性：

> "No two labs are truly identical, and therefore, you don&#x27;t know the full system." — dekhn [c:51065485]
> （没有两个实验室是完全一样的，因此你并不知道完整的系统。）

> "It is quite common that specific delicate experiments are not truly transferrable outside the original lab that demonstrated them." — dekhn [c:51065485]
> （某个娇贵的实验结果无法在原实验室之外复现，是相当常见的事。）

HarHarVeryFunny 把这条线索推到了「验证」层面：

> "There is no &quot;Lean for biology&quot;. You can&#x27;t &quot;compile and run&quot; your synthetic DNA to verify if it works as intended." — HarHarVeryFunny [c:51065201]
> （生物学没有「Lean」这种形式化验证器。你没法「编译并运行」一段合成 DNA 来验证它是否按预期工作。）

> "To develop human-safe (or so you think, until 10 years later it turns out you were wrong) drugs requires animal trials, human trials ... You don&#x27;t just verify something in a petri dish and ship it." — HarHarVeryFunny [c:51065201]
> （开发人用安全的药（或者你以为安全，直到十年后发现你错了）需要动物试验、人体试验……你不能在一个培养皿里验证完就发货。）

这句话把全帖的分野讲清楚了：苦涩教训能成立的前提是「算力可以换现实」，前提是有现成的验证器。生物学的验证器是湿实验室，而湿实验室不是一个可以拿来并行、加速、复制的计算过程。

### 自动化不改变瓶颈：钱和天数

「那就让 AI 去自动化湿实验室」是评论区最常见的建议，也是被打得最密的建议。

> "AI doesn&#x27;t magically print dollars to buy the reagents, the equipment, and the waste disposal and lab space. AI also doesn&#x27;t accelerate the division time of yeast, or the time for a tumor to grow to see if that cancer treatment really worked or not." — epistasis [c:51063103]
> （AI 不会凭空印出美元去买试剂、设备、废物处理和实验空间。AI 也不会加快酵母的分裂时间，不会加快肿瘤长到能看出那个抗癌疗法到底管不管用。）

> "We have been giving robots hands for a long time.  It&#x27;s not the bottleneck for data generation. That comes down to dollars and days." — epistasis [c:51063103]
> （我们给机器人装上手已经很多年了，造数据的瓶颈不在那儿。瓶颈是钱和天数。）

「钱和天数」这四个字，基本成了全帖的共识落点。

有位评论者把成本结构摊开讲了：

> "There’s a lot of meat on that bone, yes, but there’s fundamental constraints on just how fast you can generate data (e coli will not reproduce faster than it currently does) and there’s huge challenges in the automation itself (mostly driven by the fact that biological experiments are effectively liquid transferring and mixing exercises, which means you’re constantly fighting residues on your equipment)." — roughly [c:51063777]
> （这块肉确实有很多肉，但生成数据的速度有根本约束（大肠杆菌不会比现在繁殖得更快），自动化本身也有巨大挑战（主要因为生物实验本质上是液体转移和混合的动作，等于你一直在跟设备上的残留物搏斗）。）

同一位在同一帖里给出了一记更重的结论：

> "Nobody in the field thinks AI &amp; automation won’t help us advance the field, but anyone who thinks we’re just around the corner from solving the whole thing fundamentally does not understand biology." — roughly [c:51063777]
> （这个领域里没人认为 AI 和自动化不会推进进展；但谁要是以为我们离「彻底解决」只差一个拐角，谁就是不懂生物学。）

成本也被量化了：单个实验的试剂就要几千美元，读结果仍然只有质谱这种笨办法可用。另一条评论把「水平扩张」的限度说清楚了：

> "Yeah, horizontal scaling works, but the two problems are that doesn’t do anything for the cost curve on the experiments, and it also doesn’t let you iterate faster - in other words, one experiment tends to be built on the results of the prior, so parallelism still doesn’t solve the velocity problem entirely." — roughly [c:51065585]
> （水平扩张是有效的，但有两个问题：它对实验的成本曲线毫无作用，也不让你迭代得更快——也就是说，一个实验往往建立在上一个实验的结果之上，所以并行并不能完全解决速度问题。）

而自动化本身，物理上也不像宣传里那么顺滑：

> "bio experiments are basically a process of mixing gooey chemicals and then shaking them, and you can imagine how that introduces challenges to robotic systems." — roughly [c:51065585]
> （生物实验基本上就是把黏糊糊的化学物质混在一起然后摇一摇，你可以想象这对机器人系统意味着什么。）

乐观的一派承认这点，但认为那只是过渡期的摩擦。jasongi 的建议最为极端：

> "But we already have a magic automation machine. If the bottleneck is trying stuff out wet labs, you get AI to automate the process. Preferably in the middle of nowhere, deep underground, with very good containment procedures and no humans working there." — jasongi [c:51063069]
> （但我们已经有一台魔法自动化机器了。如果瓶颈是在湿实验室里做尝试，那就让 AI 去自动化这个过程。最好是在荒无人烟的地下深处，配备很好的隔离措施，没有人在那里工作。）

他先声明自己「对生物一窍不通」，另一条评论则指出，整个行业早就在自动化了，AI 并不是自动化投资的前提：

> "And billions have been spent in the past." — slashdave [c:51066728]
> （过去的几十年里已经花掉了数十亿。）

> "Labs are already full of automation. I do not understand why AI proponents think that the entire industry needs some excuse to invest in automation." — slashdave [c:51066728]
> （实验室里早就满是自动化。我不理解为什么 AI 的鼓吹者觉得整个行业需要先有个借口才肯投资自动化。）

gf000 则把「自动化」这件事拉回研究生的时间成本上：

> "when PhD students have to travel to university and feed their cells on a weekend that&#x27;s surely not the most efficient way to do research, and this surely can be scaled up severalfold." — gf000 [c:51065181]
> （博士生周末还得赶去学校给细胞喂食，这肯定不是做研究最高效的方式，而这肯定可以成倍放大。）

关于钱，评论区也给出了当前的实况——AI 湿实验室确实在被投：

> "There are billions being invested into AI wetlabs to accelerate biological and medical research." — stevenhuang [c:51065901]
> （有数十亿美元正在投进 AI 湿实验室，用于加速生物与医学研究。）

但真正的期待被放在了更远的地方：

> "I think the gains will come from where you least expect it." — RomanKornev [c:51069332]
> （我认为收益会来自你最意想不到的地方。）

> "It&#x27;s not that existing labs will be more efficient (they certainly will), but new labs being entirely AI-run from the ground up." — RomanKornev [c:51069332]
> （不是现有实验室变得更高效（那当然会发生），而是从零开始、完全由 AI 运营的新实验室。）

### 仿真：模拟器到底能不能被压缩

作者的第二条防线是「仿真陷阱」——在模拟数据上训练的模型只是模拟器的摊销替身。这一条在评论区被认定为最可辩也最有价值的部分，也有人认为作者在这里低估了分子模拟的地位。

> "MD simulations are a type of accepted oracle, and compressing them would be a huge advance. The problem is that these simulations usually occur on different timescales than the process we care about (femtosecond vs millieecond for example). Not convinced we won’t get bitter lessoned by bio yet." — jablongo [c:51062417]
> （分子动力学模拟是一种被公认的 oracle，把它们压缩掉会是巨大的进展。问题在于这些模拟通常发生在与我们关心的过程不同的时间尺度上（比如飞秒对毫秒）。我还没被生物界「苦涩教训」掉。）

注意他说的「压缩模拟器」与作者的差别：作者认为模拟器本身就是天花板；jablongo 认为压缩模拟器反而是最大的机会，只是时间尺度对不上。

另一位评论者给出了更冷的时间估计：

> "Reliable simulation of biological systems is multiple orders of magnitude harder to master and will take longer than, say, physics." — d_silin [c:51063415]
> （对生物系统的可靠仿真，难度高出好几个数量级，掌握它会比物理花更久。）

> "I expect no major breakthroughs on 5-10 years scale, in 20-30 years more likely so." — d_silin [c:51063415]
> （我预期在五到十年的尺度上不会有重大突破，二三十年后才更有可能。）

HarHarVeryFunny 则把「仿真」和「理解」这对概念拆开：

> "What differentiates biology, or any real world field, from math and coding, is that truth is determined by reality, not from some set of axioms or simple factored&#x2F;orthogonal specification." — HarHarVeryFunny [c:51062857]
> （把生物学、或者任何真实世界领域，区别于数学和代码的，是真理由现实决定，而不是由某组公理或者某个简单分解／正交规范决定。）

他顺带说了那句很硬的话：怀疑我们会「永远」理解 DNA 和基因表达到什么程度，理论预测能超过「一条值得做的老派湿实验研究路线」。而同一位评论者在别处把算力与瓶颈的关系讲得更直接：

> "If a problem is not compute bound, then adding compute will not speed it up." — HarHarVeryFunny [c:51064862]
> （如果一个问题不是被算力卡住的，那么加算力也不会让它更快。）

> "How smart your compute is, or whether it&#x27;s running 24x7 is entirely irrelevant when compute is not the limiting factor." — HarHarVeryFunny [c:51064862]
> （你的算力有多聪明、是不是 24 小时不间断，在算力不是限制因素时完全无关。）

### 「特殊化论证」这场老战争

brindleth 认出作者用的是修辞里最古老的一招：

> "It feels like classic special pleading" — brindleth [c:51062918]
> （这看起来就是经典的「特殊化辩护」。）

他接着说，医学和生物几十年前就经历过同一场争论——当人们第一次把严密的科学和统计流程用到它们身上时，现有专家总是坚持自己这一行独特而神秘，别处有效的技术在这里必然失效。

cauch 则直接指出作者被安上了一个他并没有提出的论点：

> "Why are you framing the article as saying that biology is a unique and special snowflake?" — cauch [c:51062931]
> （你为什么要把文章框成「生物学是独特而特别的雪花」？）

> "It looks like either projection or unkind reading: you attribute to the author some hypothesis that the author does not have but that you can easily attack." — cauch [c:51062931]
> （这要么是投射，要么是不厚道的解读：你把一个作者并不持有、但你很容易攻击的假设安到了作者头上。）

他给那些喊「十年治好所有病」的人下的诊断更准：他们手里有锤子，于是想象所有进展都是靠砸钉子完成的，却没意识到很大一部分问题根本不受「算力」限制。

最后一个存在主义式的追问，出现在帖子的后段：

> "What does it even mean to understand something if not to construct a sufficiently accurate model of it?" — sgsjchs [c:51066600]
> （如果不是构造出一个足够准确的模型，理解一个东西还能是什么意思呢？）

NateEag 从另一个角度回答了同一个问题——模型在有 oracle 的领域已经能赢：

> "To solve the Millennium Prizes, extensive RLVR using Lean and existing mathematical knowledge was required, as well as hundreds of thousands or millions of hours of compute time." — NateEag [c:51066164]
> （要解出千禧年难题，需要用 Lean 和既有数学知识做大量强化学习可验证训练，还需要几十万乃至几百万小时的算力时间。）

> "In fields where that oracle doesn&#x27;t exist, the current models seem to be much less effective." — NateEag [c:51066164]
> （在那些不存在这种 oracle 的领域，当前模型的效果明显差得多。）

### 跑题支线：放血疗法、医疗账单与一种赌法

讨论后半段拐进了几个和主帖主线无关但同样热闹的分支。

一个来自医疗系统内部的观察：

> "The first law of healthcare (especially in the US, less bad in countries that have functional healthcare) is that any technological improvement only translates to increases costs to consumers and increased profits for healthcare organizations." — dekhn [c:51065570]
> （医疗的第一定律（在美国尤其如此，在医疗体系正常运转的国家要好一些）是：任何技术进步最终只会变成消费者成本上升，以及医疗机构的利润增加。）

一个来自统计史的提醒：

> "But let&#x27;s remember that the best treatment humans had for centuries was the four humours, where bloodletting was considered the best way to treat a fever. It was only with the introduction of statistics that we realized that actually bloodletting is a terrible idea." — smj-edison [c:51065600]
> （但别忘了，人类几个世纪里最好的「治疗」是四体液学说，放血被认为是治发热的最佳办法。直到统计学的引入，我们才意识到放血其实是个糟糕的主意。）

一个关于「如果数据到位了会怎样」的赌法：

> "I am willing to bet that current frontier models are such good orchestrators that they could have adaptable versions of many common healthcare algorithms and probably enough to outperform the top specialists in diagnostics, radiology, may be even dermatology and a lot of pathology among others." — newyankee [c:51064514]
> （我愿意押注：当前的前沿模型是足够好的编排器，它们可以做出很多常见医疗算法的可适配版本，而且大概足以在诊断、放射科、甚至皮肤科和大量病理上超过顶尖专家。）

他的前提是数据：在一个有全民医保、强制选择加入的国家里，拿到大部分人口近乎连续的纵向匿名数据。这条路的前提和 epistasis 说的正好相反——瓶颈不是算力，而是「我们没有在采集我们真正需要的那类数据」。

至于整场讨论最直白的一句提问，来自一位 phd：

> "I don&#x27;t understand how AI is supposed to speed up biology, can you elaborate on how this is supposed to work?" — disgruntledphd2 [c:51065787]
> （我不理解 AI 到底要怎么加速生物学，能展开讲讲这是怎么运作的吗？）

这个问题在帖子里没有被任何人真正回答。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 方向反了，数学才是雪花 | slashdave | 不能大规模自动验证的领域都难，生物只是排在最前面 |
| 生物是随机排列不是设计物 | roughly | 数学代码是我们发明的，生物学是四十亿年的随机排列 |
| 难度不是不可能 | ACCount39 | 押注苦涩教训适用于一切，只是需要更多数据、更多算力 |
| 门槛会被 AI 一再前移 | pixl97 | 一件事在 AI 做到之前不可能，做到后就再也不是难题 |
| 模型上限是数据上限 | skydhash | AI 对生物学有用，但没人给出数据采集的答案 |
| 缺的是数据更是测量技术 | epistasis | 不是「别用算力」，是那些 AI 寡头不懂数据的匮乏 |
| 缺口大到不知道自己缺什么 | epistasis | 与蛋白结构不同，那边输入输出清楚、数据海量 |
| 问题不是数据太多是没采集 | skywhopper | AI 只能在已采集的数据上工作 |
| 虚拟细胞用的细胞系太窄 | Metacelsus | 癌细胞、HEK293、免疫细胞的表达数据只能治一类病 |
| 假想基因标注本身带噪 | Metacelsus | 假阳性假阴性都很多，人类同源基因后来才被发现 |
| 湿实验室不是神谕 | amluto | 临床才是离真值最近的，而临床失败率 90% 以上 |
| 实验室之间不互等 | dekhn | 没有两个实验室完全一样，所以你不知道完整系统 |
| 生物没有 Lean | HarHarVeryFunny | 没法编译运行一段合成 DNA 去验证它 |
| 不是算力瓶颈就加算力无用 | HarHarVeryFunny | 算力聪明与否、是否 24 小时跑，在别处无关 |
| 瓶颈是钱和天数 | epistasis | AI 不会加速酵母分裂，也不会让肿瘤长得更快 |
| 领域内人不相信「只差一个拐角」 | roughly | 没人觉得 AI 无用，但觉得快解决了的人不懂生物学 |
| 并行不解决迭代速度 | roughly | 一个实验建立在上一个的结果上，成本曲线也不动 |
| 自动化有物理难点 | roughly | 生物实验本质是混合黏糊糊的化学物质然后摇一摇 |
| 实验室早就在自动化 | slashdave | 实验室里满是自动化，AI 不是投资自动化的理由 |
| 博士生喂细胞可以成倍放大 | gf000 | 周末还要赶去学校喂细胞肯定不是最高效方式 |
| 地下深处无人值守的自动化实验室 | jasongi | 既然是自动化，就该建在没有人的隔离环境里 |
| 收益会来自全新实验室 | RomanKornev | 不是现有实验室更高效，而是从零开始 AI 运营的新实验室 |
| MD 模拟是被公认的 oracle | jablongo | 压缩模拟器会是巨大进展，只是时间尺度对不上 |
| 生物仿真比物理难几个数量级 | d_silin | 五到十年不会有重大突破，二三十年更可能 |
| 真理由现实决定不由公理决定 | HarHarVeryFunny | 真实世界的领域没法靠公理加正交规范推出答案 |
| 经典特殊化辩护 | brindleth | 每个领域的专家都坚称自己这行独特而神秘 |
| 假设是安到作者头上的 | cauch | 作者没说生物是雪花，说「十年治好所有病」的人才有锤子 |
| 理解即建模 | sgsjchs | 理解一个东西不就是构造一个足够准的模型吗 |
| 千禧年难题也要靠巨量算力 | NateEag | 解题要 Lean 加 RLVR 加几百万小时算力 |
| 医疗第一定律 | dekhn | 技术进步只会变成消费者更贵、机构更赚 |
| 放血与四体液 | smj-edison | 统计出现之前，人类最认真的医疗就是放血 |
| 若纵向数据到位，前沿模型能编排 | newyankee | 全民医保强制加入下的匿名纵向数据能改变医疗交付 |
| 没人回答得了怎么加速 | disgruntledphd2 | 我不理解 AI 到底要怎么加速生物学 |
| 乐观派：最终仍是算力与数据 | ACCount39 | 没有根本障碍，把闭环收紧，数据往前走 |

## 总体情绪

这场讨论的分歧比看上去窄。作者的五条论据里，第一条（我们连零件是干什么的都不知道）、第二条（生物学不是干净的游戏）、第三条（仿真陷阱）几乎没人正面反驳；被反复攻击的是第四条和第五条的强度——「例外证明规则」被指为用两个特例搪塞，而「湿实验室是唯一 oracle」被指为对 oracle 本身太乐观。

真正的共识落在一句更朴素的话上：瓶颈是钱和天数，不是 GPU。数据要有人去采、有人去测、有人等酵母分裂、等肿瘤长到能读出结果；这些环节没法靠并行加速，因为每个实验都建立在上一个的结果上，成本曲线也不会因为算力便宜而变平。于是「AI 会十年内治好所有病」这句话，在评论区被拆成了两个可检验的断言——一是数据采集问题有没有答案，二是验证问题有没有答案。乐观派说没有根本障碍、只是还没到时候；谨慎派说这两个问题至今没有回答，其中一个还牵扯到实验室之间都不可复现的物理现实。

情绪最有意思的地方，是双方其实共享同一个世界观。乐观派和谨慎派都相信数据会增长、算力会变便宜、自动化会普及；分歧只在这些量是否足够快、够不够久。这也解释了为什么反方最容易被激怒的地方，是「领域内没人不知道 AI 有用」这个前提——把「AI 有用」和「AI 会十年内治好所有病」捆在一起，就等于把整个领域对 AI 的善意一起否掉了。于是帖子里那句最刺人的反问，来自一个认为自己在帮 AI 说话的人：你们到底要我怎么解释 AI 能加速生物学？

计算量的胜利有它自己的形状：一个能通过验证器的东西，可以被反复搜索到不收敛为止。而生物学的验证器要付钱、要人守、要等细胞长出来，其中还有相当一部分连第二个实验室都复现不了。所以这场讨论真正的落点不是「算力够不够」，而是「这套系统里哪一环根本不吃算力」——而答案是一整个湿实验室。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The bitter lesson of biology: Compute doesn’t always win（主帖，320 分 / 342 条评论） | <https://news.ycombinator.com/item?id=51061657> |
| 2 | 原文（作者 Aaron Feller，Substack；正文抓取受 Cloudflare 拦截，归档为 8000 字符截断版） | <https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology> |
| 3 | 作者的另一篇：Stop it, just stop it（Science，同一作者，HN 1302 分 / 826 条评论） | <https://news.ycombinator.com/item?id=50744748> |
| 4 | 文中引用的 TIME 文章：We Need a Cure for AI Health Hype | <https://time.com/article/2026/09/05/we-need-a-cure-for-ai-health-hype/> |
| 5 | 文中引用的 PLOS Biology 研究（19,000–20,000 个蛋白编码基因，仅约 2,000 个被重点研究） | <https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.2006643> |
| 6 | Rich Sutton：The Bitter Lesson（2019） | <http://www.incompleteideas.net/IncIdeas/BitterLesson.html> |
| 7 | 评论者引用的 AI 湿实验室公司（Isomorphic Labs） | <https://www.isomorphiclabs.com/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 320 分 / 342 条评论，归档入库 106 条评论，入库时间 2026-12-27 04:44 UTC，评论时间 2026-12-26 15:11 至 2026-12-27 02:03 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文正文抓自 Substack，抓取时遭 Cloudflare 拦截（HTTP 403），归档仅保留脚本按 8000 字符上限截断的版本，第 5 节结尾在「squeezing maximum signa…」处被切断。本篇「原文概要」中第 1 至第 5 节的论点、数字与举例均出自该截断版本；第 5 节末尾及可能的结论部分不在归档内，未作推测补写。

文中涉及的数字（19,000–20,000 个蛋白编码基因中约 2,000 个被重点研究、临床前肿瘤药物人体成功率不足 8%、H100 等）均为原文作者引用第三方来源所述，本站未做独立核实；文中对「湿实验室是唯一 oracle」「仿真只是摊销替身」等判断属原文作者观点，「数学和编程才是雪花」「瓶颈是钱和天数」等属 HN 评论者观点，均不代表本站立场。

作者在原文中把「AI 五到十年内攻克大部分疾病」的说法归给 Dario Amodei 与 Demis Hassabis，该说法经由 TIME 2026-09-05 一篇文章转述，本站未核对原始采访。归档中「Stop it, just stop it」一帖的正文抓取失败（`fetch_status: blocked`），本篇仅引用其标题与 HN 讨论页信息。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人；原文版权归作者 Aaron Feller 所有。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
