---
layout: post
title: >-
  Anna's Archive 关停之后：The Last Shelf 把 1.57 亿册书拆成 1.5PB 种子，Meta 那 82 TiB 还在法庭上
date: 2027-01-02
hn_id: 51137492
categories: [articles]
excerpt: >-
  Anna's Archive 一句「服务器访问权限没了」后下线，社区当天做出接班者：
  只存目录不存书、靠 BitTorrent 分发，1.57 亿册、每个种子约 6 个人。
  而 Meta 用 2000 台 AWS 机器做同一件事，成了 82 TiB 版权诉讼的主角。
tagline: >-
  关停一周后，影子图书馆把责任分给了你家宽带。
---

> 来源：HN 讨论主帖 [The Last Shelf – A Project to Decentralize Anna's Archive](https://news.ycombinator.com/item?id=51137492)（2026-12-31 19:19 UTC 上线，链接贴；外链为项目主页 [thelastshelf.org](https://thelastshelf.org/)，归档时 778 分 / 原始 169 条评论）。
>
> 归档快照：主帖外链正文于 2027-01-01 05:46 UTC 抓取入库（正文 2983 字符），归档入库 100 条评论（原始 169 条，来自 71 个不同账号），评论时间 2026-12-31 19:27 至 2027-01-01 13:59 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。
>
> 本篇为集群模式：同一主题（Anna's Archive 的存续与替代方案）可并入另一帖——12 月 21 日的 [Meta allegedly seeded 82 TB of pirated books via Anna's Archive in largest known](https://news.ycombinator.com/item?id=50998128)（277 分 / 102 条评论，下文标 `[thread 2]`），归档入库 101 条评论（来自 66 个不同账号），评论时间 2026-12-21 22:14 至 2026-12-23 05:50 UTC。thread 2 的外链正文抓取只拿到页面框架、订阅表单与 Tom's Hardware 论坛区的几条评论（正文 3618 字符），诉讼细节来自评论中引用的原文段落，本站未打开原始 PDF 核实。

## 原文概要

12 月 31 日 19:19 UTC，一个叫 The Last Shelf 的项目在 HN 开帖，标题是 [The Last Shelf – A Project to Decentralize Anna's Archive](https://news.ycombinator.com/item?id=51137492)，链接贴，归档时 778 分、原始 169 条评论。项目的自我定位写在首页最上面，一句话：keep what you read, share what you keep——保留你读过的书，并把你保留的分享出去。下面一行小字：免费、开源、不需要账号。

机制比口号具体。首页两个动作：一是 Find a book，搜索 157 million books and papers，下载时只取你要的那一本；二是 Preserve books，问的是 how much disk space can you lend them——有些书几乎已经消失，你能借出多少磁盘空间。站点还有一张覆盖全部种子的地图（every torrent on the map），和一块叫 Guardians 的榜单：These people keep the most books alive. Rare torrents earn more points. 谁保活得久谁排前面，稀有种子换来的积分更高。

关于「自己会不会被找上门」，FAQ 的回答是直白的。Do you host any books? No. 我们的服务器只存目录：书名、作者、每个文件在哪个种子里；书本身由用户之间用 BitTorrent 互传。Can people see my IP address? Yes. 你从谁那里下载、跟谁分享，对方就能看到，随任何种子一样；你可能需要 VPN，取决于你住在哪里，你对自己下载的东西负责。What does the app send, and to whom? 除了 BitTorrent，它只和我们的目录与站点通信，匿名统计默认关闭，需要你自己打开。捐赠页也坦白：应用免费并且会一直免费，捐款只用来付服务器、域名和硬盘，不解锁任何东西；最后一句是——The donation addresses come from our catalog, which isn't answering right now. 捐赠地址来自目录服务，而目录服务此刻并不响应。

项目首页把这条线写成了四段家史。Antiquity：Alexandria 的图书馆毁于火灾、战争与疏于照管，能读到的古书都是因为有人抄过副本。The digital age：志愿者把数百万册书和论文做成公开种子发布，不让任何单一网站成为唯一副本。Recently：域名被查封、服务器下线，种子只要还有人分享就还能工作，只是这些数据太大，一个人存不下。Now：也就是 The Last Shelf——你保留你关心的书并分享它们，别人保留别的。

上线时间点不是巧合。就在这个帖子前几天，Anna's Archive 挂了，只留一句「we lost access to our servers」——这正是评论区吵得最凶的地方。另一条时间线在十天前：一桩把 Meta 告上法庭的版权诉讼，诉状称 Meta 用大约 2,000 台 AWS 服务器向种子网络回灌了约 82 TiB 数据，而它下载了 333 TiB。

## 讨论焦点

### 一、去重：省一半体积，还是砍掉证据

去重是第一个岔路口，因为 Anna's Archive 里同一本书的重复扫描文件实在太多。先有人报出具体量级。

> "For example, the famous book &#x27;the secret&#x27; has ~60 files. I checked 27 files, and they were all from same book, with 3 different ISBN. Keeping 1 file for each ISBN can reduce ~80% of file size." — neverbeenasked [c:51143638]
> （举个例子，名叫《the secret》的那本书有大约 60 个文件。我检查了其中 27 个，全部是同一本书、3 个不同的 ISBN。每个 ISBN 只保留一个文件，文件体积能减少大约 80%。）

也有人当场质疑为什么要用 LLM 做这件事。

> "why do we need a LLM to do that? can&#x27;t we just compare hashes to find the duplicates?" — emkoemko [c:51143186]
> （为什么要用 LLM 做这个？我们直接比对哈希找出重复不就行了？）

提问的人自己补充了重复的两种形态。

> "Some duplicates are exactly same to the hash, but some are like two different scanned file of a same book. for these books, we can OCR and compare similarity of text." — neverbeenasked [c:51143387]
> （有些重复文件是哈希完全一样的同一份，但有些是同一本书的两个不同扫描件。对这类书，可以做 OCR 再比较文本相似度。）

站在另一头的人讲的是版本，不是重复文件。正在做去中心化 Internet Archive 的开发者拿 Project Gutenberg 的数据集举例：78,240 个不同的文件哈希里，有 773 条记录的标题、作者、语言三项都和别的记录重合。

> "As a reader, I&#x27;d love one search result with both editions underneath it. As an archivist, I&#x27;d be horrified if someone discarded either as a duplicate." — Sargos [c:51143300]
> （作为读者，我希望一次搜索就能看到两个版本都挂在下面。作为档案工作者，如果有人把其中任何一个当重复扔掉，我会害怕。）

他举的例子是《弗兰肯斯坦》：1818 年与 1831 年，作者相同、标题相同、语言相同，但玛丽·雪莱做了实质性修订，Gutenberg 那边两个版本都留着。

反对方的核心论据是时间戳。tito 在同一条讨论里说，人类文本与书籍的记录正面临威胁——AI 能生成无法识别的伪文本，这个窗口已经关闭了。

> "If there are two different scans of a book, and we can date those to before ~2020, that book can be even more credible that &quot;yes, this book existed before LLMs&quot;" — tito [c:51143567]
> （如果一本书有两个不同的扫描件，而且能证明它们来自 2020 年之前，那这本书就更能说明「是的，这本书在 LLM 出现之前就存在」。）

他为此在做一个叫 Alexandria 的项目，用 SHA-256 给博物馆、图书馆和科学出版物的文件建哈希清单。数据库怎么设计也成了支线：做书单应用 Margins 的 npunt 说，他们把数据模型改成面向作品而不是面向版本，因为读者通常不按版本思考一本书；另一条评论则指出，面向版本才是出版业真实运转的方式——你读的是一个版本，不是一部作品。

> "Our big change was to orient around work rather than edition, since that&#x27;s how people typically perceive books." — npunt [c:51143631]
> （我们最大的改动是从面向版本改成面向作品，因为人们通常是这样感知书籍的。）

> "Not saying edition data doesn&#x27;t matter at all, just that it not be the primary way we as readers think about a work." — npunt [c:51144524]
> （不是说版本数据完全不重要，只是说它不该成为读者思考一部作品时的首要方式。）

### 二、1.5PB 谁来扛：100 个志愿者的算术

第二个岔路口是资源。tito 给出的算法很朴素。

> "on the resource side, it&#x27;s 1.5PB, it&#x27;s very doable. If you have gigabit internet that&#x27;s about 120 days of your full bandwidth." — tito [c:51143701]
> （资源这一侧是 1.5PB，非常可行。如果你有千兆宽带，那大约等于你满带宽跑 120 天。）

> "So let&#x27;s say you scan the whole thing twice with volunteers, and you get 100 volunteers, that&#x27;s 2 days of their full gigabit bandwidth." — tito [c:51143701]
> （那就假设用志愿者把全量扫两遍，凑到 100 个人，这是他们满千兆带宽跑 2 天。）

如果放慢速度、拉长到 20 天，同样可行。问题不在带宽，在于怎么让人信。

> "Would you trust one published SHA-256 list, or want volunteers independently hashing the same torrents so mismatched dumps get caught?" — bwood84 [c:51143636]
> （你是愿意相信一份公开发布的 SHA-256 清单，还是希望志愿者各自独立对同样的种子做哈希，这样对不上的转储就能被发现？）

tito 自己要的是全库哈希，并且知道 Anna's Archive 已经给每个文件发过 SHA-1 与 MD5。

> "interested in the SHA-256 for every file in Anna&#x27;s Archive (alongside the SHA-1 &#x2F; MD5 they already published with each file). Anyone already building this?" — tito [c:51143443]
> （我对 Anna's Archive 里每个文件的 SHA-256 感兴趣（他们已经给每个文件发了 SHA-1 与 MD5）。有人在做这个吗？）

thread 2 里有人补了工程细节：MD5 至今仍然 preimage resistant，种子分片本身有 SHA-1 保护；真正值得做的是按 BEP 52（merkle tree SHA-256）再算一遍，将来好做 v2 种子，共享效率按文件而不是按分片。

> "to also hash them according to BEP 52 (merkle tree SHA256), because that will allow creating a v2 torrent later with much better sharing properties (per file instead of per shard)." — throwaway89201 [c:50999782] [thread 2]
> （还要按 BEP 52（merkle tree SHA-256）算一遍哈希，因为这样以后可以创建 v2 种子，共享属性会好得多——按文件而不是按分片。）

成本也被算过：852 TB 的哈希算下来大约 65 美元。

> "Hashing 852 TB for ~$65 is wild. Your 2050 example got me thinking.<p>What happens when a museum replaces a scan with a better one under the same identifier? Could someone in 2050 reconstruct the history of that item, including which version the museum was serving in 2026?" — Sargos [c:51003531] [thread 2]
> （852 TB 的哈希花 65 美元，这太离谱了。你那个 2050 年的例子让我想到一个问题：2050 年的人能不能重建一件藏品的履历，包括 2026 年博物馆当时提供的是哪个版本？）

### 三、责任落在谁头上

最实际的问题不是技术，是连带责任。有人一句话把项目的前提问穿了。

> "Wouldn’t taking part in this expose random people to massive personal liability?" — edwinfredy [c:51143394]
> （参与这个，不会让普通个人背上巨大的个人责任吗？）

于是有人提了一个加密分发的方案：下载时只拿密文，同时拿别人的密钥，密文与密钥分散托管到开源中心服务器，再由中心撮合解密。

> "I wonder if there&#x27;s a method to prevent having to expose yourself to the liability of actually downloading mass pirated books, where it downloads an encrypted blob of the books to which you don&#x27;t have the key, and also the keys to other peoples blobs." — reassess_blind [c:51143711]
> （我在想有没有一种办法，能让你不必因为实际下载大批盗版书而承担责任：下载的是一个加密块，你没有对应的密钥，同时也拿到别人那些块的密钥。）

回复很短：加密副本照样是侵权，密钥一旦集中起来，专家证人就能把作品对上号。

> "If someone was worried about liability, I don&#x27;t see how your scheme would help. An encrypted copy of a copyrighted work is still infringing." — teraflop [c:51143988]
> （如果有人担心责任，我看不出你这个方案有什么用。版权作品的加密副本仍然是侵权。）

有人提到 I2P 这类网络：设计上就假设你不知道自己持有哪些数据，要封掉其中一样东西，就得让整个网络违法。

> "There are systems&#x2F;networks that distribute data by design and you don&#x27;t know what you&#x27;re holding in many cases." — viraptor [c:51144021]
> （有些系统／网络在设计上就分发数据，很多时候你并不知道自己持有什么。）

也有人建议先问律师，并给出欧盟的例外条件：明知参与侵权仍然要负责，ISP 才有豁免，而且知情之后还得阻止侵权行为。

> "I would certainly consult a legal expert on this. Because I would expect that you are still liable in many countries because you knowingly participated in copyright violation. E.g. in the EU, you would only have an exception if you e.g. an ISP, but even then you have to prevent copyright violation when you become aware of one.<p>IANAL of course." — microtonal [c:51143978]
> （我肯定会就这件事咨询法律专家。因为我预计在很多国家你仍然要负责，毕竟你是明知参与版权违规的。举例说在欧盟，只有像 ISP 这样的主体才有例外，而且即便如此，一旦知情也得阻止版权违规。当然，我不是律师。）

但风险分布并不均匀：直接走 https 下载不暴露 IP，被权利人追究的案例很少。

> "Direct downloads from https sites doesn&#x27;t let rights holders see your IP, so it seems there&#x27;s not many (any?) cases of people getting in trouble for this." — privacyishuman [c:51144127]
> （从 https 站点直接下载不会让权利人看到你的 IP，所以看起来因为这个吃官司的人很少（如果有的话）。）

他补了一句，需要更好方案的是上传者。而现实里被追责最多的确实不是下载者——thread 2 里有人用一首歌 22.2 万美元的罚单、单个论文上传者面临最高八年刑期（虽最终获判无罪）的案例，来反驳「下载一首 MP3 就毁掉一生」的说法。

反过来看风险分布的评论者说，版权机构其实没那么积极。

> "Copyright agencies aren&#x27;t very motivated. Even the shittiest VPN that spies on all your traffic and sells it to the NSA usually protects you from copyright agencies." — mitxela [c:51145281]
> （版权机构其实不那么有积极性。就算是那种把你的流量都监听下来卖给 NSA 的烂 VPN，通常也能挡住版权机构。）

这条评论末尾留着「3/5」的标记，作者自己大概也留了余地：他说的对象是版权机构，而 The Last Shelf 要面对的是机构背后的国家行为。

最有信息量的是他对项目本身脆弱性的判断，这条末尾是「5/5」。

> "There are approximately 6 volunteer seeders on each torrent with heavy overlap, and they do not have gigabit internet, and they will stop seeding if you ddos them." — mitxela [c:51145306]
> （每个种子大约只有 6 个志愿者在做种，而且重叠严重，他们没有千兆带宽，被 DDoS 就会停止做种。）

这解释了 The Last Shelf 为什么要换一个思路：现在每个种子只有 6 个人守着，The Last Shelf 要做的是把同一本书拆给更多人各守一份。

也有纯经验的对照。

> "torrented from my own residential US ISPs for twenty years without getting so much as a letter. I uploaded about 2 TB in 2026 over my Verizon data plan, almost all of which was obviously pirated copies of actively marketed content" — tad_tough_anne [c:51143684]
> （我用自家美国住宅 ISP 做了二十年种子，一个字都没收到过。2026 年我通过 Verizon 的流量套餐上传了大约 2 TB，其中几乎全是正在热卖内容的盗版拷贝。）

### 四、Anna's Archive 关停：阴谋还是业余

帖子的第一条评论贴的是 Reddit 上的「Anna's Archive Rescue Update」链接，之后讨论很快分成两派。

先是指控派。

> "The sudden shutdown of the site with just a message “we lost access to our servers” was therefore baffling." — TFNA [c:51143423]
> （站点突然关停、只留一句「我们失去了服务器访问权限」，因此让人费解。）

他的完整推论是：Anna's Archive 上线时被宣传成比前代更抗查封的影子图书馆，很多人以为背后有一套把数据广泛分发的复杂系统，所以整个集合不可能被整体下线；如今一句「失去了服务器访问权限」就关掉，于是自然引出「是不是有国家级行为体，为了让其他玩家无法赶上已经用上这些数据的美国和中国 AI 公司，而让 Anna 下线」这种猜想。

另一派的解释更朴素：也许不是阴谋，只是水平不够。

> "Sometimes there’s no conspiracy. Sometimes it’s just a group of people who are amateurs." — Grombobulous [c:51143656]
> （有时候没有阴谋，只是一群业余玩家。）

他补充说 Anna's Archive 大概就是这种情况——一些没赶上 Napster、Kazaa、RIAA 与校园里每个大学生对拷、The Pirate Bay 那几轮点对点战争的人。另一条线则把矛头指向托管商，而不是项目本身。

> "Probably some government action directly on their hosting provider combined with the short sightedness of only using one instead of many different ones spread across jurisdictions." — mouse-5346 [c:51143547]
> （很可能是针对他们托管商的政府行动，再加上只用一家托管商、而不是把服务分散到多个司法辖区的短视。）

还有第三条线，把它和 AI 挂上钩。

> "I think it has more to do with AI as without human curation, open source is left with an LLM infected internet or having to pay publishers billions. To me, this feels more like big US tech pulling the ladder up after climbing it." — xbmcuser [c:51143955]
> （我认为这更多和 AI 有关：没有人做人工策展，开源就会只剩一个被 LLM 污染的互联网，或者得付出版商数十亿。给我的感觉就是美国大厂爬完梯子就把它抽走。）

thread 2 里的说法更直白：先靠 AI 训练赚钱，然后再把 Anna's Archive 关掉。

> "First they leech off data to train for AI profits.<p>Then Anna&#x27;s Archive is shut down.<p>Is this a coincidence?" — shevy-java [c:50998744] [thread 2]
> （先从数据里吸食，拿去赚 AI 的钱。然后 Anna's Archive 就关停了。这是巧合吗？）

他补充的链条是 Libgen 在前、The Pirate Bay 在更早。

### 五、Meta 的 82 TiB：把同一件事做成 2000 台机器

thread 2 的诉讼细节在评论区被反复引用。核心数字是播种与下载的比例。

> "allegedly using around 2,000 Amazon Web Services servers to seed around 82 tebibytes of data against the 333TiB it downloaded" — forsalebypwner [c:50998518] [thread 2]
> （据称用了大约 2,000 台 AWS 服务器，向种子网络回灌了大约 82 tebibytes 数据，而它下载了 333 TiB。）

他的开场白是「连 1.0 的分享率都没做到」——那 82 TiB 是净流出。诉状里的具体位置也有人指出来。

> "Plaintiffs allege this specifically on page 15 of their MSJ" — otterley [c:50998581] [thread 2]
> （原告在动议摘要第 15 页具体主张了这一点。）

比「一次下载等于一次销售损失」更狠的论证来自另一个人：这次行为相当于从 swarm 里抽走了 250 TB 带宽。

> "The seeding doesn&#x27;t matter, they took more than they gave. There&#x27;s a far better argument that this represented 250 TB of bandwidth <i>removed</i> from the swarm than the copyright holders&#x27; old argument that a download is a lost sale." — pessimizer [c:50999101] [thread 2]
> （播种本身不重要，他们拿的比给的多。有个比「一次下载等于一次销售损失」更好的论证：这相当于从 swarm 里抽走了 250 TB 带宽。）

他把定性抬到 RICO：把版权违规当作公司业务的基础构件，这是一个组织化的集体行为，RICO 条款明确写了版权违规；下载是民事行为，但组织起来下载就是刑事的，所以每个参与者都该被逮捕。

反方则在划定「个人风险」的实际边界。有个账号说自己下载一首 MP3、或者几篇纳税人付钱的学术论文，那些大公司就会毁掉他的人生。

> "But don&#x27;t forget people - download a single MP3 or a couple academic papers paid for by the taxpayers and the same big companies will ruin your life for ever!" — m4rtink [c:50998641] [thread 2]
> （别忘了普通人——下载一首 MP3，或者几篇纳税人付费的学术论文，那些大公司就会永远毁掉你的人生！）

这条马上被指出来是歪的——同一个作者回帖说，m4rtink 那条父评论百分之百是错的，他们并没有提出什么更大的论点，只是发了一句假话。

> "big fan of US copyright law, but can you give an example of when somebody&#x27;s life was ruined for downloading &quot;a single MP3 or a couple academic papers&quot;?<p>To my knowledge downloading is dubiously legal in the US, and in practice enforcement is pretty much entirely focused on preventing distribution." — thenewnewguy [c:50999151] [thread 2]
> （我并不喜欢美国版权法，但你能举出哪个例子，有人因为下载「一首 MP3 或几篇学术论文」而人生被毁？据我所知在美国下载是法律上的灰色地带，而实际上执法几乎完全集中在阻止分发上。）

结论更平实的一句话来自另一个账号：给 AI 公司按欺诈收费也行，反正先把 Anna 放回来。

> "I just want Anna back again, or an alternative reality with a working Google Books..." — emj [c:50998645] [thread 2]
> （我只想让 Anna 回来，或者到一个 Google Books 好用的平行世界……）

还有一条把两件事叠在一起说：把受版权保护的文本大量喂进 AI 模型 Llama，法庭已经判过合法；现在要面对的，是关于通过点对点网络分享这些数据的诉讼。

> "While the courts decided that Meta feeding a mass quantity of copyrighted texts into its artificial intelligence model, Llama, was legal, the company now has to face lawsuits regarding sharing that data over peer-to-peer networks." — sleamus [c:51001041] [thread 2]
> （法院已经判定 Meta 把大量受版权保护的文本喂进其人工智能模型 Llama 是合法的，现在公司要面对的，是关于通过点对点网络分享这些数据的诉讼。）

### 六、把公告发到 Reddit，然后被自己的用户骂

项目把进展公告发在 Reddit 的 r/Annas_Archive，帖子里第一条评论贴的就是那条 Reddit 链接。回应并不友好。

> "Why is Reddit seen as a good place to announce the progress of a project to free information ?<p>I will never download their shitty security-risk app just to read a fucking post ." — damnitbuilds [c:51144857]
> （为什么要把一个解放信息项目的进展公告发在 Reddit 这种地方？我永远不会为了读一篇帖子，去下载他们那个有安全风险的应用。）

后面跟着一串解法：old.reddit.com、F-Droid 上的阅读器、redlib，还有直接搬去 Lemmy。有一个账号说得最直接——Lemmy should be used instead；另一个补充说 redlib 目前还好用，配 LibRedirect 扩展。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 支持去中心化保全 | tito | 1.5PB 的哈希校验是众包能扛的活，而窗口正在关闭 |
| 反对删重复扫描 | tito | 2020 年前的扫描件是「这本书早于 LLM 存在」的证据，删掉就毁掉溯源 |
| 主张版本不等于重复 | Sargos | 读者想一次看到两个版本，档案工作者不想看到任何一个被当重复扔掉 |
| 担心连带责任 | edwinfredy | 普通个人参与的代价由谁承担 |
| 认为加密分发无效 | teraflop | 加密副本照样是侵权，密钥集中就等于自证 |
| 认为风险集中在上传端 | privacyishuman | https 直下不暴露 IP，该设计的是上传者 |
| 认为执法不针对下载 | thenewnewguy | 美国执法重点是阻止分发，不是抓下载的人 |
| 认为只是业余 | Grombobulous | 没有阴谋，Anna's Archive 就是一群没打过 Napster 战争的人 |
| 认为与 AI 有关 | xbmcuser | 大厂爬完梯子就抽走，开源只剩被 LLM 污染的互联网 |
| 认为该按 RICO 追 | pessimizer | 82 TiB 是从 swarm 抽走的 250 TB 带宽，属于组织化的集体行为 |
| 只想要 Anna 回来 | emj | 顺便给 AI 公司按欺诈收费也行 |

## 总体情绪

这场讨论的底色是工程乐观，而不是悲观。评论区里最常见的一类发言是「这个活为什么非得靠一家公司」，答案通常不用解释：1.5PB 分摊到 100 个志愿者身上是 2 天的满带宽，852 TB 的哈希成本是 65 美元，服务器不存书只存目录，剩下的交给 BitTorrent。这套思路本身没有新东西，它只是把 Napster 与 Kazaa 那一代已经跑通过的机制重新摆了一遍——只是这次要保的不是音乐，是 1.57 亿册书。

但乐观只维持到「谁来担责」这一层就断了。讨论里少有人怀疑这件事在技术上做不做得成，质疑的几乎全是另一件事：普通人的连带责任、加密分发在法律上有没有用、版权机构到底有没有动力。mitxela 那条带 5/5 标记的回复其实点出了真正的软肋——每个种子现在只有 6 个人守着，没有千兆带宽，被 DDoS 就会跑。The Last Shelf 把这件事往反方向推了一步：既然一个人守不住一本书，那就让很多家庭各守几本。影子图书馆没有消失，它只是从一家公司的服务器，搬进了那些愿意分一份带宽的人家里。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The Last Shelf – A Project to Decentralize Anna's Archive（HN 主帖，778 分 / 169 条评论） | <https://news.ycombinator.com/item?id=51137492> |
| 2 | The Last Shelf（项目主页，157 million books and papers 目录与 Guardians 榜单） | <https://thelastshelf.org/> |
| 3 | Meta allegedly seeded 82 TB of pirated books via Anna's Archive in largest known（HN，277 分 / 102 条评论） | <https://news.ycombinator.com/item?id=50998128> |
| 4 | Meta allegedly seeded 82 TB of pirated books via Anna's Archive（Tom's Hardware 报道，外链正文） | <https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months> |
| 5 | Chicken Soup for the Soul v. Meta（动议摘要 MSJ，thread 2 评论指出原告主张在第 15 页） | <https://torrentfreak.com/images/chicken-soup-meta-msj-195.pdf> |
| 6 | Alexandria（tito 的哈希校验项目，thread 1 与 thread 2 均被提及） | <https://github.com/6529-Collections/alexandria> |
| 7 | Alexandria 进度页（thread 2 评论给出） | <https://alexandria-progress.netlify.app/> |
| 8 | Anna's Archive Rescue Update（thread 1 第一条评论贴出的 Reddit 公告） | <https://www.reddit.com/r/Annas_Archive/comments/1yw2vx5/annas_archive_rescue_update_dec_28_important/> |
| 9 | redlib（thread 1 评论推荐的 Reddit 前端） | <https://redlib.privadency.com/> |
| 10 | Project Gutenberg（thread 1 评论用于说明同一本书两个版本的样本） | <https://www.gutenberg.org/ebooks/84> |
| 11 | MD5 preimage resistance 讨论（thread 2 评论引用的 HN 帖） | <https://news.ycombinator.com/item?id=38861824> |

## 免责声明

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 778 分 / 原始 169 条评论，归档入库 100 条，来自 71 个不同账号，评论时间 2026-12-31 19:27 至 2027-01-01 13:59 UTC；thread 2 归档入库 101 条，来自 66 个不同账号，评论时间 2026-12-21 22:14 至 2026-12-23 05:50 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中涉及的具体数字——157 million books and papers、1.5PB、每个种子约 6 位志愿者、78,240 个不同哈希、773 条重复记录、约 60 个文件与 3 个 ISBN、约 80% 与 50% 的体积缩减、852 TB 哈希成本约 $65、约 2,000 台 AWS 服务器、82 TiB 与 333 TiB、250 TB 带宽、2020 年前的扫描件、单首歌 22.2 万美元罚单与单个论文上传者面临最高八年刑期等——分别出自项目主页正文与 HN 评论者本人的发言，本站未作独立核实。

thread 2 的外链正文抓取只拿到页面框架、订阅表单与 Tom's Hardware 论坛区的几条评论（正文 3618 字符），诉讼细节来自评论中引用的原文段落；动议摘要 PDF 本站未打开核实。

本篇话题涉及版权、影子图书馆与个人法律责任，部分引文含情绪化表述与未经证实的指控（例如「Meta 是关停 Anna's Archive 的参与者」「Anna's Archive 被某个国家级行为体拿下」），本站仅作讨论记录，不代表事实认定，也不代表本站立场；涉及个人的负面表述一律归因于发言者本人。

文中出现的第三方链接（Reddit 公告、动议摘要 PDF、Alexandria 项目等）均由评论者本人给出，本站未核实其内容与可用性。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
