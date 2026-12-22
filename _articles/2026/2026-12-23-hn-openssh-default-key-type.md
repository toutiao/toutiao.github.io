---
layout: post
title: >-
  OpenSSH 把默认密钥换成 ECDSA P-384：两行 diff 引发的密码学争论
date: 2026-12-23
hn_id: 50772977
categories: [articles]
excerpt: >-
  OpenSSH 维护者把 ssh-keygen 的默认密钥类型从 Ed25519 改成 ECDSA P-384，两行常量换来 636 分与 313 条评论。真正的争论不在曲线性能，而在 NSA 到底批准了什么。
tagline: >-
  两行 diff 换掉默认曲线，三百条评论开始算密码学的账。
---

> 来源：HN 讨论主帖 [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://news.ycombinator.com/item?id=50772977)（636 分 / 313 条评论，2026-12-05 12:51 UTC 上线），外链为 openssh-portable 的上游提交 [5b63da2](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)（归档抓取仅得 70 字符，正文改由该提交的 .diff 读取）。本篇为集群模式，纳入同主题（OpenSSH 密钥类型与后量子迁移）候选池中两篇 active 且未成文的帖子：[OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://news.ycombinator.com/item?id=50781297)（437 分 / 179 条评论，2026-12-06 05:37 UTC 上线，下文标 `[thread 2]`）与 [OpenSSH Post-Quantum Cryptography](https://news.ycombinator.com/item?id=50734745)（287 分 / 33 条评论，2026-12-02 19:42 UTC 上线，下文标 `[thread 3]`）。
>
> 归档快照：主帖与评论于 2026-12-21 14:30 UTC 入库，入库 155 条评论（原始 313 条，归档侧按互动量筛选，非全量），最后一条落在 2026-12-19；thread 2 入库 135 条（原始 179 条，2026-12-22 05:51 UTC 入库），最后一条落在 2026-12-18；thread 3 入库 33 条（原始 33 条，全量，2026-12-18 17:29 UTC 入库），最后一条落在 2026-12-05。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 3 日，OpenSSH 维护者 Damien Miller（djm）把 OpenBSD 仓库里的 `ssh-keygen.c` 从 1.512 提到 1.513，改动只有两行常量：`DEFAULT_KEY_TYPE_NAME` 从 `"ed25519"` 变成 `"ecdsa"`，`DEFAULT_BITS_ECDSA` 从 256 变成 384；`DEFAULT_BITS` 3072 那行没动。效果很直接——新装的机器上跑 `ssh-keygen` 不带参数，生成的不再是 Ed25519 密钥，而是 NIST P-384 的 ECDSA 密钥。这两行 diff 被贴到 HN 讨论区，主帖拿到 636 分、313 条评论。

选 P-384 而不是后量子算法，理由是兼容性。adrian_b 在主帖里说得很清楚：当时 OpenSSH 已经支持、下一代还会支持的那些后量子类型，老服务器和老客户端认不了，选它们当默认值等于直接连不上；而 P-384 连九年前的 OpenSSH 都认，他手头正好有一台这样的设备。换句话说，这次换默认曲线换的是「安全强度 + 兼容性」，不是「抗量子」。

抗量子是另一条线，走在密钥交换上。按官方页面（thread 3 的正文，即 openssh.org/pq.html）：OpenSSH 9.0（2022 年 4 月）起默认启用后量子密钥交换 `sntrup761x25519-sha512`；9.9 增加第二个 `mlkem768x25519-sha256`，并在 10.0（2025 年 4 月）把它设为默认；10.1 开始对非后量子密钥交换弹警告。同一份文件也写明：签名算法（RSA、ECDSA）会被量子计算机破解，虽然没有「先存后解」那种等价风险，但传统签名密钥需要提前退役，OpenSSH 未来会加入后量子签名算法。

紧跟着的下一个提交（`ssh-keygen.c` 1.513 → 1.514，12 月 5 日入库）补的就是后量子签名那一块，也是 thread 2 的主角（437 分 / 179 条评论，12 月 6 日上线）：新增 `ssh-mldsa87-p384` 复合签名密钥类型，把 ML-DSA 87 与 ECDSA P-384 组合起来双签；`ssh-keygen -t mldsa87-p384`、主机密钥路径 `ssh_host_mldsa87_p384_key`、客户端默认文件名 `~/.ssh/id_mldsa87_p384`、`ssh-keyscan` 新增 `ssh-mldsa87-p384` 全部就位；同时把复合签名草案从 `draft-miller-sshm-mldsa44-ed25519-composite-sigs-00` 换成 `draft-ietf-sshm-composite-sigs-01`，并解开了 `libcrux-mlkem-mldsa.c` 里包住 ML-DSA-87 实现的 `#if 0`。代码上要求同时打开 `USE_MLDSA` 和 `WITH_OPENSSL`。

于是三场讨论挤在同一批评论里：主帖吵的是默认曲线该不该换、NSA 到底批准了什么、那桩越传越广的传言是真是假；thread 2 吵的是复合签名这套东西值不值得现在上；thread 3（287 分 / 33 条评论，12 月 2 日上线）吵的是量子计算机到底还有多久。

## 讨论焦点

### 一、两行 diff：Ed25519 退场

先看事实本身。有人当场把下一个提交扒了出来。

> "The very next commit is &quot;Add support for composite ML-DSA 87 &#x2F; ECDSA p384&quot;:" — throw0101d [c:50773938]
> （译文：紧接着的下一个提交是「Add support for composite ML-DSA 87 / ECDSA p384」：）

情绪先走了一步。

> "so 256 bit ECC is well and truly dead huh. 1 minute of silence for my favorite curve, you&#x27;ll always be in my heart Ed25519" — nocturn9x [c:50773885]
> （译文：所以 256 位 ECC 是真的完蛋了啊。为我最喜欢的曲线默哀一分钟，你永远在我心里，Ed25519。）

也有人担心的是自己写过的东西。

> "Every “which is the best SSH key type?” blog post is now wrong in two directions" — lewdwig [c:50774022]
> （译文：每一篇「哪种 SSH 密钥类型最好」的博客文章，现在都在两个方向上写错了。）

但真正把「换默认」和「上后量子」这两件事分开的那段话，出自 adrian_b。

> "The reason why the default key type was switched to ECDSA P-384 and not to one of the quantum-resistant types supported by the current or by the next OpenSSH version, is that the latter are not supported by old servers and clients, so choosing one of them as default would prevent connections.<br>ECDSA P-384 is supported even by at least 9-year old OpenSSH versions (I have such a device), perhaps even by much older versions.<br>So setting it as default achieves the goal of better security than with 256-bit elliptic curves, while maintaining compatibility with ancient clients and servers." — adrian_b [c:50775235]
> （译文：默认密钥类型之所以换成 ECDSA P-384，而不是当前或下一版 OpenSSH 已经支持的那些抗量子类型，是因为后者不被老服务器和老客户端支持，选它们当默认值会直接连不上。<br>ECDSA P-384 连至少九年前的 OpenSSH 版本都支持（我手头正好有一台这样的设备），也许还支持更老的版本。<br>所以把它设为默认值，既拿到了比 256 位椭圆曲线更好的安全性，又保住了对古老客户端和服务器的兼容性。）

认可这个取舍的人只有一句话。

> "Kudos for choosing sensible defaults." — atmosx [c:50775701]
> （译文：为明智的默认值鼓掌。）

### 二、NSA 的账：批准、传言与后门

讨论迅速转向一个更大的问题：这次换默认背后，是评论区反复引用的那份 NSA 文件《CSA Immediate Actions Push Toward PQC》。对它有两种截然相反的读法。

先把「文件其实没说什么」这一侧摆出来。

> "There isn&#x27;t a mention of anything being broken in this link outside of recommendations keeping with the same recommendations that have been made since 2015 or so. Did someone tell you that&#x27;s what this document is saying or something or can you quote the exact thing you think says this?" — Tanjreeve [c:50775681]
> （译文：这份文件里除了建议之外，没提到任何东西被攻破，而且这些建议跟 2015 年前后就一直在提的建议是同一套。是谁告诉你这份文件是这个意思的吗，还是你能把你认为它这么说的那句话原样引出来？）

而熟悉这类公告的人的读法要悲观得多。

> "The rumors, because the official announcements do not say anything concrete, except that the transition away from elliptic curves with small parameters must be accelerated, preferably towards quantum-resistant algorithms." — adrian_b [c:50775380]
> （译文：那些传言的来源是：官方公告除了「必须加速从小参数椭圆曲线迁走，最好迁向抗量子算法」之外，并没有说任何具体的事。）

于是核心追问变成了：NSA 批准的到底是哪些曲线。

> "Are there any curves that have the same compatibility story, are 384 bits or bigger, and weren&#x27;t selected by the NSA?" — cowlevel [c:50776393]
> （译文：有哪条曲线是兼容性和以前一样、位数不低于 384 位、而且没被 NSA 选中的？）

答案是没有，于是怀疑就落到了 P-384 本身。

> "P-384 is. It&#x27;s an NSA curve.<br>It&#x27;s also suspected the NSA have broken MLKEM, there&#x27;s no other reason they would push so hard against hybrid for the past 10 years." — cowlevel [c:50776603]
> （译文：P-384 是。它就是 NSA 的曲线。<br>而且有理由怀疑 NSA 已经攻破了 MLKEM——过去十年他们这么卖力反对混合算法，没有别的原因。）

反向怀疑则更直白。

> "They&#x27;re using FUD to push everyone away from RSA and towards a new, backdoored curve because the current backdoored curve has been exposed." — bflesch [c:50774115]
> （译文：他们在用恐慌营销把所有人从 RSA 推向一条新的、带后门的曲线，因为原来那条带后门的曲线已经暴露了。）

这套叙事的完整版本，是把「谁批准什么」读成「谁想让你用什么」。

> "The current situation is ideal for them: They come out with CNSA which is a requirement for classified information. The Internet treats anything out of the NSA with suspicion, and they do the opposite with their own algorithms.<br>They can stratify the system into strong and weak with reverse psychology." — sam1714 [c:50777755]
> （译文：眼下这个局面对他们来说正理想：CNSA 是涉密通信的强制要求，互联网对 NSA 出来的东西一律怀疑，他们对自己的算法却反着来。<br>他们可以用反向心理把整个体系分成强与弱两档。）

而另一条线上还压着另一件事：过去 72 小时里越传越盛的、Anthropic 发现 256 位椭圆曲线问题的传言。

> "Nobody knows, but that theory has certainly been the subject of growing wild speculation over the past 72 hours." — jMyles [c:50774333]
> （译文：没人知道，但这个说法在过去 72 小时里显然成了越来越离谱的猜测对象。）

### 三、4096 位 RSA 还是 384 位曲线

第二个战场是性能。反对 P-384 的人给出的替代方案通常是「那就用 4096 位 RSA」，于是两边开始算账。

算 RSA 这边的人先给数字。

> "RSA doesn&#x27;t scale past 2048 bit keys. Performance drops by 85% for a 112-&gt;140 increase in bits of security with 4096 bit keys (3072 is 128)." — noinsight [c:50775058]
> （译文：RSA 撑不过 2048 位密钥。从 3072 位（128 位安全强度）换到 4096 位，安全强度只从 112 涨到 140，性能却掉了 85%。）

但立刻有人拿自己的实践反驳。

> "I&#x27;m using RSA 8192 and have no performance problems in practice. I suppose it depends on what you&#x27;re doing, though, I&#x27;m only connecting to remote servers manually and with simple deployment scripts." — 13415 [c:50774322]
> （译文：我一直用 RSA 8192，实践中没遇到任何性能问题。不过我想这取决于你在做什么，我这里只是手动连远程服务器、跑点简单的部署脚本。）

另一边是椭圆曲线的账，P-521 是绕不开的例子。

> "P-521 is slooooow" — nmadden [c:50774864]
> （译文：P-521 慢得要命。）

> "But for a server handling a lot of connections that can be a large overhead. P256 can do a few tens of thousands per second per core, P521 is maybe a thousand or so. That may be enough but it also comes with higher energy usages, battery drain on mobile etc." — nmadden [c:50783629]
> （译文：但对处理大量连接的服务器来说，这开销就很大了。P256 每个核每秒能签几万次，P521 也就一千次左右。这或许够用，但能耗也更高，手机上还会更费电。）

算完账，有人的结论偏悲观：这一轮迁移很可能只是把曲线加大，不会真的推动抗量子。

> "It certainly looks like everyone is going to treat this break as a &quot;just move to larger EC keysize bro&quot; and not bite the bullet on PQC until we have a quantum computer staring us in the face." — quotemstr [c:50776953]
> （译文：看起来大家肯定会把这次断裂当成「那就换个更大的 EC 密钥尺寸呗」，在量子计算机真的站到眼前之前，不会真的下决心上后量子。）

### 四、密钥之外：证书、发行版与八年前的机器

比起算法，评论区更实用的部分在运维上。先是迁移步骤本身。

> "Before compiling this manually or updating your OpenSSH client, back up your existing keys and test manually to all of your oldest servers of each distribution flavor.  One should have protected snapshots of all their keys regardless.  Append the new key to authorized keys and avoid removing the old entry until it is verified that all systems accept the new key." — Bender [c:50774033]
> （译文：在自己编译或更新 OpenSSH 客户端之前，先备份现有密钥，并手动对你所用的每种发行版最老的服务器做一遍测试。不管怎样，你都应该有所有密钥的保护性快照。把新公钥追加进 authorized keys，在确认所有系统都接受新密钥之前，不要删掉旧的那条。）

然后是把 authorized_keys 这套手工活换掉的建议。

> "Also a good time to consider migrating to using SSH certificates so you never have to play the authorized keys dance ever again. :)<br>Its not that difficult." — traceroute66 [c:50774120]
> （译文：这也是个考虑迁移到 SSH 证书的好时机，这样你永远不用再玩 authorized keys 那套 dance 了。<br>其实并不难。）

用证书的人提醒，CA 那头也得跟着动。

> "You do need to move your CA to bigger sizes or different type, so this time you still need to do some changes on all your systems." — champtar [c:50774214]
> （译文：你的 CA 也得换成更大的规格或者别的类型，所以这次你还是在所有系统上都得做点改动。）

更大的现实是版本什么时候能到你机器上。

> "it will be 7 years before ubuntu puts this version on my servers." — rc_kas [c:50774920]
> （译文：Ubuntu 要把这个版本放到我服务器上，得等七年。）

> "I did a careful review yesterday on the history of OpenSSH in backports. The past year, the maintainer has been on top of updates. The maintainer is a debian core member. Yes, general debian policy is backports doesn&#x27;t come with such policy. But for this package with this maintainer, it seems to be ok." — jhancock [c:50781397]
> （译文：我昨天仔细复查了 OpenSSH 在 backports 里的历史。过去一年，维护者一直跟得上更新，这位维护者还是 Debian 核心成员。Debian 的总体政策确实是 backports 不带这种保证，但这个包配上这位维护者，看起来还行。）

而企业发行版这一侧，还要等更久。

> "RHEL8 is on OpenSSH 8.0, which by itself won&#x27;t do any PQC, plus whatever patches they drop on top of that, and that will still be supported until the early 2030s." — formerly_proven [c:50779360]
> （译文：RHEL8 上还是 OpenSSH 8.0，本身完全不支持任何后量子算法，加上他们自己打的那些补丁，而这套还会一直支持到 2030 年代初。）

### 五、客户端兼容：谁还不认新钥匙

一个容易被忽略的事实是：换掉默认密钥类型，受影响的不只是服务器，还有各种客户端实现。djhworld 在 thread 3 里提到 macOS 自带的 `ssh` 认不出 OpenSSH 10.6 的 `ssh-mldsa44-ed25519`；主帖里 arthur2e5 在 12 月 11 日补了一份清单，PuTTY、winscp、proftpd、erlang SSH 都在其中，最后补了一句「当然了，RFC 8709 里有规定」。

真正被点名的是密钥与密钥交换的区分。

> "This is two different things:<br>* ssh-mldsa44-ed25519 is about keys (host and client) for authentication<br>* sntrup761x25519-sha512 (and mlkem768x25519-sha256) are about key <i>exchange</i>: setting up a shared secret to use with AES (or chacha20-poly1305)" — throw0101c [c:50788717]
> （译文：这是两件不同的事：<br>* ssh-mldsa44-ed25519 说的是密钥（主机密钥和客户端密钥），用于认证<br>* sntrup761x25519-sha512（以及 mlkem768x25519-sha256）说的是密钥交换：协商出一个共享密钥，用来跑 AES（或 chacha20-poly1305））

于是风险分布也跟着变了。

> "Not wrong, but it&#x27;s perhaps worth noting that OpenSSH has PQC-hybrid key exchange (kex) for many years now, so harvest-now-decrypt-later is (AIUI) not really possible. Recent versions of OpenSSH have added &#x27;official&#x27; kex algorithms, but even the unofficial ones probably (!) keep things safe.<br>The main source of worry is the SSH host and client keys not having PQC options, so &#x27;impersonation attacks&#x27; are probably the primary source of risk in the near future." — throw0101d [c:50777109]
> （译文：不能这么说，但也许值得提一句：OpenSSH 的混合后量子密钥交换（kex）已经有很多年了，所以「先存后解」应该是做不到的。最近的 OpenSSH 版本加了「官方」的 kex 算法，不过连非官方的那些大概也（！）是安全的。<br>真正让人担心的是 SSH 主机密钥和客户端密钥还没有后量子选项，所以近期主要的风险来源恐怕是「冒充攻击」。）

有意思的是，这条讨论在 12 月 19 日又冒出一条实况。

> "macOS 27.3 general release (26C62) ssh reports OpenSSH_10.6p1, LibreSSL 3.3.6" — macnugget [c:50966710]
> （译文：macOS 27.3 正式版（26C62）里的 ssh 报告自己是 OpenSSH_10.6p1，LibreSSL 3.3.6。）

### 六、复合签名：ML-DSA 87 + P-384

thread 2 的核心问题只有一个：这套装一半新一半旧的复合签名，现在上，安全吗。

支持方的理由是「要同时攻破两个」。

> "ML-DSA has some years behind it, not many, but it went through the NIST standardization process. And to break this new, non-default cryptography, you have to break both ML-DSA and the much newer ECDSA P-384.<br>Not to say now is the time to switch, but the time to carefully scrutinize these new solutions is definitely now." — atoav [c:50782122] [thread 2]
> （译文：ML-DSA 有些年头了，不算长，但它走完了 NIST 的标准化流程。要攻破这套新的、非默认的密码学，你得同时攻破 ML-DSA 和更新得多的 ECDSA P-384。<br>不是说现在就该切换，但现在确实是该仔细审视这些新方案的时候了。）

也有人直接给出结论。

> "Composite MLDSA87_P384 is excellent.<br>Maybe we’ll eventually figure out why the NSA (and therefore NIST) was so strongly against hybrid&#x2F;composite for so long; but for now, nobody can really complain." — dannyw [c:50781719] [thread 2]
> （译文：ML-DSA87_P384 这个复合方案很好。<br>也许我们最终能弄明白 NSA（以及因此 NIST）为什么这么多年这么强烈地反对混合／复合算法；但眼下，没人有理由抱怨。）

不满意的点也很具体：P-521 用户拿不到同等待遇。

> "It&#x27;s annoying that there is existent P521 support but it can&#x27;t hybrid with it.. this means that users already using P521 can&#x27;t view this as an unconditional security upgrade regardless of what the story turns out on the rather new MLDSA." — nullc [c:50782473] [thread 2]
> （译文：明明已经有 P-521 支持，却没法跟它做混合，这让人很别扭。这意味着一旦那个相当新的 MLDSA 出什么状况，现在就用 P-521 的用户也不能把这次升级当成一次无条件的全面提升。）

还有一个提交顺序上的尴尬，作者本人来解释了。

> "That&#x27;s because the actual implementation of the composite landed in a subsequent commit because of a stupid and embarrassing reason" — djmdjm [c:50782581] [thread 2]
> （译文：那是因为复合算法的实际实现落到了后面一个提交里，原因很蠢也很尴尬。）

至于「这么多项目同时改这么多地方，会不会出乱子」，提问很朴素。

> "While these changes are long time coming, welcome, and long term beneficial, what are the chances for booboos to happen when so many projects change so many things all at once? (I&#x27;d place it to a non-trivial probability)" — imrehg [c:50781468] [thread 2]
> （译文：这些改动早该来了，欢迎，而且长期来看是好事；但这么多项目同时改这么多东西，出乱子的概率有多大？（我会说这个概率不算小。））

还有人盯上了 diff 的体积。

> "Did anybody else notice the low signal&#x2F;noise ratio in this commit? Sooo many places that need touching.<br>Is that usual for big C codebases?" — perlgeek [c:50782116] [thread 2]
> （译文：还有谁注意到这个提交的信噪比有多低吗？要动的地方也太多了。<br>这种体量的 C 代码库里常见吗？）

而 thread 2 里最乐观的一句，把 AI 那条线也带上了。

> "The same AI that found a vulnerability no human could find in the existing schemes was unable to find one in the new “foisted” ones… I think we are good." — Traubenfuchs [c:50783091] [thread 2]
> （译文：那个在现有方案里找出了人类找不到的漏洞的 AI，在这些新「强塞给你的」方案里一个漏洞也没找到……我觉得没问题了。）

### 七、量子计算机到底什么时候来

thread 3 是三个帖子里最短的一个（33 条评论），讨论的是最根本的那个问题：这一切到底有没有必要。

先是一个反直觉的观察。

> "We do know that RSA resists quantum computers better than ECC because the keys are larger. The extra bits we use because it has been weakened make a difference for unrelated attacks." — marcosdumay [c:50737077] [thread 3]
> （译文：我们确实知道 RSA 比 ECC 更能扛量子计算机，因为密钥更大。我们因为它被削弱而多加的那几位，对其他攻击是有意义的。）

然后是「安全靠 obscurity」的老问题在模型时代的版本。

> "Security through obscurity was always bad practice, but the use of models for cryptanalysis makes it even worse. We can now automate cryptanalysis at scale." — _alternator_ [c:50737343] [thread 3]
> （译文：靠隐藏来保安全一直就是坏习惯，但用模型做密码分析让它变得更糟了。现在我们可以规模化地自动化密码分析。）

对量子时间表的判断则分成两派。

> "Me personally, never, at not least as quantum computer are defined today. The process is too analog, which makes it resistant to the type of shrink-scaling required for useful operations.<br>What I think will happen is a breakthrough&#x2F;sidestep that will allow existing digital computers to work in the domain quantum computers promise without the analog circuitry required by a &quot;real quantum computer&quot;." — somat [c:50738117] [thread 3]
> （译文：就我个人而言，永远不会——至少不会在今天定义下的量子计算机出现时有。它的过程太模拟了，这让它难以靠有用的运算所需的缩小化缩放来实现。<br>我认为最终会发生的是某种突破或者绕道，让现有的数字计算机能在量子计算机许诺的那个领域里工作，而不需要「真正的量子计算机」那种模拟电路。）

实操层面，thread 3 里被吐槽最多的还是 macOS 自带的 `ssh` 版本太旧。

> "The version of openSSH on macOS 27 is OpenSSH_10.5p1<br>Which lets you generate a &quot;mldsa44-ed25519&quot;  key (ssh-keygen -t mldsa44-ed25519) but I can&#x27;t seem to get it to work with my servers running openSSH 10.6" — djhworld [c:50737840] [thread 3]
> （译文：macOS 27 上的 OpenSSH 版本是 OpenSSH_10.5p1<br>它能生成「mldsa44-ed25519」密钥（ssh-keygen -t mldsa44-ed25519），但我怎么都连不上跑 OpenSSH 10.6 的服务器。）

> "I&#x27;m running the latest beta of macOS 27.3; it has SSH 10.6p1" — alwillis [c:50738913] [thread 3]
> （译文：我跑的是 macOS 27.3 的最新 beta，它的 SSH 是 10.6p1。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 换默认是妥协 | adrian_b | 老客户端只认 P-384，兼容性优先 |
| 换默认是好事 | atmosx | 「为明智的默认值鼓掌」 |
| 博客集体过期 | lewdwig | 所有「哪种密钥最好」的教程都写错了 |
| Ed25519 悼词 | nocturn9x | 256 位 ECC 真的完了 |
| 文件没说什么 | Tanjreeve | 那份文件只是重复 2015 年就有的建议 |
| 公告确实在加速迁移 | adrian_b | 官方只说「必须加速离开小参数椭圆曲线」 |
| 没有第三条路 | cowlevel | 兼容、384 位以上、不是 NSA 选的，三条凑不齐 |
| P-384 是 NSA 的曲线 | cowlevel | 甚至怀疑 NSA 已经攻破 MLKEM |
| 这是恐慌营销 | bflesch | 换个新曲线，旧的后门曲线已暴露 |
| NSA 在做反向心理 | sam1714 | 用涉密强制要求，把体系分成强与弱 |
| 传言仍在扩散 | jMyles | 过去 72 小时成了离谱猜测的对象 |
| RSA 撑不住 4096 | noinsight | 安全强度只涨 28 位，性能掉 85% |
| RSA 8192 无压力 | 13415 | 我这么用多年，没什么性能问题 |
| P-521 太慢 | nmadden | 每核每秒一千次签名的量级 |
| 这轮只是加大曲线 | quotemstr | 不会在量子计算机到眼前之前上后量子 |
| 换证书更划算 | traceroute66 | 顺便告别 authorized_keys 那套手工活 |
| CA 也得跟着换 | champtar | 所有系统还是得动一次 |
| 发行版太慢 | rc_kas | Ubuntu 得上七年 |
| Debian backports 尚可 | jhancock | 这个包维护者是 Debian 核心成员 |
| 企业版更久 | formerly_proven | RHEL8 的 OpenSSH 8.0 撑到 2030 年代初 |
| 密钥 ≠ 密钥交换 | throw0101c | 一个管认证，一个管协商共享密钥 |
| 真正的风险是冒充 | throw0101d | 主机与客户端密钥还没有后量子选项 |
| 复合签名要同时攻破两个 | atoav | 攻破 ML-DSA 还得再攻破 P-384 |
| 复合方案很好 | dannyw | 眼下的结果是没人有理由抱怨 |
| P-521 用户被冷落 | nullc | 已有 P-521 的人享受不到无条件升级 |
| 一次改太多地方 | imrehg | 这么多项目同时改，乱子概率不小 |
| diff 信噪比低 | perlgeek | 要动的地方也太多了 |
| AI 没在新人方案里找到漏洞 | Traubenfuchs | 同一个 AI 在旧方案里找到过 |
| 抗量子靠自动化 | _alternator_ | 模型让规模化密码分析成为可能 |
| 量子还很远 | somat | 模拟过程撑不起有用的缩小化缩放 |

## 总体情绪

这场讨论最微妙的地方，是三个线程各自在回答不同的问题，却共享同一个前提：几乎没有人为 Ed25519 说话（唯一一条是句玩笑），分歧全在退场之后往哪走。一派把 P-384 当成兼容性优先的稳妥选择，另一派把同一个动作读成 NSA 十年布局的一环；一派觉得 4096 位 RSA 是更诚实的答案，另一派当场给出 85% 的性能跌幅；还有人干脆说，这一轮迁移的终点不是抗量子，只是把曲线加大。

真正压着讨论的其实是时间。讨论里贴出来的提交已经过去三周，客户端、发行版、硬件密钥、企业发行版都还没跟上：macOS 27.3 才把 `ssh` 换到 OpenSSH 10.6p1，RHEL8 还在 8.0 上要撑到 2030 年代初，Pico Fido 这类小设备要腾出内存跑更大的算法还得牺牲固件签名校验。于是「现在就换」和「再等等」的取舍，摆在了每个要动手的运维面前。

而另一边那件更热闹的事——Anthropic 与 256 位椭圆曲线的传言——从头到尾没有人给出确证：主帖里有人说那份官方文件其实什么都没说，thread 2 里也有人写道「那个在旧方案里找到漏洞的 AI，在新人方案里什么都没找到」。

所以最后能站住的结论只有一条：默认值已经改了，而且不会因为你的服务器太旧就等你。想不换，就得自己换；想换，得看客户端和发行版什么时候跟上来。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | OpenSSH: "switch default key type generated to ECDSA NISTP384"（主帖，636 分 / 313 条评论） | <https://news.ycombinator.com/item?id=50772977> |
| 2 | 上游提交 5b63da2：ssh-keygen 默认类型改为 ECDSA、P-384 位 | <https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8> |
| 3 | OpenSSH adds support for composite ML-DSA 87 / ECDSA p384（thread 2，437 分 / 179 条评论） | <https://news.ycombinator.com/item?id=50781297> |
| 4 | 上游提交 fc6f265：新增 ssh-mldsa87-p384 复合签名 | <https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94> |
| 5 | OpenSSH Post-Quantum Cryptography（thread 3，287 分 / 33 条评论） | <https://news.ycombinator.com/item?id=50734745> |
| 6 | OpenSSH 官方后量子说明页（thread 3 正文） | <https://www.openssh.org/pq.html> |
| 7 | OpenBSD cvsweb：ssh-keygen.c 修订日志（评论区指出的上游原始仓库） | <https://cvsweb.openbsd.org/log/src/usr.bin/ssh/ssh-keygen.c> |
| 8 | 复合签名草案 draft-ietf-sshm-composite-sigs-01 | <https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/> |
| 9 | 评论区引用的 NSA 文件：CSA Immediate Actions Push Toward PQC | <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF> |
| 10 | 评论区引用的 djmdjm/openssh-wip PR：SLH-DSA 试验 | <https://github.com/djmdjm/openssh-wip/pull/82> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 636 分 / 313 条评论，2026-12-21 14:30 UTC 入库 155 条；thread 2 为 437 分 / 179 条评论，入库 135 条；thread 3 为 287 分 / 33 条评论，入库 33 条全量）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

主帖外链指向 openssh-portable 的上游提交，其归档正文抓取失败（仅得 70 字符），文中所述的两行常量改动（`DEFAULT_KEY_TYPE_NAME` 由 `ed25519` 改为 `ecdsa`、`DEFAULT_BITS_ECDSA` 由 256 改为 384、`ssh-keygen.c` 版本 1.512 → 1.513，作者 djm，日期 2026-12-03）来自该提交的 `.diff` 原文；thread 2 提交 fc6f265 的 `ssh-keygen.c` 1.513 → 1.514、`ssh-mldsa87-p384` 密钥类型、`ssh_host_mldsa87_p384_key` 与 `~/.ssh/id_mldsa87_p384` 路径、草案版本切换、解除 `libcrux-mlkem-mldsa.c` 中 ML-DSA-87 实现的 `#if 0` 屏蔽等细节，同样来自该提交的 diff 原文。文中关于 OpenSSH 9.0 / 9.9 / 10.0 / 10.1 后量子密钥交换与警告行为的描述，来自 thread 3 正文 openssh.org/pq.html 的归档内容。

文中关于 NSA 与 CNSA 2.0、256 位椭圆曲线是否已被攻破、以及「Anthropic 发现了什么」的讨论，均为 HN 评论者本人的说法与链接转述，本站未做独立核实，也未据此作任何事实认定；相关原始文件由评论区给出，本站仅作转引。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场，也不构成对任何国家、政策或企业的立场表达。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
