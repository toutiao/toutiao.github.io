---
layout: post
title: >-
  Anna's Archive 的最后一页：服务器被锁、数据还在，433 条评论里的七个追问
date: 2026-12-17
hn_id: 50924202
categories: [articles]
excerpt: >-
  一纸执法行动让站点和服务器同时失联，公告里只留下一把没用来签名的 Ed25519 公钥和一份源码压缩包。
  433 条评论几乎没人问怎么救回来，大家追问的是另一件事：被关掉的到底是盗版站，还是 AI 训练数据的入口。
tagline: >-
  书还在，通道没了：这次被关掉的是入口，不是文件。
---

> 来源：HN 讨论主帖 [The end of Anna's Archive](https://news.ycombinator.com/item?id=50924202)（2008 分 / 433 条评论；同一时刻 Algolia 记为 2025 分 / 144 条顶层评论，归档 2026-12-16 23:50 UTC 入库 100 条评论），原文是 Anna's Archive 的官方公告 [The end of Anna's Archive](https://annas-archive.gl/)（正文抓取成功，2458 字符，含完整 PGP 密钥块与域名沿革链）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

> ⚑ **地缘与产业背景**：本文涉及版权执法、AI 训练数据的来源国别差异，以及唱片业与出版业的游说结构。引文中的执法主体归属、公司名单、国别判断与产业数字，均为原帖或评论者转述，本文未独立核实，不代表本项目立场。⚠ Review recommended.

## 原文概要

2026 年 12 月 16 日 18:58 UTC，一个叫 Anna's Archive 的站点在自己的主页上宣布停业。它是那种被称为「影子图书馆」的东西：把书、论文、期刊的元数据做成一个可检索的目录，文件本身通过 torrent 分发，索引和文件分开放置在多个托管商与合作方手里，运营成本靠捐款维持。目录有多细，评论区有人从 torrent 文件名里翻出过 'academia'、'r theses' 这样的子索引。同一片生态里还有别的名字，有人报平安说 Z-Library 还开着，也有人补一句 Library Genesis 同样健在。

公告正文很短，核心是一句：因某项执法行动，他们被挡在了自己的服务器之外。志愿团队本身没事，但没有服务器、也拿不到数据，运营只能到此为止。他们判断这很可能就是 Anna's Archive 的终点。

接下来的细节更具体。数据大部分已经由志愿者和少数几家公司做了备份，之后会探索长期保存的方案；捐款通道同样被锁，而每月进来的捐款「刚好只够维持服务器运转」，手里一小笔积蓄将投入长期保存；无法退款，如果将来能恢复运营，会尽量兑现既有会员的权益——公告把这句写得很轻，但读得出份量。

公告还留了两样东西，是给继任者的技术遗产。一是 Ed25519 的 PGP 公钥，配一条用 Wayback 存档串起来的域名沿革链：pilimi.org → annas-archive.org → annas-archive.li → annas-archive.gl → annas-archive.pk / annas-archive.gd，用来说明这些域名背后是同一伙人；二是源码仓库最后一个完整 git tree，打包成 annas-archive-repo-2026-12-16.zip，挂在裸 IP 的 HTTP 目录下（179.43.143.162），已经有评论者贴出 sha256 供其他人比对：51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e。公告署名为「Anna and the team」，并要求：续用这份代码和数据的人别再用 Anna's Archive 这个名字，没有那把公钥签名的官方消息一律是骗子。

这条帖子在 HN 上炸开：2008 分、433 条评论，Algolia 此刻记为 2025 分 / 144 条顶层评论，归档在发稿前抓到其中 100 条。评论几乎立刻分成几条清晰的线路：服务器到底是被托管商断供还是被查封；文件还能不能找回来；一条没有签名的公告可不可信；幕后是唱片产业还是 AI 公司；以及「偷」这个词该怎么用。

## 讨论焦点

### 一、锁住的是网站，还是数据

第一个分歧在事实层。公告说的是「被挡在自己的服务器之外」，既没说服务器被没收，也没说站点被下架。两种解读在评论区同时存在，而且指向完全不同的责任方。

> "I interpreted it as some hosting provider locking them out, likely because of government pressure" — AnnikaL [c:50925461]
> （译文：我理解为是某家托管服务商把他们挡在了门外，可能是政府施压的结果。）

> "They don&#x27;t host their data sets at the same location as their website. They are saying their data servers have been seized." — immibis2 [c:50926118]
> （译文：他们并不把数据集和网站放在同一个地方。他们说的是数据服务器被查封了。）

> "Hmm, going to one of Anas-archive links, I don&#x27;t see any government-themed take-down logo pages. Is there any indication of which law-enforcement entity did this?" — SilentM68 [c:50925311]
> （译文：嗯，我打开 Anna's Archive 的其中一个链接，没看到任何政府风格的查封通知页。有没有任何迹象能看出这是哪个执法机构干的？）

这三种说法其实并不冲突：托管商在压力下断供、数据服务器被单独查封、页面上没有查封通知页，可以同时成立。真正缺的是那块通常会挂在网站上的执法通知——它没出现，所以没人说得清是哪一家机构动的手，也没人说得清这次是常规下架还是专门针对数据服务器的执法。公告把定性留白，评论区就把注意力挪到了第二个问题：文件到底还在不在。

### 二、数据大概率还在，能撑住的只有 torrent

这一题的答案在乐观的那一边。文件本身不在那一台被锁住的服务器上，它们散在种子、合作方和志愿者手里。

> "I don&#x27;t understand. They likely have several offline backups of their database.<br>Even if they don&#x27;t, many of their files were seeded to partners and have multiple copies across the globe. How hard is it to recover the catalog from those files?" — maxloh [c:50924585]
> （译文：我不理解。他们大概率有好几份数据库的离线备份。<br>就算没有，他们很多文件是给合作方做过种的，在全球有多个副本。从这些文件里把目录恢复出来能有多难？）

> "Being <i>able</i> to recover on a technical level and wanting to do so are two separate things." — Retr0id [c:50924916]
> （译文：技术上<i>能够</i>恢复，和想不想恢复，是两件不同的事。）

有人把责任推回到架构上：

> "This really sucks, but the writing has been on the wall for years. Things should&#x27;ve been distributed in such a way that operations couldn&#x27;t be stopped without somehow chasing down people all over the world." — skeledrew [c:50924651]
> （译文：这真的很糟，但这事早就写在墙上很多年了。本该把数据分散成一种状态：就算运营被掐断，也不用把全世界的人都追着跑一遍才能恢复。）

而最清楚的一份总结来自把它整个当成种子网络看的人：

> "Anna&#x27;s Archive was the super-torrent seeding network.  The torrents.json file linked a few times here (and captured at archive.org) is the master list of torrents they had published.  If you download and seed a few of those torrents, you will be allocating storage to ensure that not just datasets like this, but <i>this particular dataset</i> remain accessible." — nostrademons [c:50926543]
> （译文：Anna's Archive 就是那台超级做种机。评论区里被贴过好几次、也被 archive.org 收下的那份 torrents.json，就是他们发布过的 torrent 总清单。如果你下载并做种其中几个 torrent，等于把存储空间投进去，保住的就不只是「像这样的数据集」，而是<i>这一份特定的数据集</i>。）

这里有个很典型的错位。公告当作遗产交代下来的是 torrents.json——那份 torrent 索引清单。但 immibis2 说得更干脆：站点不在了，索引也就没用了。

> "…All of this torrent information is useless, because there&#x27;s definitely no way to download a torrent from a website that isn&#x27;t online any more." — immibis2 [c:50926150]
> （译文：……这些 torrent 信息全都没用，因为一个已经上不了线的网站，你根本没办法从它下载任何 torrent。）

真正让数据存活的不是索引，是种子的分布。于是评论区里出现了行动派：有人打算把硬盘从冷存储里搬回来重新做种。

> "In the next few days I will retrieve my hard drives from cold storage and seed whatever torrents I have available" — pocksuppet [c:50926655]
> （译文：接下来几天我会把硬盘从冷存储里取出来，把手上有的 torrent 都重新做种。）

判断则更悲观，也更彻底：

> "…The Internet Archive seems like it could disappear any day now. I used to think it would be like Wikipedia and just endure for decades. In the end, P2P is the only thing that can endure." — zenoprax [c:50925720]
> （译文：……Internet Archive 现在看起来也可能随时消失。我以前以为它会像 Wikipedia 那样撑个几十年。归根结底，只有 P2P 能撑住。）

### 三、一条没有签名的公告

公告的核心要求是「别相信冒牌货」，评论区最尖锐的一批回复就指向这一点：这条要求本身，没有被签名。

> "The key matches the one on github... but why isn&#x27;t the message itself signed?<br>I mean, when complaining that you&#x27;re locked out of your servers, and you post on the server (I presume on a fresh server with DNS pointed to it, which means the enforcers didn&#x27;t seize the DNS, which seems odd), and you have a key that&#x27;s attested... wouldn&#x27;t you sign your message with the key?" — Telemakhos [c:50925916]
> （译文：公钥跟 github 上那个是能对上的……但这条消息本身为什么没有签名？<br>我的意思是，一边抱怨被挡在自己的服务器外面，一边又把消息发在服务器上（我猜是换了一台新服务器、把 DNS 指过去，也就是说执行方并没有收走 DNS，这本身就有点奇怪），手里还握着一把有沿革证明的公钥……那你为什么不顺手用这把公钥把消息签了？）

> "Amen. Until I see a signed message, this message is more likely by an imposter." — geremia26 [c:50927532]
> （译文：同意。在看到签名之前，这条消息更可能是冒牌货发的。）

质疑不止于签名，还有姿态：

> "Whatever else you think, it&#x27;s not professional. There is zero accountability; they are just powerless victims in their narrative who will do nothing to fight back." — mmooss [c:50925988]
> （译文：不管你怎么看，这不专业。他们的叙事里责任为零，自己只是没能力的受害者，什么也不会反击。）

也有人说这份公告写得体面，值得一句谢谢（thatsabadlook：「Anna 谢谢你。这份公告很专业。只是希望很多人都能感受到你们正在承受的东西。」）。两种评价其实说的是同一件事：一次关门本来可以是宣言式的宣告，而它最终更像一份交接单——公钥、压缩包、域名链、下一步。这些东西技术上齐全，但缺一个签名，就没法自证。

### 四、这次为什么是书先挨刀：唱片产业的旧账

一条主流判断是：把 Anna's Archive 逼到墙角的那股力量，来自音乐产业，而音乐产业的反制比图书版权方更重。

> "The fallout from the Spotify catalog seemed to come down a lot heavier than the books. I&#x27;d say without that they&#x27;d still be running.<br>Reckless in hindsight. And arguably seemed so at the time as well." — jddj [c:50924530]
> （译文：Spotify 那次目录泄露事件的反噬似乎比图书重得多。要我说，没有那件事他们现在还在跑。<br>事后看是鲁莽，当时看起来其实也是。）

> "The sad thing is the metadata they released, the Spotify song score or user song like score, was extremely valuable to researchers and much less threatening to Spotify. But they went even farther and decided they need to steal all the songs too, the actual song files." — cm2012 [c:50925295]
> （译文：可惜的是他们放出来的那部分元数据——Spotify 的歌曲评分、用户点赞数那些——对研究者价值很高，对 Spotify 的威胁却小得多。但他们又往前走了一步，连歌曲文件本身都要一并拿走。）

另一位评论者把这次 Spotify 目录泄露的性质说清楚了：它跟 Napster 时代逐个下载 MP3 完全不同。

> "I mean they did when piracy was &quot;download individual MP3s from napster&quot; and &quot;spend ages joining an annoying private tracker site&quot;.<br>The Spotify dump was <i>very</i> different to that. Basically &quot;download all the music you could ever want&quot;. (Or it would have been if they released it anyway.)" — IshKebab [c:50926986]
> （译文：我是说，当盗版还是「从 Napster 一个个下 MP3」和「花半天去加一个烦人的私有 tracker 站」的时候，他们确实是那么干的。<br>Spotify 那次泄露跟这完全不是一回事。它基本等于「把你这辈子想听的音乐全都下下来」。（如果他们真发布的话，本来会是这个效果。））

为什么音乐这一侧的反应这么硬？有人给出了结构性解释：

> "The RIAA has an insane amount of power and they&#x27;re increasingly desperate to hold onto it. They operate like a cartel and have been extremely successful at embedding themselves in governments, paying off lawmakers, and working closely with prosecutors and law enforcement agencies. They&#x27;ve got a big revolving door with a lot of people moving between the government and the RIAA which helps." — autoexec [c:50925265]
> （译文：RIAA 掌握着惊人的权力，而且越来越急于把它守住。他们的运作方式像个卡特尔，在把自己嵌进政府、游说立法者、与检方和执法机构密切合作这几件事上都做得极其成功。他们那儿还有一扇很大的旋转门，很多人在政府和 RIAA 之间来回，这帮了不少忙。）

> "The music industry is tiny amongst media companies (books, film, videogames) and yet somehow manages to set all the rules." — larrik [c:50925124]
> （译文：音乐产业在媒体公司里算最小的（还有图书、电影、游戏），却不知怎么就定下了全部规则。）

> "Meanwhile Suno still gets a free pass somehow, the whole thing is nonsense.<br>Separately, this is a fun related link: <a href="https:&#x2F;&#x2F;allthemusic.info&#x2F;" rel="nofollow">https:&#x2F;&#x2F;allthemusic.info&#x2F;</a>" — hmokiguess [c:50927912]
> （译文：与此同时 Suno 好像照样通行无阻，整件事真是荒谬。<br>另外还有个有意思的相关链接：<a href="https:&#x2F;&#x2F;allthemusic.info&#x2F;" rel="nofollow">https:&#x2F;&#x2F;allthemusic.info&#x2F;</a>）

这段旧账还牵出一个追问：为什么倒霉的是书？答案指向版权方的集中度——以及集中度这个说法本身在评论区就吵了起来。

### 五、出版业的集中度之争

最初的猜测是：图书版权方比唱片公司分散，所以更慢、更弱。事实未必如此。

> "Book publishing is extremely centralized, at least within the US." — thfuran [c:50925341]
> （译文：图书出版业极度集中，至少在美国是这样。）

> "The book publishing is no different, except it&#x27;s a total of five companies instead of three: Penguin Random House, HarperCollins, MacMillan, Simon &amp; Schuster, Hachette Book Group.<br>Similarly to music publishers, they do have hundreds of subsidiaries and imprints to hide this fact." — input_sh [c:50925442]
> （译文：图书出版业没什么不同，只不过是五家而不是三家：企鹅兰登、哈珀柯林斯、麦克米伦、西蒙与舒斯特、哈切特图书集团。<br>和音乐出版商一样，他们靠几百家子公司和子品牌来掩盖这一点。）

前独立出版商 ilamont 直接反对这个前提：

> "Former indie publisher here. I don&#x27;t think this is true. Even within the big publishing giants there are a lot of imprints whose operations are largely independent of the parent.<br>Since 2000, the independent publishing ecosystem has grown quite a bit thanks in large part to digital platforms like Amazon KDP and various POD and wholesale services offered by Ingram. In the 1990s there were under 50k US ISBNs per year, now it&#x27;s over 1 million.<br>There are more books published now than ever before, most by indies with varying degrees of quality, from slop to very high quality work." — ilamont [c:50926051]
> （译文：前独立出版商，说两句。我不这么看。即便在那些大出版巨头内部，也有不少子品牌在运营上基本独立于母公司。<br>2000 年以来，独立出版的生态长了不少，很大程度上靠的是 Amazon KDP 这类数字平台，以及 Ingram 提供的按需印刷和批发服务。1990 年代美国每年发行的 ISBN 不到 5 万个，现在是 100 多万个。<br>现在出版的书比以往任何时候都多，多数出自独立作者，质量参差——从粗制滥造到相当出色的都有。）

xp84 反驳的落点在控制权而不是账目：

> "…Hmm. I’m definitely no book publishing insider, so this may just speak to my ignorance, but do people outside of publishing really care about this distinction? The combined ownership still means the parent has complete control, and can any time they want, delete the subsidiary outright, or merge it with another, or decide its policies (for instance, what contractual terms it will dictate for ebooks from a library). This is like pointing out that Saturn was not just another GM brand, or Scion wasn’t just Toyota." — xp84 [c:50926711]
> （译文：……嗯，我肯定不是出版业内行，所以这话可能只说明我自己无知，但出版圈外的人真的在乎这个区别吗？合并所有权的意思仍然是母公司拥有完全控制权：它随时可以直截了当地砍掉子公司，或者把子公司并进另一家，或者决定它的政策（比如，它会为图书馆的电子书规定什么样的合同条款）。这就像说土星不只是 GM 的另一个品牌，或者 Scion 不只是丰田而已。）

到这里，一个数字从"书更多了"转向"权利更集中了"：数量增长发生在长尾，控制力留在头部。

### 六、训练数据的入口，和那份「30 家公司」名单

把 Anna's Archive 和 AI 放在一起的判断，并不是这一次讨论才出现。评论区有人翻出 Anna's Archive 自己在 2025 年 12 月写过的一篇博客，里面点名了哪些 LLM 公司来要过训练数据。

> "Just to quote a very relevant (earlier) blog post by Anna&#x27;s Archive:<br>&gt; Virtually all major companies building LLMs contacted us to train on our data. Most (but not all!) US-based companies reconsidered once they realized the illegal nature of our work. By contrast, Chinese firms have enthusiastically embraced our collection, apparently untroubled by its legality. This is notable given China’s role as a signatory to nearly all major international copyright treaties.<br>&gt; We have given high-speed access to about 30 companies. Most of them are LLM companies, and some are data brokers, who will resell our collection. Most are Chinese, though we’ve also worked with companies from the US, Europe, Russia, South Korea, and Japan. DeepSeek admitted that an earlier version was trained on part of our collection, though they’re tight-lipped about their latest model (probably also trained on our data though)." — input_sh [c:50925353]
> （译文：引用一篇 Anna's Archive 早先写的、非常相关的博客：<br>> 几乎所有构建 LLM 的大公司都联系过我们，要用我们的数据训练。大部分（但不是全部！）美国公司一旦意识到我们做的事在法律上的性质，就改了主意。相比之下，中国的厂商热切地接纳了我们的收藏，对它的合法性似乎毫不在意。这一点值得注意，毕竟中国是几乎所有主要国际版权条约的签署方。<br>> 我们向大约 30 家公司提供过高速访问权限。他们多数是 LLM 公司，也有一些是数据掮客，会转手把我们的收藏卖出去。其中多数是中国公司，不过我们也和美国、欧洲、俄罗斯、韩国、日本的公司合作过。DeepSeek 承认他们早先的一个版本用了我们收藏的一部分数据，不过他们对最新模型守口如瓶（大概也用了我们的数据）。）

这段引文里的名单和国别差异，是评论区后来所有怀疑的基础。跟着就有人去算那 30 家公司付的是什么：

> "From the post: &quot;The donations each month were barely enough to keep the servers running.&quot;<br>Did they give away this high-speed access for free?" — ricardobeat [c:50925505]
> （译文：公告里写着：「每月收到的捐款刚好只够维持服务器运转。」<br>那这些高速访问权限他们是白送的吗？）

> "They asked for either a five digit donation or access to some unique collection that wasn&#x27;t already archived in return.<br>So, we do know that at least 30 companies went down one of those two routes, but there&#x27;s no way for us to know which of the two options those 30 companies took." — input_sh [c:50925663]
> （译文：他们要求的交换条件是二选一：五位数的捐款，或者一份尚未被收录的独家馆藏。<br>所以我们确知至少有 30 家公司走了这两条路中的一条，但无从判断这 30 家各自选的是哪一条。）

于是"谁在动手"这个问题被推到了最刺眼的猜测上：

> "AA was a critical resource to the LLM industry. So there is a possibility that AI companies are involved somehow, in an attempt to raise barriers to entry." — negura [c:50927015]
> （译文：AA 是 LLM 行业的关键资源。所以存在一种可能：AI 公司以某种方式牵涉其中，目的是抬高后来者的门槛。）

> "They have got their copies. Now others can&#x27;t. Coincidence?" — tgv [c:50925239]
> （译文）：他们已经拿到自己的副本了。现在别人拿不到了。巧合吗？）

> "AI companies pulling the ladder up? Who could have seen this coming?" — sedictious [c:50926052]
> （译文：AI 公司在抽梯子？这事谁能预料到？）

> "hypocrisy has been their modus operandi since the very beginning." — vlyan [c:50925725]
> （译文：虚伪从一开始就是他们的行事方式。）

> "Crazy how &quot;load bearing&quot; the &quot;Anna&#x27;s Archive Corpus&quot; has been to AI development, this does feel like closing the door behind you." — klik99 [c:50924970]
> （译文：「Anna's Archive 语料」对 AI 发展的支撑作用真是大得离谱，这确实像是把门在身后关上了。）

把这些拼起来，那句公告里的"enforcement action"就有了第二种可能读法：如果执法动作的推动力来自那些已经拿到高速访问权限的公司，那么被锁掉的就不只是一个盗版站，而是一条后来者再也进不去的通道。这条线在评论区没有证据支撑，只有推断——但它是这场讨论里最有能量的一种解释。

### 七、「偷」这个词，以及谁在替谁背锅

最后一条线绕回最老的争论：这样做到底算不算偷。

> "Steal is not the right word to use here.<br>You wouldn’t download a car" — icantevenhold [c:50926760]
> （译文：在这里用「偷」这个词并不准确。<br>你不会去下载一辆车。）

> "Ha redux of &quot;copyright infringement isn&#x27;t stealing&quot;! Curious to see it juxtaposed to &quot;AI training is stealing&quot; that dominates now." — IshKebab [c:50927020]
> （译文：哈，「版权侵权不等于偷」的老论断又来一遍！有意思的是它如今被摆在「AI 训练就是偷」这句占统治地位的话旁边。）

meningesman 提供的历史论据最长，也最具体：

> "This critique seems to me one borne of dogma and not well thought out. There is an obvious difference between uploading a copy of a digital work, often at your own expense, for others to download freely, and selling copies of that work.<br>Prior to international copyright, it was extremely common for printing houses to pick up copies of popular books in the UK, that hadn’t been copyrighted in the US or other territories. They’d strip all the attributions, file their own copyright, and, fairly unambiguously, steal the authors opportunity to profit from their work in that territory (because not only did they have the copyright, but most would not pay twice for the same book). They even stole their ability to receive recognition.<br>In contrast, a freely provided pirate copy does not obscure authorship, nor does it rob the creator of their ability to earn from their work. A person who pirates may not have been willing to pay, but a person paying for a decent bootleg has demonstrated they’d pay for the original if sold for a similar price, and are far less likely to buy again.<br>I consider LLMs to be akin to this, but with the extra effect of massively increasing the effort required to find decent works. I also hold a personal principle that if it takes you less time to create than it takes me to read, you should be paying me, and that art without significant human input is a sort of moral fraud that shouldn’t be tolerated." — meningesman [c:50927695]
> （译文：我觉得这种批评是教条主义的产物，没有经过认真推敲。上传一份数字作品的副本（往往还是自掏腰包）、让别人免费下载，和贩卖作品的副本之间，有一个显而易见的区别。<br>在国际版权制度之前，印刷厂从英国拿到在美国或其他地区尚未受版权保护的名书、再版，是极其常见的做法。他们抹掉署名，把版权登记到自己名下，而且相当明确地偷走了作者在那个地区从自己作品获利的机会（因为他们不但握着版权，而且多数人不会为同一本书付两次钱）。他们甚至偷走了作者获得署名认可的机会。<br>相比之下，一份免费提供的盗版拷贝不会遮蔽作者身份，也不会剥夺创作者从作品中获利的能力。一个盗版的人也许本来就不愿意付钱，但一个为还不错的盗版货付过钱的人，已经证明了：如果正版以相近的价格卖，他也会买，而且多半不会再买第二次。<br>我认为 LLM 与此类似，只是额外大幅增加了找到好作品的成本。我还持有一条个人原则：如果创造花的时间比阅读花的时间还短，你就该付我钱；而没有大量人类投入的艺术，是一种不该被容忍的道德欺诈。）

有评论者指出，这场争论里其实站着两拨人，只是被看成了一拨：

> "I believe you may be seeing two different groups stating independent beliefs that you&#x27;re interpreting as one mass. I am of the type to agree that you can&#x27;t steal infinitely reproducible digital assets and I love the idea open models which make it accessible for individuals to infinitely reproduce them. I dislike the structure of licensing rather than ownership that plagues both digital media and corporate language models. That doesn&#x27;t mean the people who do support DRM or think AI is theft have contradictory beliefs." — OnTheDesk [c:50927524]
> （译文：我觉得你看到的是两拨各自持有独立立场的人，却被当成了一整个群体。我属于那种认同「可无限复制的数字资产偷不走」并且很欣赏开放模型让个人也能无限复制它们的人。我讨厌的是授权（licensing）而非所有权这种结构，它同时折磨着数字媒体和企业语言模型。但这并不意味着那些支持 DRM、或者认为 AI 是偷窃的人彼此的信念是矛盾的。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 事实层 | AnnikaL | 更像托管商在政府压力下把他们挡在门外 |
| 事实层 | immibis2 | 数据服务器被查封，和网站本来就不在同一处 |
| 事实层 | SilentM68 | 页面上没有查封通知页，说不清是哪家执法机构 |
| 可恢复性 | maxloh | 离线备份加上给合作方的种子，恢复目录并不难 |
| 可恢复性 | Retr0id | 技术上能恢复，和想不想恢复，是两件事 |
| 架构反思 | skeledrew | 早该把数据分散开，而不是集中在少数几台机器上 |
| 生存形态 | nostrademons | 它本身就是那台超级做种机 |
| 生存形态 | zenoprax | 连 Internet Archive 都可能随时消失，只有 P2P 撑得住 |
| 存档行动 | pocksuppet | 把硬盘从冷存储搬回来，把手上的 torrent 都做种 |
| 信任 | Telemakhos | 消息本身为什么不用那把公钥签名 |
| 信任 | geremia26 | 看到签名之前，这条消息更可能是冒牌货发的 |
| 信任 | mmooss | 公告不专业，责任为零，也不打算反击 |
| 旧账 | jddj | Spotify 那次的反噬比图书重得多，否则他们还开着 |
| 旧账 | autoexec | RIAA 像个卡特尔，政府与律所之间有一扇旋转门 |
| 旧账 | larrik | 音乐产业在媒体里最小，却定下了全部规则 |
| 旧账 | hmokiguess | 与此同时 Suno 好像照样通行无阻 |
| 集中度 | input_sh | 图书出版是五家，不是三家 |
| 集中度 | ilamont | 独立出版生态已经起来了：每年超过 100 万个美国 ISBN |
| 集中度 | xp84 | 子公司名义上再独立，也仍在母公司手里 |
| AI 依赖 | negura | AA 是 LLM 行业的关键资源，AI 公司有动机抬高门槛 |
| AI 依赖 | tgv | 他们已经拿到副本了，现在别人拿不到了 |
| AI 依赖 | sedictious | AI 公司在抽梯子 |
| 伦理 | icantevenhold | 用「偷」这个词不对，你不会去下载一辆车 |
| 伦理 | IshKebab | 「盗版不等于偷」正好撞上「AI 训练才是偷」 |
| 伦理 | meningesman | 印刷厂盗印的历史，与免费分发的差别 |
| 伦理 | OnTheDesk | 你把两群人的独立立场看成了同一群 |

## 总体情绪

这条讨论的情绪底色是惋惜，但惋惜的对象很具体：不是「盗版可惜」，而是「某个地方以后读不到了」。有人在读到这个标题的瞬间说心跳都停了一下，因为自己还在读大学（[c:50924688]）；有人把公告称作专业，并向写下它的人道谢。技术侧的判断几乎一致——文件没死，索引和种子还散在各处，撑得住的是一个把自己摊开成种子的站点，而不是任何一台服务器。

真正悬着的是两件事：这条消息到底是不是那把公钥的主人发的，以及它承诺的「探索长期保存方案」会不会兑现。围绕这两件事，怀疑分成了两个方向——一个是「连公告都没签名，那这份公告本身就是问题」，另一个是「既然数据已经喂饱了模型，现在关门正合适」。两种怀疑都没有证据，但后者有前情：那 30 家公司、那把高速访问权限、以及 DeepSeek 对早期版本训练数据的承认。

争议则留在最老的地方：能被无限复制的数字资产到底能不能叫「偷」。一方主张这个词用错了，另一方指出同一个词如今正被用来形容 AI 训练——而 HN 讨论最容易做的事，就是把这两拨人混成一句话。

最后回到那句公告本身：图书馆不会因为服务器被查封就消失，只要种子还在做种；但这一次被切断的是入口，不是文件。而入口这种东西，从来不是靠技术守住的。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The end of Anna's Archive（主帖，2008 分 / 433 条评论） | <https://news.ycombinator.com/item?id=50924202> |
| 2 | 原文公告：The end of Anna's Archive — Anna's Archive | <https://annas-archive.gl/> |
| 3 | 公告给出的源码打包（裸 IP，HTTP） | <http://179.43.143.162/annas-archive-repo-2026-12-16.zip> |
| 4 | 域名沿革链存档：annas-archive.li 的 FAQ（Wayback，2026-02-23） | <https://web.archive.org/web/20260223205010/https://annas-archive.li/faq> |
| 5 | Anna's Archive 谈 AI 与版权的博客（Wayback，2025-12-30） | <https://web.archive.org/web/20251230060709/https://annas-archive.li/blog/ai-copyright.html> |
| 6 | torrent 总清单 torrents.json 的存档副本（Wayback，2026-12-10） | <https://web.archive.org/web/20261210013814/https://annas-archive.gl/dyn/torrents.json> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 2008 分 / 433 条评论，Algolia 同一时刻记为 2025 分 / 144 条顶层评论，归档快照 2026-12-16 23:50 UTC，入库 100 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

公告中的执法性质（"an enforcement action"）、服务器与数据服务器的具体处置方式、公钥与源码压缩包的存在性、域名沿革链、30 家公司的名单与国别构成、DeepSeek 对训练数据的承认、1990 年代与当前美国 ISBN 数量、五大出版社与三大唱片公司的划分、RIAA 与执法机构的关系等，均转述自原文与评论者，未向任何一方独立核实。文中出现的裸 IP 下载地址、torrent 清单与做种相关表述，均为原公告或评论者的原样陈述，本文仅作引述与转述，不提供任何操作指引。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中关于 AI 公司是否牵涉本次执法、关于「偷」与版权的判断，均为评论者推测或主张，未有证据支撑。⚑ 本篇涉及版权执法、AI 训练数据来源国别差异与产业游说结构，已按敏感内容路径处理并加注复核提示。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
