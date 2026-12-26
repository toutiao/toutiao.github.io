---
layout: post
title: >-
  End of an Era：iPhone 模拟器、20 分钟移植的 SimCity，和一封软件时代的告别信
date: 2026-12-27
hn_id: 51054158
categories: [articles]
excerpt: >-
  从零实现 iPhone 5 模拟器并让它跑起 iOS 6 到 10.3.4，20 分钟把 SimCity 2000 反编译进一个自研 Swift 引擎，
  两周内用 GPT-6.3 Astra 每天做出两三个 4K60 游戏——813 分、678 条评论的 HN 热帖是一封告别信：
  IDE 完了，中间件完了，没有护城河了，iPadOS 也没未来了。
  评论区分成两派，一派说画面漂亮不等于能玩，一派说品味才是最后的护城河。
tagline: >-
  IDE 是过去式，中间件是过去式，iPadOS 也是。那还剩什么？
---

> 来源：HN 讨论主帖 [End of an Era](https://news.ycombinator.com/item?id=51054158)（813 分 / 678 条评论，2026-12-25 21:29 UTC 上线），指向作者博客原文 [End Of An Era](https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era)（Sam Henrigold，2026-12-24）。本篇为单帖模式：候选池中没有同主题的其它高分帖。
>
> 归档快照：主帖与评论于 2026-12-26 17:26 UTC 入库，入库 177 条评论（主帖记录原始 678 条），评论时间落在 2026-12-25 23:02 至 2026-12-26 16:41 UTC。分数快照为 126 分（00:58 UTC）、399 分（09:31 UTC）、813 分（17:27 UTC）。归档正文抓取成功（`fetch_status: success`），但抓取器按 8000 字符上限截断，本篇「原文概要」的后半段依据作者原文页面补全。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 25 日 21:29 UTC，一个独立 iOS 开发者把博客文章的标题直接当成了 HN 帖标题：End of an Era。作者是 Sam Henrigold，从 90 年代末开始写代码，独立开发过 Broadcasts 4 这类 iOS 应用，博客在 highcaffeinecontent.com。文章第一段他就在悼念——这个假期他没去补游戏，而是在「悼念我们认知中的软件的终结」（mourning the end of software as we know it）。这帖从 126 分涨到 399 分再到 813 分，最后攒下 678 条评论，是那一周涨得最凶的一帖。

触发点不是某个模型发布，而是软件「开始崩坏」。今年 9 月底 Anthropic 和 OpenAI 放出 GPT-6 系列之后，他看到三件事接连发生：游戏反编译潮——Switch 平台的《塞尔达传说：王国之泪》有了 Mac 和 iPad 原生版，GTA V 被移植到 iPad，Switch 2 独占的《时之笛》发售当天就在 Mac 上跑了起来；系统层面的移植——iOS 先是在自研内核上启动，接着跑到了 Android 手机、Switch 和 3DS 上，macOS 跑到了 Android 平板和树莓派；以及加密的崩塌——App Store 加密体系的基石 FairPlay，破解从「需要一台越狱的 iPhone」变成「桌面电脑上几秒钟」。他的结论是：只要给够时间，这一代模型在软件上几乎没有做不到的事。

他用的主力模型是 OpenAI 的 GPT-6.1 Sol，跑在 Codex 里，理由是订阅额度的性价比。第一件成品是 qemu-ios：从零实现 iPhone 5 模拟器，一天之内就用原始固件装上并启动 iOS 6，之后一天一个版本加到 iPhone 5 支持的极限 iOS 10.3.4；接着让它实现 iPhone 5 的高通蜂窝基带（打电话、收短信、GPS 定位），再把摄像头直通到 Mac 上；再往后是同系列 iPad 机型的固件、Windows Phone Lumia 800 的模拟器（附带一套在 macOS 上编译 Silverlight 工程、打包成 XAP、部署进虚拟机的开发流程），以及 iPhone 6/6 Plus 模拟器——最终能启动到 iOS 11。

游戏才是他的本行。他把 Mac 版 SimCity 2000 的磁盘镜像丢给模型，只给了一句「搬到 iPad 上，滚动和缩放要原生顺滑」，20 分钟后它就反编译出一个自研 Swift 引擎上的 SC2K 地图，1:1 移植了音效、音乐、动画和滚动的片尾字幕，还顺手加了带存档缩略图的存档面板。像素图资产用 Python 画，建筑用 Blender 做低多边形，这套资产管线又花了几天。做完他才反应过来：自己在给别人的项目干活。于是回头做 2013 年就想做的那些项目，把 Swift 编译到 Windows、Android 和 Meta Quest，还把《异形：隔离》移植到了 Apple Vision Pro。

12 月发布的 GPT-6.3 Astra 才是重头戏——正好赶在他生日那天。头两周他每天做两三个项目：Swift 写、自研 DirectX 12 渲染器、RTX 3080 Ti 上实时 4K60、单机和多人都有，不用任何第三方资产、第三方引擎、Blender 和 AI 生成图，Xcode 工程开着 warnings-as-errors，很多项目的工作量不到一小时。于是他在文章最后给出一份「绝不弄错」的清单：传统 IDE 结束了，中间件结束了，没有任何护城河，开源不知道怎么活下去，不能被 agent 无头驱动的 app 会被取代，软件行业的底部要塌了，而三千美元以上的 iPad Pro 上的 iPadOS 没有未来——应该今天就发 macOS-on-iPad 固件当开发者过渡套件。他也交代了自己的现状：3 月以来没在 Xcode 里手写新项目代码，agent 项目里一行代码都没读过，明年可能写下最后一行手写代码；本地模型只落后几个月，Qwen 4 在他家一台闲着的 RTX 5080 上把 Mac OS X 10.0 移植到了 Intel 上，用 PearPC 自己造了个 Rosetta。最后一句是：「林中小屋看起来挺诱人的。」

## 讨论焦点

### 一句话出原型：功劳归 prompt 还是归模型

作者那套打法最抢眼的地方，是他不写规格文档，只给目标。这在评论区立刻被总结成了一条口诀。

> "“Prompt engineering” is stupid. You can tell most frontier models (particularly Anthropic and OpenAI, but Google may do the trick too) the most straight-ass and&#x2F;or far-out idea you have… say… for a video game, and it’ll give you an excellent working prototype that you can further finesse in a few more prompts to a spectacular well-polished end result." — mag7269 [c:51055212]
> （「提示词工程」是件蠢事。你可以把最平淡、最异想天开的想法告诉大多数前沿模型（尤其是 Anthropic 和 OpenAI，Google 也许也行）——比如说，做一个电子游戏——它会给你一个能跑的工作原型，再用几个提示词打磨成一场炫目的成品。）

但也有人立刻把话说反了：起作用的是模型，不是提示词。

> "It's the model, not the prompts. The frontier changes every 2 weeks even with the same prompt" — RomanKornev [c:51055925]
> （是模型的功劳，不是提示词。同一条提示词，前线每两周就变一次。）

这两句话合起来才是作者那篇文章的正确读法：SimCity 那 20 分钟不是提示词技巧的胜利，是代际差的胜利。同一批人还给出了更具体的操作建议——kypro 认为三个月前（大致是 Opus 5.5 前后）最佳策略就变了，工程师越急着替模型设计方案，越可能产出 slop。

> "I would say around 3 months ago (roughly with the realise of Opus 5.5) this changed and the best strategy now is to be quite imprecise about what you want. In fact, don&#x27;t solutionise at all. Don&#x27;t even tell the model at a high level what you want as it will build your stupid idea." — kypro [c:51055738]
> （我想大概三个月前（差不多是意识到 Opus 5.5 的那个时候）情况就变了，现在的最好策略是别把你要什么说得太精确。事实上，完全别替它设计方案。连高层目标都别告诉模型，不然它会去实现你那个蠢点子。）

> "The more software engineers trying to engineer the solution the more likely they are to produce slop. I also think this is why we&#x27;re now seeing people with zero software engineering experience build stuff far more impressive than a human coder whose worrying about the architecture and code could ever build." — kypro [c:51055738]
> （越多的软件工程师想去设计那个方案，他们产出 slop 的概率就越高。我也是因为这个才觉得，现在那些零软件工程经验的人做出来的东西，比一个还在操心架构和代码的人类程序员能做出来的更惊艳。）

同一段讨论里还夹着一条纯操作型的建议，指向的不是模型而是 harness——同一个模型在不同壳子里表现不一样。

> "Yes, you can try exactly that (&quot;amazing 3D game&quot;) and you will get something generic but super polished and good looking. If not, I&#x27;m wondering what effort level you have set. Try it with Astra 6.3 Pro if it&#x27;s not working. Also, don&#x27;t use an engine or Codex. Just their web interface. Their internal harness is much better." — Kiro [c:51059132]
> （对，你可以就这么试（「做出一个惊艳的 3D 游戏」），你会得到一个泛用但打磨精良、外表好看的东西。如果不是这样，那我要问你设的投入档位是多少了；不行就换 Astra 6.3 Pro。另外，别用引擎，也别用 Codex，直接用他们的网页版，他们内部那套 harness 强得多。）

> "If you use Claude Code and have a max sub, try using the &#x2F;goal command." — nervai [c:51058447]
> （如果你用 Claude Code 又订阅了 max 档，试试 &#x2F;goal 这个命令。）

### 漂亮不等于能玩：评论区最硬的一堵墙

作者贴的截图和视频太好看了，好看到评论区第一反应不是惊叹，是要求验货。

> "I haven&#x27;t made any killer apps but many things like the ones being showed in the article, which is what we were talking about. Turns out making a fun game is actually hard. You can easily make something that looks amazing and is super polished but is an empty shell." — Kiro [c:51059177]
> （我没做出什么 Killer 应用，但很多东西确实像文章里展示的那些，也就是我们一直在说的那些。事实证明，做一个好玩的游戏其实很难。你很容易做出一个看起来惊艳、打磨得极其精致的东西，但它是个空壳。）

真的去玩了的人，给出的结论更具体。他先贴出一份自称「来自全世界的顶级 demo」合集（astra-games.ycombinator.com），然后逐个试过。

> "So I tried some. The graphics are definitely good, the gameplay sucks in each." — enbugger [c:51059959]
> （所以我试了几个。画面确实好，但每个的玩法都拉胯。）

> "This is literally MTV Sports Snowboarding with better graphics, worse style, and no killer soundtrack." — wiseowise [c:51059423]
> （这说白了就是 MTV 体育滑雪，画面更好、品味更差，也没有能镇住场面的原声。）

反对的也有，理由是这类「几天做出来的东西」比不了真正的工业量级。

> "If your game can be fleshed out in a few prompts, I really doubt it is spectacular and well polished.<br>I get what you mean, it&#x27;s come a long way. But do you really think a few prompts could get you to the breadth, depth and polish of say GTA6? That&#x27;s what humans are capable of as a collective. Incredible nuance, detail, and relevance to the world around it.<br>It took 13 years of human input to get GTA6 as an output, and all the input mattered and shaped the final product. You can&#x27;t fudge that with reasoning traces and a few agent harness google searches." — ehnto [c:51055803]
> （如果你的游戏能被几个提示词撑起来，我真的很怀疑它既炫又扎实。<br>我懂你的意思，它确实走了很远了。但你真觉得几个提示词就能达到 GTA6 那种广度、深度和打磨程度吗？那才是人类作为集体的能力：惊人的细节、层次，以及与周围世界的关联。<br>GTA6 花了 13 年的人类投入才产出，所有投入都参与塑造了成品。你没法靠推理链和几次 agent harness 里的 Google 搜索把它蒙出来。）

> "That game had a 6 billion budget and recruited 7.5k finely evolved human brains that had top tier experience and skills.<br>There is no resource available that gets you that 7.5k brain capability right now. 3 years ago those models couldn&#x27;t make any decent video. Let alone a video game. The future is certainly uncertain." — bossyTeacher [c:51055872]
> （那款游戏有 60 亿美元预算，招募了 7500 个经过打磨的人类大脑，顶级的经验与技能。<br>现在没有任何可用资源能让你得到那 7500 个大脑的能力。三年前那些模型连像样的视频都做不出来，更别提电子游戏了。未来当然还不确定。）

而这堵墙之外，还有个更难回答的问题：AI 造的新东西那么强，旧的有没有变好？答案是没有。

> "So much unbelievable software yet making an online booking or reservation has become as buggy and unreliable as it was in 2001. Despite the fact that they all have everyone&#x27;s personal data by now, their robots insist every human is a bot.<br>Where is all this awesome software, what is it doing right now?" — lifestyleguru [c:51055287]
> （这么多不可思议的软件，结果在线订个票或预约一下，bug 多、还不靠谱，跟 2001 年一个样。明明它们手里已经有每个人的全部数据了，机器人还坚持认定每个人都是机器人。<br>那些牛哄哄的软件都在哪，它们现在在干什么？）

> "You were probably wrong about this. Over the past year I&#x27;ve encountered far more problems using consumer-facing websites and applications than I ever did 3+ years ago." — cprsimpson [c:51056471]
> （你大概搞错了。过去一年我用面向消费者的网站和应用时遇到的问题，比三四年前多得多。）

唯一给出乐观补充的，是关于规模的：可玩性可以变差，但可玩的东西会变多。

> "I don’t think people want a fully dynamic game. A large part of gaming and media is shared cultural experience. People love talking with their friends about how they solved this one quest or what they got stuck on.<br>But the scale and scope of games will explode. Everything that would have been ruled out for being too hard will be included." — Gigachad [c:51055404]
> （我不认为人们想要一个完全动态生成的游戏。游戏和媒体很大一部分是共同的文化体验，人们喜欢和朋友聊自己是怎么解掉某个任务、卡在哪儿的。<br>但游戏的规模和范围会爆炸，以前因为太难而被排除的东西，都会包含进来。）

### 没有护城河：造得出来之后呢

作者那条「没有护城河」的断言，是全文最容易被引用、也最容易被反驳的部分。评论区里支持它的人，给出的理由相当冷。

> "What stops someone else from riffing on your idea and probably improving it?<br>Very little.<br>The era that is ending is the one where people could profit from ideas by locking them up behind code that was costly to develop.<br>And that is beautiful." — panarky [c:51055716]
> （有什么能阻止别人在你的点子上即兴发挥、甚至做得比你更好？<br>几乎没有。<br>正在结束的，是那个「靠把点子锁在昂贵的代码后面来赚钱」的时代。<br>而这很美。）

这个后果已经在游戏行业显形了。

> "As soon as you figure out what the right thing to build is it becomes trivial for AI to copy it.<br>This is already becoming a huge problem with games, where developers are increasingly afraid to show trailers and demos because someone will subsequently beat them to launch." — benoau [c:51055588]
> （一旦你想清楚该做什么东西，AI 复制它就变得轻而易举。<br>这在游戏业已经是个大问题：开发者越来越不敢放预告片和 demo，因为总会有人抢先上线。）

> "Because people don&#x27;t want to draw attention and have their stuff copied." — redox99 [c:51059350]
> （因为人们不想吸引注意力，然后自己的东西被抄走。）

那谁来付钱？独行开发者的账算得最清楚。

> "But if you were trying to make a living out of software development, then this future is not better in all respects. Why would anyone pay you for your software if they can just prompt an AI and have it be done cheaper and more customized? Even if people are willing to pay for the comfort of not having to do that, any good enough ideas can now be easily snatched up by corporations with bigger microphones and infinite marketing budgets. As others say, being the first at something does give you an advantage, but not an insurmountable one." — cartucho1 [c:51061324]
> （好吧，确实有积极的一面。作为独立开发者，我现在能比以前走得更远，用更少的时间、知识和资源。<br>但如果你打算靠软件开发谋生，这个未来就不是每个方面都更好了。既然别人提示几句 AI 就能更便宜、也更定制化地把事做完，为什么还要为你的软件付钱？就算有人愿意为「省得自己动手」那份便利付钱，任何够好的点子现在都能被那些麦克风更大、营销预算无限的巨头顺手拿走。正如其他人说的，抢先做某件事确实有优势，但不是不可逾越的优势。）

作者自己也给了商业侧的证据：Steam 商店里，本周那批最畅销的游戏中，已经有用 AI 大量辅助写成的（他点了 Defilade）。评论区立刻把它和 Valve 的动作连了起来。

> "There were too many games for Valve to review so they cancelled their event." — jvm___ [c:51055901]
> （游戏太多，Valve 根本审不过来，于是干脆取消了他们的活动。）

而作者本人在这件事上的可信度，也被评论区当场打了折。

> "On Mastodon, he claims that his city builder (put together over the course of a few weeks) is just as good as Cities: Skylines. I think he actually believes this." — archagon [c:51055850]
> （在 Mastodon 上，他声称自己的城市建造游戏（花了几周时间拼出来的）和《城市：天际线》一样好。我觉得他是真这么信的。）

最宽容的一种读法，是把它当成租金问题而不是能力问题。

> "It seems to me that it’s only bad when you are seeking rent on software you wrote a while ago." — twarge [c:51055103]
> （在我看来，只有当你想靠多年前写的软件收租时，这才算坏事。）

### 写代码的人怎么办

职业层面的焦虑，是这帖评论量最大的部分，也是最没有共识的部分。

> "The longer you stay in that cushy job, the less time you spend developing an alternative skill set with which to pivot in the event that your current profession is obviated completely." — cprsimpson [c:51055612]
> （你在这份舒服的岗位上待得越久，就越少有时间去练另一套本事——以防你现在的职业被彻底取代。）

这位 cprsimpson 后面给了一条更冷静的路线：程序员不会消失，但会挪到代码旁边去。

> "I think it&#x27;s entirely possible that the &quot;boring&quot; scenario will be the future, wherein today&#x27;s devs either work adjacent to code generation or are still involved in code creation to varying degrees, but they will shift more toward the &quot;human&quot; side of the industry to do more things like product management and interfacing with users&#x2F;customers. In my experience this has been the normal career path for most developers in the past, anyway." — cprsimpson [c:51056069]
> （我觉得「无聊」那个剧本很可能就是未来：今天的开发者要么在代码生成旁边工作，要么以不同程度继续参与写代码，但会更多转向行业里「人」的那一侧，去做产品管理、和用户／客户打交道这类事。就我的经验，这一直是多数开发者过去的常规职业路径。）

而那些把整个人生押上去的人，给出的答案朴素得让人难受：趁早存钱。

> "I&#x27;ve been programming since I was 11, and never had any interest in other jobs. I&#x27;m not sure I can do anything else. I&#x27;m just lucky I decided to save, so I&#x27;m in a much better situation than I could have been." — Izkata [c:51056632]
> （我从 11 岁起就在写代码，对别的工作从来没什么兴趣。我不确定自己还能做别的。我只是运气好，早就决定存钱，所以现在的处境比本来可能要好得多。）

最让人难受的一条来自一个还没入场的人。

> "But with AI I feel like even that&#x27;s been robbed from me. What do I even do in the future? Not write code? I thought maybe game dev might be a bastion against AI with how an average gamer reacts to AI made games but I feel it&#x27;s less and less likely I&#x27;ll be able to avoid AI at all these days. It&#x27;s in my schooling, my searching, my coding, my own mother was confused why I bothered to sign &quot;no&quot; for the AI consent form at the dentist when getting my braces.<br>I feel so soul-crushed at the field of my dreams withering away before I even got a chance to study at university for CS. I would have been happy just for a few years of a pre-AI career." — jeanster [c:51058591]
> （但有了 AI，我感觉连这个也被从我这里抢走了。我将来到底干什么？不写代码吗？我本来以为游戏开发可能是个堡垒，毕竟普通玩家对 AI 做的游戏反应激烈，可我越来越觉得自己躲不开 AI 了。它在我的课程里，在我的搜索里，在我的代码里，我妈妈甚至在我戴牙套看牙医时都不明白我为什么要特意在 AI 同意表上签「否」。<br>我感觉自己梦想的领域正在枯萎，而我连去读计算机本科的机会都还没等到。我本来只要有几年 AI 之前的人生就够满足了。）

回他的那位，给出了一个更接近工程现实的答案：变的是载体，不是那件事本身。

> "I would encourage you to ask: what is it that you love about programming?<br>If it is problem solving, engaging deeply with subject matter, and being in the zone - then the primary difference is that the substrate has changed.<br>You have an incredible opportunity ahead of you to become one of the deepest experts in the most transformative technology of our century." — zachlatta [c:51058619]
> （我建议你先问一句：你爱编程的到底是哪一部分？<br>如果是解谜、深入啃某个领域、心流状态——那主要的变化只是载体变了。<br>你面前有一个难以置信的机会：成为这个世纪最具变革性的技术上最深的那批专家之一。）

另一派则指出，这事的关键可能不是能力，是钱。

> "What if the difference is not capability or experience but only capital to run the largest models the longest time?" — jsemrau [c:51055341]
> （如果差距不在能力也不在经验，而只是「跑最大模型、跑最长时间」的资本呢？）

> "Because of tokens costs" — avereveard [c:51055735]
> （因为 token 成本。）

作者自己的文章其实给了这条线索：他的主力模型是订阅制的 GPT-6.1 Sol，理由就是额度性价比；而本地跑的 Qwen 4 只落后几个月，在家就能把 Mac OS X 10.0 移植到 Intel。差距在收窄，但账单还在。

### 品味是最后的护城河吗

作者认为最后剩下的资产是品味和受众。评论区对这句话的评价，恰好分裂在两个方向上。

> "I couldn’t disagree more. I spend the majority of my job figuring out what the right thing to build is and how it solves a problem. AI doesn’t “cook” that." — weakfish [c:51055317]
> （我不能更同意了。我工作的大半时间都花在 figuring out 该造什么、以及它怎么解决问题上。AI 干不了这个。）

> "What&#x27;s stopping someone else from <i>probably</i> improving it? A lack of taste and&#x2F;or talent." — cprsimpson [c:51055829]
> （是什么阻止了别人「大概率」把它改得更好？是品味和／或天赋的差距。）

但也有人认为，品味恰好是最容易被模型吃掉的那一项。

> "I hope his point about taste continues to be true. I don&#x27;t think it will." — internet2000 [c:51055369]
> （我希望他关于品味的那句话继续成立。我不认为会。）

以及一条针对作者本人的现实质疑。

> "It’s interesting how incapable of rational, level-headed reactions humans are. We’re always over- or under-shooting the mean. Most of what he claims can be easily done cannot actually be done without in-depth knowledge of software development. The number of people who have this knowledge is still relatively small. This may not always be the case, but right now he’s being extremely hyperbolic, bordering on delusional." — IAmGraydon [c:51055361]
> （人类多么不擅长做理性、不情绪化的反应啊，永远不是过头就是不及格。他声称的大部分「已经能轻松做到」的事，没有深厚的软件开发知识根本做不到，而拥有这种知识的人目前还相对很少。这未必永远如此，但眼下他极度夸张，已经近乎妄想了。）

至于「中间件已死」这条，技术圈给出的反驳更接近工程师的本能。

> "i agree at some level but surely there are a variety of reasons (good) abstractions exist and not all of them will just disappear. software is all about abstractions.<br>why use swift or rust at all? why not just write assembly for everything? why not just build your own kernel? just reverse engineer your hardware stack and build everything from scratch." — ChaseRensberger [c:51055479]
> （我在一定程度上同意，但好的抽象之所以存在总有各种理由，不会全都凭空消失。软件说到底就是抽象。<br>那为什么要用 Swift 或 Rust？为什么不干脆什么都用汇编写？为什么不自己造个内核，直接逆向自己的硬件栈、从零构建一切？）

> "It is about abstractions. Middleware isn’t going away it is evolving into an ephemeral state.<br>Everything between the OS and the program gets to be condensed into one layer. Part of it is middleware." — _the_inflator [c:51055686]
> （这其实是关于抽象。中间件不会消失，它在演变成一种短暂状态。<br>OS 和程序之间的所有东西，都会被压缩进一层。其中一部分就是中间件。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 提示词工程没用 | mag7269 | 说出最离谱的点子，前沿模型会给你能跑的原型 |
| 关键在模型不在提示词 | RomanKornev | 前线每两周换一次，同一条提示词结果就不同 |
| 别替模型设计方案 | kypro | 说问题、别给方案，越设计越出 slop |
| 壳子比 Codex 重要 | Kiro | 别用引擎也别用 Codex，用他们网页版 |
| 漂亮不等于能玩 | Kiro | 看着惊艳打磨精致，拿到手是个空壳 |
| 顶级 demo 同样空 | enbugger | 画面确实好，玩法一塌糊涂 |
| 这是 MTV 滑雪 | wiseowise | 画面更好、品味更差、没有能镇场的原声 |
| 几天做不出 GTA6 | ehnto | 13 年人类投入的宽度和深度，蒙不出来 |
| 60 亿和 7500 个大脑 | bossyTeacher | 现在的模型拿不到那种集体产能 |
| 游戏会变多不会变少 | Gigachad | 以前嫌太难的题材，现在都会被做出来 |
| 现有软件没变好 | lifestyleguru | 订个票还是和 2001 年一样烂 |
| 护城河消失是好事 | panarky | 靠代码锁住点子赚钱的时代结束了 |
| 没人敢发 demo | benoau | 一展示就会有人抢先上线 |
| 靠收租才受伤 | twarge | 只有想靠老代码收租时才算坏事 |
| 独立开发者赚不到钱 | cartucho1 | 别人提示几句就能更便宜地做出来 |
| 他高估了自己的城市游戏 | archagon | 他说自己那款和《城市：天际线》一样好 |
| 该早点准备转向 | cprsimpson | 待在舒服的岗位上就越没时间练别的本事 |
| 程序员会挪到代码旁边 | cprsimpson | 转向产品管理和用户侧，长期是常规路径 |
| 写了一辈子的人 | Izkata | 从 11 岁写到现在，幸好早存了钱 |
| 还没入场的人 | jeanster | 梦想的领域在拿到入场券之前就开始枯萎 |
| 变的是载体不是热爱 | zachlatta | 问自己爱编程的哪部分，基底换了 |
| 差距其实是资本 | jsemrau | 差别在于能烧多少钱跑最大的模型 |
| 品味是最后的护城河 | cprsimpson | 挡住别人改进你的，是品味和天赋 |
| 品味也保不住 | internet2000 | 希望他的品味论成立，我不觉得 |
| 他太夸张了 | IAmGraydon | 那些事没深厚开发知识根本做不到 |
| 中间件不会消失 | ChaseRensberger | 软件说到底就是抽象 |

## 总体情绪

813 分、678 条评论，没有一个统一的主旋律，但有一样东西几乎没人否认：软件确实在以作者描述的速度变便宜，而且比他描述的还快。分歧几乎全部发生在他没说对的地方——一半人盯住证据：demo 好看但不好玩，所谓「AI 已经能做逆向工程」多半只在他一个人的手里成立，模型再强也补不上 GTA6 的十三年；另一半人盯住后果：护城河没了，那靠什么赚钱，靠这个吃饭的人怎么办，16 岁的人还来不来得及入场。

作者自己的方案是退到游戏——那些需要品味、故事和受众的项目，并且提前把公开分享也戒了，因为对手正用 AI 抓 App Store 的功能清单逐条照抄。评论区给出的最终答案比他的更朴素，也更冷酷：一半人说画面确实好但没人玩，一半人说别用提示词，把问题直接交给模型。两边都没提第三个选项——先决定要做什么，再让它去做。

如果这封悼词有什么没说错的地方，那就是它把顺序讲反了。软件从来不稀缺，稀缺的一直是「知道自己想要什么」；模型拿走的是执行，不是判断。而判断这件事，到今天为止还写不进任何一条 prompt。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | End of an Era（HN 主帖，813 分 / 678 条评论） | <https://news.ycombinator.com/item?id=51054158> |
| 2 | End Of An Era（作者原文，Sam Henrigold，2026-12-24） | <https://www.highcaffeinecontent.com/blog/20261224-End-Of-An-Era> |
| 3 | qemu-ios（作者从零实现的 iOS 模拟器） | <https://github.com/samhenrigold/qemu-ios> |
| 4 | astra-games.ycombinator.com（enbugger 提到的顶级 demo 集合） | <https://astra-games.ycombinator.com/> |
| 5 | Valve 因 AI demo 泛滥取消 Steam Next Fest（jvm___ 在评论中引用的报道） | <https://arstechnica.com/gaming/2026/11/valve-cancels-its-next-steam-next-fest-amid-a-glut-of-ai-aided-demos> |
| 6 | Defilade（作者所指「用 AI 大量辅助写成」的热门 Steam 游戏） | <https://store.steampowered.com/app/5246700/Defilade/> |

<div class="disclaimer">

本摘要基于 HN 归档评论与作者博客原文整理（主帖 813 分 / 678 条评论，归档入库 177 条评论，入库时间 2026-12-26 17:26 UTC，评论时间 2026-12-25 23:02 至 2026-12-26 16:41 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

归档正文抓取成功，但抓取器按 8000 字符上限截断，本篇「原文概要」的后半段依据作者原文页面补全；文中关于模型版本（GPT-6.1 Sol、GPT-6.3 Astra、Qwen 4）、硬件（RTX 3080 Ti、RTX 5080）、项目（qemu-ios、SimCity 2000 移植、Lumia 800 模拟器、Alien Isolation 移植 Vision Pro）以及七条断言的描述，均出自作者原文，本站未做独立核实。

关于模型能力、demo 质量、行业影响与个人职业前景的判断，均为 HN 评论者与作者的本人观点，本站未做独立核实，不代表本站立场。文中所有引文均为归档评论原文，未作改写；所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
