---
layout: post
title: >-
  12 MB 的 Go 二进制躺在 NixOS 家目录里：后门找到了，入口还没找到
date: 2026-12-26
hn_id: 51050196
categories: [articles]
excerpt: >-
  一个 NixOS 用户在 ~/.local/share/nix/ 下翻出 12 MB 的 Go 二进制、一个 systemd 服务和一个定时器，
  外加一个假扮 fwupd 的程序。ClamAV 扫过 363 万个签名没认出它，AI 代理成了头号嫌疑。
  354 分、198 条评论吵的不是有没有后门，而是这算不算 NixOS 的锅。
tagline: >-
  ClamAV 扫过 363 万个病毒签名，没认出这个 12 MB 的二进制。
---

> 来源：HN 讨论主帖 [Found a backdoor on my NixOS laptop](https://news.ycombinator.com/item?id=51050196)（354 分 / 198 条评论，2026-12-25 14:59 UTC 上线），指向 NixOS 官方论坛的帖子 [Found a backdoor on my NixOS laptop disguised as a nix-update service?](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793)（发帖人 yueyinqiu，2026-10-27 10:24 UTC，论坛帖共 20 楼，最后一楼 2026-11-03 16:26 UTC）。
>
> 归档快照：主帖与评论于 2026-12-25 18:26 UTC 入库，入库 102 条评论（主帖记录原始 198 条），评论时间落在 15:22 至 18:40 UTC。归档正文按 8000 字符上限截断，本篇「原文概要」中 10 月 29 日的 fwupd 更新、11 月 3 日的追帖取自该论坛帖公开 JSON 接口返回的完整楼层。归档评论分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。引文按归档评论原文截取，截取段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。

## 原文概要

2026 年 10 月 27 日，NixOS 官方论坛收到一个求助帖。用户 yueyinqiu 说自己的笔记本上跑着一个「看起来完全正当的后门程序」。三个文件：`~/.local/share/nix/nix-update`（12 MB 的 Go 二进制）、`~/.config/systemd/user/nix-update.service`、`~/.config/systemd/user/nix-update.timer`。关键一点是，这三个文件都不受 home-manager 管理，也不是指向 Nix store 的符号链接——它们就是家目录里的普通文件。

逆向分析是 DeepSeek 做的，结论很具体：这是一个深度定制的 ligolo-ng（反向隧道 / 枢纽跳转工具）构建，带 garble 混淆（buildinfo 被剥掉、模块路径被改写成 `github.com/kDNkzoAkg/HnDBPpdeA`、C2 域名静态加密）、uTLS / uQUIC 指纹伪装、后量子密码（kyber / dilithium / mldsa，走 cloudflare/circl），以及 gopacket TUN、hashicorp/yamux、coder/websocket、msgpack 一整套传输栈。能力清单是：文件上传下载、远程执行（`os/exec`）、端口转发（「Listener」包）——完整枢纽跳转加 RCE。C2 域名 `pytorch-models-cdn.com`，落到 `139.180.189.72`（新加坡 Vultr）；该 IP 至少从 2025 年 1 月起就被威胁情报标记为 C2。

安装过程是一段脚本化爆发：2026 年 10 月 22 日 22:04 到 22:07，12 MB 的文件写了约 95 秒，接着建 timer、建 service、`chmod +x`、daemon-reload、首次启动。bash history 里没有痕迹，没有 SSH 登录记录，没有 cron，没有代理日志，auditd 当时没开。还有一个更早的异常文件 `~/.sys1og.conf`，内容是一个 UUID，时间戳 2026 年 7 月 17 日——`syslog` 里的字母 l 被换成了数字 1。

两边的检测都扑了空。ClamAV 扫完 3628193 条已知病毒签名，输出 `Infected files: 0`。strace 显示它的行为序列：解析 C2 域名 → 连 443 → 完成 TLS 握手（用 `InsecureSkipVerify`，所以过期证书拦不住它）→ 发 347 字节 → 收 928 字节 → 重复三轮，间隔约 300 秒 → `exit(1)`。上传 VirusTotal 后拿到的是 AliCloud `VirTool:Linux/Packed.Obfuscated.B`、ESET-NOD32 `Linux/Packed.Obfuscated.B`、Ikarus `PUA.Linux.Obfuscated`、Microsoft `Trojan:Script/Wacatac.B!ml`——四个引擎，没有一个认出具体家族。

入口追到一半，方向突然变了。论坛里有人问：有没有用过可疑的 AI 代理服务？发帖人回「我确实用」，随后给出一条时间线：那天他让 agent 把 FastGithub 打包成 Nix 包，16:02 开始对话，之后直到 22:39 才有下一次通信——中间他离开了办公室，而后门正好装在 22:04。10 月 26 日那次尝试跑满了一个多小时（他关机才停），而不是 10 分钟就失败。10 月 29 日他又补了一条关键信息：那个 user 级的 `fwupd.service` 本身就是恶意程序，不是被借用的正常服务——它 10 月 22 日 00:40:50 首次活动，占用 9 分 20 秒墙钟时间、峰值内存 3.7 GB，10 月 23 日 21:53 最后一次启动，如今已经不在机器上。也就是说，植入时间比 22 日更早。11 月 3 日有人追问「我把 `services.fwupd.enable` 打开会不会就中招」，回答是：不会，那东西是个假扮 fwupd 的脚本。

事情停在这里：他轮换了所有密钥，暂不重装系统（因为还不知道有多少台设备被感染），但入口仍然没有找到。12 月 25 日 14:59 UTC，这个帖子上了 HN，到归档时是 354 分、198 条评论（入库 102 条）。

## 讨论焦点

### NixOS 到底安不安全：不可变性神话的第一次现场考试

最先冒出来的是质疑，而且是质疑整件事的前提。

> "While the post comes from the official NixOS forums, it seems like the backdoor has little to do with Nix or NixOS. Statically linked Go binary could infect any other Linux system just as well. There&#x27;s no proof that the attack is targeting official Nix channels, right? Could as well be an install script in a malicious npm&#x2F;pypi&#x2F;whatever package?<br>Btw, I&#x27;m wondering if I could somehow disable execution of any not-from-nix-store binaries on my system, adding exceptions only for the binaries I built myself in dev environments. Perhaps something like this already exists?" — wint3rmute [c:51050895]
> （帖子发在 NixOS 官方论坛上，但这个后门跟 Nix、NixOS 都没什么关系。静态链接的 Go 二进制照样能感染任何别的 Linux 系统。没有证据说攻击针对的是官方 Nix channel，对吧？也可能就是某个恶意 npm/pypi 包里的一行安装脚本？<br>顺便问一句：我能不能禁止执行任何不来自 nix store 的二进制，只给自己在开发环境里编的那些开例外？这种东西是不是已经有人做了？）

另一条线更直白，指出评论区的集体误读。

> "To be clear, has anyone explicitly stated this backdoor is unique to NixOS?<br>Because it seems people are implying that NixOS is insecure. When it seems like the end user might have installed the malicious software and that’s independent of which Linux distro is being used.<br>Please correct me if I’m wrong." — tiffanyh [c:51050946]
> （说清楚点：有人明确说过这个后门是 NixOS 独有的吗？因为大家好像在暗示 NixOS 不安全。可看起来更像是最终用户自己装上了恶意软件，这跟用哪个发行版没关系。<br>如果我说错了，请纠正。）

中间还有一组技术问答，把「NixOS 能挡住什么」这件事说透。

> "But could the binary even run??? I don’t think you can just airlift a random go binary onto a nixos system and expect it to execute outside of an LFS environment." — pkulak [c:51050724]
> （这二进制到底跑不跑得起来？我不认为你可以把一个随便找来的 Go 二进制空投到 NixOS 系统上，指望它在 LFS 环境之外执行。）

> "Go binaries compiled without CGO are fully static and could run on a bare kernel. They don&#x27;t link libc and don&#x27;t need the dynamic linker." — steinuil [c:51050786]
> （不用 CGO 编译的 Go 二进制是完全静态的，光一个内核就能跑。它们不链接 libc，也不需要动态链接器。）

还有一句冷静的收尾。

> "I wouldn&#x27;t rule out NixOS over this. It seems to be an isolated incident." — villish [c:51050827]
> （就这件事，我不会把 NixOS 排除在外。看起来是孤立事件。）

这段问答的落点其实在 wint3rmute 提的那个技术细节上：Nix 的边界是 `/nix/store`，家目录不是 store，home-manager 也不管它。NixOS 本来就带着 `nix-ld` 这个组件——它的存在意义正是让 store 之外的普通二进制能跑。

> "nix-ld exists; do we know what percentage of nixos users have it installed?" — Feathercrown [c:51051089]
> （`nix-ld` 是存在的；我们知道有多少 NixOS 用户装了它吗？）

所以「NixOS 上装不了病毒」这个前提从来没有成立过，只是平时没人拿它当安全模型用。这一晚它被拿出来当证据用了。

### 入口在哪：AI 代理成了头号嫌疑，但日志不算洗清

OP 在论坛里那条时间线，把讨论直接推向 AI 代理。

> "It appears this might have come from a dubious agent proxy...<br>Which begs the question if people are seeing much of an uptick in compromises from &quot;traditional&quot; sources (including package repos)?<br>In the new landscape, it might be time to reevaluate our priors for good security." — tescreal [c:51050623]
> （看起来这可能来自一个可疑的 agent 代理……<br>这引出一个问题：人们有没有看到来自「传统」渠道（包括包仓库）的入侵明显增加？<br>在新格局下，也许是时候重新评估我们关于「安全」的先验判断了。）

而更早的线索，评论区也注意到了：那个假扮 fwupd 的服务。

> "OP later spotted a user-level fwupd.service running 9 minutes at 3.7G peak RAM before vanishing. Sounds like the box was hit before Oct 22." — mboyer4 [c:51050441]
> （后来 OP 发现自己机器上有个 user 级的 fwupd.service，跑了 9 分钟，峰值内存 3.7 GB，然后消失。听起来这机器在 10 月 22 日之前就被动过。）

追问也跟得很紧。

> "half true, user still has no idea" — N2yhWNXQN3k9 [c:51051036]
> （只对一半，用户自己还是什么都不知道。）

最扎人的一句在收尾处。

> "checking the logs after does not exhonorate the LLM proxy" — gimlichgu [c:51052253]
> （事后翻日志并不能给 LLM 代理开脱。）

这句话正好和论坛里 OP 的自证对撞：他一边说代理服务没查出问题，一边又说时间对得上、位置对得上、对话在 22:39 中断。HN 这边的回应是，事后核对日志是单方叙述，不是证据。另一派则干脆说，这就是 malware 借了一个听起来正当的名字而已。

> "Yeah, it&#x27;s quite possibly a totally unrelated malware that just uses legitimate-sounding service name to avoid detection." — dezgeg [c:51050910]
> （对，很可能就是一个完全不相关的 malware，只是起了个听起来很正当的服务名来躲检测。）

### 同一周的另一条后门：Debian 的 anacron 与「潜伏一年」

有人把同周另一条后门贴了进来——oss-security 上的 anacron 披露。

> "Debian and derivatives are borderline disqualified at this point. This kind of distro-specific backdoor is much less common in Fedora and RHEL derivatives, because their maintainers are better. I find it hard to rationalize exposing a server to the internet if it doesn&#x27;t have selinux in enforced mode. Frankly, the best answer here is to get rid of computers you don&#x27;t actually need and aren&#x27;t patching on at least a weekly basis.<br>As a nixos user for many years, it makes me sad to say this, but nixos is also hard to justify anymore. There&#x27;s just too much risk of getting pwn&#x27;d." — nickysielicki [c:51050737]
> （到这一步，Debian 及其衍生版基本可以出局了。这种发行版自带的后门，在 Fedora 和 RHEL 衍生版里少见得多，因为它们的维护者更靠谱。一台没开 SELinux enforcing 的服务器就这么暴露在公网上，我实在没法替它辩解。老实说，答案干脆是：把那些你其实用不到、又没做到每周打补丁的电脑全扔了。<br>作为一个用了 NixOS 很多年的人，这么说让我挺难受，但 NixOS 现在也很难再给出一个正当理由了。太容易被拿下了。）

那封披露邮件的内容比评论更硬：Debian 审计 anacron 包时发现，2.3-46 到 2.3-53 几个版本里藏着后门。它被塞进一个「修复 bug」的提交里（bug 1120956），藏在错误提示字符串中，触发条件是 `/tmp` 下出现一个恰好 4 KB 的文件，且 sha256 对得上——对得上才以 root 身份执行 payload。

> "The backdoor was there for a YEAR, and only noticed because Google — with infinite time, money, and resources — randomly stumbled on it.<br>Debian had absolutely zero QA or checks and balances.<br>Never made it to stable because they are so goddamn slow to update you also don&#x27;t get critical patches and bug fixes.<br>Yeah the system&#x27;s working alright." — mitchweaver [c:51051103]
> （这个后门藏了一年，还是因为 Google——有无限的时间、金钱和资源——偶然撞上才发现。<br>Debian 完全没有 QA，也没有任何制衡。<br>它一直没进 stable，因为更新慢得要命，你也拿不到关键补丁和 bug 修复。<br>嗯，系统运行得挺好。）

> "The bug is Debian never deletes old kernels and they&#x27;ve been updating them weekly so they pile up quickly." — mitchweaver [c:51051141]
> （问题在于 Debian 从不删旧内核，而它们每周都在更新，所以很快堆满。）

反对的一派立刻把尺度问题摆出来。

> "They don&#x27;t QA and test every single base package either. Nowhere near close.<br>Let&#x27;s get some perspective about what you&#x27;re proposing here and think of the scale.<br>Also your idea is absolutely incompatible with demands to push out upstream security patches immediately." — izacus [c:51051935]
> （他们也没有对每一个基础包做 QA 和测试，差得远。<br>先给你的提议一点尺度感，想想这个规模。<br>而且你的想法跟「上游安全补丁必须立刻推送」这条要求绝对冲突。）

这条岔路把讨论的形状照出来了：两条后门，一个来自发行版上游的提交，一个来自某个至今没被找到的下载源。评论区很快把尺度问题摆上台面——它们的发现方式、潜伏时间和可归因程度都不一样：一条靠 Google 的审计撞出来，一条靠用户自己拿 DeepSeek 逆向才浮出水面。拿来互证，能得到的结论很有限。

### 让 agent 干活的代价：审计也被 agent 包办

把 agent 用在系统管理上，是这次事件里最有争议的支线。

> "Genuinely though. People used to say that these were harder distros to run, but I actually think the story is flipped now. They are a relatively blank slate to just tell your agent to manage how you want. I recently migrated from GNU Guix to Gentoo, and it&#x27;s been pretty awesome. I ran Gentoo for like a year over 5 years ago, but switched away due to the burden of managing my packages - especially conflicting dependencies &#x2F; USE flags. Now I just tell my agent to set up what I want, and it works. If something doesn&#x27;t work how I want, I tell my agent and it fixes it." — Zambyte [c:51050708]
> （说真的。大家以前都说这些发行版更难用，但我倒觉得现在反过来了：它们是一块相对干净的画布，你只要告诉 agent 你想要什么。我最近从 GNU Guix 迁到 Gentoo，体验相当好。五年前我用过 Gentoo 一年左右，因为管理包太累（尤其是冲突的依赖和 USE flag）才换走。现在我只告诉 agent 把我想要的环境搭好，它就搭好了；哪里不对，我再告诉 agent，它就改。）

> "Gentoo isn’t difficult once you get used to it. The installation is a pain in the ass though. I used an LLM to create a TUI installer that follows the handbook and gives me a working system installed from binaries. Then I customized it after first boot." — jm4 [c:51051035]
> （Gentoo 习惯了就不难。难的是安装。我用 LLM 写了一个 TUI 安装器，照着 handbook 走，直接用二进制装出一个能用的系统，开机后再自己改。）

连审计都有人想外包出去。

> "Pre-install hook to send pkgbuilds to an agent to review? (I don&#x27;t have faith that most &quot;I use arch btw&quot; users are capable of reviewing it themselves)" — temp0826 [c:51051156]
> （装包前加个 hook，把 pkgbuild 发给 agent 审？（我不信大多数「我用的是 Arch 啦」用户有能力自己审））

而最冷的一句来自攻击面本身。

> "If this user is affected very likely many others are and haven&#x27;t yet realized. It seems like a reasonable approach for the attacker to tell their favorite LLM &quot;statically compile this and add an install script for each of the top 20 Linux distributions.&quot;" — andrew_eu [c:51051332]
> （如果这位被感染了，很可能还有很多人被感染了而自己没察觉。对攻击者来说，一个合理的做法是让他最喜欢的 LLM「把这个静态编译一下，再给排名前 20 的 Linux 发行版各写一个安装脚本」。）

这几句放在一起，问题就变了形状：谁在写那些安装脚本，谁在审它们，谁在审审它们的人。

### 加固：从 systemd 到 noexec

真给办法的人不多，但给的都很具体。

> "systemd services are low-hanging fruit." — aendruk [c:51051573]
> （systemd 服务是最容易下手的部分。）

他给的是一份几乎可以照抄的 NixOS 配置：

```nix
systemd.services.<name>.serviceConfig = {
  NoExecPaths = [ "/" ];
  ExecPaths = [ builtins.storeDir ];
};
```

意思是：服务进程只能执行 Nix store 里的东西，家目录里的二进制一律拒绝。

> "&gt; Btw, I&#x27;m wondering if I could somehow disable execution of any not-from-nix-store binaries on my system, adding exceptions only for the binaries I built myself in dev environments.<br>I&#x27;m not very familiar with NixOS, but that should be doable with IMA or SELinux, although it would take a bit of work to set up the policies. Even just mounting everything but &quot;&#x2F;nix&quot; as &quot;noexec&quot; <i>might</i> be enough too." — gucci-on-fleek [c:51051286]
> （> 顺便问一句：我能不能禁止执行任何不来自 nix store 的二进制，只给自己在开发环境里编的那些开例外？<br>我对 NixOS 不太熟，但用 IMA 或 SELinux 应该能搞定，虽然配策略要花点功夫。哪怕只是把除 &quot;/nix&quot; 之外的东西都挂成 &quot;noexec&quot;，<i>可能</i>就够了。）

工程上的老办法也还在被推荐。

> "Biggest thing IMO is don&#x27;t install npm, pip, cargo, etc.. on your system. Put dev stuff in containers instead.<br>That and set your package manager to update on like a 1-2 weeks delay, I have winget set to 1 week because a lot of compromised software is discovered fairly quickly." — Saris [c:51051367]
> （我觉得最重要的是别在系统上装 npm、pip、cargo 这些。开发的东西全塞进容器。<br>另外把包管理器更新延迟个一两周，我 winget 设的是一周，因为很多被污染的软件发现得挺快。）

还有一条最朴素的：管住出口。

> "And control egress traffic with a firewall and proxy like e.g. iron-proxy." — oever [c:51051419]
> （还有，用防火墙和代理（比如 iron-proxy）控制出站流量。）

### 还有什么可信：高/低侧隔离与「安全感的假象」

最后一片讨论离开了技术，回到生活。

> "Genuinely curious what do people feel is safe anymore? QubesOS? What about a pixel tablet running GrapheneOS? Pen and paper.<br>I know safe is a very loaded term but for normal computer are operating systems as currently designed equipped to handle our current security crisis?" — aftergibson [c:51051151]
> （真想知道，现在大家还觉得什么安全？QubesOS？那 GrapheneOS 平板呢？纸和笔。<br>我知道「安全」是个被塞满的词，但就普通电脑而言，现在这个形态的操作系统扛得住我们眼下这场安全危机吗？）

有人已经用高/低侧隔离回答了。

> "I&#x27;m running high&#x2F;low side stuff at home.<br>High side I have an airgapped windows 10 2021 LTSC node. That&#x27;s pretty secure. Doesn&#x27;t have WiFi or BT in it. My journal is on paper.<br>Low side, internet connected machine is a macbook pro. Email, web etc.<br>Anything goes low to high side carefully (sha256, virus scan). <i>Nothing</i> goes the other way.<br>I have a couple of VPS nodes on FreeBSD for utility. I consider them disposable." — ghhrasdt [c:51051262]
> （我在家搞高/低侧隔离。<br>高侧是一台离线的 Windows 10 2021 LTSC 节点，那台相当安全，不开 WiFi 和蓝牙，我的日记写在纸上。<br>低侧是联网的 MacBook Pro，邮件、网页这些。<br>低侧到高侧的东西都要小心过（sha256、病毒扫描），<i>反方向一律不过</i>。<br>另外有几台 FreeBSD 的 VPS 当工具用，我当它们是一次性的。）

而最清醒的一句，是关于「安全感」这种东西本身。

> "No I don&#x27;t think there&#x27;s a centralized body capable of providing the kinds of assurances that you&#x27;d want from such a setup.  Any sense of security you get from that is going to be a false one.<br>Whatever communities organically form around software use are gonna be the best sources for whether or not a given version is trustworthy. All I want from the OS is an assurance that I&#x27;m not running anything besides the versions that I&#x27;ve explicitly trusted." — __MatrixMan__ [c:51051693]
> （不，我不认为存在某个中心化机构，能提供你从这种架构里想要的那种保证。你从中获得的安全感必然是假的。<br>真正能告诉你某个版本可不可信的，还是围绕软件自然形成的社区。我对操作系统唯一的要求就是：给我一个保证——我跑的除了我明确信任过的那些版本，别的什么都没在跑。）

最开头的那个反讽，则来自一个前一天还在开玩笑的人。

> "Damn, yesterday I was joking with my friend that I can&#x27;t get a virus on my NixOS laptop because I can&#x27;t even run a normal program from the Internet!<br>It appears I may have to go to Qubes after all." — jjmarr [c:51050406]
> （靠，昨天我还在跟朋友开玩笑，说我的 NixOS 笔记本不可能中病毒，因为我连从网上装个正常程序都做不到！<br>看来我得转投 Qubes 了。）

## 典型观点一览

| 立场 | 用户 | 一句话 |
|---|---|---|
| 与 Nix 无关 | wint3rmute | 静态 Go 二进制能感染任何 Linux，没有证据指向官方 channel |
| 纠正集体误读 | tiffanyh | 没人说这个后门是 NixOS 独有的，别暗示发行版不安全 |
| 静态二进制能跑 | steinuil | 不用 CGO 编译的 Go 二进制不依赖 libc，光有内核就能跑 |
| 孤例 | villish | 就这件事不会把 NixOS 排除在外，看起来是孤立事件 |
| store 之外本来就能跑 | Feathercrown | `nix-ld` 的存在就是证据 |
| 代理是入口 | tescreal | 疑似来自 agent 代理，「传统」渠道的入侵也在上升 |
| 更早的时间点 | mboyer4 | user 级 fwupd.service 跑了 9 分钟，峰值 3.7 GB 后消失 |
| 事后日志不算数 | gimlichgu | 事后翻日志不能给 LLM 代理开脱 |
| 只是借了个好名字 | dezgeg | 完全不相关的 malware，起个正当名字躲检测 |
| Debian 出局 | nickysielicki | 发行版自带后门，Debian 系基本可以出局 |
| 潜伏一年 | mitchweaver | 藏了一年，靠 Google 偶然撞上才被发现 |
| 别谈规模 | izacus | 没有发行品会为每个基础包做 QA |
| agent 管系统 | Zambyte | 发行版是块干净画布，让 agent 照你的意思搭 |
| agent 写安装器 | jm4 | 用 LLM 写了个照 handbook 走的 TUI 安装器 |
| 审计也外包 | temp0826 | 装包前加 hook，把 pkgbuild 发给 agent 审 |
| AI 当攻击面 | andrew_eu | 让 LLM 静态编译，再给前 20 个发行版各写一份安装脚本 |
| systemd 是低垂果实 | aendruk | `NoExecPaths` + `ExecPaths`，只许执行 store 里的程序 |
| noexec 就够了 | gucci-on-fleek | 用 IMA 或 SELinux，或把除 /nix 外都挂成 noexec |
| 开发全进容器 | Saris | 别在系统上装 npm/pip/cargo，更新延迟一到两周 |
| 管住出口 | oever | 用防火墙和代理控制出站流量 |
| 高低侧隔离 | ghhrasdt | 高侧离线、低侧联网，只往一个方向搬东西 |
| 没有中心化保证 | __MatrixMan__ | 社区才是判断版本可不可信的来源 |
| 玩笑成真 | jjmarr | 昨天还说不可能中病毒，今天考虑转投 Qubes |

## 总体情绪

这场讨论的分歧点其实很窄：几乎没人说「这是 NixOS 的锅」。但分歧在于这锅该记在谁头上——是发行版、是包仓库、是某个转售 API 的代理服务、是那个还没被找到的下载源，还是每个在机器上放 agent 的用户自己。评论区吵得最凶的一段并不是技术判断，而是「NixOS 也不可信」「Debian 也别信」「AUR 早就不行了」——一晚上之间，所有发行版轮流被定了罪，因为这次事件让每个人重新看了一眼自己的机器。

真正被反复追问的，是两个更具体的洞：入口为什么找不到，检测为什么没用。答案都指向同一件事——今天的机器上，「谁在运行什么」已经不再由一个可信的清单决定。声明式系统管得住 `/nix/store` 里装了什么，管不住你家目录里被谁塞进来一个叫 `nix-update` 的二进制；ClamAV 管得住已知样本，管不住一个连家族都没被认出来的静态 Go 程序；而当安装脚本本身可以由模型批量生成时，「包管理器是可信的」这个前提也开始松动了。

所以这场讨论最后没有落到「换哪个发行版」，而是落到一句更朴素的话：没人知道该重建什么。OP 已经轮换全部密钥、开着 auditd 等它再出现，机器仍然不能证明干净。

Nix 的承诺是「重装出一个同样的世界」。这次暴露的是另一半：世界可以一样，谁往世界里塞东西不能。那 12 MB 的二进制不在 `/nix/store` 里，它在你的家目录里，用一个听起来最该被信任的名字——`nix-update`——等着你自己去启动它。

## 引用帖子

| # | 标题 | URL |
|---|------|-----|
| 1 | Found a backdoor on my NixOS laptop（HN 主帖，354 分 / 198 条评论） | <https://news.ycombinator.com/item?id=51050196> |
| 2 | Found a backdoor on my NixOS laptop disguised as a nix-update service?（NixOS 论坛原帖，20 楼） | <https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793> |
| 3 | backdoor in upstream anacron since Dec 2025（oss-security 披露，评论区引用） | <https://www.openwall.com/lists/oss-security/2026/12/24/12> |
| 4 | strace 记录（发帖人贴出） | <https://termbin.com/507v> |

<div class="disclaimer">

本摘要基于 HN 归档评论与 NixOS 论坛原帖整理（主帖 354 分 / 198 条评论，归档入库 102 条评论，入库时间 2026-12-25 18:26 UTC，评论时间 15:22 至 18:40 UTC；论坛原帖 2026-10-27 10:24 UTC 起，共 20 楼，最后一楼 2026-11-03 16:26 UTC）。引文后的 `[c:<id>]` 为对应 HN 评论 ID，可在原帖页搜索定位；引文文本与作者已与归档评论逐条比对，截取的段落均为归档评论中的连续片段，首尾空白已去除，其余 HTML 实体按归档原文保留。归档评论的分数字段均为 0（Algolia 不返回评论分），引文选择依据为内容本身与讨论价值而非评论分数。

归档中的论坛正文按 8000 字符上限截断，本篇「原文概要」中 2026-10-29 的 fwupd 更新与 2026-11-03 的追帖取自该帖公开 JSON 接口返回的完整楼层，未经原始页面复核。文中关于 ligolo-ng 定制构建、garble 混淆、uTLS/uQUIC 指纹伪装、后量子密码组件、C2 域名与 IP、ClamAV 与 VirusTotal 检出结果、strace 行为序列、安装时间线、论坛追帖中关于代理服务与 `fwupd.service` 的判断，均为发帖人 yueyinqiu 的自述及其引用的第三方工具输出，本站未做独立核实，也不构成对任何厂商或产品的指控。

关于后门入口的归属、AI 代理是否为攻击通道、发行版安全性的比较，以及「什么才算可信」等判断，均为 HN 评论者与论坛发帖者本人的观点，本站未做独立核实，不代表本站立场。

文中所有引文均为归档评论原文，未作改写。本文所引观点与立场均属 HN 评论者本人。

<br><br><em>本摘要由 AI 模型辅助生成：minimax-cn-coding-plan/MiniMax-M3.1-Flash</em>
</div>
