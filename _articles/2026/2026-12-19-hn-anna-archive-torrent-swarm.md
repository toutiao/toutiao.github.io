---
layout: post
title: >-
  25,386 个种子，86% 只剩五个以内：Anna's Archive 关站后的民间接力
date: 2026-12-19
hn_id: 50955002
categories: [articles]
excerpt: >-
  站点被执法关停后，主力做种者随之消失：25,386 个 torrent、1.67 亿个文件里，86% 只剩 5 个种子以内。同一天前后脚登上 HN 首页的两款工具，一款给种子做分诊，一款让书目离线可查。
tagline: >-
  书还在盘里，种子先死了。
---

> 来源：HN 讨论主帖 [Anna's Archive Torrent Swarm Triage](https://news.ycombinator.com/item?id=50955002)（612 分 / 200 条评论；归档快照 2026-12-18 21:40 UTC 入库 100 条评论），原文是 Project-ELYX 的 ATor 项目 README 与实时看板（正文抓取成功，1398 字符）。同一时刻的第二帖 [Swarmholler: Search Anna's Archive and other book and paper catalogs offline](https://news.ycombinator.com/item?id=50954980)（125 分 / 7 条评论；归档入库 7 条评论），原文是 emberian/swarmholler 的 README（正文抓取成功，3038 字符）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 16 日，影子图书馆 Anna's Archive 被执法行动关停，服务器失联。这场关停在版权争论之外，还留下一个很具体的直接后果：一批数字物件突然失去了唯一可靠的保存者——这个站点不只是 25,386 个 torrent、1.67 亿个文件的目录，它本身就是其中绝大多数 torrent 的主力做种者。服务器一黑，这些种子就失去了最大——有时是唯一——的做种者。按 ATor 项目 README 在 12 月 16 日给出的统计，整个 swarm 里 86% 的 torrent 种子数不超过 5 个。

ATor（Project-ELYX）就是为这件事做的分诊表：一个零依赖的 UDP tracker 抓取器，约 2 分钟扫完全部 25k 个 torrent，每 6 小时由 GitHub Actions 自动重抓一次，数据推到独立的 data 分支，页面直接读那个分支。分诊优先级用的公式抄自 Anna's Archive 自己的 torrent 页面（2026-12-15 存档）：`(seeders + 0.1 * leechers) * (torrent_size / avg_size) + random(0, 2)`，升序排列，分数最低的最紧急——random 的抖动是为了把志愿者打散到分数接近的不同目标上。页面按 Dead、Critical、Endangered、Healthy 四档标注状态，一键复制 magnet，再提供一个 Bulk Seed Generator：填进自己愿意给出的磁盘空间，它挑出装得下又最濒危的那批。仓库里还有两件半成品：一个 indexer，把约 577 GB 压缩的 metadata torrent 解压成 SQLite FTS5 索引（Python 3.10+ 加 zstandard，输出 5 到 10 GB，几小时纯 CPU 时间，坏帧跳过，断点续跑），以及一个叫 swarmwatch 的系统托盘做种健康监视器。整个工具以 public domain 发布。

比主帖早 90 秒发出的是另一条路线：Swarmholler（emberian）不盯着种子，盯着书目。它从 Anna's Archive 的数据库 dump 和其他目录里建 SQLite 索引，让搜索可以离线进行。首次构建把 11.86 million 条记录装进 1.71 GiB 的 SQLite 文件，构建期需要约 11 GiB 空闲空间，其中 4.5 GB 是走 HTTPS 下载的元数据；starter catalog 是截至 2022 年 8 月的 Z-Library 快照加 Project Gutenberg，Parquet 由 DuckDB 2.0.1 读取，检索交给 SQLite FTS5。选定一个文件后，它会通过 BitTorrent 只取需要的分片，再拿 catalog 里的 hash 校验。README 里那个例子最能说明问题：一篇关于吞硬币的 BMJ 论文，PDF 只有 200,751 字节，却躺在一个 639,239,745 字节的 ZIP 里，而这个 ZIP 在一个覆盖 100,000 个 paper ID 的 torrent 内部；两个 LibGen 小说集合共用 945 个 torrent 文件名，同一个文件名指向两个不同的 torrent，所以 resolver 必须知道记录来自哪个集合。README 结尾那一句是整件事的题眼："A catalog hit can outlive every seed. The hash tells you whether you got the expected bytes. It can't make somebody come online."

两帖加起来 207 条评论，归档抓到 107 条。讨论分成四块：种子怎么活下去、要不要换协议、法律与风险在哪、以及一条彻底跑偏的 Humble Bundle 轶事；最后还有一个只有 7 条评论的小帖子，把检索层这一块补齐了。而把两个工具连起来的桥，是评论区自己搭的。

## 讨论焦点

### 一、站点一关，先死掉的是种子

最先被摆上桌面的问题不是「书去哪了」，而是「谁还在传」。

造分诊工具的那位玩家——他自己做的其实是另一个项目 elephant——在评论里说明了这套分配的核心思路：新客户端应该先拿到最稀有的数据集：

> "Yes exactly. This is all controlled by the server, so it can be changed later, but that&#x27;s the idea. The exact algorithm will be tuned later, right now it just sends new clients the rarest datasets." — stavros [c:50956412]
> （译文：对，正是这样。这一切由服务器控制，所以以后可以改，但想法就是这样。精确算法之后再调，目前只是把最稀有的数据集发给新客户端。）

顺着这个思路，立刻有人指出平衡性本身会被攻击：

> "Does this incentivize adversaries to flood the distribution with bogus crap, so that the balancing causes everyone to end up storing mostly crap? Right now, crap won&#x27;t get seeded." — sfink [c:50956715]
> （译文：这会不会反过来激励对手往分发里灌垃圾数据，让平衡机制导致最后所有人存的都是垃圾？现在垃圾数据是没人做种的。）

副本分布的均匀性则是另一个人关心的：

> "One question, does it aim to keep distribution of items even? For example when clients leave, which causes that item A has less copies than other items, does it instruct few existing clients (which are already full), to delete item B (which has the most copies) and download item A to ensure distribution remains even and healthy?" — tzu321 [c:50956056]
> （译文：一个问题，它的目标是保持条目分布均匀吗？比如客户端退出之后，导致条目 A 的副本比其他条目少，它会不会让少数几个现有客户端（他们已经满了）删掉条目 B（副本最多的那个），去下载条目 A，以保证分布依然均匀健康？）

网络健康的角度上，有人给的建议更朴素：

> "It&#x27;s better for the health of the network, if people host large bundles, instead of just the files they&#x27;re interested in." — petra [c:50955487]
> （译文：从网络健康角度看，人们托管大捆包，比只托管自己感兴趣的那几个文件要好。）

### 二、要不要换个协议：torrent、IPFS 与它的替代品

主帖最容易被质疑的地方，是「为什么还在用 2001 年那套做种协议」。第一条提问就是这么直的：

> "Wouldn&#x27;t some sort of P2P distributed filesystem&#x2F;object storage be better at preserving less popular items than torrents?" — tzu321 [c:50955229]
> （译文：某种 P2P 分布式文件系统／对象存储，不是比 torrent 更适合保存冷门条目吗？）

反对意见的落点很实际——不是原理，而是装机量：

> "A protocol which exists, and which is widely supported by software that many users have installed, is much more effective than a hypothetical protocol which no one is using yet." — duskwuff [c:50955307]
> （译文：一个已经存在、并且被很多用户已安装的软件广泛支持的协议，比一个还没人用的假想协议有效得多。）

于是出现了这样一段自问自答：

> "Torrents are that system. Limited traction with IPFS and Filecoin, for comparison. The torrent ecosystem is comparatively robust." — toomuchtodo [c:50955474]
> （译文：Torrent 就是那套系统。相比之下 IPFS 和 Filecoin 的推进程度有限，torrent 生态相对稳健。）

至于那些更冷门的方案，缺陷被说得很具体：Freenet（2023 年改名 Hyphanet）能给你整个数据池的分布，却没法让你只挑一个子集存下来。

> "not being able to viably select subsets of the giant data swarm to store (e.g. things like Freenet, last I checked, just give you a distribution of the whole swarm, not specific subsets of it)" — rincebrain [c:50955332]
> （译文：无法实际地挑选巨大数据池里的子集来存放（比如 Freenet，我上次看的时候，它给你的是整个数据池的分布，而不是其中特定的子集））

一句更短的补充来自另一个方向：

> "Usenet makes this possible." — frostbyte64 [c:50955420]
> （译文：Usenet 能做到这件事。）

还有人对 tracker 这个中心化环节做了补偿设计——没有 tracker 冷启动，可以用 Shodan 搜 BitTorrent 节点来重建；DHT 也能部分替代 tracker，只是冷启动慢一些：

> "DHT replaces trackers to some extent (albeit with a bit of a slower start time)" — thunderfork [c:50957145]
> （译文：DHT 在某种程度上可以替代 tracker（不过冷启动会慢一些））

至于 Radicle、I2P 这些答案，回复只有一句话：

> "Radicle, probably, but would need a veneer for non-technical people." — zamalek [c:50955538]
> （译文：大概是 Radicle 吧，但得给非技术用户包一层界面。）

> "I2P maybe?" — squarefoot [c:50957623]
> （译文：也许是 I2P？）

### 三、真正缺的不是协议，是索引和分发层

讨论转到后面，结论收敛到一句诊断上：torrent 缺的不是传输层，而是索引层。

> "Torrents plus a searchable index would be analogous to that - torrents are more like a clever way of retrieving collections of data, but without an index and search, you can&#x27;t go find any other data." — rincebrain [c:50955351]
> （译文：torrent 加上一个可搜索的索引就类似于那个东西——torrent 更像是取回数据集的聪明办法，但没有索引和搜索，你就找不到别的任何数据。）

> "Torrents are fine, specially with v2. What we need is a layer on top of that to automatically download&#x2F;seed the needed files, which is trivial to do, not trivial to make popular." — nodja [c:50955830]
> （译文：Torrent 本身没问题，尤其有了 v2。我们需要的是在它上面加一层，自动下载／做种需要的文件——做起来很琐碎，难的是让人愿意用。）

「难的是让人愿意用」这句，正好对应评论区里最实在的一个需求：不是每个人都愿意为一堆冷数据专门搭一台 NAS，他们想要的是插上电就能用的东西。

> "I would be delighted to dump $$$ into building a NAS, but I wish it were possible to buy a pre-filled NAS box so I didn&#x27;t have to torrent it." — CamperBob2 [c:50955471]
> （译文：我很乐意砸钱搭一台 NAS，但要是能直接买到一台预装好数据的 NAS 盒子就好了，这样我就不用自己去下。）

真在种的人，说得倒轻松：

> "I seed a few TBs. There&#x27;s no legal problem." — throwaway85825 [c:50955658]
> （译文：我做种几个 TB。法律上没问题。）

技术细节上，有人指出冷启动的真正难点是 tracker 的发现：

> "Private trackers will of course potentially be undiscoverable without an invite or relationship to gain access." — toomuchtodo [c:50955667]
> （译文：当然，私有 tracker 在没有邀请、没有关系的情况下可能是发现不了的。）

而正是这位 toomuchtodo，还把另一个工具直接贴了出来——这就是两个帖子之间的那座桥：

> "Swarmholler: Search Anna&#x27;s Archive and other book and paper catalogs offline" — toomuchtodo [c:50955667]
> （译文：Swarmholler：离线搜索 Anna's Archive 及其他书籍与论文目录。）

### 四、法律这一层：分发有风险，消费几乎没风险

ATor 的评论区里有一整条线在纠结同一件事——把 magnet 链接贴到 HN 首页上，边界在哪。

质疑者的表述相当克制：

> "I know this will be unpopular, but actively promoting piracy on the front page of HN is a weird thing to see." — nickelpro [c:50955247]
> （译文：我知道这会不受欢迎，但在 HN 首页上主动推广盗版，是件奇怪的事。）

他随后给出了自己的法律框架：

> "There&#x27;s an interesting legal dispute here. Distribution without holding a license is illegal, consumption is generally less so." — nickelpro [c:50955373]
> （译文：这里有一场有意思的法律分歧。不持许可进行分发是违法的，而消费一般没那么严重。）

按这个框架，AI 公司被罚的就是「分发」那部分，于是追问来了：

> "And the proportional penalty for Big AI compared to what Aaron Swartz was getting is what? That is not a penalty for Big AI, it&#x27;s a slight inconvenience that will do absolutely nothing to dissuade future abuses, and everyone involved, including defenders of Big AI like you, knows that but won&#x27;t lift a finger to change it." — asadotzler [c:50956527]
> （译文：跟 Aaron Swartz 拿到的惩罚相比，大 AI 得到的「按比例的惩罚」是多少？那对大 AI 来说根本不算惩罚，只是一点轻微的不便，绝对起不到阻止未来滥用的作用；而所有相关的人，包括像你这样替大 AI 辩护的人，心里都清楚，却没人愿意动一根手指去改。）

被回复的那位也补了一句立场声明：

> "Laws exist for you and me and Aaron Swartz but not for Big AI. We should not accept that." — asadotzler [c:50956562]
> （译文：法律对你我、对 Aaron Swartz 有效，对大 AI 却无效。我们不该接受这一点。）

另一边的防御逻辑则是「公开论坛的规矩」：

> "Because I think laws exist? Or because I think keeping up the appearance of following them in public forums subject to them is typical?" — nickelpro [c:50955326]
> （译文：因为我以为法律存在？还是因为我认为，在受这些法律约束的公开论坛上，装作遵守它们是惯例？）

以及拿日常违法做类比的那条：

> "Speeding: A huge percentage of people will admit at least to following flow of traffic up to 9mph over the speed limit, e.g. 44 in a 35, despite this being illegal in most states." — rcoveson [c:50955443]
> （译文：超速：非常大比例的人至少会承认自己跟着车流超速 9 英里，比如限速 35 跑 44，而这在大多数州都是违法的。）

更多的人选择从别的口子绕开这个问题。有人抱怨的是正规渠道本身：

> "provided I didn&#x27;t have to jump through hoops and run spyware because &quot;DRM&quot; was on someone&#x27;s checklist, and provided downloads didn&#x27;t have unreasonable ratelimits that make it impossible to skim through several books." — mzajc [c:50955946]
> （译文：前提是我不必因为某个人的待办清单上写着「DRM」而去折腾一堆手续、跑间谍软件，也前提是下载没有不合理的限速，让我没法一口气翻完几本书。）

也有人把矛头直接指向训练模型的那一方：

> "We can have this conversation once the slop industrial complex is made to respect the same rules that we&#x27;re supposed to." — mzajc [c:50955992]
> （译文：等那个粗制滥造工业复合体也遵守我们本该遵守的规则，我们再来谈这场对话。）

风险的现实面则被说得很具体——被盯上的可能不是人，而是家宽 IP：

> "The publishers probably just haven&#x27;t bothered to index the torrents because the Anna&#x27;s Archive website was the easier way to access it. Once they do index it and determine which of the torrents contain their content (chances are, all of the torrents contain all of the publishers&#x27; content) they may be more interested in sending letters to residential ISPs." — creatonez [c:50956792]
> （译文：出版商大概只是懒得去索引这些 torrent，因为 Anna's Archive 的网站才是更方便的入口。一旦他们索引了，并确定哪些 torrent 里含他们的内容（很可能所有 torrent 里都装着所有出版商的内容），他们可能更愿意把信寄给家宽 ISP。）

同一个作者补充了 torrent 内容的实际形态：

> "For the torrents, the content is not copyright tagged nor is it even sorted by genre" — creatonez [c:50957166]
> （译文：就这些 torrent 而言，内容既没有版权标记，甚至也没按体裁分类。）

于是「我到底在传什么」成了新问题：

> "Is there any way I can discern which type of content I&#x27;d be distributing, before I join the swarm or even finish the download?" — Fnoord [c:50955758]
> （译文：在加入 swarm、甚至在下载完成之前，有没有办法判断我将要分发的是什么类型的内容？）

国别差异则被简略带过：

> "Not in most EU countries. Nobody will try to find which torrent you have uploaded 10 years ago." — weezing [c:50957109]
> （译文：多数欧盟国家不是。没人会追查你十年前上传的是哪个 torrent。）

还有人对被追踪这件事的现实判断：

> "you can&#x27;t get a cop to investigate a stolen bike when you know exactly where it is, but you think they&#x27;re here monitoring hn comments?" — sojournerc [c:50957655]
> （译文：明知道在哪儿的赃自行车你都没法让警察去查，但你觉得他们不会盯着 HN 评论看吗？）

也有为「这就是 hacker 的做法」辩护的：

> "Come on man, I agree with the ethical concern but this is _Hacker_ News. Do pay people for their work, but also it&#x27;s a cool story." — stavros [c:50957634]
> （译文：得了吧伙计，我同意这在伦理上有问题，但这是 _Hacker_ News。请为别人的劳动付钱，但同时这也是个酷故事。）

对这套「珍珠控」反应的评价则来自另一侧：

> "The pearl-clutching reactions to a relatively chill and measured and very much classic-hacker approach to this situation, coming from &quot;hacker&quot; news, is giving me some really good chuckles." — utopianism [c:50956645]
> （译文：来自「黑客」新闻的、对一个相当克制而老派的黑客式做法的那些珍珠控反应，真的让我笑得很开心。）

而被追问「你自己呢」时，一句反问把整条线收住：

> "how about you? tell us about your failures as a righteous champion of epicurian morality." — NamlchakKhandro [c:50956649]
> （译文：那你呢？说说你在享乐主义道德上的失败事迹吧。）

另有一条把版权本身和 AI 训练放在一起算总账的：

> "The cause of intellectual property has been forever debased by copyright-stealing closed weight LLMs marketed at replacing all intellectual labor." — mrtesthah [c:50957021]
> （译文：知识产权这项事业，被那些以取代全部智力劳动为卖点、靠偷版权训练出来的闭源大模型永久地败坏了。）

### 五、Humble Bundle 的 FTP 服务器：一条回复带出一整段旧账

主帖评论区最长的一条支线，是一段完全跑偏的轶事。一位用户讲起当年他发现 Humble Bundle 的下载服务器没设防之后，自己做了什么：

> "i remember back in the day i found out that humble bundle kept their downloads on an unsecured FTP server.....so after downloading every linux game available i contacted them about the issue and they blew me off.....so i put all 100+GB of the collection on the pirate bay......due to a few hardcore seeders it is still alive and well despite me having gone through several computers since then." — jzemeocala [c:50955154]
> （译文：我记得当年我发现 Humble Bundle 把下载文件放在一个没设防的 FTP 服务器上……于是我把能下的 Linux 游戏全都下了一遍，联系他们说这个问题，但他们没当回事……于是我把 100 多 GB 的合集放到了 Pirate Bay 上……靠几个硬核做种者，它到现在还活得好好的，尽管我这期间已经换过好几台电脑。）

有人去核实了它的现状，发现要找的其实是两个 torrent：

> "Went on a dig, it is two torrents apparently, there is only one matching the description, size and timeframe that GP provided." — mschuster91 [c:50955972]
> （译文：我去挖了一下，看起来是两个 torrent，其中只有一个跟 GP 给出的描述、体积和时间范围对得上。）

以及它为什么还活着：

> "the torrents in question are north of 10 years old, if I identified the correct ones. Way past any statute of limitations" — mschuster91 [c:50956041]
> （译文：相关 torrent 已经超过十年了——如果我没认错的话。早就过了诉讼时效。）

同一种「服务器防护为零」的记忆还有一条，来自 98/99 年的 McAfee：

> "This reminds me of a Mcafee server around 98&#x2F;99. If I recall, it was licensed:321@ftp.mcafee.com for fully licensed versions of their entire software suite." — nortlov [c:50956068]
> （译文：这让我想起 98/99 年前后一个 McAfee 的服务器。如果我没记错，它是用 licensed:321@ftp.mcafee.com 这个账号，提供他们整套软件的完全授权版本。）

而那串弱口令的遭遇是这样的：

> "Rather telling that a security business didn’t bother securing their download server. Also, picking 321 for the password." — chorizo [c:50956968]
> （译文：一家安全业务的公司居然懒得给自己的下载服务器做防护，这很说明问题。另外，密码还偏偏挑了 321。）

> "Textbook how you spread your virus. Like Microsoft did." — Datagenerator [c:50956466]
> （译文：教科书式的病毒传播方式，跟微软当年一样。）

然后是道德审判。有人觉得这事过分：

> "Seriously. Humble bundle was such a great concept and execution to the benefit of tons of indie devs. And then you go and do that to them just because your ego got hurt a little." — billypilgrim [c:50956000]
> （译文：说真的，Humble Bundle 的概念和执行都非常好，让大量独立开发者受益。然后你仅仅因为 ego 受了点刺激，就对他们做这种事。）

做游戏的人则有更实际的怨气：

> "People like to glaze HB without mentioning a) their VC money and b) that they negotiated chump change for devs to get keys to hand out due to the premise of charity." — BowBun [c:50956205]
> （译文：人们喜欢把 HB 美化，却不提两件事：一是他们的风投资金，二是他们借着慈善的名头跟开发者谈了个白菜价，让开发者掏钱买 key 去送人。）

「HB 到底是不是风投公司」还吵了一小段：

> "HumbleBundle was not VC-backed companies. It was mostly&#x2F;entirely indie developers." — tyre [c:50956038]
> （译文：Humble Bundle 才不是风投公司。它基本上／完全都是独立开发者。）

> "Huh. I must have imagined they were backed by Sequoia Capital, SV Angel, and something called “Y Combinator” (wonder whatever happened to them)" — lambdas [c:50956217]
> （译文：咦。我一定是记错了，他们背后有红杉、SV Angel，还有一个叫「Y Combinator」的什么东西（不知道后来怎么样了）。）

反驳的一方则把因果关系摆反了：

> "A lot of good indi games get a ton of early exposure through pirates trying it, and some of those pirates still buy them afterwards." — AngryData [c:50956095]
> （译文：很多优秀独立游戏靠盗版用户试玩获得了大量早期曝光，其中一些盗版用户后来还是买了。）

> "You say things like that, and people simultaneously quote Gabe that piracy does not matter because it&#x27;s about a service. Making it easier to pirate certainly has a large impact." — my-huge-pony [c:50956553]
> （译文：像你这么说的时候，人们又会同时搬出 Gabe 那句「盗版不重要，重要的是服务」。让盗版变得更容易，肯定还是有很大影响的。）

当然，也有人根本没打算讲道理：

> "Bibliofile minority... Some of us actually <i>love</i> books, and I am their champion. Others love house plants." — ForOldHack [c:50956854]
> （译文：藏书家是少数……我们中有些人是真的爱书，而我是他们的代表。有些人爱的是室内盆栽。）

回到主线，那条轶事里最要紧的一句在结尾：

> "kudos<br>&lt;&lt; i hope anna&#x27;s get the same treatment<br>we may be at a point of our digital history that the streisand effect will strike" — itchywitchyHN50 [c:50956545]
> （译文：干得漂亮 << 希望 Anna's Archive 也得到同样的待遇 << 我们可能正处在数字史的某个节点上，史翠珊效应即将发动。）

### 六、检索层：书到底该怎么找

第二个帖子的评论区只有 7 条评论，却把「怎么找一本书」这件事拆得很细。

首当其冲的问题是去重：同一个书名会出现在多个集合里。

> "Do you merge those copies by ISBN, or do you keep them apart so that people can pick a copy that has seeders?" — sondelali [c:50956803] [thread 2]
> （译文：你按 ISBN 合并这些副本，还是把它们分开，让人可以挑一个还有做种者的副本？）

回答这条的人不是作者，但给出的是最实在的经验：Anna's Archive 自己维护过热度统计、收藏夹和用户提交的标记（坏扫描、有恶意、缺页等），问题是每本书基本都至少有两个版本，选最优版本很难纯靠机器完成。

> "In practice, basically every book has at least two versions, and it’d be worth it to take the time to pick the best one holistically." — bbor [c:50956971] [thread 2]
> （译文：实际操作中，基本上每本书都至少有两个版本，值得花时间综合挑出最好的那个。）

而选版本这件事需要领域知识：

> "sometimes the most popular version of a book would be a bad scan with no text data, whereas another shadow library had recently obtained a much better one with full text, accurate metadata, and often a much smaller filesize. Or, best case: the .epub!" — bbor [c:50956971] [thread 2]
> （译文：有时候一本书最热门的版本是坏扫描、没有文字层，而另一个影子图书馆最近拿到了好得多的版本：全文、准确的元数据，而且文件往往小得多。最好的情况是拿到 .epub！）

同一个人还提到索引工程本身的体量：原本只想做 50 GB 索引，最后实际用到 500 GB。

> "which eventually involved obtaining ~500GB of index files rather than the ~50GB I had initially" — bbor [c:50956899] [thread 2]
> （译文：最后落到要从头弄到大约 500 GB 的索引文件，而不是最初打算的 50 GB。）

而让他觉得可惜的，是 Anna's Archive 那套 ID 映射表：

> "One of the kind of enchanting things I noticed along the way is that AA relied on a quite extensive dataset mapping all sorts of IDs for academic work: ISBNs, DOIs, MD5s (their IDs — RIP), OrcIds, worldcat, Smithsonian, library of congress, internet archive, wikisource, and tons more." — bbor [c:50956899] [thread 2]
> （译文：一路上让我着迷的一点是，AA 依赖一套相当庞大的数据集，把学术作品的各种 ID 映射起来：ISBN、DOI、MD5（它们自己的 ID——安息吧）、OrcId、WorldCat、Smithsonian、美国国会图书馆、Internet Archive、Wikisource，还有更多。）

于是自然有人问：元数据本身能不能合法托管？

> "Is there an online, legal search of libgen&#x2F;anna&#x27;s metadata? I know the the dump can be found on, e.g. archive.org, so I assume it is legal to host (if you don&#x27;t host the actual books)?" — ks2048 [c:50956989] [thread 2]
> （译文：有没有一个在线、合法的 libgen／Anna's Archive 元数据检索？我知道 dump 可以在 archive.org 之类的地方找到，所以我猜托管它是合法的（只要你不托管那些书本身）？）

> "one of the things Anna&#x27;s Archive hosted was a hacked&#x2F;leaked copy of the WorldCat database" — AzzyHN [c:50957167] [thread 2]
> （译文：Anna's Archive 托管的东西里，有一份被黑／泄露出来的 WorldCat 数据库。）

而最接近情绪底色的一段，来自一位把话说得最重的读者：

> "So, corporations that <br>shamelessly sniff off data via AI leeching, also then want to deny<br>old books to us?" — shevy-java [c:50957269] [thread 2]
> （译文：那么，那些靠 AI 吸血厚颜无耻地扒数据的公司，现在还想把旧书也对我们锁起来？）

> "I think knowledge must become a human right. <br>I also grew up with Wikipedia. We need a Wikipedia for EVERYTHING." — shevy-java [c:50957269] [thread 2]
> （译文：我认为知识必须成为一种人权。我也是看着维基百科长大的。我们需要一个人人都有的维基百科——针对一切。）

最后一句则把这几天的事情收进一个已被用滥的词里：

> "I can only hope that this all pans out into becoming a clear candidate for renaming the Streisand effect" — luxuryballs [c:50956820] [thread 2]
> （译文：我只能指望这一切最后能成为「史翠珊效应」这个词改名的有力候选。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 分诊思路 | stavros | 先把最稀有的数据集发给新客户端 |
| 分诊风险 | sfink | 平衡机制可能被人用垃圾数据灌满 |
| 分布均匀 | tzu321 | 客户端退出后，副本少的条目该被补齐 |
| 网络健康 | petra | 托管大捆包比只托管自己需要的文件好 |
| 协议选择 | duskwuff | 已存在且被广泛支持的协议更有效 |
| 协议选择 | toomuchtodo | IPFS 和 Filecoin 推进有限，torrent 生态更稳 |
| 协议选择 | rincebrain | Freenet 之类没法只存整个数据池的子集 |
| 协议选择 | frostbyte64 | Usenet 也能做到 |
| 协议选择 | zamalek | 大概是 Radicle，但得给非技术用户包一层 |
| 缺失的一层 | rincebrain | torrent 缺的是索引，不是传输 |
| 缺失的一层 | nodja | 需要一层自动下载／做种，难的是让人愿意用 |
| 现实需求 | CamperBob2 | 想买一台预装好数据的 NAS 盒子 |
| 现实需求 | throwaway85825 | 做种几个 TB，法律上没问题 |
| 法律边界 | nickelpro | 在 HN 首页主动推广盗版是件奇怪的事 |
| 法律边界 | nickelpro | 分发违法，消费一般没那么严重 |
| 法律边界 | rcoveson | 公开论坛上超速人人都干过 |
| 不对称 | asadotzler | 大 AI 的惩罚和 Aaron Swartz 完全不成比例 |
| 不对称 | mzajc | 等 slop 工业复合体也守规矩再谈 |
| 风险现实 | creatonez | 出版商可能开始给家宽 ISP 寄信 |
| 风险现实 | Fnoord | 加入 swarm 前怎么判断自己在传什么 |
| 风险现实 | weezing | 多数欧盟国家不追究十年前的上传 |
| 立场辩护 | stavros | 这是 Hacker News，请付钱，但也酷 |
| 立场辩护 | utopianism | 「黑客」新闻上的珍珠控反应真好笑 |
| 轶事 | jzemeocala | 100+ GB 合集放上海盗船，靠几个做种者活到今天 |
| 轶事 | mschuster91 | 那些 torrent 超过十年，早过了诉讼时效 |
| 出版实务 | BowBun | HB 的风投背景和压榨开发者 key 的旧账 |
| 出版实务 | tyre | HB 基本都是独立开发者 |
| 检索层 | sondelali | 同一本书多个集合，按 ISBN 合并还是分开 |
| 检索层 | bbor | 每本书至少两个版本，选优很难机械化 |
| 检索层 | bbor | AA 那套 ID 映射表（ISBN/DOI/OrcId/LoC…） |
| 长期方案 | shevy-java | 知识应该成为一种人权，我们需要一个覆盖一切的维基百科 |

## 总体情绪

这场讨论的底色，不是版权对错，而是「关掉站点不等于关掉文件」被第一次当成一件工程问题来算。服务器一黑，25,386 个 torrent 里 86% 的种子数掉到 5 个以内——于是有人去写 tracker 抓取器，有人去写排序公式，有人去写离线索引，也有人在评论里推演冷启动时怎么重新找到 tracker。做工具的人把话说得很清楚：hash 能告诉你拿到的字节对不对，却不能让任何人上线；而让一个人上线的成本，也许只是一块空硬盘和一个愿意点「copy」的按钮。

分歧集中在两处。一处是法律姿态：一半人把在 HN 首页贴 magnet 当成公民不服从的自然延伸（「这是 Hacker News，请为别人的劳动付钱，但同时这也是个酷故事」），另一半人坚持分发与消费在法律上不是一回事，而且公开论坛本身有规矩。另一处是「谁该被优先救」——按体积还是按稀缺度？按副本数还是按最后种子数？这套排序公式本身就是争论的产物，而不是共识。

而在这些之外，有一个更朴素的答案，它以 Humble Bundle 轶事的形式出现：一台没有防护的 FTP 服务器、100 多 GB 被放上 Pirate Bay 的合集、几个硬核做种者、十年不倒。它精确地演示了 ATor 那张分诊表想证明的事——决定一份数据能否活下来的，不是服务器、不是法律、不是目录，而是有没有人愿意在深夜继续做种。

站点被关掉的那天，有人算清了还剩几个种子；同一天晚上，一块分诊表和一个离线索引同时出现在 HN 上。被关掉的从来不是文件本身，而是文件与愿意保存它的人之间那层薄薄的连接。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Anna's Archive Torrent Swarm Triage（主帖，612 分 / 200 条评论） | <https://news.ycombinator.com/item?id=50955002> |
| 2 | ATor 实时看板：种子健康分诊表 | <https://project-elyx.github.io/ATor/> |
| 3 | ATor 源码与说明（Project-ELYX） | <https://github.com/Project-ELYX/ATor> |
| 4 | Swarmholler: Search Anna's Archive and other book and paper catalogs offline（125 分 / 7 条评论） | <https://news.ycombinator.com/item?id=50954980> |
| 5 | Swarmholler 源码与说明（emberian） | <https://github.com/emberian/swarmholler> |
| 6 | 事件起点：The end of Anna's Archive（官方公告帖） | <https://news.ycombinator.com/item?id=50924202> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 612 分 / 200 条评论，归档快照 2026-12-18 21:40 UTC 入库 100 条评论；第二帖 125 分 / 7 条评论，归档入库 7 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 25,386 个 torrent、1.67 亿个文件、86% 的 torrent 种子数不超过 5、11.86 million 条记录装进 1.71 GiB SQLite、639,239,745 字节的 ZIP、200,751 字节的论文、577 GB 压缩元数据、945 个共用文件名等数字，均为 ATor 与 Swarmholler 两个项目 README 自述的数据，本文未独立核实；执法行动主体、出版商后续动作、法律适用的国别差异等表述均来自评论者转述，不代表本站立场。

本文只做引述与转述，不提供任何 magnet 链接、镜像地址、种子获取渠道或操作指引；文中提到的做种、存储、索引与 tracker 抓取方法均为原项目作者或评论者的自述，本文未做任何复现。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
