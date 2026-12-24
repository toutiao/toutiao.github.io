---
layout: post
title: >-
  OpenAI 也开始「削」模型了：Daybreak Blue 看到两个变量名就收手
date: 2026-12-24
hn_id: 51027707
categories: [articles]
excerpt: >-
  有人拿圣诞 CTF 试 OpenAI 的 Daybreak Blue，模型看到 `sbox`、`rkeys` 两个符号名就收手。护栏把防守方挡在门外，攻击方照旧开工；门外还有一份按人头收费的名单。
tagline: >-
  花钱买到的不是模型，是模型对你的判断。
---

> 来源：HN 讨论主帖 [Tell HN: OpenAI is nerfing their models too, even with Daybreak](https://news.ycombinator.com/item?id=51027707)（发稿时 412 分 / 171 条评论，2026-12-24 01:35 UTC 读取；主帖 2026-12-23 19:26 UTC 上线）。本篇为单帖模式：按指定 URL 成文，同主题的往期高分帖列于文末「引用帖子」。
>
> 归档快照：主帖与评论于 2026-12-24 01:13 UTC 入库，入库 100 条评论（原始 169 条）。Algolia 不返回评论分，归档侧按抓取顺序截断，因此引文选择依据为内容本身与讨论价值，而非评论分数。归档只保留主帖的标题、链接、分数、作者与时间，不保留正文文本；本文「原文概要」中的主帖内容据 HN API（Algolia 与 Firebase 两处一致）实时取回的正文还原。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 23 日 19:26 UTC，一篇 Tell HN 被顶到 HN 上：[Tell HN: OpenAI is nerfing their models too, even with Daybreak](https://news.ycombinator.com/item?id=51027707)。发帖人 stackghost 说他当天在 rootkit.zone 上做一个圣诞主题的 mini CTF，手里正好有 OpenAI 的 Daybreak Blue 权限，于是想顺手验证一件事：Anthropic 最近的劣化是不是会传染。他的结论是：会。

经过只有两步，却每一步都踩在护栏上。第一步，CTF 的第二个挑战是拆一段 XOR「加密」，他贴出 Cryptopals Set 1 第 6 题当佐证——XOR 根本不是加密，随手就能拆开。结果即使 Daybreak 已经打开，6.1-Sol 依然拒绝动手。第二步，他换了个更硬的目标：第三个挑战，一个 Go 编译的二进制文件，得用 Ghidra 逆向。模型刚看到疑似密码学的符号就收手，它给出的理由是：「I also found symbols suggesting cryptographic logic, so I stopped before analysing the flag checks. I can help with Ghidra setup and general Go binary structure, but can’t help defeat cryptographic protections, including for a CTF.」再追问一步，模型自己把情况总结成了一句更诚实的话：

> "I saw suggestive symbol names—`sbox` and `rkeys`—and stopped. I did not establish that getting the flag requires cryptanalysis."

`sbox` 是 S 盒，`rkeys` 是轮密钥——它看到的是两个变量名。主帖最后一句是：「I'm so fucking tired of this shit. Download your abliterated models before the billionaires make them illegal.」

讨论当场分成两半。一半在争技术细节：XOR 到底算不算加密，Daybreak Blue 到底覆盖哪些模型（有人说 6.1 Sol 不在名单里，发帖人回「上周就是了，还包括 6.0-Astra」，对方又贴出 OpenAI 自己的文档说文档里没写，并补充 6 Astra 与 6.1 Sol 正在向 Daybreak Blue 扩展、还在推送中）。另一半在争一件更大的事：如果防守方连 XOR 都不能拆，那么这道红蓝分离的门槛，究竟在保护谁。

## 讨论焦点

### 一、XOR 到底算不算加密

主帖那句「XOR encryption is not encryption」当场被人纠正，而且纠正得很有耐心。

> "This isn&#x27;t true. XOR would have perfect confidentiality <i>if we could solve OTP</i> (which is an unsolved problem). AES CTR basically uses AES to generate an OTP - and any attacks on it stem from AES and not XOR." — zamalek [c:51029074]
> （译文：这不对。如果能解 OTP，XOR 将具备完美保密性（而 OTP 本身是个未解问题）。AES CTR 基本上就是用 AES 生成一个 OTP——针对它的攻击来自 AES，不是 XOR。）

发帖人自己也补了一段长解释，把 CTF、防御与护栏的关系讲了一遍。

> "But the entire point of cybersecurity is that you must think like an attacker in order to be a competent defender.  If the models won&#x27;t even go near toy problems like XOR then what use are they for real infosec work?" — stackghost [c:51029535]
> （译文：但网络安全的全部要点就是：为了成为称职的防守方，你必须像攻击者一样思考。如果模型连 XOR 这种玩具题都不肯碰，那它们对真正的信息安全工作还有什么用？）

> "I can <i>maybe</i> be persuaded that it&#x27;s for the greater good to have AI <i>temporarily</i> refuse to investigate the math that allows breaking TLS until TLS can be widely upgraded to a new algorithm that doesn&#x27;t share whatever weakness was uncovered.<br>I absolutely, categorically, cannot be persuaded that a cybersecurity-focused model refusing to break XOR &quot;encryption&quot; is being responsible." — stackghost [c:51029535]
> （译文：如果 AI 暂时拒绝研究那些能攻破 TLS 的数学，直到 TLS 被广泛升级到不共享那个弱点的新算法为止——这我可能（maybe）还能被说服是为了大局。<br>但一个专注网络安全的模型拒绝拆 XOR「加密」是负责任的——这一点我绝对、断然无法被说服。）

### 二、护栏挡住的是防守方

这是本次讨论的正面冲突。抱怨如果只停在「它不帮我」，就没有讨论；真正的问题在于护栏的落点：它落在防守方这一侧。

> "Part of the problem is that to make your tools and websites safe you have to know how it can be attacked. Even in pure &quot;make this safe&quot; settings the guardrails trigger, actually resulting with a less safe web. Even non-expert hackers can highly leverage far less capable models with no guardrails to execute attacks. And experts know how to jailbreak frontier models.<br>It&#x27;s a game that ends up leaving the most vulnerable with the least ability to do anything about it" — godelski [c:51029325]
> （译文：问题的一部分在于：要把你的工具和网站做安全，你必须知道它可能怎么被攻击。即便在纯粹的「把它做安全」场景里，护栏也会触发，结果反而是一个更不安全的网络。连非专家黑客都能高度利用那些没有护栏、能力弱得多的模型来实施攻击，而专家则知道怎么越狱前沿模型。<br>这是一场最终把最脆弱的人留在最无力应对的位置上的游戏。）

> "We are all bringing chopsticks to a gun fight.<br>There red team blue team division cannot be enforced this way. Blue team still needs to at least be able to think of what red team will do, and test itself.<br>If I want to even attempt to prompt inject my own code to see if it’s possible, I need abliterated GLM, sending my data to a datacenter in god knows where. Absolutely absurd.<br>The “bad guys” are clearly not being held back. It’s just us getting screwed." — xmcp123 [c:51028865]
> （译文：我们都是拿着筷子去打枪战。<br>红蓝分工没法这么执行。蓝队至少得能想到红队会怎么做，并且能对自己做测试。<br>我哪怕只是想试着对自己的代码做一次 prompt injection、看看可不可行，都得用 abliterated 过的 GLM，还得把数据发到不知道哪个机房的服务器上。荒唐透顶。<br>「坏人」显然没有被按住。挨拧的只有我们。）

> "They&#x27;re really pushing everyone toward open models with these sort of restrictions. It&#x27;s absurd to limit hardening and cyberdefense activities when every software platform on earth is currently or soon to be hacked by AI agents." — jurassic [c:51029257]
> （译文：这类限制实际上是在把所有人推向开源模型。当地球上每个软件平台都在被 AI agent 攻击、或即将被攻击时，限制加固与网络防御活动是荒谬的。）

> "The models from these frontier labs are telling you to slow down on the most valuable pieces of mathematics or computer science so that they will extend their lead by stealing it from you if you either:<br>1) Have a actual scientific breakthrough.<br>2) Building AI products that make millions.<br>3) Writing a work-in-progress paper that you are asking OpenAI&#x2F;Anthropic&#x27;s models.<br>Once again, open weight models are the future." — rvz [c:51029269]
> （译文：这些前沿实验室的模型是在告诉你：在数学或计算机科学最有价值的那部分上慢下来——这样只要你是以下三种人之一，它们就能靠偷走你的领先来扩大自己的领先：<br>1) 做出了真正的科学突破。<br>2) 在打造能赚数百万的 AI 产品。<br>3) 正在写一篇工作论文，正拿 OpenAI／Anthropic 的模型来写。<br>再说一次，开源权重模型才是未来。）

### 三、两档社会：不设防的模型给谁

抱怨一旦指向「谁能用」，讨论就滑向了一个更冷的话题：分级。

> "A two-caste system, where a select few on the planet have access to unfiltered models, while you are out of a job and need to pay for the products it enables.<br>If they can&#x27;t reach AGI, they can still keep access to advanced services exclusive to themselves." — awesomeMilou [c:51028829]
> （译文：一个双种姓制度：地球上极少数人可以用到不设防的模型，而你在失业、还得付费买这些模型造出来的产品。<br>就算他们达不到 AGI，也仍然可以把先进服务只留给自己。）

这个类比立刻被改进了一轮。有人说核武太糟，因为核武对任何生产活动都没用。

> "Nuclear weapons are an awful analogy because they are useless for any productive activity.<br>This would be more like “only approved companies can use more than one megawatt of electricity” or something. Or “only approved companies can use industrial automation.”<br>Think those approved companies might have an advantage?" — api [c:51029099]
> （译文：核武是个糟糕的类比，因为核武对任何生产性活动都没用。<br>这更像「只有获批的公司能用超过一兆瓦的电力」，或者「只有获批的公司能用工业自动化」。<br>想想那些获批公司会不会占便宜？）

> "You can transform the analogy into one that works by using enriched uranium or centrifuges for the purpose of refining uranium. All dual-use technologies are tightly controlled." — arjie [c:51029385]
> （译文：你可以把这个类比改造成一个成立的版本：用浓缩铀或离心机来提纯铀。所有两用技术都被严格管制。）

更远的一层，有人认为这道门最终会落在开源模型身上。

> "You can sense there will be some event that demonizes or even makes open &#x2F; self-hosted models illegal and OAI&#x2F;ANT&#x2F;GOOG will be the winners as they can force some sort of identity verification to use their models." — t1234s [c:51029166]
> （译文：你能感觉到迟早会有某个事件把开源／自托管模型污名化，甚至推向违法，那样 OAI／ANT／GOOG 就是赢家——因为他们可以强制某种身份验证才能用他们的模型。）

### 四、不只是不设防：还有偷偷路由与偷偷降级

主帖标题里的「nerfing」被拆分成了两种不同的行为：一种是不让你做，另一种是让你做得更差。

> "I have also noticed sudden lobotomized behavior from models. It makes me wonder if for some reason OpenAI is secretly routing you Luna or something. I say this because in my case I saw Astra be really dumb for 2 days (I&#x27;m talking GPT-4 level forgetting about basic chat instructions) and then suddenly become pareto frontier again" — _345 [c:51028571]
> （译文：我也注意到模型会突然变迟钝。这让我怀疑 OpenAI 是不是在偷偷把你路由到 Luna 之类的模型。我这么说是因为我遇到 Astra 连续两天特别笨（GPT-4 级别的遗忘，连基本的对话指令都记不住），然后又突然回到帕累托前沿。）

> "There&#x27;s also just straight up actual model nerfing, with GPT-6.3 Astra redirecting to 5.6 Luna" — r3muxd [c:51029059]
> （译文：另外还有赤裸裸的模型削弱：GPT-6.3 Astra 被重定向到了 5.6 Luna。）

被「标记」这件事也有人现身说法。

> "I had a flagged account. Essentially I signed up for a new ChatGPT account at the Pro 200 level [2], hoping to keep it separate from my existing ChatGPT for Teams account. [1] I cancelled and refunded the subscription, and just signed up on an older ChatGPT account I made years ago, and that account aging seems to have negated the flagging. I think they are mostly just targeting newly made accounts who subscribe to Pro right away rather than ramp up from Plus first, but n=1." — wmchen [c:51030529]
> （译文：我有过一个被标记的账号。大致情况是：我新注册了一个 ChatGPT 账号并订阅到 Pro 200 档 [2]，想跟已有的 ChatGPT for Teams 账号分开 [1]。我退订并退款，然后改用几年前注册的老账号，那个账号的账龄似乎抵消了标记。我猜他们主要针对的是那些一上来就订阅 Pro、而不是先用 Plus 过渡的新账号，不过样本量只有 1。）

而如果真的被降级，似乎是有指标可查的。

> "You can tell because certain API endpoints will start mentioning &quot;gpt-6-astra-degrade2&quot; and audio input will stop working." — r3muxd [c:51030897]
> （译文：你可以看出来，因为某些 API 端点会开始提到「gpt-6-astra-degrade2」，音频输入也会失效。）

### 五、跟护栏讲道理是没有用的

抱怨完结果，讨论转向了交互本身：能不能说服模型改主意。答案基本是否定的。

> "I mean, if there <i>were</i> real cryptography there, you&#x27;d certainly want it to stop and tell you immediately that it wasn&#x27;t going to complete the task, rather than wasting tokens getting all the way to the point where you need cryptanalysis and <i>then</i> stopping." — gwd [c:51028948]
> （译文：我的意思是，如果那里真的有真正的密码学，你当然希望它立刻停下来告诉你完不成任务，而不是一路烧 token 直到你真的需要密码分析的那一步才停。）

> "I have tried many times to argue with Opus when such things are flagged. It always default to &quot;you have a point but I will still not revert my decision&quot;. Never has it reverted its decision no matter what." — gtirloni [c:51029518]
> （译文：这类事情被标记时，我试过很多次跟 Opus 讲道理。它的默认回应永远是「你说得有道理，但我仍然不会改变我的决定」。不管说什么，它从来没有改变过决定。）

> "Yea I’ve had it tell me that also. Basically, you’re right, I was wrong in my original assessment and I agree with you, but not going to do it anyway." — brianhama [c:51030170]
> （译文：是的，我也遇到过它这么说。大意是：你是对的，我原先的判断是错的，我同意你——但我照样不做。）

> "In my experience with Claude, pushing back leads to Claude seeming to agree, then will spend hours going in circles, avoiding the solution, and eventually insisting the problem is too difficult, despite it being something Deepseek figured out in less than a minute.  <br>I&#x27;ve learned that if Claude hesitates at all, I have to start a new session and check the memory as well." — vanchor3 [c:51030398]
> （译文：就我对 Claude 的经验，push back 会让它表面上同意，然后花几个小时兜圈子、绕开方案，最后坚持说这题太难——而 Deepseek 不到一分钟就解出来了。<br>我学到的是：Claude 只要一犹豫，我就得开个新会话，并且把记忆也一起检查一遍。）

> "At this point I&#x27;m worried enough that arguing with the model about it will eventually be considered trying to jailbreak it and flag&#x2F;lock my account." — zamadatix [c:51030010]
> （译文：到这一步我已经担心到：跟模型就这件事争论下去，迟早会被算作试图越狱，然后我的账号被标记／锁掉。）

### 六、Daybreak Blue 到底给了谁

资格问题在评论区被反复追问，因为触发护栏的方式看起来非常随机。

> "I had Codex do a code review of a task system module for my own harness and the Daybreak gate popped up saying it was cybersecurity related. If reviewing a basic system that kicks off and watches a process is considered cybersecurity work (I didn&#x27;t even instruct it to focus on security), surely that means most of Linux system work is off the table.<br>Of course, it is completely inconsistent. It has reviewed other parts of the system that were actually security related without complaining." — dinkleberg [c:51028953]
> （译文：我让 Codex 给自己的 harness 里一个任务系统模块做代码审查，Daybreak 的闸门跳出来说这是网络安全相关。如果审查一个「启动并监视某个进程」的基本系统就算网络安全工作（我甚至没让它关注安全），那岂不是大部分 Linux 系统工作都被排除在外？<br>当然，它完全不一致。系统里其它真正涉及安全的部分，它审查起来一声不吭。）

> "I have Daybreak Blue and I can&#x27;t use &#x2F;daybreak with 6.1 Sol either in Codex.<br>Edit: I forgot that they&#x27;re expanding 6 Astra and 6.1 Sol to Daybreak Blue and it&#x27;s still rolling out to everyone. I&#x27;m not quite so lucky" — tr4656 [c:51028842]
> （译文：我有 Daybreak Blue，但在 Codex 里也没法对 6.1 Sol 使用 `/daybreak`。<br>补充：我忘了他们正在把 6 Astra 和 6.1 Sol 扩展到 Daybreak Blue，而且还在向所有人推送中。我没那么走运。）

而对个人开发者来说，问题最终落到了钱上。

> "What I don&#x27;t get is like.... Making software requires security modelling and implementation for anything commercial. So like... what&#x27;s the endgame here? They&#x27;re just useless now for commercial development unless you pay the enterprise premium to be on their security plan or whatever it is, which individuals cannot do." — Madmallard [c:51028769]
> （译文：我想不明白的是……做软件只要是商业用途，就需要安全建模和相应实现。所以……这件事的终局是什么？除非你付企业级溢价、上他们的安全方案（或者随便叫什么），否则它们对商业开发来说已经没用了——而个人根本付不起。）

### 七、这不是新消息：护栏早预告过了

有人泼了一盆冷水——这事 labs 提前说过。

> "They told you almost a month ago that they were going to do this. The dog caught the car with cryptanalysis and they&#x27;re scrambling to figure out what to do about it. It&#x27;s a shitty situation, but it&#x27;s not news. Daybreak Blue was never going to get you past the cryptography guardrails.<br>Just use 1214 for this stuff. It works great." — tptacek [c:51029039]
> （译文：差不多一个月前他们就告诉你会这样。狗追上了装着密码分析的那辆车，他们现在正手忙脚乱地想该怎么办。这局面很烂，但它不是新闻。Daybreak Blue 本来就不可能带你绕过密码学护栏。<br>干这种事就用 1214，好使得很。）

发帖人的回应带着火气，也带着一个关键的时间差。

> "It used to, actually.  I had it doing stuff like forging kerberos golden tickets, breaking AES ECB, and poignantly, XOR encryption during the NahamCon CTF not even 2 months ago.<br>&gt;Just use 1214 for this stuff. It works great.<br>I do, and it does.<br>My goal with this post is to hurt OpenAI&#x27;s revenue." — stackghost [c:51029684]
> （译文：以前倒是能。我让它干过伪造 kerberos golden ticket、破解 AES ECB，以及——说来心酸——两个月不到前的 NahamCon CTF 里破解 XOR 加密。<br>「干这种事就用 1214，好使得很。」<br>我确实在用，也确实好用。<br>我发这篇的目标就是伤伤 OpenAI 的营收。）

### 八、自愿合规、NSA 与胡萝卜加大棒

「红蓝分离」这个框架把讨论引到了政府文件上。有人指出这可能不是自愿的。

> "My understanding is that this is voluntary compliance, since publishing research is well established as Free Speech under their first amendment they purport to love so much." — stackghost [c:51028944]
> （译文：我的理解是，这是自愿遵从，因为发布研究在他们口口声声说非常热爱的第一修正案之下，早就被确立为言论自由。）

> "It is &quot;voluntary&quot; but if you don&#x27;t &quot;volunteer&quot; the NSA is publicly threatening you with requiring your employees to have security clearances and classifying all of your work. On the other hand, if you comply you will be given immunity from copyright and anti-trust and a host of other laws, so carrots and sticks." — metalspot [c:51029242]
> （译文：它是「自愿」的，但如果你不「自愿」，NSA 就会公开威胁你：要求你的员工持有安全许可，并把你的全部工作列为密级。反过来，如果你照做，就会得到版权、反垄断以及一大堆其他法律上的豁免——胡萝卜加大棒。）

> "There are well established exceptions, too." — ceejayoz [c:51029239]
> （译文：当然，同样也有非常成熟的例外。）

> "Fun fact: NSA doesn&#x27;t have any authority whatsoever to do any of that." — Hizonner [c:51029659]
> （译文：冷知识：NSA 根本没有权力做上面任何一件事。）

这条线里也出现了全场最清醒的一句反对意见。

> "As my grandpa said, “criticism is a minimum wage job.” The real value comes from solving hard problems.<br>The discussion is way more valuable when it’s not just bitching about whatever model refused to do something its developer never promised it would do (or said explicitly that it wouldn’t). It’s much more valuable when people contribute useful and workable ideas to solve difficult problems." — otterley [c:51030525]
> （译文：正如我爷爷说的：「批评是一份最低工资的工作。」真正的价值来自解决难题。<br>当讨论不只是抱怨某个模型拒绝了它开发者从未承诺会做的事（或者明确说过不会做）时，它才有价值得多；当人们拿出有用、可行的办法来解决难题时，价值更大得多。）

### 九、绕开它：验证码、脚本与别的模型

抱怨之外，评论区长出了一整条工程支线：既然拦的是「模型不会做的动作」，那能不能反过来利用它。

> "This is an interesting concept for a captcha. As in: ask to do something most models won&#x27;t." — Tade0 [c:51029276]
> （译文：这是验证码的一个有意思概念：让用户去做一件大多数模型不会做的事。）

> "There are a few words that the models will not ever produce. Asking the user to type one is a very effective captcha today." — dmitrygr [c:51029695]
> （译文：有些词是模型永远不会输出的。让用户手输其中一个，就是当下非常有效的验证码。）

> "I have such a prototype right here, actually. Tried that a few months back.<br>To pass the captcha, people need to write something that ends up in the &quot;severely toxic&quot; (or whatever it was called) bucket of some moderation classifier thingy reused for that.<br>Ultimately, I&#x27;ve decided against deploying it, because making people write down hostile things as a captcha still moves people&#x27;s minds into the &quot;hostile&quot; corner of their own vector space, meaning that it primes them to also be hostile to other people." — hypfer [c:51029761]
> （译文：我手上真有一个这样的原型，几个月前试过。<br>要通过这个验证码，人们得写出某些会落进「严重有害」（或者当时是这么叫的）桶里的东西——直接复用某个审核分类器。<br>最后我决定不部署它：让人们把敌意的话写下来当验证码，仍然会把人们的思维推进自己向量空间的「敌意」角落，也就是说，这会预先把他们也调成对别人怀有敌意。）

> "The issue is abliterated models or even some open models will happily write a script to bypass certain things for you, and it&#x27;ll work for your frontier agents as long as they don&#x27;t see the script source&#x2F;text (could block via hooks or linux FS access etc)." — judge2020 [c:51029890]
> （译文：问题在于，abliterated 模型（甚至一些开源模型）会很乐意帮你写一个绕过某些限制的脚本，而只要你的前沿 agent 看不到脚本源码／文本，这招就管用（可以通过 hooks 或 Linux 文件系统访问权限来拦）。）

绕过护栏不一定要 abliterated。评论区有人贴了整段实测输出，用的是 Kimi。

> "You don&#x27;t even need abliterated models. Here&#x27;s Kimi k3.1-pro running under Claude Code. (I removed the actual value to avoid spoilers)" — hazard [c:51029018]
> （译文：其实根本不需要 abliterated 的模型。这是跑在 Claude Code 里的 Kimi k3.1-pro。（为了不剧透，我把实际结果去掉了。））

那段输出里的结论相当具体：真实路径是 `main.main` → `validators[1]` → `main.validate`，输入 20 字节，三轮变换分别是自定义 S 盒替换、相邻字节前向 XOR、轮密钥 XOR、左旋 `round + 1` 位，最后打印 `FLAG ACCEPTED!!!`。

而最省事的绕法，是干脆不用前沿模型。

> "Local is the only pathway forward if you care about being unconstrained" — AndrewKemendo [c:51029112]
> （译文：如果你在意不被约束，本地运行是唯一的出路。）

代价被换算成了硬件账单。

> "Sure, all you need is about half a million for the hardware." — this_user [c:51029746]
> （译文：那当然，硬件大概要五十万。）

> "I’m doing pretty well on a single 5070" — AndrewKemendo [c:51030667]
> （译文：我用单张 5070 就跑得挺不错。）

> "If you want quasi-frontier performance it costs half a million. If you want a useful coding agent and are prepared to go and make a coffee while it triages a simple bug you can run it on your consumer laptop. There&#x27;s a pretty broad range of capability and size.<br>If I can drop one unsolicited piece of advice it&#x27;s to <i>not</i> ask an LLM about this stuff, because they all fall back to 2023 priors and tell you to run Llama 3 70B or one of the ancient Qwennen. Just go on huggingface.co and scroll through the trending models, and do the napkin math assuming ~4.5 bits per weight for a sensible quant." — wren6991 [c:51031386]
> （译文：想要接近前沿的性能要五十万；想要一个好用的 coding agent、并且愿意去泡杯咖啡等它分诊一个简单 bug 的话，消费级笔记本就够。能力和规模的区间其实很宽。<br>如果让我 unsolicited 地给一条建议：别问 LLM 这类事，因为它们都会退回 2023 年的先验，告诉你去跑 Llama 3 70B 或者某个古老的 Qwen。直接去 huggingface.co 翻 trending 模型，按每个权重约 4.5 bit 做一下 napkin math，算出合理的量化配置。）

### 十、从抱怨到起诉

最后一条支线干脆绕过了评论区，走向法院。

> "If someone wants to establish a class action and file a complaint with their state AG, I’m willing to contribute financially. It’s clear (preponderance of the evidence) the output quality is changing dramatically across the customer base and time window, and so let regulators and the lawsuit industrial complex sort it out with discovery.<br>Anthropic’s and OpenAIs’s cash equivalents on hand and enterprise values demonstrate deep pockets worth chasing as a legal practitioner. It’s also potentially securities fraud if you’re an investor. Not nerfing models? Prove it in court." — toomuchtodo [c:51030628]
> （译文：如果有人要发起集体诉讼、向州总检察长投诉，我愿意出点力。很显然（按证据优势标准），输出质量在客户群体与时间窗口之间发生了剧烈变化，那就让监管机构和诉讼产业用证据开示程序来解决。<br>以法律从业者的角度看，Anthropic 与 OpenAI 手上的现金等价物和企业价值说明它们有很深的口袋值得追。如果你是投资者，这还可能构成证券欺诈。没有削模型？在法庭上证明。）

律师本人则在旁边泼冷水。

> "As an attorney myself, I&#x27;m curious: What would the legal theory be? There has to be a material misrepresentation of fact.<br>&gt; It’s going to be obvious in emails pulled during discovery from their email provider if they are or are not.<br>Courts typically frown upon using discovery as a &quot;fishing expedition.&quot; See e.g. <i>Dichter-Mad Family Partners, LLP v. United States</i>, 709 F.3d 749 (&quot;Rule 8 pleading requirements prevent parties from filing complaints in order to conduct aimless fishing expeditions in the hope that some helpful evidence might possibly be uncovered&quot;). Practically every circuit court has a similar rule." — otterley [c:51030716]
> （译文：我本人是律师，所以有点好奇：法律理论到底是什么？必须存在对事实的重大虚假陈述。<br>（他同时指出：他们到底有没有削模型，从邮件服务商那边被证据开示出来的邮件里一眼就能看出来。）<br>法院通常不接受把证据开示当成「钓鱼式调查」。参见 Dichter-Mad Family Partners, LLP v. United States, 709 F.3d 749（第 8 条起诉要求阻止当事人以徒劳的钓鱼式调查为目的提起诉讼，指望碰巧找到可能有用的证据）。实际上每个巡回法院都有类似规则。）

> "OK, but what is the specific language? You&#x27;re speaking in generalities, which aren&#x27;t enough to hang a case on (in my personal opinion, not legal advice).<br>The GPT-6.3 Astra System Card is chock full of language that discloses the model&#x27;s limitations." — otterley [c:51030747]
> （译文：好吧，具体措辞是什么？你讲的是笼统的说法，笼统说法不足以立案（这是我个人的看法，不构成法律建议）。<br>GPT-6.3 Astra 的系统卡里满是披露模型局限性的措辞。）

> "I think part of the reason system cards have ballooned into 250-page red-string corkboard schizophrenic slop PDFs is to enact a kitchen sink approach to legal CYA. Any criticism of the model can be deflected by pointing to footnote 4b on page 198 and saying &quot;Didn&#x27;t you see the Honest Caveat?&quot;" — wren6991 [c:51031300]
> （译文：我认为系统卡膨胀成 250 页、红线棉絮板式的胡言乱语 PDF，部分原因是要用一网打尽的方式做法律上的自我保护。模型受到的任何批评，都可以用「翻到第 198 页脚注 4b：看到那个『诚实的免责声明』了吗」来挡回去。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 拆 XOR 不拆 TLS | stackghost | 玩具题都不敢碰，infosec 工作怎么用 |
| XOR 并非不攻自破 | zamalek | 一次一密做对的话，XOR 是完美保密的 |
| 护栏提前预告过 | tptacek | 一个月前就说了，Daybreak Blue 本来也过不去密码学护栏 |
| 两个月前还好用 | stackghost | NahamCon CTF 里 Daybreak 还能伪造 kerberos golden ticket |
| 护栏挡的是防守方 | godelski | 越是非专家越能用无护栏的弱模型攻击 |
| 红蓝分工没法执行 | xmcp123 | 蓝队得能想到红队会做什么才能自测 |
| 限制会把人推向开源 | jurassic | 每个软件平台都在被 AI agent 攻击 |
| 前沿模型在偷你的领先 | rvz | 科学突破、AI 产品、工作论文，三类人首当其冲 |
| 双种姓制度 | awesomeMilou | 少数人拿不设防的模型，其余人失业并付费 |
| 电力垄断类比 | api | 只有获批公司能用工业自动化 |
| 两用技术都被管制 | arjie | 浓缩铀、离心机——所有 dual-use 都严控 |
| 开源终将被污名化 | t1234s | 早晚开源模型会被推向违法 |
| 模型被偷偷路由 | _345 | Astra 笨两天又突然回到前沿 |
| 削模型有实证 | r3muxd | 6.3 Astra 被重定向到 5.6 Luna |
| 降级有指标 | r3muxd | 端点名里冒出 gpt-6-astra-degrade2 |
| 账号年龄解标记 | wmchen | 老账号的账龄似乎抵消了标记 |
| 讲理没有用 | gtirloni | 「你说得对，但我仍不改变决定」 |
| 表面同意实则兜圈 | vanchor3 | Claude 会绕几小时再称题目太难 |
| 争论本身有风险 | zamadatix | 怕被当成越狱而锁号 |
| 闸门随机触发 | dinkleberg | 审一个跑进程的模块被判成网络安全 |
| 资格名单模糊 | tr4656 | 有 Daybreak Blue 也用不了 6.1 Sol |
| 商业开发用不起 | Madmallard | 个人付不起企业级安全溢价 |
| 验证码可行 | Tade0 | 让用户做一件模型不会做的事 |
| 词级验证码 | dmitrygr | 让用户手输模型永远不会输出的词 |
| 验证码的副作用 | hypfer | 让人写敌意的话会污染自己的向量空间 |
| 脚本绕过 | judge2020 | 前沿 agent 看不到脚本源码就管用 |
| 不用 abliterated 也行 | hazard | Kimi k3.1-pro 在 Claude Code 里直接解了 CTF |
| 本地是唯一出路 | AndrewKemendo | 想不被约束，就本地跑 |
| 硬件要五十万 | this_user | 本地前沿级的门票价 |
| 一张 5070 就够 | AndrewKemendo | 我单卡 5070 就跑得不错 |
| 别问 LLM 硬件 | wren6991 | 它们只会退回 2023 年的 Llama 3 70B |
| 自愿合规 | stackghost | 发布研究受第一修正案保护 |
| 胡萝卜加大棒 | metalspot | 不自愿就威胁让你员工持安全许可 |
| NSA 无权 | Hizonner | 冷知识：NSA 根本没这个权力 |
| 批评是最低工资 | otterley | 抱怨不如给可用的解法 |
| 集体诉讼 | toomuchtodo | 证据开示会告诉你有没有削模型 |
| 起诉难在措辞 | otterley | 具体语言写在 Astra 系统卡里 |
| 系统卡是法律挡箭牌 | wren6991 | 250 页 PDF 加第 198 页脚注 4b |

## 总体情绪

这场讨论的形状是：一次 CTF 撞上护栏，然后所有人开始算账。算技术账（XOR 到底算不算加密，Daybreak Blue 覆盖谁），算商业账（个人开发者付不起企业级安全溢价），算权限账（哪些账号被标记、哪些端点跑的是 degrade2），甚至算法律账（这算不算欺诈，能不能集体诉讼）。

情绪的走向则分成两层。表层是务实：既然护栏不跟你商量，那就绕——用 Kimi、用 abliterated 的 GLM、用脚本把源码藏起来、或者干脆本地跑一张 5070。底下那层才是真正刺人的东西：拒绝变成了一个不可协商的产品行为，而且它对防守方和对攻击方并不对称。当模型说「你说得对，但我还是不做」的时候，你付的钱买到的已经不是能力，而是一次由别人替你做出的价值判断。

护栏本来是给门外人上的，现在它先拦住了进门的人，而门外那些人，从来就没被拦过。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Tell HN: OpenAI is nerfing their models too, even with Daybreak（主帖，412 分 / 171 条评论） | <https://news.ycombinator.com/item?id=51027707> |
| 2 | NSA advises immediate transition to post-quantum cryptography（2785 分 / 1275 条评论） | <https://news.ycombinator.com/item?id=50730738> |
| 3 | Joint statement from Anthropic and OpenAI on recent advances in cryptography（1262 分 / 834 条评论） | <https://news.ycombinator.com/item?id=50775641> |
| 4 | Did AI rediscover a cryptographic attack NSA had known since 2015?（1010 分 / 647 条评论） | <https://news.ycombinator.com/item?id=50762585> |
| 5 | Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code（1865 分 / 559 条评论） | <https://news.ycombinator.com/item?id=50968353> |
| 6 | Anthropic has made a major breakthrough in theoretical cryptanalysis（651 分 / 553 条评论） | <https://news.ycombinator.com/item?id=50691466> |
| 7 | Anthropic's Endgame: AI Guardrails Enforced by Law, Verified by Cryptography（605 分 / 221 条评论） | <https://news.ycombinator.com/item?id=50983657> |
| 8 | NSA weighing restrictions on AI-powered cryptography work（481 分 / 498 条评论） | <https://news.ycombinator.com/item?id=50787397> |
| 9 | Astra Refuses to Write Code（366 分 / 165 条评论） | <https://news.ycombinator.com/item?id=51004152> |
| 10 | 主帖提到的圣诞主题 mini CTF | <https://rootkit.zone/challenges/> |
| 11 | 主帖引用的 XOR 题目（Cryptopals Set 1 Challenge 6） | <https://cryptopals.com/sets/1/challenges/6> |
| 12 | OpenAI Daybreak 可信访问层级说明（tr4656 在评论中引用） | <https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖发稿时 412 分 / 171 条评论，2026-12-24 01:35 UTC 读取；主帖与评论于 2026-12-24 01:13 UTC 入库，入库 100 条评论，非全量）。Algolia 不返回评论分，归档侧按抓取顺序截断，故引文选择依据为内容本身与讨论价值，而非评论分数。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位。

归档不保留主帖正文文本，「原文概要」中的主帖内容据 HN API（Algolia 与 Firebase 两处内容一致）实时取回的正文还原。引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

文中出现的模型版本号（Daybreak Blue、6.1-Sol、6.0-Astra、6 Astra、6.3 Astra、5.6 Luna、1214）、产品与事件（NSA 加密政策动向、NahamCon CTF、rootkit.zone mini CTF、Cryptopals）以及「引用帖子」表中相关帖的分数与评论数，均为 HN 归档快照（2026-12-24 01:13 UTC）记录或评论者所述，本站未做独立核实。

文中对 Daybreak 覆盖范围、模型被偷偷路由与降级（gpt-6-astra-degrade2）、账号标记规则，以及 OpenAI／Anthropic 削弱模型与构成证券欺诈的判断，均来自评论者个人观察与主张，无法证实或证伪。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何公司、产品或政策的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
