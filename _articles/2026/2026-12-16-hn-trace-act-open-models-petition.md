---
layout: post
title: >-
  下载模型先报姓名国籍：TRACE Act 与开放权重请愿 — HN 讨论摘要
date: 2026-12-16
hn_id: 50913048
categories: [articles]
excerpt: >-
  TRACE Act 要求下载外国模型的人先交姓名、国籍、机构和电话，上传者还要交政府签发的身份证。
  三个同题帖子从条文、判例到请愿信吵成一团：真正的受益者不是执法者，
  是那些先拿到合规护城河的平台。
tagline: >-
  给模型办身份证，办事的是平台，被记下的是你。
---

> 来源：HN 讨论主帖 [We call upon Congress to protect open source and open-weight A.I.](https://news.ycombinator.com/item?id=50913048)（586 分，215 条评论；同一时刻列表快照记为 230 条），原文是 Open Intelligence Foundation 的公开信与请愿书 [Protect Open Models. Protect Free Speech. Protect American Innovation.](https://openintelligence.foundation/protect-open-models/)。本篇为 cluster 模式，聚合三条同题帖子：[主帖 50913048](https://news.ycombinator.com/item?id=50913048)（公开信，2026-12-16 00:36 UTC 发布，2026-12-16 05:40 UTC 入库，归档 100 条评论）、[Tell Congress: No ID Checks for Open Models](https://news.ycombinator.com/item?id=50892409)（OSAI Defense 的行动页，548 分 / 118 条评论，2026-12-14 16:32 UTC 发布，归档 108 条）、[Notes on the TRACE Act](https://news.ycombinator.com/item?id=50862859)（Neil Macintyre 的条文笔记，350 分 / 106 条评论，2026-12-12 05:16 UTC 发布，归档 110 条）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。主帖原文正文抓取受 8000 字符上限截断。

> ⚑ **地缘与政治背景**：本文涉及美国国会立法、游说与出口管制、美中 AI 竞争，以及「外国关注实体」清单等议题。引文中的法案编号、法条内容、罚则金额、GPU 份额与政治判断，均为原帖作者或评论者转述，本文未独立核实，不代表本项目立场。⚠ Review recommended.

## 原文概要

主帖是一份公开信加一张请愿表，发起方是 Open Intelligence Foundation。开头一句是「知识不是违禁品，代码是表达」，然后列出他们认为正在收紧的一串法案：Ban Artificial Superintelligence Act、SAFE AI Act、MONITOR Act、RSI Safety Act、半导体出口限制、Remote Access Security Act，以及商务部最近出台的规章。信里说这些条款合在一起，「对科学自由、竞争和技术自主构成了严重关切」。

被点名最多的是 TRACE Act（H.R. 11301）。按公开信的描述，它要求在线平台为上传或下载「指定外国来源的 AI 模型及其衍生品」的个人收集身份信息，平台要维护「用户身份与其访问过的模型之间的对应记录」。信里的类比比修辞都算克制：要求在读一本外国科学出版物、下载一本数学教材或一本编程手册之前先登记身份，为什么 AI 模型要区别对待。为了把这一点撑起来，公开信搬出了五个判例：`Lamont v. Postmaster General`（1965，最高法院推翻对接收外国政治出版物的行政登记要求）、`Bernstein v. U.S. Department of State`（1996）与 `Junger v. Daley`（2000，联邦法院承认源代码是受保护的表达）、`Sorrell v. IMS Health`（2011，最高法院承认创造与传播信息构成言论）、`McIntyre v. Ohio Elections Commission`（1995，最高法院确认匿名表达的重要性）。信里也承认法院尚未正面裁定模型权重的宪法地位。

最后是五条对国会的诉求：以现有形式否决 TRACE Act，删掉强制身份登记；保护第一修正案，包括「计算表达、智力隐私和匿名科学探究」；保护开源与开放权重模型，包括研究、修改、分发和独立运行合法获得的模型的自由；防止监管俘获；以及确保「以证据为基础、比例相称」的监管。信末附一张请愿表：填名字、身份、机构，邮箱只用于确认签名，公开展示里不出现邮箱，机构列出来只是标识，不代表背书。

另两条同题帖提供了更硬的细节。OSAI Defense 的行动页 [Tell Congress: No ID Checks for Open Models](https://osaidefense.org/campaigns/stop-the-trace-act/) 把 H.R. 11301 的条款摊开：2026 年 12 月 9 日由众议员 Josh Gottheimer 与 John Moolenaar 提出，托管受管辖模型的站点必须在放行下载前收集姓名、国家、机构，以及经过验证的邮箱与电话；上传受管辖模型的个人要交政府签发的身份证；管辖范围覆盖「受关注外国实体」的模型，以及由其微调、蒸馏、合并、量化而来的任何东西；商务部负责设定参数规模门槛，并且可以随时指定新的模型；站点要保留谁在何时下载了什么的记录，含日期、时间和 IP 地址；小型托管方和大托管方承担同等义务。页面上配有邮编查询议员电话与联系页、电话脚本、邮件模板和四条 talking points。Neil Macintyre 的 [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) 则逐条读法案文本，指出登记信息须在「用户账号最后一次被访问后两年」这一时点删除、参数门槛在法案里没有任何制定依据、除模型权重外还要登记特定国家的 agent loop 与 harness；他的结论是，这法案唯一的赢家是像 Hugging Face 这样的托管方——它们会拿到合规护城河，而学术机构、创业公司和做微调的个人研究者今天把权重放 FTP 站点就行，法案通过后则需要外包第三方来管身份记录。

## 讨论焦点

### 一、法案写了什么：条文、罚则，和那句「不禁止下载」

三个帖子的评论区里，第一个把法案原文翻出来的是 50892409 那条行动页讨论。开发者 zealous1 找到的正是把日常开发变成监管负担的那一条定义。

> "I pulled the full text of bill H.R. 11301 [0] (and OSAI summary [1]) and the part that breaks regular development work is this definition of &quot;derived from&quot;:<br>&gt; (8) Derived from.--The term &quot;derived from&quot;, with regard to a foundation model, means anything created by fine-tuning, distilling, merging, quantizing, or otherwise modifying the weights of a foundation model.<br>An increasing number of us are migrating away from calling just one big inference API at different parts of the stack in favor of fine-tuning, quantizing, and whatever else we can figure out... Clause (8) just turns regular development work into a massive regulatory burden.<br>Mandatory government ID checks so they can issue fines for up to $50k for platforms and $10k for people giving false info. IP-logging and compliance burdens for small community mirrors, quant hosts, etc, while literally nothing can regulate OpenFace and PirateFace." — zealous1 [c:50897160]
> （译文：我拉了 H.R. 11301 的法案全文（以及 OSAI 的摘要），真正让常规开发工作变得危险的就是这处「derived from」的定义：<br>（8）Derived from——就基础模型而言，「派生自」指的是任何通过微调、蒸馏、合并、量化或以其他方式修改基础模型权重而产生的成果。<br>越来越多的人正在放弃在技术栈的不同环节调用同一个大推理 API，转而去做微调、量化以及各种别的折腾……第（8）条把日常开发工作直接变成了沉重的监管负担。<br>强制的政府身份证核验，好让他们能开出最高 5 万美元的平台罚单和 1 万美元的虚假信息个人罚单。小型社区镜像站、量化托管站要背上记录 IP 与合规的负担，而 OpenFace 和 PirateFace 则是法律根本管不到的地方。）

罚则的具体数字是 5 万美元（平台）与 1 万美元（个人），这在评论区被反复引用。更关键的是另一条：法案自己写着「本条不得被解释为授权平台拒绝向合规用户提供服务」。律师 dragonwriter 把这句话拆开，指出它什么都没保证。

> "No, it says that the nothing in the bill <i>authorizes</i> blocking downloads to users when those users are in compliance with the law&#x27;s provisions. But this is meaningless, because a host <i>does not need additional authorization from this law</i> to block user downloads based in whole or in part that those downloads come within the record retentions and reporting requirements in the law" — dragonwriter [c:50863425]
> （译文：不对，它说的是「法案并不授权」在用户合规的前提下阻断其下载。但这句话毫无意义，因为托管方<i>并不需要这部法律给出额外授权</i>，就可以基于下载行为落入留存与上报要求这一点，全部或部分地阻断用户的下载；）

至于立法的理由本身，nathanfig 的追问最直接：

> "Yeah, I&#x27;m scratching my head trying to understand how this would &quot;stop Chinese hackers&quot; in any meaningful way.<br>My best-faith interpretation is that the bill&#x27;s authors see Chinese models as potentially carrying malware. But that would not explain why KYC for models&#x2F;harnesses and not for all software everywhere.<br>The justification seems very confused at best." — nathanfig [c:50869416]
> （译文：是，我实在想不通这怎么能在任何有意义的程度上「阻止中国黑客」。<br>我尽量往善意方向理解：法案作者认为中国模型可能携带恶意软件。但那样就解释不了为什么只对模型和 harness 做 KYC，而不对全世界的所有软件做。<br>这套说辞最多只能说非常混乱。）

### 二、公开信把问题推上宪法层面

公开信把 TRACE Act 摆在 `Lamont`、`Bernstein`、`Sorrell`、`McIntyre` 这条线上，评论区最激烈的回应恰恰不是宪法技术分析，而是一句更朴素的话。

> "We don&#x27;t make laws here for the purpose of making police investigations easier. We make laws to protect people, and those laws are limited by this silly little forgotten document called the US Constitution." — soulofmischief [c:50865078]
> （译文：我们这里立法不是为了给警方调查行方便。我们立法是为了保护人，而这些法律受限于那份被人遗忘的傻乎乎的小文件——美国宪法。）

另一条把第二修正案的老话搬了过来：

> "For a long time, 2A advocates would remark that &quot;you don&#x27;t need a permit to exercise the first amendment, so why should you need to one to exercise the second?&quot; And that &quot;a right that requires permission to exercise is no longer a right.&quot; I suppose the general population will find out what that feels like soon enough." — seanw444 [c:50896672]
> （译文：很长一段时间里，第二修正案的鼓吹者都会说：「行使第一修正案不需要许可，那行使第二修正案为什么需要？」还有一句：「一项需要先获许可才能行使的权利，已经不再是一项权利。」我猜普通大众很快就会亲身体会那是什么感觉。）

被反复引用的还有 Heretic 作者 PEW（Philip Emanuel Weidmann）留在 GitHub issue #601 告别文里的一段话，本帖评论区把它又搬了出来：

> "&quot;As AI continues to spread through your lives, you will find that controlling the models you use gradually transforms from an issue of Free Speech into an issue of Free Thought. AI will be the lens through which you see the world, not just a tool for getting things done. The fight for the ability to shape that lens yourself is nothing less than the fight for the humanity in you.&quot; PEW" — cmd123 [c:50866464]
> （译文：「随着 AI 不断渗入你的生活，你会发现，控制你所使用的模型会逐渐把一个言论自由问题变成一个思想自由问题。AI 将成为你看待世界的镜头，而不只是干活的工具。争取自己塑造这个镜头的权利，无异于争取你作为人的一部分。」——PEW）

### 三、实名制的账单已经在别处开出来了

50892409 那条帖子的评论区，主题从法案本身滑到了更日常的地方：身份验证正在如何变成互联网的默认前提。

> "Qwen3.5-0.8B was downloaded 1,774,335 times last month. You can&#x27;t contain data like this." — headways [c:50894329]
> （译文：上个月 Qwen3.5-0.8B 被下载了 1,774,335 次。这种数据你根本关不住。）

1,774,335 次下载，是一个 0.8B 的小模型。而这还只是「被追踪的下载」这一种行为。

> "Isn’t it weird in general how suddenly it’s mandatory to upload a scan of your face for an increasing number of sites, or, if not literally mandatory, the business will make it very difficult for you to have access if you refuse? — Sites that have nothing to do with adult content, by the way.<br>And how, at the same time, so many services expect you to be okay handing all of your bank account history to Plaid?" — odyssey7 [c:50894512]
> （译文：一般来说，「越来越多的网站突然强制你上传人脸扫描」这件事有多奇怪——或者说，就算不是字面意义上的强制，业务方也会让你很难在拒绝之后还能正常使用它？顺便说一句，这些站点跟成人内容毫无关系。<br>还有，与此同时，那么多服务都理所当然地要你把整个银行账户流水交给 Plaid？）

这位用户的对策是退出：一旦发现有这类要求，就给商家发邮件要求删除账号，并说明原因。更冷的一句来自 JohnMakin，他说的是当身份和行为被永久绑在一起之后，连「异议」本身都会变得昂贵：

> "It&#x27;s a lot harder to dissent if everything you do is closely attached to your identity. Doesn&#x27;t even have to be strictly surveillance related or police action - e.g., the algorithm has &#x27;flagged&#x27; you for being undesirable for (reasons that can be arbitrary change wildly across decades and political administrations) usage of our platform. Sorry! Please contact our nonexistent customer support for questions." — JohnMakin [c:50895892]
> （译文：如果你的每一个动作都紧紧绑在身份上，发出异议就困难得多。这甚至不必严格等同于监控或警方行动——比如算法判定你对平台的使用「不可取」（理由可以完全随意，并且可能随着几十年间的政治更迭而剧烈变化）。抱歉！如有疑问请联系我们的客户支持（该部门并不存在）。）

### 四、能不能执行，还是只是一场姿态

50862859 那条条文笔记的评论区，最常见的一类反驳是：法案的管辖对象根本不在美国。walrus01 的版本最完整：

> "This is so preposterous I don&#x27;t even know where to begin. How is this &quot;law&quot; going to stop a person outside of the USA from downloading an open weights model also hosted outside of the USA and using it? Or keeping a record of how&#x2F;what they use it for?  It&#x27;s utterly meaningless." — walrus01 [c:50863330]
> （译文：这荒谬到我不知道该从哪说起。它凭什么让一个美国境外的人，无法下载同样托管在美国境外的开放权重模型并使用它？又凭什么让他不被记录下用它的方式与用途？这完全毫无意义。）

答案通常只有一个：抓不到，但可以吓人。karlkloss 的两句话最短：

> "As so often, a law that only scares and intimidates innocent citicens.<br>Criminals will just shrug and get the abliterated models elsewhere." — karlkloss [c:50863348]
> （译文：又一次，一部只能吓唬和恐吓守法公民的法律。<br>罪犯只会耸耸肩，然后去别处拿那些去审查过的模型。）

这条线上还有一个更有历史纵深的类比，来自做过 OpenSSL 的 delphij。他提醒，密码学出口管制在 1990 年代之所以有效，是因为当时密码学还没普及、美国还攥着研究与商业基础设施；但今天不一样。

> "Today&#x27;s AI landscape is fundamentally different. Open-weight models are already globally proliferated, with multiple competitive players across the world, and it is not just we being the sole player in town. Trying to put the genie back in the bottle with 90s&#x27; style export controls is unlikely to stop proliferation; it would mostly just cede the global open-source ecosystem to foreign competitors without actually containing the technology." — delphij [c:50863354]
> （译文：今天的 AI 格局根本不一样了。开放权重模型已经在全球扩散，全世界有多个竞争者在玩，不再是我们一家独大。想用 90 年代那种出口管制把精灵塞回瓶子里，多半是拦不住扩散；它更可能只是把全球开源生态拱手让给外国竞争者，而技术本身并没有被关住。）

### 五、安全争论：开放模型是不是真的更危险

主帖的评论区没有停在法案文本上，而是滑进了更难的争论：开放权重到底会不会让攻击者变得更强。反方先出手，bergpeter 把两个前提摆出来——开放模型落后前沿 6 个月，而前沿模型在网络攻击上可能正在动摇密码学的基本假设。

> "It seems like maybe having Fable (or &quot;Model 7&quot;) level open weight models available 6 months from now with no safegaurds might not be that great?<br>My sense it&#x27;d be great and really valuable for defenders to have all this stuff out in the open but it&#x27;d be even better for attackers, at least in the immediate term." — bergpeter [c:50913482]
> （译文：那么，六个月后如果出现一个没有任何防护的、达到 Fable（或者说「Model 7」）水准的开放权重模型，这事大概没那么好吧？<br>我的感觉是，让防守方拿到这些东西公开在外是极有价值的事，但在近期阶段，它对攻击者更有利。）

正方几乎是逐句反驳：

> "The attackers will have it either way.<br>Full fucking stop.<br>The question is whether the defenders will have it.<br>The idea that the &quot;attackers&quot; aren&#x27;t going to be nation-states is absolutely absurd.<br>The only question is if we&#x27;ll artificially cripple our response to inflate the bottom line of paid providers like anthropic.<br>Personally, that seems like a <i>really</i> fucking stupid idea." — horsawlarway [c:50913542]
> （译文：攻击者反正都会拿到。<br>完全他妈的。<br>问题只在于防守方能不能拿到。<br>认为「攻击者不会是国家行为体」这种想法荒谬至极。<br>唯一的问题是我们会不会人为地让自己的应对能力残废，好给 anthropic 这样的付费供应商抬高利润。<br>就我个人而言，那看起来是个<i>真他妈</i>蠢的主意。）

真正把两边分开的，是 ajross 提出的核扩散类比——他并不否认攻击者最终会拿到，而是认为能力本身受制于基础设施和资本。

> "I don&#x27;t see that that follows.  RSI-descended models require infrastructure and capital that &quot;attackers&quot; tend not to have.  This isn&#x27;t like software where you can basically assume that everyone can crack a DVD or run a phishing operation.<br>It&#x27;s a lot more like nuclear proliferation than people tend to think." — ajross [c:50913596]
> （译文：我看不出这能推出那个结论。RSI 血统的模型需要基础设施和资本，而「攻击者」通常没有这些。这不像软件——在软件领域你基本可以假设人人都能破解 DVD、都能搞一次钓鱼操作。<br>它比人们通常以为的更像核扩散。）

那么「密码学已经被前沿模型攻破」这个前提本身呢？p1necone 直接质疑证据：

> "Is there actually any concrete evidence of this yet? There&#x27;s been some public cryptography findings, but none of them have fundamentally broken any widely used encryption, and it&#x27;s been long enough since the initial rumours with no credible leaks or further info that I&#x27;m pretty skeptical about anything more significant being kept secret." — p1necone [c:50913685]
> （译文：到现在为止真有确凿证据吗？公开的密码学发现是有的，但没有任何一项从根本上攻破了广泛使用的加密；而距离最初那些传闻已经过去够久了，既没有可信的泄露也没有后续消息，所以我对「存在更严重情况且被刻意保密」这件事相当怀疑。）

主张开放但承认风险可接受的，是 km3r 的「防守方有 6 个月领先」模型：

> "In a certain sense it is happening the right way. Closed models to give the defenders a 6 month lead on patching systems, and open intelligence for all not too far behind. Is 6 months enough time? Probably not but it&#x27;s enough to prevent the worst of it. It&#x27;s enough to justify free speech protections for model weights." — km3r [c:50913510]
> （译文：从某种意义上说，正在以正确的方式发生：闭源模型给防守方 6 个月的领先时间来打补丁，而开放的情报也离前沿不远。6 个月够吗？大概不够，但足以阻止最坏的情况。它足以成为为模型权重争取言论自由保护的理由。）

最冷的一票来自 roca，他指出「谁能用上更好的 AI」这件事本身与开放权重无关：

> "The problem is, very rich people will always have much better AI than the average person, because they can buy far more compute and run better models. There&#x27;s no way around that." — roca [c:50914613]
> （译文：问题在于，很有钱的人永远会有比普通人好得多的 AI，因为他们能买到多得多的算力、跑更大的模型。这件事没法绕开。）

### 六、谁在推：监管俘获、游说，和一场成本战

支持者把法案描述成国家安全措施，评论区则普遍认为是监管俘获。api 那条评论是最完整的版本：

> "This is all regulatory capture and market cornering through state intervention. The “safetyists,” even the sincere ones, are being used as useful idiots in the same way e.g. European greens were used as useful idiots to keep Europe more dependent on Russian gas." — api [c:50894073]
> （译文：这整件事就是通过国家干预实现的监管俘获与市场围堵。那些「安全派」，哪怕是出于真诚的那一部分，也被当成好用的傻瓜来使唤，就像当年欧洲绿党被当成好用的傻瓜，好让欧洲继续更依赖俄罗斯天然气一样。）

同一条评论还指出，法律不确定性本身就是成本：任何律师都会劝公司躲开这种地带。

具体的利益链条则由 largbae 补全——TRACE Act 不是孤立的，它和 SAFE AI Act 是一起推的，而后者给「covered entities」设了无限责任和繁重文书，门槛是算力链上任何一环超过 10^26 FLOP。

> "The article&#x27;s declaration of HuggingFace as the &quot;winner&quot; from this legislation misses the wider point: the TRACE act is not being implemented in a vacuum, it is alongside the SAFE AI Act, which sets up unlimited liability and expensive red tape for &quot;covered entities&quot; who produce models with &gt; 10^26 flops of compute anywhere in their chain(distillation, training, RL).<br>This will essentially stop all releases of weights by American companies." — largbae [c:50865197]
> （译文：文章把 Hugging Face 称为这部立法的「赢家」，漏掉了更关键的一点：TRACE Act 不是在真空中实施的，它是和 SAFE AI Act 一起推的，后者为「covered entities」设了无限责任与昂贵文书——只要模型算力链（蒸馏、训练、强化学习）上任何一环超过 10^26 FLOP 就适用。<br>这实际上会让美国公司彻底停止发布模型权重。）

于是争论落到钱上。同一批人眼里的最大问题不是安全，是成本：

> "I want to make it plain to my representatives that the biggest issue here is <i>cost</i>.<br>The frontier providers are just too expensive. If American businesses are going to compete we need cheap AI. The Chinese make great cheap AI. Blocking their models makes Americans have to spend much more money on AI while international competitors and consumers spend less." — 0xbadcafebee [c:50867141]
> （译文：我要向我的代表们讲清楚：这里最大的问题是<i>成本</i>。<br>前沿供应商实在太贵了。如果美国企业要参与竞争，我们就需要便宜的 AI。中国人做出了很棒的便宜 AI。封掉他们的模型，会让美国人花更多钱用 AI，而国际竞争者和消费者花得更少。）

est31 讲的是控制权本身：

> "Imagine all (or half of) white collar workers in america being immediately subject to Anthropic&#x27;s council of 7. They might be nice people, I genuinely believe that Amodei wants to solve all disease, etc. But nobody should be able to wield so much power, especially not folks outside of democratic controls." — est31 [c:50913435]
> （译文：想象一下美国全部（或一半）的白领立刻归 Anthropic 那七人委员会管。他们可能是好人，我真心相信 Amodei 想解决所有疾病之类。但不该有任何人能 wield 这么大权力，尤其不该是那些不受民主程序约束的人。）

### 七、请愿有用吗

OSAI Defense 的行动页给的是一整套政治行动方案：查邮编、打电话、写邮件、带 talking points。评论区对这个方案的评价，分成「太天真」和「更糟」两派。

太天真的一派：

> "The zip codes where people who care about this issue live have reps already captured by the &quot;regulate All AI&quot; industry. So what&#x27;s the point of sending an email?" — adsharma [c:50895375]
> （译文：在意这件事的人所住的那些邮编区，议员早就被「监管所有 AI」这个行业集团拿下了。那发邮件还有什么意义？）

> "is this really necessary? this bill gets deleted in like 17 days and every letter to your current representative is unread by the next representative for your area<br>even with the risk of this being reintroduced in the next Congress, blowing the public&#x27;s load on this now seems to be suboptimal as the energy will be wasted and people will be fatigued on this issue when its actually relevant" — yieldcrv [c:50896086]
> （译文：这真的有必要吗？这法案大概 17 天后就被毙了，而你写给你现在这位议员的信，下一任同区议员根本不会读。<br>就算考虑它可能在下一届国会被重新提出，现在就消耗公众的耐心似乎也不划算：精力会被浪费掉，等到这事真的关键时，人们早就在这个问题上疲劳了。）

> "Congress is almost specifically designed not to do anything. There are so many barriers you have to cross." — jmyeet [c:50896392]
> （译文：国会几乎是被专门设计成什么都不做的。你要跨过的关卡太多了。）

jmyeet 的另一条把流程从头数到尾：委员会审议、委员会主席可以让它死、议长可以不给排期、参议院再来一遍、总统否决，而一届会期结束时所有未通过法案自动失效。他的总结是——

> "I strongly urge people to learn a little about how the legislative process actually works in practice." — jmyeet [c:50896392]
> （译文：我强烈建议大家去了解一下立法流程在实践中到底是怎么运作的。）

更糟的一派，则认为请愿本身就证明了运动的无力：

> "Lobbyists with some money in their pockets will easily outweigh efforts like these." — jacquesm [c:50894299]
> （译文：口袋里有点钱的游说者，轻松就能压过这类努力。）

最荒诞也最诚实的实践出现在 k0morebi 的自述里：

> "I used glm 5.3 flash to contact my 3 Congress creatures via Hermes agent. Had it pause on captcha for me to solve and then I proofread, adjusted, and sent. Thanks open models and china! And I could do it all on ZDR providers" — k0morebi [c:50898242]
> （译文：我用 glm 5.3 flash，通过 Hermes agent 联系了我那三位「国会生物」。遇到验证码就停下来等我人工过，然后我 proofreading、调整、发出。感谢开放模型和中国！而且全程我都能用零数据留存的服务商完成。）

用中国开源模型替自己游说美国国会去放开模型下载，还顺便把这件事做成了 agent 教程——这大概是三条帖子的合流点。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 读法案原文 | zealous1 | 「派生自」的定义把常规微调量化变成了监管负担 |
| 罚则数字 | zealous1 | 平台最高 5 万美元、个人 1 万美元 |
| 法条拆解 | dragonwriter | 法案不授权阻断，不等于托管方不能阻断 |
| 质疑理由 | nathanfig | 只对模型做 KYC 而不对所有软件做，说辞混乱 |
| 宪法底线 | soulofmischief | 立法是为了保护人，不是为了让警方好办案 |
| 权利类比 | seanw444 | 需要许可才能行使的权利，已经不是权利 |
| 思想自由 | cmd123 | 控制模型会从言论自由问题变成思想自由问题 |
| 规模现实 | headways | Qwen3.5-0.8B 上月被下载 1,774,335 次 |
| 身份成本 | odyssey7 | 越来越多站点开始要求人脸扫描，与色情内容无关 |
| 异议成本 | JohnMakin | 一切行为绑定身份后，异议本身就变贵了 |
| 域外无力 | walrus01 | 境外的人在境外下载境外托管的模型，法律管不着 |
| 只吓人 | karlkloss | 罪犯会耸肩，去别处拿去审查过的模型 |
| 历史类比 | delphij | 90 年代的出口管制挡不住今天的全球扩散 |
| 安全反方 | bergpeter | 6 个月后无防护的开放权重，对攻击者更划算 |
| 开放正方 | horsawlarway | 攻击者反正会拿到，问题只在防守方能不能拿到 |
| 核扩散类比 | ajross | 前沿能力需要基础设施和资本，攻击者未必有 |
| 证据不足 | p1necone | 没有任何公开证据显示广泛使用的加密被攻破 |
| 折中方案 | km3r | 闭源给防守方 6 个月领先，这足以支持权重自由 |
| 不平等 | roca | 有钱人永远能买到更好的 AI，开放权重不解决这个 |
| 监管俘获 | api | 立法是给市场围堵修的法律护栏 |
| 叠加立法 | largbae | 加上 SAFE AI Act 的 10^26 FLOP 门槛，企业将停止发权重 |
| 成本战 | 0xbadcafebee | 最大的问题是贵，中国人做出了便宜的 AI |
| 控制权 | est31 | 不该有谁能 wield 这种权力，尤其是不受民主约束的人 |
| 行动无用 | adsharma | 在意这件事的选区，议员早被行业集团拿下 |
| 时机错位 | yieldcrv | 法案 17 天后就没了，现在消耗公众耐心不划算 |
| 流程现实 | jmyeet | 国会被设计成几乎什么都不做 |
| 力量对比 | jacquesm | 有钱的游说者轻松压过这类努力 |
| 黑色幽默 | k0morebi | 用中国开源模型给自己游说美国国会 |

## 总体情绪

三条帖子拼起来，是一条相当清晰的曲线：先有条文，再有分析，最后有动员。真正的一致意见只有一句话——这套东西管不住任何人。walrus01 说境外的人在境外下载境外托管的模型「完全毫无意义」；headways 给出 1,774,335 次下载的数字，说明数据本身装不进登记表；karlkloss 和 delphij 分别从心理与历史两侧说明为什么它挡不住扩散。而公开信这边也不打算否认这一点，它只是把问题换了一个问法：既然管不住，那么按第一修正案来要求实名登记，就不只是无效，还直接踩在第一修正案上。

分歧集中在两个更硬的地方。第一个是安全：主帖评论区里最认真的争论其实已经离开了法案本身，变成了「开放模型是不是在给攻击者提前发武器」。这条线没有结论——bergpeter 的六个月差距、ajross 的核扩散类比、p1necone 对密码学证据的怀疑、km3r 的防守方六个月领先，四种说法互相咬合又互相抵触。第二个是权力：为什么偏偏是这些法案、为什么偏偏是现在。答案在评论区里从「Anthropic 在华盛顿有线」到「成本战」到「监管俘获」到「相关选区的众议员早被拿下」，最后落到 jacquesm 那句轻描淡写的话：有钱的游说者赢。

而请愿这条线自带一个反讽。行动页教人打电话、写邮件、带 talking points，回复却说：邮件下一任议员不会读，法案 17 天后自动消失，国会是被设计成什么都不做的机构；唯一真的把话带出去的人，是用中国的开源模型跑 agent 替自己游说美国国会。三条帖子最后落在同一个动作上——不是去信某个议员，是把模型抓到本地，删掉护栏，自己看它到底能做什么。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | We call upon Congress to protect open source and open-weight A.I.（主帖，586 分 / 215 条评论） | <https://news.ycombinator.com/item?id=50913048> |
| 2 | Tell Congress: No ID Checks for Open Models（548 分 / 118 条评论） | <https://news.ycombinator.com/item?id=50892409> |
| 3 | Notes on the TRACE Act（350 分 / 106 条评论） | <https://news.ycombinator.com/item?id=50862859> |
| 4 | 原文：Protect Open Models. Protect Free Speech. Protect American Innovation. — Open Intelligence Foundation | <https://openintelligence.foundation/protect-open-models/> |
| 5 | 行动页：Tell Congress: No ID Checks for Open Models — OSAI Defense | <https://osaidefense.org/campaigns/stop-the-trace-act/> |
| 6 | 条文笔记：Notes on the TRACE Act — Neil Macintyre | <https://neilmacintyre.com/posts/trace-act/> |
| 7 | 相关讨论：A Statement from Cryptography Researchers（552 分 / 165 条评论，已在此前文章覆盖） | <https://news.ycombinator.com/item?id=50852427> |
| 8 | 相关讨论：Dario Amodei wants to destroy open LLMs through the TRACE Act?（2083 分 / 979 条评论，已在此前文章覆盖） | <https://news.ycombinator.com/item?id=50852005> |
| 9 | Farewell（PEW 告别文原帖，1183 分 / 428 条评论，已在 2026-12-01 文章覆盖） | <https://news.ycombinator.com/item?id=50676672> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 586 分 / 215 条评论，归档快照 2026-12-16 05:40 UTC，入库 100 条评论，同一时刻列表快照记为 230 条；50892409 归档快照 2026-12-16 05:40 UTC 入库 108 条评论，主帖原始评论数 118 条；50862859 归档快照 2026-12-13 21:00 UTC 入库 110 条评论，主帖原始评论数 106 条，多轮抓取按评论 id 合并后累计入库数可超过原始评论数）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中法案编号（H.R. 11301）、提出日期（2026-12-09）与提出人（Gottheimer、Moolenaar）、登记项（姓名、国家、机构、已验证邮箱与电话、政府签发的身份证）、派生模型定义、参数门槛由商务部设定并可随时指定、留存记录含日期时间与 IP、小型托管方义务相同、罚则金额（平台 5 万美元 / 个人 1 万美元）、SAFE AI Act 的 10^26 FLOP 门槛、两年删除条款、判例清单（Lamont、Bernstein、Junger、Sorrell、McIntyre）、Qwen3.5-0.8B 下载量（1,774,335 次）等，均转述自原文与评论者，未向国会或平台独立核实；主帖原文正文抓取受 8000 字符上限截断，本文未引用被截断部分的内容。评论中提到的宿主机、代理、绕行渠道与自述的个人操作，本文仅作原样引述，不构成任何操作建议。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中的历史类比（密码学出口管制）与对游说结构的判断，均为评论者观点。文中 PEW 那段引文出自 Heretic 作者 Philip Emanuel Weidmann 归档前的 GitHub issue #601 告别文，该告别帖及其后事已在本站 2026-12-01 的文章中单独讨论，此处仅作引用。⚑ 本篇涉及美国国会立法、出口管制与地缘竞争议题，已按敏感内容路径处理并加注复核提示。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
