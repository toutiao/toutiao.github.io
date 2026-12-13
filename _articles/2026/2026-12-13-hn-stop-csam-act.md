---
layout: post
title: >-
  藏在国防授权法案里的扫描令：STOP CSAM 到底想让谁扫描什么 — HN 讨论摘要
date: 2026-12-13
hn_id: 50854703
categories: [articles]
excerpt: >-
  法案里没有一个字要求加密后门，它改的是责任：谁被起诉，谁就可能被迫扫描你的云盘。
  787 分的讨论里最扎眼的一句是——法律应该按它做什么来命名，而不是按它的目标。
tagline: >-
  它说只抓坏人，顺手把第四修正案绕了过去。
---

> 来源：HN 讨论主帖 [Stop the STOP CSAM Act](https://news.ycombinator.com/item?id=50854703)（787 分，227 条评论），原文是密码学工程博客 [cryptographyengineering.com](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) 上的一篇文章（2026-12-11）。关联帖：[Congress Could Put Encrypted Messaging at Risk in Next Week's Defense Vote](https://news.ycombinator.com/item?id=50775540)（219 分，42 条评论），原文是 EFF 的一篇分析（2026-12-05）。本篇为 cluster 模式，主帖为博客长文（thread 1），EFF 的分析为相关帖（thread 2）。
>
> 归档快照 2026-12-12 14:08 UTC，入库 thread 1 共 102 条评论、thread 2 共 56 条评论。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

一项针对儿童性虐待材料（CSAM）的立法案，被塞进了 FY2027 国防授权法案（NDAA）里。NDAA 是两党共有、几乎必然通过的年度立法工具，讨论预算、军事采购和防务项目，几乎没拿到什么主流关注。法案正式名叫 STOP CSAM Act（S.1829），主帖引用的 EFF 文章说，参议员 Josh Hawley（R-MO）7 月把它加进了参议院版本的 NDAA，接下来那周众议院就要对包含它的一揽子「必须通过」法案投票。

它没有要求任何加密后门，没有点名任何算法，也没有要求政府去搜索任何设备。主帖原文的核心观察是：它不改警察权，它改**责任**。今天的美国法律下，政府不能在没有搜查令的情况下要求服务商搜索用户内容；这条法案的做法是把服务商的责任豁免撤掉——你（为客户）存储的加密数据里如果含 CSAM，客户收到通知后你没能及时移除，第三方就能起诉你。于是绕开第四修正案的方式不是命令，而是让合规比不合规更贵。

结果是：所有提供加密或私有云存储的服务商都得建一套扫描系统。原文特意搬出了 2021 年的旧事——那次苹果宣布扫描 iCloud 相机胶卷里的照片，计划是自愿的，公众舆论一边倒否掉，苹果放弃了。这次不一样：规则不公开、而且未来可以更新；系统命中后要由人工复核，再强制上报 NCMEC，再由 NCMEC 转交警方。而法案文本对端到端加密只有极窄的例外——你替客户存加密数据，哪怕是客户自己上传、从不共享的个人备份，也要承担这项责任。

文章点名了动作该往哪儿使：写信给众议院，Mike Rogers 和 Adam Smith 影响力最大；参议院那边是 Hawley、Durbin、Klobuchar、Kelly、Grassley。法案目前被众议院另一部监控法案 FISA 第 702 条续期挡着——两部法案互相牵制，原文说几乎没人在关注这件事。

thread 2 是 EFF 那边给出的法律细节，恰好补上了主帖没展开的部分。现行联邦法 18 U.S.C. 2258A 已经要求平台把知情的疑似 CSAM 报告给 NCMEC，不报可以罚到 100 万美元。STOP CSAM Act 往前走了一步：允许私人诉讼——只要能主张某平台在「纵容」儿童性剥削，就可以起诉网站或 App——按上一版法案的 recklessness（轻率）标准，即便平台根本不知道、也无法读取被指控的内容；服务商有一个「技术上不可能」的抗辩，但 EFF 说这个抗辩太弱，因为等到你能主张的时候，你已经被起诉了，名誉受损、律师费照付。

## 讨论焦点

### 一、它到底做了什么：三个「没有」

先看技术上最关键的三件事：没有禁止端到端加密，没有要求政府后门，没有点名任何扫描方案。但这条法案在市场激励上做了一件事。

最先说清这一点的是 lern_too_spel，他顺手甩出一串游说机构的链接。

> "The bill itself doesn&#x27;t ban end to end encryption or force providers to scan data. It just sets up market incentives in a way that privacy advocates think providers will be more likely to scan user data to avoid liability." — lern_too_spel [c:50856292]
> （译文：法案本身没有禁止端到端加密，也没有强制服务商扫描数据。它只是设置了一套市场激励机制，让隐私倡导者认为服务商为了规避责任，更可能去扫描用户数据。）

thread 2 里一位自称参与过 NDAA 网络安全条款的工程师说得更干脆。

> "The legislation doesn’t explicitly outlaw end-to-end encryption or mandate a government backdoor. That can be seen in a plain read of the bill.<br>EFF&#x27;s concern is that it <i>could</i> expose companies to civil liability for providing services that prevent them from accessing users’ communications, which could effectively incentivize them to weaken encryption. Whether that concern is really justified depends on how the statutory language is ultimately interpreted by the courts.<br>The dispute is fundamentally about the scope of corporate liability, NOT the legality of encryption." — underseacables [c:50778272] [thread 2]
> （译文：这项立法并没有明确禁止端到端加密，也没有要求政府后门——平读法案文本就能看出来。<br>EFF 的担忧是，它**可能**让公司因为提供了「让平台无法读取用户通信」的服务而面临民事责任，从而有效激励它们削弱加密。这个担忧到底站不站得住脚，取决于法院最终如何解释法条用语。<br>这场争议的本质是公司责任的范围，而不是加密是否合法。）

但「不禁止」和「不受影响」之间有距离。varenc 把这一层算得很细：告了未必输，输的是过程。

> "In court you&#x27;d only certainly win, because you can clearly show that detecting CSAM is technically impossible for an E2EE platform.  But, to the EFF&#x27;s point, just being sued will cause reputational harm and it&#x27;ll be expensive to defend yourself." — varenc [c:50777095] [thread 2]
> （译文：在法庭上你多半肯定能赢，因为你完全可以证明对端到端加密平台来说检测 CSAM 在技术上不可能。但正如 EFF 所说，**光是被人起诉**就会造成名誉损失，而且打这场官司很贵。）

一句话版本来自 itgoestoeleven。

> "So encryption will still be allowed, but you may be sued into oblivion if you offer it? Doesn’t seem like much of a choice." — itgoestoeleven [c:50778456] [thread 2]
> （译文：所以加密仍然被允许，但只要你提供加密就可能被告到倾家荡产？这看起来不太像是个选择。）

### 二、私权诉讼：把第四修正案从后门拆掉

真正让评论区炸开的不是加密，是诉讼机制。sandworm101 把话说到了宪法层面。

> "This is the wider issue. This structure of empowering people to do through lawsuits what the government cannot do through police powers is the real problem.  In recent years it has been used to ban books, enforce new abortion policies and soon to mandate scanning." — sandworm101 [c:50855184]
> （译文：这才是更宽的问题。这种「让私人通过诉讼去做政府不能靠警察权去做的事」的结构才是真问题。近几年它被用来禁书、推行新的堕胎政策，接下来就要用来强制扫描了。）

ratelimitsteve 把它定义成悬赏制度——用民事诉讼绕开刑法的边界。

> "What it is is a bounty system built from a legal system that wasn&#x27;t supposed to have bounties. It violates both the constitution and the principle of standing in civil law, but it allows lawmakers to bypass that pesky &quot;is this actually legal in our country&quot; question that keeps biting them on the ass." — ratelimitsteve [c:50855283]
> （译文：它就是一个悬赏制度，被硬塞进一个本来不该有悬赏的法律体系里。它同时违反宪法和民事诉讼的当事人原则，但它让立法者可以绕开那个老缠着他们不放的问题——「这在我国到底合不合法」。）

akersten 查了条文里的名字：private right of action（私人诉权）。

> "Yes, specifically called “private right of action” and it’s baffling that these laws have been allowed to stand. We need to eliminate private right of action in cases where that action would be unconstitutional were the government to do it." — akersten [c:50855249]
> （译文：没错，条文里明确就叫「私人诉权」，而这类法律居然被允许存在，令人费解。凡是政府自己做就违宪的行为，我们都应该把它的私人诉权版本取消掉。）

thread 2 那边有人把它类比成宪法课上最经典的假设。

> "The Supreme Court needs to do something about these laws that create a private right to legal action as an end-run around Constitutional limits to government power. Imagine, &quot;we can&#x27;t make communism illegal, but we can make Communists liable for $10,000 in civil suits from Joe Public!&quot;" — tadfisher [c:50778285] [thread 2]
> （译文：最高法院该对这类法律做点什么了——它们用一条私权诉讼的通道绕过宪法对政府权力的限制。想象一下：「我们不能把共产主义定为违法，但我们可以让普通老百姓起诉共产主义者，索赔一万美元！」）

### 三、扫描技术上真能防住吗

评论区第二大的分歧是技术性的：这套东西真能拦住坏人吗？反对者的答案很直接。

> "Scanning the cloud doesn&#x27;t stop child sexual abuse. At best, it can tell you about it after it happened. If they cared about stopping abuse, this would never be the approach proposed." — rpdillon [c:50856838]
> （译文：扫描云端根本阻止不了儿童性虐待。最好的情况也只是在事情发生之后告诉你一声。如果他们真的在乎阻止虐待，绝不会提出这种做法。）

支持方之外的另一批人关注的是这套识别系统的真实性能。jagraff 解释了为什么这不是「买个通用识图模型」那么简单。

> "For CSAM classification, you need a model that is much more tightly trained on features specific to CSAM that distinguish it from legal adult content, otherwise you will be overwhelmed by false positives. So the models are very different from general image classifiers.<br>Furthermore, the more general point is that the data in these models descends from illegal, highly sensitive content with real victims. The government cannot simply expose this data to the general public, even if it seems like it couldn&#x27;t be reversed; you&#x27;re putting real people&#x27;s lives on the line." — jagraff [c:50859006]
> （译文：要做 CSAM 分类，你需要的是一个在 CSAM 特有特征上训练得紧得多、能把它和合法成人内容区分开的模型，否则你会被误报淹没。所以这类模型和通用图像分类器完全不是一回事。<br>还有一个更一般的点：这些模型里的数据源自非法、极其敏感、涉及真实受害者的内容。政府不能就这么把数据公开给公众，哪怕它看起来无法被还原——你是在拿真实的人命开玩笑。）

误报到底有多严重？cortesoft 算了一笔账，数字相当刺眼。

> "If the law is enacted, there will be literally billions of images scanned. Even if the test is 99.999% accurate, you are going to have millions of false positives. Shit, if a test is 99.999% accurate, and you have 50,000 photos in your library (which is not unreasonable, I have more than that and I am not even into photography or anything), you PERSONALLY have a 40% chance of having an image flagged as CSAM." — cortesoft [c:50856039]
> （译文：如果这条法律通过，将会有字面意义上的数十亿张图片被扫描。就算测试有 99.999% 的准确率，你也会得到上百万个误报。老实说，一个 99.999% 准确率的测试，配上你图库里的 5 万张照片（这不算离谱，我比这多，而且我根本不玩摄影），**你个人**就有 40% 的概率有某张图被标成 CSAM。）

不过 iamnothere 立刻指出一处常见误解：perceptual hash 只能查已知图片。

> "I thought the models used for this relied on the perceptual hash? Which theoretically can’t be reversed, although collisions are possible.<br>Edit: actually I think that’s only for detecting known images, never mind." — iamnothere [c:50858332]
> （译文：我还以为这套模型用的是感知哈希？理论上不可逆，虽然会有碰撞。<br>编辑：其实我想那只是用来检测已知图片的。算了。）

ygjb 补上了那句「之后呢」。

> "Once this becomes a crack in the dam, it won&#x27;t be long before the IP mafia comes along and uses a prybar to expand that crack to expand for scanning of all media files to find pirated content" — ygjb [c:50855301]
> （译文：一旦这变成大坝上的一道裂缝，用不了多久版权黑帮就会带着撬棍来把裂缝撬大，把扫描扩大到所有媒体文件去找盗版内容。）

至于要不要把识别模型公开，评论区直接吵成了两半。jagraff 说不公开的理由和它训练用的数据一样敏感。

> "A pretty clear reason to not publish an open model for CSAM detection is that the model weights could be used to generate CSAM. There are in fact several organizations that provide access to image recognition models trained on data from NCMEC for CSAM detection, but they are not open models for that reason." — jagraff [c:50855462]
> （译文：不开源 CSAM 检测模型有一个很明确的原因：模型权重本身可以被用来生成 CSAM。事实上已有若干机构提供基于 NCMEC 数据训练的图像识别模型用于 CSAM 检测，但它们不出开源，原因正在于此。）

另一边 lesspassiveobse 认为这种担忧被夸大了。

> "This is completely false. Classifier models are WAY smaller and have a different architecture to generative models. Show me AlexNet or YOLO generating anything." — lesspassiveobse [c:50855852]
> （译文：这完全不对。分类模型的规模比生成模型小得多，架构也不同。你倒是让 AlexNet 或者 YOLO 生成点什么东西出来看看。）

Vaushite 则指出这套对抗是可以被反向利用的。

> "Gradient-descend the image space to find maximally banned images. You either get CSAM or you get a false positive (random noise looking) that proves the model doesn&#x27;t work, either is terrible news for the orwellians." — Vaushite [c:50855856]
> （译文：对着图像空间做梯度下降，去找「最该被禁」的图。你要么生成出 CSAM，要么生成出一个看起来像随机噪声的误报——不管哪种，对奥威尔们来说都是坏消息。）

### 四、加密用户能做什么

对普通用户，评论区的建议非常朴素：本地加密。

> "If you are concerned about privacy, encrypt locally, which also allows you to store in any cloud." — xelananv [c:50855064]
> （译文：如果你担心隐私，就在本地加密，这样你还能存到任何一家云上。）

但这条路缺一块通用工具。LoganDark 想要的是一个能带去任何云厂商的 FileVault。

> "I&#x27;m not sure why you would just trust a cloud provider to hold up their end of the encryption, but there seems to be no generic transparent solution on the client, only domain-specific ones. You can encrypt individual backups or individual files, but that&#x27;s still labor-intensive and easy to skip. You can engineer a solution from scratch, but you can&#x27;t pull one off the shelf, and for some reason nobody&#x27;s asking.<br>I wish there were just something like Apple&#x27;s FileVault that you could just bring to any cloud provider without actually needing anything from them. Regardless of the weakness of their security they would only ever see ciphertext." — LoganDark [c:50855230]
> （译文：我不太明白为什么你会相信云厂商会信守加密那头的承诺，但客户端似乎没有通用的透明方案，只有针对具体场景的。你可以加密单个备份或单个文件，但那仍然费劲而且很容易跳过。你可以从零造一个解决方案，但货架上买不到，而且不知为什么没人提这个需求。<br>我希望存在一个像苹果 FileVault 那样的东西，能带去任何云厂商而完全不需要他们的配合。无论他们的安全多弱，他们看到的也永远只是密文。）

ranger_danger 给了一个现成的组合拳。

> "rclone mount works fine for me to provide transparent filesystem encryption with any backend like S3&#x2F;dropbox&#x2F;etc." — ranger_danger [c:50857730]
> （译文：对我来说，用 `rclone mount` 配任何后端（S3、Dropbox 之类）就能做出文件级的透明加密，效果很好。）

规模差异才是这条法案真正的痛点。thread 2 里，一个小型加密服务的开发者问出了自己的处境。

> "Ugh. I&#x27;m the developer of <a href="https:&#x2F;&#x2F;chitchatter.im&#x2F;" rel="nofollow">https:&#x2F;&#x2F;chitchatter.im&#x2F;</a>. Would this mean I&#x27;d have to take it offline?" — jckahn [c:50776516] [thread 2]
> （译文：唉。我就是 [chitchatter.im](https://chitchatter.im/) 的开发者。这是不是意味着我得把它下线？）

idiotsecant 提醒了小服务和大服务的差别。

> "The time of the internet being enough of a backwater that you can ignore laws and get away with it has been over for years and that trend is accelerating. The only way to stay safe is to be under the radar. A service with 20 users is not going to attract attention. A service with 20 million users will." — idiotsecant [c:50776869] [thread 2]
> （译文：互联网还是个小水洼、你可以无视法律还安然无事的时代，早就过去了，而且这个趋势在加速。唯一安全的做法是别被人注意到。一个 20 个用户的服务不会引来注意，一个 2000 万用户的服务会。）

而 MEGA 那种「端到端加密 + 事后被举报才解密」的架构，被认为正好卡在规则的缝隙里。

> "There are a lot of encrypted cloud services out there, like MEGA, who use the fact of &quot;well technically since it&#x27;s e2e encrypted we don&#x27;t actually know what you&#x27;re uploading&quot; to get around the requirement to report illegal content (like CSAM) on their platform. Only after is it &quot;discovered&quot; do they report it.<br>It&#x27;s a giant loophole they&#x27;re using to profit off of illegal content." — bdlowery [c:50855146]
> （译文：市面上有不少加密云服务，比如 MEGA，它们利用「毕竟端到端加密了，我们其实并不知道你上传了什么」这一点，绕开了平台报告违法内容（比如 CSAM）的义务。只有在事情「被发现」之后它们才会上报。<br>这是一个巨大的漏洞，它们靠它从违法内容里获利。）

### 五、目标之争：这到底是不是一场「为了孩子」的立法

分歧最深的一层是动机。asr 反复替支持方辩护，认为这只是一场目标与手段之争。

> "But the name is not for example a cynical ploy by those who oppose Section 230 for other reasons--it appears to be the genuine goal of the bill." — asr [c:50855334]
> （译文：但这个名字并不是那些出于其他理由反对 Section 230 的人搞的阴谋诡计——它看起来确实是这项法案的真实目标。）

> "This would be legal today, and is generally consistent with our legal framework, except there is a law that specifically prohibits such lawsuits (Section 230). So this bill creates an exception to the exception and says we go back to the default rule." — asr [c:50855469]
> （译文：这在今天本来是合法的，而且总体上符合我们的法律框架，只不过有一部法律专门禁止这类诉讼（Section 230）。所以这项法案是给例外再开个例外，说我们回到默认规则。）

wat10000 的总结被认为是全场最清醒的一句。

> "Laws should be named after what they do, not what their goal is. It&#x27;s mostly an imagined danger that lawmakers will make a law with nefarious intent and slap a nice name on it to hide what they&#x27;re really up to. The real danger is lawmakers who mean what they say, and choose a bad way to accomplish their honest goals." — wat10000 [c:50855599]
> （译文：法律应该按它做什么来命名，而不是按它的目标来命名。多数时候我们想象的风险是：立法者带着恶意立法，然后给它套一个好听的名字来掩盖真实意图。真正的危险是：立法者说的就是他们想的，只是用了一个糟糕的方式去达成他们诚实的目标。）

rpmisms 的版本更狠，也更诚实。

> "This bill pretty clearly serves two purposes: one of which is greater government surveillance and control of electronic devices, and the other of which is a side effect of that: helps to prosecute CSAM.<br>I don&#x27;t think most supporters of this bill are doing anything nefarious. I think the authors of this bill knew exactly what they were doing. Useful idiots are the currency on which politics runs." — rpmisms [c:50856758]
> （译文：这项法案相当明确地服务于两个目的：其一是政府对比电子设备更大规模的监控与控制，其二是前者的副产品——帮助起诉 CSAM。<br>我不认为这项法案的大多数支持者在干什么邪恶的事。我倒认为这项法案的作者非常清楚自己在做什么。政治运转靠的就是这些好用的傻子。）

asr 回应说，善意之间的分歧不需要被解读成阴谋。

> "Sometimes there is genuine disagreement between people of good faith. I see no reason that&#x27;s not the case here." — asr [c:50855635]
> （译文：有时候，善意的人之间就是存在真实的分歧。我看不出这里不是这种情况。）

jubilee33 的提问方式更直接。

> "You can stop CSAM by getting rid of child abusers, not by any other means." — jubilee33 [c:50856134]
> （译文：你能阻止 CSAM 的办法是把伤害儿童的人抓起来，没有别的办法。）

### 六、愤怒的来源

评论区最有火药味的部分，指向的并不是技术。

> "We already live in a police state, it is a choice not to tackle these issues." — s_m_t [c:50784073] [thread 2]
> （译文：我们已经活在一个警察国家里了；不去处理这些问题，是你们自己选的。）

thread 2 里最克制的一条回复，来自一位承认这笔账不好算的人。

> "Use other methods to track people down when possible and acknowledge that some horrific crimes may never be solved without creating an even more horrific police state." — iamnothere [c:50779487] [thread 2]
> （译文：尽可能用别的方法去追查，同时承认有些骇人的罪行可能永远不会被侦破——代价是一个更骇人的警察国家。）

对这套「为了孩子」话术本身的反感，在两帖里都出现。gxs 把它写成了一种反复出现的模式。

> "Any time they need to get away with presenting a ridiculous bill they slap a “protect the children” label on it so now if you oppose it no matter what you can be portrayed in the mainstream media as arguing and advocating for the wrong thing<br>They aim high on purpose and count on something ostensibly watered down passing that gets them the exact results they wanted" — gxs [c:50777299] [thread 2]
> （译文：每当他们需要把一个荒唐的法案包装过去时，就给它贴上「保护孩子」的标签，于是你不管怎么反对，都可能被主流媒体描绘成在为一个错误的事情辩护。<br>他们故意把目标定高，然后指望一个表面上被稀释的版本通过，从而拿到他们真正想要的结果。）

wilkystyle 用了那个被反复引用的透明墙比喻。

> "It is like claiming that houses must have walls made out of transparent material, because opaque walls could conceal child abuse happening in the house." — wilkystyle [c:50776774] [thread 2]
> （译文：这就像主张房子必须用透明材料砌墙，因为不透明的墙可能藏着屋里发生的儿童虐待。）

还有一类愤怒指向另一件事：谁在推动这类法案。Buttons840 提了 Epstein 档案。

> "The same people sleeping on Epstein-related prosecutions are telling us to think of the children." — Buttons840 [c:50778433] [thread 2]
> （译文：那些在 Epstein 相关起诉上睡大觉的人，一边叫我们想着孩子。）

thread 1 里 iamnothere 举了另一个例子。

> "Hastert wasn’t sitting at the time he was caught, but he actually physically abused kids, and he was the <i>Speaker of the House</i>." — iamnothere [c:50858471]
> （译文：Hastert 被抓的时候虽然不在任，但他确实亲手伤害过孩子，而且他当时是众议院议长。）

也有评论者指出，HN 这种技术社区本身就有盲区。

> "I think tech forums like HN create an illusion that privacy invasion is regarded as a no-brainer evil in the Western society, but the real majority opinion (or maybe even the trend) is not as clear cut." — pigpag [c:50857126]
> （译文：我认为像 HN 这样的技术论坛会造成一种错觉，好像「侵犯隐私」在西方社会被视为不言自明的恶；但真实的主流民意（或者至少趋势）并不是那么分明。）

kitd 给出的是一个选民结构解释。

> "1. Ordinary people who hate csam but don&#x27;t understand or aren&#x27;t interested in how this might affect their freedoms<br>2. Techies&#x2F;freedom advocates who have a better understanding of slippery slopes.<br>Unfortunately the first group are exponentially larger." — kitd [c:50855411]
> （译文：一、痛恨 CSAM 但不了解、或不关心这会如何影响自身自由的普通人；二、对滑坡效应有更好理解的技术圈与自由倡导者。<br>不幸的是，第一组人多得多。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 法案不禁止加密 | lern_too_spel | 它只是设了一套市场激励，让服务商为了免责去扫描 |
| 读过法案文本 | underseacables | 争议是公司责任范围，不是加密是否合法 |
| 告了未必输 | varenc | 输的是名誉和律师费 |
| 一句话总结 | itgoestoeleven | 允许加密，但提供加密可能被告到破产 |
| 核心问题 | sandworm101 | 让私人通过诉讼做政府不能靠警察权做的事 |
| 悬赏制度 | ratelimitsteve | 用民事诉讼绕开刑法的边界 |
| 术语定位 | akersten | 条文里叫「私人诉权」 |
| 类比 | tadfisher | 不能禁共产主义，但能罚共产党人一万美元 |
| 技术上防不住 | rpdillon | 扫描云端只能在事后告诉你 |
| 误报很严重 | jagraff | 模型必须专门训练，否则会被误报淹没 |
| 误报有多大 | cortesoft | 5 万张照片、99.999% 准确率，你个人有 40% 概率被标记 |
| 哈希的局限 | iamnothere | 感知哈希只能查已知图片 |
| 会先用于盗版 | ygjb | 大坝上的裂缝迟早会被版权方撬大 |
| 不该开源 | jagraff | 模型权重本身可以生成 CSAM |
| 分类模型没那么危险 | lesspassiveobse | 分类模型比生成模型小得多，架构也不同 |
| 可被反向利用 | Vaushite | 梯度下降能找出「最该被禁」的图 |
| 用户自救 | xelananv | 本地加密，然后随便存哪家云 |
| 缺通用工具 | LoganDark | 想要一个能带去任何云厂商的 FileVault |
| 现成方案 | ranger_danger | `rclone mount` 就能做透明加密 |
| 小服务处境 | jckahn | 我开发的 chitchatter.im 是不是得下线 |
| 规模差异 | idiotsecant | 20 个用户不会被盯上，2000 万会 |
| 目标之争 | asr | 善意的人之间可以有真实分歧 |
| 命名之道 | wat10000 | 法律应该按它做什么命名，而不是按它的目标 |
| 两个目的 | rpmisms | 支持者未必邪恶，但作者一定知情 |
| 另一条路 | jubilee33 | 阻止 CSAM 的办法是把施害者抓起来 |
| 已在警察国家 | s_m_t | 不处理这些问题，是我们自己选的 |
| 承认代价 | iamnothere | 有些罪永远破不了，代价是更骇人的警察国家 |
| 话术模式 | gxs | 荒唐法案一律先贴「保护孩子」的标签 |
| 透明墙比喻 | wilkystyle | 因为不透明的墙可能藏着虐待，房子就得用透明材料 |
| 另一条账 | Buttons840 | 一边睡大觉，一边叫我们想着孩子 |
| 社区盲区 | pigpag | 技术论坛会让人误以为侵犯隐私是众口一词的恶 |

## 总体情绪

这场讨论的底色不是技术乐观主义，而是疲惫。一个反复出现的判断是：这不是第一次了。SOPA、PIPA、SESTA、Chat Control、现在的 STOP CSAM——每一条都以「为了孩子」或类似名义往前推，绕的都是同一类程序性门槛，最后落在同一片私人责任上。真正让人愤怒的也不是「云厂商会扫描你的照片」，而是 wat10000 那句：法律应该按它做什么来命名，而不是按它的目标。

而第二个底色是分裂。技术圈普遍把隐私看得像宪法一样不可交易，但 pigpag 提醒，HN 本身就是这个偏差的放大器；kitd 补上选民结构，说明「普通人痛恨 CSAM、也不在乎自己的自由」这一格的人数以指数级领先。asr 那几条回复因此值得单独放一放：一个论证严密、愿意承认自己不认同结果的人，在这场讨论里的存在感远低于情绪输出。

如果只能留一句，大概是 rpmisms 的收尾：政治运转靠的就是那些好用的傻子——他们真心以为自己在保护孩子，于是替一条用民事诉讼拆掉第四修正案的法案站台。法律文本不需要提任何人的名字，但当每个服务商都宁愿先扫描再免责的时候，扫描这件事就已经不需要谁命令。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Stop the STOP CSAM Act（主帖，787 分 / 227 条评论） | <https://news.ycombinator.com/item?id=50854703> |
| 2 | Congress Could Put Encrypted Messaging at Risk in Next Week's Defense Vote（相关帖，219 分 / 42 条评论） | <https://news.ycombinator.com/item?id=50775540> |
| 3 | 原文：Stop the STOP CSAM Act — A Few Thoughts on Cryptographic Engineering | <https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/> |
| 4 | 原文：Congress Could Put Encrypted Messaging at Risk in Next Week's Defense Vote（EFF） | <https://www.eff.org/deeplinks/2026/12/congress-could-put-encrypted-messaging-risk-next-weeks-defense-vote> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 787 分 / 227 条评论，归档快照 2026-12-12 14:08 UTC，入库 102 条评论；相关帖 219 分 / 42 条评论，入库 56 条评论）。引文后的 `[c:<id>` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

本篇话题涉及美国立法、执法权限与大规模监控的争议，涉及具体政党人物与机构（如参议员 Josh Hawley、众议员 Mike Rogers、Adam Smith，EFF、Thorn、RAINN、IJM），相关事实与数字均出自主帖原文、相关帖原文及评论者陈述，本文未做独立核实；评论中关于 Epstein 档案、FISA 702、NDAA 条款与各机构游说记录的说法属于评论者个人陈述，不代表已核实事实。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「责任」「悬赏」「透明墙」「好用的傻子」等比喻为本文作者对讨论脉络的概括。

⚠ 本篇涉及政治与执法争议话题，建议发布前人工复核。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
