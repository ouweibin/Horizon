---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 41 条内容中筛选出 10 条重要资讯。

---

1. [研究员险些还原 eMudhra 私钥标量 d=4 的 ECDSA 密钥](#item-1) ⭐️ 8.0/10
2. [Chrome 计划停止信任 ECDSA P-256 CA 并推进后量子 HTTPS](#item-2) ⭐️ 8.0/10
3. [Raschka 分析开源权重模型落后闭源前沿模型多少](#item-3) ⭐️ 8.0/10
4. [工程师离开大厂，用 AI 智能体独自打造 30 万行物理引擎](#item-4) ⭐️ 8.0/10
5. [Qwen 发布 Qwen4-35B-A3B：总参数 35B、激活 3B 的稀疏 MoE 开源权重模型](#item-5) ⭐️ 8.0/10
6. [Tailscale v1.106 引入混合后量子密钥交换](#item-6) ⭐️ 8.0/10
7. [MiniMax 发布 M4：2.74 万亿参数开源多模态 MoE 模型](#item-7) ⭐️ 8.0/10
8. [OpenEuroLLM 发布 Prelude 9B：完全开放的欧洲基础模型](#item-8) ⭐️ 8.0/10
9. [AWS re:Invent 2026：Trainium3SR 领衔扩展 Annapurna 芯片阵容](#item-9) ⭐️ 8.0/10
10. [亚马逊、苹果、谷歌、微软等八巨头联合支持 NIST 后量子密码标准](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [研究员险些还原 eMudhra 私钥标量 d=4 的 ECDSA 密钥](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

安全研究员 Hanno Böck 发布了一篇分析文章，讲述他如何险些还原出 eMudhra 的一个 ECDSA 私钥——其秘密标量小到只有 d=4。受影响的密钥使用 NIST p384r1 曲线上的 ECDSA；他指出，如果当初把预研脚本中涉及的密钥加入 badkeys 黑名单，定时任务（cronjob）本可以更早发现这个 d=4 的密钥。 eMudhra 是依据印度《信息技术法》签发数字签名证书的证书颁发机构（CA），因此一个私钥值仅为 4 的密钥几乎瞬间就能被猜出，其签发的任何签名或证书都失去保障。这一发现揭示了更广泛的一类密钥生成失败问题：攻击者无需攻破算法本身，就能击穿现实中的密码学保护。 Böck 强调，理解这个漏洞根本不需要懂椭圆曲线：私钥就是整数 4，对应的公钥只需做几次点加法就能算出来，再与已公开的公钥比对即可。文章还提到了他的 badkeys 项目——一套用于检测弱公钥或已知已被攻破公钥的黑名单；这次“险些错过”的关键就在于这类密钥能否及时被纳入该名单。

hackernews · hannob · 12月4日 09:15 · [社区讨论](https://news.ycombinator.com/item?id=50758376)

**背景**: 在 ECDSA 中，私钥就是一个秘密整数 d，公钥则是曲线上固定基点 G 自加 d 次得到的点 d·G。如果 d 取自完整取值范围，密钥空间大得天文数字般难以穷举；但如果密钥生成器出了故障，选了一个像 4 这么小的 d，任何人都能在微秒级内重现这个公钥。证书颁发机构处于信任链的顶端：谁掌握了 CA 的签名密钥，就能伪造出被浏览器和操作系统认可为真实的证书。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html">How I almost found the eMudhra d = 4 Private Key - Hanno's blog</a></li>
<li><a href="https://emudhra.com/en-in/faq/emudhra-ca-certifying-authority">eMudhra as Certifying & Certificate Authority | eMudhra - India</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者对这个漏洞的“普通”程度感到惊讶，有人提出能否用爬虫遍历所有 HTTPS IP，并以几秒的时间预算尝试暴力破解，甚至通过浏览器分布式地完成这项计算。也有人询问小数值 d 是否能带来速度上的好处（答案是否定的，这纯属失误），以及 baby-step giant-step 算法与破解此类密钥的关系；还有读者贴出了关于随机数质量糟糕的 xkcd 漫画第 221 期。

**标签**: `#cryptography`, `#security`, `#ECDSA`, `#certificate-authorities`, `#vulnerability`

---

<a id="item-2"></a>
## [Chrome 计划停止信任 ECDSA P-256 CA 并推进后量子 HTTPS](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome 宣布计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥，同时推进 HTTPS 连接的后量子密码迁移。这是 Chrome 更广泛的 HTTPS 证书信任与密码学安全更新的一部分。 由于 ECDSA P-256 广泛用于 TLS 证书和 CA 基础设施，这一变化可能迫使证书颁发机构和站点运营者在 2027 年截止日期前重新签发或轮换 CA 密钥并更新信任库。它也表明主流浏览器正在推动 Web PKI 向后量子算法迁移，将影响整个 HTTPS 生态。 此次弃用针对的是使用 ECDSA P-256 的 CA 密钥，并不必然意味着所有使用 P-256 的终端实体证书会立即被不信任；运营者应核对 Chrome 根证书计划的具体范围和时间表。社区讨论还关注向 X25519MLKEM768 等混合后量子密钥交换的过渡，并质疑浏览器为何不采用 NSA 建议的 P-384 与 MLKEM-1024 组合，以及数据包大小或 MTU 限制是否是原因之一。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**背景**: HTTPS 依赖证书颁发机构签发的 TLS 证书，浏览器通过信任一组 CA 密钥来认证网站身份。ECDSA P-256（又称 secp256r1）是一种广泛部署的椭圆曲线签名算法，被大量 CA 证书和终端实体证书使用。后量子密码迁移是指转向能够抵御未来量子计算机攻击的算法；混合密钥交换将经典算法与 ML-KEM 等后量子密钥封装机制结合，以便在任一组件被攻破时仍能保护流量。NIST 于 2024 年最终确定了首批后量子标准，加速了浏览器和行业的迁移计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://grokipedia.com/page/Post-Quantum_Cryptography_Migration">Post-Quantum Cryptography Migration</a></li>

</ul>
</details>

**社区讨论**: 评论者情绪警觉且带有猜测，有人引用 Bruce Schneier 的帖子称 ECC P-256 可能已被“攻破”，但也承认细节未知，而且密码学家所说的“攻破”与普通人的理解不同。其他人提到 Firefox 类似的后量子迁移计划，并追问浏览器为何集中采用混合 X25519MLKEM768，而不是 NSA 建议的 P-384/MLKEM-1024 组合，以及 MTU 等实际限制是否是原因。还有人对问题究竟只影响 secp256r1 还是也影响 secp256k1 感到困惑。

**标签**: `#HTTPS`, `#cryptography`, `#Chrome`, `#post-quantum`, `#ECDSA`

---

<a id="item-3"></a>
## [Raschka 分析开源权重模型落后闭源前沿模型多少](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

知名机器学习实践者兼作者 Sebastian Raschka 发布了一篇博客文章，分析开源权重（open-weight）语言模型相比闭源前沿模型落后多少，文章在 Hacker News 上引发了大规模讨论（约 702 分、562 条评论）。评论者争论这一差距究竟是几周还是接近六到七个月，以及其中有多少只是基准测试方法造成的假象。 这一差距的大小决定了企业和研究者能否自行部署接近前沿水平的模型，而不必向少数几家闭源实验室支付 API 费用，因此答案直接影响 AI 行业的成本、隐私与竞争格局。由于开源权重发布也是整个生态的重要输入，这场讨论还会影响人们对前沿能力扩散速度的预期。 该分析基于公开的基准测试分数，而评论者批评这类分数并不可靠，因为模型越来越多地针对测试进行「刷榜」（benchmaxx）而非真正提升泛化能力。评论者对差距的具体数字也分歧明显：有人认为根据具体模型发布时间，真实差距更接近六到七个月；另一些人则表示自己使用某款廉价的中国开源模型，配合缓存后约为每美元 1 亿 token，每月花费约 7 美元。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开源权重模型是指训练好的参数可以公开下载的大语言模型，任何人都能查看、运行或微调，而闭源模型只能通过 API 访问。此类讨论中反复出现的一个说法是，开源模型部分是通过从更强的闭源模型蒸馏而来——知识蒸馏即训练一个较小的「学生」模型去模仿较大「教师」模型输出的技术。衡量进展通常依赖标准化基准测试和排行榜，而这些基准的方法论以及它们是否容易被过拟合，本身就充满争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://en.wikipedia.org/wiki/Knowledge_distillation">Knowledge distillation - Wikipedia</a></li>
<li><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Intelligence Benchmarking | Artificial Analysis</a></li>

</ul>
</details>

**社区讨论**: 讨论整体上对「奔向 AGI 的竞赛」这一叙事持怀疑态度：一位高赞评论者认为，只要有恰当的护栏，两年前的模型对许多任务已经足够；另一位则称基准分数比较只是分散了对实际解决问题的注意力。还有人强调信息与算力的不对称，指出闭源实验室反而大量吸收了开源的创新，例如 DeepSeek 的 GRPO 强化学习方法；多位评论者则质疑以基准驱动的评测究竟能否反映真实能力。

**标签**: `#open-weight-models`, `#LLM`, `#AI-benchmarks`, `#model-distillation`, `#AI-research`

---

<a id="item-4"></a>
## [工程师离开大厂，用 AI 智能体独自打造 30 万行物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

一位拥有 23 年硬件经验的机械/产品设计工程师今年 4 月离开大厂，在 1000 多次编码智能体会话中，独自构建了约 30 万行的第一性原理工程物理引擎。最令他意外的是第二周：更新的前沿模型（他称为 Fable 5.2 和 Carbon 4）能够用单个自由形式的智能体步骤解决流水线中的多步环节，使他得以把一个耗时 5 个月、包含 89 步的无状态流水线重构为 15 步，删掉约 10 万行代码，同时让引擎在新领域变得更强。 这段经历说明前沿模型的进步可以多快地让开发者手工搭建的智能体脚手架变得过时，而这正是当下任何重金投入 LLM 编排流水线的团队都必须提前考虑的问题。它也提供了一个具体而非炒作的数据点：单人借助智能体开发究竟能产出什么（一个由求解器支撑、测试比重极高的代码库），以及代价是什么——作者形容这不是工作变少，而是被一连串艰难的取舍决策持续轰炸。 该架构刻意做了职责切分：LLM 只负责构造符号残差方程 R(x) = 0，所有数学计算与目标求解都交由一个独立的确定性求解器完成，从而把数值正确性放在模型能力之外。作者还提到，测试套件规模约为产品本身体量的 75%，并且他必须在 1000 多次会话中主动控制“架构漂移”——即随着上下文重置，智能体产出与既有设计决策不一致代码的倾向。

hackernews · James_Stryker_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**背景**: 编码智能体是由 LLM 驱动的工具，能够自主规划和执行多步代码修改，开发者常用“编排流水线”把它们包起来，也就是一套固定的提示词与检查序列，用来保证输出可靠。在这个项目里，LLM 并不直接计算物理量，而是写出符号化的残差方程——即在正确解处取值应接近于零的表达式，再由传统数值求解器把残差推向零。把 LLM 放在“软性解释”一侧、把确定性求解器放在“硬性约束执行”一侧，是让 LLM 系统可测试、更安全的常见做法，这也是作者所说“求解器/LLM 边界”的含义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Residual_(numerical_analysis)">Residual (numerical analysis) - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2606.09027v1">SafeRun: Enabling Determinism in LLM Planning for Running</a></li>
<li><a href="https://mnemehq.com/concepts/architectural-drift/">Architectural Drift — Mneme HQ Concepts</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍热情，尤其推崇“AI 为你的想法提供了巨大杠杆，但若没有想法，它不过是数据中心里的一台电暖器”这句话，认为它精准概括了当下。多位有经验的智能体开发者认同这种心理负担，称智能体开发是一轮轮“艰难决策与取舍的狂轰滥炸”，更累但也更有回报；不过也有人反驳作者把旧脚手架说成过时，认为原先的流水线并未白费，因为它为智能体提供了必要的上下文。还有人从就业角度提出反向观点：大量软件工作只是枯燥的业务粘合代码而非硬核求解问题，这些岗位确实面临风险。

**标签**: `#AI coding agents`, `#LLM orchestration`, `#software engineering`, `#physics engine`, `#developer experience`

---

<a id="item-5"></a>
## [Qwen 发布 Qwen4-35B-A3B：总参数 35B、激活 3B 的稀疏 MoE 开源权重模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 在 Hugging Face 上发布了 Qwen4-35B-A3B，这是一个基于稀疏混合专家（MoE）架构的开源权重图像-文本-文本模型，总参数 350 亿、每步约激活 30 亿，并支持 100 万 token 的上下文窗口。阿里云百炼（Model Studio）文档称其为通义千问旗舰系列的开源版本，发布于 2026 年 12 月；Artificial Analysis 已将其收录，并在 Intelligence Index v5.0.2 上给出 25 分。 评论者指出，它在 Artificial Analysis 榜单上的得分已接近体量更大或成本更高的模型——25 分，而 Mistral Large 4 为 26 分、Qwen3.8-Flash-Next 为 28 分——同时还能在单张 96GB 工作站显卡上以高吞吐运行，因此是真正可本地部署的模型。由于此前的 Qwen3.8-27B 催生了一整条微调产业链，这次发布被视为下一波社区微调与量化分发版本的潜在基座。 Hacker News 用户给出了具体部署数据：在 RTX-6000 MaxQ 96GB 上使用 NVFP4 加 DFlash2，可跑 4 路并发、100 万上下文、438 token/s（FP8 加 DFlash2 为 359 token/s），并称 NVFP4 的精度损失在测量误差范围内；Unsloth 也已放出量化权重。主要限制在于 MoE 模型必须把全部 350 亿参数驻留内存，尽管每个 token 只用到约 30 亿；测试者还表示在复杂任务上的提示词遵循能力仍不及 Qwen-3.8-Flash-Next。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 混合专家（MoE）模型把权重拆分成许多独立的“专家”子网络，由路由层为每个 token 只激活其中少数几个，因此模型有两个关键数字：决定显存需求的总参数量，以及决定每次请求实际消耗多少算力和显存带宽的激活参数量。这就是为什么 Qwen4-35B-A3B 需要容纳 350 亿参数的显存，但运行速度大致相当于一个 30 亿参数的稠密模型。“开源权重”指完整模型权重可下载用于本地推理、量化或微调，而非只能通过 API 调用的闭源模型——这也正是社区成员能在发布数小时内就在自己的显卡上跑分的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://help.aliyun.com/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b Model Info-Alibaba Cloud Model Studio (Model ...</a></li>
<li><a href="https://localmodel.run/guides/mixture-of-experts">Mixture of experts ( MoE ) explained for local LLMs · localmodel.run</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论整体热情但理性：用户互相交流硬件与量化方案（RTX-6000 MaxQ 96GB、NVFP4、FP8、DFlash2），称赞其编码与视觉能力，其中一项“图片转 HTML”构建测试显示，作为本地模型它的表现优于 Minimax M4，甚至可与 Opus 5.5 相比。也有务实派反驳称，在复杂任务的提示词遵循上它“完全比不上”Qwen-3.8-Flash-Next；不少人希望 Qwen 推出体量相近的稠密版 Qwen4，并让思考链（thinking trace）不要那么冗长。

**标签**: `#LLM`, `#Qwen`, `#open-weight models`, `#local inference`, `#model benchmarks`

---

<a id="item-6"></a>
## [Tailscale v1.106 引入混合后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 引入了混合后量子密钥交换，在 WireGuard 的 Noise 握手过程中把经典的 X25519 临时密钥协商与 ML-KEM 结合使用，使每条隧道会话都协商出具备抗量子能力的密钥材料。该改动专门用于抵御针对已录制流量的“先收割、后解密”（HNDL）攻击。 HNDL 攻击的假设是攻击者今天截获加密流量，等未来出现可用的量子计算机后再解密，因此对于承载敏感数据、生命周期较长的网状 VPN 链路，现在就开始部署后量子防护尤为重要。由于 Tailscale 是被广泛使用的 WireGuard 产品，这次更新让混合后量子密钥交换在大规模真实用户场景中落地，接近默认启用，而不再只是实验室里的尝试。 此次升级只覆盖临时密钥交换环节：它并未让 WireGuard 的 Noise 握手的全部安全属性都具备抗量子能力，因此理论上的中间人攻击暴露面依然存在，但这不属于 HNDL 威胁模型的范畴。混合构造意味着只要 X25519 或 ML-KEM 其中之一未被攻破，会话就仍然安全；同时该功能按版本逐步推送，社区中已有人询问 App Store 版本何时跟进。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: Tailscale 所基于的 WireGuard 协议使用 Noise 协议框架（具体是一种 IKpsk2 风格的握手）来建立会话密钥，而这种握手目前依赖 X25519 等经典椭圆曲线 Diffie-Hellman 密钥交换。“先收割、后解密”指的是一种策略：今天先把加密流量存下来，等未来量子计算机能够破解这些经典密钥后再回头解密读取。混合后量子密钥交换是业界标准的缓解手段：它把经典算法与基于格的 KEM（如 ML-KEM，即 Kyber 的标准化后继者）组合起来，必须同时攻破两者才能破解会话，这也正是浏览器已在 TLS 中默认启用 X25519MLKEM768 等混合方案的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Noise_Protocol_Framework">Noise Protocol Framework - Wikipedia</a></li>
<li><a href="https://havenmessenger.com/blog/posts/hybrid-post-quantum-tls-key-exchange/">Hybrid Post - Quantum TLS: How Your Browser Is Already Defending...</a></li>

</ul>
</details>

**社区讨论**: Thomas Ptacek 的高赞评论准确地界定了这次发布：它实现的是抗量子的临时密钥交换，而不是完全后量子的 Noise 握手，剩下那点中间人攻击风险并不在 HNDL 的覆盖范围内。其他人则询问 App Store 版本何时上线该改动，并称赞 Tailscale 相比原生 WireGuard 更易用；也有少数回复跑题，抱怨网站 Cookie 横幅，还有人轻描淡写地说“感觉像千年虫问题”。

**标签**: `#post-quantum-cryptography`, `#wireguard`, `#tailscale`, `#networking`, `#security`

---

<a id="item-7"></a>
## [MiniMax 发布 M4：2.74 万亿参数开源多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，这是一个原生多模态的混合专家（MoE）模型，总参数 2.74 万亿，每 token 激活 660 亿，上下文窗口达 100 万 token。官方称在每用户 100 tps 的输出速度下，M4 部署在华为昇腾 950DT 上的吞吐量是在 NVIDIA GB300 上运行的 Kimi K3.1 的 3 倍，单芯片解码吞吐达 1589 tps。 这一性能声明之所以引人注目，是因为昇腾 950DT 据称仅拥有 GB300 一半的 HBM 容量和 13% 的算力，这意味着通过模型架构与推理服务的协同设计，可以弥补国产芯片在硬件规格上的劣势。如果该结论成立，将有力支撑一条可行的非 NVIDIA 推理技术栈，尤其是在中国实验室持续推出开源前沿模型的背景下。 尽管打着开源（open-weight）旗号，但在报告发布时模型权重尚未公布，因此这些性能声明仍未经第三方验证。MiniMax 将 M4 定位为开源模型中长期编程与智能体任务上的领先者，报告还用了大量篇幅讨论强化学习，社区成员指出这正是近期模型能力提升的主要来源。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种模型架构，其中包含许多专门的子网络（即“专家”），每个 token 只被路由到其中少数几个，因此模型可以拥有极大的参数总量而每个 token 仅激活一小部分——这里就是 2.74 万亿参数中激活 660 亿。所谓“原生多模态”，是指模型从训练之初就同时学习文本、图像等多种模态，而不是事后外挂一个视觉编码器。华为昇腾 950DT 是其 950 芯片的解码/训练版本，公布规格为 144 GB HBM、带宽 4 TB/s、MXFP4 算力 2 PFLOPS；而 NVIDIA 的 GB300 平台搭配 Blackwell Ultra GPU，每颗最高 288 GB HBM3e，在 MLPerf 推理基准中仍保持领先。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>
<li><a href="https://www.minimax.io/models/text/m3">MiniMax M3 - Coding & Agentic Frontier, 1M Context, Multimodal</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论呈现分歧：一些人对 MiniMax 从华为芯片上榨取到如此高的成本效率表示惊叹，有人打趣说“Jensen 的担忧是有道理的”；另一些人则警告称，此前的 MiniMax M2 和 M3 严重过拟合基准测试，在真实编程任务中表现不佳，他们更看好 Kimi K2.7/K3.x。还有人称赞这份技术报告的广度与深度在开源模型中罕见，并有用户通过 OpenRouter 测试了不同推理强度档位，认为各档生成的鹈鹕图“都还不错”，token 消耗量也基本符合预期。

**标签**: `#LLM`, `#Mixture-of-Experts`, `#multimodal`, `#open-weight-models`, `#AI-hardware`

---

<a id="item-8"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开放的欧洲基础模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

欧洲联合体 OpenEuroLLM 发布了其首个官方模型 Prelude 9B，这是一个稠密、纯文本的多语言基础模型，在 1024 块 GPU 上使用约 10 万亿 token 训练而成。此次以 Apache 2.0 协议开放的内容异常完整：基础模型、退火前与退火后的检查点、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评测结果，指令微调版本和 32B 模型仍在推进中。 多数号称“开放”的大模型只放出最终权重，而此次连数据、代码、日志和各个检查点一并公开，使整个训练过程真正可复现、可审计，这对研究训练动态与数据来源极具价值。这也体现了欧洲在人工智能领域追求“技术主权”的努力，其算力来自 EuroHPC 超级计算资源，而非某一家美国实验室。 Prelude 9B 明确定位为基础模型，不具备拒答行为或对话能力，若未经微调与安全缓解不应直接作为聊天机器人部署——社区在测试第三方 GGUF 量化版本时已注意到这一差异。训练在 EuroHPC 的 Leonardo 和 LUMI 系统上完成，即将推出的 32B 模型的训练进度可通过公开的 Hugging Face Space 实时查看。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: 基础模型是预训练的直接产物：它能预测文本的合理续写，但并未被教导遵循指令或进行对话，这些能力要由后续的指令微调与安全训练赋予。“退火”指训练的最后阶段，此时学习率被衰减，通常还会切换到质量更高的数据配比；同时公开退火前与退火后的检查点，可以让研究者看清这一阶段究竟如何改变模型。检查点是训练过程中模型权重的周期性快照，通常并不对外公开，因此发布中间检查点正是训练可复现的关键。Leonardo（意大利 CINECA）与 LUMI（芬兰）是 EuroHPC JU 的旗舰超级计算机，由欧盟委员会与各国伙伴共同资助。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者普遍欢迎这次发布，最受称赞的是训练与数据准备代码、日志以及完整的训练可观测性都真正公开，而不只是权重。有人指出可以关注正在训练的 32B 模型的公开进度面板，也有人提出疑问：某第三方 GGUF 量化版本的行为似乎与“无拒答行为”的描述不符。少数评论者则怀疑这类项目的真实动机是获取欧洲科研经费，而非产生实际影响。

**标签**: `#open-source-llm`, `#european-ai`, `#model-release`, `#reproducibility`, `#llm-training`

---

<a id="item-9"></a>
## [AWS re:Invent 2026：Trainium3SR 领衔扩展 Annapurna 芯片阵容](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis 发布 AWS re:Invent 2026 技术总结，详细介绍了 AWS 扩展后的 Annapurna 定制芯片路线图，包括面向低延迟 LLM 推理的 Trainium3SR，以及 Trainium4、Graviton5 和 Nitro v7；同时 Amazon 还推出了 Ergo 开放权重智能体模型。 AWS 正从通用云芯片扩展到专用低延迟推理领域，直接挑战 Nvidia 等 AI 加速器厂商，并为云客户提供更多 LLM 服务的性价比选择。 Trainium3SR 将 Trainium3 与一颗基于 SRAM 的独立芯片配对，以加速 LLM 推理的解码阶段；Graviton5 面向通用云工作负载，Nitro v7 则提升日常负载的性价比。另外，Ergo 是拥有 1.1 万亿参数的开放权重编码智能体模型，并非定制芯片。

rss · Semianalysis · 12月4日 04:01

**背景**: Annapurna Labs 是 Amazon 于 2015 年收购的内部半导体部门，负责设计 AWS 广泛使用的 Nitro、Graviton 和 Trainium 芯片系列。Trainium 是 AWS 专为 AI 训练和推理打造的加速器，Graviton 则是基于 Arm 架构的服务器 CPU 产品线。LLM 推理通常分为两个阶段：处理提示词的预填充（prefill）和逐 token 生成的解码（decode），其中解码阶段对内存带宽和延迟尤为敏感，这也是 Trainium3SR 采用 SRAM 密集型设计的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Annapurna_Labs">Annapurna Labs - Wikipedia</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Frontier Open Weight Model - Amazon Ergo</a></li>

</ul>
</details>

**标签**: `#AWS`, `#custom silicon`, `#AI accelerators`, `#semiconductors`, `#cloud infrastructure`

---

<a id="item-10"></a>
## [亚马逊、苹果、谷歌、微软等八巨头联合支持 NIST 后量子密码标准](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，表示强烈支持美国政府发布的指导，敦促各组织机构采用 NIST 后量子密码（PQC）标准中的算法并尽快加快迁移，同时承诺协助在互联网上落实这一变革。该声明恰逢美国国家安全局 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3。 八大最具影响力的云、浏览器、操作系统和 AI 公司就同一迁移方向达成一致，使 PQC 落地从各厂商零散推进变成全行业的共同目标；而 NSA 的公告则实际上把美国国家安全系统推上了更紧迫的时间表。由于这些公司共同承载了全球大部分 TLS 流量与密码库，它们的表态会实质性地决定普通用户和企业多快能免于未来的量子攻击。 这份联合声明属于表态与行动呼吁，而非技术规范，本身并未设定硬性截止日期。NIST 已完成三项可立即部署的 PQC 标准（FIPS 203 ML-KEM、FIPS 204 ML-DSA、FIPS 205 SLH-DSA），基于 FALCON 的第四项标准（FIPS 206，FN-DSA）仍在草案阶段，预计 2026 年底或 2027 年初发布；NSA 强调 TLS 1.3，是因为混合式后量子密钥交换正是在这一较新协议上逐步铺开。

telegram · zaihuapd · 12月4日 06:27

**背景**: 后量子密码是指能够抵御传统计算机与量子计算机攻击的密码算法；一台足够强大的量子计算机运行 Shor 算法，就能破解支撑当今大多数 HTTPS、VPN 和数字签名的 RSA 与椭圆曲线密码。由于加密数据可以被现在记录、日后解密，安全机构主张必须在这类机器出现之前很久就开始迁移。NIST 于 2016 年启动 PQC 标准化竞赛，2022 年选出首批算法，并在 2024 年 8 月敲定前三项标准。TLS 1.3 于 2018 年定义，是保护 HTTPS 及大多数加密互联网流量的协议当前版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_1.3">TLS 1.3</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#PQC migration`, `#industry announcement`

---