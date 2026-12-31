---
layout: post
title: >-
  把 LLM 拆成一张概率表：1113 分的可视化教程，和评论区对滚动条的集体控诉
date: 2027-01-01
hn_id: 51120884
categories: [articles]
excerpt: >-
  12 个 token 的小词表、20,736 格概率、768 维 embedding、每个 head 4 维：
  这篇 1113 分的交互式教程把 LLM 拆成了一张每次输入都要重算的概率表。
  评论区同样分裂——一半人夸它是最好的科普，另一半在骂它劫持滚动条、把正文调成浅灰；
  剩下的在吵「下一个 token 预测器」到底算不算一句贬义词。
tagline: >-
  把 LLM 拆成一张概率表，顺便劫持了你的滚轮。
---

> 来源：HN 讨论主帖 [How LLMs work, an intuitive and visual guide](https://news.ycombinator.com/item?id=51120884)（2026-12-30 16:38 UTC 上线，链接贴，HN 提交者 jonathanhuang 即原作者本人；外链为 Jonathan Huang 的交互式教程 [jonathanlhuang.com/llms](https://www.jonathanlhuang.com/llms/)，文章本身发布于 2026-12-29；归档时 1113 分 / 234 条评论）。
>
> 归档快照：主帖于 2026-12-31 19:44 UTC 重抓入库，归档评论 139 条（原始 234 条，来自 93 个不同账号），评论时间落在 2026-12-30 17:09 至 2026-12-31 13:54 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。教程正文是重度 JS 交互页，归档抓取仅得 564 字符（各级标题），正文里的具体数字另经原站核对。
>
> 本篇为单帖模式：归档中未见同一主题的高分 HN 帖可并入（相邻的 LLM 教程帖、prompt 工程帖指向不同对象）。

## 原文概要

主帖链接的是一篇交互式长教程《How LLMs work, an intuitive and visual guide》。页面随滚动逐段点亮：讲到哪一步，代码块里就跑哪一步，矩阵里的数字跟着变。作者的目标写在开头——一个只会写程序的人，读完应该能自己算出来：输入 `The capital of France is` 时，模型凭什么吐出 `Paris`。HN 提交者就是作者本人，帖子是链接贴，1113 分、234 条评论。

教程从最笨的模型开始：bigram 语言模型。词表只有 12 个 token——The、capital、of、France、Germany、is、Paris、Berlin、Rome、London、`.`、END——每个 token 对应一行「下一个词的概率分布」，`is` 那一行是 Paris 0.5、Berlin 0.3、London 0.2，采样到 END 就停。这种逐 token 采样、把结果再喂回输入的做法叫 autoregressive。作者顺手给了真实量级作对照：GPT-2 的 tokenizer 有 50,257 个 token，Llama 3 约 128,000 个。

bigram 的两个死穴被摆在明处。一是上下文缺失：所有以 `is` 结尾的句子共用同一行分布，所以 `The capital of Germany is` 也有 50% 概率接 Paris。二是表格爆炸：把回看的上下文拉到 3 个 token，表就有 12³ = 1,728 行，乘以 12 列，共 20,736 个概率格；而且训练数据里没见过的序列整行都是 0，无从采样。

Transformer 的引入被写成一次「表不再是固定的」：每个输入序列现场算一张新表，每一行都把前面所有 token 算进去，所以把 France 换成 Germany，`is` 那一行的分布会跟着变。之后是嵌入、层、注意力、MLP 和解嵌入。示例用的 embedding_dimension 是 3（GPT-2 最小模型用 768 个数，Qwen4-35B-A3B 用 2,048），transformer 层由 attention 加 MLP 两部分组成，输出通过残差连接加回 x，构成 residual stream；attention 负责把 France 的信息搬进 is 那一行，MLP 负责在单个 token 内部做非线性变换（3 维升到 6 维隐藏层、ReLU、再降回 3 维）。位置信息靠 RoPE：示例里第一对维度的旋转角是 0°、30°、60°、90°、120°，第二对是 0°、3°、6°、9°、12°，要紧的是相对角度而非绝对角度。打分是 `QK^T`，再除以 head dimension 的平方根（示例 head dimension 取 4，所以除以 2），未来位置的分数置为负无穷做 causal masking，softmax 之后得到注意力权重，values 由 `V = XW_V` 得到，最终 `Output = Head·W_O`。最后一层 unembedding 是 3×12 的矩阵，把 5×3 的隐藏表示投回词表空间，得到 logits，再 softmax 成概率。

结尾几段顺手交代了几件事：LLM 可以看作压缩算法（GPT-3 训练用了大约 1,200GB 文本，模型本身约 350GB）；幻觉来自 logit 分布里那些非零但错误的概率被采样中；早期 LLM 数不清 strawberry 里的 r，是因为一个 token 可能包含多个字母；而「在 prompt 末尾重复一遍指令能提高准确率」，理由是因果遮蔽下模型构造指令表示时还没看到正文。作者也标了架构的分化：GPT-3 是 12,288 维 embedding 加 96 层，Qwen4-35B 是 2,048 维加 40 层，每层用 Mixture of Experts 换掉标准 MLP——256 个专家，由 router 按当前表示挑 8 个。最后一句留了开放口：残差流里确实存在可解释特征（引 transformer-circuits 的 workspace 研究），但 embedding 维度、神经元各自编码什么，仍是开放问题。

## 讨论焦点

### 一、教程本身：最好的科普，和一个劫持滚动条的页面

最直接的好评来自拿它跟数学教材比的人。

> "This is beautifully put together. I wish I had math textbooks in this format when I was in school (hopefully my children will!)." — NullHypothesist [c:51121222]
> （这份东西做得非常漂亮。上学的时候我要有这样的数学教材就好了（希望我的孩子也能有）。）

夸的是交互本身。

> "The scroll highlighting lines of code while visually updating the matrix got a verbal &quot;wow&quot; out of me." — z3c0 [c:51121659]
> （滚动时同步高亮代码行、同时把矩阵里的数字更新掉，这一幕让我直接喊出了「哇」。）

吐槽的火力和好评指向同一批交互设计——滚动劫持、浅灰字、图表随段落切换。

> "The scroll hijacking made the site totally unusable on my iPhone. Text overlapping text, things just popping in as I scroll… totally broken presentation. Scroll should just scroll." — ryandrake [c:51122950]
> （滚动劫持让这个页面在我的 iPhone 上完全没法用。文字叠着文字，边滚边有东西往上弹……排版彻底坏了。滚动就该只是滚动。）

> "I miss the days when text was just text. It&#x27;s so easy now to add thousands of little flourishes and embellishments to everything, but why? Just let me read the damn text." — combobyte [c:51122927]
> （我怀念文字就是文字的年代。现在给什么都加几千个小花饰太容易了，可为什么呢？让我安安静静读那该死的文字就行。）

移动端的反馈更糟，有人最后干脆开着阅读模式看完。

> "Superb content but this site is the reason reader mode exists, Holy Tintinnabulation!" — pandemic_region [c:51123635]
> （内容一流，但这个页面就是阅读模式存在的理由，Holy Tintinnabulation！）

> "It highlighted paragraphs when I wasn&#x27;t reading them, de-emphasizing the ones I was still reading. Annoying over-design." — ambicapter [c:51125861]
> （它高亮的是我没在读的那段，反而把我正在读的弱化了。烦人的过度设计。）

吐槽里还混进了一处代码挑错。

> "Add to that the fact that there&#x27;s an error in the code (END isn&#x27;t defined)" — scoot [c:51122324]
> （再加上代码里还有个错误（END 没有被定义）。）

另一派认为分块聚焦是有意为之，替这套交互说话的人不少。

> "I disagree. It&#x27;s a generally complicated subject and I found the chunking to be helpful in understanding the information. Reading the in focus block builds upon the previously in focus blocks, which is helpful." — butlike [c:51122719]
> （我不同意。这本来就是个复杂的主题，我反而觉得分块有助于理解信息。读当前聚焦的块，是在之前聚焦过的块之上继续搭的，这有帮助。）

> "When I am reading this, the light gray is only for the non-current paragraph. The entire idea is that it&#x27;s not easy to read, because it&#x27;s not what is in focus at the moment." — steveklabnik [c:51121915]
> （我读的时候，浅灰只针对非当前段落。整个想法就是让它不容易读，因为它不是此刻聚焦的内容。）

（steveklabnik 在评论区一共出现三次，后面中文房间那场争论里还有他一条。）

### 二、「下一个 token 预测器」算不算一句贬义词

教程的表述方式是「LLM 通过预测下一个 token 来工作」，评论区立刻分成了两派。而这句话最早被挑出来，是在一条看起来只是随口一提的回复里。

> "Any prior token will influence future tokens, so not sure why it wouldn&#x27;t have an effect. Its just a next token predictor." — Humans [c:51122370]
> （任何前文 token 都会影响后面的 token，所以我不明白为什么这会有影响。它不过就是个下一个 token 预测器。）

后来反复被引用的就是这句（评论里有人直接把它标为「引出整串讨论的那条」）。

> "The description of a &#x27;next token predictor&#x27; is already and always has been dismissive and not reflecting what an LLM does." — origini [c:51124020]
> （把 LLM 说成「下一个 token 预测器」，本身就是、一直都是一种贬低，并不反映 LLM 实际在做的事。）

> "Calling a modern LLM &quot;just&quot; a next-token predictor is like calling a chess master &quot;just someone picking one legal move at a time&quot;,  mechanically true, but imo reductive." — danielbln [c:51122917]
> （把现代 LLM 称作「仅仅」是下一个 token 预测器，就像把象棋大师称作「不过是每步挑一个合法棋」——机械意义上没错，但在我看来是简化过头了。）

反方觉得这句描述恰恰是工程上最有用的一句。

> "By not forgetting that it’s a token predictor, you can better extract something of value by fine tuning what it predicts." — skydhash [c:51126834]
> （别忘了它是个 token 预测器，你才能更好地说清楚怎么微调它预测的东西、从里面榨出价值来。）

> "They still work by predicting the next token. Under the harnesses, validators, system prompts, guard rails, etc, that&#x27;s still happening." — 0xBA5ED [c:51125590]
> （它们仍然是通过预测下一个 token 来工作的。在 harness、校验器、系统提示、护栏这些东西底下，发生的仍然是这件事。）

争论的焦点其实是「预测」这个词该有多宽。有人干脆说这词被用滥了。

> "It sounds profound, but it&#x27;s absolutely unclear. Besides &quot;the network predicts what it has just done&quot; which stretches the definition of prediction to the point of being misleading." — red75prime [c:51125518]
> （听起来很深刻，但其实完全说不清。况且「网络预测自己刚做完的事」这种说法，把「预测」这一定义拉伸到了误导的地步。）

还有人一竿子捅到底：这句话本身不带信息。

> "Also, saying that an LLM is &quot;just a next token predictor&quot; doesn&#x27;t actually carry any useful information, since it&#x27;s trivially true." — pegasus [c:51124165]
> （另外，说 LLM「不过是」下一个 token 预测器，其实不携带任何有用信息，因为这是句平凡为真的话。）

pegasus 同一串回复里给出了区分：只有原始预训练模型是训练语料的统计预测器，之后的微调、RLHF、RLVR 是在往这个预测器里灌注额外智能。

> "Narrowly, it is only the raw, pretrained model that is a statistical predictor of the training corpus. Everything past that: fine-tuning, RLHF, RLVR, etc. is pouring extra-intelligence into the model." — pegasus [c:51124165]
> （狭义地说，只有原始的预训练模型是训练语料的统计预测器；再往后的一切——微调、RLHF、RLVR——都是往模型里灌注额外智能。）

### 三、中文房间：一套把 LLM 拆成矩阵的教程，到底算不算「理解」

教程把模型写成矩阵乘矩阵，于是老问题被重新拎了出来： Searle 那个中文房间，到底还成不成立。

> "I have never made head or tails of the Chinese room thought experiment, before or after LLMs arrived. It never made any sense and I don&#x27;t understand why it is famous." — dagss [c:51122154]
> （不管在 LLM 出现之前还是之后，我都没能搞懂中文房间这个思想实验。它从来就没说得通，我也不知道它为什么这么有名。）

> "The Chinese Room thought experiment never made much sense, to the point that I am not sure what it was supposed to illustrate. For one, it completely ignores complexity." — amzok [c:51121919]
> （中文房间这个思想实验从来就没说得通，弄得我都不确定它到底想说明什么。首先，它完全无视了复杂度。）

反驳 Searle 的人则把矛头指向实验设定本身。

> "However, the complete system consisting of the dictionary, rulebook, and you, taken together, DOES know french." — dagss [c:51130163]
> （不过，词典、规则书和你这三样东西组成的整个系统加起来，确实懂法语。）

dagss 的类比很直接：问房间里的人懂不懂中文，等于问单个神经元懂不懂英语。

还有人不接受「查字典 + 查规则」这条路径本身。

> "1) Words---almost all of them---are polysemous, that is they have multiple meanings, and the set of multiple meanings for some word in one language generally do not all correspond to the same set of meanings for a word in another language." — mcswell [c:51128214]
> （1）词——几乎所有的词——都是多义的，也就是说它们有多个意思，而某个词在一种语言里的多个意思，一般并不对应于另一种语言里同一个词的同样多个意思。）

话题另一头，则是把「强 AI 还是弱 AI」这个老问题重新提出来的人。

> "There&#x27;s no there there?  Strong AI is just Weak AI with bigger models and more training?" — MattCruikshank [c:51121703]
> （所以那里头什么也没有？强 AI 就是更大的模型加更多训练的弱 AI？）

> "On some vague level, this is &#x27;the bitter lesson&#x27;, yes." — steveklabnik [c:51121897]
> （在某个说不清的层面上，是的，这就是「苦涩的教训」。）

### 四、prompt 工程是不是迷信

教程结尾那条「在 prompt 末尾重复指令能提高准确率」的小提示，把另一场老仗重新点燃了。

> "Yeah, I still see a lot of examples of people treating the current models like they did in 2023. There&#x27;s an almost superstitious energy to the &quot;prompt engineering&quot; artifacts that seem to be stubbornly persistent, but overall pointless now." — Trasmatta [c:51122179]
> （是的，我到现在还看到很多人在用 2023 年那套方式对待现在的模型。那些「prompt 工程」产物有种迷信式的能量，顽固地留着，但整体上现在已经没意义了。）

> "Superstition occurs wherever people don&#x27;t understand what they&#x27;re doing. Prompt engineering is one of those superstitions." — thaumasiotes [c:51123145]
> （凡是人们不理解自己在做什么的地方，就有迷信。prompt 工程就是其中一种迷信。）

反驳这个判断的最细致的一条，把「迷信」的落点换了位置。

> "Prompt engineering isn&#x27;t superstition because prompting doesn&#x27;t impact performance - it clearly does. It is superstition because large portions of the people who do &quot;prompt engineering&quot; don&#x27;t measure anything, don&#x27;t adjust their beliefs as the models change, and blindly follow what others are doing." — solidasparagus [c:51124657]
> （说 prompt 工程是迷信，并不是因为提示词不影响效果——它明显影响。是迷信，是因为做 prompt 工程的人里有很大一部分什么都不测、不随模型变化调整自己的信念，只是盲目照抄别人那套做法。）

实验派的建议很朴素。

> "Swear at the model, and be rude&#x2F;mean to it in every prompt, and see if performance changes. If prompt engineering is superstition, then it can&#x27;t have an impact, because the model should ignore presentation and only address the underlying problem." — nomel [c:51124270]
> （每次提示都冲模型骂脏话、语气恶劣，然后看效果有没有变化。如果 prompt 工程是迷信，它就不可能有影响，因为模型应该无视表述方式、只处理问题本身。）

现实派的观察则更微妙：影响确实还在，只是变成了输出文风上的偏差。

> "I tend to agree, but on the other hand even current frontier models exhibit obvious biases that show the influence of the words you choose in the prompt." — rootusrootus [c:51123695]
> （我大体同意，但另一方面，连现在的前沿模型也明显带着偏差，能看出你在 prompt 里选了什么词带来的影响。）

至于协作这件事为什么有用，理由落在模型能力的形状上。

> "The reason collaboration often works much better is that it fills in the valleys of the jagged intelligence of LLMs, and because the models try to read your mind but they can&#x27;t." — ehsanu1 [c:51124469]
> （协作之所以往往效果更好，是因为它填平了 LLM 那份参差不齐的能力里的谷底；而且模型会试图读你的心，但它们读不到。）

这条讨论的收尾是句怀旧。

> "I think you&#x27;re right. Remember when the world thought that the next big job would be as a Prompt Engineer? Good times." — etothet [c:51122916]
> （我觉得你说得对。还记得全世界都觉得下一个热门岗位会是 prompt 工程师吗？好时光啊。）

### 五、教程没讲的三件事：prompt 怎么进、维度怎么来、推理模型算什么

最尖锐的一条技术批评是：整篇教程都在讲补全，没讲模型怎么回应一个 prompt。

> "Like every attempt before it, this one also completely fails to address how an LLM responds to a prompt." — scoot [c:51123090]
> （和此前每一次尝试一样，这篇也完全没讲一个 LLM 是怎么回应 prompt 的。）

他的补充是：`The capital of France is` 根本不是 prompt，是句子片段。

> "&quot;The capital of France is&quot; is not a typical prompt, it&#x27;s a sentence fragment for completion." — scoot [c:51123090]
> （「The capital of France is」不是典型的 prompt，它是用来补全的句子片段。）

另一处空白是嵌入维度怎么定、维度之间是什么关系。

> "Very interesting. I am still at the Transformer Layers paragraph but the text doesn’t explain how embeddings dimensions are chosen and how you calcolate the relationship among them" — andretti1977 [c:51121872]
> （很有意思。我还停在 Transformer Layers 那一段，但文中没解释 embedding 的维度是怎么选出来的，也没解释这些维度之间的关系怎么算。）

回答的人顺带把「维度代表什么」这个问题也拆掉了。

> "They are latent factors. You don’t exactly know what the dimension represent, just that if two tokens are close to each other, they are related somehow. That is determined by the training data." — skydhash [c:51132388]
> （它们是潜在因子。你并不确切知道某个维度代表什么，只知道两个 token 靠近就说明它们以某种方式相关，这是训练数据决定的。）

读不下去的人卡的位置也各不相同。

> "Very cool! But you lost me at the logits section" — mparnisari [c:51124127]
> （很酷！但我在 logits 那一节跟丢了。）

> "I&#x27;m more interested in how they are able to reason" — jokoon [c:51123035]
> （我更感兴趣的是它们怎么推理。）

而教程结尾那条「重复指令」的小技巧，被指出已经被推理模型淘汰。

> "I don&#x27;t think is true any more in the age of reasoning models, since reasoning tokens can act as a global sink to the same effect." — liuliu [c:51121896]
> （在推理模型的时代，我认为这已经不再成立了，因为推理 token 本身就能起到同样的全局汇点作用。）

有人补上了推理模型到底是什么形态。

> "Because the reasoner will re-insert the ask itself right at the beginning of the thought process, so you appending it to the prompt will just redundantly duplicate the ask." — pegasus [c:51124165]
> （因为推理模型会在思考过程一开始就把自己重新插入一遍问题，所以你在 prompt 末尾追加指令，只是把问题重复了一份。）

于是「预测下一个 token」这个说法又被拉回战场。

> "Are you not familiar with the addition of Reasoners in frontier models? They are quite different from a year ago." — so-it-goes [c:51123645]
> （前沿模型里加上 Reasoner 这件事你不了解吗？它们和一年前已经很不一样了。）

> "How does reasoners (or whatever) make them not a next token predictor?" — skydhash [c:51123685]
> （推理模型（或者别的什么）是怎么让自己不再是下一个 token 预测器的？）

### 六、这篇教程是不是 AI 写的，以及教科书会不会死

赞美里也夹着怀疑：这种交互式可视化，是不是模型自己生成的。

> "The “how LLMs work” and “how transformers work” has been explained to death, and with incredible, original visualizations." — golly_ned [c:51125920]
> （「LLM 怎么工作」「Transformer 怎么工作」早就被讲到死透，而且有极其精彩的原创可视化。）

同一条回复的判断是：这篇教程把那些原创工作「开采」了一遍，重新打包成一份简单的视觉综述。

> "That work has been strip-mined and (usefully) repackaged into a simple and effective visual survey. But still strip mined." — golly_ned [c:51125920]
> （那些工作被挖矿式地开采了一遍，（有用地）重新打包成一份简单有效的视觉综述——但仍然是挖矿。）

质疑更直接的那位把金标准摆了出来。

> "Yeah I also found other explanations to be much better, and this reeked like AI generated explanations of AI, and not all that intuitive at all." — stingraycharles [c:51126661]
> （我也觉得别的解释好得多，这篇闻起来就像 AI 生成的、关于 AI 的解释，而且一点也不直观。）

> "The golden standard imho is 3blue1brown." — stingraycharles [c:51126661]
> （在我看来，金标准是 3Blue1Brown。）

但方法论上的支持同样具体：把概念翻译成表格，就能翻译给任何人。

> "Excel is the most technical thing a non-technical person is willing to use. If you can translate your concept to excel, you can explain it to anybody." — jbaber [c:51126069]
> （Excel 是非技术人士愿意使用的东西里最技术的一件。如果你能把你的概念翻译成 Excel，你就能把它讲给任何人听。）

还有一层更大的期待：这种可视化本身可以被模型批量生产。

> "The latest generation of AI models is really good at generating such visual explainers of complex topics." — priorartfilms [c:51123742]
> （最新一代 AI 模型很擅长生成这种复杂主题的可视化讲解。）

> "Chatgpt generative ui is getting there. To me that was as big of a change as reasoning models. It made ai text actually readable." — dominotw [c:51121316]
> （ChatGPT 的生成式 UI 快做到了。在我看来，这跟推理模型一样是量级上的变化。它让 AI 的文本真正变得可读了。）

最后压在这个行业身上的，是一句关于教科书的判断。

> "AI seems primed to kill the textbook industry. Good riddance - they had decades to reform their business models and chose to do nothing instead." — jimbob45 [c:51124081]
> （AI 似乎已经准备好终结教科书行业了。活该——他们有几十年时间改革自己的商业模式，却选择什么都不做。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 教程做得漂亮，数学教材该长这样 | NullHypothesist | 上学时要有这种教材就好了 |
| 交互式演示才是它最强的地方 | z3c0 | 矩阵随滚动更新，值一个「哇」 |
| 把概念翻译成 Excel 就能讲给任何人 | jbaber | Excel 是非技术人愿意用的最技术的工具 |
| 滚动劫持让页面在手机上没法用 | ryandrake | 滚动就该只是滚动 |
| 文字就该是文字，别加小花饰 | combobyte | 我在读作者的想法，不在读他的审美 |
| 阅读模式才是这个页面的正确打开方式 | pandemic_region | 内容一流，页面是阅读模式存在的理由 |
| 高亮的段落和你正在读的段落是反的 | ambicapter | 烦人的过度设计 |
| 分块聚焦有助于理解复杂主题 | butlike | 当前块是搭在之前聚焦过的块上的 |
| 代码里还有个错误 | scoot | END 根本没被定义 |
| 「下一个 token 预测器」这句是贬低 | origini | 这个描述本身就不反映 LLM 在做什么 |
| 机械上为真，但简化过头 | danielbln | 像把象棋大师叫作每步挑一合法棋 |
| 别忘了它是 token 预测器才好微调 | skydhash | 诗意定义是故弄玄虚 |
| harness 底下仍然是预测下一个 token | 0xBA5ED | 护栏、校验器改变不了这件事 |
| 「预测」被拉伸成了误导 | red75prime | 说它预测自己刚做完的事最离谱 |
| 训练语料的统计预测器只有原始模型 | pegasus | 后面的微调与 RL 是在灌注额外智能 |
| 中文房间从来就没说得通 | dagss | 它忽略复杂度 |
| 词典加规则书的整体确实懂法语 | dagss | 问单个神经元懂不懂英语同理 |
| 词是多义的，逐词翻译这条路走不通 | mcswell | 一词多义在两种语言里不对齐 |
| prompt 工程是迷信 | thaumasiotes | 不理解自己在做什么的地方就有迷信 |
| 迷信的是不测量、不更新信念的那部分人 | solidasparagus | 它明显影响效果，问题在人 |
| 冲模型骂脏话试试就知道有没有影响 | nomel | 若无影响，模型该无视表述 |
| 前沿模型仍带着选词带来的偏差 | rootusrootus | 影响还在，只是变成了文风偏差 |
| 协作能填平模型能力的谷底 | ehsanu1 | 模型会试着读你的心，但读不到 |
| 这篇没讲模型怎么回应 prompt | scoot | 「The capital of France is」不是 prompt |
| 嵌入维度怎么定、怎么算关系没讲 | andretti1977 | 维度是潜在因子，不是具体概念 |
| 重复指令的技巧已被推理模型淘汰 | liuliu | 推理 token 本身就是全局汇点 |
| 「how LLMs work」早就被讲到死透 | golly_ned | 这篇是把原创工作挖矿后重新打包 |
| 金标准是 3Blue1Brown | stingraycharles | 这篇闻起来像 AI 生成的关于 AI 的解释 |
| AI 准备好终结教科书行业 | jimbob45 | 他们有几十年可改革，却什么都没做 |

## 总体情绪

这场讨论表面上在讲一篇教程，实际在讲两件更大的事。一件是「怎么把一件难的事讲清楚」：分块聚焦、代码随滚动高亮、矩阵实时更新，这些手法被夸成最好的科普，也被骂成劫持滚动条的过度设计——赞的人说它把抽象的东西落到了可以一眼看懂，骂的人说它连字都不肯给你看清。同一套交互在两种阅读姿态下会给出完全相反的体验，而这恰好是这篇教程想教的那件事：注意力是被设计出来的，只是这次设计的对象换成了读者的滚轮。

另一件是「模型到底是什么」。教程把 LLM 老实写成一张每次重算的概率表，这本来是最没有立场的一种写法，却顺手引爆了整条讨论线：说它是下一个 token 预测器的人被指责在贬低，说它不止于此的人被指责在自欺；双方其实都同意模型仍然在预测 token，分歧全在「预测」这个词该覆盖多大范围——狭义上是训练语料的统计预测器，宽义上就什么都涵盖了。而中文房间这场争论的落点也一样：教程越是把机制拆到矩阵和维度，越会有人问，拆得这么清楚之后，「理解」这个词还剩下什么。

所以这篇教程在 2026 年最后这几天里被讨论的方式，本身就成了一次演示：1113 分、234 条评论，热度还在往上走，读者一边感谢它，一边用它当例子说明「好内容」和「好页面」是两件事。而那句最有共鸣的抱怨——滚动就该只是滚动——恐怕不只适用于这一页。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | How LLMs work, an intuitive and visual guide（HN 主帖，1113 分 / 234 条评论） | <https://news.ycombinator.com/item?id=51120884> |
| 2 | How LLMs work, an intuitive and visual guide（原文，交互式教程） | <https://www.jonathanlhuang.com/llms/> |
| 3 | Mini LLM（3Blue1Brown，评论中被称为金标准） | <https://www.3blue1brown.com/lessons/mini-llm/> |
| 4 | Spreadsheets Are All You Need（评论中提到的表格版讲解） | <https://spreadsheets-are-all-you-need.ai/> |
| 5 | What Is ChatGPT Doing… and Why Does It Work?（Wolfram，评论中提到的另一种解释） | <https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/> |
| 6 | Karpathy 的 LLM 教程视频（评论中拿来对比） | <https://youtu.be/7xTGNNLPyMI> |
| 7 | Language Modeling Is Compression（教程引用的压缩视角论文） | <https://arxiv.org/abs/2309.10668> |
| 8 | TinyStories（评论中用来解释「预测下一个 token 也可能就是推理」） | <https://arxiv.org/pdf/2305.07759v2> |
| 9 | transformer-circuits: workspace（教程末尾提到的残差流可解释性研究） | <https://transformer-circuits.pub/2026/workspace/> |
| 10 | Why AI Can't Spell Strawberry（教程提到的早期模型数字母问题） | <https://techcrunch.com/2024/08/27/why-ai-cant-spell-strawberry/> |
| 11 | CascadiaJS 演讲：600 行 JavaScript 实现 GPT-2（评论中的补充讲解） | <https://www.youtube.com/watch?v=clqB9mpdwok> |
| 12 | Generative UI（Google Research，评论中提到的可视化生成路线） | <https://research.google/blog/generative-ui-a-rich-custom-visual-interactive-user-experience-for-any-prompt> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 1113 分 / 234 条评论，归档入库 139 条，来自 93 个不同账号，评论时间 2026-12-30 17:09 至 2026-12-31 13:54 UTC；教程正文为重度交互页面，归档抓取仅得 564 字符，正文中的模型参数与示例数字另经原站核对）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中涉及的词表规模、概率表条目数、embedding 维度、层数、专家数、RoPE 旋转角、训练数据体量等均出自教程原文；本文未对教程的技术结论做独立核实。

文中出现的第三方链接（3Blue1Brown、表格版讲解、Wolfram 的文章、Karpathy 教程、TinyStories 论文等）均由评论者本人给出，本站未核实其内容与可用性。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
