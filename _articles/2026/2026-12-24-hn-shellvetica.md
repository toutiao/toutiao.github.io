---
layout: post
title: >-
  Shellvetica：把一台 Unix 终端装进 .ttf 字体文件
date: 2026-12-24
hn_id: 51025885
categories: [articles]
excerpt: >-
  一个字体文件里跑起 shell：4.5 万个隐形字形存状态，1.4 万条替换规则执行命令。Shellvetica 把字体塑形引擎当成了 CPU。
tagline: >-
  字体文件启动 shell：这大概是 Unix 史上最少 fork 的终端。
---

> 来源：HN 讨论主帖 [Shellvetica](https://news.ycombinator.com/item?id=51025885)（303 分 / 66 条评论，2026-12-23 17:13 UTC 上线），外链为作者 Nolen（eieio.games）的项目主页 [eieio.games/shellvetica](https://eieio.games/shellvetica/)。本篇为单帖模式，候选池中无同主题的其它高分帖。
>
> 归档快照：主帖与评论于 2026-12-23 18:46 UTC 入库，入库 66 条评论（原始 66 条，全量），最后一条落在 2026-12-23 18:45。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 12 月 23 日，美国独立开发者 Nolen（eieio.games）放出一个叫 Shellvetica 的东西。官网只有一句话定义：「a modern, portable, Unix-like operating system that runs in a font using TrueType shaping」——一个跑在字体里的现代、可移植、类 Unix 操作系统。发布物是一个字体文件 `Shellvetica.ttf` 加一份 OFL 授权协议，页面上没有一行 JavaScript。演示视频里，这台终端跑在 Apple 的 Pages 文稿应用里；HN 上它拿到 303 分、66 条评论。

用起来的规则只有一条要记住：`$ ` 后面接命令，回车不能按，换行要敲空格加反斜杠（` \`）。官网写得很直接：「Using enter directly does not work. Do not press enter.」会话超过 20 行会因为文本编辑器的限制而耗尽内存。内置命令覆盖 `cut`、`grep` 这类基础数据处理，以及 `ed` 这个标准 Unix 编辑器，并且遵守 Unix 的文件与目录权限约定。

真实能力清单藏在 `man shellvetica` 里。据评论区实测，它支持重定向、退出码、通配符、变量、命令替换、算术表达式和花括号展开。字形取自 Wei Huang 的 Fragment Mono。多数现代浏览器里能跑，但作者提醒苹果的新 Safari 可能吃力；Windows 这类非 Unix 宿主上，部分特性可能失效。

机制上的关键数字由作者本人在评论里给出：约 4.5 万个隐形字形用来跨最多 20 轮替换存储状态，Chrome 支持约 1.6 万条替换规则、目前用了约 1.4 万条。之所以必须一行到底，是因为回车会打断整串文本的塑形过程。

## 讨论焦点

### 一、塑形引擎怎么就变成了 CPU

先是一段教科书式的概括。

> "Short version: Fonts can change their appearance depending on which characters appear in sequence in the text (think ligatures, e.g. “fi” could be made to appear like the ligature “ﬁ”). The logic for that in TrueType fonts is Turing-complete. This font makes character combinations that correspond to shell commands appear like those shell commands plus their terminal output." — layer8 [c:51026983]
> （译文：一句话版本：字体会根据文本中字符出现的先后顺序改变自己的外观（想想连字，比如「fi」可以被渲染成「ﬁ」这个连字）。TrueType 字体里驱动这套逻辑的机制是图灵完备的。这个字体让对应 shell 命令的字符组合，看起来就像那些命令本身加上它们的终端输出。）

紧接着有人把机制拆得更细。

> "It&#x27;s OpenType GSUB contextual substitution tables (not actual scripting, just a giant state machine disguised as ligatures). The font shaper (HarfBuzz &#x2F; CoreText) basically runs a string-rewriting loop over the glyph stream so you can encode registers, tape state, and transitions as thousands of glyph substitution rules, which is also why you have to type space + backslash instead of hitting enter (a real newline splits the shaping run and wipes the state machine).<br>Honestly the wildest part is that font parsers live inside basically every browser, PDF viewer, and OS text stack on earth and we&#x27;re casually shipping Unix with ed inside a .ttf file, which explains why font-shaping CVEs keep showing up every couple years lmao." — modelwarden [c:51026142]
> （译文：这是 OpenType GSUB 上下文替换表（不是真正的脚本，只是伪装成连字的一台巨型状态机）。字体塑形引擎（HarfBuzz / CoreText）本质上是在字形流上跑一个字符串重写循环，于是你就能把寄存器、纸带状态和状态转移编码成成千上万条字形替换规则——这也正是为什么你必须输入空格加反斜杠而不能敲回车（真换行会把塑形轮次切断，状态机随之清零）。<br>说实话最离谱的部分是，字体解析器基本活在地球上每一个浏览器、PDF 阅读器和操作系统文本栈里，而我们就这么随手把一台带 `ed` 的 Unix 塞进了一个 `.ttf` 文件里——这大概也解释了为什么字体塑形的 CVE 隔几年就会冒出来一个。）

真正打开过字体文件的人，给出了实物层面的解释。

> "I don&#x27;t think it does. Peeking into the font, I believe it&#x27;s a LOT of calt (contextual alternate) substitutions, including with invisible glyphs used to store state. ~The effect is very convincing!~ (edit: &quot;effect&quot; is probably the wrong word here since it&#x27;s real - this is more like Teller on magic: &quot;Sometimes magic is just someone spending more time on something than anyone else might reasonably expect&quot;)" — bobbiechen [c:51026787]
> （译文：我觉得不是。往字体里瞄了一眼，我判断它绝大部分是 `calt`（上下文替换）规则，还包括用隐形字形来存状态。~效果相当有说服力！~（编辑：「效果」这个词用得不太准，因为它是真能跑的——这更像 Teller 谈魔术时的那句：有时候魔术只是某个人在一件事上花的时间，比别人合理预期的时间要多得多））

而字体专家的提醒是：这事不新鲜，只是换了条路。

> "TrueType fonts have absolutely allowed scripting since forever, to guide hinting (as in, making vector fonts look good at small sized when rasterized to a pixel grid). But this one appears to work based on OpenType text shaping features [1]." — Sharlin [c:51026770]
> （译文：TrueType 字体一直都允许某种意义上的脚本，用来指导 hinting（也就是让矢量字体在栅格化到像素网格时，小字号下依然好看）。但这一个看起来是基于 OpenType 的文本塑形特性实现的。）

历史上也有人做过同类的事，只是规模小得多。

> "On a closer read, it turns out that&#x27;s false - the designer of Fontemon just chose to implement a finite state machine, rather than a Turing complete language." — don-code [c:51026636]
> （译文：仔细再读一遍，我之前的说法其实不成立——Fontemon 的设计者只是选择实现一台有限状态机，而不是一门图灵完备的语言。）

作者本人最后出面，给出的规模数字比任何猜测都具体。

> "finished this at 6 am and then had to head to the airport, proper writeup when I&#x27;m awake and done traveling lol<br>but yeah i wouldn&#x27;t really call it scripting, more of a finite state machine. I&#x27;m using ~45k invisible glyphs to store state across (up to) 20 passes where you can say &quot;given text like this, replace it with that.&quot; Chrome supports ~16k different replacement rules and I&#x27;m using ~14k of them right now.<br>you have to type &quot; \&quot; instead of enter because this all only works if the entire string of text is on one line, which enter breaks. We make the extra lines using the same stuff that fonts use to let you place accents wherever." — eieio [c:51027021]
> （译文：凌晨六点做完这个，然后就得赶去机场，等我醒着并且旅完行再写正式的技术说明，哈哈。<br>不过严格说，我不会把它叫作脚本，更像是一台有限状态机。我用了大约 4.5 万个隐形字形来跨最多 20 轮替换存状态，每轮可以做「给定这样的文本，把它替换成那样」的事。Chrome 支持大约 1.6 万条不同的替换规则，我目前用了其中约 1.4 万条。<br>你必须输入「\ 」而不是回车，因为整套东西只在整串文本保持在一行时才成立，而回车会破坏这一点。额外的那些行，我们用字体本来用来在任意位置放置重音的那套机制来做。）

把两边的说法拼起来，这套系统的轮廓就清楚了：字体塑形引擎提供的是「对整串字符做上下文替换」这一个原语，作者用隐形字形当寄存器、用成千上万条替换规则当状态转移表，硬生生在一台没有任何执行环境的字形表里搭出了一台终端。难点不在「能不能做到」，而在「一台只有 1.6 万条替换规则预算的机器，怎么塞下一整套 Unix」——所以 `man shellvetica` 里那份命令清单，本身就是一份相当克制的成果。

### 二、「别按回车」：整件作品的入场券是一条反直觉规则

规则的反直觉程度，一问一答就完全暴露了。

> "what browser &#x2F; os? are you hitting enter (don’t do that) or are you using backslash space “\ “ for newlines?<br>it tracks state by faking newlines using backslash space so all text is on the same line and rerun on every keystroke. it works for me everywhere I’ve tested it." — eieio [c:51026580]
> （译文：用的哪个浏览器 / 操作系统？你按回车了吗（别按），还是用「空格加反斜杠」来换行？<br>它用「空格加反斜杠」伪造换行，这样所有文本始终在同一行里，每次击键都会重跑一遍。我测试过的所有环境都能跑。）

新人最容易在这里踩坑，当场就有人以为自己发现了 bug。

> "I was wondering how it tracked state in the demo video when it wrote to example.txt, but it doesn&#x27;t seem to work in the interactive browser demo:<br><pre><code>    $ echo hi &gt; example.txt<br>    <br>    $ cat example.txt<br>    cat: example.txt: No such file or directory<br></code></pre><br>EDIT: ah, I missed the note about not using normal newlines.  One liners work fine.  Impressive!<br><pre><code>    $ echo hi &gt; art&#x2F;example.txt; cd art; cat example.txt</code></pre>" — pimlottc [c:51026499]
> （译文：我一直好奇演示视频里它是怎么在写入 `example.txt` 的，但在浏览器里的交互 demo 里似乎不工作：<br>`$ echo hi > example.txt`<br>`$ cat example.txt`<br>`cat: example.txt: No such file or directory`<br>编辑：啊，我漏看了「不要用普通换行」那条说明。单行命令是能跑的。厉害！<br>`$ echo hi > art/example.txt; cd art; cat example.txt`）

理解了这个机制之后，会发现它比想象中更聪明。

> "You can write<br><pre><code>  echo foo &gt; bla.txt \<br><br>  ls bla.txt \<br><br>  cat bla.txt \<br></code></pre><br>Which outputs &quot;foo&quot; on the last line.<br>Then you can go back up and change the foo (in echo foo) to foooo and the last line will immediately update as well.<br>It&#x27;s a functional, reactive data model which pretends to be a shell. That&#x27;s pretty cool!" — xg15 [c:51027134]
> （译文：你可以这样写：<br>　`echo foo > bla.txt \`<br>　`ls bla.txt \`<br>　`cat bla.txt \`<br>最后一行会输出「foo」。<br>然后你回到上面，把 `echo foo` 里的 foo 改成 foooo，最后一行会立刻跟着更新。<br>这是一个伪装成 shell 的函数式、响应式数据模型。挺酷的。）

所以「响应式」不是修辞：改前面一行，后面三行的输出当场重算。这与传统 shell 的「一次执行、一次落盘」是两种语义。更让人意外的是，它居然还实现了多到能查手册的语法。

> "`man shellvetica` gives more info about shell syntax that&#x27;s supported, which includes redirection, exit codes, wildcards, variables, command substitution, arithmetic expressions and brace expansion.  Very impressive!" — pimlottc [c:51026808]
> （译文：`man shellvetica` 能给出更多细节，包括支持哪些 shell 语法：有重定向、退出码、通配符、变量、命令替换、算术表达式和花括号展开。非常厉害。）

反过来看，这条限制也是这套设计的天花板：整台机器只认「一行文本」，20 行以外会因为编辑器限制而耗尽内存。它不是把终端搬进字体，而是把终端压缩进一行。

### 三、它到底能不能攻击你的机器

最先跳出来的是最朴素的担忧。

> "So, theoretically, someone could put out another font that deletes or changes directories when the unsuspecting user types &quot;hello&quot; or other arbitrary text?" — treetalker [c:51026674]
> （译文：所以理论上，可以有人再发一款字体，让毫不知情的用户输入「hello」或其它任意文本时，字体就删掉或改动目录？）

> "Great. Another way malware writers can pwn your machine.<br>What could possibly go wrong?" — rvz [c:51026606]
> （译文：好极了。恶意软件作者又多了一条拿下你机器的路。<br>还能出什么问题呢？）

字体引擎本身的历史包袱被翻了出来。

> "TTF engines already had enough RCEs over the years..." — matsz [c:51026566]
> （译文：这些年来，TTF 引擎身上的 RCE 早就够多了……）

反对的一方给出的理由是：字体层根本够不到操作系统。

> "No because it&#x27;s just a simulation, the files are &quot;in memory&quot;. Fonts are not so crazy that you can run OS commands natively.<br>Also, it doesn&#x27;t depend on the user typing anything. You can set content body to shell commands set to this font, and it&#x27;ll &quot;render&quot; as the terminal with outputs." — BoppreH [c:51026690]
> （译文：不会，因为那只是一场模拟，文件都在「内存里」。字体还没疯到能原生执行操作系统命令的程度。<br>另外，它也不依赖用户输入什么。你可以把正文内容设成用这个字体排版的 shell 命令，它就会「渲染」成终端连同输出。）

> "No, it only has access to files in an imaginary sandbox, it can&#x27;t affect real files" — pimlottc [c:51026698]
> （译文：不会，它只能访问一个想象中的沙箱里的文件，碰不到真实文件。）

而把攻击面讲得最细的一条，把「字体解析器无处不在」这件事翻了出来。

> "But more seriously I struggle to imagine a scenario where this would be useful for an attacker. It&#x27;s a presentation layer thing, you would have to use side channels like timing, rendered text width or a screenshot to even exfiltrate the output of this font. Or instruct a victim to do something depending on the text they provided?" — neuroticnews25 [c:51027086]
> （译文：不过认真讲，我很难想象这对攻击者有什么实际用处。这是个展示层的东西，想把字体的输出外传，你得动用时序、渲染文本宽度或者截图这类侧信道。或者，让受害者根据他提供的文本去做某件事？）

还有一条把「恐怖感」落在了日常习惯上。

> "As a long time bash&#x2F;zsh user, the idea that my shell can predict and pre-run commands on my behalf is terrifying." — m348e912 [c:51026830]
> （译文：作为一个长期用 bash / zsh 的人，「我的 shell 能替我预判并预先执行命令」这个想法相当吓人。）

这场的共识大致落在：字体是渲染层，不是执行环境；Shellvetica 自己也明说是「在内存里的模拟」。但值得注意的是，modelwarden 那条评论指出的另一层——字体解析器活在每个浏览器、PDF 阅读器和 OS 文本栈里，而字体塑形相关的 CVE 隔几年就冒一个。真正值得警惕的不是这个玩具项目，而是「把执行语义塞进渲染层」这条路本身有人已经走通了。

### 四、下一步：doom.ttf、jslinux，与被主动放弃的 WASM

想象力在评论区一路往上跑。

> "What the ... what? This is so über next level.<br>And it.. actually works (I&#x27;ve played with it).<br>Wow. Hats off! What next... doom.ttf? ;-)" — aishli [c:51026342]
> （译文：什么……什么？这也太超次元了。<br>而且它……是真的能跑（我玩过了）。<br>哇，服了。下一步是什么……doom.ttf？;-））

> "Bring on Doom running in a font!" — don-code [c:51026636]
> （译文：让 Doom 跑进字体里吧！）

也有人想把整台 Linux 都搬进来。

> "Any chance something like this could be used to emulate Linux (ala jslinux[1])?" — pmoriarty [c:51027078]
> （译文：这种东西有没有可能被用来模拟一整台 Linux（就像 jslinux 那样）？）

作者自己其实已经把最省事的路子让开了——浏览器里确实有实验性的 HarfBuzz 塑形机制可以直接跑 WASM。

> "there is some kind of experimental harfbuzz font shaping thing that you can do in browsers that lets you use wasm but I opted to not use that because it&#x27;s clearly cheating" — eieio [c:51027021]
> （译文：浏览器里确实有一种实验性的 harfbuzz 字体塑形机制，可以直接用 wasm，但我没用，因为那显然是作弊。）

> "yeah bro using wasm would have taken this whole thing too far" — samwho [c:51027069]
> （译文：对，兄弟，用 wasm 就把这事推得太远了。）

这个「主动放弃」是整件作品最有分寸的地方：WASM 能让工作量大到失去意义，而 GSUB 替换表恰好卡在 1.6 万条规则这个上限附近——它是笨办法，但也只有笨办法才能让一台终端真的待在字形表里。

### 五、评论区的一百种反应

装成系统字体，成了很多人的第一反应。

> "Installing this as a system font should be fun." — layer8 [c:51026897]
> （译文：把这东西装成系统字体应该挺有意思。）

> "Getting to the top of the HN front page." — layer8 [c:51026950]
> （译文：正在冲 HN 首页。）

也有人顺手认出了作者是谁。

> "Nice, didn&#x27;t realise the one million checkboxes and million chess games was made by the same person" — nasretdinov [c:51026700]
> （译文：有意思，我之前没意识到「一百万个复选框」和「百万格国际象棋」是同一个人做的。）

而质疑「这到底算不算操作系统」的，显然是另一种情绪。

> "How on eath does this work? It&#x27;s not really an OS, I&#x27;m assuming, just a simulation of one in a font...." — fortran77 [c:51027042]
> （译文：这到底是怎么做到的？我猜它其实不算操作系统，只是字体里的一场模拟罢了……）

> "I&#x27;m sorry, WHAT" — cromka [c:51026324]
> （译文：我抱歉，什么？）

> "Segmentation font :)" — brunesto [c:51026140]
> （译文：段错误字体 :)）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|------|------|-------|
| 塑形引擎就是 CPU | layer8 | TrueType 连字替换的逻辑本身是图灵完备的 |
| 机制是 GSUB 状态机 | modelwarden | 上千条替换规则加隐形字形，就是一台伪装成连字的状态机 |
| 拆过字体才敢说 | bobbiechen | 全是 `calt` 上下文替换，隐形字形用来存状态 |
| 别把它叫脚本 | Sharlin | TrueType 一直在做 hinting，这次用的是 OpenType 塑形特性 |
| 字体早就能跑状态机 | don-code | Fontemon 的作者只是自己选了有限状态机 |
| 作者自述规模 | eieio | 4.5 万隐形字形、1.4 万条替换规则、最多 20 轮 |
| 只是内存里的模拟 | BoppreH | 文件都在内存里，字体不会原生跑 OS 命令 |
| 只能碰想象沙箱 | pimlottc | 影响不了真实文件 |
| 攻击者无从下手 | neuroticnews25 | 要外传输出得靠时序、文本宽度或截图这类侧信道 |
| 字体引擎本就是攻击面 | matsz | TTF 引擎这些年的 RCE 早就够多了 |
| 多一条 pwn 路径 | rvz | 恶意软件作者又多了一个入口 |
| shell 会预执行命令 | m348e912 | 作为 bash / zsh 老用户，这个想法很吓人 |
| 敢想下一步 | aishli | 「下一步是什么……doom.ttf？」 |
| 连 Linux 也想模拟 | pmoriarty | 能不能顺便造一台 jslinux |
| WASM 属于作弊 | eieio / samwho | 浏览器里能跑 wasm，但作者主动没用 |
| 装成系统字体 | layer8 | 「装成系统字体应该挺有意思」 |
| 这甚至不算 OS | fortran77 | 「我猜它只是字体里的一场模拟」 |

## 总体情绪

这场讨论从头到尾没有变成安全审计大会，也没有变成可复用性讨论，绝大多数评论者的状态是「不明所以但很快乐」——一位评论者说「我抱歉，什么？」，另一位说「段错误字体 :)」，还有人直接给作者颁了「帽子敬礼」。真正被追问的只有两个问题：这东西怎么做到的，以及它会不会顺手搞坏我的机器。前一个问题在作者给出「4.5 万个隐形字形、1.4 万条替换规则、最多 20 轮」之后基本封口；后一个问题则在「字体只是渲染层、Shellvetica 是内存里的模拟」这个答案面前散了场。

真正被反复咀嚼的，是那条入场券式的限制：不能按回车。换行要靠空格加反斜杠伪造，整台机器只认一行文本，20 行以外会因编辑器限制而耗尽内存。也正是这个限制，让「改一行、后面三行当场重算」的响应式行为成了整件作品里最不像「模拟」的部分。

所以讨论最终落点很轻：把它装成系统字体试试。Unix 用了半个世纪把终端塞进每一个编辑器，这一次有人反过来把终端塞回了一个字体文件——而它真的能 `grep`、能 `ed`、还遵守目录权限。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Shellvetica（主帖，303 分 / 66 条评论） | <https://news.ycombinator.com/item?id=51025885> |
| 2 | Shellvetica 项目主页（外链正文） | <https://eieio.games/shellvetica/> |
| 3 | Shellvetica 字体文件（OFL 授权） | <https://eieio.games/shellvetica/Shellvetica.ttf> |
| 4 | Shellvetica 许可证 OFL.txt | <https://eieio.games/shellvetica/OFL.txt> |
| 5 | HarfBuzz：为什么需要塑形引擎（Sharlin 引用） | <https://harfbuzz.github.io/why-do-i-need-a-shaping-engine.html> |
| 6 | Fontemon 实现记录（don-code 引用） | <https://github.com/mmulet/code-relay/blob/main/markdown/HowIDidIt.md> |
| 7 | jamaican-font（bobbiechen 的 cursed font 项目） | <https://bobbiec.github.io/jamaican-font.html> |
| 8 | jslinux（pmoriarty 引用） | <https://bellard.org/jslinux/> |

<div class="disclaimer">

本摘要基于 HN 归档评论整理（主帖 303 分 / 66 条评论，2026-12-23 18:46 UTC 入库 66 条全量，最后一条评论落在 2026-12-23 18:45）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，归档中的 `<p>` 分段与原始换行以 `<br>` 呈现，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

文中关于 Shellvetica 的功能清单（`man shellvetica` 支持重定向、退出码、通配符、变量、命令替换、算术表达式与花括号展开）与实现细节（约 4.5 万个隐形字形、最多 20 轮替换、Chrome 约 1.6 万条替换规则上限中用了约 1.4 万条）来自主帖正文与作者 eieio 在评论区的说明，本站未做独立复现验证。文中关于字体解析器安全面、字体塑形相关 CVE、以及字体能否构成攻击面的讨论，均为 HN 评论者本人的观点与判断，本站未做独立核实，也未据此作任何事实认定。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人，不代表本站立场。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
