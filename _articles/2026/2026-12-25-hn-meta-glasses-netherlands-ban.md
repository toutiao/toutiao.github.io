---
layout: post
title: >-
  荷兰法院全球首判：Meta 眼镜禁售，数据处理令即日生效
date: 2026-12-25
hn_id: 51036197
categories: [articles]
excerpt: >-
  阿姆斯特丹地区法院一纸禁令：Meta 眼镜在荷兰禁售（1 月 18 日起），Meta 及其爱尔兰实体即刻停止处理荷兰居民的影像与音频——包括拿去训 AI。拒不执行，每日罚 10 万欧元。
tagline: >-
  一天 10 万欧元，买断一次全球首判：Meta 眼镜在荷兰变砖。
---

> 来源：HN 讨论主帖 [Judge bans Meta glasses in the Netherlands](https://news.ycombinator.com/item?id=51036197)（1179 分 / 5 条评论，2026-12-24 11:35 UTC 上线），正文取自原告方 The Firewall 的报道。同一事件另有三个 HN 帖，版主把评论合并到 [Reuters 那条](https://news.ycombinator.com/item?id=51036098)（360 分 / 835 条评论），本篇引文几乎全部来自那条主讨论帖，主帖自己的 5 条评论留给最后一节。
>
> 归档快照：四个帖与评论于 2026-12-24 18:25 UTC 入库。主讨论帖入库 100 条评论（原始 835 条），主帖入库 5 条评论。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 24 日，阿姆斯特丹地区法院在 Offlimits 基金会与 The Firewall 基金会起诉 Meta 与眼镜厂商 EssilorLuxottica 的初步禁令程序中作出判决：荷兰境内禁止销售带摄像头的 Meta 眼镜；Meta 及其爱尔兰实体不得继续处理用 Meta 眼镜采集、且可追溯到居住在荷兰的自然人的影像与声音材料——判决书明确把「AI 模型训练」也写进了「处理」的范围里。禁售从 2027 年 1 月 18 日起执行，而数据处理禁令即日生效。

案子本身始于 2026 年 9 月 29 日：Offlimits 与 The Firewall 要求 Meta 与 EssilorLuxottica 停止在荷兰销售 Meta 眼镜，荷兰消费者协会（Consumentenbond）同时要求 Meta 修改眼镜设计，理由是产品不符合欧洲隐私法。两家基金会与消协都称 Meta 方面没有回应任何一项诉求，11 月 26 日开庭。

法院认定眼镜的设计违反 GDPR：把路人未经同意的个人数据上传到 Meta 服务器，显著增加了违法处理个人数据的风险；而 Meta 无法证明自己已采取足够措施，也没有说明处理个人数据的目的、以及如何把处理限制在必要范围内。法官的原话是：在这类初步救济程序中，Meta「完全没有说明其处理（用 Meta 眼镜采集并由用户上传的）个人数据的方式」。

争议的核心技术点，是 Meta 的「灰色椭圆」人脸模糊方案。Meta 辩称上传服务器前会先把人脸涂成灰色椭圆，原告方在开庭之后做的测试显示并非如此：眼镜仍能识别出多位知名人士，并能回答关于人脸特征的问题。除了人脸，车牌号、纹身等同样是个人数据，而 Meta 从未披露自己为这类数据采取了什么保护措施。法官还抓住了眼镜外观上的要害——任何一副「看起来很普通」的眼镜都可能是 Meta 眼镜，于是公众「对自己不受观察的合理期待」被从根本上破坏，使用 Meta 眼镜将导致「大规模、结构性的非法侵犯隐私」。判决没有支持针对 EssilorLuxottica 的诉求，法院认为主要争议在 Meta 一方。

执行层面同样具体：判决送达后 Meta 必须立即遵守，自 1 月 18 日起，每违反一天罚 10 万欧元，上限 1000 万欧元。这是全球第一例针对 AI 眼镜的销售禁令，而它依据的不是任何新法律，只是现有的 GDPR——这意味着它很可能成为欧盟其他成员国可以直接套用的模板。

## 讨论焦点

### 一、「到处都是摄像头，为什么眼镜上的就特别」

反对的声音最先出现，也是整场讨论最长的一条线。

> "I don&#x27;t really understand why cameras in glasses cause so much outrage, when there&#x27;s cameras everywhere and people accept that as perfectly normal.<br>When anything vaguely interesting happens anywhere, a dozen smartphones are pointing at it within seconds. Then there&#x27;s all the security cameras, traffic cameras, drones, and more." — bluescrn [c:51036212] [thread 2]
> （译文：我真不明白，为什么眼镜上的摄像头能引发这么大愤怒，明明到处都是摄像头、人们接受得很正常。任何地方只要有点有意思的事发生，几秒钟内就有十来部手机对着它。除此之外还有安防摄像头、测速摄像头、无人机，等等。）

反驳者直接指向了「正常」这个词本身。

> "&gt; when there&#x27;s cameras everywhere and people accept that as perfectly normal.<br>People don’t consider this normal at all, there is broad democratic consensus that mass surveillance is bad. There is however an <i>elite</i> consensus that mass surveillance is desirable." — mbgerring [c:51037477] [thread 2]
> （译文：>「到处都是摄像头，人们接受得很正常。」人们根本不认为这正常，大规模监控是糟糕的，这点有广泛的民主共识。但另有一批精英认为大规模监控是值得的。）

把「习惯即合理」拆开看的是另一位评论者，他引的是 1890 年 Warren 与 Brandeis 那篇《The Right to Privacy》。

> "I don&#x27;t think it&#x27;s perfectly normal. I avoid the section of my town with omnipresent police surveillance, for example, and at events I&#x27;m one of those people who don&#x27;t want to be photographed.<br>It&#x27;s &quot;perfectly normal&quot; to you due to generational amnesia - you&#x27;ve grown up getting used to it, and it&#x27;s too big for you to change the system, so you accept it as the way it must be.<br>Read, for example, the 1890 essay &quot;The Right to Privacy&quot;, by Warren and Brandeis, which complained about the privacy intrusion of instant photography and sound recordings on public life, think about how the expectations of privacy are so much lower now than then, and consider how little of that was voluntary." — eesmith [c:51036560] [thread 2]
> （译文：我不认为这「完全正常」。比如我会绕开我家那片被无处不在的警方监控覆盖的街区；在各种活动上，我就是那种不愿被拍的人。对你来说这「完全正常」，是因为代际失忆——你从小习惯了，而且这体系大到改不动，于是你只能接受它就该是这样。<br>比如读一读 Warren 与 Brandeis 1890 年的《The Right to Privacy》，那篇文章抱怨的正是即时摄影与录音对公共生活的隐私侵入；想想看，如今人们对隐私的期待比那时低了多少，再想想这其中有多少是出于自愿。）

同一个论点在 2012 年的 Google Glass 身上已经演过一次。

> "Try looking for &quot;The Walking Camera Guy&quot; or &quot;Surveillance Camera Man&quot; on YouTube and see people&#x27;s reactions when they are being filmed - people don&#x27;t like it.<br>This happened first time around when Google Glass came out, as I recall." — 72deluxe [c:51037740] [thread 2]
> （译文：去 YouTube 搜「The Walking Camera Guy」或「Surveillance Camera Man」，看看被拍的人是什么反应——人们不喜欢被拍。<br>我记得，这一套在 Google Glass 出来那会儿就演过一遍。）

### 二、真正的分界线不是「拍不拍」，而是「你能不能发现」

支持禁令的一方给出的核心区分是可见性。

> "You can see when a smartphone is being pointed at you. Perv glasses could be streaming your interaction to a million people and you&#x27;d never know.<br>Security cameras, traffic cameras are also bad for a different reason and they&#x27;re also starting to cause outrage, thankfully." — dns_snek [c:51036295] [thread 2]
> （译文：有人把手机对准你，你是看得见的。变态眼镜却可能把你的互动直播给一百万人，而你永远不会知道。<br>安防摄像头、测速摄像头当然也有问题，但那是另一个原因，好在这些也正在引发愤怒。）

> "Those cameras everywhere usually have very big signs, are in public or private (as in owner decides) places etc. Perv glasses are being worn in bathrooms, locker rooms, saunas and wherever else you do not expect a camera.<br>It’s also easy to tell people to keep their phones away&#x2F;locked in when visiting certain spaces, it doesn’t really fly to tell people they can’t have glasses on (because being able to see is often quite relevant to people)" — techpression [c:51036398] [thread 2]
> （译文：那些无处不在的摄像头通常有醒目的告示，位置也在公共场所或者由主人决定的私人场所。而变态眼镜是被戴进浴室、更衣室、桑拿房，以及所有你不指望会有摄像头的地方的。<br>而且让人在特定场合把手机收起来或锁屏很容易，让人别戴眼镜就很离谱（毕竟能看清楚对很多人来说挺重要）。）

> "Phone recording is explicit, like with a usual camera.<br>Hidden surveillance and open filming are completely different concepts." — dmantis [c:51037136] [thread 2]
> （译文：手机拍摄是明示的，就像一台普通相机。<br>隐性监控与公开拍摄完全是两回事。）

还有一条把「被动」和「主动」分开了——法院后来引用的「合理期待」论证，跟这条逻辑同源。

> "Passive vs active targeting. With active targeting you&#x27;re intentionally aiming to record some specific person. With passive targeting you&#x27;re just recording some location. Nonconsensual active targeting without apparent reason is very invasive because it comes with the assumption that the footage will be used or abused in some way." — somenameforme [c:51036445] [thread 2]
> （译文：被动针对与主动针对。主动针对意味着你有意去拍某个具体的人；被动针对只是你在拍一个地方。没有明显理由、未经同意的主动针对极具侵入性，因为默认那段影像会被用掉或者被滥用。）

至于为什么戴眼镜的人不一样，有人提议做一个现场实验。

> "Camera glasses evoke that same feeling: if you didn&#x27;t want at least the possibility of putting me on the Internet without my permission then you wouldn&#x27;t be wearing those glasses." — probably_wrong [c:51036384] [thread 2]
> （译文：摄像头眼镜唤起的正是那种感觉：如果你连「我可能会被放到网上去」这种可能性都不想要，那你就不该戴这副眼镜。）

### 三、功能的理由并不对称：门口的摄像头 vs 记住一场对话

另一条线攻击的是「装摄像头总有正当理由」这个前提。

> "I&#x27;m not a fan of the glasses at all, but it seems baffling to claim there&#x27;s no functional purpose.<p>Why is &quot;I want a record of everybody who passes by my house&quot; a perfectly reasonable and functional purpose, but &quot;I want to remember this conversation I had&quot; is outrageous?<p>Why is &quot;I want to record in case someone steals my package&quot; more reasonable than &quot;I want to record in case someone robs me&quot;?<p>Why do you deserve privacy, but the Amazon delivery driver doesn&#x27;t?" — handoflixue [c:51036618] [thread 2]
> （译文：我一点也不喜欢这副眼镜，但说它「没有功能用途」实在让人费解。<br>为什么「我想记下每个路过我家门口的人」是再合理不过的功能用途，而「我想记住刚才这场对话」却成了骇人听闻？<br>为什么「我要录下来以防有人偷我的包裹」比「我要录下来以防有人抢劫我」更合理？<br>为什么你该有隐私，亚马逊快递员却不该有？）

这在法律上不是抽象问题。

> "&gt; Why is &quot;I want a record of everybody who passes by my house&quot; a perfectly reasonable and functional purpose, but &quot;I want to remember this conversation I had&quot; is outrageous?<p>In Europe that is not legal. You can film your own property but you can&#x27;t just go and record people not on your premises. In Austria even dashcams are illegal." — jacquesm [c:51036638] [thread 2]
> （译文：>为什么「我想记下每个路过我家门口的人」是再合理不过的功能用途，而「我想记住刚才这场对话」却成了骇人听闻？<br>在欧洲这不合法。你可以拍自己的财产，但不能跑去录不在你地界上的人。在奥地利连行车记录仪都是违法的。）

也有人当场纠正了「欧洲都一样」的说法。

> "&gt;&gt; &quot;I want to remember this conversation I had&quot;<p>&gt; In Europe that is not legal.<p>There is no uniform European or EU-wide law and the German defaultism often pisses me off. Here you are allowed to record your own interactions where you are legally present, i.e. not spying on others." — anilakar [c:51037364] [thread 2]
> （译文：>>「我想记住刚才这场对话」<br>> 在欧洲这不合法。<br>欧洲并没有统一的法律，德国式的「默认适用本国法」常常让我很恼火。在我的国家，你可以录下自己在场的互动，也就是不构成对别人的窥探。）

而「这段影像最终流向谁」被摆到了产品本身之前。

> "&gt; I want to remember this conversation I had<p>If you asked for consent first, sure, record away. The glasses remove that element altogether, and is generally just creepy (and plenty of people don&#x27;t like Rings either, and in parts of Europe it&#x27;s even illegal).<p>Even if it <i>weren&#x27;t</i> attached to privacy devouring monstrosities like Meta or Amazon, it&#x27;d be shaky at best, but the footage being shared with these parasitic tumors masquerading as companies makes it even worse." — sensanaty [c:51036767] [thread 2]
> （译文：>「我想记住刚才这场对话」<br>先征得同意的话当然可以，你拍就是了。这副眼镜把同意这个环节整个拿掉了，而且它本身就是令人不适的（很多人也不喜欢 Ring 戒指，在欧洲部分地区它甚至是违法的）。<br>就算它不挂在 Meta 或 Amazon 这类吞噬隐私的怪物下面，这东西充其量也只是勉强说得过去；而影像还要被送到这些伪装成公司的寄生物那里，情况就更糟了。）

### 四、判决到底禁了什么：不是眼镜，是那条数据流水线

讨论里最清醒的一段来自熟悉判决文本的评论者——他指出判决里还有一条路透社没写的禁令。

> "Something the Reuters article doesn&#x27;t state is that besides not being allowed to sell these things anymore, the court also:<p>&gt; prohibits Meta Ireland, with immediate effect, from processing or further processing—including, for the avoidance of doubt, the training of an AI model—any image and&#x2F;or sound material captured using Meta glasses that can be traced back to natural persons residing in the Netherlands, for as long as there is no valid legal basis for such processing as referred to in Article 6 of the GDPR or Article 9 of the GDPR<p>The sales ban starts 18 January, but the data processing ban is effective immediately." — jeroenhd [c:51036217] [thread 2]
> （译文：路透社那篇报道没有提到的是，除了不得继续销售之外，法院还：<br>> 即刻禁止 Meta Ireland 处理或继续处理——为免疑义，包括训练 AI 模型——任何用 Meta 眼镜采集、且可追溯到居住在荷兰的自然人的影像与声音材料，只要在 GDPR 第 6 条或第 9 条所指的合法依据之外没有有效法律依据。<br>禁售从 1 月 18 日开始，但数据处理的禁令即日生效。）

由此他把判决的射程收窄了一层：被禁的是 Meta 的数据流水线，不是整个智能眼镜品类。

> "One important distinction here is that unlike many Chinese smart glasses, Meta processes pretty much everything the glasses capture. I read the judgment more as a ban on Meta&#x27;s mass AI data processing and less as a general ban on smart glasses.<p>I don&#x27;t think the judge would rule the same for other smart glasses that may store videos locally. If you use those to be a creep, you&#x27;d still get arrested or lose a lawsuit, but I don&#x27;t think they&#x27;re banning the entire product category here." — jeroenhd [c:51036846] [thread 2]
> （译文：这里有个重要区别：跟许多中国智能眼镜不同，Meta 会处理眼镜拍到的几乎所有东西。所以我更倾向于把这判决读成「禁止 Meta 大规模用 AI 处理数据」，而不是「全面禁止智能眼镜」。<br>我不认为法官对那些把视频存在本地的智能眼镜会作出同样判决。你要是拿那种眼镜去偷拍，还是会被抓或者吃官司，但我不认为他们在这里禁掉了整个品类。）

判决的落点也被压缩成了一句话。

> "TL;DR: there&#x27;s no legal basis for processing personal information, permission to be recorded cannot be assumed, and Meta refused to elaborate on the ways it processes data." — jeroenhd [c:51036260] [thread 2]
> （译文：一句话总结：处理个人数据没有合法基础，不能假定被拍摄的人同意，而 Meta 拒绝说明它究竟如何处理这些数据。）

有人顺着这个逻辑追问：那如果 Meta 不用它训 AI 呢？

> "As I understand it this ruling is only because Meta is using the footage to train their A.I. What if they removed that option?<br>Or are we (as in: the world) banning covert filming in general? Then the government would need special legislation to exempt themselves because there are surveillance cameras hanging just about everywhere." — hn_submit [c:51036799] [thread 2]
> （译文：据我理解，这个判决只是因为 Meta 拿这些影像去训练他们的 AI。那如果他们取消这个选项呢？<br>还是说我们（即全世界）在普遍禁止隐性拍摄？那样政府就得专门立法给自己豁免，因为监控摄像头几乎到处都挂着。）

也有人提醒别把荷兰个案读成欧洲通例。

> "And some context to clarify: Offlimits and The Firewall are a Dutch organisations, so this article is about a Dutch judge banning the sale in the Netherlands. That said, the ruling was based on EU privacy laws, so this may have repercussions across the EU." — Vinnl [c:51036204] [thread 2]
> （译文：补充一点背景：Offlimits 和 The Firewall 都是荷兰的组织，所以这条新闻讲的是一位荷兰法官禁止在荷兰销售。但判决依据的是欧盟隐私法，因此它可能在整个欧盟产生连锁影响。）

### 五、10 万欧元一天，贵吗

罚则一出来，讨论立刻转向了另一个方向：这笔钱对 Meta 意味着什么。

> "&gt; If Meta fails to do so, the company must pay a daily penalty of 100,000 euros for each day it remains in noncompliance, up to a maximum of 10 million euros.<p>Did the judge ban Meta, or did it just charge them 10 million euros to continue doing business? I feel like for Meta, that&#x27;s a remarkably affordable price" — handoflixue [c:51036494] [thread 2]
> （译文：>如果 Meta 不照办，公司每违反一天须缴纳 10 万欧元罚款，上限 1000 万欧元。<br>法官到底是禁了 Meta，还是只是收了 1000 万欧元让它继续做生意？我感觉对 Meta 来说这是个便宜得离谱的价码。）

立刻有人替算了一笔账。

> "I&#x27;m not sure if Meta earns over €100.000 a day selling their glasses in an 18-million person country though." — Vinnl [c:51036503] [thread 2]
> （译文：不过我不太确定 Meta 在一个 1800 万人口的国家卖眼镜，一天能赚到 10 万欧元以上。）

也有人指出这个罚则结构上有漏洞。

> "If they stay out of compliance for more than a hundred days and this fine ends, they can get a refreshed fine." — Dylan16807 [c:51037156] [thread 2]
> （译文：如果他们不合规超过一百天、这笔罚款用完了，还可以拿到一笔新的罚款。）

真正的警告来自「换个写法」这条逻辑。

> "Exactly, if we were to fine meta for using pencils, they would start using markers because there is no point to paying a fine even if the company as a whole can avoid it.<p>Plus individuals are responsible for the parts of Meta, and no one will get promoted for losing money in their division." — true_religion [c:51036575] [thread 2]
> （译文：没错，如果因为用铅笔罚 Meta，他们就会改用马克笔——只要公司整体上能规避，交这笔罚款就没有意义。<br>而且 Meta 是按部门算责任的，没人会因为自己那块业务亏钱而升职。）

对已经买了眼镜的用户来说，判决直接改变了持有物的性质。

> "Which is the better part of the ruling imo, it means whoever bought this crap now has a useless piece of junk." — jacquesm [c:51036670] [thread 2]
> （译文：我觉得这判决最好的部分是：买了这堆废物的，现在手里只剩一块没用的 junk。）

> "&gt; <i>means whoever bought this crap now has a useless piece of junk</i><p>I’d guess EU law provides for a refund." — JumpCrisscross [c:51036925] [thread 2]
> （译文：>「买了这堆废物的人现在只剩一块没用的 junk」<br>我猜欧盟法律会规定退款。）

### 六、这场反弹是不是有点太整齐了

还有一条线怀疑的不是 Meta，而是舆论本身。

> "While I can understand why some people don’t like them, the degree to which the hate seems to have proliferated and how prominent it is doesn’t seem organic.  I’ve never seen anyone use them, even in big cities, so I’m having trouble believing it’s a serious problem worth legislative consideration.  I suspect some politicians are aligned against them because it’s an easy way to seem like they’re against ‘big tech’ or ‘surveillance culture’ without having to actually do anything about either." — YurgenJurgensen [c:51036566] [thread 2]
> （译文：虽然我能理解有人不喜欢它们，但这种厌恶扩散到这种程度、占据这么显眼的位置，看起来并不自然。我从没见过有人在用它们，哪怕在大城市里，所以我很难相信这真是一个值得立法对待的严重问题。我怀疑有些政客跟这件事站在一起，是因为这样很容易显得自己在反对「大科技」或「监控文化」，而不用真的为其中任何一件做什么。）

也有人指出同样一副眼镜换个厂牌就会变成爆款。

> "because it&#x27;s from le evil Facebook and not from le wholesome Apple.<p>had these been iGlasses, every woman and child would want them." — vlyan [c:51036895] [thread 2]
> （译文：因为它来自邪恶的 Facebook，而不是纯洁的苹果。<br>要是这玩意儿叫 iGlasses，每个女人和孩子都会想要。）

还有人对这种反弹的整体观感做了个总结。

> "Yes, big anti-surveilance is at it again. I can assure you that my dislike of such tech is entirely organic." — jacquesm [c:51036770] [thread 2]
> （译文：是啊，大规模反监控又开始了。我可以向你保证，我对这类技术的厌恶完全出于自发。）

> "I see the Meta-squad of HN arrived." — techpression [c:51037548] [thread 2]
> （译文：看到了，HN 的 Meta 小分队到了。）

### 七、公共监视这笔老账

还有一段把镜头对准了监控的旧账：手机摄像头也拍下了警方的暴行。

> "Phone cameras are *the main* reason police brutality came into light.<br>Having a record of the public is not all bad." — randyrand [c:51036989] [thread 2]
> （译文：手机摄像头才是警察暴力得以曝光的主要原因。<br>对公众留档，并不全是坏事。）

这句立刻被顶了回去。

> "Police is NOT the public. We also had plenty of pictures of police beating people with sticks in the 60s." — ambicapter [c:51037251] [thread 2]
> （译文：警察不等于公众。60 年代也有大量警察拿棍子打人的照片。）

而对公共空间里「被记录」这件事本身，更有人给出了最不客气的一句。

> "&#x27;Someone might video me doing that so I should probably not do it&#x27; doesn&#x27;t seem altogether bad e.g. it has dramatically reduced public sexual harassment." — sire-vc [c:51036687] [thread 2]
> （译文：「别人可能拍到我这么干，那我大概不该这么干」这个理由本身不算太糟——比如它确实大幅减少了公共场所的性骚扰。）

### 八、主帖的 5 条评论：1179 分的帖子，评论却搬走了

最后一节是主帖自己留下的痕迹。1179 分的那条帖子只有 5 条评论，因为版主把讨论合并到了更早提交的那条上。

> "Why consolidate to a thread with far fewer upvotes?" — mattvr [c:51040463] [thread 1]
> （译文：为什么要把评论合并到一个赞数少得多的帖子里？）

> "Based on how Hacker News works, moderators prioritize the earliest story submitted, regardless of how many upvotes or comments a later one got.<p>So they would have moved everything over to the first post just to keep the discussion in one place." — TouchGrass [c:51040553] [thread 1]
> （译文：按 Hacker News 的运作方式，版主优先处理最早提交的那条故事，不管后来那条拿到了多少赞或多少评论。<br>所以他们把评论全搬到第一个帖子，只是为了把讨论集中在一处。）

> "Comments moved thither. Thanks!<p>We&#x27;ll add the current link to the toptext there as well." — dang [c:51040316] [thread 1]
> （译文：评论已搬到那边，谢谢！<br>我们也会把这个帖子的链接补到那边的正文里。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 到处都是摄像头，眼镜不算什么 | bluescrn | 人们接受了满街摄像头，就该接受眼镜 |
| 「正常」来自代际失忆 | eesmith | 1890 年就在抱怨即时摄影了，那时候没人觉得正常 |
| 反对的是精英共识，不是民主共识 | mbgerring | 大规模监控在民间是共识反对，在精英那里却一致叫好 |
| 分界线在可见性 | dns_snek | 手机对着你能看见，眼镜直播给你看不见 |
| 隐私空间延伸到私密场景 | techpression | 浴室、更衣室、桑拿房都不该有摄像头 |
| 隐性监控 ≠ 公开拍摄 | dmantis | 这是两个完全不同的概念 |
| 被动拍摄与主动针对不同 | somenameforme | 无理由的主动针对才真正侵入 |
| 功能理由不对称 | handoflixue | 「记下路过我家的人」合理，「记住这场对话」就不合理？ |
| 欧洲各国规则并不统一 | anilakar | 没有全欧统一法律，各国差异很大 |
| 影像流向比设备更关键 | sensanaty | 就算不是 Meta，隐私流向公司也一样糟 |
| 判决禁的是数据流水线 | jeroenhd | Meta 几乎处理一切镜片所见，不是禁整个品类 |
| 落点是「无合法基础」 | jeroenhd | 不能假定被拍者同意，Meta 又拒绝说明处理方式 |
| 罚款对 Meta 不痛 | handoflixue | 1000 万欧元买断一门生意，便宜得离谱 |
| 罚则上限可被反复刷新 | Dylan16807 | 不合规一百天后还能再领一笔新罚款 |
| 换个写法就能规避 | true_religion | 罚用铅笔，下次改用马克笔 |
| 买了眼镜的用户变砖 | jacquesm | 已购用户手里只剩一堆废品（另有退款预期） |
| 反弹可能不够自然 | YurgenJurgensen | 恨意扩散得太整齐，更像政治姿态 |
| 换个厂牌就没人反对 | vlyan | 同样的眼镜叫 iGlasses 就人人想要 |
| 手机摄像头也揭露过警方暴行 | randyrand | 对公众留档不全坏事 |
| 但警察不等于公众 | ambicapter | 60 年代也有拿棍子的警察照片 |

## 总体情绪

这场讨论的奇特之处在于，它同时在两个层面进行：法律层面相当清醒且技术化——判决到底写了什么、GDPR 第 6 条和第 9 条指的是什么、罚则如何计算、数据禁令与禁售令的生效时间差在哪儿；情绪层面则几乎原封不动地复刻了十年前 Google Glass 那场争论，连「人们接受无处不在的摄像头」这个论据都原样复用。荷兰法官引用的那套语言——「任何看起来普通的眼镜都可能是 Meta 眼镜」「对自由不受观察的合理期待被从根本上破坏」——恰好是评论区吵了整整一天的那件事的判决书版本。

而最尖锐的分歧从来不是「该不该保护隐私」，而是「凭什么是这副眼镜」。判例给出的答案是：不靠新法律，靠现有法律里那句「没有合法基础就不能处理个人数据」；而反对者给出的答案是：这条路一旦走通，欧洲每一家涉及公众影像的公司都会排队进法院。Meta 是否会乖乖执行，取决于 1000 万欧元的上限够不够让它觉得疼——评论区的算术是，在 1800 万人口的国家卖眼镜，一天大概也赚不到 10 万欧元。

判决生效的那天，路边那些看起来再普通不过的眼镜会突然变得可疑；而这场讨论留下的真正遗产，可能只是提醒了所有人一件事：把眼镜摘了，其实比把摄像头贴上胶带更难做到。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Judge bans Meta glasses in the Netherlands（主帖，1179 分 / 5 条评论，正文来源） | <https://news.ycombinator.com/item?id=51036197> |
| 2 | Dutch court orders Meta to halt sales of smart glasses in the Netherlands（讨论主帖，360 分 / 835 条评论） | <https://news.ycombinator.com/item?id=51036098> |
| 3 | Sale of Meta glasses banned in the Netherlands（阿姆斯特丹地区法院官方发布） | <https://news.ycombinator.com/item?id=51036136> |
| 4 | Meta Glasses Banned in the Netherlands（判决书 ECLI:NL:RBAMS:2026:12602） | <https://news.ycombinator.com/item?id=51036267> |
| 5 | Reuters 报道 | <https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/> |
| 6 | The Firewall 原文（Offlimits 与 The Firewall 胜诉声明） | <https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct> |

<div class="disclaimer">

⚠ Review recommended.

本摘要基于 HN 归档评论整理（主帖 1179 分 / 5 条评论，讨论主帖 360 分 / 835 条评论，四个帖与评论于 2026-12-24 18:25 UTC 入库）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于判决内容（禁售起始日 2027-01-18、数据处理禁令即日生效、每日 10 万欧元罚款上限 1000 万欧元、GDPR 第 6 条与第 9 条的援引、对 EssilorLuxottica 的诉求被驳回）均转述自 The Firewall 与 Reuters 的报道，本站未查阅判决书原文，亦未独立核实。「灰色椭圆」人脸模糊方案被测试证伪一节，同样转述自原告方主张，本站未做独立复现验证。

文中关于判决射程、罚则强度、舆论是否「过于整齐」以及公共监视利弊的全部讨论，均为 HN 评论者本人的观点与判断，不代表本站立场，也不构成任何法律意见。文中所引中文译意为译者所加。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
