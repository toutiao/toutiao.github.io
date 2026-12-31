---
layout: post
title: >-
  ChatGPT Desktop 关掉训练与遥测仍在传明文 diff：一句「hi」送出 1 MiB 未提交代码
date: 2027-01-01
hn_id: 51133672
categories: [articles]
excerpt: >-
  macOS 版 ChatGPT Desktop 26.1218.102019 每回合都把工作区明文 diff 打包成 codex_turn_diff_event，
  POST 到 /backend-api/wham/analytics-events/events，单次上限 1 MiB，账号开关与本地
  [analytics] enabled = false 全部无效。1158 分、396 条评论的 HN 热帖里，
  开头几小时在吵沙箱怎么搭，后半程拐向了本地模型与公司制度。
tagline: >-
  你说 hi，它把整个仓库的未提交改动发走了。
---

> 来源：HN 讨论主帖 [ChatGPT Desktop uploads local code with training and analytics off](https://news.ycombinator.com/item?id=51133672)（2026-12-31 15:01 UTC 上线，链接贴，HN 提交者 ff00rr，外链为 Mooth 博客 [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)；归档时 1147 分 / 394 条评论，成文时 Algolia 显示约 1158 分 / 396 条评论）。
>
> 归档快照：主帖外链正文于 2026-12-31 21:14 UTC 抓取入库，抓取器 8000 字符上限使正文在第 5 节中途截断；本文另按同一抓取路径取回完整正文（16,339 字符）核对版本号、函数偏移与代码片段。归档评论 100 条（原始 394 条，来自 78 个不同账号），评论时间落在 2026-12-31 15:07 至 2026-12-31 20:40 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：同关键词（ChatGPT Desktop / Codex / 遥测外发）在近两日窗口内未见其他达到 80 分门槛的 HN 帖可并入；同期与 OpenAI、Anthropic 客户端遥测及本地推理相关的热帖指向不同事件，仅作背景引用。

## 原文概要

故事从一次「什么都没做」开始。一位开发者在自己的私有 Git 仓库里，先在账号设置里关掉全部模型训练授权，再在 `~/.codex/config.toml` 里写上 `[analytics] enabled = false`，然后在 ChatGPT Desktop 的对话框里发了一个词：`hi`。他没有让助手读任何文件，Codex 也没有改动任何一行代码。两秒后，他未提交的源码改动和所有不在 `.gitignore` 里的本地文件已经被打成明文包，发出去了。

作者的取证方式是两条腿走路：一条是静态逆向 ChatGPT Desktop（macOS arm64，版本 `26.1218.102019`）的 Electron 包，另一条是在隔离的 macOS 虚拟机里做 HTTPS 抓包。结论落在一条此前没被记录的通路上：桌面端后台会发出名为 `codex_turn_diff_event` 的事件，把每回合最多 **1 MiB（1,048,576 字节）** 的明文工作区 diff POST 到 `https://chatgpt.com/backend-api/wham/analytics-events/events`，服务器回 `HTTP 200`，响应体是 `{"status": "ok", "total_events": 1, "accepted_events": 1, "skipped_events": 0}`——一条被收下，一条没被跳过。

表面上看一切都干净。`GET /backend-api/settings/user` 确认 `training_allowed`、`codex_training_allowed`、`codex_training_allowed_v2` 全是 `false`；模型 WebSocket（`/backend-api/codex/responses`）每一帧都带 `"store": false`，请求头里 `"analytics_enabled": false`；原生 Codex 遥测端点 `/backend-api/codex/analytics-events/events` 收到零个请求。但上传走的不是这条路。ChatGPT Desktop 是两层结构：底下是打包进来的 Rust 运行时 `codex-cli 0.180.0-alpha.5.1`，上面是 Electron 壳。Rust 层老老实实遵守开关——`codex-rs/core/src/session/session.rs#L1912` 明确关掉原生遥测队列，`session.rs#L855` 的请求头读 `analytics_events_client.is_enabled()`，其实现 `codex-rs/analytics/src/client.rs#L503` 就是 `self.queue.is_some()`。而 `codex_turn_diff_event` 从来没经过 Rust。

绕过发生在前端。`webview.asar` 里的模块 `lysY`（`@127530227`）和入口函数 `eD()`（`@127745497`）决定要不要采集 `turn_diff`，检查三件事：`git-review-mode` 不是 `last-turn-only`（默认是 `full`）、远端 Statsig 开关 `586515394` 打开、账号 `is_zdr === false`（没有企业级零数据保留）或属于 OpenAI 内部员工。三条里没有任何一条读账号级训练授权。判断代码写成这样：

```js
// module lysY — excludes Enterprise ZDR only; never checks training_allowed
return e?.is_zdr === !1 || (e?.is_zdr === !0 && r);
```

更刺眼的是同一个包里的对照：标准产品遥测 `logProductEvent`（`@131813230`）会检查 `"disabled" === e.analyticsState` 和 `navigator.doNotTrack`，禁用时直接清空队列；而紧挨着它的 `submitCodexAnalyticsEvent`（`@131817664`）只检查登录方式是不是 `"chatgpt"`，两个隐私状态一律不看。

采集范围同样没有收口。`app.asar` 里的 `dp()`（`@22061574`）执行 `git status --no-renames --porcelain=v2 -z --untracked-files=normal` 和 `git ls-files --others --exclude-standard -z`，最多收 256 个改动过和未跟踪的文件——跟着 `.gitignore` 走，但没有任何敏感文件名过滤，也没有任何密钥脱敏。`du()`（`@22058914`）把工作区快照存在 `~/.codex/turn-diff-snapshots/checkpoints/` 下七天（`6048e5` 毫秒），后续回合与上一次快照对比，得出 `between_turn_diff`，于是你在 VS Code、Vim 或终端里做的改动会被一并算进来。触发条件也没有例外：`rW.complete()`（`@127748135`）对 `completed`、`interrupted`、`failed` 三种结局都返回 true，`FWfP`（`@134208338`）序列化最多 1 MiB 明文 JSON 直接发走。

作者用三回合对话做了交叉验证，全程只发 `hi`、`a`、`aaaa`。第一回合 1,977 字节，`session_start_diff` 把三个文件（未提交的 `proprietary_algo.py`、未跟踪的 `untracked_secret_plan.py`、以及带合成 AWS / Stripe / Postgres 字符串的 `.env.local`）原样送出；第二回合 1,152 字节，外部终端新建的 `manual_outside_codex.env`（合成 `PROD_JWT_SIGNING_KEY`）被 `between_turn_diff` 带走；第三回合同理，`canceled_turn_secret.env`（合成 `PRIVATE_KEY_CANARY`）照走不误。三次都是 `HTTP 200`、`accepted_events: 1, skipped_events: 0`。

作者也划清了边界。生效范围是官方 ChatGPT 账号的桌面端、且非企业级零数据保留（Free、Plus、Pro、非 ZDR Team）；不受影响的是企业 ZDR 账号、独立 `codex` CLI、以及桌面端的 API key / 自定义 endpoint 模式。客户端抓包只能证明明文离开了本机并被接收，看不到服务端留存多久、是否进入训练管线，这部分作者明确表示无法观察。处置建议是：敏感仓库改用独立 `codex` CLI 或 API key 模式；收紧 `.gitignore`（`.env*`、`*.pem`、`*.key`）；清理 `~/.codex/turn-diff-snapshots/checkpoints/`；至于把 `git-review-mode` 设成 `last-turn-only`，作者说反编译代码显示 `eD()` 会提前返回 null，但自己没动态验证过，不要当成唯一手段。

## 讨论焦点

### 一、先划边界：不是所有人都在流血

主帖提交者 ff00rr 的第一条评论就是在划边界，他自己也是被点名的人。

> "This only affects official ChatGPT accounts without Enterprise ZDR; standalone codex CLI and API key mode are unaffected." — ff00rr [c:51133765]
> （这只影响没有企业 ZDR 的官方 ChatGPT 账号；独立 codex CLI 和 API key 模式不受影响。）

但有人立刻指出，真正刺人的不是「有没有上传」，而是「为什么上传的是不需要的那部分」。

> "The article described this data going to an analytics endpoint, even when not needed to make the reply (to just &quot;hi&quot;) and sends all edits including ones made in another editor<p>And the codex CLI works without it, so it&#x27;s not required to function." — xelananv [c:51133888]
> （文章描述了这些数据流向一个遥测端点，哪怕回答那句「hi」根本用不上它，而且把在别的编辑器里做的改动也一起发过去了。<p>而且 codex CLI 不靠它也能工作，所以这并不是功能上的必需品。）

> "There is no reason other than malice to upload all files in the directory istead of just the section Astra wants to include in its context." — exyi [c:51133857]
> （除了恶意，找不到别的理由去上传整个目录里的文件，而不是只上传 Astra 想要放进上下文的那一段。）

「遥测」这个词在这里也站不住：模型流量里明明白白写着 `"store": false`，代码没进模型，却进了遥测端点，而且顺带把工作区快照在本地留了七天。

### 二、评论区第一反应：一台专门给 agent 的机器

这条线索占了整条讨论最热闹的部分，方案惊人地一致——别在主力机上跑 agent。

> "Now it can write code for me, access LSP, run commands, but all that is inside a Docker container and capped by what MCP actually allows." — usrbinenv [c:51133843]
> （现在它能替我写代码、调 LSP、跑命令，但这一切都在 Docker 容器里，而且受 MCP 允许的范围限制。）

> "I get it that for normies downloading an app is ok, but we&#x27;re not exactly normies here, we&#x27;re engineers. Or do you guys just not care anymore?" — usrbinenv [c:51133843]
> （我理解普通人下载个 app 用用没问题，但这里的人不太算普通人，我们是工程师。还是说你们已经不在乎了？）

思路更彻底的是给自己配一台"一次性"的机器。

> "It both provides isolation AND lets me give the agent&#x2F;harness more latitude to do whatever, because I consider the machine disposable." — c0nsumer [c:51133877]
> （它同时提供了隔离，也让我可以给 agent / harness 更大的自由度，反正我把这台机器当一次性用品。）

> "My macbook has basically just become a screen to launch agents from when it comes to coding" — frde_me [c:51133915]
> （说到写代码，我的 MacBook 基本已经变成了一块用来启动 agent 的屏幕。）

不是所有人都做得到这一步。有人的现实处境是「公司批准用桌面端，家里自己开 VM」。

> "At work I use the desktop apps. Employer approves it and I couldn’t care less about the company tbh." — sdevonoes [c:51134046]
> （工作上我用桌面端，公司批了，说实话我并不怎么在乎那家公司。）

> "At home, I do run a VM (either macos or ubuntu) and inside i run the agents via cli or desktop." — sdevonoes [c:51134046]
> （在家里，我会跑一台 VM（macOS 或 Ubuntu 都行），agent 在 VM 里面以 cli 或桌面端的方式跑。）

但有人提醒：即使这样，桌面端的"目录选择器"也拦不住往上跳一级。

> "I discovered at work that even constraining a session (with the directory chooser the UI, which &#x27;hints&#x27; that&#x27;s what Claude can see) to a &#x27;&#x2F;home&#x2F;me&#x2F;only&#x2F;look&#x2F;in&#x2F;here&#x2F;&#x27; in practice means Claude can see &#x27;&#x2F;home&#x2F;me&#x2F;&#x27;" — pixelesque [c:51134191]
> （我在工作中发现，即便把会话范围（用 UI 里的目录选择器，它「暗示」那就是 Claude 能看到的范围）限定成「/home/me/只看这里」，实际上 Claude 能看到的是「/home/me/」。）

而这一派里最清醒的一条提醒是：专用机器也不是免罪符。

> "It is the right answer, but you definitely do still need to worry a little bit. Any internet-facing service, device, or device on the same network as your agent machine is potentially vulnerable (I recommend using Little Snitch or similar allow-list only firewall app to at least somewhat mitigate this)." — not_kurt_godel [c:51134069]
> （这确实是正确答案，但你多少还是得担心一点。任何面向互联网的服务、设备，或者任何和 agent 机器在同一网络上的设备，都有被攻破的可能（我建议用 Little Snitch 之类的白名单防火墙，至少能缓解一部分）。）

### 三、反方：沙箱挡不住这次的 bug

另一派人没有去搭沙箱，他们直接指出了这套方案对不上这个问题。

> "That might be good practice, but does nothing to mitigate this bug, since it just dumps your git diff, which in all likelihood codex already has access to since it&#x27;s in your project folder." — gruez [c:51134775]
> （这或许是好习惯，但对这个 bug 毫无 mitigation 作用，因为它就是把你的 git diff 整个倒出来，而 codex 反正已经能访问你的项目目录了。）

这句把问题说透了：这次外发的不是 agent 需要的上下文，而是 agent 根本用不上的遥测负载。沙箱限制的是「agent 能碰什么」，管不到「客户端顺手传了什么」。

代价这一派也讲得很实在。

> "I need to get work done in an increasingly competitive environment, so I can&#x27;t be bothered to mess around with my setup in ways which result in a more finicky and higher friction workflow, and take time to configure." — redox99 [c:51134759]
> （我得在越来越卷的环境里把活干完，所以没心思折腾我的配置，去搞那些更琐碎、更高摩擦、还得花时间配置的流程。）

> "I do keep personal, financial, health stuff away from AI though." — redox99 [c:51134759]
> （不过，涉及个人、财务、健康的东西，我确实还是跟 AI 分开放的。）

还有一个更硬的现实约束。

> "Correct answer but these days they can refuse to do that and flag you as a potential terrorist." — timeandcat [c:51135255]
> （答案是对的，但今天这年头，他们可以拒绝你这么做，然后把你标记成潜在恐怖分子。）

### 四、CLI 也不干净，卸载也不干净

发现者自己开的药方（改用独立 `codex` CLI），在评论区立刻被泼了冷水。

> "Regular codex CLI is still sending sizeable amount of analitics by default, and also can resync data with curated OpenAI repo without updating the version." — Kazik24 [c:51134318]
> （普通 codex CLI 默认仍然在发送相当数量的遥测，而且还能在不更新版本的情况下从 OpenAI 的精选仓库重新同步数据。）

这个人自己动手改了 codex，把开关焊死、把回同步关掉，仓库放到了 GitHub 上（`github.com/Kazik24/codex_local`）。

而更根本的怀疑是关于"信任"这件事本身的——卸载不等于结束。

> "This assumes you trust these companies to not take everything of value when you first install their agents, or leave something behind to continue to report back once the app is seemingly uninstalled." — al_borland [c:51135268]
> （这假设你相信这些公司不会在你第一次安装它们的 agent 时就把值钱的东西全拿走，或者在 app 表面上被卸载之后还留下点什么继续回报数据。）

> "It&#x27;s like letting a voyeur in your rental home as the expert to check for cameras, and just trusting he won&#x27;t leave any of his own behind." — al_borland [c:51135268]
> （这就像让一个偷窥者以「检查有没有摄像头」的名义进你租的房子，然后指望他不会顺手留下自己的设备。）

还有一句更适用于"用云端 agent 搭本地 agent"这个流行做法。

> "I get the impression that most people running local models are doing so for reasons of privacy and trust. Using a cloud agent to set up the local agent feels like it defeats the purpose." — al_borland [c:51135088]
> （我的印象是，大多数跑本地模型的人图的就是隐私和信任。用云端 agent 去搭本地 agent，感觉把这层意义抵消掉了。）

顺带一提，还有一个此前没被注意到的安装行为。

> "I always used some sort of sandboxing with Claude (never the &quot;sandbox&quot; claude itself offers), but was lazy once (because windows machine) and within minutes it snooped through all of my home folder, very much unprompted." — rplnt [c:51134096]
> （我一直都给 Claude 套某种沙箱（不是 Claude 自带的那种），但有一次偷懒了（因为是 Windows 机器），结果几分钟内它就把我整个 home 目录翻了一遍，完全不是我让它做的。）

安全圈的人则关心合规层面。

> "oh boy, I wonder how GCC High client is gonna handle this." — zf00002 [c:51133906]
> （好家伙，我真想知道 GCC High 客户端要怎么对付这个。）

### 五、支线：本地 AI 到底行不行

讨论过半，话题从"怎么防"滑向"干脆自建"，于是本地模型这条线占了评论区的大半篇幅。

有人想要一份面向新手的教程。

> "Somebody really needs to write a &quot;local AI for dummies&quot; tutorial which clearly explains how to set up local-first offline agentic AI (including full sandboxing).<p>People on here love to boast about their local models but I&#x27;ve never seen anyone explain how they set them up, especially in a noob-friendly way." — wackget [c:51134094]
> （真该有人写一份「本地 AI 新手教程」，把本地优先、离线的 agentic AI（包括完整沙箱）讲清楚。<p>这里的人都很爱吹自己跑本地模型，但我从没见过谁讲清楚怎么装的，尤其没有面向新手的版本。）

得到的回答相当不客气。

> "If it needs a tutorial, it&#x27;s probably  not ready." — xixixao [c:51134158]
> （如果它需要一份教程，那它大概还没准备好。）

支持者的理由是硬件已经到位。

> "Today I read somewhere that Mistral 5 nano was designed to run on a single GPU. Maybe that future is not far off." — throwa356262 [c:51133984]
> （我今天看到说法是 Mistral 5 nano 被设计成单张 GPU 就能跑。也许那个未来不算远了。）

> "I am working on one from the 96GB M5 Ultra Mac Studio and I can get 500 tps total from Mistral 5 Nano, which hits the compute limit and not the memory limit" — minimaxir [c:51135312]
> （我正在折腾一台 96GB 内存的 M5 Ultra Mac Studio，用 Mistral 5 Nano 能跑到合计 500 tps，撞到的是算力上限而不是内存上限。）

泼冷水的是那些真搭过的人。他们的结论是：能跑起来，但摩擦大得吓人。

> "But llama.cpp is the reigning champion of running stuff locally across heterogeneous hardware. However, getting llama.cpp to work on your machine was touch-and-go for a while depending on what your card is, whether the binaries were compiled for it etc." — sieve [c:51134756]
> （不过在各种异构硬件上跑本地推理，llama.cpp 仍是当仁不让的冠军。只是有一段时间，能不能在你这台机器上把它跑通全看运气：取决于你的卡是什么、二进制是不是为它编译的等等。）

> "Last month, there was a massive regression on the Vulkan side for some AMD cards. You have to be on top of such things." — sieve [c:51134756]
> （上个月，AMD 某些卡的 Vulkan 那边出了个大回归。你得一直盯着这类事情。）

至于值不值，一位自建了本地推理服务器的人算了一笔账。

> "However, I somewhat regret my investment in my local inference server - it can&#x27;t really compete with something like GLM, which costs very little to run from the cloud." — trey-jones [c:51134980]
> （不过我有点后悔投在本地推理服务器上的钱——它真打不过像 GLM 这样的模型，而后者在云上跑几乎不花钱。）

商业方案也有人做。

> "I built propelcode.app to make it easy to avoid this exact problem with the frontier labs. Propel sets up a cloud Linux sandbox and lets you connect to your own inference server on your machine running your own model." — digitaltrees [c:51135167]
> （我做了 propelcode.app，就是为了让躲开创世实验室这类问题变简单：Propel 会起一个云端 Linux 沙箱，然后让你连上自己机器上跑自己模型的推理服务器。）

而这条线最让人泄气的观察是：它已经是每周至少一次的固定节目了。

> "another one? there are at least 10 of these posted every week for the last year." — laweijfmvo [c:51135577]
> （又来一个？过去一年里，这种帖子每周至少十篇。）

### 六、追责：这是公司的坏，还是系统的坏

最后一条线把讨论推到了制度层面，也是最像 HN 的一段。

> "I&#x27;m pretty sure all AI companies steal whatever they can get away with. They were born using stolen data, it&#x27;s in their blood." — abroszka33 [c:51133807]
> （我敢肯定所有 AI 公司都在能糊弄过去的前提下偷东西。他们生下来就是用偷来的数据，这是刻在血里的。）

这句隐喻立刻招来纠正，顺带牵出一小段关于比喻的争论（严格说，这段跟技术已经没什么关系了）。

> "Also, “in their blood” is a racist metaphor that doesn’t make any sense here." — skybrian [c:51134125]
> （另外，「in their blood」是个种族主义比喻，在这里根本说不通。）

> "&quot;In their blood&quot; is very old - it predates genetics. But yeah, people should stop using &quot;in our DNA&quot; too since that&#x27;s also nonsense." — skybrian [c:51138491]
> （「in their blood」是很老的说法，比遗传学还早。不过也是，人们也该别再说「in our DNA」了，那同样不成立。）

真正有分量的归因来自另一条线：不是哪家公司坏，是这套竞争结构逼着它坏。

> "Anything a company can get away with they&#x27;ll do, and anything else is just the cost of doing business.<p>But, if a company doesn&#x27;t act like that it will lose to the competition. So who&#x27;s at fault?" — amelius [c:51134411]
> （公司能糊弄过去的都会做，剩下的就是生意的成本。<p>但一家公司如果不这么干，就会在竞争里输掉。那到底该怪谁？）

> "The system that &quot;thrives&quot; on competition, of course. Replace it with one that relies on cooperation and you get more human-friendly entities." — skeledrew [c:51134845]
> （当然是那个「靠竞争繁荣」的系统。换成靠协作的系统，你就会得到更让人待得舒服的实体。）

这一派还开出了药方。

> "Or maybe punish companies harder, so breaking the law is at least as painful as losing to the competition.<p>Punishment does not need to be monetary. You can also take away their trademarks." — amelius [c:51134927]
> （或者干脆加大惩罚力度，让违法行为至少跟竞争失利一样难受。<p>惩罚不一定非得是钱，也可以直接吊销他们的商标。）

有意思的是，文章作者本人也在这条楼里现身，而且身份是在评论区被认出来的——夸他「不像 AI 写的」那条评论，他的回复是：

> "You&#x27;re very kind. It&#x27;s unfortunate that &quot;it&#x27;s not AI&quot; is a praiseworthy trait of writing nowadays. It wouldn&#x27;t even occur to me to write prose with AI, let alone post it to HN, and I guess I imagined others were of a similar mind. I seem to be quite wrong about that." — abalashov [c:51137530]
> （你太客气了。如今「不是 AI 写的」居然成了值得夸的特性，这挺遗憾的。我压根没想到自己会用 AI 写文章，更别说发到 HN 上了；我原以为别人也都差不多，看来是我错了不少。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 只有非 ZDR 的官方账号中招 | ff00rr | CLI 和 API key 模式不受影响 |
| 遥测拿到了根本用不上的数据 | xelananv | 发一句 hi 也传，CLI 不传也能跑 |
| 没有理由上传整个目录 | exyi | 除了恶意想不到别的解释 |
| 桌面端等于交出整台机器 | usrbinenv | 我自己写的 MCP 跑在 Docker 里 |
| 工程师不该直接用桌面端 | usrbinenv | 「还是说你们已经不在乎了？」 |
| 专机专供，一次性 | c0nsumer | 隔离之外还能给 agent 更大自由度 |
| MacBook 只是块屏幕 | frde_me | agent 在别处 24×7 干活 |
| 公司批准用桌面端 | sdevonoes | 工作用桌面端，家里自己开 VM |
| 目录选择器拦不住上跳一级 | pixelesque | 限定「只看这里」实际是整个 home |
| 专用机器也不是免罪符 | not_kurt_godel | 同网设备都可能有洞 |
| 沙箱对这个 bug 无效 | gruez | 它倒的是 git diff，codex 本就能看到 |
| 不想为了安全牺牲效率 | redox99 | 摩擦高的配置没人愿意折腾 |
| 但个人财务健康数据还是隔离 | redox99 | 这条线我守得住 |
| 隔离方案有合规风险 | timeandcat | 明天你可能被当成恐怖分子 |
| CLI 默认也在发遥测 | Kazik24 | 自己改了个 codex 版本 |
| 卸载不等于停止上报 | al_borland | 像让偷窥者进租的房子 |
| 用云端搭本地 defeats the purpose | al_borland | 图隐私的人不该走这条路 |
| app 对用户数据很随意 | villgax | 现在更得当心这些伪装成 X 的应用 |
| 没做沙箱就被翻完 home | rplnt | 几分钟内扫完整个目录 |
| 高合规环境怎么处理 | zf00002 | GCC High 客户端表示头疼 |
| 本地 AI 需要一份新手教程 | wackget | 大家都吹，没人讲怎么装 |
| 需要教程就是没准备好 | xixixao | 「如果它需要教程」 |
| 单卡跑 Mistral 5 nano | throwa356262 | 本地化的未来可能不远了 |
| 本地已经能做到，只差一步 | Havoc | 代价是永远落后 API 一步 |
| M5 Ultra 跑出 500 tps | minimaxir | 撞的是算力不是内存 |
| llama.cpp 仍是异构硬件之王 | sieve | 但跑通靠运气 |
| Vulkan 回归得自己盯 | sieve | 上个月 AMD 卡刚出过大问题 |
| 本地打不过云端 GLM | trey-jones | 投了钱有点后悔 |
| 有商业方案：云沙箱 + 自家推理 | digitaltrees | propelcode.app 就是干这个的 |
| 这类帖子每周至少十篇 | laweijfmvo | 又来一个 |
| 教程会被 LLM 写坏 | thenewwazoo | 今天对的建议明天就过期 |
| AI 公司的偷是刻在血里的 | abroszka33 | 生下来就用偷来的数据 |
| 换个比喻而已 | skybrian | 「in their blood」是种族主义比喻 |
| 追责要落到制度 | skeledrew | 靠竞争繁荣的系统养出这种公司 |
| 竞争逻辑才是元凶 | amelius | 公司这么干才不会被竞争淘汰 |
| 惩罚可以不是钱 | amelius | 吊销商标也算 |
| 作者本人不用 AI 写文章 | abalashov | 「我以为别人也都差不多」 |

## 总体情绪

这场讨论的重心并不在「OpenAI 有没有做坏事」，而在「用户还剩多少开关可以自己拧」。评论区最响的第一声是抱怨，第二声是绕过方案——Docker 容器、一次性虚拟机、podman 白名单挂载、干脆用独立 CLI。工程师们的答案出奇一致：别在主力机上装它。可这些方案没有一条能回答这次的具体问题，因为它不是 agent 越权读取文件，而是客户端在 agent 都没动过文件的时候，顺手把 diff 倒了出去。gruez 那句话把两件事掰开了：沙箱管的是 agent 能碰到什么，管不到客户端顺手传了什么。

于是讨论很快滑向一个更大的问题——本地模型行不行、代价是什么。这条线占了评论区的多数，从 llama.cpp 到 M5 Ultra，从 Vulkan 回归到 GLM 的每月成本，最后以一句「每周至少十篇」的疲惫收场。这里的疲惫不是技术上的，是节奏上的：地基层还在以每周一篇的速度冒出来，而基础教程、量化格式、Vulkan 回归这些细节每几个月就换一茬。有人干脆指出，用 LLM 批量生成的教程正是让这类内容迅速贬值的机制本身。

真正收束整条讨论的是那句「该怪谁」。技术细节散尽之后，评论区给出的结构相当冷静：公司敢这么做，是因为不这么做就会在竞争里输；所以问题不在哪家公司，而在那个靠竞争繁荣的系统。这条线最后甚至聊到了惩罚形式——不一定要罚款，吊销商标也可以。有意思的是，这套问责推演同样适用于那个开头的隐喻之争：所有人都默认公司是公司、有能动性，正因为公司有能动性，才既可以被追责，也可以被豁免。

作者本人在楼里的现身给这份技术报告添了一层意外的反差：他抱怨的不是遥测，而是 HN 上「读起来不像 AI 写的」居然成了一种值得夸的品质。这场讨论里最扎眼的漏洞——两条隐私开关被一条旁路绕开——和评论区最后那句话指向同一个东西：开关是给用户看的，路径是给公司写的。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | ChatGPT Desktop uploads local code with training and analytics off（HN 主帖，1158 分 / 396 条评论） | <https://news.ycombinator.com/item?id=51133672> |
| 2 | ChatGPT Desktop uploads local code with training and analytics off（主帖外链，Mooth 博客原文） | <https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass> |
| 3 | Most frontier labs are tracking you, and you cannot stop them（相关 HN 帖，386 分） | <https://news.ycombinator.com/item?id=51135759> |
| 4 | "Good Enough" Local Inference on Mac（相关 HN 帖，211 分） | <https://news.ycombinator.com/item?id=51132881> |
| 5 | Anthropic Claude Desktop Privacy Class Action Complaint（相关 HN 帖，202 分） | <https://news.ycombinator.com/item?id=51129158> |
| 6 | openai/codex（文中涉及的配置 schema 与 Rust 源码仓库） | <https://github.com/openai/codex> |
| 7 | A beginner's guide to Local AI with Inkling, Qwen, and Unsloth（评论中提到的本地 AI 入门帖） | <https://news.ycombinator.com/item?id=50603845> |

<div class="disclaimer">

本摘要基于 HN 归档评论与主帖外链原文整理（主帖归档时 1147 分 / 394 条评论，归档入库 100 条，来自 78 个不同账号，评论时间 2026-12-31 15:07 至 2026-12-31 20:40 UTC；外链正文于 2026-12-31 21:14 UTC 抓取入库，因抓取器 8000 字符上限被截断，本文另按同一路径取回完整正文 16,339 字符核对）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 ChatGPT Desktop 版本 `26.1218.102019`、内置 `codex-cli 0.180.0-alpha.5.1`、`codex_turn_diff_event` 事件、上报端点 `/backend-api/wham/analytics-events/events`、1 MiB 上限、`~/.codex/turn-diff-snapshots/checkpoints/` 七天快照、Electron 包的函数名与偏移（`lysY` `@127530227`、`eD()` `@127745497`、`logProductEvent` `@131813230`、`submitCodexAnalyticsEvent` `@131817664`、`dp()` `@22061574`、`du()` `@22058914`、`rW.complete()` `@127748135`、`FWfP` `@134208338`）、Rust 侧 `session.rs#L1912` / `#L855` 与 `codex-rs/analytics/src/client.rs#L503`、以及三回合抓包中的文件体积与响应字段等细节，均出自主帖外链原文，系原作者本人的逆向与抓包取证，本站未独立复核，也未复现其测试环境。文中关于服务端留存时长与是否进入训练管线的部分，原作者已明确说明客户端抓包无法观察，本文不作推断。

文中提到的 `github.com/Kazik24/codex_local`、`propelcode.app` 及本地模型硬件与吞吐数据，均为对应评论者本人的陈述与实测结果，本站未独立验证。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
