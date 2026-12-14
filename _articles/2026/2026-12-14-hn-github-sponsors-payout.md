---
layout: post
title: >-
  GitHub Sponsors 拖着 5553 澳元不付，只修吵得最凶的那一个 — HN 讨论摘要
date: 2026-12-14
hn_id: 50888574
categories: [articles]
excerpt: >-
  条款写 60 天，实测 131 天。作者把 13 个人的欠款单贴上 HN，
  而 GitHub 只在上一次有人闹到首页之后才修过同一个 bug。
tagline: >-
  你不上 HN，GitHub 就想不起还你钱。
---

> 来源：HN 讨论主帖 [GitHub Sponsors is still not paying thousands of dollars to open source devs](https://news.ycombinator.com/item?id=50888574)（292 分，36 条评论），原文是 Tadhg Lewis 的博客 [GitHub Sponsors is still not paying thousands of dollars to open source devs](https://tadhglewis.dev/github-sponsors-not-paid/)（2026-12-14）。本篇为单帖模式。
>
> 归档快照 2026-12-14 12:55 UTC，入库 36 条评论（与主帖原始评论数一致），原文正文抓取成功（8000 字符上限截断，表格尾部不完整）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2025 年 7 月 24 日，Tadhg Lewis 收到第一笔 GitHub Sponsors 赞助——来自 Tailscale 的 750 澳元。他等着收下自己那笔钱：GitHub Sponsors 条款写着，首次赞助发起 60 天后，GitHub 会把所有 Sponsored Developer Payments 付给你。60 天过去没到，90 天也没有。等到第 123 天，他同时开了三张单：一张 support ticket、一个社区讨论帖（#180328）、一条发到 Twitter 上找 GitHub 支持的消息。

几周后工单有了回音，内容是「看起来你的账号停留在手动付款模式，等待人工复核以确保项目完整性」，并且「今后已为你设置为自动付款，每月 22 号左右到账」。可他的 Sponsors 账号明明收到过审批通过的邮件。钱最终在第 131 天到账，比条款上的期限晚了 71 天。

作者回到自己那个讨论帖里翻回复，发现从 2025 年起撞上同一个 bug 的不止他一个。11 个带 Sponsors 标签的社区讨论里，有 5 个直接导致开发者损失：@devcool20 在 Stripe 里有 94,352.20 卢比（约合 1000 美元）显示为手动放款，GitHub 不放就出不来；@mercuryy-1337 超过 2000 美元；@wallacemartinss 约 760 雷亚尔；@WILLFX 从 2026 年 6 月 28 日启动付款流程，144 天没到账；@yatotm 说自己要等「至少三到四个月」。作者统计到的下限是 13 个人、A$5,553，而这还只算公开投诉过的那些。

事情之所以变成现在这样，是因为上周另一个人把同一个产品的另一个 bug 推上了 HN 首页：@hyperknot 的 [GitHub Sponsors took a $1k fee on a $1k donation](https://news.ycombinator.com/item?id=50837118)（3079 分，853 条评论）——1000 美元赞助被抽走 1000 美元手续费。那件事拖了两年，最后靠坏公关才被修。于是作者回头去问当时处理 @hyperknot 事件的员工，顺带把 COO 也拉上：GitHub 讨论帖 #146835 里的三条消息，三条全部石沉大海。他的原话是：「我是不是得先发个 Hacker News 帖子你才会管？」

他给 GitHub 提了四条要求：把 #180328、#187512、#208563 三个帖子里欠的赞助一次性付清；修掉根因并赔付所有撞上的人；公开一份事后报告，写清有多少人被扣了钱、扣了多少、扣了多久；以及解释条款写 60 天、仪表盘却显示 90 天付款的差异。

## 讨论焦点

### 一、三个字的判决

评论区最上面的几条只有几个字。

> "GitHub is evil" — roschdal [c:50888808]
> （译文：GitHub 是邪恶的。）

> "Microsoft are careless" — trwhite [c:50888913]
> （译文：微软太粗心。）

> "The <a href="https:&#x2F;&#x2Fen.wikipedia.org&#x2F;wiki&#x2F;Banality_of_evil" rel="nofollow">https:&#x2F;&#x2Fen.wikipedia.org&#x2F;wiki&#x2F;Banality_of_evil</a> in action" — amiga386 [c:50889010]
> （译文：这正是「平庸之恶」在现场发生。）

这三条评论给出的不是技术判断，而是归属判断：这不是某个后台配置写错了，是一整套公司行为。接下来几节里，「平庸」这个词会被反复验证——真正被讨论的不是 bug 本身，而是没有人需要为这个 bug 付出代价。

### 二、一套叫「流失式赞助」的流程

WesolyKubeczek 的长评把作者省略掉的步骤补齐了，并且给这套流程起了名字。

> "What a nice business model Github has here, I should call it Sponsorship of Attrition.<br>First, you do an oopsie daisy where the fee you&#x27;re supposed to take goes to the recipient, and the amount they are to receive goes to you. This doesn&#x27;t happen to all accounts and all amounts, obviously.<br>Then, you hope they don&#x27;t notice.<br>Then, if they notice, you ghost them.<br>Then, if they complain loudly enough, you jump in with some damage control text, &quot;our best people are on it&quot;, and fix the issue for just the loudest complainer. Make sure they acknowledge it publicly.<br>Then, hopefully, the rest of the suckers will be waiting for you to fix the problem also for them, which you won&#x27;t be doing, of course. If they ask politely, ghost them.<br>Then you appease the loudest complainer again, after some months.<br>Then you bury the problem under the carpet once again.<br>Then you hope they just walk away.<br>Then you invoke a clause in your ToS which makes the recipient forfeit their money if not claimed and paid out within X days." — WesolyKubeczek [c:50889008]
> （译文：多漂亮的商业模式啊，我该管它叫「流失式赞助」。<br>第一步，你手滑一下，本来该由你收走的手续费跑到了收款人那边，本来该给他的钱跑到了你这边。当然，这不会发生在所有账号和所有金额上。<br>然后，你希望他们没注意到。<br>然后，如果他们注意到了，你就装死。<br>然后，如果他们闹得足够大声，你就跳出来发一段损害控制的话——「我们最棒的人正在处理」——然后只给吵得最凶的那一个人修好。还要保证当众承认这件事。<br>然后，剩下那些傻子会指望你也帮他们修，你当然不会修。如果他们礼貌地问一句，你就装死。<br>然后，几个月后再安抚一下吵得最凶的那一个。<br>然后，你又把这个问题重新盖回地毯底下。<br>然后，你希望他们自己走掉。<br>最后，你搬出条款里的一条规定：受赠方若不在 X 天内申领，钱就归你所有。）

jojogeo 补上了流程末端那段标准话术。

> "&gt; That didn&#x27;t happen.<br>&gt; And if it did, it wasn&#x27;t that bad.<br>&gt; And if it was, that&#x27;s not a big deal.<br>&gt; And if it is, that&#x27;s not my fault.<br>&gt; And if it was, I didn&#x27;t mean it.<br>&gt; And if I did<br>&gt; You deserved it." — jojogeo [c:50889129]
> （译文：> 没这回事。<br>> 就算有，也没那么严重。<br>> 如果确实严重，也不算什么大事。<br>> 如果算，那也不是我的错。<br>> 如果算，我也不是故意的。<br>> 如果我真是故意的，<br>> 那是你活该。）

两条放在一起是一个闭环：前半段负责制造沉默，后半段负责在沉默失效时兜底。而流程的最后一步——援引条款里「X 天内不申领即视为放弃」——把整件事变成一本可以自动清零的账。

### 三、迟付的钱要不要算利息

daveliepmann 提出的是一个更技术化的赔偿主张。

> "People deserve interest on those late payouts. Money delayed is stolen in proportion to what you could have made investing it." — daveliepmann [c:50888908]
> （译文：迟付的钱应该算利息。被延迟的钱，其损失比例就等于你本可以用它投资赚到的收益。）

aleph_minus_one 从每天要给这套计算写代码的同事那里泼了冷水。

> "&gt; People deserve interest on those late payouts.<br>As a person whose colleagues exactly have to program such calculations correctly: which interest curve has to be applied (there can exist lots of interest curves for different currencies or investments)? And what are the conditions for accumulating interests: daily&#x2F;monthly&#x2F;quarterly&#x2F;yearly? There, of course, exist other, much less trivial questions like which options (for the customer) and (interest) guarantees have to be prized in etc.<br>I just want to outline that such a populist claim has highly nontrivial implications that you better think through." — aleph_minus_one [c:50888943]
> （译文：> 迟付的钱应该算利息。<br>作为一个同事正好得负责把这类计算写对的人：到底该用哪条利率曲线（不同货币、不同投资方式可以对应很多条曲线）？利息按什么条件累积：按日、按月、按季、按年？当然还有些更不平凡的问题，比如客户能选哪些期权、哪种（利率）担保该被计入价格。<br>我只想说明，这种听起来很民粹的主张，其隐含后果相当不平凡，最好想清楚再提。）

hrncn 给出最省事的版本，并且顺手预言了结局。

> "Just outline that it&#x27;s tied to FFR, daily, and that&#x27;s it. No point making it &quot;fair&quot; by tring to tie it to all kinds of rates or the upper limit, the idea is to put in a lower floor above the current 0. The whole idea is to incentivize timely payouts, after all... And that is why it is not going to happen." — hrncn [c:50889034]
> （译文：只需要写明：挂钩联邦基金利率（FFR），按日计，就这些。没必要为了「公平」再去挂各种利率或者设上限，想法是设一个高于现在 0 的下限。归根结底就是为了激励及时付款……而这也正是它不会发生的原因。）

Athanase000 不接受「民粹」这个评价。

> "The claim was not populist, and the implications are actually pretty trivial and easy to settle. For a donation in euros you could pick the reference rate from the central bank plus some markup. The compounding method doesn&#x27;t matter much, the central bank may have some recommendation but daily is typically fine." — Athanase000 [c:50889054]
> （译文：这个主张并不民粹，后果其实相当琐碎、很容易定下来。比如一笔以欧元计的捐赠，可以取央行的参考利率再加一点利差。复利方式影响不大，央行也许有推荐口径，但通常按日就够了。）

fireflash38 干脆指出有现成的法律模板可以抄。

> "You know what&#x27;s really cool? Jurisdictions that have laws where if you are holding money in deposit or escrow for something you must have it build interest.<br>Maryland does this with rent deposits.<br>It <i>is</i> simple, and you&#x27;re just trying to make it complicated to hold water for a multi-billion dollar company who is actively stealing money from people." — fireflash38 [c:50889067]
> （译文：你知道什么才算绝妙吗？有些辖区的法律规定：只要钱是代别人以押金或托管形式保管，就必须让它产生利息。<br>马里兰州对租金押金就是这么规定的。<br>这<em>就是</em>简单的，而你是在试图把一件事复杂化，好为一家正在主动从人手里偷钱的多十亿美元公司挡水。）

ThunderSizzle 追问了利率高低这个细节。

> "Does Maryland require a &quot;high yield&quot; interest rate, or the typically 0.01% interest rate found in traditional banking?" — ThunderSizzle [c:50889137]
> （译文：马里兰州要求的是「高收益」利率，还是传统银行里常见的那种 0.01%？）

这一节的分歧其实不在「迟付该不该赔」，而在「谁来定义赔」。也就是说，追责的难点被推到了下一步：主张本身一旦要落到具体计算规则上，就需要一个愿意做这件事的主体。

### 四、没有后果，就没有修的动力

graemep 的判断最直接。

> "There are no consequences so no incentive to fix it.<br>Someone ethical would fix it because its the right thing to do.<br>MS will fix it when the publicity gets bad enough or people start taking them to court." — graemep [c:50888938]
> （译文：没有后果就没有修的动力。<br>有道德的人会修，因为那本来就是应该做的事。<br>微软会在舆论足够难堪、或者有人把他们告上法庭的时候才修。）

thin_carapace 把它归为结构性问题。

> "when dealing with a monolithic corporation, is any less to be expected, outside of a stringently regulated environment?" — thin_carapace [c:50889083]
> （译文：面对一家巨型公司，在缺乏严格监管的环境里，还能指望得到比这更好的结果吗？）

steve_taylor 指出诉讼这条路的钱是怎么分的。

> "We need to get away from a legal system in which a company gets away with ripping people off until those people bring a lawsuit against the company and win or settle and only get half of what they&#x27;re owed because the lawyers get the other half." — steve_taylor [c:50889036]
> （译文：我们需要摆脱这样一套法律体系：公司可以把人坑上一段时间，直到这些人起诉公司，然后打赢了或者和解，只拿回应付金额的一半，因为另一半给了律师。）

amenghra 顺手纠正了这个数字。

> "You mistyped 1% because the lawyers get 99%. Devs might “earn” a rebate code for a future purchase." — amenghra [c:50889056]
> （译文：你把 1% 打错了，因为律师拿 99%。开发者大概还能「赚」到一张下次购物可用的抵扣码。）

真正想要惩罚性赔偿的是 jansan 和 luc_。

> "They deserve punitive damages. From what I have read it looks like GitHub behaves either grossly negligent or with intent." — jansan [c:50889043]
> （译文：他们应该被判处惩罚性赔偿。按我读到的材料，GitHub 的行为要么是严重疏忽，要么是故意的。）

> "There should be damages owed." — luc_ [c:50889097]
> （译文：应该赔偿。）

至于倍数，有人给得很具体。

> "3x the donation." — az226 [c:50888918]
> （译文：三倍捐款金额。）

> "They should double the sponsorship when they (should) pay out. It’s unacceptable to steal from a donation system" — stogot [c:50889102]
> （译文：他们（本来）该付款的时候，应该赔双倍赞助。从一个捐赠系统里偷钱，不可接受。）

三倍、双倍、惩罚性赔偿、还有按 FFR 计的利息——数字越具体，越说明争论其实停在了「谁来付」这一步。

### 五、本该被发现的 bug，和唯一奏效的通道

作者自己还给出了另一种可能：不需要等 HN，只需要有人勤看讨论区。

> "At minimum, they need to audit all of the GitHub Sponsor discussions I linked that result in financial loss to devs and ensure they&#x27;re paid - and anybody else who didn&#x27;t complain publicly.<br>And actually be transparent with the data on how many were affected - also for @hyperknots issue<br>The fact this wasn&#x27;t caught proactively by GitHub staff is pretty bad. I&#x27;ve worked in roles where I triaged issues. If you stay on top of it, it&#x27;s easy." — tadhglewis [c:50888983]
> （译文：至少，他们应该把我列出的那些导致开发者资金损失的 Sponsors 讨论全部审一遍，确认钱都付了——包括那些没有公开投诉的人。<br>而且他们应该把到底有多少人受影响的数据公开出来，@hyperknot 那个案子也一样。<br>这居然没被 GitHub 员工主动发现，实在很糟。我做过需要分拣 issue 的工作，只要盯住，这事不难。）

而实际奏效的通道只有一条。

> "GitHub fixed @hyperknots sponsorship payout issue a day after bad publicity, yet the same staff who fixed his issue are blatantly ignoring other sponsorship issues withholding thousands of dollars from open source devs.<br>Apparently this is the only way to get their attention." — tadhglewis [c:50888575]
> （译文：在负面舆论出来一天之后，GitHub 修好了 @hyperknot 的赞助付款问题；然而同一批刚刚修好他那个问题的员工，正明目张胆地无视其他赞助付款问题，那些问题正在扣住开源开发者数千美元。<br>看来这是让他们注意到你的唯一办法。）

nikanj 说得更冷，也更准。

> "Now that repo #2 with this issue has hit the HN front page, GitHub is guaranteed to fix this issue..for this repo too. They&#x27;ll still ignore it for others." — nikanj [c:50889107]
> （译文：现在这个有同样问题的第二个帖子登上 HN 首页了，GitHub 肯定会修这个问题……不过只会修这一个仓库。他们对其他人还是照样无视。）

> "first_time.gif?<br>This isn&#x27;t the only way to get their attention, sometimes getting viral on Twitter also works. Or possibly getting contacted by a reporter from some major media" — nikanj [c:50889123]
> （译文：经典的第一次反应 gif？<br>这不是让他们注意你的唯一办法，有时候在 Twitter 上爆红也管用。或者被某家大媒体的记者联系上。）

tadhglewis 补充了另一条被忽略的路径：直接找处理过上一位受害者的人。

> "Here&#x27;s the thing, I reached out to the staff who handled @hyperknot&#x27;s issue and was ignored. They don&#x27;t seem to be very good at &quot;crisis mode&quot;" — tadhglewis [c:50889006]
> （译文：问题就在这儿。我联系了处理 @hyperknot 那个案子的员工，被无视了。他们好像不太擅长「危机模式」。）

m00dy 指出了这套机制里最刺眼的不对称。

> "This looks like a clear violation of their ToS. The worst part is that if I torrent, seed, or pirate something, I know I&#x27;ll definitely get a DMCA letter sent straight to my home address. Why aren&#x27;t any law firms stepping in to help open source developers here? It would be great PR for them." — m00dy [c:50889042]
> （译文：这看起来是他们条款的明确违反。最刺眼的是：我要是在网上做种、分享盗版，肯定会有一封 DMCA 信直接寄到我家地址上。为什么没有哪家律师事务所出来帮开源开发者？对他们来说这会是很好的公关。）

### 六、善意解释：KYC、缺钱，还是有人在偷

pezgordo 提出了最无恶意的一种可能。

> "Outrage aside, I wonder if all these delays are not related to more stricts KYC and the other stuff." — pezgordo [c:50889099]
> （译文：先不谈愤怒，我有点怀疑这些延迟是不是跟更严格的 KYC 以及类似流程有关。）

tadhglewis 用条款把这条路堵住。

> "There&#x27;s an approval process prior to getting a Sponsors account. I had been approved.<br>Regardless, it&#x27;s a violation of GitHub&#x27;s own Terms of Service which state 60 days for first payments." — tadhglewis [c:50889153]
> （译文：申请 Sponsors 账号之前有审批流程，我已经通过审批了。<br>不管怎样，这违反了 GitHub 自己的服务条款——条款规定首笔付款 60 天内支付。）

varispeed 给了一个更朴素的猜测。

> "Maybe they ran out of money?" — varispeed [c:50889050]
> （译文：也许他们把钱花光了？）

b112 的怀疑更重，而且指向了一个不太一样的方向。

> "Someone could be stealing the money, by creating a fake dev account, and shoveling money into it.<br>If that&#x27;s the case, the very people &quot;investigating&quot; at github could be covering up their malfeasance." — b112 [c:50889071]
> （译文：有可能这钱是被人偷走的——注册一个假的开发者账号，把钱往里塞。<br>如果是这样，那么 GitHub 内部那些「调查」的人，反而可能在替自己人掩盖不当行为。）

tadhglewis 的回应把猜测拉回到「这是个 bug」。

> "Of course, you need due diligence. GitHub already has an approval process for getting a Sponsors account... Which I had been approved for.<br>&gt; It looks like your profile remained on manual payouts pending a manual review to ensure the integrity of the program<br>This is why I am saying it&#x27;s most likely a bug that even when approve, you&#x27;re stuck in a manual payout mode.<br>Regardless, it&#x27;s beyond GitHub&#x27;s own 60 days payout in their Terms of Service." — tadhglewis [c:50889100]
> （译文：当然，尽调是必要的。GitHub 本来就有 Sponsors 账号的审批流程……而我已经通过了审批。<br>> 看起来你的账号停留在手动付款模式，等待人工复核以确保项目完整性<br>这就是我说这大概率是个 bug 的原因：就算审批通过，你也卡在手动付款模式里。<br>不管怎样，这已经超出了 GitHub 条款里 60 天的付款期限。）

### 七、用户的应对：绕开 GitHub

如果 GitHub 侧不打算修，讨论者能做的就只剩下绕开。

> "I never have, and never will contribute to my favourite open source projects through Github.<br>When the projects can&#x27;t take bank transfers directly, I&#x27;ll always use one of the more ethical&#x2F;independent providers.<br>Given relatively high interest rates compared to the past decade; they should be paying it with the interest they&#x27;ve stolen too." — alias_neo [c:50888993]
> （译文：我从来不会、以后也不会通过 GitHub 给我最喜欢的开源项目捐款。<br>当项目不能直接接受银行转账时，我总是用那些更合乎道德、或者更独立的渠道。<br>考虑到相比过去十年利率相当高，他们还应该把偷走的利息一起付回来。）

> "Crazy. I used to promote this as an ethical way to make money in open source." — matheusmoreira [c:50888891]
> （译文：真够呛。我以前还把 GitHub Sponsors 当作在开源领域挣钱的合乎道德的方式推荐给别人。）

> "looks like everyone is in crisis mode." — m00dy [c:50888989]
> （译文：看起来大家都在危机模式里。）

> "That&#x27;s why i use custom donation links" — thealidev [c:50889151]
> （译文：所以我自己放捐赠链接。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 流程化剥削 | WesolyKubeczek | 手滑、装死、只修吵得最凶的那个，最后援引条款清零，叫「流失式赞助」 |
| 标准否认模板 | jojogeo | 没发生／就算发生也不严重／不是我的错／你活该 |
| 迟付等于偷 | daveliepmann | 延迟到账的钱，损失按你本可以获得的收益算 |
| 利息算法不平凡 | aleph_minus_one | 利率曲线、复利周期、担保都是非平凡问题，想清楚再提 |
| 挂 FFR 就够 | hrncn | 挂钩联邦基金利率、按日计、设个下限，但正因如此不会发生 |
| 央行基准价即可 | Athanase000 | 取央行参考价加点，复利方式不影响结论 |
| 有现成法律 | fireflash38 | 马里兰州要求租金押金计息，钱在别人手里就该生息 |
| 利率高低是细节 | ThunderSizzle | 马里兰州要求的是高收益利率，还是银行常见的 0.01% |
| 没有后果没有动力 | graemep | 没成本就不会修，除非舆论或诉讼逼到头上 |
| 垄断体常态 | thin_carapace | 对巨型公司，没有严格监管就别指望别的结果 |
| 诉讼只是分赃 | steve_taylor | 靠起诉追回的钱，一半给律师 |
| 1% 还是 99% | amenghra | 你把 1% 打错了，律师拿 99% |
| 要惩罚性赔偿 | jansan | GitHub 的行为要么是严重疏忽，要么是故意的 |
| 该赔 | luc_ | 应该赔偿 |
| 三倍 | az226 | 三倍捐款金额 |
| 双倍 | stogot | 该付款时赔双倍，从捐赠系统偷钱不可接受 |
| 主动分流本可避免 | tadhglewis | 勤看讨论区这事不难，这居然没被主动发现 |
| 舆论才有效 | tadhglewis | 坏舆论一天就修好了上一个案子，这似乎才是唯一办法 |
| 只修最吵的一个 | nikanj | 上了首页就会修，但只修这一个仓库 |
| 其它渠道也能奏效 | nikanj | Twitter 爆红也行，或者被大媒体记者联系上 |
| 危机模式不灵 | tadhglewis | 找处理上一位受害者的人被无视了 |
| DMCA 与不作为的不对称 | m00dy | 盗版有 DMCA 信寄到家，没人帮开源开发者打官司 |
| 可能是 KYC | pezgordo | 先不谈愤怒，这些延迟会不会只是审核更严 |
| 条款 60 天 | tadhglewis | 我已通过审批，条款规定首笔付款 60 天内支付 |
| 也许只是没钱了 | varispeed | 也许他们把钱花光了？ |
| 有人在偷 | b112 | 假账号截流的话，调查者可能在给自己人遮掩 |
| 最可能是个 bug | tadhglewis | 审批通过却卡在手动付款模式，这就是 bug |
| 不再通过 GitHub 捐 | alias_neo | 项目不能直接收银行转账，就用更独立的渠道 |
| 曾把它当道德选项推荐 | matheusmoreira | 我以前还推荐别人用 GitHub Sponsors 挣钱 |
| 各自自建链接 | thealidev | 所以我自己放捐赠链接 |

## 总体情绪

这场讨论里几乎没有人否认欠款本身。分歧不在「钱是不是被拖了」，而在「这笔账该由谁付」：要 GitHub 付利息、赔三倍、走诉讼，还是接受这只是一个被静默处理的配置问题，等下一次有人闹上 HN 才知道下一个是谁。利息那一节之所以能聊得那么细，是因为一旦要落到具体计算规则上，就得先有一个愿意做这件事的主体——而这恰恰是最没人愿意接的部分。

更冷的一层在注意力机制上。GitHub 修 bug 的触发条件是坏公关，于是「被修好」这件事本身成了对下一个人的提示：喊得不够大声就轮不到你。评论区里最诚实的一句话是 alias_neo 那句「我从来不会、以后也不会通过 GitHub 给开源项目捐款」——那不是控诉，是分流。

结果就是这套系统里唯一稳定生效的流程不是支付流程，而是舆论流程：钱不会自己回来，除非有人把它说成新闻。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | GitHub Sponsors is still not paying thousands of dollars to open source devs（主帖，292 分 / 36 条评论） | <https://news.ycombinator.com/item?id=50888574> |
| 2 | 原文：GitHub Sponsors is still not paying thousands of dollars to open source devs — Tadhg Lewis（2026-12-14） | <https://tadhglewis.dev/github-sponsors-not-paid/> |
| 3 | 相关讨论：GitHub Sponsors took a $1k fee on a $1k donation（3079 分 / 853 条评论） | <https://news.ycombinator.com/item?id=50837118> |
| 4 | GitHub 社区讨论：Sponsors 付款未到账（#180328） | <https://github.com/orgs/community/discussions/180328> |
| 5 | GitHub Sponsors Additional Terms（条款原文，首笔付款 60 天） | <https://docs.github.com/en/site-policy/github-terms/github-sponsors-additional-terms> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 292 分 / 36 条评论，归档快照 2026-12-14 12:55 UTC，入库 36 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中 750 澳元、131 天、71 天、A$5,553、13 人、11 个 Sponsors 讨论中 5 个导致损失、94,352.20 卢比、约 1000 美元、2000 美元、760 雷亚尔、144 天、60 天与 90 天等数字，均出自原文博客（2026-12-14）及其引用的 GitHub 社区讨论与 Stripe 状态截图描述，属作者一方统计，未经独立核实；作者本人亦说明该统计只覆盖公开投诉者，实际规模可能更高。原文正文抓取受 8000 字符上限截断，末尾欠款名单表格不完整，本文未引用被截断部分的条目。文中对 @hyperknot 事件、GitHub 员工与 COO 回应、2025 年 7 月 24 日 Tailscale 首笔赞助等事实性描述均转述自原文，未做独立核实。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「唯一稳定生效的流程不是支付流程，而是舆论流程」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
