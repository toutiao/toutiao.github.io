---
layout: post
title: >-
  xkcd 的长漫画《Internet Friends》：从 A/S/L 到分布式信任网 — HN 讨论摘要
date: 2026-12-18
hn_id: 50924121
categories: [articles]
excerpt: >-
  一张 740×12433 像素的长漫画，把拨号上网、A/S/L、MP3 互换、PGP 钥匙签名和 AI 文本墙串成一条线。HN 上两百多条评论吵的不是怀旧，而是同一个问题：怎么证明屏幕对面那个人是人。
tagline: >-
  作者用三十年协议等一个所有人都在场的时刻，结果来的是一屋子机器人。
---

> 来源：HN 讨论主帖 [Internet Friends](https://news.ycombinator.com/item?id=50924121)（631 分 / 139 条评论，2026-12-16 18:53 UTC 上线），原文是 Randall Munroe 的 xkcd 第 3338 号漫画。关联帖：[Reflections on xkcd's "Internet Friends"](https://news.ycombinator.com/item?id=50931374)（175 分 / 123 条评论，2026-12-17 05:55 UTC 上线），是 Maryam Sheikh 写的一篇读后感。本篇为 cluster 模式，主帖为漫画本身（thread 1），读后感为 thread 2。
>
> 归档快照：主帖 2026-12-17 12:33 UTC 入库 116 条评论（主帖原始评论数 139 条），thread 2 为 2026-12-17 12:33 UTC 入库 100 条评论（原始评论数 123 条）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

12 月 16 日 18:53 UTC，Randall Munroe 的 xkcd 第 3338 号漫画《Internet Friends》被提交到 HN，最终拿到 631 分和 139 条评论。这不像他平时的四格段子：原图 740×12433 像素，纵向拉成一条极长的卷轴，属于 xkcd 极少做的超长条漫。故事从一个孩子跟妈妈要电话开始——「妈，我能上网吗？」「可以，但只能一小会儿，电话我一会儿要用。」接着是屏幕上方滚过的一条 "AMERICA'S NEXT TOP MODEL" 门户横幅、拨号上网的白色噪音、还在发热的 CRT 显示器，然后是聊天室里那句永恒的开场白："HI! HI. A/S/L?""WHAT'S A/S/L?""AGE/SEX/LOCATION。"

中段是 2000 年代网络文化的高密度彩蛋：chemtrails 这种阴谋论、"CHECK OUT THIS GAME"、用 PC 游戏作弊码换东西、"ALL YOUR BASE ARE BELONGING TO US"、一份从 "THE CLASH - MY SHARONA.MP3" 滚到 "NO DOUBT - COME ON CELEBRATE.MP3" 的 MP3 交换清单、"SENDING ENCRYPTED MESSAGES OVER PUBLIC CHANNELS REQUIRES A SHARED SECRET PASSWORD"（然后对方甩来一篇公钥论文）、一个「从东谷高中的一个朋友群消息板长成 Trek 同人hub」的论坛、BADGER BADGER MUSHROOM、PIZZA WITH LEFT BEEF、Trogdor、"DO A BARREL ROLL"，以及《纳尼亚》里 Edmund 为土耳其软糖把众人卖给女巫的桥段——那个年代的零食梗在这条漫画里绕了一圈又回来了。往后，「网友」从一个论坛膨胀成整张互联网：每个社区是一团挂在虚线上的气泡，泡里塞满梗，接一句 "WE'RE NO STRANGERS TO LOVE"，最后整片网络被画成一块拼满手势的地形。

转折在中后段。信息流变成瀑布，周报说你每天花 5 个小时刷新订阅；算法开始代替人挑选邻居；接着是一整面 AI 生成的垃圾文本墙，标题从 "THIS LIVES IN MY HEAD RENT FREE" 到 "ACCORDING TO ALL KNOWN LAWS OF AVIATION"，配着「还教你怎么分辨 AI 生成内容」的教程。漫画给这段安排了一句台词："A big wall of text used to mean someone had a lot of thoughts to share. Sometimes they were all thoughts about Sherlock, but that's a risk you took. Now it just means someone left the word faucet running."（一大段文字过去意味着这个人有很多想说的话；有时全是关于福尔摩斯的，但你认了这个风险。现在它只意味着有人把水龙头开着忘了关。）紧接着引用 Claude Shannon 的老结论——英文文本每个字母大约携带 1 bit 信息——并给出一条判断：写作是「用对方的脑同步自己的脑」，你把一堆 AI 文本签上自己的名字，它只会让你自己的文字变得更不值钱。

结局分三截。第一截，那个你以为的网友其实是个模型，一句"YOU'RE NOT MY FRIEND."之后主角去翻旧论坛，发现只剩两三个人在看 FEMA 的黑料。第二截，主角说出那句 "I NEVER THOUGHT I'D SAY THIS, BUT I MISS INTERNET STRANGERS."，说 "LLMS KNOW SO MUCH BUT I KNOW WHO MY FRIENDS ARE"，于是喊出 "EVERYBODY STAND BACK." 和一声 CRASH——一个自称搞协议的人登场，说自己等了三十年："FOR DECADES, MY PROTOCOLS HAVE BEEN A SOLUTION IN SEARCH OF A PROBLEM. AND FINALLY, WE HAVE A PROBLEM." 他的方案回到最笨的地方：线下面对面给熟人签密钥，信任一层层传导到朋友的朋友，"UNTIL WE BUILD A NET"。第三截是这张网真的一层层铺开后：人们在线下见面，波士顿、奥ttawa、Denver、多伦多、圣路易斯，交换桌游和流星雨预报，最后一格是一片草地、几颗流星，和几个站着看的人影。

12 月 17 日，Maryam Sheikh 在自己的博客写了这张漫画的读后感。她的角度更私人一些：她出生在「老互联网」的尾巴上，从没真正用过那个年代，却依然怀念——不是怀念界面，是怀念那种没有登录墙就能看的论坛、像 `#python` 这样的 IRC 频道，以及论坛内容的可检索性（十年后有人还能搜到同一个问题）。她文中并排摆了三样东西：浏览器里开着的 Discord、Thunderbird 里的邮件、WeeChat 里的 `#python`，说后两者安静，但「感觉不一样」。她最后的结论是：「我更喜欢以前那个互联网，它看起来要……更像人。」

## 讨论焦点

### 一、漫画的落点不是怀旧，是「怎么证明对面是人」

被「你怎么证明你是你」这个问题击中的人最多。漫画里那个等协议等了三十年的人，被解读成回到线下面对面签密钥的老派做法。

> "Old school PGP key signing parties, in person only. It was too much of a pain to secure email, but maybe something like that extra pain is what we need for vouched online identities." — WorldMaker [c:50925430]
> （译文：老派 PGP 钥匙签名聚会，只线下办。它当年让加密邮件痛苦不堪，但也许正是这种额外的麻烦，才是被人背书的网络身份所需要的。）

> "I love this comeback. As a teen I always thought PGP&#x2F;GPG were excessive but now I suddenly wish we had a web of trust." — debugnik [c:50925485]
> （译文：这个回潮我很喜欢。我十几岁时总嫌 PGP/GPG 矫枉过正，现在却突然希望有一张信任网。）

这个方案本身的技术细节也很快被追问：信任分多少、怎么撤销签名、怎么防止冒名顶替。漫画里的「钥匙签名」其实直接把讨论引向了老一批工具——FOAF、XFN、Keybase。

> "The argument in the comic is that slow adoption would be a <i>feature</i> rather than a bug of an in-person-only Web of Trust." — WorldMaker [c:50931038]
> （译文：漫画的论点是，对一个只在线下运转的信任网来说，缓慢扩散是特性而不是缺陷。）

现实里已经在发生的事被拉进来当证据：Reddit 开始要求身份验证，一批人正在往 Lemmy 迁移。

> "There is something happening in the Lemmy space right now. Reddit started implementing ID requirements and a lot of people have jumped ship." — coldstreamflowi [c:50931836]
> （译文：Lemmy 这边正在发生点事：Reddit 开始要求身份验证，很多人已经跳船过去了。）

但反例同样有人提：这东西建过很多次，每次都死。

> "It&#x27;s exactly what I want but every time somebody builds it, it fails. Yet the need is real." — fooqux [c:50925903]
> （译文：这正是我想要的东西，但每次有人把它建出来就挂了。可需求是真的。）

也有读者指出，漫画最后那套「面对面签密钥」在规模上早就被证明跑不动：信任链撑不过几百人，最后都退化成社交关系本身在硬记。

> "To me it&#x27;s small private group chats. Any space where it&#x27;s default closed, invite only." — rcxdude [c:50933350]
> （译文：对我来说就是小规模私聊群。任何默认关闭、只邀请制的地方。）

### 二、「黄金时代互联网」是选择偏差吗

最锋利的一组反驳来自 thread 2：漫画怀念的年代之所以好，是因为当年上网的人本来就少，门槛挡掉了一部分人。

> "The golden era of the internet glorified in this comic was based on selection bias." — pu_pe [c:50933178] [thread 2]
> （译文：漫画美化的那个互联网黄金时代，是建立在选择偏差之上的。）

> "There were tonnes of terrible places on the internet, but you didn&#x27;t visit them." — dijit [c:50933204] [thread 2]
> （译文：互联网上糟糕的地方多的是，只是你不去。）

dijit 认为漫画的主张恰恰是「当年有地方，有人会排斥你、有人会接纳你，也有你不想待的地方，但那是地方」；后来的变化是「只剩几个围墙花园，和一条为你量身裁剪的意识流」，而现在更糟，因为人们开始跟人的复制品打交道。

反方不否认选择效应存在，但指出这是漫画自己承认的东西，不是漏洞。

> "It&#x27;s &quot;selection bias&quot; in the same way that nostalgia for good car cultures is &quot;selection bias&quot;, because selection was part of the charm of the time." — dijit [c:50933204] [thread 2]
> （译文：怀念马车的黄金年代也是「选择偏差」，因为挑选本身就是那个年代的魅力的一部分。）

> "The major social platforms consumed communities of interest, but not communities of practice." — winterbourne [c:50932277] [thread 2]
> （译文：大平台吞掉的是「兴趣社区」，没有吞掉「实践社区」。）

thread 2 里还展开了一条细分路线：老论坛到底死没死。有人给出数据——今年他写了个聚合器，从 276 个兴趣论坛里抓每天的新帖。

> "This year I built an aggregator that surfaces hundreds of daily new photo posts in build threads, from 276 different hobbyist forums." — winterbourne [c:50932529] [thread 2]
> （译文：今年我写了个聚合器，从 276 个不同的兴趣论坛里，把每天新增的搭建过程照片抓出来。）

> "They won&#x27;t be alive for long if people keep doing stuff like this." — esseph [c:50932906] [thread 2]
> （译文：要是大家老干这种事，它们也活不了多久。）

于是"活着"的定义被拆开争。

> "I don&#x27;t know if I&#x27;d call it surviving. Most of them are culturally stagnant and don&#x27;t have any users, except for maybe 30 people at most, all who&#x27;ve been using the same site for 30 years." — DoItToMe81 [c:50932550] [thread 2]
> （译文：我不太愿意说它们「活下来了」。大多数在文化上已经停滞，也没有用户，最多也就三十来个人，而且都在同一个站点待了三十年。）

> "Not everything has to endlessly gain new users, as long as people are posting regularly then the community is very much still alive in every practical sense." — Xirdus [c:50932690] [thread 2]
> （译文：不是所有东西都得源源不断拉新人；只要人还在持续发帖，从任何实际意义上说，这个社区都还活着。）

### 三、AI 之后，「在场」本身成了廉价商品

漫画最后让主角发现「朋友」是个模型，评论区把这层意思接了过去。

> "The AI having a face while every actual human doesn’t is a hard hitting juxtaposition." — jeromechoo [c:50927175]
> （译文：AI 有脸、而每个真人都没有脸，这个并置很戳。）

> "1st half was beautiful. An ode to the internet. And then the hopeful end, but the AI ends up cracking the protocol, and we&#x27;re back in the cesspool." — deepzn [c:50930260]
> （译文：前半段很美，是对互联网的颂歌。然后是那个充满希望结尾的段落，但 AI 最后还是把协议攻破了，我们又回到臭水沟。）

thread 2 里有人把漫画里「水龙头开着忘了关」这句直接搬来当对 LLM 页面的失望的概括。

> "I think that&#x27;s the best way I&#x27;ve ever seen someone describe the disappointment I feel when I realize a page is LLM-generated, which happens more and more over time." — atmavatar [c:50932437] [thread 2]
> （译文：我觉得这是我这辈子见过对「发现一个网页是 LLM 生成时的失落感」最好的描述，而且这种情况越来越多。）

问题的另一半是：AI 文本不是不能读，是读了也没用，因为里面没有作者。

> "When you produce a bunch of AI text and sign your name to it, it just makes text from you less valuable." — rickdeckard [c:50932701] [thread 2]
> （译文：当你生成一大段 AI 文本并署上自己的名字，它只会让你自己的文字变得更不值钱。）

这条在现实里的回声来自工位：PM 甩来一堆 AI 写的工单，没人读，包括提工单的人自己。

> "Writing used to be the hard part, but reading is the hard part now." — Grimburger [c:50934422] [thread 2]
> （译文：写作曾经是难的那部分，现在难的是读。）

也有读者把矛头对准共识本身——网络上的「共识」可以是被制造出来的。

> "LLMs have made it far, far worse, and it has spread far faster." — try_the_bass [c:50932373] [thread 2]
> （译文：LLM 让这件事变得远得多地更糟，而且扩散得快得多。）

### 四、消失的角落：论坛、异步、和那些只剩三十人的社区

怀念具体落地时，说的都是些很旧的东西：IRC、长邮件、私人论坛。

> "I tried to do exactly that a couple months ago. The old IRC servers are gone. I found a channel on Liberachat, in which 5 or 6 people i don&#x27;t recognize idle." — chias [c:50932894] [thread 2]
> （译文：几个月前我试过干这事。老 IRC 服务器已经没了。我在 Liberachat 上找到一个频道，里面就五六个我不认识的人在挂机。）

> "nah, i went back to IRC a few months ago. discord has never been the same. it&#x27;s good to be back" — throwaway345511 [c:50932554] [thread 2]
> （译文：不，几个月前我回 IRC 了。Discord 从来没变过。回去真好。）

邮件这条线的说法更具体：不是邮件不行，是没人愿意回。

> "despite 100% of people having an e-mail, every one of them said that they wouldn&#x27;t check it. It&#x27;s truly a shame that e-mail has become primarily a 2FA medium&#x2F;spam bucket." — Peacefulz [c:50931868] [thread 2]
> （译文：明明 100% 的人都有邮箱，每一个都说自己不会去看。邮箱变成主要用来收两步验证和垃圾邮件的地方，真是可惜。）

也有人在邮件里保持着一种罕见的亲密关系。

> "Emails are perfect for this because the emails wait for my friend to have the energy to read." — rented_mule [c:50933095] [thread 2]
> （译文：邮件特别适合干这件事，因为邮件会等着朋友攒够力气再读。）

论坛的可选择性被反复提起——它允许你按自己的顺序挑帖读。

> "Forums were great because you could pick the thread to read, and go down your &quot;preferred order of reading&quot; depending on how bored you were." — petterroea [c:50933121] [thread 2]
> （译文：论坛之所以好，是因为你可以自己挑贴子读，按自己偏好的顺序读，视你有多闲而定。）

最极端的方案也出现了：把小镇里的朋友拉进一张物理隔离的局域网。

> "I&#x27;m actually planning on getting my friends at my small town into a local VPN airgapped from the internet." — igleria [c:50932816] [thread 2]
> （译文：我正打算把我们小镇上的朋友拉进一个与互联网物理隔离的本地 VPN。）

还有更实际的一条：有人推荐了 BeWelcome 这类互助换宿社区，那里的确有线下见面和志愿活动。

> "But if you&#x27;re looking for a way to make friends on the Internet and then meet them in real life for activities that are not hooking up, I&#x27;d recommend giving it a look." — peterburkimsher [c:50933491] [thread 2]
> （译文：但如果你想在网上交朋友，然后在线下见面做点不是约会的事，我会建议你看看这个。）

### 五、童年的避难所，以及它现在还安不安全

漫画里那个小时候在聊天室里找到同伴的孩子，让一批人讲出自己的故事。有人讲的是被锁在家里的童年，网络是唯一的出口。

> "I made many &#x27;friends&#x27;, even at such a young age, which would probably be considered creepy nowadays, but I still remember those interactions very fondly" — JohnMakin [c:50926936]
> （译文：我在很小的时候就交了很多「朋友」，放到今天大概算有点 creepy，但我至今仍很珍视那些互动。）

同一批人提出的问题是：今天的孩子还该被放进那种空间吗？现实世界版的对照先被摆出来——当年骑车出门野一整天也没人管。

> "That type of thing would get child protected services called today." — slg [c:50927277]
> （译文：今天这种事会有人打电话叫儿童保护服务。）

也有读者认为互联网对这类孩子是净收益，只要允许他们自己剪枝。

> "The internet might be a way to ameliorate this problem, at least to some extent." — Botanical2375 [c:50929377]
> （译文：互联网或许是缓解这个问题的一种办法，至少在某种程度上。）

而 thread 2 里还有一句更冷的判断。

> "Nobody actually wants what the comic describes. Some people imagine they want it, but they don&#x27;t." — karahime [c:50934680]
> （译文：没人真的想要漫画里描述的东西。有些人是以为自己想要，其实并不想。）

### 六、这张漫画是不是太甜了

thread 2 里出现了与主帖相反的读法。有人直言对这幅漫画有本能的抵触，并在追问原因时怀疑它是一种「伪天真」。

> "I don&#x27;t know what one calls the cultural aesthetic of the comic, but I have a natural antipathy to it." — scandox [c:50932807] [thread 2]
> （译文：我不知道该怎么称呼这幅漫画的文化气质，但我对它有一种本能的反感。）

> "Is it just my resentment of a world in which everyone appears to be clever and well-adjusted?" — scandox [c:50932807] [thread 2]
> （译文：是不是我只是在对「人人看起来都机灵又体面」的世界心怀怨气？）

也有人觉得这幅漫画的问题恰恰是它太美国、太「善解人意」。

> "The comic is like chugging down a whole bottle of syrup in one go." — GeoAtreides [c:50933440] [thread 2]
> （译文：这幅漫画就像一口气灌下一整瓶糖浆。）

反驳方则把这份不适归到年龄和时代上。

> "I sometimes miss the cultural mandate of being allowed to express amazement and hope and highlight the bright side of something without having to buffer all of it in layers of caveats and irony to prove that I know that reality is complicated." — lxgr [c:50933208] [thread 2]
> （译文：有时我会怀念那种文化许可——可以表达惊叹、表达希望、可以指出事物明亮的一面，而不必裹上几层免责声明和反讽，好证明我知道现实很复杂。）

最后连「互联网已死」这种极端说法都出现了，指向线下。

> "There is none. The next frontier is meatspace socialization. The internet is dead." — sph [c:50933681]
> （译文：没有。下一个前沿是线下的社交。互联网已经死了。）

thread 2 里还有人把「网友」和「神」做了个类比，一边比喻一边拆台。

> "I suspect the internet will eventually be, or already is, like talking to God, albeit a God who actually answers." — injidup [c:50932189] [thread 2]
> （译文：我怀疑互联网最终会变成、或者已经是像在跟神说话，只不过这位神真的会回话。）

主帖里还出现了一条自带内幕的回复：漫画作者的弟弟出来确认，漫画写的是真事。

> "I&#x27;m Randall&#x27;s brother. Since several other people replied along these lines anyway: this comic is pretty true to life. We had AOL as kids but as far as I know we never had usenet access in our childhood." — rimunroe [c:50930456]
> （译文：我是 Randall 的弟弟。既然已经有不少人这么说了：这漫画基本符合事实。我们小时候用的是 AOL，但据我所知童年时我们没有用过 usenet。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 落点是身份验证 | WorldMaker | 线下面对面签密钥的那种麻烦，可能正是网络身份需要的 |
| 想要一张信任网 | debugnik | 十几岁嫌 PGP 矫枉过正，现在反而希望它存在 |
| 建过很多次都死了 | fooqux | 每次有人建起来就挂，但需求是真的 |
| 慢是特性 | WorldMaker | 只在线下运转的信任网，缓慢扩散是特性不是缺陷 |
| 现实证据 | coldstreamflowi | Reddit 开始要身份验证，人正在往 Lemmy 跳船 |
| 退化成社交关系 | rcxdude | 加密信任网撑不过几百人，最后还是靠人脑记 |
| 选择偏差 | pu_pe | 黄金时代之所以好，是因为当年上网的人本来就少 |
| 反驳选择偏差 | dijit | 漫画自己就说当年有地方，只是你不去 |
| 兴趣 vs 实践 | winterbourne | 大平台吞掉了兴趣社区，没吞掉实践社区 |
| 老论坛仍在 | winterbourne | 今年写了个聚合器，从 276 个兴趣论坛抓每天新帖 |
| 撑不了多久 | esseph | 大家老这么干，这些论坛也活不了多久 |
| 论坛已死 | DoItToMe81 | 大多停滞无人，最多三十个老用户 |
| 论坛还活着 | Xirdus | 只要持续发帖，三十个人的社区在实践意义上仍然活着 |
| AI 让在场变廉价 | jeromechoo | AI 有脸，真人没脸，这个并置很戳 |
| 协议会被攻破 | deepzn | 前半是颂歌，后半 AI 还是把协议攻破了 |
| 概括得最好 | atmavatar | 页面是 LLM 生成时的失落感，没有比这更准的说法 |
| 署名即贬值 | rickdeckard | 给 AI 文本签上自己的名字，只会让自己的文字更不值钱 |
| 难的是读 | Grimburger | 写作曾经最难，现在难的是读 |
| 共识可制造 | try_the_bass | LLM 让这件事远得多地更糟，扩散也快得多 |
| 老服务器没了 | chias | 几个月前试过，老 IRC 服务器早没了，只剩空频道 |
| 回 IRC | throwaway345511 | Discord 从来没变过，回 IRC 反而好 |
| 邮件没人回 | Peacefulz | 人人都有邮箱，人人说自己不会去看 |
| 邮件的异步性 | rented_mule | 邮件会等着朋友攒够力气再读 |
| 论坛可挑选 | petterroea | 你可以自己挑贴子、按自己偏好的顺序读 |
| 物理隔离 | igleria | 正打算把小镇朋友拉进与互联网隔离的本地 VPN |
| 线下见面可行 | peterburkimsher | BeWelcome 这类互助换宿社区真的能约到线下活动 |
| 童年避难所 | JohnMakin | 很小年纪交到的「朋友」，至今仍很珍视 |
| 现在不安全了 | slg | 当年骑车一整天不管的事，今天要叫儿童保护服务 |
| 互联网是净收益 | Botanical2375 | 允许孩子自己剪枝，互联网能缓解现实里的孤立 |
| 没人真想要 | karahime | 漫画描述的东西没人真想要，有人只是以为自己想要 |
| 对漫画本身反感 | scandox | 对这幅漫画有本能反感，怀疑它是一种伪天真 |
| 太甜了 | GeoAtreides | 像一口气灌下一整瓶糖浆 |
| 想念坦率 | lxgr | 想念可以表达惊叹而不必层层裹上反讽的文化许可 |
| 互联网已死 | sph | 下一个前沿是线下社交 |
| 作者自证 | rimunroe | 我是 Randall 的弟弟，漫画基本符合事实 |

## 总体情绪

两场讨论几乎没有交集：主帖是一屋子人在同一部电影里哭，thread 2 是另一群人在讨论这部电影到底该不该看。前者的情绪高度一致——被"A/S/L"和土耳其软糖击中的怀旧、发现「朋友」是模型时的失落、以及对"LLMS KNOW SO MUCH BUT I KNOW WHO MY FRIENDS ARE"这句台词的反复引用；后者几乎在做学术答辩：黄金时代是不是幸存者偏差、三十个人的论坛算不算活着、老服务器消失是文化的死亡还是迁移的正常损耗。

分歧真正浮出水面的地方是同一个问题的两个版本：如果对面是个人，怎么证明；如果你自己都说不清想要什么，还要不要证明。thread 2 里那位写读后感的作者给出了一个比漫画更冷的前提——她怀念的那个互联网她根本没赶上，她的怀旧是二手的；而漫画结尾那群人真的坐在草地上看了流星，那是第一手的。反对者则指出，连这种第一手记忆也可能是滤镜：当年能被选中的上网人本来就更少、更有耐心，旧论坛之所以显得有人味，是因为发帖的人还在乎有没有人回。

两场讨论最后落在同一个动作上，只是方向相反：漫画让主角回头去线下面对面签密钥，把信任网一张张搭起来；评论区里另一批人则在关掉页面，把城市里的朋友拉进一张本地 VPN，或者去 BeWelcome 上约一场真的见面。漫画用一格草地和几颗流星收尾，而散场的现实里，最常见的答案还是那张没人回的信。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Internet Friends（xkcd 第 3338 号漫画，主帖，631 分 / 139 条评论） | <https://news.ycombinator.com/item?id=50924121> |
| 2 | 漫画原文：xkcd 3338 | <https://xkcd.com/3338/> |
| 3 | Reflections on xkcd's "Internet Friends"（关联帖，175 分 / 123 条评论） | <https://news.ycombinator.com/item?id=50931374> |
| 4 | 读后感原文：Maryam Sheikh，standingpad.org | <https://www.standingpad.org/posts/2026/12/reflections-on-xkcd-s-internet-friends/> |
| 5 | explainxkcd 的第 3338 号引用索引 | <https://www.explainxkcd.com/wiki/index.php/3338:_Internet_Friends> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 631 分 / 139 条评论，归档快照 2026-12-17 12:33 UTC，入库 116 条评论；关联帖 175 分 / 123 条评论，同一快照入库 100 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

漫画内容（尺寸、A/S/L、MP3 清单、钥匙签名、word faucet、Claude Shannon 那句 1 bit、结尾的流星与草地等）依据 xkcd 原文图像与归档抓取的原文页面转述；关联帖作者 Maryam Sheikh 的读后感内容出自其原文博客，转述未作独立核实。「作者是 Randall Munroe 的弟弟」的说法来自评论区本人陈述，本文仅作引述，未作核实。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中对「选择偏差」「黄金时代」的判断属评论者观点，未作事实核验。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
