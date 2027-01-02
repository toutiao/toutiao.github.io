---
layout: post
title: >-
  Blood 语言的宣传数字拆解：终端快 60%、压缩快 40%、编译 150 毫秒，逐条重测后还剩多少
date: 2027-01-02
hn_id: 51156787
categories: [articles]
excerpt: >-
  逐条重测后：终端快 12–25%（Unicode 上反而慢 2.64 倍）、压缩快 16%–63%、
  JSON 解析快 8%、grep 快 30%。而那个 150 毫秒测的是 blood check，不是编译。
tagline: >-
  终端快 60% 实测 25%，Unicode 上还慢 2.6 倍；而那台「150 毫秒」的编译器，压根没在编译。
---

> 来源：HN 讨论主帖 [Blood language: More sweat and tears than proper benchmarking](https://news.ycombinator.com/item?id=51156787)（2027-01-02 05:49 UTC 上线，链接贴，提交者 ai_critic；外链为原文 gist [Exposing the Blood language as marketing trash](https://gist.github.com/fschutt/f5004ca49686f72116dcb2ee999c2fb1)，作者 fschutt，即 Azul.rs GUI 框架的作者，归档时 413 分 / 原始 151 条评论）。
>
> 关联帖：HN 发布贴 [The Blood programming language](https://news.ycombinator.com/item?id=51013015)（2026-12-22 20:37 UTC 上线，提交者 closetheloopdev，外链为 [github.com/anomalyco/blood](https://github.com/anomalyco/blood)，归档时 618 分 / 原始 319 条评论）。本篇为聚簇模式，覆盖两帖；第 2 帖的引文在行末以 `[thread 2]` 标注。
>
> 归档快照：主帖与 gist 正文于 2027-01-02 13:11 UTC 入库，归档评论 100 条（来自 77 个不同账号，其中 21 条为顶层评论），评论时间落在 2027-01-02 06:43 至 12:34 UTC；发布帖与仓库 README 于 2026-12-24 18:25 UTC 入库，归档评论 150 条（来自 116 个不同账号，其中 19 条为顶层评论），评论时间落在 2026-12-22 20:47 至 2026-12-24 17:11 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数；排名序按 Algolia `items` 接口返回的层级顺序还原。
>
> gist 正文在归档时被截断至 8000 字符，本篇的完整段落（含终端基准、压缩、JSON、grep、GBA 模拟器与提交量的逐项对照数据，以及效果系统与验证机制的逐段拆解）取自该 gist 的 raw 原文补全。

## 原文概要

2027 年 1 月 2 日 05:49 UTC，一个叫 ai_critic 的账号在 HN 开了一个链接贴，标题是「Blood language: More sweat and tears than proper benchmarking」，外链指向 fschutt 写的一篇 gist，标题《Exposing the Blood language as marketing trash》。归档时 413 分、原始 151 条评论。fschutt 在 HN 上不算有名号——他的 karma 只有 71，about 栏是空的——但他在正文里交代了自己的分量：过去八年断续开发 Azul.rs GUI 框架，从 2025 年中开始重度使用 agent，到 2026 年 10 月工具链才算「能用」，README 上至今还写着 not ready。他的论证起点因此很具体：如果一个基础 GUI 工具链需要一年多的 token 消耗才跑通，那么忽然冒出一个仓库，声称新语言一切快 40%、产出「小到荒谬」的二进制、迭代速度快 100 倍，还自带 GUI 系统和炫目营销视频，那么「我有点怀疑，或者干脆说很生气」。

被质疑的对象是 Blood——anomalyco 出品的一门系统级编程语言。发布贴在 2026 年 12 月 22 日 20:37 UTC 上线，归档时 618 分、原始 319 条评论。README 里的自我介绍是「一门用来构建任何东西的、蠢快（stupidly fast）的语言」，警告栏写着：early pre-alpha，1.0 之前不保证向后兼容，所有权检查器已知有漏洞，加密与 TLS 未经过审计，不要用在生产环境。技术上它是 Rust 路线的一个变体：编译到原生码和 WebAssembly，内存安全、无 GC、无生命周期参数，带增量检查（`blood check` 复用之前的结果，`blood test` 跳过结果不可能变化的测试）、属性测试（生成输入并把失败收缩成最小反例）、模型检查（在有限模型的每个可达状态上验证条件）、结构化并发、编译期代码生成（`@derive` 生成 JSON、命令行和 HTTP 代码），以及一整套自带库——原生 UI、SQL、HTTP、bsqlite（一个用 Blood 写的 SQLite 实现）、Parquet、MCP、gRPC。README 还给出一组自报数据：Blood 自己的代码库 360 万行，改一行编译函数后的检查耗时约 0.2 秒；benchmark 模块 gzip 后比 Rust 版本小 25% 到 27%。（这个 360 万行是仓库 README 的口径，视频里报的则是「编译器加标准库 150 万行」，两个数字指的不是一个范围。）

宣传视频是这件事的核心物料。视频里自称「Kid」的作者报了一串数字：终端引擎比 libghostty 快约 60%；压缩比 libdeflate 快约 40%、文件也更小；解压快约 20%；流式 JSON 解析器比 SIMD JSON 快近 20%；grep 平均比 Ripgrep 快 50%；在十亿行挑战里击败用 Rust 写的 FAST_1BRC，而且没用 unsafe；用 Blood 重写了 OpenCode 的 TUI，bun 版本超过 100 MB，Blood 版本只有 5 MB，打开会话快约 25 倍、内存少约 20 倍；Game Boy Advance 模拟器的可执行文件比自己的图标还小；编译器加标准库 150 万行，改一行重新检查要 150 毫秒；内存安全但没有生命周期标注，编译器自己算生命周期；还有内建 effect 系统和内建验证——「我们建模了一个任务调度器，将近 40000 个状态，故意塞了 7 个 bug，全部被抓到」。视频结尾是：「祝 2027 年成为 Blood 重写之年。圣诞快乐。」

fschutt 的 gist 就是把这段视频逐句拆开。前六节对应视频里的六个速度数字，结论是终端基准在公开渠道根本不存在（Blood 自己的 `bench/manifest.json` 把 terminal 列为 planned，对手是 vtebench 而不是 libghostty，PR #2251 甚至说明临时基准包测完就删了）；唯一公开的同版本对比来自 Kova 的独立 kvt 基准，几何平均是 blood-vt 0.106 秒对 libghostty-vt 0.133 秒，即快 1.25 倍，之后的构建只快 1.12 倍，最佳单项 light_cells 快 46%，但 unicode 一项 111 毫秒对 42 毫秒，慢 2.64 倍。压缩的 40% 部分成立，因为 Blood 的 `dispatch.blood` 用的是从 Meta 的 Zstandard optimal parser 重写的另一套算法，跟语言本身无关，代价是砍掉了流式压缩；JSON 的 20% 在对齐编译选项和内存分配后缩到 8%，而且只在五个用例里的两个赢；grep 的 50% 来自 ripgrep 的 `--sort path` 是单线程而 bgrep 是多线程，改平后是 30%；十亿行那个 0.79 秒找不到出处，而对照组 1.15 秒是直接从 2024 年那份 Rust 解答的 README 上抄的——那份仓库后来优化到了 0.26 秒。第七节讲编译速度：视频里的 150 毫秒测的是 `blood check` 这种语法检查，不是编译；同一个自举构建上真正的 edit-build 要 24.9 秒；在一百万行的合成工作区里，`check` 是 78 毫秒对 Cargo 的 541 毫秒（快 7 倍），但 `build --dev` 是 9.5 秒对 743 毫秒（慢 13 倍），冷启动 `--release` 是 62.5 秒对 41.8 秒。

最后一节转向语言设计。Rust 的 `&'a T` 在 Blood 里叫 `view T`、`view str`、`Vec<view T>`、`from { a, b }`；内建 effect 系统是一份硬编码的能力清单（`Fs`、`Clock` 等），副作用是直接掐死高阶函数，同时留了后门（`std.perf.now_ns()` 不需要 `.Clock`，`dbg()` 不需要 `.Stdio`）；内建验证验证的是一个手写的、48 字节抽象状态的任务调度器模型，而且从不拿去跑真实实现——fschutt 的结论是「它其实什么都没验证」。提交量表最后一行写着：Dec 22 发布当天 605 次提交，之后每天 685 到 999 次，直到 12 月 30 日。判定语是：「Blood 通过了 web-scale 认证。」

## 讨论焦点

### 一、速度数字，逐条缩水

拆解帖最尖锐的地方在于它没有说 Blood 慢，而是说每个数字都站不住。

> "Wait, so you&#x27;re telling me that based on your more accurate benchmarks this brand new vibe-coded programming language, less than three weeks old, is already 34% faster than ripgrep, 23% faster than libdeflate, 12-25% faster than libghostty and 8% faster than simdjson?<p>I gotta check out Blood!" — simonw [c:51157629]
> （等等，你是告诉我，根据你更准确的基准测试，这个不到三周大的、vibe-code 出来的编程语言，已经比 ripgrep 快 34%、比 libdeflate 快 23%、比 libghostty 快 12–25%、比 simdjson 快 8%？<p>那我可得去试试 Blood。）

Simon Willison 是在开玩笑——按重测后的数字，这些成绩其实相当能打。但他抓到的重点是：宣传数字的算法和宣传数字本身一样重要，而发布方只给了后者。

而最不能忍的是压缩那句。一门语言凭什么能让压缩算法吐出更小的文件。

> "I did a double take on that sentence as well. In what world would a different programming language cause a compression algorithm to emit a more compact representation… unless you’re comparing apples to oranges." — alex_suzuki [c:51159166]
> （那句话我也愣了两下。在什么世界里，换一门编程语言就能让压缩算法吐出更紧凑的结果……除非你是在拿苹果和橘子比。）

拆解帖给出的答案是：Blood 的压缩库换了算法（从 Zstandard optimal parser 重写），所以输出小 0.1% 到 2.3%，速度也快了——但这不是语言的功劳。真正的问题在于宣传文案把这笔账记在了语言头上，而且顺手砍掉了流式压缩这个在真实场景里更重要的能力。

### 二、150 毫秒测的不是编译

这一节是整篇帖子的枢纽，也是评论区吵得最凶的地方。

> "Blood is generally slower than rust on incremental compile, even on their own benchmarks. (Which this article brings into question.) The thing blood is proud of in their video is an extremely fast incremental syntax checker, “blood check” which doesn’t actually compile. It just looks for syntax errors and issues like borrow checker violations. Useful, but definitely not a real compile." — leopd [c:51157152]
> （即使按他们自己的基准，Blood 的增量编译也比 Rust 慢。（这篇帖子正是要质疑那些基准。）Blood 在视频里引以为傲的是那个极快的增量语法检查器「blood check」，它根本不编译。它只查语法错误和借用检查违规。有用，但确实不是一次真正的编译。）

> "They say it concerns a check. They don&#x27;t claim it&#x27;s a compilation step:<p>&quot;_rechecking_ a one-line change takes 150 milliseconds, and we&#x27;re still making that faster.&quot;<p>And it&#x27;s useful since the agent can edit and do a check without compiling many times." — coldtea [c:51158589]
> （他们说的是 check，没说那是编译这一步：<p>「_重新检查_ 一行改动要 150 毫秒，我们还在让它更快。」<p>而且这确实有用，因为 agent 可以改完就跑一次 check，不用反复编译。）

有人真的去跑了。

> "I asked Claude to run a small trial on my game dev project:" — valvar [c:51157961]
> （我让 Claude 在我的游戏开发项目上跑了一组小规模实测：）

valvar 在 M2 Pro 上用 Blood 0.0.26 测自己那个游戏项目，结论是增量编译全面落后于 Rust：

| 编译耗时（秒） | Rust | Blood |
|---|---:|---:|
| 小改动，原样 | 0.81 | 2.56 |
| 小改动，+4,400 行生成代码 | 0.84 | 1.95 |
| 小改动，+19,400 行生成代码 | 0.97 | 2.65 |
| 自有代码全量重建 | 13.0 | 8.0 |
| 全量重建，+4,400 行生成代码 | 13.2 | 8.3 |
| 全量重建，+19,400 行生成代码 | 14.0 | 16.8 |

他自己标注了三处不可比：Blood 跑在沙箱里、没有共享缓存；全量重建对 Rust 是 `cargo clean -p`、对 Blood 是全部类型改名；GPU 那一组两边的 WGSL 与 math 模式强制对齐才比。同一批数据里 Rust 唯一明显输的是「自有代码全量重建」的原始状态（13.0 秒对 8.0 秒）。

那 Rust 自己的快速编译计划呢？有人把它翻了出来。

> "The most surprising fact to me is that Rust could be just as fast at recompile times, but the project was frozen due to... lack of funding?<p><a href="https:&#x2F;&#x2F;goals.rust-lang.org&#x2F;2026&#x2F;roadmap-fast-builds.html" rel="nofollow">https:&#x2F;&#x2F;goals.rust-lang.org&#x2F;2026&#x2F;roadmap-fast-builds.html</a><p>&gt; The project owner reported on November 19, 2026:<p>&gt; The goal is blocked on funding" — k_bx [c:51157120]
> （最让我意外的事实是，Rust 本来可以在重编译速度上做到一样快，但这个项目因为……缺钱被冻结了？<p>Rust 2026 路线图 fast-builds 页面。<p>项目负责人在 2026 年 11 月 19 日报告：目标是卡在资金上。）

紧接着有人补了资金流向：Cranelift 的 65k 美元由 OpenAI 和 AWS 出资，Relink Don't Rebuild 的 70k 和多态化则没有赞助方。也有人泼了盆冷水——`cargo check` 从来不是大问题，大问题是从改代码到看到运行结果的整条循环。

### 三、魔法在库重写里，不在语言里

这一节是评论里最有价值的分水岭：快是快，但快在哪。

> "Isn&#x27;t the point of the gist that this has little-nothing to do with Blood the language and entirely to do with LLVM being a very good optimizer&#x2F;backend?<p>My read is that essentially a vibe-rewrite of any of these libraries in any language LLVM understands, you could probably achieve similar results, including in Rust or C or C++ or Zig..." — lalitmaganti [c:51157655]
> （这篇 gist 的重点不正是：这些成绩跟 Blood 这门语言几乎无关，完全归功于 LLVM 是个非常好的优化器/后端？<p>我的理解是：把这堆库用任何 LLVM 能编译的语言 vibe 重写一遍，大概率也能拿到类似结果，包括用 Rust、C、C++ 或 Zig……）

lalitmaganti 干脆自己做了实验。他把 Blood 的 libdeflate 反向 vibe-port 回 Rust，仓库的第一个 commit 是对 Blood 版本的 100% 输出忠实移植，第二个 commit 里 AI 自己意识到可以引入线程，于是快了 5 倍。

> "Here&#x27;s a (small piece of) proof that it&#x27;s not the language but the fact that AI is rewriting it; my vibe-port of Blood&#x27;s libdeflate to Rust:" — lalitmaganti [c:51158460]
> （这是（一点点）证据，说明快的不是语言，而是 AI 在重写这件事本身；我 vibe-port 的 Blood 版 libdeflate 到 Rust：）

dgunay 把机制说得更细。

> "Having seen the benchmarks and counter-benchmarks, I&#x27;m guessing that what actually happens when you vibe-port something to Blood from Rust and see a real speedup is 1) Blood&#x27;s built-in skills and added language features nudge the agents to do the more performant thing 2) the agents pick a lot of low-hanging fruit and undo cruft in the source brownfield project. That would explain why very often the performance gains can be backported into the Rust implementation.<p>I also think that Anomaly was probably aware of the dishonesty of their claims and deliberately chose to publish those benchmarks to help the language go viral. They have proven themselves adept marketers, and unfortunately in the ragebait&#x2F;Cluely meta of software marketing, the author has no choice but to either take this lying down or play into their strategy by clapping back." — dgunay [c:51158065]
> （看完基准和反基准，我猜的是：当你把一个东西从 Rust vibe-port 到 Blood、看到真实提速时，实际发生的是 1) Blood 自带的 skills 和新增语言特性在提示 agent 去做性能更好的写法；2) agent 摘掉了很多低垂的果实，清理了原有 brownfield 项目里的历史包袱。这能解释为什么这些提速往往可以反向移植回 Rust 实现。<p>我还认为 Anomaly 大概知道自己那些宣称是不诚实的，并且刻意选择发布这些基准，好让这门语言出圈。他们已经证明了自己是熟练的营销者；而不幸的是，在软件营销这个 ragebait/Cluely 的元游戏里，作者除了躺平认了或者顺着对方的策略反击之外，没有别的选择。）

有一层判断被明确摆到台面上。

> "I don&#x27;t understand your point.  Stopping to read there is <i>not </i>good advice.<p>The performance improvements are not due to the Blood language, but due to algorithmic changes added during porting.  The performance improvements are also possible in the source language.<p>In short: the benchmarks are dishonest." — smokel [c:51158325]
> （我不理解你的观点。读到那里就停下不是一个好建议。<p>这些性能提升不是因为 Blood 这门语言，而是移植过程中引入的算法改动。这些性能提升在源语言里同样做得到。<p>一句话：这些基准不诚实。）

### 四、效果系统、生命周期与「验证」

速度之外，拆解帖对语言设计本身的评价更不留情面：`SECURITY.md` 承认「检查器仍然接受一些不安全的程序」；`view T` 就是 Rust 的 `&'a T` 换了个名字；effect 系统是一份硬编码清单，且掐死了高阶函数；「内建验证」验证的是一个手写模型，从不对着真实实现跑——「它其实什么都没验证」。

评论区的反应分成两半。

> "I still think at default Blood indeed produces smaller and faster programs than Rust, but the price (like with many LLM optimisations) is safety, coverage and stability, no surprises.<p>And to play a bit a devil advocate - without those marketing claims no one would have ever try this language, so with benchmarks you always cherry pick the ones that shows the best." — fessguid [c:51157824]
> （我还是觉得默认状态下 Blood 确实能产出比 Rust 更小更快的程序，但代价（和很多 LLM 优化一样）是安全性、覆盖度和稳定性，以及没有意外。<p>再魔鬼代言一下——没有那些营销宣称，根本不会有人试这门语言，所以做基准时你总得挑最好看的那些报出来。）

而从「为了性能去写一门新语言」这个前提出发的反对更根本。

> "Writing a new programming language for the purpose of performance seems like the worst of both worlds. You&#x27;re still A) relying on a (flawed, as all compilers are) compiler for optimization and B) don&#x27;t have access to a suite of libraries that prevent you from wasting tokens.<p>Writing Rust or C++ with inline asm makes a lot more sense. A faster Rust compiler (why not?) would be a better (still wasteful) use of a huge number of tokens if they&#x27;re burning a hole in your pocket." — xyzsparetimexyz [c:51157776]
> （为了性能去写一门新编程语言，似乎是两头都不讨好。你还是 A) 依赖编译器（所有编译器都有缺陷）来做优化，B) 又拿不到一整套能防止你浪费 token 的库。<p>写 Rust 或 C++ 加内联汇编合理得多。一个更快的 Rust 编译器（为什么不呢？）会是对巨额 token 更好的（虽然依然浪费的）用法——如果他们钱多到烧得慌的话。）

> "I&#x27;m sympathetic to cherry picking, but this is mostly just fabrication if you read the article.<p>I don&#x27;t think you can justify lying with &quot;well if I hadn&#x27;t nobody would try it&quot; - maybe they wouldn&#x27;t try it because it&#x27;s not interesting enough to actually stand on its own merits.<p>It&#x27;s a shame because there are some numbers in there that do actually win, but they&#x27;re inflated&#x2F;obfuscated enough that I read this (not having heard of this language before) and come away with a rather low opinion of the language." — aidanhs [c:51158148]
> （我对挑数字有点同情，但如果按这篇文章来读，这基本上就是捏造。<p>我觉得你没法用「不这么说就没人试」来给撒谎开脱——也可能只是因为它不够有趣、靠自己站不住脚，所以没人试。<p>可惜的是里面确实有几个真能赢的数字，但它们被吹大和搅浑到了一个程度：我读这篇之前根本没听说过这门语言，读完之后对它的印象相当低。）

### 五、真在用的人，和「我玩得很开心」模板

最有意思的部分不是批评，是真有人在用。

> "I actually tried it and had codex implement a minimal wayland shell purpose built for me in blood. The results are mindboggling. Took 10 minutes to get something that both looked and performed great in a &lt;1MB binary. The entire language tooling is built around agentic development and it definitely shows. I might not use it for any production code right now, but for personal slop projects it performs way better than anything else I tried so far." — mgrandl [c:51158259]
> （我真的试了，让 codex 用 blood 实现了一个专为我定制的极简 wayland shell。结果让人头皮发麻。10 分钟就搞出一个外观和性能都不错、体积不到 1 MB 的二进制。整套语言工具链就是围绕 agentic 开发建的，这一点确实看得出来。我现在还不会拿它写生产代码，但就个人向的 slop 项目而言，它比我试过的其他任何东西都好用。）

> "I&#x27;ve been building all kinds of stuff with blood over the last week and I&#x27;ve been having more fun with it than I&#x27;ve had with new tech in a long time. It&#x27;s just so easy to crank out really polished and performant apps with it.<p>I&#x27;ll leave the language turf wars for other people to fight." — cageface [c:51157588]
> （过去一周我用 blood 做了各种各样的东西，比我很久以来接触任何新技术都开心。它就是很容易就能做出打磨精良、性能又好的应用。<p>语言战争我就留给别人打吧。）

> "I had AI turn my Rust proto parser to Blood. And it did deliver, compiles are faster (when i change), performance is almost identical (blood wins by a small margin), but the syntax &#x2F; testing is nicer in blood, as the lifetimes was a big wart in the rust design.<p>My proto parser does a run daily for 2-7M proto messages, nothing eye watering, but still something i need native for. So far blood did deliver, and i know its pre alpha so i dont care about it not being fully &quot;correct&quot;." — phplovesong [c:51158018]
> （我让 AI 把我的 Rust proto parser 转成了 Blood。它确实交付了：编译更快（我改动的时候），性能几乎一样（Blood 小幅领先），而且语法和测试体验更好，因为 lifetimes 是 Rust 设计里的一只大 wart。<p>我的 proto parser 每天要跑 200 万到 700 万条 proto 消息，不算吓人，但我确实需要原生实现。到目前为止 Blood 确实交付了，我知道它还在 pre alpha，所以它没做到完全「正确」我不在乎。）

但「我玩得很开心」这句话本身也被盯上了。

> "Is <i>I&#x27;ve been having more fun  than I&#x27;ve had in a long time</i> the tech equivalent of the “I’m having a blast” meme we’ve been seeing in the gaming world?<p>Whenever someone disagrees with claims of some AI tech, the “I’m having a ton of fun” comments pop up like mushrooms in the wet." — sph [c:51158830]
> （「我比很久以来都开心」这句，技术圈版本的「I'm having a blast」梗吗？我们在游戏圈已经见过太多次了。<p>每当有人对某项 AI 技术的宣称表示异议，「我玩得太开心了」这类评论就像湿蘑菇一样冒出来。）

### 六、为 agent 而生的语言，这成立吗

Blood 的自我定位之一是「给 agent 用的语言」，而这恰恰是评论里分歧最大、也最有信息量的一段。

反对派的理由很实际。

> "What does &quot;specifically designed for agents&quot; actually mean? Agents are great at writing code in established languages, and they have lots of samples in their training sets for those. We don&#x27;t need new languages for agents, especially since you would need to spend a lot of context to teach your agent how to write the language." — Kwpolska [c:51157812]
> （「专门为 agent 设计」到底是什么意思？agent 本来就擅长写成熟语言的代码，训练集里这类样本多的是。我们不需要给 agent 造新语言，尤其是你还得花一大把 context 去教 agent 怎么写这门语言。）

支持派则从 LLM 的工作原理出发。

> "I&#x27;m always surprised by this question on here. That isn&#x27;t how LLMs work. Most of my research right now is designing new languages and writing in those new languages with very little data is something it excel at. If you remember that LLMs are prediction machines and not knowledge bases and that all of our languages work essentially the same, it&#x27;s less surprising.<p>You don&#x27;t need to trust me. Go make up a new grammar in Gemini. Give it some semantics, refining it until it has no more questions. Ask it to write you a bunch of examples. It&#x27;ll never mess up.<p>(I don&#x27;t know anything about Blood specifically though, so I&#x27;m not defending any of their claims or rebuttals.)" — guerrilla [c:51158211]
> （我总是对这里出现这个问题感到惊讶。那不是 LLM 的工作方式。我现在的研究大部分就是设计新语言、用很少的数据在这些新语言里写东西，而这恰好是它擅长的。记住 LLM 是预测机器而不是知识库，而且我们所有语言本质上是一样的，就没那么奇怪了。<p>你不用信我。去 Gemini 里现编一套语法，给它一些语义，磨到它没有疑问为止，让它给你写一堆例子。它不会乱来。<p>（不过我对 Blood 本身一无所知，所以我不是在替他们的任何宣称或反驳辩护。））

一个折中的说法是：新语言的优势可能不在于「更强大」，而在于「没有坑」。

> "Without arguing that blood does or does not actually do it - that seems completely possible to me. A LLM may have absorbed reams of docs on the sharp edges and fun gotchas of existing languages, but I&#x27;d still bet on a language that just doesn&#x27;t have them. Hypothetically, if rust came out today, I&#x27;d be quite unsurprised if human and machine alike were immediately better with it than C, just because it has fewer footguns and more ways to statically verify things (which is extra good for LLMs). Whether blood manages such an improvement is for others to show, but it&#x27;s not <i>inherently</i> impossible." — yjftsjthsd-h [c:51157989]
> （先不讨论 Blood 到底做到没做到——在我看来这完全有可能。LLM 或许吸收了大量关于现有语言那些尖角和有趣坑的文档，但我还是押一门没有这些坑的语言。假设 Rust 是今天才出现的，我不会惊讶人和机器都立刻比 C 更擅长用它，只因为它更少踩雷、更多东西可以静态验证（这对 LLM 尤其有利）。Blood 能不能带来这种改进得让别人证明，但它并非本质上不可能。）

而对手艺活儿本身，评价就没那么客气了。

> "LLMs are excellent at producing small snippets of correct code in a new language (assuming you actually have specified formal semantics) but they are fairly bad at coming up with &quot;creative&quot; applications of new language features, or structuring large programs in those new languages coherently. (They are bad at structuring large programs in existing languages today.)" — tylerhou [c:51158532]
> （LLM 非常擅长在一门新语言里写出正确的小片段代码（前提是你真的给出了形式语义），但它相当不擅长想出语言特性的「创造性」用法，也不太擅长在这些新语言里连贯地组织大型程序。（它们今天在现有语言里组织大型程序也很差。））

还有一条来自生产实践的反驳，方向反而是「别用 DSL」。

> "just last month we transitioned from an internal DSL to a library, because our benchmarks showed that token costs were higher when Codex or Claude wrote the DSL, even though it&#x27;s easier to write for humans." — saithound [c:51158443]
> （就在上个月，我们把一个内部 DSL 换成了库，因为基准显示当 Codex 或 Claude 写那个 DSL 时 token 成本更高，尽管它对人来说更容易写。）

### 七、发布贴里的老问题：谁写的，算不算新

同一门语言在 12 天前的发布贴上已经被问过一遍，答案现在看更清楚了。

> "How much is human written? I’m looking at tens of PRs being running in CI at the same time.<p>Really, this flood of vibe coded languages adds nothing. Your wasting your tokens buddy" — rsrsrs86 [c:51013234] [thread 2]
> （有多少是人写的？我看 CI 里同时跑着几十个 PR。<p>说真的，这一波 vibe coded 语言什么也带不来。你在浪费自己的 token，伙计。）

> "Human-written and novel are orthogonal concepts. And in 2026, &quot;was this code written using AI&quot; is a very strange question to ask." — gkbrk [c:51013302] [thread 2]
> （「人写的」和「有创新」是两个正交的概念。而且在 2026 年，「这段代码是用 AI 写的吗」是个非常奇怪的问题。）

> "The root question is &quot;did anyone claiming ownership of this code give a shit what it looked like or how it worked?&quot;<p>To that end, the question &quot;was this written using AI&quot; is a proxy, and not a precise one either. However, 95 times out of a hundred, there&#x27;s a strong correlation, and the answer is &quot;no, nobody really looked&quot;" — dimator [c:51017227] [thread 2]
> （根本的问题是「那些声称拥有这份代码所有权的人，有没有在乎过它长什么样、怎么工作？」<p>从这个角度说，「这是不是 AI 写的」是个代理指标，而且并不精确。但一百次里有九十五次两者强相关，答案是「没有，根本没人看过」。）

至于新不新，发布贴上就已经有了答案。

> "What’s new about this language that hasn’t been tried before, and what’s taken from other languages<p>Because its not obvious from the landing page really<p>For example, take a look at Koka, Flix, Futhark, they have nice pages, pages used to be better prior to AI" — rsrsrs86 [c:51013719] [thread 2]
> （这门语言有什么是以前没人试过的新东西，又有哪些是从别的语言拿来的？<p>因为从落地页真的看不出来。<p>比如说，去看看 Koka、Flix、Futhark，它们的页面都很漂亮，而在 AI 之前页面做得更好。）

> "Not novel at all.. there are many languages with similar features." — cyrusmsk [c:51020351] [thread 2]
> （一点都不新……有很多语言有相似的特性。）

他后面还补了两句：特性清单还在整理中，但就算你点开清单里随便几个链接——也会发现有一大堆类似的语言。清单他自己建在 [github.com/cyrusmsk/awesome-slop-languages](https://github.com/cyrusmsk/awesome-slop-languages)。

也有当场入坑的。

> "I&#x27;m sold, off to rewrite Ende and Disc!<p>EDIT: Nvm, the benefits are slim. Cool project though!" — NetOpWibby [c:51014340] [thread 2]
> （我被说服了，这就去把 Ende 和 Disc 重写一遍！<p>编辑：算了，收益不大。不过是个好项目。）

### 八、HN 还是不是照妖镜，以及一个名字

拆解帖里最尖锐的一句判断是：几个月前这样的帖子早会被投票赶下 HN 首页了。这条在评论区立刻挨了反驳。

> "I think we had a ton of projects with big promises which didn&#x27;t hold up to scrutiny on the front page.<p>The V language comes to mind immediately." — riffraff [c:51157611]
> （我觉得首页上一直有大量承诺很大、经不起细看就能看穿的项目。<p>V 语言立刻就想起来了。）

> "Not really. Lots of hardworking folks who use rigorous standards in testing get pretty spun up about people making false claims. Saying &quot;but you are very upset at these false claims&quot; doesn&#x27;t lend the claims legitimacy." — AnneTrotter [c:51158301]
> （其实不是。很多用严格测试标准勤恳做事的人，看到有人做虚假宣称会相当激动。说「但你只是对这些虚假宣称太生气了」，并不能给这些宣称带来合法性。）

而作者那句最狠的断言——「Felix 定律：每一次 AI 辅助的项目宣称自己大幅超越了同类最佳，它就是彻底的垃圾」——本身就建立在 HN 有能力识别这一点的前提上。有人指出这个前提可能已经失效了。

> "As someone who does my best to actually make good, high quality software (sometimes with, sometimes without AI) this gist made me die inside. I don&#x27;t think I will ever understand how people can pull marketing cons like this and live with themselves. Especially with a programming language -- if they really knew what they were doing and understood programming language theory and design (and even more relevant, just... Basic computing knowledge) they would know that any claim you make with a &quot;new&quot; language is rather easy to falsify these days if you aren&#x27;t careful about it." — ethin [c:51157509]
> （作为一个尽力做出真正好的、高质量软件的人（有时用 AI，有时不用），这篇 gist 让我心都凉了。我永远无法理解人怎么能搞这种营销骗局还照常过日子。尤其是一门编程语言——如果他们真的知道自己在做什么、懂编程语言理论与设计（更要紧的是，懂一点最基础的计算机知识），他们就该知道，如今任何一门「新」语言做的任何宣称，只要不小心，都很容易被证伪。）

最后一节的分量被分给了名字。

> "The name blood for a programming language is ... stupid." — shevy-java [c:51157544]
> （编程语言叫 blood 真是……蠢。）

后面他列了一串蠢名字：A、B、C、C#、D、C++、Java（该死的咖啡）、JavaScript、Ruby、Python、Falcon 等等。但即便如此，他觉得 Blood 这个名字依然排得相当相当靠后——取个好名字本来就难，而它还偏偏排在最末尾那一档。

> "It&#x27;s interesting, linguistically, to see an AI reach for organic equivalents as its naming convention. Like, blood is a major component of humans, Kid is a word for a human. This is a way of comparing the building blocks of AI to the building blocks of organics humans.<p>It&#x27;s a dramatic and imperfect comparison- for AI, electricity or packets seem closer to the function blood serves in the human body. But the impact of the word blood on humans is stronger than most others, because it&#x27;s a visual signal our brains inherently respond very strongly to, as it indicates danger and damage." — AnneTrotter [c:51158334]
> （从语言学角度看，看一个 AI 拿有机的对应物当命名习惯挺有意思的。比如 blood 是人类的主要组成部分，Kid 是指人。这是一种把 AI 的构成要素和人类有机体的构成要素做类比的方式。<p>这是个戏剧化且不完美的类比——对 AI 来说，电或者数据包看起来更接近 blood 在人体里承担的功能。但 blood 这个词对人的冲击比大多数词更强，因为它是人脑天生反应极其强烈的视觉信号，代表危险和伤害。）

> "This is empirically wrong. The goal of the name is to get attention. They did and it succeeded." — resiros [c:51158652]
> （这是经验上就错的。这个名字的目标就是博取关注。他们做到了，而且成功了。）

> "It&#x27;s just begging for someone to make another memelang called Crip." — userbinator [c:51157917]
> （这就等着有人再造一门叫 Crip 的 memelang 呢。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 重测后的成绩依然能打 | simonw | 比 ripgrep 快 34%、比 libdeflate 快 23%，不到三周的 vibe 语言，我得试试 |
| 压缩那句最不能忍 | alex_suzuki | 换语言不可能让压缩算法输出更紧凑，除非在比苹果和橘子 |
| 150 毫秒是 check 不是编译 | leopd | 增量编译按他们自己的基准也比 Rust 慢，blood check 只是语法检查 |
| 宣传方没说错，只是没提 | coldtea | 原文写的是 rechecking 一行改动 150 毫秒，而且这对 agent 确实有用 |
| Rust 自己就能更快，卡在缺钱 | k_bx / bliu94 | Rust 快速编译计划因资金冻结，Cranelift 的 65k 由 OpenAI 和 AWS 出 |
| 快的不是语言，是 AI 重写 | lalitmaganti | LLVM 后端 + vibe 重写，用 Rust/C/C++/Zig 也能拿到类似结果 |
| 反向移植可证 | lalitmaganti | 把 Blood 的 libdeflate vibe-port 回 Rust，第二个 commit 引入线程后快了 5 倍 |
| 提速来源是提示词与清理 | dgunay | 语言特性提示 agent 写更好的代码，加上摘低垂果实，所以能反向移植回 Rust |
| 基准不诚实 | smokel | 提升来自移植时引入的算法改动，在源语言里同样做得到 |
| 效果系统与生命周期不成立 | fessguid | 默认确实更快更小，代价是安全性、覆盖度和稳定性 |
| 为性能写新语言是两头不讨好 | xyzsparetimexyz | 既依赖编译器又缺库，不如写 Rust/C++ 加内联汇编，或者让 Rust 编译更快 |
| 基本是捏造 | aidanhs | 有几个真能赢的数字，但吹大和搅浑到让人对这语言印象很低 |
| 真的在用，还挺爽 | cageface / mgrandl | 10 分钟做出不到 1 MB 的 wayland shell，比试过的其他任何东西都好用 |
| 但「玩得很开心」是话术模板 | sph | 一有人质疑 AI 技术的宣称，这类评论就像湿蘑菇一样冒出来 |
| agent 不需要新语言 | Kwpolska | 还得花一大把 context 教 agent 怎么写这门语言 |
| LLM 学新语言是强项 | guerrilla | LLM 是预测机器不是知识库，现编一套语法它也不会乱来 |
| 新语言的优势是没有坑 | yjftsjthsd-h | LLM 吸收了现有语言的坑，押一门没有坑的语言 |
| LLM 写不了大型程序 | tylerhou | 擅长正确的小片段，不擅长创造性用法和大型程序组织 |
| DSL 的 token 成本更高 | saithound | 上个月从内部 DSL 换成库，因为 Codex 写 DSL 的 token 成本更高 |
| 「谁写的」是错问题 | gkbrk / dimator | 人写与否和有无创新正交；真正该问的是有没有人认真看过 |
| 一点都不新 | rsrsrs86 / cyrusmsk | Koka、Flix、Futhark 都有相似特性，清单里会有一堆同类 |
| HN 早就见过这种项目 | riffraff | V 语言立刻就想起来了，首页一直有经不起细看的承诺 |
| 生气不等于宣称成立 | AnneTrotter | 严格测试标准的人对虚假宣称会激动，但那不构成宣称合法 |
| 名字是败笔 | shevy-java | 编程语言叫 blood 是蠢，排名相当靠后 |
| 名字的目标就是注意力 | resiros | 经验上错，他们做到了而且成功了 |

## 总体情绪

两篇帖子的合力，恰好把这件事的两头都钉住了。发布贴是营销的完整样本：一个预 alpha、所有权检查器有已知漏洞、加密与 TLS 未审计的语言，配一段 AI 配音的炫目视频，发布当天 605 次提交，之后每天近千次。拆解贴则是逐条对照表的工程审计：把每个数字的来源、测量条件、对手版本、可复现路径摊开，然后指出条件一对平，60% 变 25%、40% 变 16% 到 63%（取决于压缩级别）、50% 变 30%，150 毫秒那台机器压根没在编译。

但真正决定读者态度的，不是这两个极端，而是夹在中间的几十条评论。这门语言在十天内长出了真实用户：有人用它做 wayland shell，有人把 Rust 的 proto parser 迁过去，有人说语法和测试体验比 Rust 好，因为 lifetimes 是个大 wart。批评者自己也承认：修正后的数字对一个不到一个月的语言来说已经够接近 Rust，有些地方甚至更好。真正的争点因此不在「Blood 是不是垃圾」，而在「这些成绩该怎么归因」——归给语言，还是归给 LLVM 后端、归给 AI 重写时顺手摘掉的低垂果实。

而即使在最激烈的争吵里，没有人真的否认那个更大的问题：一门新语言声称自己大幅超越同类最佳时，最该被追问的从来不是它快不快，是它拿什么比的、比的什么时候、在什么编译选项下。宣传数字和它背后的条件必须一起发布，否则它们就不是数字，是修辞。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Blood language: More sweat and tears than proper benchmarking（HN 主帖，413 分 / 151 条评论） | <https://news.ycombinator.com/item?id=51156787> |
| 2 | Exposing the Blood language as marketing trash（拆解原文 gist） | <https://gist.github.com/fschutt/f5004ca49686f72116dcb2ee999c2fb1> |
| 3 | The Blood programming language（HN 发布贴，618 分 / 319 条评论） | <https://news.ycombinator.com/item?id=51013015> |
| 4 | anomalyco/blood（Blood 语言仓库，MIT 协议） | <https://github.com/anomalyco/blood> |
| 5 | azul.rs（fschutt 的 GUI 框架，本篇作者自述的开发背景） | <https://azul.rs/> |
| 6 | blood-deflate-rs（lalitmaganti 的 Rust 反向移植实验） | <https://github.com/LalitMaganti/blood-deflate-rs> |
| 7 | Rust 2026 路线图 fast-builds（k_bx 引用的 Rust 快速编译计划） | <https://goals.rust-lang.org/2026/roadmap-fast-builds.html> |
| 8 | awesome-slop-languages（cyrusmsk 整理的同类语言清单） | <https://github.com/cyrusmsk/awesome-slop-languages> |

## 免责声明

<div class="disclaimer">

本摘要基于 HN 归档评论、两帖外链正文与仓库 README 整理（主帖 51156787 归档时 413 分 / 原始 151 条评论，归档入库 100 条，来自 77 个不同账号，其中 21 条为顶层评论，评论时间 2027-01-02 06:43 至 12:34 UTC；发布贴 51013015 归档时 618 分 / 原始 319 条评论，归档入库 150 条，来自 116 个不同账号，其中 19 条为顶层评论，评论时间 2026-12-22 20:47 至 2026-12-24 17:11 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；`[thread 2]` 表示引自发布贴 51013015。引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数；评论排名序按 Algolia `items` 接口返回的层级顺序还原。

主帖 gist 正文在归档时按 8000 字符截断，本篇引用的终端基准、压缩、JSON、grep、GBA 模拟器与提交量等逐项对照数据，以及效果系统与验证机制的逐段拆解，取自该 gist 的 raw 原文（commit d5a3c997）补全。原文引用的第三方材料包括 Kova 的 kvt 基准、cocoa-xu/blood-test 的压缩对照，以及 gist 中以 DeepSeek 名义给出的终端基准检索结论，本站未独立复核。

以下内容为评论者本人或原文作者本人的判断，本站未予确认：各条重测数字与对照表、Blood 效果系统「掐死高阶函数」与「验证什么都没验证」的判断、提交量统计、以及发布贴作者身份与评论区所述主要作者 kitlangton 的关系。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
