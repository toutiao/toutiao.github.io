---
layout: post
title: >-
  Linux man-pages 维护者宣布停工：赞助从 5 家掉到 3 家，963 分热帖吵的是「谁来读 AI 写的文档」
date: 2026-12-30
hn_id: 51093501
categories: [articles]
excerpt: >-
  Alejandro Colomar 靠几家公司赞助维护 Linux man-pages 两年，赞助商从 5 家掉到 3 家、金额两年没涨，
  Google 的补丁奖励也停了，于是他宣布无限期停工。963 分、419 条评论的 HN 讨论，一半在算 AI 写一页
  man page 到底多便宜，另一半在问谁来审。
tagline: >-
  生成一页 man page 五美分，审一遍没人报价。
---

> 来源：HN 讨论主帖 [Linux man-pages are no longer maintained due to lack of funding](https://news.ycombinator.com/item?id=51093501)（2026-12-28 20:16 UTC 上线，链接贴，外链为 LWN 邮件列表存档 [Linux man-pages project maintenance](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/)；归档时 963 分 / 419 条评论）。
>
> 归档快照：主帖外链正文于 2026-12-28 22:05 UTC 抓取入库（正文 4626 字符，含邮件头与 PGP 签名段），归档评论 128 条（原始 419 条，来自 82 个不同账号），评论时间落在 2026-12-28 20:31 至 2026-12-29 13:47 UTC。列表快照记录该帖分数 313（12-28 22:06 UTC）→ 717（12-29 06:16 UTC）→ 963（12-29 17:00 UTC），评论数 143 → 344 → 427。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：同一封邮件在 Lobsters 有镜像讨论（[lo-my0gqz](https://lobste.rs/s/my0gqz)，121 分 / 40 条评论），讨论内容与主帖重叠，未并入本文。

## 原文概要

主帖没有正文，链接过去的是 LWN 邮件列表存档里的一封公开信。作者 Alejandro Colomar，发件地址 `alx+linux-man@kernel.org`，主题 "Linux man-pages project maintenance"，时间是 2026-12-25 01:08:42 +0100，收件人是 linux-man 与 shadow 两个列表，抄送 libc-alpha、linux-kernel 和 lwn.net，末尾附了 PGP 签名。他自述过去两年靠几家公司签下的赞助协议维护 Linux man-pages 项目，这笔赞助是接在他此前那篇 LWN 报道（Articles/989215）之后谈成的。

信里关于钱的三句话是全文的骨架。第一句：这笔赞助一开始就是他提议金额的低位，理由是「公司当时没时间腾出手去找更多的钱」，而且本来就打算以后加码——结果是钱没加码，通胀也没停在原地。第二句：赞助商从 5 家掉到 3 家，总额已经明显低于合理水平。第三句：续约流程本身要耗掉好几个月，而他不确定明年还能不能续上。

另一笔收入同时也没了。他此前还从 Google 的开源补丁奖励计划拿钱，用于提升 shadow 项目的安全性，现在这笔也没了，原因是 Google 不再认为这个项目属于该计划的范围。他还点名说，The Sovereign Tech Agency 等机构至今没有回应他的赞助请求；Linux Foundation 本身从来不是赞助方，只是帮着对接了赞助商。结论写得很直接——「抱歉，我再也无法在经济上维持这份工作了，将无限期停止维护 man-pages 项目和 shadow 项目」，然后照旧再问一遍有没有公司愿意资助，落款是 "Merry Christmas! Alex"。

被停掉的这份活到底有多大？评论者 htfy96 从 man-pages 仓库的 git log 里统计了 2026 年的提交分布：man pages 一栏是 Alejandro 397 次、其他人 285 次，合计 682，他一个人占 58%；Infra 一栏是 196 比 2，198 次提交里 99% 出自他手；把两类都碰到的提交剔掉之后，唯一提交是 587 比 285、合计 872，67% 是他一个人。这套手册本身是 Linux 内核与 glibc 的接口文档——`open(2)`、`malloc(3)`、`epoll` 之类的东西，kernel.org 上还挂着一份「缺失页面」清单。评论者 fao_ 举了个具体例子：2020 到 2021 年他发现 ext4 在某些情况下使用扩展属性会返回一个错误码，这个「未被文档化的内核行为」最后正是靠 man-pages 项目改文档修掉的。

HN 这边的帖子在不到 19 小时里从 313 分涨到 963 分，评论从 143 条涨到 427 条。讨论几乎是立刻分成两半：一半在算 AI 生成 man page 的成本——有人报出「不到 5 美分」，有人报出「20 美元的 dot 就能排几百个 agent」；另一半在追问谁来校对。中间还夹着一层更细的技术分歧：man page 到底承诺什么。

## 讨论焦点

### 一、先把账算清楚：谁在为文档付钱

维护者本人在信里已经把数字摆出来了，评论区补充的则是另一层——为什么这笔钱一直摆不平。

> "This is why open source does not work in the AI age for small maintainers. Not even the Linux Foundation wants to fund him.<br>The majority of the donations in the millions of dollars goes to the largest few, including FSF, Linux and the big established foundations (KDE, GNOME, etc).<br>Did you really think that the leaders of these foundations made money from code for free? (They never did.)" — rvz [c:51093925]
> （这就是开源在 AI 时代对小维护者不起作用的原因。连 Linux Foundation 都不想资助他。数百万美元级别的捐款大部分流向最大的那几家——FSF、Linux 和那些成熟基金会（KDE、GNOME 等）。你还以为这些基金会的领导人靠写代码免费赚钱？他们从来不靠这个。）

rvz 的判断里最硬的一句是括号里的那句反问：基金会不是慈善机构，捐款是按流量分配的，不是按需要分配的。一个人的 man-pages 项目在捐款池里的位置，可想而之。

> "Or as the maintainer just said, lack of funding.<br>Just like everything else in &quot;open source&quot; don&#x27;t expect to get paid for it." — rvz [c:51094504]
> （或者像维护者自己说的那样，缺钱。开源里的其他东西也一样，别指望能拿到报酬。）

> "Synonymous really, &quot;no one is choosing to do this for free and no one is choosing to pay (enough) for anyone else to do it&quot;." — gpm [c:51095058]
> （其实是同一句话，「没人愿意免费干这个，也没人愿意花钱请别人干这个」。）

这三条评论的共同点是都不把 man-pages 当成个案。它们把维护者的决定翻译成一个结构性事实：文档是典型的「没人自愿做、也没人愿意付费」的工作。内核有「不给钱就不合并」的合并压力，还有专门的基金养着维护者；文档两样都没有——man-pages 不在任何基金会的常规预算里，也没有任何机制能对它的用户施加压力。

### 二、AI 写一页 man page 多少钱：五美分、二十美元，和几百万次请求

讨论里最先冲出来的两个数字都极端。

> "you can pretty much take the source code of any tool and have it generate a man page at this point, and it probably cost less than $0.05 to do that.  you could probably run such a tool against the whole Linux source tree and all of its tools for less than a few dollars and have it done in a few hours.<p>I&#x27;m not talking about vibe coding man pages.  I&#x27;m talking about taking the state of a man page as it exists on disk and then inferring the current state of the source code with the same style of the man page and making adjustments in the same style of the man page as the man page currently exists if it needs adjustments based on the same writing style, based on changes in the source code." — jijji [c:51093810]
> （到今天，拿任何一个工具的源码让模型生成一页 man page 基本是可行的，成本可能不到 5 美分。你可以拿这样的工具跑遍整个 Linux 源码树和它的所有工具，花不到几美元、几小时就能做完。我说的不是 vibe coding 式的 man page，而是把磁盘上现有的 man page 当作模板，推断源码的当前状态，然后用 man page 原有的风格、按原有写法做相应修改。）

注意 jijji 特意排除了「vibe coding」这个说法：他的方案不是让模型自由发挥写文档，而是让模型在一个已经存在的文档风格里做差分修改——把「写」变成「改」。这是整场讨论里技术含量最高的一个提法，也是最接近实际可迁移流程的一个。

> "A $20 &quot;dot&quot; from codex can literally schedule hundreds of agents to work on all the man pages every month and find missing features from the latest versions of all releases and commit and publish." — throwitaway222 [c:51093752]
> （20 美元的 codex dot 就能排上几百个 agent，每个月把所有 man page 扫一遍，从各个最新版本里找出缺失的功能，然后提交并发布。）

两个数字放在一起，生成侧的账单看起来几乎可以忽略。反对的声音立刻接上来，而且指出的都不是质量，而是分工。

> "Who do you propose goes through all these generated man pages and validates them afterwards? Or are you just proposing to throw AI at the problem without any thought to the quality of the output for the end user?" — mktemp-d [c:51093847]
> （你打算让谁把生成出来的这些 man page 全部过一遍做验证？还是说你只是想把 AI 扔到这个问题上，根本没考虑最终用户拿到手的质量？）

> "Are you volunteering to be the hero that not only pays that but spends their free time reviewing all the output and making sure everything there-in is complete, accurate, and precise? Or do you expect that you simply saying it is easy means someone will go and draw the owl for us?" — dspillett [c:51093852]
> （你打算当那个英雄吗——不只是掏钱，还得用业余时间逐条审完所有输出，确认内容完整、准确、精确？还是说你只要说一句「这很容易」，就会有人替我们把猫画出来？）

这两条把成本问题从「生成」挪到了「校对」。dspillett 那句「draw the owl」用的是一个更老的说法：全天下最会讲该怎么画猫的人，通常不画猫。在文档这件事上，画猫的是维护者，猫画完还得有人挑错——而校对一篇 man page 需要的恰恰是「知道这个函数本来应该怎么用」的知识，那是维护者的知识，不是模型的。

### 三、man page 承诺的是「意图」，不是「实现」

这条线是整场讨论里最有价值的一段，也是最容易被「让 AI 写文档」这句话盖过去的一段。

> "No, you can&#x27;t. A good man page tells you what promises the author&#x2F;project intends to make, not what the current implementation happens to permit." — mort96 [c:51093894]
> （做不到。一份好的 man page 告诉你的是作者／项目打算做出的承诺，而不是当前实现碰巧允许了什么。）

这是对「让模型对着源码重写一遍 man page」最直接的反驳：源码只能告诉你实现现在是什么样，而 man page 的读者要的是「作者承诺它应该是什么样」。前者是事实，后者是契约，两者不能互相替换。

> "It is true that models can infer much of the former from the latter, but not all of it.<p>The point of (good) docs is not to describe how a system works in detail, it is to help the reader construct a mental model of the system which matches that of the system&#x27;s designers, so that they can reason about the system correctly." — corndoge [c:51094214]
> （模型确实能从实现里推断出相当一部分承诺，但推断不出全部。好的文档的重点不是详细描述系统怎么工作，而是帮助读者建立一个与设计者一致的心智模型，从而能正确地推理这个系统。）

corndoge 接着把文档分成两类，给出了这场讨论里最干脆的分工判断。

> "Reference documentation, which is a translation of code to prose - solved problem, LLMs can do it. Expository writing as defined above - frontier models are terrible at it." — corndoge [c:51094214]
> （参考文档，也就是把代码翻译成散文，这是已解决的问题，LLM 能做。上面那种说明文写作，前沿模型做得很差。）

按这个切分，AI 能接手的其实是 man-pages 里占比最小的那部分——参数表、返回值列表、错误码枚举；而 man page 真正贵的那部分，是「这个函数为什么存在、边界在哪、什么时候别用它」。

还有一个角度更实际：过期的文档即使不准确，仍然携带信息。

> "If the documentation says that the program has option foo it was last updated for version 3, and I&#x27;m using version 5 and I don&#x27;t have option foo, that still tells me that there at least used to be such an option and thereby hints that it might merely have been moved or renamed or something. If AI writes docs that describe option foo... I know nothing. Maybe it should exist. Maybe it did exist. Maybe the machine made it up ex nihilo" — yjftsjthsd-h [c:51094837]
> （如果文档说程序有 foo 这个选项，而它最后一次更新是针对 3 版的，我用的是 5 版却没有 foo，这至少告诉我曾经有过这个选项，暗示它可能只是挪了位置或改了名。要是 AI 写出一篇描述 foo -option 的文档……我什么都不知道。它也许该存在，也许曾经存在，也许机器是凭空捏造的。）

人写的旧文档是一个可以被证伪的信号（文档说有，程序没有 → 说明它改名了），AI 写的文档则可能是一个不可证伪的信号（文档说有，程序没有 → 谁知道呢）。这条区分在 man page 这种「一个选项一个选项地对照」的场景里代价很大。

### 四、「不是人写还是 LLM 写，而是 LLM 还是什么都没有」

支持让模型接手的一派很快把问题改写了。

> "Vibe-maintained docs are as good (and likely better) than meticulously maintained ones. But that’s beside the point. They’re much better than unmaintained ones. For API docs and similar it should be very low risk.<br>This isn’t a choice between human maintenance or LLMs. It’s a choice between LLMs or nothing. It’s the same for most software now. It’s only created because you can vibecode it. You could choose not to but that doesn’t materialize the human written alternative." — alkonaut [c:51093965]
> （vibe 维护的文档和精心维护的文档一样好，很可能还好一点。但这不重要——它们比没人维护的文档好太多了。对 API 文档这类东西，风险应该很低。这不是「人工维护还是 LLM」的选择，而是「LLM 还是什么都没有」的选择。现在大多数软件都是这样，只是因为你能 vibe code 才有机会做。你当然可以选择不做，但那并不会让「人工写的替代品」自动出现。）

这是整场讨论的转折点：一旦把基准从「写得好不好」换成「有没有」，AI 几乎必赢——前提是 man-pages 真的会就此停摆。

反对的一派攻击的正是这个偷换。

> "Hell no. Documentation is one of the things AI is <i>worst</i> at. Opus&#x2F;Astra have no idea what&#x27;s actually important and what&#x27;s not, and will overdocument everything as a result." — mjr00 [c:51094046]
> （当然不是。文档恰恰是 AI 最不擅长的东西之一。Opus／Astra 根本不知道什么才重要、什么不重要，结果就是把一切都写一遍。）

mjr00 用的是「重要性判断」这个模型做不到的维度：同一个 API 的参数说明，值不值得写、写到多细、哪些该放进 SEE ALSO 而不是正文，这些都需要对使用场景的判断，而判断需要有人真的用过。

> "It&#x27;s a choice between accurate but out-of-date docs, and docs where the accuracy can&#x27;t be completely trusted no matter how old or stable the topic." — jdiff [c:51094022]
> （这就是在「准确但过时的文档」和「不论内容多老多稳定，其准确性都无法完全信任的文档」之间做选择。）

另一个角度的补充更朴素：文档的读者本来就不指望它是最新的。

> "I found them quite good, and very useful.  From when I started with UNIX in the mid 90s until now, they have always been great." — lokar [c:51094796]
> （我一直觉得 man page 相当好、相当有用。从我 90 年代中期开始用 UNIX 到现在，它们一直都很棒。）

这句话解释了为什么维护者能靠赞助撑两年：man page 的实际价值来自它「在旧版本里也可信」这一特性，而这恰恰是模型生成的文档最不具备的。

### 五、谁来读 AI 写出来的东西

如果生成侧的成本降到五美分，那么讨论的重量就全部压到了审阅侧。

> "Technical writing, particularly documentation writing (or engineering), as a role was hit the hardest by AI. Like most people I know in the industry were laid off and are having a hard time getting a job. All of them made a hard pivot to put a roof over their head.<p>It is a fairly new thread, and a bunch of folks have already commented, &quot;AI can do this.&quot;<p>My point is not pro-AI or anti-AI but a reality. If for-profit companies are laying off documentation engineers, the issue is what happens to open source organizations. Should they embrace AI similarly when there is a clear &quot;cost to benefit&quot; advantage here?<p>Even if we say AI can do this, someone should read what AI has written. Now who is that someone? And why should document review be their full-time job?" — wqtz [c:51094010]
> （技术写作，特别是文档写作（或者文档工程）这个岗位，是被 AI 打击得最狠的。我认识的行业里大多数人都被裁了，找工作很困难。他们全都转向去做别的来养家糊口。这是个挺新的帖子，已经有不少人在下面说「AI 能干这个」。我不是站 AI 也不是反 AI，只是陈述现实：如果营利性公司正在裁文档工程师，问题就变成了开源组织会怎么样。在有明确成本收益优势的情况下，开源组织是不是也该照样拥抱 AI？就算我们承认 AI 能做，也得有人读 AI 写出来的东西。这个人是谁？为什么审阅文档应该是他的全职工作？）

wqtz 描述的场景有点吊诡：专业文档工程师正在被市场清退，于是「谁来审」这个问题的答案，看起来只能是那些刚刚因为 AI 而丢掉工作的写作者——但他们正是最需要工作的人。

> "If all you&#x27;re going to offer me is raw agent output anyway, I&#x27;d rather you just give me the raw sources that you sicced your LLM on and let me ask my own questions of it directly. At least then I know the quality of the prompt and the relative strengths and weaknesses of the model, and I can ask it follow up questions when something feels off.<p>And this also has the benefit of not persisting misleading hallucinations into the repo as permanent, incorrect signposts. Keep slop within a single chat!" — demosthanos [c:51094357]
> （反正你给我的都是 agent 的原始输出，那我更希望你把原始材料给我——就是你喂给 LLM 的那些源码——让我自己去问它。这样至少我知道 prompt 的质量、模型的强弱在哪，遇到不对劲的地方还能追问。而且这样还有个好处：不会把误导性的幻觉固化进仓库，变成永久的错误路标。把垃圾留在一次对话里就好。）

「Keep slop within a single chat」是这个帖子被低估的一句：在人写的文档里，一次幻觉是一个可以被人发现并修掉的错误；在自动生成并提交的文档里，一次幻觉会变成下一个读者的错误前提。

> "People who are responsible and accountable.<p>If you&#x27;re doing something that doesn&#x27;t matter, is not relevant, has no responsibility and no accountability involved, and ultimately has no consequences, then sure, no need to review." — oneplane [c:51094034]
> （那些既负责又被追责的人。如果你做的事不重要、不相关、没有责任和问责、最终也不会产生后果，那当然不需要审。）

这条把「审阅」从质量问题变成了责任问题：man page 里错一个语义，代价可能是别人照着写出了错误的系统。这条标准被普遍接受之后，讨论就从「AI 能不能写文档」滑向了「AI 能不能替代掉那 58% 的提交」。

> "Care to share some example? Or even what the &quot;right prompt&quot; is? Every time I see AI evangelists saying how it is good if you just use the latest model &#x2F; the right prompt &#x2F; mcp &#x2F; skills &#x2F; etc there is never anything to back that claim up with." — VorpalWay [c:51094743]
> （能举个具体例子吗？或者「正确的 prompt」到底是什么？每次看到 AI 布道者说只要用最新模型／正确 prompt／mcp／skills 之类的东西就行，从来没有见过任何证据支撑这种说法。到目前为止我看到的都是典型的 AI 词条沙拉（公平地说，它有几种不同的、都很糟的形态）。）

### 六、验证路线：fuzz、property testing 和形式化验证

如果文档不能靠人读，那就靠机器读——这条线给出了本帖少有的具体工程方案。

> "Get deep into testing frameworks, make it fuzz everything, add property testing. Hell, burn some tokens having it formally verified. Run the suites after every change. Have multiple different LLM models review the tests, coverage and do fuzzing rounds constantly in the background. You&#x27;ll end up with some fairly robust applications." — cyberpunk [c:51094933]
> （深入测试框架，把一切都 fuzz 起来，加上 property testing。干脆烧 token 去做形式化验证。每次改动都跑测试套件。让多个不同的 LLM 模型在后台持续审查测试与覆盖率、反复跑 fuzz。这样你最后会得到相当稳健的应用。）

把「文档是否正确」类比成「代码是否正确」，于是可以用代码工程的那套验证装置来对付它：差分测试、属性测试、交叉模型审阅、多轮 fuzz。cyberpunk 谈的是应用而非 man page，但方法可以平移——比如让模型从源码生成 man page，再让另一个模型从 man page 反向推导行为，两边对不上就报错。

反对意见则指出这套办法的前提根本不成立。

> "How will you know that the tests are testing the correct things without reading them? I am not following how this allows you to stop reading code. For example, in the course of my own work I frequently encounter AI written tests which are totally unnecessary and test obvious system invariants while leaving more complex cases untested." — corndoge [c:51095416]
> （不读测试，你怎么会知道测试测的是正确的东西？我不太明白这怎么就能让你不用读代码了。举例说，我自己的工作里经常碰到 AI 写的测试：完全没必要，测的是显而易见的系统不变量，却把更复杂的分支漏掉了。）

这是同一个问题在代码侧的重演：验证装置本身也需要被验证，而验证装置的质量又落回人的阅读。

> "As long as people can go to jail, or lose their home due to financial loss, or endure pain because of the code they write, they will be very interested in the output. I speak for myself though. When the stakes are low, less review. When the stakes are high, lots of review. Blaming a broken thing on a machine doesn&#x27;t save you." — jbs789 [c:51094213]
> （只要人还可能坐牢、可能因为经济损失赔掉房子、可能因为自己写的代码承受痛苦，他们就会对输出非常上心。这是我个人的说法。风险低的时候，少审；风险高的时候，多审。把出了毛病的东西怪到机器头上，救不了你。）

jbs789 给出的判据是「利害」而不是「文档质量」：man page 里 `open(2)` 的参数说明写错，读代码的人就可能按错的顺序传参，一段本来正确的脚本就此跑偏。文档的分量取决于它写的东西有多危险，而不是它好不好读。

### 七、格式与文风的下一站

讨论的后半段开始处理更具体的形态问题。

> "I&#x27;m surprised nobody has reinvented &quot;man&quot; using Markdown files and some sort of strucured format for LLMs to read. Some sort of manmcp." — trollied [c:51093880]
> （我有点惊讶居然没人用 Markdown 加某种结构化格式重造一遍 man，好让 LLM 读。某种 manmcp 之类的东西。）

> "I&#x27;m more interested in making a &quot;man pages, but dynamic and crowdsourced&quot;. Like the way PHP.net library docs had user comments at the bottom that filled in the gaps of the official documentation and sometimes provided innovative suggestions and better boilerplate examples." — thephyber [c:51094125]
> （我更感兴趣做一种「动态且众包的 man page」。就像 PHP.net 的库文档那样，底部挂用户评论，用来补官方文档的缺口，有时还能给出更好的用法建议和更贴切的示例。）

thephyber 提的其实是另一种分工：官方文档负责承诺，社区评论负责补真实用法。这正好绕开了「谁来审」的问题——审的人变成用的人，而用的人的修正有天然的核实机制。

至于怎么把模型生成的文字变得可读，讨论里的共识比想象中具体。

> "ASD-STE100 (and this skill) dictates &quot;Active voice&quot;. Forced active voice is a HUGE creator of bizarre phrasings... not that agents need a skill to make them do this, as training and a lot of the system prompts from the harnesses give the same guidance." — clhodapp [c:51095821]
> （ASD-STE100（还有那个 skill）规定用主动语态。强制主动语态会大量制造出奇怪的句子……倒不是 agent 非要靠 skill 才会这样，训练数据和很多 harness 的系统提示里本来就有同样的指导。）

> "However, the sheer verbosity of AI, and LLMs in general, make simple topics documented by AI full of extra and unnecessary verbiage.<p>Sometimes, simple topics are made complex by the way most AI models will document x software." — gmmachine [c:51097647]
> （不过 AI——以及大模型整体——那种冗长，会让简单话题的 AI 文档塞满多余又没必要的废话。有时候，简单的话题是被大多数模型写软件文档的方式给弄复杂了。）

这两条合起来是同一件事的两面：让模型写文档时，格式规范（主动语态、禁止 mannered prose）能解决一半问题，但解决不了「简单问题被写成三层」这件事——后者是模型默认的展开冲动，靠改 prompt 只能缓解，不能消除。

至于格式本身，倒是有人明确表示不必为此折腾——OpenBSD 的 mandoc 就走的是另一条路。

> "Instead of using a generic typesetting markup like troff, it uses a manpage-specific one." — enriquto [c:51094047]
> （mandoc 不用 troff 那种通用排版标记，而是用专门为 man page 设计的标记。）

enriquto 这条说的是：man 格式的问题不是格式本身，而是没人用对工具。这与前面的判断可以拼起来——如果 man page 真要交给模型维护，可能需要的不是重造格式，而是给现有格式配一个差分更新器（jijji 的方案）加一个验证器（cyberpunk 的方案）。另有评论者提到 AsciiDoc 内置了 manpage doctype、Asciidoctor 能直接转出 groff 格式的 man page，也有人把 Markdown 当作规范源再用 lowdown 转回 roff——两条路都是在现有格式旁边加一层转换，而不是替换格式本身。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 开源在 AI 时代养不住小维护者 | rvz | 数百万美元捐款流向最大的那几家 |
| 别指望开源给你报酬 | rvz | 其他项目也一样，缺钱才是常态 |
| 没人自愿干，也没人为它付钱 | gpm | 一句话概括整个开源维护困境 |
| 一页 man page 不到 5 美分 | jijji | 模型可以按原有风格做差分修改 |
| 20 美元能排几百个 agent | throwitaway222 | 每月扫一遍所有 man page 并提交 |
| 生成便宜，审阅才贵 | mktemp-d | 谁去验证这些生成出来的页面 |
| 总得有人当那个英雄 | dspillett | 掏钱的和花时间审的是同一个人 |
| man page 写的是承诺不是实现 | mort96 | 源码只说现在碰巧允许什么 |
| 设计与实现不是一回事 | corndoge | 目标是让读者建立与设计者一致的心智模型 |
| 参考文档 LLM 能做，说明文不行 | corndoge | 翻译代码可以，讲解契约不行 |
| 旧文档至少有信息量 | yjftsjthsd-h | 至少说明那个选项曾经存在 |
| 不是人写还是 LLM，而是 LLM 还是没有 | alkonaut | 没人维护的文档比 vibe 文档更差 |
| 文档是 AI 最不擅长的活 | mjr00 | 模型不知道什么重要，只会全都写一遍 |
| 过期但准确 vs 新但不可信 | jdiff | 只有一种糟糕的文档 |
| man page 一直都好 | lokar | 从 90 年代用 UNIX 到现在 |
| 文档岗位被 AI 打掉最多 | wqtz | 供体和审阅人都得重新找 |
| 别把幻觉固化进仓库 | demosthanos | 把 slop 留在一次对话里 |
| 审阅取决于利害 | jbs789 | 风险低就少审，风险高就多审 |
| 验证装置本身也要被验证 | corndoge | 不读测试就不知道测试测对了没有 |
| 用 fuzz 和形式化验证顶上 | cyberpunk | 烧 token 换稳健 |
| 格式不用重造 | enriquto | mandoc 已有专用标记 |
| 文风可以靠规则修 | clhodapp | 强制主动语态会造出怪句子 |
| 简单问题被写复杂 | gmmachine | 冗长是模型的默认展开冲动 |

## 总体情绪

这场讨论的底色是一种很具体的无力感：主帖讲的是一个钱的问题，评论区几乎迅速变成了一个技术问题。维护者要的是有人付钱，评论区给出的是「让模型来写」，而模型把要写的东西写了之后，没人回答谁来读。两条线中间隔着的，正是那 58% 到 67% 的提交背后那些没有被写进任何文档的判断——什么时候该写、写到多细、哪些行为其实是 bug 而不是承诺。

有意思的是，评论区对「AI 能不能写文档」的争辩，比对「谁来付钱」的争辩更激烈。因为「谁付钱」只有一个答案（赞助），而「谁来读」牵出的问题更麻烦：如果审阅的成本不降，AI 并没有真正降低 man-pages 的总成本，只是把成本从写作者转移到了一个没有被定义的角色上；那个角色要么是刚被 AI 挤出岗位的文档工程师，要么是同样无偿的社区成员。jbs789 那条判据最后给出了这场讨论唯一可操作的尺度——按利害分配审阅力度——但它同时也说明：在 man page 这种文档里，读者是别人的生产环境的一部分，所以审阅力度根本降不下来。

所以这场讨论留下的不是方案，而是一个更精确的问题。生成一页 man page 的边际成本已经降到五美分，审阅它的边际成本还停在「找一个既懂内核、又愿意无偿花时间的人」——这个价目表上缺的不是模型能力，是那笔一直没人愿意付的赞助费。man-pages 这次停工，不是因为文档写不动了：这条链路上愿意收钱的只有三五家公司，愿意写的只有一个人，中间的审阅一环始终没人来报价。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Linux man-pages are no longer maintained due to lack of funding（HN 主帖，963 分 / 419 条评论） | <https://news.ycombinator.com/item?id=51093501> |
| 2 | Linux man-pages project maintenance（Alejandro Colomar 致 linux-man / shadow 列表的公开信，2026-12-25） | <https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/> |
| 3 | 同一封邮件的 Lobsters 镜像讨论（121 分 / 40 条评论，未并入本文） | <https://lobste.rs/s/my0gqz> |
| 4 | Linux man-pages 官方主页（评论者引用的接口文档入口） | <https://www.kernel.org/doc/man-pages/> |
| 5 | man-pages 缺失页面清单（missing_pages.html） | <https://www.kernel.org/doc/man-pages/missing_pages.html> |
| 6 | man-pages 仓库提交日志（评论者 htfy96 的 2026 年统计来源） | <https://git.kernel.org/pub/scm/docs/man-pages/man-pages.git/log/> |
| 7 | Colomar 此前那篇 LWN 报道（赞助协议的前情） | <https://lwn.net/Articles/989215/> |
| 8 | Google 开源补丁奖励计划规则（影子项目收入中断的原因） | <https://bughunters.google.com/about/rules/open-source/patch-rewards-program-rules#open-source-patch-rewards> |
| 9 | asd-ste100-skill（讨论中被推荐的文风规则） | <https://github.com/danyuchn/asd-ste100-skill> |
| 10 | ste80-humanizer（讨论中被推荐的文风工具） | <https://github.com/Dodaios/ste80-humanizer> |
| 11 | Asciidoctor manpage 后端（讨论中提到的 man page 写作格式） | <https://docs.asciidoctor.org/asciidoctor/latest/manpage-backend/> |
| 12 | lowdown（roff 与 man / mdoc 之间的转换工具） | <https://kristaps.bsd.lv/lowdown/> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链邮件正文整理（主帖归档时 963 分 / 419 条评论，归档入库 128 条，来自 82 个不同账号，评论时间 2026-12-28 20:31 至 2026-12-29 13:47 UTC；外链邮件正文于 2026-12-28 22:05 UTC 抓取，共 4626 字符）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中提及的 2026 年提交统计（397／285、196／2、587／285）来自评论者 htfy96 从 man-pages 仓库 git log 得出的表格，本站未独立复算；man-pages 所覆盖的接口范围、缺失页面清单与 ext4 错误码的修复过程，来自评论者 fao_ 与 asveikau 的描述，属评论者说法，本站未独立核实。

邮件正文中关于赞助商数量由 5 家减至 3 家、赞助金额未上调、续约周期、Google 补丁奖励计划不再覆盖本项目、Sovereign Tech Agency 未回应赞助请求、Linux Foundation 从未作为赞助方参与等陈述，均为 Alejandro Colomar 本人在邮件中的自述，本站仅作转述，未向相关机构求证。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
