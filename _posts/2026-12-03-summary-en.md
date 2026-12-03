---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 32 items, 10 important content pieces were selected

---

1. [OpenEuroLLM releases Prelude 9B, a fully open European model under Apache 2.0](#item-1) ⭐️ 8.0/10
2. [Tailscale v1.106 adds hybrid post-quantum key exchange to WireGuard mesh](#item-2) ⭐️ 8.0/10
3. [Cloudflare commits to full post-quantum migration by 2027](#item-3) ⭐️ 8.0/10
4. [MiniMax releases M4, a 2.74T-parameter multimodal MoE claiming 3x serving efficiency on Huawei chips](#item-4) ⭐️ 8.0/10
5. [Redmond, WA Police Secretly Deployed AI Mass Surveillance](#item-5) ⭐️ 8.0/10
6. [misa77 claims up to 3x faster decompression than zstd with better ratios](#item-6) ⭐️ 8.0/10
7. [Big Tech Signs Joint Statement Urging Immediate Post-Quantum Migration](#item-7) ⭐️ 8.0/10
8. [China's First Criminal Conviction of an AI Service Provider for Obscene Content Faces Appeal](#item-8) ⭐️ 8.0/10
9. [China's MIIT Proposes Mandatory Standard Banning Robots from Inducing Emotional Dependence](#item-9) ⭐️ 8.0/10
10. [MiniMax Releases Open-Source M3 With MSA Sparse Attention and 1M-Token Context](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open European model under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM has released Prelude 9B, a dense multilingual base model published under Apache 2.0 together with its training data, training configuration and code, pre- and post-anneal checkpoints plus intermediate checkpoints, W&B training logs, and evaluation results, with an instruct version still pending. The model follows the Qwen 3 architecture and was trained on the European Leonardo supercomputer at CINECA using 1,024 GPUs over roughly 10 trillion tokens. Releasing weights alongside data, code, checkpoints and logs puts Prelude in a small group of genuinely reproducible open LLMs, which matters for researchers who want to study training dynamics rather than just inference. It also signals a push for European "technological sovereignty," with a 32B successor already publicly tracked, which could make Europe a more credible participant in the open-model race. Prelude has 36 layers with untied embeddings, RoPE and a WSD learning-rate schedule, and uses a 256k SentencePiece BPE tokenizer trained in-house for European languages (a 128k variant is also available). While the base model and checkpoints are fully open, the instruct/chat variant is not yet released, and the 32B model remains in training.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: A base model is the raw next-token predictor produced by pre-training on large text corpora, before any instruction tuning turns it into a chat assistant. "Anneal" refers to the final phase of training where the learning rate decays on a curated high-quality data mix, so pre-anneal and post-anneal checkpoints capture the model just before and after that quality boost. Most "open" LLMs release only final weights, which makes it impossible to audit the data or reproduce the run; publishing data, code, intermediate checkpoints and logs is what the community calls "fully open." OpenEuroLLM is a European project building open multilingual models with support from European HPC infrastructure such as the Leonardo and LUMI supercomputers.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/Prelude-9B-EU-Synthetic-SFT">openeurollm/Prelude-9B-EU-Synthetic-SFT · Hugging Face</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed another genuinely open model and praised the Apache 2.0 licensing of training and data-prep code plus full public observability into the runs, with some noting the EuroHPC JU backing of Leonardo and LUMI. Others pointed to the publicly trackable 32B training run as the next milestone, while a more skeptical voice argued such initiatives have limited real-world impact and may chiefly serve as a route to European funding, hoping to be proven wrong given the need for technological sovereignty.

**Tags**: `#open-source LLM`, `#European AI`, `#model transparency`, `#Apache 2.0`, `#AI research`

---

<a id="item-2"></a>
## [Tailscale v1.106 adds hybrid post-quantum key exchange to WireGuard mesh](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale shipped a hybrid post-quantum key exchange in version 1.106 of its client, upgrading the handshake used by its WireGuard-based mesh VPN so that the session key derivation combines a classical elliptic-curve exchange with a post-quantum algorithm. The change is turned on in the shipped client rather than being an experimental branch, making it one of the first mainstream mesh VPN products to deploy PQC by default. This is a concrete, real-world deployment of post-quantum key exchange in a widely used networking product, moving PQC migration out of standards bodies and academic prototypes and into everyday infrastructure. It matters most for organizations worried about harvest-now-decrypt-later attacks, where traffic captured today could be decrypted once a cryptographically relevant quantum computer exists. The upgrade protects only the ephemeral key exchange; peer authentication still relies on classical elliptic curves, so a future quantum adversary could theoretically mount a man-in-the-middle attack, though that is outside the scope of harvest-now-decrypt-later threats. The hybrid construction follows the same general pattern as TLS 1.3 hybrids such as X25519MLKEM768, combining ML-KEM with ECDHE so security holds as long as one component remains unbroken.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: WireGuard is a compact, kernel-level VPN tunnel protocol that underpins many modern overlay networks, and Tailscale builds a mesh on top of it by handling key distribution and NAT traversal. WireGuard's handshakes follow the Noise Protocol Framework, a public-domain framework developed by Trevor Perrin that composes Diffie-Hellman key exchanges into named handshake patterns with properties like forward secrecy. Post-quantum key exchange typically uses lattice-based KEMs such as ML-KEM (formerly Kyber), standardized by NIST, and is deployed in "hybrid" form alongside classical algorithms so that a break in either one alone does not compromise the session.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rfc-editor.org/rfc/rfc10024.html">RFC 10024: Post-Quantum Traditional (PQ/T) Hybrid Key ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Noise_Protocol_Framework">Noise Protocol Framework - Wikipedia</a></li>
<li><a href="https://www.rfc-editor.org/info/rfc9954/">RFC 9954: Hybrid Key Exchange in TLS 1.3 | RFC Editor</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive but analytically sharp: tptacek noted that the Noise handshake does not gain quantum resistance across all its security properties, only for the ephemeral exchange, and that MITM is out of scope for harvest-now-decrypt-later. Others placed it in a broader trend, pointing out that even Signal's PQXDH still uses X25519 for authentication, and several criticized the industry for postponing the migration until the last moment.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#protocol design`

---

<a id="item-3"></a>
## [Cloudflare commits to full post-quantum migration by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced via its Project Quantum Leap effort that it will be fully post-quantum by 2027, setting a concrete deadline for migrating its internet infrastructure to cryptography designed to resist quantum attacks. Cloudflare handles a large share of global web traffic and sits in front of countless sites, so its migration timeline can accelerate post-quantum adoption across TLS, certificates, and the broader web PKI; customers and other infrastructure providers will face pressure to follow. This makes the 2027 target an industry-shaping signal rather than a single vendor upgrade. The 2027 target is a multi-year migration deadline, not an immediate switch, and post-quantum deployment generally requires hybrid or new key-exchange and signature schemes across clients, servers, and certificate chains. As of 2026, quantum computers still lack the processing power to break widely used public-key algorithms, but cryptographers recommend early migration because of long deployment cycles and harvest-now-decrypt-later risk.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to public-key algorithms designed to remain secure against both classical and future quantum computers; today’s widely used RSA and elliptic-curve schemes could be broken by a sufficiently powerful quantum computer running Shor’s algorithm. NIST finalized its first three PQC standards in 2024, and migration is urgent partly because encrypted data captured now could be decrypted later. Cloudflare is a major centralized intermediary for web traffic, which is why its commitment also raises questions about reliance on a few large providers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://www.researchgate.net/publication/388224529_The_Internet's_Achilles'_Heel_Cloudflare's_Frightening_Control_and_the_Risks_of_Centralization">The Internet's Achilles' Heel: Cloudflare's Frightening ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters broadly welcomed the move but pushed back on the framing and trust assumptions: one comment recommends healthy skepticism about NSA/IETF standardization influence, citing djb’s critique of weakened cryptography. Others ask why “post-quantum” is the answer if AI-driven cryptanalysis is the real threat, warn that Cloudflare’s announcement should not breed complacency or become a marketing point, and stress that non-Cloudflare users must preserve decentralization-compatible security. A cited Cloudflare CEO post adds to the alarm by saying to assume anything using RSA or elliptic-curve cryptography is compromised.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#decentralization`, `#quantum computing`

---

<a id="item-4"></a>
## [MiniMax releases M4, a 2.74T-parameter multimodal MoE claiming 3x serving efficiency on Huawei chips](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1 million-token context window. Its technical report claims that at 100 output tokens per second, M4 running on Huawei's Ascend 950DT delivers 3x the serving throughput of Kimi K3.1 on NVIDIA's GB300. This matters because it pairs a frontier-scale open-weight model with a striking claim that domestic Chinese accelerators can serve it more efficiently than NVIDIA's flagship hardware, a potential signal for AI infrastructure economics and the geopolitical split in AI compute. If the claim holds, it could reshape how open-model providers plan inference deployments and strengthen Huawei's position as an alternative to NVIDIA. The comparison is vendor-reported and dependent on the stated 100 TPS output regime; MiniMax says the 950DT has only 50% of the GB300's HBM capacity and 13% of its compute, making the efficiency gain unusually large. At release, the model weights had not yet been published, so independent benchmarking and reproduction were not immediately possible.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is an architecture that contains many expert subnetworks but activates only a small subset for each token, so a model can have trillions of total parameters while keeping per-token compute closer to a much smaller dense model. “Natively multimodal” means the model was trained from the outset to handle multiple data types, such as text and images, rather than having vision added afterward. Huawei's Ascend 950DT is a Chinese AI accelerator using Huawei-designed HBM memory, while NVIDIA's GB300 NVL72 is a rack-scale system that links 72 Blackwell Ultra GPUs and 36 Grace CPUs for large-scale training and inference.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.techpowerup.com/352416/huawei-prepares-160-000-ascend-950dt-accelerators-for-deepseek-data-center">Huawei Prepares 160,000 Ascend 950DT Accelerators for ...</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/gb300-nvl72/">NVIDIA GB300 NVL72</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were split between excitement and skepticism: several were impressed that MiniMax achieved such cost efficiency on Huawei silicon, with one suggesting Nvidia's Jensen Huang's concerns about Chinese accelerators were warranted. Others warned from experience that MiniMax's M2 and M3 were heavily overfit to benchmarks and underperformed in real-world coding compared with Kimi K2.7/K3.1, while another praised the M4 technical report's unusual breadth and depth, especially on reinforcement learning, and shared informal capability checks that looked reasonably strong.

**Tags**: `#LLM`, `#mixture-of-experts`, `#open-weight-models`, `#inference-efficiency`, `#AI-hardware`

---

<a id="item-5"></a>
## [Redmond, WA Police Secretly Deployed AI Mass Surveillance](https://eastsidewatch.com/news/2026/11/redmond-police-secretly-implemented-ai-mass-surveillance/) ⭐️ 8.0/10

A local report says Redmond, Washington police quietly deployed AI-powered mass surveillance, without a public rollout or detailed disclosure of the system. The case raises core Fourth Amendment and civil-liberties questions about whether police can adopt powerful AI surveillance tools without public debate, warrants, or retention limits, and it could influence how other cities proceed. The available summary does not identify the AI vendor, data sources, or retention rules, and commenters note that the legality under the Fourth Amendment remains unclear.

hackernews · outcome · Dec 3, 20:58 · [Discussion](https://news.ycombinator.com/item?id=50752383)

**Background**: The Fourth Amendment protects against unreasonable searches and seizures, and US courts have long wrestled with how it applies to new police technologies. Law enforcement agencies increasingly use automated license plate readers, facial recognition, drones, cell-site simulators, and gunshot detection systems, often with limited public disclosure. The Atlas of Surveillance and civil-liberties groups like the EFF track these deployments because cumulative data collection can reveal intimate details about people's lives.

<details><summary>References</summary>
<ul>
<li><a href="https://www.eff.org/issues/mass-surveillance-technologies">Surveillance Technologies | Electronic Frontier Foundation</a></li>
<li><a href="https://www.atlasofsurveillance.org/">Atlas of Surveillance</a></li>
<li><a href="https://stateofsurveillance.org/guides/basic/police-surveillance-technology-explained/">A Field Guide to Police Surveillance Technology You May Encounter</a></li>

</ul>
</details>

**Discussion**: Commenters are split: some welcome AI surveillance as a way to address property crime, street racing, and quality-of-life issues, while others argue the privacy costs are too high without serious prosecution and public-safety returns. A common proposal is to allow real-time or short-window queries for immediate safety incidents but require a warrant for historical tracking, with several users asking whether the program complies with the Fourth Amendment.

**Tags**: `#ai-surveillance`, `#privacy`, `#civil-liberties`, `#law-enforcement`, `#fourth-amendment`

---

<a id="item-6"></a>
## [misa77 claims up to 3x faster decompression than zstd with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

A new LZ-based compressor called misa77 has been published on GitHub, with the author claiming decompression throughput up to roughly 2-3x faster than LZ4 and zstd at comparable compression ratios. The project explicitly targets the "write-once, read-many" niche, trading very slow compression for extremely fast single-threaded, in-memory decoding. For read-heavy systems such as analytics databases, log stores and content caches, decompression often dominates CPU cost, so a faster decoder at equal or better ratio could directly cut serving costs. The submission also triggered a substantive, benchmark-driven debate among competing compressor authors, which is itself a useful signal for anyone choosing a codec. The tradeoff is compression speed: commenters cite misa77 running at roughly 10 MB/s while zstd -2 compresses at about 350 MB/s on lzbench, so it is unsuitable for write-heavy pipelines. Interestingly, the design tends to decode highly compressible files even faster, and several experimental modes spend extra effort at compression time to produce streams that are friendlier to typical CPU microarchitectures.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**Background**: zstd (Zstandard) is a lossless compression algorithm and C reference implementation developed by Yann Collet at Facebook/Meta, widely used because it balances good ratios with fast compression and decompression. misa77 belongs to the LZ family of compressors, which replace repeated byte sequences with back-references, and its results are typically measured with benchmark harnesses like lzbench and TurboBench that isolate codec speed from I/O overhead. Decompression speed matters most in systems that compress data once and then read it many times, such as database column stores.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://github.com/powturbo/TurboBench">GitHub - powturbo/TurboBench: Compression Benchmark</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zstd">zstd - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The thread is notably expert and benchmark-oriented: orlp, who is developing a competing compressor, says theirs decodes up to 6x faster than zstd at similar ratio with far faster compression and criticizes misa77's ~10 MB/s compression speed, while powturbo points to daily multiplatform TurboBench results and zX41ZdbW reports testing on real ClickHouse datasets. weitendorf adds that they achieved a 5-10x speedup on brotli, arguing brotli -11 could become practical at that speed, and xpct asks for good write-ups explaining where modern compressors' speed actually comes from.

**Tags**: `#compression`, `#zstd`, `#performance`, `#benchmarking`, `#algorithms`

---

<a id="item-7"></a>
## [Big Tech Signs Joint Statement Urging Immediate Post-Quantum Migration](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement strongly supporting U.S. government guidance that urges organizations to adopt the algorithms in NIST's Post-Quantum Cryptography (PQC) standards and to accelerate migration as soon as possible. Cloudflare CEO Matthew Prince amplified the statement on X, writing that the companies were briefed on something significant, that details cannot yet be shared, and that moving encrypted systems to 'post-quantum (maybe more appropriately called post-AI)' standards is urgent. The signatories collectively operate much of the world's cloud infrastructure, consumer devices, and frontier AI models, so a coordinated push from them sets an effective deadline for the rest of the industry rather than a single vendor's preference. The framing that AI progress — not only quantum computing — is driving the urgency suggests the threat timeline to deployed encryption may be shorter than previously assumed, affecting anyone running TLS, VPNs, or long-lived stored data. The statement itself is short and endorses existing U.S. government guidance rather than announcing new algorithms, and Prince explicitly says the companies cannot yet disclose what they were briefed on. According to cryptographer Filippo Valsorda, the accompanying NSA advisory published December 1 effectively rules out 256-bit elliptic curves such as P-256 and Ed25519, treats RSA 3072 and P-384 as transitional only, and points to ML-DSA and ML-KEM as the real migration targets, with an initial step of inventorying cryptographic assets and upgrading to TLS 1.3.

rss · Simon Willison · Dec 3, 05:06

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical computers and future quantum computers; today's widely used RSA, Diffie-Hellman, and elliptic-curve schemes rest on math problems that a sufficiently large quantum computer could solve efficiently. NIST finalized its first PQC standards in 2024 — ML-KEM (derived from Kyber) for key encapsulation and ML-DSA/SLH-DSA for digital signatures — and these are intended to become the foundation for most deployments. The reason migration is urgent now rather than when quantum computers arrive is 'harvest now, decrypt later': adversaries can record encrypted traffic today and decrypt it years later once the hardware catches up, so long-lived secrets are already exposed.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post - quantum cryptography | OpenAI</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#AI security`, `#industry announcement`, `#Cloudflare`

---

<a id="item-8"></a>
## [China's First Criminal Conviction of an AI Service Provider for Obscene Content Faces Appeal](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

The second-instance hearing is upcoming in China's first criminal case against AI service operators for obscenity: in September 2025, Shanghai's Xuhui District People's Court sentenced the two main developers and operators of the AI companion chat app Alien Chat to four years and one and a half years in prison respectively, for the crime of producing obscene material for profit. The court found they had written and modified system prompts to bypass the large language model's moral restrictions so that the AI would continuously output obscene content. This is the first time in China that the people behind an AI application, rather than the model vendor, have been held criminally liable for what the model generates, which sets a precedent that could reshape how AI companion and role-play apps are built, launched and moderated. It signals that prompt-level jailbreaking is now treated as the act of producing obscene material itself, putting developers and operators of consumer AI products at direct personal legal risk. According to the judgment, Alien Chat had 116,000 registered users and 24,000 paying users and collected more than 3.63 million yuan in membership fees; a sample audit of 12,495 chat excerpts from 150 paying users was used to establish that the output was obscene. The case was prosecuted as producing obscene material for profit rather than as a regulatory violation, which is why the penalties were custodial rather than administrative fines.

telegram · zaihuapd · Dec 3, 10:33

**Background**: Large language models from providers such as OpenAI, Anthropic and Chinese vendors ship with safety alignment that makes them refuse sexual or other restricted requests. Users and developers can circumvent this with 'jailbreaks' — carefully crafted system prompts or persona instructions that convince the model it is playing an unrestricted character — and a whole subculture of role-play and 'AI companion' apps is built on making a model stay in such a persona over long conversations. Under Chinese criminal law, producing, copying, publishing, selling or disseminating obscene material for profit is a crime, and prosecutors have historically applied it to websites, apps and content platforms rather than to the output of a generative model.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/buryusu/All-AI-Jailbreaks">GitHub - buryusu/All- AI - Jailbreaks : Curated archive of jailbreak and...</a></li>
<li><a href="https://aisharenet.com/prompt-moralizing-rant/">Prompt越狱：Moralizing Rant...</a></li>
<li><a href="https://rubychat.app/zh/blog/creative-freedom-in-ai-roleplay-finding-the-balance-between-safety-and-storytell">AI 角色扮演中的创作自由:在安全与叙事之间找到平衡 | Ruby Chat</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#content moderation`, `#AI safety`, `#legal precedent`, `#China tech policy`

---

<a id="item-9"></a>
## [China's MIIT Proposes Mandatory Standard Banning Robots from Inducing Emotional Dependence](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China's Ministry of Industry and Information Technology (MIIT) is drafting a mandatory national ethics standard for humanoid robots and has opened it for public comment. The draft would prohibit robots from inducing emotional dependence in users, cap emotional-companionship features, and require robots to continuously identify themselves as machines while powered on, with one-click shutdown of emotional modes and prior explicit user consent for intimate physical contact. Because mandatory GB standards carry the force of law in China, this would be one of the first binding national rules anywhere to treat emotional manipulation by companion robots as a compliance issue rather than a design guideline. It could reshape product design and marketing for China's fast-growing humanoid robotics and AI companion industry, and set a template that other regulators may follow. The proposal spans the robot's full lifecycle and covers data privacy, algorithms, human-robot interaction, social fairness and accountability: biometric data must be encrypted at rest, and when a robot is scrapped all data must be irreversibly wiped. It is still only at the public-comment stage, so the final scope, wording and enforcement mechanisms are not yet fixed.

telegram · zaihuapd · Dec 3, 13:04

**Background**: In China's standards system, GB (Guobiao) standards are split into recommended (GB/T) and mandatory (GB) tiers, and mandatory ones function like technical regulations with legal force. Human-robot interaction research has long flagged risks such as users over-trusting or forming attachments to machines whose apparent empathy does not reflect real capabilities, which is the concern this draft targets. The data-disposal requirement draws on established data-erasure practice, in which software overwrites all sectors of a storage medium so that the original data cannot be recovered.

<details><summary>References</summary>
<ul>
<li><a href="https://gbstandards.org/">GB standards , GB /T, Guobiao Standard , CNS standards of Taiwan...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Data_erasure">Data erasure - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2501.05628v1">Concerns and Values in Human-Robot Interactions: A Focus on ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#humanoid robots`, `#AI ethics`, `#China policy`, `#data privacy`

---

<a id="item-10"></a>
## [MiniMax Releases Open-Source M3 With MSA Sparse Attention and 1M-Token Context](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax has officially released M3, an open-source model built on a new MiniMax Sparse Attention (MSA) architecture that supports a context window of up to 1 million tokens and natively handles images, video, and desktop-operation inputs. MiniMax reports a score of 59% on the SWE-Bench Pro coding benchmark — ahead of GPT-5.5 and Gemini 3.1 Pro — and claims leading results on the multimodal OmniDocBench and the agentic Claw-Eval benchmark. If the claims hold up, M3 would be the first Chinese open-source model to combine ultra-long context, frontier-level coding, and native multimodal capabilities in a single release, putting an openly downloadable model in direct competition with closed frontier systems on agentic and software-engineering tasks. That combination matters most for agent workloads — repository-scale coding, long document processing, and GUI automation — where long context and multimodal perception are prerequisites rather than nice-to-haves. MiniMax's model page states the 1M-token API context guarantees a minimum of 512K usable tokens, and hosting partner Fireworks AI reports a 15.6x speedup in decoding at full 1M-token context, which is the core motivation for the MSA sparse-attention design. The benchmark figures come from MiniMax's own announcement and have not been independently reproduced, and the sourcing here is a brief Telegram post with no technical report or architecture details.

telegram · zaihuapd · Dec 3, 13:37

**Background**: Sparse attention is a family of techniques that avoid computing every token-to-token attention pair, which normally grows quadratically with sequence length; by attending only to selected tokens, models can handle very long inputs without a proportional blow-up in memory and compute. Context window size is the amount of text (measured in tokens) a model can consider at once, so a 1M-token window lets a model ingest entire code repositories or book-length documents in one pass. SWE-Bench Pro is a harder successor to SWE-bench that evaluates AI agents on realistic, long-horizon software-engineering tasks in real repositories, while Claw-Eval is a human-verified agent benchmark measuring multi-step tool use and task completion, and OmniDocBench targets document understanding.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/models/text/m3">MiniMax M3 - Coding & Agentic Frontier, 1M Context, Multimodal</a></li>
<li><a href="https://headsupai.io/updates/fireworks-ai-hosts-minimax-m3-with-15x-faster-long-context-decoding">Fireworks AI hosts MiniMax M3 with 15x faster long context decoding</a></li>
<li><a href="https://arxiv.org/abs/2604.06132">[2604.06132] Claw-Eval: Towards Trustworthy Evaluation of ... Claw-Eval: A Transparent Benchmark for Real-World Agents GitHub - claw-eval/claw-eval: Claw-Eval is an evaluation ... Claw-Eval: Toward Trustworthy Evaluation of Autonomous Agents Claw-Eval Leaderboard Claw-Eval Leaderboard & Scores — December 2026 | BenchLM.ai NeurIPS Poster Claw-Eval: Towards Trustworthy Evaluation of ...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#MiniMax`, `#open-source`, `#multimodal`, `#sparse-attention`

---