---
layout: post
title: >-
  26 年老 glibc 漏洞：一个环境变量让 su 免密码拿到 root，HN 492 分热帖吵的是「字符串该废除」
date: 2026-12-30
hn_id: 51109070
categories: [articles]
excerpt: >-
  glibc 从 1999 年起就没清理过 OUTPUT_CHARSET 这个环境变量，攻击者用 UTF-7 把译文里的 NUL 变成
  +AA，让 getopt 把译文当成 fprintf 的格式串，%n 就是写原语。Wakefield 的 AI agent 花了几美分写出
  利用代码，Debian 12 上两次里中一次。最热的讨论不是漏洞本身，而是「C 的字符串模型才是元凶」。
tagline: >-
  你以为你在选字符集，其实在替 root 写格式串。
---

> 来源：HN 讨论主帖 [A 26-year-old glibc bug that gives you root without a password](https://news.ycombinator.com/item?id=51109070)（2026-12-29 20:01 UTC 上线，链接贴，外链为 Wakefield 研究报告 [glibc local root bug, CVE-2026-136270](https://wakefield.co/research/glibc-local-privilege-escalation)；归档时 482 分 / 148 条评论，摘要写作时该帖已升至 HN 首页第一、492 分 / 168 条评论）。
>
> 归档快照：主帖外链正文于 2026-12-29 23:12 UTC 抓取入库（正文 8000 字符，归档截断在前半部分，报告全文另经原站核对）；归档评论 100 条（原始 148 条，来自 66 个不同账号），评论时间落在 2026-12-29 20:39 至 23:07 UTC。列表快照记录该帖分数 482（12-29 23:12 UTC）。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，代码块引文的换行以 `<br>` 呈现、行首缩进已去除、公告自带的行号予以保留，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：同期 HN 与 Lobsters 未见同一主题的高分讨论帖可并入。

## 原文概要

主帖标题就是结论：一个存在了 26 年的 glibc 漏洞，不需要密码就能拿到 root。外链是 Wakefield 的研究报告，作者是 Yigit Colakoglu、Toon Kling、Ozgun Kultekin、Taha Biyikli 四人，HN 上的提交者是 MrFinch。帖子 2026-12-29 20:01 UTC 上线，三小时后冲到 HN 首页第一。

起因是一次普通的测试。他们在 Debian 12 上把 `LANGUAGE` 设成 `de`、`OUTPUT_CHARSET` 设成 `UTF-7`，然后跑一条非法参数的 `su`。英语报错是 `invalid option -- 'Z'`，德语是 `Ungültige Option -- Z`，UTF-7 下变成 `Ung+APw-ltige Option -- +ACU-c`。但真正扎眼的是本该结束的那一行末尾：多出一截 `+AA`，后面还跟着一串 `56.02657.02658...`。

`+AA` 是被编码出来的 NUL 终止符。UTF-7 转换器不把空字节原样透传，而是按 Base64 写出来——每 6 位一组，全零就是字母 `A`，NUL 是 16 个零位，于是变成两个 `A` 加上四位余数。`printf` 看到 `+AA` 当然不会停，它继续读内存后面的字节，而那里正好躺着 `OUTPUT_CHARSET` 里字符集名的标记。单独看这是一次越界读：`su` 把消息后面的内存原样打印了出来。

标记为什么会紧跟在消息后面，答案在 2020 年的两个 commit 里。`OUTPUT_CHARSET` 是 Ulrich Drepper 在 1999 年 8 月 22 日（commit `c90a2db6`）引入的——`LANGUAGE` 早在 1998 年就为 setuid 程序做过路径检查，`OUTPUT_CHARSET` 没有。2000 年 9 月 26 日 glibc 有了 `unsecvars.h` 这份「setuid 程序启动前要清掉的环境变量」清单，这本该是第二次拦截机会；到 glibc 2.44，这份清单已经有 34 项，`OUTPUT_CHARSET` 一次都没进去过。真正引爆的是 2020 年 7 月 Arjun Shankar 重写 iconv 字符集名解析器（`91927b7c`，glibc 2.32），以及两个月后 gettext 改用这个解析器处理 `OUTPUT_CHARSET`（`7d4ec75e`，glibc 2.33），以便支持 `UTF-8//TRANSLIT` 这类后缀。新解析器把字符集名复制到堆上再释放，译文随后落到同一块内存，标记于是紧跟在消息后面。1999 年那个 commit 和 2020 年那个 commit 相隔 21 年，两个改动单独看都说得通。

从越界读到写原语只差一步：`getopt` 把翻译后的文本作为第二个参数传给 `fprintf`，也就是格式串的位置。`%n` 会把已经写出的字节数存进参数里的指针，格式串一旦可控，这就是 `su` 内部的写原语。2000 年 9 月 4 日，Iván Arce 在 Bugtraq 报过类似的洞（CORE-090400），那时攻击者还能自带翻译目录；这一次翻译直接来自 Debian 官方软件包，是编码转换把它变成了不终止的字符串。调查开始后大约两小时，他们在 Debian 12 上拿到了 root shell，`su` 连密码都没问。

影响面靠一张成功率表说明。漏洞编号 CVE-2026-136270，受影响的是 glibc 2.2 到 2.44，需要系统装了至少一种语言的翻译。Debian 12 上用 `su` 大约两次里中一次，Ubuntu 24.04/26.04 桌面版约 170 到 260 次里中一次，RHEL 9 真机约 1500 次里中一次、平均要半小时，Amazon Linux 2023 在容器里约两次里中一次。失败一次只是程序崩溃，再跑一遍就行。补丁在 2026 年 12 月 8 日发布，改动两处：`unsecvars.h` 加上 `OUTPUT_CHARSET`，`getenv("OUTPUT_CHARSET")` 换成 `__libc_secure_getenv`。CVSS 3.1 评分 7.8。Alpine 等 musl 系统不受影响，Ubuntu server 镜像和多数容器镜像因为剥掉了翻译也不受影响——例外是官方的 `postgres` 与 `postgis` 镜像，在那里能执行 `COPY ... TO PROGRAM` 的人就能在容器内变成 root。

## 讨论焦点

### 一、报告本身：AI 写的，读者先投降

帖子热度起来之后，最早抵达的不是漏洞分析，而是对报告可读性的投诉。

> "That AI writeup is almost unintelligible. Did anyone at Wakefield read it and thought it was a good presentation?" — layer8 [c:51109631]
> （那份 AI 写的报告几乎无法理解。Wakefield 有人读过它、并觉得这是个好呈现方式吗？）

layer8 用的词是「unintelligible」，问的是有没有人审过。有个跟帖直接把这条定性成行业通病。

> "Every security report is like this nowadays, sadly." — collinfunk [c:51109672]
> （如今每份安全报告都这样，可惜。）

> "You’re not the only one. It’s difficult to comprehend, the way it’s written." — forestry [c:51111143]
> （不只你一个人觉得。它写的方式确实很难理解。）

原报告的叙事其实相当克制：每一段只放一个 commit、一张图、一句结论。可它把二十六年的 glibc 历史、UTF-7 的编码细节、堆内存布局和格式化字符串漏洞塞在同一页里，读者得同时握着四种背景知识才能跟上。于是这场讨论里其实混着两件事：一个漏洞，和一篇没人愿意读的漏洞报告。

### 二、AI 找洞：便宜，而且顺手证实了老抱怨

Wakefield 的报告明确说是他们的 agent 发现的，评论区自然把这件事和 GrapheneOS 对 Linux 桌面栈的长期批评接上了。

> "AI vulnerability discovery has demonstrated GrapheneOS&#x27;s criticisms of the desktop Linux stack to be accurate." — privacyishuman [c:51109728]
> （AI 漏洞发现这件事，已经证明 GrapheneOS 对 Linux 桌面栈的批评是准确的。）

这句评价里带着一个更长期的背景：手机系统厂商一直在说「桌面 Linux 的用户态不可预测」，而这次的洞正是一个不可预测的用户态。评论里马上有人给出同类对照，比如 Motor OS 的说明文档，还有 madaidans 的那份 Linux 不安全清单。

而 AI 在这里的价值，有一条评论说得比谁都具体。

> "outside standard C-strings and memory operations are unsafe under libc coverage (which comes from ancient time of unix 1.0 and the cybersec reality of 70s) I&#x27;d like to add that the key lesson is that even an error message can process untrusted input before authentication.<p>and also worth noting that how badly guest’s privilege transition and environment handling can be done is also language agnostic.<p>I&#x27;m expecting more fun with such examples of things often difficult to catch by people and extremely obvious for AI-augmented audits and pen tests." — hollowonepl [c:51111185]
> （在 libc 覆盖下，C 字符串和内存操作之外的一切都不安全（这些来自 unix 1.0 那个年代，还有 70 年代的网络安全现实）。我想补充一句关键的教训：即便是一条错误消息，也可能在认证之前就处理了不可信输入。<p>另外值得一提的是，访客权限切换和环境变量处理能做得多糟糕，是与语言无关的问题。<p>我预计还会有更多这类例子：人很难发现，但对 AI 辅助的审计和渗透测试来说极其明显。）

这条把「AI 找洞」的含义说清了：不是模型更聪明地猜出了漏洞，而是这类「错误消息在认证前处理不可信输入」的路径，人读代码时几乎不会去追，机器却会逐条追下去。

### 三、元凶不是 NUL，是字符串模型

讨论的真正重心在这里。漏洞链条上有五个环节，但评论区几乎一致地认为问题出在最上面那一层：Unix 用字符串当数据模型。

> "Abandon all stringly-typed systems." — superloika [c:51109638]
> （放弃所有强字符串类型的系统。）

一句话说完，然后是整个帖子里最长的一条回复——layer8 指出，换成「真正的字符串类型」也救不了，因为 Unix 的字符串系统不止是语言层面的。

> "The stringly-typed system is the Unix shell, process arguments and environment. It’s still a stringly-typed system when using “actual strings”.<p>And good luck getting rid of locales on end-user systems." — layer8 [c:51109932]
> （强字符串类型的系统是 Unix shell、进程参数和环境变量。就算用上「真正的字符串」，它依然是强字符串类型的系统。<p>而且祝你好运，想在终端用户系统里把 locale 去掉。）

BoppreH 则把这条链子拆成七层可数的操作，每一层单独看都无害。

> "I&#x27;ll say this every time: String Operations are Evil [1]. And there are <i>so many</i> unnecessary string operations at play here:<p>1. Blacklist of privileged env var names (glibc missed `OUTPUT_CHARSET`).<p>2. The charset &quot;name&quot; actually accepts programmable substitution rules.<p>3. Charset ignores unknown options, which is where the attacker smuggled the bytes.<p>4. Lists packed into strings with NUL separators.<p>5. NUL becoming `+AA` when UTF-7 encoded, changing the length computed by strlen and others.<p>6. gettext throws away the length it found, forcing callers to recalculate by looking for the NUL byte.<p>7. getopt passes the translated text to fprintf in the format string slot, which has another mini language, this time capable of writing to memory.<p>There are probably more that the AI and I missed. Because they all look like readable strings, the real complexity lies hidden and compounds with every workaround." — BoppreH [c:51109974]
> （这话我每回都要说：字符串操作是邪恶的。而这里牵涉的字符串操作实在太多了：1. 特权环境变量名的黑名单（glibc 漏了 `OUTPUT_CHARSET`）。2. 字符集「名字」本身其实接受可编程的替换规则。3. 字符集会忽略未知选项——攻击者就是从这儿把字节夹带进去的。4. 用 NUL 分隔符把列表打包进字符串。5. NUL 在 UTF-7 编码时变成 `+AA`，改变了 strlen 等函数算出来的长度。6. gettext 把自己找到的长度丢掉了，逼调用方重新去找 NUL 字节来算长度。7. getopt 把翻译后的文本当作格式串传给 fprintf，而那里还有另一套迷你语言，这次是能写内存的。<p>AI 和我大概还漏了一些。因为它们看起来全都是可读的字符串，真正的复杂度就藏起来了，并且随着每一次权宜之计继续叠加。）

这七层对应原文概要里的全部机制：黑名单漏了一项、名字能带规则、解析器忽略未知项、列表用 NUL 打包、编码改变了长度、gettext 丢弃长度、最后格式串成为写原语。BoppreH 的结论是：真正的复杂度不在任何一行代码里，而在「这些东西看起来都像可读的字符串」这个表象里。

Unix 派的辩护也很直接。

> "Yup the whole point of Unix is that everything is a stream of text that can be chained together and &#x2F; or inspected using text processing." — ummonk [c:51110483]
> （没错，Unix 的全部要点就在于一切都是文本流，可以串起来，或者用文本处理工具来检查。）

而支持换掉 C 的人，理由也不是「C 不好」，而是别的语言早就有答案了。

> "Considering that C++, rust, go, etc have actual strings it&#x27;s not a hard ask to have a standard lib that supports those.<p>It&#x27;s really time for that and has been for a while now.<p>Bonus, rip out all that inane locale crap." — Gibbon1 [c:51109838]
> （考虑到 C++、Rust、Go 都有真正的字符串，要一个支持这些的标准库并不是什么过分要求。<p>这事早该做了，而且已经拖了很久。<p>附带的好处是，把那堆愚蠢的 locale 垃圾也一并扔掉。）

### 四、那 C 的字符串到底该怎么换

评论里偶有「用 Rust 重写」的主张，但它不是这场讨论的主线；反对的理由很具体：Rust 换了语言，没换模型。

> "I disagree. I consider the C (and C++) situation to be unsalvageable. All of the safety in the world you write code with goes away the second you call another library, function or syscall. You see this with const-correctness and, with C++, you have lots of implicit conversion to and from strings that will lose anything you&#x27;ve done to that point.<p>One of my favorite anecdotes was from the Google Chrome team that discovered a single keystroke on the Omnibar resulted in 25,000 allocations [1]. Now that&#x27;s wasteful but it&#x27;s not directly harmful. But in every one of those functions and copies you have to worry about whether or not strings were handled correctly.<p>And there&#x27;s simply no escaping legacy C&#x2F;C++ code." — jmyeet [c:51110927]
> （我不同意。我认为 C（以及 C++）的处境已经无法挽救。你写的代码里那点安全性，在调用另一个库、函数或系统调用的瞬间就没了。const-correctness 就是这样，而 C++ 里还有大量字符串的隐式转换，会把你之前做的一切抹掉。<p>我最喜欢的一个例子来自 Chrome 团队：他们发现 Omnibar 里敲一个键会触发 25000 次内存分配。那确实浪费，但并不直接有害。可是在这些函数和每一次拷贝里，你都得操心字符串有没有被正确处理。<p>而且传统的 C／C++ 代码根本逃不掉。）

真正给出替代方案的是 josephg：字符串只该存在于输入输出两端，中间一律用结构体。

> "The one way to have a chance at C programming is to use structs. Strings are only for input and output, and they should generally be parsed immediately. Then all internal operations should use structs. Use strings as output if you must for humans, but program to program communication should always be typed. JSON or a packed or aligned binary format.<p>I&#x27;ve worked with far too many smart engineers who did a course in compilers that one time. Then decided some internal data structure should be stored as a string that we split on commas or something silly at runtime. It is always a bad idea. They never sufficiently think through the question of &quot;what happens if a comma shows up in user data&quot;, or &quot;what happens if the string is malformed utf8&quot;. When this stuff inevitably comes up, they hack around it badly and forget cases. And you end up with a massive overcomplicated, buggy, slow, module. Or a small, wrong module that&#x27;s one prompt away from a security incident. Don&#x27;t do it." — josephg [c:51111196]
> （在 C 里编程唯一有希望的办法是使用结构体。字符串只该用于输入和输出，而且一般应该立刻解析掉。然后所有内部操作都用结构体。如果非要给人看，可以用字符串输出；但程序与程序之间的通信必须始终是带类型的——JSON，或者紧凑的、对齐的二进制格式。<p>我接触过太多聪明的工程师，他们上过那门编译器课程，然后决定把某个内部数据结构存成字符串，运行时再按逗号切分之类的蠢事。这永远是个坏主意。他们从来没有充分想清楚「用户数据里出现一个逗号会怎样」、「字符串是坏的 UTF-8 会怎样」。等这些问题迟早冒出来，他们就会胡乱打补丁、忘掉边界情况。最后你得到的要么是一个臃肿、复杂、有 bug 又慢的模块，要么是一个小的、错的模块，离安全事故只差一次提示词。别这么干。）

还有两条来自「Unix 也可以不是这样」的实践。SturgeonsLaw 提的是 PowerShell 的对象管道，robinpie 提的是 GLib。

> "Say what you will about Powershell, but this is one area where it beats bash (et al), piping objects instead of strings sidesteps a lot of the traps, removes the need for string operations in command lines, and opens up more powerful and succinct ways of processing data.<p>It makes writing Powershell feel closer to coding in C# than writing batch scripts." — SturgeonsLaw [c:51111613]
> （PowerShell 怎么评价都行，但在这件事上它确实胜过 bash 之类：管道传对象而不是字符串，绕开了大量陷阱，命令行里不再需要字符串操作，还打开了更强大也更简洁的数据处理方式。<p>这让写 PowerShell 更像在写 C#，而不像在写批处理脚本。）

> "I really like programming C with GLib. It&#x27;s like C++ but only the parts you&#x27;re allowed to use." — robinpie [c:51110926]
> （我很喜欢用 GLib 写 C。它就像 C++，只不过只保留了你被允许用的那些部分。）

### 五、UTF-7 与 %n：老朋友，和更老的洞

漏洞用到的两样东西在 HN 眼里都不新。UTF-7 是 2000 年为只能传 7 位 ASCII 的邮件系统加的，%n 是 C 标准里就有的格式说明符。

> "Ah, UTF-7 again. Also %n printf format string! The first is dangerous useless trash, the second is... also that too. Even by the standards of C&#x2F;POSIX.<p>The best fix is removing support even at the cost of compatibility. If we could drop gets(), we can drop these too." — yyyk [c:51109723]
> （又是 UTF-7。还有 %n 这个 printf 格式串！前一样是危险而无用的垃圾，后一样……也一样。就算按 C／POSIX 的标准看也如此。<p>最好的修法是直接砍掉支持，代价是兼容性。如果当年能砍掉 gets()，那这两样也能砍。）

关于 `%n` 到底有多危险，评论区有一段被追问得很细的技术讨论。tliltocatl 认为真正的问题是「非恒定的格式串」。

> "What&#x27;s wrong with %n? I mean, once we can override the format string, pretty much any printf is exploitable. Really having a non-constant format string is the problem." — tliltocatl [c:51109966]
> （`%n` 有什么问题？我的意思是，一旦格式串可以被覆盖，几乎所有 printf 都能被利用。真正的问题是存在非恒定的格式串。）

有人直接追问：除了 `%n`，还有哪个格式说明符能写内存？

> "What other format specifier than %n allows a write primitive?" — dezgeg [c:51110222]
> （除了 `%n`，还有哪个格式说明符能提供写原语？）

0c3ca83 补上了最关键的一句区分。

> "It&#x27;s the only format string operation that writes. Other format string vulnerabilities only read out of bounds. Reading is a lot less dangerous." — 0c3ca83 [c:51110351]
> （它是唯一会写的格式串操作。其它格式串漏洞只是越界读。读要安全得多。）

这正好解释了为什么这个洞的严重性评级落在 7.8 而不是更低：没有 `%n`，同一条路径顶多是把内存里的东西打印出来。

UTF-7 本身则是众矢之的。

> "Perhaps, but also UTF-7 is just plain evil. I think its only use is in security vulnerabilities." — bawolff [c:51110269]
> （也许吧，但 UTF-7 就是纯恶。我想它唯一的用途就是制造安全漏洞。）

这条立刻被抬杠：UTF-7 的确还有人用，只是用的人不知道。

> "Even on Linux, .NET&#x27;s console interface converts between UTF-8 and UTF-16 for you.<p>UTF-7 is <i>extremely</i> popular; You just don&#x27;t realize it. Ever heard of something called email?" — colejohnson66 [c:51111576]
> （即便在 Linux 上，.NET 的控制台接口也会替你做 UTF-8 与 UTF-16 之间的转换。<p>UTF-7 极其流行，只是你还没意识到。有没有听说过「电子邮件」这玩意儿？）

而对 `%n` 的处置，评论里给出了一个现成的先例。

> "There are a rare few cases where people actually use %n (instead of doing the longer snprintf route to get the same result in a safer way) and there %n can create its own bugs even when the format string is not overridable. %n also makes exploitation of overridden format strings super ultra trivial.<p>There&#x27;s a very good reason why Android dropped %n - and no reason for Linux people to not learn from Android besides chauvinism, there&#x27;s a lot to be learned there." — yyyk [c:51110069]
> （真正用 `%n` 的人很少（大多数人改用更长的 snprintf 写法，能得到同样结果也更安全），而在那些少数地方，即便格式串不可被覆盖，`%n` 自己也会制造 bug。`%n` 还让「格式串被覆盖」这类漏洞的利用变得极其简单。<p>Android 弃用 `%n` 是有充分理由的——Linux 这边除了自大，没有理由不从 Android 身上学点东西，那里有很多值得学的地方。）

Android 弃用 `%n` 这条引文本身来自评论者的说法，本站未去核实 Android 的历史提交；但它在这场讨论里的功能很明确：把「删掉这个特性」从「兼容性代价」拉回到「别人已经这么干了」。

还有一条评论把时间线拉回 1999 到 2000 那个年代，并且换了另一种解释。

> "That was shortly after Cygnus&#x2F;Red Hat took over the GCC toolchain and pushed out Richard Stallman. Right in the wake of the failed Clipper Chip initiative, I&#x27;ve always wondered what kind of backdoors were installed in the toolchain so that the US would allow Linux, with massive financial backing from IBM, to be pushed globally as the server OS of choice." — grommz [c:51109975]
> （那正是在 Cygnus／Red Hat 接手 GCC 工具链、把 Richard Stallman 挤出去之后不久。紧随失败的 Clipper Chip 计划之后，我一直怀疑工具链里被塞进了什么样的后门——这样美国才会允许 Linux 在 IBM 巨额资金支持下被推成全球首选的服务器操作系统。）

这是评论区里的猜想，没有证据支撑；它之所以值得记一笔，是因为 26 年这个时间跨度本身就足够让人往这个方向想。

> "folks at the NSA goes &quot;oh well, there goes one of our trusty backdoors we&#x27;ve used forever! Time to go plant a new one!&quot;" — barkingcat [c:51110511]
> （NSA 那帮人现在的说法大概是：「哦，我们那个用了很久的可靠后门没了？那就再去种一个！」）

### 六、locale 是不是早该从 libc 里删掉

这条支线在讨论里的密度仅次于字符串模型。触发点是 layer8 那句「祝你好运，想在终端用户系统里把 locale 去掉」。

> "This one should be &quot;abandon supporting anything that isn&#x27;t UTF-8&quot;.<p>The only advantage of opaque blobs is that you can&#x27;t tell if they are broken when looking with plain eye. Once you have to support legacy formats you will have such edge cases, stringly-typed or not. And yea, almost forgot, screw rustaceans. Not that it&#x27;s bad as a language (too C++ish for my taste), but it wouldn&#x27;t solve all security problems, stop advertise it as if it would." — tliltocatl [c:51109847]
> （这个应该「放弃支持任何不是 UTF-8 的东西」。<p>不透明字节块唯一的优点就是你用肉眼看不出它坏了。一旦你还得支持遗留格式，就会出现这类边界情况，跟是不是强字符串类型无关。还有对，差点忘了，去他的 Rust 党。这语言本身不坏（对我来说太 C++ 了），但它解决不了所有安全问题，别再像现在这样宣传。）

> "Localization is great. Locales are a nonsense way to do it." — SAI_Peregrinus [c:51110657]
> （本地化是好事。locale 是实现它的荒唐方式。）

> "&quot;C locales delenda est&quot; is going on my tombstone" — 20k [c:51110676]
> （「C locales delenda est」这句要刻在我的墓碑上。）

这句拉丁文是「C 的 locale 该被废除」。支持方给出的理由分两路：一路是技术上它早就没人用了，另一路是 Plan 9 那套不用 locale 的做法。

> "9front does it fine without locales." — anthk [c:51110708]
> （9front 没有 locale 也活得好好的。）

> "At the cost of not having a standard way to format times and dates according to the current culture. The Plan 9 way is to just use ISO 8601, which is not how Americans prefer to view time. You may say &quot;well, that&#x27;s Americans&#x27; fault&quot;, but computers are there to serve us, not the other way around." — pcwalton [c:51110983]
> （代价是没有一个标准办法按当前文化习惯来格式化时间和日期。Plan 9 的做法是直接用 ISO 8601，而这不是美国人习惯的看时间方式。你可以说「那是美国人的错」，但计算机的存在是为了服务人，而不是反过来。）

反对方的核心论点不是技术，而是习惯：locale 当年解决的问题确实存在过。

> "It&#x27;s really obvious 30 years on that embedding locale into the OS libraries was a terrible idea." — Gibbon1 [c:51110087]
> （三十年后回头看，把 locale 嵌进操作系统库是个糟糕的主意，这一点已经很明显了。）

> "In a world where every system used a different character set, it was a very sensible idea.<p>And without this scheme, we (outside the US at least) would probably be continuously bitching that software doesn’t consistently use the configured date-time format, UI language, and so on." — layer8 [c:51110165]
> （在每台系统都用不同字符集的那个世界里，这是个非常合理的主意。<p>而没有这套机制的话，我们（至少在美国以外）大概会一直抱怨软件没有一致地使用配置好的日期时间格式、界面语言等等。）

还有一条更务实的判断：非 UTF-8 的 locale 在安装器里其实已经选不到了。

> "&gt;And good luck getting rid of locales on end-user systems.<p>non-UTF-8 locales are already dead since you can&#x27;t set them in the OS installer. Might as well delete them from libc" — NavinF [c:51111004]
> （> 而且祝你好运，想在终端用户系统里把 locale 去掉。<p>非 UTF-8 的 locale 早就死了，因为你在系统安装器里根本选不到它们。反正不如干脆从 libc 里删掉。）

### 七、UTF-8 还是 UTF-32：可变性之争

讨论里另一条活跃支线是内部表示。sparkie 的方案最完整：字符串不可变，要改就用 UTF-32 数组，输出时再转回 UTF-8。

> "&gt; and how to mutate it<p>If you have mutable utf8 strings, someone is going to fuck something up eventually. They should be immutable. If you need a mutable string, use utf32 for its internal encoding. Bigger, yes, but much, much simpler to mutate because it&#x27;s just an array of codepoints - overwriting a codepoint is O(1) [versus O(n) for utf8]. Do the utf32-&gt;utf8 conversion when outputting." — sparkie [c:51111020]
> （> 以及怎么修改它。<p>如果你有可变的 UTF-8 字符串，迟早有人会把事情搞砸。它们应该是不可变的。如果你需要可变的字符串，就用 UTF-32 做内部编码。确实更大，但修改起来简单得多——它就是一个码点数组，覆盖一个码点是 O(1)（UTF-8 是 O(n)）。输出时再把 UTF-32 转回 UTF-8。）

i2talics 是这场反驳里最完整的一篇：UTF-8 的渐近复杂度劣势，几乎用不上。

> "I strongly believe that people vastly overestimate the utility of the operations where UTF-8 has poor asymptotics. When on earth are you overwriting codepoints? When are you indexing by &quot;count of codepoints&quot;? When are you doing exotic splicing operations? Are you sure that any of these operations are actually valid for scripts outside of the ASCII range? (And no, your in-place uppercase operation is probably not valid for every language).<p>You are more than likely always going to be either appending to the end of a string, or taking a substring where you can determine in advance the byte offsets of the string. Both of these operations are perfectly well suited to use UTF-8 as an in-memory representation.<p>Furthermore, re-encoding (from UTF-32 or others) can be a very expensive operation when you end up doing it frequently, such as passing strings back and forth between interface boundaries. This is basically the main reason you should allow the use of UTF-16 as representation: avoiding needless conversions when roundtripping between JavaScript to avoid the overhead." — i2talics [c:51111607]
> （我坚信人们极大高估了 UTF-8 复杂度差的那类操作的价值。你到底什么时候需要覆盖码点？什么时候需要按「码点数量」索引？什么时候要做花哨的拼接？这些操作对 ASCII 范围之外的文字真的都成立吗？（不，你那个原地转大写的操作，对每种语言大概都不成立。）<p>你最可能做的，要么是往字符串末尾追加，要么是取一段子串，而子串的字节偏移你事先就能确定。这两种操作都非常适合用 UTF-8 作为内存表示。<p>再者，重新编码（从 UTF-32 或别的编码转回来）在频繁使用时可能非常昂贵，比如字符串在接口边界之间来回传递的时候。这基本就是你应该允许使用 UTF-16 作为表示的主要理由：避免在 JavaScript 之间来回转换时的开销。）

UTF-8 阵营的回应集中在「切分点」上：只要不在码点中间切开就行。

> "UTF-8 just needs to ensure that any cut point is not in the middle of a code point sequence. This is quite easy to do." — wat10000 [c:51111159]
> （UTF-8 只需要保证任何切分点都不落在码点序列中间。这很容易做到。）

> "&quot;just&quot;<p>You usually must not break grapheme clusters either." — bobmcnamara [c:51111285]
> （「只要」<p>通常还必须不破坏字形簇（grapheme cluster）。）

> "&gt;  just before a valid start byte, which is trivial to check<p>The checking might be trivial, but always remembering to check is not." — fn-mote [c:51111605]
> （> 也就是切在合法起始字节之前，检查起来很简单。<p>检查本身也许很简单，但永远记得去检查并不简单。）

fn-mote 那句是整段讨论里最实用的一句：UTF-8 的安全性不取决于它难不难，而取决于每个人每次写切分逻辑时是否记得做那个检查。这跟 locale、跟 `OUTPUT_CHARSET` 是同一类问题——出错的不是语言，是默认行为。

### 八、这算不算严重威胁

评论区对严重性的判断出奇地冷静，因为本地提权在安全界的日常经验里已经不算新闻。

> "Yet another LPE, this time based on env vars. Only fix given is to update glibc. No public PoC that I&#x27;ve found yet.<p>The linked glibc advisory is infinitely more readable:" — aftbit [c:51109794]
> （又一个本地提权，这次是基于环境变量。给出的修法只有更新 glibc。我还没找到公开的 PoC。<p>链接的 glibc 公告要清楚得多：）

> "13 CVE-Id: CVE-2026-136270<br>14 Public-Date: 2026-12-08<br>15 Vulnerable-Commit: c90a2db6e0c4661091a9c5b1454a9beffc611e9e (glibc-2.1.9000-385)<br>16 Fix-Commit: 360590d3b2339f1418e82806c334a3dffc7313e7 (2.45)" — aftbit [c:51109794]
> （13 CVE 编号：CVE-2026-136270<br>14 公开日期：2026-12-08<br>15 引入漏洞的提交：c90a2db6e0c4661091a9c5b1454a9beffc611e9e (glibc-2.1.9000-385)<br>16 修复提交：360590d3b2339f1418e82806c334a3dffc7313e7 (2.45)）

引文里的行号是公告正文自带的编号，13 到 16 行正好是 CVE 编号、公开日期、引入漏洞的提交和主修复提交——四个数字把这条漏洞的时间线钉住了：1999 年那个 commit 引入问题，2026 年 12 月 8 日公开，2.45 分支上的 `360590d3` 修掉它。

把 glibc 官方公告当成主要参考、而不是那篇 AI 报告，是评论区少数达成共识的一点。tetha 把威胁模型讲得最直白。

> "Local shell access is root access. We should fight that, but it&#x27;s true.<p>Change my mind, but the attack surface is too broad." — tetha [c:51109916]
> （本地拿到 shell 就等于拿到 root。这件事我们该去争，但它就是事实。<p>能说服我别这么看，但攻击面实在太宽了。）

> "Agreed, at least if you don&#x27;t have some other protections in place. I don&#x27;t really get that worried about LPEs at this point as there are so many of them and they require a level of access that is not practically possible for an outside attacker." — aftbit [c:51110353]
> （同意，至少在你没有别的防护措施的前提下。我现在其实不太担心本地提权这类问题——它们实在太多了，而且都要求攻击者具备一种外部攻击者实际上无法获得的访问级别。）

这两条划清了这次漏洞的边界：拿到本地 shell 的人通常已经有相当权限了；真正的门槛在别处——比如容器里那个能跑 `COPY ... TO PROGRAM` 的数据库用户。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 报告写得没法读 | layer8 | 那份 AI 写的报告几乎无法理解 |
| 这是行业通病 | collinfunk | 如今每份安全报告都这样 |
| AI 发现的，路径对人是反直觉的 | hollowonepl | 连错误消息都会在认证前处理不可信输入 |
| GrapheneOS 的老抱怨被证实 | privacyishuman | AI 漏洞发现证明桌面 Linux 栈的批评是对的 |
| 放弃强字符串类型的系统 | superloika | 全部弃掉 |
| 换语言救不了 Unix | layer8 | shell、参数、环境变量仍是字符串系统 |
| 复杂度藏在「看起来像字符串」里 | BoppreH | 七个环节叠加，每一环单独看都无害 |
| Unix 的文本流设计不能动 | ummonk | 一切都是可串联、可检查的文本流 |
| 别的语言早就有真字符串 | Gibbon1 | 要个支持它们的标准库并不过分 |
| C／C++ 的处境无法挽救 | jmyeet | 一调库、一调系统调用，安全就没了 |
| 字符串只该在输入输出两端 | josephg | 中间一律用结构体，通信必须带类型 |
| 对象管道是另一条路 | SturgeonsLaw | PowerShell 传对象，绕开字符串陷阱 |
| GLib 是 C 的可用子集 | robinpie | 像 C++，但只留允许用的部分 |
| UTF-7 就是纯恶 | bawolff | 它唯一的用途就是制造漏洞 |
| UTF-7 至今还有人用 | colejohnson66 | 你听说过电子邮件吗 |
| 真正的威胁是非恒定格式串 | tliltocatl | 能覆盖格式串，printf 就都能被利用 |
| `%n` 是唯一会写的格式符 | 0c3ca83 | 其它格式串漏洞只是越界读 |
| Android 已经弃用 `%n` | yyyk | Linux 除了自大没理由不学 |
| locale 该从 libc 里删掉 | SAI_Peregrinus | 本地化是好事，locale 是荒唐做法 |
| 「C locales delenda est」 | 20k | 这句要刻在墓碑上 |
| 9front 没有 locale 也行 | anthk | Plan 9 的路线是现成反例 |
| locale 当年确实有用 | layer8 | 字符集各异的年代，这是合理设计 |
| 非 UTF-8 locale 已经死了 | NavinF | 安装器里都选不到，不如删掉 |
| 字符串应当不可变 | sparkie | 可变 UTF-8 迟早被人搞砸 |
| UTF-8 的复杂度劣势被高估 | i2talics | 追加和取子串才是常态 |
| 切点检查简单，难的是记得检查 | fn-mote | 检查容易，永远记得检查不容易 |
| 本地 shell 就是 root | tetha | 攻击面太宽 |
| LPE 多到不值得担心 | aftbit | 需要外部攻击者拿不到的访问级别 |
| 官方公告比 AI 报告清楚 | aftbit | 直接看 glibc advisory |

## 总体情绪

这场讨论真正的主体不是漏洞，是一份关于「Unix 用字符串当数据模型」的老账被重新翻了出来。漏洞本身给了这笔账一个具体到可以引用的例子：一份错误消息，在认证之前，处理了一段不可信输入。于是 26 年前被划进「历史」的那类缺陷，又一次以「今天就能拿到 root」的形式回到桌面上。评论区的反应分成两半：一半觉得这件事早该发生，AI 把老洞翻出来正是价值所在；另一半在抱怨报告的可读性，以及社区对一次本地提权的安全戏剧式围观。

但更有意思的是技术讨论的重心漂移：从 UTF-7 漂到 `%n`，从 `%n` 漂到 locale，再从 locale 漂到 UTF-8 还是 UTF-32、字符串该不该可变。这些话题看起来零散，底下其实是同一个判断——出错的从来不是某一行代码，而是默认行为。`gettext` 默认会读一个环境变量，翻译默认不检查终止符，`getopt` 默认把译文当格式串，UTF-8 默认允许在码点中间切开。这些「默认」在 1999 年和 2020 年各自看起来都无伤大雅，组合起来就成了一条从普通用户到 root 的完整通路。fn-mote 那句「检查本身也许很简单，但永远记得去检查并不简单」，是整场讨论里最贴近这个判断的一句。

所以这场讨论留下的不是「又一个 CVE」。它留下的是一个更难看的结论：Wakefield 的 agent 花了几美分写出利用代码，用的是「错误消息会处理不可信输入」这种连资深 glibc 维护者都要靠 agent 逐行追才能发现的路径；而全世界的防线，仍旧是二十六年前就该补上的那份环境变量黑名单。修掉这个洞需要两行补丁，而让下一个洞不再出现，需要的是把「默认」本身当作安全边界来审。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | A 26-year-old glibc bug that gives you root without a password（HN 主帖，492 分 / 168 条评论） | <https://news.ycombinator.com/item?id=51109070> |
| 2 | glibc local root bug, CVE-2026-136270（Wakefield 研究报告原文） | <https://wakefield.co/research/glibc-local-privilege-escalation> |
| 3 | glibc advisory GLIBC-SA-2026-0033 | <https://sourceware.org/git/?p=glibc.git;a=blob;f=advisories/GLIBC-SA-2026-0033;hb=HEAD> |
| 4 | The fix: intl: Ignore OUTPUT_CHARSET in AT_SECURE programs（修复提交） | <https://github.com/bminor/glibc/commit/360590d3b2339f1418e82806c334a3dffc7313e7> |
| 5 | Announcement on oss-security（补丁公告，2026-12-08） | <https://www.openwall.com/lists/oss-security/2026/12/08/8> |
| 6 | 修复提交在 sourceware 上的 diff（两处改动） | <https://sourceware.org/git/?p=glibc.git;a=commitdiff;h=360590d3b2339f1418e82806c334a3dffc7313e7> |
| 7 | Looney Tunables, CVE-2023-4911（Qualys 2023 年同类环境变量提权） | <https://www.qualys.com/2023/10/03/cve-2023-4911/looney-tunables-local-privilege-escalation-glibc-ld-so.txt> |
| 8 | Charles Fol 的 iconv CVE-2024-2961 报告 | <https://www.ambionics.io/blog/iconv-cve-2024-2961-p1> |
| 9 | Bugtraq CORE-090400（Iván Arce 2000 年的相关报告） | <https://lwn.net/2000/0907/a/locale.php3> |
| 10 | String operations are evil, pick a better data structure instead（评论者 BoppreH 的文章） | <https://boppreh.com/strings> |
| 11 | Wakefield 前作：OpenSSH password bypass on musl Linux | <https://sshhole.com> |
| 12 | GrapheneOS roadmap（评论中引用的桌面 Linux 栈批评背景） | <https://grapheneos.org/faq#roadmap> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链研究报告整理（主帖归档时 482 分 / 148 条评论，归档入库 100 条，来自 66 个不同账号，评论时间 2026-12-29 20:39 至 23:07 UTC；外链正文于 2026-12-29 23:12 UTC 抓取，共 8000 字符，为归档截断长度，报告全文另经原站核对）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，代码块引文的换行以 `<br>` 呈现、行首缩进已去除、公告自带的行号予以保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中所述的漏洞成因、影响版本范围、各发行版成功率与耗时、修复提交与公告内容，均来自 Wakefield 报告与 glibc 官方公告，本站未独立复现；成功率与耗时为报告作者在官方镜像上的实测数据，实际结果会随系统配置变化。

文中关于「AI 发现漏洞」的效果评价（含 GrapheneOS 相关评论、Android 弃用 `%n` 的历史说法）以及 1999 至 2000 年间工具链后门的猜测，均属 HN 评论者本人的观点，本站未独立核实。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
