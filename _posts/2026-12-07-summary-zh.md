---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 32 条内容中筛选出 6 条重要资讯。

---

1. [匿名 Lean 形式化声称解决奇点消解问题](#item-1) ⭐️ 9.0/10
2. [谷歌 DeepMind 开源 Formal Papers：为近 2.8 万篇数学与计算机科学论文生成 Lean 4 形式化](#item-2) ⭐️ 9.0/10
3. [腾讯 Hy4 与 HyProver 在 140 道开放数学题中解出 65 道](#item-3) ⭐️ 8.0/10
4. [美国国家安全局考虑对 AI 密码学研究施加全面限制](#item-4) ⭐️ 8.0/10
5. [天问二号成功完成小行星 2016HO3 首次采样](#item-5) ⭐️ 8.0/10
6. [MiniMax M4：2.74 万亿参数、100 万 token 上下文的原生多模态 MoE](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [匿名 Lean 形式化声称解决奇点消解问题](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

一份托管在 Bhargav Bhatt 的 IAS 个人网页上的匿名文件，给出了一个 Lean 形式化证明，声称解决了代数几何中的奇点消解问题。该提交没有署名作者或机构，并附带了 Lean Zulip 讨论串的链接以及一个实时编译的地址。 奇点消解在代数几何中已悬置约 60 年，Heisuke Hironaka 仅因在 1964 年证明特征零情形便获得菲尔兹奖，因此一个机器检验的完整证明将是里程碑式的成果。由于该工作匿名且其定理陈述尚未经审查，它也成为一个检验案例，考察数学界如何评估形式化数学的来源可信度。 Lean 内核可以验证证明项是否通过类型检查，但无法确认形式化陈述是否真正编码了原本要表达的数学命题，而这恰恰是最可能出现错误或漏洞的地方。该形式化尚未经过外部专家审查，评论者还指出，用 AI 辅助产出这样的证明可能耗费数百万美元的推理算力。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**背景**: 奇点消解问题问的是：是否每个代数簇都能被一个光滑（非奇异）簇通过双有理映射覆盖——直观地说，就是一个几何对象上的尖角和自交点是否总能被抹平而不丢失本质信息。Hironaka 在 1964 年证明了特征零域上的情形，而一般的正特征情形至今仍未解决。Lean 是一个基于依赖类型论的交互式定理证明器，证明被写成项，由一个小型可信内核检查其正确性；因此只要编译成功，在给定公理与陈述的前提下，就能对证明的逻辑给出极高置信度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://lefttosolve.com/p/AlgebraicGeometry.resolution_of_singularities">Resolution of singularities in positive characteristic. · Left to Solve</a></li>

</ul>
</details>

**社区讨论**: 评论者既兴奋又谨慎：有人认为代码规模并不重要，真正的问题在于定理陈述是否忠实地刻画了原问题，因为 Lean 内核的检查本身是可靠的。其他人则强调这一成果的分量（提到 Hironaka 仅因特殊情形就获得菲尔兹奖），并对某个匿名方（可能耗费数百万美元推理算力）在毫无署名的情况下抛出这样的证明表示惊讶。

**标签**: `#formal-verification`, `#lean-prover`, `#algebraic-geometry`, `#mathematics`, `#research`

---

<a id="item-2"></a>
## [谷歌 DeepMind 开源 Formal Papers：为近 2.8 万篇数学与计算机科学论文生成 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 9.0/10

谷歌 DeepMind 在 GitHub 上开源了 Formal Papers，这是一套由 AI 自主生成、并经 Lean 4 内核检查的论文形式化代码集合，分布在 43 个仓库中，覆盖近 2.8 万篇数学与计算机科学论文。在初始版本中，有 1,109 篇论文被标注为“关键结论被证伪”或可能存在形式化偏差，即 Lean 中的定理表述可能偏离原论文的结论。 这是目前规模最大的机器生成形式化证明公开语料库之一，把形式化验证从逐篇人工手写的工程，变成了可以覆盖整片文献的自动化流水线。而那 1,109 篇被标记的论文还说明，大规模 AI 形式化有可能充当已发表数学与计算机科学成果的错误检测机制，发现同行评审未能察觉的问题。 每份形式化代码都经过 Lean 4 内核检查，但内核通过只能保证证明与所写的 Lean 命题一致，并不能保证该命题忠实还原了原论文的结论——这正是 DeepMind 预计 1,109 个被标记案例中既有真正的错误、也有形式化偏差的原因。整个合集按 43 个独立仓库组织，并且被明确标注为初始版本。

telegram · zaihuapd · 12月7日 00:19

**背景**: Lean 是一个开源证明助手兼函数式编程语言，其理论基础是带归纳类型的构造演算；在 Lean 中，定理必须由机器可检验的步骤证明，内核要么接受、要么拒绝。形式化验证是指相对于某个形式化规范去证明或证伪一个系统的正确性，而形式证明则是一个有限的语句序列，其中每条语句要么是公理、要么是假设、要么由前面的语句按推理规则推出。真正的难点在于翻译环节：把自然语言表述的定理转换成一个精确的形式命题，而大语言模型如今正被大规模用于这一环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_proof">Formal proof - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#DeepMind`, `#AI for mathematics`, `#open source`

---

<a id="item-3"></a>
## [腾讯 Hy4 与 HyProver 在 140 道开放数学题中解出 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯开源了 Hy4（总参数 800B、激活参数 50B）以及多智能体定理证明系统 HyProver，并报告两者合计解决了 140 道开放数学基准问题中的 65 道。其中 52 道由 Hy4 模型单独解决，另外 13 道则是在 Hy4 与借助 Lean 进行检验和引导的 HyProver 配合后才得以解决。 这一结果表明开源权重模型正逐渐成为数学工作者可信赖的研究助手，同时也说明将通用模型与 Lean 这类形式化证明检查器结合，能够攻克模型单打独斗时无法解决的问题。腾讯还公开了模型权重与推理数据，使其他实验室可以复现并在该流程基础上继续推进，而不是把它当成一个封闭的演示。 腾讯表示，Hy4 在未能解题时有 95.7% 的情况会明确承认自身的能力缺口，同时也承认在研究级数学和长程编程等困难内部基准上，Hy4 与顶尖闭源模型之间仍存在明显差距。社区自建的 Lean 形式化测试显示，Hy4-Flash 在 AutoFormBench 的 74 道题子集上得分约为 32%，远低于 Astra 6.2 的 74%，但领先于其他若干开源与闭源模型。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**背景**: Lean 是一个开源证明助手兼函数式编程语言，数学命题在其中被写成形式化定理，每一步证明都由一个体积小且可信的内核机械校验，并配有名为 Mathlib 的大型形式化数学共享库。由于 Lean 能自动验证证明，大模型可以尝试写证明、收到报错、再重试，从而把定理证明变成一个带有自动反馈的搜索循环。所谓“开放问题”基准指的是此前尚未解决的问题，用它来检验模型能否贡献新的数学，而不是复述已知答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4">GitHub - Tencent-Hunyuan/Hy4</a></li>
<li><a href="https://hy.tencent.ai/research/hy4">Tencent Hy</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者对这样一个智能指数不高、规模约为对比模型三分之一的模型能取得这些结果表示惊讶，其中一位还澄清“65”是解题总数而非某道题的年龄。最尖锐的反驳观点是：模型并非靠纯粹的智能推理，而是把 Lean 当作试错的反馈回路，进展主要取决于投入的时间与 token 预算，真正的主角是 Lean 而不是模型本身。也有人持怀疑态度，认为这一档位的开源模型难以真正攻克开放研究问题。

**标签**: `#AI/ML`, `#mathematics`, `#theorem-proving`, `#Lean`, `#open-source-models`

---

<a id="item-4"></a>
## [美国国家安全局考虑对 AI 密码学研究施加全面限制](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

路透社 2026 年 12 月 6 日援引两名知情人士报道，美国国家安全局（NSA）正考虑对 AI 公司开展的 AI 驱动密码学研究施加全面限制。拟议措施可能包括要求研究人员持有安全许可、并让 NSA 优先获取任何重大的破解密码发现；据报道，谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停了相关工作。 如果付诸实施，这将是自 1990 年代“加密战争”以来美国对密码学研究最严格的限制，直接触及学术自由、论文发表规范以及美国 AI 实验室的竞争地位。由于公钥密码支撑着 TLS、银行交易、即时通讯和软件供应链，任何针对其强度研究的政府限制都会影响几乎每一位互联网用户和厂商。 该报道仅基于两名匿名消息人士，限制的具体范围、所依据的法律授权，以及是否覆盖论文发表或仅限联邦资助项目，目前均不明确。OpenAI 和 Anthropic 周六表示它们仍在进行加密测试，并认为放缓正当研究并不能阻止对手取得类似发现。

hackernews · m-hodges · 12月6日 20:29 · [社区讨论](https://news.ycombinator.com/item?id=50787397)

**背景**: 现代公钥密码（RSA、椭圆曲线方案，以及 NIST 于 2024 年定稿的基于格的抗量子标准如 ML-KEM 和 ML-DSA）都建立在被认为难以求解的数学难题之上，因此一旦出现实用求解方法，当今大部分安全通信都会被攻破。据报道，OpenAI 和 Anthropic 近期的研究描述了一种针对两项新抗量子标准背后数学基础的理论量子攻击，不过两家公司称这不构成迫在眉睫的威胁。与 1990 年代的类比指的是“加密战争”时期：当时美国按出口管制规则将加密技术视同军火，并推行 Clipper 芯片，最终才逐步放宽限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍持怀疑态度：一些人认为此举暗示 NSA 早已掌握广泛使用密码方案中未公开的经典密码分析弱点，另一些人则将其比作 1990 年代的加密禁令。多位评论者质疑该机构究竟有何法律权限限制在美国境内开展的研究，还有人担忧前沿实验室与政府的合作会导致官员“挑选赢家和输家”。

**标签**: `#cryptography`, `#AI policy`, `#NSA`, `#national security`, `#security research`

---

<a id="item-5"></a>
## [天问二号成功完成小行星 2016HO3 首次采样](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

国家航天局确认，天问二号探测器于周六成功完成对近地小行星 2016HO3 的首次采样。探测器在距小行星表面 30 米处自主对准采样区，随后垂直下降，于 11 时 59 分触地，采样后顺利升空。 这是中国首次小行星采样返回任务，也是其执行过的技术难度最高的深空操作之一，因为 2016HO3 是迄今人类采样目标中体积最小的天体。若任务最终成功，中国将成为第三个将小行星物质带回地球的国家，相关技术也将直接支撑未来小天体探测与行星防御任务。 2016HO3 直径仅约 27 米，自转周期约 28 分钟，这使得“触碰即走”式采样几乎没有容错空间；自 2026 年 7 月 1 日与该小行星交会以来，探测器已获取高分辨率图像、光谱和热辐射数据。天问二号将在 2027 年 4 月启程返回地球之前继续开展采样和科学探测，此后还计划探访主带彗星 311P。

telegram · zaihuapd · 12月6日 07:39

**背景**: 2016HO3 又被称为 Kamoʻoalewa（卡莫奥阿莱瓦），是 2016 年由泛星计划（Pan-STARRS）巡天发现的一颗极小的阿波罗型近地小行星，同时是地球的准卫星，即其绕日轨道使其长期在地球附近徘徊。由于其轨道特征与地球相似、光谱与经历空间风化的月球物质相近，科学家推测它可能是从月球被撞击抛射出来的碎片。天问二号于 2025 年 5 月 29 日发射，是中国行星探测工程的第二次任务，紧随天问一号火星环绕器与火星车之后，整个任务设计周期约十年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1375679.shtml">China's Tianwen-2 probe conducts first asteroid sampling - Global Times</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tianwen-2">Tianwen - 2 - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asteroid_2016_HO3">Asteroid 2016 HO3</a></li>

</ul>
</details>

**标签**: `#space exploration`, `#Tianwen-2`, `#asteroid sampling`, `#China aerospace`, `#science news`

---

<a id="item-6"></a>
## [MiniMax M4：2.74 万亿参数、100 万 token 上下文的原生多模态 MoE](https://t.me/zaihuapd/45601) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，推出总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token 的原生多模态 MoE 模型，但模型权重尚未公布。官方称其在长周期编程和智能体任务上位居开源模型前列，并在华为昇腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps。 若这些声明得到独立验证，M4 将成为开源路线中参数规模最大的模型之一，其华为昇腾吞吐数据也表明中国实验室正在围绕国产 AI 硬件做深度优化，而非只依赖英伟达 GPU。100 万 token 上下文加上智能体与编程能力，对代码库级理解和长周期自主任务尤其关键，可能影响开发者和企业对模型及硬件栈的选择。 M4 采用稀疏 MoE 设计，2.74 万亿总参数中每 token 仅激活 660 亿，使单次推理计算量远低于总参数规模。官方吞吐对比的对象是运行在 GB300 上的更小开源模型，而非同等规模模型，因此并非完全对等的基准；同时权重未开放、尚无独立复现，相关性能声明仍需第三方验证。

telegram · zaihuapd · 12月6日 12:31

**背景**: MoE（混合专家）模型通过门控机制让每个输入只经过部分专家子网络，因此可以在扩大总参数规模的同时，把单 token 计算量控制在相对较小的范围。100 万 token 上下文意味着模型可一次处理整个代码库或数百页文档，但窗口大小本身并不保证长文本推理能力，还需结合长上下文基准来判断。华为昇腾 950DT 是昇腾第四代 AI 芯片的高带宽版本，采用自研 HiZQ 2.0 HBM 内存系统，容量 144GB、带宽最高 4TB/s，计划于 2026 年在华为云上线。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://flopper.io/gpu/huawei-ascend-950dt">Huawei Ascend 950DT Specs: FP4, FP8, 144 GB | Flopper.io</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kimi_(AI)">Kimi (AI) - Wikipedia</a></li>
<li><a href="https://benchlm.ai/best/large-context-window">Best Large Context LLMs (December 2026): 1M+ Windows Ranked</a></li>

</ul>
</details>

**标签**: `#MiniMax M4`, `#MoE`, `#Multimodal LLM`, `#Long Context`, `#Huawei Ascend`

---