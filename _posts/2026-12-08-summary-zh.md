---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 38 条内容中筛选出 8 条重要资讯。

---

1. [Levent Alpöge 声称证明了 ABC 猜想与 Vojta 猜想](#item-1) ⭐️ 9.0/10
2. [CVE-2026-143532：Linux 内核 4.11 起非特权用户可劫持 TCP 端口](#item-2) ⭐️ 8.0/10
3. [研究人员在 Zoom 自研 H.264 解码器中发现未修复的缓冲区溢出漏洞](#item-3) ⭐️ 8.0/10
4. [TeamViewer 修复 CVSS 10.0 客户端远程代码执行漏洞链](#item-4) ⭐️ 8.0/10
5. [博主呼吁 GitHub 引入集体审核原语以遏制垃圾 PR](#item-5) ⭐️ 8.0/10
6. [研究员称 Telegram 语音消息漏洞可远程执行代码并控制设备](#item-6) ⭐️ 8.0/10
7. [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](#item-7) ⭐️ 8.0/10
8. [微软发布 Sico-GUI：基于阿里千问 3.5 的本地安卓 GUI 智能体](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Levent Alpöge 声称证明了 ABC 猜想与 Vojta 猜想](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐️ 9.0/10

数学家 Levent Alpöge 在 Twitter 上宣称，他与一位未具名的合作者已经证明了 ABC 猜想、Vojta 猜想以及一个有效 Mordell 型结果，并表示这些成果是在他此前宣称的广义黎曼猜想结果之后“几天内”得到的。截至公告发布时，公开的只有命题陈述（据称附有 Lean 形式化表述），而证明本身尚未公布。 仅 ABC 猜想一项，就能立即推出一长串著名的数论结果；而 Vojta 猜想是一个更宏大的原则，人们预期 ABC 猜想乃至丢番图几何的许多内容都可从中推出，因此若证明成立，将是该领域的范式级变革。这一宣称还加剧了一场争论：像 Claude 这样的大语言模型（Alpöge 受雇于 Anthropic）如今是否已能参与真正意义上的新数学理论构建，而不仅仅是形式化与搜索。 目前没有公布任何完整证明，因此这一宣称完全未经核实；而 Alpöge 本人不久前还把自己那份约 25 万页的黎曼猜想证明称为一个玩笑，并承认其 Lean 代码仍需完善，这构成了保持谨慎的充分理由。如此深度的结果通常需要专家花费数月乃至数年才能验证，而公告本身的措辞暗示关键一步在于找到“正确的定义”，而非一段冗长的技术论证。

hackernews · magoghm · 12月7日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50802204)

**背景**: ABC 猜想由 Joseph Oesterlé 与 David Masser 于 1985 年提出，其内容是：对于满足 a + b = c 的互素正整数，c 很少会比 abc 的根积（即 abc 所有不同素因子之积）大很多；若该猜想成立，便可推出充分大指数下的费马大定理以及许多其他结果。Vojta 猜想由 Paul Vojta 于 1987 年提出，是一个关于数域上代数簇的有理点能多接近一个除子的宏大命题，人们相信它能推出 ABC 猜想以及丢番图几何的大部分内容。Lean 是一款用于机器检验形式化证明的交互式证明助手，而广义黎曼猜想（GRH）则是黎曼猜想到 Dirichlet L 函数的、被广泛相信的推广。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://officechai.com/ai/after-riemann-hypothesis-proof-anthropics-levent-alpoge-says-he-has-used-claude-to-prove-the-abc-conjecture-vojta-and-effective-mordell/">After Riemann Hypothesis Proof, Anthropic's Levent Alpöge ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者最为震惊的是 Vojta 猜想那一项——有人称其“令人震撼”，并把它与 GRH、Langlands、Hodge/Tate/标准猜想一起列入自己心中的“巅峰级”猜想清单；也有人认为功劳应归于历代致力于消除数学思想与表达中歧义的数学家，而非 AI 公司。几位评论者将此视为大语言模型能够产出新颖且有用理论的证据，还有评论者开玩笑说希望 2027 年成为 AI 在物理学上的高光时刻。

**标签**: `#number theory`, `#ABC conjecture`, `#Vojta conjecture`, `#mathematical proofs`, `#LLMs`

---

<a id="item-2"></a>
## [CVE-2026-143532：Linux 内核 4.11 起非特权用户可劫持 TCP 端口](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

2026 年 12 月 7 日，oss-security 邮件列表公开了 CVE-2026-143532：这是 Linux 内核 TCP 实现中的一个缺陷，允许本地非特权用户劫持其他用户的 TCP 端口，影响 4.11 及之后的内核版本。攻击者先绑定一个与受害者不冲突的套接字（例如当服务监听在 0.0.0.0 上时，用仅 IPv6 的套接字绑定同一端口），然后再绑定一个本应冲突的套接字；内核基于缓存的快速路径检查直接放行，攻击者由此在受害者的地址和端口上开始监听。目前修复后的内核已经发布。 由于该漏洞只需一个本地非特权账号即可利用，它主要威胁多用户共享环境——堡垒机/跳板机、构建服务器、HPC 集群和容器宿主机——已经拿到 shell 的攻击者可以冒充或劫持监听在高位端口上的服务，从而窃取凭据或接管会话。这是一个权限边界类缺陷，而非可远程蠕虫式传播的漏洞，但修复方式只是例行的内核更新，因此受影响的运维方应尽快打补丁，并留意更新日志中那条非常简短的说明。 对于 1024 以下的特权端口，内核仍会执行 capability 检查，因此普通用户无法劫持 sshd 或 HTTPS 网站服务；如果正式服务本身已支持 IPv6，或者有其他因素使得攻击者根本无法绑定该端口，攻击同样会失败。据评论者分析，该手法反过来也成立：当受害者仅监听 IPv6 的 [::]:port 时，攻击者可先用 AF_INET 的 0.0.0.0 绑定“播种”，再做双栈绑定。除升级内核外，缓解手段还包括限制非特权端口绑定或限定各服务可用的端口范围，但这些都需要针对具体系统配置，并可能影响现有服务。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**背景**: 当程序绑定一个 TCP 端口时，Linux 内核会把它与所有已使用该端口的套接字逐一比较，若地址会冲突（例如两个套接字都要求 0.0.0.0:8080）就拒绝绑定。为了加速这一过程，内核会记住该端口上某个已通过冲突检查的套接字指针，供后续绑定复用，而正是这一优化让第二次绑定跳过了完整检查。IPv6 的微妙之处在于：绑定到 [::] 的套接字究竟是仅 IPv6 还是双栈，取决于 net.ipv6.bindv6only 设置，因此当 v4 通配地址已占用某端口时，一个仅 v6 的绑定仍可能合法。CVE-2026-143532 就是为此缺陷分配的编号，CVE 是各发行版协调修复与安全公告时使用的标准公开追踪标识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss- security - CVE-2026-143532: Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论（618 分、142 条评论）普遍对耸动的标题持保留态度：评论者强调 1024 以下端口仍受保护，而且只要服务支持 IPv6 或存在其他阻碍绑定该端口的因素，攻击就会失败，因此大多数人不会作为初始攻击面受影响。不少人认为真正的风险在于拿到权限后的横向利用，尤其是共享的堡垒机/跳板机；一位读者提到自己在没注意到那条简短更新日志的情况下已经升级到修复内核，还有人建议用 auditd 规则检测此类行为，并对这样一个绑定检查逻辑缺陷竟能从 4.11 存活至今表示惊讶。

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP networking`, `#privilege escalation`, `#CVE`

---

<a id="item-3"></a>
## [研究人员在 Zoom 自研 H.264 解码器中发现未修复的缓冲区溢出漏洞](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一名安全研究员发布了详细的技术分析文章，披露 Zoom 自研 H.264 视频解码器中存在一个至今未修复的缓冲区溢出漏洞，该解码器在 Windows 上以 zlt.dll 的形式存在，Linux、macOS 和 Android 上也有对应实现。据报道，Zoom 将该漏洞报告关闭并标记为“Informative”（无实际影响），并未发布修复程序。 Zoom 拥有数以亿计的会议用户，其解码器需要处理来自其他参会者的视频码流，因此这段解析代码中的内存安全缺陷可能构成潜在的远程攻击面。这一事件也说明，自研的私有媒体代码可能会悄然继承开源编解码库花费多年才加固掉的那类漏洞。 该研究员演示了本地代码执行，但尚未证明可以通过精心构造的会议视频流远程触发这一溢出，因此实际远程利用风险仍停留在理论层面。值得注意的是，该漏洞位于 Zoom 自己的“zlt” H.264 解码器中，而不是经过广泛审计的第三方库，而且此次披露时用户尚无补丁可用。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**背景**: 视频编解码器会把原始视频压缩成紧凑的码流，解码器必须实时解析这些码流；这一解析流程涉及复杂的长度与缓冲区处理，长期以来是 H.264/HEVC 等编解码器实现中内存破坏漏洞的常见来源。缓冲区溢出是指程序向缓冲区写入超出其容量的数据，可能使攻击者覆盖相邻内存并劫持程序的执行流程。“零日”意味着该缺陷已公开但尚无可用修复，而“RCE”（远程代码执行）意味着攻击者可以在受害者机器上运行自己的代码。在视频会议客户端中，解码器尤其敏感，因为它处理的是其他参会者提供的内容，而非本地用户自己的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom's custom video codec</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-a-buffer-overflow-in-zoom-s-custom-video-codec-remains-unpatched">Researcher reports Zoom codec overflow without a proven ...</a></li>

</ul>
</details>

**社区讨论**: 评论者很少讨论编解码器漏洞本身，更多关注 Zoom 在用户机器上留下的痕迹：有人称 Zoom 安装了一个每小时运行一次的更新计划任务，即使在其他用户登录时也会运行，后来导致一场在线监考考试因检测到“未授权程序”而被中断。另一位评论者则对作者在文章中加入的个人化叙述（例如提到多动症和身心耗竭）表示不满，认为这类表述会分散读者对技术内容的注意力。

**标签**: `#security research`, `#zero-day`, `#RCE`, `#Zoom`, `#video codec`

---

<a id="item-4"></a>
## [TeamViewer 修复 CVSS 10.0 客户端远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer 于 12 月 7 日为所有受支持的平台发布了安全更新，修复了一个被评为 CVSS 3.1 满分 10.0 的严重漏洞链（编号 CVE-2026-125690，公告号 TV-2026-1017），该漏洞链可让攻击者通过网络远程执行代码。桌面客户端的修复版本为 15.84.7，受影响产品包括 TeamViewer Remote、Tensor 和 ONE 客户端。 TeamViewer 是全球部署最广泛的远程支持工具之一，因此其客户端中一个可经网络利用的最高危漏洞，意味着大量企业设备和无人值守访问机器都可能因一台未打补丁的终端而暴露在风险中。这类客户端常常在服务器和自助终端上“装完就忘”，更新不及时会让一个已修复的漏洞变成长期存在的暴露面。 TeamViewer 表示目前没有迹象显示该漏洞已被利用，并暂时不公布技术细节；作为额外防护，公司已在服务器端实施限制，使运行受影响版本的设备只接受此前成功连接过的伙伴发起连接，但官方明确强调这不能替代安装安全更新。无法立即打补丁的用户被建议先停止相关应用和服务。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**背景**: CVSS（通用漏洞评分系统）是一套开放标准，用 0 到 10 分衡量漏洞严重程度，10.0 代表最高危，通常意味着可远程利用且无需认证或用户交互。所谓“漏洞链”是指需要把多个独立缺陷按顺序串联起来，才能达成单个漏洞无法实现的效果（此处即远程代码执行）。TeamViewer 这类远程访问产品尤为敏感，因为它们的设计目的就是允许外部人员控制一台机器，客户端中的缺陷可能直接绕过软件本应维护的信任模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html">TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow...</a></li>
<li><a href="https://appleinsider.com/articles/26/12/07/update-teamviewer-right-now-or-risk-a-zero-click-attack">Update TeamViewer now or risk a zero-click attack</a></li>
<li><a href="https://github.com/foxcornlab/teamviewer-scanner">GitHub - foxcornlab/ teamviewer -scanner: Detection-only triage for...</a></li>

</ul>
</details>

**社区讨论**: 评论区的态度介于安心与担忧之间：有人指出 10.0 的评分看起来比实际风险更吓人，因为并无在野利用迹象且补丁已发布；也有人主张优先使用浏览器版而非安装桌面客户端。一个被反复提到的诉求是，希望商业远程桌面软件提供“仅客户端”模式（类似 SSH 的 client 与 server 分离），让机器可以对外提供支持却永不接受入站访问；还有评论提到 TeamViewer 股价几乎没有波动。

**标签**: `#security-vulnerability`, `#TeamViewer`, `#remote-access`, `#CVSS`, `#patching`

---

<a id="item-5"></a>
## [博主呼吁 GitHub 引入集体审核原语以遏制垃圾 PR](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 8.0/10

开发者 woodruffw 发表博客文章指出，GitHub 的审核工具只能作用于单个账号或组织层面，导致维护者无法集体应对不请自来的以及由 AI 生成的垃圾拉取请求（PR）。他提出“集体审核原语”的构想，让维护者能够共享审核决定并在多个项目间批量应用，从而守护开源公共资源。 开源维护者正日益被大量低质量、由 AI 生成的拉取请求所淹没，而目前基于账号的拉黑／举报模式迫使每个项目各自重复识别同一批不良行为者。一个共享的集体审核层有望把防御负担从单个维护者转移到整个生态，从而影响所有接受外部贡献的人。 该提议属于设计层面的论证，而非已经上线的功能；评论者指出真正的难点在于治理：集体审核需要成文的社区规范，否则人们可能因为在 A 项目适用的规则而在 B 项目受到惩罚。目前已有一些缓解手段，例如 Lean 项目的机器人会自动关闭新 PR，除非贡献者事先通过 issue 讨论获得批准；还有评论者用 gharchive 数据分析发现，几乎没有人会向自己并不维护的五个以上仓库提交 PR，而那极少数都是机器人或脚本。

hackernews · woodruffw · 12月7日 16:54 · [社区讨论](https://news.ycombinator.com/item?id=50797440)

**背景**: 拉取请求（PR）是 GitHub 上向仓库提出代码改动的机制，需要维护者审阅并合并。由于提交 PR 对贡献者几乎零成本，而审阅却要耗费维护者大量时间，维护者长期以来都要应对低质量或垃圾提交；而 AI 编程助手的普及使得看似合理、实则错误的改动数量急剧上升。GitHub 现有的审核原语——拉黑用户、举报滥用、限制组织——都只在单个账号或单个仓库／组织层面生效，无法跨越不良行为者可能针对的众多独立项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://navendu.me/posts/ai-generated-spam-prs/">AI-Generated Spam Pull Requests - Navendu Pottekkat</a></li>
<li><a href="https://thenewstack.io/ai-generated-code-crisis/">Open source maintainers are drowning in AI-generated pull ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论整体认同问题的存在，但对简单的解决方案持怀疑态度。评论者分享了显示 PR 行为高度集中的数据（几乎所有人都只向一两个仓库提交 PR），介绍了 Lean 项目自动关闭机器人这类“受邀才能贡献”的模式，并担忧集体审核需要把各项目差异极大的社区规范成文化，可能误伤善意的初学者；一位维护者表示，他真正愿意收到的是写得清楚的缺陷或功能需求描述，而不是自动生成的代码。

**标签**: `#open-source`, `#github`, `#moderation`, `#ai-generated-content`, `#oss-sustainability`

---

<a id="item-6"></a>
## [研究员称 Telegram 语音消息漏洞可远程执行代码并控制设备](https://t.me/zaihuapd/45623) ⭐️ 8.0/10

12 月 7 日，安全公司 FearsOff 联合创始人兼 CTO Kirill Firsov 与研究员 h4x0r_dz 披露 Telegram 存在一个高危远程代码执行（RCE）漏洞，声称攻击者发送特制音频消息后，只要用户点击播放就会执行恶意代码。在演示视频中，macOS 版 Telegram 播放该音频后直接启动了系统计算器，以证明代码可被执行；研究人员表示 iOS、Android 与桌面端均受影响。 Telegram 拥有数亿用户，而这一 RCE 只需播放一条语音消息这种日常操作即可触发，既不需要下载可疑文件也不需要点击链接，用户几乎无需额外交互，设备就可能面临数据被窃取的风险。若该漏洞被证实，它将成为主流即时通讯应用中被披露的较严重客户端漏洞之一，并迫使 Telegram 在所有平台上发布修复并说明情况。 演示是在 macOS 桌面客户端上完成的，研究人员同时声称 iOS 与 Android 端也受影响；该披露发布时似乎尚无可用补丁。Telegram 的 Pavel Durov 随后表示，该问题的根源是 FFmpeg 的一个缺陷，已在 FFmpeg 8.1.2 中修复，Telegram 的 iOS 与 Android 客户端早已升级到修复版本，并指出许多播放音视频的应用都依赖同一库，因此这并非 Telegram 独有的问题。

telegram · zaihuapd · 12月7日 15:20

**背景**: 远程代码执行（RCE）是指攻击者能够通过网络让目标设备运行任意自选代码的一类漏洞，通常被视为最严重的安全缺陷之一，因为它可能导致设备被完全控制、数据被窃取。即时通讯应用会在本地解码并播放媒体文件，因此媒体解析或解码流程中的缺陷就可能把看似无害的音频文件变成攻击入口。许多应用把这一解码工作交给开源的 FFmpeg 库完成，这意味着共享组件中的单个缺陷可能同时波及大量产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/pavel-durov-telegram-voice-message-flaw-patched/">Telegram 's Pavel Durov says voice message flaw has been patched</a></li>
<li><a href="https://t.me/durov/581">Telegram : View @durov</a></li>
<li><a href="https://en.wikipedia.org/wiki/Arbitrary_code_execution">Arbitrary code execution - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#remote-code-execution`, `#telegram`, `#mobile-security`

---

<a id="item-7"></a>
## [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

12 月 7 日，英伟达、微软、OpenAI 与 Notion 宣布组建行业联盟，推动不同 AI 智能体跨平台共享数据与上下文。该联盟由 Notion 发起并主动联系微软，英伟达与 OpenAI 随后加入；四方在联合公开信中表示将以 MCP、AGENTS.md、Agent Skills 及 Agent Plugins 等现有规范为起点进行扩展、填补标准空白，并邀请其他厂商加入或通过标准 API 实现兼容。 目前智能体工具生态高度割裂，企业构建多步骤智能体时，每切换一个平台就要重复上传文档和指令；由四家重要基础设施与应用厂商共同推动的标准有望在整个生态中降低这种摩擦。若该联盟获得广泛采用，它可能成为智能体上下文的事实互操作层，影响所有基于这些厂商平台开发的开发者与企业。 联盟明确把 MCP、AGENTS.md、Agent Skills 与 Agent Plugins 定位为已被广泛采用的基础，而非新发明，其工作是在这些规范之上做扩展与补缺。一个值得注意的边界是范围：用户的对话历史、长期记忆与偏好等内部状态仍保留在各原平台，不会被强制共享，因此被标准化的只是上下文传递机制，而非用户记忆本身。

telegram · zaihuapd · 12月8日 02:11

**背景**: MCP（Model Context Protocol）是由 Anthropic 最初提出的开放标准，为 AI 应用提供一种通用的方式连接外部数据源、工具与工作流，取代过去碎片化的逐个集成。AGENTS.md 则是一项互补的约定，常被形容为“给智能体看的 README”：它是一个提交进代码仓库的 Markdown 文件，为编码智能体提供项目专属的上下文与指令。Agent Skills 与 Agent Plugins 属于能力打包格式，可让能力分发给智能体并在不同宿主间复用。新联盟正是建立在这一技术栈之上，而 AGENTS.md 已于 2025 年底被捐赠给 Linux 基金会旗下的 Agentic AI Foundation。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://modelcontextprotocol.io/">What is the Model Context Protocol ( MCP )? - Model Context Protocol</a></li>
<li><a href="https://agents.md/">AGENTS.md</a></li>
<li><a href="https://www.unite.ai/openai-commits-to-interoperable-context-standards-for-ai-agents/">OpenAI Commits to Interoperable Context Standards for AI Agents</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#agent infrastructure`

---

<a id="item-8"></a>
## [微软发布 Sico-GUI：基于阿里千问 3.5 的本地安卓 GUI 智能体](https://www.ithome.com/1/038/385.htm) ⭐️ 8.0/10

微软于当地时间 12 月 5 日发布本地 AI 模型 Sico-GUI，它能够截屏识别安卓界面，并按指令代替用户点击、滑动或输入来操作应用。该模型提供从 8 亿到 90 亿参数共四种规格，基于阿里千问 3.5 而非微软自家的 Phi 系列开发，四款模型均以 MIT 协议在 Hugging Face 上免费开放下载。 值得关注的是，微软选择以第三方中国开源权重模型作为自家 GUI 智能体的基座，说明千问已成为连竞争对手实验室都在采用的下游智能体默认底座。同时，一个以宽松协议开源、可本地运行的安卓智能体，也降低了开发者实现手机自动化的门槛，无需把屏幕数据上传至云端 API。 在谷歌 AndroidWorld 基准测试中（涵盖 20 个真实应用的 116 项手工设计任务），最大的 Sico-GUI 模型完成了 61.5% 的任务，而最小的 8 亿参数版本仅完成 29%。这些模型权重可免费下载，但要在真机上运行还需额外配置。

telegram · zaihuapd · 12月8日 06:05

**背景**: GUI 智能体是一类 AI 系统，它通过视觉方式感知设备屏幕，并以点击、滑动、输入等操作完成用户指定的任务，而不依赖应用 API。AndroidWorld 是谷歌研究院推出的可复现基准环境，运行在真实的安卓模拟器上，并会随机生成任务参数，因此常被用来衡量手机操控智能体的能力。千问 3.5 是阿里云推出的开源权重模型系列，新增了原生多模态能力，便于理解屏幕截图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-research/android_world">GitHub - google-research/android_world: AndroidWorld is an ...</a></li>
<li><a href="https://docs.vultr.com/models/alibaba-qwen-35">Alibaba Qwen 3 . 5 Models | Vultr Docs</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Android automation`, `#Qwen`, `#open-source models`, `#GUI agents`

---