---
layout: post
title: >-
  钱退回来了，域名就归我：Wix 与一场 .com 域名转移纠纷 — HN 讨论摘要
date: 2026-12-20
hn_id: 50962809
categories: [articles]
excerpt: >-
  一个持有多年 .com 域名的用户把域名转入 Wix，随后被退款、账号被锁，身份证与银行卡照片
  只能走邮件发送，EPP 代码被拒。最后 Wix 告知：钱既然退了，域名已登记在自己名下。
  727 分、195 条评论吵的不是谁该赢，而是转移失败之后，域名究竟还在谁手里。
tagline: >-
  注册商说钱退了域名就归它，评论区说这条规矩从来不存在。
---

> 来源：HN 讨论主帖 [Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809)（发稿时 727 分 / 195 条评论，2026-12-19 08:04 UTC 上线，发帖人 0-day）。主帖为自述贴，无外部正文链接。归档快照 2026-12-19 16:38 UTC 入库 106 条评论（原始 195 条，归档侧按互动量筛选）；同日 16:39 UTC 的列表快照记录该帖 712 分 / 213 条评论。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为讨论位置与内容价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> 事实边界：Wix 的退款、锁号、身份验证要求，以及「域名已登记在 Wix 名下」的说法，均转述自发帖人在评论区的自述与所贴邮件原文，本站未向 Wix 或原注册商独立核实。

## 原文概要

2026 年 12 月 19 日 08:04 UTC，一个叫 0-day 的用户在 HN 发帖，问的是有没有人遇到过类似的注册商锁号。他自述的事情按时间顺序是这样的：一个自己持有多年的 .com 域名，从原来的注册商转入 Wix；转入之后，Wix 把交易退了款，同时锁掉了他在 Wix 的账号——那个账号只有这一项活动，就是这次域名转移。

接下来是身份验证。Wix 通过邮件要求他提供身份证和银行卡照片，并且拒绝给出安全的 KYC 上传入口。按他的说法，他交上去的照片与 Registered Name Holder（RNH）和域名管理员的法定姓名完全一致，Wix 仍然不解锁账号，也不提供 Auth Code（也就是 EPP code）。他随后走了 ICANN 投诉流程，形容这段经历是：回信每两到三周才来一次，而且反复要求补交证据，其中一条补交要求是「你得先证明自己向 Wix 索取过 Auth Code」。

真正把讨论点燃的是 Wix 后来给出的那段理由。发帖人把它原样贴了出来，来源标注为与「Wix 的风控部门」的往来邮件：既然买这个域名的钱已经退给他了，他就不再是这个 .com 域名的登记所有人，域名现在登记在 Wix 名下，直到原本计划的到期日为止；既然域名已经不属于他，Wix 也就无法提供 EPP code。

727 分，195 条评论。这不是一个普通的技术求助帖——评论里出现的身份包括做了近三十年域名投资的人、专门代理域名纠纷的律师、十几家注册商的用户，以及一个把域名放进 Cloudflare、把邮件放进别处的运维。前排的争论几乎都指向同一件事：Wix 那条「退款即失去所有权」的逻辑，在域名转移的规则里并不成立。往后讨论分成两股，一股要求把这件事追到底（ICANN 投诉、找域名律师、写信给法务），另一股把它当成一次免费教材，反手把整个注册商市场翻了一遍。发帖人最后没有得到答案，帖子也没有结局——但评论区给了他另一种回答：下次别把域名放在一家不做域名生意的公司手里。

## 讨论焦点

### 一、「钱退了就归你」这条规则，在转址流程里并不存在

最早给出反驳的是一个自称做了近三十年域名投资的用户。他先摆出了事实判断，再给出规则依据。

> "That&#x27;s not how it works; if the transfer is refused and refunded by the incoming registrar, the transfer is deemed to have failed and the domain reverts back to the original outgoing registrar." — kolp [c:50963762]
> （译文：事情不是这么运作的；如果转入方注册商拒绝了这笔转移并退款，这笔转移就被视为已经失败，域名会退回到原来的转出注册商名下。）

他还给出下一步的具体建议：评论区里有人提到一位专做域名代理、在业内口碑很好的律师，值得先打电话问一次。

> "This guy is a lawyer, specialising in domains and well regarded in the domain biz" — kolp [c:50963762]
> （译文：这位是律师，专攻域名，在域名这个圈子里口碑很好。）

另一位评论者顺着这个方向给出了更具体的技术判断：Wix 这边把「注册」和「转移」两个概念搞混了。

> "Sounds to me that their system and support person (if a real person looked at it) have gotten the concept of a registration and a transfer mixed up.<br>The &quot;it is now a registered domain in Wix&#x27;s name&quot; sound particularly bad if they have change the registrant data to wix. if verified, then they likely broke their registrar agreement." — belorn [c:50966712]
> （译文：在我的理解里，他们的系统和客服（如果真有个人来看过的话）把「注册」和「转移」搞混了。<br>那句「现在这个域名登记在 Wix 名下」尤其难听——如果他们确实把登记人数据改成了 Wix，那就等于违反了注册商协议。）

有人把这件事的性质说得更直接。

> "This is pretty gross. It basically gives Wix a &quot;we can take any domain we want&quot; policy." — bilekas [c:50965838]
> （译文：这相当难看。它基本上等于给 Wix 立了一条「我们想收哪个域名就收哪个域名」的政策。）

也有人把问题推到了规则层面：ICANN 对注册商的认证规则本来应该管得住这种事。

> "Don&#x27;t ICANN&#x27;s registrar accreditation rules specifically prevent these kind of shenanigans?" — steve_taylor [c:50966081]
> （译文：ICANN 对注册商的认证规则不是本来就该专门禁止这种把戏吗？）

### 二、客服一线无权处理，而当事人的转述本身也被人质疑

在反驳 Wix 之外，评论区还有一条并行的线索：这个坑在 Wix 身上不是第一次出现。

> "this is actually a pretty common problem with Wix as front line support aren’t empowered to resolve this. I’ve seen quite a few cases." — applicanofbeans [c:50963837]
> （译文：这其实是 Wix 相当常见的问题，因为一线客服没有被授权处理这类事情。我见过相当多这样的案子。）

同一个人给出的省钱方案是：如果预算有限，直接写信给 Wix 法务部就能解决。

有人则指出，问题的一部分出在当事人只转述、不给原件。

> "I think he&#x27;s asking to see the original correspondence in full, not your summary or a small excerpt from it." — fc417fc802 [c:50964780]
> （译文：我认为他要的是完整的往来邮件原件，而不是你的转述或者其中的一小段摘录。）

于是出现了整条线程里最尖锐的一句自我拆台。

> "The OP is not a reliable narrator. I very much doubt the language the OP has used here reflects the language used by Wix’s support.<br>A helpful rule: if someone is making claims about something support said and they choose not to share copies of what was said, they’re probably playing fast and loose with language." — applicanofbeans [c:50965399]
> （译文：发帖人不是一个可靠的叙述者。我很怀疑他在这里用的措辞，跟 Wix 客服实际用的措辞是不是一回事。<br>有个好用的判断法则：如果有人声称对方说了某些话，却选择不把对方说的话的副本贴出来，那他多半在语言上做了手脚。）

OP 的回应是直接贴出了邮件原文。

> "Citation from correspondence with &quot;Wix&#x27;s Risk department&quot;:" — 0-day [c:50965548]
> （译文：引自与「Wix 风控部门」的往来邮件：）

Wix 的两段原话随之出现在讨论里。第一段解释域名为什么登记在 Wix 名下。

> "As the money spent on this domain was refunded to you, you are no longer the listed owner of *.com, instead, it is now a registered domain in Wix&#x27;s name until the originally scheduled expiry date." — 0-day [c:50965414]
> （译文：既然买这个域名的钱已经退给你了，你就不再是这个 .com 域名的登记所有人，这个域名现在登记在 Wix 名下，直到原本计划的到期日为止。）

第二段解释为什么不给 EPP code。

> "As this domain is no longer your property, we are not able to provide you an EPP code for it." — 0-day [c:50964476]
> （译文：既然这个域名已经不再属于你，我们无法为你提供它的 EPP code。）

### 三、评论区最大的一支支线：别把域名放在不做域名的公司

帖子原本问的是「这该怎么解决」，但从第三页起，讨论的重心已经转成了注册商口碑大会。先有人给出了最简洁的一条经验。

> "But a painful learning from the past: don&#x27;t mix hosting and domain vendor." — rrr_oh_man [c:50963584]
> （译文：不过从过去学到的一个惨痛教训是：别把主机和域名放在同一家供应商。）

接着是同一类建议的展开版本：注册商必须是注册商，网站建站工具顺带做域名是本末倒置。

> "only use a domain registrar that is a domain registrar. Wix, Squarespace, Cloudflare, their domain registrar is an afterthought. A dedicated registrar like Porkbun, Dynadot or Namecheap has people on hand to talk to, people who understand domains." — applicanofbeans [c:50963871]
> （译文：只使用那种真正做域名的注册商。Wix、Squarespace、Cloudflare，它们的域名业务都是顺带做的。Porkbun、Dynadot、Namecheap 这样的专门注册商，随时有人可以跟你对话，那些人懂域名。）

而注册商的价值，恰恰在出事的时候才体现出来——这正是原帖的处境。

> "A domain registrar’s value is demonstrated when things go wrong, Porkbun etc. have support available to every customer all the time." — applicanofbeans [c:50964270]
> （译文：注册商的价值，要到事情出问题的时候才看得出来，Porkbun 这些则是随时给每一位客户留了人。）

有人的表述更概括。

> "This is why you don’t want to hold your name with a company that doesn’t have domains as their core competency." — whalesalad [c:50965216]
> （译文：这就是为什么你不该把自己的名字放在一家不以域名为主业的公司手里。）

至于对 Wix 的整体评价，一位自称用了 OVH 多年的人给了一个典型回答。

> "Never heard any positive review of Wix. Random DNS changes, hidden fees forced “or the account will be blocked and data lost” etc." — misiek08 [c:50963916]
> （译文：从来没听说过 Wix 的好话。DNS 记录乱改，隐藏费用逼你接受「否则账号会被封、数据会丢失」之类的条件，等等。）

### 四、域名被扣走的先例：GoDaddy、Namecheap、Squarespace

讨论里不断出现别人的同类遭遇，把「这是不是个案」这个问题摊开了。第一个是十几年前的 GoDaddy。

> "something went wrong with the transfer, and in less than a week my domain was now redirecting to HugeDomains.com, saying I could buy it for $3000." — vanchor3 [c:50964713]
> （译文：转移过程出了点问题，不到一周，我的域名就开始跳转到 HugeDomains.com，页面上写着你可以花 3000 美元把它买回来。）

同一个人的后续更冷：当年他没有钱去打这场官司，只能改买 .net。

> "No, it was my first domain name, and I didn&#x27;t really have the money to pursue any options, so I gave up and bought the same name in .net instead.<br>Interestingly, I did let that .net expire several years ago, and it&#x27;s an available domain at the moment. But I checked just now and my old .com domain still goes to HugeDomains after all these years..." — vanchor3 [c:50965160]
> （译文：不，那是我第一个域名，我当时没什么钱去追任何办法，所以放弃了，改买了同一个名字的 .net。<br>有意思的是，我几年前让那个 .net 到期了，现在它是可以注册的域名。但我刚查了一下，我那个老的 .com 域名这么多年过去还是指向 HugeDomains……）

另一个是 Namecheap 的身份验证流程：要求验证是一回事，一周没回信就下线是另一回事。

> "After 10 years with Namecheap, they requested identity verification, and by the time I got around to responding to the email a week later, my domain had been taken down and my account blocked." — alisey [c:50964280]
> （译文：在 Namecheap 待了十年之后，他们要求做身份验证；等我一周后终于回信处理那封邮件时，我的域名已经被下线，账号也被封了。）

到期被扣留转卖的模式也一样。

> "on more than one occasion I let one of my domains expire and they kept it and tried to resell it for a high price." — rbarroso [c:50965851]
> （译文：不止一次，我让自己手里的域名到期，然后他们把域名留下，试图高价转卖。）

Squarespace 则是最近的一例，并且当事人留了文章链接。

> "It&#x27;s understandably a different situation than what OP describes, but I&#x27;m still frustrated that Squarespace took my domain last year." — mattrb [c:50966216]
> （译文： understandably 这跟发帖人描述的情况不太一样，但我还是为 Squarespace 去年拿走我的域名感到窝火。）

### 五、集中供应 versus 分散持有

另一条线讨论的是更一般的工程问题：把所有东西放在一家供应商，究竟是效率还是风险。

> "Centralizing to one provider is reasonable if you’re able to quickly switch. It’s not like your service will be able to work if Google is your hosting provider and bans you or if your domain provider steals your domain but Google continues running.<br>Relying on a single provider for anything is what gets you in these kinds of situations." — jurgenburgen [c:50964021]
> （译文：集中到一家供应商是合理的，前提是你能快速切换。不会出现「你的域名商偷走了你的域名，但 Google 还在继续跑你的服务」这种事。<br>任何东西都只依赖一家供应商，就会落到你现在遇到的这种处境里。）

有人的版本更直接，把这件事和账号被封这类风险并列。

> "People should stop putting all their eggs in one basket, knowing how these tech companies behave." — patient5058 [c:50963665]
> （译文：大家应该别再把所有鸡蛋放在一个篮子里了，看看这些科技公司是怎么做事的就知道了。）

也有人把「自己成为供应商」当成终极答案，随即撞上原帖的鸡生蛋问题。

> "Better still, become your own provider, i.e. self-host. Of course you <i>do</i> need a domain for that which is where this thread started..." — Leonard_of_Q [c:50963944]
> （译文：更好的办法是，自己成为自己的供应商，也就是自托管。当然你<b>确实</b>还是需要一个域名——而这正是这条讨论的起点……）

### 六、证据缺口：whois 上现在写的是谁

到了最后，讨论的技术含量其实集中在一个很朴素的问题上：现在到底谁在 whois 上。

> "gTLD or ccTLD?<br>Also who is listed in the whois data now?" — basilikum [c:50963876]
> （译文：是 gTLD 还是 ccTLD？<br>另外，现在 whois 数据里登记的是谁？）

有人给出了投诉时该问清楚的三件事。

> "Knowing the name would make investigation easier, and if that is not possible, knowing if the registrant data has changed. Also knowing if a proxy registration was used is helpful." — belorn [c:50966733]
> （译文：知道域名本身会让调查容易得多；如果做不到，那至少要知道登记人数据有没有被改过。另外，知不知道当初用了代理注册也有帮助。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 规则 | kolp | 转入方退款就等于转移失败，域名应当退回原注册商 |
| 技术判断 | belorn | Wix 把「注册」和「转移」搞混了，若真改了登记人数据就是违反注册商协议 |
| 行业经验 | applicanofbeans | 这在 Wix 是常见问题，一线客服无权处理，得找律师或法务 |
| 质疑当事人 | applicanofbeans | 只给转述不给原件，措辞未必是对方原话 |
| 换供应商 | rrr_oh_man | 别把主机服务和域名放在同一家 |
| 分散风险 | jurgenburgen | 集中供应的前提是能快速迁移，否则就是把命交出去 |
| 先例 | vanchor3 | 十年前 GoDaddy 把他的域名导向 HugeDomains，标价 3000 美元 |
| 先例 | alisey | Namecheap 要求身份验证，一周没回信就域名下线、账号被封 |
| 程序 | steve_taylor | ICANN 的注册商认证规则本来应该管得住这种事 |
| 事实提供 | 0-day（OP） | 已提 ICANN 投诉，回信每两三周一次，还要反复补证 |

## 总体情绪

这场讨论的底色不是愤怒，是困惑。一条「退款即失去所有权」的逻辑，把行业里最基础的一条常识推翻：域名转移失败，钱退回，域名回到原注册商——这不是需要律师意见的灰色地带，而是转址流程里的标准路径。做了三十年域名的人说从没见过这种操作；判断它违规的律师把它归到「系统把注册和转移搞混了」这一类。

但讨论也没有停在揭穿。有人把它当成一次免费教材，顺手把注册商市场翻了个底朝天：被私募收购后的 Namecheap、GoDaddy 的抢注与转售、Squarespace 去年扣走别人的域名、Porkbun、Dynadot、Gandi、Njalla、Netim 各有各的拥趸。有人替注册商辩护，说注册商在出事时才显出价值；有人说这些服务早就不是当初那个服务了。到最后，主帖那位 OP 的处境反而没人再提。

真正剩下的问题只有一个，而且没有人能替他回答：转移失败之后，钱退了，域名该回到谁的名下——以及当对方说「它现在归我们了」，你手里还剩什么。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Wix refunded my com domain transfer, locked my account, and now claims ownership（主帖，727 分 / 195 条评论） | <https://news.ycombinator.com/item?id=50962809> |
| 2 | johnberryhill.com（评论区推荐的域名代理律师 John Berryhill） | <https://johnberryhill.com/> |
| 3 | Squarespace took my domain（评论者 mattrb 的自述） | <https://mattrb.com/blog/squarespace-threat/> |
| 4 | Private equity firm is buying Namecheap（Domain Name Wire，评论区引用的 PE 收购报道） | <https://domainnamewire.com/2025/09/12/private-equity-firm-is-buying-namecheap-in-deal-that-values-company-at-1-5-billion> |
| 5 | Contacting Cloudflare support（评论区引用的注册商支持页） | <https://developers.cloudflare.com/support/contacting-cloudflare-support/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖发稿时 727 分 / 195 条评论，2026-12-19 08:04 UTC 上线；归档快照 2026-12-19 16:38 UTC 入库 106 条评论，同日 16:39 UTC 列表快照记录 712 分 / 213 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论原文逐条比对，截取段落均为原文中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按原文保留。抓取时 HN 页面已不再显示评论分数，归档与 Algolia 的评论分数字段亦均为 0，故引文选择依据为讨论位置与内容价值，而非评论分数。

文中 Wix 的退款、账号锁定、身份验证要求，以及「域名已登记在 Wix 名下」等说法，均转述自发帖人 0-day 在评论区的自述与所贴邮件原文，本站未向 Wix 或原注册商核实；主帖正文未附外部链接，其事实细节以原帖自述为准。关于域名转移规则、ICANN 注册商认证要求、各注册商历史行为的判断，均为评论者观点，不构成法律意见。文中提到的其他用户经历（GoDaddy、Namecheap、Squarespace 等）均来自其本人在评论区的陈述。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
