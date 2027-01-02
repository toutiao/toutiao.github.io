---
layout: post
title: >-
  OpenAI Skydive 两周后：三个开源复刻排队上线，没人复刻那条实时流
date: 2027-01-02
hn_id: 50895017
categories: [articles]
excerpt: >-
  Skydive 把桌面操作压到 2 分钟一题、响应最高快 26 倍，也把 Pro 100 的额度写成了每周 5 小时。
  一天后 Opensky、随后 Go 写的 Dive Makeup 和 Rust 写的 Dardo 接连上线：74 种语言 README、
  30 MB 单文件、本地语音模型，评论区在吵速度、隐私、vibe-coded 仓库，以及对着电脑说话到底是不是未来。
tagline: >-
  开源复刻抢在 24 小时内上线，只剩下那条 10 倍的实时流没复刻。
---

> 来源：HN 讨论主帖 [Skydive](https://news.ycombinator.com/item?id=50895017)（2026-12-14 19:02 UTC 上线，链接贴，提交者 amima；外链为 OpenAI 官方发布页 [openai.com/index/meet-skydive](https://openai.com/index/meet-skydive/)，归档时 1706 分 / 原始 1479 条评论）。
>
> 归档快照：主帖外链正文于 2026-12-30 21:06 UTC 抓取入库（正文归档 8056 字符，按 8000 字符上限截断，未含文末完整 Limitations 段），归档评论 105 条（原始 1479 条，来自 78 个不同账号，其中 21 条顶层评论），评论时间 2026-12-14 19:04 至 2026-12-23 19:54 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。
>
> 本篇为集群模式：同一主题（OpenAI Skydive 及其开源替代）另有三帖——12 月 16 日的 [Opensky – Open-source alternative to OpenAI Skydive](https://news.ycombinator.com/item?id=50920909)（615 分 / 原始 157 条评论，下文标 `[thread 2]`，归档 134 条评论 / 105 个账号，评论时间 2026-12-16 15:31 至 12-18 06:59 UTC）；12 月 18 日的 [Open-source ~30 MB Go alternative to OpenAI Skydive](https://news.ycombinator.com/item?id=50947359)（293 分 / 原始 124 条评论，下文标 `[thread 3]`，归档 110 条评论 / 93 个账号，评论时间 2026-12-18 06:07 至 12-19 19:06 UTC）；12 月 22 日的 [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://news.ycombinator.com/item?id=51011192)（86 分 / 原始 34 条评论，下文标 `[thread 4]`，归档 34 条评论 / 24 个账号，评论时间 2026-12-23 19:38 至 12-24 09:53 UTC）。四个外链正文均已抓取入库成功（GitHub README 类页面同样在 8000 字符处截断）。

## 原文概要

2026 年 12 月 14 日，OpenAI 在 ChatGPT 桌面端（macOS）上线了 Skydive，口号是 use your computer at the speed of thought：开口或打字告诉它要做什么，它就实时在你的屏幕上点击、输入、切换应用。首发范围是欧洲经济区、英国、瑞士以外的 Pro 用户，以及全球的 Business Premium 用户，入口在 ChatGPT 桌面端左下角，支持随时用屏幕上的停止按钮、双击 Esc 或同一个快捷键中止。

官方给出的数字分三层。对比现有的 ChatGPT computer use，Skydive 速度声称超过 10 倍；按同样的 GPT‑6.1 Terra 模型（Fast 档）对比，Default 档响应快 17 倍，Fastest 档快 26 倍。OSWorld 2.1 基准上，准确率与原有 computer use 接近，但一题从约 11 分钟压到约 2 分钟，而页面标注的人类中位用时是 1.6 小时。实现上，它不再走「截图 → 发给模型 → 再截一张」的回合循环，而是把整个桌面的实时视频流持续送进模型，说话时麦克风音频也直接以音频 token 流进模型；官方称这些图像、视频、音频从不存储或保留。

贵在额度。Skydive 和现有 ChatGPT、Codex 用量共享同一个池子，官方直接给出了「如果整周额度都花在 Skydive 上能用多久」：Pro 100 每周 5 小时，Pro 200 每周 10 小时，Pro 500 默认档每周 25 小时、Fastest 档只有 2.7 小时，Business Premium 每周 5 小时。Fastest 档要 Pro 500 用户才有，速度更快、费用更高。页面还写了安全设计：发送消息、永久删除文件之类动作前会暂停几秒等确认，用户移动鼠标就能随时接管。

主线讨论发酵的 48 小时里，Open-source 复刻开始排队。12 月 16 日是 [Opensky](https://github.com/saadkamal/opensky)（thread 2，提交者 alfanick）：macOS / Windows / Linux 跨平台、免费、语音或文字控制，可以走 ChatGPT/Codex，也可以用 Gemini Live 串流屏幕，或者用 Ollama + Whisper 本地跑；Mac 与 Windows 安装包签名，Mac 还做了公证；README 用 74 种语言写了指南；仓库标题自称「the best open-source alternative to OpenAI Skydive」。评论里提到发布两天就有 356 次提交，也翻出了 73 秒演示被剪成 33 秒、配音是后期生成的说明。

12 月 18 日是 [Dive Makeup](https://github.com/web-casa/divemakeup)（thread 3）：自称 100% Go + MyGo 原生 GPU、约 30 MB、干净重写的 Apache-2.0 实现，支持 macOS 14+、Windows 10/11、Linux Wayland/X11；默认进入只读 Tutor 模式，写作权限隔在原生 IPC 与独立审批进程后面；隐私层在密码管理器、系统认证框、安全输入框、锁屏获得焦点时自动暂停或遮挡捕获；本地引擎列出 Built-in、Ollama、LM Studio、AMD Lemonade、Apple oMLX 五种后端，还带 MCP 2.0 桥与 13 个只读 Skills 包。

12 月 22 日是 [Dardo](https://github.com/manurueda/dardo)（thread 4）：从 Walid Boulanouar 的 Freefall 独立重写而来的 Rust 版本，用单个 32 MB 程序替掉原先的 Swift 应用加 Python 程序；要求 Apple silicon、macOS 14+ 和付费 Claude 计划（Pro 及以上），本地语音模型约 481 MB，保留最近 200 条历史；作者说明它目前只在一台 M3 Max、macOS 27 上跑过。README 甚至直接给出可粘贴给 Claude Code 的一键安装提示词。

## 讨论焦点

### 一、复刻的是界面，不是那条实时流

三个复刻帖下重复出现同一个判断：大家抄走了界面和外壳，没抄到 Skydive 真正依赖的模型能力。

> "Unless I&#x27;m off base, and the speed here is great, I think the differentiator between skydive and other &#x27;computer use&#x27; agent tools is ridiculous speed. Not a particularly accurate description as written." — f1ay [c:50947756] [thread 3]
> （除非我理解错了，虽然这里的速度确实不错，但我认为 Skydive 与其他「computer use」agent 工具的差异点是那种不讲理的速度。现在这个描述写得不太准确。）

> "It&#x27;s about the model itself. Skydive uses a Terra variant that natively supports video and audio streaming, which the models available on the API don&#x27;t. So these &quot;alternatives&quot; are really just traditional turn-based, screenshot-taking tools that put a fancy name on them." — EspressoGPT [c:50948223] [thread 3]
> （关键在于模型本身。Skydive 用的是一种原生支持视频和音频串流的 Terra 变体，API 上能拿到的模型都做不到。所以这些「替代品」其实只是传统的、按回合截图的工具，套了一个花哨名字。）

Opensky 帖里有人直接问速度到底怎么样，回答分成两派。

> "Not very. As far as I&#x27;m aware, these local clones use either external calls to real time APIs, or they use a standard local LLM which takes one screenshot at a time as opposed to the streaming video that Skydive uses." — reassess_blind [c:50947672] [thread 3]
> （不算很快。据我所知，这些本地复刻要么在外部调用实时 API，要么用一个标准本地 LLM，一次看一张截图，而不是 Skydive 那种视频流。）

> "The USP of Skydive is speed, and that&#x27;s enabled by feeding audio and visual stuff straight into a model trained on computer usage." — 1dom [c:50923106] [thread 2]
> （Skydive 的卖点是速度，而那靠的是把音频和视觉直接喂给一个用电脑操作数据训练的模型。）
>
> "Ollama and Whisper will always be a lot slower as it&#x27;s adding at least an extra TTS step." — 1dom [c:50923106] [thread 2]
> （Ollama 和 Whisper 会一直慢很多，因为至少多了一步 TTS。）

也有人在自己造本地版本，给出具体的吞吐数字。

> "I&#x27;m working on my own skydive clone right now, and it&#x27;s decently fast, relying on Qwen4-35b-a3b. It runs on a solo R9700 at some 170 tokens&#x2F;second. I&#x27;m reliant on doing multiple sessions in parallel. Doing it totally locally on a Mac, I doubt that&#x27;s feasible now, maybe next year.<p>It&#x27;s also a bit dumb, but I&#x27;m working on tweaks to get it to struggle less." — sznio [c:50933261] [thread 2]
> （我正在自己做 Skydive 复刻，速度还算不错，靠 Qwen4-35b-a3b。单张 R9700 上大约 170 tokens/秒。我得靠并行多开会话。完全在 Mac 本地跑，我怀疑现在不现实，也许明年。它还有点笨，我正在调，让它少费劲一点。）

> "yeah all these open source skydive tools are not actually replicating what makes skydive unique and impressive (and insanely expensive to run)" — oh_no [c:50952153] [thread 3]
> （是啊，这些开源 Skydive 工具其实都没有复刻出 Skydive 之所以独特和惊艳的东西（以及它那贵得离谱的运行成本）。）

> "There isn’t going to be an open source Skydive competitor because no one has a real time bidi text&#x2F;audio&#x2F;video model. Computer use via regular models has been done a hundred times before." — paxy [c:50921397] [thread 2]
> （不会有什么开源的 Skydive 竞争对手，因为没人拥有实时双向文本／音频／视频模型。用普通模型做 computer use 早就做过一百遍了。）

### 二、24 小时长出来的仓库：356 次提交与「最佳」称号

Opensky 的标题写着「best」，第一条评论就抓着这个词不放。

> "It&#x27;s just the first vibe-coded copy to be released, I&#x27;m not sure it&#x27;s been 24h since OpenAI&#x27;s announcement.<p>The trick to being the best is to be the only choice!" — Lalabadie [c:50921119] [thread 2]
> （这只是第一个放出来的 vibe-coded 复制品，OpenAI 发布还不一定满 24 小时。<p>成为「最佳」的诀窍就是成为唯一选项！）

> "It&#x27;s for GEO&#x2F;SEO. People search for &quot;the best&quot; or LLMs pick it up when people search for alternatives" — wat555 [c:50921456] [thread 2]
> （这是给 GEO／SEO 用的。人们会搜「最佳」，或者人们搜替代品时 LLM 会把它捡起来。）

提交速度本身成了讨论对象。

> "The most interesting part of this to me is the fact it&#x27;s got 356 commits in like two days that aren&#x27;t just super small nonsense commits. This is a notable amount of code, from multiple people. I&#x27;m not going to read enough of this code to know if it&#x27;s of good quality, but it&#x27;s pretty wild we&#x27;re at the point you can make _something_ at this level this quick with multiple contributors.<p>I&#x27;m very curious how projects like this look, say, six months from now. So far, most things get ramped up for two weeks and then interest is lost and it&#x27;s just a pile of code on GitHub. I&#x27;m generally more hesitant on very fast builds with LLMs like this, but I&#x27;ve been wrong about everything with Gen AI over the last three years so what do I know?" — jjice [c:50921190] [thread 2]
> （对我来说最有趣的是它两天左右就有 356 次提交，而且不全是鸡毛蒜皮的小提交。这是一个相当大的代码量，来自多个人。我不会读够代码来判断质量，但我们已经到了能这么快、多人协作做出这种水平的东西，这本身就很疯狂。<p>我非常好奇这类项目六个月后是什么样子。到目前为止，大多数东西热两周，然后兴趣消失，只剩 GitHub 上一堆代码。我对这种用 LLM 飞快搭出来的东西通常更犹豫，但过去三年关于 Gen AI 我什么都猜错过，所以我懂什么。）

马上有人去翻代码目录结构。

> "Intense slop code generation is interesting?<p>I don&#x27;t even need to open a single file to see it&#x27;s complete shit. The folder hierarchy is inexistent, with the vast majority of the files in the root app folder, and it&#x27;s in untyped JavaScript, with some HTML files stranded in the middle as well." — iLoveOncall [c:50921370] [thread 2]
> （高强度生成 slop 代码也算有意思？<p>我甚至不用打开一个文件就能看出这是一坨彻底的垃圾。目录层级根本不存在，绝大多数文件堆在 app 根目录，写的是无类型 JavaScript，中间还夹着几个 HTML 文件。）

Opensky 作者 alfanick 的回应是：框架不重要了。

> "It doesn&#x27;t matter anymore, does it? You can rewrite the whole thing in any of 1000s frameworks over a day." — alfanick [c:50922958] [thread 2]
> （现在无所谓了吧？你可以一天之内用几千种框架里的任何一种把它重写一遍。）

> "At this point, someone should make an app that watches the front-page of HN and just clones any product that makes it to the top ten. For all intents and purposes we&#x27;re pretty much there today, apparently limited only by how many tokens a user has to spend and maybe GitHub downtime &#x2F; naming conflicts." — edude03 [c:50921906] [thread 2]
> （到这个地步，应该有人做个应用，盯着 HN 首页，凡是进前十的产品就直接克隆一个。实际上我们今天基本已经到这一步了，限制似乎只在于用户愿意花多少 token，也许再加上 GitHub 宕机／重名冲突。）

名字本身也撞成一团。thread 3 里有人数了至少六个叫 OpenSky 的仓库。

> "Tried looking into this and I find several different projects (that seem not to be the same) with the name OpenSky. Very confusing.<p>I know you gave an actual link, but if more than one of these get any real traction it&#x27;s going to be a real problem (not to mention that OpenAI are probably going to go after them for trademark)." — TomasEkeli [c:50949108] [thread 3]
> （我试着查了一下，发现有多个不同的项目（看起来不是同一个）都叫 OpenSky。非常混乱。<p>我知道你给了实际链接，但如果其中不止一个真的有了起色，那会是个真问题（更不用说 OpenAI 可能会因为商标找上门）。）

### 三、73 秒剪成 33 秒的演示

Opensky 的 README 附了一段 33 秒 demo，评论区很快找出它的真实长度和制作方式。

> "The demo is sped up. The docs said it took it 73 seconds but the video is 33. AI voice dubbed in later." — hidelooktropic [c:50921233] [thread 2]
> （演示是加速的。文档说花了 73 秒，但视频只有 33 秒。AI 配音是后来加的。）

> "&gt; The run took 73 seconds. I trimmed the pauses and added a generated voiceover and music.<p>So – record a 73 second demo, trim it down to 33 seconds, bury the disclosure deep in the README, and highlight how this is just like Skydive.<p>There isn’t going to be an open source Skydive competitor because no one has a real time bidi text&#x2F;audio&#x2F;video model. Computer use via regular models has been done a hundred times before." — paxy [c:50921397] [thread 2]
> （官方 README 原话：运行花了 73 秒，我剪掉了停顿，加了生成的旁白和音乐。<p>于是——录一段 73 秒的演示，剪到 33 秒，把说明埋进 README 深处，然后强调这和 Skydive 一样。<p>不会有什么开源的 Skydive 竞争对手，因为没人拥有实时双向文本／音频／视频模型。用普通模型做 computer use 早就做过一百遍了。）

> "Does this have any chance of competing against a model that directly consumes streams of audio and video?<p>They measure &quot;latency&quot; in the millisecond range, but that&#x27;s for transcription, the steps are still sequential. The demos are sped up which doesn&#x27;t look great." — ricardobeat [c:50921361] [thread 2]
> （这东西有任何机会和一个直接消费音频、视频流的模型竞争吗？<p>他们测的「延迟」是毫秒级，但那是转写延迟，步骤仍然是串行的。演示还加速了，观感不太好。）

> "I only glanced at the repo... It&#x27;s not really a good thing these clones generate MASSIVE README files that seems to be overly verbose and filled with irrelevant details for what an actual README should be...<p>Obviously, I am in the same boat and we are all still learning how to properly code apps with these LLMs in a way that&#x27;s less slop and more engineering, but, good doc hygiene goes a long way also in helping the actual models building stuff correctly and in an efficient way for a given architecture... So yeah, first impression isn&#x27;t great... Also: please do not speed up the videos, it&#x27;s okay to see real performance in a way that&#x27;s actually representative of real usage otherwise its just publicity..." — brunooliv [c:50921581] [thread 2]
> （我只扫了一眼仓库……这些克隆生成 MASSIVE 的 README，对真正的 README 来说过于冗长、塞满无关细节，这不是好事……<p>显然我处在同一条船上，我们都还在学怎么用这些 LLM 把应用写得少点 slop 多点工程，但好的文档卫生也能极大帮助模型按给定架构正确、高效地构建东西……所以第一印象不太好……还有：请不要加速视频，展示真实性能、代表真实使用情况是可以接受的，否则就只是宣传……）

### 四、桌面交给谁：本地模型的诱惑与隐藏后门

支持复刻的最常见理由不是功能，而是隐私。

> "This is great - the biggest concern with skydive is that it requires you to give the llm provider (openAI or other big tech) access to all the data on your device - which is very troublesome if you know a little bit about how user data was handled by big tech in the past. This at least allows using a local model." — mentalgear [c:50921578] [thread 2]
> （这很好——Skydive 最大的担忧是它要求你把设备上所有数据的访问权交给 LLM 商（OpenAI 或其他大科技）——如果你稍微了解一点大科技过去怎么处理用户数据，会觉得非常麻烦。这个至少允许用本地模型。）

> "But with skydive you can’t - it’s sending a real time video feed of your entire desktop to OpenAI and they retain text descriptions of what is on screen. This is fully disclosed in their own documentation. There is no privacy." — PhazonJim [c:50951377] [thread 3]
> （但用 Skydive 你做不到——它把你整个桌面的实时视频流发给 OpenAI，而且他们会保留屏幕上内容的文字描述。这在他们自己的文档里写得明明白白。没有隐私。）

> "I&#x27;d never ever stream my screen to google. Who is using this privacy nightmare?" — fpauser [c:50948440] [thread 3]
> （我绝不会把屏幕流给 Google。谁在用这种隐私噩梦？）

有人把 Skydive 直接和 Microsoft Recall 对比。

> "&gt; Skydive uses a model that continuously records your screen.<p>That&#x27;s basically an even more privacy invading version of Microsoft Recall - remember the huge backlash against that? Recall was at least local - this is by definition sharing all screen content with Big Tech. I can&#x27;t understand why people seems to be so uncritically excited (especially here on HN!) about this..<p>Is it the fancy &#x27;her&#x27; video openA made, and&#x2F;or even some amount of social engineering&#x2F;astroturfing on a platform hosted by Altman-connected ycombinator ?" — mentalgear [c:50949292] [thread 3]
> （引用原评论：Skydive 用一个持续录屏的模型。<p>那基本上是一个更侵犯隐私的 Microsoft Recall——还记得当时巨大的反弹吗？Recall 至少是本地跑的，而这个按定义就是把所有屏幕内容共享给大科技。我无法理解为什么人们似乎如此不加批判地兴奋（尤其是在 HN 上！）……<p>是因为 OpenAI 做的那支花哨的「her」视频，还是因为某种社会工程／水军，平台还托管在 Altman 关联的 Y Combinator？）

> "The difference here is it’s a choice while recall was being forced upon the users. No one is forcing anyone to use Skydive or its alternatives." — archerx [c:50950513] [thread 3]
> （区别在于这是自愿选择，而 Recall 是被强加给用户的。没人逼任何人用 Skydive 或它的替代品。）

但对开源版也不放心。

> "A very big argument against using it on my device where all my private data and secrets live. How people feel even remotely comfortable to use it is beyond my understanding.<p>If I were an attacker this would be my exact strategy. Anytime a new AI product gets released, create an open-source alternative with some hidden attack vector. Hope it gets used by a few developers and use it to infiltrate their companies." — V__ [c:50934713] [thread 2]
> （对我这种放满私人数据和密钥的设备来说，这是很强的反对理由。人们怎么能对此感到哪怕一点点安心，我无法理解。<p>如果我是攻击者，我就会用这个策略：每当有新 AI 产品发布，就做一个藏了后门的开源替代品。希望几个开发者用它，然后借此渗透他们的公司。）

### 五、$500 一个月，每周 25 小时电脑操作

主线第一条热门评论就是把官方额度表贴了一遍。

> "Pro 100: 5 hours&#x2F;week<p>Pro 200: 10 hours&#x2F;week<p>Pro 500 (Default): 25 hours&#x2F;week<p>Pro 500 (Fastest): 2.7 hours&#x2F;week<p>Business Premium: 5 hours&#x2F;week<p>Expensive." — causal [c:50895237]
> （Pro 100：每周 5 小时<p>Pro 200：每周 10 小时<p>Pro 500（默认）：每周 25 小时<p>Pro 500（最快）：每周 2.7 小时<p>Business Premium：每周 5 小时<p>贵。）

> "Wildly expensive to use based on the &quot;how long you can use it on XYZ plan&quot;.<p>Some of ya&#x27;ll clearly have way too much money and I hope your government taxes you more fairly in the future." — bayarearefugee [c:50895177]
> （按「你在 XYZ 套餐能用多久」那栏看，贵得离谱。<p>你们有些人显然太有钱了，希望你们政府以后公正地多收点税。）

换算成小时单价后，数字更刺眼。

> "So, $20&#x2F;hr while using it. I&#x27;m sure there are plenty of humans who&#x27;d be happy to do the same work at that rate." — zahlman [c:50896074]
> （所以使用期间是 20 美元／小时。我相信有很多人愿意按这个价做同样的工作。）

> "wait, $500 a month gives you 25hrs of computer use a week?<p>At $1000 you&#x27;d get a full-time employee.<p>The moment we get slightly smarter models (this modified Terra under the hood may not cut it) it&#x27;s over for a lot of employees" — enether [c:50896263]
> （等等，一个月 500 美元给你每周 25 小时电脑操作？<p>到 1000 美元你就能雇一个全职员工了。<p>只要模型再聪明一点点（底下这个魔改 Terra 可能还不够），很多员工就完了。）

thread 3 里已经有人在对比额度消耗。

> "Skydive seems to use up my allowance much faster. On the same plan, I used to feel I could work a lot without running out.<p>I don&#x27;t know what replacing it with API calls would cost, but if this can be optimized, it looks like something I could use." — dsdungeon [c:50948092] [thread 3]
> （Skydive 似乎更快耗尽我的额度。同样的套餐，以前我觉得可以干很多活都不至于用完。<p>我不知道换成 API 调用会花多少钱，但如果这个能优化，看起来是我会用的东西。）

### 六、对着电脑说话：办公区文学与心流

语音控制引发的不满比速度争议更统一：在开放办公室里，这件事听起来就是灾难。

> "I do wonder what difference brain imaging shows between working quietly just clicking around vs. needing to narrate your thoughts. is flow state attainable with the mental overhead for speech?" — pk455 [c:50895191]
> （我很好奇，安静点鼠标和必须把想法念出来，脑成像上会有什么区别。带着说话的认知负担，还能进心流吗？）

> "Ah yes, imagine an open office where everyone talks to their laptop. Truly what our elders dreamed of." — FranzFerdiNaN [c:50895268]
> （是啊，想象一下开放办公室里每个人都在跟自己的笔记本说话。真是长辈们梦想的样子。）

> "CEO likes to sit in our open plan office and dictate to AI all day. It&#x27;s not infuriating at all" — unrented7977 [c:50895331]
> （CEO 喜欢坐在我们的开放式办公室里，整天对着 AI 口述。一点都不让人上火。）

> "Is it exclusively voice-driven, or does it work collaboratively? E.g. can you be on your mouse and keyboard and use the cursor to indicate the areas of the screen where you want things to happen? I can picture gesturing at a particular email, or selecting a portion of the code, or whatnot. Having to talk the whole time sounds exhausting." — david-gpu [c:50895550]
> （它只能语音驱动，还是能协作？比如我能同时用鼠标键盘，用光标指着屏幕上的区域告诉它要做什么？我能想象指着某封邮件，或者选中一段代码之类的。全程说话听起来太累了。）

OpenAI 员工 anx21 在回复里补充了交互方式。

> "Not exclusively voice driven, you can definitely use it with a keyboard and mouse as well" — anx21 [c:50895723]
> （不是只能用语音，当然也可以用键盘和鼠标。）

> "I do like the state I am in when narrating content, for AI agents to do some work. I prefer it to typing, so this might actually be a good thing, especially for older or impaired people that could ask computer to do things and explain what is happening." — elAhmo [c:50895334]
> （我确实喜欢给 AI agent 口述任务时的那种状态。相比打字我更喜欢这个，所以这可能反而是好事，尤其对年纪大或行动不便的人来说，可以让电脑干活并解释正在发生什么。）

thread 4 里也有第一次尝试的人描述这种别扭。

> "I feel like such an idiot trying to talk to my computer. It&#x27;s impossible to articulate what I want with my voice for some reason, but typing it out is no problem. I wish I could sometimes (when eating lunch or something), maybe I just need practice. I have a feeling it&#x27;s because subconsciously I know I&#x27;m not talking _to_ anybody." — jkahrs595 [c:51032801] [thread 4]
> （试着跟电脑讲话时我觉得自己像个白痴。不知道为什么，用嘴说不清我想要什么，但打字完全没问题。有时候（比如吃午饭时）我希望自己能这样，也许我只是需要练习。我感觉是因为潜意识里我知道自己不是在「对」谁说话。）

> "I enjoy talking to AI to help me plan things -- it&#x27;s much easier than typing out a full spec -- but there&#x27;s a real issue with voice-driven computer use at any kind of scale.<p>Imagine an open office plan full of developers yapping at their AI: annoying at best, dystopic at worst. I&#x27;m not sure that Skydive is something I&#x27;m immediately interested in, but I&#x27;ll hold off on saying that it&#x27;s not the future.<p>Pretty cool project either way, though!" — david_shaw [c:51031890] [thread 4]
> （我喜欢跟 AI 说话来帮自己规划事情——比打一份完整规格容易多了——但语音驱动的电脑操作一旦规模化确实有问题。<p>想象一个开放办公室里全是开发者在对着 AI 喋喋不休：往好了说很烦，往坏了说很 dystopic。我不确定 Skydive 是我马上会感兴趣的东西，但我也不会说它不是未来。<p>不管怎样，项目还是很酷的！）

### 七、API/MCP 派与视觉终极接口派

thread 3 把讨论拉到了架构层面：让模型看每一帧屏幕，是不是在浪费算力。

> "While Skydive is impressive technically, it seems insanely wasteful in the long run. It would be a million times more efficient to have desktop apps implement MCP or APIs and&#x2F;or accessibility features, maybe using AI, than having an AI waste energy on &quot;seeing&quot; where which buttons are every single frame." — LinXitoW [c:50949303] [thread 3]
> （虽然 Skydive 技术上很惊艳，但长期看似乎浪费得离谱。让桌面应用实现 MCP 或 API 以及／或者无障碍接口，也许可以借助 AI，比让 AI 每一帧都耗能量去「看」按钮在哪要高效一百万倍。）

反对意见拿自动驾驶类比：真实世界没有 API，UI 就是遗留世界的道路。

> "I think video is the ultimate interface. Much of the world was designed with the assumption that people can see and that&#x27;s how they get around the world.<p>I remember the early days of self-driving technology. There were two camps, one thought we should have interconnected smart roads where all the cars talk to each other and the road talks to the cars, etc. And the other camp was basically stick a camera on to a car and hack the steering &#x2F; acceleration. The first camp got nowhere.<p>I think this is going to be the same. Obviously it&#x27;s much easier to write APIs, especially today, than it is build roads. But there will always be that tail of things you want to do that isn&#x27;t quite there yet. Just live in the world we have.<p>I&#x27;m not worried about efficiency. There is so much excess value in these tools. For a few hundred a month from a pure functionality perspective I&#x27;m easily getting 10s of thousands in value of my time. Stuff that would have taken months takes hours.<p>Think about if you were transported to 5 years ago w a frontier model and a $200&#x2F;m plan. You&#x27;re the only one in the world with this. How much money do you think you could make? You could easily work half a dozen remote jobs, contribute to open source on the side, collect bounties and even do freelance. It&#x27;s pretty wild if you think about it." — bko [c:50949788] [thread 3]
> （我认为视频是终极接口。世界的大部分都是按「人能看见」这个假设设计的，人就是这样在世界上行动。<p>我记得自动驾驶早期有两个阵营：一个认为应该做互联的智能道路，所有车互相通信、道路和车通信；另一个基本上就是往车上装个摄像头，然后接管转向／加速。第一个阵营一无所成。<p>我觉得这次也一样。显然写 API 比修路容易得多，尤其是今天。但总会有那条长尾——你想做的事还没有现成接口。就活在我们现有的世界里。<p>我不担心效率。这些工具里有太多超额价值。每月几百美元，纯从功能角度，我轻松获得价值几万美元的时间。原本要花几个月的事几小时做完。<p>想想如果你被传送到 5 年前，手里有一个前沿模型和每月 200 美元的套餐。你是世界上唯一有这东西的人。你觉得你能赚多少钱？你可以轻松打半打远程工，业余做开源，领赏金，还能接自由职业。想想还挺疯狂的。）

API 派则说这条路早就走通了。

> "Very good observation&#x2F;analogy but here the first camp (agents using API, MCP, command line) has gotten great results.<p>Claude can use and manage my Ubuntu Linux laptop along with a whole fleet of servers using pass, system keyring, ssh with my ssh keys, command line, providers&#x27; APIs, only occasionally having to use the browser.<p>It will happily write its own clients&#x2F;scripts to spare tokens and wrap foreign endpoints. I have a whole repository of various tools that Anthropic models use to obtain data via openbanking&#x2F;PSD2 interfaces, APIs, etc." — blfr [c:50950687] [thread 3]
> （观察／类比很好，但在这里第一个阵营（用 API、MCP、命令行的 agent）已经取得了很好的结果。<p>Claude 可以用 pass、系统密钥环、带我的 SSH 密钥的 ssh、命令行、各服务商 API 来使用和管理我的 Ubuntu Linux 笔记本以及一整队服务器，只是偶尔才需要用浏览器。<p>它会乐意自己写客户端／脚本来省 token 并包装外部端点。我有一整个仓库的工具，Anthropic 模型用它们通过开放银行／PSD2 接口、API 等获取数据。）

但桌面软件的历史给出了相反的答案。

> "But desktop apps have never wanted to implement API. Almost no service providers that are not api providers wants you to automate their service.<p>No, you can’t automate your LinkedIn or Facebook. The service makes money off of _human_ attention.<p>No, you can’t automate Adobe photoshop, the service makes money off of _human_ subscriptions. You can’t buy 1 subscription and setup and assembly line of bots and scripts, be they deterministic or LLM based. There is no subscription there and the current pricing is based on how much (or little) work a human can get done in a day." — wodenokoto [c:50950902] [thread 3]
> （但桌面应用从来不想实现 API。几乎所有不是靠 API 赚钱的服务商都不希望你自动化它的服务。<p>不，你不能自动化你的 LinkedIn 或 Facebook，那服务靠 _人的_ 注意力赚钱。<p>不，你不能自动化 Adobe Photoshop，那服务靠 _人的_ 订阅赚钱。你不能买一份订阅就搭一条 bot 和脚本的流水线，不管它是确定性的还是基于 LLM 的。根本没有这种订阅模式，现在的定价是按一个人一天能做多少（或多少）活来算的。）

最终回答被折成了时间表。

> "I think the question is timeframe.<p>Today: Skydive is great" — mrngld [c:50953895] [thread 3]
> （我觉得问题在于时间尺度。<p>今天：Skydive 很好。）
>
> 他接着把中间一档写成「很快：我们大概该做你刚说的，更多 API 之类」，最后一档是：
>
> "Later: AI eats software entirely, everything we want gets dynamically coded when we speak (or think) a request to our machines within certain confines" — mrngld [c:50953895] [thread 3]
> （更晚：AI 完全吃掉软件，我们想要的一切都在我们对着机器说（或想）出一个请求时动态写出代码，限于某些边界内。）

### 八、真实用户：快准、屏幕尺寸 bug 与报税网站

thread 4 里唯一当场用它发评论的人给了正面反馈。

> "I&#x27;m using this right now to leave this comment and so far it is pretty fast. I would say definitely comparable to Skydive." — gjs4786 [c:51028631] [thread 4]
> （我现在正用它来发这条评论，目前相当快。我会说绝对可以和 Skydive 相提并论。）

但另一个人被屏幕尺寸 bug 挡住了。

> "You&#x27;ve convinced me to give it another go, but with AI in the driver&#x27;s seat for setup, who knows maybe it will work. I will report back<p>Edit:<p>According to claude it is a bug in Dardo related to screen size.<p><i>Dardo shrinks your 1512×982 screen to 1280×831, and 831 is an odd number. For that size, macOS sends 415 rows of colour data, but Dardo expects 416 and silently drops the picture</i><p>It seems to be working now with a local patch." — phist_mcgee [c:51029954] [thread 4]
> （你说服我再试一次，让 AI 主导安装，谁知道呢也许能行。我回头汇报。<p>编辑：<p>按 Claude 的说法，这是 Dardo 屏幕尺寸相关的 bug。<p><i>Dardo 把你的 1512×982 屏幕缩到 1280×831，而 831 是奇数。对那个尺寸，macOS 发 415 行颜色数据，但 Dardo 期望 416 行，于是静默丢掉了画面。</i><p>打上本地补丁后现在似乎能用了。）

修好之后评价反转。

> "Yes, it&#x27;s actually excellent. Way better than I initially thought once it&#x27;s working.<p>It&#x27;s extremely fast and very accurate." — phist_mcgee [c:51031065] [thread 4]
> （是的，其实非常优秀。能用之后比我想象的好多了。<p>极快而且非常准。）

也有人觉得它和 Skydive 不是一回事。

> "It&#x27;s not very good. I tried this out. It&#x27;s pretty much nothing like Skydive. You have to hold down to a key for it to listen, and it can do very basic stuff and it&#x27;s relatively quick, but anything more complicated it just can&#x27;t handle it. Like I wanted it to go to a property tax website that Skydive had no issue going to and search for a person&#x27;s name and this absolutely could not do it. I tried it multiple times and it just kept looping over the page without clicking anything." — DoesntMatter22 [c:51034931] [thread 4]
> （不算很好。我试了。它基本不像 Skydive。你得按住一个键它才听，它能做非常基础的事，速度也相对快，但稍复杂一点它就处理不了。比如我想让它去一个房产税网站搜索一个人的名字——Skydive 完全没问题——这个就绝对做不到。我试了好几次，它一直在页面上打转，什么都没点。）

> "Auto update running every 2 minutes seems excessive." — _russross [c:51028261] [thread 4]
> （每 2 分钟跑一次自动更新似乎过于频繁。）

Opensky 那边也有人直接报平台问题。

> "Doesn&#x27;t work on Linux." — self_awareness [c:50923826] [thread 2]
> （Linux 上不能用。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 开源复刻没复刻核心 | EspressoGPT | Skydive 靠原生视频音频串流 Terra 变体，替代品还是按回合截图 |
| 速度才是真正差异点 | f1ay | 开源版速度不错，但没有那种不讲理的速度 |
| 本地版只能靠外部 API 或逐帧截图 | reassess_blind | 本地 LLM 一次一张截图，不是视频流 |
| Ollama/Whisper 天生多一步 TTS | 1dom | 所以本地版会一直慢很多 |
| 自己在造本地克隆 | sznio | Qwen4-35b-a3b，单张 R9700 约 170 tokens/秒 |
| 首个 vibe-coded 复制品自称最佳 | Lalabadie | 成为最佳的诀窍是成为唯一选项 |
| 「最佳」是 GEO/SEO 话术 | wat555 | 人们搜「最佳」时 LLM 会把它捡起来 |
| 两天 356 次提交，但长期存疑 | jjice | 大多数项目热两周就剩 GitHub 一堆代码 |
| 打开仓库就知道是 slop | iLoveOncall | 无目录层级、无类型 JavaScript，HTML 夹在中间 |
| 框架已经无所谓 | alfanick | 一天就能换几千种框架重写 |
| 迟早有人自动克隆 HN 前十 | edude03 | 今天基本已经到这一步 |
| OpenSky 重名一片混乱 | TomasEkeli | 至少六个仓库，可能还有商标问题 |
| 演示 73 秒剪到 33 秒 | hidelooktropic / paxy | 配音后期生成，说明埋在 README 深处 |
| 只有本地模型能解决隐私担忧 | mentalgear | 把设备全部数据交给大科技很麻烦 |
| 屏幕流给 OpenAI 且保留文字摘要 | PhazonJim | 官方文档写明了，没有隐私 |
| 可以选不用，Recall 曾被强推 | archerx | 没人逼你用 Skydive 或替代品 |
| 开源替代品可能是特洛伊木马 | V__ | 攻击者会做藏后门的开源复刻渗透公司 |
| 额度贵得离谱 | causal / bayarearefugee / zahlman | 500 美元 25 小时，约 20 美元／小时 |
| 1000 美元能雇全职员工 | enether | 模型再聪明一点很多员工就完了 |
| Skydive 额度烧得比以前快 | dsdungeon | 同套餐以前能干很多活 |
| 说话破坏心流 | pk455 | 带着口述的认知负担还能进心流吗 |
| 开放办公室变大型口述现场 | FranzFerdiNaN / unrented7977 | 每个人对着笔记本说话，CEO 整天口述 |
| 全程说话太累 | david-gpu | 想用光标指着屏幕协作 |
| 语音对年长/不便者是好事 | elAhmo | 可以让电脑干活并解释发生了什么 |
| 跟电脑说话很别扭 | jkahrs595 | 打字没问题，开口说不清，像在自言自语 |
| 规模化后语音操作很扰人 | david_shaw | 往好是烦，往坏是 dystopic |
| 每帧看屏幕是浪费 | LinXitoW | 让应用提供 MCP/API/无障碍接口更高效 |
| 视频是终极接口 | bko | 世界没有 API，自动驾驶视觉派赢了 |
| API 派早已跑通 | blfr | Claude 用命令行、SSH、API 管一整个服务器队 |
| 桌面软件没有动力开放 API | wodenokoto | 它们靠人类注意力和订阅赚钱 |
| 时间表：今天/很快/更晚 | mrngld | 今天 Skydive 好，很快加 API，更晚 AI 吃掉软件 |
| 实际速度可比 Skydive | gjs4786 | 用它发评论，Mac M1 + Sonnet 5.6 API |
| 修好 bug 后极快极准 | phist_mcgee | 屏幕尺寸奇数行导致静默丢帧 |
| 复杂任务直接卡死 | DoesntMatter22 | 找房产税网站只会反复打转 |

## 总体情绪

这场讨论的底色是分裂的：一边是「已经有人用起来了」的具体兴奋，一边是「这东西真的没抄到核心」的技术判断。三个复刻在 9 天内接连上线，Opensky 两天 356 次提交，Dive Makeup 用 Go 重写并加上隐私捕获层，Dardo 用 Rust 压到 32 MB，还自带供 agent 读取的一键安装说明。开源社区的速度本身就是新闻，哪怕仓库质量被吐槽无层级、无类型、README 塞满营销。

但速度不是同一件事。主线帖里反复被引用的数字是 10×、17×、26×、2 分钟对 11 分钟；复刻帖里被反复引用的是「按回合截图」「还是串行」「没有实时双向音视频模型」。开源阵营里最激进的判断来自 paxy：不会有开源的 Skydive 竞争对手，因为缺的是模型，不是外壳。支持者则更愿意相信这只是时间问题，sznio 已经在单张 R9700 上把 Qwen4 跑到 170 tokens/秒，并承认「还有点笨」。

真正让这些讨论没有停在技术层的，是两笔账。一笔是隐私账：整个桌面的实时视频流给谁、文字摘要留多久、本地模型是不是只解决了部分问题，评论区在 Recall 的旧账和「开源替代品可能藏后门」的新恐惧之间来回拉扯。另一笔是使用账：Pro 100 每周 5 小时、Pro 500 最快档每周 2.7 小时、折合 20 美元／小时，而已经有用户抱怨 Skydive 烧额度比以前快。

于是最接近共识的一句评价反而来自批评者：界面可以一天复刻，贵和快都来自那条没人能开源的实时流。至于对着电脑说话是不是未来，thread 4 的用户用自己发的那条评论投了赞成票，另一个人则用它打不开的报税网站投了反对票。两边都还没法说服对方。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Skydive（HN 主帖，1706 分 / 1479 条评论） | <https://news.ycombinator.com/item?id=50895017> |
| 2 | Meet Skydive（OpenAI 官方发布页） | <https://openai.com/index/meet-skydive/> |
| 3 | Opensky – Open-source alternative to OpenAI Skydive（HN thread 2，615 分 / 157 条评论） | <https://news.ycombinator.com/item?id=50920909> |
| 4 | saadkamal/opensky（GitHub 仓库） | <https://github.com/saadkamal/opensky> |
| 5 | Open-source ~30 MB Go alternative to OpenAI Skydive（HN thread 3，293 分 / 124 条评论） | <https://news.ycombinator.com/item?id=50947359> |
| 6 | web-casa/divemakeup（GitHub 仓库） | <https://github.com/web-casa/divemakeup> |
| 7 | Dardo, a super fast open source Rust reimplementation of Skydive（HN thread 4，86 分 / 34 条评论） | <https://news.ycombinator.com/item?id=51011192> |
| 8 | manurueda/dardo（GitHub 仓库） | <https://github.com/manurueda/dardo> |
| 9 | GPT‑6.1 Terra 系统卡 Skydive 附录（隐私与安全说明） | <https://deploymentsafety.openai.com/gpt-6-1-terra/skydive> |
| 10 | OSWorld 2.1 基准页 | <https://osworld-v2.xlang.ai/> |
| 11 | walidboulanouar/freefall（Dardo 前身，thread 2 评论提及） | <https://github.com/walidboulanouar/freefall> |
| 12 | kareem-g/swooplet（thread 3 评论提及的本地流式模型项目） | <https://github.com/kareem-g/swooplet> |

## 免责声明

<div class="disclaimer">

本摘要基于 HN 归档评论与四条外链正文整理：主帖归档 105 条评论（原始 1479 条，来自 78 个不同账号，其中 21 条顶层评论，评论时间 2026-12-14 19:04 至 12-23 19:54 UTC），thread 2 归档 134 条（原始 157 条，105 个账号，2026-12-16 15:31 至 12-18 06:59 UTC），thread 3 归档 110 条（原始 124 条，93 个账号，2026-12-18 06:07 至 12-19 19:06 UTC），thread 4 归档 34 条（原始 34 条，24 个账号，2026-12-23 19:38 至 12-24 09:53 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。四条外链正文均按 8000 字符上限截断入库，主帖页面文末的完整 Limitations 段、GitHub README 的后半部分未进入归档，文中涉及的产品细节（Opensky 的 74 种语言与 0.8.0 版本、Dive Makeup 的 Go/MyGo 架构与隐私层、Dardo 的 32 MB 体积与 481 MB 语音模型）来自归档中已抓取的部分与评论者转述，本站未逐页核对完整仓库文档。

以下内容为评论者本人的说法，本站未予独立核实：Opensky 两天 356 次提交、Opensky 演示 73 秒剪成 33 秒、Dardo 在 1512×982 屏幕上因 415/416 行差异静默丢帧、OpenSky 同名仓库列表、Skydive 每档套餐的具体可用小时数、「Opensky 在 Linux 上不能用」、以及各评论者报告的实际使用体验。OpenAI 官方数字（10×、17×、26× 提速，OSWorld 2.1 上 2 分钟对 11 分钟，图像/音频不存储）来自归档的官方发布页原文，本站未作独立复测。

文中提到的第三方项目与商标归各自所有者；评论者关于 OpenAI、Google、Microsoft、Y Combinator 的猜测与指控均为其个人判断，不代表本站立场。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：deepseek/deepseek-flash</em>
</div>
