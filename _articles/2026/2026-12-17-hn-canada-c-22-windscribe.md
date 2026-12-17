---
layout: post
title: >-
  加拿大 C-22 当天通过、Windscribe 当天搬家：1811 分讨论里的技术之争与撤退名单
date: 2026-12-17
hn_id: 50927980
categories: [articles]
excerpt: >-
  一条 Tell HN 拿下 1811 分、699 条评论。读过法案全文的人说它根本没要求装后门，
  搬出 CALEA 与 Salt Typhoon 的人反驳说被法律打开的口子就是攻击面。而标题里的
  「公司在撤离」目前兑现了一家：Windscribe。
tagline: >-
  法案没写「装后门」，但也没写「不许装」。
---

> 来源：HN 讨论主帖 [Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980)（发稿时 1811 分 / 699 条评论，页面抓到 696 条评论记录、106 条顶层评论；归档快照 2026-12-17 12:33 UTC 入库 128 条评论）。主帖是 Tell HN 自述（发帖人 slopinthebag），无外部正文，引用的两份原始材料为 [加拿大公民自由协会（CCLA）告警页](https://ccla.org/take-action/civil-liberties-alerts/bill-c-22-lawful-access-threatens-your-privacy-and-security/) 与 [Windscribe 官方声明](https://windscribe.com/blog/windscribe-is-leaving-canada/)（正文抓取成功，含 115 million users、671 requests、December 16th, 2026 等具体数字）。抓取时 HN 页面已不再显示评论分数（comment score 元素为空），归档与 Algolia 的评论分数字段亦均为 0，因此引文不按分数排序，改按页面呈现顺序与讨论价值选取。引文按归档/Algolia 评论原文截取，`<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按原文保留。

> ⚑ **地缘与产业背景**：本文涉及加拿大《C-22 合法访问法案》的监控授权条款、跨境数据合规（GDPR 充分性）以及多国同步立法趋势。文中法案条款、通过时间、请愿人数、公司表态与法律文本均转述自原帖、Windscribe 官方声明与评论者，未向任何一方独立核实；关于「谁在推动这类立法」「是否在统一部署」一节的判断属评论者的推测，不代表本站立场。⚠ Review recommended.

## 原文概要

2026 年 12 月 16 日，加拿大的 Bill C-22（Lawful Access Act，合法访问法）成为法律。按加拿大公民自由协会的告警，这项法案允许政府在没有司法授权的情况下，命令任何数字服务——消息应用、智能家居设备、笔记本、手机——在产品里内置监控工具；企业还可能被强制记录每个人的位置、联系过谁、用了哪些应用，并保存最长 6 个月；这些义务可以在秘密状态下下达。同一天，加拿大政府建议国民手头留现金和物资，以防 AI 驱动的网络攻击打瘫关键企业与基础设施。法案在议会中遭到所有反对党的反对。

真正动起来的是一家公司。Windscribe 在加拿大待了接近 11 年——2016 年看中的是这里对无日志 VPN 最友好的法律环境——如今服务着 1.15 亿用户。它在官方博客里给出的账本很具体：从 2018 年初至今收到过 671 次执法数据请求，每次的回答都是同一句「We don't store this data. We have nothing to hand over to you.」。CEO Yegor Sak 曾在参议院作证，律师们同步准备撤离。摆在他面前的是两条路：留下来，按新法削弱自己的隐私保护；或者离开。Windscribe 选了后者——把总部迁出加拿大，目的地暂时没说，只保证新家「没有要求 VPN 服务商为所有用户留存日志的法律」。博客末尾还附了一份让人生寒的清单：今年 6 月通过的 C-8（切断部分人上网）与 C-9（将某些言论入罪），以及尚未通过的年龄验证法案 C-34 与 S-209。

这条 Tell HN 发在 12 月 16 日 23:44 UTC，发帖人 slopinthebag（也就是第四节那段最长的评论的作者），截至发稿 1811 分、699 条评论、106 条顶层评论。耐人寻味的是排在最前的顶层评论来自 Windscribe 的 CEO 本人——他把这事定性为一次「没人喊疼」的失败，而不是一次胜利。真正的分歧不在道德，而在三处事实：法案到底写没写「装后门」（评论里读出了完全相反的两份条文）、标题里的「companies are leaving」到底有几家真走（目前只有一家），以及为什么一份拿到 44,000 人签名的请愿书，最后连一场像样的舆论风暴都没激起。

## 讨论焦点

### 一、沉默的三个月，和 44,000 人的请愿

Windscribe CEO Yegor 的置顶评论先把时间线拉回 3 月：

> "Yegor from Windscribe here.<br>The saddest part about this whole thing, is that C-22 was tabled in March of this year, and made its rounds through the House and Senate in virtual silence from the media, and the public. People only woke up today, when its all too late.<br>Biggest take away: Follow what your government is doing, and raise alarms early. We tried, but its hard to make people care until the problem is right in front of them. Canadian media also makes amplifying anti-government stances nearly impossible." — yegor [c:50929681]
> （译文：我是 Windscribe 的 Yegor。这件事里最让人难受的地方是，C-22 今年 3 月就被提交立法，此后一路走完众议院和参议院，而媒体和公众全程噤声。人们直到今天才醒过来，而那时已经太晚了。<br>最大的教训：盯紧你的政府在做什么，并且尽早拉响警报。我们试过了，但在问题摆到眼前之前，很难让人们在意。加拿大的媒体也让反政府立场几乎无法被放大。）

立刻有人反驳这个「没人关心」的框架：

> "I don&#x27;t think that&#x27;s a fair assessment. 44k people signed a petition back in may trying to stop this." — preinheimer [c:50930007]
> （译文：我觉得这个说法不公平。5 月有 44,000 人签了请愿书，试图阻止这项法案。）

于是评论区开始做同一道除法：4,100 万人口，44,000 人，大约 0.1%。

> "For perspective, Canada has a population of 41 million which makes 44k approximately 0.1% of the population as a whole." — InvertedRhodium [c:50930128]
> （译文：作为参照，加拿大人口 4,100 万，44,000 人大约占总人口的 0.1%。）

同一个数字被两边抢着解释。先是「其实不算少」：

> "Am I crazy or does 0.1% sound actually pretty high for a fairly technical issue like this?<br>Discount non-voters (children etc.) and all those who are basically entirely disinterested in politics (a majority, I think), then discount by the amount of people that the petition was able to reach (surely a small percentage of our remaining population) and 0.1% doesn&#x27;t sound so bad?" — monk_grilla [c:50930880]
> （译文：是我疯了，还是 0.1% 听起来其实对一个挺技术性的议题来说算挺高了？<br>先扣掉不投票的人（小孩之类）和那些对政治基本完全不关心的人（我想这是大多数），再按请愿书能触达的人数比例折算（那显然只是剩下人口里很小的一部分），0.1% 听起来就没那么糟了吧？）

然后是「核心隐私议题就是晦涩」：

> "You&#x27;re crazy. It&#x27;s not some obscure &quot;technical issue&quot; of interest only to nerds. It&#x27;s a core privacy issue." — coldtea [c:50933880]
> （译文：你疯了。这不是只有书呆子才关心的晦涩「技术议题」，这是核心隐私问题。）

> "Core privacy issues are obscure.<br>Billions of people use Meta and Google products. Privacy is not priority for most.<br>It should be, but it&#x27;s not." — cisc [c:50934268]
> （译文：核心隐私议题就是晦涩。几十亿人在用 Meta 和 Google 的产品。对大多数人来说，隐私不是优先事项。<br>它本该是，但它不是。）

还有一条更冷的判断，直接把「公众是否在乎」当成已解决的前提：

> "44k is less than the Canadian population (in surveys) of the &#x2F;r&#x2F;canada subreddit alone.<br>This message has been beaten like a drum there for months. Sadly Canadians have spoken again and again about this and genuinely don&#x27;t care." — cik [c:50933236]
> （译文：44,000 人还不到 r/canada subreddit 人口（按调查算）的一半。<br>这个说法在那边已经被敲了几个月的鼓。遗憾的是，加拿大人在这件事上一遍又一遍地表过态，而且是真的不在乎。）

> "I feel like nobody really cares about the bill. There has been very little media coverage, very little grassroots opposition.<br>People asking how could the liberals pass this, well it is pretty easy one nobody raises a fuss." — bawolff [c:50930687]
> （译文：我觉得没人真的在乎这项法案。媒体报道极少，基层反对也极少。<br>有人问自由党怎么能把它推过去，答案很简单——因为没有人闹事。）

顺着这个情绪，几条来自非加拿大视角的追问把「所有反对党都反对」这句话拆开了。多数人读到的意思是「除了执政党，所有党派都反对」，这在多数国家的议会程序里意味着法案过不去：

> "&gt; The bill was opposed by all opposing parties in Canada’s legislature.<br>I admit to being very uninformed about the Canadian political system, but can someone explain how a bill can pass without the support of the legislature?" — swiftcoder [c:50931889]
> （译文：> 这项法案在加拿大议会中遭到所有反对党的反对。<br>我承认自己对加拿大的政治制度非常不了解，但能不能有人解释一下：一个法案怎么能在没有议会支持的情况下通过？）

本地人给出的答案是：这里有多数党政府，而左翼的 NDP 也投了反对票：

> "There&#x27;s a big difference between left-leaning and supporting everything the Liberal party does. It&#x27;s pretty hard to frame this bill as remotely &quot;left&quot; in any fashion, and the left-leaning NDP opposed it." — tempestn [c:50932287]
> （译文：「偏左」和「支持自由党做的一切」之间有很大差别。很难把这项法案说成跟「左」有任何关系，而偏左的 NDP 投了反对票。）

### 二、法案到底写了什么：「不要求装后门」是误读吗

帖子的标题用了「privacy-destroying」，但最先跳出来反驳的，恰恰是自称读过法案全文的人。

> "I&#x27;ve read the overview of the bill and as far as I can tell, it&#x27;s about the issuing of warrants, nothing to do with blanket spying by the government.<br>If you want the straight dope on this, read the bill for yourself instead of relying on someone else to interpret it for you. In this case, the CCLA and windscribe are doing you a disservice." — pythonRon [c:50932875]
> （译文：我读过这份法案的概要，就我看，它讲的是签发令状，不是政府对全民的无差别监控。<br>想知道实情，就自己去读法案原文，别只靠别人替你解读。就这个案子而言，CCLA 和 Windscribe 这样的解读是在害你。）

> "There are no requirements to install backdoors anywhere in c-22. Be opposed to something but at least read the act first." — hluska [c:50929420]
> （译文：C-22 里没有任何地方要求安装后门。你可以反对某样东西，但至少先把法案原文读了。）

反驳几乎立刻出现，而且引的是条文本身：

> "Sure pal, no requirement to install backdoors. Just the requirement that at any time, you may be compelled by a secret ministerial order (which it&#x27;s a crime to disclose) to aid in &quot;the development, implementation, assessment, testing and maintenance of operational and technical capabilities [...] related to extracting and organizing information.&quot;" — foltik [c:50929795]
> （译文：好啊，没有要求装后门。只是要求你随时可能因为一份秘密的部长令（泄露它是犯罪）而被迫协助「与提取和整理信息有关的能力开发、实施、评估、测试与维护」而已。）

真正被追问的还有出口有多大。法案里有一处允许企业拒绝配合，条件是配合会造成「系统性漏洞」：

> "The pushback that company would have available is pretty damn high though<br>&quot;Systemic vulnerability<br>(5) A core provider is not required to comply [...] if compliance with that provision would [...] introduce a systemic vulnerability related to that service or of preventing the provider from rectifying such a vulnerability.&quot;<br>What&#x27;s a systemic vulnerability then?<br>&quot;systemic vulnerability means a vulnerability in the electronic protections of an electronic service that creates a credible risk, based on recognized international technical standards, that secure information could be accessed by a person who does not have any right or authority to do so&quot;" — gremlinunderway [c:50930673]
> （译文：公司能拿出来的抗辩空间其实相当大……<br>「系统性漏洞<br>（5）核心提供者无义务遵守……如果遵守该项规定会……引入与服务相关的系统性漏洞，或阻碍提供者修复此类漏洞。」<br>那么，什么叫系统性漏洞？<br>「系统性漏洞是指电子服务电子防护上的漏洞，基于公认国际技术标准，它造成了可信信息可能被无权或无权柄之人访问的风险。」）

这段讨论没有结论，只留下一个追问：

> "Sure, but who decides that?" — tempestn [c:50932308]
> （译文：好吧，但谁来决定？）

还有一个来自加密工程视角的补充，指向端到端加密本身是否被触及：

> "Indeed. Obviously we&#x27;ll see what happens in practise, but the wording of the relevant parts seem to not touch basic e2ee" — singpolyma3 [c:50930146]
> （译文：确实。显然我们还得看实际执行，但相关条款的措辞似乎并没有触及基本的端到端加密。）

### 三、后门就是攻击面：CALEA、Salt Typhoon 与同一天的两条消息

「要不要装后门」之外，评论区还有一条更硬的技术线：被法律要求开的口子，恰恰是攻击者最先找到的口子。

> "Salt Typhoon got into AT&amp;T and Verizon through the CALEA wiretap systems the law made them build, so mandated access is an attack surface." — cobychapple [c:50929598]
> （译文：Salt Typhoon 正是通过法律要求运营商搭建的 CALEA 窃听系统入侵了 AT&T 和 Verizon——被强制打开的接入点本身就是攻击面。）

> "Boy folks I dunno, is it a good idea to demand companies build in back doors at the exact moment where new tooling is giving hackers more power to exploit backdoors than ever before ?  ? ? ? ? ?" — Tiktaalik [c:50929982]
> （译文：各位，我真不知道——在新的工具让黑客利用后门的能力空前增强的这个时刻，要求公司去造后门，真是个好主意吗？）

这条线的说服力，来自时间点的巧合：一边是同一天生效的监控法案，一边是同一天发布的应急现金建议。

> "Canada also recently advised their citizens to keep some emergency cash [0] and prepare for digital disruption [1]. So did some countries in Europe [2]. Interesting timing. Not suspicious at all." — Fervicus [c:50930803]
> （译文：加拿大最近还建议国民留些应急现金，并为数字层面的中断做好准备。欧洲一些国家也一样。有意思的时间点。一点都不可疑。）

（原评论附有三处来源链接，分别是 CP24 的现金建议、加拿大网络安全中心的「数字中断准备」指南，以及 Politico Europe 关于 AI 攻击的报道。）

结论被说得很直白：

> "Any data that is retained will eventually be leaked by future attackers so Canadians should regard everything they choose to share online as public going forward.<br>It is not a matter of if but when." — JasonFPath10 [c:50929799]
> （译文：任何被留存的数据最终都会被未来的攻击者泄露，所以加拿大人应该从现在起，把自己选择在网上分享的一切都当作公开信息。这不是会不会的问题，而是什么时候的问题。）

### 四、谁真的走了：目前兑现的只有一家

标题里写的是「companies are leaving」，评论区第一反应是数数。

> "What companies(plural) are leaving?<br>As far as I’ve read it’s only a singular one, Windscribe." — lovich [c:50929725]
> （译文：到底有几家（复数）公司要走？据我所知只有一家——Windscribe。）

被点名的受影响公司名单倒是越来越长：

> "Tunnelbear, easyDNS, Hushmail, 1Password and Tailscale<br>Shopify, WealthSimple, Cohere, and Hootsuite are Canadian companies effected by this bill" — tremarley [c:50930497]
> （译文：Tunnelbear、easyDNS、Hushmail、1Password 和 Tailscale；Shopify、WealthSimple、Cohere 和 Hootsuite——这些是受该法案影响的加拿大公司。）

> "Tailscale<br>1Password<br>Cohere<br>Shopify<br>And any US company with a subsidary based in Canada (Apple, Google, Dropbox, pretty much all).<br>Time to look for alternatives." — TutleCpt [c:50929088]
> （译文：Tailscale / 1Password / Cohere / Shopify，以及任何在加拿大设有子公司的美国公司（Apple、Google、Dropbox，基本就是全部）。是时候找替代品了。）

至于谁真的要走，最完整的一份判断来自发帖人自己——他把 Apple、Meta 的表态、最高法院、AI 攻击面，以及「Signal、Mulvad 会走，Apple 只能改平台」全塞进了同一段：

> "It’s not just vpn providers, companies like Apple and Meta have suggested that this bill compromises their ability to operate in Canada. While the bill will go to the Supreme Court of Canada as a violation of its constitution, it will have major effects on both the services Canadians receive and their exposure to AI-driven cyberattacks, as not only is sensitive data such as location will be ordered to be stored, but backdoors will be built into these services which can be exposed by cyberattacks. This bill also comes on the same day bill c-39 is passed, which faced opposition from all other parties in Canada and bypasses environmental protection laws for hand-picked projects and combats the right to strike. Signal, Mulvad, and others will leave. Apple will need to compromise their platform to stay. This is a disaster." — slopinthebag [c:50928026]
> （译文：受影响的不只是 VPN 厂商，Apple 和 Meta 这样的公司已经表示，这项法案会影响它们在加拿大的运营能力。虽然这项法案会以违宪为由被送到加拿大最高法院，但它对加拿大人能拿到的服务、以及他们面对 AI 驱动网络攻击的暴露面都会有重大影响——因为不仅位置这类敏感数据会被要求留存，这些服务里还会被塞进能被网络攻击打开的后门。这项法案通过的那天，Bill C-39 也同时通过，C-39 同样遭到加拿大其他所有政党的反对，它为指定项目绕过了环境保护法，并压制罢工权。Signal、Mulvad 等公司会走。Apple 为了留下来只能让自己的平台让步。这是一场灾难。）

值得注意的是，同一天通过的还有 Bill C-39：它为指定项目绕过环境保护法、压制罢工权，同样被所有其他政党反对。一天内落锤两部这样的法案，是这场讨论里另一个被反复提起的细节。

而对 Signal 用户来说，问题更具体：

> "I’m really not sure what I will do if Signal actually pulls their app from Canada. There is not really an alternative.<br>What a mess. I contacted my MP and sent letters. got no response." — kimos [c:50928831]
> （译文：如果 Signal 真的把应用从加拿大撤下，我真不知道自己该怎么办。也没有别的替代品。<br>真是一团糟。我联系了我的国会议员，也写了信。没有回音。）

还有一条把这件事接到创业上的：

> "As if Canadian entrepreneurs needed more reason to incorporate abroad or leave." — fidotron [c:50929007]
> （译文：仿佛加拿大的创业者还不够需要一个理由去海外注册或者离开。）

### 五、澳大利亚前例：说过要走的最后都留下了

在讨论「会不会真的有人走」时，评论区反复搬出 2018 年的澳洲。那里通过过几乎同源的《协助与访问法》（Assistance and Access Act 2018），当时也有一批公司扬言退出。

> "We did this in Aus and every company that threatened to leave, stayed." — protocolture [c:50929039]
> （译文：我们在澳洲干过这事，每个扬言要走的公司最后都留下了。）

> "Very unfortunately, and I&#x27;m ashamed to say it, but Australia already has the equivalent, and has had it since 2018." — BLKNSLVR [c:50929881]
> （译文：非常遗憾，而且说出来我也觉得难堪——澳洲早就有了等效立法，而且从 2018 年就有了。）

值得注意的是澳洲评论者留下的那套账：被强制的劳动、被系统性抹掉的程序性保护。

> "I havent read the candadian version of this, but if its like the Australian version, then theres honestly slavery concerns. Being able to compel peoples labor, usually with only very open-ended protections if any, should be concerning to everyone. In Aus the labor can be compelled verbally with no oversight. Its still not clear whether briefing counsel is permitted, or if that counts as disclosing the request." — protocolture [c:50930699]
> （译文：我没读加拿大的版本，但如果它跟澳洲版本类似，那说实话就有奴役问题。强制他人劳动，通常只有极其宽泛的保护（如果有的话），应该让所有人都感到担忧。在澳洲，这种劳动可以被口头强制、没有任何监督。连律师能否被告知都还不清楚，更别说这算不算披露请求本身。）

一位澳洲居民描述了自己那轮的经历——以及那之后接近十年的集体失忆：

> "I must be honest and say that the way this was handled really challenged my view of representative democracy -- it was incredibly dejecting to have my many calls to representatives (whose staff called me misinformed), the protests by anyone with expertise in the topic, and all of the counter-arguments submitted during the open comments period wrote very long counter arguments all amount to nothing. Particularly shocking was how brazenly the relevant spook departments (ASD and ASIO) lied about what the legislation authorised and what people&#x27;s counter-arguments to the legislation were.<br>Nearly a decade later, a shocking number of Australians today have no idea we these laws on the books." — cyphar [c:50934053]
> （译文：我得诚实说，这套流程处理这件事的方式，严重动摇了我对代议制民主的看法——我给代表们打的那么多电话（他们的幕僚说我是外行）、有专业背景的人的抗议、以及公开征求意见期内提交的那些又长又专业的反驳意见，最后全都不了了之了。最让人震惊的是，相关情报部门（ASD 与 ASIO）在法案授权了什么、以及公众对法案的反驳意见是什么这两件事上，撒谎撒得多么明目张胆。<br>将近十年之后，今天仍有数量惊人的澳大利亚人根本不知道我们法律里有这些条款。）

而澳洲与加拿大之间唯一的区别，被总结成一句：

> "Well at least the opposition stood up against it. In Australia, the two major parties wave through increasingly draconian legislation." — ern [c:50929566]
> （译文：至少反对党站出来反对了。在澳洲，两大党对越来越严酷的立法都是挥手放行。）

### 六、法院拦得住吗：宪章第 8 条与 notwithstanding 条款

多数人把希望放在最高法院，加拿大《权利与自由宪章》第 8 条也确实写着「不受不合理搜查或扣押」。

> "Section 8 of the Charter of Rights and Freedoms states, &quot;Everyone has the right to be secure against unreasonable search or seizure.&quot;<br>The worst parts of the bill will likely see Charter challenges." — nerdralph [c:50929103]
> （译文：《权利与自由宪章》第 8 条规定：「任何人有权免受不合理的搜查或扣押。」这项法案中最糟糕的部分很可能面临宪章挑战。）

但这个方案立刻被泼了冷水——加拿大的宪章里还留着一个「 notwithstanding 条款」：

> "&gt; While the bill will go to the Supreme Court of Canada as a violation of its constitution<br><i>smacks that Nonwithstanding Clause and calls it a day</i><br>God, I love the giant America-sized loophole in their fucking charter." — kotaKat [c:50933867]
> （译文：> 虽然这项法案会以违宪为由被送到加拿大最高法院<br><i>啪地一下盖上「 notwithstanding 条款」就完事了</i><br>天哪，我爱死他们宪章里那个美利坚般大小的窟窿了。）

对具体条款的乐观程度也参差不齐：

> "The cell tower metadata thing I don’t think survives the Supreme Court." — bethekidyouwant [c:50929140]
> （译文：基站元数据那一条，我认为过不了最高法院这一关。）

更根本的反驳是：就算加上司法授权也改变不了什么。

> "It would not be that much better if judicial authorization was required. This lack is just icing on the cake of oppression." — einpoklum [c:50934387]
> （译文：就算要求司法授权也不会好到哪儿去。缺了它，只不过是在压迫这块蛋糕上再抹一层糖霜。）

而「换个国家注册就能躲开」这条退路，同样被指出了漏洞：

> "You can&#x27;t enforce laws against foreign actors with no presence in your country. There&#x27;s just no way to actually do it, whatever you might declare to be the case." — singpolyma3 [c:50930129]
> （译文：你无法把法律强加给那些在自己国家没有任何存在的主体。不管你宣称什么，实际上都做不到。）

### 七、隐私换治安：最后被盯上的还是普通公民

这是全场最诚实、也最难处理的一组分歧：反对者不能假装「安全」不值钱。

> "I mean, that&#x27;s an inarguable point. It massively helps fight crime. And a significant proportion of the population accepts the trade offs." — markdown [c:50933627]
> （译文：我的意思是，这是个无可争辩的点。它能极大程度地帮助打击犯罪。而且相当一部分人口接受这种取舍。）

而这条让步，恰恰是对手最有力的起点：

> "Criminals can switch over to non compliant apps to keep their privacy (especially in the age of AI). In the end it’s mostly regular citizens that end up spied on." — wohoef [c:50934192]
> （译文：罪犯可以转去不合规的应用来保住隐私（尤其在 AI 时代）。最后被盯上的还是普通公民。）

> "This is the single most dangerous sentiment I’ve ever read in terms of privacy.<br>This alone tries to justify surveillance against all citizens, because you never know which ones might be a criminal. Better treat them all as criminals." — drfloyd51 [c:50934478]
> （译文：就隐私而言，这是我读过的最危险的一种说法。<br>仅这一句就足以把对所有公民的监控合理化——因为你永远不知道谁可能是罪犯。那不如把所有人都当罪犯。）

也有反过来的一派，认为风险被夸大了：

> "They already track that information. This sort of reaction would have been appropriate when companies began selling data to unknown third parties or storing data insecurely. Granting the feds access to this data upon an order doesn&#x27;t realistically represent compounded risk to average people, even if it&#x27;s seen as overreach." — lanfeust6 [c:50930468]
> （译文：这些数据他们本来就在收集。这种反应放在公司开始把数据卖给不知名的第三方、或者不安全地存储数据的时候才合适。在命令下把这份数据交给联邦政府，对普通人来说并没有现实意义上的风险叠加，哪怕它看起来是越界。）

而最诚实的态度，是承认自己被劈成两半：

> "Any reasonable person should be split on questions of privacy vs public safety.<br>The people who come down firmly in one camp or another are not worth arguing with." — jappgar [c:50934687]
> （译文：任何理性的人在隐私与公共安全之间都该是撕裂的。那些旗帜鲜明倒向某一边的人，不值得与之争论。）

东欧视角则给出了一种更冷的解释——推动力不来自国家，而来自恐惧：

> "People are scared. Here in Eastern Europe I also see a lot of it. And it is pushed by ordinary people – &quot;What privacy, if it can save lives?!&quot;" — obscurette [c:50931243]
> （译文：人们害怕。在东欧我也看到很多这种情况。而且推动力来自普通人——「什么隐私，如果它能救命？！」）

### 八、还能去哪：GDPR 充分性与数据主权

最后一组人关心的是出口。名单很清楚：

> "Similar legislation already exists in:<br>UK: The Investigatory Powers Act 2016 (IPA)<br>AUS: The Assistance and Access Act 2018<br>US: already has CALEA of 1994 --- yes that far back it goes. And there is constant attempts at expanding it like EARN IT Act and so on.<br>EU: Chat Control<br>Germany: TKUV<br>So where are these Canadian companies going?" — asdfsa32 [c:50929914]
> （译文：类似立法已经存在于：<br>英国《调查权力法》2016<br>澳洲《协助与访问法》2018<br>美国——1994 年的 CALEA，是的，早到那个年代了，而且一直在试图扩张，比如 EARN IT Act 之类<br>欧盟 Chat Control<br>德国 TKUV<br>所以这些加拿大公司到底要去哪儿？）

于是问题变成了「还剩几个国家」：

> "Is there a map of which countries are still safe from these kinds of intrusive laws? As an Australian, it seems like the number of countries that I can trust software from is dwindling." — monk_grilla [c:50931013]
> （译文：有张地图标出哪些国家还没被这类侵入性立法波及吗？作为一个澳大利亚人，能让我放心用软件的国家似乎越来越少了。）

> "If the USA follows this path my research puts better privacy and lack of dystopian laws in Iceland, Switzerland and Panama.  Downside is more latency for me.  The USA has been slipping down the list and Canada&#x27;s C-22 is pushing it down the list as well.  The UK has been slipping down the list for a while.<br>Curious what is driving this almost coordinated behavior in a few countries." — Bender [c:50928163]
> （译文：如果美国也走这条路，我的研究认为在隐私和反乌托邦法律上更好的选择是冰岛、瑞士和巴拿马。代价对我来说是延迟更高。美国在这份榜单上一直在下滑，加拿大的 C-22 又把它往下推。英国下滑也有段时间了。<br>好奇是什么在驱动这几个国家几乎协调一致的行为。）

贸易与合规侧的连带反应也有人提了：加拿大与欧盟越走越近，GDPR 充分性这一关就未必过得去。

> "Just as the EU seeks closer ties with Canada, Bill C-22 puts GDPR adequacy status at high risk. Fortunately, the EU seems eager to lower its own privacy standards to match before there are court rulings." — riedel [c:50929059]
> （译文：就在欧盟寻求与加拿大加强关系之际，Bill C-22 让 GDPR 充分性认定高度悬危。所幸欧盟似乎急于在法院裁决之前就降低自己的隐私标准来对上。）

> "And this is why the EU should not make Canada an &quot;associate member&quot;. But then the EU would probably enjoy being able to mandate spyware (see Chat Control)." — elric [c:50932126]
> （译文：这就是为什么欧盟不该让加拿大成为「准成员」。不过那样欧盟大概反而乐意能强制安装间谍软件了（参见 Chat Control）。）

而对开发者来说，反应是另一回事：法律能改条款，改不了工具。

> "Open source is the future and if they ban that, then we’ll use intricate skill files and pass those around so LLMs can make you your own apps." — theturtletalks [c:50933229]
> （译文：开源是未来；如果他们连这个也禁，那我们就用精细的 skill 文件互相传，让 LLM 现场给你造自己的应用。）

最后是一种疲惫的接受：

> "Unfortunately this is the way the world is going, there is no stopping it. If your country had done more to rally against this bill it would have only resurfaced later under another guise. The only way to avoid this is to move further away from technology." — alt227 [c:50933242]
> （译文：不幸的是世界就是这么走的，拦不住。如果你的国家早一点组织起来反对这项法案，它只会换个马甲再出现。要躲开，唯一办法是离技术更远一点。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 立法过程 | yegor | 3 月就进了立法程序，全程无声，今天醒来已经太晚 |
| 公众反应 | preinheimer | 5 月有 44,000 人签了请愿书 |
| 公众反应 | InvertedRhodium | 4,100 万人口，44k 约等于 0.1% |
| 公众反应 | coldtea | 不是书呆子的技术问题，是核心隐私问题 |
| 公众反应 | cisc | 核心隐私议题就是晦涩，多数人不在乎 |
| 公众反应 | cik | r/canada subreddit 人口都超过这个数 |
| 公众反应 | bawolff | 媒体少、基层反对少，没人闹事就好通过 |
| 议会程序 | swiftcoder | 没有议会支持，法案怎么通过的？ |
| 议会程序 | tempestn | 偏左的 NDP 也反对，这法案跟「左」无关 |
| 法案文本 | pythonRon | 讲的是令状，不是全民监控，自己去读原文 |
| 法案文本 | hluska | C-22 里没有任何地方要求装后门 |
| 法案文本 | foltik | 只是秘密部长令 + 泄露即犯罪 |
| 法案文本 | gremlinunderway | 「系统性漏洞」这个出口大得可以 |
| 法案文本 | singpolyma3 | 相关措辞似乎没碰到基本 E2EE |
| 安全 | cobychapple | Salt Typhoon 走的就是 CALEA 那条路 |
| 安全 | Tiktaalik | 在黑客利用能力暴涨时要求造后门？ |
| 安全 | JasonFPath10 | 被留存的数据早晚会被泄露 |
| 公司 | lovich | 实际兑现的只有一家：Windscribe |
| 公司 | tremarley | 受影响的加拿大公司名单 |
| 公司 | slopinthebag | Apple、Meta 说会影响运营；Signal、Mulvad 会走 |
| 公司 | kimos | 如果 Signal 撤应用，我不知道自己该怎么办 |
| 公司 | fidotron | 加拿大创业者又多一个理由去海外注册 |
| 前例 | protocolture | 澳洲那次，说要走的公司全都留下了 |
| 前例 | BLKNSLVR | 澳洲 2018 年就有等效立法 |
| 前例 | cyphar | 代议制民主被这套流程磨掉，十年后没人记得 |
| 前例 | ern | 至少反对党站出来了 |
| 司法 | nerdralph | 宪章第 8 条，最糟的部分会被挑战 |
| 司法 | kotaKat | notwithstanding 条款一盖，谁也不用去最高法院 |
| 司法 | bethekidyouwant | 基站元数据那条过不了最高法院 |
| 司法 | einpoklum | 有司法授权也救不了 |
| 司法 | singpolyma3 | 外国主体无法被强制执行 |
| 取舍 | markdown | 它确实极大帮助打击犯罪，一部分人接受取舍 |
| 取舍 | wohoef | 罪犯会换不合规应用，被盯上的是普通公民 |
| 取舍 | drfloyd51 | 「把所有公民当罪犯」是最危险的说法 |
| 取舍 | lanfeust6 | 这些数据他们本来就在收集 |
| 取舍 | obscurette | 推动力来自普通人的恐惧 |
| 出路 | monk_grilla | 能放心用软件的国家在减少 |
| 出路 | Bender | 冰岛、瑞士、巴拿马 |
| 出路 | riedel | GDPR 充分性悬危 |
| 出路 | theturtletalks | 开源与 skill 文件是下一步 |
| 出路 | alt227 | 唯一的办法是离技术更远一点 |

## 总体情绪

这场讨论的情绪底色不是恐惧，是疲惫。反复出现的是同一种困惑：一份在 4,100 万人口国家里只有 0.1% 的人反对、媒体三个月不报道的法案，为什么能在一天之内变成 1,811 分的热帖。Windscribe 的 CEO 说不该怪公众没醒；反驳是：4.4 万个人在 5 月就醒了，只是没人听。

技术分歧反而是最健康的部分。读过法案的人说它没要求装后门，读条文的人说它用秘密部长令实现了同样的事——两边都在逼对方拿出原文。而「被法律打开的口子就是攻击面」这条线把讨论拽回 2024 年的 Salt Typhoon：CALEA 那道门当年被法律要求开，最后先被攻击者找到。

真正没有答案的是「谁会走」。标题说 companies are leaving，实际搬家的只有一家，而且它连目的地都不公布。澳洲的前例就摆在眼前：上一轮扬言要走的公司一家都没走。于是问题从「C-22 会不会把加拿大变成警察国家」，缩成一句更冷的话——Windscribe 真的走了，而加拿大人得到的是一份用漏洞条款保护起来的法律，和一份要等法院才见分晓的宪章挑战。

最后回到那家搬走的公司：它没有公布新地址，也没说何时搬完；而留在原地的人，正在讨论用 LLM 造新的开源分发渠道。立法能改条款，改不了工具的速度——工具已经跑到了法案前面。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving（主帖，1811 分 / 699 条评论） | <https://news.ycombinator.com/item?id=50927980> |
| 2 | Windscribe Is Leaving Canada（Windscribe 官方声明，正文抓取成功） | <https://windscribe.com/blog/windscribe-is-leaving-canada/> |
| 3 | Bill C-22 Lawful Access threatens your privacy and security（CCLA 告警） | <https://ccla.org/take-action/civil-liberties-alerts/bill-c-22-lawful-access-threatens-your-privacy-and-security/> |
| 4 | 同一份材料的 HN 提交：Windscribe Is Leaving Canada（527 分 / 14 条评论） | <https://news.ycombinator.com/item?id=50926931> |
| 5 | Bill C-22 第三读读本（加拿大议会） | <https://www.parl.ca/DocumentViewer/en/45-1/bill/C-22/third-reading> |
| 6 | 44,000 加拿大人请愿阻止 C-22（JCCF） | <https://www.jccf.ca/42344-canadians-call-on-parliament-to-stop-bill-c-22-surveillance-legislation/> |
| 7 | 《权利与自由宪章》第 8 条（加拿大司法部） | <https://www.justice.gc.ca/eng/csj-sjc/rfc-dlc/ccrf-ccdl/check/art8.html> |
| 8 | Australia: Assistance and Access Act 2018（澳洲 2018 前例） | <https://www.legislation.gov.au/C2018A00148/latest/text> |
| 9 | Salt Typhoon 与 CALEA 窃听系统（TechCrunch） | <https://techcrunch.com/2024/11/14/us-confirms-china-backed-hackers-breached-telecom-providers-to-steal-wiretap-data> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 1811 分 / 699 条评论，页面抓到 696 条评论记录、106 条顶层评论，归档快照 2026-12-17 12:33 UTC，入库 128 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档/Algolia 评论原文逐条比对，截取段落均为原文中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按原文保留。抓取时 HN 页面已不再显示评论分数，归档与 Algolia 的评论分数字段亦均为 0，故引文选择依据为讨论位置与内容价值，而非评论分数。

文中法案条款与授权范围、通过日期、44,000 人请愿、4,100 万人口、各公司表态与法律文本，均转述自原帖、Windscribe 官方声明与评论者，未向任何一方独立核实；CCLA 告警页在本次抓取中返回 403，其内容以主帖转述为准。关于「谁在推动这类立法」「多国是否在统一部署」的判断均为评论者的推测。「澳大利亚 2018 年先例」「Salt Typhoon 经 CALEA 入侵」等表述亦为评论者给出的说法。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。⚑ 本篇涉及政府监控授权、跨境数据合规与多国立法趋势，已按敏感内容路径处理并加注复核提示。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
