---
layout: post
title: >-
  AI 写的完整 CT 报告，81%–93% 带重大临床错误 — HN 讨论摘要
date: 2026-12-17
hn_id: 50917761
categories: [articles]
excerpt: >-
  同一个模型，窄清单 AUC 0.86，写完整 CT 报告却有 81.4% 概率出重大临床错误。
  评论区一半在喊标题党，另一半在讲自己一个 6 小时急诊班读完 87 张 CT 的夜班。
tagline: >-
  清单上接近专家，报告上八成带雷。
---

> 来源：HN 讨论主帖 [10 years after "stop training radiologists", AI fails 81-93% of full CT reports](https://news.ycombinator.com/item?id=50917761)（541 分 / 325 条评论，2026-12-16 11:02 UTC 上线，由 /news 与 /best 前两页列表采样命中），原文是 RadAIBench 站点的 [Why Impressive Radiology AI Scores Fall Apart on Real CT Reports](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/)。本篇为单帖模式。
>
> 归档快照：主帖 2026-12-16 16:48 UTC 入库 100 条评论（主帖原始评论数 325 条）。归档分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

文章出自一个自建的独立盲测基准 RadAIBench。作者在帖子里先把话说得很明白：他不是反 AI，他自己每天用前沿模型问临床问题、描述影像所见求鉴别诊断，「每次都很惊艳」；真正命中又打偏的是「让模型自己读图」这一件事。于是他建了这个基准，把 8 个前沿模型与医学专用模型放在 356 张盲化影像上跑，覆盖 X 线、CT、MRI，外加真实放射科医生口述录音。

设计最狠的一段在 CT 报告上。测试集是 70 组配对 CT——30 组非增强胸部 CT（来自 CT-RATE）和 40 组急诊腹部 CT（来自 Merlin 数据集）。每个前沿模型拿到 48 张轴位切片，打包成 12 张 contact sheet，推理档位开到 High，全程看不到原始报告；NVIDIA 的原生 3D 专科模型 NV-Reason-CT 则直接吃完整 3D 体数据。然后由一个自动化临床评审模型（Claude Opus 5.5）把生成的报告和原始放射科报告逐条对照，检查三类错误：漏掉的临床可处理所见、编造的异常、位置写错。

结果就是标题里那个数字。同一批 70 张扫描，窄清单 AUC 和「报告零重大错误率」完全是两个尺度：

| 模型 | 清单 AUC（腹 / 胸） | 零重大错误报告 | 重大错误率 | 清单外漏诊 | 假阳性 | 一致性评分 |
|---|---|---|---|---|---|---|
| GPT-6.3 Astra (High) | 0.900 / 0.819 | 13/70（18.6%） | **81.4%** | 1.4 | 0.9 | 2.8 / 5 |
| Claude Fable 5.2 (High) | 0.889 / 0.770 | 8/70（11.4%） | **88.6%** | 1.6 | 2.1 | 2.5 / 5 |
| GPT-6.2 Astra (High) | 0.830 / 0.824 | 7/70（10.0%） | **90.0%** | 1.4 | 0.9 | 2.7 / 5 |
| Gemini 4 Neon (High) | 0.792 / 0.796 | 5/70（7.1%） | **92.9%** | 1.8 | 1.6 | 2.3 / 5 |
| NV-Reason-CT (5B 3D) | — / — | 3/70（4.3%） | **95.7%** | 1.9 | 1.1 | 2.1 / 5 |

最强的 GPT-6.3 Astra 也只有 13/70 份报告没有重大临床可处理错误，五个模型平均每份报告漏掉 1.4–1.9 个清单之外的临床可处理所见，同时编造 0.9–2.1 个不存在的异常。把推理档位从 Low 拉到 High 几乎无效：GPT-6.3 Astra 从 11 份干净涨到 13 份，其余三个前沿模型一份都没多。作者还引了 2026 年 11 月《American Journal of Roentgenology》上的一篇独立审计（PMID 43084268），Stanford 自家的原生 3D 腹部 CT 基础模型 Merlin 也有 **62%（31/50）** 的报告含重大临床可处理错误，包括漏掉转移灶和肠穿孔。

窄清单也并不整齐。六个影像任务上 GPT-6.3 Astra 平均 0.867，Google 开源权重 MedGemma 2 26B MoE 落在 0.660；而「胸部 CT 肺气肿」这一项，八个模型全部挤在 0.515–0.665 之间（AUC 0.50 是随机线）——作者说这是他个人预期第一年住院医就能一眼看出来的东西。另一组数据是口述转写：7 个语音转文字引擎在 120 段干净合成录音上看着几乎完美，换成 42 段真实去标识化的 MSK 放射科医生口述（带自然停顿和自我更正），每百临床 token 的临床错误数集体跳涨——原文称各引擎普遍涨 10–20 倍，但表里最小的 Google MedASR（105M）只涨了 2.8 倍，从 6.58 到 18.58；Gemini 4 Neon (Audio) 从 0.61 涨到 13.54（22.2 倍），Deepgram Nova-3 Medical 从 6.82 涨到 22.52。

## 讨论焦点

### 一、标题党之争：这个基准根本不是「放射科 AI」的成绩单

第一条高赞回复就在拆题。

> "Correct me if I’m wrong, but typically when we speak about “AI” and “radiology” we mean a specialized non-LLM models which are explicitly trained for this purpose, and IIRC showed good results in the past. I haven’t heard of “let’s ask chatGPT to find a tumor” and not quite sure what this benchmark tells us in this regard." — vld_chk [c:50917929]
> （译文：我说错了请纠正，但通常我们说「AI」和「放射科」，指的是专门为此训练的非 LLM 模型，我记得过去这类模型效果不错。我从没听说过「让 ChatGPT 找肿瘤」这种做法，也不确定这个基准在这件事上能说明什么。）

有人接着把话说得更狠，顺便给出为什么这个标题跑偏了。

> "I agree that this benchmark doesn&#x27;t say anything about the state of the art in radiology ML models, and it doesn&#x27;t say anything about how we should train radiologists. That title is clickbait.<br>But it&#x27;s still interesting and useful to show measurable tasks where multimodal LLMs still fail. The labs want to build AGI, and that generality includes radiology." — luplex [c:50917989]
> （译文：我同意这个基准对放射科 ML 模型的现状什么都没说明，对我们该怎么培养放射科医生也什么都没说明。那个标题是标题党。<br>但它仍然有意思、也有用：它展示了一类可度量的任务，多模态 LLM 在上面仍然会失手。实验室想的是 AGI，而那种通用性里也包括放射科。）

被点到的还有测试设计本身——为什么不测专用的放射科模型？

> "I notice you have yet to address as to why you’re using language models instead of radiological models. <br>It would be cool if you included some of the actual diagnostic models, IBM Cloud has access to some of their WatsonX models specifically tuned to different tests. Good place to start, without specifically getting access to the different corporate gatekept Ai ML models. <br>The reason he said not to train radiologists, was based upon a workflow where a series of specialized models could all screen the imaging in a stack, give some Jev-like decision making, then feed this grounded information to an LLM for final write up. You can see how models designed to give a simple true-false or percentage-probability for a single diagnosis (hundreds or thousands of different tuned ML models, each done quickly in sequence). with a tuned multimodal llm finishing the report, could do much much better than the way you tested." — topato [c:50918241]
> （译文：我注意到你还没解释，为什么用的是语言模型而不是放射科模型。<br>如果你能把一些真正的诊断模型也放进来就太好了，IBM Cloud 上就有一些针对不同检查专门调过的 WatsonX 模型，不用专门去拿那些被各家公司把守的 AI ML 模型授权，这是个不错的起点。<br>他当初说别再培养放射科医生，设想的是这样一条流水线：一堆专用模型依次筛查影像，做出某种判断，再把这些有依据的信息喂给一个 LLM 写最终报告。你能看出来，由成百上千个专门调过的 ML 模型（每个都很快跑完、只给一个简单的对错或概率）串起来、再由一个调校过的多模态 LLM 收尾写报告，效果会比你的测法好得多。）

也有读者替这些模型说了句公道话：训练数据里根本没有多少医学影像。

> "I would say it&#x27;s impressive how good they perform, given they probably have very little relevant data in their training set." — throwawayffffas [c:50918019]
> （译文：我觉得它们表现成这样已经相当不错了，毕竟训练集里大概几乎没有多少相关数据。）

以及关于「未退火」的说法。

> "It&#x27;s a little unfair to stock, unannealed LLMs for this. Performance would improve by a lot if they were trained for this specifically, and I doubt Astra and such were." — xelananv [c:50917908]
> （译文：拿原版、未退火的 LLM 来做这件事有点不公平。如果专门为这个领域训练过，表现会好很多，我怀疑 Astra 这些模型并没有。）

### 二、在职放射科医生兼 AI 研究者：连住院医都不如的模型本来就不存在

评论区里最硬的一条来自自称「执业放射科医生 + AI 研究者」的人，他直接纠正了「AI 模型比医生强」这个前提。

> "I am both a practicing radiologist and AI researcher.<br>You are recalling incorrectly. There is no radiology AI model that performs comparably to even radiology trainees other than for a specific limited subset of potential findings on a limited set of studies.<br>Yes a model can detect fracture on X-rays probably as good or better than the average radiologist. Most people find this hard to believe but this is not what you train a radiologist for anyway.<br>Non-radiologist + the ability to press and see if it hurts outperforms the best radiologist or AI. The fact that we even read these is largely liability &#x2F; second-reader safety.<br>Take it a step up and consider strokes, another technically easy limited constrained environment with FDA approved systems we’ve been using for at least 10 years now - my group deleted the automated output as it performs worse than a generalist radiologist." — haldujai [c:50918005]
> （译文：我既是执业放射科医生，也是 AI 研究者。<br>你记错了。除了在某个受限的潜在所见子集、某类受限检查上，没有任何放射科 AI 模型能比得上哪怕是住院医。<br>没错，模型在 X 线片上发现骨折可能和平均水平放射科医生一样好甚至更好。大多数人难以置信，但这本来就不是培养放射科医生的目的。<br>「非放射科医生 + 能按压、知道哪里疼」这套组合，胜过最好的放射科医生或 AI。我们之所以还要读这些片子，很大程度上是出于责任划分 / 二次阅片的安全冗余。<br>再往上一层看卒中：这是另一个技术上简单、场景受限的环境，我们用 FDA 批准的这类系统至少已经十年——我所在的组把自动输出直接删掉了，因为它比一个普通放射科医生还差。）

这句话把整场争论的前提掀了：不是「AI 会不会取代放射科医生」，而是「AI 什么时候能超过三甲医院里那个正在读片子的住院医」。

### 三、放射科真正在干什么：查体、责任，和一个供给不足的劳动力市场

同一批读者反复强调同一个朴素的事实——放射科不是在做是非题。

> "Did you look at a radiologist job and what it involves day to day? Because a lot of people don&#x27;t get it. It isn&#x27;t looking at limb fractures." — PunchTornado [c:50918204]
> （译文：你看过放射科医生的工作、看看他们日常到底在干什么吗？因为很多人没搞明白。这事不是「看肢体骨折」。）

> "Did you actually read the comment? Those x-rays are done for liability issues, they&#x27;re a minor element of radiology, and the more sophisticated tasks radiologist do cannot today be done by AI." — dbspin [c:50918163]
> （译文：你刚才那条评论到底读了没有？那些 X 线片是出于责任划分才拍的，只是放射科里很小的一块，而放射科医生做的那些更复杂的活儿，目前 AI 还做不了。）

连「让模型按压患者找痛点」这种极客方案都在评论区被提了出来，并且被当场否决。

> "So what we&#x27;d need is a device that&#x27;s able to apply gentle pressure to specific body parts and with a button for the patient who&#x27;s instructed to push it when it hurts, with the device being controlled by the AI model that has access to the X-ray images?" — Slartie [c:50918087]
> （译文：那我们需要的是一个设备，能对特定身体部位施加轻微压力，再给患者一个按钮，疼的时候按一下，设备由能看 X 片的 AI 模型控制？）

而需求端的问题被描述得比技术问题更扎人。

> "The misconception is that AI was ever destined to replace radiologists. It’s like with SysAdmin or engineering, you may not hire as much but you’re not firing all your humans.<br>This is great because there is an explosion of demand on radiology with advancing medical care and simply not enough humans to train. 10 years ago my attendings at Stanford were reading 10-20 MRI cases a day. Today it’s probably 40-50. No one wants to do this.<br>People and media look at radiologist income as a target not realizing compensation per case has dramatically reduced while volume has skyrocketed and very few radiologists wants to be working this hard. They see it as an opportunity to save costs in healthcare. It costs an order of magnitude more to get a bad report out of a frontier model in an appropriate harness than I get paid.<br>On a recent 6 hour ER shift I had to read 87 CT scans. I got paid very well for that shift. I don’t want to read this much. I don’t want this money. I have no choice. We don’t have enough humans who want to work weekends so someone has to do it." — haldujai [c:50918148]
> （译文：真正的误解是，以为 AI 注定了要取代放射科医生。这就像运维或工程岗，你可能少招人，但不会把所有人都开了。<br>这反而是好事，因为随着医疗进步，放射科的需求在爆炸增长，而根本训练不出足够的人。十年前我在斯坦福的上级导师一天读 10–20 例 MRI，现在大概是 40–50 例。没人愿意干这个。<br>公众和媒体把放射科医生的收入当成一个靶子，没意识到单例报酬已经大幅下降、而例数暴涨，几乎没几个放射科医生愿意这么累。他们把这当成医疗降本的机会。但在一个合适的框架里，让一个前沿模型吐出一份糟糕报告，成本比我一整个班的薪水高一个数量级。<br>最近一个 6 小时的急诊班，我读了 87 张 CT。那一班我拿的钱非常好。我不想读这么多，我不想赚这个钱。我没得选。周末没人愿意干，总得有人干。）

欧洲的视角给出了同一条结论的另一面：问题不是技术，是排不上队。

> "Mostly because here in Germany you have to wait forever (as in several months) for an appointment with a radiologist, except if you&#x27;ve got private insurance (which only applies to &lt;10% of population). There simply isn&#x27;t a sufficient number of them. The ones that practice are fully booked and earning absurd amounts of money (it&#x27;s proven by actual statistical data that radiologists are by a large margin the best-grossing practitioners of medicine in Germany). Doesn&#x27;t seem to help alleviate the mismatch between supply and demand, however, as this situation has been going on for decades now.<br>Is it surprising that I personally find the thought of improving the performance of radiologists up to the point of replacing them (at least for a limited number of standard cases) intriguing?" — Slartie [c:50918270]
> （译文：主要是因为在德国，你要等很久（以数月计）才能约到放射科医生，除非你有私人保险（只覆盖不到 10% 的人口）。数量根本不够。还在执业的人全被约满了，赚着离谱的钱（德国官方统计数据证明，放射科医生是所有医学科室里收入最高的，而且高出很大一截）。但这似乎也没缓解供需错配，因为这种情况已经持续几十年了。<br>所以我自己觉得「把放射科医生的水平提升到能替掉他们的程度（至少在有限几种标准病例上）」这个想法很有意思，这很令人意外吗？）

有人当场把定性改掉了：这不是技术问题，是资源问题。

> "What your describing is not a technology problem. It’s a resource issue. That is singularly solved by simply training and hiring more Radiologists so the solution already exists. Your problem is the healthcare system, which a technology will not fix" — Aboutplants [c:50918394]
> （译文：你描述的那个不是技术问题，是资源问题。解法现成：多培养、多招放射科医生。你的问题是医疗体系，而技术解决不了它。）

### 四、麻醉科分岔：这不是能力问题，是常识与信任问题

评论区有一条被顶到半屏的追问，把讨论从放射科拽到麻醉科，并且直接戳中了整场争论的方法论盲区。

> "I believe you and don&#x27;t want to counter argue. But I&#x27;d like to understand where the difficulty is.<br>AI can do amazing things in some areas. Why can&#x27;t it do most of the anesthesiologist job?<br>EDIT: I&#x27;m being downvoted for a honest question?!" — glimshe [c:50918218]
> （译文：我信你说的，也不想反驳。但我想弄明白难度到底在哪。<br>AI 在某些领域能做出惊人的事。为什么它做不了麻醉科医生工作的大部分？<br>补充：我因为问了个诚实的问题被踩了？）

有人立刻把这句话归类为「技术圈特有的短视」。

> "<i>But I&#x27;d like to understand where the difficulty is.</i><br>In my decade or so on HN, this same comment comes up over and over, and illustrates how myopic people in the tech world are.<br>&quot;I don&#x27;t understand. Please summarize everything you learned in your professional training and last ten years of experience. And do it in the space available in a comment box.&quot;" — reaperducer [c:50918610]
> （译文：<i>「但我想弄明白难度到底在哪。」</i><br>我在 HN 待了快十年，同一个评论反复出现，它完美展示了技术圈的人有多短视。<br>「我理解不了。请把你专业训练和过去十年经验里学到的一切总结一下，而且要压进一个评论框能放下的篇幅。」）

麻醉科医生本人给的是更难的那一半答案：能力可以补，但应急能力不能。

> "Because even though we strive to standardize as much as possible, the job still is and will remain for the foreseeable future, a huge mess of varying environments and troubleshooting. Collecting data to make a well-performing robot anesthesiologist is a daunting task. The same applies to many medical specialties, which is why the best you&#x27;ll get for now are AI-assisted tools with limited functionality that can&#x27;t talk to each other." — rscho [c:50918304]
> （译文：因为即便我们尽量标准化，这份工作在未来可预见的将来仍然是、也仍将是一大堆千差万别的环境和各种排障。收集数据去造一个能干活的机器麻醉医生是一项艰巨的任务。很多医学专科都同理，所以你眼下能拿到的最好结果，只是功能受限、彼此还无法通话的 AI 辅助工具。）

> "Dealing with people. Doing the practical part of the job.<br>&quot;Hey are you sure you didn&#x27;t take anything this week?&quot;<br>Dealing with the surgeon. Dealing with variances and special cases.<br>Malignant Hyperthermia (yes, that&#x27;s literally how it&#x27;s called)" — raverbashing [c:50918315]
> （译文：跟人打交道。干这份工作里那些实打实的部分。<br>「嘿，你确定你这周什么都没吃吗？」<br>跟外科医生周旋。处理各种偏差和特例。<br>恶性高热（没错，字面上就叫这个名字）。）

这个链条上的最后一环是「听上去不致命，其实会致命」。

> "&quot;You were absolutely right to push me on this. That particular combination of anesthetic was lethal. The result is not just a small side-effect ― it&#x27;s death. Do you want to learn more about this?&quot;" — coldtea [c:50918611]
> （译文：「你刚才追问我这一点问得完全正确。那一组麻醉药配伍是会致命的。结果不只是个小小的副作用——是死亡。你想多了解一些吗？」）

而最具体的画面来自一位住院医：真正的难点不在数据，在手术间地板上。

> "Memories of lying on the OR floor on my back with a flashlight, looking up at the patient&#x27;s visible face on a donut, eyes taped shut, ET tube emerging from the taped mouth amidst a tangle of tubes and wires and drapes, hoping that the tube depth is precisely what it was after we turned the patient over...." — bookofjoe [c:50919360]
> （译文：记得躺在手术间地板上、仰面举着手电，从无影灯的圆环里往上看病人的脸——眼睛被胶带闭着，气管插管从贴满胶带的嘴里伸出来，四周缠着管子、导线和铺巾——只希望管子的深度和翻完身之前完全一样……）

### 五、度量方式之争：「每千次错一次」本身就是坏指标

评论区里最尖锐的一批回复针对的不是模型，是指标的选法。

> "Even if an LLM in a car makes a mistake only once every 1000 decisions, would you step into that car?" — amelius [c:50918038]
> （译文：就算车里那个 LLM 一千次决策才错一次，你会上那辆车吗？）

立刻有人把同一把尺子转过来量人。

> "How many mistakes per 1000 decisions a human makes?" — egorfine [c:50918107]
> （译文：人类每 1000 次决策会犯多少错？）

而更根本的一条是：这份基准连对照组都没放。

> "Yes. Also, even though for sure they are nowhere close, the radiologists&#x27; error rates should be included for comparison" — elar_verole [c:50917953]
> （译文：是的。另外，虽然现在肯定还差得远，但应该把放射科医生的错误率也放进来做对比。）

> "IMO; mistakes per X is the wrong metric.<br>I think &quot;likelihood of an accident per trip&quot; is a better measure + &quot;percentage of trips able to be completed&quot;. IE: in snow, rain, fog, etc. Teslas are useless." — segfaultex [c:50918198]
> （译文：在我看来，「每 X 次错多少次」是个错误的指标。<br>我觉得「每次行程出事故的概率」加上「行程能顺利完成的百分比」才是更好的度量。比如在雪里、雨里、雾里，特斯拉就是没用。）

### 六、普通人早就在把报告喂给 ChatGPT

关于「谁在用、为什么用」，评论区给出了一组不太体面的现实。

> "Do you know how many Americans send copies of all of their medical scan reports, etc directly into chatgpt the second they get them for a &quot;second opinion&quot;? Then fight with their doctors who have decades of experience about what the chat bot says. Or how many news articles are out there saying how useless radiologists are and how they have been pumping that narrative for years?<br>It&#x27;s totally fair to inform the public that llms aren&#x27;t super Jesus at everything. That they still should trust their medical staff." — thatsabadlook [c:50918116]
> （译文：你知道有多少美国人拿到自己的检查报告后，立刻就把复印件塞进 ChatGPT 求「第二意见」吗？然后拿着聊天机器人的话去和有几十年经验的医生争论。或者你知道有多少新闻报道在说放射科医生有多没用、而这个叙事已经被推了很多年吗？<br>告诉公众 LLM 并不是干什么都行的超耶稣、他们还是应该信任自己的医疗团队，这完全正当。）

有人补上了动机：真人医生既贵又忙。

> "This is because it&#x27;s too expensive for most to get a second opinion from a real doctor, and the first doctor is often too busy to fully explain things. Even if the LLMs are not 100%, it can inform people of better questions to ask. Doctors are not infallible, are overworked and often very busy. People have to advocate for themselves to help prevent mistakes." — matwood [c:50918279]
> （译文：因为对大多数人来说，找真人医生要第二意见太贵了，而第一个医生往往又忙得没法把事情讲全。就算 LLM 不是 100% 准，它也能帮人想到该问哪些更好的问题。医生不是不会错，他们过劳、经常忙不过来。患者得自己替自己发声，才能少出岔子。）

而有人很不客气地提醒：这篇文里这些模型是 10% 级别的水平。

> "My friend the article is claiming the llms in this case are like 10%." — thatsabadlook [c:50918957]
> （译文：我的朋友，文章自己说了，这会儿这些 LLM 大概只有 10% 的水平。）

### 七、bitter lesson 还信不信，以及「谁的意见才算数」

最后一块战场是理论之争：通用方法会不会终将吃掉专用模型。

> "I don&#x27;t think it&#x27;s weird to expect the bitter lesson would also apply to radiology" — Semkas [c:50918000]
> （译文：我觉得「期待 bitter lesson 同样适用于放射科」这件事，并不奇怪。）

> "The bitter lesson is about more general methods outperforming specialized ones. Note <i>method</i>, not <i>model</i>. Training specialized models for each task is a more general method than training one general model of the same size and using it for all tasks. For example, it can handle different tasks contradicting each other. Where one general model cannot have its cake and eat it too, two specialized models can have one cake and eat the other." — yorwba [c:50918442]
> （译文：bitter lesson 讲的是更通用的<i>方法</i>胜过专用方法。注意是<i>方法</i>，不是<i>模型</i>。为每个任务分别训练专用模型，比训练一个同等大小的通用模型拿去做所有任务，是更「通用」的方法。比如它能处理互相矛盾的任务：一个通用模型做不到既要又要，两个专用模型却可以一个吃蛋糕一个吃掉蛋糕。）

反方给的解法是：AGI 的考法本来就不该是一次性读片。

> "AGI doesn&#x27;t mean one-shotting a scan interpretation though. An AGI test would look very different to this one. More like &quot;Here are all the books about radiology with heaps of CT scan examples - process that and tell me about this specific image.&quot;" — viraptor [c:50918711]
> （译文：不过 AGI 并不意味着「一次性读懂一张片子」。AGI 的测试应该和这个长得完全不一样。更像这样：「这里有放射学的所有书和大堆 CT 样例——处理掉，然后告诉我这张具体图像是怎么回事。」）

数据与合规这一层被另一位读者点破：这批模型几乎没吃过真正的医学影像数据。

> "Big models aren&#x27;t trained on medical data because laws and regulations about what you can do with medical data are even stricter than just violating copyright.<br>Unless you train in the medical data of literally hundreds of millions of people, you won&#x27;t have enough data to make good models.     And to my knowledge, nobody has really tried this sort of thing on more than tens of thousands of people, which is much too small." — londons_explore [c:50918102]
> （译文：大模型之所以没在医学数据上训练，是因为关于医学数据能怎么用，法律法规比「仅仅侵犯版权」还要严。<br>除非你能在数亿人的医学数据上训练，否则数据量根本不够。据我所知，没人真在超过几万人规模的这类数据上试过，这远远不够。）

而最后一句把整场讨论的政治经济学摊到了桌面上。

> "It doesn&#x27;t matter what the professionals think of AI. The only opinions that matter is the layman&#x27;s and shareholders&#x27;. &#x2F;s<br>At least that attitude is now prevalent in programming, where even programmers themselves declare programming dead and programmers being inevitably replaced by AI. Which is off the mark as well." — egorfine [c:50918156]
> （译文：专业人士怎么想 AI 并不重要。真正重要的意见是外行和股东的。/s<br>至少这种态度现在在编程圈很流行，连程序员自己都在宣告编程已死、程序员注定被 AI 取代。那同样也是打偏了。）

至于那批听了 Hinton 建议就选了放射科的年轻人，评论区也没放过他们。

> "Exactly.  A high school kid that would have heard Hinton&#x27;s advice would right now be in the second year of their residency crawling up the foothills of $350k in student debt." — jcims [c:50918138]
> （译文：确实。一个当年听过 Hinton 那句话的高中生，现在应该正读到住院医第二年，在 35 万美元助学债务的山脚下往上爬。）

> "$350K of debt sounds like a lot, but a radiologist (once they finish residency and fellowship and pass their boards) will earn a starting salary of $550K&#x2F;year.  Some medical specialties will earn more." — pfdietz [c:50918240]
> （译文：35 万美元债务听着是很多，但放射科医生（完成住院医和专科培训、通过认证之后）起薪就是每年 55 万美元。有些医学专科还更高。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 基准跑偏了 | vld_chk | 「AI + 放射科」本来指专用非 LLM 模型，这个基准说明不了什么 |
| 标题党但有用 | luplex | 标题是标题党，但确实展示了多模态 LLM 仍会失手的可度量任务 |
| 测法有问题 | topato | 该测的是「专用模型串成流水线 + LLM 写报告」，不是拿 LLM 直接读片 |
| 数据太少 | throwawayffffas | 训练集里几乎没医学影像，还能这样已经不错 |
| 未退火模型 | xelananv | 拿原版 LLM 来测不公平，专门训练过会好很多 |
| 在职医生反驳 | haldujai | 没有任何放射科 AI 模型比得上住院医，我组把卒中自动输出删了 |
| 读片不是看片 | PunchTornado | 放射科日常不是「看肢体骨折」 |
| 拍片是为责任 | dbspin | 那些 X 线是出于责任划分才拍的，真正难的活 AI 还做不了 |
| 需求爆炸 | haldujai | 斯坦福上级导师一天从 10–20 例 MRI 涨到 40–50 例 |
| 供给短缺 | Slartie | 德国排几个月队，放射科医生是全国收入最高的医生 |
| 是资源问题 | Aboutplants | 这不是技术问题，多培养人就行，问题在医疗体系 |
| 追问难度 | glimshe | AI 为什么做不了麻醉科医生工作的大部分？ |
| 短视诊断 | reaperducer | 「把十年专业训练压进一个评论框」——技术圈典型短视 |
| 标准化做不到 | rscho | 干活的活儿是各种环境里的排障，造机器麻醉医生数据收集太难 |
| 落地在实务 | raverbashing | 难点是跟人打交道、处理特例、恶性高热 |
| 后果不对称 | coldtea | 某一组麻醉药配伍会致死，不是「小副作用」 |
| 指标选错 | amelius | 一千次决策错一次的车，你敢上吗 |
| 反问人类 | egorfine | 人类每 1000 次决策错几次？ |
| 缺对照组 | elar_verole | 应该把放射科医生的错误率也放进来比 |
| 指标不对 | segfaultex | 该看「每次行程出事故的概率」和「行程能完成的百分比」 |
| 民间已在用 | thatsabadlook | 美国人拿到报告就塞 ChatGPT 求第二意见，还跟医生吵 |
| 求医太贵 | matwood | 真人第二意见太贵，LLM 至少能帮你想到该问什么 |
| 现实提醒 | thatsabadlook | 文章自己说了，这会儿这些 LLM 只有 10% 水平 |
| bitter lesson | Semkas | 期待 bitter lesson 适用于放射科，不奇怪 |
| 方法非模型 | yorwba | bitter lesson 说的是更通用的方法，不是更通用的模型 |
| AGI 另一种考法 | viraptor | AGI 测试该是「读完所有放射学教材再看这张片子」 |
| 数据受限 | londons_explore | 医学数据法规比版权还严，没人真在几十万以上规模上训过 |
| 股东说了算 | egorfine | 专业人士的意见不重要，外行和股东的才重要 |
| 债务与薪资 | jcims / pfdietz | 35 万债务对应 55 万起薪——这笔账两边都不认 |

## 总体情绪

这场讨论的分歧比数字看上去更大，却几乎和「模型强不强」无关。读完全帖会发现，三方其实在说同一件事的不同侧面：在职放射科医生说「AI 读片连住院医都不如」，基准作者说「对，窄清单的高分撑不起一份完整报告」，而评论区里追问「那为什么不能让 AI 做麻醉科」的人，本质上是在替「读片」这件事重新定价——它是整个放射科价值链里最容易被切下来、也最不该先被切下来的一环。

真正刺人的地方在供给侧。医生自己在数：一个 6 小时急诊班 87 张 CT，德国人排几个月队，Stanford 的上级导师一天读 40–50 例 MRI，「我不想读这么多，我不想赚这个钱，我没得选」。AI 在这里不是抢走饭碗的那个变量，而是压在一个已经超载的劳动力市场上、又一层新的期待。而与此同时，普通患者拿着检查报告直接去问 ChatGPT——拿一个只有 10% 水平的 AI 去质疑有几十年经验的医生。技术上的失败被传播成了制度上的不信任。

至于那个「每千次错一次」的问题，评论区其实已经给出了最诚实的答案：错的从来不是那一千次里的某一次，而是你没有把医生基线放进去做对比，也没有把「每次行程能否顺利完成」当成指标。一个没有对照组的正确率，和一个没有基线的错误率，在医学里都不叫证据，叫修辞。

81.4% 的重大错误率摆在 70 份报告面前，而这份报告里最被反复念叨的数字，是那位医生 6 小时读完 87 张 CT 时拿到的班费。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | 主帖：10 years after "stop training radiologists", AI fails 81-93% of full CT reports（541 分 / 325 条评论，2026-12-16 11:02 UTC 上线） | <https://news.ycombinator.com/item?id=50917761> |
| 2 | 原文：Why Impressive Radiology AI Scores Fall Apart on Real CT Reports（RadAIBench） | <https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/> |
| 3 | RadAIBench 排行榜（文中引用的基准主页） | <https://radaibench.org/#leaderboard> |
| 4 | 独立审计：Lo 等，2026-11，American Journal of Roentgenology（PMID 43084268，Merlin 报告 62% 重大错误） | <https://pubmed.ncbi.nlm.nih.gov/43084268/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 541 分 / 325 条评论，归档快照 2026-12-16 16:48 UTC，入库 100 条评论）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 与换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中所有基准数字（8 个模型、356 张影像、70 组 CT、各模型清单 AUC 与零重大错误率、肺气肿 AUC 区间、口述转写错误率倍数）均出自 RadAIBench 原文；文中提到的 Lo 等人 2026 年 11 月发表于《American Journal of Roentgenology》的独立审计（PMID 43084268）亦为原文转引，未经本文独立核实。相关分数、样本构成与评审模型的选择方式均可能影响结论，本文不对该基准的代表性作判断。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。文中「AI 在这里不是抢走饭碗的那个变量」等表述为本文作者对讨论脉络的概括。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
