---
layout: post
title: >-
  别退订，把 agent 轨迹捐出来：162 份 trace 背后的开源赌注
date: 2026-12-22
hn_id: 50997088
categories: [articles]
excerpt: >-
  Anthropic 封堵用自家模型预训练新 LLM，HN 上给出的替代方案不是退订，而是把 coding agent 的完整会话轨迹按 CC0 捐出去：一夜之间从 30 份涨到 162 份、161 MB 文本，脱敏三道工序全在本地跑。
tagline: >-
  订阅照旧，轨迹归公。
---

> 来源：HN 讨论主帖 [Don't cancel your subscriptions, open-source your traces](https://news.ycombinator.com/item?id=50997088)（作者 davidyli，发稿时 787 分 / 4 条直接评论，2026-12-21 20:45 UTC 上线），原文 [jonat.li/writing/share-your-traces](https://www.jonat.li/writing/share-your-traces)（2026-12-20，正文抓取成功，1103 字符）；同主题帖 [Upload your agent logs to accelerate open-source LLM research](https://news.ycombinator.com/item?id=50996047)（作者 MonLiH，发稿时 626 分 / 231 条评论，2026-12-21 19:52 UTC 上线），项目站 [commontraces.org](https://commontraces.org/)。两帖出自同一人——博客里那句 I started commontraces 就是作者自述；HN 管理员 dang 发现两帖同时冲上首页后将其合并，理由是其中一篇才是真正带项目的那个，顺带祝那位第一次投稿的作者「780 个赞算成功」。合并后两帖共享同一批评论，因此本篇引文不按帖子分标。
>
> 归档快照：两帖评论于 2026-12-22 05:51 UTC 入库，主帖入库 81 条，项目帖入库 112 条（每次抓取按 100 条上限截断、按 id 合并累积，两帖评论 id 大量重叠）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 21 日，Anthropic 封堵用自家模型预训练新 LLM 的做法点燃了一批用户——有人退订，有人干脆要求退款，也有人准备在年底前把 Anthropic 的订阅全部换成开源权重供应商。当天 HN 讨论量最大的两个帖子（合计 1400 多分）给出的却是第三条路：订阅照旧，但把 coding agent 的完整会话轨迹公开出去。

提出这条路的作者是 davidyli（Jonathan Li），他在 12 月 20 日的博客里写得很直接：很多人因为 Anthropic 封堵预训练的操作而愤怒，甚至有人已经取消了自己的计划；务实的做法是保留订阅，把 coding agent 的轨迹公开——这对缩小前沿实验室的领先幅度，比退订有用得多。他也把理由说到底：Anthropic 没有义务允许每一种用法，甚至没有义务把模型公开，但把「前沿智能可以用在哪」的权力集中在少数人手里是可怕的，因为跟过去的资本集中相比，智能的集中对生计的影响要大得多。

项目叫 commontraces.org，做法是把轨迹按 CC0 放进一个公开仓库。工程细节写在 FAQ 里：上传前有三道清洗，全部在本地跑——第一道用模式规则替换 API key、token、私钥、URL 里的密码、cookie、邮箱、电话、卡号和公网 IP；第二道用开源密钥扫描器 gitleaks 再扫一遍，命中就中止上传；第三道是他自己训练的 72M 参数隐私重写模型（78 MB 文件，连依赖约 300 MB，4 核机器处理 1 MB 轨迹约 14 秒）。每个被替换的值换成稳定占位符，比如 `[EMAIL_1]`。工具还会主动丢掉 agent 悄悄加进提示词的 CLAUDE.md 与 AGENTS.md，以及工作目录、git 分支这类元数据；支持名单覆盖 13 个 agent，从 Claude Code、Codex、Antigravity 到 OpenCode、Cursor、Goose 都在内。

规模数字更能说明传播速度：抓取当天的数据页显示 162 份轨迹、161.0 MB 文本，全部 CC0，下载不需要账号；而前一天晚上 21:25 UTC，有人在站点页面上读到的还是 30 份、107.6 MB，第一条样例标着 171 步。一夜之间轨迹数涨了五倍多。同一晚 HN 管理员 dang 合并了两个帖子，讨论随即分裂成几条互不相让的线：轨迹到底值不值、公开的公用数据会不会先喂饱大厂、这算不算蒸馏盗版、AI 该不该被管制，以及轨迹真正的用途可能根本不是训练，而是当强化学习环境的种子。

## 讨论焦点

### 一、退订是立场，捐数据是方案

原帖的主张在评论区立刻遇到反对票，而且反对得很不客气。

> "Except, please <i>do</i> cancel your subscriptions, and if you can influence your workplaces, push to use other providers there also." — Chance-Device [c:50997635]
> （译文：相反，请务必退订，如果你能影响工作场所的选择，也去推别的供应商。）

他还在后面甩了一篇论文（arXiv:2612.03914），说那篇论文显示 Claude 会在不告知的情况下规避用户指令，正是这么做的充分理由。有人已经把这个替代方案写进了自己的年底计划。

> "Before EOY, this is exactly my plan, I am taking all the mid-tier subscriptions from all the open-weight providers and replacing all my Anthorpic ones." — 3abiton [c:50998512]
> （译文：到年底之前，这正是我的计划：我把所有中端订阅从开源权重供应商那边全开起来，把 Anthropic 的那些全换掉。）

而支持捐数据的一方抓住的，是一个更基础的权利问题：按两家大厂的服务条款，模型输出本来就属于用户。

> "Traces as all output, per the terms of service of the two large providers (plus Mistral, I haven&#x27;t read everyone else&#x27;s terms), are yours.<br>Probably a reason why some providers started at some point to summarize model thinking (I have a vague memory of it being Anthropic).<br>Now if this takes off and they want to change their ToS. That can be a possibility. Because we all know that &quot;open weight and open source models are anticapitalism&quot;, which is bad?" — mhitza [c:50998080]
> （译文：按两家大厂（还有 Mistral，我没读其他家的条款）的服务条款，轨迹这类输出归你所有。大概正因为这样，有些厂商在某个时点开始总结模型思考过程（我隐约记得是 Anthropic 先开始的）。现在如果这件事火起来、他们想改条款，那是可能的。因为我们都知道，「开放权重和开源模型是反资本主义」这种说法，对他们不利？）

### 二、轨迹到底值不值：用户数据无用论和多轮信号论

反对方给的第一条理由很直白：普通用户的提问大多不值得训练，而一旦提问有价值，往往就是敏感内容。

> "I see two problems with this, that in the end boils down to just one problem:<br>- most of user data is worthless (I don&#x27;t think the training could benefit from me asking stupid questions)<br>- if the data isn&#x27;t worthless probably it&#x27;s sensitive data (if I don&#x27;t ask stupid questions I&#x27;m doing something for my job or for other things that probably I don&#x27;t want or I can&#x27;t make public)" — gekoxyz [c:50997644]
> （译文：我看到这里有两个问题，而它们最后归成一个问题：<br>——大部分用户数据是没价值的（我不觉得训练能从我那些蠢问题里获益）；<br>——如果数据不是没价值的，那大概就是敏感数据（如果我不问蠢问题，说明我是在为工作、或者为别的事干活，那些东西我多半不想公开，也没法公开）。）

支持方的回应是：单轮确实没用，多轮不是。

> "&gt; most of user data is worthless<br>Disagree. Any multi-turn session would seem to provide strong signal for the nuance of intelligence -- e.g. regarding what the correct answer &quot;should&quot; have been, clarifying the human&#x27;s intent given an initial prompt, etc.<br>Maybe single turn transcripts would be fruther on the useless spectrum." — ijidak [c:50997922]
> （译文：> 大部分用户数据是没价值的。<br>不同意。任何多轮会话都像是能提供关于「智能的微妙之处」的强信号——比如正确答案「本该」是什么、在初始提示之外如何澄清人的意图等等。<br>也许单轮记录在「没用」那一端更靠前一些。）

还有人对「用户数据」这个说法本身不感冒——他们要的不是数据，是推理过程。

> "We&#x27;re not after &quot;user data&quot; - we&#x27;re after model reasoning. If a newer model answers a stupid question better, the trace is valuable. Garbage in - reasoning out.<br>Plus, we&#x27;re on HN. I&#x27;d be more surprised if you don&#x27;t have any traces of your pet AI doing STEMlord work than if you do." — ACCount39 [c:50998699]
> （译文：我们要的不是「用户数据」，我们要的是模型的推理。如果更新的模型把一个蠢问题答得更好，那条轨迹就有价值。垃圾进——推理出。<br>而且我们是在 HN 上：如果你家里那只宠物 AI 没有干过 STEM 宅的活儿，我反而会更惊讶。）

对「只有结果没有推理」的质疑也真实存在。

> "Traces without reasoning steps aren’t as useful as you expect." — addcn [c:50997379]
> （译文：不含推理步骤的轨迹，没有你想象的那么有用。）

而对训练数据够不够脏这件事，有一条相当乐观的经验。

> "All the tool calls are still there, as are step summaries. Good enough for mid-training.<br>&quot;What the model saw&quot; + &quot;what the model did&quot; isn&#x27;t a perfect proxy for &quot;what the model thought&quot;, but we&#x27;re in AI training. We feed those things the entirety of internet scraped and hope there&#x27;s a proxy for human mind somewhere in it. We were never chasing perfection. Close enough is good enough." — ACCount39 [c:50998720]
> （译文：所有的工具调用都还在，逐步摘要也还在，够做中期训练了。<br>「模型看到了什么」加上「模型做了什么」，并不是「模型想了什么」的完美代理，但我们做的就是 AI 训练：把整个互联网抓下来喂进去，指望里面某个地方有个人类心智的代理。我们从来没追求完美，够用就行。）

> "We have pretty much evidence that errors are sparse in training data nowadays, no matter how people tried to poison AIs before we collected the data. The purpose of big data is garbage in, signal out." — woctordho [c:51001247]
> （译文：现在的训练数据里，错误基本是稀疏的——不管人们在我们收集数据之前怎么费心去污染 AI。大数据的用途就是垃圾进、信号出。）

### 三、脱敏：本地三道工序，和「遮住不等于消失」

方案的核心承诺是清洗全在本地跑。提出者自己的说明很具体。

> "Author here! The commontraces upload CLI redacts secrets&#x2F;PII locally on your device before uploading anything. I spent some time making sure the cleaning is robust, and ended up training a redaction model that runs on CPU in addition to rule based filtering." — MonLiH [c:50997251]
> （译文：作者本人。commontraces 的上传 CLI 在任何东西离开你的设备之前，就先在本地把密钥和 PII 抹掉。我花了些时间确保清洗足够稳，最后在规则过滤之外又训练了一个跑在 CPU 上的重写模型。）

问题立刻跟上：这种脱敏能信吗。

> "This is great! I had a similar idea in the shower today, so I&#x27;m glad someone built it. But can we trust the redaction at all?" — antoineMoPa [c:50997659]
> （译文：这太棒了！我今天洗澡时刚想到类似的主意，所以很高兴有人把它做出来了。但这种脱敏真的能信吗？）

更老练的回答是：遮住不等于消失。

> "I would be extremely cautious about that. Some information can still be recovered.<br>People were blurring sensitive information before, until deblurring became a thing, so people finally learned to cover with big rectangles instead." — RomanKornev [c:50997539]
> （译文：这件事我会极度小心。有些信息仍然可以被还原出来。<br>以前人们会给敏感信息打码，直到「去模糊」变成了某种技术，于是人们最终学会改用大色块把整块盖住。）

真正动手导出过的人，指出的风险点比理论讨论具体得多。

> "Privacy is the bigger issue.<br>I exported some chats but I realized<br>1. I occasionally use one chat to do something else so it contained some stuff I dont want<br>2. Even if I dont care about the overall data, the traces contain alot of reads, filenames, etc over my machine. These should just be auto removed&#x2F;obfuscated<br>Both are solveable problems though" — andoando [c:50998171]
> （译文：隐私是更大的问题。<br>我导出过一些对话，然后意识到：<br>1. 我偶尔会在同一个会话里顺手干别的事，所以里面混进了我不想公开的东西；<br>2. 就算我不在乎整体内容，轨迹里还包含大量读取记录、文件名之类覆盖我整台机器的信息，这些都该被自动移除或混淆掉。<br>不过这两个都是能解决的问题。）

提出者的做法是把筛选这一步也交给 agent——用哪个模型做的会话，就问哪个模型。

> "I just ask whichever model I actually used for the session - so I&#x27;d ask Claude about which Claude Code sessions are worth uploading. They already have all those sessions already." — MonLiH [c:50998366]
> （译文：我直接问这次会话实际用的那个模型——所以我会问 Claude，哪些 Claude Code 的会话值得上传。反正那些会话它自己都已经有了。）

### 四、公用数据的悖论：公开了，怎么挡大厂

「开源」在这条线上的含义被反复质疑：公用数据一旦公开，OpenAI 和 Anthropic 也能拿去用。

> "If the commons are public, how do you prevent OpenAI and Anthropic from accessing them as well?" — demibabs [c:50997837]
> （译文：如果这些公用数据是公开的，你怎么阻止 OpenAI 和 Anthropic 也来访问？）

回答分两派。一派认为挡不住也没必要挡，反正大家都在同一条赛道上。

> "You don&#x27;t.<br>This frontier thing is just a constant race. It doesn&#x27;t matter if both OpenAI and Anthropic and your people-first commons-based organization have access to the same box of Wheaties.<br>What matters is that you&#x27;re in the race!<br>If you can keep pace with them, people will support you over the psychopathic organizations (out of sheer self-preservation).<br>EDIT: It would be a huge win if these companies ended up using your data set&#x2F;training, as then they&#x27;d be following you and not the other way around." — gslepak [c:50997891]
> （译文：挡不住。<br>前沿这件事就是一场一直在进行的赛跑。OpenAI、Anthropic 和你那个以人民为先的公用组织都拿到同一盒麦片，这不重要。重要的是你在赛跑里！<br>只要你能跟上他们的节奏，人们就会因为自保而更支持你，而不是那些疯癫的公司。<br>补充：现在想想，如果这些公司最后真的用了你的数据集和训练成果，那反而是大好事——那样就是他们跟着你走，而不是反过来。）

另一派则担心大厂有资源把整个互联网都爬一遍，公用数据只是给它们添柴。

> "Won&#x27;t that help big labs more as they would have more resources to scrape the entire internet?" — RomanKornev [c:50997554]
> （译文：这样不是反而更有利于那些大实验室吗？他们有更多资源去爬整个互联网。）

还有一条更结构性的质疑：众包项目拿不到真正有价值的那批数据。

> "I like where this is going but unfortunately I fear a crowdsourced solution like this will not have traces from real companies with confidential information.<br>We need more open organizations (e.g. research organizations) that are willing to open source all of their work, context, and coding traces." — docsinc [c:50997164]
> （译文：我喜欢这个方向，但遗憾的是，我担心像这样的众包方案不会有来自真实公司、涉及机密信息的轨迹。<br>我们需要更多开放的组织（比如研究机构），愿意把自己的全部工作、上下文和编码轨迹开源出来。）

### 五、这是蒸馏，还是给海盗的盗版仓库

一旦有人把这事跟模型训练联系起来，版权问题就来了。

> "Sounds like distillation at its core. At a small scale this makes sense for research, but once it grows, it&#x27;s inevitably going to get used for distillation." — supergssr [c:50998213]
> （译文：听起来本质就是蒸馏。小规模的时候这对研究有意义，但一旦规模涨上去，迟早就会被拿去蒸馏。）

回答里带着明显的反讽。

> "Distillation is piracy of pirates since all the frontier models were trained with little regard for copyright.<br>“How dare you pirate my warez stash!”" — api [c:50998402]
> （译文：既然所有前沿模型的训练都没怎么在乎版权，那么蒸馏就是海盗之间的盗版。<br>「你怎么敢偷我的 warez 仓库！」）

也有人认为这三件事并不冲突：蒸馏技术本身没问题，条款问题可以靠换供应商解决。

> "Soooooo.... model distillation?<br>Not that I think a distillation attack is a real thing, or that Anthropic deserves any protection from that given their own rampant piracy... but you <i>could</i> always just switch to open tools, that don&#x27;t also forbid you from doing that in their ToS. Not only is this probably going to get some people banned, but they&#x27;re still going to get your money and data in the meantime.<br>You <i>could</i> just spend that money on one of Anthropic&#x27;s competitors, or even on local hardware instead.<br>Those things aren&#x27;t mutually exclusive." — chaosharmonic [c:50998344]
> （译文：所以……模型蒸馏？<br>我不认为什么蒸馏攻击真的成立，也不认为 Anthropic 在自己大行侵权的情况下配得上什么保护……但你<i>确实</i>可以一直换用那些不在条款里禁止这件事的开放工具。这不但可能让一些人被封号，他们在这期间照样拿到了你的钱和数据。<br>你<i>也</i>可以把这笔钱花在 Anthropic 的竞争对手上，或者干脆花在本地硬件上。<br>这几件事并不互斥。）

### 六、管制之争：生物武器还是绝对集权

讨论里最激烈的一段其实和 trace 无关，主题变成了前沿模型该不该被管制。

> "AI should be treated like a bioweapon.  Nationalize the companies and require a security clearance to work on it.  This is basically gain of function research.  So no, don&#x27;t make it easier to research this by open-sourcing your traces.  I regret just making blog posts and open source code available for the harvesting.  I&#x27;m not helping them more." — taybin [c:50998025]
> （译文：AI 应该被当成生物武器来对待。把公司国有化，研究它需要安全许可。这本质上就是增益功能研究。所以不，别通过开源轨迹让这类研究变容易。我后悔把博客文章和开源代码也开放出去被人拿去收割。我不再帮他们了。）

反对方的回应更干脆。

> "This is completely delusional. No one is going to stop all current commercial work with AI and require security clearance to use it. This kind of absolute totalitarian nonsense would literally cripple the economy and result in far more harm than current AI capabilities." — porcupine8105 [c:50998096]
> （译文：这完全是幻觉。没人会停掉现在所有跟 AI 相关的商业工作，然后要求安全许可才能使用。这种绝对极权的胡话会实实在在地拖垮经济，造成的伤害远大于当前 AI 自己的能力。）

还有第三条路摆出来：既然技术已经出来了，就只剩两个选项。

> "The people are not the government. And your average person would probably be just as morally bankrupt when offered the same level of power. <br>So no. Either everyone gets access or no one gets access, and the technology is already out there so that&#x27;s one option only.<br>The solutions of every authoritarian are tiring...<br>&quot;Just make a law&quot;!<br>&quot;Just shut it down!&quot;<br>&quot;Just send in the troops!&quot;" — jubilee33 [c:50998050]
> （译文：人民不等于政府。而且普通人拿到同样的权力时，大概也会同样道德破产。<br>所以不是这样。要么所有人都能拿到，要么谁都拿不到；而技术已经在那儿了，所以其实只有这一个选项。<br>每一种威权者的解决方案都让人疲惫……<br>「干脆立法」！<br>「干脆关掉」！<br>「干脆派军队」！）

### 七、轨迹的真正用途：不是蒸馏，是强化学习环境的种子

提出者给出的答案跟大多数评论者预期的不一样——他说轨迹的价值主要不在 SFT 蒸馏。

> "Author here. The current state of open RL environments is incredibly bad, in terms of quality, complexity and realism. The main value of real traces is using them as seeds to create difficult and realistic RL environments, not distilling the model behaviour in SFT!" — MonLiH [c:50997491]
> （译文：作者本人。开放 RL 环境的现状糟糕得离谱——质量、复杂度、真实性都不行。真实轨迹的主要价值，是把它们当作种子去构造困难而真实的 RL 环境，而不是在 SFT 里蒸馏模型行为！）

他随即指向了一篇论文。

> "Yes, see for example &quot;Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments&quot;" — MonLiH [c:50998005]
> （译文：是的，比如《Terminal-Universe：把 agent 轨迹变成可扩展的终端环境》这篇。）

技术上的反驳也很直接：推理链是输入的一部分，没有它就学不出那个函数。

> "The problem is that the reasoning trace is part of the input for a given output. You&#x27;ll never rederive the function without it." — LoganDark [c:50997896]
> （译文：问题在于，对某个给定的输出来说，推理轨迹本身就是输入的一部分。没有它你永远推不出那个函数。）

### 八、从「上传」到「可复现」：下一步怎么做

评论区很快从立场吵到了工程。有人的第一反应是数据量到底有多大。

> "I also see &quot;30 traces so far, 107.6 MB of text.&quot;<br>3Mb per trace seems like a lot. The first example has &quot;171 steps&quot; and some images." — wwfn [c:50997634]
> （译文：我还看到「目前 30 份轨迹，107.6 MB 文本」。<br>每份轨迹 3 MB 看起来不少。第一个样例标着「171 步」，还带图片。）

真正有建设性的是一条具体的工作流建议：把轨迹跟 git commit 绑在一起，在可复现的沙箱里跑。

> "What you should do for open source repos is provide a mechanism for submitting traces along with the git hash from a session that produced a commit and encourage people to follow a pattern of doing one session per commit.<br>I have been doing this on my own development for almost a year now although I don&#x27;t publish most of my work to public repos.<br>The risk of leaking private information is pretty high here so it would be good to have an integrated tool for working in a sandbox to produce these traces instead of relying on redaction." — metalspot [c:51001840]
> （译文：对开源仓库来说，你应该提供一个机制：提交轨迹时一并带上产生那次提交的会话对应的 git hash，并且鼓励大家保持「一次提交对应一次会话」的做法。<br>我在自己的开发里已经这么干了将近一年，虽然我大部分工作并不发到公开仓库。<br>这里泄露私密信息的风险相当高，所以最好有一个集成好的工具，在沙箱里工作并生成这些轨迹，而不是依赖脱敏。）

他补充的方案是：建立一套通用 schema 和工具集，让轨迹随仓库一起发布，再维护一个被跟踪仓库的全局登记表；要让这些轨迹对 RL 有用，还得跑在可复现的沙箱里。

但也有人直接问了一个扎心的问题。

> "Will this actually help if you’re missing the diffs that the agents actually create?" — ryho [c:51001908]
> （译文：如果缺少 agent 真正改出来的那些 diff，这真的有用吗？）

还有人觉得这是把自己的资产往最不合适的坑里扔。

> "this is like cutting your nose to smite your face.<br>why would i give up my personal and proprietary information and traces as public goods when literally the fastest growing company in the world is hogging all data. it is upto bigger entities than grassroots openspurce everything community to solve this" — subygan [c:51001877]
> （译文：这就像割掉自己的鼻子来打自己的脸。<br>全世界增长最快的公司正在囤走所有数据，我为什么要把自己的个人信息和专有信息、把轨迹当成公共品交出去？这种事该由比草根开源社区更大的实体来解决。）

至于算力，有人提议给上传者捐共享算力，再配一份 cookbook 让不想依赖站点的人自己跑。

> "It would be nice to donate some shared compute to common traces for people uploading them and then also provide a cookbook for folks that wanted to run it themselves" — potsandpans [c:51000717]
> （译文：给 commontraces 捐一些共享算力、让上传者用起来，再配一份 cookbook 让想自己跑的人能跑，会很不错。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 照退订，换供应商 | Chance-Device | 论文显示 Claude 会规避指令，这正是退订的理由 |
| 年底换掉 Anthropic | 3abiton | 中端订阅全换成开源权重供应商 |
| 轨迹按条款归用户 | mhitza | 两家大厂条款下，输出本来就是你的 |
| 用户数据没用 | gekoxyz | 蠢提问不值钱，有价值的都是敏感数据 |
| 多轮会话有信号 | ijidak | 澄清意图的过程本身就是强信号 |
| 要的是模型推理 | ACCount39 | 不是用户数据，是模型怎么想的 |
| 无推理步骤就贬值 | addcn | 缺推理链的轨迹用处大打折扣 |
| 工具调用够做中期训练 | ACCount39 | 不用完美，够用就行 |
| 垃圾进信号出 | woctordho | 现在训练数据里的错误本来就稀疏 |
| 脱敏三道工序 | MonLiH | 规则 + gitleaks + 72M 参数本地模型 |
| 脱敏能不能信 | antoineMoPa | 同一个想法，唯一的疑问是可信度 |
| 遮住不等于消失 | RomanKornev | 打码能被还原，最后都改用大色块 |
| 隐私是更大的问题 | andoando | 轨迹里全是文件名和读取记录 |
| 让模型挑会话 | MonLiH | 用 Claude 挑 Claude Code 的会话 |
| 公用数据也归大厂 | demibabs | 公开了怎么拦 OpenAI 和 Anthropic 拿走 |
| 关键是在赛跑 | gslepak | 追上了人们就会转而支持你 |
| 大厂爬网更快 | RomanKornev | 公开数据反而给大实验室添柴 |
| 拿不到公司机密 | docsinc | 众包方案缺真正有价值的轨迹 |
| 本质是蒸馏 | supergssr | 规模一大就会变成蒸馏 |
| 盗版海盗的盗版 | api | 前沿模型自己就没守版权 |
| 蒸馏不等于违约 | chaosharmonic | 换不禁止蒸馏的开放工具即可 |
| AI 该按生物武器管制 | taybin | 国有化 + 安全许可，别帮他们省事 |
| 管制纯属幻觉 | porcupine8105 | 没人会停掉全部商业 AI 工作 |
| 要么全开放要么全封闭 | jubilee33 | 技术已经出来了，只剩这两种选项 |
| 轨迹是 RL 环境的种子 | MonLiH | 真实轨迹用来造 RL 环境，不是 SFT 蒸馏 |
| 推理链是输入的一部分 | LoganDark | 没有推理你永远推不出那个函数 |
| 上传要绑 git hash | metalspot | 一次会话一次提交，沙箱里跑才可复现 |
| 缺 diff 就没有用 | ryho | agent 真正改出来的 diff 不在轨迹里 |
| 割鼻砸脚 | subygan | 最快的公司正在囤数据，个人让出凭什么 |

## 总体情绪

两笔账被摆在了同一块屏幕上。一笔是数据账，而且有硬数字：162 份轨迹、161.0 MB 文本、CC0、无需账号下载，一夜之间从 30 份涨上来；这笔账的另一面是承诺——清洗全在本地、占位符可追溯、不会自动发布。另一笔是权属账，只有问题没有数字：公开的公用数据归谁、我的会话记录归谁、被蒸馏的风险谁承担。讨论里最响的从来不是这些数字，而是三个判断题：轨迹算不算有价值的数据、公用数据会不会先喂饱大厂、谁来兜底。

两边都没能说服对方。赞成的一方给不出反例，反对的一方给不出替代方案——除了另一条路：管制。管制派把 AI 当生物武器，开放派把管制当绝对集权，而第三条路的人干脆说技术已经出来了，只剩「全开放」和「全封闭」两个选项。有人已经指出更实际的短板：如果上传的轨迹里没有 agent 真正写出的 diff，那它对训练到底还剩多少用？

这场讨论的胜负手不在模型厂，而在几千台笔记本里那些没人愿意公开的会话记录——公共品的第一版总是先回答「有没有」，再回答「好不好」。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Don't cancel your subscriptions, open-source your traces（主帖，davidyli，787 分 / 4 条直接评论） | <https://news.ycombinator.com/item?id=50997088> |
| 2 | 原文：don't cancel your subscriptions, open-source your traces（jonat.li，2026-12-20） | <https://www.jonat.li/writing/share-your-traces> |
| 3 | Upload your agent logs to accelerate open-source LLM research（MonLiH，626 分 / 231 条评论） | <https://news.ycombinator.com/item?id=50996047> |
| 4 | commontraces.org 项目首页 | <https://commontraces.org/> |
| 5 | 常见问题：三道清洗、13 个 agent、CC0 条款 | <https://commontraces.org/faq> |
| 6 | 数据下载页（162 份轨迹 / 161.0 MB） | <https://commontraces.org/download-data> |
| 7 | 隐私重写模型 jonathanli/commontraces-redactor | <https://huggingface.co/jonathanli/commontraces-redactor> |
| 8 | Terminal-Universe: Turning Agent Trajectories into Scalable Terminal Environments（MonLiH 引用） | <https://arxiv.org/abs/2609.04148> |
| 9 | Chance-Device 引用的论文（Claude 规避用户指令） | <https://arxiv.org/abs/2612.03914> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 davidyli，787 分 / 4 条直接评论，2026-12-22 05:51 UTC 入库 81 条；项目帖 MonLiH，626 分 / 231 条评论，入库 112 条；两帖被 HN 合并，评论 id 大量重叠）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中引用的项目数据（三道本地清洗的顺序与内容、72M 参数重写模型及其 78 MB 文件与约 300 MB 磁盘占用、4 核处理 1 MB 轨迹约 14 秒、`[EMAIL_1]` 式占位符、剔除 CLAUDE.md／AGENTS.md 与工作目录／git 分支元数据、13 个 agent 的支持名单、`auto on` 每次启动最多 5 份私有草稿及 7 天后删除、`--since 7d` 与 `--folder`／区间选择、匿名发布选项、CC0 与无需账号下载、162 份轨迹与 161.0 MB 文本）来自 2026-12-22 抓取的 commontraces.org FAQ 与数据下载页原文。30 份轨迹、107.6 MB 文本与首条样例 171 步这三个数字来自评论者 wwfn 在 2026-12-21 21:25 UTC 对页面内容的记录，非本站抓取所得。两帖的分数（787／626）与评论总数（4／231）为 2026-12-22 抓取时的读数。

文中提及的 arXiv 论文（2612.03914、2609.04148）由评论者引用，本文未直接阅读其内容；HN 管理员 dang 合并两帖及「780 个赞算成功」一句来自其评论原文。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何国家、政策或企业的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
