---
layout: post
title: >-
  Antigravity 的 4 倍配额账单：Google 说「故意的」，社区说「凭什么」
date: 2026-12-27
hn_id: 50686688
categories: [articles]
excerpt: >-
  同一个 agent、同一段 prompt、同一个模型，Antigravity CLI 1.5.17 的自定义 agent 每个 token 要烧掉 4 倍 Gemini 配额，
  1.5.16 没这回事，发布说明里一个字也没提。Google 的开发者在 issue 里回了一句「这是故意的，不是回归」，
  667 分的讨论于是从 bug 报告一路滑成了价格歧视辩论。
tagline: >-
  官方盖章：这不是 bug，这是自定义 agent 附赠的四倍电费。
---

> 来源：HN 讨论主帖 [Google Antigravity ACP using "custom-agent" consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 #1890](https://news.ycombinator.com/item?id=50686688)（提交者 bloopernova，2026-11-29 10:46 UTC 上线），原文是 Google Antigravity CLI 的 GitHub issue [google-antigravity/antigravity-cli#1890](https://github.com/google-antigravity/antigravity-cli/issues/1890)；归档时 667 分 / 312 条评论。
>
> 归档快照：主帖与评论首次抓取于 2026-11-29 17:28 UTC（此后增量合并），入库 128 条评论（主帖记录原始 312 条），评论时间落在 2026-11-29 11:45 至 2026-12-07 17:08 UTC；issue 正文同批抓取，归档 8000 字符（尾部日志被截断，复现步骤与关键数字完整）。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，段落分隔以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 11 月 29 日 10:46 UTC，bloopernova 在 Google Antigravity CLI 的 GitHub 仓库里提交了一个 issue，标题把结论直接写在前面：`[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 #1890`。环境写得很规矩：Linux x86_64（Fedora 45）、bash、用一个 headless 的 `agy acp` stdio 客户端复现、consumer OAuth 套餐、Gemini 模型、单进程无并发。

报告者的说法精确到小数点：同一个自定义 agent、同一个模型、同一段 prompt，1.5.17 跑 `agy acp --agent <custom-agent>` 每个 token 消耗的 Gemini 周配额和 5 小时配额，正好是 1.5.16 的 4.00 倍；而默认 agent（不传 `--agent`）在两个版本里消耗完全相同。1.5.17 的发布说明里没有任何一处提到这个 4 倍乘数。

最小复现被压到几乎无法再简化：在 `.agents/agents/notools-custom.md` 里放一个没有工具的 agent（`tools: []`、`inheritCustomizations: false`、`excludeDefaultComponents: true`）；基线配额用 `agy -p "/usage" --output-format json` 读 `gemini-weekly` 和 `gemini-5h` 的 `remaining_fraction`，要连读两次一致才算数；模型选 Gemini 4 Neon（XHigh），prompt 是「列出前 25 个素数、给出它们的和，再用一句话说明 1 为什么不是素数」，每次跑换新的 UUID nonce 防缓存；关掉自动更新（`AGY_CLI_DISABLE_AUTO_UPDATE=1`），并把 session 的 MCP server 置空。报告者特意说明：每次跑只用了零工具、零次安全审查调用、零个 429、零次会话续接，只做了两次 `streamGenerateContent`（标题生成 + 主回合）。

issue 里写明的预期是：一个没有工具、prompt 极简的自定义 agent，每个 token 拉到的配额应该和默认 agent 一样（Gemini 4 Neon 上大约每个周配额百分点对应 $6.00 的 API 等价物）。实际是 4.00 倍——周配额和 5 小时配额同时变 4 倍。折算用的是原生 Neon token 的 API 价：未缓存输入 $3/M、输出 $15/M，新会话缓存 token 为 0。

然后是全帖最关键的一句：issue 下面有人贴出 Google 开发的回复——This is intentional, not a regression。报告者自己的日志里也留着版本对照（"Language server version: 1.5.16 Creating new cascade trajectory (agentScript=true)"）。同一个仓库里还挂着另外两个同类的「钱烧得太快」报告：#1886 是安全预检一旦撞上 HTTP 429、每次工具调用都被更大的模型重审，5 小时和周配额按约 2.6 倍速度流失；#1884 是 1.5.17 打印模式／并发启动会自动续接上一个活着的会话（server.go:5311），形成指数级 fork-bomb 与失控开销。HN 这边，讨论从 11 月 29 日 17:28 UTC 的 447 分起跳，六个多小时后 580 分，第二天早上 625 分、晚上 658 分，最后停在 667 分；主帖记录 312 条评论，归档入库 128 条。

## 讨论焦点

### 4 倍是 bug 还是定价：Google 自己人说「故意的」

评论区第一个动作不是复现，是找文档。

> "Can anyone find anything other than this comment that states that this is the case?<br>*The case that using custom agents burns 4x quota, I can&#x27;t find reference to any documentation that states this." — nhinck3 [c:50687189]
> （除了这条评论，还有谁能找到别的说法来证明这件事？<br>*所谓「使用自定义 agent 会烧掉 4 倍配额」这件事，我在任何文档里都找不到这样的说法。）

有人直接把那条 Google 开发的回复贴了上来。

> "This is intentional according to google: <a href="https:&#x2F;&#x2F;github.com&#x2F;google-antigravity&#x2F;antigravity-cli&#x2F;issues&#x2F;1890#issuecomment-7228660501" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;google-antigravity&#x2F;antigravity-cli&#x2F;issues...</a>" — skywal_l [c:50687061]
> （按 Google 的说法，这是有意为之：链接）

> "The comment is literally by a Google dev building Antigravity, so why would you not believe it?" — airstrike [c:50687830]
> （那条回复就出自一个正在做 Antigravity 的 Google 开发者，你还有什么理由不信？）

但「官方说是故意的」并不能让所有人闭嘴，尤其在技术社区——有人直接拿上一代的荒唐事做类比。

> "That is absolutely insane, <i>what</i>?! The first time I&#x27;ve been honestly stunned by a harness&#x27; stupidity since ZCode accidentally uploaded everyone&#x27;s repos for safekeeping.<br>Explains a lot, at least! Hopefully they figure out that no one competent is using the default agent definitions quickly. Does this even save them any money on the backend? I am truly baffled and totally flummoxed." — bbor [c:50687367]
> （这简直荒谬，<i>什么</i>？！我第一次被一个 harness 的愚蠢惊到，还是 ZCode 误把所有人的仓库传出去保管那次。<br>这下很多事情就说得通了！希望他们能意识到，没几个人会一直用默认 agent 定义。这到底能不能替他们后端省点钱？我真是彻底懵了。）

愤怒的形状很清楚：不是「贵」，是「悄悄」。发布说明一个字没提，倍率从 1 变成 4 只出现在一个 issue 评论里。

> "This is absolutely bizarre. Who and how could conclude that it&#x27;s good to quietly make the product up to 4 times more expensive for some users?" — arthur-st [c:50687263]
> （这简直匪夷所思。谁、又是怎么得出「悄悄把产品对一部分用户变贵 4 倍是个好主意」这个结论的？）

> "Google is such a joke. Finally gets an agent that gets close to competing with OpenAI&#x2F;Anthropic, but decides to starts halfway down the enshitification ladder." — athrowaway3z [c:50687115]
> （Google 真是个笑话。好不容易做出一个能跟 OpenAI／Anthropic 掰手腕的 agent，转头就决定在 enshitification 的梯子上往下走半截。）

### 为什么怕你换个 harness：护城河焦虑

技术圈给出的第一层解释不是财务，是防守。

> "I really don&#x27;t get why some of these companies are so antsy about harnesses and blocking or crippling their plans outside of the native harness. Are they paranoid about being able to replace the system instructions? Can&#x27;t they keep some of it server-side?<br>I very begrudgingly use claude code but I would rather not if I could." — Starlevel004 [c:50687256]
> （我真搞不懂，为什么这些公司对 harness 这么紧张，非要在原生 harness 之外限制甚至削弱自己的套餐。他们是在担心用户替换掉系统提示词吗？就不能把一部分提示留在服务端吗？<br>我很不情愿地用 claude code，但能不用我更愿意不用。）

> "Your second paragraph answers your question; they have no moat and are paranoid about being replaced." — grey-area [c:50687274]
> （你第二段已经回答了你自己的问题：他们没有护城河，而且怕被替代。）

这句把话题从「定价」拽到了「位置」。同一个人后面又补一刀。

> "It&#x27;s not a moat. It&#x27;s an active anti-moat. I use their harness in spite of the model, and I even put off switching to Claude because of the harness lock-in." — Starlevel004 [c:50687285]
> （那不是护城河，是反护城河。我用它的 harness 而不用它的模型，甚至因为这种 harness 锁定，推迟了换到 Claude 的计划。）

把这条逻辑讲得最完整的是 lvl256。

> "Because harness becomes the interface. You risk your models becoming commoditized. Devs have sticky behavior (I mean people still using Cursor is a prime example). Google&#x2F;ANT&#x2F;OAI spend billions to roll out these models vs well south of $100K for these front ends." — lvl256 [c:50690501]
> （因为 harness 才是界面。你会面临模型被商品化的风险。开发者的行为是有黏性的（比如说现在还有大量人在用 Cursor 就是个例子）。Google／ANT／OAI 为了推这些模型花掉的是几十亿美元，而这些前端加起来还不到 10 万美元。）

反过来看，最省钱的产品路线其实不需要任何定价技巧。

> "I don&#x27;t think it&#x27;s about trust. It&#x27;s simply about &quot;building something that people want&quot;.<br>They could just fork the OSS Codex CLI, swap Astra for Neon, rename the CLI to agy, and allow subscriptions to be used in third party apps. That&#x27;s it. A recipe to win the market in a week of work.<br>The hard part would be - after doing this, don&#x27;t do anything else for a year. Just add new models... Maybe copy the ChatGPT desktop app if you absolutely need to do something." — k9294 [c:50689063]
> （我不觉得这是信任问题。这就是「造一个人们想要的东西」的问题。<br>他们完全可以 fork 开源的 Codex CLI，把 Astra 换成 Neon，把 CLI 改名成 agy，然后允许订阅在第三方应用里使用。就这些。一周的活儿就能拿下市场。<br>难的是——做完这个之后，一年里什么都别再动。只管加新模型……真需要的话，把 ChatGPT 桌面版抄一份也行。）

### 「token 就是 token」这句话在这里失效了

另一派人算的是另一本账：价格歧视。

> "Tokens are tokens. I really hate how various providers have created a super confusing matrix of situations where some requests get billed at a subsidized rate but if you do something else slightly different then suddenly it’s not eligible. It’s even worse when this changes silently every other week :&#x2F;" — saagarjha [c:50687081]
> （token 就是 token。我非常讨厌各家提供商搞出一张超级混乱的矩阵：有些请求按补贴价计费，稍微换一种做法，突然就不适用了。更糟的是，这种规则每隔一两周就悄悄改一次 :／）

> "Tokens are tokens, but they get consumed at different rates. When the monetary amount paid is fixed it makes sense to adjust the amount of tokens for different behaviours." — trvz [c:50687157]
> （token 就是 token，只是消耗速率不同。当付的钱是固定的时候，按不同行为调整 token 数量是合理的。）

这两句一前一后，把整场争论的骨架摆出来了：争议不在「token 是不是 token」，而在「你付的是全价还是补贴价」。评论区里最完整的论证也走这条路。

> "Why is it confusing that when you use the model in the product they&#x27;re trying to get market share for, they&#x27;re willing to subsidize?<br>It&#x27;s not about &quot;slightly different&quot; either, it&#x27;s about &quot;you&#x27;re not using the product&quot;. ACP turns the product into a glorified proxy for another product that usually competes with their own." — BoorishBears [c:50687137]
> （你在产品里用模型时他们想抢市场份额，愿意补贴，这有什么可困惑的？<br>这也不是「稍有不同」，而是「你没在用这个产品」。ACP 把这个产品变成了另一个产品的代理，而那个产品通常正是和他们自己竞争的。）

> "&quot;Tokens are tokens&quot; doesn&#x27;t work with subsidized tokens. They&#x27;re subsidized to ensure users are locked into workflows, preferably ones that work best on the subsidizer&#x27;s platform.<br>If people were paying full price for tokens, this would&#x27;ve been some weird price discrimination scheme, but the cheap tokens people are already profiting from has always been a weird price discrimination scheme from the start." — jeroenhd [c:50687162]
> （「token 就是 token」在有补贴的 token 上根本不成立。补贴 token 是为了把你锁进某些工作流，最好是那些在补贴方平台上跑得最好的工作流。<br>如果大家按全价买 token，那这顶多算某种奇怪的价格歧视；但人们本来就在从便宜的 token 里获利，这套东西从一开始就是价格歧视。）

于是有人干脆把这件事归到教科书条目下。

> "It is in their interests to do so.<br><a href="https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Price_discrimination" rel="nofollow">https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Price_discrimination</a>" — grey-area [c:50687280]
> （这符合他们的利益。<br>（Wikipedia：Price discrimination））

> "Yup. This is classic &quot;price discrimination&quot;. It&#x27;s not uncommon, or even new." — pkulak [c:50689716]
> （没错。这就是典型的「价格歧视」。这不稀奇，甚至不新鲜。）

但「补贴」这个词本身就被质疑了：推理侧的毛利早就不支持补贴论。

> "&quot;subsidized&quot; is a strange word to use to describe market segmentation. They charge whatever they feel that the market conditions allow them to charge." — qwytw [c:50687330]
> （「补贴」这个词用来描述市场细分很奇怪。他们收多少，取决于他们觉得市场条件允许多少。）

> "Anthropic S-1 showed that they have 85% gross profit on inference and there is a cottage industry of small (and not so small) inference providers out there. There is absolutely no subsidies in this business now, they are not losing money on subscriptions either." — rescbr [c:50688157]
> （Anthropic 的 S-1 显示他们推理毛利率有 85%，外面还有一大群大大小小的推理服务商在生意。这行现在根本不存在什么补贴，他们的订阅也不亏钱。）

这派观点的结论听上去像是要给这类做法开路，但紧接着的推论让人后背发凉。

> "It’s almost like every lab needs their prices to go up but marketing&#x2F;users want it to go down and thus all these tricks to add random multipliers, cripple it in the official harness (try to keep token efficient tech out), pay for thinking tokens but hide&#x2F;encrypt the actual thinking, etc<br>Just waiting for them to take a page out do the telecom playbook and just add random charges to your bill that you have no real way to dispute." — doikor [c:50687312]
> （这几乎像是每家实验室都想把自己的价格往上抬，而市场／用户又想让价格往下，于是就使出各种花招：在官方 harness 里加随机乘数（好把省 token 的技术挡在外面）、为思考 token 付费却把思考内容加密藏起来，等等<br>就等着他们学电信运营商那一套：在你的账单上加一堆你根本没机会申诉的随机费用。）

### bait-and-switch，以及谁该举证

然后话题滑向法律。起因是「悄悄涨价」这四个字撞上了监管红线。

> "Unbelievable. I was actually getting excited about the Gemini subscription, since they seemed to be the only major provider other than OpenAI to be more flexible about subscription usage with other harnesses (due to ACP, and some rumors about upcoming policy changes [0]) and I really enjoyed their new models." — xaviervn [c:50687523]
> （难以置信。我当时正为 Gemini 订阅感到兴奋，因为他们看起来是除 OpenAI 之外唯一在「订阅能不能用在别的 harness 上」这件事上比较开明的厂商（因为有 ACP，还有即将放宽政策的传闻[0]），而我真的很喜欢他们新的模型。）

> "I was looking forward to this also, but this 4x usage thing coming few days before this rumored policy change... Seems like bait-and-switch. They might announce more flexibility about using the subscription with other harnesses, but at 4x the cost compared to Antigravity, it&#x27;s useless." — xaviervn [c:50687564]
> （我也一直在等这个。但这个 4 倍用量的事偏偏赶在传闻中的政策放宽之前几天落地……这就是 bait-and-switch。他们可能宣布订阅可以在别的 harness 上用得更灵活，但相对 Antigravity 贵 4 倍的话，就没意义了。）

最朴素的那条线反而最扎人：凭什么自定义 agent 要多收钱。

> "I think people are angry because it is unfair, why should custom agents be charged more just for being custom, rather than the regular rate?<br>Net neutrality seems like prior art here, or imagine your mobile data plan charged different rates based on which app you are using." — verdverm [c:50690961]
> （我觉得大家生气是因为这不公平：自定义 agent 凭什么只因为是自定义的就被多收费，而不是按正常费率？<br>网络中立在这里算先例了，或者想象一下你的流量套餐按你用哪个 App 收不同的费率。）

再往后就是指控与反驳，指控方搬出了欧盟数字内容指令和德国《民法典》§ 327r，对方要他拿法条。

> "They&#x27;re angry about it because it&#x27;s bait-and-switch fraud in many jurisdictions..." — 13415 [c:50688649]
> （大家这么生气，是因为在很多司法辖区这就是 bait-and-switch 欺诈……）

> "Your claim doesn’t withstand scrutiny. It’s cool if you want to withdraw from this conversation, but if you claim something is unlawful, expect to be challenged. Claiming someone is violating the law is a serious accusation, and it’s not one should make without a clear legal and factual understanding." — otterley [c:50691880]
> （你的主张经不起推敲。你要是不想继续这场对话当然可以，但如果你声称某件事违法，就要准备好被质疑。指称别人违法是严重的指控，不该在没有清晰的法律与事实理解的情况下抛出来。）

这条线最后没有结论，只有举证责任之争——谁也没有引用任何一条判决或裁定。

### 绕开的办法：直接调 API

另一派不谈立场，谈方案，而且方案立刻可执行。

> "It&#x27;s cheaper to use Neon via API on Opencode go and run your custom agent in tight loops and clear context quickly.<br>agy doesn&#x27;t even have code mode, so there&#x27;s not a lot of room to use ANY agent efficiently if you rely on mcp servers.<br>I am having a hard time trusting any of the bigger players in this space, all of them are grabbing for cash as hard as they can." — rajangdavis [c:50687264]
> （在 OpenCode Go 上走 API 用 Neon，跑紧循环、频繁清上下文，比这便宜。<br>agy 连 code mode 都没有，所以如果你依赖 mcp server，根本没什么空间高效地跑任何 agent。<br>这个领域里那些大玩家，我实在很难信任谁——他们都在拼命捞钱。）

> "Yep, literally using Neon right now on OpenRouter to great effect, but I won&#x27;t enter into a direct business agreement with Google because their commercialization and platforms are so goofy. Stuff like this. I want to give you money, you give me a capability. Why is this so hard?" — edot [c:50687425]
> （对，我现在就是在 OpenRouter 上用 Neon，效果很好；但我不会跟 Google 建立直接的商业关系，他们那套商业化和平台太离谱了。就这类事。我只想给你钱，你给我一个能力。这有那么难吗？）

而且有人当场报告自己没被 4 倍命中——差别在有没有覆盖默认 agent 定义。

> "Agy still has ACP mode, you just can&#x27;t clear out the default prompts and tools, right? That&#x27;s what the issue here is? I checked the setup I&#x27;m using right now, where Pi bridges to agy and uses neon... and it&#x27;s not affected. I guess I&#x27;ve always been using the agy defaults." — pkulak [c:50689704]
> （agy 还是保留 ACP 模式的，只是你没法清掉默认的提示词和工具，对吧？这个 issue 说的就是这个？我在用的这套环境里，Pi 桥接 agy、用的是 neon……并没有受影响。我想我一直用的都是 agy 的默认配置。）

顺带还有人在评论区追问基础问题：这类套餐里到底有多少 token 可用。

> "Can someone shed a light if Antigravity is any good at the moment? How much tokens of the Gemini models are available per month on Pro and Ultra plans?" — darkwi11ow [c:50687339]
> （有人能讲讲 Antigravity 现在到底好不好用吗？Pro 和 Ultra 套餐每月到底有多少 Gemini 模型的 token 额度？）

### 旧账一：429、服务条款，和「支持了却不让你用」

4 倍配额不是孤例。这条帖子里被翻出来的是 Antigravity 的另一套硬手段：用 429 把请求掐掉。

> "Antigravity also returns HTTP 429 (Too Many Requests) everytime when you&#x27;re using a system prompt that they don&#x27;t like.<br>I have verified this using requests that are identical except for a few trigger words in the system prompt.<br>Here&#x27;s a similar report for oh-my-pi: <a href="https:&#x2F;&#x2F;github.com&#x2F;can1357&#x2F;oh-my-pi&#x2F;issues&#x2F;11767" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;can1357&#x2F;oh-my-pi&#x2F;issues&#x2F;11767</a><br>Its absolutely bonkers that they have support for ACP but don&#x27;t actually let you use it." — haellsigh [c:50687428]
> （Antigravity 在 system prompt 里有它不喜欢的词时，每次都返回 HTTP 429（Too Many Requests）。<br>我用完全相同的请求、只换掉 system prompt 里几个触发词验证过。<br>这里还有一个 oh-my-pi 的类似报告：链接<br>他们明明支持 ACP，却不真的让你用，这简直离谱。）

> "I ran into the same thing. I spent a long time trying to debug it with Codex and had no idea what was causing it. Finally figured it out with Devin&#x27;s Carbon, one of my global skills had &quot;claude code&quot; in it, and that was getting injected into the system prompt and causing the 429s." — 0EveningStudy [c:50689284]
> （我也撞到过同样的事。我花了很久用 Codex 排查，都不知道是什么导致的。最后用 Devin 的 Carbon 才搞明白：我有一个全局 skill 里写着「claude code」，它被注入了 system prompt，于是触发了 429。）

比 429 更硬的是条款：有人直接翻出 Antigravity 的服务条款，指出第三方接入本身就是违约。

> "You must not abuse, harm, interfere with, or disrupt the Service. This includes, but is not limited to, using the Service in connection with products not provided by us. Using third party software, tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth) is a breach of this Agreement. Such actions may be grounds for suspension or termination of your Antigravity and&#x2F;or Gemini CLI accounts.”" — otterley [c:50689867]
> （「你不得滥用、损害、干扰或破坏本服务。这包括但不限于：将本服务用于非我们提供的产品。使用第三方软件、工具或服务来访问本服务（例如用 OpenClaw 搭配 Antigravity OAuth）即违反本协议。此类行为可构成暂停或终止你的 Antigravity 及／或 Gemini CLI 账号的依据。」）

### 旧账二：Google 这家公司的组织病

最后一大段评论把这次涨价归到一条更长的账上。

> "How is it that for almost all of Google&#x27;s existence, they&#x27;ve had cool tech paired with horribly, HORRIBLY managed products?" — nixosbestos [c:50689891]
> （Google 的整个存在史上，几乎都是把很酷的技术和糟糕透顶、糟糕透顶的管理放在一起，这到底是怎么回事？）

> "I mean, it&#x27;s Google. They don&#x27;t even document their own Python APIs for their most popular products consistently; I wouldn&#x27;t be surprised if features far bigger than this one were left out!" — bbor [c:50687371]
> （我的意思是，这是 Google。他们连自家最热门产品的 Python API 文档都写得不一致；比这大得多的功能不写文档，我一点也不意外！）

> "It&#x27;s useful to treat Google not as a developer&#x2F;product company, but as an advertising agency. After this realization their behavior&#x2F;products&#x2F;quality&#x2F;service will immediately make sense." — machomaster [c:50687920]
> （把 Google 当成一家广告公司、而不是开发者／产品公司来看，会很有用。想通这一点之后，它们的行为、产品、质量和服务就全都说得通了。）

> "Nah. Trust is merely a result of a primary action&#x2F;problems. Trust is earned. The core problem is not that they don&#x27;t have trust, but that they behave in ways that people have reasons to distrust them. Fix the behavior and people will start trusting, using, and paying." — machomaster [c:50687946]
> （不。信任只是主动做了什么／出了什么问题之后的结果。信任是赚来的。核心问题不是它们没有信任，而是它们的行为让人有理由不信任它们。把行为改好，人们自然会开始信任、使用和付费。）

> "They have everything except the thing they need the most: trust and mindshare." — wrasee [c:50687241]
> （它们什么都有，唯独缺最要紧的那两样：信任和心智。）

> "100%, I&#x27;m really curious what was decisions behind this.<br>They have literally everything to win the AI race - money, datacenters, custom TPUs for inference, researchers, yet they keep making this weird decisions to cut pennies here and there, invent new UX, etc.<br>Maybe start with one decent tool that does one job and don&#x27;t break it for a while?" — k9294 [c:50687166]
> （完全同意，我特别想知道这是怎么决策的。<br>它们其实样样都有——钱、数据中心、定制推理 TPU、研究员——却总是做出这种莫名其妙的决定：这里抠一点、那里抠一点，还发明新的 UX 等等。<br>要不先做一个把一件事做好的正经工具，然后别急着破坏它？）

于是话题又绕回钱本身：Google 真正在乎的从来不是 Gemini 卖了多少。

> "Anthropic committed to spend $200 billion with Google [0]. DeepMind-linked revenue is likely less." — mv4 [c:50690707]
> （Anthropic 承诺在 Google 上花 2000 亿美元。与 DeepMind 相关的收入很可能要少得多。）

而反方的现身说法最朴素：产品本身其实不错。

> "Hard to give details because every person is different, specially with UX (we like different things). I was a big fan of Claude Code. I tried Antigravity CLI last week and I loved it. I was in the $20 Google One plan (mainly for storage) and I upgraded to the $100 plan. So far I wouldn&#x27;t go back." — 101008 [c:50687439]
> （很难说细节，因为每个人不一样，尤其是 UX（我们喜欢的东西不一样）。我以前是 Claude Code 的铁杆粉丝。上周试了 Antigravity CLI，太喜欢了。我本来在 $20 的 Google One 套餐（主要为了存储），升到了 $100 的套餐。到目前为止我不打算退回去。）

也有完全不买账的。

> "I could never get myself to use antigravity even though I get it for free with my mobile data plan. Not just antigravity, everything Gemini is completely broken. I go back to free ChatGPT quota or Claude for everything. It&#x27;s so slow. Try asking Gemini to do anything on Google drive or sheets. It&#x27;s faster to do it by hand. I can&#x27;t believe people pay for it." — cornfieldlabs [c:50687426]
> （就算移动流量套餐里免费送，我也没法说服自己用 antigravity。不只是 antigravity，整个 Gemini 都完全坏掉。我还是回去用免费的 ChatGPT 额度或者 Claude 干所有事。太慢了。让 Gemini 在 Google Drive 或 Sheets 上干点什么吧——手工做都更快。我真不明白为什么有人为它付钱。）

这句「为什么有人为它付钱」和前面那句「$20 升 $100 还不打算退回去」并排放着，就是这场讨论真正的形状。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 这是故意的，不是回归 | skywal_l | 贴出那条开发者回复：这是有意为之 |
| 官方说法就该信 | airstrike | 那条回复出自正在做 Antigravity 的 Google 开发 |
| 文档里找不到依据 | nhinck3 | 除了那条评论，没有任何文档说自定义 agent 烧 4 倍 |
| harness 蠢到第一次 | bbor | 上一次被 harness 蠢到，还是 ZCode 误传所有人的仓库 |
| 贵得莫名其妙 | arthur-st | 谁会认为悄悄涨价 4 倍是个好主意 |
| enshitification 半程 | athrowaway3z | 终于做出能打的 agent，转身就往下滑 |
| 怕被换掉的焦虑 | Starlevel004 | 为什么非要削弱原生 harness 之外的套餐 |
| 反护城河 | Starlevel004 | 用它的 harness 而不用它的模型，反而不想换 |
| harness 才是界面 | lvl256 | 模型被商品化才危险，前端成本不到 10 万美元 |
| 一周就能拿下市场 | k9294 | fork Codex CLI、换模型、放开第三方订阅 |
| token 不是 token | saagarjha | 补贴矩阵每隔一两周就悄悄改一次 |
| 速率不同而已 | trvz | 付的钱固定，按行为调 token 数量是合理的 |
| 补贴是锁用户的 | BoorishBears | ACP 把产品变成自家产品的代理 |
| 价格歧视从一开始就在 | jeroenhd | 便宜的 token 本来就是价格歧视 |
| 教科书条目 | pkulak | 经典价格歧视，不稀奇 |
| 「补贴」这词站不住 | qwytw | 收多少取决于市场允许多少 |
| 推理没有补贴 | rescbr | Anthropic 推理毛利 85%，订阅不亏钱 |
| 电信剧本 | doikor | 在账单上加你没法申诉的随机附加费 |
| 政策放宽前脚、后脚 4 倍 | xaviervn | 这就是 bait-and-switch |
| 凭什么自定义要多收 | verdverm | 相当于流量套餐按 App 差别定价 |
| 指控违法 | 13415 | 在多个司法辖区属于 bait-and-switch 欺诈 |
| 举证责任在指控方 | otterley | 说违法就得拿出依据 |
| 直接调 API 更便宜 | rajangdavis | 走 API 跑紧循环、清上下文 |
| 我不签商业关系 | edot | 用 OpenRouter 的 Neon，不想和 Google 打交道 |
| 我这边没被 4 倍 | pkulak | 用默认 agent 走默认配置就没事 |
| 429 触发器在 system prompt | haellsigh | 换个触发词就 429，支持了却不让你用 |
| 条款禁止第三方接入 | otterley | 用第三方工具访问即违约，可停号 |
| 拿 Google 当广告公司看 | machomaster | 这么一看，它的行为就都能解释了 |
| 信任是赚来的 | machomaster | 问题不是没人信，是它的行为让人有理由不信 |
| 全都有，除了信任 | wrasee | 唯独缺信任和心智 |
| 好工具做不好的体验 | epolanski | 好几次握对了产品，却总把体验和条款做疼 |
| 管理好 API 不升职 | intrasight | 没人能靠把成功的 API 维护好而升职 |
| Gemini 整体都坏 | cornfieldlabs | 手工做都比它快 |
| 真正养 Google 的是 Anthropic | mv4 | Anthropic 承诺在 Google 上花 2000 亿美元 |

## 总体情绪

这场讨论的分歧不在 4 倍，也不在贵。几乎所有人都接受「订阅是产品的一部分」这件事，真正的断层出现在两个问题上：这到底是不是 bug，以及你能不能拿别人的工具去用你的订阅。第一个问题上，Google 的开发用一句话关掉了门（「这是故意的」），于是一片人开始查文档、查条款、查法条；第二个问题上，条款直接把门焊死了——第三方接入即违约。

而更扎人的是第三层：连信任都被当成了成本项。lvl256 说 harness 才是界面、模型才是商品；machomaster 说 Google 的行为按广告公司逻辑就都能解释；wrasee 说它什么都有，除了信任和心智。这三句话指向同一个判断：Google 并不缺算力、缺钱、缺人才，它缺的是「让人愿意把订阅交出去」的那种理所当然。于是配额倍率成了定价工具，条款成了围栏，429 成了开关。

312 条评论里没有一个人主张让 token 变便宜；大家要的其实只有一件事——账单得能解释。可 Google 用一句「这是故意的」把解释权也一并收走了。4 倍配额真正贵的地方，不在账单上。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | agy acp --agent \<custom-agent\> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 #1890（GitHub issue，HN 主帖原文） | <https://github.com/google-antigravity/antigravity-cli/issues/1890> |
| 2 | HN 讨论主帖（667 分 / 312 条评论） | <https://news.ycombinator.com/item?id=50686688> |
| 3 | Google 开发者回复（issue #1890 评论 7228660501）：This is intentional, not a regression | <https://github.com/google-antigravity/antigravity-cli/issues/1890#issuecomment-7228660501> |
| 4 | Antigravity 服务条款（otterley 引用） | <https://antigravity.google/terms/> |
| 5 | Price discrimination（Wikipedia，grey-area 引用） | <https://en.wikipedia.org/wiki/Price_discrimination> |
| 6 | Anthropic commits spending $200 billion with Google's cloud chips（Reuters，mv4 引用） | <https://www.reuters.com/business/anthropic-commits-spending-200-billion-googles-cloud-chips-information-reports-2026-05-05/> |
| 7 | Gemini 订阅政策传闻（xaviervn 引用的官方账号帖） | <https://x.com/OfficialLoganK/status/2123657759896007035> |
| 8 | oh-my-pi #11767（haellsigh 引用的同类 429 报告） | <https://github.com/can1357/oh-my-pi/issues/11767> |

<div class="disclaimer">

本摘要基于 HN 归档评论与原文 issue 整理（主帖 667 分 / 312 条评论，归档入库 128 条评论，入库时间 2026-11-29 17:28 UTC，评论时间 2026-11-29 11:45 至 2026-12-07 17:08 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

4 倍配额的具体数字、版本号、复现步骤与相关 issue 编号引自 issue 原文；issue 正文归档长度 8000 字符，尾部日志被截断。

评论区另有与本主题无关的政治话题讨论，本摘要未收录。

关于定价动机、护城河、违法指控等判断，均为 HN 评论者本人观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
