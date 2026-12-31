---
layout: post
title: >-
  警车藏得住车牌，藏不住轮胎里的 32 位 ID：SØPHIA 应用与那场「被动监听算不算搜查」的争论
date: 2026-12-31
hn_id: 50839932
categories: [articles]
excerpt: >-
  $39 的 SØPHIA 用手机自带的 Wi-Fi 与蓝牙去认没挂牌的警车，理由是警车里塞满了
  执法记录仪、车载路由器和车队远程终端，全在不停广播。454 分的 HN 帖里，一半人研究
  TPMS、TETRA 和怎么用开源 SDR 自己造一台，另一半人把 Katz、Kyllo、Carpenter 搬上
  桌面，最后把「Claude 当律师」吵成了「AI 精神病」。
tagline: >-
  39 美元买一台探测器，199 条评论吵出一场宪法诉讼。
---

> 来源：HN 讨论主帖 [The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth](https://news.ycombinator.com/item?id=50839932)（454 分 / 199 条评论，2026-12-10 15:54 UTC 由 leephillips 上线），外链为 The Drive 的 [Your Phone Can Spot Undercover Cop Cars for You Using WiFi and Bluetooth](https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth)（正文抓取成功：归档 3965 字符，本次复核抓取 4019 字符）。
>
> 归档快照：主帖外链正文于 2026-12-13 21:01 UTC 抓取入库，归档入库 123 条评论（帖内计数 199 条，来自 74 个不同账号），评论时间 2026-12-13 19:02 至 2026-12-25 16:44 UTC；其中 2026-12-15 20:24 至 2026-12-25 16:44 之间有约十天静默期，末两条评论来自同一账号。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 10 日，HN 上一条帖子把一款叫 SØPHIA 的 Android 应用推到了首页面上。文章来自 The Drive，作者自称是「无线感知工具」：打开 App，手机会实时列出周围的 Wi-Fi 网络和蓝牙设备，内置分类会标出它认识的设备类型，你可以把特定的 SSID、设备名或关键词存进 Watchlist，一旦再出现就弹视觉提醒、也可以加声音，还能静音不关心的信号，最后导出 CSV 或 JSON，甚至让 AI 生成一份「AI Debrief」。售价一次性 39 美元，要求 Android 8 及以上，iOS 不支持。开发者把自己的演示放在 Instagram 和 Sophia_Ops 这个 YouTube 频道上。

它为什么能认出警车，The Drive 的解释很直白：一辆现代警车里塞着执法记录仪、行车记录仪、车载路由机、笔记本、车队远程终端，以及把这些设备串起来的各种底座和网关。「An unmarked Charger can look like any other Charger, but it can't easily hide that it's broadcasting like a rolling IT closet.」——没挂牌的 Charger 看着和普通 Charger 一样，但它没法不广播自己那台会走路的机房。开发者也留了两句免责：「SØPHIA observes wireless information available to your phone. Some drones, cameras, vehicles, and other equipment may be observable when they emit supported signals within range. Not every device broadcasts a detectable signal.」（并非每台设备都会发出可被探测的信号。）以及「A signal or manufacturer match is context, not proof of who owns a device or what it's being used for.」（信号或厂商匹配只是上下文，不是设备归属或用途的证据。）SØPHIA 不读私信，也不定位信号源。

同一篇文章顺手交代了这件事的另外几层。同类工具不止一个：RF Sentinel 是免费开源的 Android 应用，声称能通过 Bluetooth LE 和 Wi-Fi 发现警用执法记录仪、Flock 车牌摄像头、AirTag 和无人机；Cop Spotter 押的注是执法记录仪、TASER 和摄像头系统为了找 dock、找警车而必须不断广播；Flock 那边的爱好者还做了只接收不发射的「Go Flock Yourself」类工具。反过来，警方这边也有对应产品：SignalTrace 面向执法机构销售，设计就是采集路过车辆内部电子设备发出的 Bluetooth、Wi-Fi 和 RFID 信号，马里兰州一个警察局正在测试，另一个表示打算用。文末那句总结才是整篇文章的题眼——「So police gear broadcasts constantly, your gear broadcasts constantly, and now both sides are listening.」

至于合法性，The Drive 的判断是：雷达探测器目前只在弗吉尼亚州和华盛顿特区被禁（商用车辆全国禁），而且不清楚这些法律是否覆盖一个根本不探测雷达的应用；真正可能惹上麻烦的，是开车时使用手机本身。

这条帖子在 HN 上已经躺了 21 天：主帖 12 月 10 日上线，讨论集中在 12 月 13 日至 15 日，之后安静了整整十天，12 月 25 日被重新顶起两条新评论——内容是一辆运动摩托上的雷达探测器到底该装在挡风玻璃的哪个位置。

## 讨论焦点

### 一、39 美元买到的到底是什么

评论区对产品的第一反应不是技术，是怀疑。有人直接判定这是 AI 垃圾，理由是 39 美元买一件能被 LLM 一夜复刻的功能说不通——这条评论本身没有被 Algolia 索引收录，这里只作转述、不引原文。它下面那条把话讲得更完整，针对的是网站看起来像 LLM 写出来的这个观察。

> "If it was open source I wouldn&#x27;t judge it but charging $39 for something that required very little of your time and is easy to reproduce doesn&#x27;t make sense." — driverdan [c:50880396]
> （如果它开源我倒不会评判它，但为一件几乎不费你什么时间、又容易被复刻的东西收 39 美元，这说不通。）

这引出了整条帖子里最有意思的一段经济学讨论：功能本身正在贬值，那么卖什么。下面这条回复开头原样引用了上一条那句「39 美元买一堆 AI 垃圾」。

> "&gt; $39 for AI slop. Give your LLM of choice a link to the site and have it build the app for you.<p>Even if the app wasn&#x27;t AI slop, this is why all the value will be sucked out of building most software.<p>If the app were tastefully hand-crafted by someone with unique taste... just point your LLM to it and have it duplicate the app anyway.<p>The only moat will be some sort of network lock-in based not on functionality (which the LLM can also duplicate even without directly seeing it) but some sort of human social network aspect or a dependence on some sort of legal regulation.<p>Charging money for just &#x27;functionality&#x27; is cooked." — bayarearefugee [c:50880799]
> （「39 美元买一堆 AI 垃圾。把你手上那个 LLM 的链接给它，让它给你把这个 App 写出来就行。」先不说这 App 是不是 AI 垃圾，这就是为什么造绝大多数软件的价值都会被吸干：哪怕这个 App 是有人带着独特品味手写出来的……你只要把 LLM 指向它，它照样能复制出一个来。唯一的护城河会是某种网络锁定，而且不是基于功能（就算 LLM 没直接看到源码也能复制），而是某种人身化的社交网络属性，或者对某种法律监管的依赖。单纯为「功能」收钱，这事已经做不成了。）

这个判断正好落在 SØPHIA 的尴尬处：它宣称的核心能力是「已知设备签名库」，而这类签名库恰恰是最容易被复刻的东西——真正难的是持续更新的签名数据和误报率调优，而这两样都不在用户买到的那个 App 文件里。

顺带一提名字。有评论者第一反应是这个 `Ø` 放在 `SØPHIA` 里很怪。

> "Why is there an &quot;Ø&quot; there? This title will read extremely weird to anyone whose native language has an &quot;Ø&quot; character. I read the &quot;Ø&quot; in &quot;SØPHIA&quot; like I read the vowel in &quot;duh&quot;" — mort96 [c:50880945]
> （为什么中间要有个 `Ø`？母语里有 `Ø` 这个字符的人看到这个名字会觉得非常怪。我读 `SØPHIA` 里的 `Ø`，就像读「duh」里的那个元音。）

猜谜的不止一位。

> "My guess is because the character looks like the autobahn&#x27;s &quot;end of restriction - no speed limit&quot; sign, but I could be wrong." — paulfurtado [c:50881035]
> （我猜是因为这个字符长得像德国高速公路上「解除限制——不限速」标志牌的形状，不过我也可能猜错了。）

这条帖子还有一件事发生在最开头：主帖下的第一条评论就是一个竞品链接——硬件版的 The Police Detector，靠收警用无线电签名工作。

> "It proactively listens for police radio signatures and provides an early warning, without needing to wait for a radar or laser to hit.<p>(I am not affiliated with that product at all, just been looking at getting myself one.)" — LoganDark [c:50879831]
> （它主动监听警用无线电签名并给出预警，不必等雷达或激光打到你身上。（我与那个产品没有任何关联，只是自己在考虑买一个。））

而这一贴立刻引出规矩之争。

> "It&#x27;s a commercial product and you are advertising it." — Hizonner [c:50879962]
> （这是个商业产品，而你在给它打广告。）

> "I think it is completely normal and acceptable to link also to commercial products here on HN as long as it adds value to the discussion." — eitland [c:50880041]
> （我认为在 HN 上链接商业产品也完全正常、可以接受，只要它对讨论有增量。）

### 二、无线世界里，每辆车都有指纹

讨论的技术核心是：警车到底在广播什么，普通人能不能自己复刻。

第一个被提到的是胎压监测系统（TPMS）。

> "I&#x27;ve always been interested in using something like an RTL-SDR to detect this. Even just noticing a strong signal on the trunking data channels nearby could be enough, let alone all the other garbage that a cop car is probably broadcasting.<p>Not cop car specific, but don&#x27;t forget that Tire Pressure Monitoring System works by using a transmitter in each wheel which sends a unique 32-bit ID every 30 to 120 seconds. That gives a 128 bit ID for each vehicle that will only change if the tires are changed." — aftbit [c:50880011]
> （我一直想用 RTL-SDR 这类东西干这事。哪怕只是在附近的集群数据信道上注意到一个强信号都可能够用，更别说警车大概还在广播的那一大堆别的东西。不是警车专属，但别忘了胎压监测系统：每个轮子里都有一个发射器，每 30 到 120 秒发一次唯一的 32 位 ID，四个轮子合起来就是一辆车独有的 128 位 ID，除非换胎否则不会变。）

这条被当场纠正了一处细节。

> "fyi the TPMS ID doesn&#x27;t change, it&#x27;s burned into the sensor. you only change them once the battery dies (for direct TPMS sensor) or the module gets damaged" — 0xbadcafebee [c:50880437]
> （顺便说一下，TPMS 的 ID 不会变，它被烧死在传感器里。只有直连式传感器的电池耗尽、或者模块损坏时才会换。）

另一位评论者补充了欧洲车常见的那种间接式（ITPMS）。

> "Some cars have ITPMS (indirect tpms) where there is no sensor in the tire, but the wheel speed sensor is capable of detecting tiny changes in diameter caused by varying pressure." — simulator5g [c:50885744]
> （有些车用的是 ITPMS（间接式胎压监测），轮胎里根本没有传感器，而是轮速传感器能察觉胎压变化导致的直径细微变化。）

真的动手做的人留下了不少可复现的细节。有人用 SDR 抓到了自家油箱的液位信号，顺带记录了一路开过的车。

> "I set up an RTL-sdr running rtl_433 to capture the oil level signal in our heating oil tank. It also captures quite a few passing cars and commercial vehicles. Several have driven by with very low tyre pressures. This all with a length of wire inside the rear of the house." — markb139 [c:50888880]
> （我搭了一套 RTL-SDR 跑 rtl_433 来收自家取暖油箱的液位信号。它同时也收了不少路过的轿车和商用车辆，有好几辆开过去时胎压低得离谱。整套装置就是房子后面拖一根线。）

还有人用 SDR 量到了室外气温。

> "The SDR receiver in my bedroom has enough range that I can correctly measure the temperature outdoors, by picking up the transmissions from the cars parked on the street nearby." — stevekemp [c:50880467]
> （我卧室里那台 SDR 接收机射程足够，靠街上停着的车发出的信号就能准确测出室外温度。）

而更接近警用设备的那一端，评论者提到的是 TETRA 这类数字集群。

> "I played with this in the context of TETRA, uplink pings from mobile stations are configurable, it&#x27;s possible to configure the network to not require them at all, so passive monitoring in that case relies on the mobile station actively being engaged in a call." — ytxm [c:50880268]
> （我在 TETRA 这个语境下玩过：移动台的上行 ping 是可配置的，网络完全可以配置成根本不需要它，所以那种情况下的被动监听，就得靠移动台正在通话才成立。）

这段技术讨论的落点是那句「正在通话才成立」——被动监听并非永远有效，能否捕捉取决于对方设备的行为模式，这正好解释了为什么这类 App 的误报率不可能低。

### 三、认得出，认不准

实测反馈集中在两个方向：停车场和误报。

> "I know someone that played around with this at their office and yeah, apparently it&#x27;s pretty reliable for seeing if a car is in the lot or not. We never talked about range tho." — jasonwatkinspdx [c:50881366]
> （我认识有人在他们办公室附近玩过这东西，确实挺可靠，能看出停车场里有没有车。不过我们没聊过探测距离。）

停车场的稳定性有一个显然的原因：车停着不动，信号源固定，而路过的车是运动目标。

> "It must work well in parking lots." — UltraSane [c:50880446]
> （这在停车场里肯定特别好使。）

至于误报，讨论里的一个共识是：只要肯往下推断，这些信号能给出的信息比「附近有台车」多得多。

> "can probably start modelling how long they were parked for, how fast they were being driven before being parked, whether it was a short&#x2F;long trip, whether the road was wet or dry." — Scoundreller [c:50880650]
> （你大概能开始建模了：它们停了多久、停之前开得多快、是一趟短途还是长途、路面是干的还是湿的。）

还有一条来自日常生活的旁证。

> "For what it&#x27;s worth, I noticed two CHP cars and officers walking around and my SimpliSafe complained about signal interference every minute for the entire time they were there. The interference notifications went away after they left." — thraway3837 [c:50880482]
> （顺带一提，我注意到有两辆加州公路巡警（CHP）的车和警员在附近走动，我家的 SimpliSafe 在他们待的整段时间里每分钟都在报信号干扰。他们开走之后干扰提示就消失了。）

而评论区整体的气氛比主题轻松得多。有人把自己的 Wi-Fi 热点改成了执法部门的名字。

> "I ran a WiFi AP w&#x2F; strong password and named it &quot;FBI surveillance vehicle #2&quot; for a while just for fun" — yegle [c:50880634]
> （我有一阵子为了好玩，跑了个配强密码的 WiFi 热点，SSID 就叫「FBI 监控车 2 号」。）

有人给这种数据挖掘行为造了个词。

> "dumpsterdriving seems obvious to me, a la wardriving" — jpitz [c:50880595]
> （在我看来这明显该叫 dumpsterdriving（翻垃圾箱式嗅探），跟 wardriving 一个路子。）

还有人只用一句话总结了这整篇文章的基调。

> "Cyberpunk. We are here." — iugtmkbdfil834 [c:50880573]
> （赛博朋克。我们到了。）

### 四、被动收信号，算不算搜查

真正把讨论撕开的，是文章里顺带提到的 SignalTrace——那个用来采集路人车辆内部电子设备信号的执法产品。有人直接搬出判例开火。

> "That seems blatantly unconstitutional.<p>&quot;the reach of [the fourth] Amendment cannot turn upon the presence or absence of a physical intrusion into any given enclosure.&quot;" — dlss [c:50879993]
> （这看起来明显违宪。「[第四]修正案的适用范围，不能取决于是否对某个封闭空间发生了物理侵入。」——他随后引的是 Katz v. United States (1967)，后面还接着 Kyllo 与 Carpenter 两条。）

反对的一方提出的是最朴素的技术性反驳。

> "What’s unconstitutional about it? The signals are public and these devices are just listening passively." — cebert [c:50880032]
> （有什么违宪的？这些信号是公开的，这些设备只是在被动监听。）

于是出现了第三方视角：Flock 这类私营公司到底算不算政府。

> "Flock is a proxy for the <i>government</i>, and the Fourth Amendment protects US persons from unreasonable intrusion by the <i>government</i>." — kirubakaran [c:50880152]
> （Flock 是政府的代理人，而第四修正案保护的是美国人不受政府的不合理侵入。）

法律上的谨慎版本则认为，合法性和「合不合适」是两回事，而且要禁就得立法。

> "Flock cameras are not forbidden by the US Constitution as far as I can tell from a layperson&#x27;s reading and court rulings so far. That&#x27;s different from being &quot;perfectly OK&quot;; I think they should be banned or significantly restricted, but that requires new legislation." — Zak [c:50880210]
> （以一个外行读判决和判例的理解，Flock 摄像头并没有被美国宪法禁止。这跟「完全没问题」不是一回事；我认为它们应该被禁掉或者大幅限制，但那需要新的立法。）

> "There&#x27;s a difference between &quot;OK&quot; (a social determination) and &quot;legal&quot;. They _are_ legal." — dgacmu [c:50880317]
> （「OK」（社会层面的评价）和「合法」是两回事。它们_是_合法的。）

自称律师的评论者则指出双方都在曲解判例。

> "Attorney here! (Not legal advice, consult your attorney.)<p>That&#x27;s not exactly what <i>Kyllo</i> said. What you&#x27;re missing is that the scanning was performed of the target&#x27;s <i>home</i>. Searches of private homes are subject to higher scrutiny than searches of people and their property in public.<p>Please, don&#x27;t misinform others here about what the law is." — otterley [c:50880924]
> （律师在此！（非法律意见，请咨询你自己的律师。）你对 <i>Kyllo</i> 的理解并不准确。你漏掉的一点是，那个扫描针对的是目标的_住宅_。对私人住宅的搜查，审查标准比对公共场所中的人和财物的搜查更严格。请不要在这里误导别人关于法律是什么的说法。）

这一段最值得记下来的地方在于双方共享的前提：两边都承认被动监听本身是公开信号、公开场合、可预测行为，谁也没有否认这些信号就在那里。争的只是同一组事实被哪一方以什么方式使用。

而同样的论点在评论区被反过来用了一次：有人指出，如果「无线扫一扫」在执法端违宪，厂商迟早得停售。

> "Police will eventually have to cease buying a product that&#x27;s unconstitutional to use. Hence short-term revenue. Hence a smaller market opportunity than something that&#x27;s legal for them to use." — dlss [c:50880746]
> （警方最终不得不停止采购违宪使用的产品。所以是短期收入，所以这产品的市场机会比一个合法可用的东西要小。）

### 五、法庭外的律师：Claude、Chat 与「AI 精神病」

这场法律讨论的转折点，是有人把 Claude 和 ChatGPT 请进了法庭。

> "Nice to meet you! Care to comment on my above analysis that Carpenter and Katz take it the rest of the way? I&#x27;m not a laywer, but employ both Claude esquire and Astra esquire ... who disagree with you, at least when Carpenter and Katz are added in." — dlss [c:50881044]
> （很高兴认识你！要不要评论一下我上面的分析——加上 Carpenter 和 Katz 之后结论就完全不一样了？我不是律师，但我同时雇了 Claude 律师和 Astra 律师……至少在加上 Carpenter 和 Katz 之后，他们两位跟你意见不一致。）

对方律师的回应很冷静。

> "This demonstrates why one shouldn&#x27;t rely on LLMs to teach law, particularly when prompted improperly.<p>I would recommend you read <i>Carpenter</i> itself end to end." — otterley [c:50881250]
> （这恰好说明了为什么不该依赖 LLM 来教你法律，尤其是提示方式不对的时候。我建议你从头到尾把 <i>Carpenter</i> 读一遍。）

围观者的评价更直接。

> "The idea that people think LLM software provides expertise is really scary. I&#x27;d trust Wikipedia more, and I wouldn&#x27;t trust it with anything like this." — mmooss [c:50881801]
> （人们觉得 LLM 软件能提供专业判断，这个想法很可怕。我宁愿信维基百科，这种事更不会信它。）

而针对「用 AI 背书法律观点」这件事本身，还有一种更温和的提醒。

> "We&#x27;re all susceptible to Gell-Mann amnesia outside of our fields, not knowing what we&#x27;re missing and going off gut feelings that often mislead us." — hackermatic [c:50881704]
> （在自己的专业领域之外，我们都很容易犯盖尔曼遗忘症——不知道自己漏掉了什么，只是凭直觉走，而直觉经常把我们带偏。）

最后，一位评论者把整件事的性质说破了：对手不是人。

> "There’s no insult to you, it’s an LLM. Calm down with the AI psychosis." — astafrig [c:50882804]
> （那不是在侮辱你，那是个 LLM。冷静点，别 AI 精神病了。）

这段插曲的意义在于：一条关于无线指纹识别的技术帖，最终是以「两个聊天机器人对第四修正案的理解谁更接近」的形式收尾的。而这恰恰是那篇文章隐含的那个问题——警方用同样的手段扫描路人，路人用同样的手段扫描警车，谁在用 AI 解释这一切，没人再管。

### 六、十年前的玩家早就跑通了

讨论还有一条平行线：不用手机，只用雷达探测器的老玩家。他们的经验比这篇 App 早了至少十年。

> "My radar detector picks up cops 1-2 miles out in mountainous freeways like i90 outside of seattle. in flatter open places like kansas I&#x27;ve picked up cops 10 miles away, so far that I was speeding back up when I finally saw them visually." — grogenaut [c:50884128]
> （我的雷达探测器在西雅图外面 i90 那种山区高速上能提前一两英里发现警察；在堪萨斯那种平坦地方我能提前 10 英里发现，远的都已经在减速了，等我肉眼看见的时候才刚提速回去。）

摩托车玩家给出的原因，是雷达探测器装的位置比车里高。

> "When I rode a sportbike I had a radar detector. It worked. It worked very well, I suspect partially because it wasn&#x27;t behind a glass windscreen and because it was a few inches higher above the road than in a car." — sandworm101 [c:50888900]
> （我骑运动摩托的时候装过雷达探测器，有效，而且非常有效。我怀疑部分原因是它没被玻璃挡风板挡着，也因为它比车里的位置离路面高几英寸。）

这段经验还带着一个执法现实的细节。

> "I remember having a Valentine one in my car in California more than a decade ago and it was great until the cops switched to using the laser which is when I got my first speeding ticket." — dyauspitr [c:50897184]
> （我记得十多年前在加州车里用过一台 Valentine 雷达探测器，效果很好，直到警察改用激光测速——我的第一张罚单就是那时候拿到的。）

关于警方怎么对付测速雷达，也有人给出了一个具体细节。

> "As a counter to RADAR detectors NZ Police are known to leave their speed detecting RADARs off until they suspect that you are speeding (ie. visual based suspicion) then &quot;flash&quot; the RADAR enough to get a reading that will stand up in court, but not so much that it warns other RADAR detecting devices that may come into range." — awesome_dude [c:50881682]
> （作为对雷达探测器的对冲，据说新西兰警方会一直关着测速雷达，直到他们已经用肉眼怀疑你超速了，才「闪」一下雷达，闪到足够在法庭上站得住脚的读数，但不至于闪到提醒其他可能进入范围的雷达探测器。）

而雷达与激光的分工，也被讲清楚了。

> "Laser works but has to be aimed. It requires active user interaction at all times to focus on vehicles. Radar can be run passively.<p>Laser is generally used for dedicated speed traps with multiple officers&#x2F;cars, allowing one to be outside using the laser and another chasing&#x2F;pulling over drivers. Radar is more common for individual cops on patrol." — sandworm101 [c:50888990]
> （激光能用，但得瞄。测速时要持续人工操作去对准车辆。雷达可以被动运行。激光一般用于多警员多车的专设测速点，一个在车外用激光，另一个负责追停；雷达更常见于单个巡警的日常巡逻。）

这一段的技术含义正好接回第二节：雷达之所以能被动运行，是因为它有持续的载波；TPMS 之所以能当指纹，是因为它每 30 到 120 秒发一次 ID；TETRA 之所以难被动监听，是因为上行 ping 可配置。无线世界里的「被动可见性」，从来不是均匀分布的。

这条分支还拐出了另一个更老的传说：警员把雷达枪握在两腿之间，可能跟睾丸癌有关。

> "It isn&#x27;t a total myth. It is concerning enough that officers probably shouldn&#x27;t leave the thing on when it is sitting on their lap. Like early cellphone, radar guns from the 70s were likely also more powerful and inefficient than today&#x27;s models." — sandworm101 [c:50889884]
> （这并不是空穴来风。它严重到警员大概不该在雷达枪搁在自己腿上的时候还开着它。就像早期手机一样，70 年代的雷达枪很可能比今天的型号功率更大、效率更低。）

反驳也立刻出现了，理由是样本量与混淆变量。

> "A single study from 34 years ago against mountains of other research failing to find a causal link between RF exposure and cancer? The same study also claims that radar was the only commonality, but I have a hard time believing that those cops weren&#x27;t using radios at work, any of which put out thousands of times more rf energy than radar guns." — dghlsakjg [c:50892382]
> （一项 34 年前的研究，撞上大量没能找到射频暴露与癌症因果关系的研究？那项研究自己也说雷达是唯一的共同因素，但我很难相信那些警员工作时没用电台——任何一台电台发出的射频能量都比雷达枪高上千倍。）

### 七、一个 21 天前的帖子怎么被顶回来的

最后说说这条帖子的时间线。讨论在 12 月 15 日 20:24 之后停了整整十天，12 月 25 日 16:44 同一账号连发两条，把这条 21 天前的老帖重新推了上来——内容是一辆运动摩托上的雷达探测器该装哪儿。

> "Does anyone who wants their radar detector to actually work mount it on their dash or they mount past midway of their windscreen?" — Grazester [c:51051216]
> （那些想让自己的雷达探测器真的有用的人，是把它装在仪表台上，还是装到挡风玻璃过半以后的位置？）

> "Yeah I&#x27;m sure that&#x27;s the reason a two-wheeler that is much smaller than any car and can share lanes, is the reason why they can weave in and out of traffic.<p>The claims in here are getting worse." — Grazester [c:51051208]
> （我当然相信，一辆比任何汽车都小、还能共用车道的两轮车能这样穿来穿去，就是因为这个。这帖子里的说法越来越离谱了。）

这两条没有推进任何结论，却暴露了这 199 条评论的真实状态：讨论在 12 月 15 日就分叉成了四条互不搭界的支线——无线指纹、判例、AI 律师、雷达与摩托——然后在无人收拾的情况下各跑各的。十天后有人回来插了一句，还是插在自己那条摩托车的分支上。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|--------|
| 认为是 AI 垃圾，LLM 一夜就能复刻（转述，无原文引文） | driverdan | 让你的 LLM 自己写一个 |
| 开源就另说，但复刻容易还收 39 美元不合理 | driverdan | 功能不构成价值 |
| 功能会崩盘，护城河得是网络、社交或监管 | bayarearefugee | 为「功能」收钱已经做不成了 |
| 名字里的 `Ø` 让所有母语带这个字符的人难受 | mort96 | 像读「duh」 |
| 首条评论就是竞品硬件链接 | LoganDark | The Police Detector 主动监听警用无线电 |
| 链接商业产品就是在打广告 | Hizonner | 你在替它宣传 |
| 只要对讨论有增量，链接商业产品可以接受 | eitland | 正常且可接受 |
| TPMS 是车辆指纹：四轮 32 位 ID 合成 128 位 | aftbit | 换胎才会变 |
| TPMS 的 ID 是烧死的，不会变 | 0xbadcafebee | 电池死或模块坏才换 |
| 欧洲车多是 ITPMS，靠轮速传感器测直径变化 | simulator5g | 胎里没传感器 |
| 用 rtl_433 收油箱液位，顺带收一路的车 | markb139 | 一根线就够 |
| 卧室里的 SDR 能靠停着的车测出室外温度 | stevekemp | 停车场的信号最稳 |
| TETRA 上行 ping 可配置，被动监听要靠对方在通话 | ytxm | 不一定收得到 |
| 停车场里最好用 | UltraSane | 车不动，信号源固定 |
| 办公室实测可靠，但没人说过探测距离 | jasonwatkinspdx | 靠谱，量程未知 |
| 这些信号能推出停车时长、车速、路况 | Scoundreller | 越往下推越多 |
| 家用报警器在 CHP 警车旁每分钟报干扰 | thraway3837 | 他们开走就好了 |
| SignalTrace 采集路人车辆信号，看起来明显违宪 | dlss | Katz、Kyllo、Carpenter |
| 信号是公开的，被动监听不违法 | cebert | 有什么违宪的 |
| Flock 是政府的代理人 | kirubakaran | 第四修正案管的是政府 |
| 不违宪，但应该禁掉或大幅限制 | Zak | 得靠立法 |
| 「OK」和「合法」是两回事，它们是合法的 | dgacmu | 社会评价 ≠ 法律判断 |
| Kyllo 讲的是住宅，不是公开场合的人和物 | otterley | 请别在这里误导人 |
| 警方迟早要停买违宪产品，市场更小 | dlss | 所以只是短期收入 |
| 雇 Claude 律师和 Astra 律师，两边意见不一致 | dlss | LLM 能补完法律推理 |
| 不该依赖 LLM 教法律，Carpenter 该通读 | otterley | 提示方式不对更糟 |
| 相信 LLM 有专业判断很可怕，维基更可靠 | mmooss | 这类事更不能信它 |
| 出了自己的领域谁都会栽跟头 | hackermatic | 盖尔曼遗忘症 |
| 别 AI 精神病了，对手是个 LLM | astafrig | 冷静 |
| 山区高速能提前一两英里发现警察 | grogenaut | 平坦地方能到 10 英里 |
| 摩托上雷达更好用，因为没挡风玻璃、位置更高 | sandworm101 | 那也是被查驾照的理由 |
| 警察改用激光测速后我才拿到第一张罚单 | dyauspitr | 雷达的时代结束了 |
| 新西兰警方的做法是「闪」一下雷达 | awesome_dude | 只闪到够上法庭的程度 |
| 激光要瞄，雷达可以被动运行 | sandworm101 | 雷达更常见于日常巡逻 |
| 警员把雷达枪握在腿间与睾丸癌的关联不是空穴来风 | sandworm101 | 340 名警员中 6 例 |
| 34 年前一项研究对抗不了大量反向证据 | dghlsakjg | 电台辐射比雷达枪高上千倍 |
| 想让雷达真的有用，装哪儿才有区别 | Grazester | 仪表台还是挡风玻璃过半 |
| 这帖子里的说法越来越离谱 | Grazester | 二十一天后回来的人 |

## 总体情绪

这场讨论的能量主要不在产品上。SØPHIA 本身在评论区几乎没有辩护者：有人说它是 AI 垃圾，有人说一件能被 LLM 一夜复刻的功能不该卖 39 美元，也有人说纯功能已经算不上护城河，护城河只剩网络锁定、社交关系与监管依赖。真正让 199 条评论活下来的，是三条并行的暗线——无线指纹的可复现性、第四修正案的边界、以及 AI 律师带来的荒诞感。而这三条里，最有信息量的恰恰是分歧本身：同一组公开广播的无线电信号，在警方手里叫执法工具，在路人手里叫反侦察，没人认为这两边的区别在于技术。

老玩家的经验也说明了一件事。雷达探测器、TPMS、SDR、TETRA，这套东西在社区里的成熟度远高于那款 39 美元的应用，讨论的技术深度甚至超过原帖本身。有人十年前就在湾区用树莓派和车牌识别自建过土制警车探测器，有人十年前就在讨论警方如何「闪」雷达以躲开对方的探测器——十年过去，双方手里的工具都升级了，对抗的形状没变。

结尾停在一个有点冷的事实上：这条帖子最后的动静，来自一个骑摩托的人纠正关于摩托车为什么能穿行车流的误解。199 条评论、三个星期的热度、一场关于宪法和算法的混战，最后一条有效发言是把雷达探测器从挡风玻璃挪到仪表台上。这场讨论没给出任何结论，它只是让更多噪音挤进了同一个频段。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth（HN 主帖，454 分 / 199 条评论） | <https://news.ycombinator.com/item?id=50839932> |
| 2 | Your Phone Can Spot Undercover Cop Cars for You Using WiFi and Bluetooth（The Drive，原文与开发者引语出处） | <https://www.thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth> |
| 3 | The Police Detector（评论提到的另一款硬件探测器，主帖首条评论给出） | <https://thepolicedetector.com> |
| 4 | Kyllo v. United States（维基条目，评论者引用以说明 Kyllo 案的实际射程） | <https://en.wikipedia.org/wiki/Kyllo_v._United_States> |
| 5 | Occupational use of hand-held radar and testicular cancer（评论中引用的 PubMed 论文，340 名警员队列、6 例事件） | <https://pubmed.ncbi.nlm.nih.gov/8213849/> |

## 免责声明

<div class="disclaimer">

本文为 Hacker News 讨论的中文摘要，所有引文归原作者所有，本文仅作整理。⚠ Review recommended. ⚠ 本文涉及警用无线电监测设备与第四修正案的争议，转述的法律判断均出自评论者本人，本站未作核实。

文中转述的事实来自 The Drive 的原文报道，包括 SØPHIA 的一次性 39 美元售价、Android 8 及以上的要求、不支持 iOS、实时列出 Wi-Fi 与蓝牙设备并按已知签名分类、Watchlist 提醒、CSV/JSON 导出与「AI Debrief」功能，以及原文关于执法记录仪、行车记录仪、车载路由机与车队远程终端构成「会走路的机房」的描述；同文提到的 RF Sentinel、Cop Spotter、「Go Flock Yourself」以及面向执法机构的 SignalTrace（含马里兰州一个警察局正在测试、另一个表示打算使用）均为原文所载。本站未独立核实其中任何产品能力、价格或部署情况。

文中涉及的法律观点（Katz、Kyllo、Carpenter 的适用范围，Flock 是否构成政府代理人，被动监听是否构成搜查，SignalTrace 的合法性）全部出自对应评论者本人，包括自称律师者的意见，本站不提供法律意见，也未核查任何判例的适用细节。除「39 美元」以外的金额、距离、帧率等数字均来自评论者自述，例如「提前 1–2 英里」「10 英里」「每 30 到 120 秒」「340 名警员中 6 例」「128 位 ID」，未经独立核实。

引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段标记按原文保留，其余 HTML 实体按归档原文保留。归档评论分数字段均为 0，引文选择依据为内容本身与讨论价值而非评论分数。观点表中标注「转述」的一条（driverdan 关于 AI 垃圾与复刻成本的评论）未收录于 Algolia 索引，故未附引文原文与 `[c:id]`。文中另有少量未入归档的细节（例如十年前用树莓派加车牌识别自建警车探测器的经历），已通过 HN API 与 Algolia 交叉核对，不作引文处理。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
