---
layout: post
title: >-
  苹果五个月没修的 iOS 沙箱逃逸被公开 — HN 讨论摘要
date: 2026-12-16
hn_id: 50906571
categories: [articles]
excerpt: >-
  研究者在 iOS 15.0 到 27.3 上做出沙箱逃逸，报告五个月没等到修复，于是把 PoC
  放上 GitHub。评论区追问的第一个问题不是漏洞有多狠，而是「攻击向量是什么」。
tagline: >-
  报告了五个月没人理，转手发到了 GitHub。
---

> 来源：HN 讨论主帖 [Researcher releases iOS zero-day after no response from Apple](https://news.ycombinator.com/item?id=50906571)（1,969 分 / 797 条评论），原文是研究者 lostfnm 在 GitHub 上公开的 [hotd0g](https://github.com/lostfnm/hotd0g) 仓库，README 即完整技术说明。本篇为单帖模式。
>
> 归档快照：主帖 2026-12-16 05:40 UTC 入库 100 条评论（主帖原始评论数 797 条，同刻列表页计数为 1,020 条）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

hotd0g 是一个 iOS 沙箱逃逸，覆盖 iOS 15.0 到 27.3（RC）。按 README 的说法，它能读写 `/private/var/mobile/Containers`、`/private/var/mobile/Media`、`/private/var/mobile/Library` 以及这些路径下 mobile 身份拥有的全部内容，例外是 Keychain、TCC 数据库和实时 Health 数据。截至作者发文时，它仍是一个未被修补的 0day。

技术起点是 `siriactionsd`——负责运行和同步「快捷指令」应用内 shortcuts 的系统服务。它以 mobile 身份运行，拥有一堆沙箱例外，还对外暴露 XPC 接口。关键方法 `-[VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:]` 接收调用方传入的 bookmark data，解析之后把一个 `FPSandboxingURLWrapper` 交回去。这个方法没有做其他同类方法都做的检查：邻居 `resolveFilePath:workflowID:completion:` 会先问 `VCAccessSpecifier` 的 `allowFileBookmarksAccess`，决定调用方有没有资格解析文件 bookmark。作者对这处差异的评语是：「It looks like Apple just forgot to add the check LOL.」

要理解这条路径，得先看 bookmark 的结构。NSURL bookmark data 是一张记录表，关键字段是 FileProvider 标识符 `fp:/<blob>/<provider>/<domain>/<item>`。其中 `<blob>` 是 Apple 的完整性校验，一个 per-app 的 HMAC-SHA256，覆盖 provider、domain、item 三段；`<provider>` 决定哪个 FileProvider 拥有这个文件；`<domain>` 用来挑 provider 下的域；`<item>` 则是要解析的目标文件。问题出在 `siriactionsd` 解析 blob 的那条路径上：它从来不校验这个 HMAC，所以可以保留一段真实 blob，把 provider 和 item 换成任意内容，解析照样成功。

升级影响的两步也写得很具体。第一步是最明显的目标 iCloud 容器，但作者要的是能读其他 App 真实数据而不只是 iCloud 数据，于是引入了 PhotosFileProvider 自身的路径遍历漏洞——它能跨出自己那棵树，抵达 `/private/var/mobile/Containers` 和 `/private/var/mobile/Media`。把 provider 换成 PhotosFileProvider、把 item 设成 `../../../../Data/Application`，就能读写其他 App 的容器。同一套伪造在 LocalStorage 上也成立：item 写成 `fid=<inode>`，用 `fsgetpath` 把 inode 换回真实路径，就能访问 `/private/var/mobile/Library`。作者说自己没能找到进一步扩大影响的办法，留了 Discord 账号和 PR 邀请。

README 最后一节写给苹果。他 2026 年 7 月 24 日提交报告，到发文整整五个月，报告状态没有移动，2026 年秋季的修复预计时间表「有一天消失了」。他称自己没有把这个利用分享给任何人，但至少还有两个人手里握着同一个漏洞。他不想要以 0day 的方式发布，说自己知道在修复前公开意味着什么，但苹果的行为逼他这么做；他补充，如果赏金制度仍然奖励「最早报告的研究者」，他不会被逼到公开。

## 讨论焦点

### 一、评论区第一个问题不是漏洞多狠，而是「攻击向量是什么」

帖子刚挂上去十分钟，第一个回复就在问攻击面。

> "Something that’s not immediately clear to me is what the attack vector is." — LPisGood [c:50906722]
> （译文：有一件我不太确定的事——攻击向量到底是什么。）

提问者想要的是可执行的路径，而不是一个笼统的「任何恶意 App 都能读你的手机」。有人按 README 的内容替他补上了这段推断。

> "This could be embedded in an app update, so when the payload is triggered the app can access data from other apps and the photo library.<br>As I understand it, that can happen in the background without triggering a permission prompt like iOS normally does.<br>I can’t speak for the viability of the PoC however, I’m just reading between the lines" — _fw [c:50906745]
> （译文：这东西可以藏进一次 App 更新里，payload 触发时该 App 就能访问其他 App 的数据和照片库。<br>按我的理解，这可以在后台发生，不会像 iOS 平常那样弹权限提示。<br>不过 PoC 到底能不能用我不能打包票，我只是在字里行间读。）

紧跟着有人把它降级成信息泄露，也有人直接反对这种降级。

> "A malicious app at least from what I can tell.<br>Looks more like information disclosure than a sandbox escape to me." — basilikum [c:50906815]
> （译文：至少在我看来是个恶意 App 干的事。<br>在我看来它更像信息泄露，而不是沙箱逃逸。）

> "Seems like the TLDR is any malicious app can read and write files to someone&#x27;s iPhone &quot;excluding Keychain, TCC and live Health.&quot; So messages, notes, etc. are vulnerable. Pretty bad bug." — derangedHorse [c:50906808]
> （译文：TL;DR 看起来就是任何恶意 App 都能读写别人 iPhone 上的文件，「除了 Keychain、TCC 和实时 Health 数据」。所以短信、备忘录之类的东西都受影响。这是个相当严重的 bug。）

这段技术追问的落点是：README 讲清楚了沙箱边界怎么被绕过，但没讲清楚利用代码怎么装进用户手机。而这恰恰是下一个话题。

### 二、PoC 上线没几天，就已经被装进了真实产品

讨论里最硬的几条信息不是推测，而是可查证的落地。

> "An app can use this to access data from other apps without the user&#x27;s knowledge.<br>I actually use an app right now that uses this that acts as a cache cleaner. The app uses this exploit to clean out the cached data from all the other apps on the phone to save&#x2F;recover me some space." — SirMaster [c:50906800]
> （译文：一个 App 可以用这个去访问别的 App 的数据，用户毫不知情。<br>我现在就在用一个用到了这个的 App，它是个缓存清理工具。它用这个利用把手机上其他所有 App 的缓存数据清掉，好给我腾点空间。）

这位读者还给出了前因后果。

> "The cache cleaner app added hotdo0g support after hotd0g was disclosed. Previously the cache cleaner only worked up to iOS 27.3 beta 1 because the previous exploit was closed in 27.3 beta 2.<br>App:<br><a href="https:&#x2F;&#x2F;github.com&#x2F;kolbicz&#x2F;WQFiles" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;kolbicz&#x2F;WQFiles</a><br>Previous exploit:<br><a href="https:&#x2F;&#x2F;github.com&#x2F;forcequitOS&#x2F;worse_query" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;forcequitOS&#x2F;worse_query</a><br>hotd0g was published to github 4 days ago, and hotd0g integration was added to WQFiles (cache cleaner app) 3 days ago." — SirMaster [c:50909074]
> （译文：这个缓存清理 App 是在 hotd0g 公开之后才加上 hotd0g 支持的。此前它只能用到 iOS 27.3 beta 1，因为上一个利用在 27.3 beta 2 被堵上了。<br>App：https://github.com/kolbicz/WQFiles<br>上一个利用：https://github.com/forcequitOS/worse_query<br>hotd0g 是 4 天前传到 GitHub 的，WQFiles 加上 hotd0g 集成是 3 天前的事。）

作者本人在帖子里确认了这个前提。

> "Author here, I saw public Twitter posts from other people showing off very detailed POCs of the bug" — lostfnm [c:50908015]
> （译文：作者本人，我看到有人在公开的 Twitter 帖子里炫耀这个漏洞非常详细的 PoC。）

那么「这是不是恶意利用」就不再是一个干净的分类问题。

> "That is really funny to me and reminds me that exploits are morally neutral system bypasses and the danger is the users. I _could_ exfiltrate all data...or maybe I just use it to implement my product and save your storage!" — eventualcomp [c:50912834]
> （译文：这对我来说特别有意思，也提醒我：漏洞利用在道德上是中性的系统绕过，危险的是用户。我完全可以把所有数据外传……但也可能我只是拿它来实现我的产品，顺便帮你省点存储空间！）

> "How confident are you that FaceBook hasn&#x27;t been using it for years to read private data from other apps?" — jodrellblank [c:50909154]
> （译文：你有多确信 Facebook 没有用这个读了别人 App 的私密数据很多年？）

这两条合起来才是这则新闻真正难办的地方：一个已经被公开的利用，会同时被正当产品和恶意产品捡走。

### 三、苹果确实回复了，然后什么都没发生

作者说苹果五个月没有回应，评论区马上有人纠正——回复是有的，只是没用。

> "Apple did respond to the researcher. He mentions &quot;the Fall 2026 fix estimate&quot;, which is something that only shows up after the report has been acknowledged and confirmed by Apple." — aleksejs [c:50907113]
> （译文：苹果确实回应了研究者。他提到「2026 年秋季的修复预计」，这种东西只有在报告被苹果确认受理之后才会出现。）

也就是说这单子没被丢掉，卡在了流程的后半段。

> "I&#x27;m just some guy so I have no idea, but basing it on their performance fixing non-security bugs I suspect it&#x27;s pretty much the same process across the board: Bug reports go in, no one reads or acts on it, much time goes by, the end. Nothing happens.<br>I&#x27;ve heard that Apple assembles a team for a specific project and once it ships, the team or its members are reassigned, leaving no one in charge of maintaining what was just built." — xp84 [c:50907507]
> （译文：我就是个普通人，不懂内幕，但按他们修普通 bug 的表现猜，各条线流程大概都差不多：bug 报告提交进去，没人读也没人处理，时间过去，到此为止，什么都没发生。<br>我听说苹果会为某个具体项目组建团队，发布之后团队或成员就被调走，留下没人负责维护刚做出来的东西。）

也有人给出了更细的观察——回复和修复是两件事。

> "In my experience, security issue reports (it’s a different system than Feedback Assistant) do get replies. But that doesn’t mean they get fixed." — latexr [c:50907583]
> （译文：以我的经验，安全问题报告（那是另一套系统，不是 Feedback Assistant）确实会收到回复。但那不代表它们会被修。）

资源不是问题，流程才是。

> "You would think in the age of AI solving reports would be 10 times faster, not 10 times slower... but at least the stonks are up!" — GrayHerring [c:50906811]
> （译文：你会以为在 AI 时代，处理报告该快上十倍，而不是慢上十倍……不过股价倒是涨了。）

> "Their net income is ~US$100 billion against &gt;$400 billion revenue, there is zero justification for not hiring tons of security engineers even at top dollar rates" — BetterThanSober [c:50908080]
> （译文：他们净利约 1,000 亿美元、营收超过 4,000 亿美元，在「即便按最高时薪大量雇安全工程师」这件事上，找不到任何不这么做的理由。）

### 四、公开一个 0day，是止损还是点火

这是帖子里撕得最凶的一块。双方都承认对方说得有道理，然后各自不收手。

支持公开的一方，理由是信息早就对不对称了。

> "If it&#x27;s circulating publicly as they say, not releasing it is more like concealing it from victims than keeping from potential attackers." — calpaterson [c:50907006]
> （译文：如果真像他说的那样这东西已经在流通，那不公开它更像是向受害者隐瞒，而不是替潜在攻击者挡着。）

> "In that case, I don&#x27;t see anything wrong with what you&#x27;ve done. This 0-day was already <i>publicly</i> available, so at this point all you really did was light a fire under Apple to get it fixed" — hn_throwaway_99 [c:50909606]
> （译文：那样的话，我看你做的事没什么不对。这个 0day 早就<i>公开</i>可得了，所以到这一步你做的不过是点了把火，逼苹果去修。）

反对的一方，理由是这只会扩大攻击面。

> "It puts people’s safety at risk and while I think it’s great that security researchers can pursue bounties they are adding to the attack surface against average users which doesn’t leave it entirely white hat." — j45 [c:50907781]
> （译文：这让人们的处境更危险。我知道安全研究者追赏金是好事，但他们同时也在加大针对普通用户的攻击面，这就不完全算是白帽了。）

> "there is no &quot;white hat&quot; it all depends on the incentive structure" — BetterThanSober [c:50907916]
> （译文：根本不存在「白帽」这种东西，全看激励结构。）

最见血的一刀落在研究者的动机上。

> "IMHO the researcher&#x27;s actions are correct, but his reasoning for doing so (not losing credit) is losing the plot.<br>I get it, credit is important, but the socioeconomic impact is the greater good." — rmellow [c:50907048]
> （译文：在我看来研究者的做法是对的，但他这么做的理由（不想失去credit）是把重点搞丢了。<br>我理解，credit 确实重要，但社会层面的影响才是更大的好处。）

而研究者的动机被读成一场囚徒困境。

> "It’s a prisoner’s dilemma, I think. If they don’t release it, someone else will, <i>and</i> take the credit that could’ve been theirs." — msdz [c:50906999]
> （译文：我觉得这是个囚徒困境。如果他不公开，别人会公开，<i>而且</i>会把本该属于他的那份credit拿走。）

还有一条把「漏洞何时成为漏洞」重新定义了一遍。

> "A vulnerability doesn&#x27;t become a vulnerability when it is published. It is one from the moment the code is distributed and used." — prmoustache [c:50908492]
> （译文：漏洞不是被公布的那一刻才成为漏洞的。从代码被分发和使用的那一刻起，它就是了。）

这一条如果成立，前面那些「公开等于制造风险」的前提就得重写。

### 五、App Store 审核挡不住它，沙箱才是那道墙

漏洞要落地就得进 App Store，而评论区对审核的信任度很低。

> "What do you think the review process is? The human reviewers are often just former retail store employees and in any case have a quota that allows them mere minutes on each submission. The primary purpose of App Store review is to enforce Apple&#x27;s <i>business</i> rules. The reviewers are not technically sophisticated.<br>The only hope is an automated malware scanner, which is not much of a hope.<br>The main iOS protection is the app sandbox. If the sandbox is broken, then users are in trouble." — lapcat [c:50906925]
> （译文：你以为审核流程是什么？人工审核员往往只是前零售店员工，而且无论如何都有配额，每个提交只能看几分钟。App Store 审核的首要目的是执行苹果的<i>商业</i>规则。审核员在技术上并不老练。<br>唯一的指望是自动恶意软件扫描器，而这指望也没多大。<br>iOS 真正的防线是 App 沙箱。沙箱一旦破了，用户就麻烦了。）

这段话里最有价值的是最后两句。而它的推论是：审核从来不是 iOS 安全的主要来源。

> "By now it seems pretty clear that App Review is only there to make sure you aren&#x27;t circumventing their revshare racket by doing in-app-purchase in an unapproved way.<br>I used to believe that it was also there to prevent low-quality scam apps and malware, but that went out the window many years ago." — xp84 [c:50907107]
> （译文：到现在已经很清楚了，App Review 存在的意义只是确保你不会用未经批准的内购绕过他们的抽成机制。<br>我以前也以为它还负责挡低质量诈骗 App 和恶意软件，但这个念头很多年前就没了。）

有人补上具体机制：伪装上架，远程开关切换行为。

> "App review regularly lets through completely malicious apps. They disguise them as something benign, and a remote flag triggers them to switch to a different behavior post-launch. Review is not thorough or even consistent." — StilesCrisis [c:50906984]
> （译文：审核经常放完全恶意的 App 过去。它们把自己伪装成无害的东西，靠一个远程开关在上线后切换成另一种行为。审核既不细致，也不一致。）

而更完整的版本把「苹果审得很严」这件事本身拆开了。

> "Predicting whether some binary could do something malicious is a devilishly hard problem; it&#x27;s mainly about comparing it to known examples of malware. Apple pretends it vets software so carefully because it is useful to its narrative of why, for literal national security reasons, it&#x27;s to everyone&#x27;s benefit to have Apple as a single benevolent dictator gatekeeping software. But really, their platforms have been predictably secure mainly because in-the-wild sandbox exploits have been rare, especially in the last few years.<br>And I&#x27;m happy about that fact as a user, actually. It&#x27;s like the difference between having locks on every room of your house vs. one with 5 randos out front cosplaying as bouncers, hassling everyone who comes through and making a big show of IDing them. The fake bouncers don&#x27;t deter the worst bad actors anyway, but it&#x27;s the locks on every room that prevent a naughty guest from causing any real trouble. If the locks turn out to be weak, the bouncers aren&#x27;t enough to keep you safe." — xp84 [c:50907328]
> （译文：预测某个二进制会不会干坏事是个该死地难的问题；主要手段就是拿已知恶意样本做比对。苹果假装自己审软件审得极仔细，因为这对他的叙事有用——出于字面意义上的国家安全理由，让苹果做唯一那个仁慈的门卫，对所有人都有好处。但实际上，他们的平台之所以一直可预测地安全，主要是因为野外的沙箱利用很稀少，尤其是最近几年。<br>而且作为一个用户，我其实挺高兴有这回事。这就像「你家每个房间都有锁」和「门口有 5 个冒充保安的随机人在查证件、冲每个进来的人嚷嚷、还要摆出查得很认真的架势」之间的区别。假保安反正也挡不住最恶劣的那些人，真正让淘气客人惹不出大麻烦的是每个房间上的锁。要是锁坏了，保安是不够用的。）

这段比喻顺带给出了一个不太舒服的推论：过去几年 iOS 的安全记录，有一部分来自「沙箱利用在野外很罕见」，而不是来自审核有多严。

### 六、收购一个 App，等于拿到一串签名密钥

沙箱一破，剩下的就是怎么把利用塞进用户手机。评论区意识到还有一条更便宜的路径：买。

> "Many apps change ownership quietly, and I could see malicious actors buying up cheap IP with active user bases for deploying packages like these." — ramijames [c:50906769]
> （译文：很多 App 会悄悄易主，我能想象恶意行为者买下带有活跃用户群的廉价 IP，用来投放这类东西。）

> "If you&#x27;re buying an app for this purpose, you just condition the deal on turning over the developer account itself, and all applicable signing secrets etc.<br>Lots of developers make a practice of one account and one legal entity per app, in case they want to sell an app." — xp84 [c:50907132]
> （译文：如果你就是为了这个目的买 App，那交易条件就是交出开发者账号本身，以及所有相关的签名密钥等等。<br>很多开发者的习惯就是每个 App 一个账号、一个法律实体，就是为了将来能卖 App。）

难点在于苹果根本不知道公司易主这件事。

> "Why would Apple even be aware that majority control of MyApp, Inc was transferred from SuperTrustworthyDude to SomeAsshole?" — ykltrjwretj [c:50906891]
> （译文：Apple 怎么会知道 MyApp, Inc 的控股权已经从 SuperTrustworthyDude 转手给 SomeAsshole 了？）

有人给出了纯工程上的对策：拿上市主体名称做自动审计。

> "Your listing must have your legal entity name. I would expect if Apple does an automated audit and it doesn&#x27;t match then they would remove the listing." — intrasight [c:50913953]
> （译文：你的上架信息里必须有法律实体名称。我想如果 Apple 做个自动审计，发现对不上就下架，那就成了。）

反对者则指出这条审计路线有多容易误伤。

> "I suppose, but if they were to try to poke their noses into every IP address change, it would hit false positives very often." — xp84 [c:50911922]
> （译文：我想也是，但如果他们真要去查每一次 IP 地址变化，误报会非常多。）

### 七、给漏洞报告流程提方案

抱怨完流程之后，评论区确实在给方案，最有代表性的是押金制。

> "Maybe bug bounty programs need security deposits. When you submit a bug for review, you also submit, say, 100$. You get the 100$ back after the review is finished whether the bug is accepted or not, but if you want to submit 100 bugs at once, you need to let the reviewer hold 10000$ of your money." — GrantMoyer [c:50907106]
> （译文：也许赏金计划需要安全押金。你提交一个 bug 待审的时候，同时交上比如说 100 美元。审完之后不论是否采纳，这 100 美元都退给你；但如果你想一次提交 100 个 bug，就得让审核方替你保管 1 万美元。）

这条立刻被指出副作用。

> "Tough to do, a lot of the best researchers in my experience are in India, and a deposit amount that would be fair and reasonable in the US would not be so there." — xp84 [c:50907436]
> （译文：这不太好操作。以我的经验，很多最好的研究者在印度，而在美国算起来公平合理的押金数额，在那边就不是了。）

另一条方向是用 AI 先做分流，把模板化的垃圾报告挡在人工之前。

> "It&#x27;s not too hard to sick an agent on a list of reports. There are also some low-effort anti-spam protections they could use to gate submission so they don&#x27;t waste tokens on bot reports." — derangedHorse [c:50906860]
> （译文：让一个 agent 去处理一串报告并不难。他们还可以加一些低成本的反垃圾措施给提交设闸，免得把 token 浪费在机器人报告上。）

模板报告的规模则是另一面。

> "&quot;Hello, I wish to report the issue that your (static) website doesn&#x27;t return the appropriate headers and may be served INSIDE A FRAME. This is vulnerable to clickjacking. Please forward me your security bounty.&quot;<br>I&#x27;ve read so many reports like that, which I&#x27;m sure come from templates. And they don&#x27;t get much better." — stevekemp [c:50910272]
> （译文：「你好，我要报告一个问题：你们的（静态）网站没有返回正确的响应头，可能被放在 FRAME 里渲染。这存在点击劫持漏洞。请把我的安全赏金转给我。」<br>我读过太多这样的报告，肯定是模板来的。而且它们也不会变好。）

至于规则本身，社区里有人给出了一个现成的参照物。

> "Better to just have a policy of announcing vulnerabilities after X days, like Project Zero." — limagnolia [c:50908726]
> （译文：不如干脆定个政策，超过 X 天就公开漏洞，像 Project Zero 那样。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 追问攻击面 | LPisGood | 攻击向量到底是什么，帖子没说 |
| 补上攻击面 | _fw | 可以藏进 App 更新，后台执行，不弹权限 |
| 性质之争 | basilikum | 这更像信息泄露，不是沙箱逃逸 |
| 影响范围 | derangedHorse | 短信、备忘录都受影响，只是碰不到 Keychain 和 TCC |
| 已在落地 | SirMaster | 缓存清理 App 已经在用这个，hotd0g 公开后 3 天就完成了集成 |
| 作者确认 | lostfnm | 早有人在 Twitter 上晒过非常详细的 PoC |
| 中立论 | eventualcomp | 利用是道德中性的系统绕过，危险的是用户 |
| 苹果有回复 | aleksejs | 「秋季修复预计」只在报告被确认受理后才出现 |
| 流程空转 | xp84 | 报告进去没人读，时间过去，什么都没发生 |
| 资源不是瓶颈 | BetterThanSober | 净利约 1,000 亿美元，没理由不雇足够多的安全工程师 |
| 支持公开 | calpaterson | 已经流通了，不公开等于向受害者隐瞒 |
| 支持公开 | hn_throwaway_99 | 这东西本来就公开可得，你只是点了把火 |
| 反对公开 | j45 | 这加大攻击面，不完全算白帽 |
| 动机质疑 | rmellow | 做法对，但「不想失去credit」的理由把重点搞丢了 |
| 囚徒困境 | msdz | 不公开，别人会公开并拿走 credit |
| 漏洞定义 | prmoustache | 漏洞不是公布那一刻才存在的，是代码被分发时就开始算 |
| 审核无用 | lapcat | iOS 真正的防线是沙箱，沙箱破了就麻烦 |
| 锁与保安 | xp84 | 房间里的锁防住淘气客人，门口的假保安防不住坏人 |
| 审核早已变质 | xp84 | App Review 现在只管抽成绕过不管恶意软件 |
| 收购路径 | ramijames | 恶意方可以买下有活跃用户的廉价 IP 来投放 |
| 买账号更省事 | xp84 | 交易条件写成交出开发者账号和全部签名密钥 |
| 押金方案 | GrantMoyer | 提交 bug 押 100 美元，一次提交 100 个就押 1 万 |
| 押金副作用 | xp84 | 最好的研究者多在印度，这个数额在那边不公平 |
| 政策参照 | limagnolia | 定个「X 天后公开」的规则，像 Project Zero |

## 总体情绪

技术判断上评论区分歧不大：这确实是一个能用的沙箱逃逸，走的是苹果自己设计的那条沙箱扩展发放路径，绕开的也是苹果自己加的完整性校验，连作者本人都说是「苹果忘了加检查」。真正分裂的是对「公开一个 0day」这件事的道德评价，而这道裂缝又和另一道裂缝叠在一起：一派认为漏洞是流程的产物，苹果五个月不动，公开只是逼它动；另一派认为信息早已在扩散，作者看到的公开 PoC 证明了这一点，公开反而拉平了信息差。两派最终落到同一个结论上——iOS 的安全从来不靠 App Store 审核，审核只是执行苹果的商业规则，真正挡住恶意代码的是沙箱本身。

这也是 hotd0g 事件里最不舒服的一层：漏洞公开四天就已经有产品集成了它，清理缓存的 App 和窃取数据的 App 在技术上是同一个东西，差别只在收费还是免费。研究者拿到了他要的注意力，苹果欠下的五个月却没法补回来，而下一个被忽略的报告可能已经在另一个人的硬盘上躺着了。

锁坏掉的当天，门口那五个假保安还在忙着查身份证。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Researcher releases iOS zero-day after no response from Apple（主帖，1,969 分 / 797 条评论，HN 首页） | <https://news.ycombinator.com/item?id=50906571> |
| 2 | 原文：hotd0g — iOS 沙箱逃逸 PoC 与技术说明（README） | <https://github.com/lostfnm/hotd0g> |
| 3 | 前一个利用：worse_query（据读者称已在 iOS 27.3 beta 2 被堵上） | <https://github.com/forcequitOS/worse_query> |
| 4 | 已集成 hotd0g 的缓存清理 App：WQFiles | <https://github.com/kolbicz/WQFiles> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 1,969 分 / 797 条评论，归档快照 2026-12-16 05:40 UTC，同刻列表页计数 1,020 条，入库 100 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中漏洞的技术细节、影响范围（iOS 15.0 至 27.3 RC）、时间线（2026-07-24 报告）与修复预期出自 hotd0g 仓库 README，均为研究者自述，未经独立复现，本摘要不对漏洞的可用性作任何判断。WQFiles 等第三方 App 对该利用的集成情况出自 HN 评论者描述，同样未经独立核实；文中所有引文均为归档评论原文，未作改写。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「iOS 的安全从来不靠 App Store 审核」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
