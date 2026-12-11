---
layout: post
title: >-
  九年的 App 从欧洲消失：Apple 的沉默，与一份没填完的 DSA 表格 — HN 讨论摘要
date: 2026-12-11
hn_id: 50616933
categories: [articles]
excerpt: >-
  开发九年的开源笔记应用 FSNotes 从欧洲 App Store 消失，作者发公开信控诉 Apple 无视工单；
  评论区却在荷兰商店的缓存页里找到另一条线索——他还没被验证成「交易者」。
tagline: >-
  苹果一声不吭下架，缓存页替它开了口。
---

> 来源：HN 讨论主帖 [Apple removed my open-source app from EU App Stores after 9 years](https://news.ycombinator.com/item?id=50616933)（643 分，173 条评论），指向开发者 Oleksandr Hlushchenko（HN 用户 `fluder`）在 FSNotes 仓库发布的公开信 [Discussion #2056](https://github.com/glushchenko/fsnotes/discussions/2056)（2026-11-23）。本篇为 single post 模式。主帖 2026-11-23 18:48 UTC 发布，归档快照 2026-12-09 20:09 UTC（643 分 / 173 条评论），入库 143 条评论；归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

FSNotes 是一个面向 macOS 与 iOS 的开源笔记应用，作者 Oleksandr Hlushchenko 是乌克兰的独立开发者，已经维护了九年。11 月 23 日，他在项目的 GitHub Discussion 里发了一封公开信，标题是《Apple 在九年之后把我的开源应用从欧洲 App Store 移除，并且一直无视我的支持请求》。

事情的起点很具体：他没有收到 10 月的销售分成。这在他这里是老问题，以往的解决方式是联系 Apple 支持，但这次没有奏效。他开了两张工单——**11 月 5 日的 Case ID 23353628，11 月 17 日的 Case ID 23573022**——按他的说法，从 11 月 5 日起没有收到任何一次回复。他称自己已经在 App Store Connect 里补齐了欧盟《数字服务法》（DSA）要求的合规信息，并提交了乌克兰政府商业登记处的官方文件；他是合法注册、依法纳税的个体经营者，但「显然这还不够，又或者根本没有人在看我的材料」。

公开信里最刺眼的一段是失去曝光后的连锁反应：应用正在丢失 App Store 的排名与搜索结果位置，九年积累的可见度、口碑和可发现性「就在眼前一点点消失」。他写道，即便 Apple 明天恢复上架，谁来还他排名、时间和收入。他强调自己不要特殊待遇，只要求有人看一眼文件、解释限制、给一个解决机会，并号召读者用点赞和转发把这封公开信推到 App Store 团队面前。FSNotes 的源码和免费构建仍在 GitHub 上，但他说没有收入，这类独立项目很难活下去。

需要先记住一个细节：这封公开信的标题写的是「EU App Stores」，也就是**欧洲区的 App Store**。这个范围限定，正是后面整场讨论反转的入口。

## 讨论焦点

### 一、标题与事实对不上：到底是谁下架了谁

最先拆台的不是开发者，而是评论者。ggreer 做了两件很朴素的事：查其他区的商店，翻缓存页。

> "The app is still available in the US &amp; UK app stores, so it was probably removed due to the EU&#x27;s DSA. A cached copy of the Netherlands app store link[1] says, &quot;Oleksandr Hlushchenko heeft zich niet geïdentificeerd als een handelaar van deze app&quot; ..." — ggreer [c:50618419]
> （译文：这款应用在美国和英国的 App Store 仍然在架，所以它很可能是因为欧盟的 DSA 被下架的。荷兰 App Store 链接的一份缓存显示：「Oleksandr Hlushchenko 尚未将自己认证为该应用的交易者。」）

那句荷兰语翻译过来是「尚未将该应用认证为交易者」，而「已认证的交易者身份并不是一劳永逸的，可能因为各种原因失效，比如地址变更」。这把「Apple 无理由全球封杀」换成了「某个区域的合规状态掉了」——两件事的严重程度完全不同。

ggreer 顺带提了一条流程事实：Apple 下架应用时，几乎总会给出说明；而作者既没说自己交易者验证的状态，也没贴 App Store Connect 里那条 pending / incomplete / rejected 的提示。

> "When Apple removes your app from an app store, there&#x27;s almost always a message saying why." — ggreer [c:50618419]
> （译文：当 Apple 从某个 App Store 下架你的应用时，几乎总会有条消息说明原因。）

有评论只用「仍在其他区」这一件事就做出了推断。

> "The fact that this app was only removed from European app stores (I still see it) suggests that some EU regulation may be the problem." — kps [c:50617984]
> （译文：这款应用只从欧洲的 App Store 被移除（我这边还能看到），这说明问题可能出在欧盟的某项监管上。）

争议最集中、也最不留情的一条追问，直接指向时间线。

> "Why did it take you 9 years to verify as a trader under DSA? There were many opportunities to do this earlier and without the downtime. ... Your app is paid and you declare you are a trader - you need to respect the laws or have your app removed." — thih9 [c:50619198]
> （译文：为什么你花了 9 年才在 DSA 下验证为交易者？早就有很多机会做这件事，而且不必承受停机……你的应用是收费的，你声明自己是交易者——你需要遵守法律，否则应用就会被移除。）

这里的分歧其实很干净：作者讲的是「处理方式」——沉默、无解释、无申诉入口；反方讲的是「合规事实」——欧洲区下架更像是交易者身份没走完流程，而不是 Apple 随机动手。两边都在说真话，但说的不是同一件事。

### 二、作者自曝：DSA 还在 pending，帖子是 AI 写的

讨论进行到中段，作者本人上来补了两条关键信息，而这两条恰好同时削弱了他的叙事。

> "1. Yes, DSA is pending<br>2. Yes, I&#x27;m not very good at writing stories, so I used AI to edit and organize this post." — fluder [c:50618727]
> （译文：1. 是的，DSA 还在 pending。2. 是的，我不太会写故事，所以我用 AI 来编辑和整理这篇帖子。）

「DSA 还在 pending」这一句，等于侧面确认了下架与合规状态有关；「用 AI 编辑」这一句，则让帖子从「受害者的第一手陈述」变成了「加工过的文本」。评论区很快有人把 Pangram 的 AI 检测结果贴了出来，指出这篇 GitHub 帖子大部分是 AI 写的。

有意思的是，作者并不认为用 AI 有问题。他提交文件后应用立刻消失，而他认为重点从来不是文件写得好不好。

> "The app was deleted right after I submitted my documents. At least, that&#x27;s what users told me afterward." — fluder [c:50619724]
> （译文：应用就在我提交文件之后被删掉了。至少，这是用户事后告诉我的。）

> "I respect the law and submitted the documents as soon as I was asked to. I don&#x27;t have a team of lawyers who keep track of every piece of legislation in the world. That&#x27;s not even the point—why is there no communication?" — fluder [c:50619792]
> （译文：我尊重法律，一被要求就提交了文件。我没有一个律师团队去追踪世界上的每一条立法。这甚至不是重点——为什么完全没有沟通？）

但「AI 写作」这根线，很快被反过来用成了解释审核系统为何失灵的论据。thih9 的说法相当刻薄，却给「为什么没人回」提供了一个系统性答案。

> "There’s no communication because everyone is sending AI stories like yours (which the author admitted earlier[1]) - and human reviewers are overwhelmed." — thih9 [c:50619858]
> （译文：之所以没有沟通，是因为每个人都在发像你这样的 AI 故事（作者本人早前已经承认了）——而人工审核员已经不堪重负。）

这条逻辑未必公允——「因为帖子里有 AI，所以你的工单该被无视」显然不成立——但它点出了一个更大的背景：当申诉文本也批量生成之后，靠人读工单的系统会先崩掉。这一点在后面的客户支持吐槽里会反复出现。

### 三、Apple 开发者支持：一个公共的黑洞

如果说这场讨论有一个近乎全票通过的议题，那就是 Apple 开发者支持有多糟。抱怨不是抽象的，几乎每个人都带着日期和工单号来。

> "Apple developer support is the worst. I&#x27;ve had a number of cases with them over the years, and as far as I can recall they&#x27;re the worst customer support I&#x27;ve ever experienced in my life, from any company. Atrocious." — lapcat [c:50618019]
> （译文：Apple 的开发者支持是最差的。这些年我跟他们打过不少交道，就我记忆所及，他们是我这辈子遇到过的最差客服，随便哪家公司都算。糟糕透顶。）

> "I submitted a security issue with them on November 3rd. Got a basic generic reply at 11:41 PM on November 15th, I&#x27;m going to guess from India. Replied back November 16th. Still have yet to get another reply." — bnycum [c:50618396]
> （译文：我 11 月 3 日给他们提交了一个安全问题。11 月 15 日晚上 11:41 收到一封模板回复（我猜是从印度发来的）。11 月 16 日我回了信。至今没再收到任何回复。）

也有人把这次事件上升成一个更普遍的现象：正式的客服渠道失灵，只剩「把事闹大」这一条路。这句几乎是整场讨论的注脚。

> "It&#x27;s crazy that &quot;upvotes&quot; are now the de-facto entry barrier for official customer support." — notrealyme123 [c:50617395]
> （译文：荒唐的是，「点赞」如今成了获得官方客服的准入门槛。）

值得分清的是：这里的抱怨对象是「支持速度」，不是「下架决定」。也就是说，即使下架在合规上站得住脚，Apple 的沉默依然被独立地判了一次有罪。

### 四、DSA 的合规账：成本到底该谁付

评论区里有一条来自同行的经验，把「几天没回」放进了现实尺度。

> "It took our app a month to get EU DSA approval on App store after the recent EU rule change in October ... Sounds like he&#x27;s only waited &lt;3 weeks." — dmix [c:50618601]
> （译文：在 10 月那次欧盟新规之后，我们的应用花了一个月才拿到 App Store 的 EU DSA 审批……听起来他才等了不到 3 周。）

审批要一个月，是一个可以参考的基准。但这并不等于「等三周就该接受无回应」——它只是说明，把 DSA 当成即时生效的开关，本身就是误解。

另一条抱怨针对规则本身的设计。

> "I find the DSA a bit poor for individual developers. If you&#x27;re classed as a trader, you have to publish a postal address, phone number and email address on your EU app listing." — whh [c:50618708]
> （译文：我觉得 DSA 对独立开发者不太友好。一旦你被归为交易者，就必须在欧盟的应用页面上公开邮寄地址、电话和邮箱。）

对个人开发者来说，公开住址不是「填个表」，而是要权衡成本与风险。这也解释了为什么有些人会拖着不认证，或者根本没意识到「认证过一次还会失效」。

而对这套「我也不懂全球立法」的说法，反对意见同样直接：收费就意味着进入了受监管的角色。

> "So, it&#x27;s not just a free hobby project for public good. They are a trader and they need to declare themselves as one ..." — busymom0 [c:50619015]
> （译文：所以，它并不是一个为了公益的免费业余项目。他们是交易者，就需要申报自己是交易者……）

> "You also don&#x27;t have a right to sell your product in every jurisdiction in the world. ... as soon as you started charging, the rules started applying." — reaperducer [c:50620418]
> （译文：你也没有权利把产品卖到世界上的每一个管辖区。……只要你开始收费，规则就开始适用了。）

这套「入乡随俗」的论调有它的道理，但回避了一个问题：当平台既是规则的解释者、又是唯一的申诉窗口时，开发者即使愿意合规，也未必知道下一步该做什么。dmix 提到的另一种可能是，审核团队正被大量 AI 生成的应用和申诉淹没——这和上文的「AI 帖」线索在此接上了。

### 五、App Store 是不是垄断：老争论换了个入口

讨论绕了一圈，还是回到了那个老问题：iOS 上只有一个商店，算不算垄断。

反方先给出了最朴素的反例。

> "no it&#x27;s not, because i am not forced to use it. i can do my shopping elsewhere. but i can&#x27;t get iphone apps elsewhere." — em-bee [c:50617719]
> （译文：不，并非如此，因为我没有被迫使用它。我可以去别处买东西。但我没法从别处获取 iPhone 应用。）

支持「垄断需要结合市场定义」的一方则试图把「便利店」类比拆开。

> "Legally the sole connivence store inside an apartment building is a monopoly. Legal monopolies are common and judged in a wider economic context than which lease you sign, amusement park you visit." — Retric [c:50617604]
> （译文：从法律上讲，公寓楼里唯一的便利店也是垄断。合法的垄断很常见，评判要放在更宽的经济背景里，而不是你签了哪份租约、去了哪家游乐园。）

这类争论在 HN 上已经重复过很多次，这次的增量不在法理，而在体感：当平台可以不下架、也可以随时下架，开发者与其争论「是不是垄断」，不如先把合规状态和申诉路径搞清楚。而对普通用户来说，讨论结束后 App 依然在 US / UK 商店里，欧洲区的那份「消失」更像一张待补的表格，而不是一场封锁。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 应用在美英仍在架，问题可能出在 DSA | ggreer / kps | 荷兰商店缓存说作者「尚未认证为交易者」 |
| Apple 下架通常会给出原因 | ggreer | 但他既没贴状态，也没说验证进度 |
| 花了 9 年还没完成交易者认证 | thih9 | 收费即受监管，不合规就该移除 |
| 作者确认 DSA 仍在 pending | fluder | 还承认用 AI 编辑了公开信 |
| 帖子是 AI 写的，削弱了可信度 | ggreer / thih9 | Pangram 判定大部分为 AI 生成 |
| AI 申诉淹没了人工审核 | thih9 | 没沟通是因为审核员已经不堪重负 |
| Apple 开发者支持差到全票通过 | lapcat / bnycum | 有工单号、有日期，就是没回复 |
| 官方渠道失灵，只能靠点赞施压 | notrealyme123 | 「点赞」成了客服准入的门槛 |
| DSA 审批本就要一个月 | dmix | 他才等了不到三周 |
| DSA 对个人开发者不友好 | whh | 被归为交易者就得公开住址电话邮箱 |
| 收费即进入受监管角色 | busymom0 / reaperducer | 没有在全世界卖东西的天然权利 |
| iOS 只有一个商店就是垄断 | em-bee | 我可以不用，但我拿不到别处的 iPhone 应用 |
| 垄断要看市场怎么定义 | Retric | 公寓楼里的唯一便利店也是垄断 |

## 总体情绪

这场讨论的情绪有一个清晰的转折。开头是同情——「九年级的独立应用被大公司一声不吭干掉」，几乎没有人愿意站在 Apple 那边；中段开始变味——当作者承认 DSA 还在 pending、帖子由 AI 编辑，评论区的重心从「Apple 太狠」滑向「你是不是漏说了什么」；到结尾，最热闹的部分已经不是下架本身，而是 Apple 客服有多烂、DSA 对个人开发者有多难、以及 AI 生成的申诉如何把审核员逼到墙角。

有意思的是，最后几乎没有人认为 Apple 做得对。大家只是把「恶意封杀」换成了一张更冷的账单：合规状态会失效，支持工单会石沉大海，收费意味着进入监管，而唯一的申诉通道，可能正被成千上万篇 AI 写成的公开信堵死。

真正让人不舒服的地方不在于某个应用消失，而在于这条链条上每一环都能说「我按规则办事」——平台按规则下架，开发者按规则提交，监管按规则等待——结果却是一个九年的项目在欧洲区人间蒸发了几周。规则没有坏，坏的是规则之间那条没有人负责的缝隙。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Apple removed my open-source app from EU App Stores after 9 years（HN 主帖） | <https://news.ycombinator.com/item?id=50616933> |
| 2 | Apple Removed FSNotes from European App Stores After 9 Years（GitHub Discussion #2056 公开信） | <https://github.com/glushchenko/fsnotes/discussions/2056> |
| 3 | FSNotes 源码仓库 | <https://github.com/glushchenko/fsnotes> |
| 4 | FSNotes macOS（App Store 页面） | <https://apps.apple.com/app/id1277179284> |
| 5 | FSNotes iOS（App Store 页面） | <https://apps.apple.com/app/id1346501102> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 643 分、173 条评论；归档快照 2026-12-09 20:09 UTC，入库 143 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 FSNotes 下架经过、工单编号、DSA 合规材料与乌克兰商业登记文件等事实，均来自开发者本人的公开信及其在讨论中的陈述，本文未做独立核实。评论者引用的荷兰 App Store 缓存文案、Pangram 的 AI 检测结果、Apple 下架通知机制与 DSA 交易者验证规则，均为评论者单方提供，本文未做独立核实。

评论者提出的判断与主张（包括是否构成垄断、下架与合规状态的具体因果关系、审核团队负载的估计，以及对 Apple 支持质量的评价）由评论者自行给出，本文未核实。引文中出现的第三方链接来自评论者原帖。

本文涉及的欧盟监管与跨境合规内容属公开讨论范畴，所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：deepseek/deepseek-flash</em>
</div>
