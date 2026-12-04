---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 41 items, 10 important content pieces were selected

---

1. [Researcher Nearly Recovers eMudhra ECDSA Key With d=4](#item-1) ⭐️ 8.0/10
2. [Chrome to Drop ECDSA P-256 CA Trust and Advance Post-Quantum HTTPS](#item-2) ⭐️ 8.0/10
3. [Raschka Weighs How Far Open-Weight Models Lag Behind Closed Frontier AI](#item-3) ⭐️ 8.0/10
4. [Engineer quit Big Tech to build a 300k-LOC physics engine with AI agents](#item-4) ⭐️ 8.0/10
5. [Qwen Releases Qwen4-35B-A3B, a 35B-Total/3B-Active Sparse MoE Open-Weight Model](#item-5) ⭐️ 8.0/10
6. [Tailscale v1.106 adds hybrid post-quantum key exchange](#item-6) ⭐️ 8.0/10
7. [MiniMax Releases M4: 2.74T-Parameter Open-Weight Multimodal MoE](#item-7) ⭐️ 8.0/10
8. [OpenEuroLLM releases Prelude 9B, a fully open European base model](#item-8) ⭐️ 8.0/10
9. [AWS re:Invent 2026: Trainium3SR Leads Expanded Annapurna Silicon Lineup](#item-9) ⭐️ 8.0/10
10. [Eight Tech Giants Back NIST Post-Quantum Cryptography Standards](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Researcher Nearly Recovers eMudhra ECDSA Key With d=4](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 8.0/10

Security researcher Hanno Böck published a write-up describing how he came close to recovering an eMudhra ECDSA private key whose secret scalar is the trivially small value d=4. The affected keys use ECDSA over the NIST p384r1 curve, and he notes that if he had added the keys from his preliminary script to the badkeys blocklist, a cronjob would eventually have flagged the d=4 key. eMudhra is a certificate authority that issues digital signature certificates under India's IT Act, so a private key with a value of 4 would be guessable in essentially no time, undermining any signature or certificate it backs. The finding illustrates a broader class of key-generation failures that let attackers break real-world crypto without attacking the algorithms themselves. Böck stresses that no understanding of elliptic curves is required to see the flaw: the private key is just the integer 4, so the matching public key can be computed by a few point additions and compared against published keys. The post also ties into badkeys, his project and blocklist for detecting weak or already-known-broken public keys, and the near-miss came down to whether such keys made it onto that list in time.

hackernews · hannob · Dec 4, 09:15 · [Discussion](https://news.ycombinator.com/item?id=50758376)

**Background**: In ECDSA, the private key is a single secret integer d, and the public key is the point d·G obtained by adding a fixed base point G on the curve to itself d times. If d is chosen from the full range the key space is astronomically large, but if a faulty key generator picks a tiny d such as 4, anyone can reproduce the public key in microseconds. Certificate authorities sit at the top of the trust hierarchy: whoever holds a CA's signing key can mint certificates that browsers and operating systems accept as genuine.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html">How I almost found the eMudhra d = 4 Private Key - Hanno's blog</a></li>
<li><a href="https://emudhra.com/en-in/faq/emudhra-ca-certifying-authority">eMudhra as Certifying & Certificate Authority | eMudhra - India</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News were struck by how mundane the bug is, with one asking whether it would be feasible to crawl all HTTPS IPs and brute-force keys with a small time budget, or even distribute that work via browsers. Others asked whether a small d offers any speed benefit (it does not — it is a mistake) and how the baby-step giant-step algorithm relates to cracking such keys, while one reader linked xkcd #221 on poor randomness.

**Tags**: `#cryptography`, `#security`, `#ECDSA`, `#certificate-authorities`, `#vulnerability`

---

<a id="item-2"></a>
## [Chrome to Drop ECDSA P-256 CA Trust and Advance Post-Quantum HTTPS](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome has announced that, as of March 15, 2027, it intends to stop trusting Certification Authority (CA) keys that use ECDSA P-256 (secp256r1), while also advancing post-quantum cryptography for HTTPS connections. The move is part of a broader Chrome security update covering HTTPS certificate trust and cryptographic migration. Because ECDSA P-256 is widely used in TLS certificates and CA infrastructure, the change could force certificate authorities and site operators to reissue or rotate CA keys and update trust stores before the 2027 deadline. It also signals that major browsers are moving the web PKI toward post-quantum algorithms, affecting the broader HTTPS ecosystem. The announced deprecation refers to CA keys using ECDSA P-256, so it does not automatically mean every leaf certificate using P-256 is immediately distrusted; operators should verify scope and timelines with Chrome's root program guidance. Community discussion also highlights the shift to hybrid post-quantum key exchange such as X25519MLKEM768, with questions about why browsers favor it over NSA-suggested P-384/MLKEM-1024 combinations and whether packet-size or MTU limits drive that choice.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Background**: HTTPS relies on TLS certificates issued by certificate authorities; browsers trust a set of CA keys to authenticate websites. ECDSA P-256, also called secp256r1, is a widely deployed elliptic-curve signature algorithm used in many CA and leaf certificates. Post-quantum cryptography migration is the transition to algorithms designed to resist attacks from future quantum computers; hybrid key exchange combines a classical algorithm with a post-quantum KEM such as ML-KEM so that traffic remains protected even if one component is broken. NIST finalized its first post-quantum standards in 2024, accelerating browser and industry migration plans.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://grokipedia.com/page/Post-Quantum_Cryptography_Migration">Post-Quantum Cryptography Migration</a></li>

</ul>
</details>

**Discussion**: Commenters are alarmed and speculative, citing a Bruce Schneier post suggesting ECC P-256 may have been 'broken' while acknowledging the details are unknown and 'broken' can mean different things to cryptographers. Others point to Firefox's comparable post-quantum transition plan and ask why browsers are converging on the hybrid X25519MLKEM768 instead of NSA-recommended P-384/MLKEM-1024, and whether MTU or practical constraints explain the choice. There is also confusion about whether the issue affects secp256r1 specifically or secp256k1 as well.

**Tags**: `#HTTPS`, `#cryptography`, `#Chrome`, `#post-quantum`, `#ECDSA`

---

<a id="item-3"></a>
## [Raschka Weighs How Far Open-Weight Models Lag Behind Closed Frontier AI](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka, a well-known machine-learning practitioner and author, published a blog post analyzing how far open-weight language models lag behind closed frontier models, and the piece triggered a large Hacker News discussion (roughly 702 points and 562 comments). Commenters debated whether the gap is a matter of weeks or closer to six or seven months, and how much of it is an artifact of benchmark methodology. The size of this gap determines whether companies and researchers can self-host near-frontier capability instead of paying API fees to a handful of closed labs, so the answer has direct consequences for cost, privacy, and competitive structure in the AI industry. Because open-weight releases are also a major input to the wider ecosystem, the debate shapes expectations about how quickly frontier capability diffuses. The analysis is built on published benchmark scores, which critics in the thread argued are unreliable because models are increasingly tuned to "benchmaxx" the tests rather than to generalize. Commenters also disagreed sharply on the number itself, with one arguing the real lag is closer to six or seven months based on specific model releases, while another reported running a cheap Chinese open model for about $7 a month at roughly 100M tokens per dollar with caching.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are LLMs whose trained parameters are publicly downloadable, so anyone can inspect, run, or fine-tune them, in contrast to closed models accessible only through an API. A recurring claim in these debates is that open models are partly built by distilling from stronger closed models — knowledge distillation being the technique of training a smaller "student" model to imitate a larger "teacher" model's outputs. Measuring progress usually relies on standardized benchmarks and leaderboards, whose methodology and susceptibility to overfitting are themselves contested.

<details><summary>References</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://en.wikipedia.org/wiki/Knowledge_distillation">Knowledge distillation - Wikipedia</a></li>
<li><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Intelligence Benchmarking | Artificial Analysis</a></li>

</ul>
</details>

**Discussion**: The thread was broadly skeptical of the "race to AGI" framing, with one top commenter arguing that two-year-old models are already adequate for many tasks given proper guardrails, and another calling benchmark-score comparisons a distraction from practical problem-solving. Others highlighted the asymmetry of information and compute, noting that closed labs have disproportionately absorbed open innovations such as DeepSeek's GRPO reinforcement-learning method, and several commenters questioned whether benchmark-driven evaluation captures real capability at all.

**Tags**: `#open-weight-models`, `#LLM`, `#AI-benchmarks`, `#model-distillation`, `#AI-research`

---

<a id="item-4"></a>
## [Engineer quit Big Tech to build a 300k-LOC physics engine with AI agents](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

A mechanical/product-design engineer with 23 years of hardware experience left Big Tech in April and, across 1,000+ coding-agent sessions, built a roughly 300k-LOC first-principles engineering physics engine solo. The biggest surprise came in week two: newer frontier models (which he names as Fable 5.2 and Carbon 4) could solve multi-step pipeline sections in a single freeform agentic step, letting him refactor a 5-month, 89-step stateless pipeline down to 15 steps and delete about 100k lines of code while extending the engine to new domains. The account shows how quickly frontier model improvements can render an agent's hand-built scaffolding obsolete, a pattern that any team investing heavily in LLM orchestration pipelines now has to plan for. It also offers a concrete, non-hyped data point on what solo agentic development can produce — a solver-backed, test-heavy codebase — and on the cost, which the author describes as an unrelenting stream of hard trade-off decisions rather than less work overall. The architecture deliberately splits responsibilities: the LLM formulates symbolic residual equations R(x) = 0, while an independent deterministic solver performs all the math and goal-seeking, keeping numerical correctness out of the model's hands. The author also notes a test suite roughly 75% the size of the product itself, and says he had to actively manage architectural drift across 1,000+ sessions — the tendency of agents to produce code inconsistent with earlier design decisions as context resets.

hackernews · James_Stryker_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Background**: Coding agents are LLM-driven tools that can plan and execute multi-step code changes on their own, and developers often wrap them in orchestration pipelines: fixed sequences of prompts and checks meant to keep output reliable. In this project the LLM does not compute physics directly; it writes symbolic residual equations, expressions whose value should be near zero at a valid solution, which a conventional numerical solver then drives toward zero. Keeping the LLM on the soft, interpretive side and a deterministic solver on the hard, constraint-enforcing side is a common pattern for making LLM systems testable and safe, and it is what the author means by the solver/LLM boundary.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Residual_(numerical_analysis)">Residual (numerical analysis) - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2606.09027v1">SafeRun: Enabling Determinism in LLM Planning for Running</a></li>
<li><a href="https://mnemehq.com/concepts/architectural-drift/">Architectural Drift — Mneme HQ Concepts</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic, singling out the line that "AI adds enormous leverage to your ideas, but without the ideas it is essentially a space heater in a datacenter" as the best framing of the moment. Several experienced agentic developers agreed about the mental load, describing agentic work as an "absolute onslaught of tough calls and trade-offs" that is more demanding but also more rewarding, while one commenter pushed back on the author's framing of obsolete scaffolding, arguing the original pipeline was not wasted because it provided the context the agents needed. Others offered a counterpoint on the labor market: much software work is menial business glue code rather than hard solver problems, and those jobs are most certainly at risk.

**Tags**: `#AI coding agents`, `#LLM orchestration`, `#software engineering`, `#physics engine`, `#developer experience`

---

<a id="item-5"></a>
## [Qwen Releases Qwen4-35B-A3B, a 35B-Total/3B-Active Sparse MoE Open-Weight Model](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen published Qwen4-35B-A3B on Hugging Face as an open-weight image-text-to-text model built on a sparse Mixture-of-Experts architecture, with 35 billion total parameters and roughly 3 billion activated per step, plus a 1-million-token context window. Alibaba Cloud's Model Studio documentation describes it as the open-source version of the flagship Tongyi Qianwen series, released in December 2026, and Artificial Analysis already lists it at 25 on its Intelligence Index v5.0.2. Commenters note it lands close to much larger or more expensive models on the Artificial Analysis index — 25 versus 26 for Mistral Large 4 and 28 for Qwen3.8-Flash-Next — while still fitting on a single 96GB workstation GPU at high throughput, which makes it a genuinely deployable local model. Because the earlier Qwen3.8-27B spawned an entire finetuning cottage industry, this release is being watched as the likely base for a new wave of community fine-tunes and quantized distributions. Hacker News users report concrete deployment numbers: 4 lanes at 1M context and 438 tokens/s on an RTX-6000 MaxQ 96GB using NVFP4 plus DFlash2 (359 tokens/s with FP8), with NVFP4 accuracy loss described as within measurement error, and Unsloth has already published quantized weights. The main caveats are that MoE models must keep all 35B parameters resident in memory even though only ~3B are used per token, and testers say prompt adherence on complex tasks still trails Qwen-3.8-Flash-Next.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Background**: Mixture-of-Experts (MoE) models split their weights into many separate "expert" subnetworks and a routing layer fires only a few of them for each token, so a model has two numbers that matter: total parameters, which determine how much memory it needs, and active parameters, which determine how much compute and memory bandwidth each request actually spends. That is why Qwen4-35B-A3B needs room for 35B weights but runs roughly as fast as a 3B dense model. "Open-weight" means the full model weights are downloadable for local inference, quantization, or fine-tuning, as opposed to closed API-only models — the reason community members can benchmark it on their own GPUs within hours of release.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://help.aliyun.com/en/model-studio/qwen4-35b-a3b">qwen4-35b-a3b Model Info-Alibaba Cloud Model Studio (Model ...</a></li>
<li><a href="https://localmodel.run/guides/mixture-of-experts">Mixture of experts ( MoE ) explained for local LLMs · localmodel.run</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is broadly enthusiastic but sober: users trade hardware and quantization recipes (RTX-6000 MaxQ 96GB, NVFP4, FP8, DFlash2) and praise the coding and vision quality, with one image-to-HTML build test comparing it favorably against Minimax M4 and even Opus 5.5 for a local model. Skeptics and pragmatists push back that it is "not even close" to Qwen-3.8-Flash-Next on prompt adherence for complex tasks, and several hope Qwen ships a similar-sized dense Qwen4 variant with less verbose thinking traces.

**Tags**: `#LLM`, `#Qwen`, `#open-weight models`, `#local inference`, `#model benchmarks`

---

<a id="item-6"></a>
## [Tailscale v1.106 adds hybrid post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 introduces a hybrid post-quantum key exchange that pairs the classical X25519 ephemeral key agreement with ML-KEM inside WireGuard's Noise handshake, so every tunnel session negotiates quantum-resistant key material. The change is aimed specifically at blocking harvest-now-decrypt-later (HNDL) attacks against recorded traffic. HNDL attacks assume an adversary captures encrypted traffic today and decrypts it once a cryptographically relevant quantum computer exists, so shipping PQ protection now matters most for long-lived mesh VPN links carrying sensitive data. Because Tailscale is a widely deployed WireGuard-based product, this makes hybrid post-quantum key exchange concrete and default-adjacent for a large real-world user base rather than a lab experiment. The upgrade covers the ephemeral key exchange only: it does not make every security property of WireGuard's Noise handshake quantum-resistant, so the theoretical man-in-the-middle exposure remains but falls outside the HNDL threat model. The hybrid construction means a session stays secure as long as either X25519 or ML-KEM holds up, and rollout is version-gated, with community members already asking when the App Store build will catch up.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: WireGuard, the protocol Tailscale is built on, uses the Noise protocol framework (specifically an IKpsk2-style handshake) to establish session keys, and that handshake currently relies on classical elliptic-curve Diffie-Hellman such as X25519. Harvest-now-decrypt-later is the strategy of storing encrypted traffic today so a future quantum computer can break those classical keys and read it retroactively. Hybrid post-quantum key exchange is the standard mitigation: it combines a classical algorithm with a lattice-based KEM such as ML-KEM (the standardized successor to Kyber) so that breaking the session requires defeating both, which is why browsers already enable hybrids like X25519MLKEM768 in TLS.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Noise_Protocol_Framework">Noise Protocol Framework - Wikipedia</a></li>
<li><a href="https://havenmessenger.com/blog/posts/hybrid-post-quantum-tls-key-exchange/">Hybrid Post - Quantum TLS: How Your Browser Is Already Defending...</a></li>

</ul>
</details>

**Discussion**: The top comment from Thomas Ptacek frames the release accurately: this is a quantum-resistant ephemeral key exchange, not a fully post-quantum Noise handshake, and the residual man-in-the-middle gap sits outside HNDL scope. Others asked when the App Store build would ship the change and praised Tailscale's ease of use over vanilla WireGuard, while a few replies were off-topic complaints about the site's cookie banner and a dismissive "feels like Y2K" remark.

**Tags**: `#post-quantum-cryptography`, `#wireguard`, `#tailscale`, `#networking`, `#security`

---

<a id="item-7"></a>
## [MiniMax Releases M4: 2.74T-Parameter Open-Weight Multimodal MoE](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published the technical report for M4 on December 3, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1-million-token context window. The company says M4 running on Huawei's Ascend 950DT delivers 3x the serving throughput of Kimi K3.1 running on NVIDIA's GB300 at 100 tokens per second per user, with 1,589 tps single-chip decoding throughput. The performance claim is striking because the Ascend 950DT reportedly has only 50% of the GB300's HBM capacity and 13% of its compute, suggesting that model-architecture and serving co-design with domestic Chinese silicon can offset raw hardware disadvantages. If it holds up, it strengthens the case for a viable non-NVIDIA inference stack just as Chinese labs push open-weight frontier models. Despite the open-weight branding, the model weights had not yet been published at the time of the report, so the claims remain unverified by third parties. MiniMax positions M4 as a leader among open models on long-horizon coding and agentic tasks, and the report devotes substantial space to reinforcement learning, which community members noted is where most of the recent gains come from.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is an architecture in which a model contains many specialized sub-networks, or "experts", and routes each token to only a few of them, so a model can hold a huge parameter count while activating only a fraction per token — here 66B out of 2.74T. "Natively multimodal" means the model was trained on text, images and other modalities from the very start rather than having a vision encoder bolted on afterwards. Huawei's Ascend 950DT is the decode/training variant of its 950 chip, announced with 144 GB of HBM at 4 TB/s and 2 PFLOPS of MXFP4 compute, while NVIDIA's GB300 platform pairs a Blackwell Ultra GPU with up to 288 GB of HBM3e and remains the leader in MLPerf inference benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>
<li><a href="https://www.minimax.io/models/text/m3">MiniMax M3 - Coding & Agentic Frontier, 1M Context, Multimodal</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were split: several were impressed that MiniMax extracted such cost efficiency from Huawei silicon, with one joking that "Jensen's fears were warranted", while others warned that earlier MiniMax models M2 and M3 were heavily overfit to benchmarks and did not hold up in real-world coding, favoring Kimi K2.7/K3.x instead. Others praised the technical report's unusual breadth and depth for an open model, and one user reported testing reasoning effort levels through OpenRouter, finding all pelican renderings "pretty good" with token usage roughly as expected.

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#multimodal`, `#open-weight-models`, `#AI-hardware`

---

<a id="item-8"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open European base model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM, a European consortium, published Prelude 9B, its first official model — a dense, text-only multilingual base model trained on 1,024 GPUs over roughly 10 trillion tokens. The release is unusually complete under Apache 2.0: the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&B training logs, and evaluation results, with an instruct variant and a 32B model still in progress. Most "open" LLM releases ship only final weights, so this level of transparency — data, code, logs and every checkpoint — makes the training run genuinely reproducible and auditable, which is valuable for research on training dynamics and data provenance. It also signals a push for European technological sovereignty in AI, funded through EuroHPC supercomputing resources rather than a single US lab. Prelude 9B is explicitly a base model with no refusal behaviour or conversational ability, so it should not be deployed as a chatbot without fine-tuning and safety mitigations — a caveat that already surfaced in community testing of third-party GGUF quantizations. Training ran on the EuroHPC Leonardo and LUMI systems, and progress on the upcoming 32B model can be followed live through a public Hugging Face Space.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: A base model is the raw output of pre-training: it predicts likely continuations of text but has not been taught to follow instructions or converse, which is what later instruction tuning and safety training add. "Anneal" refers to the final phase of training where the learning rate is decayed, often on a higher-quality data mix; releasing both pre-anneal and post-anneal checkpoints lets researchers see exactly how that stage changes the model. Checkpoints are periodic snapshots of a model's weights during training, normally kept private, so publishing intermediate ones is what makes a run reproducible. Leonardo (CINECA, Italy) and LUMI (Finland) are EuroHPC JU flagship supercomputers funded by the European Commission and national partners.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://www.startuphub.ai/ai-news/ai-research/2026/openeurollm-opens-its-first-model-prelude-9b">OpenEuroLLM opens its first model, Prelude 9B | StartupHub.ai</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters broadly welcomed the release, with the strongest praise reserved for the fact that training and data-prep code, logs and full training observability are genuinely open rather than just the weights. Others pointed to the public dashboard for the in-progress 32B model and flagged a puzzle: a third-party GGUF quantization of the base model appeared to behave differently from the "no refusal behaviour" description. A minority voiced skepticism that European funding access, rather than real impact, is the underlying motive.

**Tags**: `#open-source-llm`, `#european-ai`, `#model-release`, `#reproducibility`, `#llm-training`

---

<a id="item-9"></a>
## [AWS re:Invent 2026: Trainium3SR Leads Expanded Annapurna Silicon Lineup](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis published a technical wrap-up of AWS re:Invent 2026 detailing AWS's expanded Annapurna custom silicon roadmap, led by Trainium3SR for low-latency LLM inference, plus Trainium4, Graviton5, and Nitro v7; Amazon also introduced the Ergo open-weights agentic model. AWS is moving beyond general-purpose cloud silicon into specialized low-latency inference, directly challenging Nvidia and other AI accelerator vendors while giving cloud customers more price-performance options for LLM serving. Trainium3SR pairs Trainium3 with a separate SRAM-based chip to accelerate the decode phase of LLM inference, while Graviton5 targets general cloud workloads and Nitro v7 improves everyday workload price-performance. Separately, Ergo is a 1.1-trillion-parameter open-weights model for coding agents, not a custom silicon product.

rss · Semianalysis · Dec 4, 04:01

**Background**: Annapurna Labs is Amazon's in-house semiconductor division, acquired in 2015, which designs the Nitro, Graviton, and Trainium chip families used across AWS. Trainium is AWS's purpose-built AI accelerator for training and inference, while Graviton is its Arm-based server CPU line. LLM inference has two main phases—prefill, which processes the prompt, and decode, which generates tokens one by one—and decode is often memory-bandwidth and latency sensitive, motivating SRAM-heavy designs like Trainium3SR.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Annapurna_Labs">Annapurna Labs - Wikipedia</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Frontier Open Weight Model - Amazon Ergo</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#custom silicon`, `#AI accelerators`, `#semiconductors`, `#cloud infrastructure`

---

<a id="item-10"></a>
## [Eight Tech Giants Back NIST Post-Quantum Cryptography Standards](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement declaring strong support for U.S. government guidance and urging organizations to adopt NIST's post-quantum cryptography (PQC) algorithms and accelerate migration as quickly as possible, while pledging to help implement the change across the internet. The statement coincides with a December 1 NSA cybersecurity advisory telling National Security System operators to speed up PQC migration, beginning with inventorying cryptographic assets and upgrading to TLS 1.3. Having eight of the most influential cloud, browser, OS and AI companies align on a single migration message gives PQC adoption an industry-wide mandate rather than a scattered, vendor-by-vendor effort, and the NSA guidance effectively pushes U.S. national security systems onto a faster timeline. Since these companies collectively operate much of the world's TLS traffic and cryptographic libraries, their support materially shapes how quickly ordinary users and enterprises end up shielded from future quantum attacks. The joint statement is an endorsement and call to action rather than a technical specification, and it does not itself set hard deadlines. NIST has finalized three PQC standards (FIPS 203 ML-KEM, FIPS 204 ML-DSA, FIPS 205 SLH-DSA) that can be deployed today, while a fourth based on FALCON (FIPS 206, FN-DSA) remains in draft and is expected in late 2026 or early 2027; the NSA's emphasis on TLS 1.3 reflects that the newer protocol is where hybrid post-quantum key exchange is being rolled out.

telegram · zaihuapd · Dec 4, 06:27

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical and quantum computers; a sufficiently large quantum computer running Shor's algorithm could break the RSA and elliptic-curve cryptography that underlies most of today's HTTPS, VPNs and digital signatures. Because encrypted data can be recorded now and decrypted later, security agencies argue migration must start well before such machines exist. NIST launched its PQC standardization competition in 2016, selected the first algorithms in 2022, and finalized the first three standards in August 2024. TLS 1.3, defined in 2018, is the current version of the protocol that secures HTTPS and most other encrypted internet traffic.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_1.3">TLS 1.3</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#PQC migration`, `#industry announcement`

---