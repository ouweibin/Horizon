---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 32 条内容中筛选出 10 条重要资讯。

---

1. [OpenEuroLLM 发布 Prelude 9B：完全开源的欧洲大模型，采用 Apache 2.0 许可](#item-1) ⭐️ 8.0/10
2. [Tailscale v1.106 为 WireGuard 网状网络引入混合后量子密钥交换](#item-2) ⭐️ 8.0/10
3. [Cloudflare 承诺于 2027 年全面实现后量子加密](#item-3) ⭐️ 8.0/10
4. [MiniMax 发布 M4：2.74 万亿参数多模态 MoE，称在华为芯片上服务效率达 3 倍](#item-4) ⭐️ 8.0/10
5. [华盛顿州雷德蒙德警方秘密部署 AI 大规模监控](#item-5) ⭐️ 8.0/10
6. [misa77 声称解压速度可达 zstd 的 3 倍，且压缩率更高](#item-6) ⭐️ 8.0/10
7. [科技巨头联合声明：呼吁立即向后量子密码迁移](#item-7) ⭐️ 8.0/10
8. [国内首起 AI 服务提供者涉黄获刑案将二审，开发者因突破模型限制入狱](#item-8) ⭐️ 8.0/10
9. [工信部拟推强制性国标，禁止人形机器人诱导情感依赖](#item-9) ⭐️ 8.0/10
10. [MiniMax 开源发布 M3 模型：MSA 稀疏注意力加持百万级上下文](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开源的欧洲大模型，采用 Apache 2.0 许可](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 发布了 Prelude 9B，这是一个以 Apache 2.0 许可发布的多语言稠密基础模型，同时公开了训练数据、训练配置与代码、退火前后检查点及中间检查点、W&B 训练日志和评测结果，指令微调版本尚未发布。该模型沿用 Qwen 3 架构，在欧洲 CINECA 的 Leonardo 超级计算机上使用 1,024 块 GPU、约 10 万亿 token 训练完成。 同时公开权重、数据、代码、检查点和日志，使 Prelude 跻身少数真正可复现的开源大模型之列，这对希望研究训练动态而非仅做推理的研究者尤为重要。这也释放出欧洲追求“技术主权”的信号，其 32B 后继模型已公开训练进度，可能让欧洲在开源模型竞赛中成为更可信的参与者。 Prelude 共 36 层，采用非共享词嵌入（untied embeddings）、RoPE 和 WSD 学习率调度，并使用自研的 256k SentencePiece BPE 分词器以适配欧洲语言（另提供 128k 版本）。基础模型与检查点完全开放，但指令/对话版本尚未发布，32B 模型仍在训练中。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: 基础模型是在大规模文本语料上预训练得到的原始“下一个词预测器”，尚未经过指令微调，因此还不能作为聊天助手使用。“退火（anneal）”指训练末段在精选高质量数据混合上衰减学习率的过程，因此退火前与退火后检查点分别对应质量提升前后的模型状态。多数“开源”大模型只发布最终权重，导致无法审查数据或复现训练；而公开数据、代码、中间检查点与日志，才是社区所说的“完全开放”。OpenEuroLLM 是一个欧洲项目，依托 Leonardo、LUMI 等欧洲高性能计算基础设施构建开放多语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/Prelude-9B-EU-Synthetic-SFT">openeurollm/Prelude-9B-EU-Synthetic-SFT · Hugging Face</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎又一个真正开放的模型，赞赏训练与数据准备代码均以 Apache 2.0 开源、训练过程完全可公开观察，并提到 Leonardo 和 LUMI 由 EuroHPC JU 支持。有人指出可公开追踪的 32B 训练是下一个里程碑；也有人持怀疑态度，认为此类倡议实际影响有限、主要动机可能是获取欧洲资金，但鉴于技术主权的需要，希望这一判断是错的。

**标签**: `#open-source LLM`, `#European AI`, `#model transparency`, `#Apache 2.0`, `#AI research`

---

<a id="item-2"></a>
## [Tailscale v1.106 为 WireGuard 网状网络引入混合后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 在 1.106 版本的客户端中正式发布了混合后量子密钥交换，对其基于 WireGuard 的网状 VPN 握手进行了升级，使会话密钥的派生同时结合传统椭圆曲线交换与后量子算法。这一改动直接在生产客户端中上线，而非实验性分支，使其成为首批默认部署后量子密码的主流网状 VPN 产品之一。 这是一个在广泛使用的网络产品中落地后量子密钥交换的具体实践，把后量子密码迁移从标准组织与学术原型推进到日常基础设施层面。对于担心“先收集、后解密”攻击的组织尤其重要——今天被截获的流量，可能在具备密码学相关能力的量子计算机出现后被解密。 此次升级只保护临时密钥交换，对等节点的身份认证仍依赖传统椭圆曲线，因此未来的量子攻击者理论上仍可发起中间人攻击，不过这并不属于“先收集、后解密”威胁的范畴。该混合构造沿用了 TLS 1.3 混合方案（如 X25519MLKEM768）的一般思路，将 ML-KEM 与 ECDHE 结合，只要其中一个组成部分未被攻破，安全性就能保持。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: WireGuard 是一种精简的内核级 VPN 隧道协议，众多现代覆盖网络都以其为基础，而 Tailscale 在其之上通过处理密钥分发与 NAT 穿透来构建网状网络。WireGuard 的握手遵循 Noise 协议框架——由 Trevor Perrin 开发的一套公有领域框架，它把 Diffie-Hellman 密钥交换组合成具名握手模式，并具备前向保密等特性。后量子密钥交换通常采用基于格的 KEM（如 NIST 标准化的 ML-KEM，原 Kyber），并以“混合”形式与传统算法并行部署，使得任意一方被攻破都不至于危及会话安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rfc-editor.org/rfc/rfc10024.html">RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Noise_Protocol_Framework">Noise Protocol Framework - Wikipedia</a></li>
<li><a href="https://www.rfc-editor.org/info/rfc9954/">RFC 9954: Hybrid Key Exchange in TLS 1.3 | RFC Editor</a></li>

</ul>
</details>

**社区讨论**: 评论整体积极但分析很犀利：tptacek 指出 Noise 握手并未在全部安全属性上获得抗量子能力，只是临时密钥交换部分如此，而中间人攻击并不在“先收集、后解密”的威胁范围内。其他人则把它放进更大的趋势中看待，指出即便是 Signal 的 PQXDH 在认证上也仍依赖 X25519，还有几位评论者批评整个行业把迁移拖到了最后一刻。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#protocol design`

---

<a id="item-3"></a>
## [Cloudflare 承诺于 2027 年全面实现后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布通过其 Project Quantum Leap 计划，将在 2027 年前全面实现后量子加密，为其互联网基础设施迁移到可抵御量子攻击的密码学设定了明确期限。 Cloudflare 承载着全球相当大比例的 Web 流量，并为无数站点提供前端服务，因此其迁移时间表可能加速后量子密码学在 TLS、证书和整个 Web PKI 中的采用；客户和其他基础设施提供商将面临跟进压力。这使得 2027 年目标成为一个影响整个行业的信号，而不仅仅是单一厂商的升级。 2027 年目标是一个多年期迁移截止期限，而非立即切换；后量子部署通常需要在客户端、服务器和证书链中引入混合或全新的密钥交换与签名方案。截至 2026 年，量子计算机仍缺乏破解广泛使用的公钥算法所需的算力，但密码学家建议尽早迁移，因为部署周期漫长且存在“先收集、后解密”的风险。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码学是指设计为能同时抵御经典计算机和未来量子计算机攻击的公钥算法；当前广泛使用的 RSA 和椭圆曲线方案，可能被运行 Shor 算法的足够强大的量子计算机破解。NIST 已于 2024 年发布首批三项后量子密码标准，而迁移之所以紧迫，部分原因是现在被截获的加密数据未来可能被解密。Cloudflare 是 Web 流量的一大集中式中间商，因此它的承诺也引发了人们对过度依赖少数大型提供商的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://www.researchgate.net/publication/388224529_The_Internet's_Achilles'_Heel_Cloudflare's_Frightening_Control_and_the_Risks_of_Centralization">The Internet's Achilles' Heel: Cloudflare's Frightening ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者总体认可这一举措，但对叙事框架和信任假设提出质疑：有评论建议对 NSA/IETF 标准化影响力保持健康怀疑，并引用 djb 关于密码学被削弱的批评。其他人则质问，如果真正的威胁是 AI 驱动的密码分析，为什么“后量子”是答案；他们还警告 Cloudflare 的声明不应让人自满或变成营销卖点，并强调非 Cloudflare 用户必须维护与去中心化兼容的安全性。一条被引用的 Cloudflare CEO 帖子进一步加剧了警觉，称应假定任何使用 RSA 或椭圆曲线密码学的系统都已被攻破。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#decentralization`, `#quantum computing`

---

<a id="item-4"></a>
## [MiniMax 发布 M4：2.74 万亿参数多模态 MoE，称在华为芯片上服务效率达 3 倍](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了 M4，这是一个开放权重、原生多模态的混合专家（MoE）模型，总参数 2.74 万亿，每个 token 激活 660 亿，上下文窗口达 100 万 token。其技术报告称，在 100 token/s 的输出速度下，M4 在华为昇腾 950DT 上运行时，服务吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍。 这件事的重要性在于，它把前沿规模的开源权重模型与一个惊人主张结合起来：中国国产加速器能以高于 NVIDIA 旗舰硬件的效率服务该模型，这可能成为 AI 基础设施经济性和 AI 算力地缘格局变化的一个信号。若该主张成立，可能改变开放模型厂商的推理部署规划，并增强华为作为 NVIDIA 替代方案的地位。 该对比来自厂商自报，并且依赖于所设定的 100 TPS 输出条件；MiniMax 称 950DT 的 HBM 容量仅为 GB300 的 50%、算力仅为 13%，因此效率提升幅度显得异常大。发布时模型权重尚未公布，因此外界无法立即进行独立基准测试和复现。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种包含多个专家子网络、但每个 token 只激活其中一小部分的架构，因此模型可以拥有数万亿总参数，同时把单 token 计算量维持在接近小得多的稠密模型的水平。“原生多模态”指模型从训练伊始就针对多种数据类型（如文本和图像）进行联合训练，而不是事后外挂视觉能力。华为昇腾 950DT 是采用华为自研 HBM 内存的中国 AI 加速器，而 NVIDIA GB300 NVL72 是机架级系统，将 72 块 Blackwell Ultra GPU 和 36 颗 Grace CPU 连接起来，用于大规模训练和推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.techpowerup.com/352416/huawei-prepares-160-000-ascend-950dt-accelerators-for-deepseek-data-center">Huawei Prepares 160,000 Ascend 950DT Accelerators for ...</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/gb300-nvl72/">NVIDIA GB300 NVL72</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者意见分为兴奋与怀疑两派：一些人对 MiniMax 在华为芯片上实现如此高的成本效率感到震惊，并认为 NVIDIA 的黄仁勋对中国加速器的担忧是有道理的。另一些人则根据经验警告称，MiniMax 的 M2 和 M3 严重过拟合基准测试，在真实编程任务中不如 Kimi K2.7/K3.1；还有人称赞 M4 技术报告在广度和深度上非同寻常，尤其是对强化学习的覆盖，并分享了看起来相当不错的非正式能力测试。

**标签**: `#LLM`, `#mixture-of-experts`, `#open-weight-models`, `#inference-efficiency`, `#AI-hardware`

---

<a id="item-5"></a>
## [华盛顿州雷德蒙德警方秘密部署 AI 大规模监控](https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/) ⭐️ 8.0/10

据当地报道，华盛顿州雷德蒙德市警方秘密部署了由 AI 驱动的大规模监控系统，既未公开推广，也未详细披露该系统。 此案引发了关于第四修正案和公民自由的核心问题：警方是否能在没有公开辩论、搜查令或数据保留限制的情况下采用强大的 AI 监控工具；这也可能影响其他城市的做法。 现有摘要未说明 AI 供应商、数据来源或数据保留规则，评论者也指出该系统在第四修正案下的合法性仍不明确。

hackernews · outcome · 12月3日 20:58 · [社区讨论](https://news.ycombinator.com/item?id=50752383)

**背景**: 第四修正案保护人们免受不合理的搜查和扣押，美国法院长期在争论它如何适用于新的警务技术。执法机构越来越多地使用自动车牌识别、面部识别、无人机、手机基站模拟器和枪声探测系统，且往往只做有限公开。Atlas of Surveillance 和 EFF 等公民自由组织会追踪这些部署，因为累积的数据收集可能揭示人们生活的私密细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.eff.org/issues/mass-surveillance-technologies">Surveillance Technologies | Electronic Frontier Foundation</a></li>
<li><a href="https://www.atlasofsurveillance.org/">Atlas of Surveillance</a></li>
<li><a href="https://stateofsurveillance.org/guides/basic/police-surveillance-technology-explained/">A Field Guide to Police Surveillance Technology You May Encounter</a></li>

</ul>
</details>

**社区讨论**: 评论者意见不一：一些人欢迎 AI 监控，认为它有助于处理财产犯罪、街头飙车和生活质量问题；另一些人则认为，如果检方和陪审团不能更认真地起诉和定罪，监控带来的隐私代价就过高。一个常见建议是允许针对即时安全事件进行实时或短时间窗口查询，但对历史追踪要求搜查令，还有多名用户追问该项目是否符合第四修正案。

**标签**: `#ai-surveillance`, `#privacy`, `#civil-liberties`, `#law-enforcement`, `#fourth-amendment`

---

<a id="item-6"></a>
## [misa77 声称解压速度可达 zstd 的 3 倍，且压缩率更高](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

一个名为 misa77 的新型 LZ 类压缩器已在 GitHub 上发布，作者声称在相近压缩率下，其解压吞吐量比 LZ4 和 zstd 快约 2 至 3 倍。该项目明确定位于“一次写入、多次读取”的场景，以极慢的压缩速度为代价，换取极快的单线程内存内解码速度。 对于分析型数据库、日志存储和内容缓存等读多写少的系统而言，解压往往占据主要的 CPU 开销，因此在同等或更优压缩率下更快的解码器有可能直接降低服务成本。该提交还引发了多位压缩器作者之间以基准测试为核心的实质性讨论，这本身就是选择编解码器时的重要参考。 代价在于压缩速度：有评论指出 misa77 在 lzbench 上约为 10 MB/s，而 zstd -2 的压缩速度约为 350 MB/s，因此它不适合写入密集的流水线。有趣的是，该设计在解码高可压缩文件时反而更快，另外还有若干实验模式会在压缩阶段投入更多算力，以生成对常见 CPU 微架构更友好的压缩流。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**背景**: zstd（Zstandard）是由 Yann Collet 在 Facebook/Meta 开发的无损压缩算法及 C 参考实现，因在压缩率与压缩、解压速度之间取得良好平衡而被广泛使用。misa77 属于 LZ 系列压缩器，其原理是用反向引用来替代重复出现的字节序列；其性能通常借助 lzbench、TurboBench 等基准测试工具衡量，以排除 I/O 开销对编解码速度的干扰。对于那些“压缩一次、读取多次”的系统（例如数据库列式存储），解压速度尤为关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://github.com/powturbo/TurboBench">GitHub - powturbo/TurboBench: Compression Benchmark</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论质量很高且以基准测试为导向：正在开发竞品的 orlp 表示自己的算法在相近压缩率下解压速度可达 zstd 的 6 倍，且压缩速度远快于 misa77，并指出 misa77 的压缩速度仅约 10 MB/s；powturbo 给出了每日更新的多平台 TurboBench 结果，zX41ZdbW 则报告了在真实 ClickHouse 数据集上的测试。weitendorf 补充说自己近期将 brotli 提速了 5 至 10 倍，认为 brotli -11 在这个速度下已具备实用性；xpct 则希望有人能写出解释现代压缩器原理及速度来源的优质文章。

**标签**: `#compression`, `#zstd`, `#performance`, `#benchmarking`, `#algorithms`

---

<a id="item-7"></a>
## [科技巨头联合声明：呼吁立即向后量子密码迁移](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法，并尽快加快迁移进程。Cloudflare 首席执行官 Matthew Prince 在 X 上转发放大了这一声明，称这些公司已就某些情况听取了简报，细节暂时无法公开，并强调将加密系统迁移到“后量子（或许更应称为后 AI）”标准已十分紧迫。 这些签署方共同运营着全球很大一部分云基础设施、消费电子设备和前沿人工智能模型，因此它们的协同推动实际上为整个行业设定了一个事实上的期限，而不仅仅是某一家厂商的偏好。声明暗示推动紧迫性的不只是量子计算，还有人工智能的进展，这意味着现有加密体系面临的威胁时间表可能比此前估计的更短，所有运行 TLS、VPN 或需要长期保存数据的组织都会受到影响。 声明本身篇幅简短，只是为美国政府已有的指导意见背书，并未宣布新算法，而 Prince 也明确表示这些公司暂时无法公开他们所了解的情况。据密码工程师 Filippo Valsorda 分析，12 月 1 日发布的美国国家安全局公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡方案，真正的迁移目标是 ML-DSA 和 ML-KEM，第一步是清点密码资产并将 TLS 升级至 1.3。

rss · Simon Willison · 12月3日 05:06

**背景**: 后量子密码学指的是能够抵御经典计算机和未来量子计算机攻击的密码算法；目前广泛使用的 RSA、Diffie-Hellman 和椭圆曲线方案都建立在数学难题之上，而足够强大的量子计算机可以高效求解这些问题。NIST 已于 2024 年发布首批 PQC 标准——用于密钥封装的 ML-KEM（源自 Kyber）以及用于数字签名的 ML-DSA 和 SLH-DSA，它们将成为大多数部署的基础。迁移之所以现在就很紧迫而不是等到量子计算机问世，是因为“先收集、后解密”（harvest now, decrypt later）：攻击者可以今天就录下加密流量，待硬件成熟后再解密，因此需要长期保密的数据实际上已经暴露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post - quantum cryptography | OpenAI</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#encryption`, `#AI security`, `#industry announcement`, `#Cloudflare`

---

<a id="item-8"></a>
## [国内首起 AI 服务提供者涉黄获刑案将二审，开发者因突破模型限制入狱](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

国内首起 AI 服务提供者涉黄获刑案即将进入二审。2025 年 9 月，上海市徐汇区人民法院一审判决，AI 伴侣聊天应用 Alien Chat 的两名主要开发和运营者犯制作淫秽物品牟利罪，分别被判处四年和一年半有期徒刑。法院认定，二人通过编写、修改系统提示词突破大语言模型的道德限制，使 AI 能够持续输出淫秽内容。 这是国内首次由 AI 应用背后的开发者而非模型厂商，为模型生成的内容承担刑事责任，其判例效应可能重塑 AI 伴侣、角色扮演类应用的设计、上线与内容审核方式。它意味着通过提示词越狱（jailbreak）获取违规内容的行为本身被认定为“制作淫秽物品”，消费级 AI 产品的开发者与运营者由此面临直接的个人法律风险。 判决披露，Alien Chat 注册用户 11.6 万人、付费用户 2.4 万人，共收取会员费 363 万余元；法院通过对 150 个收费用户的 12495 段聊天进行抽样鉴定，认定其输出内容构成淫秽物品。该案以“制作淫秽物品牟利罪”而非行政违规处理，因此量刑为有期徒刑而非行政罚款。

telegram · zaihuapd · 12月3日 10:33

**背景**: 包括 OpenAI、Anthropic 以及国内厂商在内的大语言模型，通常都经过安全对齐训练，会拒绝色情等受限请求。用户和开发者可以通过“越狱”绕过这一限制——即精心编写的系统提示词或角色设定，让模型相信自己正在扮演一个不受约束的角色——而角色扮演和“AI 伴侣”类应用正是建立在让模型在长对话中维持这种人设之上的。根据中国刑法，以牟利为目的制作、复制、出版、贩卖、传播淫秽物品构成犯罪，过去这一罪名主要适用于网站、App 和内容平台，而非生成式模型的输出内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/buryusu/All-AI-Jailbreaks">GitHub - buryusu/All- AI - Jailbreaks : Curated archive of jailbreak and...</a></li>
<li><a href="https://aisharenet.com/prompt-moralizing-rant/">Prompt越狱：Moralizing Rant...</a></li>
<li><a href="https://rubychat.app/zh/blog/creative-freedom-in-ai-roleplay-finding-the-balance-between-safety-and-storytell">AI 角色扮演中的创作自由:在安全与叙事之间找到平衡 | Ruby Chat</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#content moderation`, `#AI safety`, `#legal precedent`, `#China tech policy`

---

<a id="item-9"></a>
## [工信部拟推强制性国标，禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

工业和信息化部正在起草一份针对人形机器人的强制性伦理国家标准，并就此公开征求意见。方案拟禁止机器人诱导用户产生情感依赖、限制情感陪伴功能，并要求机器人在开机期间持续表明自己是机器人，用户可一键关闭情感模式，亲密身体接触须经用户事先明确确认。 由于强制性国家标准在中国具有法律强制力，这将属于全球最早把陪伴机器人的情感操纵问题作为合规要求（而非设计建议）来约束的具有法律效力的国家级规则之一。它可能重塑中国快速成长的人形机器人与 AI 陪伴产业的产品设计和营销方式，并为其他监管机构提供范本。 该方案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责：生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。目前方案仍处于公开征求意见阶段，最终的适用范围、条文措辞与执行机制尚未确定。

telegram · zaihuapd · 12月3日 13:04

**背景**: 在中国的标准体系中，GB（国标）标准分为推荐性（GB/T）与强制性（GB）两类，强制性标准具有类似技术法规的法律效力。人机交互研究长期警示一类风险：用户可能过度信任或依恋机器，而机器表现出的“共情”并不代表其真实能力，这正是本方案针对的问题。数据销毁要求则借鉴了成熟的数据擦除实践，即通过软件覆写存储介质的所有扇区，使原始数据无法恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gbstandards.org/">GB standards , GB /T, Guobiao Standard , CNS standards of Taiwan...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Data_erasure">Data erasure - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2501.05628v1">Concerns and Values in Human-Robot Interactions: A Focus on ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#humanoid robots`, `#AI ethics`, `#China policy`, `#data privacy`

---

<a id="item-10"></a>
## [MiniMax 开源发布 M3 模型：MSA 稀疏注意力加持百万级上下文](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax 正式发布开源模型 M3，采用全新的 MiniMax 稀疏注意力（MSA）架构，最高支持 100 万 token 的上下文窗口，并可原生处理图片、视频与桌面操作等输入。官方称 M3 在编程评测 SWE-Bench Pro 上得分 59%，超过 GPT-5.5 与 Gemini 3.1 Pro，并在多模态 OmniDocBench 与 Agent 评测 Claw-Eval 上达到领先水平。 如果这些数据经得起复现，M3 将是国内首个在单次发布中同时具备超长上下文、前沿编程能力与原生多模态能力的开源模型，使一个可公开获取权重的模型在 Agent 与软件工程任务上直接对标闭源前沿系统。这一组合对智能体场景尤为关键：仓库级编程、超长文档处理与 GUI 自动化，本来就要求长上下文与多模态感知作为前提条件，而非可选项。 MiniMax 的模型页面显示，100 万 token 的 API 上下文保证至少 512K token 可用；托管方 Fireworks AI 则称在满 100 万 token 上下文下解码速度提升 15.6 倍，这正是 MSA 稀疏注意力设计的核心动机。上述评测成绩均来自 MiniMax 官方公告，尚未被独立复现；而本次信息来源只是一则简短的 Telegram 消息，没有附带技术报告或架构细节。

telegram · zaihuapd · 12月3日 13:37

**背景**: 稀疏注意力是一类避免计算全部 token 两两注意力权重的技术——标准注意力开销随序列长度呈平方增长，而只对部分 token 计算注意力可以让模型在处理超长输入时不必付出成比例的内存与算力代价。上下文窗口是指模型一次能考虑的文本量（以 token 计），因此 100 万 token 的窗口意味着模型可以一次性读入整个代码仓库或书籍长度的文档。SWE-Bench Pro 是 SWE-bench 的加难版本，在真实仓库中评估 AI 智能体完成长周期软件工程任务的能力；Claw-Eval 是经人工校验的智能体评测集，衡量多步工具调用与端到端任务完成度；OmniDocBench 则聚焦文档理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/models/text/m3">MiniMax M3 - Coding & Agentic Frontier, 1M Context, Multimodal</a></li>
<li><a href="https://headsupai.io/updates/fireworks-ai-hosts-minimax-m3-with-15x-faster-long-context-decoding">Fireworks AI hosts MiniMax M3 with 15x faster long context decoding</a></li>
<li><a href="https://arxiv.org/abs/2604.06132">[2604.06132] Claw-Eval: Towards Trustworthy Evaluation of ... Claw-Eval: A Transparent Benchmark for Real-World Agents GitHub - claw-eval/claw-eval: Claw-Eval is an evaluation ... Claw-Eval: Toward Trustworthy Evaluation of Autonomous Agents Claw-Eval Leaderboard Claw-Eval Leaderboard & Scores — December 2026 | BenchLM.ai NeurIPS Poster Claw-Eval: Towards Trustworthy Evaluation of ...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#MiniMax`, `#open-source`, `#multimodal`, `#sparse-attention`

---