---
layout: post
title: >-
  Long Live Anna's Archive：672 分的抗议文，和 152 条评论里拆开的七笔版权账
date: 2026-12-19
hn_id: 50951237
categories: [articles]
excerpt: >-
  一位写作者说，反盗版法只在乎限制公众获取，却不管那些犯下更严重罪行的 AI 公司。672 分的抗议文下面，评论区把版权账拆成七笔：执法是谁推动的、双标算不算双标、毁书毁的到底是什么、站点怎么活、Anna's Archive 自己也干过同样的事、版权与专利制度该怎么改，以及门外的人还能去哪读论文。
tagline: >-
  Anthropic 切书脊没人管，盗版站先被关。
---

> 来源：HN 讨论主帖 [Long Live Anna's Archive](https://news.ycombinator.com/item?id=50951237)（672 分 / 184 条评论；归档快照 2026-12-18 17:29 UTC 入库 100 条评论），原文是 murugappan.com 的同名随笔（正文抓取成功，4259 字符）。同批讨论里的第二帖 [The irony behind Anna's Archive shutdown](https://news.ycombinator.com/item?id=50950493)（199 分 / 52 条评论；归档入库 52 条评论），原文是 carette.xyz 的文章（正文抓取成功，2736 字符）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 16 日，一个叫 Anna's Archive 的影子图书馆在自己的主页上宣布停业：因某项执法行动，他们被挡在自己的服务器之外，数据大部分已由志愿者和少数公司备份，源码打包留给继任者。两天后，murugappan.com 发出一篇随笔，标题就叫《Long Live Anna's Archive》，开头是作者自己的情绪定位：他气得冒烟，而且知道自己不是一个人。

作者自述做过写作者、电影人、音乐人和艺术家。他的落点不是盗版本身，而是执法的不对称。被他称为「有记录以来最大的公共图书馆」的站点被反盗版行动挡在门外，而 Anthropic 的 Project Panama——买下数百万本稀有书、扫描页面用来训练 Claude、把书脊切开，让这些书无法再利用或归档——却在两万亿美元 IPO 前只拿到轻轻一挥手。他的总结是：去他妈的反盗版法，它们更在乎限制公众获取，而不是监管那些犯下更严重罪行的 AI 公司。

他还说了一件常被跳过的事：问任何一个写作者、音乐人、游戏开发者或电影人，他们其实都不介意作品被同行盗版。要紧的是在实体书销售里分到一丁点版税，因为出版商、发行方、推广方、渠道、串流平台都先分过一遍，最后轮到他用门牙刮苹果核。他也承认另一半的事实：世界上超过一半的人口觉得书同样算奢侈品，他自己就当过付不起房租、交不起牛奶钱的人，Anna's Archive 让那样的人的人生丰富了不少。

结尾他写道，Anna's Archive 背后的运动比这个网站更大，并引用 Reddit 顶楼评论的那句「灰烬之中，凤凰涅槃」，落款「Long live Anna's Archive!」。帖子在 HN 上拿到 672 分、184 条评论。

同一天还有第二篇文章进入讨论：carette.xyz 的《The irony behind Anna's Archive shutdown》，199 分、52 条评论。它把 Anna's Archive 之后的空缺对上了另一个人——Aaron Swartz。2011 年，24 岁的 Swartz 通过 MIT 的网络从 JSTOR 下载约 480 万篇学术论文，最高 35 年监禁、100 万美元罚款；JSTOR 撤了民事案，联邦检察官没有撤；2013 年 1 月，开庭前他自杀，终年 26 岁。

原文的另一侧写的是公司。Meta 被抓到从 LibGen 和 Anna's Archive 拉取语料训练 Llama，仅从 Anna's Archive 就取走超过 81 TB，工程师当时评价那是个挺可疑的网站、不会受律师欢迎，照样下了；Anthropic 同样用 LibGen 训练，付出 15 亿美元和解，是史上最大版权和解，模型照旧上线，上个月公开估值 1.5 万亿美元；Meta 那一案至今没付罚金，官司还在走，已有法官认定训练属于 fair use，同时把话说明白了：本判决并不代表 Meta 使用受版权保护材料训练其语言模型是合法的，它只代表这些原告用错了论据。

两篇文章加起来 236 条评论，归档抓到 152 条。争论几乎沿着两篇随笔的裂缝裂开。

## 讨论焦点

### 一、谁按下了那个按钮

没有人承认这次执法是谁推动的。评论区最直接的两条推测都指向公司：

> "At how much of a probability could this takedown be initiated or instigated by ANT?" — ganyu [c:50951656]
> （译文：这次下架有多大可能是由 Anthropic 发起或怂恿的？）

> "I don&#x27;t think it is ANT. More likely it is Spotify" — zikasak [c:50951723]
> （译文：我不觉得是 Anthropic。更可能是 Spotify。）

更值得注意的是另一条判断：矛头未必指向某家公司，而是指向法律本身。

> "Dumb laws often criminalize both good and bad behaviour. That&#x27;s what makes them dumb." — danlitt [c:50951861]
> （译文：愚蠢的法律往往把好的行为和坏的行为一起刑事化。这就是它愚蠢的地方。）

> "This is the reason nobody trusts western governments anymore. I wonder if maybe they can start to evict libraries next, and replace them with coworking spaces for hipster AI startups. What matters to politicians is clearly how much money they make from lobbyists, not what citizens want." — aestetix [c:50951810]
> （译文：这就是没人再信任西方政府的原因。我在想，他们接下来会不会开始驱逐图书馆，换成给潮牌 AI 创业公司的共享办公空间。对政客来说重要的显然是他们能从说客那里拿到多少钱，而不是公民想要什么。）

### 二、作者到底该不该被补偿：一个「不能两头占」的指控

主帖最容易被攻击的地方，是它同时说了两件看起来互相矛盾的话：作者应该得到补偿，普通人应该免费拿到书。

> "EDIT: The OP can&#x27;t have it both ways. You can&#x27;t say that authors should be justly compensated for their work, and also that you have a right to their work for free. Either the communists are right, &quot;all your book belong to us&quot;, or authors should be compensated and you shouldn&#x27;t pirate." — jadar [c:50951724]
> （译文：补充：楼主不能两头占。你不能说作者应该得到公正补偿，同时又说你有权免费获得他们的作品。要么共产主义者是对的，「你的书都归我们」，要么作者应该得到补偿，你就不该盗版。）

反对者给出的版本更细——问题不在要不要补偿，而在谁被罚、谁交了罚款：

> "But you can very well oppose draconian copyright laws while at the same time being upset when they get swiped aside if it&#x27;s a big tech company that breaks them, and they get a slap on the wrist or maybe a fine and it&#x27;s business as usual and they get to siphon all useful content and repackage it to you for a fee, while other projects with less &quot;leverage&quot; get taken down.<p>It&#x27;s the &quot;too big to fail or be taken down&quot; privilege that upsets some of us." — the_af [c:50951906]
> （译文：但你完全可以反对严苛的版权法，同时在它们被无视时感到愤怒——如果违反它们的是一家科技巨头，他们最多挨一记轻拍，或者一笔罚款，然后照旧把所有有用的内容抽走，重新打包卖给你收费，而杠杆没那么大的其他项目却被下架。<br>让我们不满的，正是那种「大到倒不了、也下不掉」的特权。）

主张把人和公司区别对待的人说得更直接：

> "I can absolutely say that individuals copying for personal use is fine and that companies doing the same thing is not.<p>And I do say that!<p>There’s absolutely no reason companies should have all the same rights or be allowed to do all the same things as individuals. Let’s prioritise the humans for once." — barnabee [c:50953489]
> （译文：我完全可以说，个人为自用而复制没问题，公司做同样的事就不行。<br>而且我确实是这么说的！<br>公司没有任何理由享有和个人完全一样的权利、或被允许做一模样的事。就优先照顾一次人吧。）

把这种不对称概括成一句话的是这条：

> "Anti piracy actions have ruined many lives, but they haven&#x27;t ruined the lives or business prospects of anyone at the major AI labs. That&#x27;s the imbalance I see." — scottyeager [c:50952562]
> （译文：反盗版的行动毁掉了很多人的生活，但没毁掉任何一家大 AI 实验室的生活或商业前景。这就是我看到的不平衡。）

另一边的反驳同样具体：盗版表面上打的是公司，实际先被扣工资的是作者。

> "Yeah, except the reality is that authors and artists get rewarded by buying the book from the company that publishes it. So when you pirate, you are punishing the author, artists, and corporation. Pirating to punish corporations is just a rationalization for wanting something for free, while you ignore that you are also screwing the author by hiding behind some political veil." — WillPostForFood [c:50953534]
> （译文：是啦，但事实是，作者和艺术家是靠读者从出版公司买书才拿到回报的。所以你盗版，惩罚到的是作者、艺术家和公司。「为了惩罚公司而盗版」只是想要免费东西的合理化说辞，同时你忽略了躲在政治面纱后面也正在坑作者。）

### 三、毁书到底毁的是什么

主帖说 Anthropic 把书脊切开，让书无法再利用或归档。这句话遭遇了最细的抵抗，理由是出版业本来就在大规模销毁书。

> "You have two choices:<p>1. Destroy the books.<p>2. Scan the books and destroy them.<p>Which do you take?<p>Calling it evil is calling pretty much all libraries in the US as evil. Most books that get donated to my library, if not bought in a book sale, get destroyed. Almost none makes it to the book shelves. Easily less than 1%." — BeetleB [c:50952051]
> （译文：你有两个选择：<br>1. 销毁这些书。<br>2. 扫描这些书，然后销毁它们。<br>你选哪个？<br>说这是邪恶，等于说美国几乎所有图书馆都邪恶。捐给我所在图书馆的书里，除非是在图书义卖会上买来的，大多数最后都被销毁了，几乎没有一本能上书架——不到 1%。）

> "Mass market paperbacks are published in bulk and sent to distribution who sends them to stores.  There&#x27;s no value to a book return, so about half of paperbacks wind up being destroyed for one reason or another, in most cases it&#x27;s just because they didn&#x27;t actually sell.  Libraries destroy books on the regular because they&#x27;re damaged from use (and may be re-purchased) or just running out of space and so they select from titles which have never been checked out.<p>We have rightly decided that government action against books (&quot;book burning&quot;) is bad, but people then take that to somehow mean that all copies of all books are somehow sacred.  That&#x27;s not how publishing has worked since the introduction of the printing press." — luma [c:50953039]
> （译文：大众平装书是批量印刷后交给发行方，再由发行方送进书店。退回去的书没有价值，所以大约一半的平装书会以这样那样的理由被销毁，多数时候只是因为它们没卖掉。图书馆也定期销毁图书：因为使用中损坏（并且可能重新采购），或者只是空间不够，于是从那些从未被借阅过的书里挑。<br>我们已经正确地认定政府针对书籍的行动（焚书）是坏事，但人们接着就把这推导成，好像所有书的所有副本都是神圣的。出版业从印刷术发明那天起就不是这么运作的。）

最具体的细节来自书店的退货制度：

> "For low-margin books (e.g. paperbacks), especially when they&#x27;ve sat unsold for a while, everyone (i.e. both the publisher and the bookstore) can agree that the book isn&#x27;t worth the cost of shipping it any more. The publisher likely won&#x27;t be able to find any way to sell these books anyway.<p>So publishers have created a special case for these &quot;worthless&quot; books: rather than shipping back the entire book to get the &quot;right of return&quot; credit, the retailer can simply send back the book&#x27;s <i>cover</i>.<p>That is, the bookstore can &quot;cover-strip&quot; the book -- rip the cover off and throw the rest of the book in the dumpster -- and send a shipment of just the ripped-off covers back to the publisher." — derefr [c:50953450]
> （译文：对低毛利的书（比如平装书），尤其是在架上放久没卖掉之后，出版方和书店会一致认为这本书已经不值得再付运费运回去，出版方大概也找不到别的卖法。<br>所以出版方为这类「没价值的书」开了个特例：书店不必把整本书运回去换退货额度，只要把书的封皮寄回去就行。<br>也就是说，书店可以「剥封面」——把封面撕下来，剩下的书扔进垃圾箱——然后只把撕下来的封面寄给出版方。）

另一派人认为「珍本」这个词被用滥了：

> "Calling these books “rare” makes it sound like Anthropic was feeding priceless historical artifacts into a shredder. Much of what they were buying were obscure textbooks and reference material that had been sitting around unsold for years." — quietsegfault [c:50952165]
> （译文：把这些书称作「珍本」，听起来就像 Anthropic 在把无价文物塞进碎纸机。他们买的很大一部分，是多年无人问津的冷僻教科书和参考书。）

但反方坚持区分了「批量销毁」和「销毁稀缺件」：

> "Bold and baseless claim. Scanning a mass market paperback into an LLM isn&#x27;t a loss, people can readily get copies themselves on the new or used market with ease.<p>Scanning and destroying rare and antique books[1] - which people may nor otherwise be able to find, borrow, access, or replace - for the sake of training a model... is a much greater loss." — 0ct4via [c:50953387]
> （译文：武断而毫无根据的说法。把一本大众平装书扫进 LLM 不算损失，人们在新品或二手市场很容易就买到。<br>为了训练模型而扫描并销毁珍本与古书——那些书人们可能根本找不到、借不到、也再也替代不了——那才是大得多的损失。）

至于「批量销毁」和「销毁唯一件」的差别，评论里给的数字非常具体：

> "A lot of scholarly works that get an ISBN are printed in runs of as few as 100 copies, and not all copies survive after a few years, so you don&#x27;t want to see any destroyed." — TFNA [c:50953179]
> （译文：很多拿到 ISBN 的学术著作首印只有 100 本，而且过几年不会全部还在，所以你不希望看到任何一本被销毁。）

还有一条把话说到底的：

> "Destroying books is always evil, without exception." — m4rtink [c:50952468]
> （译文：销毁书永远都是邪恶的，没有例外。）

### 四、站点怎么活下去

讨论从理念转到运维，第一个问题很朴素：能不能重建。

> "I wonder if it can be resumed or rebuilt." — rawsyn [c:50951536]
> （译文：不知道它还能不能被恢复，或者重建。）

成本估算立刻跟上来：

> "There was some maths in a previous thread that pegged it at about $50-$60 thousand worth of storage required so it would need some rather deep pockets to do so." — benoau [c:50951595]
> （译文：之前某个帖子里有人算过，存下全部内容大概需要 5 万到 6 万美元级别的存储，那就得是有相当深口袋的人才做得成。）

替代站点也立刻被提到：

> "For those of you who don&#x27;t already know, WeLib is still active.<p>It contains all of Anna&#x27;s Archive, plus their own collection:" — gavinray [c:50951953]
> （译文：还不知道的话，WeLib 还在运行。它包含 Anna's Archive 的全部内容，外加他们自己的收藏：）

> "Unfortunately WeLib appears to be a closed fork of AA" — e12e [c:50953022]
> （译文：可惜 WeLib 看起来是 Anna's Archive 的一个封闭分支。）

再往下就是「分布式保存」这个方案，以及它为什么不够：

> "It could also be done with decentralized storage. 100 people with 500 dollars of storage sounds much more reasonable." — jubilee33 [c:50952751]
> （译文：这也可以用去中心化存储来做。100 个人各出 500 美元的存储，听起来合理多了。）

> "Getting 100 people to reliably provide 500 dollars of storage comes with a big bag of challenges too, all this stuff should already be individually available via torrents so it&#x27;s already failed the easiest and most cost-effective distributed option." — benoau [c:50952993]
> （译文：让 100 个人可靠地各提供 500 美元存储，同样有一大袋麻烦。而且这些东西本来就能通过 torrent 逐个拿到，最省事、成本最低的分布式方案它已经试过了。）

数据量的说法也在评论区被摆了出来：

> "It says 43 million books and 98 million papers, while Anna&#x27;s archive had 72 million books and 239 million papers" — tzu321 [c:50953013]
> （译文：说的数字是 4300 万本书、9800 万篇论文，而 Anna's Archive 曾经有 7200 万本书和 2.39 亿篇论文。）

> "well, finish the first 43 million books first, then complain!" — coldtea [c:50953337]
> （译文：先把第一个 4300 万本读完，再来抱怨吧！）

而真正决定能不能撑住的，是人的风险意愿：

> "I considered seeding their torrents on my seedbox, but I felt it was much higher-profile than what I usually get up to and wasn&#x27;t worth the risk of drawing attention." — loire280 [c:50953202]
> （译文：我考虑过在自己的 seedbox 上做种他们的 torrent，但那件事比我平时做的曝光度高得多，不值得冒险引人注意。）

> "I&#x27;m building out an API around my scans of active torrent swarms (focused on torrent chunks that are at risk of no longer being seeded)" — ethanwillis [c:50954178]
> （译文：我正在围绕自己对活跃 torrent 种群的扫描做一个 API，重点是那些快要没人做种的区块。）

### 五、Anna's Archive 自己也干过同样的事

这是最反讽的一层：被关掉的站点，在「该不该为 AI 训练付费」这件事上，并不站在作者一边。

> "At least Anna&#x27;s Archive itself was consistent, favorable of scraping copyrighted work to train AI." — mahboi [c:50953576]
> （译文：至少 Anna's Archive 自己是前后一致的，它赞成抓取受版权保护的作品来训练 AI。）

> "The difference is, Spotify made deals with the industry before going commercial. On the other hand, AA &quot;used the SFTP to offer high-speed access to files for groups training large language models (LLMs) in exchange for large contributions of money or data&quot; (verbatim from Wikipedia). This kind of shenanigans will 100% get you into trouble with the RIAA." — lou1306 [c:50953924]
> （译文：区别在于，Spotify 在商业化之前就和行业谈好了协议。而 Anna's Archive 「用 SFTP 为训练大语言模型的团队提供高速文件访问，换取大额捐款或数据」（引自维基百科）。这种把戏 100% 会给它招来 RIAA 的麻烦。）

> "Anna was in favor of abolishing copyright specifically to train AI, calling it a national security concern." — mahboi [c:50954185] [thread 2]
> （译文：Anna 主张废除版权，专门就是为了训练 AI，还把这说成国家安全问题。）

> "Anna&#x27;s Archive is dead, but it carries on as language model&#x27;s weights in Claude." — karel-3d [c:50951756] [thread 2]
> （译文：Anna's Archive 死了，但它以 Claude 的模型权重的形式继续活着。）

一位后来者把话说得最冷：

> "It allowed for knowledge to be publicly accessible. It&#x27;s a big reason why frontier labs were able to train their models: they used many textbooks from Anna&#x27;s Archive. Now the site is shut down and the big labs get to keep their models trained on the IP from Anna&#x27;s Archive, meanwhile us plebs get locked out of it." — atheljcarlton [c:50952416] [thread 2]
> （译文：它让知识得以公开获取。前沿实验室能训练出模型，很大一部分原因是他们用了 Anna's Archive 的许多教科书。现在站点关了，大实验室照样保有那些用 Anna's Archive 的知识产权训练出来的模型，而我们普通人被挡在门外。）

而在「作者到底希不希望它死」这个问题上，评论区出现了少见的一问一答：

> "You can wish that it returns, but I can tell you that most artists, writers and creators hope that it dies." — xhkkffbf [c:50951601]
> （译文：你可以希望它回来，但我可以告诉你，多数艺术家、作家和创作者希望它死。）

> "That&#x27;s a big statement, are most &quot;artists, writers and creators&quot; even aware of it&#x27;s existence? I&#x27;ll have to ask my friends who almost all fully fall into one of those categories." — mcbuilder [c:50951650]
> （译文：这话口气不小，多数「艺术家、作家和创作者」知道它存在吗？我得去问问我那些几乎全都属于这几类的朋友。）

### 六、版权与专利制度本身要不要改

第二篇文章把争吵引到制度层面，评论区最热的一段就在这里。有人主张干脆砍掉版权：

> "IMO, just do away with copyright - move to a simple 2 year system, and then to public domain. At least will level the playing field." — anilgulecha [c:50951490] [thread 2]
> （译文：在我看来，干脆取消版权，改成简单的两年期限，之后进入公有领域。至少能让大家站在同一起跑线上。）

> "For the exploiters. Spoken like someone who has never produced IP." — ghrabn [c:50951913] [thread 2]
> （译文：为剥削者。这话说得像是个从没产出过知识产权的人。）

也有人拿专利和版权的长度差做对照：

> "Patents have a 15 year life span, maybe effectively a little more because of filing delays. Copyright terms of effectively over a century.<p>Both patents and copyrights were meant to provide protection of the individual against corporate interests. Both are a form of state enforced monopolies." — abetusk [c:50953250] [thread 2]
> （译文：专利的保护期是 15 年，算上申请延迟可能还略长一点。版权的有效期限超过一个世纪。<br>专利和版权本来都是为了保护个人、对抗企业利益而设计的，两者都是国家强制的垄断。）

> "Copyright is used as a bludgeon to chill opposition, even when fair use applies." — abetusk [c:50953250] [thread 2]
> （译文：版权被当成大棒用来压制反对意见，哪怕合理使用是适用的。）

有人则把锅指向执行方式，而不是制度本身：

> "It&#x27;s pretty reasonable, yeah? That was the policy in 1970. Ronald Reagan did a 180 degree turn away from that policy, nobody successfully pushed back, and now that 180 degree turn is cemented at every level.<p>So the answer isn&#x27;t that patents are inherently bad, it&#x27;s that US patent law has suffered from a malicious implementation for the last going-on-50 years." — schmidtleonard [c:50952655] [thread 2]
> （译文：还挺合理的，是吧？那是 1970 年的政策。里根政府掉头 180 度离开这个政策，没人成功把它推回去，如今这个 180 度转向已经固化在每一层。<br>所以答案不是专利天生就坏，而是美国专利法在过去将近 50 年里被恶意执行。）

最完整的一套判断是这段：

> "The patent system survives because of (i) a notional aim that it can potentially benefit the little guy, and (ii) a relatively even intellectual playing field for industrial inventors. Once those two pillars crumble and it becomes largely a way for a handful of AI-powered giants to monopolize their advantages, it can&#x27;t survive." — AlanYx [c:50952233] [thread 2]
> （译文：专利制度之所以存续，靠的是两点：（一）它名义上可能让小人物受益；（二）产业发明者之间存在一个相对公平的智力竞技场。一旦这两根支柱塌掉，它变成少数几家 AI 巨头垄断自身优势的工具，就撑不下去了。）

最后这句定性最重：

> "It is yet another example where the rich and powerful have a different kind of law and justice applied than the rest of us. That isn&#x27;t irony anymore, it is class-based justice." — vanelsas [c:50951521] [thread 2]
> （译文：这又是富人和权势者适用另一套法律与公正的又一个例子。这已经不是反讽了，这是按阶级分配的正义。）

收尾的是一句转发：

> "There’s class warfare, all right, but it’s my class, the rich class, that’s making war, and we’re winning." — aweiher [c:50954506] [thread 2]
> （译文：阶级战争当然存在，但发起战争的是我的阶级，有钱人的阶级，而我们正在赢。）——转贴自沃伦·巴菲特

### 七、门外的人还能去哪读

最后一条线落在最实际的问题：不是理念，是论文。

> "Alright, I&#x27;m out of the loop. Why is this SUCH a big thing? What is so special about about Anna&#x27;s Archive?" — ShadowOfThePit [c:50952379] [thread 2]
> （译文：好吧我不在这个圈子里。这件事为什么这么重要？Anna's Archive 到底特别在哪？）

> "Millions of students have been able to read scientific articles and reference books, and to access documents that are sometimes hard to find by other means (out-of-print).<p>Anna&#x27;s Archive holds a special place in the hearts of a lot of academics everywhere and has had a measurable positive effect on the lives of many." — Beretta_Vexee [c:50952548] [thread 2]
> （译文：数百万学生借此读到了科学论文和参考书，也读到了别的渠道难以找到的文献（绝版书）。Anna's Archive 在全世界很多学者心里占着一个特殊的位置，对许多人的生活产生了可衡量的正面影响。）

而替代渠道的现状，评论区给出的数字比谁都清楚：

> "Sci-Hub hasn&#x27;t accepted new papers since 2022" — avdelazeri [c:50953663] [thread 2]
> （译文：Sci-Hub 从 2022 年起就没再接收新论文了。）

> "AFAIK, you can request newer (post-2022) papers on sci-hub, and they will be made available in a short amount of time." — antisthenes [c:50954376]
> （译文：据我所知，你可以在 Sci-Hub 上申请较新的（2022 年之后的）论文，它们会在短时间内准备好。）

也有人把个人动机讲得最实在：

> "I want a copy of their book so that I can determine if it&#x27;s worth buying. I&#x27;ve bought too many books that turned out to be useless." — exe34 [c:50953061]
> （译文：我想要一份他们的书，好判断这本书值不值得买。我买过太多结果根本用不上的书了。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 执法动机 | ganyu | 这次下架有多大可能是 Anthropic 推动的 |
| 执法动机 | zikasak | 不像 Anthropic，更可能是 Spotify |
| 制度批判 | danlitt | 愚蠢的法律把好的行为和坏的行为一起刑事化 |
| 制度批判 | aestetix | 下一个被驱逐的可能是图书馆 |
| 双标指控 | jadar | 不能既要求作者被补偿，又要求作品免费 |
| 双标辩护 | the_af | 让人不满的是大公司「倒不了也下不掉」的特权 |
| 立场分配 | barnabee | 公司不该和个人享有同样的权利，优先照顾人 |
| 失衡 | scottyeager | 反盗版毁了很多人的生活，没毁掉任何大实验室的 |
| 反驳 | WillPostForFood | 盗版惩罚的是作者，公司只是顺便 |
| 出版实务 | BeetleB | 捐给图书馆的书，销毁比例不到 1% |
| 出版实务 | luma | 一半平装书因卖不掉被销毁，焚书与销毁是两回事 |
| 出版实务 | derefr | 退货权制度下，书店只把封面寄回去就算退货 |
| 出版实务 | quietsegfault | 「珍本」这个词把冷僻教科书说成了文物 |
| 出版实务 | 0ct4via | 扫平装书不是损失，扫了珍本才是 |
| 异议 | TFNA | 有些学术书首印只有 100 本 |
| 站点存续 | benoau | 存下全部内容要 5 万到 6 万美元存储 |
| 站点存续 | gavinray | WeLib 还在运行 |
| 站点存续 | e12e | 但 WeLib 看起来是个封闭分支 |
| 站点存续 | loire280 | 做种的曝光度风险不值得 |
| 自相矛盾 | mahboi | Anna's Archive 自己也赞成抓取版权作品训练 AI |
| 自相矛盾 | karel-3d | 站点死了，却以 Claude 权重的形式活着 |
| 制度改良 | anilgulecha | 干脆取消版权，改成两年期限 |
| 制度改良 | abetusk | 专利 15 年，版权超过一个世纪 |
| 制度改良 | AlanYx | 专利靠两根支柱撑着，塌了就活不成 |
| 定性 | vanelsas | 这不是反讽，是按阶级分配的正义 |
| 门外视角 | Beretta_Vexee | 数百万学生靠它读到论文和参考书 |
| 门外视角 | avdelazeri | Sci-Hub 从 2022 年起不再接收新论文 |

## 总体情绪

这场讨论的底色不是惋惜，而是被反复确认的「同一套法律、两种待遇」。两篇文章从两个方向把这张账单摆到同一页上：一位写作者说反盗版法只管得住关停站点，管不住把珍本切开去训练模型；另一位写作者说，一个为让论文免费而坐牢至死的年轻人，和一个承认自己在用盗版数据赚钱的万亿 CEO，拿到的是两种司法。

分歧集中在三处。第一处是双标指控：作者到底该不该被补偿，评论区给出了至少三种自洽的答案——个人免费、公司付钱；或者由国家补偿；或者把版权期限砍到两年。第二处是毁书这件事的实际含义：书店本来就因为卖不掉而销毁大量平装书，图书馆定期清理从未借阅的库存，出版商的退货权制度甚至允许书店只把封面寄回去，但在 ISBN 空间里首印只有 100 本的学术著作确实可能因此消失。第三处是 Anna's Archive 自己的位置：它不是清白的，它用 SFTP 给训练模型的团队提供过高速下载权限，还公开主张过为训练 AI 而废除版权。

而在这些之外，是一个更朴素的问题：门外的人怎么办。一条评论说 Sci-Hub 从 2022 年起就不再接收新论文；另一条说 Anna's Archive 本身也没有当下的论文。可总有人在下一门课、下一篇预印本、下一次投稿被拒之前，先要读到那篇东西。

最扎心的可能反而是最平静的那句：Anna's Archive 死了，但它以 Claude 的模型权重的形式继续活着。书没有被读完，站点被关掉了，被关掉的恰恰是那个还在流通的部分。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Long Live Anna's Archive（主帖，672 分 / 184 条评论） | <https://news.ycombinator.com/item?id=50951237> |
| 2 | 原文随笔：Long Live Anna's Archive — murugappan.com | <https://murugappan.com/long-live-annas-archive/> |
| 3 | The irony behind Anna's Archive shutdown（199 分 / 52 条评论） | <https://news.ycombinator.com/item?id=50950493> |
| 4 | 原文：The irony behind Anna's Archive shutdown — carette.xyz | <https://carette.xyz/posts/money_vs_justice/> |
| 5 | 事件起点：The end of Anna's Archive（官方公告帖，3948 分 / 1045 条评论） | <https://news.ycombinator.com/item?id=50924202> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 672 分 / 184 条评论，归档快照 2026-12-18 17:29 UTC 入库 100 条评论；第二帖 199 分 / 52 条评论，归档入库 52 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

两篇文章中关于执法主体归属（Anthropic 或 Spotify）、Anthropic 的 Project Panama 采购与切书脊做法、Meta 采购 81 TB 训练语料、Anthropic 15 亿美元和解与 1.5 万亿美元估值、Aaron Swartz 案的具体刑期与时间点、Anna's Archive 的书目与论文数量（4300 万 / 9800 万与 7200 万 / 2.39 亿）、WeLib 的状态等，均为原文作者或评论者转述，本文未向任何一方独立核实，不代表本站立场。

本文只做引述与转述，不提供任何获取渠道、镜像地址或操作指引；涉及做种、存储与 API 的表述均为原评论者的自述。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
