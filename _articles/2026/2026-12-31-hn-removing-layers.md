---
layout: post
title: >-
  「下一波软件创新来自拆掉抽象层」：401 分热帖吵的是「抽象到底该留着还是拆掉」
date: 2026-12-31
hn_id: 51105149
categories: [articles]
excerpt: >-
  一段 Kotlin 的 Spring Boot 查询接口，要看懂它得同时掌握方法名推导 SQL、ORM 映射、注解路由，
  再往下还有 JVM、系统调用和查询优化器。作者说 AI agent 让「拆掉这一层」变便宜了，401 分、266 条评论的
  HN 热帖吵翻的却是：拆掉的到底是抽象，还是维护它的能力。
tagline: >-
  抽象拆得掉，维护那层的人拆不掉。
---

> 来源：HN 讨论主帖 [The next wave of software innovation will come from removing layers](https://news.ycombinator.com/item?id=51105149)（2026-12-29 15:33 UTC 上线，链接贴，HN 提交者 theanonymousone，外链为原作者 Sergey Tselovalnikov（SerCe）的博客 [serce.me]，帖中作者本人也以 SerCe 名义回过评论(https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers)；归档时 401 分 / 266 条评论）。
>
> 归档快照：主帖外链正文于 2026-12-30 19:19 UTC 抓取入库（正文 8000 字符，为归档截断长度，文末 "An Update" 补充章节另经原站核对）。归档评论 132 条（原始 266 条，来自 103 个不同账号），评论时间落在 2026-12-29 16:34 至 2026-12-30 16:23 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：归档中未见同一主题的高分 HN 帖可并入（相邻的 JavaScript 框架成本、Show HN 项目等指向不同对象）。

## 原文概要

主帖是一篇博客长文，命题只有一句：软件系统是靠一层层抽象堆起来的，而抽象之所以存在，只是因为人脑装不下；现在 AI agent 改变了这个前提，下一波软件创新会来自「减层」而不是「加层」。开篇先搬出 David Wheeler 的名言 "Any problem in computer science can be solved with another level of indirection."，然后立刻接上它的孪生句："… except for the problem of too many levels of indirection."

作者举的例子是一段 Kotlin + Spring Boot 的订单查询接口：`@Entity` 标注的 `Order` 数据类、`JpaRepository` 派生的 `findByCustomerIdAndPaidTrue`、加上一个 `@GetMapping("/total/{id}")` 的控制器，十几行代码就得到一个能查某个客户已付款订单总额的 HTTP 端点。问题在于，要真正搞明白这段代码跑起来发生了什么，至少得同时掌握三件事：Spring Data JPA 怎么从方法名 `findByCustomerIdAndPaidTrue` 里推导出一条 SQL；底层的 Hibernate 怎么把这条查询翻译成 SQL、再把结果行映射回对象；Spring MVC 怎么读懂注解完成请求路由和响应序列化。再往下还有 HTTP 协议与网络通信、JVM 与 JIT 对 Kotlin 字节码的编译、IO 触发的系统调用与操作系统交互，以及数据库那一侧的 JDBC、查询优化器选执行计划、一路追到磁盘读取。文章配了一张仿 xkcd 2347 的「Nebraska」塔图，自上而下依次是第三方库与框架、语言运行时、操作系统、指令集、硬件，越往下越稳定。

论据是「成本账」变了。以前想要绕开抽象、贴着底层原语重写一套，成本高得离谱；现在 AI 让「跳过这一层」或「另造一个更贴合场景的定制抽象」变得便宜。作者列了几个已经发生的例子：Redis 用更小的定制代码替掉了一个大第三方库（PR 14661）；GitHub 把 Copilot runtime 从 Node 迁到 Rust；Discord 的 Project Phoenix 走了同一条路；Bazel 宣布逐步从 Java 迁到 Rust；Amazon 的工程师甚至直接用汇编写密码学原语，同时用形式化方法证明其正确性，作者说这让一些「否则极难实现」的优化成为可能。

文章的最后一部分作者自己补了一节 "An Update"，把评论区的质疑逐条认领：抽象对人和对 agent 都有用，他没有主张一律拆掉；他承认自己把「抽象」和「依赖」混用了，Redis 那个例子删掉的是重型依赖而非抽象本身；现有那些被打磨多年的抽象「大多数应用确实没有理由去动」；重写变便宜不等于维护变便宜，「软件工程就是随时间演化的编程」，能做的就只是逐案权衡成本。这节补充的存在本身说明作者接受了这些质疑——他说这篇文章在互联网上收到的评论不少，担心原帖显得比本该有的更具争议性，所以补一段「以免后来的读者误会」。

## 讨论焦点

### 一、抽象不是被拆掉的，是被藏起来的

最早的一条回复把整篇文章的前提掀了：抽象层不是冗余，抽象层是遮蔽物。

> "Layers are not the things you remove.  They are the things you conceal.  Complexity is not the thing you reduce.  It is the thing you manage." — FrankWilhoit [c:51106077]
> （被移除的不是层，被隐藏的才是层。要减少的不是复杂度，要管的是复杂度。）

这条回复的后半段更狠：如果 AI 管理复杂度的边际收益比人更高，那么代码就会自己写自己，新的锁定随之而来。

> "Behold the new lock-in!  Do you think you can move from one AI to another?  What happens when you give the new consultant the old consultant&#x27;s code?  That&#x27;s right, they throw it away and start fresh." — FrankWilhoit [c:51106077]
> （新的锁定来了！你以为能从一家 AI 换到另一家？把上一位顾问的代码交给新顾问会怎样？没错，他们扔掉重写。）

换成顾问隐喻就清楚了：作者要拆的是「上一位顾问留下的方法论」，而 AI 让「换顾问」这件事变得毫无成本——旧代码不再是资产，而是需要被丢弃的历史包袱。另一条回复从另一个角度说同一件事：想要「减层」，靠的仍然是抽象。

> "yes, but &#x27;removing layers&#x27; is done by abstraction.<p>We need better abstractions." — bluegatty [c:51112692]
> （不，等等，「移除层」这件事本身是靠抽象完成的。我们需要的是更好的抽象。）

最刺眼的一条则直接说文章自相矛盾。

> "This post is hilarious in the sense that it not only contradicts itself (remove abstraction … introduce a new “tailored” abstraction) but also very clearly shows lack of understanding as to why stable abstractions are there to begin with. Agents too require working and predictable building blocks." — isodev [c:51111092]
> （这篇文章好笑的地方在于它自相矛盾（移除抽象……又引入一个「定制的」抽象），而且相当明显地显示出作者不理解稳定抽象当初为什么存在。agent 同样需要能跑、能预期的基础构件。）

「稳定」两个字是关键：作者举的那些反例——GitHub 迁 Rust、Bazel 迁 Rust——都是有人愿意长期维护的前提下才成立的重写，而 agent 需要的是不需要照料就能预期行为的构件。

### 二、反对派：不是更多层，而是更多的层、更少的代价

反对的声音不在少数，而且措辞相当自信。

> "I actually believe there will be more layers, but with fewer disadvantages than before, because agents can manage the associated complexity." — relyks [c:51111504]
> （我倒认为以后会有更多的层，只是代价比以前小，因为 agent 能管得住随之而来的复杂度。）

relyks 还补了一句经验判断：对人好的东西，对 agent 通常也好；他自己大量时间花在引导 agent 写出更好的抽象上，好让它们开发更快、推理更顺。另一条回复的口吻更干脆。

> "I doubt there&#x27;s much innovation left in traditional software anyway. The next phase will be injecting LLMs into the middle of everything. So, more layers, not less.<p>What hardware giveth, software taketh away." — daxfohl [c:51111726]
> （反正传统软件里剩下的创新空间也不多了。下一阶段是把 LLM 塞进一切的核心。所以是更多的层，不是更少。<p>硬件给多少，软件就拿走多少。）

最妙的是有人指出，agent 本身就是新加的一层。

> "Well it&#x27;s kind of using AI agents for programming IS a new level of abstraction.<p>So in general we are still adding layers, not removing. We are using agentic coding where we were using JUST coding previously." — malroc [c:51112641]
> （其实用 AI agent 写程序本身就是新的一层抽象。所以总体上我们还是在加层，不是在减层。以前我们只是写代码，现在我们用的是 agentic coding。）

malroc 接着说，agentic coding 自己也在变复杂：角色、skills、指令，整个新基建叠在三年前的编码流程之上——按层数算，账面上今天比昨天更高。

### 三、天花板是上下文窗口，不是层数

把话题拽到物理限制上的，是一组关于「模型装不装得下」的争论。

> "I don&#x27;t think the ability for LLM to transpile natural language directly into code is sustainable, especially if normal humans are to review or check it. We use abstractions because our brains are limited and need to reduce the complexity, and I assume sooner or later LLM will reach some limit too and will bump into the same need for reuse and simplification." — jnpnj [c:51112300]
> （我不认为 LLM 把自然语言直接转写成代码这件事是可持续的，尤其在普通人还要审阅或检查的前提下。我们用抽象是因为脑子容量有限、需要压低复杂度，我猜 LLM 迟早也会撞上同一堵墙，那时同样会需要复用和简化。）

紧接着有人把这条约束说得更具体：不是抽象有用，是上下文塞不下整个代码库。

> "Why do expect agent to support a context that is the size of a code base? Agents produce code quickly the code base will just grow 2x in no time specially if we just force them into the less abstraction regime." — pdhborges [c:51111525]
> （你为什么会期待 agent 能支撑一个代码库大小的上下文？agent 写代码飞快，代码库一会儿就翻倍，尤其是在你硬要它走「少抽象」路线的时候。）

按这个逻辑，减层不是省钱，是把复杂度从「可复用的抽象」挪进「每次都要重新读一遍的代码」——而 agent 恰好是最不擅长反复读大段代码的那一方。最悲观的回复把 1980 年 Tony Hoare 的图灵奖演讲搬了出来。

> "Until the moment they can&#x27;t because everything has its limits, the agents too. At which point literally nobody and nothing will be able to maintain the resulting pile of complexity.<p>Back in 1980, Tony Hoare quipped in his Turing lecture that &quot;there are two ways of constructing a software design: one way is to make it so simple that there are obviously no deficiencies and the other way is to make it so complicated that there are no obvious deficiencies&quot;." — Joker_vD [c:51117379]
> （直到它们撑不住的那天——一切都有极限，agent 也是。到那时，真的是没有任何人、任何东西能维护这堆复杂度。<p>早在 1980 年，Tony Hoare 在图灵奖演讲里就说过：「构造软件设计只有两条路，一条是简单到显然没有缺陷，另一条是复杂到显然没有缺陷。」）

当然也有人认为这条天花板比想象中远。

> "Personally, I think the opportunity is not to make better libs, but to do away with libs completely. And definitely kill frameworks." — marcus_holmes [c:51115437]
> （我个人认为机会不在于把库做得更好，而在于干脆不要库。框架更该杀。）

他举的例子是多页用户协议：LLM 能一口气读完并指出坑在哪，于是「写又长又复杂的法律文本」不再是有效策略——复杂文档本身就是一层抽象。

### 四、真正被拆掉的是数据库和运行时

主张派给出的不是哲学，是具体做法。

> "I&#x27;ve been having lots of fun removing databases from the back end. You can get pretty far with http range requests via duckdb-wasm, parquet files, and static hosting." — __MatrixMan__ [c:51111497]
> （我最近玩得很开心的一件事就是从后端里把数据库拆掉。用 duckdb-wasm 加 parquet 文件加静态托管，走 HTTP range 请求，能走挺远。）

这是本帖里最具体的「减层」样本：整个数据库层换成一堆静态文件加一段浏览器里的查询代码，中间只剩 HTTP 这一层。运行时层面的迁移也有人在做。

> "If we&#x27;re talking runtime layers, I do that that there will be more migrating from very high-level runtimes like Electron, to relatively lower-level patterns, like real native apps." — spankalee [c:51112162]
> （要说运行时层，我倒觉得会有更多从 Electron 这类高层运行时往相对底层的方式迁，比如真正的原生应用。）

而「软件的未来更小」这个说法在评论区反复出现。

> "I have been saying for a while now, in software the future is smaller. Less is more and all of that." — coldstreamflowi [c:51112602]
> （这话我说很久了：软件的未来会更小。少即是多，诸如此类。）

减层也有减层的成本，有人给了一个具体数字：他拿自己写的受限语言跟其他语言对比，Rust 每轮要多花 1,380 个 thinking token，而他和另外三种陌生语言是 573–965。

> "Regardless of how we organize the code, _language optionality_ remains a layer of cognitive tax, even if that only means remembering what the agreed upon discipline is." — rrook [c:51112850]
> （不管代码怎么组织，_语言的可选性_本身就是一层认知税，哪怕这层税只是「记得住大家约定的那套规矩」。）

### 五、但安全那一层不能拆

讨论到后半程，重心从「减层」转向「哪些层绝对不能减」，而最硬的共识出现在隔离与权限上。

> "I&#x27;d say the next wave will come via security and permissions.<p>It needs to be super easy for me to run any random slop code I come across with no risk." — Buttons840 [c:51112724]
> （我觉得下一波会从安全和权限上来。我需要能毫无风险地随手运行我在哪儿碰到的任何一坨烂代码。）

这条把「减层」的目标说清楚了：不是为了优雅，是为了敢跑来路不明的代码。而现实里能提供这种隔离的，恰恰是那些最厚的一层。

> "There are multiple levels of virtualization and sandboxing: the linux process, whatever Chrome does with cgroups, the V8 runtime." — brendoncarroll [c:51112569]
> （运行 Chrome 里的一个网页应用，涉及好几层虚拟化和沙箱：Linux 进程、Chrome 用 cgroups 做的那一套、V8 运行时。）

brendoncarroll 自己做的项目最后落在「在 KVM 里启动一个微内核，用它来创建用户态沙箱」上，而这个方案的代码量之少让他意外——理由是让 agent 在 RISC-V 上做了原型。

> "What I finally landed on was booting a microkernel in KVM, and using that to create userspace sandboxes." — brendoncarroll [c:51112569]
> （我最后落地的方案是：在 KVM 里启动一个微内核，用它来创建用户态沙箱。）

按这个逻辑，「减层」和「更安全的层」并不冲突，但两者要同时做，需要的是另一个更细的隔离模型。

> "I think we need something like a WebAssembly browser that can drive-by install and run untrusted software securely. Essentially Fuchsia in userland." — spankalee [c:51112162]
> （我觉得我们需要某种类似 WebAssembly 浏览器的东西，能顺手装上并安全地运行不可信软件。本质上就是把 Fuchsia 搬到用户态。）

还有一条把界线划得更细：库可以留在不暴露的地方，暴露的地方另想办法。

> "And I&#x27;m curious: maybe it would be better to use regular  libraries on internal, non-exposed surfaces, and a different method for exposed surfaces ?" — petra [c:51117154]
> （我好奇的是：是不是内部不对外暴露的界面用常规库更好，暴露的界面换另一套办法？）

### 六、谁来维护，以及换供应商的代价

减层的另一面是维护。文章担心的「写到汇编」，在评论区被翻译成了运维与业务连续性语言。

> "there is a risk involved if you &quot;buy&quot; your intelligence from a hosted provider like OpenAI or Claude, that they become a critical component in your BCM strategy as nobody in the company will have a clue to hotfix some assembly (in the very extreme case, as assembly was mentioned in the article)." — weitzj [c:51112304]
> （如果你从 OpenAI 或 Claude 这样的托管供应商那里「买」智能，就有一个风险：他们会变成你业务连续性战略里的关键一环，而公司里没人知道怎么给一段汇编打热补丁——极端情况下，就如文章里提到的汇编。）

同一条回复用航空业打比方：机上有冗余系统，两个驾驶员一起管一个 agent 而不是做 code review，还要定期在不用自动驾驶的模拟机上演练。

> "Have redundant systems onboard the airplane. Have two pilots controlling an Agent instead of doing code review." — weitzj [c:51112304]
> （飞机上要有冗余系统；让两个驾驶员一起管一个 agent，而不是让它做 code review。）

真正让人担心的是「每一代人都把上一代人的代码当成垃圾」这件事遇上 AI 之后会加速多少。

> "Now there&#x27;s a new wave of AI-assisted developers, and of course they all need to rewrite everything in Rust or Lean, with 100% code coverge, tons of unit tests, automated reviews and dependency updates, all the newest bells and whistles." — lioeters [c:51108639]
> （现在来了一波 AI 辅助的开发者，他们当然要把一切用 Rust 或 Lean 重写一遍，配上 100% 覆盖率、大量单元测试、自动评审和依赖更新，把最新最花哨的 bells and whistles 全部装上。）

lioeters 的结论带着一点历史循环的冷感。

> "And every time, they don&#x27;t seem to realize that they are themselves writing the legacy code of the future, to be judged and discarded as old-fashioned, imperfect, bloated and complicated." — lioeters [c:51108639]
> （每一次，他们似乎都没意识到：他们自己正在写未来的遗留代码，将来会被判定为陈旧、不完美、臃肿而复杂，然后扔掉。）

另一种看法更正面：如果组织结构本身是一层抽象，那么 AI 砍掉的是「层」而非代码。

> "The innovation is that we don&#x27;t need &#x27;layers&#x27; of organization to deliver production. A single software engineer can do frontend, backend, database, infrastructure, devops, (what else?) without going through layers on layers of organization overhead just to get something looked at." — tsarchitect [c:51112999]
> （真正的创新是，交付生产环境不再需要一层层的组织分工。一个人就能做前端、后端、数据库、基础设施、DevOps（还有啥？），不必再为了让东西被看一眼，先穿过层层组织流程。）

他给这种角色起了名字：Operator，用 AI 管理生产环境的人（或很小的 Operator 团队）。至于具体的加速效果，有人拿虚拟弹球机给了个数字。

> "while version 10.7 to 10.8 took like 5 years, version 10.8 to 10.9 now has 4 RC&#x27;s in 1 week, last week." — VonGuard [c:51113707]
> （10.7 到 10.8 花了差不多 5 年，10.8 到 10.9 上周一周就出了 4 个 RC。）

### 七、经济账：便宜不等于省钱

最冷的一击来自经济学。

> "In a competitive market, a reduction in production cost doesn&#x27;t stay with the producer, but is transferred to the consumer." — pron [c:51113219]
> （在竞争性市场里，生产成本的下降不会留在生产者手里，而是转移给了消费者。）

pron 的论证用的是芯片：过去 40 年逻辑门成本降了 5 万倍，Intel 既没有垮掉，利润也没有涨 5 万倍，芯片反而变大了 5 万倍。

> "Absolute savings don&#x27;t matter when we&#x27;re talking productivity that the economy cancels out. What matters is the <i>relative</i> cost. If removing layers wasn&#x27;t viable yesterday, it probably won&#x27;t be tomorrow." — pron [c:51113219]
> （当讨论的是会被经济抹平的生产率时，绝对的节省无关紧要。要紧的是<i>相对</i>成本。如果昨天减层不划算，明天多半也不划算。）

有人把同一件事翻译成了制造业的说法，并且给出了另一个名字。

> "Once code becomes cheap to generate, we can easily ditch the latter kind of complexity, and double down on the former to design purpose-built solutions. Much like manufacturing went through the &quot;just in time&quot; revolution to minimize inventory cost and the crap that came with it, code will go through the <i>&quot;just in need&quot;</i> revolution -- where code will eschew generality along unnecessary axes to gain simplicity&#x2F;robustness&#x2F;maintainability&#x2F;performance." — ergodicthought [c:51113293]
> （一旦代码生成变便宜，我们就可以轻易丢掉那类复杂度，转而把力气放在为特定场景量身设计解法上。就像制造业经历过「just in time」革命来压低库存和随之而来的那些垃圾，代码会经历一场<i>「just in need」</i>革命——代码沿着不必要的轴放弃通用性，换取简洁／健壮／可维护／性能。）

而在这场辩论里，有一条回复引了一本老书：Richard Gabriel 的 "Patterns of Software"，主张软件最重要的品质之一是 habitability——现在的和将来的工程师都能住得舒服、改得动。

> "Standing contrary to habitability is compression, a term Gabriel borrows from poetry, where changing a single line of code can be harrowing because it references a whole tower of abstractions that one must understand before touching." — SirensOfTitan [c:51113225]
> （与 habitability 相对的是 compression，这个词他借自诗歌——改一行代码都可能让人发怵，因为它牵动着你动手前必须先理解的一整座抽象之塔。）

这位作者最后一句更像是给这场争论收边：抽象这事该由少数人做，而且常常应当推迟到你看懂了自己的领域模型之后再做。也有评论者顺着这个标准给出了更朴素的版本。

> "Even before AIs got good at coding, abstractions like Spring Boot and Hibernate didn’t carry their weight.<p>But HTTP and SQL have a lot more value.<p>Hibernate adds very little to the expressiveness already available in SQL." — jimbokun [c:51113106]
> （在 AI 学会写代码之前，Spring Boot、Hibernate 这类抽象就已经不值这个价了。但 HTTP 和 SQL 的价值大得多。Hibernate 给 SQL 已有的表达力加不了多少东西。）

换句话说，作者举的那个 Spring Boot 例子，恰好是评论区认为该拆的那一层；而作者用来论证「HTTP 和 SQL 之下的一切都是可以重新审视的」的那段展开，反而是评论区里少有人反驳的部分。

### 八、顺带把作者和那张图也批了

主帖最扎眼的一张图是那张仿 xkcd 2347 的「Nebraska」塔。有一条回复专门追着这张图问。

> "Why the heck is there a cleaned-up version of the XKCD about how much software depends on &quot;a project some random person in Nebraska has been thanklessly maintaining on since 2003&quot; in the middle of this with the level of said project labeled &quot;instruction sets&quot;, this implies that it&#x27;s about to go into a deep dive on something incredibly broken about modern CPU instruction sets but there&#x27;s just a page of waffle about using AI to rewrite shit in Rust and assembly." — egypturnash [c:51113127]
> （把 xkcd 那张「多少软件依赖着内布拉斯加某个无名人士从 2003 年起无私维护的项目」的图改了改放在正中间，还把其中一层标成「指令集」，这暗示马上要深挖现代 CPU 指令集有什么大问题——可正文只有一页用 AI 把东西重写成 Rust 和汇编的废话。）

作者本人的回复则在隔壁楼层给出了一句更冷的读法。

> "Garbage collection is not about automated memory management, garbage collection is there to make the programmer feel like they have unlimited memory." — kamk3 [c:51113065]
> （垃圾回收不是为了自动管理内存，垃圾回收是为了让程序员觉得自己有无限内存。）

这条评论顺着「我们造的所有机器都是对自然已有之物的拙劣模仿」一路扯到有机体、人工演化，最后落在一句：如果哪天来了一族有求必应的精灵，最后一台商用计算机就该停产了。另一条回复则先吐槽文章「重度偏向 Java」，再给出更实际的做法。

> "Reality is that you should use ai to build useful abstractions that your future ai can continue to use - it will work better, and most importantly those abstractions are very useful for confirming functionality, validating behavior and in some cases making sure your LLM&#x27;s work isn&#x27;t a grand hallucination." — indymike [c:51112375]
> （现实里正确做法是让 AI 去造有用的抽象，好让你的下一个 AI 继续用下去——这样效果更好，更重要的是，这些抽象非常适合用来确认功能、验证行为，有时还能防止你的 LLM 的工作变成一场大幻觉。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 抽象是被藏起来的，减层等于换供应商 | FrankWilhoit | 减掉的是顾问，换来的是新的锁定 |
| 减层本身要靠更好的抽象 | bluegatty | 需要的是更好的抽象，不是更少的抽象 |
| 文章自相矛盾，agent 需要可预期的基础构件 | isodev | 拆掉抽象再引入定制抽象，等于没拆 |
| 未来是更多的层、更小的代价 | relyks | 对人好的东西对 agent 通常也好 |
| agent 本身就是新加的一层 | malroc | 角色、skills、指令，全是层 |
| 模型终会撞上上下文窗口这堵墙 | jnpnj | 抽象的根因是脑子有限，模型也一样 |
| 复杂度不可持续，Hoare 早说过 | Joker_vD | 没人能维护这堆复杂度 |
| 真正能拆的是数据库和运行时 | __MatrixMan__ | duckdb-wasm + parquet + 静态托管 |
| 隔离与权限是减层的真目标 | Buttons840 | 要敢随手运行任何烂代码 |
| 减层不是省钱，是换成本结构 | pron | 绝对节省会被经济抹平 |
| 少通用性、多专用性 | ergodicthought | 代码要经历一场 just in need 革命 |
| habitability 才是软件的关键品质 | SirensOfTitan | 改一行代码要理解一整座塔 |
| 换供应商会变成业务连续性问题 | weitzj | 没人会给一段汇编打热补丁 |
| 减层先砍组织层，角色叫 Operator | tsarchitect | 一个人加 AI 就能交付生产环境 |

## 总体情绪

这场讨论的真正分歧，不在「抽象好不好」，而在「谁来兜底」。作者那句话——抽象之所以存在，是因为人脑装不下——被人反过来用在他自己身上：agent 也不是无限大的脑子，模型同样有上下文窗口，同样会在复杂度面前撞墙，一旦撞墙，「没人能维护」就是唯一结局。于是一个看似技术选型的问题，最后变成了组织与责任问题：拆掉一层省下的成本，会以另一种形式出现在某个人的深夜里。

另一半情绪则相当兴奋，因为这篇文章确实描述了一件正在发生的事。讨论里最具体的证据不是那些大厂迁移清单，而是一条条在评论区现身的实例：从后端拆掉数据库、从 Electron 迁到原生、虚拟弹球机的版本迭代从 5 年压缩到 1 周出 4 个 RC。评论区里那句「软件的未来会更小」被反复复述，而反驳它的人也并不否认方向，只是坚持「代价得有人承担」。作者本人最后补的 "An Update" 章节，是这场讨论最诚实的一个尾声：他逐条回应了批评，承认原帖比它本该有的更具争议性，也承认自己的「抽象」和「依赖」用混了。

所以这场讨论留下的不是「抽象该拆」的结论，而是一张更精确的账单：能拆的层确实在拆，拆的速度由 AI 的边际成本决定；拆不动的层——安全隔离、供应商依赖、上下文窗口——会以维护责任的形式重新出现。而那张「Nebraska」塔图上最上面一层到底该不该拿走，答案大概不在代码里，在还没写出来的那份维护协议里。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The next wave of software innovation will come from removing layers（HN 主帖，401 分 / 266 条评论） | <https://news.ycombinator.com/item?id=51105149> |
| 2 | The next wave of software innovation will come from removing layers（原文，含 "An Update" 补充章节） | <https://serce.me/posts/2026-12-29-the-next-wave-of-software-innovation-will-come-from-removing-layers> |
| 3 | xkcd 2347: Dependency（原文配图所致敬的原图） | <https://xkcd.com/2347/> |
| 4 | Redis PR 14661（用更小的定制代码替掉大型第三方库） | <https://github.com/redis/redis/pull/14661> |
| 5 | Migrating the GitHub Copilot runtime to Rust（GitHub 把运行时从 Node 迁到 Rust） | <https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/> |
| 6 | Discord Project Phoenix（从高层运行时往底层迁移的另一个例子） | <https://x.com/discord/status/2131136827193229591> |
| 7 | Bazel issue 32824（宣布逐步从 Java 迁到 Rust） | <https://github.com/bazelbuild/bazel/issues/32824> |
| 8 | Trusting the Bytes: Automated Formal Verification at the Machine Code Level（Amazon 用汇编写密码学原语并形式化验证） | <https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level> |
| 9 | wantbuild/want（在 KVM 里启动微内核来创建用户态沙箱） | <https://github.com/wantbuild/want> |
| 10 | vpinball/vpinball（虚拟弹球机项目，评论中引用的加速案例） | <https://github.com/vpinball/vpinball> |
| 11 | Crosscode 语言思考开销对比（Rust 每轮 1,380 thinking token 的测量） | <https://github.com/rileyr/crosscode/blob/main/RESULTS.md> |
| 12 | SICP 第 5.3.2 节 Maintaining the Illusion of Infinite Memory（评论中引用的章节） | <https://web.mit.edu/6.001/6.037/sicp.pdf#subsection.5.3.2> |
| 13 | Language Modeling Is Compression（评论中引用的论文） | <https://arxiv.org/abs/2309.10668> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 401 分 / 266 条评论，归档入库 132 条，来自 103 个不同账号，评论时间 2026-12-29 16:34 至 2026-12-30 16:23 UTC；外链正文于 2026-12-30 19:19 UTC 抓取，共 8000 字符，为归档截断长度，文末 "An Update" 补充章节另经原站核对）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中涉及的具体事实均出自主帖外链原文与对应评论，包括文中列出的 GitHub、Discord、Bazel、Redis、AWS 等工程改动与「An Update」章节的补充说明；本文未对上述工程改动做独立核实。

文中引用的 Rust 与其他语言 thinking token 开销对比（1,380 对 573–965）、虚拟弹球机 VPX 各版本迭代耗时（10.7 到 10.8 约 5 年、10.8 到 10.9 一周内 4 个 RC）、以及评论者对「Nebraska」塔图的具体批评，均为对应评论者的说法与自行测得的数据，本站未独立核实；Richard Gabriel 的 "Patterns of Software" 与 habitability、compression 两个概念出自该书，本文仅转述评论者的引述。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
