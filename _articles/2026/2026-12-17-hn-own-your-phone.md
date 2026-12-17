---
layout: post
title: >-
  买下来的手机还是租的：Own Your Phone 请愿与 255 条评论里的 Play Integrity 之争
date: 2026-12-17
hn_id: 50925154
categories: [articles]
excerpt: >-
  一份欧盟公民倡议要「无条件解锁 bootloader、禁止封闭硬件认证」。评论区却指出：解锁了也没用，银行认的是 Google 的签名，不是你的设备。
tagline: >-
  bootloader 解锁了也没用：银行认的是 Google 签在你手机上的那把钥匙。
---

> 来源：HN 讨论主帖 [Own Your Phone](https://news.ycombinator.com/item?id=50925154)（862 分 / 255 条评论），指向 [ownyourphone.org](https://www.ownyourphone.org/) 的倡议页面（正文抓取成功，4309 字符）。本篇为单帖模式。主帖 2026-12-16 19:58 UTC 发布，归档快照 2026-12-17 04:58 UTC（862 分 / 255 条评论；前一快照 2026-12-16 23:50 UTC 为 540 分 / 178 条评论），入库 119 条评论；归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 16 日 19:58 UTC，一个叫 Own Your Phone 的团体把一份欧洲公民倡议（European Citizens' Initiative，ECI）发到了 HN。页面主标语只有两行：They take your phone. We fight back.。副标题把症状说得很具体——银行、公共服务和身份应用正在把非原厂系统排除在外，限制用户「如何使用我们自己的手机」。

诉求清单是三条：所有硬件无条件解锁 bootloader，并允许用自定义密钥 relock，不需要厂商许可，也不损失保修；禁止封闭的硬件认证（点名 Play Integrity）阻断替代操作系统与自定义 ROM；保证软件可维修性，让设备可以脱离原厂维护与更新。

页面给了三条理由。环境与可持续：厂商停止更新后设备变得不安全，而每年有数百万台功能完好的手机和平板仅仅因为系统过期被丢弃。欧盟数字主权与市场竞争：欧盟的软件开发者做不出替代操作系统，因为美亚硬件巨头用锁定的 bootloader 和严格的认证拦住安装。消费者权利与所有权：如果你不能修改自己买下的设备的基础软件，你不过是租用了它——开放 bootloader 把财产权还原到数字时代。

进度条停在第一格，一共四步：起草技术诉求与正式请愿书 → 向欧盟委员会正式提交并审阅 → 在欧盟境内收集 100 万个已验证签名 → 欧洲议会辩论并出台有约束力的法律。参与方式有三种：在 Matrix 上帮忙起草请愿、翻译材料、做工具和策略；转发扩散；订阅政策与立法进展的 RSS。页面为支持组织留了位置。

这条帖子在 HN 上炸开。12 月 16 日 23:50 UTC 的快照还是 540 分 / 178 条评论，到 12 月 17 日 04:58 UTC 已经是 862 分 / 255 条评论，归档在发稿前抓到其中 119 条。评论几乎立刻分成几条清晰的线路：解锁到底还有没有用（多数人一开始以为那是重点，很快发现并不是）、Play Integrity 算不算「封闭」、银行到底需不需要远程证明、法规能不能管住苹果和谷歌、脱离双寡头之后的日子怎么过，以及这份请愿背后到底站着谁。

## 讨论焦点

### 一、瓶颈已经不在 bootloader，在 Play Integrity

几乎所有支持者都以为这场讨论的题目是「解锁 bootloader」。最早给出反驳的人指出：解锁早就不再是瓶颈。

> "The real chokepoint here isn&#x27;t even locked bootloaders on their own anymore, it&#x27;s Play Integrity hardware attestation becoming mandatory for basic civic life (banking, transit, government digital IDs)." — jsieg [c:50925497]
> （译文：真正的瓶颈其实已经不是 bootloader 本身，而是 Play Integrity 硬件认证正在变成日常公民生活的必需条件——银行、公共交通、政府数字证件。）

这条回复被顶到最上面，下面立刻有人接住：

> "Remote attestation of hard- and software as a deceptive proxy for safety and security really needs to die a fiery death, and soon." — c0l0 [c:50925753]
> （译文：把硬件与软件的远程证明当成安全性的唬人代理，这套东西真该早点付之一炬。）

落到日常体验，有人举了 Google 推广这套机制的动作：

> "Google is actively nagging developers on the google play developer platform to enable integrity checks for their apps, they way google presents it to them is essentially a means to make their app more secure.<p>That&#x27;s why nowadays play integrity is the reason why you can not even install stupid things like the Mcdonalds app or buy the card game balatro." — some12 [c:50925989]
> （译文：Google 正在 Play 开发者平台上主动催开发者开启完整性检查，它给开发者的说法基本是「这样你的 app 会更安全」。<br>所以现在 Play Integrity 成了你连麦当劳 app 都装不上、连 Balatro 这张卡牌游戏都买不了的原因。）

反驳立刻来了——检查其实是可以绕过的：

> "ironically, you <i>can</i> play Balatro on Graphene et al.... by pirating it.<p>Hint: the integrity checking can be patched out from <i>any</i> app" — Pannoniae [c:50926330]
> （译文：讽刺的是，在 Graphene 之类的系统上你<i>照样能</i>玩 Balatro —— 靠盗版。<br>提示：完整性检查可以从<i>任何</i> app 里 patch 掉。）

但绕过的代价并不低，因为真正的校验发生在服务端：

> "So you can&#x27;t just patch the app, you have to mint a fake google token (very difficult) since the token is sent along with the api call, and then the banks backend server validates the token with google to make sure its a valid token." — dayone1 [c:50926403]
> （译文：所以你没法只 patch 客户端，你得伪造一个 Google token（很难），因为这个 token 会随 API 请求一起发出去，然后银行的后端服务器会拿它找 Google 校验，看它是不是有效的 token。）

### 二、「closed」这个词，是全部

主张不要立法废除证明机制的人，把矛头精准地对准了请愿书里的一个形容词：

> "No one&#x27;s calling for banning attestation. There&#x27;s a very important word in there that makes all the difference and that you appear to have missed, and the word is &quot;closed&quot;." — thepasch [c:50926053]
> （译文：没人主张废除认证机制。那句话里有一个非常重要的词，区别全在这里，而你们似乎漏掉了它——这个词是「封闭」。）

被指为「太过」的一方给出理由：认证本身是重要的安全功能：

> "This is too far. Attestation is too important of a security feature to legislate away. A new operating system needing to prove itself and gain trust in its security is not just it being &quot;blocked.&quot;" — charcircuit [c:50925901]
> （译文：这太过头了。认证是太重要的安全功能，不能靠立法取消。一个新的操作系统需要证明自己、赢得安全方面的信任，这不等于它被「封杀」。）

回应他的，是把认证拆成两种用途的论证：

> "Attestation between different parts of infrastructure an organization owns is a valuable security feature. Attestation of end-user devices is an unconscionable lock-in mechanism." — Zak [c:50926028]
> （译文：机构自己拥有的基础设施各部分之间的认证，是有价值的安全功能；而对终端用户设备做认证，是一种不可接受的锁定机制。）

于是「到底该禁什么」被重新定义了一遍：

> "I am calling for a ban on requiring attestation of end-user devices to access government and essential services." — Zak [c:50926414]
> （译文：我主张禁止的是「必须通过终端设备认证才能访问政府和基本服务」这件事本身。）

给出替代方案的人把「开放认证」讲得很具体：

> "We are okay with attestation but it has to be open, we want something to how computers work. Users decide what keys they enroll in secure boot and if they want to enable it or not, where users can even be their own trust of root and sign their operating systems" — polloRebozado [c:50926922]
> （译文：我们接受认证，但必须是开放的——我们要的是像计算机那样工作的机制：由用户决定在安全启动里登记哪些密钥、要不要开启，用户甚至可以自己做信任根、给自己的操作系统签名。）

### 三、银行真的需要远程证明吗

反对者还有一条更硬的论证：这根本不是安全问题。

> "That&#x27;s a red herring. A company that blocks running their apps on non-attested mobile devices, will allow you to open up Firefox and log into the company website, on the exact same unattested mobile device." — 0xbadcafebee [c:50927346]
> （译文：这是转移视线。一家公司在未认证的移动设备上不让跑它的 app，却允许你在同一台未认证的设备上打开 Firefox、登录它的网站。）

> "We need to get rid of attestation completely. All that should be needed to access a bank is a Web browser. I shouldn&#x27;t have to run a kernel or OS signed by anyone, or be forced to use any kind of app." — drnick1 [c:50925923]
> （译文：我们需要彻底摆脱认证。访问银行只需要一个网页浏览器。我不该被迫运行任何人的内核或签名系统，也不该被迫使用任何一种 app。）

现实层面的回答是：银行早就有 web 渠道，PSD2 甚至用法律强制要求强双因素认证。

> "Banks often have internet banking on the web, and they don&#x27;t know on what SW is that running. It&#x27;s ceratinly not their SW. And they deal with that." — megous [c:50926635]
> （译文：银行通常都有网页网银，他们根本不知道那跑在什么系统上。当然不是他们的系统。他们也照样处理。）

最被低估的替代方案来自银行卡芯片：

> "Many banks issue debit&#x2F;credit cards that have a chip on them with an execution environment that they already trust.<p>(Otherwise, one wouldn&#x27;t be able to use them e.g. to draw cash from an ATM.)<p>There should be an option to just use that chip. In fact, it&#x27;s how I can pull off daily driving a Linux phone in Germany (where PSD2 is in effect, so extra strong 2FA is required by law.)" — Hackbraten [c:50927037]
> （译文：很多银行发行的借记卡／信用卡里都带有一枚芯片，带有他们已经信任的执行环境。<br>（不然你也没法用它们在 ATM 取现金。）<br>应该有一个选项就是直接用这枚芯片。事实上，在德国（PSD2 生效，法律要求额外强力的双因素认证）我就是靠这个才能日常使用 Linux 手机。）

也有技术人员给出了更精细的拆法：认证不是一道开关，而是几档强度，银行可以自己挑：

> "The bank might require &quot;basic integrity&quot; in the verdict, which allows an unlocked bootloader and non-Google-certified devices. It might require &quot;strong integrity&quot;, which enforces a manufacturer-signed and Google-trusted OS image and security updates within the past year." — tadfisher [c:50926661]
> （译文：银行可以在判定结果里要求「basic integrity」，那允许解锁的 bootloader 和未经 Google 认证的设备；也可以要求「strong integrity」，那会强制要求厂商签名、Google 信任的系统镜像，以及一年以内的安全更新。）

最后是提醒：别把认证当成人人喊打的东西——它作为多因素之一时并没人反对。

> "If it was being used as one factor of many in a process that triggers some sort of secondary verification, I don&#x27;t think many people would object to it. It&#x27;s being used as a hard requirement to access certain services, some of which are arguably essential." — Zak [c:50926207]
> （译文：如果它只是多因素之一、触发了某种二次验证，我不认为会有多少人反对。问题在于它被当成访问某些服务的硬性前提，而这些服务有些可以说是最基本的。）

### 四、法规能不能管住苹果和谷歌：USB-C 的旧账

支持请愿最有力的论据，是欧盟逼出了 USB-C：

> "Regulation absolutely is the answer, just look at how we were able to get usb c on iphone. That worked, and just making other phones that had no chance in the market would leave people locked in by network effects without the benefit." — hashmap [c:50926528]
> （译文：法规当然是对的，看看我们是怎么把 USB-C 逼上 iPhone 的。这招奏效了；如果只是让那些本来就没有市场的手机存在，人们只会被网络效应锁死，却得不到好处。）

但反对者的反驳同样具体——Apple 会用软件再锁一遍：

> "Don&#x27;t they prevent companies from making Mac accessories with the USB-C MFi chip?<p>That&#x27;s the exact reason why regulation won&#x27;t help. Sure you have USB-C, we will lock it using software. Then you regulate, then they will figure out another way. Rinse and repeat" — gonzalohm [c:50927244]
> （译文：他们不是也用 USB-C 的 MFi 芯片阻止别人做 Mac 配件吗？<br>这正是法规没用的原因。行，你有 USB-C，我们就用软件再锁上。然后你去立法，他们再想出别的招。来，拉锯。）

时间线被另一位评论者拉得更长：

> "My recollection of the timeline is that Apple said they would use a compatible charger, the EU held off on regulation because the industry was clearly cooperative, then Apple did its usual &quot;screw our customers&quot; thing and went back on their word, and then a decade later the EU stopped buying their bullshit, USB-C became mandatory, and now Apple suddenly releases mobile devices with USB-C." — lucb1e [c:50928136]
> （译文：我印象里的时间线是：Apple 说会换成兼容接口，欧盟因为行业看起来很配合就没有急着立法，然后 Apple 照惯例「坑自己客户」、说话不算话；又过了十年，欧盟不再吃这一套，USB-C 变成强制标准，于是 Apple 突然就开始发 USB-C 的手机了。）

最尖锐的总结，来自把「不立法」和「无法无天」划等号的人：

> "If regulation isn&#x27;t the answer, then we&#x27;ve entered lawlessness and essentially all three rules are out the window - which phone OS you choose is the least of your problems." — BLKNSLVR [c:50927383]
> （译文：如果连法规都不是答案，那我们就进入无法无天的状态，三条规则基本全部作废——到时候你用哪套手机操作系统反而是最不重要的问题。）

### 五、脱离双寡头之后的日子怎么过

有人在认真报告自己怎么活：

> "Been daily driving it for years with no second phone. It&#x27;s abysmally slow but works, ish.<p>The single biggest annoyance currently are overreachy WAF snake oil services that are unaware of Linux phones being a thing and have started flagging them as bots. It&#x27;s manageable but feels like a cat and mouse game that I never signed up for." — Hackbraten [c:50926897]
> （译文：我已经拿它当主力机用了好几年，没有第二台手机。慢得离谱，但大体能用。<br>目前最大的麻烦是那些越界的 WAF 和安全玄学服务——它们不知道 Linux 手机这回事，开始把我标成机器人。这还能应付，但感觉像是一场我根本没同意加入的猫鼠游戏。）

另一派选择两台手机：

> "I&#x27;ve gone with the &#x27;2 phones Nelson&#x27; approach where I carry a Linux phone for my basic daily driver stuff (email, text messaging, calling, browsing) and then still have a Pixel for all the other stuff I need Google Play for such as streaming services, music services, banking apps and a few other random apps that won&#x27;t run on my UT phone." — burningChrome [c:50927607]
> （译文：我用的是「两台手机 Nelson 式」方案：一台 Linux 手机负责日常主力功能（邮件、短信、通话、浏览），另外留一台 Pixel 应付所有需要 Google Play 的事——流媒体、音乐服务、银行 app，还有一堆在 Ubuntu Touch 上跑不起来的杂七杂八。）

「自由手机到底行不行」本身也是分歧点：

> "I love this, but trying to affect this sort of change with the Apple&#x2F;Google duopoly is a fools errand.<p>GNU&#x2F;Linux phones, meanwhile, are getting more and more awesome all the time." — neilsimp1 [c:50925924]
> （译文：我很支持这件事，但想靠这个去撼动 Apple／Google 双寡头是个愚蠢的错误。<br>不过与此同时，GNU／Linux 手机正变得越来越厉害了。）

> "GNU&#x2F;Linux phones are a deadend. Free Android (the AOSP) is the right Linux foundation for mobile devices, already exists, works, and has millions of high quality apps." — drnick1 [c:50926178]
> （译文：GNU／Linux 手机是死路。自由 Android（AOSP）才是移动设备正确的 Linux 基座：它已经存在、能用，还有几百万个高质量 app。）

这句当场被要证据：

> "Regardless of how well it works, I&#x27;m not going to touch any OS controlled entirely by Google with a 10 foot pole. Google has enough power already, I don&#x27;t need it to develop the next version alone and behind closed doors." — Hackbraten [c:50926791]
> （译文：不管它做得多好，我都不会碰一套完全由 Google 掌控的操作系统。我不会用十英尺长的杆子去捅它。Google 的权力已经够大了，我不需要它再关起门来独自开发下一个版本。）

Google 生态之外的 app 怎么办，也有具体答案：

> "I never had an Android device with a Google account yet I have access to most proprietary apps if needed, either through something like Aurora Store or by downloading the APKs through e.g. apkmirror.com." — hagbard_c [c:50927377]
> （译文：我从来没用过带 Google 账号的 Android 设备，需要的时候照样能用大部分专有 app——靠 Aurora Store 之类的工具，或者从 apkmirror.com 直接下 APK。）

> "So, no, you don&#x27;t need to have a Google account or Google services or any proprietary Google software on an Android device to access the &#x27;millions&#x27; of apps on the &#x27;Google ecosystem&#x27;, you can use most of them without problems on Google-free devices." — hagbard_c [c:50927377]
> （译文：所以：不，你不需要 Google 账号、不需要 Google 服务、不需要任何 Google 专有软件，也能在「无 Google」的设备上用到「Google 生态」里那几百万个 app 中的大部分。）

具体到机型，评论区给的清单比想象中长：

> "Probably the Fairphone is a good bet (hardware has vendor support until 2033), along with the Jolla mentioned in a sibling comment, FLX1S+ (~2024) says it will have long-term Linux support but is sold out apparently (maybe available second hand), Volla Phone Quintus (also 2024) is still being made... there&#x27;s probably more" — lucb1e [c:50926736]
> （译文：Fairphone 大概是个稳妥选择（硬件支持到 2033 年），还有前面那位提到的 Jolla；FLX1S+（约 2024 年）说会提供长期 Linux 支持，不过看起来已经卖光了（也许能买到二手）；Volla Phone Quintus（也是 2024 年）还在生产……大概还有别的。）

Purism 则刚放出了 PureOS Dawn 的 alpha 版本，同样支持 Librem 5。

### 六、请愿背后是谁：一个叫 Unified Attestation 的疑云

最尖锐的怀疑来自一位评论者，他指控这份倡议的支持方本身就是同一套玩法的玩家：

> "And note that the proponents of this initiative (Murena and e&#x2F;OS&#x2F;, which is just the same people) are pushing for their own attestation mechanism" — fabrice_d [c:50925963]
> （译文：还有一点：这份倡议的推动方（Murena 和 e／OS／，其实是同一批人）正在推他们自己的认证机制。）

> "Their playbook is always &quot;same as the bad guys, but trust us we are nice&quot;." — fabrice_d [c:50925963]
> （译文：他们的剧本永远是「跟坏人一样，只是请相信我们是好人」。）

被点名的一方逐条否认：

> "In general, providing an alternative for banks to verify these FOSS ROMs (so long as they feel the need to) does not seem incompatible with simultaneously pushing for this locking not to be a thing in general." — lucb1e [c:50926406]
> （译文：一般来说，给银行提供一种验证这些自由软件 ROM 的替代方案（只要他们觉得有必要），跟同时主张「这种锁定本身就不该存在」并不冲突。）

> "Not the same people, not the same initiative." — severine [c:50926540]
> （译文：不是同一批人，也不是同一个倡议。）

最终被摆上桌的是一条更精确的事实：Google 公开说过不要基于认证做封禁，但开发者们自己在做。

> "I know at least Google says that you should not implement blocks based off of attestation. It is developers doing this." — charcircuit [c:50929534]
> （译文：我至少知道 Google 说过，不应该基于认证去做封禁。做这件事的是开发者。）

> "The fact that it implements blocks based on attestation in its own Wallet, Waymo, and RCS messaging products suggests it does not actually oppose blocking based on attestation." — Zak [c:50930154]
> （译文：它在自己的 Wallet、Waymo 和 RCS 消息产品里都实现了基于认证的封禁——这说明它并不真的反对基于认证的封禁。）

流程本身也被嘲笑了一番：一份要走完「征集百万签名 + 欧洲议会辩论」的程序，被吐槽成又一轮 GDPR 式登记：

> "It&#x27;s because the plan to own your devices starts with a preliminary registration after you consent to the GDPR policy that notifies you of your rights to be uninformed about the related upcoming EU initiatives and other planning decisions that will be made in the near future." — 1970-01-01 [c:50926072]
> （译文：原因是这个「拥有自己的设备」计划要从一次初步登记开始：你先同意一份 GDPR 政策，它通知你有权不知道即将到来的相关欧盟倡议和近期要做的其他规划决定。）

### 七、跑题的支线：把广告挡在手机本地

讨论后期跑到了另一个话题：既然硬件是自己的，是不是该让手机自己把广告挡掉。

> "100% Support this.<p>I have a dream we will be able to use ML models inside our phones to filter out brainrot (Semantic Adblock)." — oxedom [c:50925917]
> （译文：百分之百支持。<br>我有个梦想：我们能在手机里跑机器学习模型，把「脑腐」过滤掉（语义级广告拦截）。）

> "There are so, so many ads out there that you could probably easily train an ANN or similar on all of them, classifying them as &quot;malicious&quot; (regardless of whether such is actually true, I think it&#x27;s a reasonable assumption that 99 percent of ads are malicious). When it comes to ads, a model which over-blocks is IMO far better than one that under-blocks." — ethin [c:50927014]
> （译文：外面实在有太多广告了，你大概很容易就能拿它们训练一个 ANN 之类的模型，把它们分类成「恶意」（不管这是否属实，我倒觉得「99% 的广告都是恶意的」是个合理假设）。就广告而言，一个宁可多拦的模型，我认为远好过一个漏拦的。）

这条支线甚至已经有了能跑的成品：

> "I&#x27;ve been building this. Right now it uses openrouter, but on-device will be possible once there&#x27;s enough of a dataset. The browser extension works on most social media sites." — wduncan [c:50928305]
> （译文：这个东西我在做。现在它还依赖 openrouter，等数据集够了就能完全跑在设备上。浏览器插件在大多数社交网站上都能用。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 瓶颈 | jsieg | 瓶颈早已不是 bootloader，而是 Play Integrity 成了公民生活的必需条件 |
| 瓶颈 | c0l0 | 远程证明是安全性的唬人代理，该早点烧掉 |
| 现状 | some12 | Google 催开发者开完整性检查，连 Balatro 都因此装不上 |
| 现状 | Pannoniae | 完整性检查可以从任何 app 里 patch 掉 |
| 现状 | dayone1 | patch 客户端没用，token 要由服务端找 Google 验 |
| 定性 | thepasch | 没人要禁认证，区别全在「封闭」这个词 |
| 定性 | charcircuit | 认证是重要的安全功能，不能靠立法取消 |
| 定性 | Zak | 机构内部的认证有价值，对终端设备认证是锁定机制 |
| 定性 | polloRebozado | 可以接受认证，但要开放：用户自己当信任根 |
| 银行 | 0xbadcafebee | 同一台未认证手机上能开 Firefox 登录网站，这是转移视线 |
| 银行 | drnick1 | 访问银行只需要一个浏览器 |
| 银行 | megous | 网页网银早就在处理「不知道跑在什么系统上」 |
| 银行 | tadfisher | 认证是分档的：basic 允许解锁，strong 才强制厂商签名 |
| 银行 | Hackbraten | 银行卡芯片 + PSD2 才是关键，Linux 手机靠它日常使用 |
| 银行 | Zak | 认证当多因素之一没人反对，当硬性前提才有问题 |
| 立法 | hashmap | USB-C 就是监管逼出来的 |
| 立法 | gonzalohm | 苹果会用 MFi 芯片、用软件把 USB-C 再锁回去 |
| 立法 | lucb1e | Apple 说话不算数，十年后欧盟不再买账 |
| 立法 | BLKNSLVR | 不用法规就等于无法无天 |
| 生活 | Hackbraten | Linux 手机当主力机多年，最大敌人是乱标机器人的 WAF |
| 生活 | burningChrome | 两台手机方案：一台 Linux，一台 Pixel |
| 生活 | neilsimp1 | 想撼动双寡头是愚蠢错误，但 Linux 手机越来越厉害 |
| 生活 | drnick1 | GNU/Linux 手机是死路，自由 Android（AOSP）才是正解 |
| 生活 | hagbard_c | 不登录 Google，也能拿到大部分专有 app |
| 生活 | lucb1e | Fairphone 硬件支持到 2033 年，可选机型比想象的多 |
| 归属 | fabrice_d | 推动方（Murena、e／OS／）在推自己的认证机制 |
| 归属 | lucb1e | 提供替代认证方案与反对锁定并不冲突 |
| 归属 | severine | Unified Attestation 是 Volla 的事，不是同一批人 |
| 归属 | charcircuit | Google 嘴上说别基于认证封禁，做的是开发者 |
| 归属 | Zak | Google 自家的 Wallet、Waymo、RCS 里就在用认证封禁 |
| 支线 | oxedom | 想在手机里跑模型过滤掉「脑腐」广告 |
| 支线 | ethin | 广告分类模型宁可多拦也别漏拦 |
| 支线 | wduncan | 本地广告过滤插件已经在多数社交网站跑通 |

## 总体情绪

这条讨论的情绪底色是「支持，但比请愿书清醒」。支持的声音很多，理由也很具体：解锁只是第一步，真正的墙在 Play Integrity、在银行的硬性前置条件、在开发者自己一行行写下的封禁逻辑里。反对的声音同样具体，不是「自由软件情怀」，而是 Apple 的前科、MFi 芯片、十年后终于落地的强制标准，以及「先有 USB-C、再用软件锁回去」的循环。这场讨论的分歧被压缩成两个东西：一个词——closed；一个问题——远程证明到底该不该存在。

更真实的底色藏在那些真的把 Linux 手机当主力机的人身上：Akamai 之类的 WAF 还在乱标机器人，有人靠银行卡芯片在德国过关，有人干脆带两台手机，有人从来没登录过 Google 账号却照样装得上专有 app。这些细节让这场讨论第一次不像立场辩论，而像一份用户报告。

所以结尾还是回到请愿书上那句被反复引用的话：买下来的设备如果改不了，那它就只是租的——而今天真正能证明「这是你的手机」的那把钥匙，还握在 Google 手里。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Own Your Phone（主帖，862 分 / 255 条评论） | <https://news.ycombinator.com/item?id=50925154> |
| 2 | Own Your Phone 倡议页（正文抓取 4309 字符） | <https://www.ownyourphone.org/> |
| 3 | Unified Attestation（被质疑与该倡议有关的认证机制） | <https://uattest.net/> |
| 4 | Volla 关于页（评论中给出的另一处归属说法） | <https://volla.online/en/about/> |
| 5 | 欧洲开放替代 Play Integrity 联盟报道（评论中引用） | <https://korben.info/en/european-consortium-open-source-alternative-google-play-integrity.html> |
| 6 | PureOS Dawn alpha 发布说明（Purism） | <https://puri.sm/posts/pureos-development-report-dawn-alpha-released/> |
| 7 | tolerance.lol（评论中提到的本地广告过滤原型） | <https://tolerance.lol/> |
| 8 | Obtainium（评论中提到的 APK 分发工具） | <https://obtainium.imranr.dev/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 862 分 / 255 条评论，归档快照 2026-12-17 04:58 UTC，前一快照 2026-12-16 23:50 UTC 为 540 分 / 178 条评论，入库 119 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

倡议页中的四阶段流程、100 万签名门槛、三项参与方式与三条诉求，均转述自 ownyourphone.org 页面本身；ECI 能否真正走到立法阶段、页面所列支持组织的名单与各自立场，本文未独立核实。文中关于 Murena、e／OS／、Unified Attestation、Volla 之间的归属指控与否认，均为评论者之间的相互指认，本文未作事实判定。Play Integrity 的 basic／strong 判定层级、PSD2 对双因素认证的法律要求、Fairphone 硬件支持到 2033 年、PureOS Dawn alpha 与 Volla Phone Quintus 的在售状态，同样转述自评论者，可能已过时。文中所列请愿签署方式与参与入口以倡议页当时状态为准。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
