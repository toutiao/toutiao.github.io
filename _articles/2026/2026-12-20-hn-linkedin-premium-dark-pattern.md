---
layout: post
title: >-
  付费后客户列表就空了：LinkedIn 的 Premium 黑招 — HN 讨论摘要
date: 2026-12-20
hn_id: 50968901
categories: [articles]
excerpt: >-
  一个在 LinkedIn 上挂服务的人，收到的通知写着「Hannah M 和其他客户正在找你」，
  付了 Premium 之后请求列表却消失了。510 分、93 条评论吵的不是有没有 Bug，
  而是「客户」这个词算不算一个承诺。
tagline: >-
  通知里写 Hannah M，付款之后 Hannah M 集体蒸发。
---

> 来源：HN 讨论主帖 [Tell HN: LinkedIn is resorting to fraud to sell premium](https://news.ycombinator.com/item?id=50968901)（发稿时 510 分 / 93 条评论，2026-12-19 19:18 UTC 上线，发帖人 neya）。主帖为自述贴，无外部正文链接，正文经 HN Firebase item 接口取回核对。归档快照 2026-12-20 03:58 UTC 入库 89 条评论（原始 93 条，归档侧按互动量筛选）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为讨论位置与内容价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> 事实边界：通知内容、付费后请求列表消失、在线客服拒绝转人工、以信用卡拒付（chargeback）拿回退款等，均为发帖人 neya 的自述，本站未向 LinkedIn 核实；「是否构成欺诈」是发帖人与评论者的判断，不是事实认定。

## 原文概要

2026 年 12 月 19 日 19:18 UTC，一个叫 neya 的用户在 HN 发帖。他在 LinkedIn 的个人主页上挂了几项「服务」——软件开发、设计、咨询，这是 LinkedIn 提供给个人账号的一项功能，别人可以对这些服务发起「请求」，请求会进入一个队列。变化出在最近：请求名单本身被改成了 Premium 专属，但通知照旧推送，而且通知里带着对方的名字和请求的内容。

neya 说，上一周陆续收到过几条这样的请求，其中一些联系人看起来确实有用、也在同城。他十分钟内就付了最高档 Premium——然后请求列表消失了。不是延迟，不是过期，是「LinkedIn 假装没人请求过」。他反复升降不同套餐，列表始终不出现；后来在 Reddit 上看到有人把这一套称为约会软件的老套路：先给你看模糊的人脸，等你付费。

接下来是客服环节。工单没人回；在线聊天是个 AI，拒绝转人工；退款流程直接报错，只能打电话。最后他打电话给发卡行，以欺诈为由发起拒付，LinkedIn 支持这才回话，又试着推销了两轮，最后同意退款。他的结论是诈骗——卖给他的和他拿到的不一样。Premium 的价格，按他自己的说法，在 70 到 100 美元以上。

510 分，93 条评论。帖子下面最直接的反驳是：那些根本不是「给你的请求」，只是「你可能提供的某项服务的通用请求」，本质是销售线索，付了 Premium 一样差。另一条更干脆，直接把标题拆了：OP 没拿出欺诈证据，最后只是拿到了退款。

于是讨论分成三块：这一套钩子的形状到底怎么搭（通知保留名字、名单付费可见、付款后消失）；LinkedIn 的黑招史（2015 年 1300 万美元集体诉讼、注册后的钓鱼登录框、只能在桌面端取消订阅、浏览量统计变成付费项、12 月 20 日起禁止导出职位与邮箱）；以及更深一层——LinkedIn 上的招聘数据本身有多少是真的。

## 讨论焦点

### 一、通知保留名字，名单却要付费

neya 贴出了通知原文。

> "Software Development request from Hannah M and other clients are now available. Show requests." — neya [c:50972114]
> （译文：来自 Hannah M 及其他客户的软件开发请求已可用。查看请求。）

（名字是改过的。）点进通知之后，落到的那一屏顶部是「某某的服务」，下面一排标签是「服务 | 请求 | 项目 | 评价」，再往下是「Hannah M - 2 小时前」「还有更多人在这份列表里」，最后两行是「解锁更多潜在客户」和「重新激活 Premium」。

落差就在这里：通知免费告诉你名字，名单收费才可见，付了钱连名单都没有。neya 后来自己把这个追问写了出来。

> "I guess you are right but, how is this not a personal list of requests to me if the screen has my name on it in big bold letters on the top? And the bigger issue is, even if it was a generic list, why did it disappear the moment I paid for premium?" — neya [c:50972124]
> （译文：你说得对，但屏幕顶部用大字写着我的名字，这怎么会不是一份给我的请求列表？更大的问题是，即便它只是一份通用名单，为什么我一付钱它就消失了？）

产品侧的动机，有人用三行字写得很清楚。

> "Here is what I think LinkedIn product development is like:<p>1. People aren’t buying premium<br>2. Let’s use a random person’s picture, blur it and say someone has viewed your profile with said picture.<br>3. Change the picture, change the blur, hit the cadence; for gods sakes we need to hit the cadence." — hellojomp [c:50970454]
> （译文：我猜 LinkedIn 的产品开发流程是这样的：1. 没人买 Premium；2. 随便找张人像，糊掉，说有人看了你的主页；3. 换张图，换个糊法，保持节奏——看在上帝份上我们得保持节奏。）

### 二、名单从来不是「客户」

最先给出反驳的是 irvingprime。

> "Those aren&#x27;t personal requests to you anyway. They are generic requests for a service you might offer. They are sales leads, not genuine direct requests. I canceled my premium sub because even with it, the quality of those leads was extremely poor." — irvingprime [c:50969587]
> （译文：那些本来也不是给你的个人请求，只是「你可能提供的某项服务」的通用请求。它们是销售线索，不是真正的定向需求。我取消 Premium，就是因为就算付了钱，这些线索的质量也极差。）

同样的结构在别的平台上被反复用过。有人提到 Tinder 的假点赞。

> "Tinder does this with likes lol<p>If you don&#x27;t pay they&#x27;ll periodically give you fake likes from robo profiles or inactive users and rescind them" — Madmallard [c:50971063]
> （译文：Tinder 玩的是点赞那一套。不付费的话，他们会时不时用机器人账号或者不活跃账号给你发假点赞，然后再收回去。）

Meetup 的例子更具体：虚构的报名者占满名额，然后开始催你升级。

> "These &quot;people&quot; would often fill most of the slots (preventing real people from being able to sign up), and I&#x27;d start getting prompts to upgrade." — ChrisMarshallNY [c:50971120]
> （译文：这些「人」经常把名额占掉大半（真人都报不上名），然后我就开始收到升级提示。）

Priceline 的假紧迫感也是同一类。

> "Like Priceline, etc. &quot;act fast, x people have already booked this hotel today&quot;. They might have, but in total, not for the days you selected." — FireBeyond [c:50972083]
> （译文：就像 Priceline 之类的，「手快有，今天已有 x 人预订这家酒店」。也许有，但总数对不上你选的那几天。）

而最扎人的一条，把「期待落空」和「被套路」分开了。

> "Definitely. OP&#x27;s mad because he got his hopes up.<br>LI sucks people in because there&#x27;s a &quot;possibility of a reward,&quot; almost like gambling. That one intro&#x2F;DM could snatch you from your boring job and catapult you to riches, happiness, and whatever else you want to daydream about." — caminante [c:50969831]
> （译文：OP 之所以生气，是因为期待落了空。<br>LinkedIn 之所以能吸住人，是因为它始终给你一个「可能拿到回报」的可能性，几乎像赌博。那一条私信或自我介绍，就能把你从无聊的工作里拽出来，送你通往财富、幸福，以及任何你愿意在白日梦里想象的东西。）

neya 的回应落在「客户」这个词上——它是 LinkedIn 自己写在界面里的。

> "I am not &quot;mad&quot; at them because they got my hopes up, I am angry because this is fraud and they easily get away with it. I was promised a client list - (note that LinkedIn explicitly uses the verbage &quot;client&quot; in their Requests screen and that term implies something meaningful to someone offering services) and that list was never delivered." — neya [c:50973185]
> （译文：我不是「生气」他们让我失望，我是生气这本身就是欺诈，而他们还能轻易脱身。他们承诺给我一份客户名单——注意 LinkedIn 在请求界面里明确用了「client（客户）」这个词，对一个提供服务的人来说这个词是有实质含义的——而这份名单从未交付。）

至于价格，neya 给了一个对照。

> "The premium membership isn&#x27;t even cheap, it&#x27;s $70-100+ depending on the plan you take." — neya [c:50973185]
> （译文：Premium 会员本身也不便宜，按不同套餐是 70 到 100 多美元。）

### 三、客服是 AI，唯一的出口是拒付

工单没人回、在线聊天拒绝转人工、页面报错——这套流程在评论里被反复描述。brudgers 用一句斜体写下了当时的状态。

> "refuses to escalate to a real human" — brudgers [c:50972149]
> （译文：拒绝转接真人。）

这位用户 2000 年代初注册，那时还没有 Premium，「谁看过你的主页」曾经有点让人上瘾，后来它变成了付费功能，他就慢慢不用了。

退款页面报错之后，neya 打电话给发卡行，以欺诈为由发起拒付。这条路也不是没有代价。

> "Just keep in mind that there&#x27;s a possibility that your account gets banned once you do a chargeback.<p>This is why we need to regulate these tech companies." — swat535 [c:50972223]
> （译文：只要记住，你一旦发起拒付，账号就有可能被封。这也是为什么我们需要监管这些科技公司。）

另一个方向是找监管。

> "You can report this to your state attorney general and&#x2F;or <a href="https:&#x2F;&#x2F;reportfraud.ftc.gov&#x2F;" rel="nofollow">https:&#x2F;&#x2F;reportfraud.ftc.gov&#x2F;</a>." — techiferous [c:50969770]
> （译文：你可以向你所在州的州检察长举报，或者到 https://reportfraud.ftc.gov/ 举报。）

### 四、黑招不是新的：二十年的连续剧

评论区里有一批人不是来讨论这个 bug 的，是来补履历的。

> "LinkedIn was scummy from Day 1, when they sent out spoofed invite emails to all your contacts after asking for your contacts list&#x2F;address book to &quot;find people you know&quot;.<p>They paid out $13M in a class action lawsuit for it in 2015 (Perkins vs LinkedIn)" — myanonuser134 [c:50971463]
> （译文：LinkedIn 从第一天起就很下作——他们先要你的通讯录，理由是「帮你找到认识的人」，然后用伪造的邀请邮件群发给你所有联系人。<br>为此他们在 2015 年赔了 1300 万美元的集体诉讼（Perkins 诉 LinkedIn）。）

注册后那个看起来像登录框、其实是套邮箱密码的表单，也被人翻了出来。

> "Somewhat recently, they were still showing a phishing form after sign-up: They show what looks like a LinkedIn login field, but it&#x27;s actually a &quot;please enter your email credentials here so we can harvest your address book&quot;." — tgsovlerkhgsel [c:50970352]
> （译文：就在不久前，他们注册后还挂着钓鱼表单：看起来像 LinkedIn 的登录框，实际是「请输入你的邮箱密码，好让我们收割你的通讯录」。）

而在 2026 年 12 月 20 日这个时间点，LinkedIn 又动了一次数据出口。

> "They&#x27;re obviously getting desperate with their recent change (effective tomorrow) [1] that prevents you from downloading contact data like &quot;job title&quot; and &quot;email address&quot;." — apparent [c:50969594]
> （译文：他们显然开始着急了——从明天生效的新改动，禁止下载「职位」「邮箱地址」这类联系人数据。）

付费墙则是一层叠一层。取消订阅这一层尤其荒唐。

> "I went to cancel my LinkedIn Premium on my phone, and their website told me that wasn’t available, that I would have to do it from a desktop. Incredibly awful dark pattern." — terminal-bloom [c:50971515]
> （译文：我想在手机上取消 LinkedIn Premium，结果网站告诉我手机端不支持，必须用桌面端。极其糟糕的黑暗模式。）

浏览量统计也是同一个逻辑。

> "For me it usually hovered around 10-15 views per week, except it shot upto ~110 in the last few days. LinkedIn of course won&#x27;t show you the stats unless you pay for premium" — as1mov [c:50970325]
> （译文：我的情况平时是每周 10 到 15 次浏览，最近几天却涨到了 110 次左右。LinkedIn 当然只在付费之后才给你看这些统计。）

### 五、真正腐烂的是招聘数据

讨论还有一条与黑招无关、却更深的方向：LinkedIn 上的职位本身有多少是真的。

> "There&#x27;s also no real jobs on there.<br>Really, the fake job amount has to be 80 percent or so" — proxyscore [c:50970117]
> （译文：那里根本没有多少真实工作。说真的，假招聘的比例得有 80% 左右。）

有人补上了亲身经历。

> "Some scams like those to be a face of someone or fake jobs, I don&#x27;t remember exactly the details, but once I reported a job posted there and LinkedIn said &quot;no, the post is fine&quot;." — brunoarueira [c:50969597]
> （译文：有些骗局是拿别人的脸，或者直接放假招聘，我记不太清具体细节了；但我曾经举报过上面的一条招聘，LinkedIn 回复说「没问题，这条招聘是合规的」。）

也有人指出，LinkedIn 对某些人的价值从来不是职位。

> "I have 500+ and dont feel particularly special on LinkedIn. I feel like I get the same recruiter spam as anyone else." — tayo42 [c:50971801]
> （译文：我有 500 多个联系人了，在 LinkedIn 上也没什么特别的感觉，收到的猎头垃圾邮件跟所有人一样。）

反方向的证据同样存在：有人靠 LinkedIn 找到了上一份工作，有人的新职位就是从招聘帖来的。但那已经是另一件事了。

> "It used to be a viable platform to find jobs; no longer. I got 4 jobs via LinedIn apply now and the experience was far superior to Monster, Indeed, etc at the time. Now it’s just a job dating site.<br>People have a right to be pissed off." — garciasn [c:50970804]
> （译文：它过去是找工作的可行渠道，现在不是了。我当年通过 LinkedIn 拿到 4 份工作，体验比 Monster、Indeed 好得多。现在它就是个求职交友网站。<br>人们有权生气。）

### 六、离开之后：数据留着，邮件还在来

最让人后背发凉的部分在退出环节。

> "I finally ditched LinkedIn earlier this year after being constantly spammed with fake job offers and a feed of AI-generated trash. I made sure to fully wipe my profile, as best as they let you.<p>A few months later, a coworker wished me a happy birthday and told me LinkedIn had just alerted her a few hours prior. So cool that they&#x27;ve kept my info and still use it like that." — xvxvx [c:50970100]
> （译文：我今年早些时候终于弃用了 LinkedIn——一直被假招聘邮件轰炸，信息流全是 AI 生成的垃圾。我确保把自己的资料删干净了，尽他们允许的程度。<br>几个月后，一位同事祝我生日快乐，说 LinkedIn 几小时前刚给她发过我的提醒。太好了，他们留着我的资料还这么用。）

删号之后照样收到邮件，也有人遇到。

> "After a while I decided I was getting no value from being there, so I deleted my account.  Within hours I received spam to that email address." — ColinWright [c:50970134]
> （译文：过了一阵我觉得在那儿没什么价值，就把账号删了。几个小时内，我就收到了发到这个邮箱的垃圾邮件。）

想重新注册以跟进某些链接，代价是交身份证照片；想注销，反而登录不进去。

> "I made the mistake of trying to sign up again recently to follow links; it informed me it needed me to provide photo ID (no thanks) after taking my details, not before. Now I can&#x27;t sign in to delete the account." — mellosouls [c:50970787]
> （译文：最近我为了跟进一些链接又去注册，这本身就是个错误：它在我填完资料之后才说需要提供身份证照片（不用了谢谢），不是之前。现在我反而登录不进去、没法注销这个账号了。）

实际的解法相当朴素：给每个服务一个独立邮箱。

> "If you have your own domain and your email provider offers catch-all, this is pretty trivial. I have a different email address for pretty much every service I use." — ozyschmozy [c:50970258]
> （译文：如果你有自己的域名、邮箱服务又支持 catch-all，这件事就很简单。我几乎给每个服务都用不同的邮箱地址。）

而 neya 自己的结论更干脆。

> "I personally think an old school personal website is still the best way to go." — neya [c:50972153]
> （译文：我个人觉得，老派的个人主页依然是最靠谱的办法。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 机制解释 | irvingprime | 那些请求本来就是通用销售线索，付了 Premium 也不会变好 |
| 质疑当事人 | caminante | OP 生气是因为期待落空；LinkedIn 靠「可能有回报」的可能性把人吸住 |
| 当事人反驳 | neya | LinkedIn 自己把界面写成「client」，承诺没兑现就是欺诈 |
| 升级路径 | swat535 | 拒付有效，但账号可能被封 |
| 走监管 | techiferous | 向州检察长或 FTC 举报 |
| 历史账本 | myanonuser134 | 2015 年为群发邀请邮件赔过 1300 万美元 |
| 平台诊断 | hellojomp | 没人买 Premium，于是制造并保留「有人看了你」的错觉 |
| 数据判断 | proxyscore | 平台上八成左右是假招聘 |
| 离场方案 | neya | 回老派个人主页 |

## 总体情绪

这场讨论的底色不是愤怒，是疲惫。黑招本身并不新鲜：2015 年的集体诉讼、伪造的邀请邮件、注册后那个套密码的登录框、只能在桌面端取消订阅、把「谁看过你」变成付费项——二十年下来，LinkedIn 换的是皮肤，不是手法。

但 2026 年 12 月这一版有一样新东西：它不再是骚扰，而是有了明确的收费点。通知免费告诉你名字，名字成了钩子；名单成了商品；付了钱，连商品都不给你看。这已经不是「平台不太厚道」，而是「报价与交付不符」这种可以被指控的东西。

争论最终分成两边。一边认为这只是「通用销售线索 + 付费墙」的常规操作，OP 属于期待落空；另一边认为平台既然在界面上写了「client」，就该对这份名单负责，这是定价策略而不是 Bug。两种说法在事实层面都没法证伪——没有人能证明那些通知背后是真人还是脚本，因为谁也看不到那份名单，也没人能证明自己付的钱里到底含有什么。

到头来剩下的只有一个问题，而且没有人能回答：你永远无法知道自己买到了什么，因为你买的那份东西，恰恰是付款之后才消失的那一份。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Tell HN: LinkedIn is resorting to fraud to sell premium（主帖，510 分 / 93 条评论） | <https://news.ycombinator.com/item?id=50968901> |
| 2 | LinkedIn to drop job titles, employer info and emails from connection data exports（评论区引用的 GeekWire 报道） | <https://www.geekwire.com/2026/linkedin-to-drop-job-titles-employer-info-and-emails-from-connection-data-exports-after-sunday/> |
| 3 | LinkedIn's use of member's names in repeat invitations（评论区引用的 deceptive.design 记录） | <https://deceptive.design/enforcement/linkedin-s-use-of-members-names-in-repeat-invitations/> |
| 4 | ReportFraud（评论区推荐的 FTC 举报入口） | <https://reportfraud.ftc.gov/> |
| 5 | Find my Attorney General（评论区推荐的州检察长查询入口） | <https://www.naag.org/find-my-ag/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖发稿时 510 分 / 93 条评论，2026-12-19 19:18 UTC 上线；归档快照 2026-12-20 03:58 UTC 入库 89 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论原文逐条比对，截取段落均为原文中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按原文保留。抓取时 HN 页面已不再显示评论分数，归档与 Algolia 的评论分数字段亦均为 0，故引文选择依据为讨论位置与内容价值，而非评论分数。

文中通知内容、付费后请求列表消失、在线客服拒绝转人工、以信用卡拒付拿回退款等描述，均转述自发帖人 neya 在主帖与评论区的自述，本站未向 LinkedIn 独立核实；关于「是否构成欺诈」的判断属发帖人与评论者的观点，不构成法律意见。文中提到的其他用户经历（2015 年 Perkins 诉 LinkedIn 集体诉讼、注册后的钓鱼表单、12 月 20 日生效的数据导出限制等）均来自评论者陈述或其所引报道。评论中提及的第三方产品与站点仅为讨论语境，本站未做评测。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
