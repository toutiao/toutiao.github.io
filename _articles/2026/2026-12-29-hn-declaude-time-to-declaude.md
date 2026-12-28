---
layout: post
title: >-
  「Time to DeClaude」：422 分的 HN 主帖，和一个大概由 Claude 生成的退订站
date: 2026-12-29
hn_id: 51093837
categories: [articles]
excerpt: >-
  Anthropic 12 月 18 日宣布下一版 Opus 将默认拦截预训练研究请求，社区随即发起 #DeClaude 退订运动。
  HN 上 422 分的讨论主角不是这项政策，而是运动本身的网站——一个被 HN 用户怀疑由 Claude 一键生成的新闻聚合器。
tagline: >-
  抵制 Claude 的第一站，很可能就是 Claude 做的。
---

> 来源：HN 讨论主帖 [Time to DeClaude](https://news.ycombinator.com/item?id=51093837)（2026-12-28 20:36 UTC 上线，外链 de-claude.net；归档时 422 分 / 69 条评论）。
>
> 归档快照：主帖与 69 条评论抓取于 2026-12-28 22:05 UTC，评论时间落在 20:54 至 22:02 UTC，来自 64 个不同账号。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

de-claude.net 的首页只有两行字：站名「Time to DeClaude」，副标题「DeClaude is a community call to cancel Claude and move your work elsewhere」。它给自己的定位是「Independent community tracker」，页脚再重复一遍「Independent coverage. No affiliation with Anthropic.」。导航栏排开七块内容：Why DeClaude?、Who’s affected、Alternatives、Account bans、Open letter、FAQ，外加一块单独的 Accountability。页面右上角挂着一个「Community check-in」小工具：还在观望 / 取消了订阅 / 换了工具 / 继续用 Claude；「换工具」那一栏列出 ChatGPT、Gemini、DeepSeek、Codex、OpenCode、Grok Build（Cursor）、Ollama、LM Studio、OpenRouter、Mistral Vibe（Le Chat）十个选项，一个浏览器 cookie 对应一条匿名回答，之后还能改。

页面主体是一条「Latest updates」新闻流。每条由四部分拼成：一个分类标签（Policy / Community / Voices / Tools / Account bans）、一个来源（Claude changelog、Anthropic、Reddit、Hacker News、X、路透）、一个日期、一句话摘要，末尾统一挂一句「Read full update」。右上角是 RSS，底部是站内搜索和八种语言切换（English、简体中文、日本語、한국어、Español、Français、Deutsch、Português (Brasil)）。

导火索被放在最上面那一条：12 月 18 日 Anthropic 的「expanding safeguards ai research」。下一版 Opus 会默认拦截预训练研究请求，覆盖 pretraining data、tokenizers、architectures、optimizers 和 scaling，所有尺寸的 LLM 一视同仁；Claude 应用会自动把被拦的请求回退到旧模型，API 客户端可以主动选择加入。12 月 21 日 Opus 5.6 上线时这条限制正式生效；Sonnet 5.6 没有专门的预训练分类器，但两个新模型都带训练级限制。

站点的时间线页统计了 35 条记录，从 2026-04-18 排到 2026-12-22。里面记着的具体名字和数字包括：MITNC Pulse 统计到的 1600 多个改用「MIT + 不用 Claude」许可证的 GitHub 仓库（站点也注明该统计并不完整）；一位 Reddit 用户报告四个 Claude 账号被封、四次申诉全被驳回；一位生物信息学方向的博后说 Opus 5.5 开始打断他们组做了两个月的代码；12 月 19 日 Yann LeCun 转发了「Time to declaude」并回了个 💯，Mistral CEO Arthur Mensch 则甩出 2022 年的 Chinchilla 预训练论文；Tim Sweeney 把这项限制类比成「禁止别人用 Unreal Engine 造竞品」；生物科技公司 Ligandal 的创始人 Andre Watson 说公司已取消全部 Claude Max 订阅；David Sacks 质疑把竞争本身当成安全风险；Hugging Face CEO Clément Delangue 警告能力集中到少数人手里反而更不安全。

它同时是一套工具箱：取消订阅指引、导出数据清单（Claude 的导出不含你上传的原始文件）、从 Claude Code 迁到 Codex CLI 和 OpenCode 的路径、迁移成本计算器、MITNC 许可核对表、申诉信模板。页面顶部那段方法说明写得很克制——「Repeat one task on both tools. Compare missing files, output and cost before cancelling. If the test fails, return to the original. A stated intention is not a completed switch.」每条更新末尾也都带着限定语，比如「These are first-person reports, not controlled tests」「The original X post could not be read directly」。

然后是 HN 这边：主帖 422 分、69 条评论。奇怪的是，讨论几乎没人接网站整理的那些政策事实——评论区的火力全部对准了网站本身：谁做的、为什么这么多字、为什么一个退订站点需要 FAQ、这里面有没有组织者。

## 讨论焦点

### 一、先别谈政策，这个站是谁做的

> "Jokes aside, it looks like Claude was used to build this app, judging by the website’s color palette and overall design." — tufphan [c:51094113]
> （玩笑归玩笑，从网站的配色和整体设计看，这个 app 应该是用 Claude 做出来的。）

> "Plot twist: Claude made it.-" — Bluestein [c:51095004]
> （剧情反转：这是 Claude 做的。）

> "Nope. It&#x27;s a performative vibe coded site not even the author has read, let alone written. Why should you?" — sph [c:51094314]
> （不是。这是个表演性质的 vibe coded 站点，连作者自己都没读过，更别说写了。你凭什么要听？）

> "It’s really easy to fix this stuff. Just use the thing you built.<p>Would be kind of hilarious to quiz the author (prompter?) on what a website like this contains, because I guarantee they haven’t even read it." — toddmorey [c:51094960]
> （修这些东西太容易了。用你自己做的东西就行。<p>让作者（或者说是那个写 prompt 的人）就这个网站里到底有什么内容答题，还挺滑稽的——我保证他连自己写的都没读过。）

整场讨论最省力也最一致的一步，是先绕开站点的立场，去猜它的生产方式。理由不复杂：这种「新闻聚合 + 行动号召」的页面正是 LLM 最擅长一键生成的形态，于是整站变成了一个自证——toddmorey 那句「用你自己做的东西」，等于把「你到底想不想让我退订」换成了「你到底有没有读过自己写的东西」。sph 的判断更狠：这是一个连作者都没读过、更别说写过的表演性站点，一句「Why should you?」把话题从「要不要离开 Claude」挪到了「谁在替我写理由」。

### 二、一整面新闻流，不等于一个行动号召

> "And so on. Otherwise, no one will read a wall of text. It should be concise: facts — a call to action. Looking at the website, I don&#x27;t understand why I should unsubscribe, I just see a news block. In its current form, it’s simply inefficient." — mdevaev [c:51094308]
> （照此类推。否则没人会读一整面文字墙。它应该简洁：事实——一个行动号召。看着这个网站，我不明白自己为什么要退订，我看到的只是一块新闻栏。它现在的形式，单纯就是低效。）

> "It also looks like most of the articles are just news about anthropic, without any particular theme. The article below doesn&#x27;t seem designed to convince me to leave anthropic." — yunwal [c:51094154]
> （看起来这些文章大多只是关于 Anthropic 的新闻，没有特别的主题。下面那篇文章也不像是要说服我离开 Anthropic。）

> "My Claude points out the following phrases as examples of internal instructions leaked into the final product:<p>* &quot;Only approved shortcut changes qualify for automatic news&quot;<p>* &quot;An indirect link proves no original read&quot;<p>It suggests it may be OpenAI as other members in here suggest. Nice way to &quot;DeClaude&quot;." — Izmaki [c:51094695]
> （我的 Claude 指出，下面这些句子像是内部指令泄漏到了成品里：<p>* 「只有被批准的快捷修改才自动成为新闻」<p>* 「间接链接不能证明读过原文」<p>它说也可能是 OpenAI，就像这里其他人说的那样。这招「DeClaude」做得漂亮。）

> "My pet theory is that software developers as a whole have historically been bad at UX&#x2F;UI (typical CS programs don&#x27;t really cover design and putting yourself in the shoes of your users). AI and its ability to one-shot websites has really exposed this weakness as devs think insane walls of text, using 50 different colors, etc. are acceptable and don&#x27;t even bother to iterate on it" — classictraffic [c:51095154]
> （我的个人理论是：开发者整体历来就不擅长 UX/UI（典型的计算机科班教育并不覆盖设计，也不教你站在用户角度想问题）。AI 那种一键生成网站的能力把这个弱点彻底暴露了出来——开发者开始觉得一整面荒谬的文字墙、五十种不同颜色都是可以接受的，而且连改都懒得改。）

mdevaev 给出了最具体的诊断：一个退订站点应该是一张 3×3 的矩阵，每格里摆一条最刺眼的 Anthropic 案例加一个链接，然后是「事实——一个行动号召」；照现在这个形式，「我看到的只是一块新闻栏」。yunwal 说得更直接：这些文章大多只是关于 Anthropic 的新闻，没有主题，也不像是要说服谁走。最有梗的是 Izmaki——他拿 Claude 去读这个站，在页面文案里找出了疑似内部指令泄漏的句子，然后反手说了一句「Nice way to DeClaude」。classictraffic 则把病根往前推了一层：这不是这一个作者的问题，是开发者整体 UX 训练不足的老毛病，被一键生成的能力放大了。

### 三、Opus 5.6 到底退没退

> "Working in system programming I have not noticed any change between opus 5.5 and opus 5.6.<p>I once saw it yell something that it’s not going to perform some action while the agent was crunching in my zed ide. It just kept going like nothing happened and I received some sort of outcome.<p>I wonder how many people are being affected by the restrictions…" — proneb1rd [c:51094533]
> （我做系统编程，没在 opus 5.5 和 opus 5.6 之间察觉任何变化。<p>我有一次看到它在 agent crunching 时大声喊了一句说自己不打算执行某个动作。它就当没事发生一样继续跑，我最后还是拿到了某种结果。<p>我想知道到底有多少人正被这些限制影响……）

> "I primarily use Neon as driver agent running Opuses to write code, and Astra to weight-space program, though I also have run Claudes and Astras as peers to Neon before. My problem is that Opus 5.6 is very strongly CYA and provides bad advice and design as a consequence." — arjie [c:51094666]
> （我主要拿 Neon 当驱动 agent 写代码、拿 Astra 做权重空间编程，不过也把 Claude 和 Astra 跟 Neon 并排跑过。我的问题是 Opus 5.6 非常强烈地 CYA，因此给出的建议和设计都很糟。）

> "Hm funny. I found Opus 5.6 to be good enough to convince me out of using Neon for my best work. I just like Neon&#x27;s writing so much more than any of the Claude models. I find that Claude&#x27;s abbreviated style often hides errors it has in assumptions about the task I give it." — Karrot_Kream [c:51094547]
> （嗯，有意思。我反而觉得 Opus 5.6 好到让我离开了 Neon，去用它做我最好的活。我只是喜欢 Neon 的文笔，胜过 Claude 那些模型里的任何一个。我发现 Claude 那种缩写的文风常常会把它对任务所做的错误假设藏起来。）

> "I haven&#x27;t had that experience. I gave the same code base and same information to both Astra 3 and Fable 5.2. Neither of them could solve a particularly troublesome problem even after spending about $200 CAD. Opus 5.6 solved it after two attempts." — thangalin [c:51095063]
> （我没这个体验。我把同一份代码库和同样的信息交给 Astra 3 和 Fable 5.2。它俩谁都没能解决一个特别麻烦的问题，花了大约 200 加元。Opus 5.6 两次尝试就解决了。）

> "I’m WAY ahead of the curve on this one. Even since the chatbot days I’ve found Anthropic models useless. I’ve always had an account and tested it out to see if there was ever any value there but most recently I ran the same task across 15 or so models and Opus 5.5 burned through $100 without even finishing. Even Neon and Sol didn’t come close. They’re pointless. Anthropic could literally disappear right now and I wouldn’t notice." — dools [c:51094620]
> （这件事我很早就看出来了。自从聊天机器人那会儿我就觉得 Anthropic 的模型没用。我一直有账号、一直试，看它到底有没有价值；最近我把同一个任务跑了 15 个左右的模型，Opus 5.5 烧掉 100 美元还没做完。Neon 和 Sol 也没法接近。它们毫无用处。Anthropic 现在原地消失我都不会注意到。）

> "Opus 5.6 was just released, so we&#x27;re on the Anthropic segment of the flagship-model cycle. Give it a month." — gr_norm [c:51095142]
> （Opus 5.6 才刚发布，所以我们正处在旗舰模型周期里 Anthropic 那一段。给它一个月。）

站点的新闻流里塞满了 Opus 5.6 的差评，评论区则分成两派。proneb1rd 做系统编程，5.5 到 5.6 之间什么变化都没感觉到，只见过 agent 在 IDE 里「大声说了一句自己不打算执行」，然后照跑不误；他那句「到底有多少人正被这些限制影响」是全场最该被回答、却没人回答的问题。arjie 的用法不一样，他拿 Neon 当主力驱动、Opus 写代码，结论是 5.6「非常强烈地 CYA（第一反应是撇清责任）」，给的设计建议也很糟。Karrot_Kream 站在另一边——同一句「5.6 很糟」的转述下面，她说自己反而因为 5.6 离开了 Neon，因为 Claude 那种缩写文风会把它对任务的错误假设藏起来。thangalin 用钱说话：同一份代码库，Astra 3 和 Fable 5.2 各烧了约 200 加元没解决，Opus 5.6 两次尝试就成了。dools 更早就在退订：同一个任务跑 15 个模型，Opus 5.5 烧掉 100 美元还没做完。

五个人谁也没说服谁，但合起来说明了「Opus 5.6 变差」这句话有多空——它取决于你拿什么模型当参照、用什么任务、怎么算钱。而 gr_norm 补上了时间维度：5.6 才刚发布，旗舰模型周期才走到第一段。

### 四、该换的是模型，还是换 harness

> "If you&#x27;re hurting now, it&#x27;s not specifically Anthropic that&#x27;s the problem, the problem is that the <i>entire category</i> of model providers is an unstable foundation to build on and you had no redundancy.<p>Pi is great. OpenCode is good if you need something beefier. But whatever you do, don&#x27;t just jump ship onto another provider&#x27;s proprietary harness. You&#x27;ll regret it next month when they&#x27;re the ones making changes that break your workflows." — demosthanos [c:51094703]
> （如果你现在难受，那问题就不只是 Anthropic 一家的问题——问题是整个模型供应商这个类别都是一个不稳的地基，而你手上没有任何冗余。<p>Pi 很好，OpenCode 也够用，如果你需要更重的东西。但不管你做什么，别只是跳到另一个厂商的私有 harness 上。下个月轮到他们改坏你的工作流时，你会后悔的。）

> "As an independent harness fan, it absolutely seemed over the last year that AI is synonymous with Claude for almost every business and technical user. It&#x27;s been driving me crazy that multiple industries were handed the keys to their own software independence and they immediately drove to the nearest walled garden.<p>It&#x27;s not even like the usual suspects are at play here. Anthropic&#x27;s enterprise infrastructure and support has only recently risen above being a complete joke and it&#x27;s still pretty bad.<p>If you take AI seriously, stop shackling yourself to restrictive weirdos." — jdgoesmarching [c:51095113]
> （作为一个独立 harness 的拥趸，过去一年我确实觉得 AI 对几乎所有商业和技术用户来说就等于 Claude。多个行业拿到了自己软件独立性的钥匙，却立刻开进了最近的围墙花园，这事把我逼疯了。<p>而且这次「惯犯」根本不在名单上。Anthropic 的企业基础设施和支持，最近才刚刚好过「完全是笑话」这一关，现在也还是很差。<p>如果你认真对待 AI，就别把自己绑在那些古怪的限制上。）

> "The whole affair reminds me of the infamous &quot;Boycott Modern Warfare 2&quot; Steam Group[0]. It doesn&#x27;t take that much effort to move off Claude. I use Neon myself principally. It reminds me of a guy once at uni who approached another friend in class and said &quot;Hey, man, this class is really hard. Let&#x27;s drop it together&quot;. You get two weeks to drop the class. It&#x27;s totally okay to drop it. You don&#x27;t really need to form a group to drop it. Go right ahead." — arjie [c:51094360]
> （整件事让我想起当年那个臭名昭著的「Boycott Modern Warfare 2」Steam 组。其实离开 Claude 并不需要费多大劲。我自己主要用 Neon。它让我想起大学时有个哥们儿在教室里凑到另一个朋友旁边说「嘿，这门课太难，我们一起退吧」，你有两周时间退课。退课完全没问题，你其实不需要组织一个小组才能退，尽管去就是了。）

> "I have zero sympathy for people who are sad that their favourite toy is or will be occasionally slightly less powerful than it used to be. If you want to use the most powerful tools in any industry with a risk associated, you get the qualifications and do it through an organisation, <i>with oversight</i>.<p>AI is a tool with massive risks associated, and it&#x27;s easier to use than any tool since slaves were outlawed. If you&#x27;re mad that you can&#x27;t be the guy that&#x27;s pressing the button on the Large Hadron Collider, or running the team that sets the parameters for a nuclear reactor, sorry! Get the qualifications and the CV, and maybe one day you can. This is how the world works, how it has works, and morally, in my opinion, how it should work." — permo-w [c:51095051]
> （对于那些因为自己最喜欢的玩具现在或者将来偶尔比从前弱一点就伤心的人，我一点同情都没有。如果你想在任何有风险关联的行业里使用最强的工具，你得先拿资质，走一个组织流程，还要有人监督。<p>AI 是一个带着巨大风险的工具，而且自从奴隶制被废除以来它比任何工具都更易上手。如果你因为自己当不成那个按下大型强子对撞机按钮的人、或者当不成那个设定核反应堆参数团队的负责人而恼火——抱歉！去拿资质和简历，也许有一天你行。这就是世界的运转方式，一直如此，而且在我看来也应该如此。）

> "Anthropic are right to be cautious and your greed for personal power and scientific achievement should nor outweigh that" — permo-w [c:51095051]
> （Anthropic 谨慎是对的，你们那种对个人权力和科学成就的贪婪不该盖过这一点。）

> "It’s so odd to me how much people care about what tools others are using. If you want to switch because it’s not working for you, that’s great, but the amount of evangelism around this topic is tiring." — jrflo [c:51094522]
> （我总觉得奇怪，为什么大家这么在意别人用什么工具。如果你是因为它对你不好用而想换，那很好，但围绕这个话题的传道太累了。）

demosthanos 给出了全场最实用的框架：难受不是因为 Anthropic 一家不稳，而是整个模型供应商类别都是不稳地基，而你手上没有冗余；但换的时候别跳进下一个厂商的私有 harness，否则下个月还是它来打断你的工作流。jdgoesmarching 站在同一边的另一头，说过去一年 AI 在几乎所有商业和技术用户那里就等于 Claude，而拿到软件独立性的行业立刻开进最近的围墙花园。arjie 拿那波臭名昭著的「Boycott Modern Warfare 2」Steam 组作比：抵制一个东西不需要抱团，退课也不需要组队。permo-w 是反方向最硬的反对声音，他对「心疼自己的玩具偶尔变弱」零同情，理由是老规矩——高风险行业想按按钮先拿资质，Anthropic 谨慎是对的。jrflo 说得最轻也最准：大家这么在意别人用什么工具，本身就很奇怪。

所以「退 Claude」被拆成了三层：换模型（Neon、Astra、Sol、Fable）、换 harness（OpenCode、Pi、Zed）、换心跳（继续用，但把数据导出、把可移植性放在第一位）。站点自己的 FAQ 其实也是这么排的——Alternatives 页按 ChatGPT / Gemini / DeepSeek / Codex / OpenCode / Grok Build / Ollama / LM Studio / OpenRouter / Mistral Vibe 分门别类，Guides 里给了 Claude Code → Codex CLI 和 Claude Code → OpenCode 两条具体路径，还有一份「迁移成本计算器」。

### 五、数据、条款与法律

> "from their terms:<p>&gt; Even if you opt out, we will use Materials for model training when: (1) you provide Feedback to us regarding any Materials, or (2) your Materials are flagged for safety review to improve our ability to detect harmful content, enforce our policies, or advance our safety research<p>There&#x27;s a relatively benign interpretation of that (when a classifier incorrectly flags something, you probably want them to fix that, right?). But there&#x27;s obviously a less benign interpretation.<p>I definitely wouldn&#x27;t be answering those &quot;How&#x27;s Claude doing this session?&quot; prompts with anything you care about in scope." — zmmmmm [c:51094597]
> （引自他们的条款：<p>> 即便你选择退出，我们仍会在以下情形使用材料做模型训练：(1) 你就任何材料向我们提供了反馈；或 (2) 你的材料被标记以做安全审查，用来改进我们检测有害内容、执行政策或推进安全研究的能力。<p>这有一个相对良性的解释（当分类器误标了某样东西时，你大概也希望他们去修，对吧？）。但显然还有一种不那么良性的解释。<p>反正那些「How’s Claude doing this session?」的提问，我肯定不会把我在意的东西写进去。）

> "&gt; Since they definitely train on your data<p>Are you sure about that, even when you as a paying customer opt out? That sounds like a high risk of the EU coming down on them hard." — setopt [c:51094300]
> （> 既然他们肯定拿你的数据训练<p>你确定吗？即使你是付费客户并选择了退出？我感觉这有很高的风险招来欧盟重罚他们。）

> "Anthropic and OpenAI are now floating multimillion dollar deals to access frontier models. Since they definitely train on your data, that means they&#x27;re essentially handing  mega corporations access to front-run the innovations of individuals and SMEs who use their models.<p>The argument is even stronger for those outside the US. Intelligence officials announced they&#x27;re sharing &quot;intelligence&quot; with frontier labs. That means that under the CLOUD act and FISA rulings they can wiretap your conversations with AI then hand them back to the frontier labs with a gag order to provide plausible deniability.<p>Of course they can probably just do the same thing for domestic customers by laundering it through one of the five eyes partners." — mctaylor [c:51094244]
> （Anthropic 和 OpenAI 现在在用数百万美元的协议换取前沿模型的访问权。既然他们肯定拿你的数据训练，那就等于他们实际上把「抢跑」个体和小企业创新成果的能力交给了大公司。<p>对美国以外的人，这个论点更强。情报官员已经宣布他们在与前沿实验室分享「情报」。这意味着在 CLOUD Act 和 FISA 裁决之下，他们可以截获你与 AI 的对话，再带回给前沿实验室，配上一张封口令来制造合理否认的空间。<p>当然，对国内客户他们大概也能用同样手法，只需通过五眼联盟的伙伴洗一遍。）

> "Welcome to the age of digital colonialism! You are officially a slave of the billionaires at this point." — mctaylor [c:51094244]
> （欢迎来到数字殖民主义的时代！你正式成为亿万富翁的奴隶了。）

这一段的火力从「网站做得丑」转向了「谁在训练你的数据」。zmmmmm 直接搬出 Anthropic 的条款：即使你选择退出，只要你对材料提了反馈、或者材料被安全审查标记用于改进检测能力，公司仍会用它做训练；然后他给了两种读法——良性的一种是分类器误标后公司需要修，显然还有不良性的一种。setopt 追问的是同一件事的另一半：付费用户退出之后还在训练，这会不会招来欧盟重罚。mctaylor 把话说满：Anthropic 和 OpenAI 正在用数百万美元的协议换取前沿模型的访问权，而它们确实拿你的数据训练；更糟的是 CLOUD Act 与 FISA 裁决之下，情报机构可以把你的对话截获后带回去给前沿实验室，再附一张封口令当作「合理否认」。

### 六、开放权重与地缘政治

> "Llms are tools, yet anthropic wants to ban, regulate and limit access to openweights llms.<p>Is that odd to you too? If so, it&#x27;s a great reason to declaude." — potsandpans [c:51095030]
> （LLM 是工具，可 Anthropic 却想禁止、监管并限制对开放权重 LLM 的访问。<p>这在你看来也很奇怪吧？如果是，那它就是个很好的 declaude 理由。）

> "Honestly I can&#x27;t comprehend how you would somehow trust OpenAI or Anthropic more than DeepSeek or the other Chinese labs at this point. It&#x27;s not like Glorious Chairman Xi Jinping is trying to actively fuck with me the way Anthropic is, and they probably have less interest in messing with random Americans anyways." — rpcope1 [c:51094806]
> （我真无法理解，为什么在今天这个时点你们会比起 DeepSeek 或者其他中国实验室更信任 OpenAI 或 Anthropic。又不是「光荣的习主席」在主动搞我，而 Anthropic 在搞。）

这一节的分歧和主题本身一样古老。potsandpans 的逻辑很短：LLM 是工具，可 Anthropic 却要限制、监管、封禁开放权重模型——这本身就该是个退订理由。rpcope1 说得更直接，也更刺耳：他无法理解，为什么在今天这个时点，人们会更信任 OpenAI 或 Anthropic 而不是 DeepSeek 或其他中国实验室；他又说「光荣的习主席」并没有在主动搞他，而 Anthropic 在搞。这句话在评论区炸开了锅——它把「抵制一家美国实验室」和「信任另一家」放到了同一张表上。

### 七、这场抵制是自发的，还是有人在推

> "Right now you could prompt any LLM to search for recent Anthropic news stories on HN front page topics, then one-shot a persuasive page on the topic. Come back in 30 minutes, submit it, and it will probably get upvoted right to the front page.<p>A lot of them are being flagged back off the front page by users who try to read the content, but the number of users who click upvote on any trend-agreeing headline without reading it will get it to the front page faster than the people reviewing it can flag it.<p>For a site where the user base unanimously complains that they hate AI slop, it’s sad to see so much nearly unreadable AI slop rise to the top of the front page day after day." — Aurornis [c:51095057]
> （这在社交媒体和社交新闻站（比如 Hacker News）上是个真问题：一个新的趋势出现了，人们注意到关于这个话题的每篇报道都能拿到点赞，于是他们让 LLM 产出一些关于该趋势的内容。<p>现在你完全可以提示任何 LLM 去搜 HN 首页上关于 Anthropic 的近期话题，然后一次性生成一篇有说服力的页面。30 分钟后回来提交，它很可能会被一路顶到首页。<p>它们当中有很多被那些试图阅读内容的用户标记下架了，但点了赞同的人数会把它送上首页，比那些阅读并标记它的人更快。<p>在一个用户群一边倒痛恨 AI 垃圾的站点上，看到这么多几乎无法阅读的 AI 垃圾一天天爬上首页，挺让人难过的。）

> "&gt; This whole explosive backlash suggests to me<p>It suggests active measures to me." — petesergeant [c:51094944]
> （> 这场爆发式的反弹说明……<p>在我看来说明的是主动措施。）

> "Welcome to Hacker News. You must be new." — thephyber [c:51094676]
> （欢迎来到 Hacker News。你一定是新来的。）

另一条暗线是：这个站本身会不会就是「AI 生成的社区共识」的产物。Aurornis 把机制说得很具体：只要提示 LLM 去搜 HN 首页上关于 Anthropic 的近期话题，再一次性生成一篇有说服力的页面，30 分钟后提交，它大概率会被顶到首页——因为点赞同的人比认真读内容并标记它的人快；他接着说，在一个用户群一边倒痛恨 AI 垃圾的站点里，看这种近乎不可读的 AI 垃圾一天天爬上首页，本身就够可悲。怀疑派对得很准：petesergeant 只回了半句，把 demosthanos 说的「爆发式反弹」翻译成「主动措施」。老玩家 thephyber 的回应最省事：「欢迎来到 Hacker News，你一定是新来的。」

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 站子八成是 Claude 做的 | tufphan | 从配色和整体设计看，这个 app 是用 Claude 建的 |
| 剧情反转 | Bluestein | 这是 Claude 做的 |
| 作者自己都没读过 | sph | 连作者都没读、更别说写的表演性 vibe coded 站点 |
| 用自己造的东西 | toddmorey | 修这些太容易了，用你自己做的东西就行 |
| 退订站应该是矩阵，不是新闻栏 | mdevaev | 应该简洁：事实——一个行动号召 |
| 这些文章只是新闻 | yunwal | 没有主题，也不像要说服我走 |
| 文案像是内部指令泄漏 | Izmaki | 我的 Claude 从里面读出了两句内部指令 |
| 开发者整体不会做 UX | classictraffic | AI 一键生成把这个老毛病放大了 |
| 5.5 到 5.6 没区别 | proneb1rd | 做系统编程，一点变化都没感觉到 |
| Opus 5.6 强烈 CYA | arjie | 建议和设计都很糟 |
| 5.6 反而把我带离 Neon | Karrot_Kream | Claude 的缩写文风会把错误假设藏起来 |
| 花 200 加元才有发言权 | thangalin | Astra 3 和 Fable 5.2 没解决，5.6 两次尝试成了 |
| 烧 100 美元没做完 | dools | 同一个任务跑 15 个模型，Opus 5.5 没跑完 |
| 旗舰周期才刚开始 | gr_norm | 5.6 才发布，给它一个月 |
| 换模型不如换 harness | demosthanos | 别跳进下一个厂商的私有 harness |
| 行业拿到独立性就进围墙花园 | jdgoesmarching | 多个行业拿到软件独立性的钥匙就直奔最近的围墙 |
| 退课不需要组队 | arjie | 抵制小组不必成立，退出也不需要 |
| 心疼玩具变弱没道理 | permo-w | 高风险工具要先拿资质，Anthropic 谨慎是对的 |
| 别人用什么工具与你无关 | jrflo | 这么在意别人用什么，本身就奇怪 |
| opt out 也可能被训练 | setopt | 付费用户退出后还在训练，欧盟可能重罚 |
| 拒绝不可能的同意条款 | zmmmmm | 提了反馈或被标记安全审查的材料仍会被训练 |
| 前沿模型的访问权在集中 | mctaylor | 大公司拿你的数据训练，还拿到抢跑能力 |
| 限制开放权重本身就该退订 | potsandpans | Anthropic 要禁止、监管开放权重模型 |
| 凭什么更信任 Anthropic | rpcope1 | 无法理解为什么更信 OpenAI/Anthropic 而非 DeepSeek |
| AI 垃圾能自己顶到首页 | Aurornis | 30 分钟生成一页，提交就能被顶上去 |
| 抵制是被推动的 | petesergeant | 这不是爆发式反弹，这是主动措施 |
| 老玩家的招呼 | thephyber | 欢迎来到 HN，你是新来的吧 |

## 总体情绪

这场讨论最特别的地方，是它没有争政策。Anthropic 12 月 18 日那条限制本身是有争议的，但这 69 条评论里没人替它辩护，也没人替退订站台——评论者真正在吵的是一件更小的元问题：一个由 AI 生成的、替要抵制 AI 的人写好的页面，到底算不算行动。

往两边拉，答案都收在中间。反 DeClaude 的一派担心大家把工具当信仰，理由是「心疼自己的玩具偶尔变弱」和「这么在意别人用什么本身就奇怪」；支持的一派被算完账之后发现换厂商没用，因为下一个厂商的私有 harness 一样会打断你的工作流。两边都同意的只有一件事：把项目做成跨工具可移植、别把心跳押在一家供应商上，是唯一不亏的选项。

一个用 Claude 写完、劝你别用 Claude 的网站，本身就是这场讨论最好的注脚——你找不到更省事的方式去证明「谁在乎你用什么工具」。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Time to DeClaude（HN 主帖，422 分 / 69 条评论） | <https://news.ycombinator.com/item?id=51093837> |
| 2 | DeClaude: Time to DeClaude（站点首页） | <https://de-claude.net/> |
| 3 | Reasons to leave Claude（站点时间线页，35 条记录） | <https://de-claude.net/why-people-leave-claude> |
| 4 | Expanding safeguards in AI research（Anthropic 12 月 18 日公告） | <https://www.anthropic.com/news/expanding-safeguards-ai-research> |
| 5 | Claude Opus 5.6 and Sonnet 5.6（Claude changelog，12 月 21 日） | <https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6> |
| 6 | Opus 5.6 migration guide（30 天数据留存与 ZDR） | <https://platform.claude.com/docs/en/models/opus-5-6/migration-guide> |
| 7 | Alternatives（站点替代方案页） | <https://de-claude.net/alternatives> |
| 8 | MITNC-1.0（排除 Anthropic 的许可证提案，HN 提交） | <https://news.ycombinator.com/item?id=50966598> |
| 9 | r/ClaudeCode 抱怨与换工具合集（站点收录的 Reddit 帖） | <https://www.reddit.com/r/ClaudeCode/comments/1yqav98/recent_claude_changes_frustrations_switching/> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖元数据整理（主帖归档时 422 分 / 69 条评论，评论时间 20:54 至 22:02 UTC，抓取入库时间 2026-12-28 22:05 UTC，69 条评论来自 64 个不同账号）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

原文站点 de-claude.net 为独立社区站点，其自述为「Independent coverage. No affiliation with Anthropic.」，站点收录的取消订阅、账号封禁、模型能力与政策变更等信息均为该站点转述与整理，本站未做独立核实。文中出现的具体数字（如订阅取消数量、MITNC Pulse 统计的仓库数量、节假日期间用量减半活动的截止时间等）来自站点内容与评论者自述，不代表本站核实结果。

关于是否退出 Claude、模型能力评价、法律风险与地缘政治等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

⚠ 本篇引文涉及中美科技竞争相关的讨论（含评论者对中国模型厂商与监管环境的评价），以及关于训练数据使用范围、法律适用与数据主权的政治性判断。相关表述为 HN 评论者个人观点，未经核实，不代表本站立场。建议复核后发布（Review recommended）。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
