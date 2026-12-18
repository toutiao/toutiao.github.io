---
layout: post
title: >-
  OpenCode 甩掉 Electron 换 Rust：100 倍提速、40MB 内存，与一整场语言之争 — HN 讨论摘要
date: 2026-12-18
hn_id: 50936753
categories: [articles]
excerpt: >-
  OpenCode 2.6.0 把桌面端从 Electron 换成 Rust 写的 Rune：官方口径快 100 倍、内存低到 40MB，安装包小四成。779 分、448 条评论，吵的却不是性能——是 Electron 臃肿该算在框架头上，还是算在 JavaScript 头上。
tagline: >-
  甩掉 Electron 的代价是：启动之后后台再下一份 186MB 的浏览器引擎。
---

> 来源：HN 讨论主帖 [OpenCode ditches Electron for native Rust: up to 100x faster, 40 MB RAM](https://news.ycombinator.com/item?id=50936753)（779 分 / 448 条评论，2026-12-17 15:01 UTC 上线），外链为 OpenCode 官方更新日志 [v2.6.0](https://opencode.ai/changelog/v2.6.0)。本篇为单帖模式：同关键词（OpenCode）候选池中只有 [OpenCode Browse](https://news.ycombinator.com/item?id=50523459) 一篇相关帖，其状态为 watching、2026-11-16 上线，不满足集群条件（需两篇以上同关键词的 active 候选）。
>
> 归档快照：主帖于 2026-12-18 00:16 UTC 入库，评论于 00:17 UTC 入库，入库 117 条评论（原始 448 条）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

这次更新的标题只有一句：Goodbye Electron。新桌面端和内嵌 Web UI 一起换到了 Rune 上——一个用 Rust 写的运行时（[anomalyco/rune](https://github.com/anomalyco/rune)）。官方给出的数字是：最高快 100 倍，Windows 任务管理器里 CPU 占用低至 40 MB、GPU 低至 90 MB，安装包小 40%，启动时不带 Chromium，v2.5.1 用户自动迁移，同一个 app 也能直接在浏览器里跑。

更新日志里剩下的部分是一份功能清单：新插件运行时 Psychoscript，插件用零构建的纯 JavaScript 加一个 `plugin.toml` 清单，`opencode plugin add` 安装、`--plugin-hot` 热重载；自动化工作台可以内联改脚本，30 秒代码上限取消；自动压缩改成对齐官方口径，1M 上下文的 Claude 模型在 367k 附近压缩（而不是 850k），直连 OpenAI API key 时 GPT-6.1+ Sol 和 Terra 卡在 Codex 的 500k 窗口；子代理默认嵌套层数从 1 提到 2；侧边栏和导航重做，Inbox 与旧标签组视图被删除；标签页可以撕下来变成独立窗口，草稿标签 7 天内可恢复；`generate_image` 参考图上限从 8 张提到 16 张，支持 1K/2K/4K；GPT-6.3 Astra 有专属系统提示词、持久化模式与缓存命中率统计；内建浏览器改为隔离沙箱，支持 macOS/Windows/Linux 上的 H.264、AAC、HEVC 播放，首次启动会导入 Electron 时期的 cookie，agent 打开的页面默认静音；桌面更新改用校验过的二进制增量包，Linux AppImage 支持原地更新，glibc 底线提到 2.31，Nix 有了原生桌面包；连接的 MCP 服务器可以直接暴露自己的 skill（`<server>:<skill>`），LiteLLM、Kong AI Gateway、企业身份登录默认开启，自定义 provider 支持 `providers.<id>.discovery` 自动发现模型。

代价那一栏写得比功能栏还长。Beta 桌面通道直接退役，GUI 插件整体迁到 Psychoscript，导入路径从 `@opencode/plugin/gui*` 改成 `gui-experimental/*`，`GET /api/plugin/gui` 改为返回本地路径；网页链接默认交给系统浏览器打开，要留在内置浏览器得按 Shift；桌面端要求 macOS 13.0+、Windows 10 1803+、Linux glibc 2.31+；只要启用浏览器，桌面端启动后会在后台下载 134–186 MB 的浏览器引擎（Windows 和 macOS 上遇计费网络或低电量模式会暂停，Linux 不暂停）；`OPENCODE_DESKTOP_REMOTE_DEBUGGING_PORT` 等一批环境变量被删除；Web UI 要求 WebAssembly JSPI（Chrome/Edge 137+、Firefox 153+、Safari 27+）；`opencode_session` cookie 不再签发，改走 `/#pair=<code>` 重新配对；反向代理必须保留 `Cache-Control: no-cache` 与 ETag 头；Office 和 PDF 预览暂时只有桌面端能用；Nix 的 opencode 包则临时用 `--skip-web-ui` 构建。

帖子的走向和更新日志关系不大了。779 分、448 条评论，标题里的性能数字几乎没人真正讨论，评论区把一场「Electron 还是 JavaScript 的锅」一路带成了 Rust、Python、Zig、C# 的语言混战，中间还夹了一次 Zig 社区和 AI 的正面冲突。

## 讨论焦点

### 一、Electron 是输家，还是 JavaScript 是输家

分歧的第一刀切在框架和语言之间。有人直接拿 Python 写 Qt 的例子说明这跟 JS 无关。

> "I wrote a Qt app in Python. It&#x27;s ridiculously snappy, I can&#x27;t tell any difference between it and the KDE ones written in C++.<br>Electron is the loser here, not js (as much as I dislike js). Basically any desktop framework is going to be slimmer and faster because they don&#x27;t have to be a browser. Even Java Swing is a big step up from electron." — atomicnumber3 [c:50937156]
> （译文：我用 Python 写过一个 Qt 应用，快得离谱，跟那些用 C++ 写的 KDE 应用我根本看不出区别。这里输家是 Electron，不是 JS（尽管我并不喜欢 JS）。基本上任何桌面框架都会更瘦更快，因为它们不用带着一个浏览器。甚至 Java Swing 都比 Electron 强一大截。）

> "By desktop I simply mean the old guard of desktop UI frameworks. Qt, GTK, Swing, etc etc.<br>My point is that the language YOU write in has actually very little effect on the user&#x27;s experience, if your framework is good. Meanwhile if your framework is already a dog (electron), then nothing you do in your code will make it not suck." — atomicnumber3 [c:50938304]
> （译文：我这里说的「桌面」指的是老派桌面 UI 框架那一套：Qt、GTK、Swing 之类。我的观点是：只要框架够好，你用什么语言写其实对用户体验影响很小；反过来，如果你的框架本身就是条狗（Electron），那你代码写得再好也救不了它。）

观点的反面是：桌面应用里真正难替代的是排版和渲染，不是语言。

> "It&#x27;s easy to prove you wrong: creating a cross platform (PC, phone, ...) text layout and rendering engine covering the main features of HTML&#x2F;CSS is EXTREMELY hard. Which is why this will never happen.<br>In fact, when you want to have fancy text&#x2F;layout in a desktop app, your only real choice is to embed a web-engine, either platform (native WebView) or Electron." — dist-epoch [c:50937361]
> （译文：要证明你错了很容易：做一个跨平台（PC、手机……）的文本排版与渲染引擎、覆盖 HTML/CSS 的主要特性，难度极高。所以这永远不会发生。事实上，当你想在桌面应用里做好看的文字排版时，唯一真正的选择就是嵌一个 web 引擎——要么用系统的（原生 WebView），要么用 Electron。）

这条线后来被说得很直白：Electron 应用恰恰是「在非 web 的 UI 上用 web 技术」的标准案例。

> "The linked article is about Electron. This is their tag line: &quot;Build cross-platform desktop apps with JavaScript, HTML, and CSS&quot;.<br>Electron apps are exactly where you use web technologies on a no-web UI." — krisoft [c:50937661]
> （译文：链接那篇文章讲的就是 Electron，他们的标语是「用 JavaScript、HTML 和 CSS 构建跨平台桌面应用」。Electron 应用恰恰就是「在非 web 的 UI 上用 web 技术」的那个典型。）

而最简洁的总结是——问题出在框架，不在语言。

> "I think their point is native vs. browser runtime. Their comparison of Python + Qt vs Electron shows it. Language-wise, you&#x27;d expect Python to be worse than JS, but it&#x27;s not about language performance but framework bloat." — nchagnet [c:50937619]
> （译文：我觉得他们的重点是「原生运行时 vs 浏览器运行时」这个区别，拿 Python + Qt 和 Electron 对比就能看出来。单论语言，Python 应该比 JS 更差，但问题不在语言性能，而在框架臃肿。）

老派语言的人则把这事当成 Electron 浪潮开始退潮的信号。

> "Finally the throw away Electron wave seems to be getting some strength." — pjmlp [c:50937186]
> （译文：这波「用完即弃」的 Electron 浪潮终于开始有点退潮的迹象了。）

### 二、100 倍、40MB：性能承诺的成色

评论区对官方数字的态度明显两极。有人一句话就把它归到营销话术。

> "This is just marketing speak tbh" — elxr [c:50940626]
> （译文：说实话这就是营销话术。）

有人注意到更新日志本身的措辞味道。

> "“the same app in your browser”<br>The signature mark of AI writing, adding “your” wherever possible" — AbuAssar [c:50937396]
> （译文：「同一个 app，在你的浏览器里」——AI 写作的标志性特征：能塞个「你的」就塞。）

更细致的一条来自熟悉 Electron 的人：问题不是 DX，是每个应用都塞一整个 Chromium 引擎这件事本身就永远停在原型阶段。

> "I think that electron for the most part, its got a great DX, however, the platform which it&#x27;s built on (a full Chromium engine shipped with every single app) never left the prototype phase and now the entire broken foundation is just stuck there." — r_lee [c:50938263]
> （译文：我认为 Electron 本身开发体验确实很好，但它建在的那个平台（每个应用都塞一整台 Chromium 引擎）从没走出原型阶段，如今这套烂底子就这么卡在那儿了。）

也有人提到一个容易被忽略的事实——桌面端是换成了 Rust，但 TUI 那边的 TypeScript/Go 实现还在重写路上，现在这个 TypeScript CLI 就要吃掉几百 MB 内存。

> "The TUI was written in TypeScript before (... and in Go before that) and is in the process of being rewritten in Rust as well. The current typescript CLI is eating hundreds of MB of RAM, so I would assume similar savings will be found in the Rust rewrite :)" — neobrain [c:50937352]
> （译文：TUI 之前是用 TypeScript 写的（在那之前是 Go），现在也正在改写成 Rust。当前这个 TypeScript 版 CLI 要吃掉几百 MB 内存，所以我猜 Rust 重写版也能省下差不多的量。）

### 三、AI 写代码的年代，语言还剩什么

讨论最热的一块其实是语言本身。一个常见的判断是：动态语言和托管语言正在看到墙。

> "But as I have written in another comment, I dont think either Rust or Zig is a perfect fit to the AI programming era. If programming no longer requires you to write and sparsely read only, are current programming languages really designed to have the right trade off for it? And I mean, why not ADA or Spark if we dont even read the code.<br>I think that is a whole lot of questions that we haven&#x27;t asked and may be in need of answer." — ksec [c:50937863]
> （译文：但正如我在另一条评论里写的，我认为 Rust 和 Zig 都不是「AI 编程时代」的完美选择。如果编程不再要求你去写、并且只稀疏地读代码，那么现在的编程语言真的为这种取舍设计好吗？说得更极端一点：如果代码根本没人读，为什么不用 Ada 或者 Spark。我觉得这一大堆问题我们还没问出来，而可能正需要答案。）

反方则指出 Rust 恰恰在 AI 面前有短板——它防的那类错，agent 本来就不会犯。

> "Rust is not &quot;clumsy&quot; to use. A language that is &quot;clumsy&quot; is a language that allows the user to make mistakes like null reference errors unintentionally. The problem with Rust is that very few people could actually understand the point of it.<br>This is proven by the fact that once everyone had the ability to write Rust they decided to do so.<br>Ironically, Rust is actually a better language for humans to write bug free software than it is for agents. Agents don&#x27;t really make the same mistakes that Rust is designed to protect against.<br>Languages like Go are much better suited for agentic development due to the faster build times and because agents don&#x27;t make simple null reference errors anymore and they can deal with the language&#x27;s verbosity perfectly fine." — vmg12 [c:50937896]
> （译文：Rust 用起来并不「笨拙」。所谓笨拙的语言，是那种会让人不经意犯出空引用这类错误的语言。Rust 的问题是，能真正理解它存在意义的人太少。这点已经被证明过了：一旦大家都能写 Rust，他们还真就选了 Rust。讽刺的是，Rust 对人类写无 bug 软件来说比对手是 agent 更合适——agent 根本不会犯 Rust 专门防的那类错。像 Go 这样的语言更适合 agentic 开发：编译更快，而且 agent 现在也不会犯简单的空引用错误，同时完全受得了这门语言的啰嗦。）

另一种意见是，agent 时代反而更需要强观点的语言和框架，因为 agent 干活的方式就是找捷径打补丁。

> "I do a lot of programming in go, which also has strict rules against import cycles.  It is typed and has structs.<br>I guess my main point here is not that you can&#x27;t have clean patterns that include import cycles, but rather that there are a lot of very ugly coding patterns that it can lead to as well.  I&#x27;m a big believer in highly opinionated languages&#x2F;frameworks that force you to follow efficient structures.  I think this is doubly true of languages&#x2F;frameworks that are going to be used by agents that are often times looking for a quick way to patch an existing structure in order to get a desired result." — buffalobuffalo [c:50938201]
> （译文：我想说的重点其实不是「有循环 import 就写不出干净的结构」，而是它同样会引出一堆很难看的写法。我非常信奉那些强观点、硬把你按进高效结构的语言/框架。对那些要被 agent 使用的语言/框架来说这点更是加倍成立——agent 往往只是想找个最快的办法把现有结构打个补丁，好赶紧得到想要的结果。）

也有人直接承认 Rust 难用这一点不需要辩解。

> "No, it’s that it’s too clumsy to actually use efficiently.  That isn’t just a “skill issue”.  Given the same proficiency level, it is objectively easier to write useful Go or C++." — binary132 [c:50937537]
> （译文：不，是因为它确实太笨拙，效率上没法用。这不只是「熟练度问题」：在同等熟练水平下，写有用的 Go 或 C++ 客观上就是更容易。）

顺着这个逻辑，问题被推到了更远的地方。

> "Makes you wonder what would a totally new language made with AI in mind bring to the table! What else can we count&#x2F;verify after we&#x27;ve automated memory ownership checking." — poszlem [c:50937295]
> （译文：这就让人忍不住想：一门从一开始就照着 AI 时代设计的全新语言，能带来些什么？既然内存所有权检查都自动化了，还有什么是我们该继续亲手数、亲手验证的？）

而真正上手 Rust 的开发者给出了一个反差很大的例子：用 leptos 写服务端组件、前端编译成 WebAssembly。

> "It’s … ridiculously fast so much so that the bottle neck for showing something to the user becomes the browser - it can generate and sent a page to the user in milliseconds that is so large the browser starts having rendering issues.<br>Obviously easy to fix for someone versed in react and fronted, but the sheer scale of what is possible is silly." — seer [c:50937613]
> （译文：它快得……离谱，快到展示给用户的瓶颈变成了浏览器本身：它能在几毫秒内生成并发出一个页面，而且页面大到浏览器开始出现渲染问题。对熟 React 和前端的人来说这显然好解决，但能做到的规模本身就有点离谱。）

### 四、Zig 社区和 AI 的正面冲突

另一条线是生态政策。有评论者直接给出了一条战略建议。

> "The Zig community is extremely anti-AI. It would be a strategic mistake to use Zig for something agent coded since they will probably try to deter agents from using Zig or make it harder.<br>As an example, if you find a CVE 10 in Zig with a LLM, they will not accept your report:<br>&gt; No LLMs for finding bugs.<br><a href="https:&#x2F;&#x2F;ziglang.org&#x2F;code-of-conduct&#x2F;" rel="nofollow">https:&#x2F;&#x2F;ziglang.org&#x2F;code-of-conduct&#x2F;</a>" — dist-epoch [c:50937288]
> （译文：Zig 社区极度反 AI。拿 Zig 去做 agent 编码是个战略错误，因为他们多半会设法劝退 agent 用 Zig，或者把这件事变得更难。举个例子：如果你用 LLM 在 Zig 里找到一个 CVE 10，他们不会受理你的报告——「不许用 LLM 找 bug」。）

这条指控马上被人纠正。

> "They are against the use of LLM for Zig, not against the use of Zig by LLM." — teo_zero [c:50940312]
> （译文：他们反对的是用 LLM 写 Zig，而不是反对 LLM 使用 Zig。）

也有人觉得这个推断本身站不住。

> "This is literally impossible. What do you even imagine they would do? Anything that would make a language harder for an agent would make things harder for humans. Why do you even care about their preferences? How does it affect you in any way?" — jazzypants [c:50937437]
> （译文：这根本不可能。你到底觉得他们能做什么？任何让语言对 agent 更难的东西，同样也会让人类更难写。你干嘛要在乎他们的偏好？这对你有什么影响？）

而对 LLM 写 Zig 的实际能力，看法又转向正面。

> "LLMs are really, really good at Zig. It is a rematively small language, and not a lot of Zig projects. But the projects that are out there are on average very high quality, and so that quality in the training corpus translates to the Zig skills of LLMs." — tilltheend [c:50937749]
> （译文：LLM 真的非常非常擅长 Zig。Zig 是个相对小的语言，Zig 项目也不算多，但现有的那些项目平均质量很高，于是这份高质量也进了训练语料，变成了 LLM 的 Zig 技能。）

### 五、真正在用的人，说的不是性能

评论区里聊得最实在的一段，是实际用户对新桌面的用法。先是一个反问。

> "Aren&#x27;t the majority of opencode users on TUI?" — frostbyte64 [c:50937029]
> （译文：opencode 用户不是大部分都在用 TUI 吗？）

回答是 GUI 明显更好用。

> "The GUI of OpenCode 2 is really nice! I prefer it to the TUI, especially on my phone and tablet. Also I love that we can pair multiple OpenCode servers together natively." — buibuibui [c:50937195]
> （译文：OpenCode 2 的图形界面真的很好用！我更喜欢它而不是 TUI，尤其是在我手机和平板上。而且我很喜欢现在可以原生把多个 OpenCode 服务器配对到一起。）

用 WebUI 的人则把 OpenCode 当服务端跑，浏览器只是终端。

> "I use the WebUI. I have `opencode serve` running as a service on a dev box connected to my tailnet so I can work with it in the browser from any other device in the network." — anthonyIPH [c:50937264]
> （译文：我用 WebUI。我在连着 tailnet 的开发机上把 `opencode serve` 跑成服务，这样在网络里任何其他设备上开浏览器就能接着干活。）

这种玩法在远程场景里的体感最直接。

> "+1 on this. Keeping OpenCode on my build server and effortlessly switching from my laptop to my phone is a bliss.<br>Gets really close to Claude&#x2F;ChatGPT Cloud environments!" — wint3rmute [c:50937833]
> （译文：+1。把 OpenCode 放在构建服务器上，然后从笔记本无缝切到手机，这种感觉太爽了——已经很接近 Claude/ChatGPT 的云端环境了！）

已经在 Rune 上写应用的人，给出的是另一个理由：好做 QA。

> "I started building a new desktop app on Rune a couple of days ago for something at work (internal tooling, so happy to go with the pre-release maintenance). I have to say, the headless experience has been really nice for having my agents QA the app. It&#x27;s been really easy to optimize, and I&#x27;m looking forward to a V1.<br>Can&#x27;t offer much in the way of comparison with Electron, as I haven&#x27;t used it before." — eats_indigo [c:50937486]
> （译文：几天前我开始用 Rune 给工作里的一个东西写新的桌面应用（内部工具，所以我乐意用还在预发布维护阶段的版本）。得说，无头体验对「让我的 agent 去 QA 这个应用」来说非常舒服，优化起来也很容易，我很期待 V1。至于和 Electron 的对比我给不出多少，因为我没用过 Electron。）

### 六、迁移成本与换血

新版本没让所有人留下。有人直接从 GUI 换到了别的工具。

> "I love OpenChamber but I’ve moved to Orca, which is phenomenal. The Opencode GUI is clean and basic and probably enough most of the time, but isn’t quite trying to fulfill the ADE scope of features." — browningstreet [c:50937329]
> （译文：我挺喜欢 OpenChamber，不过我转到 Orca 了，体验非常好。OpenCode 的 GUI 干净、基础，多数时候够用，但它显然没打算把 ADE 那一整套功能都覆盖掉。）

也有人是被旧版本的代码质量赶走的。

> "Not sure if v2 is better but the code quality of v1 was so bad it drove me away as a user; if I have no patience to read the code of an open source thing I am not going to rely on it, and it was largely unreadable." — dofm [c:50937427]
> （译文：v2 是不是更好我说不准，但 v1 的代码质量差到把我这个用户赶走了——一个开源项目如果我连读它的代码都没耐心，那我就不会指望能依赖它，而 v1 基本没法读。）

对新桌面版试用后的评价则更具体。

> "I&#x27;ve been trying Orca for the past couple of days but ended up sticking with OpenChamber.<br>Orcas &quot;plan&quot; mode is literally like, write&#x2F;work on a plan no matter what. Ask a simple question, get a full plan, without an answer to the question.<br>The Remote Orca Servers and SSH Remotes are great in theory, but remotes aren&#x27;t exposed in the web ui. Openchamber recently added &quot;Machines&quot;, so now I can access all machines that host projects from any web browser via one address.<br>Orca&#x27;s multi-repo project is a very good idea though." — c-hendricks [c:50942335]
> （译文：这两天我在试 Orca，最后还是留在了 OpenChamber。Orca 的「plan」模式字面意义上就是：不管问什么，先给你写一份计划。你问个简单问题，拿到一整份计划，却拿不到那个问题的答案。Orca 的远程服务器和 SSH remote 理论上很棒，但 remote 在 web UI 里并没有暴露出来；OpenChamber 最近加了「Machines」，现在我能通过一个地址从任意浏览器访问所有托管项目的机器。不过 Orca 的多仓库项目这个想法确实很好。）

而最该被听见的是反对意见：换成 Rust 之后，臃肿可能只是换了个地方。

> "Hopeful but not hopeful. Just like J2EE bloat got overwhelmed by Kubernetes&#x2F;Microservices&#x2F;Kafka bloat. A lot of no-constraint vibe coded Rust bloat may become worse than Electron." — geodel [c:50938497]
> （译文：乐观，但也没那么乐观。就像 J2EE 的臃肿被 Kubernetes、微服务、Kafka 的臃肿盖过一样——大量没有约束、纯 vibe 出来的 Rust 代码，臃肿起来可能比 Electron 还糟。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 输家是 Electron 不是 JS | atomicnumber3 | Python 写 Qt 一样飞快，Electron 才是臃肿本身 |
| 语言影响很小 | atomicnumber3 | 框架够好时，写什么语言对用户体验影响很小 |
| 排版才是硬门槛 | dist-epoch | 好看的文字排版只能靠嵌 web 引擎 |
| Electron 就是 web 技术的非 web 应用 | krisoft | 它的标语就写着「用 JS/HTML/CSS 写跨平台桌面应用」 |
| 问题在框架臃肿 | nchagnet | Python 比 JS 慢，但 Qt 比 Electron 轻 |
| Electron 浪潮在退 | pjmlp | 这波用完即弃的 Electron 终于开始退潮 |
| 官方数字是营销 | elxr | 说实话这就是营销话术 |
| 更新日志有 AI 味 | AbuAssar | 「同一个 app，在你的浏览器里」——能塞「你的」就塞 |
| Chromium 才是原罪 | r_lee | DX 好没错，但每个 app 塞一整个浏览器引擎永远停在原型阶段 |
| TUI 还在重写 | neobrain | TypeScript 版 CLI 现在就吃几百 MB 内存 |
| 动态语言看到墙 | ksec | Laravel、Rails、PHP 都在往 Go 和 Rust 跑 |
| Rust 不适合 agent 时代 | vmg12 | agent 不会犯 Rust 专门防的那些错，Go 更合适 |
| 要强观点的语言 | buffalobuffalo | agent 就是想快速打补丁，更需要框架强制好结构 |
| Rust 难用是事实 | binary132 | 同等熟练度下写 Go 或 C++ 客观上更容易 |
| 该造 AI 时代的语言 | poszlem | 内存所有权都自动化了，还剩什么该手工验证 |
| Rust + WASM 是真的快 | seer | leptos 组件编译成 WebAssembly，瓶颈变成浏览器 |
| 别用 Zig 做 agent 项目 | dist-epoch | 社区会劝退 agent，LLM 找的 CVE 都不受理 |
| 指控被纠正 | teo_zero | 他们反的是用 LLM 写 Zig，不是让 LLM 用 Zig |
| 劝退不可能实现 | jazzypants | 让语言对 agent 更难，等于对人类更难 |
| LLM 很会 Zig | tilltheend | Zig 项目少但质量高，质量进了训练语料 |
| GUI 比 TUI 好用 | buibuibui | 尤其在手机和平板上，还能原生配对多台服务器 |
| OpenCode 当服务端用 | anthonyIPH | `opencode serve` 挂在 tailnet 上，任意设备开浏览器就干 |
| 云端体验的本地版 | wint3rmute | 放构建服务器上，从笔记本切到手机，爽到接近 Claude/ChatGPT 云端 |
| 无头模式利于 QA | eats_indigo | 让 agent 去 QA 桌面应用，headless 体验非常好 |
| 换到别的 GUI | browningstreet | OpenCode 的 GUI 干净够用，但没覆盖 ADE 那套功能 |
| 被代码质量赶走 | dofm | v1 读不动，就不会指望能依赖它 |
| 选型看 plan 模式 | c-hendricks | Orca 的 plan 模式会先给计划，不给答案 |
| Rust 也会臃肿 | geodel | 没约束的 vibe Rust 可能比 Electron 还糟 |

## 总体情绪

这帖最诚实的地方，是它暴露了 HN 读者的注意力在哪。版本号、性能数字、40MB 内存，这些一个都没被认真讨论；一条几百字的语言互喷能占掉半个楼层，一个被低估的成本——启动后后台还要下 134–186MB 浏览器引擎——基本没人提。真正有信息量的反而是边角料：TUI 还在从 TypeScript 往 Rust 迁、当前 CLI 就吃几百 MB 内存；插件运行时换成了 Psychoscript；Nix 包甚至临时不内置 Web UI。这些都写在更新日志里，只是没人问。

另一条情绪线是罕见的和气。大部分人并不真恨 JavaScript，他们恨的是每个应用都要背一整台浏览器这件事。于是 Rust 在这里几乎不是主角，而是一个更方便的理由：既然迟早要重写，那就重写成不需要塞 Chromium 的那种。语言之争反而是外溢出来的——AI 写代码会不会让语言选择本身失去意义、Rust 的价值到底还剩多少、Zig 社区连用 AI 找 bug 的报告都不受理，这些才是评论区真正在吵的东西。

讨论结尾时全场的态度也分成了两半：一部分人已经在新桌面上写起了内部工具，另一部分人已经在讨论要不要换到 Orca 或 OpenChamber，并且顺手把旧版的代码质量又骂了一遍。唯一没有分歧的只有一句共识——Electron 那个时代确实该结束了，至于是不是 Rust 接棒，等大家都升级完再说不迟。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | OpenCode ditches Electron for native Rust: up to 100x faster, 40 MB RAM（主帖，779 分 / 448 条评论） | <https://news.ycombinator.com/item?id=50936753> |
| 2 | OpenCode 官方更新日志 v2.6.0：Goodbye Electron: Native Desktop and Web on Rune | <https://opencode.ai/changelog/v2.6.0> |
| 3 | Rune 运行时（anomalyco/rune） | <https://github.com/anomalyco/rune> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 779 分 / 448 条评论，入库 117 条；主帖于 2026-12-18 00:16 UTC 入库，评论于 00:17 UTC 入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中版本号、性能数字、内存与安装包体积、浏览器引擎下载体积、兼容性要求、插件运行时与配对方式等事实来自 OpenCode 官方更新日志 v2.6.0 原文。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
