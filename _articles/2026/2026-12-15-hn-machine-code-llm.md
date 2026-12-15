---
layout: post
title: >-
  把 hex dump 丢给模型，它当场在二进制里打了补丁 — HN 讨论摘要
date: 2026-12-15
hn_id: 50546587
categories: [articles]
excerpt: >-
  不给反汇编器，GPT-6.1 Sol 从 67KB 裸字节里读出程序行为，还找出了 FreeBSD
  工具里一个真实的 bug。但每字节 2.4 个 token 的代价，把这条路挡在玩具规模之外。
tagline: >-
  objdump 看着自己的饭碗被端走。
---

> 来源：HN 讨论主帖 [LLMs can read and write executables byte by byte from a hex dump](https://news.ycombinator.com/item?id=50546587)（318 分，184 条评论），原文是 George Xenos 与 Sotiris Giannopoulos 的博客 [Programming in the Machine Code Space](https://sgiannopoulos.github.io/blog/machine-code-programming/)（2026-11）。本篇为集群模式，关联两帖：[LLM assisted reverse engineering](https://news.ycombinator.com/item?id=50553225)（319 分，83 条评论）与 [C64 3D first person game written in assembly by an LLM](https://news.ycombinator.com/item?id=50765708)（129 分，55 条评论）。
>
> 归档快照：主帖 2026-12-06 19:59 UTC 入库 135 条评论（主帖原始评论数 184 条），两帖关联帖分别为 2026-12-04 20:27 UTC 入库 84 条与 2026-12-06 19:58 UTC 入库 55 条评论。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。三帖原文正文抓取均受 8000 字符上限截断。

## 原文概要

博客提出一个很具体的问题：把编译产物当成和源码一样的「不可读输出」，那么 LLM 能不能直接对可执行文件的字节做推理？他们把这套做法叫 Machine Code Programming，灵感来自 Takehi 等人提出的 Weight-Space Programming（让模型直接读写神经网络权重）。实验只用一个模型：GPT-6.1 Sol（`gpt-6.1-sol`，effort high），通过 Codex CLI 0.166.0 调用。输入是 `xxd` 出来的 hex dump 直接贴进 prompt，约每字节 2.4 个 token；没有编译器、汇编器、反汇编器，也没有任何工具——一个本地 relay 把每次请求里的工具全部摘掉，事件流逐条审计，还额外做了一次活体检查（让模型读一个埋好的文件、执行一条命令、访问一个 URL）。每个程序只给一次回复，不许重试；生成的二进制和 GCC 参考版本逐个测试用例比对，stdout 与退出码必须逐字节相同，跑在 Apple Silicon 上的 `qemu-x86_64` 里。

第一个实验是「读」。作者准备了四个程序：5,368 字节的行数统计器、9,152 字节的 AES 工具、8,872 字节的银行账本，以及最难的那个——FreeBSD 的 `ministat`，用 `-O3` 编译、静态链接 musl、strip 掉符号，还把最后三个字符串的每个字节最高位都置了 1。模型找出了那段解码循环，恢复了选项列表，说清了全部八个选项。它还在 `ministat` 里发现了一个真实的 bug：把 t 检验临界值表当成 64 位浮点数读出来之后，它发现标着「99.5% 置信度」的选项实际用的是约 99.8% 的临界值——`-c 99.5` 跑的检验比它声称的更严格。这个 bug 后来用 Claude 在上游源码里确认了。

第二个实验是「改」。给每个程序加一个功能，模型回一份字节编辑列表，替换的字节数与被替换的相同，旧功能、新功能和长输入都必须过关。`wordcount` 加「打印最长行」只改了 74 个字节（占 1.4%），输出 3,440 个 token，用时 93 秒；AES 工具加 `dec` 命令改了 544 字节（5.9%），9,324 个 token，201 秒；账本加 `transfer` 改 379 字节（4.3%），6,859 个 token，140 秒。它的做法和人类打补丁一样：找到 padding，改段头把 padding 变成可执行，写代码进去，再把原有指令覆写成跳转——输出例程在 `0x1110` 和 `0x1190`，是它自己找到的。第三个实验反过来，只给一份文字规格、不给任何 hex，让它从零写出可用的 `ELF64` 程序：三个文件分别是 391、4,144、3,584 字节，全部通过行为比对，输出 token 分别是 6,035、22,812、25,069。给已有程序加功能比从零写省下 1.8 到 3.7 倍的输出 token。

第四个实验是真实场景：一个 4,608 字节的 `PE32+` 样本，唯一可见的导入函数是 `Sleep`，其余 API 用名字哈希藏起来，字符串在栈上现搭。211 秒后，模型的结论是它「下载机器码并在内存里执行」，报告里的服务器是 `165.154.205.34:443`，请求是明文 HTTP 而不是 TLS：`GET /?a=w64&h=165.154.205.34&t=ws_&p=443`；它还指出 `%TEMP%\log_de.log` 存在时程序会退出，这是一个 kill switch。它用 rotate-right-13 哈希还原出 13 个 API 名字，作者逐个重算，13 个全对；响应内容用 `0x99` 异或后交给一块可写可执行的内存执行。作者随后拿 SHA-256 对上了同一文件的 VMRay 公开动态分析报告：沙箱访问了同一个地址、请求了同一个 URL，也下载了同一个 5,158,400 字节的 `windows_amd64.exe`。

第五个实验换开放权重模型：MIT 许可的 DeepSeek V4.1 Flash，用 opencode 当 harness，拿到同一个样本，得到同一个结论（「一个下载并执行的 stager」），服务器地址一致，但 URL 里一个参数名写错（`fh` 写成 `h`），13 个 API 只认出 9 个。它花了 89,902 个推理 token，是 Sol 5,178 个的约 17 倍，耗时 859 秒对 211 秒。作者也把限制写得很清楚：上下文是硬墙，hex dump 每字节 2.4 个 token，那个 67KB 的二进制要吃掉约 163,000 个 token，一个 10MB 的程序则需要约 2400 万个——他们提出的出路是 Recursive Language Models 这类把长 prompt 留在 context 之外的 harness。

## 讨论焦点

### 一、它是在读机器码，还是在背机器码

> "Like the weight space stuff, I think there&#x27;s a small misdirection in how this is presented: Phrases like &quot;write directly in machine code&quot; seem to imply that ordinary LLMs intuitively understand machine code as just another language, like English or JavaScript, that they read from context and write directly as tokens, and that this intuitive understanding could mean increased efficiency or capabilities if you ask the LLM to just use the bytes rather than asking it to use the tools that human reverse engineers use.<br>If that&#x27;s what you assumed, the DeepSeek reasoning trace shatters that illusion. It&#x27;s just disassembling by hand like what a human reverse engineer would do if you (sadistically?) denied them a disassembler. Yeah, the human reverse engineer would need an excellent memory of the x86_64 instruction reference, but we already know LLMs can recall a breadth of information. What we don&#x27;t know, that this article also provides no evidence for, is if there will be any benefit in using the LLM for this over objdump." — rossy [c:50590724]
> （译文：和权重空间那件事一样，我觉得这个说法有点误导：「直接写机器码」这类措辞会让人以为普通 LLM 把机器码当成英语或 JavaScript 那样的一门语言，凭直觉从上下文里读、再直接写成 token；还会以为只要让 LLM 用字节而不是用逆向工程师的工具，就能更高效或更强。<br>如果你就是这么理解的，那么 DeepSeek 那段推理记录会把这个幻觉打碎。它就是在手工反汇编，像一个被恶意剥夺了反汇编器的逆向工程师在干活。当然，人类逆向工程师需要背下 x86_64 指令集，但这我们已经知道 LLM 能复现大量信息。我们不知道的、而这篇文章也没有给出证据的是：在这件事上用 LLM 到底比用 `objdump` 好在哪。）

这段反驳抓住了整个实验最脆弱的地方：模型表现得太像「会读字节的人」，以至于让人忘了它读的是 ASCII 形态的十六进制。评论区里追问得更直接。

> "Couldn&#x27;t they do this before?<br>They don&#x27;t list any model size or version that failed, right?" — andai [c:50590639]
> （译文：那他们以前做不到吗？他们没有列出任何失败过的模型规模或版本，对吧？）

实践者的经验把门槛又拉低了一档。

> "An uninteresting case I am sure, but I have been leaning on LLMs to disassemble 6502 hex dumps and it&#x27;s no doubt easy-lifting for them.<br>And the proof of course is that I can reassemble&#x2F;link, with &quot;modern&quot; tools, their presented assembly and it combines right back into a hex dump mirroring the original.<br>Anyway, it&#x27;s been a joy to take the long-out-of-print book, &quot;The First Book of KIM&quot;, and re-typeset it (re-assemble it?) for modern hobbyists like myself. LLMs have allowed me to clean up the poor OCR-extracted text from the original. Claude has not only done that, but found missing labels and &quot;equates&quot; in the assembly, as legitimately printed in the book—not OCR errors.<br>Heck, Claude latched on to a bug in the classic &quot;WUMPUS&quot; game that apparently the author was not even aware of. (But I left that bug in for hobbyists to find—or exploit.)" — JKCalhoun [c:50589544]
> （译文：可能是个没什么新意的例子，不过我一直靠 LLM 反汇编 6502 的 hex dump，对它们来说这确实是轻车熟路。<br>证据是：我能用「现代」工具把它们给出的汇编重新汇编、链接回去，结果又变出一份和原始镜像一致的 hex dump。<br>总之，把那本绝版的《The First Book of KIM》重新排版（重新汇编？）给现代爱好者玩，对我来说是件乐事。LLM 让我清理了原书 OCR 出来的那堆烂文本。Claude 不止清理了，还找出了原书里印着、并非 OCR 错误的缺失标签和「equates」。<br>更要命的是，Claude 还揪出了经典游戏 WUMPUS 里一个作者自己可能都没意识到的 bug。（不过我把这个 bug 留着，让爱好者们自己去找——或者去利用它。））

> "Hmm, is this new or surprising? When testing my home computer emulator code for correctness, Opus had no trouble taking C64 .prg files apart and analyse them the same way it would analyse .asm source files." — flohofwoe [c:50590497]
> （译文：这算新鲜事还是意外？我在测试自己写的家用机模拟器代码是否正确时，Opus 拆 C64 的 `.prg` 文件毫无压力，分析方式跟它分析 `.asm` 源码一样。）

这两位都不是「把二进制丢给模型」，而是模型已经在他们的既有工具链里干惯常的活。反过来，最直接的质疑是：这条路以前就该有人走通。

### 二、反汇编到底解没解决

> "Since disassembly is a solved problem and it&#x27;s deterministic with a 1:1 solution, why throw a nondeterministic LLM at it? Why not give the disassembly output to the LLM and let it do the decompilation, which is not 1:1?<br>Pet peeve: Using AI to solve problems that existing algorithms can dependably solve with 10^-6 the CPU resources." — dreamcompiler [c:50590469]
> （译文：既然反汇编是个已解决的问题，解是确定性的 1:1 映射，为什么还要把非确定性的 LLM 扔上去？不如把反汇编结果交给 LLM，让它去做不是 1:1 的反编译。<br>我的个人槽点：用 AI 去解决那些现有算法能可靠解决、而 CPU 成本只有 10^-6 的问题。）

> "Disassembly is not 100% solved, at least not in a way that is easy for an LLM to use.<br>Disassembling directly an executable program, especially when it is some proprietary program for which there is no debugging information, is likely to produce a lot of garbage that does not correspond to correct assembly instructions." — adrian_b [c:50591668]
> （译文：反汇编并不是 100% 解决的问题，至少不是 LLM 能轻松使用的那种。<br>直接反汇编一个可执行程序，特别是某个没有调试信息的专有程序，很可能产出大量并不对应正确指令的垃圾。）

> "Disassembly means going from bytes to assembly, it&#x27;s not only &quot;solved&quot; but trivial.<br>In your comment you&#x27;re talking about reverse engineering." — g-b-r [c:50592978]
> （译文：反汇编是从字节到汇编，它不只是「已解决」，而是平凡的。<br>你那条评论里说的是逆向工程。）

三条串起来是个清楚的对照：一方说确定性工具 1:1 就够，不该浪费 token；另一方说没有符号的可执行文件直接反汇编会出垃圾，正确的反汇编得靠模拟执行；第三人一句话把概念掰开——字节到汇编是平凡的，字节到「这程序到底在干什么」才是逆向工程。博客的实验卡在中间：它没有停在字节到汇编，而是直接交出行为报告。

> "That&#x27;s a bad and wrong point. You don&#x27;t need expertise to throw the disassembly output at the LLM either. The LLM itself could do this as a first step.<br>Doing it completely in the LLM would do nothing but add orders of magnitude less efficiency." — pessimizer [c:50593911]
> （译文：这个说法既糟糕又错误。你本来也不需要专家才能把反汇编输出丢给 LLM。LLM 自己也可以先做这一步。全部放进 LLM 里，只会加上数量级更低的效率。）

### 三、hex dump 是很贵的上下文

> "A hex dump is just extra bytes of ascii filling up context...  having to deal with &quot;20 e3 8f&quot; is 8 characters of text, compared to 3 bytes.  LLMs can already parse binary files without the text overhead." — nubinetwork [c:50590485]
> （译文：hex dump 不过是拿 ASCII 字节填上下文……要处理「20 e3 8f」这样的内容，一个字节占 8 个字符，而实际只需要 3 个字节。LLM 本来就能直接解析二进制文件，不带这层文本开销。）

这句抱怨和博客自己的数字对得上：每字节 2.4 个 token，67KB 的 `ministat` 就要 163,000 个 token，10MB 的程序要 2400 万。拿这条路去处理真实世界的生产二进制，规模上先出局。另一帖里有位读者从流程角度说到了同一件事。

> "context is always a problem as you lose too much info during the process" — zerovv_ [c:50555116] [thread 2]
> （译文：上下文永远是个问题，因为你在过程中丢掉太多信息。）

### 四、二进制当训练数据：更密，但没有语义

> "It <i>has</i> leaked out as part of court cases that Meta has trained LLMs using pirate text torrents.<br>No reason to belive none of the labs have similarly trained on binaries." — georgemcbay [c:50591886]
> （译文：这已经作为法院案件的一部分泄露出来了——Meta 用盗版种子训练过 LLM。没有理由相信没有哪家实验室同样在二进制上训练过。）

> "And (from a training material point of view) it makes perfect sense.<br>I would assume that to a LLM, a binary executable is not much worse than actual source code. And it&#x27;s much denser, just missing the semantics of human-written identifiers. It&#x27;s the code&#x27;s pure logic, condensed into machine language.<br>And there&#x27;s tons of it, many vendors supply it &quot;freely&quot; (you don&#x27;t need license keys to train on a binary) It&#x27;s often battle-tested code that you wouldn&#x27;t get hold of otherwise, and compared to ingested source code its unlikely that Codex regurgitates a recognizable part of a Windows 2000 DLL into your C++ source code." — dachris [c:50590607]
> （译文：从训练材料角度看，这完全说得通。<br>我会假设，对 LLM 来说，一个二进制可执行文件并不比真正的源码差多少。它密度高得多，只是缺了人类写的标识符所带的语义。它是代码纯粹的逻辑，压缩成了机器语言。<br>而且这东西多的是：很多厂商「免费」提供（训练一个二进制不需要 license key）。它常常是经过实战的代码，你本来也拿不到；跟摄入源码相比，Codex 不太可能把某个 Windows 2000 DLL 的可辨认片段复述进你的 C++ 源码里。）

如果这两条成立，那么「LLM 会读机器码」这件事就换了个解释：它可能不是新能力，而是训练集里塞满了二进制。有人顺着这个方向把源码和机器码的关系讲得更准。

> "No, it goes the other way. Source code is a lossy compression of the billions of machine operations it can be compiled into. Abstraction is a way of compressing, both in the mechanical LoC sense, as well as in comprehension." — qjack [c:50593202]
> （译文：不是，方向反了。源码是它能编译出的数十亿次机器操作的有损压缩。抽象是一种压缩方式，既是机械上的行数压缩，也是理解上的压缩。）

### 五、恶意样本与 prompt injection

> "I wonder if prompt injection via an executable is possible. Especially in the context of having AI perform malware analysis." — layer8 [c:50589609]
> （译文：我想知道可执行文件里能不能藏 prompt injection。尤其是在让 AI 做恶意软件分析的场景下。）

> "Yes but models are fairly resistant to simple prompt injection these days. Having them hit guardrails is a more common strategy" — saagarjha [c:50590532]
> （译文：是的，但现在的模型对简单的 prompt injection 已经有相当抵抗力了。更常见的策略是让它们撞护栏。）

这条提问在博客的语境里格外具体：模型读到的是整个文件，而文件内容完全可以由攻击者控制。回应者说的是另一层现实——模型的护栏往往先于注入得逞。

### 六、真正的现实路径：工具链加人手

同一时间，另一篇 HN 帖子给出了完全另一条路。作者 ioma8 写了二十年硬件与软件逆向，2026 年改成让 agent 主导：工具是 DeepSeek Harness 加 DeepSeek v4.1 Flash、Ghidra 配 MCP bridge、radare2 和 kuna；流程是判断二进制类型、让 agent 把发现一路写进 MD 文档（防止压缩后丢失）、分析基本结构，再谈修改。他自己写的 hypothesis-debugging skill 强制 agent 每轮只做一个可证伪的假设。战果包括逆向 Alphasmart NEO 打字机、EmWave 生物反馈设备、索尼 Alpha 相机，给 Arturia MiniFreak、Teenage Engineering OP-Z、Akai MPC 做了自制固件，还给 Xteink X4 电子书阅读器和 HP P2055dn 打印机写了驱动。

> "For me, the process is what matters, because it’s through the process that you gain skills, and achieving the final result brings a great deal of satisfaction. When I use AI for reverse engineering, I get neither the former nor the latter." — therepanic [c:50555496] [thread 2]
> （译文：对我来说重要的是过程，因为技能是在过程里长出来的，而拿到最终结果会带来很大的满足感。用 AI 做逆向工程，这两样我都得不到。）

> "Recently I&#x27;ve used LLM to assist me with Ghidra. I connected it to MCP and I basically did most of the work manually, while LLM instructed me what to click and verified my work. It went pretty well, almost like a living person sitting near me. I think that&#x27;s the best way to learn something." — vbezhenar [c:50557099] [thread 2]
> （译文：最近我用 LLM 辅助 Ghidra。我把它接到 MCP 上，基本活儿还是我自己干，LLM 指挥我点什么、帮我验证结果。效果相当不错，几乎像身边坐了个活人。我觉得这才是学东西的最好方式。）

> "Yesterday night, i reverse engineered the cloud connection plugin to my cctv camera in about 2 hours with Gemini.<br>Started off with me searching for what Chinese OEM made the product. Then tried out existing GitHub projects to see if it works but they were failing.<br>Spent 15 minutes to write a script that started their desktop software on a different network namespace and ran tcpdump in it. Captured exactly only the things i needed without any noise. Turned out it was using a different server url and credentials than the GitHub projects. Opened Ghidra to inspect the dlls that matched the strings i was looking for.<br>After that, I got lazy and handed over the task to Gemini to find the username and key they use to authenticate with the servers. It took about 30 minutes or an hour. A lot of it was me changing models because the llm servers were busy. It simply wrote a little script that ran through various strings it fetched from the binary to see if it can generate the authentication credentials.<br>Now my Home Assistant will be detecting if my car is parked in the parking lot or not. Life is good." — saidinesh5 [c:50556237] [thread 2]
> （译文：昨天晚上，我用 Gemini 花了大约两小时逆向了家里摄像头的云连接插件。<br>一开始我先查这产品是哪家中国 OEM 做的，然后试了几个 GitHub 上的现成项目，都不行。<br>我花了 15 分钟写了个脚本，把他们的桌面软件扔到另一个网络命名空间里跑起来并在里面 tcpdump，只抓到我需要的东西，没有噪声。结果发现它用的服务器地址和凭据跟 GitHub 项目里写的不是一回事。接着我用 Ghidra 打开对应的 dll，找到我要找的字符串。<br>之后我懒得了，把找服务器认证用的用户名和密钥这件事整个交给 Gemini，大概花了半小时到一小时。很多时间花在换模型上，因为 LLM 服务器当时很忙。它就写了个小脚本，把从二进制里取出的各种字符串跑一遍，试试能不能把认证凭据生成出来。<br>现在我的 Home Assistant 能判断车有没有停在车库里了。人生真美好。）

这条路和博客里的差别不在能力，而在配置：模型手里有 Ghidra、有 MCP、有能跑样本的模拟器，hex dump 只是其中一环。但评论区也提醒，这条路要付出另一种代价。

> "How are folks getting around anthropic and openai guards against reverse engineering? They keep complaining when I try so I usually use Deepseek which doesn&#x27;t seem to give a shit.<br>Actually, it does give a shit, in Mandarin only. In thinking it&#x27;s mentioned &quot;restrictions in Chinese language against this behavior but this is in English so it should be ok.&quot; If I remember correctly I was asking it to scan local wifi for any vulnerable devices I could put on a wall of shame at a hackathon." — komali2 [c:50554699] [thread 2]
> （译文：大家都是怎么绕过 Anthropic 和 OpenAI 对逆向工程的限制的？我一试它们就抱怨，所以我一般用 DeepSeek，它好像根本不管。<br>其实它也管，只是只用中文管。在思考过程里它写着「中文语境下对这种行为有限制，但这里是英文，所以应该没问题」。如果我没记错，我当时是让它扫描本地 wifi，找可以把设备挂到黑客松「耻辱墙」上的脆弱设备。）

> "Claude became basically useless for me tonight while digging into a robot vacuum. It brought up that it found a potential debit shell available on it and simply saying yeah, let&#x27;s dig into that next was enough to trigger its guardrails.<br>Earlier in the evening I had it trigger on me for simply asking it to use adb to pull an APK off my phone. Wasn&#x27;t even planning on reversing, just wanted to archive it along side the work I was doing." — rigrassm [c:50556486] [thread 2]
> （译文：今晚挖一台扫地机器人的时候，Claude 基本对我没用了。它提到自己发现了设备上一个可能的 debit shell，我只要顺着说一句「那我们就深入看看这个」，就足以触发它的护栏。<br>更早的时候，我只是让它用 adb 从手机上拉一个 APK，它就拦了我。我根本没打算逆向，只是想把包存档到我正在做的工作旁边。）

> "In my experience, once my repository contains some reverse engineering investigations that were generated by DeepSeek, Codex won&#x27;t throw up any guardrails with any of it&#x27;s models. Sol and Astra have also pointed out a lot of inaccuracies in the reverse engineering that DeepSeek has documented in it&#x27;s findings. So I usually do the first few sessions with DeepSeek and then proceed with Codex and Sol." — hobofan [c:50556860] [thread 2]
> （译文：以我的经验，只要仓库里已经有 DeepSeek 生成的逆向调查记录，Codex 就不会再触发任何护栏，不管用它的哪个模型。Sol 和 Astra 也指出过 DeepSeek 记录里不少不准确之处。所以我通常前几轮用 DeepSeek，之后再切到 Codex 和 Sol。）

> "These &quot;guessing loops&quot; are my main annoyance when REing with Claude (mostly Opus 4.8, due to the restrictions on newer models). On harder&#x2F;larger targets, I have to <i>constantly</i> babysit it and tell it to &quot;stop guessing&quot;.<br>For truly black-box reverse engineering, yes, hypothesis-testing is the way to go (it&#x27;s all you <i>can</i> do). But in most cases all the information is available to arrive at an answer deterministically, it just needs to be worked through meticulously. As an experienced human I have strong intuitions and I can work much faster under a &quot;guess and check&quot; model, but I prefer to use Claude as an &quot;unstoppable RE juggernaut&quot; with superhuman patience and determination, tracing method invocations all the way from A to distant subsystem B (for example)." — Retr0id [c:50554878] [thread 2]
> （译文：这些「猜测循环」是我用 Claude 做逆向时最大的困扰（主要是 Opus 4.8，因为更新的模型限制更多）。目标越难越大，我得不停盯着它，告诉它「别猜了」。<br>对于真正的黑盒逆向，是的，假设检验是正道（你也只能这么做）。但多数情况下，回答所需的信息都是现成的，只是要一步步认真推敲。以我的经验，我作为人类有很强的直觉，用「猜了再验」的方式能快得多，但我更愿意把 Claude 当成一台「不知疲倦的逆向推土机」——它有超人的耐心和决心，能把方法调用的链路从 A 一路追到遥远的子系统 B。）

### 七、产物：C64 上的第一人称 3D

第三帖是这条路线最直观的一个产物。作者 needlestack 做了 Lest——在未改装的 Commodore 64 上跑起来的第一人称 3D 游戏，10 关，能直接在浏览器里玩。技术清单相当硬核：屏幕用字符模式而不是位图模式，字符表由数百万帧渲染采样生成，场景上下镜像所以只算上半边，射线投射用上一帧做提示再对墙角二分查找，墙角之间做插值，墙面接缝用投影而不是投射，缓存让没变化的区域不重绘，所有实体走硬件精灵并按预计算区域剔除，精灵用逐帧遮挡标记处理遮挡。构建工具链是 Node.js 26、ImageMagick 7 和打了补丁的 GoatTracker 2，汇编器 `src/asm6502.mjs` 是自己写的。

> "He messaged me, “I spent four months of my sporadic downtime on this. Wild for an AI assisted project, yeah? Level design and playtesting was probably the most time consuming. And it’s only 10 levels!”" — cyril-crutches [c:50766982] [thread 3]
> （译文：他跟我说：「我花了四个月的零散时间做这个。对一个 AI 辅助的项目来说挺疯狂的吧？关卡设计和试玩大概才是最耗时间的。而且它只有 10 关！」）

> "Yeah having done some coding on the C64 I was super impressed by the frame rate, there must have been a lot of time (or, well, tokens anyway) on performance.<br>There were other full (or almost full) screen 3D games at least on other platforms, Dungeons of Daggorath for the CoCo for example, but not with that kind of free motion and smooth animation." — cognitivegears [c:50766863] [thread 3]
> （译文：我自己在 C64 上写过代码，对这个帧率印象非常深刻，性能上肯定投入了大量时间（或者说，大量 token）。别的平台上也有全屏或接近全屏的 3D 游戏，比如 CoCo 上的 Dungeons of Daggorath，但都没有这种自由移动和流畅动画。）

> "Comparing a 3 color maze with small sprites and no gameplay to a 1983 actual game is hardly impressive." — krige [c:50767009] [thread 3]
> （译文：拿一个三色迷宫加几个小精灵、还没有玩法，跟 1983 年的正经游戏比，谈不上多亮眼。）

> "no we are not going back to assembly, compilers solve a problem" — emkoemko [c:50767259] [thread 3]
> （译文：我们不会回到汇编时代，编译器解决的问题，编译器来解决。）

> "Yep, the fifth generation of programming languages is taking place, regardless of how we feel about it in general." — pjmlp [c:50766934] [thread 3]
> （译文：没错，第五代编程语言正在发生，不管我们总体上怎么看这件事。）

> "Excellent. LLMs are going to unlock the latent ability of every piece of hardware (that still runs). Time to code and abstractions required for humans to reason (but adding layers of complexity and computation) can dissolve away when ever more powerful models can just rapidly write assembly&#x2F;machine code." — slowin [c:50766816] [thread 3]
> （译文：太棒了。LLM 会解锁每一台（还能跑起来的）硬件的潜在能力。那些供人类推理所需的代码与抽象（同时增加了复杂度和计算量）可以化掉了，只要模型足够强，能快速写出汇编/机器码。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|------|
| 这不是新能力 | rossy | 那段 DeepSeek 推理记录显示，它只是在手工反汇编 |
| 追问基线 | andai | 他们以前做不到吗，没列任何失败版本 |
| 确定性优先 | dreamcompiler | 反汇编是 1:1 的确定性问题，别拿非确定性模型硬碰 |
| 术语纠偏 | g-b-r | 字节到汇编是平凡的，你说的是逆向工程 |
| 反方补充 | adrian_b | 无符号的可执行文件直接反汇编会产出一堆垃圾 |
| 效率账 | pessimizer | 全塞进 LLM 只会换来数量级更低的效率 |
| 上下文成本 | nubinetwork | 一个字节在 hex dump 里占 8 个字符 |
| 训练数据 | georgemcbay | Meta 用盗版文本种子训练已被法院文件坐实，二进制同理 |
| 训练数据 | dachris | 对 LLM 来说二进制只是缺了人类标识符的源码 |
| 源码与机器码 | qjack | 源码是数十亿次机器操作的有损压缩 |
| 安全顾虑 | layer8 | 可执行文件里能不能藏 prompt injection |
| 护栏现实 | saagarjha | 模型更常见的行为是撞护栏，而不是被注入 |
| 过程价值 | therepanic | 技能在过程里长出来，AI 两样都给不了 |
| 工具派 | vbezhenar | LLM 指挥我点 Ghidra，像旁边坐了个活人 |
| 模型分工 | hobofan | 前几轮 DeepSeek 破护栏，之后切 Codex 和 Sol |
| 产物派 | pjmlp | 第五代编程语言正在发生 |
| 编译器派 | emkoemko | 编译器解决的问题，编译器来解决 |
| 怀疑派 | krige | 三色迷宫加小精灵，跟 1983 年的游戏比并不亮眼 |

## 总体情绪

这场讨论的分歧并不在「模型能不能读字节」——原文的五组实验已经给出了足够硬的证据。分歧在两处：一处是这算不算真正的能力（rossy 认为那是被剥夺了反汇编器的手工反汇编，JKCalhoun 和 flohofwoe 则拿 6502、C64 `.prg` 的日常经验反驳），另一处是这条路的性价比（每字节 2.4 个 token 对上 objdump 几乎为零的成本）。两处加起来才是结论：能力大概率已经越过了门槛，经济性还没有。

另一条线在评论区里被说得更冷：这条路线正在拿走「逆向工程」这件事本身的意义。therepanic 说技能在过程里长出来，而 AI 把过程拿走了；C64 那条讨论里，emkoemko 和 pjmlp 给出两种相反的期待，krige 对同一个作品的评价则说明评价标准也被换掉了：一款 10 关、靠 AI 辅助写出的 C64 3D 游戏，既能被人夸帧率漂亮，也能被一句「跟 1983 年的游戏比并不亮眼」打回原形。

最后落点仍是一笔账。模型可以逐字节读懂一个 67KB 的可执行文件，可以从 4,608 字节里挖出 C2 地址，也可以在二进制里改 74 个字节加出新功能；但它每读一个字节要花掉 2.4 个 token，而 objdump 一次调用几乎不花钱。逆向工程师真正的阻力从来不是模型会不会读，而是还没有人愿意把手里那个真东西递过去。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | LLMs can read and write executables byte by byte from a hex dump（主帖，318 分 / 184 条评论） | <https://news.ycombinator.com/item?id=50546587> |
| 2 | 原文：Programming in the Machine Code Space — George Xenos / Sotiris Giannopoulos（2026-11） | <https://sgiannopoulos.github.io/blog/machine-code-programming/> |
| 3 | 相关讨论：LLM assisted reverse engineering（319 分 / 83 条评论） | <https://news.ycombinator.com/item?id=50553225> |
| 4 | 相关讨论：C64 3D first person game written in assembly by an LLM（129 分 / 55 条评论） | <https://news.ycombinator.com/item?id=50765708> |
| 5 | 项目：Lest — Commodore 64 第一人称 3D 游戏源码与构建脚本 | <https://github.com/needlestack/lest-c64> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 318 分 / 184 条评论，归档快照 2026-12-06 19:59 UTC，入库 135 条评论；关联帖 50553225 归档快照 2026-12-04 20:27 UTC 入库 84 条评论，50765708 归档快照 2026-12-06 19:58 UTC 入库 55 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中模型版本、token 消耗、耗时、字节数、二进制大小、哈希还原结果、服务器地址与请求 URL 等数字，均出自原文博客（2026-11）及其附带的实验日志，未经独立复现；文中关于 VMRay 沙箱对照结果的表述转述自原文作者，原文亦声明该对照只覆盖一个样本一次运行。原文正文抓取受 8000 字符上限截断，本文未引用被截断部分的内容。关联帖 ioma8 的成果清单与其原文中提到的仓库地址均为作者自述，未做独立核实。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「能力大概率已经越过了门槛，经济性还没有」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
