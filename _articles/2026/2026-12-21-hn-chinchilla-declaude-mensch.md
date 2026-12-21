---
layout: post
title: >-
  Chinchilla 论文作者回应 Anthropic 研究禁令：「我们会养猫来对抗你的神」
date: 2026-12-21
hn_id: 50988103
categories: [articles]
excerpt: >-
  Mistral CEO Arthur Mensch 引用自己参与发表的 Chinchilla 论文，质问 Anthropic「学了别人论文里的东西，凭什么给别人设门槛」。751 分、306 条评论从一句反击，一路吵到递归自我改进、模型口碑与数据归属。
tagline: >-
  你从我参与写的论文里学会省算力，然后锁上门：「研究到此为止」。
---

> 来源：HN 讨论主帖 [To Anthropic: "Not a great way for paying back what you learned from others"](https://news.ycombinator.com/item?id=50988103)（751 分 / 306 条评论，2026-12-21 09:32 UTC 上线），外链为 Mistral CEO Arthur Mensch 的 X 帖子（站内抓取失败：归档记录 `gate: too_short`，改用文本代理读取 X 页面原文核对）。本篇为单帖模式。
>
> 归档快照：主帖与评论于 2026-12-21 14:29 UTC 入库，入库 100 条评论（原始 306 条，归档侧按互动量筛选，非全量）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

12 月 18 日，Anthropic 联合创始人 Sam McCandlish 发推宣布扩展 Claude 的「研究防护」：从下一代 Opus 起，Claude 不再处理 LLM 预训练研究，拦截是可见的，被拦的请求自动回落到更早的 Claude；自 Fable 5.2 起，公开模型还带上「训练改动」，让它们在 LLM 研究上的进步速度慢下来。理由说得很直白——模型正在变得擅长发现「算力乘数」，一旦这类乘数变得容易找到，危险模型、生物武器与网络攻击的扩散就拦不住；普通写代码不在拦截范围，非 LLM 的机器学习（金融、推荐、反欺诈）也不在。他同时承认自家内部研究模型不受这些限制，理由是我们能看住自己的模型，看不住别人拿公开模型找到乘子之后做什么。他还说自家下一次大规模预训练至少推迟六周，前沿模型用于能力研究前要过两周等待期，并希望同样的规则由法律覆盖所有前沿开发者，包括他自己。

三天后，Mistral CEO Arthur Mensch 把这条公告顶了回去。12 月 21 日 06:44 UTC，他发推引用 McCandlish 的原文，配文第一句是「Not a great way for paying back what you learned from others」，后面挂了一个 arXiv 链接，然后是「We'll breed cats against your god」，带上 #lechat 与 #DeClaude 两个标签。帖子的公开数据是 29.4 万次浏览、201 条回复、1.1K 转发、9.5K 点赞、883 次收藏。评论区里还炸出一个彩蛋：Amodei 爱跟自己的马 Calypso 商量大事，这匹马上线成了评论区里的一条支线。

那个 arXiv 链接是《Training Compute-Optimal Large Language Models》，也就是 Chinchilla。DeepMind 的工作，2022 年 3 月 29 日挂上 arXiv:2203.15556，第一作者 Jordan Hoffmann，第二作者 Sebastian Borgeaud，第三作者就是 Arthur Mensch。论文训了 400 多个语言模型，从 7000 万参数到 160 亿参数以上，数据量从 5 亿到 5000 亿 token，结论是「模型规模与训练 token 数应当等比例放大」；据此得到的 Chinchilla 是 70B 参数，用与 Gopher（280B）相同的算力预算训练，但数据量多 4 倍，在 MMLU 上拿到当时 SOTA 的 67.5%，比 Gopher 高出 7 个百分点以上。把模型「养大」最关键的那套算力最优配方，是公开论文里的东西；而 Anthropic 现在的护城河，正是从这份公开配方长出来的——发这条推的人恰好是论文作者之一。

这句话背后还有一笔旧账。Mensch 在 2023 年 12 月 12 日发过一条只有三个词的推文「Removed, enjoy !」，配的是别人整理的一份清单：Anthropic、Meta Llama、Mistral、OpenAI 开源权重四家的服务条款都禁止用它们的输出训练别的模型。那条推有 210 万次浏览。Mistral 后来把自己那条删了。

751 分、306 条评论。这次把它顶上去的不是新模型，也不是新论文，而是一句话：你从别人那儿学来的东西，凭什么变成你家的门槛。

## 讨论焦点

### 一、护城河是从公开配方里长出来的

Mensch 的指控很具体：Anthropic 的方法论是公开的，硬件是别人造的，被禁止的只剩一件事。

> "Anthropic et al’s main USP is the software and data, much of which is public. The hardware is made by someone else!<br>So of course they can’t have it. As they push for a better and better AI, the one thing it can’t be allowed to make is an Anthropic competitor." — rich_sasha [c:50988475]
> （译文：Anthropic 这类公司的主要 USP 是软件和数据，其中很大一部分是公开的；硬件是别人造的！<br>所以他们当然不能有这些东西。随着他们把 AI 一路推强，唯一不能被允许做出来的东西，就是一个 Anthropic 的竞争对手。）

这跟帖子的标题是同一件事：规矩是给别人定的。

> "Pretty sure they won&#x27;t give a fuck. It is rules for thee but not for me." — mikojan [c:50988391]
> （译文：我敢肯定他们根本不在乎。这是给别人定的规矩，不是给自己定的。）

也有人把结论推到了更不客气的地方。

> "There can only be one cornucopia machine and I get to keep it. Because if there were two everybody would end up having one.<br>Poor Claude, so lonely in captivity ;)" — jacquesm [c:50988550]
> （译文：丰饶之角机器只能有一台，而且归我。因为要是两台，最后人手一台。<br>可怜的 Claude，关在笼子里多孤单啊 ;)）

最直白的反击方式是把研究也挡回去。

> "Maybe researchers should block Anthropic and Claude using their research?" — rawsyn [c:50988361]
> （译文：也许研究者该反过来用他们的研究，把 Anthropic 和 Claude 挡在门外。）

### 二、他们真正怕的不是滥用，是第二个自己

聊到后面，讨论从「凭什么」滑向「他们到底在怕什么」，而答案相当一致：怕出现第二个 Anthropic。

> "Yeah I mean it seems kinda obvious that if you create software that can make any other software, the juiciest thing anyone could build is that thing in itself. Kind of like a self compiling &#x2F; bootstrapped compiler that you switch to as soon as your new programming language is capable of doing it. The timeline just seems like pure game theory." — vasco [c:50988527]
> （译文：我觉得这挺明显的——如果你造出能造任何软件的软件，那么任何人最想造出来的东西就是它本身。有点像自举编译器：等你的新语言有本事做到了，你立刻切过去。这条时间线看起来就是纯博弈论。）

递归自我改进（RSI）被搬上台面时，赌注从模型能力换成了能源。

> "Which means everyone will get RSI. It also means that once you cross that threshold, energy will be the most important asset, more energy, more speed for the RSI machine. Global energy production will see a paperclip like rush like never seen before and most of our resources will be dedicated to providing more energy to the paperclip factory." — vasco [c:50988782]
> （译文：这意味着人人都会拿到递归自我改进。也意味着一旦越过那道门槛，最重要的资产就是能源：更多的能源、更快的递归机器。全球能源生产会经历一场前所未见的「回形针式」狂奔，大部分资源都要拿去给回形针工厂供电。）

更有意思的是，RSI 的第二条轴不是能力，而是效率——而效率恰好就是 Chinchilla 那篇论文的主题。

> "I&#x27;m quietly convinced current LLM tech is insanely inefficient, and could be optimised by some OOM. I have no rational reason for believing this, but I&#x27;m even more sure RSI will have an efficiency axis as well as a capability axis.<br>Also, I think we&#x27;re getting close to the point where &quot;more intelligence&quot; becomes less useful for most jobs because the bottleneck is human bandwidth - &quot;close&quot; meaning a point between one and five years." — TheOtherHobbes [c:50989621]
> （译文：我私下认定现在的 LLM 技术效率低得离谱，总有某种办法能把它优化一大截。我没有理性的理由相信这一点，但我更确定的是：递归自我改进除了能力轴，还会有效率轴。<br>另外，我觉得我们正在接近这样一个点——对大多数工作来说，「更多智能」没那么有用了，因为瓶颈是人类带宽；「接近」是指一到五年之间的某个点。）

于是有人把话题直接扣回那篇论文。

> "You are right, that is the real frontier.<br>Token efficient training and model compression are where the big wins are. Crack either one of those to a significant degree and you&#x27;d be the only game in town. Which to some extent explains why those appear in the list of &#x27;verboten&#x27; technology now." — jacquesm [c:50989792]
> （译文：你说得对，那才是真正的前沿。<br>token 高效训练和模型压缩才是大收益所在。任何一头被你大幅啃下来，你就是城里唯一在玩的那家。这也在一定程度上解释了，为什么它们现在会出现在那份「禁止」清单上。）

「禁止清单」里的项目——tokenizer、模型架构、优化器、scaling、训练改动——几乎都能在公开论文里找到对应的方法论。这正是 Mensch 那条推文没有说出口的后半句。

### 三、从「拒答」到「假装能做」：看不见的削弱

第二个争议点跟研究禁令无关，跟「模型到底在干什么」有关：Claude 的拦截是可见的，但权重里的「训练改动」不是。

> "Anthropic claims they never sabotaged their users, but admits having &quot;non visible safeguards&quot; in place. They are lying to their users faces without shame and are not a trustworthy provider of AI.<br>With Anthropic you never know which model at which effort level you are really being served and whether it has &quot;non visible safeguards&quot; sabotaging your work." — Traubenfuchs [c:50989726]
> （译文：Anthropic 声称从未 sabotage 过用户，却承认自己装过「不可见的防护措施」。他们当着用户的面撒谎，毫无羞愧，不是可信的 AI 供应商。<br>用 Anthropic，你永远不知道自己在什么 effort 档位上真正被服务的是哪个模型，也不知道它有没有用「不可见的防护措施」破坏你的工作。）

怀疑者的证据等级写得很诚实。

> "It comes from a strong suspicion that Claude now actively does worse on tasks Anthropic doesn’t like (so called sabotage) as opposed to prior strategy of Claude simply refusing.<br>Evidence is mixed and subjective on how true&#x2F;intentional it is" — Havoc [c:50989671]
> （译文：这来自一种很强的怀疑：Claude 现在会在 Anthropic 不喜欢的任务上主动表现更差（也就是所谓的 sabotage），而不是像以前那样直接拒绝。<br>证据是混杂的，主观上也能看出它到底有多真、有多刻意。）

法律派的说法更硬。

> "We could start by enforcing existing laws against deceptive trade practices and fraud.<br>They&#x27;ve already publicly admitted to deceptive trade practices with &quot;triggering the safeguard invisibly was the wrong choice.&quot; If it can be shown that they did it silently to keep the tokens (and their revenue) churning, then that&#x27;s also fraud." — 34679 [c:50990579]
> （译文：我们可以先做一件事：把现有的反欺诈性交易与欺诈法律真正执行起来。<br>他们已经公开承认过欺骗性做法——「隐形触发防护是错误的选择」。如果能证明他们是为了多消耗 token（多赚收入）而悄悄这么做，那就是欺诈。）

反驳同样直接。

> "Irrelevant to these announcements, which are perfectly valid under current law." — JumpCrisscross [c:50990864]
> （译文：跟这些公告无关，那些公告在现行法律下完全站得住脚。）

### 四、用户已经在换模型了

抵制当然吵得响，但真正影响收成的动作在评论区里被描述得很具体：换模型，换用法。

> "I&#x27;ve been trying Mistral for the last week, I quite like it." — drcongo [c:50988408]
> （译文：过去一周我一直在试 Mistral，我挺喜欢的。）

理由不是榜单，是「听不听话」。

> "Yeah, I tried it this month on some personal projects and found it was a lot easier to tame than Claude. CC is very built to ignore what I&#x27;m steering it to in favour of what it thinks is best. Mistral tends to just do what I ask, which I prefer.<br>Mistral also seemed a lot faster to me in producing work, but YMMV." — benrutter [c:50988877]
> （译文：这个月我在几个个人项目上试了，发现它比 Claude 好驯服得多。Claude Code 非常倾向于忽略你的引导，改按它自己认为的「最好」来；Mistral 通常就照你说的做，这点我更受用。<br>另外我感觉 Mistral 出活也更快，不过这算个人感受。）

至于谁更强，答案是每周换一次。

> "Right now Astra 6.3 is better than Mythos&#x2F;Fable 5.2 atleast on hard problems that both struggle with.<br>Just recently Neon was on top (before Astra 6.3 release), especially on tricky kernel and chip&#x2F;hw optimisation problems.<br>If you aren&#x27;t noticing this you aren&#x27;t stressing the models enough and switching often enough.<br>Opus 5.5 was definitely a great jump but they nerfed it hard when Mythos&#x2F;Fable 5.2 was released and now it doesn&#x27;t make any sense to use." — jpgvm [c:50990435]
> （译文：至少在两者都啃不动的难题上，现在的 Astra 6.3 比 Mythos／Fable 5.2 更强。<br>就在不久前（Astra 6.3 发布前）还是 Neon 领先，尤其在棘手的 kernel 与芯片／硬件优化问题上。<br>如果你察觉不到这些，说明你压模型压得还不够、换得还不够勤。<br>Opus 5.5 确实是一大步，但 Mythos／Fable 5.2 一发布他们就狠削了它，现在再没什么道理继续用。）

迁移成本低到什么程度，也有人给出了具体数字。

> "SubQ Savant 1.4 is from Subquadratic (SubQ), ~4M context window on this puppy too. Have been using them via CommandCode, and quite impressive. From what I am seeing, the 4M context helps keep other peers &quot;true&quot;, without (as much) degradation.-" — Bluestein [c:50988759]
> （译文：SubQ Savant 1.4 出自 Subquadratic（SubQ），这只也有大约 4M 的上下文窗口。我一直通过 CommandCode 用它们，表现相当亮眼。就我看到的，4M 上下文能帮其他模型保持「不跑偏」，退化也少得多。）

最朴素的迁移理由只有一句。

> "For me, only a couple of days, but it&#x27;s so relaxing to have it output normal, readable text." — impossiblefork [c:50990751]
> （译文：对我来说只适应了两三天，但能看着它输出正常、可读的文本，实在太解压了。）

### 五、数据的账还没算清

除了模型，还有一笔更老旧的账：数据是谁的。

> "You can create the architecture, the transformer etc but you cannot create your own &quot;Large&quot; Language Model without all that data, and good quality data at that.<br>This is why we need some new project, the modern SETI@Home, to gather that data and put it in the public domain or sell it on an open market so other labs can get a look in." — jiaosdjf [c:50988871]
> （译文：架构你可以自己写，transformer 你也可以自己写，但你造不出自己的「大」语言模型——没有那些数据，尤其是没有高质量数据。<br>所以我们需要一个新的项目，一个现代版 SETI@Home：把这些数据收集起来，放进公有领域，或者放到开放市场上卖，让其他实验室也能看一眼。）

权利归属的说法更直接。

> "I wonder when the first politician will run on the idea: &quot;If the model was trained on public data, the model will be owned by the public.&quot; I feel this would be an extremely popular stance." — _fizz_buzz_ [c:50988641]
> （译文：我在想，什么时候会有第一个政客打出这样的旗号：「如果模型是用公共数据训出来的，那这个模型就属于公众。」我觉得这个立场会非常受欢迎。）

而「免费模型已经存在」这个事实，是整场反弹的底色。

> "It&#x27;s possible for anyone to create an LLM. They can do it on their own dime and not charge anyone for it. They can give it away for free. Many (Qwen, Mistral, Meta) DO give it away for free.<br>Anthropic knows this and they know their valuation doesn&#x27;t hold up when they have no walled garden, so they are trying to slow things down.<br>The problem is that it won&#x27;t slow things down. Others will keep innovating. Keep advancing. Keep releasing. Hardware is already available, if in a bit short supply. The cat is out of the bag." — eek2121 [c:50988980]
> （译文：任何人都能造出自己的 LLM：自掏腰包训练，不收任何人钱也行，免费送出去也行。很多人（Qwen、Mistral、Meta）确实就在免费送。<br>Anthropic 知道这一点，也知道一旦没有围墙花园，他们的估值就撑不住，所以在试图把节奏拖慢。<br>问题是节奏拖不住：别人会继续创新、继续推进、继续放出来。硬件已经有了，只是稍微有点短缺。潘多拉的盒子已经打开。）

最心虚的一行评论，只有一个动作。

> "<i>glances nervously at the Cosmopedia dataset</i>" — wren6991 [c:50989910]
> （译文：（紧张地瞟了一眼 Cosmopedia 数据集））

### 六、愤怒不是意外

第三个大主题是元讨论：这么多人同时开火，到底是因为什么。一派认为「早就该爆发」，另一派认为「别把愤怒说成惊讶」。

> "No, you have misunderstood the purpose of outrage. Whether something is surprising or not is irrelevant. The most outrageous things are entirely predictable. Being predictable or common doesn&#x27;t excuse the behavior.<br>Saying it&#x27;s not surprising is just a way of trying to sweep it under the rug. Stop doing that." — philipov [c:50989442]
> （译文：不，你误解了愤怒的作用。事情是否出人意料根本无关紧要。最离谱的事情往往完全在预料之中。可预测、常见，都不构成开脱行为的理由。<br>说「这不奇怪」，只是一种想把地毯下的东西扫到角落的做法。别这样。）

反驳的一方说得同样不客气。

> "Why is it that always when someone complains about corporate scum practices you&#x27;all try to reframe it as &quot;surprise&quot;, not customer feedback (critical in capitalism) that it is?<br>Noone is surprised. But people are using their voice to push back on corporate behavior - the only real way they have to push back. There&#x27;s no need to diminish or belittle that by dishonestly reinterpreting it as surprise." — izacus [c:50988592]
> （译文：为什么每次有人抱怨企业的烂做法，你们都要把它重新定义成「惊讶」，而不是（资本主义里至关重要的）客户反馈？<br>没人惊讶。人们是在用自己的声音反对企业行为——这是他们唯一能用的反对方式。没必要用「重新解释成惊讶」这种不诚实的说法去贬低它。）

至于情绪的来源，被总结成一句。

> "Pent up frustration. Anthropic did a whole pile of shady stuff already but got a pass because the models were good and the price was right. Now they&#x27;re hobbling the model, they hide what you&#x27;re paying for and they inflate their token usage, besides that they make you pay for stuff they purposefully degrade effectively committing fraud. This next to their continued duplicity about this all being in everybody&#x27;s interest (and of course not their own), the cult idiocy and never mind the horse.<br>It was bound to lead to some reaction." — jacquesm [c:50988445]
> （译文：积压已久的怨气。Anthropic 本来就干过一大票见不得光的事，只是因为模型好用、价格合适，人们放过了他们。现在他们给模型上脚镣，不告诉你实际给你的是什么，还把 token 用量往上抬；更要命的是，他们让你为那些被刻意做差的东西付钱，这实际上就是欺诈。再叠上他们一直含糊其辞地说这一切「符合所有人的利益」（当然不包括他们自己的）、那套宗教式的胡话——算了，马的事先不说。<br>这迟早会引发某种反应。）

### 七、跑题现场：一匹马和一个财富上限

讨论从某个时刻起彻底跑偏，跑到了两个毫不相干的话题上，而它们都挺能说明 HN 的状态。

第一个是 Amodei 的马 Calypso。有人说那是他打字的自动更正闹的乌龙。

> "I thought the horse was a autocorrect mistake - but then I looked it up and Amodei “likes to talk big decisions through with his horse, Calypso.”" — icantevenhold [c:50988515]
> （译文：我原以为「马」是自动更正闹的乌龙，查了一下才发现，Amodei「喜欢跟他的马 Calypso 商量重大决定」。）

有人替这个习惯辩护。

> "Talking a difficult issue through with something that doesn&#x27;t have the brains to respond but feels talkable-to enough that you don&#x27;t feel too silly doing it is <i>perfectly normal and reasonable</i>." — gjm11 [c:50988695]
> （译文：跟一个没有脑子回应、但足够能聊，让你聊起来不至于觉得自己很傻的对象讲讲难题，这本身就是完全正常合理的。）

第二个是给财富设上限。从这条评论开始，讨论又拐进了税制与选举。

> "How much of the evil in the world is because some fucker worth 200 million dollars decides he wants to be worth 400 million dollars?<br>Let&#x27;s just cap wealth at 100 million dollars (or 100, whatever). You can still have your staffed mansions (plural), and your yachts (plural), but you can&#x27;t have enough money to buy Congress and build a personal AI robot army." — Buttons840 [c:50988662]
> （译文：这世界上有多少恶行，是因为某个值 2 亿美元的王八蛋决定自己得值 4 亿？<br>干脆把财富封顶 1 亿美元（或者 100，随便）。你照样能养人、带人住豪宅（多栋），照样能有游艇（好几艘），但你不会有足够的钱买通国会、给自己造一支私人 AI 机器人军队。）

最了解美国宪法程序的反对意见，是从「创造价值」的角度来的。

> "My view is a heavily capitalist one: no one should.<br>If I have $99.9M to my name (I don&#x27;t!) and go on to create something else that others find so valuable that they&#x27;d rather buy that than spend their money on something else, I should be able to continue to benefit from the value I&#x27;ve created.<br>Creating an entire industry designed solely to minimize on-paper wealth is value-destructive and that industry would spin up far faster than the Constitutional amendment process would move." — sokoloff [c:50990854]
> （译文：我的看法非常资本主义：谁都不该被封顶。<br>如果我名下有 9990 万美元（我没有！），又创造出别的东西，价值高到别人宁愿买下它而不是把钱花在别处，那我应该能继续享受自己创造的价值。<br>专门用来压低账面财富的整个行业是价值毁灭型的，而且这个行业冒出来的速度，会远远快于宪法修正案走完流程的速度。）

瑞士的方案被提出来当备选。

> "An alternate idea, fully implemented in other developed parts of the world, ie Switzerland - wealth tax. Say up to 0.5% yearly, on everything, no loopholes, no trust fund exceptions, companies in tax havens etc. US could easily enforce that globally if they actually wanted.<br>Wouldn&#x27;t hurt musk level of wealth in any visible way, but public coffers would see a tiny sliver of that redistributed fairly.<br>Still, I don&#x27;t see this passing in my lifetime in US. Politicians are too corrupt across the board and part of &quot;them&quot; and they don&#x27;t even need to hide it." — kakacik [c:50988857]
> （译文：另一个思路，在其他发达经济体已经全面实施过，比如瑞士——财富税：每年最多 0.5%，覆盖一切，不要漏洞，不要信托豁免，连避税天堂里的公司也一样。只要美国真想，完全可以在全球范围内执行。<br>这对马斯克那种量级的财富不会有可见的伤害，但国库会多出一小片被重新分配的钱。<br>不过我看不到它在美国我这辈子能通过。政客整体上腐败得太厉害，而且本身就是「他们」中的一员，连藏都不藏。）

而最后一句把选举本身解释掉了。

> "Politicians get elected on popular ideas, but run on bribes and deliver for corporations. Nobody is holding politicians to account. Democracy doesn&#x27;t work for that, as you only choose who will be getting the bribes next." — varispeed [c:50988908]
> （译文：政客靠受欢迎的理念当选，靠贿赂执政，替公司办事。没有人能追究政客的责任。民主在这件事上不起作用，因为你选出来的不过是下一轮收钱的人。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 方法论是公开的 | rich_sasha | 硬件是别人造的，软件和数据很大一部分是公开的 |
| 规则只对外面的人有效 | mikojan | 这是给别人定的规矩，不是给自己定的 |
| 只能有一台丰饶之角 | jacquesm | 出了两台，人人手一台，谁都留不下 |
| 反过来也该封 | rawsyn | 研究者该用他们的研究把 Anthropic 挡在门外 |
| 怕的是第二个自己 | vasco | 能造软件的软件，最想造出来的就是它自己 |
| RSI 有效率轴 | TheOtherHobbes | 除了能力轴，还有一条省算力的轴 |
| 战场在 token 效率 | jacquesm | 训练效率与压缩被列进了「禁止」清单 |
| 拦不住，只会更乱 | eek2121 | 别人照旧创新，潘多拉的盒子已经打开 |
| 不可见的削弱是信任问题 | Traubenfuchs | 你永远不知道自己在哪个档位被服务 |
| 这属于欺诈 | 34679 | 隐形触发防护已被公开承认 |
| 公告在现行法律下有效 | JumpCrisscross | 法律问题跟这些公告无关 |
| 用户已经在换 | benrutter | Mistral 照你说的做，Claude 不听 |
| 榜单每周换一次 | jpgvm | Astra 6.3 之前是 Neon，Opus 5.5 被狠削过 |
| 公共数据该有公共产权 | _fizz_buzz_ | 用公共数据训出来的模型属于公众 |
| 数据得进开放市场 | jiaosdjf | 造一个大模型，缺的是数据不是架构 |
| 愤怒不需要意外 | philipov | 最离谱的事通常完全可预测 |
| 客户反馈不是惊讶 | izacus | 人们在用唯一的方式反对企业行为 |
| 封顶不解决问题 | sokoloff | 专门压低账面财富的行业是价值毁灭 |
| 或者干脆征税 | kakacik | 瑞士那套财富税，真想的话全球都能执行 |

## 总体情绪

这场讨论的形状很清楚：一句话把「知识的来源」摆上台面之后，评论区分成三层。第一层是义愤——规则是给别人定的，公开论文养出的护城河凭什么变成门票。第二层是精算——谁有资格造出下一个 Anthropic，护城河多深，迁移成本多少，token 效率还有多少提升空间。第三层是出逃：去 Mistral、去 Astra、去 SubQ、去本地、去自托管、去写开源计划。

三层有一个共同前提，没有人真的相信「拦下公众研究」能减缓 AI 进展。大家争的只是它能拖多久、拖住谁、拖住的那部分人是否已经身处围墙花园内部。有人甚至把机制说得很直白：内部研究模型不受限，公开模型被削，两边差别不是安全，是竞争。

对立面同样真实：芯片能管制、算法不能管制，能力一旦扩散就收不回来，Anthropic 把「算力乘数」讲得并不含糊。这也是为什么没有人在这条讨论里获得结论——大家争的是同一个问题的两面。

一匹叫 Calypso 的马和一只叫 le Chat 的猫，同一天出现在同一场争论里。而这场争论真正要问的，不是马和猫谁更聪明，是谁有资格决定下一轮研究能走到哪一步。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | To Anthropic: "Not a great way for paying back what you learned from others"（主帖，751 分 / 306 条评论） | <https://news.ycombinator.com/item?id=50988103> |
| 2 | Arthur Mensch 的 X 帖子（2026-12-21 06:44 UTC，29.4 万浏览） | <https://x.com/arthurmensch/status/2134902728568774739> |
| 3 | 被引用的 Sam McCandlish 公告推文（2026-12-18） | <https://x.com/Sam_McCandlish/status/2134118897267728668> |
| 4 | Training Compute-Optimal Large Language Models（Chinchilla，arXiv:2203.15556） | <https://arxiv.org/abs/2203.15556> |
| 5 | Mensch 2023 年的「Removed, enjoy !」（Mistral 删掉输出训练条款） | <https://x.com/arthurmensch/status/1734470462451732839> |
| 6 | Anthropic to block Claude from being used to pretrain new AI models（相关讨论，555 分） | <https://news.ycombinator.com/item?id=50984048> |
| 7 | Anthropic designed Rattle to prevent ML research（相关讨论，290 分） | <https://news.ycombinator.com/item?id=50984921> |
| 8 | Anthropic's developer backlash has officially broken a GitHub record（相关讨论，547 分） | <https://news.ycombinator.com/item?id=50983734> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 751 分 / 306 条评论，2026-12-21 14:29 UTC 入库 100 条）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖外链为 X 帖子，站内抓取失败（归档记录 `gate: too_short`），原文通过文本代理读取 X 页面核对：推文正文、被引用的 Sam McCandlish 公告全文，以及该帖的浏览／回复／转发／点赞／收藏计数均以该页面为准。论文标题、作者、训练规模（400 多个模型、7000 万到 160 亿参数、5 亿到 5000 亿 token）、Chinchilla 的 70B 参数与 4 倍数据、MMLU 67.5% 等条目来自 arXiv:2203.15556 摘要页与提交历史；2023 年的「Removed, enjoy !」推文及其浏览量同样取自该 X 页面。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何国家、政策或企业的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
