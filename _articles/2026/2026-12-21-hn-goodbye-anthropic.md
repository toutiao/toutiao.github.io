---
layout: post
title: >-
  告别 Anthropic — $5,945.90 的订阅、$115k 的本地算力，和一场「谁说了算」的争论
date: 2026-12-21
hn_id: 50983207
categories: [articles]
excerpt: >-
  一个开发者退掉全部 Claude Ultra 订阅，转身买下 8 张 RTX PRO 6000（约 $115k）跑本地模型。612 分、282 条评论吵的不是该不该退订，是「模型归谁管」。
tagline: >-
  不吵了，我买 8 张卡：$115k 的自由，够贵吗？
---

> 来源：HN 讨论主帖 [Goodbye, Anthropic](https://news.ycombinator.com/item?id=50983207)（612 分 / 282 条评论，2026-12-20 23:50 UTC 上线），外链为作者博客 [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/)（正文抓取成功，2079 字符，与归档内容一致）。本篇为集群模式，纳入同主题（离开 Claude）候选池中两篇 active 且未成文的帖子：[Cancel Claude and Keep AI Research Open](https://news.ycombinator.com/item?id=50970379)（263 分 / 63 条评论，2026-12-19 21:29 UTC 上线，下文标 `[thread 2]`）与 [It's Time to Declaude](https://news.ycombinator.com/item?id=50968602)（190 分 / 11 条评论，2026-12-19 18:51 UTC 上线，外链是一条 X 帖子，正文抓取失败，仅引用其评论区，下文标 `[thread 3]`）。
>
> 归档快照：主帖与评论于 2026-12-21 04:28 UTC 入库，入库 100 条评论（原始 282 条，归档侧按互动量筛选，非全量）；thread 2 入库 65 条（原始 63 条）；thread 3 入库 16 条（原始 11 条）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 20 日 23:50 UTC，开发者 v_e_r_n_e 在自己的博客上贴出《Goodbye, Anthropic》，第一句是「恭喜你，Anthropic——你终于让我感到不适了」（Congratulations, Anthropic – you just gave me the ick.）。这封信很短，但数字一个不含糊：自 2024 年 3 月起，他在 Anthropic 花了 $5,945.90 和数百个小时；当天他取消全部 Claude Ultra 订阅、导出数据、卸载 App。

触发点是 12 月 18 日 Anthropic 联合创始人兼 Responsible Scaling Officer Sam McCandlish 的公告：从下一代 Opus 起，Claude 不再处理 LLM 预训练相关的工作，内部研究模型则不受限。作者的判断不落在模型好不好，而落在控制权上——「我不给任何一家硅谷公司权限，让它们随心所欲地决定我该谈论什么、该想什么。今天是 LLM 预训练，明天呢？谁知道。也许这不合理，但我不在乎。」

但这封信真正的另一面是一张算力账单：他早就在建本地机架。8 张 RTX PRO 6000 Max-Q，买入价每张 $10,600，整套约 $115k；保险一年 $1,400，保额 $150k；每月约 200 kWh，折合 $90 电费。机架上跑的是 DS4.1 Flash 1214，TP=4、NVIDIA Flare，单流约 500 tok/s、上下文 1M；软件栈里还有 Gemini Neon、Astra 6.3，以及他自己编译的 looped 1017（分数比原版高）。同一批卡现在市价约 $16,000 一张。

同一时间线上还并行着两个帖子。thread 2 是一个登记页 dumpclaude.com：Anthropic 下载了七百万本盗版书（其中五百万本来自 BitTorrent）、用 PyTorch 和 JAX 造 Claude 却把权重锁起来、「悄悄削弱过一些回答」而不告诉用户、Forbes 估算七位创始人身家合计 $163B、并想把自己的规则写进法律；页面末尾是一枚「抵制徽章」和一个实时名册。thread 3 是 Yann LeCun 的一条 X 帖子，配文只有一句「It's Time to Declaude」。

612 分，282 条评论。一封退订信，最后变成了一场关于「谁有权决定模型能做什么」的公开审判。

## 讨论焦点

### 一、最后一根稻草不是涨价，是「不许你研究」

作者本人在第一条回复里给了理由。

> "Author here. A lot of people asked me why this was the final straw that broke the camel&#x27;s back, and it&#x27;s because I&#x27;m a huge believer in open source models and private inference, even for small models that could not feasibly pose a security risk or threat of any kind, and as we know Anthropic has now banned working on even these.<br>I&#x27;m seeing it rejecting hardware requirements assessments for tiny local models, or silently sandbagging on open-source community indexes &#x2F; work. This goes beyond &quot;responsibly decelerating AI development&quot; and into &quot;corporate anti-competitive behavior&quot; territory.<br>But even that wouldn&#x27;t be enough to stop me from using Claude, in theory. But I eventually just realized it&#x27;s causing me more stress and discomfort than it&#x27;s helping me. Others may reach that point at other thresholds, and others have, and that&#x27;s fine. But for me, I&#x27;m out." — v_e_r_n_e [c:50983482]
> （译文：作者在此。很多人问我为什么这件事是压垮骆驼的最后一根稻草，原因是：我一直笃信开源模型和私有化推理——哪怕是那些根本不可能构成任何安全风险的小模型——而现在 Anthropic 连这些也一并禁止了。<br>我看到它在拒绝针对微型本地模型的硬件需求评估，或者在开源社区的排行榜／工作上悄悄放水。这已经越过了「负责任地减缓 AI 发展」，进入了「企业反竞争行为」的地带。<br>但理论上，连这些也不足以让我停用 Claude。后来我慢慢意识到，它给我带来的压力和不适，已经超过了它给我的帮助。别人可能在别的阈值上到达同一点，也确实有人已经到了，这都没问题。但对我来说，到此为止。）

「被禁掉」的不只是预训练。评论里有人列了张单子。

> "Biology: <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50968353">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50968353</a><br>Security: Pretty well covered, even defensive use gets flagged often.<br>Mathematics: Anything related to cryptography.<br>Machine Learning &#x2F; AI: They are intentionally nerfing the models so they suck at it to keep a competitive edge. See <a href="https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50960304">https:&#x2F;&#x2F;news.ycombinator.com&#x2F;item?id=50960304</a><br>It’s probably worse than I’m letting on, but I’m on mobile and can’t look up references." — rudedogg [c:50984695]
> （译文：生物学：（链接）<br>安全：覆盖得相当彻底，连防御性用途也经常被标记。<br>数学：任何跟密码学相关的东西。<br>机器学习／AI：他们在故意削弱模型，让它在这块表现变差，以保住竞争优势。见（链接）<br>实际情况可能比我说的更糟，但我现在用手机，没法去查引用。）

真正动了真格的是实验室里的用量表。

> "We downgraded Anthropic from 80% to 4% at biomiv.com&#x2F;lab due to the fact that it  the company is willingly inhibiting the largest class of scientists, including our own, working to make discoveries related to human health and biology for personal and commercial gain.<br>Soon to be 0% as all scientists we know migrate to Gemini, Astra and overweight on open models." — KasianFranks [c:50984432]
> （译文：由于 Anthropic 这家公司正在故意妨碍最大的一群科学家——包括我们自己——去做与人类健康和生物学相关的发现、出于个人和商业利益，我们在 biomiv.com/lab 把 Anthropic 的使用比例从 80% 降到了 4%。<br>很快会降到 0%，因为我们认识的科学家都在迁往 Gemini、Astra，以及过度依赖开源模型。）

也有人指出这些退订帖背后的行业立场。

> "More OpenAI submarine propaganda. All of these companies are openly trying to monopolize all knowledge work including science. Fuck them.<br>These anti anthropic pieces all include the subtext that more AI is better. Perfect for AI companies!" — tehjoker [c:50984165]
> （译文：又是 OpenAI 的水下宣传。所有这些公司都明着要垄断包括科学在内的全部知识工作。去他妈的。<br>这些反 Anthropic 的稿子全都带着「AI 越多越好」的潜台词。对 AI 公司来说正合适！）

作者本人的回答只有一句。

> "Nah. I&#x27;m not an OpenAI shill. I want free intelligence." — v_e_r_n_e [c:50984182]
> （译文：才不是。我不是 OpenAI 的托儿。我要的是免费的智能。）

### 二、「你凭什么用别人的产品」——被误解的「特权」

评论区最先迎上来的，是一条完全反对的路子。

> "I don&#x27;t understand why people feel entitled to use somebody else&#x27;s product, run on somebody else&#x27;s computers, for absolutely any purpose they want.<br>I do get that if you wanted to use the product specifically for this, it&#x27;s obviously a deal breaker - but I don&#x27;t get the &quot;ideological&quot; opposition. It just seems like you want a product and no one is offering to sell it, and that&#x27;s sad but it doesn&#x27;t mean anyone did anything wrong." — handoflixue [c:50984240]
> （译文：我不明白为什么人们觉得自己有资格使用别人的产品、跑在别人的机器上，想用就用。<br>我理解，如果你非要拿这个产品干这件事，那当然无可调和——但我理解不了那种「意识形态」层面的反对。这看起来只是你想要一个产品，而没人愿意卖给你，这固然让人难过，但这不代表谁做错了什么。）

反驳来得很快，而且抓住了措辞里的破绽。

> "“Entitled”? It’s a paid service, declining the service is not an act of entitlement.<br>And “for absolutely any purpose they want” is disingenuous." — nathanfig [c:50984493]
> （译文：「有资格」？这是一项付费服务，终止使用不叫有资格。<br>而且「想用就用」这种说法本身也不诚实。）

情绪最足的一条把话说得更狠。

> "What entitlement? This is someone paying for a service, getting pissed off by the (changed) terms of that service, terminating the relationship, and saying &quot;fuck you&quot; on the way out.<br>What a bizarre statement. Anthropic is 100% &#x27;entitled&#x27; to be huge pricks and in fact, I hope they are, because I despise them and want them to fail.<br>Please, Anthropic, piss off more of your customers. Make your tokens an even worse value. I&#x27;m so here for it. Reward hack Claude so that he&#x27;s even more smarmy when he chides users for harsh language.  Do it." — samatman [c:50984508]
> （译文：什么有资格？这就是一个人在为一项服务付钱，被这项服务改了条款惹毛了，终止关系，出门的时候骂一句「去你的」。<br>多奇怪的说法。Anthropic 有 100% 的「资格」当个混蛋大全，我甚至希望他们真是——因为我恨他们，希望他们失败。<br>拜托了 Anthropic，再多气走一些客户。把你们的 token 卖得更不值。我举双手赞成。奖励黑客一下 Claude，让他在训斥用户措辞粗暴时更加油腔滑调。Do it。）

作者随后亲自下场，把这场争执的落点从「特权」拉到了「公平」。

> "Yeah, I understand this take and it&#x27;s quite reasonable on a surface level tbh. Actually, it&#x27;s why I held off on canceling so long even as my frustration with the &quot;silent nerfs&quot;, random refusals and holier-than-thou moralizing mounted.<br>Ultimately, though, it just doesn&#x27;t seem _fair_. Like, you wouldn&#x27;t prevent people from using one operating system to develop another, and force them back to pen and paper. Or say, &quot;You can&#x27;t use our printing press to print papers marketing your own press&quot;. You might want to – it makes good business sense – but just rubs me enough of the wrong way that I&#x27;m out.<br>Doesn&#x27;t have to be logical, and I certainly don&#x27;t feel entitled. But I&#x27;m annoyed." — v_e_r_n_e [c:50984266]
> （译文：是的，我理解这个说法，表面上它确实相当合理。其实也正因如此，即使我对「悄悄削弱」、随机拒绝和那套自命清高的说教越来越不满，我还是很久之后才取消订阅。<br>但说到底，它就是不公平。你不会阻止别人用一套操作系统去开发另一套，然后逼他们回去用纸笔。也不会说「你不能用我们的印刷机来印一篇鼓吹我们印刷机的文章」。你当然可以这么做——这在商业上说得通——但它就是让我别扭到不行，所以我走了。<br>这件事不必合乎逻辑，我也绝不觉得自己有什么特权。但我不爽。）

### 三、「规则给你们，许可证给我」

紧接着是这场讨论里被重复得最多的一句政治学。

> "It&#x27;s the &quot;Rules for thee, license for me&quot; hypocrisy of it.<br>Once Anthropic starts down that path, users have no idea what future whims may kill their projects." — TheOtherHobbes [c:50984533]
> （译文：问题就在这份「规则给你们，许可证给我」的虚伪。<br>一旦 Anthropic 走上这条路，用户根本不知道未来他们哪一次随心所欲的决定会把自己的项目弄死。）

于是有人把这把刀反手递了回去：训练数据也是别人的。

> "&gt; why people feel entitled to use somebody else&#x27;s product, run on somebody else&#x27;s computers, for absolutely any purpose they want<br>We could ask the same question about why those training LLMs feel entitled to use hundreds of millions of other people&#x27;s products on their computers for absolutely any purpose they want. There&#x27;s a real argument fair use never covered training and it gets worse with training at scale, and that&#x27;s before we get to all the other social contract assumptions that are now in play but no one had to examine before because it wasn&#x27;t possible to break them.<br>We could ask why so many businesses seem to be happy to bait the hook of habit with wide open fields of capability at low costs, and then ratchet down capability and increase costs, and wonder why people resent it.<br>Projecting one&#x27;s business as an avatar of the future is all fun and games until it turns out cultivating an optimistic vision comes with expectations to uphold, and cultivating a <i>pessimistic</i> vision comes with expectations that you&#x27;ll work to mitigate problems.<br>And if it turns out when the chips are down the business is all about capital and control, well, people are going to have feelings about that, especially those who see the world in terms of obligations which go beyond that.  Business incentives have been one of the original superintelligence alignment problems for hundreds of years.<br><a href="https:&#x2F;&#x2F;omniorthogonal.blogspot.com&#x2F;2013&#x2F;02&#x2F;hostile-ai-youre-soaking-in-it.html" rel="nofollow">https:&#x2F;&#x2F;omniorthogonal.blogspot.com&#x2F;2013&#x2F;02&#x2F;hostile-ai-youre...</a>" — wwweston [c:50984558]
> （译文：> 为什么人们觉得自己有资格使用别人的产品、跑在别人的机器上，想用就用<br>我们同样可以问：为什么那些训练大模型的人觉得自己有资格在几亿别人的产品和别人的机器上、为任何目的使用它们？「合理使用」从来就没覆盖过训练这件事，而规模越大问题越糟——这还没算上那些如今生效、当年因为做不到所以没人审视过的社会契约假设。<br>我们也可以问：为什么这么多企业乐于先用极低成本、大开方便之门的能力把用户钓上瘾，然后再一点点收紧能力、提高价格，然后困惑于人们为什么会有怨气。<br>把自己的生意当成未来的化身去投射，固然好玩，可一旦你培养的是乐观的图景，人们就会期待你兑现；培养的是悲观的图景，人们就会期待你去缓解问题。<br>而如果真到了紧要关头，生意的本质就是资本和控制，那么人们就会有情绪，尤其是那些用超出账单的义务来看世界的人。企业激励与人类智能的激励对齐，是几百年来最老的问题之一。<br>（链接））

thread 2 里有人把账算到了训练数据这一层——用私人聊天做训练。

> "Please also add that it&#x27;s training their models with private chats. I&#x27;ve ran couple of experiments and I&#x27;m sure it has been included some data from a dataset I uploaded. I e-mailed some people and &quot;while your settings clearly show that you&#x27;re not allowing training on your chats, we do have systems in place that allow data retention for policy reasons. Therefore, we cannot be sure if your data has been part of one of our enhancement training.&quot;<br>I&#x27;ve already blacklisted Claude Crawler." — serhack_ [c:50970654] [thread 2]
> （译文：也请补上这一条：他们在用你的私人聊天记录训练模型。我做过几次实验，我确定我上传的数据集里有一部分被用了。我给一些人发了邮件，他们说「虽然你的设置明确显示你不允许用聊天记录训练，但我们出于政策原因确实有数据保留的系统，因此我们无法确定你的数据有没有成为我们某次强化训练的一部分」。<br>我已经把 Claude Crawler 加进黑名单了。）

### 四、枪支类比的两半

讨论里出现频率最高的一个反问来自 rgmerk，他用了一个所有人都不喜欢的类比。

> "This will probably start a flame war but I’m going to say it anyway - this sounds like an American gun enthusiast being outraged at the prospect of restrictions on their AR-15.<br>Yeah, some of this is attempting to protect their commercial patch (like every dominant tech provider since IBM has done) but there are also genuine public policy reasons not to let everyone loose with unrestricted frontier models, and in the absence of an administration who is prepared to even consider some kind of legislative framework for this companies are making their own decisions." — rgmerk [c:50984512]
> （译文：这大概会引燃一场火焰战，但我还是要说——这听起来就像一个美国枪支爱好者在抗议别人要限制他的 AR-15。<br>是的，其中一部分确实是在保护自己的商业地盘（就像 IBM 以来每个占主导地位的科技公司都做过的那样），但也存在真实的公共政策理由，不该让所有人都拿着不受限制的前沿模型乱跑；而在没有任何一届政府愿意认真考虑给这些公司立一套法律框架的情况下，他们只好自己做决定。）

立刻有人指出，换个词，这个类比就站不住了。

> "If you pick &quot;guns&quot; it makes it sound more reasonable. If you instead say &quot;It&#x27;s like an american free-speech enthusiast outraged that libraries aren&#x27;t allowing you to check out books about training AI models&quot;, the outrage suddenly sounds more reasonable.<br>Like, the restrictions on &quot;how do I make a nuke&quot; or &quot;bioweapon&quot; or &quot;gun&quot; do sound reasonable. The author is complaining about restrictions on asking claude &quot;how do I run Qwen on my nvidia GPU&quot;, or &quot;how do I train a small model to classify my financial statements&quot;, which are quite clearly not guns." — TheDong [c:50984591]
> （译文：你选「枪」这个说法，它听起来就更合理了。可你要是说「这就像一个美国言论自由爱好者在抗议图书馆不让他借阅关于训练 AI 模型的书」，这愤怒听起来就合理多了。<br>像「怎么造核弹」「生物武器」「枪」这类限制，听起来确实合理。而作者抱怨被限制的，是「我怎么在我的 Nvidia GPU 上跑 Qwen」「我怎么训练一个小模型来分类我的财报」——这些显然不是枪。）

于是这条线被推到了荒诞的终点。

> "Yeah, if we let everyone loose with AI maybe the community would figure out ways to keep everything secure in the long term and we&#x27;d eliminate security weaknesses in all the software. Then imagine how boring things would be. Much better if we restrict the models so only criminals have them and they use them against everyone who is playing whack-a-mole until the end of time. Or better yet, let&#x27;s elect Dario grand supermaster leader of the universe and give him all of our infrastructure to manage himself and we can live off Dario stamps. Don&#x27;t forget guys, linear algebra is AR-15s." — nullbio [c:50984937]
> （译文：对，如果让所有人都随便玩 AI，也许社区自己会想办法把软件的安全做扎实、把所有软件的安全弱点都消灭掉。那多无聊。更好的做法是把模型限制住，让只有犯罪分子拿到，然后让他们对着所有玩打地鼠游戏的人打一辈子。或者更好——我们把 Dario 选为宇宙至高统治者，把全部基础设施交给他管理，我们靠印 Dario 邮票生活。别忘了各位，线性代数就是 AR-15。）

### 五、逃走的成本单：$115,000 和 200 度电

退订容易，换掉基础设施难。作者晒出的机架是这场讨论里最硬的一块论据。

> "I&#x27;m building a computer to serve local models. [1] Right now it hosts 4 RTX PRO 6000 Max-Q cards, and I have four more sitting in the closet. Currently, it is serving DS4.1 Flash 1214 in TP=4 on NVIDIA Flare at ~500 tok&#x2F;s per stream, 1M context.<br>Before that, I had compiled a looped version of 1017 [2] that scored better. I experimented with looping 1214 as well, but surprisingly scores didn&#x27;t increase at all in the way 1017 did. Makes me suspect they were playing with looping themselves.<br>[1] <a href="https:&#x2F;&#x2F;verne.sh&#x2F;8x-rtx-pro-6000-rig&#x2F;" rel="nofollow">https:&#x2F;&#x2F;verne.sh&#x2F;8x-rtx-pro-6000-rig&#x2F;</a><br>[2] <a href="https:&#x2F;&#x2F;verne.sh&#x2F;looped-deepseek-v41-flare&#x2F;" rel="nofollow">https:&#x2F;&#x2F;verne.sh&#x2F;looped-deepseek-v41-flare&#x2F;</a>" — v_e_r_n_e [c:50984764]
> （译文：我在造一台用来跑本地模型的机器。[1] 现在它装着 4 张 RTX PRO 6000 Max-Q 卡，柜子里还躺着另外四张。目前它用 NVIDIA Flare 以 TP=4 跑 DS4.1 Flash 1214，单流约 500 tok/s、上下文 1M。<br>在那之前，我编译过一个 1017 的 looped 版本，分数更高。我也试过往 1214 上加 loop，分数却没有像 1017 那样涨上去。这让我怀疑他们自己就在对 loop 做手脚。<br>[1]（链接）<br>[2]（链接））

账单部分则是一串让人无法反驳的数字。

> "I paid $10,600 for each GPU, and I bought 8 of them. RAM wasn&#x27;t cheap either. The whole system was around ~$115k USD. Plus insurance, which was $1400 for the year for $150k of coverage (I anticipate GPU value to continue rising).<br>I&#x27;ll probably consume 200 kWh&#x2F;mo, give or take. Maybe $90&#x2F;mo for power?<br>This is overkill, of course – you don&#x27;t need anything close to this to run local AI. But I invested because I saw the writing on the wall. And boy am I glad I did. The same GPUs now cost around $16,000 a piece...<br><a href="https:&#x2F;&#x2F;verne.sh&#x2F;about&#x2F;" rel="nofollow">https:&#x2F;&#x2F;verne.sh&#x2F;about&#x2F;</a>" — v_e_r_n_e [c:50984881]
> （译文：每张 GPU 我花了 $10,600，一共买了 8 张。内存也不便宜。整套系统大约 $115k。还要算保险，一年 $1,400，保额 $150k（我预计 GPU 的价格还会继续涨）。<br>我大概每月要用 200 度电，电费差不多 $90/月？<br>当然这是过剩配置——跑本地 AI 你根本不需要这个级别。但我投了，因为我看到了墙上的字。还好我投了。同样的 GPU 现在要 $16,000 一张……<br>（链接））

围观者的反应很直接。

> "You paid $115,000 + $90&#x2F;mo to spite Anthropic? I&#x27;m not sure many people would make that trade." — otterley [c:50984924]
> （译文：你花了 $115,000 外加每月 $90，就为了给 Anthropic 添堵？我不确定有多少人会做这种交换。）

> "No, I bought this system early this year. I don&#x27;t think this is the worst it&#x27;s going to get..." — v_e_r_n_e [c:50984938]
> （译文：不，我今年年初就买了这套机器。我不认为这会是最糟的时候……）

同一区里有人给出了便宜得多的路线。

> "I&#x27;m using 2x DGX Spark with <a href="https:&#x2F;&#x2F;github.com&#x2F;fly9i&#x2F;spark-engine" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;fly9i&#x2F;spark-engine</a> to run the full version of DeepSeek 4.1 Flash 1214. I get very similar results to Opus 5.5 from it. I get 60 tokens&#x2F;second, which is usable and about what Opus 5 used to give from the Anthropic API.<br>Still not cheap, but nowhere near the cost of the much faster RTX 6000 setup." — bashtoni [c:50985085]
> （译文：我用 2 台 DGX Spark 加上 spark-engine，跑完整版的 DeepSeek 4.1 Flash 1214。我拿到的结果和 Opus 5.5 很接近。速度是每秒 60 个 token，能用，和 Opus 5 之前通过 Anthropic API 给我的速度差不多。<br>还是不便宜，但比那套快得多的 RTX 6000 便宜太多。）

而 thread 3 里的答案是时间。

> "We need lots of VRAM and GPU availability to do that. Without hosting the models ourselves, we cannot de-Claude. It needs 6-10 years for this to happen." — system2 [c:50969595] [thread 3]
> （译文：我们需要大量显存和 GPU 供应才做得到。不把模型自己托管起来，我们就去不掉 Claude。这需要 6 到 10 年。）

### 六、替代方案清单：harness、DeepSeek、Mistral 和被卸掉护栏的模型

> "Pi, Opencode, zot, deepseek-harness, all sorts.<br>(Opencode looks like maybe it is the one that is philosophically closest to Claude, I think?)<br>You&#x27;re going to spend more time thinking about which tools you want, how to configure them, etc., but it&#x27;s worth it." — dofm [c:50984560]
> （译文：Pi、Opencode、zot、deepseek-harness，各种各样。<br>（我猜 Opencode 可能是哲学上最接近 Claude 的那个？）<br>你会花更多时间去想该用哪些工具、怎么配置它们等等，但值得。）

> "If you like Claude Code you can keep using it.  It&#x27;s a great match for DeepSeek 4.1 Flash 1214." — CamperBob2 [c:50984499]
> （译文：如果你喜欢 Claude Code，可以继续用。它跟 DeepSeek 4.1 Flash 1214 绝配。）

> "Is there that much more friction? If I use some kind of a harness or a tool, it usually has a place where you put your endpoint URL and API token, and you just point that to your local llama.cpp instance. Even Claude Code can use a custom local endpoint. Sure, it’s a might more set up than installing Claude Code and logging in, but it’s not super difficult. Really the biggest issue is that the hardware needed is quite expensive." — Hamuko [c:50975338] [thread 2]
> （译文：真的多出那么多摩擦吗？如果我用某种 harness 或工具，通常都有地方填 endpoint URL 和 API token，你把它指到你本地的 llama.cpp 实例就行。就连 Claude Code 也能用自定义的本地 endpoint。是的，比装 Claude Code 再登录麻烦一点，但也没多难。真正的大问题一直是硬件太贵。）

还有更直接的一类方案：把模型的护栏本身拆掉。

> "You can self host Qwen models that have been abliterated." — jhonof [c:50984502]
> （译文：你可以自托管被 abliterate（去掉拒答对齐）过的 Qwen 模型。）

> "Answering the shit Claude refuses to." — vulture916 [c:50984984]
> （译文：用来回答 Claude 拒绝回答的那些问题。）

thread 3 里则是一份朴素的账：换一家更便宜，质量没差。

> "I switched from Claude Opus&#x2F;Fable 100$&#x2F;month to Mistral 15&#x2F;month about a month ago. Technically those models are open, but I lack the hardware to host them.<br>I didn&#x27;t experience any difference in quality or speed for coding in Rust, Python, TypeScript and DevOps and SysOps operations.<br>Mistral is significantly better with writing text humans actually like to read." — FabCH [c:50969776] [thread 3]
> （译文：一个月前我从 Claude Opus／Fable 每月 100 美元换到了 Mistral 每月 15 美元。那些模型技术上算是开放的，但我没有硬件自托管。<br>在 Rust、Python、TypeScript 以及 DevOps 和 SysOps 的活儿上，我没感觉到质量或速度有任何差别。<br>而且 Mistral 写出来的文字，明显更讨人喜欢。）

> "On moderate inspection, OpenAI  is considerably less obnoxious.<br>If I were running a big, serious company and putting serious data through LLMs, two providers would be <i>by far</i> at the top of the list: Amazon Bedrock and Cloudflare.  Both providers offer genuinely reasonable terms without needing to negotiate.<br>Anthropic appears to not offer acceptable terms to any size customer." — amluto [c:50969925] [thread 3]
> （译文：粗略看下来，OpenAI 要少讨人厌得多。<br>如果我运营一家大公司、拿正经数据喂模型，我的首选会是这两家：Amazon Bedrock 和 Cloudflare。两家的条款都相当合理，不用反复谈判。<br>Anthropic 好像对任何规模的客户都不给可接受的条款。）

### 七、这场抵制到底算不算数

反对退订的一方，给出的往往是最冷静的那种判断。

> "The hate campaign against Anthropic is a great marketing opportunity for them. They don&#x27;t really care if a million nerds dislike them, they&#x27;re signaling to the managerial and finance class that they&#x27;re building a monopoly. The finance guys won&#x27;t stop investing, and CTOs aren&#x27;t going to stop purchasing tokens. I hate them too, but this reaction is exactly what they intended." — Humans [c:50984574]
> （译文：针对 Anthropic 的这场仇恨运动对他们来说是绝佳的营销机会。他们根本不在乎一百万个 nerd 讨厌他们，他们是在向管理层和金融圈示意：我们要建垄断。投资人不会停止投，CTO 也不会停止买 token。我同样恨他们，但这个反应正是他们想要的结果。）

thread 2 里的数据一端是运动规模，一端是几乎不动的估值。

> "The &quot;Boycott Anthropic&quot; movement on X.com right how is HUGE.<br>It&#x27;s sad to see it happen, only because Anthropic had such potential to keep helping the world innovate; but by trying to sabotage all AI Research from now on they&#x27;re really shooting themselves in the foot, attacking their [formerly] greatest advocates --and so they probably deserve whatever loss of market share this causes, including their bankruptcy if the anti-Ant sentiment continues to snowball." — quantadev [c:50970728] [thread 2]
> （译文：X.com 上「抵制 Anthropic」的运动现在规模很大。<br>看到这件事挺让人难过的，只是因为 Anthropic 本来有极大潜力继续帮助世界创新；但既然他们从现在起要破坏所有 AI 研究，那就是在朝自己的脚开枪，攻击他们（曾经）最坚定的支持者——所以他们大概活该承受由此造成的市场份额流失，包括如果反 Anthropic 的情绪继续滚雪球的话，连破产也是他们应得的。）

> "I am sure that it will amount to nothing, just like the &quot;quiet resignation&quot; during COVID.<br>ANT is way up. Vast majority of people don&#x27;t care, and don&#x27;t want to care. They just want to generate another meme video of a cat." — baal80spam [c:50970812] [thread 2]
> （译文：我敢肯定这什么都不会改变，就像新冠期间的「安静辞职」一样。<br>ANT 的股价还在涨。绝大多数人不在乎，也不想在乎。他们只想再生成一个猫咪梗视频。）

> "Let’s not pretend to have scruples all of a sudden. People are just going to rationalize flocking to Gemini and OpenAI. Let’s face it. There are a lot of us that would rather kiss the ring of whoever’s on top than compromise. (And yes, I’m aware that you don’t see open weight models as a compromise anymore.)" — xlbuttplug2 [c:50971420] [thread 2]
> （译文：别假装大家突然就有原则了。人们只会给自己找理由，一窝蜂涌向 Gemini 和 OpenAI。面对现实吧：我们当中有很多人更愿意去亲吻现在赢家的戒指，而不是做出让步。（当然，我意识到你已经不把开源权重模型当成一种妥协了。））

> "What is the solution? Anthropic is now worth over two trillion dollars. They pretty much have the unlimited resource. Legislators across the aisle seem to be aligned with them. Government policy is aligned with them. Geopolitics also seems to be favoring their position. How much effect individual actions like canceling a subscription is going to have?<br>I know it is a depressing take. While Enterprises are spending hundreds of thousands of dollars on the subscription, cancellation of personal subscriptions seems like a drop in the bucket. Irony is that even though we as the tech people may cancel our personal subscription, we will ultimately end up using the same technology in our day job.<br>Would it be possible start a truly open frontier AI company at this moment in time? One major concern that I have about Anthropic is that they don&#x27;t seem to engage with public in an open two-way discussion." — thepace [c:50970898] [thread 2]
> （译文：那解法是什么？Anthropic 现在市值超过两万亿美元。他们几乎有无限的资源。两党的立法者似乎都和他们站在一起。政府政策和他们站在一起。地缘政治似乎也偏向他们。那个人为取消一个订阅能有多大作用？<br>我知道这是个让人沮丧的判断。企业一栏一栏地在花几十万订，而个人退订只是九牛一毛。讽刺的是，我们这些技术人哪怕退了个人订阅，最后上班还是会用到同样的技术。<br>此时此刻还可能开一家真正开放的前沿 AI 公司吗？我对 Anthropic 最大的疑虑之一，是他们似乎从不和公众进行开放的双向讨论。）

同一区里，另一派认为 Anthropic 自己也知道护城河不深。

> "Their moat is thin and if revenue growth ever slows below single digit growth per month their business model is cooked. Don&#x27;t underestimate how fragile everything is. These things only became viable seven or eight months ago and while the growth has been unprecedented it would be foolish to think this will be the final shape of the industry. Indeed, the sheer scramble to get some sort of regulatory lock-in has got to be some signal Anthropic realizes how precarious their position is. And Congress moves sloooooooowly....." — CoolestBeans [c:50971284] [thread 2]
> （译文：他们的护城河很浅，只要收入增长一旦降到每月个位数，商业模式就完了。别低估这里面的脆弱性。这些东西也就七八个月前才变得可行，虽然增长史无前例，但认为这就是行业最终形态是很愚蠢的。事实上，那种拼命去抢某种监管锁定的手忙脚乱，本身就是信号：Anthropic 意识到自己的位置有多不稳。而且国会走得慢得要死……）

> "Seems like the panicked actions of someone who realizes just how shallow their moat is.<br>Maybe it&#x27;s not that hard to train a SOTA model." — wyldfire [c:50984495]
> （译文：这看起来像是一个意识到自己护城河有多浅的人的慌乱之举。<br>也许训练一个 SOTA 模型没那么难。）

而「谁来接盘」这个问题上，thread 2 里出现了一场几乎要吵起来的分歧：一派把中国模型当作必要的制衡力量，另一派认为这会把问题换成一个更糟的对手。

> "I said this in another comment, but it bears repetition verbatim here:<br>There are other interests behind the Chinese models, of course, but I cannot stress enough the importance of their role as a counterweight and a foil.<br>It is absolutely vital that closed American AI companies not have exclusive monopoly on the direction of possibility. Think of what happened to the American working class once the USSR ceased to represent a credible competing model (regardless of its comparative merits)!" — abalashov [c:50972219] [thread 2]
> （译文：我在另一条评论里说过这话，这里再逐字重复一遍：<br>当然，中国模型背后有别的利益，但我再怎么强调它们作为制衡者和对手盘的重要性都不为过。<br>封闭的美国 AI 公司绝对不能独占「可能性方向」的垄断。想想苏联不再代表一个可信的竞争模型之后，美国工人阶级发生了什么（不论那个模型本身优劣如何）！）

> "So presumably you don&#x27;t agree with this websites critiques of Claude.<br>You&#x27;re right that U.S. companies shouldn&#x27;t be allowed to monopolize the space. But that doesn&#x27;t make the likes of Deepseek and Kimi the solution. I would rather the world suffer complete U.S. hegemony with all its very significant flaws than be carefully checked and balanced by an authoritarion rival." — glenstein [c:50972929] [thread 2]
> （译文：所以你大概并不同意这个网站对 Claude 的批评。<br>你说得对，美国公司不该垄断这个领域。但这并不意味着 DeepSeek 和 Kimi 之类就是解法。我宁愿让这个世界承受完整的美国霸权及其一切重大缺陷，也不愿被一个威权式的对手仔细制衡。）

> "I would not, and disagree with you -- if those are the two options.<br>I certainly agree with this web site&#x27;s critique of Claude, as best as I understand it." — abalashov [c:50973625] [thread 2]
> （译文：如果只有那两个选项，那我当然不同意，而且是有分歧地不同意。<br>就我目前的理解而言，这个网站对 Claude 的批评我完全同意。）

还有更结构性的方案：干脆让实验室不碰硬件。

> "We need rules that forbid AI labs to sell inference and own inference&#x2F;training related hw.<br>We need separate companies that own the hw and infrastructure but are not allowed to do training!<br>The only thing that AI labs must be allowed to do to make money is lease (without any restriction) the model usage to the infra companies." — vb-8448 [c:50970841] [thread 2]
> （译文：我们需要规则，禁止 AI 实验室既卖推理服务又拥有推理／训练相关的硬件。<br>我们需要独立的公司来拥有硬件和基础设施，但不允许它们做训练！<br>AI 实验室唯一被允许的赚钱方式，就是把模型使用权（不受任何限制）租给基础设施公司。）

### 八、更深的那道裂缝：别把思考外包

退订信的作者，其实并不确定自己是不是「对」。

> "Reading your comment makes me want to cry a little bit. I wish we could use Claude to build better open source software, and AI, but I don&#x27;t trust it to. It&#x27;s weird, I did NOT expect such an emotional response and I&#x27;m a little embarrassed by it, but I guess I did form some kind of parasocial relationship with the AI. Either that, or I&#x27;m mourning the death of intellectual freedom.<br>Edit: on second thought, there is a genuine experience of betrayal I&#x27;m having that I think is driving my vehement rejection of Claude." — v_e_r_n_e [c:50984331]
> （译文：读你的评论让我有点想哭。我本希望我们能用 Claude 去做出更好的开源软件、更好的 AI，可我不信任它去做这件事。说来奇怪，我完全没想到自己会有这么强烈的情绪反应，也有点不好意思——但我大概确实和这个 AI 形成了某种拟社会关系。或者，我在哀悼智识自由的死亡。<br>补充：再想想，我觉得自己确实有一种被背叛的体验，而这正是我强烈拒绝 Claude 的驱动力。）

实用主义的回帖看起来更冷，也更诚实。

> "It&#x27;s convenient, so I&#x27;m just using it and will use it. So many huge companies do the same things.<br>I&#x27;m an open source geek myself, but believing in open source I just will use Claude to build better open source software. It&#x27;s fine by me though there are still many trade-off (and where aren&#x27;t?)." — tym83 [c:50984318]
> （译文：它方便，所以我就在用，也会继续用。太多大公司都干同样的事。<br>我自己是个开源极客，但既然信开源，我就继续用 Claude 去开发更好的开源软件。对我来说没问题，虽然这里面还有很多取舍（而且哪里没有取舍呢？）。）

> "20 years ago I left Windows for Linux. It was a real alternatives and it was amazingly cool adventure." — tym83 [c:50984431]
> （译文：二十年前我从 Windows 换到了 Linux。那是一个真正的替代品，而且是一段非常酷的冒险。）

而在讨论的最深处，有人把问题换了个问法：这不是「用谁的模型」，是「要不要外包思考」。

> "&gt; I&#x27;m not giving a single Silicon Valley corporation permission to decide what I&#x27;m allowed to talk or think about at their whims.<br>I don&#x27;t know. I don&#x27;t care about the &quot;single Silicon Valley corporation&quot; part of the sentence. For me, I don&#x27;t want to give any other entity this permission. But ditching Claude for Qwen doesn&#x27;t really change the calculus on that: if you&#x27;re trading off which AI model you&#x27;re going to outsource your talking and thinking to, you&#x27;ve already lost." — CGamesPlay [c:50984460]
> （译文：> 我不给任何一家硅谷公司权限，让它们随心所欲地决定我该谈论什么、该想什么<br>我不知道。我也不在乎「一家硅谷公司」这个说法。对我来说，我是不想给任何别的实体这种权限。但把 Claude 换成 Qwen，其实并没有改变这个账：如果你开始比较该把「说话和思考」外包给哪个模型，那你已经输了。）

> "I&#x27;m nearly certain their suggestion in their comment is that you do your own thinking, i.e., with your brain.<br>(That is, the suggestion is to stop outsourcing your thinking to a model … since it isn&#x27;t really your thinking, at that point, regardless of <i>whose</i> model it is.)" — deathanatos [c:50984497]
> （译文：他们的评论给出的建议，我几乎可以肯定就是：你自己动脑子想。<br>（也就是说，建议是别再把思考外包给模型——因为到那时那本来就不是你的思考了，无论那是谁的模型。）

同一条线还有更彻底的一版。

> "Dont use AI or use it very minimally, take a second to look around your own social circle and ask yourself if the AI maxxies are doing that much better than the rest.<br>I can point to a singular person who AI has given superpowers for, but they were superhuman before AI. Everyone else I know is delusionaly building the same thing everyone else is, creatively joining a hivemind. <br>(literally, try to take note what people are doing with AI.. They are all doing the same things, I suspect their creativity hae been hijacked).<br>In the last year I used AI more than ever before and deskilled more than ever before. I certainly learned to less than any year before, probably regressed overall despite working more than ever.<br>My bet is the people who lean into AI heavy are going to be incredibly nerfed compared to those who didnt use it to think for them but continued to push themselves hard.<br>Everyone thinks they&#x27;re the person who has superpowers from AI, but those aren&#x27;t your superpowers, and there&#x27;s nothing special about being able to use an AI. You will become middle of the bell curve. I could teach a 15 year old to do what most people do with AI in a weekend.<br>Think about the kids in math class who cheated on their tests with calculators, and the kid who worked hard and could do it without the cheats. Whos doing better in life now? An llm isn&#x27;t that much different than a calculator, they are useful but knowing how to use it isn&#x27;t special." — Humans [c:50984688]
> （译文：别用 AI，或者少用。先看看你自己的社交圈，问问那些 AI 吹捧者是不是真的比其他人强那么多。<br>我能指出一个被 AI 给了「超能力」的人，但在 AI 之前他就已经是超人了。我认识的其他人都在做跟所有人一样的东西，创意上并进了蜂群。<br>（说真的，留意一下人们拿 AI 都在干什么……大家干的都是同样的事，我怀疑他们的创造力已经被劫持了。）<br>过去一年我用 AI 比以往任何时候都多，技能退化也比以往任何时候都厉害。我学到的比任何一年都少，可能整体上是在退化，尽管工作时间比以往更多。<br>我的判断是，重度依赖 AI 的人，相比那些不把思考外包、继续死磕自己的人，将来会被削弱得多。<br>每个人都以为自己是那个从 AI 获得超能力的人，但那些不是你的超能力，会用 AI 本身没什么特别的。你只会变成正态分布的中间。我一个周末就能教会一个 15 岁小孩做出大多数人和 AI 一起做的事。<br>想想数学课上用计算器作弊的孩子，和那个不用作弊、靠硬学学会的孩子，现在谁过得好？LLM 和计算器没那么不同——它们有用，但会用它们并不特别。）

而对那些把前沿模型用在正经研究上的人，感受完全不同。

> "Some of us are using frontier models not to do hobby projects, though there is nothing wrong with that, but to tackle unsolved and previously unsolvable problems. Things we’ve spent our lives dreaming of doing but could previously, for love or money. Now we are feeling rug-pulled. The future is for Anthropic only, not plebs like you and me." — adastra22 [c:50984749]
> （译文：我们有些人用前沿模型不是为了做业余项目（这没什么不对），而是为了攻克那些无解、或者过去不管花多少钱都解不了的问题——那些我们花了一辈子梦想去做的事。现在我们感觉被人从地毯下抽走了。未来只属于 Anthropic，不属于你我这样的平头百姓。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 退订理由是「不许做研究」 | v_e_r_n_e | 一直信开源模型和私有推理，连小模型也被禁 |
| 列出被卡的领域 | rudedogg | 生物、安全、密码学、ML/AI 都在射程内 |
| 实验室下调用量 | KasianFranks | biomiv 从 80% 降到 4%，很快到 0% |
| 不要 OpenAI 托儿 | v_e_r_n_e | 我要的是免费的智能 |
| 退订是「特权」？ | handoflixue | 别人有权决定卖不卖，不等于谁做错了 |
| 付费用户不算有特权 | nathanfig | 这是付费服务，终止服务不叫特权 |
| 条款变了就解约 | samatman | 我巴不得 Anthropic 把更多人赶走 |
| 核心是「不公平」 | v_e_r_n_e | 不让你用我的印刷机印鼓吹我的文章 |
| 规则双标 | TheOtherHobbes | 你们守规则，我拿许可证 |
| 反问训练数据 | wwweston | 训练方凭什么用几亿人的作品 |
| 私人聊天被拿去训练 | serhack_ | 我做了实验，数据确实被复现了 |
| 像枪支管制 | rgmerk | 也有真实的公共政策理由 |
| 换个词就不成立 | TheDong | 抱怨被限的是「怎么在本地跑 Qwen」 |
| 讽刺收尾 | nullbio | 线性代数就是 AR-15 |
| 本地机架规格 | v_e_r_n_e | 8 张 6000、TP=4、500 tok/s、1M 上下文 |
| 逃走的账单 | v_e_r_n_e | $115k 硬件 + 每月 $90 电费 |
| 这笔交换不划算 | otterley | 多少人愿意花 $115k 出气 |
| 便宜替代路线 | bashtoni | 2 台 DGX Spark，60 tok/s，接近 Opus 5.5 |
| 去 Claude 还要 6 到 10 年 | system2 | 瓶颈是显存和 GPU 供应 |
| harness 可以换 | dofm | pi、opencode、zot、deepseek-harness |
| Claude Code 不用扔 | CamperBob2 | 配 DeepSeek 4.1 Flash 1214 正好 |
| 本地端点可行 | Hamuko | 改个 endpoint 指向 llama.cpp |
| 卸掉护栏的模型 | jhonof | 可以自托管 abliterated 的 Qwen |
| 降级订阅 | FabCH | $100 的 Opus/Fable 换 $15 的 Mistral |
| 供应商排序 | amluto | Bedrock 和 Cloudflare 首选，Anthropic 没人受得了 |
| 抵制是营销机会 | Humans | 他们正要向金融圈证明自己在建垄断 |
| X 上抵制很大 | quantadev | 移动到 Gemini/OpenAI 更糟 |
| 绝大多数人不在乎 | baal80spam | 他们只想生成猫咪梗视频 |
| 换过去只是换个东家 | xlbuttplug2 | 人们会找理由涌向赢的那家 |
| 个人退订是九牛一毛 | thepace | 两万亿美元市值，个人订阅算不了什么 |
| 护城河很浅 | CoolestBeans | 增长掉到个位数商业模式就完了 |
| 拆分所有权 | vb-8448 | 实验室只能租模型，不能自持硬件 |
| 中国模型是制衡 | abalashov | 不能让美国公司独占可能性方向 |
| 宁可美国霸权 | glenstein | 不要一个威权式的对手 |
| 决裂的私人理由 | v_e_r_n_e | 我在哀悼智识自由的死亡 |
| 实用主义继续用 | tym83 | 二十年前离开 Windows 的人也会继续用 |
| 别外包思考 | CGamesPlay | 开始比哪家模型，你就已经输了 |
| 用自己的脑子 | deathanatos | 停止把思考外包给模型 |
| AI 会让人退化 | Humans | LLM 和计算器差不多，会用不特别 |
| 感觉被抽走地毯 | adastra22 | 未来不属于平头百姓 |

## 总体情绪

这封退订信最狠的地方不在「我不用了」，而在它附带的账：$5,945.90 是过去，$115k 是未来。这场讨论的分歧从一开始就落在两笔账之间——一边算的是「Anthropic 凭什么定义我能不能研究」，另一边算的是「我要付出多少才能不再看他们的脸色」。而两边算完都指向同一个事实：模型正在从产品变成基础设施，一旦你把整个工作流押在别人的服务器和别人的规则上，你的项目寿命就不再由你决定。

支持 Anthropic 的人也不是没有逻辑：前沿能力扩散出去收不回来，芯片能管制、算法不能，这确实是真问题；评论区里那句「护城河很浅，掉到个位数增长就完了」同样是真话。反对者也不是纯粹的愤怒，他们指出的是同一件事的另一面——内部研究模型不受限，公开模型被削，而且这些限制随时可以扩大，你连申诉渠道都没有。于是一条讨论线在算迁移成本，另一条在起草法律，第三条在算电费。

最扎人的其实是作者自己那句「我在哀悼智识自由的死亡」。他不是被产品劝退的，是被一句公告伤了心；而留下来的那批人，一部分在算 $115k 的电费，一部分在做开源自托管，一部分在把思考收回自己的脑子。抵制到底有没有用，thread 2 里已经吵完了：X 上一场运动正在滚雪球，ANT 的股价还在涨，个人订阅相对于两万亿美元的市值是九牛一毛。

同一个晚上，同样的答案从三个方向被说出来：模型归谁管，不由模型自己决定。退掉的那 $5,945.90 只是投票，真正的投票是把下一次改规则的权力，从供应商手里抢回来。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Goodbye, Anthropic（主帖，612 分 / 282 条评论） | <https://news.ycombinator.com/item?id=50983207> |
| 2 | 作者博客：Goodbye, Anthropic（2026-12-20） | <https://verne.sh/goodbye-anthropic/> |
| 3 | Cancel Claude and Keep AI Research Open（thread 2，263 分 / 63 条评论） | <https://news.ycombinator.com/item?id=50970379> |
| 4 | Dump Claude：抵制登记页 | <https://dumpclaude.com/> |
| 5 | It's Time to Declaude（thread 3，190 分 / 11 条评论） | <https://news.ycombinator.com/item?id=50968602> |
| 6 | Anthropic 官方博客：Expanding our safeguards on AI research（2026-12-18） | <https://www.anthropic.com/news/expanding-safeguards-ai-research> |
| 7 | Sam McCandlish 的公告推文（触发退订的那条） | <https://x.com/sam_mccandlish/status/2134118897267728668> |
| 8 | 作者的 8 卡机架 | <https://verne.sh/8x-rtx-pro-6000-rig/> |
| 9 | looped DeepSeek v4.1 Flare 构建 | <https://verne.sh/looped-deepseek-v41-flare/> |
| 10 | 相关帖：Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code | <https://news.ycombinator.com/item?id=50968353> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 612 分 / 282 条评论，2026-12-21 04:28 UTC 入库 100 条；thread 2 为 263 分 / 63 条评论，入库 65 条；thread 3 为 190 分 / 11 条评论，入库 16 条）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中作者自述的金额与硬件规格（$5,945.90、8 张 RTX PRO 6000 Max-Q、每张 $10,600、整机约 $115k、保险 $1,400／年保额 $150k、每月 200 kWh 约 $90 电费、当前同款约 $16,000、TP=4 下约 500 tok/s、1M 上下文）来自主帖博客原文与作者在评论区的补充；thread 2 的七百万本盗版书、五百万本来自 BitTorrent、PyTorch/JAX、Forbes 估算的七位创始人 $163B 身家等条目来自 dumpclaude.com 页面原文；thread 3 的主帖为一条 X 帖子，正文抓取失败，其内容仅通过该帖评论呈现。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何国家、政策或企业的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
