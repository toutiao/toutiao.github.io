---
layout: post
title: >-
  欧洲电网实时地图：380kV 之上的电从哪来、往哪去，807 分热帖吵的是「谁该为跨国输电线买单」
date: 2026-12-30
hn_id: 51106419
categories: [articles]
excerpt: >-
  380kv.eu 把欧洲各国发电结构、网侧频率、批发电价和跨国潮流画成一张可点击的 SVG 地图，
  底层数据来自 ENTSO-E 与各国调度机构，抓取时德国正净进口 7.55 GW。807 分、357 条评论的
  HN 讨论从「这张图能信到什么程度」一路吵到弃风补贴、EDF 的核电债务和法国为什么不愿给西班牙多拉一根线。
tagline: >-
  一张地图画出欧洲的电往哪流，评论区负责吵这根线该谁出钱。
---

> 来源：HN 讨论主帖 [Europe's Electricity, Live](https://news.ycombinator.com/item?id=51106419)（2026-12-29 16:56 UTC 上线，链接贴，外链为 [380kv.eu](https://380kv.eu/)；归档时 807 分 / 357 条评论）。
>
> 归档快照：主帖外链正文抓取失败（站点为前端渲染，`article.fetch_status` 记为 `error`，入库正文 0 字符）。本文的原文事实改由站点公开 HTML 与其 `/api/snapshot`、`/api/status` 接口在 2026-12-30 13:54 UTC 直接抓取核对，各项数字均为该时刻的实时值。归档评论 110 条（原始 357 条，来自 65 个不同账号），评论时间落在 2026-12-29 17:15 至 2026-12-30 12:25 UTC。归档评论分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。
>
> 本篇为单帖模式：归档中无同一外链的其他 HN 帖，欧洲电网主题的相邻帖（美国电网、电网频率波动等）指向不同对象，未并入本文。

## 原文概要

380kv.eu 是一张欧洲电网的实时地图。首页是一幅手绘风格的 SVG 欧洲轮廓，每个国家是一块可点击的路径：点进去有 13 个国家的完整实时页（荷兰、比利时、卢森堡、德国、丹麦、法国、奥地利、捷克、西班牙、意大利、挪威、葡萄牙、瑞典），7 个国家是标注 Preview 的预览版（克罗地亚、爱沙尼亚、匈牙利、拉脱维亚、立陶宛、罗马尼亚、斯洛伐克），13 个国家写着「Not yet. Want it? Mail us」，另有 6 个国家写着「Not ours, but worth a look」，指向同集团的另外几个站点——英国的 fiftyhertz.uk、波兰的 50herz.pl、芬兰的 50hertsia.fi、斯洛文尼亚的 50hz.si、波斯尼亚的 50hz.ba，爱尔兰则指向 fiftyhertz.uk。荷兰那一格不指向子站，而是直接指向调度机构 50hertz.nl。

每个国家页面上有四类东西：按燃料拆分的实时发电量、电网频率、批发电价，以及跨国断面上正在跑的潮流（箭头方向即流向）。再往下是风电场和电池储能的位置、退出运行的机组、红色调度指令。下面是 Sentinel-2 无云影像做的 2016 年卫星底图，由 EOX 提供，走的是 Copernicus 数据。

数据来源在 `/api/status` 里写得很清楚，共 17 路管道：ENTSO-E 透明度平台（发电、负荷、价格）、JAO 日前市场出清、SMARD（德国机组状态）、各调度机构的实时断面数据、天气的风速预报场（覆盖一个矩形范围的 25×15 网格），外加一套自己估算的发电结构——当 ENTSO-E 的分燃料数据缺失时，用「estimate」补齐，并在接口里标注每一项到底是实测还是估算。它还公开自己的误差：过去 30 天的估算与实测对比中，估算路径的平均误差是 58 MW，最差 716 MW，对应的实测功率均值是 2025 MW。

本文抓取时刻的实况很能说明问题。德国：负荷 43,120 MW，发电 61,179 MW，可再生占比 76.5%，陆上风电 31,723 MW 加海上风电 3,895.6 MW 合计占了总发电量约 58%，其后依次是天然气 4,970.2 MW、褐煤 4,247.3 MW、生物质 4,160.8 MW、硬煤 3,722.4 MW、光伏 4,817.7 MW，碳强度 203 g/kWh，频率 50.026 Hz。德国此刻是净进口方，净进口 7,554 MW：从法国进 1,253 MW，向丹麦送出 1,876 MW 和 282 MW，向波兰 1,337 MW，奥地利 1,300 MW，挪威 1,220 MW，比利时 919 MW，捷克 612 MW，瑞士 569 MW，卢森堡 385 MW，瑞典 307 MW。荷兰那一路数据当时恰好抓取失败，接口直接标了 `failed: ["NL"]`。

法国那一格是另一个方向。发电 73,337 MW，负荷 60,868 MW，核电 46,745 MW 一家占了大头，可再生占比 31.9%，碳强度只有 28 g/kWh，净出口 12,290 MW：比利时 3,592 MW、英国 2,996 MW、意大利 1,572 MW、瑞士 1,504 MW、西班牙 1,485 MW、德国 1,253 MW，同时从科西嘉岛进 112 MW。接口里近 49 小时的日前电价序列中，德国最低压到 0.03 欧元/MWh，最高冲到 158.44 欧元/MWh；同一时间挪威 NO2 的最低值是 112.68 欧元/MWh——一个水电大国，在全欧弃风的时候仍然是电价最贵的一档。

站点本身没有多少文字，但有些细节是写在代码里的：跨境的联络线被逐条列出名字、电压等级、回路数和额定容量，比如德国—荷兰的 Wesel–Doetinchem 是 380 kV 交流、双回、2,635 MW、2018 年投运；德法的 Ensdorf–Vigy 是 380 kV 双回、1,790 MW；德法的 ALEGrO 是 320 kV 直流、单回、1,000 MW、90 公里、2020 年投运。

HN 这边，帖子不到 21 小时冲到 807 分、357 条评论。讨论几乎从第一分钟就分成两层：一层在追问这张图的技术可信度，另一层直接掉进了欧洲电力市场二十年的旧账——弃风补贴、核电债务、跨国输电线该由谁买单。

## 讨论焦点

### 一、这张图能信到什么程度

质疑最直接的一条来自 chardz，他先承认估算本身做得漂亮，再指出缺了最关键的一块：

> "The way this is estimating high KV power flows is quite impressive, but I do wonder how informative that can be without knowing outages. Maybe it’s sufficient just to know the general direction of flow, but even then presumably hub level prices will also tell you this<br>Either way very cool stuff" — chardz [c:51107372]
> （它估算高压潮流的方式相当漂亮，但我怀疑在不知道停机情况的前提下，这图能有多大信息量。也许知道潮流的大致方向就够了；但即便如此，大概枢纽层级的电价也能告诉你同样的事。不管怎样，这东西还是酷。）

pyrale 把这个缺口列得更细——他显然懂调度这一行：

> "I&#x27;m assuming a more important requirement would be to know which equipments are down for maintenance, what are the settings on PSTs, predicting reactive power and knowing what reactive compensation equipments are active, etc.<br>But it&#x27;s still good enough to have a big-picture view of a country&#x27;s grid depending on the meteorologic conditions, and where the lines are stretched thin." — pyrale [c:51107943]
> （我猜更重要的前提是知道哪些设备在检修、分接开关在什么档位、要预测无功、还要知道哪些无功补偿设备在运行，等等。不过它仍然足够让你看清一个国家电网的整体面貌：电从哪来、往哪去，以及哪几条线路已经吃紧。）

这两条合起来定义了这类工具的边界：它算的是潮流的方向和量级，不是潮流的成因。停机、检修、分接开关档位、无功补偿状态这些决定真实潮流的变量，在图上都看不见。有人补充了这一点在实际后果里的分量——ahartmetz 讲的是自己的经历：

> "Outages are not common enough to be important for anything except critically important consumers such as hospitals. In Berlin, I&#x27;ve had under 5 minutes in 15 years and in the countryside, about 1-2 hours every 5-10 years." — ahartmetz [c:51107572]
> （停电的罕见程度，已经到了除医院这类关键用户之外不必担心的地步。在柏林，15 年里我经历的时间加起来不到 5 分钟；在乡下，大约每 5 到 10 年有一两个小时。）

而 fuzzy2 的担忧是另一层：这张图画的是最高一级的输电，一旦这一级出问题，范围会非常大。

> "I think this data mostly (only?) shows the highest tier of transmission. According to Wikipedia, the English term is &quot;Super Grid&quot;, but that sounds somewhat misleading to me.<br>Either way: If an outage were to occur on this level, huge swaths of the continent would be going dark. Like the Iberian Peninsula outage a year ago.<br>So basically you can ignore this because it is so infrequent." — fuzzy2 [c:51108064]
> （我觉得这份数据基本上（只？）显示了最高一级的输电。按维基百科的说法，英文里叫「Super Grid」，但这名字有点误导。话说回来：如果这一级真的出故障，大半个欧洲大陆都会黑掉，就像一年前伊比利亚半岛那次停电。所以基本上你可以忽略它，因为这种事太罕见了。）

pyrale 直接反驳了这个推论。欧洲电网是各国电网互联起来的，一国垮掉不会拖着邻居一起垮——2025 年西班牙和意大利的停电就是证据；每一级调度机构都被要求有足够的冗余，能扛住任何单台设备或任何共因故障组合的损失。

> "The European grid is built out of interconnected national grids, so one country&#x27;s grid won&#x27;t collapse its neighbours, as Spain and Italy&#x27;s blackouts showed. Whatever accident should be contained at TSO level.<br>Also, an outage on 400kV lines is not supposed to bring down the grid. Each TSO is supposed to have enough redundancy to lose any equipment, and any two equipments that have a common failure mode." — pyrale [c:51108811]
> （欧洲电网是由各国互联起来的电网构成的，所以一国的电网不会把邻国一起拖垮——西班牙和意大利的停电已经证明了这点。任何事故都应该在调度机构（TSO）这一层被控制住。另外，400kV 线路上的故障按设计就不该拖垮整个电网。每个 TSO 都应该留有足够的冗余，能扛下任何一台设备、或任何两台有共同故障模式的设备的损失。）

### 二、弃风的钱：1.18 GW 的风被按下了暂停键

讨论的第二个转向，是评论区发现这张图能顺手查到弃风数据之后的事。edf13 在英国的页面上看到「Wasted wind」那一栏，当场把数字抄了出来：NESO 当时压住了 1.18 GW 的风电，当天到 16:30 累计弃掉 49.6 GWh，为此向风电场支付了 140 万英镑。

质疑很快得到确认。jayflux 给出的是年度口径：

> "Sadly yes it’s correct, £1.3bn wasted for the whole of 2026 and it can easily be over a million per day. £121.6M wasted for the whole of December (so far).<br>The energy is generated in the North Sea, but demand is at the bottom of the country. It’s paramount we fix this issue just to reduce the amount of curtailment we have, but we are building more wind farms, so things may get worse before they get better." — jayflux [c:51109466]
> （确实是这样：2026 年全年浪费了 13 亿英镑，而且很容易一天就超过一百万；12 月到现在已经浪费了 1.216 亿英镑。能源是在北海那边发出来的，需求却在国土的最南端。我们必须解决这个问题，好把弃风量降下来；但我们还在建更多风电场，所以情况可能会先变得更糟再变好。）

mb5 补上了制度层面的数字：

> "“Balancing costs increased 16% in 2025&#x2F;26 to £3.1 bn. A little under £0.5 bn of that was paid to wind farms to turn down”" — mb5 [c:51107599]
> （「2025/26 年度平衡成本上升了 16%，达到 31 亿英镑。其中接近 5 亿英镑是付给风电场让他们降出力的。」）

真正的机理在 teamonkey 那条长评论里：风电场在容量拍卖里中标，承诺在某个时段以某个价格供电并因此中标，即便输电线送不出去，它也必须被付费；因为电还是需要的，离负荷中心更近的电厂就得被叫起来「turn up」多发电。于是钱付了两遍——一遍给没用上的风，一遍给本该由风顶上来的火电。

> "Not quite. The wind producers have bid in a price auction saying that they can deliver the power for a period of time (hours) for a certain price and have won.<br>However, often wind farms in Scotland are producing the power but the power lines can’t deliver it to London and the South, where there are fewer wind farms. Because the wind farms have legally won the auction and can deliver the power, they must be paid. It is not their fault the grid can’t take their power. Because the power is still needed, power stations closer to the destination need to be paid to “turn up”.<br>Clearly this is dysfunctional. Rightfully, the auction should be regional and not national. There is government opposition to doing this, not least because regional pricing would make power in Scotland much cheaper than power in London.<br>Better grid connections and storage will also solve the problem. They’re in progress but will take years to complete." — teamonkey [c:51108890]
> （不完全是。风电场在价格拍卖里投标，承诺在某个时段（几小时）以某个价格供电，并且中标了。然而苏格兰的风电场常常在发电，输电线却送不到伦敦和英格兰南部——那边风电场更少。既然风电场合法中标、能够供电，它就必须被付费。这不是它的错，是电网吃不下它送来的电。可电还是得有人供，于是离负荷中心更近的电厂就得被付费「多开机」。这显然是不合理的。拍卖本来就该按区域而不是按全国来划分。这一点上存在政府阻力——因为区域定价会让苏格兰的电比伦敦便宜得多。更好的电网连接和储能也能解决问题。这些都在推进，但要花好几年。）

问题的根子是「能源在错的地方」。Havoc 一句话点破：北海上空的风和英格兰南部要的电之间，隔着的是还不够宽的通道。

> "It&#x27;s partially energy in the wrong place. That&#x27;s why we&#x27;re getting at least two fat new cables on the east coast." — Havoc [c:51109450]
> （有一部分原因是能源在错的地方。所以东海岸至少要新增两条粗电缆。）

### 三、西班牙的「便宜」电为什么卖不掉，以及 LCOE 到底是什么

评论区里最热闹的一段，是拿地图上的实时电价去检验「西班牙的电便宜」这个流行说法。kube-system 发现页面上西班牙的电价大约是法国的两倍，于是提出一个在评论区被反复追问的问题：

> "Because my question was about about the wholesale price of electricity.  The webpage right now shows that Spain&#x27;s power is about twice the price of France&#x27;s power.<br>I am failing to see why anyone would prefer to buy Spain&#x27;s &quot;cheap&quot; 19 cent power power over France&#x27;s &quot;expensive&quot; 7 cent power, at the current moment.  The tax money used to construct existing power infrastructure is long gone.  The price anyone pays <i>today</i> is the marginal cost, not LCOE." — kube-system [c:51109626]
> （我问的是批发电价。网页上现在显示西班牙的电价大约是法国的两倍。我实在看不出，为什么在当下会有人宁愿买西班牙「便宜」的 19 分电，而不买法国「贵」的 7 分电。用于建设现有电力基础设施的税早就花完了。今天谁付的钱是边际成本，不是 LCOE。）

fundatus 补的是概念上的修正：

> "Of course solar is cheaper. Also: The &quot;L&quot; in LCOE stands for levelized, since it&#x27;s a lifetime &quot;summary&quot; metric. It doesn&#x27;t go down with age." — fundatus [c:51108638]
> （太阳能当然更便宜。另外：LCOE 里的那个 L 指的是「平准化」，因为它是一个覆盖寿命期的「汇总」指标。它不会随着资产变老而下降。）

pyrale 则把「便宜就会吸引投资」这个推论拆掉：

> "It&#x27;s a bit more complicated than that. LCOE incentivizes producers to publish their marginal cost. That doesn&#x27;t necessarily means that there is an incentive to invest in it. As an extreme example, if the only production means was renewables, publishing one&#x27;s marginal cost would mean that everyone gets paid 0, and building renewables wouldn&#x27;t be profitable.<br>So far it works decently, but once fossil energies get wiped, we&#x27;ll need an alternative source of high marginal costs (e.g. batteries) to keep the system viable.<br>The theory claiming that investments will flow to cheaper production means and lower price over time is also a bit iffy, it relies on a perfect market hypothesis, which they aren&#x27;t. In reality, almost every electricity source requires investment security of some form (government backing, CfDs, etc)." — pyrale [c:51111661]
> （事情比这复杂一些。LCOE 激励的是生产商公布自己的边际成本，这并不等于它就有投资激励。举个极端例子：如果唯一的发电手段就是可再生能源，公布自己的边际成本就意味着所有人在拿 0 的电价，建设可再生能源也就不赚钱了。到目前为止这套机制运转得还不错，但等化石能源被彻底清空之后，我们需要另一种高边际成本的电源（比如电池）来维持系统可行。至于「投资会流向更便宜的发电方式、价格因此下降」这个说法，也有点靠不住——它依赖一个完美市场假设，而现实并不是这样。实际上，几乎每一种电源都需要某种形式的投资保障（政府支持、CfD 之类）。）

LCOE 说的是「造一度电一生摊平多少钱」，而市场出清价说的是「现在最贵的那一度边际电源要多少钱」。今天买电付的是后者；后者可以很低，同时前者的账一分没少。这就是「西班牙电便宜却卖不动」的算术前提。

而卖不动的原因，不在价格，在线。pyaamb 给出的版本在评论区被骂得最惨，也最完整：

> "Spain has tons of cheap solar and wind power, but it can barely get it to the rest of Europe because the power lines connecting it are too few and too weak.<br>France has a lot of nuclear power it sells to neighbours. Cheaper Spanish solar would undercut that, so France has been slow to build new lines.<br>What&#x27;s happening now: After a massive blackout hit Spain and Portugal in April 2025, the EU pushed harder. A new undersea cable is being built to connect Spain and France, and two more lines through the Pyrenees are being fast-tracked. Together they should let Spain send a lot more power to the rest of Europe by around 2027–2028." — pyaamb [c:51106968]
> （西班牙有大量廉价的太阳能和风电，但几乎送不到欧洲其他地方，因为连接它们的输电线太少也太弱。法国有很多核电要卖给邻国。更便宜的西班牙太阳能会冲击它的地位，所以法国在新建线路上动作很慢。眼下正在发生的是：2025 年 4 月西班牙和葡萄牙发生大规模停电之后，欧盟施加了更大压力。一条连接西班牙和法国的新海底电缆正在建设，两条穿越比利牛斯山的新线路也在加快审批。合计起来，到 2027 到 2028 年前后，西班牙应该能向欧洲其他地区送出多得多的电。）

pyrale 对「停电之后欧盟才开始推」这个时间线提出直接反驳，并给出了另一个解释——法国电网的钱来自法国境内售电的税，那么当德国电力公司向西班牙生产商买电时，这些线路该由谁付钱：

> "Another explanation: France&#x27;s power lines are paid for by taxes on electricity sold in France. When German electricity providers buy electricity from Spanish producers, who should pay for those lines exactly?" — pyrale [c:51107610]
> （另一个解释是：法国的输电线是靠法国境内售电的税收来付的。当德国的电力公司向西班牙的发电商买电时，这些线路究竟该由谁买单？）

他紧接着甩下一句更直接的：

> "That&#x27;s bullshit. The interconnexion between France and Spain was started years before Spain&#x27;s outage [1]." — pyrale [c:51107610]
> （这是胡扯。法西互联在西班牙那次停电之前很多年就开始了。[1]）

rassimmoc 的版本更直接，指责法国是为了保住对德国和意大利的核电出口而放慢与西班牙的互联：

> "wrong, france slowed down integration with spain to protect its (nuclear) power exports to germany and italy.<br>absolutely disgusting" — rassimmoc [c:51107933]
> （错了，法国放慢与西班牙的融合，是为了保护它（对德国和意大利）的核电出口。真是恶心。）

这场争吵里唯一有官方文件支撑的一侧来自 natmaka，他引用法国能源监管委员会（CRE）的报告：

> "A report by the CRE (the French Energy Regulatory Commission, which regulates the French electricity and gas markets) states that &quot;the development of new interconnections is contingent upon the completion of cost-benefit analyses demonstrating that the expected gains—for both France and Europe—outweigh the total costs of the infrastructure in question.&quot;" — natmaka [c:51109669]
> （CRE（法国能源监管委员会，负责监管法国电力和天然气市场）的一份报告指出：「新建互联线路的前提，是完成成本效益分析，证明预期收益——对法国和欧洲都是——超过所涉基础设施的全部成本。」）

报告的原文表述也一并贴了出来：

> "French: &quot;Le développement de nouvelles interconnexions est conditionné à la réalisation d’analyses coûts-bénéfices démontrant que les gains attendus, tant pour la France que l’Europe, sont supérieurs aux coûts complets des infrastructures considérées&quot;." — natmaka [c:51109669]
> （法文原文：「新建互联线路的前提，是完成成本效益分析，证明预期收益——无论对法国还是对欧洲——都高于所涉基础设施的全部成本。」）

pyrale 顺着这条线把制度性障碍说清楚了：TSO 的费用由本地区域出，跨区长距离输电要占线路容量、还要承担更高的输电损耗，成本落在本地而收益落在别处，所以 TSO 和它们的监管机构根本没有动力去建这类线路。

> "More generally, that&#x27;s an issue with the current European framework. TSOs are funded by their local area, so long-distance energy transfers that require line capacity and induce higher transit losses create costs without associated benefits means TSOs and their oversight authorities aren&#x27;t really incentivized to do that work. I&#x27;m not sure how exactly the EU could fix this, since they see interconnections as ways to solve market discrepancies, and taxing them would run against that." — pyrale [c:51110546]
> （更一般地说，这是当前欧洲框架的问题。TSO 的费用由本地区域承担，跨区长距离输电要占用线路容量、还会带来更高的输电损耗，成本发生了而收益没有对应，结果就是 TSO 和它们的监管机构根本没有动力去做这件事。我也不确定欧盟该怎么解决——因为在欧盟看来，互联是用来解决市场差价问题的，而对它们征税又与这个目标相抵触。）

地图本身也在替这句话作证：这不是「西班牙发不出去」，是「整个欧洲都不太愿意替别人拉线」。kzrdude 顺手指向另一个方向——瑞典同样在大量出口，此刻就有 5 GW。

> "You can thank Sweden as well, often exporting up to 5 GW, like right now." — kzrdude [c:51107793]
> （也该谢谢瑞典，它经常出口多达 5 GW，比如现在。）

### 四、风到底靠不靠谱：一次四天的 Dunkelflaute 引发的对撞

地图上能读到风电出力，读到的是此刻；评论区争的是另一件事——如果此刻没有风，系统会怎样。

himinlomax 是最强硬的反方：

> "Wind power generates 0 energy when there&#x27;s no wind, which is a very common occurence across the continent.<br>And when there&#x27;s a lot of wind, prices on the European market go to 0 because every wind turbine is running.<br>It&#x27;s not a sustainable energy source if you account for the capital and environment costs. Wind turbines require massive amounts of concrete, produce large amounts of micro-plastic pollution, and require costly grid upgrades that haven&#x27;t been priced in so far." — himinlomax [c:51107300]
> （没风的时候风电出力就是 0，而这在欧洲大陆是相当常见的。而风大的时候，欧洲市场上的价格会掉到 0，因为每台风机都在满发。如果把资本成本和环境成本算进去，它就不是一种可持续的能源。风机需要大量混凝土，会产生大量微塑料污染，还需要昂贵的电网改造，而这些成本到现在都没有被计入价格。）

fuzzy2 从另一个物理角度反驳——风机的叶轮高度越高，「无风」就越罕见：

> "Entirely incorrect. &quot;No wind&quot; might be somewhat common at ground level, but it gets rarer the higher you go. That is why we build wind turbines so tall.<br>Wind energy is the single best renewable energy source. It runs at day, at night, in winter and in summer. There is no equivalent.<br>Of course, it is not constant, so batteries are needed." — fuzzy2 [c:51108185]
> （完全说错了。「没有风」也许在地面附近还算常见，但越往高处越罕见——这就是我们把风机造得那么高的原因。风能是最好的可再生能源。它白天发电、夜晚发电，冬天发电、夏天也发电。没有能替代的。当然，它不是恒定的，所以需要电池。）

natmaka 给出的是地理平滑效应这条主线：大陆尺度上的风场之间相关性足够低，把风电场铺开就能显著压低出力波动。

> "Indeed.<br>According to scientists, wind patterns are sufficiently uncorrelated on a continental scale to reduce the variability in power output from geographically dispersed wind farms." — natmaka [c:51109747]
> （确实。据科学家所说，在大陆尺度上风场的相关程度足够低，因此可以降低地理上分散布局的风电场出力的波动性。）

同一段里他还把这个结论推到了容量规划上：

> "Superimposing the curve representing the total production capacity of all nations onto the curve for their aggregate consumption reveals that periods where total electricity generation is insufficient are both rare and brief.<br>Add storage and clean backup (green H2)..." — natmaka [c:51109747]
> （把所有国家的总发电能力曲线叠加到它们的总消费曲线上，就会看到总发电量不足的时段既罕见又短暂。再加上储能和清洁备用（绿氢）……）

himinlomax 的反击是举实例：12 月 2 日到 6 日西欧出现一次 Dunkelflautte（暗风期），12 月 3 日当天风电容量因子在德国只有 4%、法国 8%、英国 18%、西班牙 5%、荷兰 9%（评论未写明年份）。他随即被指出这是「有记录以来从未发生过」的说法——bryanlarsen 的反驳是，北海信风平静时，巴尔干或西班牙总有风在吹。himinlomax 立刻回了一句更硬的：

> "Here, look for yourself if that&#x27;s never happened, there was a Dunkelflautte episode from Dec 2 to 6 across Western Europe, here&#x27;s the stat for Dec 3:<br>4% capacity production for wind power in Germany" — himinlomax [c:51110491]
> （那你自己看吧，如果这从来没发生过——12 月 2 日到 6 日，西欧出现过一次暗风期（Dunkelflautte）。12 月 3 日当天的数据是：德国风电容量出力占比 4%。）

> "A common occurrence that has never happened ever since widespread computerized weather recording started.   If it&#x27;s calm in the trade winds of the North Sea, it&#x27;s blowing in the Balkans or Spain or ..." — bryanlarsen [c:51110401]
> （这是常见现象，自从计算机气象记录普及以来却一次都没发生过。如果北海的信风平静，巴尔干或者西班牙总有风在吹……）

这段对撞的关键不在谁赢，而在于双方其实指向同一件事：单国看是间歇性，跨大陆看是平滑，而把这两者合起来的正是输电网络——也就是这张地图上那些箭头。地图画的是答案的一半。

### 五、核电站的账单：ARENH、EDF 的债务和「便宜电价的另一面」

风与核的对立把讨论推到了政治经济学。maelito 是法国核电的坚定支持者：

> "Neighbors can thank France. France&#x27;s nuclear is the least dangerous (historically) energy, the best for our climate and biodiversity, and we&#x27;re sending GW all around at the moment.<br>If only nuclear wasn&#x27;t severely hindered by the greens, and renewables by the French right, we would be in a very strong position." — maelito [c:51107767]
> （邻国该谢谢法国。就历史而言，法国核能是危险性最低的能源，对气候和生物多样性也最友好，而且我们现在正把 GW 级的电送向四面八方。要是核能没有被绿党严重阻碍、可再生能源没有法国右翼极力打压，我们本该处在强得多的位置上。）

而在他看来，邻国的抱怨来自一套被称为 merit order 的机制——先出价最低的电源先发，价格由最贵的那台边际机组定：

> "Electricity is sold to highest bidder, EU open market blabla. Where I live, electricity is produced using nuclear and is pretty cheap. Neighbor country decided to get rid of nuclear and focus on wind. When there&#x27;s no wind, my country will sell the electricity to their country, for a price slightly below their backup option (gas).<br>So my cheap nuclear electricy suddenly gets 10 times more expensive when there&#x27;s no wind in another country.<br>Let&#x27;s just say people here are not happy." — tuwtuwtuwtuw [c:51108864]
> （电卖给出价最高者，欧盟开放市场之类的。我住的地方用电是核电发的，很便宜。邻国决定放弃核电、专攻风电。等它没风的时候，我国就把电卖给它，价格比它那套备用方案（火电）略低一点。于是我的便宜核电，在邻国没风的那些日子里，价格突然翻十倍。只能说这里的人不太高兴。）

支持这套机制的人把它说得很优雅，Kampfschnitzel 的总结包括了对核电的隐性补贴：

> "merit order is a pretty elegant system
>  it guarantees that the cheaper to produce energy is always consumed first, which is almost always renewable, so there is incentive to invest in it.<br>price gouging is discouraged because you are not getting paid at all for electricity more expensive than the most expensive one that is still needed to meet demand. ultimately it makes sense to simply sell the electricity for the actual price of production.<br>and your nuclear gets bailed out if there are longer maintenance windows or summer heat forces reactors to reduce power output, just as solar gets bailed out in winter" — Kampfschnitzel [c:51109247]
> （merit order 是个相当优雅的机制。它保证便宜的电永远先被用掉，而便宜的电几乎总是可再生能源，于是就有动力去投资它。哄抬价格受到了抑制，因为比「满足需求所需的最贵那一度」更贵的电，你一分钱也拿不到。最终，按实际发电成本卖电是说得通的。而且遇到较长的检修窗口、或者夏天热得迫使反应堆降功率时，你的核电会被兜住——正如冬天里光伏会被兜住一样。）

rocqua 指出的则是这套机制内生的缺陷：可再生能源只有在还需要至少 10% 火电顶底时才能卖到好价，所以这套制度会把可再生推到很大比例，却总会留下一块「退化的化石残余」——不是因为那样更有效率，而是因为那样对生产商更赚钱。

> "It really disincentives building enough renewables to drop fossil fuel. Because renewable pays best when you need at least 10% of the supply to be gas. This makes it a great system to get to a large portion of renewables, but it makes the system keep a vestigial amount of fossil around. Not because that is more cost-efficient. But because it is more price-efficient for producers.<br>This doesn&#x27;t need to have evil companies deciding intentionally to manipulate prices. All it does is make companies stop investment in renewables early." — rocqua [c:51110797]
> （它确实会让「建够多的可再生能源以便甩掉化石燃料」变得不再有吸引力。因为可再生能源只有在还需要至少 10% 的供电来自燃气的时候才能卖个好价。这让它成为一个把可再生能源推到很大比例的绝好系统，但也让系统始终保留一小块「退化的化石残余」。不是因为那样更有效率，而是因为那样对生产商来说更赚钱。这不需要什么邪恶公司蓄意操纵价格。它只是让公司提前停止投资可再生能源。）

natmaka 和 thatfrenchguy 把法国的账翻了出来。natmaka 认为「便宜」要看总成本而不是电价，并给出 EDF 的负债数据：

> "The determining factor is not the price but the total cost, including public money spent on the electricity system. Massive injections of public money entails high levels of compulsory levies, and consequently low returns on investment... the money goes elsewhere.<br>Take a look at France (electricity: 70% nuclear). EDF (national energy company) has for decades bet heavily on nuclear power and enjoyed a monopoly, and has been consistently propped up by taxpayer money... yet it is riddled with debt (€81,7 billion as of early 2026" — natmaka [c:51109258]
> （起决定作用的不是价格，而是总成本，包括投在电力系统上的公共资金。大规模注入公共资金意味着高额的强制摊派，投资回报率也就低……钱流到别处去了。看看法国（发电量 70% 来自核电）。国家电力公司 EDF 多年来押注核电、享受垄断，一直靠纳税人资金撑着……可它债务缠身（截至 2026 年初为 817 亿欧元。）

thatfrenchguy 从另一侧补上 ARENH 这一笔——强制 EDF 以低价售电的机制每年要花掉几百亿欧元：

> "I mean, it’s propped up by taxpayers because the ARENH that forces it to sell electricity on the cheap to other providers is costing it billions and billions a year (33b in 2023 and 39b in 2024!). Any company would loose money if the government forced it to sell its products at a loss." — thatfrenchguy [c:51109522]
> （它确实是被纳税人撑着的，因为强制它以低价向其他供电商售电的 ARENH，每年要花掉几十亿几十亿欧元（2023 年 330 亿，2024 年 390 亿！）。任何公司被政府强制以亏损价卖自己的产品，都会亏钱。）

而「核便宜」这个前提本身也有保质期。hallgrim 给出的是运行端的事实：

> "And when nuclear goes down, where do you get additional electricity from? In 2026, France lost 14TWh from nuclear downtime.<br>Reliability and flexibility has upsides and downsides." — hallgrim [c:51118022]
> （那核电停下来的时候，额外的电从哪来？2026 年法国因为核电停机损失了 14 TWh。可靠性与灵活性，各有各的代价。）

同一位挪威用户 kvam 提到的是另一种「绿色」账：挪威政府力推用大陆水电给海上油气开采电气化，好让石油变成「碳中和」。

> "Just a heads up from a Norwegian, that one of the biggest political pushes from our government the latest years have been to push for electrifying our oil and gas extraction with electricity from mainland hydro. This despite that being less efficient that flaring and using the gas extracted like they do today, because it would make our oil «carbon neutral». Greenwashing beyond belief." — kvam [c:51107567]
> （作为一个挪威人提醒一句：近年来我们政府最大的政治推动之一，就是用大陆水电给石油和天然气开采电气化。这尽管比现在这样直接放掉、用掉抽出来的气更没效率——因为这样能让我们的石油变成「碳中和」。简直是绿色洗白。）

### 六、慢半拍的电网：一条 2009 年提出、2019 年才满载的海底电缆

整场讨论反复指向同一个结构性事实：欧洲的电网建设速度追不上风光的建设速度。masklinn 用一条海底直流电缆的完整时间线做了注脚：

> "Yeah historically links between england and scotland were built to support scotland with english plants, so there were two relatively large (400kV double-circuit) overland AC links (east coast and west coast corridors), however the build-up of wind in Scotland and demand in england have way overgrown those two links. So new links have been built (Western HVDC Link) and are being proposed &#x2F; built (EGL 1-6, a third overland AC, Peterhead–Merseyside HVDC) to handle the shifted production&#x2F;consumption patterns.<br>But planning, funding, and building (and nimbys for overland) takes time. The Western HVDC Link was originally proposed in 2009, approved in 2012 after several consultations, constructions started in 2013 with a planned service start in 2015, and it only opened at reduced capacity in 2017 reaching full capacity in 2019." — masklinn [c:51108253]
> （历史上，英格兰和苏格兰之间的联络线本来是为了让苏格兰的电站给英格兰供电而建的，所以有两条（相对）大的 400kV 双回陆上交流线路（东海岸和西海岸走廊）。但苏格兰风电的兴建和英格兰的用电增长，已经远远超出这两条线路的承载能力。所以新的联络线已经建成（Western HVDC Link），也正在提议/建设中（EGL 1-6，第三条陆上交流线，Peterhead–Merseyside HVDC），以应对生产与消费格局的转移。但规划、融资和建设（还有陆上线路的邻避）都要花时间。Western HVDC Link 最早在 2009 年提出，2012 年在几轮咨询后获批，2013 年开工，原计划 2015 年投运，实际 2017 年降容量投运，2019 年才达到满容量。）

十年提出到满容量，中间还有一次降容量投运。对照地图上那些箭头——每一根都对应一段这样的周期，也对应一段「电在错的地方」的时间。

### 七、作者本人下场：380 还是 400

讨论末尾，站点作者 remcovm 自己出现了，一句话交代了站名来历：

> "Dev here - actually Dutch, and 380kv because the 400kv domain was already taken :)" — remcovm [c:51109998]
> （作者在此——其实是荷兰人。之所以叫 380kv，是因为 400kv 这个域名已经被人占了 :)

此前 kuerbel 猜作者是德国人，理由是德国至今把这一级电网叫 380 kV 电网，而法国叫 400 kV，德国的电网实际运行在 380 到 420 kV 之间：

> "I guess the dev is German, in germany it&#x27;s still called the 380 kV grid. E.g. France calls it 400 kV. Germany&#x27;s grid can operate between 380 and 420 kV though. It&#x27;s just for historical reasons." — kuerbel [c:51107786]
> （我猜作者是德国人，因为在德国这一级至今还叫 380 kV 电网，比如法国叫 400 kV。德国的电网实际可以运行在 380 到 420 kV 之间。这只是历史原因。）

pyrale 则确认德国实际运行点更靠近 420 kV 一侧。这个「380」因此既是一个电压等级，也是一个域名。

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 数据估算做得漂亮，但缺停机信息 | chardz | 潮流方向可信，成因不可见 |
| 缺检修、无功、档位信息，但仍能看大势 | pyrale | 大局图够用，别当调度依据 |
| 停电罕见，不必过度担心 | ahartmetz | 柏林 15 年不到 5 分钟 |
| 一国出事不会拖垮邻国 | pyrale | 欧洲电网按 TSO 边界兜冗余 |
| 弃风代价被低估 | jayflux | 2026 年英国浪费 13 亿英镑 |
| 平衡成本 31 亿英镑，5 亿付给风电场降出力 | mb5 | 制度性数字 |
| 根子是能源在错的地方 | Havoc | 所以要修东海岸的海缆 |
| 拍卖应按区域而非全国划分 | teamonkey | 苏格兰的风送不到伦敦 |
| 实时电价显示西班牙电是法国的两倍 | kube-system | 便宜的是 LCOE，不是今天的价格 |
| LCOE 不随资产年龄下降 | fundatus | 摊平的是一生，不是当下 |
| LCOE 高不等于有投资激励 | pyrale | 全绿电的世界里边际成本全为零 |
| 西班牙的电送不出去，线太少太弱 | pyaamb | 法国不愿为西班牙加线 |
| 法西互联早于 2025 年停电就开始了 | pyrale | 时间线说法不成立 |
| 法国为保核电出口放慢与西班牙互联 | rassimmoc | 保护的是对德对意出口 |
| 新互联须先过成本效益分析 | natmaka | 法国能源监管委员会 CRE 的说法 |
| TSO 费用由本地承担，没有动机修跨境线 | pyrale | 成本在本地、收益在别处 |
| 瑞典同样在大量出口 | kzrdude | 此刻约 5 GW |
| 风在无风时输出为零 | himinlomax | 不可持续的能源 |
| 无风只是贴地现象，越高越罕见 | fuzzy2 | 所以风机越造越高 |
| 大陆尺度上风场相关性足够低 | natmaka | 地理分散可以平滑波动 |
| 反高压脊可致全欧停风 | himinlomax | 12 月 2 日至 6 日（评论未注明年份） |
| 从未有记录以来全欧同时无风 | bryanlarsen | 北海平静时巴尔干在吹 |
| 法国核电最不该被指摘 | maelito | 邻国该感谢法国 |
| merit order 让便宜的核电被邻国拖贵十倍 | tuwtuwtuwtuw | 邻国弃风时它成了高价出口 |
| merit order 优雅且能抑制哄抬 | Kampfschnitzel | 核电和光伏各有各的兜底 |
| merit order 会留下残余化石燃料 | rocqua | 不是效率问题，是价格效率问题 |
| 便宜的真正口径是总成本 | natmaka | EDF 负债 817 亿欧元 |
| ARENH 每年让 EDF 让出数百亿 | thatfrenchguy | 2023 年 330 亿、2024 年 390 亿 |
| 核电停机才是真问题 | hallgrim | 2026 年法国损失 14 TWh |
| 挪威油田电气化是绿色洗白 | kvam | 比直接放掉气还低效 |
| 电网建设周期以十年计 | masklinn | 西方案 link 从 2009 年提案到 2019 年满载 |
| 作者是荷兰人，380 只是域名被占了 | remcovm | 400kV 域名已有人注册 |

## 总体情绪

这张地图最让人吃惊的地方，是它把一件一直很抽象的事情变成了可读的图形：电不是发出来就完事了，它要在某一个具体的时刻、沿着某一条具体的高压线、以某个具体的方向流动。评论区里的人对着这张图说话的方式因此变了——他们不再讨论「可再生能源好不好」，而是开始讨论「弃掉 1.18 GW 的风要花 140 万英镑，那么这条线该由谁付钱」。

但讨论在往深处走的同时，也暴露了这张图的无能为力。它能告诉你此刻电往哪流，却不能告诉你为什么流、因为哪台机组坏了、因为哪个分接开关在什么档位。工具把问题摆到人面前，然后人就用各自的知识填补它留下的空白——有电网调度经验的、有能源市场经验的、有住在瑞典或西班牙的、有在挪威海边看着油气平台的。这些背景差异最后变成了真正的分歧：法国是否在用互联线路保护自己的核电出口，欧洲的风资源是不是被政治想象过度了，merit order 到底是在激励投资还是在拖延化石退场。

有意思的是，这些分歧几乎都落在同一个结构上：欧洲的电价由最贵的那台边际机组定，而欧洲的电网按国家分片、每片按本地利益结算。跨境送电对输电方是纯成本，对本地用户是纯好处——这正是 TSO 没有动力修线、邻国不愿意给西班牙多拉一根电缆、而瑞典和挪威宁愿把电卖给海峡对岸高价市场的根本原因。这张地图上那一根根箭头，画的不是电力的地理，是欧洲各国之间还没对齐的账。

至于「380」这个数字，作者的解释只有一句：400kV 的域名已经被人占了。技术上讲得通——德国的电网确实运行在 380 到 420 kV 之间。但更有意思的是，一个把欧洲电网画出来的人，最终给自己站的电压等级选了一个历史遗留的、有点任性的名字。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Europe's Electricity, Live（HN 主帖，807 分 / 357 条评论） | <https://news.ycombinator.com/item?id=51106419> |
| 2 | 380kv.eu 首页（欧洲电网实时地图入口） | <https://380kv.eu/> |
| 3 | de.380kv.eu（德国实时页，本文数据抓取来源之一） | <https://de.380kv.eu/> |
| 4 | fr.380kv.eu（法国实时页，本文数据抓取来源之一） | <https://fr.380kv.eu/> |
| 5 | fiftyhertz.uk（英国站点，主页「Not ours, but worth a look」所链接） | <https://fiftyhertz.uk> |
| 6 | ENTSO-E Transparency Platform（站点主数据源） | <https://transparency.entsoe.eu/> |
| 7 | Balancing Act, part 2: Outturn（NESO 平衡成本数据，评论者 mb5 引用） | <https://www.neso.energy/news/balancing-act-part-2-outturn> |
| 8 | electricitymaps（评论者推荐的同类工具，弃风数据出处） | <https://app.electricitymaps.com/map/fifteen_minutes> |
| 9 | CRE — Rapport sur l'économie du système électrique français hexagonal（法国能源监管委员会报告） | <https://www.cre.fr/actualites/toute-lactualite/la-cre-presente-son-rapport-sur-leconomie-du-systeme-electrique-francais-hexagonal.html> |
| 10 | EDF 2025 年度业绩新闻稿（natmaka 引用的负债数据来源） | <https://www.edf.fr/groupe-edf/espaces-dedies/journalistes/tous-les-communiques-de-presse/resultats-annuels-2025> |
| 11 | Our World in Data：发电结构（瑞典 2001 与当前的对比） | <https://ourworldindata.org/grapher/electricity-fossil-renewables-nuclear-line?time=2001..latest&country=~SWE> |
| 12 | Nature Climate Change Vol. 16, Issue 3（bryanlarsen 引用的风场相关性研究） | <https://www.nature.com/nclimate/volumes/16/issues/3> |
| 13 | European cooperation could provide more stable wind（Imperial College，natmaka 引用） | <https://imperial.ac.uk/news/180592/european-cooperation-could-provide-more-stable/> |
| 14 | Eastern Green Links（东海岸新海缆，Havoc 引用） | <https://en.wikipedia.org/wiki/Eastern_Green_Links> |
| 15 | Interconnexion électrique France-Espagne, golfe de Gascogne（法西互联，pyrale 引用） | <https://fr.wikipedia.org/wiki/Interconnexion_%C3%A9lectrique_France-Espagne_golfe_de_Gascogne> |
| 16 | wind.axle.energy（英国风电实时数据，jayflux 引用） | <https://wind.axle.energy/> |
| 17 | renewables-map.robinhawkes.com（评论者推荐的同类地图） | <https://renewables-map.robinhawkes.com/> |
| 18 | grid.iamkate.com（评论者推荐的电网可视化工具） | <https://grid.iamkate.com/> |

<div class="disclaimer">

本摘要基于 HN 归档评论与站点公开数据整理（主帖归档时 807 分 / 357 条评论，归档入库 110 条，来自 65 个不同账号，评论时间 2026-12-29 17:15 至 2026-12-30 12:25 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取段落均为归档评论中的连续片段，首尾空白已去除，归档中的 `<p>` 分段以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

主帖外链正文抓取失败（站点为前端渲染，渲染后正文为空），原文概要中的站点结构、国家覆盖、数据来源、互联线路参数与实时数值，均为本文在 2026-12-30 13:54 UTC 直接访问站点 HTML 与其 `/api/snapshot`、`/api/status` 接口所取，为该时刻的实时值，随后会随电网运行而变化；其中德国的发电结构、负荷、净进口与各断面潮流，法国的发电结构、负荷、净出口与各断面潮流，各区日前电价区间与频率值，均以本文抓取时刻的接口返回为准，本文未对后续时刻做追踪，也未对 ENTSO-E、SMARD、JAO 等上游原始数据逐条复算。

归档评论的分数字段均为 0（Algolia 与 Firebase 接口均不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。文中涉及的具体金额与统计（英国弃风 £1.3bn 与 12 月 £121.6M、平衡成本 £3.1bn 与其中 £0.5bn、EDF 负债 €81.7 billion、ARENH 33b/39b、12 月 3 日各国风电容量因子（评论未注明年份）、2026 年法国损失 14 TWh、西方案 link 时间线）均出自对应评论者的说法，本站未向 NESO、EDF、CRE 等机构独立核实；西班牙与法国实时电价（19 分与 7 分）为评论者发帖当时页面读数，与本文抓取时刻的数值不同。

个别评论包含与本文主题无关的地缘政治段落，未纳入引述；引文一律以连续片段截取，未作改写。

本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
