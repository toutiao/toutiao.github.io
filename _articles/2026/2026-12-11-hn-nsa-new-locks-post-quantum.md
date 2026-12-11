---
layout: post
title: >-
  AI 撬开了加密的裂缝，NSA 的换锁清单成了靶子 — HN 讨论摘要
date: 2026-12-11
hn_id: 50826306
categories: [articles]
excerpt: >-
  AI 找出互联网加密的裂缝，NSA 发来一份换锁清单。1049 分、383 条评论吵的不是换不换，
  而是这份清单能不能信：挺它的人自称只是政策顾问，反对的人说自己在密码学家的 Slack 上，
  而清单上被跳过的那个算法，恰好是最保守的那一个。
tagline: >-
  NSA 递上唯一一份锁单，密码学家说他 Slack 上的同行只会翻白眼。
---

> ⚑ **地缘与政治背景**：本文涉及美国 NSA 的密码学建议、AI 破解公开密钥算法的公开争议、评论区关于中国开源模型与中国黑客的未经证实的说法，以及 Dual_EC_DRBG、Juniper 后门等情报机构旧账。引文按原帖立场呈现，不代表本项目立场。⚠ Review recommended.

> 来源：HN 讨论主帖 [The internet needs new locks. Don't let NSA pick them](https://news.ycombinator.com/item?id=50826306)（1049 分，383 条评论），指向安全政策研究者 Christopher Soghoian 的博客 [The Internet Needs New Locks. Don't Let NSA Pick Them](https://soghoian.net/blog/internet-needs-new-locks/)（2026-12-09）。本篇为 single post 模式。主帖 2026-12-09 18:16 UTC 发布，归档快照 2026-12-10 09:14 UTC（1049 分 / 383 条评论），入库 111 条评论；归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

主帖指向安全政策研究者 Christopher Soghoian 12 月 9 日发表的一篇长文，标题就是《互联网需要新锁，但别让 NSA 来挑》。文章从一件刚发生的事讲起：**2026 年 12 月 2 日，NSA 发布公告，建议立即转向后量子密码**——起因是 AI 公司向美国政府通报了现有密码体系中的弱点；12 月 5 日，OpenAI 与 Anthropic 联合确认自家研究人员在保护互联网的某些密码算法里发现了底层数学层面的弱点，而这些弱点一直就存在。至今没有任何美国政府机构点名哪些算法已被攻破，只是公布哪些还安全。《纽约时报》12 月 9 日的报道补了一块：Anthropic 的研究人员认为，发动这样的攻击需要数亿美元到数十亿美元的成本。

NSA 这份清单的实际内容，密码学家普遍读成一句信号：**批准列表里只保留了 384 位及以上的椭圆曲线**，这通常被理解为 256 位曲线已经破了或比想象中弱得多。Mozilla 表态称，至少有一种被广泛部署的公钥系统的破译能力有了实质性进展，点名最常见的 256 位曲线更弱；Google 则宣布 Chrome 将在 **2027 年 3 月 15 日** 起不再信任使用该曲线的网站加密证书。2015 年就有人怀疑 NSA 有更快的方法解出 256 位椭圆曲线的密钥，只是当时没有实锤；老牌椭圆曲线密码学家 Alfred Menezes 现在推测，这些迹象符合一种攻击——它会让保护着今天大部分网页流量与通讯的椭圆曲线，比设计预期**好解上数万亿倍**。

文章随后主张了一件反常识的事：**别按 NSA 的清单换锁，去选独立密码学家最信任的选项**。理由有三层。其一，NSA 的建议从来是「用这个」，不是「别用那个」，把「哪些广泛使用的算法不在清单上」留成读者的作业；2015 年 8 月它突然反转口径、告诉没切换的公司别再花大钱，同时提高了最小密钥长度、淘汰了 256 位曲线，密码学家 Neal Koblitz 与 Alfred Menezes 为此写了整篇论文《A Riddle Wrapped in an Enigma》去读字里行间。其二，NSA 有前科：Dual_EC_DRBG 是 NSA 设计、NIST 于 2006 年批准的标准随机数生成器，微软研究人员 2007 年就标记了可能的后门，2013 年《纽约时报》与 ProPublica 引用泄露的 NSA 备忘录指其蓄意削弱；NSA 还曾以 1000 万美元交易让 RSA 把 Dual_EC 设为其加密库的默认值。Juniper 2008 年在产品里加入 Dual_EC（据报道是五角大楼坚持），没有使用 NIST 标准里的那个值，而是换了自己的值，且从未解释来源；2012 年，据报道为中国政府效力的黑客攻入 Juniper 系统，把另一个值换进了它分发给客户的软件，从而解密了 VPN 流量——文章写道：美国政府费心装上了后门，中国换了锁。奥巴马任命的委员会曾建议政府绝不削弱商业标准，白宫从未公开采纳；2018 年国会调查时 NSA 说写过一份「经验教训」报告，后来又说找不到了。

其三，也是文章最实际的一层：NSA 已要求 Google、OpenAI、Anthropic 暂停 AI 驱动的密码学研究，各实验室称将保留方法与发现时间线；Anthropic 更进一步，禁止客户——**包括经过审查的安全专业人士**——用其模型开发新的或改进的破译方法。Soghoian 认为这挡不住外部研究者：密码学家不会因为 NSA 说服了几家美国公司就放下工具，他们会转向可自由下载的开源权重模型，其中很多来自中国，落后前沿几个月而非几年。而 AI 公司普遍用用户输入训练下一代模型，数学家已经提出过担忧——把全世界的密码学家推向那些平台，等于持续把最宝贵的专业知识送到中国 AI 公司手里；为保护国家安全而制定的政策，变成了自我伤害。文章最后用「溃缩区」做比喻：加密的安全余量必须加大，因为 AI 让突破从十年一次变成一年甚至一月一次，**现在就把最结实的算法用上，比以后一个一个被迫迁移便宜得多**。在具体推荐上，它点名 FrodoKEM（微软研究院主导，密钥约为 ML-KEM 的 14 倍、更慢，德国与法国的网安机构都推荐，德国 BSI 推动它成为 2026 年的国际标准）作为 ML-KEM 的保守替代；签名方面则指出 NSA 没有把基于哈希函数、假设最少的 SLH-DSA 列进清单，只允许了老牌哈希方案 LMS 与 XMSS——两者都是教科书级的陷阱：签名者绝不能重复内部计数器，而一次备份恢复、一台克隆的服务器或一次糟糕的崩溃就能造成重复。

## 讨论焦点

### 一、清单是谁写的：作者资格之战

讨论最先烧起来的不是算法，而是发帖人的身份。安全圈的老手一眼看出作者的类型：政策与倡导工作，而不是密码学本身。最直白的一条来自长期参与 HN 的 tptacek。

> "This article seems to be targeted at laypersons and doesn&#x27;t cover any ground we haven&#x27;t covered (and covered, and covered, and covered) here on HN already." — tptacek [c:50827117]
> （译文：这篇文章明显是写给外行看的，在 HN 上早就被讲过无数遍了——而且是反复被讲。）

顺着这条往下，质疑被拆成了两层：文章的政策主张与它的算法建议不是一回事。spindump8930 抓住了作者自己那句话里的漏洞。

> "The author of this post does not appear to be an independent cryptographer, and all of the content I&#x27;ve seen from academic voices suggests taking the recommendations seriously. Are there independents suggesting anything else?" — spindump8930 [c:50827310]
> （译文：这篇文章的作者看起来并不是独立密码学家，而我看到的学术界声音全都建议认真对待那些推荐。有独立密码学家提出别的主张吗？）

有人立刻接了一句嘲讽，暴露了这轮争论的粗糙处。

> "Yes, this guy you decided to discard." — vasco [c:50827477]
> （译文：有啊，就是你刚刚丢掉的这位。）

真正的反驳来自 cryptonector，他把两件事分开了：学者们建议认真对待的是「必须离开 256 位曲线」这个方向，而不是「迁移到某个具体算法」这个答案。

> "They suggest taking seriously the idea that we must move off of 256-bit curves.  They don&#x27;t necessarily take the suggestions of what to move _to_ as seriously." — cryptonector [c:50833781]
> （译文：他们认真对待的是「我们必须离开 256 位曲线」这件事；但对「换成什么」，他们可不见得那么当回事。）

而 tptacek 给出的不是反驳，是一次经验主义的插话：他不去论证文章对不对，而是描述自己社交圈里的反应。

> "Christopher Soghoian is security&#x2F;cryptography-adjacent. He&#x27;s not a cryptographer (neither am I). But I&#x27;d also like to know which cryptographers he&#x27;s talked to that have trust issues with MLKEM. I&#x27;m on Slacks with a bunch of them, and all of them roll their eyes at MLKEM-skepticism." — tptacek [c:50827530]
> （译文：Christopher Soghoian 是安全／密码学周边的人，他不是密码学家（我也不是）。但我倒想知道，他跟哪些对 MLKEM 有信任问题的密码学家聊过。我在一个有很多这类人的 Slack 上，他们听到 ML-KEM 怀疑论只会翻白眼。）

另一条评论把这场质疑本身当成了可观察现象：每当有文章对 NSA 的建议表示哪怕轻微的不信任，评论区就会自动转入人身攻击模式。

> "Every time an article like this is posted where anything resembling suggesting even mild distrust of the NSA wrt encryption suggestions, there are always comments attacking the author&#x27;s character, motivations, expertise, and otherwise spreading FUD." — loufe [c:50828027]
> （译文：每次有这类文章出现，只要对 NSA 在加密建议上的看法表现出哪怕轻微的不信任，评论区就总会出现攻击作者人品、动机、专业性的言论，顺便散播恐慌。）

而文章本身也在这场火力里挨了打。最早的一条评论就把「这篇文章是 LLM 写的」摆到了台面上。

> "This article was written by an LLM." — poly2it [c:50826969]
> （译文：这篇文章是 LLM 写的。）

tptacek 的补充更细致一点：确实有 LLM 改写，但主体不是。

> "It was pretty clearly edited by an LLM, but it&#x27;s not mostly LLM. (I wish people would stop letting LLMs molest their essays.)" — tptacek [c:50827090]
> （译文：很明显被 LLM 改过，但主体不是 LLM 写的。（真希望人们别再让 LLM 蹂躏别人的文章了。））

至于文体，评论区的判断相当一致——像某位写科技政策的畅销作家。

> "This article sounds like Cory Doctorow." — internet2000 [c:50827070]
> （译文：这文章听起来像 Cory Doctorow。）

### 二、ML-KEM 到底安不安全：格密码的老账与新账

争论的第二层是技术核心：AI 会不会让后量子算法也不安全。有人从「为什么是 ML-KEM」这个角度发问，问题里带着一种坦率的不懂。

> "Do any of your crypto slack-mates have a good (ideally published) answer to why ML-KEM would be inherently less vulnerable to AI cryptanalysis than RSA or ECDSA?" — aftbit [c:50829651]
> （译文：你那些密码学家的 Slack 伙伴里，有谁能给出一个好的（最好已发表的）答案，说明为什么 ML-KEM 天生就比 RSA 或 ECDSA 更不容易被 AI 密码分析攻破？）

他接着说自己的困惑：这东西被叫作「后 AI 密码」，仿佛换成 PQ 算法就能终结经典密码分析的风险——但这说法本身就没成立过。

> "I&#x27;m not even a proper security engineer let alone a former founder of Matasano, but I have not quite been able to wrap my head around why this is being branded as &quot;Post-AI&quot; crypto, as if the transition to PQ algorithms will end the risk of classical cryptanalytical breaks." — aftbit [c:50829651]
> （译文：我连像样的安全工程师都算不上，更别说当过 Matasano 创始人，但我始终想不明白，它凭什么被包装成「后 AI」密码——好像换成 PQ 算法就能终结经典密码分析带来的风险。）

反对怀疑的一方搬出历史。aseipp 的反驳是：格问题被研究得比椭圆曲线久得多，椭圆曲线反而是相对较晚的创新。

> "tl;dr lattice problems are fairly well understood in many ways and have been around for a really long time. Elliptic curves in particular are a fairly recent innovation, by comparison." — aseipp [c:50829732]
> （译文：太长不看版：格问题在很多方面都被理解得相当透彻，而且存在的时间长得多。相比之下，椭圆曲线尤其是相当近才有的创新。）

tptacek 补上了更长的技术史账目：格上的密钥交换从 1990 年代就有了，ECDH 与 NTRU 几乎同期出现，Regev 的 LWE 工作也做了二十多年——按同样的逻辑，TLS 刚标准化时 RSA 也是不安全的。

> "But if you subtract the AI wildcard out of the picture, the arguments you&#x27;re making here just don&#x27;t hold up." — tptacek [c:50832082]
> （译文：但如果把 AI 这个不确定因素从画面里拿走，你在这里提的这些论据就完全不成立了。）

怀疑者也没有闭嘴。iririririr 甩出的数字相当刺眼，而更要紧的是他指出真正的分歧点不在 ML-KEM 本身，而在「单独使用」。

> "but, taking only statistics... of 70ish proposals for post quantum, 60ish are already broken! thats a fact you can roll your eyes all you want." — iririririr [c:50828619]
> （译文：但只看统计数字……后量子提案七十来个，已经被破掉的六十来个！这是你翻多少白眼也改变不了的事实。）

> "the cryptographers against mlkem adoption are not against it, but against it alone. the non-hybrid version should not have been in thr recommended options. period. there&#x27;s no way to defend that." — iririririr [c:50828619]
> （译文：反对采用 ML-KEM 的密码学家，反对的不是它，而是「单独使用」它。非混合版本根本不该进推荐选项，没什么好辩护的。）

还有一类怀疑根本不指向算法，而是指向披露本身。vlyan 认为，在没人说明结果的情况下，「Claude 幻觉出五万页理论」和「一次真正的新攻击」在信息层面无法区分。

> "for all we know, whatever 50000-page theory Claude has managed to hallucinate is the same kind of attack that every modern algorithm has, e.g. reducing the time to bruteforce it from 135.7 infinities to 132.4 infinities." — vlyan [c:50827994]
> （译文：我们根本无从得知，Claude 幻觉出来的那套五万页理论，跟每个现代算法面对的那种攻击是不是同一类——比如把暴力破解所需时间从 135.7 个无限大缩短到 132.4 个无限大。）

同一场里，Matasano 创始人 matthewdgreen 提到自己一个多月前就做出过类似预测，但当时没人当真。

> "I think I made my prediction more than a month ago. Not a lot of people thought it was plausible." — matthewdgreen [c:50829498]
> （译文：我想我一个多月前就做出了这个预测。当时没多少人觉得它说得通。）

至于 NSA 过去那些旧账，评论区没有放过。iridium184 直接回答了「密码学家难道没对 Dual_EC 表态过吗」。

> "I am not aware of any voice in the cryptographic community who endorsed Dual_EC_DRBG. It was plainly obviously a poor choice, and even if you ignored the fact that it was backdoored, it was a poor PRNG" — iridium184 [c:50829029]
> （译文：据我所知，密码学界没有任何人公开支持过 Dual_EC_DRBG。它明摆着就是个糟糕的选择，就算你忽略它有后门这回事，它本身也是个糟糕的伪随机数生成器。）

hannob 补充了更精确的时间线：它的弱点在 Snowden 之前就有人指出，只是当时没人知道它真的被用进了大量企业设备里。

> "The weakness of Dual EC were known for a long time, cryptographers have pointed them out early on." — hannob [c:50829488]
> （译文：Dual EC 的弱点早就为人所知，密码学家很早就指出过。）

### 三、实现难度之争：到底谁更难写对

ML-KEM 与椭圆曲线的对照被推到了实现层，评论区出现了一条相当硬的技术分歧：ML-KEM 是不是复杂得多。poes_caves 的观察基于工程直觉——部件更多、要吃更多熵、更多地方会写错。

> "Look at any ECC implementation and then look at any MLKEM implementation.  MLKEM is far more complicated,  has a lot of moving parts,  requires way more input entropy,  and affords far more opportunities for simple mistakes to compromise the algorithm." — poes_caves [c:50829132]
> （译文：随便看一个 ECC 实现，再看一个 MLKEM 实现。MLKEM 复杂得多，部件多得多，需要多得多的输入熵，也留出了多得多的机会，让简单的手误把算法搞坏。）

tptacek 的反驳只有两句，但都很硬。

> "Huh? You can implement MLKEM entirely in scalars. Google [elliptic curve limb scheduling]. It&#x27;s not at all my impression that MLKEM is &quot;far more complicated&quot; to implement than ECC. ECC is a bitch to get right." — tptacek [c:50830008]
> （译文：Huh？MLKEM 完全可以用标量实现。Google 也有椭圆曲线的 limb scheduling。我的印象恰恰不是 MLKEM 比 ECC「复杂得多」——难写对的是 ECC。）

aseipp 沿着这条线把 ECC 的实现难度摊开：常数时间、SIMD 加速、坐标表示、点加点的多种公式，以及那些真实存在过的漏洞。

> "And it&#x27;s extremely materially relevant because it needs to be implemented correctly in a very specific way to remain constant time as you&#x27;ll be wanting SIMD acceleration, and it isn&#x27;t easy to get correct in the literal sense anyway because extremely subtle bugs can happen like carry propagation bugs (CVE-2021-3114)." — aseipp [c:50832361]
> （译文：这件事极其重要地相关，因为它必须以非常特定的方式正确实现，才能在你想要的 SIMD 加速下保持常数时间；而从字面意义上说，要写对也根本不容易，因为会出现极其微妙的 bug，比如进位传播 bug（CVE-2021-3114）。）

讨论里的火气一度盖过了技术本身：有人被要求「把话说清楚」，也有人直接回了一句不客气的。

> "Make the case! I think I know what you&#x27;re going to say. It would be valuable to have it written out!" — tptacek [c:50829406]
> （译文：把论据摆出来！我大概知道你要说什么。写成文字会很有价值。）

### 四、密钥要加多长：16 KB 的诱惑与 1500 字节的硬约束

文章的「溃缩区」比喻被评论区直接搬到了工程账上。最激进的一派主张：既然 256 位破了就该一路加大，何必只加半步。

> "if 256 is broken, why is the rec 384, not 16Kb or greater?" — br0ceph [c:50827435]
> （译文：如果 256 位已经破了，那推荐 384 位干什么，为什么不是 16 KB 起步？）

他的完整主张是把密钥长度拉满、并考虑多种算法的混合方案。反驳来自性能：P-384 本来就比 P-256 慢三倍，16 KB 曲线的代价只会更夸张。

> "P-384 operations are three times as slow as P-256. Want to guess how slow and memory intensive your 16k curve would be?" — bigfatkitten [c:50827516]
> （译文：P-384 运算比 P-256 慢三倍。你猜 16k 曲线会有多慢、多吃内存？）

真正有信息量的是 radlad 的回答，他指向一个具体的协议事实：典型互联网报文约 1500 字节，Noise 协议（Wireguard、Nebula 等）原本用一包一侧就能完成握手，后量子密钥与签名让这件事不再可行。

> "For example, typical internet packets are around ~1,500 bytes, which was large enough for protocols like Noise (used by Wireguard, Nebula, and other peer-to-peer VPNs) to complete handshakes with ~1 packet per side using traditional crypto. Larger PQ keys and signatures make this infeasible." — radlad [c:50827494]
> （译文：举个例子，典型互联网报文大约 1500 字节，这个尺寸对 Noise 这类协议（被 Wireguard、Nebula 以及其他点对点 VPN 使用）来说是够的，用传统密码每侧一个包就能完成握手。而更大的 PQ 密钥与签名让这件事不再可行。）

代价不止在带宽。glitchc 点名了受供电约束的嵌入式设备——支付用的安全芯片。

> "Embedded devices including secure ICs in tap and pay scenarios are heavily constrained by power in addition to all of the above." — glitchc [c:50827545]
> （译文：嵌入式设备（包括接触式支付场景下的安全 IC）在电力上本就受到严格限制，此外还要承担上面所有那些开销。）

jpalawaga 把这类讨论拉回工程常规：慢一点改是互操作性的基础，RFC 就是为演进设计的。

> "Interoperability. Slowly revising things allows for evolution, and is something RFCs are intentioned around." — jpalawaga [c:50829800]
> （译文：互操作性。缓慢地修订才能留出演进空间，这正是 RFC 存在的意义。）

nullc 则抛出一个更冷的上限：很多场景下你的安全天花板其实不在密码，而在 CA 体系。

> "Similarly, CA has low to zero security against major state powers-- they have their own CAs, they&#x27;ve compromised CAs, they can order CAs around" — nullc [c:50829201]
> （译文：同样地，CA 体系对大国权力几乎没有安全性——他们有自己的 CA，他们攻破过 CA，他们可以命令 CA 听话。）

### 五、今天到底该做什么：签名方案、证书与「现在还没得选」

清单落到具体动作上时，讨论变成了实操清单，其中最刺眼的一条是签名。adrian_b 直接回答了「用哪个签名方案」。

> "For TLS, SSH and X.509 certificates, in a few months at most composite signatures with ML-DSA-87 and an elliptic curve or RSA will be available." — adrian_b [c:50828759]
> （译文：用于 TLS、SSH 与 X.509 证书的，最多再过几个月就会有 ML-DSA-87 搭配椭圆曲线或 RSA 的复合签名可用。）

> "SLH-DSA is unlikely to be ever supported by OpenSSH or by TLS, due to great size." — adrian_b [c:50828759]
> （译文：由于体积太大，SLH-DSA 很可能永远不会被 OpenSSH 或 TLS 支持。）

Hendrikto 从另一侧确认了同样的判断：SLH-DSA 假设更少、更保守，代价是签名更大、签名与验证都更慢，而当下支持度最差。

> "It is my understanding that SLH-DSA is much more conservative, and relies on fewer assumptions for its security." — Hendrikto [c:50827303]
> （译文：据我了解，SLH-DSA 要保守得多，它的安全性依赖的假设更少。）

> "ML-DSA seems to be ahead regarding adoption and availability. SLH-DSA support is much worse right now." — Hendrikto [c:50827303]
> （译文：在采用度与可得性上，ML-DSA 似乎领先。当前 SLH-DSA 的支持情况要差得多。）

于是「那我今天能做什么」成了评论区的高频问题，最现实的一条回答来自 keeperofdakeys。

> "The PQC Key Exchange is ready today, and is the more important part. And all it requires is updating your End of Life systems." — keeperofdakeys [c:50833937]
> （译文：PQC 密钥交换今天就能用，而且这才是更重要的部分。它需要的只是把你那些已过生命周期的系统升级掉。）

普通用户的困惑也真实存在——Let's Encrypt 还没提供选项。

> "Can I even do anything about this yet? From what I&#x27;ve read let&#x27;s encrypt doesn&#x27;t offer an option to do it yet." — VladVladikoff [c:50827130]
> （译文：我现在到底能做什么吗？据我所读，Let's Encrypt 还没提供这个选项。）

andix 则提醒别把证书和密钥交换混为一谈：证书被破意味着中间人攻击与冒充服务器，这些容易发现；而「先收割、后解密」真正依赖的是密钥交换算法。

> "You can still pick the key exchange algorithm independently of the certificate&#x27;s algorithm. Edit: And that is what matters for harvest now decrypt later." — andix [c:50828346]
> （译文：证书用什么算法和密钥交换用什么算法，你仍然可以分开选。补充：而「先收割、后解密」真正要紧的正是后者。）

还有评论把问题问到了成本上：最坏情况是什么，触发它需要多少钱、多长时间。

> "What&#x27;s the worst that can happen? And what&#x27;s needed for that to happen i.e. the price&#x2F;time?" — podgorniy [c:50828185]
> （译文：最坏能坏到什么程度？要做到这一点需要什么——也就是价格和时间？）

### 六、封住研究之后：谁会继续，以及比特币这只金丝雀

文章最难反驳的一段是「封锁研究会把密码学家推向别处」，评论区在这里分成了两派。一派认为公告本身就是假的：真要停，不会以这种方式宣布。

> "The announcement from Google, Misanthropic and ClosedAI for a stop in cryptography research is obviously fake." — 29387ggfdq [c:50826996]
> （译文：Google、Misanthropic 和 ClosedAI 那个「暂停密码学研究」的公告，显然是假的。）

而更冷静的反驳来自数学家一侧：如果相关领域的专家已经接受了这些结果，为什么要说它是假的。

> "Why do you think the lab announcements about cryptography weaknesses are fake, given that experts in related fields like number theory have accepted results as true?" — spindump8930 [c:50827243]
> （译文：你为什么会认为这些实验室关于密码学弱点的公告是假的？相关领域（比如数论）的专家已经把结果当作真的接受了。）

malwrar 给出了第三种读法：所谓「停止」，只是把研究搬到门后加上法律限制。

> "I think OP means that it’s fake that frontier labs are going to stop hacking cryptography. They’re just going to do it behind closed doors and put legal restrictions on the researchers, whereas today anyone can engage in this research. Disappointing policy." — malwrar [c:50827465]
> （译文：我认为作者的意思是，「前沿实验室会停止破解密码学」这件事是假的。他们只会把研究搬到门后，对研究者加法律限制——而今天任何人都能做这类研究。这个政策令人失望。）

「研究会流向中国开源模型」这个假设，也被当场质疑过：前提是中国打算把这些研究送出去，而这看起来很可疑。

> "Core assumption is that China plans to give this research away still which looks at least somewhat in doubt" — urams [c:50827452]
> （译文：这里的核心假设是中国打算把这些研究放出去，而这至少看起来有些靠不住。）

ls612 则从另一边补充：Zai 与 MiniMax 都表示会开放权重，只是以「安全加固」为名延迟一阵；而 Kimi K3.1 Pro 据称在网络安全能力上被刻意削弱过，英国 AISI 的评测却显示它与 Mythos Preview 相当——所以这套限制更像走形式。

> "Both Zai and Minimax at least for now say that they intend to release the weights, just after some delay for &quot;safety hardening&quot; which is mostly just CYA as far as I can tell." — ls612 [c:50828113]
> （译文：至少目前来看，Zai 和 MiniMax 都说打算开放权重，只是以「安全加固」为名延迟一阵——在我看来这多半只是免责。）

最后一个话题意外地热闹：有人提议拿比特币当 secp256k1 的金丝雀——曲线一坏，比特币先崩。

> "Bitcoin and other cryptocurrencies with secp256k1 are probably the greatest canary ever created. If secp256k1 is not safe anymore, we will know (BTC value will plummet below 100 USD)." — andix [c:50827621]
> （译文：用 secp256k1 的比特币和其他加密货币，大概是有史以来最棒的金丝雀。一旦 secp256k1 不再安全，我们就会知道——比特币会跌破 100 美元。）

反驳立刻出现：跌 50% 算不算报警？网络还可以硬分叉换算法。

> "A 50% drop isn&#x27;t enough of a canary? It&#x27;s not like the network can&#x27;t hard fork to a different crypto algo." — sigmar [c:50827705]
> （译文：跌 50% 还不够当金丝雀？网络又不是不能硬分叉到别的密码算法上。）

RIMR 则指出 NSA 根本不会用这种手段暴露自己。

> "If the NSA is sitting on that secret, they aren&#x27;t going to start setting off alarms by messing with the blockchain. They know people would notice that, so they would keep their secret for other purposes." — RIMR [c:50827870]
> （译文：如果 NSA 手里握着那个秘密，他们绝不会通过动区块链来拉响警报。他们知道会有人注意到，所以会把秘密留作别的用处。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 作者不是密码学家，文章写给外行 | tptacek | 这些道理 HN 上早就讲过无数遍了 |
| 学术界的建议要认真对待 | spindump8930 | 独立密码学家提出别的选项了吗？ |
| 学术界只认可「离开 256 位」这个方向 | cryptonector | 对「换成什么」，他们可不那么当回事 |
| 作者的 ML-KEM 怀疑论缺乏依据 | tptacek | 我 Slack 上那帮人听到只会翻白眼 |
| 每次质疑 NSA 都会引发人身攻击 | loufe | 攻击人品、动机、专业性，顺便散播恐慌 |
| 质疑的靶子偏了 | aftbit | 被叫作「后 AI」密码，可经典分析的风险并没有结束 |
| 格问题比椭圆曲线研究得更久 | aseipp | 椭圆曲线反而是相当近才有的创新 |
| 历史账不支持「ML-KEM 有问题」 | tptacek | 拿走 AI 这个不确定因素，你的论据就不成立 |
| 后量子提案已被破掉大半 | iririririr | 七十来个提案，破了六十来个 |
| 争议在「单独使用」而非算法本身 | iririririr | 非混合版本不该进推荐选项 |
| 没人披露，就无法分辨真假突破 | vlyan | 把暴力破解时间从 135.7 个无限大缩到 132.4 个 |
| Dual_EC 早被密码学家否定 | iridium184 | 就算没有后门，它也是个糟糕的 PRNG |
| ML-KEM 实现复杂得多 | poes_caves | 部件多、要更多熵、更多地方会写错 |
| 难写对的是 ECC | tptacek / aseipp | 进位传播 bug 就是现成的例子 |
| 密钥应该一路加大 | br0ceph | 既然 256 破了，为什么不是 16 KB 起步？ |
| 密钥加大有工程代价 | radlad / glitchc | 1500 字节的报文放不下 PQ 密钥，嵌入式设备更吃不消 |
| 慢改是互操作性的前提 | jpalawaga | RFC 就是为演进留出空间而设计的 |
| 很多场景的天花板在 CA 体系 | nullc | CA 对大国权力几乎没有安全性 |
| PQC 密钥交换今天就能用 | keeperofdakeys | 只需要把过了生命周期的系统升级掉 |
| 证书算法与密钥交换可以分开选 | andix | 「先收割、后解密」要紧的是后者 |
| 实验室「停止研究」的公告不可信 | 29387ggfdq / spindump8930 | 专家已经接受了结果，它就是假的？ |
| 研究会转向开源权重模型 | malwrar / urams | 中国未必会把这些研究送出去 |
| 比特币可以当 secp256k1 的金丝雀 | andix | 曲线一坏，BTC 跌破 100 美元 |

## 总体情绪

这场讨论的形状有点反常：一场关于「该不该立刻更换全网加密」的讨论，最后被压缩成了一场关于「谁有资格谈这件事」的元讨论。文章作者的身份被反复拿出来审，文章是不是 LLM 写的被反复拿出来说，甚至标题党本身都成了一条评论。技术讨论没有消失，但它被挤到了第二层：格密码的历史账、混合签名、CVE-2021-3114、1500 字节的报文、比特币当金丝雀——这些都真实发生了，只是都在「作者算不算内行」这个更喧闹的问题下面。

真正的分歧其实只有一处，而且一直没被真正解决：AI 破解算法这件事，到底是「我们已经知道答案」，还是「我们知道有个答案但没人愿意说」。官方只公布哪些还安全，不公布哪些已破；实验室说会保留方法与发现时间线；于是评论区只能靠历史打比方——2015 年的曲线警告没人当真，Dual_EC 的弱点密码学家喊了十年，而 NSA 至今没为任何一件事公开认账。

所以最诚实的态度可能不是选边站。wahern 在讨论末尾的那句总结，比任何一方的定论都更像结论。

> "All the options suck, but ML-KEM and ML-DSA seem to be some of the least suckiest so far. Hopefully, like RSA they&#x27;ll last longer than we expect, hiccups and caveats notwithstanding. Better options will come along in time, but waiting around isn&#x27;t viable." — wahern [c:50827734]
> （译文：所有选项都很烂，但 ML-KEM 和 ML-DSA 看起来是到目前为止最不烂的那几个。希望它们能像 RSA 一样比我们预期的活得更久，尽管中间会有波折与保留意见。更好的选项迟早会出现，但干等着并不可行。）

而文章本身的主张其实比评论区读出来的更温和：它没说 NSA 在撒谎，它说的是别把「唯一知情者」当成「最值得信任的人」。这两个判断之间的差别，比清单上写 384 还是 4096 重要得多。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The internet needs new locks. Don't let NSA pick them（HN 主帖） | <https://news.ycombinator.com/item?id=50826306> |
| 2 | The Internet Needs New Locks. Don't Let NSA Pick Them（Christopher Soghoian 博客原文） | <https://soghoian.net/blog/internet-needs-new-locks/> |
| 3 | NSA advises immediate transition to post-quantum cryptography（2026-12-02 公告） | <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advides-immediate-transition-to-post-quantum-cryptography-to-protect-nation/> |
| 4 | Joint statement on recent advances in cryptography（OpenAI 与 Anthropic 联合声明，2026-12-05） | <https://openai.com/index/joint-statement-recent-advances-cryptography/> |
| 5 | Anthropic AI encryption internet security（纽约时报报道，含攻击成本估算） | <https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.html> |
| 6 | Keeping HTTPS connections safe in Chrome（Google 公告：2027-03-15 停止信任相关曲线证书） | <https://blog.google/security/keeping-https-connections-safe-in-chrome/> |
| 7 | Mozilla post-quantum transition（Mozilla 对 256 位曲线的表态） | <https://blog.mozilla.org/en/mozilla/post-quantum-transition/> |
| 8 | A Riddle Wrapped in an Enigma（Koblitz 与 Menezes 对 2015 年 NSA 公告的解读） | <https://eprint.iacr.org/2015/1018> |
| 9 | Anthropic formal-math lattice papers（2026 年 11 月底发布的格密码量子攻击） | <https://github.com/anthropics/formal-math/tree/lattice-papers/lattices> |
| 10 | frodokem.org（FrodoKEM 国际标准站点，德国 BSI 推动） | <https://frodokem.org/> |
| 11 | a-very-unscientific-guide-to-the-security-of-various-pqc-algorithms（评论引用的 PQC 非系统性安全指南） | <https://keymaterial.net/2025/12/13/a-very-unscientific-guide-to-the-security-of-various-pqc-algorithms/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 1049 分、383 条评论；归档快照 2026-12-10 09:14 UTC，入库 111 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 NSA 2026-12-02 公告内容、OpenAI 与 Anthropic 联合声明、纽约时报关于攻击成本的报道、Mozilla 与 Google 的表态、Koblitz 与 Menezes 论文、Dual_EC_DRBG 与 Juniper 的历史、ML-KEM / ML-DSA / SLH-DSA / FrodoKEM / LMS / XMSS 的技术特性与 2024 年 NIST 标准化情况、德国 BSI 与法国 ANSSI 的立场、以及欧洲密码学家的历史贡献等事实，均来自原文所引的一手材料，本文未做独立核实。

评论者提出的判断与主张（包括关于 NSA 意图与 FISA 的推测、中国开源模型监管的解读、密码学家社群中关于 ML-KEM 的实际态度、密钥长度与性能的量化估计、以及谁掌握攻击结果的推断）由评论者自行给出，本文未核实。引文中出现的第三方链接来自评论者原帖。

本文涉及的国别与情报机构内容属公开讨论范畴，所引观点与立场均属 HN 评论者本人，不代表本站立场。建议复核后发布（Review recommended）。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
