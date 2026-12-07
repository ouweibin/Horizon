---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 32 items, 6 important content pieces were selected

---

1. [Anonymous Lean Formalization Claims to Resolve Singularities Problem](#item-1) ⭐️ 9.0/10
2. [Google DeepMind Open-Sources Formal Papers: Lean 4 Formalizations of 28,000 Math and CS Papers](#item-2) ⭐️ 9.0/10
3. [Tencent's Hy4 and HyProver solve 65 of 140 open math problems](#item-3) ⭐️ 8.0/10
4. [NSA Weighs Sweeping Restrictions on AI-Powered Cryptography Research](#item-4) ⭐️ 8.0/10
5. [Tianwen-2 Completes First Sampling of Asteroid 2016 HO3](#item-5) ⭐️ 8.0/10
6. [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anonymous Lean Formalization Claims to Resolve Singularities Problem](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

An anonymous posting hosted on Bhargav Bhatt's IAS web page presents a Lean formalization that claims to prove the resolution of singularities in algebraic geometry. The submission appeared without named authors or affiliation, and it links to a Lean Zulip discussion thread and a live compilation of the proof. Resolution of singularities has been a central open problem in algebraic geometry for roughly 60 years, and Heisuke Hironaka won a Fields Medal for proving only the characteristic-zero case in 1964, so a machine-checked full proof would be a landmark result. Because the work is anonymous and its theorem statements have not yet been vetted, it is also a test case for how the mathematical community evaluates provenance and trust in formalized mathematics. The Lean kernel can verify that the proof term type-checks, but it cannot confirm that the formal statements actually encode the intended mathematical claim, which is where errors or loopholes would most likely hide. The formalization is unverified by outside experts, and commenters note that producing such a proof with AI assistance could have cost millions of dollars in inference compute.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**Background**: Resolution of singularities asks whether every algebraic variety can be replaced by a smooth (non-singular) variety that maps to it birationally — intuitively, whether the sharp corners and self-intersections of a geometric object can always be smoothed out without losing essential information. Hironaka proved this for fields of characteristic zero in 1964, while the general positive-characteristic case remains open. Lean is an interactive theorem prover based on dependent type theory, in which proofs are written as terms that a small trusted kernel checks for correctness, so a successful compile gives very high confidence in the logic of a proof given its axioms and statements.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://lefttosolve.com/p/AlgebraicGeometry.resolution_of_singularities">Resolution of singularities in positive characteristic. · Left to Solve</a></li>

</ul>
</details>

**Discussion**: Commenters are excited but cautious: one argues that code size is irrelevant and that the real question is whether the theorem statements faithfully capture the problem, since the Lean kernel's checking is otherwise reliable. Others highlight the scale of the result (noting Hironaka's Fields Medal for a special case) and express surprise that an anonymous party, plausibly spending millions of dollars in inference compute, would drop such a proof without attribution.

**Tags**: `#formal-verification`, `#lean-prover`, `#algebraic-geometry`, `#mathematics`, `#research`

---

<a id="item-2"></a>
## [Google DeepMind Open-Sources Formal Papers: Lean 4 Formalizations of 28,000 Math and CS Papers](https://github.com/google-deepmind/formal-papers) ⭐️ 9.0/10

Google DeepMind released Formal Papers on GitHub, an open-source collection of AI-generated Lean 4 formalizations spanning 43 repositories and covering nearly 28,000 mathematics and computer-science papers, each checked by the Lean 4 kernel. In the initial release, 1,109 papers are flagged as having key conclusions that were disproven or potentially misformalized, meaning the Lean statement may deviate from the original paper's claim. This is one of the largest public corpora of machine-generated formal proofs to date, turning formal verification from a hand-crafted, per-paper effort into a scalable, automated pipeline operating on an entire literature. The 1,109 flagged papers also suggest that large-scale AI formalization can act as an error-detection mechanism for published mathematics and computer science, potentially catching mistakes that peer review missed. Every formalization is verified by the Lean 4 kernel, but kernel acceptance only guarantees that the proof matches the written Lean statement — not that the statement faithfully captures the original paper's claim, which is why DeepMind expects some of the 1,109 flagged cases to be genuine errors and others to be misformalizations. The whole collection is organized across 43 separate repositories, and the project is explicitly labeled as an initial version.

telegram · zaihuapd · Dec 7, 00:19

**Background**: Lean is an open-source proof assistant and functional programming language based on the calculus of constructions with inductive types; in Lean, a theorem must be proved by machine-checkable steps, so the kernel either accepts the proof or rejects it. Formal verification means proving a statement correct with respect to a formal specification, and a formal proof is a finite sequence of statements each of which is an axiom, an assumption, or follows from earlier statements by an inference rule. The hard part is the translation step: turning a natural-language theorem into a precise formal statement, which is where large language models are now being applied at scale.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_proof">Formal proof - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#DeepMind`, `#AI for mathematics`, `#open source`

---

<a id="item-3"></a>
## [Tencent's Hy4 and HyProver solve 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent released Hy4 — an 800B-parameter model with 50B active parameters — and HyProver, a multi-agent theorem-proving system, as open-source, reporting that the two together solved 65 of 140 open mathematical benchmark problems. Of those, 52 were solved by the standalone Hy4 model and 13 additional problems were solved only when Hy4 was paired with HyProver, which uses Lean to check and guide proofs. The results suggest open-weight models are becoming credible research assistants for working mathematicians, and that pairing a general model with a formal proof checker like Lean can unlock problems the model cannot solve on its own. Tencent also released model weights and reasoning data, which lets other labs reproduce and build on the pipeline rather than treating it as a closed demo. Tencent reports that when Hy4 failed a problem it explicitly acknowledged the gap 95.7% of the time, and it concedes that a notable gap remains between Hy4 and top proprietary models on hard internal benchmarks for research-level mathematics and long-horizon coding. Community-run Lean formalization tests put Hy4-Flash at roughly 32% on a 74-question subset of AutoFormBench, well behind Astra 6.2 at 74% but ahead of several other open and closed models.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an open-source proof assistant and functional programming language in which mathematical statements are written as formal theorems and every proof step is checked by a small trusted kernel, with a large shared library of formalized mathematics called Mathlib. Because Lean mechanically verifies a proof, an LLM can attempt a proof, get an error, and retry — turning theorem proving into a search loop with automatic feedback. Benchmarks of genuinely open (previously unsolved) problems are used to test whether models can contribute new mathematics rather than recall known answers.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4">GitHub - Tencent-Hunyuan/Hy4</a></li>
<li><a href="https://hy.tencent.ai/research/hy4">Tencent Hy</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were impressed that a model with modest measured intelligence scores and roughly a third the size of its comparison models found these results, and one clarified that 65 is the total solved count rather than an age. The sharpest pushback was that the models are not reasoning by pure intelligence but exploiting Lean as a trial-and-error feedback loop, making progress mostly a function of time and token budget — with Lean, not the model, as the real star. Others remained skeptical that open models of this tier can meaningfully attack open research problems.

**Tags**: `#AI/ML`, `#mathematics`, `#theorem-proving`, `#Lean`, `#open-source-models`

---

<a id="item-4"></a>
## [NSA Weighs Sweeping Restrictions on AI-Powered Cryptography Research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported on December 6, 2026 that the U.S. National Security Agency is weighing sweeping restrictions on AI-powered cryptography research by AI companies, citing two people familiar with the matter. The proposed measures could include requiring researchers to hold security clearances and giving the NSA priority access to any major code-breaking findings, and Google, OpenAI and Anthropic reportedly paused such work at the agency's request. If enacted, this would be the tightest U.S. restriction on cryptography research since the 1990s crypto wars, directly touching academic freedom, publication norms and the competitive position of American AI labs. Because public-key cryptography underpins TLS, banking, messaging and software supply chains, any government-imposed limits on research that probes its strength affect virtually every internet user and vendor. The reporting rests on two anonymous sources, and the scope of the restrictions, the legal authority behind them and whether they would cover publication or only federally funded work remain unclear. OpenAI and Anthropic said on Saturday that they are still running encryption tests and argued that slowing legitimate research will not prevent adversaries from making similar discoveries.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**Background**: Modern public-key cryptography (RSA, elliptic-curve schemes, and the newer lattice-based post-quantum standards NIST finalized in 2024 such as ML-KEM and ML-DSA) relies on mathematical problems believed to be hard to solve, so a practical method for solving one would break a large share of today's secure communications. Recent work from OpenAI and Anthropic reportedly described a theoretical quantum attack on the mathematics behind two of the new post-quantum standards, though the companies said it poses no immediate threat. The comparison to the 1990s refers to the 'crypto wars,' when the U.S. treated encryption as a munition under export control rules and pushed the Clipper chip, before eventually loosening restrictions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nsa-ai-restrictions-cryptography.html">NSA is weighing restrictions on AI-powered cryptography work</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly skeptical: some read the move as a signal that the NSA already knows of undisclosed classical weaknesses in widely used schemes, while others compared it to the 1990s encryption bans. Several questioned what legal authority the agency has to restrict research conducted inside the U.S., and one expressed concern that collaboration between frontier labs and the government leads to officials picking winners and losers.

**Tags**: `#cryptography`, `#AI policy`, `#NSA`, `#national security`, `#security research`

---

<a id="item-5"></a>
## [Tianwen-2 Completes First Sampling of Asteroid 2016 HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

China's Tianwen-2 probe successfully collected its first sample from near-Earth asteroid 2016 HO3 on Saturday, the China National Space Administration confirmed. The spacecraft autonomously aligned with the sampling zone from 30 meters above the surface, descended vertically, touched down at 11:59 and lifted off again after collecting material. This is China's first asteroid sample-return attempt and one of the most technically demanding deep-space operations it has carried out, since 2016 HO3 is the smallest body ever targeted for sampling. Success here would make China only the third country to bring asteroid material back to Earth and would feed directly into plans for future small-body and planetary-defence missions. 2016 HO3 is only about 27 meters across and rotates roughly once every 28 minutes, leaving little margin for error during the touch-and-go maneuver; the probe has been gathering high-resolution images, spectra and thermal-radiation data since rendezvousing with the asteroid on July 1, 2026. Tianwen-2 will continue sampling and science work before departing for Earth in April 2027, and the mission is also slated to visit main-belt comet 311P.

telegram · zaihuapd · Dec 6, 07:39

**Background**: 2016 HO3, also known as Kamoʻoalewa, is a tiny Apollo-type near-Earth asteroid discovered in 2016 by the Pan-STARRS survey; it is a quasi-satellite of Earth, meaning it orbits the Sun on a path that keeps it near our planet. Its Earth-like orbit and spectral similarity to space-weathered lunar material have led scientists to suspect it may be debris ejected from the Moon. Tianwen-2 launched on May 29, 2025 as the second mission in China's planetary exploration program, following the Tianwen-1 Mars orbiter and rover, and is designed to last roughly a decade.

<details><summary>References</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1375679.shtml">China's Tianwen-2 probe conducts first asteroid sampling - Global Times</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tianwen-2">Tianwen - 2 - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asteroid_2016_HO3">Asteroid 2016 HO3</a></li>

</ul>
</details>

**Tags**: `#space exploration`, `#Tianwen-2`, `#asteroid sampling`, `#China aerospace`, `#science news`

---

<a id="item-6"></a>
## [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](https://t.me/zaihuapd/45601) ⭐️ 8.0/10

On December 3, MiniMax released a technical report for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1 million-token context window, though model weights have not yet been published. MiniMax claims the model leads open models on long-horizon coding and agent tasks, and achieves 1,589 tokens-per-second single-chip decoding throughput and 100 tokens-per-second per user on Huawei Ascend 950DT. If substantiated, M4 would be one of the largest models on an open-model trajectory, and its Huawei Ascend throughput claims signal that Chinese labs are optimizing deeply for domestic AI hardware rather than only Nvidia GPUs. A 1M-token context plus strong agent and coding performance matters for codebase-scale understanding and long-running autonomous tasks, which could influence how developers and enterprises choose both models and hardware stacks. M4 uses a sparse MoE design that activates only 66 billion of its 2.74 trillion parameters per token, keeping inference compute far below the total parameter count. The throughput comparison is against smaller open models running on GB300 rather than same-scale models, so it is not an apples-to-apples benchmark, and with weights unreleased and no independent reproduction yet, the performance claims still require third-party verification.

telegram · zaihuapd · Dec 6, 12:31

**Background**: Mixture-of-Experts (MoE) models use a gating mechanism to route each input through only a subset of expert subnetworks, so total parameter count can grow while per-token compute stays comparatively modest. A 1 million-token context window means the model can process an entire codebase or hundreds of pages of documents at once, though window size alone does not guarantee strong long-context reasoning and should be checked against long-context benchmarks. Huawei Ascend 950DT is the high-bandwidth version of Huawei's fourth-generation Ascend AI chip, featuring the self-developed HiZQ 2.0 HBM system with 144GB capacity and up to 4TB/s bandwidth, and it is slated to launch on Huawei Cloud in 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://flopper.io/gpu/huawei-ascend-950dt">Huawei Ascend 950DT Specs: FP4, FP8, 144 GB | Flopper.io</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kimi_(AI)">Kimi (AI) - Wikipedia</a></li>
<li><a href="https://benchlm.ai/best/large-context-window">Best Large Context LLMs (December 2026): 1M+ Windows Ranked</a></li>

</ul>
</details>

**Tags**: `#MiniMax M4`, `#MoE`, `#Multimodal LLM`, `#Long Context`, `#Huawei Ascend`

---