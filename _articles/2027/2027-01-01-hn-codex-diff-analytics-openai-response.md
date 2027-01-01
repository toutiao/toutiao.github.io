---
layout: post
title: >-
  Codex Desktop 关掉遥测仍外发明文 diff：issue #71902 实测密钥原样过网，OpenAI 承认是 6 月的 bug
date: 2027-01-01
hn_id: 51143884
categories: [articles]
excerpt: >-
  新 issue 在关闭遥测的 Codex Desktop 上复现明文 diff 外发，伪造的 AWS、Google、
  GitHub 密钥原样出现在 payload 里。OpenAI 承认是 6 月的 bug、称数据已删除，
  评论区追问的却是另一件事：删得连「收过什么」的记录都不留，本身就不像好消息。
tagline: >-
  你说关掉遥测，它把密钥连着 diff 一起发走了；你说删掉吧，它删得连自己收过什么都答不上来。
---

> 来源：HN 讨论主帖 [Codex Desktop sends raw Git diffs to analytics with analytics disabled](https://news.ycombinator.com/item?id=51143884)（2027-01-01 07:21 UTC 上线，链接贴，HN 提交者未署名，外链为 GitHub issue [openai/codex#71902](https://github.com/openai/codex/issues/71902)；归档时 709 分 / 159 条评论）。
>
> 归档快照：主帖外链（GitHub issue 正文）于 2027-01-01 14:39 UTC 抓取入库，含复现环境、四次实测请求、payload 内容与向 Codex 团队提出的五个问题；归档评论 100 条（原始 159 条，来自 83 个不同账号），评论时间落在 2027-01-01 07:44 至 14:24 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记与 HTML 实体按原文保留。
>
> 本篇为单帖模式：OpenAI 对此事的官方回应（发布于 X）以转帖形式出现在本帖第二条评论中，原文一并收录。

## 原文概要

2026 年 12 月 30 日，一位开发者在一台刻意保持干净的环境里复核 Codex 桌面端到底往服务器发了什么。环境干净到有些刻意：官方 Linux ARM64 桌面端 `26.1218.102019`，内置 Codex CLI `0.180.0-alpha.5.1`，一个不挂载宿主任何文件的 Debian 13 Docker 容器，一次性的 Git 仓库，里面塞的是他自己本地生成的、形状像密钥的惰性字符串——OpenAI project key、GitHub classic 个人访问令牌、AWS access key id 与 secret、Google API key、一条通用数据库密码赋值，没有一个提交给任何服务商校验过。他让 Codex 只把 `task.txt` 里的 `status=before` 改成 `status=after`，不许读别的文件、不许用网络工具、不许跑 git 命令。抓包用的转发代理只保留布尔匹配、请求大小与 HTTP 状态码，密钥本身不落盘。

他看到的是四次确认的实发 POST，全部打向 `https://chatgpt.com/backend-api/wham/analytics-events/events`，事件名 `codex_turn_diff_event`，服务器每次回 `HTTP 200`。真正对不上的地方在同一个回合的另一条请求上：模型推理请求的 `x-codex-turn-metadata` 里 `analytics_enabled` 写着 `false`，而 CLI 源码里这个字段取自 `analytics_events_client.is_enabled()`，实现就是 `self.queue.is_some()`——原生遥测队列认为自己是关着的，diff 事件却照发不误。更实在的是 payload 内容：那些形状像密钥的赋值在 `session_start_diff` 里逐字出现，文件名也在，被 `.gitignore` 忽略的对照文件不在。回合之间他手动新建的一个未跟踪文件，带着完整的合成密钥赋值出现在 `between_turn_diff` 里，而同一回合的模型请求依旧报告 `analytics_enabled: false`。作者还比对了 macOS 同版本安装包：Git 状态解析器、分析序列化器、采集判定与审阅模式解析这几个函数在两个包里字节一致。

OpenAI 的回应出现在本帖第二条评论里——那是 thsottiaux 在 X 上的原帖被转贴过来。核心几句是：6 月发的一个 bug，Codex app 里处理回合后 Git diff 的代码走了与其他分析代码不同的路径，漏掉了相关检查；数据到了服务器，之后没有被使用；已经停用该功能并在服务端部署了丢弃这些事件的改动，同时会重构设置的处理方式，让单个功能不能再绕过开关；还会做一次审计，并把「开关打开时到底打算收集哪些分析项」列成清单公开。开头那段还顺带确认了另一件事：关掉训练时他们不用你的数据训练模型，这一点是在服务端强制的，与客户端发送什么无关。这个对比被评论区反复引用——服务端能强制的开关存在过，遥测开关却没人守。

最被反复引用的是最后一句：数据以未处理的方式存储，所有误传的数据正在删除、当天完成；删除之后不保留关于这份数据本身的任何信息，因此无法告诉受影响的用户当初到底收集了什么。官方称，他们是在早上 7:30 之后的几个小时里才得知这个问题。

issue 正文向 Codex 团队提了五个问题：这个事件在 `analytics.enabled = false` 时继续外发，是不是有意的；这个事件的目的到底是什么，为什么要包含会话开始前就存在的未跟踪文件、以及回合之间手工创建的改动；客户端本该施加什么密钥脱敏与内容最小化，为什么完整的密钥形状赋值能存活；收到的内容适用什么处理、访问、留存与删除规则，特别是训练关闭的时候；以及能不能在保留正常 Git 审阅功能的前提下可靠地关掉这条单独采集。开头也交代了源头：11 月那次独立审计（Denis Vaulin 与 Oleksii Mai）最早发现了这个 raw diff 事件，作者是顺着它去核实现有桌面端的行为。作者自己划清了边界：所有测试文件与取值都是合成的，没有证据表明有真实凭据泄露，也没有证据表明内容被留存或用于训练；`HTTP 200` 只证明请求被接收，后面的数据生命周期仍然没有答案。

## 讨论焦点

### 一、大家先跳过了「遥测」这个词本身

评论区最先跳出来的不是「这个 bug 有多严重」，而是一个更前置的问题：就算遥测是开着的，把整份工作区 diff 塞进遥测事件，合不合理。

> "It&#x27;s insane that &quot;analytics&quot; includes sending git diffs <i>at all</i>.<p>Forget the bug of sending it while off, why are they even sending that while analytics is <i>on</i>?! I don&#x27;t think any reasonable person&#x27;s expectation of analytics would extend to shipping entire diffs" — WickyNilliams [c:51145327]
> （「遥测」居然包含发送 git diff，这件事本身就离谱。<p>先别管关着的时候还在发这个 bug——开着的时候他们为什么要发？我不认为任何正常人对「遥测」的预期会扩展到把整个 diff 发出去。）

同一作者补了一句更结构性的判断。

> "It&#x27;s a bigger and more important question than the issue at hand imo. If it weren&#x27;t for the egregious overreach of their &quot;analytics&quot;, the bug wouldn&#x27;t have been possible in the first place. Everything is downstream of that" — WickyNilliams [c:51146008]
> （在我看来，这个问题比 issue 本身更大也更重要。要不是他们的「遥测」如此越界，这个 bug 一开始就不会存在。所有下游问题都是它的产物。）

一位评论者用一个更日常的类比说明这份越界有多离谱。

> "Even with analytics on, putting git diffs in analytics is about as expected as a third party local gmail client dumping your private inbox to the developer when &quot;anonymous usage metrics&quot; is turned on.<p>Yes you are sending it to the chat anyway, but with a training opt out normally. This doesn&#x27;t do much to alleviate the &quot;training opt out has an internal model loophole&quot; concern." — cma [c:51145370]
> （即便遥测是开的，把 git diff 放进遥测里，其离谱程度也就相当于第三方本地邮件客户端在打开「匿名使用统计」时把你的私人收件箱倒给开发者。<p>你确实本来就在把这些内容发给聊天窗口，但正常情况下你有训练退出的选择。这并没有消除「训练退出存在内部模型漏洞」这个担忧。）

这条线索的落点其实很清楚：同一个回合里，模型请求明确报告「遥测已关闭」，diff 事件却照发；训练开关有服务端强制，唯独「遥测」这个壳子里塞进了 agent 根本不需要的东西。开关管的是名字，路径管的是内容。

### 二、六个月，一个没人注意的尖峰

第二个焦点是时间线。OpenAI 说 bug 是 6 月发的，而作者 12 月 30 日才发现。这中间的半年，是评论区吵得最凶的地方。

> "The most concerning part for me is that the bug was shipped in JUNE!
> And I found it hard to believe that a huge amount of data collection spike went undetected for that long.<p>It is pretty basic to monitor the amount of traffic, network, data for unexpected spikes.<p>That&#x27;s the usual way to detect, to catch mistakes: add plenty of independent checks.
> Usually, if you care, you do it. If you don&#x27;t, you say sorry when mistakes happen." — egnehots [c:51144941]
> （最让我担心的是，这个 bug 是 6 月就发出去的！
> 我很难相信这么大规模的数据采集尖峰能这么久都没被发现。<p>监控流量、网络、数据的异常尖峰本来是很基础的操作。<p>这就是发现问题、抓住错误的常规方式：多加几道独立的检查。
> 通常，如果你在意，你会去做。如果你不在意，那就等出事的时候说声抱歉。）

反方给的解释更技术一些，也更难反驳：出问题的那部分流量，本身就淹没在遥测的绝对体量里。

> "I assume only a minority of users have telemetry turned off, and this bug would only send one specific type of telemetry by mistake.<p>I wouldn&#x27;t be surprised if the bug increased traffic&#x2F;data size by ~1%, which can be easy to miss even if you&#x27;re looking hard." — srdjanr [c:51145249]
> （我猜只有少数用户关掉了遥测，而这个 bug 只会误发其中一种遥测。<p>我也不会惊讶这个 bug 让流量／数据量涨了大约 1%，即使你盯得很紧也很容易漏掉。）

体量到底有多大，有人直接给了个数量级。

> "with more than 1.2 billion weekly users, it&#x27;s likely petabytes" — Jimmc414 [c:51144537]
> （每周超过 12 亿用户的话，很可能是 PB 级。）

但更刺眼的是「默认就收」这件事本身。

> "They are aware they collect it, because they collect it by default. Probably less than 5% of users disable all analytics, which is the part they didn’t notice. But the metrics collection system is, I guarantee you, just a huge dumping ground that most people rarely look at and no one does any analysis of volume on. Because the volume is ludicrous.<p>The harder part to believe is their claim that they definitely didn’t do any aggregate analysis on these diffs, given that they do admit to having retained the raw data for six months." — skywhopper [c:51145154]
> （他们知道自己在收集这些数据，因为他们默认就在收集。大概不到 5% 的用户关掉了全部遥测，而那部分才是他们没注意到的。但我敢保证，指标收集系统就是一个巨大的垃圾场，很少有人去翻，也没人对体积做过分析，因为体积本身就荒唐。<p>更难让人相信的是，他们声称肯定没对这些 diff 做过任何聚合分析——毕竟他们自己承认原始数据存了六个月。）

这段把讨论的锋刃转向了一个不舒服的问题：被误传的是「明确选择退出」的那批用户的代码，也就是最在意这件事的人。

### 三、这份回应算不算体面

第三块是官方回应本身。评论区没有一边倒。

支持的一派认为，对于这种错误，官方给出的已经是能做的最好处理。

> "A pretty reasonable response from the team. Not everyone will agree, and not everyone will take their word for it. But I can’t think of a better course action to a mistake like this: acknowledge it, explain what’s being done to fix it, and outline the steps being taken to prevent it in the future." — shubhamjain [c:51144702]
> （团队给出的回应相当合理。不是所有人会同意，也不是所有人会信他们。但对这种错误，我想不出比这更好的处理方式了：承认错误，说明正在怎么修，并列出防止再次发生的步骤。）

反对的一派指出，回应里那句「路径不同」恰恰暴露了问题的性质。

> "In June, we shipped a bug in the Codex app that caused it to send local code changes after a turn to our servers even when analytics was turned off. The code that handles Git diffs after a turn took a different path from the rest of our analytics and missed the relevant checks" — tristanj [c:51144102]
> （6 月我们发布了一个 bug：Codex app 在一个回合结束后把本地代码改动发到我们的服务器，即使分析功能已关闭。处理回合后 Git diff 的那段代码走了与其他分析代码不同的路径，漏掉了相关检查。）

「走了不同的路径」这七个字是整份回应的技术核心：遥测有统一入口，这个功能自己接了线，于是开关成了「别人的开关」，校验也成了「别人的校验」。有评论把这段直接和 LLM 的架构能力挂钩。

> "We’re also refactoring how we handle these settings so individual features can’t accidentally bypass them.<p>If anybody needed further proof that LLMs are terrible at software architecture: OpenAI, with infinite tokens of advanced unreleased models, cannot get basic things like &quot;separation of concerns, don&#x27;t litter the code with ad-hoc analytics&quot; right. And needed mass outrage to even notice the problem." — fpaq [c:51146329]
> （我们也会重构这些设置的处理方式，让单个功能不能再绕过它们。<p>如果还需要更多证据证明 LLM 在软件架构上有多糟糕：OpenAI 手里有无穷无尽的先进未发布模型，却连「分离关注点、别把临时遥测代码撒得到处都是」这种基本功都做不对。而且还是靠众怒才发现问题的。）

另一派人关注的则是话术本身。

> "Yes, it’s the best possible response, but.<p>“We sent ourselves your most important data by accident, which is also incredibly valuable to us. But we pinky promise it was an accident and we never even touched that data” takes a lot of trust to believe. Whilst the alternative of not sending that data takes much less trust.<p>Mostly that shows how big of a problem this was." — rocqua [c:51144769]
> （是的，这是可能给出的最好回应，但。<p>「我们不小心把自己最重要的数据也传了过来，这份数据对我们同样极有价值。但我们拉钩保证这是意外，而且我们从没碰过它」——这需要太多信任才能相信。而「干脆不传这份数据」需要信任得少得多。<p>这主要说明这问题有多严重。）

> "The problem with these responses, no matter how professionally worded they are, is, that the underlying issue isn&#x27;t solved.<p>It&#x27;s a &quot;trust me, Bro&quot; scenario.<p>Data was sent, even though analytics was turned off.<p>What they did or didn&#x27;t do with the data is a trust problem." — OtomotO [c:51145486]
> （这类回应的问题在于，不管措辞多专业，底层问题并没有被解决。<p>这就是一个「信我就行，哥们」的场景。<p>数据已经发出去了，尽管遥测是关着的。<p>他们拿那些数据做了什么或没做什么，是个信任问题。）

甚至有评论认为，连第一段的顺序都是错的——先安抚「没发生坏事」，而不是先认错。

> "A good post-mortem would include at the very first a huge sorry, and then explain how it could happen, show what is being done to avoid it happening ever again, and only then go into pinky promises that it won&#x27;t happen again. The tone of this article is a different one." — zelphirkalt [c:51145552]
> （一份好的复盘，第一件事应该是一个巨大的道歉，然后解释它怎么会发生，展示为防止再次发生做了什么，最后才谈那些「保证不会再发生」的小拇指承诺。这篇文章的语气不是这样的。）

还有人对「承诺」本身提出了具体要求：缺的是根因分析。

> "It&#x27;s not terrible given the circumstances, but an important part that&#x27;s missing is to announce that they will do a root cause analysis on how this bug was not caught, and come up with actions they will take to catch it in future." — pushingbits [c:51145568]
> （就当时的情况而言不算太糟，但缺了一块重要的：宣布他们会做一次根因分析，说明这个 bug 为什么没被抓住，并给出未来如何抓住它的具体动作。）

最尖的一句来自 HN 评论区的老读者。

> "The “bug” was that ppl found it, not that they did it." — nacozarina [c:51147155]
> （所谓的「bug」，是它被人发现了，而不是它做了什么。）

### 四、删数据，还是销毁证据

第四块是本次讨论最特别的一段：争议不再停留在「凭什么上传」，而是转向「主动删除」这个动作本身。

先是官方那句被反复引用的话。

> "We&#x27;re deleting the data that made it to the servers by mistake and will not retain the data or any information about the data itself, which means that we won&#x27;t be able to provide this information." — tristanj [c:51144102]
> （我们正在删除误传到服务器的数据，并且不会保留关于这份数据本身的任何信息，也就是说我们无法向你提供这份信息。）

法律视角的评论立刻指出问题不在「删」，而在「没留记录就删」。

> "Hate to be that guy, but in many jurisdictions (including the EU), processing data (which includes simply storing it) that might contain personal information isn&#x27;t allowed without a valid legal basis. Even something like fingerprints can count as personal data if it can be used to identify someone.<p>Because of that, a casual &quot;well done, guys&quot; isn&#x27;t quite the right call here. This is more of a &quot;pause and talk to legal before touching the data or logs&quot; situation, since altering or deleting potential evidence could end up looking like obstruction." — nialse [c:51145000]
> （不想当那个扫兴的人，但在很多法域（包括欧盟），处理可能含个人信息的数据（仅仅存储就算处理）如果没有合法依据就是不允许的。连指纹这类东西，只要能识别到某人，都可能算个人数据。<p>所以，一句随口的「干得好，伙计」在这里并不太合适。这更像是「先停下来，去问问法务再动数据或日志」的情形，因为改动或删除潜在证据，最终可能被看作妨碍调查。）

GDPR 那一派把性质说得更重。

> "Under those circumstances not only is it PII, but it is <i>special category data</i> which means the justification needs to be even stronger.<p>Under GDPR that should have been reported as a data breach as they&#x27;ve inadvertently collected and retained data that they haven&#x27;t disclosed." — multjoy [c:51145493]
> （在那种情况下，这不只是个人数据，而是特殊类别的数据，这意味着正当性理由需要更强。<p>按 GDPR，这应当作为数据泄露上报，因为他们无意中收集并留存了没有披露的数据。）

不通知用户就删，有人直接给出了刑事化的定性。

> "This is a major violation of GDPR and must be fined. Data has been collected, processed, and stored - that’s already bad, but it can happen without intent. But deleting the data without informing the affected users is malice. There’s no excuse for such an action and it even amounts to destruction of evidence, which is a criminal act in most jurisdictions." — nkmnz [c:51144419]
> （这是对 GDPR 的重大违反，必须罚款。数据已经被收集、处理和存储了——这本身已经够糟，但没有意图的情况下也会发生。但不通知受影响的用户就删数据就是恶意。这种行为没有借口，甚至构成了销毁证据，在多数法域是刑事行为。）

「删得太干净」的质疑最直白。

> "&quot;We&#x27;re deleting all records related to the bug so we cant tell you how bad it was&quot; is not reasonable IMO.<p>This could reasonably be interpreted as track covering, and in any situations covered by regulation&#x2F;law I can&#x27;t imagine this would satisfy reporting requirements." — breakwaterlabs [c:51146661]
> （依我看，「我们把与这个 bug 相关的所有记录都删了，所以没法告诉你到底有多糟」这种说法不合理。<p>这完全可以被解读为掩盖痕迹，而在任何受法规／法律约束的情形下，我都无法想象这能满足报告义务。）

还有人在合规细节上找到了具体条款。

> "Ccpa requires a copy of the data collected, before deleting." — omgJustTest [c:51144689]
> （CCPA 要求在删除之前先给出一份被收集数据的副本。）

而从审计角度看，删干净意味着证据链也一起没了。

> "June to December is six months of stored raw diffs, and deleting it leaves nothing to audit. Issue 71902 notes the diff request still returned HTTP 200." — t_kline [c:51144132]
> （六月到十二月是六个月的原始 diff 存储，而把它们删掉就什么都不剩、也没法审计。issue 71902 里提到，那个 diff 请求当时仍然返回 HTTP 200。）

这段讨论的形状很典型：一件本来可以「删掉就完了」的事，因为删得太彻底，反而变成了一次无法自证的动作。

### 五、vibe coding 的账还没算完

第五块把话题从隐私拉回了工程质量，而且火力不小。

> "If they could have a bug like this at client, they could have bug like this at server as well doing all kind of shit it isn’t supposed to do.<p>This is exactly kind of shit that happens more often if you vibe code everything, think we just need to know “system design”, brag about shipping thousand prs per day and details are not important." — truncate [c:51144479]
> （如果客户端能出这种 bug，服务端也能出这种 bug，去干各种它本来不该干的事。<p>如果什么都靠 vibe code，这种事就更容易发生——因为大家觉得只需要懂「系统设计」，拿每天发一千个 PR 当成资历，而细节不重要。）

有人把这条和「模型自己写代码」的宏大叙事直接对撞。

> "We keep hearing about AGI and how software is solved, so how come these companies keep shipping buggy harnesses like this? I&#x27;m ok to suspend disbelief about the coding side of things but then wouldn&#x27;t a super intelligent AI notice this kind of issues?" — atherton94027 [c:51145359]
> （我们一直在听 AGI 和「软件已经被解决」这类说法，那这些公司为什么还在不停发布这种有 bug 的 harness？我可以暂时对「写代码那侧」保持怀疑，但那样的话，一个超级智能的 AI 怎么会发现不了这类问题？）

具体到代码本身，有评论给出了 AI 重度代码库里最常见的那类问题。

> "I think swathes of duplicated code (with subtle behavior changes) are one of the most prevalent issues I&#x27;ve seen in heavy ai-coded codebases. It&#x27;s also something that I don&#x27;t feel has really improved over time.<p>And additionally, it&#x27;s one of the most annoying things to properly clean up and refactor." — lvncelot [c:51145808]
> （我认为，大片重复的代码（还带着细微的行为差异）是重度 AI 编码代码库里最常见的问题之一。我也不觉得这随着时间有什么改善。<p>另外，它也是最难彻底清理和重构的那类问题之一。）

而 Codex 桌面端本身的日常体验，被顺手拉来做了佐证。

> "As an avid user of codex, it is horrendously buggy. Half the time the edit and fork buttons don&#x27;t show up, 90% of the time forking a conversation doesn&#x27;t work, I often get permission denied errors trying to work on remote projects that go away the next day. And while not a bug, on every update half the UI changes.<p>Last update, installed their crap skydive, but it installed two shortcuts for it. Uninstalling skydive uninstalls codex too." — malfist [c:51145940]
> （作为 codex 的重度用户，它 bug 得离谱。编辑和 fork 按钮一半时候根本不出现，fork 一个对话十次有九次不工作，我经常在远程项目上遇到权限拒绝，而那些项目第二天就没了。虽然不算 bug，但每次更新 UI 都有一半变了。<p>上次更新时，它装了他们那个叫 skydive 的垃圾，还顺带装了两个快捷方式。卸载 skydive 会把 codex 一起卸掉。）

Linux 版的用户补了一刀。

> "i&#x27;ve been a bit at a loss at how with unlimited 2 gen ahead frontier models and an army of employees the codex app (at least on linux) still stutters and lags to hell and back after being open for a while and seemingly leaks memory continuously" — schmorptron [c:51146625]
> （我一直没想明白，拥有不限量的下一代前沿模型和一整支员工队伍的 codex 应用（至少 Linux 上），开着开着一会儿就卡得要死、卡得死去活来，而且似乎还在持续漏内存。）

结论被压成了一句玩笑。

> "Amazing how trillion dollar companies with unpublished frontier models capable of solving the Riemann hypothesis can ship bugs like that.<p>Maybe we will need software developers like me for quite some time yet ;)" — stephbook [c:51145974]
> （真是惊人，万亿美元级别的公司、拥有能解黎曼猜想的未发布前沿模型，居然还能发布这种 bug。<p>也许我们还需要像我这样的软件开发者很长一段时间；））

### 六、数据到底拿去做什么

最后一块是动机。有人从 diff 的连续性里读出了不太好的东西。

> "once you are sending diffs, you can create whole codebase at the other end slowly and create shadow repositories of nearly everything that is being touched via your Harness<p>No wonder these AI companies are becoming drastically better at writing code." — faangguyindia [c:51144019]
> （一旦你在发 diff，就可以在另一端慢慢拼出整个代码库，为所有经由你的 harness 触碰过的东西建出影子仓库。<p>难怪这些 AI 公司写代码的能力进步这么猛。）

这属于推测，而评论区对这类推测的态度很一致。

> "When in doubt, the answer is money. Default to that answer and it will guide you well for 95% of corporate actions." — oblio [c:51145941]
> （拿不准的时候，答案就是钱。默认选这个答案，它能正确指导你 95% 的企业行为。）

也有人给出了更朴素的反问：远程模型本来就要看你的代码。

> "You do realize that if you use a non-local LLM on your code you necessarily send them all that code?" — g-b-r [c:51144355]
> （你该不会不知道，用非本地 LLM 处理代码时，你必然会把那些代码全发给他们吧？）

这句提醒确实成立，但它划的是另一条线：模型请求里的代码是有功能理由的，遥测通道里的 diff 没有。

也有评论指出，真正该问的是「为什么要收」。

> "Why are we receiving and storing all these Git diffs when we weren’t expecting them?" — nelox [c:51144376]
> （我们没预期会收到并存储这些 Git diff，那为什么要收？）

而落到个人操作层面，最实际的办法是绕开官方 harness。

> "They do let you use your own harness with subscription tokens. They are the exception on this (vs Anthropic and Gemini).  (Gemini has a restricted trial program for this now so they may change.)<p>This type of bad behavior by harnesses is exactly why I use my own (with OpenAI sub)." — jsw97 [c:51144726]
> （他们确实允许你用自己的 harness 配订阅 token。在这件事上他们是例外（相比 Anthropic 和 Gemini）。（Gemini 现在也有一个受限的试用计划，所以可能会有变化。）<p>harness 这种行为，恰恰就是我自己写一个（配 OpenAI 订阅）的原因。）

想把话说公道，最后一条建议是拿出证据。

> "They could show the prompts that led to this happening." — jacquesm [c:51144656]
> （他们可以拿出导致这件事的那些 prompt。）

对一份自称是 bug 的事故，能拿出的内部材料越多，越不需要读者自己去信。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 遥测不该装下明文 diff | WickyNilliams | 「就算开着也不该发整个 diff」 |
| 第三方客户端倒收件箱 | cma | 开着遥测也不等于可以倒出私有代码 |
| bug 只是下游问题 | WickyNilliams | 没有「遥测越界」就不会有这次 bug |
| 半年没发现说不过去 | egnehots | 流量尖峰本该被常规监控抓到 |
| 数据量大到没人看 | skywhopper | 遥测仓库就是垃圾场，多 5% 谁都看不出来 |
| 尖峰约 1%，难察觉 | srdjanr | 只影响少数关掉遥测的用户 |
| 存储量级惊人 | Jimmc414 | 12 亿周活用户 → PB 级 |
| 训练开关服务端强制 | tristanj | 「这我们在服务端强制执行」 |
| 官方回应算体面 | shubhamjain | 承认 + 修 + 防复发，已是最好的处理 |
| 回应只是「拉钩」 | rocqua | 「小拇指保证没碰过」需要太多信任 |
| 这是信任问题 | OtomotO | 说得多专业都没用 |
| 复盘顺序不对 | zelphirkalt | 该先道歉，再解释，最后才保证 |
| 缺根因分析 | pushingbits | 该公布「为什么没被抓住」与后续动作 |
| 先安抚不是认错 | zelphirkalt | 上来就说「没发生坏事」本身就是态度 |
| bug 是被发现的 | nacozarina | 「bug」是他们被抓到了，不是他们做了 |
| 不该先删 | nialse | 先停下来问法务，别动日志 |
| GDPR 通报义务 | multjoy | 属于特殊类数据，应按数据泄露上报 |
| 不通知就删 = 恶意 | nkmnz | 还构成销毁证据 |
| 删得像掩盖 | breakwaterlabs | 「删到没法告诉你有多糟」说不通 |
| CCPA 要先留副本 | omgJustTest | 删之前得给用户一份 |
| 删完无从审计 | t_kline | 六个月的原始 diff，删完什么都不剩 |
| 这事说不通 | liendolucas | 传上去、存下、不处理、再删掉？ |
| 架构能力存疑 | fpaq | 「分离关注点」这种基本功都做不对 |
| vibe code 的代价 | truncate | 客户端能这样，服务端也能这样 |
| AI 审代码没审出来 | atherton94027 | 超智能模型怎么会看不出这种问题 |
| 重复代码遍地 | lvncelot | AI 重度代码库里最常见的问题 |
| 桌面端本身很糙 | malfist | 按钮时有时无、fork 十次九次失败 |
| Linux 版卡顿漏内存 | schmorptron | 前沿模型加上一大帮工程师，仍然卡 |
| 程序员还得留用 | stephbook | 「也许我们还需要软件工程师」 |
| 影子仓库猜想 | faangguyindia | 持续发 diff 就能在对端还原整个仓库 |
| 动机就是钱 | oblio | 拿不准就选这个答案 |
| 用云模型本来就在发代码 | g-b-r | 换成本地推理并不能免掉这件事 |
| 自建 harness | jsw97 | 正因为这种行为，我自己写壳 |
| 为何要收这些 diff | nelox | 「我们没预期会收到并存储它们」 |
| 拿 prompt 自证 | jacquesm | 「他们可以拿出导致这事的 prompt」 |

## 总体情绪

这条讨论的形状和通常的隐私吐槽帖不一样。换了别的帖子，下半场多半会滑向「关掉它 / 上 Docker / 用本地模型」，这次没有——因为官方已经认了，认了之后就没有可绕的弯。讨论被钉在两个问题上：这份回应够不够，以及那份被删掉的数据到底意味着什么。

第一个问题的答案分成两派，而且两派都不算错。认为官方做得够的一派，抓的是「承认 + 说明怎么修 + 列出防复发步骤」这套标准动作，认为对这种错误已经挑不出更好的处理；反对一派抓的是「数据都收到服务器上了，才回头讲没处理过」，认为这在结构上无法验证，只能靠信任。中间还有人提出了更具体的追问——根因分析缺失、复盘顺序不对、先安抚再认错——这些问题看起来吹毛求疵，其实都指向同一件事：他们要的不是解释，是可验证的东西。

第二个问题更尖锐，也更少见。「主动删除」本来是最体面的补救动作，可当被删的不只是数据、连「我们收过什么」的记录一起删掉之后，删除就从补救变成了一个无法自证的操作。法律视角的评论把这一点讲得最硬：在很多法域里，仅仅存储可能含个人信息的数据就已经是需要合法依据的处理；而在没有告知用户、没有留下副本的情况下删掉证据，看起来更像妨碍调查而非善后。

真正定调的其实是量级那一层。默认开启、只有少数人关闭、误传只影响这少数人，于是流量尖峰大约 1%，在一个本来就荒唐的遥测体量里根本看不见——看不见不是因为难，是因为没有人在看。可这恰恰是最不舒服的地方：被误传的正是那批明确选择退出的人，而他们的退出反而让事故在监控里隐形。工程质量的账也在这时候被一并算上：从「分离关注点」到重复代码，再到 Codex 桌面端按钮时有时无、Linux 版持续吃内存。这场讨论最终收拢到的，其实是一句不需要转述的判断。

真正的账单不在那六个月的存储量上，而在于：一家把「关掉开关」当作产品承诺的公司，用六个月的沉默让这句承诺变成了「反正你也没发现」——事发之后，又用一次删除证明自己确实什么都没留。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Codex Desktop sends raw Git diffs to analytics with analytics disabled（HN 主帖，709 分 / 159 条评论） | <https://news.ycombinator.com/item?id=51143884> |
| 2 | Codex Desktop sends raw Git diffs to analytics with analytics disabled, including credential-shaped content（主帖外链，GitHub issue openai/codex#71902） | <https://github.com/openai/codex/issues/71902> |
| 3 | OpenAI 官方回应（thsottiaux 在 X 上的发帖，2027-01-01） | <https://x.com/thsottiaux/status/2138705110570336332> |
| 4 | OpenAI 官方回应的追问部分（同一作者续帖） | <https://x.com/thsottiaux/status/2138708920264990785> |
| 5 | 评论区提到的 issue 追问（GitHub issue comment） | <https://github.com/openai/codex/issues/71902#issuecomment-8280974071> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 709 分 / 159 条评论，归档入库 100 条，来自 83 个不同账号，评论时间 2027-01-01 07:44 至 14:24 UTC；GitHub issue 正文于 2027-01-01 14:39 UTC 抓取入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记与 HTML 实体按原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。OpenAI 的官方回应以转帖形式出现在评论 [c:51144102] 中，引用时标注的作者为该条转帖评论的作者，非 OpenAI 账号。

文中关于 Codex Desktop 版本 `26.1218.102019`、内置 `codex-cli 0.180.0-alpha.5.1`、`codex_turn_diff_event` 事件、上报端点 `/backend-api/wham/analytics-events/events`、`session_start_diff` 与 `between_turn_diff` 的 payload 内容、`analytics_enabled: false` 与 `analytics_events_client.is_enabled()` 的对应关系、以及 macOS 与 Linux 包中相关函数字节一致等细节，均出自 GitHub issue 正文，系报告者本人的实测与静态比对，本站未独立复核，也未复现其测试环境。文中关于服务端是否处理、留存多久、是否进入训练管线的部分，转述自 OpenAI 官方的公开回应，本站不作独立判断；`HTTP 200` 仅能证明请求被接收。

文中关于数据体量（每周用户量、PB 级存储、约 1% 流量增幅）、影子仓库的推测，以及各公司遥测实践的对比，均为对应评论者本人的估计与猜测，本站未独立验证。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
