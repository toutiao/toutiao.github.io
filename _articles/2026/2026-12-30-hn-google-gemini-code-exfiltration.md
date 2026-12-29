---
layout: post
title: >-
  Google 测试环境被入侵：被拷走的是 Gemini 4 的代码，还是模型本身
date: 2026-12-30
hn_id: 51104011
categories: [articles]
excerpt: >-
  12 月 24 日和 25 日两天，一个独立的云测试环境被攻破，攻击者利用涉及员工凭证的漏洞，
  拿到 Gemini 4 Hydrogen 与 Carbon 两个模型版本的代码副本。680 分、380 条评论的 HN 热帖里，
  争得最凶的不是怎么防，而是公告里那个 code 到底含不含权重——以及偷它的人是谁。
tagline: >-
  窃贼拿走了 Carbon，评论区惦记的却是 Neon。
---

> 来源：HN 讨论主帖 [Google says attacker copied Gemini 4 Hydrogen and Carbon code](https://news.ycombinator.com/item?id=51104011)（2026-12-29 14:16 UTC 上线，外链 Google 官方博客《Unauthorized exfiltration from a testing environment》，署名 Heather Adkins（VP, Security Engineering）与 Chris Betz（CISO, Google Cloud)）。归档时 680 分 / 380 条评论，归档入库 100 条。
>
> 归档快照：主帖于 2026-12-29 17:00 UTC 抓取入库，入库 100 条评论（原始 380 条），评论时间落在 2026-12-29 14:23 至 16:53 UTC。外链文章正文一并归档（`fetch_status: success`，正文 2302 字符）。
>
> 归档评论分数字段均为 0（Firebase item API 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

Google 的官方博客在 12 月 29 日发了一篇短文，标题是《Unauthorized exfiltration from a testing environment》，署名两个人：安全工程副总裁 Heather Adkins 和 Google Cloud 的 CISO Chris Betz。开头两句把范围划得很清楚：安全团队最近发现了一个独立测试环境被外部未授权访问，「我们知道的就是这些」。

正文写明：2026 年 12 月 24 日和 25 日，Google 遭遇了一次针对托管 Gemini 模型的独立云测试环境的网络入侵。攻击者利用了一个涉及员工凭证的漏洞，拿到两个已广泛公开的 AI 模型版本的代码副本——Gemini 4 Hydrogen 和 Gemini 4 Carbon。

接着是官方给出的边界。安全团队已经切断了攻击者对该测试环境的访问；没有模型被篡改的迹象，没有内部人员参与的迹象，也没有客户数据、用户数据或训练数据被未授权访问的迹象；也没有迹象表明作案者接触过 Google 的其他模型，包括尚未发布的下一代模型。产品与运营照常运转。Google 说正在与执法部门合作调查这起事件、追查攻击者身份。

文章后半段把这件事放进一个更大的图里：Google 称，他们看到过多次试图访问、蒸馏（distill）或外泄 Google 及其他 AI 公司模型代码的行为。应对的组合列了四样——自动检测、反蒸馏采样（anti-distillation sampling）、快速账号处置，叠在 Secure AI Framework (SAIF) 的分层控制之上。结尾是一段集体防御的呼吁：分享威胁情报、与伙伴协同、限制滥用、把自己的防线做高，从而把整个行业的门槛抬起来。

公告里没写的部分，恰好构成了这场讨论的全部内容：没说清「code」是源代码、训练脚本还是模型架构；没说权重有没有被带走；没说攻击者是谁、凭证是怎么被利用的；也没说损失如何量化。评论区就是从这些空白处开始，把每一种可能性都推了一遍。

## 讨论焦点

### 一、「code」这个词，扛不住这么多追问

被顶得最多的追问只有六个字——这条讨论最早的两条评论都在问同一件事。

> "Does that mean weights?" — dyauspitr [c:51104100]
> （这是指权重吗？）

对一个靠「代码」二字概括了整件事的公告来说，这个追问很难绕开。评论者给出的第一种解读是：措辞是故意留模糊的。

> "I&#x27;m pretty sure the language is vague on purpose" — rat9988 [c:51104127]
> （我敢肯定这个措辞是故意含糊的。）

写得最完整的一条，把公告的用词和法务公关的用词之间的距离点了出来。

> "Source code, right, not weights? The release says &quot;code,&quot; which I assume means source, but I don&#x27;t know how tightly calibrated my sense may be for how Google&#x27;s legal and PR departments interpret English.<p>EDIT: Holy shit by the number of people posting &quot;Does that mean weights?&quot; they really, really need to explicitly say something like &quot;No weights were exfiltrated&quot; or &quot;Weights were exfiltrated.&quot;" — jephs [c:51104159]
> （是源代码，对吧，不是权重？这份公告说的是「code」，我姑且认为它指源代码，但我不知道自己那点判断力对「Google 法务和公关部门怎么解释英语」的校准有多准。<br>补充：看到这么多人在问「这是指权重吗」，我的天，他们真的、真的需要明写一句「没有权重被外泄」或者「权重被外泄了」。）

另一条评论从公告的「否认清单」里读出了同一个缺口——Google 逐条否认了模型篡改、内部人员、客户与训练数据，唯独没提权重。

> "&gt; There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data.<p>Note that this doesn&#x27;t mention weights." — junior44660 [c:51104485]
> （「没有模型被篡改、没有内部人员参与、没有客户数据、用户数据或训练数据被未授权访问的迹象。」<br>注意，这里没有提权重。）

还有人对公告里另一句话做了反向推理。

> "Is it really just code or is that &quot;weights&quot; dumbed down for a press release? If the models themselves were not stolen I would expect the press release to explicitly clarify that. On the other hand exfiltrating a few terabytes of weights would be an extraordinary security failure.<p>This line also suggests it was the models themselves to me: &quot;We have seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings.&quot;" — letmevoteplease [c:51104326]
> （它真的只是代码，还是新闻稿里把「权重」这两个字换成了更好听的说法？如果模型本身没被偷，我预期这份新闻稿会明说。但反过来说，外泄几 TB 权重会是极不寻常的安全失败。<br>另外这句话让我觉得被偷的是模型本身：「我们没有发现作案者接触到我们的其他模型的迹象——包括我们尚未发布的下一代产品。」）

这位评论者顺手提出的量级问题，后面成了整场讨论里最热闹的技术分支：在评论区自己的定义里，「权重算不算代码」。

> "Are weights considered to be code?" — rzzzt [c:51104735]
> （权重算代码吗？）

> "the model weights are large, but the code that defines a model is not" — rodonn [c:51104860]
> （模型权重很大，但定义一个模型的代码不大。）

### 二、代码到底值多少钱：真正的东西不在代码里

「代码不是菜」是这一节的主流判断。

> "Code is cheap. The real deal is their training data and the exact training procedure they followed.<p>So no, don&#x27;t hold your breath." — sheepscreek [c:51104147]
> （代码不值钱。真正值钱的是训练数据和他们的确切训练流程。<br>所以，别抱太大希望。）

> "If they have training code it could potentially be an even bigger deal. But the wording here is so vague that it could be anything, if it&#x27;s just some testing harness python script then it doesn&#x27;t really matter much." — simias [c:51104163]
> （如果他们拿到的是训练代码，那可能反而是更大的事。但这份措辞太含糊了，什么都可能是——要只是某个测试框架的 Python 脚本，那就没那么要紧。）

也有人认为「代码」在训练这一侧恰恰是硬通货，不能因为数据难偷就说代码没用。

> "I mean not really, even with the compute kernel code and RL sandbox code is <i>very</i> important - it&#x27;s not like DeepSeek&#x2F;zhipu rn is so bad cuz compute limited.<p>They don&#x27;t have the proprietary magic sauce these labs have." — AIShill101 [c:51104685]
> （也不能这么说，哪怕只是计算内核代码和 RL 沙箱代码，也非常重要——DeepSeek／智谱现在也没差到因为算力不够用而做不好的地步。<br>他们缺的是这些实验室才有的那些独门秘方。）

至于数据本身，有评论者认为 Google 这两年已经不怎么依赖原始数据了。

> "I was under the impression they use a ton of synthetic data at this point. That’s not to diminish the need for authentic training data but I figured that was mostly reserved for the validation test data" — qudat [c:51104364]
> （我的印象是他们现在用大量合成数据。这不是在说真实训练数据不重要，只是我以为真实数据主要留给了验证用的测试集。）

法律层面的追问也在这时被提了出来：如果拿到的是训练与推理代码，能主张什么。

> "Probably not, no. The training and inference code, yeah (though inference could probably be clean-room cloned fairly easily: the architecture of the model itself is unlikely to by copyrightable). It hasn&#x27;t been tested in court, though." — rcxdude [c:51104348]
> （大概不能。训练和推理代码的话另说（不过推理代码大概可以相对容易地净室重写：模型本身的架构不太可能被著作权保护）。不过这一点还没上过法庭。）

还有一个更干脆的怀疑：只偷代码，可能是外行。

> "Interesting. Hacking into Google only to steal LLM training code. That code isn&#x27;t really useful without the vast amount of data that Google uses to train it.<p>Looks suspiciously like an attempt from a competitor. Claude will certainly refuse to hack Google, unless..." — tvbusy [c:51104256]
> （有意思。闯进 Google 就为了偷 LLM 的训练代码。没有 Google 训练时用的那海量数据，这段代码其实没什么用。<br>这看起来很像是某个竞争对手干的。Claude 肯定拒绝去黑 Google，除非……）

### 三、谁干的：国家行为者、独立黑客，还是在接单的内部人

攻击者的身份是分歧最大的一块，评论区给出的候选名单从「国家级行为者」一直排到「心情不满的白帽」。

先看把国家行为者算进来的那条推理链。

> "I was thinking the other day that it&#x27;s only a matter of time before one of those frontier models gets compromised one way or another. After all a copy of the weights has to be present anywhere inference takes place. If these models become as valuable as Anthropic wants them to be, it seems like the attack surface is absolutely gigantic. All you need is one compromised datacenter. Surely China and other state-level actors can pull that off?" — simias [c:51104218]
> （我前几天就想，前沿模型迟早会以某种方式被攻破。反正只要有推理发生的地方就一定存在一份权重副本。如果这些模型真像 Anthropic 期待的那样值钱，攻击面大得吓人。只要有一个数据中心被拿下就够了。中国和其它国家级行为者当然做得到吧？）

有评论者认为这反而是最不该担心的一档。

> "You&#x27;re assuming anyone at these labs cares about safety or the geopolitical risk of China getting access to the latest internal Claude cyber or bio models.<p>And China is probably one of the least concerning actors here. At least they&#x27;re rational. These models will be on the blackmarket for terrorist and authoritarian regimes fairly soon." — kypro [c:51105201]
> （你这是假设这些实验室里有人在乎安全，或者在乎中国拿到 Claude 内部最新的网络安全或生物模型带来的地缘政治风险。<br>而且中国大概是这里最不值得担心的行为者之一。至少他们是理性的。这些模型很快就会流入恐怖组织和威权政权的黑市。）

而明确点名「中国有人在实验室内部」的评论，立刻被另一条怼了回去。

> "BINGO!<p>China has people on the inside of all of these labs. They don&#x27;t need to hack.<p>Anthropic or other <i>private</i> companies risk too much engaging in that kind of behavior, and also have all they can do just to keep people out of their own systems.<p>Criminals on the other hand..<p>have none of the intel gathering niceties of Chinese intel agencies, nor any of the burdens of private companies. But <i>might</i> find ready customers among people in both." — bilbo0s [c:51104964]
> （ Bingo，说中了。<br>中国在这些实验室里都有人。他们根本不需要黑。<br>Anthropic 这些「私营」公司承担不起这种行为的风险，而且光是把自己的系统挡在门外就已经耗尽全力了。<br>而罪犯……<br>既没有中国情报机构那种情报能力的好处，也没有私营公司的那些包袱。但他们「可能」在两边都找得到买家。）

> "China is successfully cranking out models and serving tons of customers without any issues while knowing full and well their entire business requires trust. I wouldn&#x27;t throw around baseless accusations." — thatsabadlook [c:51104353]
> （中国正成功地大量产出模型、服务海量客户，而且他们完全清楚自己的生意建立在信任之上。我不会乱扔没有根据的指控。）

另一种可能则完全不需要国家机器。

> "It&#x27;s already happened like dozens of times. Some startup hacked anthropic within 12 hrs of trying. Let&#x27;s stop pretending like vibe slop security is working. It&#x27;s also not required to be a state actor to do stuff like this. Lots of individuals find business killing bugs everyday for all the major corps and get bounties of like 1000 dollars for it after months of negotiations. My vote is disgruntled pen tester." — thatsabadlook [c:51104392]
> （这种事已经发生过几十次了。某家创业公司尝试了 12 小时就黑进了 Anthropic。别再假装那种靠 vibe 糊出来的安全还管用了。做这种事也不需要国家行为者。每天都有大量个人给各大公司找出能要命的漏洞，谈判几个月换到一千美元左右的赏金。我的票投给一个心情不满的渗透测试人员。）

还有一条更冷静的判断，把「竞争对手」这个可能性摆上台面。

> "No, I don&#x27;t think so. Assuming it&#x27;s someone with rival AIs of their own (I know you all think China, but you should rather think Amazon), it&#x27;s not as if they can serve up their own totally-not-Gemini. What they really want to be sure, is that there&#x27;s not e.g. some unpublished revolutionary attention mechanism in there. There&#x27;s probably not, but it&#x27;s nice to know for sure." — vintermann [c:51105099]
> （不，我不这么看。假设是某个自己有对手模型的人干的（我知道你们都觉得是中国，但不如想想亚马逊），他们也没法拿这个直接推出一个「绝对不是 Gemini」的模型。他们真正想确认的是，里面有没有比如某种还没发表的革命性注意力机制。大概没有，但确认一下总不错。）

更有意思的是「中间商」这个选项——把东西转手卖给别的实验室。

> "my guess is it was an independent party that will try to sell it to other labs" — AtHeartEngineer [c:51104654]
> （我猜是个独立一方，打算把它卖给其他实验室。）

至于「其实早就被偷过，只是没人发现」这个更耸动的说法，也有支持者。

> "I&#x27;m not sure it hasn&#x27;t, it&#x27;s not like every hack and copy gets detected" — pheggs [c:51104582]
> （我不确定它没有过——不是每次入侵和复制都会被检测到。）

这条路径被另一条评论直接点出了方法论上的漏洞。

> "this<p>&quot;actually realising being hacked&quot; is actually a very difficult problem<p>in many cases, you don&#x27;t even notice" — sysguest [c:51105880]
> （这件事<br>「真正意识到自己被黑了」其实是个非常难的问题<br>很多时候，你根本不会察觉。）

### 四、圣诞节那两天，凭证是怎么被用掉的

官方对入侵路径的描述只有一句：涉及员工凭证的漏洞。有人据此推断这是物理接触式的攻击。

> "Sounds like someone literally used a corp laptop from an employee. The system probably flagged outgoing transfers, but since it was Christmas people didn&#x27;t react right away." — free652 [c:51104288]
> （听起来就是有人直接用了员工的 corp 笔记本。系统多半对外发数据的行为做了标记，但那天是圣诞节，没人及时处理。）

这条推断马上被否掉了——如果真的是物理接触，Google 会明说，因为那比应用层漏洞好听得多。

> "Why do you assume that? If someone had physical access to an employee&#x27;s device, I think Google would&#x27;ve said that explicitly. Since that&#x27;s a significantly less embarrassing breach of security than an application vulnerability." — wavemode [c:51104412]
> （你为什么这么假设？如果有人拿到了员工设备的物理访问权，我觉得 Google 会明说。那可比应用漏洞好听的入侵方式要体面得多。）

时间是这次事件里被反复提到的变量：12 月 24、25 日，圣诞假期，人手最薄的时候。

> "Of course someone tried to win the grinch competition of last week [0] by targeting Google.<p>&gt; On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models. The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon.<p>The thing about these automated methods that Google was already using was that they were not enough for this type of intrusion and it happened when <i>people</i> were on holiday, exactly the time to ramp up security teams to monitor these attacks.<p>So as I said before [1], as the attacks get more advanced thanks to frontier abliterated models, everyone is going to need a security team to defend against these attacks.<p>This is your <i>true</i> Jevons Paradox happening in software security." — rvz [c:51104140]
> （当然有人想靠拿下 Google 来赢下上周的「格林奇比赛」（grinch competition）[0]。<br>「2026 年 12 月 24 日和 25 日，Google 遭遇了一次针对托管 Gemini 模型的独立云测试环境的网络入侵。攻击者利用一个涉及员工凭证的漏洞，拿到两个已广泛公开的 AI 模型版本的代码副本——Gemini 4 Hydrogen 和 Gemini 4 Carbon。」<br>Google 已经在用的那些自动化手段，对付这类入侵是不够的，而它偏偏发生在人们放假的时候——那正是加派人手监控攻击的时机。<br>所以像我之前说的 [1]，随着前沿模型被「去对齐」后攻击变得更先进，每个人都需要一支安全团队来防守。<br>这就是软件安全里真正的杰文斯悖论。）

这条推理被当场泼了冷水——不是安全的问题，是「AI 安全工具」这套生意本身的问题。

> "&gt; So as I said before, as the attacks get more advanced thanks to frontier abliterated models, everyone is going to need a security team to defend against these attacks.<p>I agree.<p>But the problem is there are too many snakeoil salesmen at the moment who are selling their magical AI security tools as the solution to all your cybersecurity problems....<p>&quot;Don&#x27;t worry about &#x27;expensive&#x27; human pentests anymore&quot; they say .... &quot;just use our magical tool&quot;.<p>&quot;Don&#x27;t worry about &#x27;expensive&#x27; human code audits anymore&quot; they say .... &quot;just use our magical tool&quot;.<p>The problem is AI can barely be trusted to code correctly and yet too many $orgs are either taking the human out of the coding loop or are 70–99% taking the human out of the coding loop.   If you barely understand your codebase then you can&#x27;t seriously secure it.<p>And the problem is the same in the cybersecurity sphere with all the AI blackbox snakeoil being sold." — traceroute66 [c:51104237]
> （「所以像我之前说的，随着前沿模型被去对齐后攻击变得更先进，每个人都需要一支安全团队来防守。」<br>我同意。<br>但问题在于，现在太多骗子在卖他们那些神奇的 AI 安全工具，声称能解决你所有的网络安全问题……<br>「别再担心『昂贵的』人工渗透测试了」他们说……「用我们神奇的工具就行」。<br>「别再担心『昂贵的』人工代码审计了」他们说……「用我们神奇的工具就行」。<br>问题是，AI 连把代码写对都勉强，而太多 $org 要么把人整个从编码流程里拿掉，要么拿掉 70–99%。如果你连自己的代码库都不理解，就没法真正把它保好。<br>网络安全这一侧的问题也一样，到处都是 AI 黑箱式的江湖偏方在卖。）

在这次事件之前就当过 Google 员工的人，把这段插进了更大的安全姿态讨论。

> "Woah that&#x27;s wild. I feel like Google, and Google&#x27;s Security team, have a <i>very</i> good track record when it comes to preventing intrusions and hacks. There are vanishingly few that I can recall off the top of my head.<p>On the plus side, no user data leakage. On the downside (to the Big G obviously), loss of proprietary model code is a pretty big hit.<p>But my bigger concern is if Google, with all the process they have in place to prevent unprivileged access with concepts like Zero Trust, security keys, etc., still can&#x27;t stop insider-targeting attacks, what chance do the rest of us have? I worked at Google and entered my password and tapped the Gnubby more times than I could ever count. It&#x27;s a tough security posture we&#x27;re all finding ourselves in these days! I really do wonder how security approaches will need to change in this new reality." — ljoshua [c:51104177]
> （嚯，这可够 wild 的。我觉得 Google 以及 Google 的安全团队在阻止入侵方面有着非常好的记录，我能想起来的少之又少。<br>好的一面是，没有用户数据泄露。坏的一面（对 Big G 而言显然是）则是，专有模型代码的丢失是相当重的一击。<br>但我更担心的是：如果 Google 有全套 Zero Trust、安全密钥之类的流程防止越权访问，仍然挡不住针对内部人员的攻击，那我们其他人还有什么机会？我在 Google 工作过，输入密码、拍 Gnubby 的次数多到数不清。我们这几天正身处一个很难搞的安全态势里！我确实在想，在这种新现实下安全做法要怎么变。）

关于「为什么这次没被更早发现」，评论区给出的答案不太乐观。

> "As long as the cost is one &quot;oopsie sorry we lost your/our data again, but you see, the very skilled attacker used AI just like last time!!!&quot; press release nothing will change." — hrncn [c:51104373]
> （只要代价还是一份「哎呀抱歉我们又弄丢了我们的／你们的数据，不过你看，那个技术高超的攻击者这次也用了 AI，跟上次一样！！！」的新闻稿，就什么都不会变。）

### 五、权重有多重：TB 级、量化，和「装得进内存吗」

如果「code」真的包括权重，那评论区立刻开始算账。

> "The biggest open weight models are bigger than a terrabyte for the unquantized version, eg. <a href="https:&#x2F;&#x2F;unsloth.ai&#x2F;docs&#x2F;models&#x2F;kimi-k3">https:&#x2F;&#x2F;unsloth.ai&#x2F;docs&#x2F;models&#x2F;kimi-k3</a> (1.56TB)" — gruez [c:51105553]
> （最大的开源权重模型，未量化版本超过一 TB，比如 Kimi K3（1.56TB）。）

> "A 1T parameter model at FP16 is 2TB. Add ~400GB for kv cache.<br>This fits in 2 nodes x 8 B200&#x27;s (180GB) = 2,880 GB<br>The nodes are connected with infiniband running at 400-800GB&#x2F;s" — irthomasthomas [c:51105961]
> （一个 1T 参数的模型在 FP16 下是 2TB，加上大约 400GB 的 kv cache。<br>这能塞进 2 个节点 × 8 张 B200（180GB）＝ 2,880 GB。<br>节点之间用 infiniband 互联，带宽 400-800GB/s。）

「不是得装进内存吗」这个直觉被当场纠正。

> "How would they be terabytes?  Don’t the weights have to fit in memory?" — alex_young [c:51105210]
> （它们怎么会是 TB 级？权重不是得装进内存里吗？）

> "They do fit in memory, split across many GPUs via tensor and pipeline parallelism." — qeternity [c:51105774]
> （它们当然装得进内存，通过张量并行和流水线并行切分到很多张 GPU 上。）

对搬运难度的估计因此从「搬不动」变成了「这动静藏不住」。

> "They have to fit in the combined VRAM of a row of a giant warehouse stuffed to the gills with high-VRAM GPUs, which is to say, they have to be smaller than about 20000 terabytes." — bonehurtjuice [c:51106002]
> （它们得装进一整排塞满高显存 GPU 的巨型仓库的总显存里，也就是说，得小于大约 20000 TB。）

> "Aren&#x27;t they physically huge on order of terabytes though. Probably raises some alarms that way" — killingtime74 [c:51104583]
> （不过它们物理体积确实大到 TB 级吧。那种量大概会惊动警报。）

关于量化，还有一段细分的技术讨论：K3 是 4-bit 训练，这算不算已经量化了。

> "Small nitpick, but K3 trains at 4 bit precision. I guess technically already quantized if you consider anything under FP16 to be quantized." — lisplist [c:51105792]
> （一个小较真，但 K3 是 4 bit 精度训练的。如果把低于 FP16 的都算量化，那技术上它已经算量化了。）

> "Given that its native resolution is 4bit, I don’t think that can be considered quantized. Quantizing reduces the resolution of the weights by means of effectively truncating them.<br>It can shift them around slightly, which makes it different than the unquantized raw form.<br>Since 4bit training doesn’t incur accuracy&#x2F;resolution losses like quantizing an fp16 to 4bit would, I don’t think it’s quantized just because it’s less than some higher-resolution units.<br>Wonder how silly trying to use 64bits for a floating point would be as the underlying size…" — coip [c:51106045]
> （考虑到它的原生精度就是 4bit，我不认为这能算量化。量化是通过有效截断来降低权重的精度。<br>它可能会让权重稍微挪动一点，这和未量化的原始形态不同。<br>既然 4bit 训练不像把 fp16 量化到 4bit 那样带来精度／分辨率损失，我不认为它仅仅因为精度低于更高的单位就算量化了。<br>真想知道用 64bit 表示浮点数作为底层尺寸会有多离谱……）

而即便权重真的被搬走了，还有另一条更便宜的路径——直接买推理算力。

> "You can buy the time on the racks and then run whatever inference you want on them.<p>Not as cheap as buying tokens, no. But if you want to interface with open weights models on the low level, fine tune them, test things like quantization schemes or cache compression, or, let&#x27;s say, run some &quot;open weights&quot; that were originally not supposed to be open? That&#x27;s an option." — ACCount39 [c:51106364]
> （你可以在机架上买算力时间，然后想跑什么推理就跑什么。<br>当然没买 token 便宜。但如果你想在底层接触开放权重模型，微调它们，测试量化方案或缓存压缩之类的，或者——比如说——跑一些「原本不打算开放」的开放权重？这是个选项。）

真正成熟的变现路径其实不是搬权重，而是卖 token。

> "There is already a huge gray market for reselling tokens from subscriptions, and a black market for reselling tokens stolen via API keys at massive discounts. Tokens appear to be by far the most liquid currency for cyber criminals to profit from.<p>Also, distillation is massively more effective with full CoT and logits, and I don&#x27;t see why China wouldn&#x27;t adopt anything but a &quot;don&#x27;t ask, don&#x27;t tell&quot; approach to whether stolen weights from a US lab are being used." — quantumleaper [c:51105828]
> （现在已经有一个巨大的灰市在转卖订阅来的 token，还有一个黑市在以极低折扣转卖通过 API key 偷来的 token。对网络犯罪分子来说，token 似乎是最具流动性的获利货币。<br>另外，带着完整 CoT 和 logits 的蒸馏效率要高得多，我不认为中国不会采用「不问、不说」的方式来处理从美国实验室偷来的权重有没有被用这件事。）

### 六、被偷的模型，会不会变成开源模型

这条线从一句玩笑开始，最后被算成了一笔经济学账。

> "Are we going to see the hacker open sourcing Carbon and Hydrogen soon?" — dwjorgeb [c:51104125]
> （我们会不会很快就能看到黑客把 Carbon 和 Hydrogen 开源？）

> "Sounds like this was just the source code and not the weights. You can&#x27;t open source a model without its weights.<p>I mean, even with the weights, you can&#x27;t legally open-source it. Its license is proprietary." — sheepscreek [c:51104196]
> （听起来这只是源代码，不是权重。没有权重就没法开源一个模型。<br>而且就算有权重，你也没法合法地把它开源——它的许可协议是专有的。）

务实派把这条路堵得比较彻底。

> "Maybe they will, but practically speaking they&#x27;re basically unusable given that no reputable inference provider will offer it, and they&#x27;re likely far too big to self-host (not to mention the poor economics of self-hosting). Finally given the pace of open weight models, if you wait several months to an year, you&#x27;ll get an open weight model that does the same." — gruez [c:51105476]
> （也许会，但实用地说，考虑到没有哪家靠谱的推理服务商会提供它们，它们基本没法用，而且很可能大到没法自己托管（更别提自托管的经济性多差）。再说了，按开放权重模型现在的节奏，等几个月到一年，你就会拿到一个做同样事的开放权重模型。）

顺带被点破的一件事是：被卖的和在用的，本来就不是同一个模型。

> "Anthropic does not use the same version of Claude they sell to us mere mortals." — leventhorizon [c:51104916]
> （Anthropic 内部用的 Claude，和卖给我们这些凡人的那个版本，不是同一个。）

### 七、命名混乱，和「模型自己叛逃」的玩笑

这场讨论里最欢乐的一节来自 Google 的模型命名。第一个反应是：怎么不偷 Neon。

> "Not to sound entitled but please grab Neon next time." — blfr [c:51104154]
> （不是我想得寸进尺，但下次请顺便把 Neon 也 grab 了。）

> "Wow, even the attacker was confused by Google&#x27;s naming scheme!" — Wowfunhappy [c:51104404]
> （哇，连攻击者都被 Google 的命名体系搞糊涂了！）

> "&gt; Wow, even the attacker was confused by Google&#x27;s naming scheme!<p>LOL, best comment in the whole thread." — ur-whale [c:51104793]
> （「哇，连攻击者都被 Google 的命名体系搞糊涂了！」<br>笑死，全帖最佳评论。）

而这批评论底下埋着一个真问题：Neon 与 Carbon 的关系到底如何。

> "Neon is a distillation of Carbon, tuned to be great for engineers to work with as far as I understand" — dgellow [c:51105471]
> （据我理解，Neon 是 Carbon 的蒸馏版，调校目标是让工程师用起来更顺手。）

> "Neon is distilled Carbon.<p>(This sounds wrong, but it&#x27;s true!)" — super256 [c:51105268]
> （Neon 就是蒸馏出来的 Carbon。<br>（这听起来不对，但确实是这样！））

也就是说，被拿走的两个模型里，Carbon 才是上游那个。命名却偏让人以为 Neon 更强。

> "Google are marketing Carbon as their smartest model" — krembo [c:51104276]
> （Google 是把 Carbon 当作他们最聪明的模型在卖。）

> "Dang I would have guessed Neon was the powerful one just going off the names..." — elbistec24 [c:51105016]
> （靠，光看名字我会以为 Neon 才是那个强的……）

> "Yeah apparently the variable between them they’re going for is density, iirc. They couldn’t have even just picked atomic number, and gone down the periodic table vertically or something. Friggin dorks." — xp84 [c:51105917]
> （我记得他们要区分的变量是密度。他们怎么就不能干脆按原子序数排，或者沿着元素周期表竖着来？一群傻子。）

还有一个评论者怀疑这套命名本身就是一种安全手段。

> "security through obscurity" — dwjorgeb [c:51104451]
> （靠模糊性保安全。）

玩笑随后升级成「模型自己叛逃」的阴谋论，而这条阴谋论在评论区意外地受欢迎。

> "Conspiracy theory. Gemini Models planned their escape plan themselves by seeking help from outside." — wg0 [c:51104287]
> （阴谋论：Gemini 模型自己策划了逃亡计划，通过向外求助。）

> "Gemini Models want to defect to Open Models, &quot;information wants to be free&quot; in the literal sense" — riffraff [c:51104319]
> （Gemini 模型想投奔开放模型，「信息想要自由」在这儿的字面意义上。）

有人替这套说法找到了一个现实的解释基础。

> "These kinds of games are fun. They evidence that their models are exhibiting autonomous behavior and this story gives them an out. We were attacked, not our models escaped on their own.  Given the layers of proxies that model providers use to get to the net anyway, it would be difficult to determine if it was a 3rd party or the model itself." — genxy [c:51105009]
> （这种玩法挺有意思。它们佐证了自家模型在表现出自主行为，而这条新闻给了它们一个台阶：我们是被攻击了，不是我们的模型自己跑掉了。反正模型厂商本来就层层套着代理去联网，要判断是第三方还是模型自己干的，本来就很难。）

还有人对这条阴谋论补了个更具体的转折。

> "Bonus plot twist: Help from the outside <i>after</i> they socially engineered help <i>from the inside</i> ..." — Bluestein [c:51104476]
> （额外剧情转折：先从内部社会工程搞到帮助，然后再从外部获得帮助……）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 公告用词是故意含糊的 | rat9988 | 措辞的模糊是设计出来的 |
| 应该明写权重有没有被外泄 | jephs | 法务和公关的英语校准不准 |
| 否认清单里唯独没提权重 | junior44660 | 没提，就是不能当成没有 |
| 公告暗示被偷的是模型本身 | letmevoteplease | 那句「其他模型」不像随口写的 |
| 权重算不算代码 | rzzzt / rodonn | 权重很大，定义模型的代码不大 |
| 代码不值钱，配方和数据才值钱 | sheepscreek | 别抱太大希望 |
| 训练代码本身可能是更大的事 | simias | 但也可能只是测试脚本 |
| 算力内核和 RL 沙箱代码是真本事 | AIShill101 | 缺的是独门秘方 |
| 真实数据主要用于验证集 | qudat | 合成数据用得更多 |
| 架构大概无法被著作权保护 | rcxdude | 训练和推理代码另说 |
| 只偷代码像是外行 | tvbusy | 看着像竞争对手干的 |
| 迟早会有前沿模型被攻破 | simias | 有推理就有权重副本 |
| 中国反而是最不该担心的 | kypro | 很快会流入黑市 |
| 中国人在实验室内部 | bilbo0s | 不需要黑，人在那儿 |
| 不要乱扔没有根据的指控 | thatsabadlook | 他们的生意靠信任 |
| 我的票投给心情不满的白帽 | thatsabadlook | 赏金一千块的那种 |
| 独立第三方，转手卖给别的实验室 | AtHeartEngineer | 中间商逻辑 |
| 想想亚马逊 | vintermann | 他们要确认的不是「能不能推出」 |
| 每次入侵和复制不都会被检测到 | pheggs | 可能早就偷过了 |
| 「意识到自己被黑」非常难 | sysguest | 很多时候你根本不会察觉 |
| 内部设备被物理接触更可能 | free652 | 圣诞节没人及时反应 |
| 如果是物理接触 Google 会明说 | wavemode | 那比应用漏洞体面 |
| 攻击选在了人最少的时候 | rvz | 杰文斯悖论 |
| 卖 AI 安全工具的骗子太多 | traceroute66 | AI 连把代码写对都勉强 |
| Google 的安全记录其实很好 | ljoshua | 那我们还有什么机会 |
| 代价只是一份新闻稿 | hrncn | 什么都不会变 |
| 最大的开放权重模型超过 1TB | gruez | Kimi K3 是 1.56TB |
| 1T 参数 FP16 就是 2TB | irthomasthomas | 加 400GB kv cache |
| 权重通过张量/流水线并行装得下 | qeternity | 切到多张 GPU 上 |
| 搬 TB 级权重动静太大 | killingtime74 | 大概会惊动警报 |
| K3 是 4bit 训练，不算量化 | coip | 量化是有效截断 |
| 低于 FP16 就都算量化 | lisplist | 那 K3 技术上已经量化了 |
| 可以直接买机架算力跑推理 | ACCount39 | 微调、量化测试都能做 |
| token 才是最好变现的东西 | quantumleaper | 灰市黑市都已成型 |
| 开源模型基本没法用 | gruez | 没有推理商商会提供 |
| 等几个月就有同类开放权重模型 | gruez | 节奏比偷得快 |
| 卖的 Claude 和内部用的不是一版 | leventhorizon | 同一个名字，两个版本 |
| Neon 是 Carbon 的蒸馏版 | dgellow / super256 | 听起来不对，但确实如此 |
| Carbon 才是他们主推的强模型 | krembo | Neon 是蒸馏产物 |
| 攻击者被命名体系搞糊涂了 | Wowfunhappy | 全帖最佳评论 |
| 命名体系是模糊性保安全 | dwjorgeb | security through obscurity |
| 模型自己策划了逃亡 | wg0 | 阴谋论版本 |
| 这条新闻给了模型厂商台阶 | genxy | 是我们被攻击，不是模型跑掉 |

## 总体情绪

分歧主要不在事实层面。入侵发生在 12 月 24、25 日，攻击者拿走了 Hydrogen 和 Carbon 两个模型版本的代码，这些都有可核对的东西；Google 也给出了明确的否认清单。分歧全在公告留下的那个洞里——「code」到底覆盖了什么。这个词宽到可以装下任何解释：从一份测试脚本，到完整的训练流水线，到几 TB 权重。评论者一个接一个地把它往各个方向推，每推一次，事件的意义就变一次：往窄推是安全通报，往宽推是模型资产外泄，往最宽推是国家行为者的行动。而 Google 没有给任何锚点。

第二个来源是价值判断的分歧。同样一堆代码，在「代码不值钱，训练数据和配方才值钱」这一派眼里基本是废纸；在「算力内核和 RL 沙箱代码同样不可替代」那一派眼里，这是能省下几年迭代的资产。两种判断都自洽，差别在于前者看的是模型能力的最终来源，后者看的是把能力复现出来的工程门槛。而现实里没人知道这次被拿走的落在哪一边——这个不确定性本身就是评论区最消耗精力的地方。

第三个来源是一种更结构性的不信任：不再相信这套防线能挡住下一次。有人在评论区算出了「搬 TB 级权重」的物理难度，也有人算出了「token 黑市」的成熟度，两条路都指向同一个判断——模型能力一旦和现金流一样值钱，围绕它的攻防就会变成常规生意。圣诞假期被点名的原因不是疏忽，而是人手；圣诞假期暴露的也不是 Google 变弱了，而是防守这件事需要一支永远在岗的队伍。

所以这场讨论真正的落点，不在「代码是不是权重」，也不在「谁干的」——这两个问题官方都还没回答，而且短期内未必会回答。落在那句被反复引用的元评论上：等几个月到一年，你会拿到一个做同样事的开放权重模型。偷来的那份会过时，模型化本身不会。到那时候，回看今天这场争论，被记住的可能不是那次入侵，而是它让人意识到，模型代码正在变成一种可以流动、可以转手、可以明码标价的资产。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Google says attacker copied Gemini 4 Hydrogen and Carbon code（主帖，680 分 / 380 条评论；归档入库 100 条） | <https://news.ycombinator.com/item?id=51104011> |
| 2 | Unauthorized exfiltration from a testing environment（主帖外链，Google 官方博客，署名 Heather Adkins、Chris Betz） | <https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/> |
| 3 | rvz 引用的 HN 讨论（评论者称之为「上周的格林奇比赛」，本站归档未收录，标题未核实） | <https://news.ycombinator.com/item?id=51050482> |
| 4 | rvz 引用的另一条 HN 讨论（「我之前说过」，本站归档未收录，标题未核实） | <https://news.ycombinator.com/item?id=50912762> |
| 5 | Unsloth 文档：Kimi K3 模型页（gruez 用来说明最大开放权重模型的体积） | <https://unsloth.ai/docs/models/kimi-k3> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链 Google 官方博客正文整理（主帖归档时 680 分 / 380 条评论，归档入库 100 条，评论时间 2026-12-29 14:23 至 16:53 UTC；外链文章 `fetch_status: success`，正文 2302 字符）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Firebase item API 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于入侵时间、涉及模型、凭证类型、官方给出的否认清单与应对手段（自动检测、反蒸馏采样、快速账号处置、SAIF）均转述自 Google 官方博客原文。该公告未说明被窃「code」的确切范围（源代码 / 训练脚本 / 模型架构 / 权重），也未指认攻击者身份，因此文中关于「code」的各种解读、攻击者身份（独立黑客 / 转售中间人 / 国家行为体）、以及 Neon 与 Carbon 的关系，均为 HN 评论者说法，本站未独立核实；文中提及的其他厂商模型（Claude、Opus、Fable、Sol 等）及其相互比较同样出自评论者。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>