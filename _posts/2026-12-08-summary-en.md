---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 38 items, 8 important content pieces were selected

---

1. [Levent Alpöge claims proofs of ABC and Vojta conjectures](#item-1) ⭐️ 9.0/10
2. [CVE-2026-143532: Unprivileged Linux users can hijack TCP ports since kernel 4.11](#item-2) ⭐️ 8.0/10
3. [Researcher finds unpatched buffer overflow in Zoom's custom H.264 decoder](#item-3) ⭐️ 8.0/10
4. [TeamViewer Patches CVSS 10.0 Client Remote Code Execution Chain](#item-4) ⭐️ 8.0/10
5. [Blogger Argues GitHub Needs Collective Moderation Primitives to Curb PR Spam](#item-5) ⭐️ 8.0/10
6. [Researchers Claim Telegram Voice-Message RCE Lets Attackers Run Code on Devices](#item-6) ⭐️ 8.0/10
7. [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Interoperability Alliance](#item-7) ⭐️ 8.0/10
8. [Microsoft Releases Sico-GUI, a Local Android GUI Agent Built on Alibaba's Qwen 3.5](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Levent Alpöge claims proofs of ABC and Vojta conjectures](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐️ 9.0/10

Mathematician Levent Alpöge announced on Twitter that he and an unnamed colleague have proofs of the ABC conjecture, Vojta's conjecture, and an effective Mordell-type result, saying they got there "a couple days after" his earlier claimed Generalized Riemann Hypothesis result. As of the announcement, only statements — reportedly with Lean formalizations — have been released, not the proofs themselves. The ABC conjecture alone would immediately imply a long list of famous results in number theory, and Vojta's conjecture is an even broader principle from which ABC and much of Diophantine geometry are expected to follow, so a valid proof would be a paradigm shift for the field. The claim also intensifies the debate about whether large language models such as Claude — Alpöge is employed by Anthropic — can now contribute to genuinely new mathematical theory rather than just formalization and search. No full proofs have been posted, so the claim is entirely unverified, and Alpöge himself recently described his ~250,000-page Riemann Hypothesis proof as a joke while conceding his Lean code needed work, which is a strong reason for caution. Verifying results of this depth normally takes experts months to years, and the announcement's own framing suggests the key step was finding "the right definition" rather than a long technical argument.

hackernews · magoghm · Dec 7, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50802204)

**Background**: The ABC conjecture, proposed by Joseph Oesterlé and David Masser in 1985, says that for coprime positive integers with a + b = c, c can rarely be much larger than the radical of abc — the product of its distinct prime factors; if true, it would imply Fermat's Last Theorem for sufficiently large exponents and many other results. Vojta's conjecture, introduced by Paul Vojta in 1987, is a sweeping statement about how closely rational points on an algebraic variety over a number field can approach a divisor, and it is believed to imply ABC and much of Diophantine geometry. Lean is an interactive proof assistant used to machine-check formal proofs, and the Generalized Riemann Hypothesis (GRH) is a widely believed extension of the Riemann Hypothesis to Dirichlet L-functions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://officechai.com/ai/after-riemann-hypothesis-proof-anthropics-levent-alpoge-says-he-has-used-claude-to-prove-the-abc-conjecture-vojta-and-effective-mordell/">After Riemann Hypothesis Proof, Anthropic's Levent Alpöge ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were most struck by the Vojta claim — one called it "shocking" and ranked it among a personal list of "pinnacle" conjectures alongside GRH, Langlands, and the Hodge/Tate/Standard conjectures — while others argued credit belongs to generations of mathematicians who worked to remove ambiguity from mathematical thought and expression rather than to AI companies. Several read the news as evidence that LLMs can produce novel and useful theory, and at least one commenter joked about hoping 2027 will be AI's moment for physics.

**Tags**: `#number theory`, `#ABC conjecture`, `#Vojta conjecture`, `#mathematical proofs`, `#LLMs`

---

<a id="item-2"></a>
## [CVE-2026-143532: Unprivileged Linux users can hijack TCP ports since kernel 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A disclosure on the oss-security mailing list (December 7, 2026) describes CVE-2026-143532, a Linux kernel TCP flaw that lets an unprivileged local user hijack a TCP port belonging to another user on kernels from 4.11 onward. The attacker first binds a socket that does not conflict with the victim's (for example an IPv6-only socket on the same port as a service listening on 0.0.0.0), then binds a second socket that does conflict; the kernel's cached fast-path check accepts the second bind without a fresh conflict check, so the attacker ends up listening on the victim's address and port. Patched kernels are now available. Because the flaw only requires an unprivileged local account, it matters most on shared multi-user machines — bastion and jump hosts, build servers, HPC clusters and container hosts — where an attacker who already has a shell could impersonate or intercept a service listening on a high port and harvest credentials or hijack sessions. It is a privilege-boundary bug rather than a remote wormable flaw, but the fix is a routine kernel update, so affected operators should patch promptly and audit for the terse changelog entry. Exploitation is blocked for privileged ports below 1024, where the kernel still enforces the capability check, so a normal user cannot hijack sshd or an HTTPS web server; it also fails if the legitimate service already handles IPv6 or if anything else prevents the attacker from binding that port at all, and per commenters the trick works in reverse too (a victim on IPv6-only [::]:port can be seeded with an AF_INET 0.0.0.0 bind before a dual-stack bind). Beyond updating the kernel, mitigations include restricting unprivileged port binding or limiting which ports each service may use, both of which are system-specific and may break existing services.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**Background**: When a program binds a TCP port, the Linux kernel compares the new socket against every socket already using that port and refuses the bind if the addresses would conflict — for instance two sockets both claiming 0.0.0.0:8080. To keep this fast, the kernel caches a pointer to one socket on the port that already passed the conflict check and reuses it for later binds, and that optimization is where the second bind slips through without a full re-check. The subtlety around IPv6 is that a socket bound to [::] can be IPv6-only or dual-stack depending on the net.ipv6.bindv6only setting, so a v6-only bind on a port can be legal even while a v4 wildcard bind occupies it. CVE-2026-143532 is the identifier assigned to this bug, and a CVE is the standard public tracking number used to coordinate fixes and advisories across distributions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss- security - CVE-2026-143532: Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (618 points, 142 comments) is broadly skeptical of dramatic headlines: commenters stress that ports below 1024 remain protected, and that a service supporting IPv6 or any other obstacle to binding the port makes the attack fail, so most people are not exposed as an initial vector. Several see the real risk as post-exploitation on shared bastion/jump boxes, one reader notes they had already updated to a fixed kernel without noticing the terse changelog, and others suggest auditd rules to catch the behavior while expressing surprise that such a bind-check logic bug survived since 4.11.

**Tags**: `#Linux kernel`, `#security vulnerability`, `#TCP networking`, `#privilege escalation`, `#CVE`

---

<a id="item-3"></a>
## [Researcher finds unpatched buffer overflow in Zoom's custom H.264 decoder](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A security researcher published a detailed write-up describing a still-unpatched buffer overflow in Zoom's in-house H.264 video decoder, which ships as zlt.dll on Windows with equivalents on Linux, macOS and Android. According to the report, Zoom closed the vulnerability report as "Informative" rather than issuing a fix. Zoom is used by hundreds of millions of people for meetings, and its decoder processes video bitstreams coming from other participants, so a memory-safety bug in that parsing code is a potential remote attack surface. The case also highlights how custom, in-house media code can quietly inherit the kinds of flaws that open-source codec libraries have spent years hardening against. The researcher demonstrated local code execution but has not proven that the overflow can be triggered remotely through a crafted meeting stream, so the practical remote-exploitation risk remains theoretical. Notably, the flaw sits in Zoom's own "zlt" H.264 decoder rather than a widely audited third-party library, and the disclosure comes with no patch available to users.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**Background**: Video codecs compress raw video into compact bitstreams that decoders must parse in real time; that parsing pipeline involves complex length and buffer handling and has historically been a common source of memory-corruption vulnerabilities in codec libraries such as H.264/HEVC implementations. A buffer overflow occurs when a program writes more data than a buffer can hold, potentially letting an attacker overwrite adjacent memory and hijack execution flow. A "zero-day" means the flaw is publicly known without an available fix, and "RCE" (remote code execution) means an attacker could run their own code on the victim's machine. In a conferencing client, the decoder is especially sensitive because it processes content supplied by other meeting participants rather than by the local user.

<details><summary>References</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom's custom video codec</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-a-buffer-overflow-in-zoom-s-custom-video-codec-remains-unpatched">Researcher reports Zoom codec overflow without a proven ...</a></li>

</ul>
</details>

**Discussion**: Commenters spent little time on the codec bug itself and instead focused on Zoom's footprint on user machines, with one reporting that Zoom installed an hourly update scheduled task that ran even when other users were logged in and later caused an online proctored exam to be terminated for an "unauthorized program." Another commenter pushed back on the author's personal asides in the write-up, such as the mention of ADHD and burnout, suggesting such framing distracts from the technical content.

**Tags**: `#security research`, `#zero-day`, `#RCE`, `#Zoom`, `#video codec`

---

<a id="item-4"></a>
## [TeamViewer Patches CVSS 10.0 Client Remote Code Execution Chain](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer released security updates on December 7 for all supported platforms, fixing a critical vulnerability chain (tracked as CVE-2026-125690 and published as bulletin TV-2026-1017) with a CVSS 3.1 base score of 10.0 that could allow an attacker to execute code over a network. The desktop client fix ships in version 15.84.7, and the flaws affect TeamViewer Remote, Tensor and ONE clients. TeamViewer is one of the most widely deployed remote-support tools in the world, so a network-exploitable, maximum-severity flaw in its clients puts a huge population of corporate and unattended-access machines in scope for a single unpatched endpoint. Because these clients are often installed once and forgotten on servers and kiosks, lagging update hygiene turns a patched bug into a long-tail exposure risk. TeamViewer says there is no indication the flaw has been exploited and is withholding technical details for now; as an additional precaution it has deployed a server-side measure so devices running an affected version only accept connections from partners they have previously connected to, which explicitly does not replace installing the update. Users who cannot patch immediately are advised to stop the relevant application and service in the meantime.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**Background**: CVSS (Common Vulnerability Scoring System) is an open standard that rates vulnerability severity on a 0–10 scale, where 10.0 denotes maximum severity — typically remotely exploitable with no authentication or user interaction required. A "vulnerability chain" means several separate bugs must be combined in sequence to achieve an outcome (here, remote code execution) that no single flaw would allow on its own. Remote-access products like TeamViewer are especially sensitive because they are designed to let an outside party control a machine, so a flaw in the client can bypass the trust model the software exists to enforce.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html">TeamViewer Warns of Critical CVSS 10.0 Flaw That Could Allow...</a></li>
<li><a href="https://appleinsider.com/articles/26/12/07/update-teamviewer-right-now-or-risk-a-zero-click-attack">Update TeamViewer now or risk a zero-click attack</a></li>
<li><a href="https://github.com/foxcornlab/teamviewer-scanner">GitHub - foxcornlab/ teamviewer -scanner: Detection-only triage for...</a></li>

</ul>
</details>

**Discussion**: Commenters were split between reassurance and unease: several noted the 10.0 score looks scarier than the practical risk since there is no evidence of exploitation and patches exist, while others pushed users toward browser-based clients over installed apps. A recurring request was for a client-only mode in commercial remote-desktop tools — analogous to SSH's client/server split — so a machine can provide support without ever accepting inbound access, and one commenter noted the stock market barely reacted.

**Tags**: `#security-vulnerability`, `#TeamViewer`, `#remote-access`, `#CVSS`, `#patching`

---

<a id="item-5"></a>
## [Blogger Argues GitHub Needs Collective Moderation Primitives to Curb PR Spam](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 8.0/10

Developer woodruffw published a blog post arguing that GitHub's moderation tools operate only at the scope of individual accounts and organizations, which leaves maintainers unable to act collectively against unsolicited and AI-generated pull request spam. He proposes "collective moderation primitives" that would let maintainers share moderation decisions and mass-apply them across projects to protect the open-source commons. Open-source maintainers are increasingly overwhelmed by low-quality, AI-generated pull requests, and the current account-level block/report model forces each project to rediscover the same bad actors independently. A shared, collective moderation layer could shift the burden of defense from individual maintainers to the ecosystem as a whole, affecting anyone who accepts outside contributions. The proposal is a design argument rather than a shipped feature, and commenters noted the hard part is governance: collective moderation would require codified community standards so people are not punished in one project for rules that only apply in another. Existing mitigations already exist, such as the Lean project's bot that auto-closes new PRs unless the contributor was pre-approved via an issue discussion, and one commenter's gharchive analysis found that almost no users open PRs to five or more repositories they don't maintain — those few are all bots or scripts.

hackernews · woodruffw · Dec 7, 16:54 · [Discussion](https://news.ycombinator.com/item?id=50797440)

**Background**: A pull request (PR) is GitHub's mechanism for proposing code changes to a repository, which a maintainer must review and merge. Because opening a PR costs the contributor almost nothing while reviewing it costs the maintainer significant time, maintainers have long dealt with low-effort or spammy submissions, and the rise of AI coding assistants has sharply increased the volume of plausible-looking but incorrect changes. GitHub's current moderation primitives — blocking a user, reporting abuse, or restricting an organization — work at the level of an individual account or a single repository/org, not across the many independent projects a bad actor may target.

<details><summary>References</summary>
<ul>
<li><a href="https://navendu.me/posts/ai-generated-spam-prs/">AI-Generated Spam Pull Requests - Navendu Pottekkat</a></li>
<li><a href="https://thenewstack.io/ai-generated-code-crisis/">Open source maintainers are drowning in AI-generated pull ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was broadly sympathetic to the problem but skeptical of easy fixes. Commenters shared data showing PR behavior is extremely concentrated (nearly everyone PRs only one or two repos), described invite-only models like Lean's auto-close bot, and worried that collective moderation would require codifying community standards that differ wildly between projects, risking punishment of well-intentioned newcomers; one maintainer said what they'd actually welcome is a well-written bug or feature prompt, not generated code.

**Tags**: `#open-source`, `#github`, `#moderation`, `#ai-generated-content`, `#oss-sustainability`

---

<a id="item-6"></a>
## [Researchers Claim Telegram Voice-Message RCE Lets Attackers Run Code on Devices](https://t.me/zaihuapd/45623) ⭐️ 8.0/10

On December 7, FearsOff co-founder and CTO Kirill Firsov, together with researcher h4x0r_dz, disclosed a high-severity remote code execution (RCE) vulnerability in Telegram, claiming that a specially crafted audio message executes malicious code once the victim presses play. In a demo video, playing the audio in the macOS Telegram client launched the system Calculator to prove code execution, and the researchers say iOS, Android and desktop clients are all affected. Telegram has hundreds of millions of users, and an RCE that triggers from a routine action like playing a voice note would require no suspicious file download or link click, potentially exposing devices to data theft with minimal user interaction. If confirmed, it would rank among the more serious client-side flaws disclosed in a mainstream messaging app and put pressure on Telegram to ship and document a fix across all platforms. The demonstration was performed on the macOS desktop client, while the researchers assert the flaw extends to iOS and Android; the disclosure appears to have been made without an available patch at the time. Telegram's Pavel Durov has since characterized the underlying issue as an FFmpeg bug fixed in FFmpeg 8.1.2, noting that Telegram's iOS and Android apps had already moved to the fixed version and that many other apps playing audio or video rely on the same library, so the problem was not Telegram-specific.

telegram · zaihuapd · Dec 7, 15:20

**Background**: Remote code execution (RCE) is a vulnerability class in which an attacker can make a target machine run arbitrary code of their choosing over a network, and it is generally considered among the most severe kinds of security flaw because it can lead to full device compromise and data theft. Messaging apps decode and play media locally, so a bug in the media parsing or decoding pipeline can turn a seemingly harmless audio file into an attack vector. Many apps outsource that decoding to the open-source FFmpeg library, which means a single flaw in such a shared component can affect a broad range of products at once.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/pavel-durov-telegram-voice-message-flaw-patched/">Telegram 's Pavel Durov says voice message flaw has been patched</a></li>
<li><a href="https://t.me/durov/581">Telegram : View @durov</a></li>
<li><a href="https://en.wikipedia.org/wiki/Arbitrary_code_execution">Arbitrary code execution - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#remote-code-execution`, `#telegram`, `#mobile-security`

---

<a id="item-7"></a>
## [NVIDIA, Microsoft, OpenAI and Notion Form AI Agent Interoperability Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

On December 7, NVIDIA, Microsoft, OpenAI and Notion announced an industry alliance, initiated by Notion (which first approached Microsoft, with NVIDIA and OpenAI joining later), to make different AI agents share data and context across platforms. In a joint open letter the group said it will extend existing specifications such as MCP, AGENTS.md, Agent Skills and Agent Plugins and fill the gaps between them, while inviting other vendors to join or to build compatible implementations through standard APIs. Agent tooling is currently fragmented: enterprises building multi-step agents must re-upload documents and instructions every time they switch platforms, and a standard backed by four major infrastructure and application vendors could reduce that friction across the whole ecosystem. If the alliance gains adoption, it could become the de facto interoperability layer for agent context, affecting every developer and enterprise that builds on these vendors' platforms. The alliance explicitly frames MCP, AGENTS.md, Agent Skills and Agent Plugins as already widely adopted foundations rather than new inventions, and positions its work as extension and gap-filling on top of them. A notable limit is scope: users' conversation history, long-term memory and preferences remain internal state on each original platform and are not forcibly shared, so only context-passing mechanisms — not user memory itself — are being standardized.

telegram · zaihuapd · Dec 8, 02:11

**Background**: MCP (Model Context Protocol) is an open standard, originally introduced by Anthropic, that gives AI applications a single universal way to connect to external data sources, tools and workflows instead of building fragmented per-integration connectors. AGENTS.md is a complementary convention often described as a "README for agents": a markdown file checked into a repository that supplies project-specific context and instructions to coding agents. Agent Skills and Agent Plugins are packaging formats that let capabilities be distributed to agents and reused across hosts. The new alliance builds on this stack, which already saw AGENTS.md donated to the Linux Foundation's Agentic AI Foundation in late 2025.

<details><summary>References</summary>
<ul>
<li><a href="https://modelcontextprotocol.io/">What is the Model Context Protocol ( MCP )? - Model Context Protocol</a></li>
<li><a href="https://agents.md/">AGENTS.md</a></li>
<li><a href="https://www.unite.ai/openai-commits-to-interoperable-context-standards-for-ai-agents/">OpenAI Commits to Interoperable Context Standards for AI Agents</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#interoperability standards`, `#MCP`, `#industry alliance`, `#agent infrastructure`

---

<a id="item-8"></a>
## [Microsoft Releases Sico-GUI, a Local Android GUI Agent Built on Alibaba's Qwen 3.5](https://www.ithome.com/1/038/385.htm) ⭐️ 8.0/10

On December 5, Microsoft released Sico-GUI, a local AI model that captures Android screenshots, understands the on-screen interface, and then clicks, swipes, or types on the user's behalf to operate apps. The model comes in four sizes ranging from 0.8B to 9B parameters and is built on Alibaba's Qwen 3.5 rather than Microsoft's own Phi family, with all four variants released under the MIT license on Hugging Face. It is notable that Microsoft chose a third-party Chinese open-weight model as the foundation for its own GUI agent, signalling that Qwen has become a default backbone for downstream agent research even at rival labs. A permissively licensed, locally runnable Android agent also lowers the barrier for developers who want phone automation without sending screen data to a cloud API. On Google's AndroidWorld benchmark, which consists of 116 hand-crafted tasks across 20 real apps, the largest Sico-GUI model completed 61.5% of tasks while the smallest 0.8B version managed only 29%. The checkpoints are free to download but require additional configuration before they can be run on a physical phone.

telegram · zaihuapd · Dec 8, 06:05

**Background**: A GUI agent is an AI system that perceives a device's screen visually and takes actions such as tapping, swiping, or typing to complete user-specified tasks, rather than relying on app APIs. AndroidWorld is Google Research's reproducible benchmark environment that runs on a live Android emulator and dynamically randomizes task parameters, making it a common yardstick for phone-control agents. Qwen 3.5 is Alibaba Cloud's open-weight model family, which adds native multimodal capabilities that are useful for interpreting screenshots.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-research/android_world">GitHub - google-research/android_world: AndroidWorld is an ...</a></li>
<li><a href="https://docs.vultr.com/models/alibaba-qwen-35">Alibaba Qwen 3 . 5 Models | Vultr Docs</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Android automation`, `#Qwen`, `#open-source models`, `#GUI agents`

---