---
layout: post
title: >-
  一纸许可证把 Anthropic 划在门外：MITNC-1.0 引来的 344 条争论
date: 2026-12-20
hn_id: 50966598
categories: [articles]
excerpt: >-
  基于 MIT 改了一份许可证，授权条款照旧，唯独 Anthropic 连同它的爬虫和内部模型一起被排除在外。
  1278 分、344 条评论吵的不是条款本身，而是这条线还能不能划得下去。
tagline: >-
  全世界都能用，唯独 Anthropic 连门都进不了。
---

> 来源：HN 讨论主帖 [MIT + NO CLAUDE License (MITNC-1.0)](https://news.ycombinator.com/item?id=50966598)（发稿时 1278 分 / 344 条评论，2026-12-19 16:14 UTC 上线），外链为 GitHub 仓库 [the-shop/mitnc](https://github.com/the-shop/mitnc)（README 与 LICENSE 全文抓取成功）。
>
> 归档快照：主帖与评论于 2026-12-19 20:58 UTC 入库，入库 100 条评论（原始 344 条，归档侧按互动量筛选，非全量）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> 事实边界：Anthropic 2026-12-18 公告（Expanding our safeguards on AI research）中「下一代 Opus 起拦截公开用户的 LLM 预训练研究、内部研究模型不设限」的内容，转述自该仓库 README 的 Why This Exists 段落，本站未另行抓取 Anthropic 官方博客正文。

## 原文概要

2026 年 12 月 19 日 16:14 UTC，一个 GitHub 账号 the-shop 推送了一个仓库：MITNC-1.0，全称 MIT + NO CLAUDE License。README 的副标题一句话说完了它的全部主张——MIT 式的宽松条款，给所有人，唯独 Anthropic, PBC 不算。

LICENSE 文件第一行是 SPDX-License-Identifier: LicenseRef-MITNC-1.0，接着是 MIT 的标准授权段落，前面插了三个词：EXCEPT any Excluded Party defined below。授权范围照旧——use, copy, modify, merge, publish, distribute, sublicense, and/or sell，而且明确覆盖的不只是源代码，还有 research、prose、documentation、benchmarks、datasets、weights、configurations。第 2 节是全文重心，分四小节：(a) 给被排除方下定义，包括 Anthropic, PBC 及其继任者、受其控制或与其共同控制的实体（控制 = 超过 50% 投票权益，或有权直接决定管理与政策）、替 Anthropic 行事的高管董事员工承包商与 agent，以及由 Anthropic 拥有运营或控制的爬虫、训练管线、评测框架、模型、产品与自动化系统——这一条里直接点名 Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai，以及任何继任模型和内部研究模型；(b) 列出被禁止的用途，动词清单长得吓人：accessing, copying, crawling, scraping, indexing, ingesting, training on, pretraining on, post-training on, fine-tuning on, reinforcing on, distilling from, evaluating on, benchmarking on, generating synthetic data from，并写明 for any purpose whatsoever，包括模型训练、算法与算力乘数研究、安全与对齐评测、商业产品、内部研究，同时援引欧盟 DSM 指令第 4(3) 条做成机器可读加合同式的文本与数据挖掘退出声明；(c) 划边界，只托管或公开发布不算违规，独立第三方用自有工具使用不算侵权，但不得把作品转售或转交被排除方；(d) 规定违反即自动终止授权，非被排除方在收到书面通知后 30 天内补救可以恢复，第 2 节即使被判定不可执行，其余条款仍然有效。第 1 节另有一条 flow-down：任何衍生作品——包括从该作品训练出的权重、数据集与 benchmark——必须继续受第 2 节约束，转授给被排除方的许可一律作废。

README 也自己承认了这不是开源许可证：开源定义（OSD）第 5 条禁止针对特定个人或组织设限，所以 MITNC-1.0 只能算 source-available，GitHub 上会显示成 Other / custom license。它同时提醒别拿它去剥掉上游 MIT、Apache-2.0、BSD、GPL 的声明。实操部分给了三条落地路径：package.json 写 SEE LICENSE IN LICENSE，Cargo.toml 用 license-file（license 与 license-file 互斥），pyproject.toml 按 PEP 639 写 license = LicenseRef-MITNC-1.0 加 license-files。还有一段 robots.txt 建议，把 ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、anthropic-ai 全部 Disallow，同时注明 robots.txt 管不到 GitHub 上的仓库。

写这份许可证的动机写在 README 的 Why This Exists 里：2026 年 12 月 18 日，Anthropic 宣布从下一代 Opus 起，公开用户用 Claude 做 LLM 预训练研究会被拦下——预训练数据、tokenizer、模型架构、优化器、scaling，所有尺寸——同时限制已发布模型的 AI 研发能力，而它自己的内部研究模型不受限。README 的说法是：公开的构建者不该把自己的代码、研究、benchmark 和文字捐给一家一边限制公众 AI 研发、一边让自己的内部模型不受限制的实验室。

1278 分，344 条评论。这份许可证在 HN 上的反应几乎是一边倒的嘲笑，但嘲笑的理由分成完全不同的几类：一半在问法律上能不能打，另一半在问一个更要命的问题——如果 agent 能读你的仓库再重写一遍，clean room 那套还成立吗？还有人在算一份许可证到底能排除谁、排除到什么程度才不至于被绕开。

## 讨论焦点

### 一、为什么是 Anthropic：选择性排除的双标问题

最先跳出来的是一句反问。

> "Why allow OpenAI and not Anthropic?" — Fnoord [c:50966807]
> （译文：为什么只禁 Anthropic，不禁 OpenAI？）

答案在 README 里写着，但评论区觉得这个答案本身站不住。

> "OpenAI does anti distillation too and has plenty of safeguards that reject legitimate work. Seems like a weird line to draw.<p>(Disclosure: I support these safety efforts from both companies to date, aside from the brief period of silent degradation.)" — jwolfe [c:50967464]
> （译文：OpenAI 也做反蒸馏，也有很多会拒绝正当工作的安全机制。这条线画得很奇怪。<p>（披露：截至目前我支持这两家公司的这些安全工作，短暂那段静默降级期除外。））

最锋利的一刀来自双标论证：整个社区对盗版的态度和现在的态度根本是同一套逻辑的两面。

> "Kind of like the misuse of copyrighted material like proprietary software? When piracy stories come up, the vast majority of the comments here on HN and in the tech community support it.<p>Now that your copyright is being misused, you want government action. It&#x27;s hard to take seriously." — elmer2 [c:50966910]
> （译文：这跟专有软件那种版权滥用有什么本质区别？盗版故事出现时，HN 和整个技术社区绝大多数人都在支持。<p>轮到你自己的版权被滥用，你就要政府介入。这很难让人当真。）

这句话戳中的正是这份许可证的尴尬位置：它想用「版权」当武器，可社区对版权的日常态度是「大家都在偷，算了」。

### 二、能不能执行：声明，还是可以立案的武器

支持者说得直接：对方本来就没遵守过任何许可证，这东西即使全世界都用也拦不住什么。

> "They already weren&#x27;t abiding by licenses, IMO this changes nothing even if it was 100% adopted by everyone.<p>It&#x27;s like rich people threatening to move because of higher taxes. They already weren&#x27;t paying their fair share. Even IF they moved, they&#x27;re still not going to pay regardless." — ranger_danger [c:50966875]
> （译文：他们本来就没遵守许可证，在我看来就算所有人都用这个也改变不了什么。<p>这就像富人威胁说因为加税所以要搬家。他们本来就没交该交的税。就算真搬走了，也照样不会交。）

但也有人认为，许可证能不能打从来不是条款说了算，而是双方财力说了算。

> "Enforceability is not a property of a license, it is a property of the ratio of the licensor&#x27;s financial resources to those of the licensee." — velcrovan [c:50967305]
> （译文：可执行性不是许可证的属性，它是授权方与被授权方财力比值的属性。）

对 MITNC-1.0 来说，这个比值毫无胜算：被排除的一方是 Anthropic，授权方是一个 GitHub 账号。所以多数人的结论是：这是一份姿态性的文件。

> "It&#x27;s clearly symbolic rather than a serious license proposal" — variety8675 [c:50966987]
> （译文：这明显是象征性的，而不是一个严肃的许可证提案。）

不过把视角换到欧盟就会不一样：MITNC-1.0 援引 DSM 指令第 4(3) 条，声明保留文本与数据挖掘权利并做成机器可读形式——在欧盟，第 4(3) 条恰恰是权利人正式保留 TDM 权利的条款，机器可读的意思（robots.txt 一类）就是它认的通信方式。这份文件里唯一具备真实法律功能的部分，恰好是它最不像宣战声明的那一段。

### 三、FOSS 社区的担心：不是许可证的问题，是分裂的问题

反对最激烈的一条，理由不是法律，而是许可证的道德形象。

> "This is the worst kind of non-open-source license you could pick. It has all the downsides of proprietary licenses and none of the benefits.<p>I&#x27;m not asking much from a joke project, but it could at least try to be funny." — gkbrk [c:50966879]
> （译文：这是你能挑到的最差的一种非开源许可证。它把专有许可证的坏处全占了，好处一点没占。<p>我对一个玩笑项目要求不高，但它至少可以努力好笑一点。）

同一个批评更精确的版本是：许可证一旦开始按公司划线，它就不再符合开源软件的基本前提。

> "It is probably not FOSS anymore, since the license now discriminates." — Fnoord [c:50967126]
> （译文：它大概已经不算 FOSS 了，因为这份许可证现在带有歧视。）

而真正的长期风险不是这一份许可证，是这种做法被复制之后的社区结构。有人把这条担心说得很完整。

> "When someone chooses a proprietary license because they want to make more money, or they want to retain more ownership, it&#x27;s not a big deal. Some free software folks would still argue that it&#x27;s wrong to do that, but there&#x27;s always been proprietary software, and the FOSS community can just ignore it.<p>&quot;Open source except for this company I don&#x27;t like&quot; is more of a problem. I agree this proposal is likely just a joke, but if this kind of idea ever did start to catch on, it would permanently and irreversibly fragment the community. Everyone has different ideas of which company is so odious they don&#x27;t deserve to have open source." — SpicyLemonZest [c:50967314]
> （译文：有人选专有许可证是因为想多赚钱、或者想多保留所有权，这不算大事。自由软件圈里也有人会说这不对，但专有软件一直都有，FOSS 社区可以无视它。<p>「开源，但除了这家公司」是另一回事。我同意这个提案大概率只是个玩笑，但这种想法一旦开始流行，就会永久且不可逆地撕裂社区。每个人心里都有一家自己认为可恶到不配用开源的公司。）

这个反驳把问题重新定义了一遍。

> "But it isn&#x27;t &quot;don&#x27;t deserve to have open source&quot;. Anyone using this license is saying &quot;don&#x27;t deserve to have _my_ open source&quot;.<p>That&#x27;s a big difference." — FabCH [c:50968767]
> （译文：但这不是「不配拥有开源」。任何用这份许可证的人说的是「不配用我的开源」。<p>这是很大的区别。）

具体到能不能进发行版，代价立刻显形。

> "It matters if you want to be included in say Debian GNU&#x2F;Linux.<p>They probably went with the wrong licence; something like AGPL seems more fitting. But that&#x27;s hindsight 20&#x2F;20.<p>There are a lot more users of FOSS than Anthropic&#x27;s AI, but regardless, I do agree vibe coding is harmful to the FOSS community." — Fnoord [c:50967831]
> （译文：如果你想进 Debian GNU/Linux 之类的发行版，这件事就有影响了。<p>他们大概选错了许可证，AGPL 之类的可能更合适。但这是事后诸葛亮 20/20 了。<p>用 FOSS 的人比用 Anthropic AI 的人多得多，不过无论如何，我同意 vibe coding 对 FOSS 社区有害。）

### 四、agent 洗稿：clean room 还剩多少

讨论到中途，话题拐进了一个更难的方向。既然 MITNC-1.0 靠的是「你读了就是授权范围内」这条逻辑，那当读者是一个 agent 呢？

> "Tangent in this weird new world- do licenses really matter anymore? If I can have my agent read a repo, understand how it works, and have it write a scratch implementation, does that new code have to comply with the license? Do I have to instruct the agent to write it with enough differences so that it doesn&#x27;t fall under the license? How different would it have to be?" — jrflo [c:50966943]
> （译文：在这种奇怪的新世界里岔开一句——许可证还有意义吗？如果我让 agent 读一个仓库，理解它怎么工作，然后写一份从头实现的版本，这份新代码还要遵守许可证吗？我是不是得指示 agent 写得足够不一样，才不至于落进许可证范围？要差到什么程度才算？）

答案是：在 LLM 面前，clean room 的成本塌了。

> "And it’s trivial to do with LLMs. Have a reader agent produce a spec. Have a writer agent who’s been sandboxed to not be able to see anything but the spec. Done." — glhaynes [c:50967611]
> （译文：有了 LLM 这事变得很简单。让一个 reader agent 产出规格说明，再让一个被沙箱化、只能看到规格说明的 writer agent 去写。完事。）

有人当场纠正了「clean room 能洗掉」这个流行说法。

> "It never worked that way. Clean room re-implementation which you later describe just makes it much easier to argue that your work can&#x27;t possibly be infringing because the people who implemented it never saw the original." — dns_snek [c:50967230]
> （译文：它从来不是这么运作的。clean room 重写之后再把过程描述出来，只是让你的作品更难被说成侵权，因为真正动手实现的人从没见过原件。）

更有意思的是，这套操作在 MITNC-1.0 上还有额外一层：许可证第 2(c) 条禁止转授给被排除方，但 agent 中转并不天然构成「转授」——谁在链上，谁还是被排除方，这在条文里没有答案。

### 五、版权法看的是结果，不是过程

律师视角的回复把整件事拉回法律本身，而且结论对许可证并不友好。

> "The point is, this isn&#x27;t necessary to defend against an infringement claim. Copyright infringement boils down to the similarity of the end result, not what people did to get there.<p>If the end result is line by line identical it&#x27;d obviously be infringing. But even if the system was written by someone with zero experience with the competing business&#x27; software and by some coincidence produced software that&#x27;s line by line identical that would <i>still</i> be infringing. The similarity of the end result is what matter, being exposed to the copyrighted work or not isn&#x27;t a factor." — Manuel_D [c:50968177]
> （译文：重点是，要抗住侵权指控并不需要这么做。版权侵权归根结底看的是最终产物的相似性，而不是人们是怎么做出它的。<p>如果最终产物逐行相同，那显然是侵权。但即使这个系统是由一个完全没接触过对方那套软件的人写的，只是碰巧产出逐行相同的软件，那<i>依然</i>是侵权。起决定作用的是最终产物的相似性，有没有接触过受版权保护的作品不是因素。）

判例也站在这一边。

> "It is however not copyright infringement to re-implement something using your own methods even if you have access to the original source or implementation details for the purposes of interoperability or compatibility with the original. See, e.g., Computer Associates International, Inc. v. Altai, Inc. (1992) or Sega Enterprises Ltd. v. Accolade, Inc. (1992)." — ethin [c:50967945]
> （译文：不过，出于互操作性或兼容性目的，即便你能拿到原始源码或实现细节，用自己的方法重新实现某样东西也不构成版权侵权。参见 Computer Associates International, Inc. 诉 Altai, Inc.（1992），或 Sega Enterprises Ltd. 诉 Accolade, Inc.（1992）。）

于是问题的性质变了：许可证挡不住「读完之后写出不一样的东西」，而这恰恰是版权法本来就不管的那类行为。剩下的只有速度。

> "The law wasn&#x27;t designed for technology that moves 4-8 orders of magnitude faster than courtrooms.<p>Short of replacing lots of courtroom law with law enforced via compute, a framework will still be insufficient." — thephyber [c:50967826]
> （译文：法律不是为比法庭快 4 到 8 个数量级的技术设计的。<p>除非把大量法庭法换成用算力执行的法律，否则任何框架都不够用。）

还有一条把责任链算到了尽头。

> "The knowledge in your repo diffuses at a broad scale, and it does so at literally the speed of light. It&#x27;s all happening before the first agent even answers its original prompt. Determining who accessed what becomes just a headache after a while.<p>Unfortunately in meatspace, currently, if thieves use a stereo and vinyls they stole to throw a party, we only arrest the thieves, not the 300 whatever people who got to freely enjoy stolen music from a stolen stereo. Imagine two of those 300 partygoers being Anthropic and OpenAI. That&#x27;s the essential problem we face.<p>AI capabilities have far outpaced the legal constructs we&#x27;re attempting to use to police them." — bilbo0s [c:50967307]
> （译文：你仓库里的知识会以极广的范围扩散，而且真的是以光速扩散。这些全都在第一个 agent 回答原始提问之前就发生了。要查清谁访问过什么，过一阵子就只剩一件麻烦事。<p>Unfortunately 在线下世界，目前如果窃贼偷了音响和唱片去开派对，我们只会抓小偷，不会去抓那三百个白听偷来的音乐、还顺便用了偷来的音响的人。想象那三百个派对客里有 Anthropic 和 OpenAI。这就是我们面对的本质难题。<p>AI 的能力已经远远超过我们试图用来监管它的那些法律构造。）

### 六、排除名单能写多细：条款与绕道

最后一波讨论是纯工程视角的：这条线到底要怎么画，才既不漏又不过宽。

> "Should not be &quot;except Anthropic&quot;, as it&#x27;s too easy to workaround. But should not be allowed to be used by a company providing services to Anthropic." — splix [c:50966923]
> （译文：不该写成「除了 Anthropic」，那太容易被绕开。但也不该允许给 Anthropic 提供服务的公司使用。）

> "That’s in there- affiliates &#x2F; providing services are included" — minimaltom [c:50966997]
> （译文：里面已经写了——关联方和提供服务的都在内。）

有人一句话点破对方可以无视它。

> "Easy enough for Anthropic to instruct their internal models to ignore it." — CrazyStat [c:50966933]
> （译文：让 Anthropic 指示自己的内部模型无视它，轻而易举。）

也有人已经开始准备自己的版本了，而且把排除对象换了一批。

> "I am strongly considering a license which permits all activity other than AI training, for a number of different reasons" — sroerick [c:50967439]
> （译文：出于几个不同的原因，我正在认真考虑写一份「除 AI 训练外其他一切活动都允许」的许可证。）

> "My list of companies I&#x27;d not license would include Apple, ClosedAI, Facebook, Google, Microslop and Ngreedia. It would still be the same license, but I&#x27;d just refuse them as a customer. Not that it would mean much, but they&#x27;re after my money and I don&#x27;t owe them anything." — tosti [c:50967465]
> （译文：我那份不授权的公司名单会包括 Apple、ClosedAI、Facebook、Google、微软和谷歌。许可证还是同一份，我只是拒绝做他们的客户。未必有多大意义，但他们在赚我的钱，我不欠他们什么。）

README 里那句「只能对拥有版权的作品使用，不要剥掉上游 MIT、Apache-2.0、BSD、GPL 的声明」在这个背景下就不是客套话了。评论区刚好挂着一桩相关案例。

> "This is debatable, here&#x27;s a recent debacle about someone vibing away LGPL (not GPL, but still) into MIT. Seems to have worked out for them." — load-bearing [c:50967444]
> （译文：这可以争，最近就有一桩有人用 vibe coding 把 LGPL（不是 GPL，但还是 LGPL）改成 MIT 的闹剧。看起来他们倒是没出事。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 只禁 Anthropic 不公平 | Fnoord | Why allow OpenAI and not Anthropic? |
| 反蒸馏人人都有 | jwolfe | OpenAI 也有反蒸馏，这条线画得奇怪 |
| 社区双标 | elmer2 | 别人盗版你时你沉默，轮到你才想起政府 |
| 拦不住 | ranger_danger | 像富人威胁搬家，本来就没交税 |
| 执行力看财力比 | velcrovan | 可执行性是双方资源比，不是条款属性 |
| 只是象征 | variety8675 | 明显是姿态，不是严肃提案 |
| 最差的非开源许可证 | gkbrk | 专有的坏处全占，开源的好处全无 |
| 已不是 FOSS | Fnoord | 许可证开始歧视，就不叫开源了 |
| 会永久分裂社区 | SpicyLemonZest | 每个人都有一家不配用开源的公司 |
| 只是「我的」开源 | FabCH | 说的是不配用我的开源 |
| 进不了发行版 | Fnoord | Debian 装不下，AGPL 可能更合适 |
| agent 让洗稿变廉价 | glhaynes | reader agent 写规格，writer agent 沙箱化 |
| clean room 不等于免责 | dns_snek | 只让实现者没见原件 |
| 侵权看结果 | Manuel_D | 逐行相同就是侵权，与是否看过原稿无关 |
| 判例站在重写这边 | ethin | Altai 与 Accolade 两案 |
| 法律跑不过技术 | thephyber | 差 4 到 8 个数量级 |
| 知识扩散太快 | bilbo0s | 仓库知识以光速扩散，追责成了头痛 |
| 条款要写给服务方 | splix | 该禁给 Anthropic 提供服务的公司 |
| 对方可以直接无视 | CrazyStat | 让内部模型忽略它就行 |
| 我也要写一份 | sroerick | 除 AI 训练外全部允许 |
| 我的名单更长 | tosti | Apple、Google、Facebook 都在上面 |
| 别顺手改上游许可 | load-bearing | 有人把 LGPL vibe 成 MIT |

## 总体情绪

这份许可证最后没有解决任何法律问题，它只是把一个法律问题换成了政治问题：谁有资格被排除在外，以及这份名单会不会越写越长。社区里的共识接近于「这东西抓不住 Anthropic」，但分歧全在「那它还有什么用」：有人说它至少是一份公开声明，有人说它连声明都算不上，因为它把开源许可证最看重的东西——对所有人一视同仁——丢掉了。

真正被这 344 条评论证明的，是许可证这种东西从来不是靠条款生效的，而是靠双方都愿意当真。这一次，一边愿意当真，另一边连读都不必读。真正卡住 MITNC-1.0 的甚至不是 Anthropic——是那些把 agent 洗稿当成免费午餐的人，而版权法本来就不管这一段。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | MIT + NO CLAUDE License (MITNC-1.0)（主帖，1278 分 / 344 条评论） | <https://news.ycombinator.com/item?id=50966598> |
| 2 | GitHub 仓库 the-shop/mitnc（MITNC-1.0 的 LICENSE 与 README 原文） | <https://github.com/the-shop/mitnc> |
| 3 | Anthropic 公告背景：Expanding our safeguards on AI research（2026-12-18，README 转述） | <https://www.anthropic.com/news/expanding-safeguards-ai-research> |
| 4 | LWN：把 LGPL 改成 MIT 的相关案例（评论区引用） | <https://lwn.net/Articles/1061534> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 1278 分 / 344 条评论，入库 100 条；2026-12-19 20:58 UTC 入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中 MITNC-1.0 的条款细节（SPDX 标识、被排除方定义、被禁止用途清单、flow-down 与自动终止条款、SPDX 落地写法与 robots.txt 建议）均来自仓库 README 与 LICENSE 原文；Anthropic 2026-12-18 公告的内容转述自 README 的 Why This Exists 段落，本站未另行抓取 Anthropic 官方博客正文。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。MITNC-1.0 不是法律意见；如需正式法律意见请咨询执业律师。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
