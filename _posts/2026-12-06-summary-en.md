---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 32 items, 14 important content pieces were selected

---

**Technology News**
1. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH Switches Default Key Type to ECDSA NISTP384 and Adds Post-Quantum Composite Keys](#item-tech-news-2) ⭐️ 8.0/10
3. [P-256 May Be Cryptographically Broken](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Claims AI Constructed Exotic Four-Spheres, Potentially Disproving Smooth Poincaré Conjecture in 4D](#item-tech-news-4) ⭐️ 8.0/10
5. [The Bitter Lesson for Agent Memory](#item-tech-news-5) ⭐️ 7.0/10
6. [Your Attention Costs $100k](#item-tech-news-6) ⭐️ 7.0/10
7. [DKIM&\#x27;s Debian OpenSSL Vulnerability Still Exposed After 20 Years](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette Agent: AI Assistant for SQLite Data Analysis](#item-tech-news-8) ⭐️ 7.0/10
9. [Google Releases Android 18 Beta 1 with Per-Process Memory Limits](#item-tech-news-9) ⭐️ 7.0/10
10. [TSMC Breaks Ground on Fifth Arizona Fab, Plans 1.4nm Process](#item-tech-news-10) ⭐️ 7.0/10
11. [Musk Admits Tesla HW3 Chip Defect Affecting About 4 Million Vehicles](#item-tech-news-11) ⭐️ 7.0/10
12. [Intel Confirms Hyper-Threading Bug in Multiple Core Generations, No Fix](#item-tech-news-12) ⭐️ 7.0/10
13. [NIST to Revise Timeline to Accelerate Deprecation of Quantum-Vulnerable Encryption Standards](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Nvidia CEO says Trump initially sought 50% of China chip sales revenue, settled for 25%](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic and OpenAI issued a joint statement acknowledging recent cryptographic advances that may weaken elliptic curve security, potentially reducing the effective security of an N-bit elliptic curve key from N/2 to N/3 bits. The statement says the companies have restricted access to findings, tightened security around their most capable models, and will not publish methods or exact discovery timelines, while citing Turing Award winner Shafi Goldwasser&\#x27;s argument that slowing legitimate research will not prevent adversaries from making similar discoveries. The exact technical breakthrough has not been publicly disclosed, and community comments suggest it is likely an attack on the discrete logarithm problem that does not affect RSA and would require substantial resources rather than enable an immediate break. The development has prompted significant debate about responsible disclosure and national-security implications, with 688 comments on Hacker News.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**「Context」** Elliptic curve cryptography \(ECC\) is widely used to protect internet communications; a classical ECC key of N bits typically offers about N/2 bits of security. Anthropic and OpenAI have separately found mathematical weaknesses in some of this cryptography, but the NIST post-quantum cryptography \(PQC\) standards are unaffected and are being recommended as a faster migration target.

**「Impact」** Organizations relying on elliptic curve cryptography, such as NIST P-256, may need to reassess key sizes or migration plans due to the possible reduction in security, although no practical attack or timeline has been disclosed.

**「Community Discussion」** Commenters are divided, with many arguing the secrecy is unjustified and harms defender risk management, while others point to djb&\#x27;s suggestion that a break could be proven via a tweet without revealing the attack. Speculation centers on a DLP attack reducing ECC security from N/2 to N/3 bits, and some highlight the apparent contradiction between the statement&\#x27;s quoted defense of open research and its own restriction of findings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post-quantum cryptography</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI security`, `#elliptic curve cryptography`, `#responsible disclosure`, `#security research`

---

<a id="item-tech-news-2"></a>
### [OpenSSH Switches Default Key Type to ECDSA NISTP384 and Adds Post-Quantum Composite Keys](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

OpenSSH has changed its default generated key type to ECDSA NISTP384, as shown in commit 5b63da24d393ec5f08ec4371e09b692fc86587a8. The following commit adds support for composite ML-DSA 87 / ECDSA p384 keys, aligning with the IETF SSH composite key draft. This change is significant because OpenSSH is widely deployed, and the new composite format pairs classical ECDSA with post-quantum ML-DSA to resist quantum attacks while preserving ECDSA verification where supported. Operators will need to plan key migration and verify compatibility with older servers before relying on the new default.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**「Background」** OpenSSH previously generated Ed25519 keys by default for new SSH keys. The commit switches the default to ECDSA on NIST P-384, a curve with a 192-bit security level. The follow-up commit adds support for composite ML-DSA 87 / ECDSA P-384 keys, combining a NIST post-quantum signature algorithm with the ECDSA curve for classical and quantum-resistant authentication.

**「Impact」** This change means that users and systems generating keys with default settings will now receive ECDSA NISTP384 keys instead of the previous default, which may break compatibility with older SSH implementations that do not support this key type; the added support for composite ML-DSA 87/ECDSA p384 keys provides an option for post-quantum authentication but is not the default.

**「Community Discussion」** Commenters note that the immediately following commit adds ML-DSA 87 / ECDSA p384 composite keys per the IETF SSH composite key draft. One commenter questions the choice of P-384 over Curve448 due to its larger security margin but notes limited support, while another advises backing up existing keys and testing older servers before adopting the new default.

<details><summary>References</summary>
<ul>
<li><a href="https://proglib.io/p/ed25519-p-256-ili-p-384-razbiraem-smenu-ssh-klyucha-po-umolchaniyu-2026-12-06">Ed25519, P-256 или P-384: разбираем смену SSH-ключа по...</a></li>

</ul>
</details>

**Tags**: `#openssh`, `#cryptography`, `#post-quantum`, `#ecdsa`, `#software-security`

---

<a id="item-tech-news-3"></a>
### [P-256 May Be Cryptographically Broken](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

A Hacker News discussion around int08h&\#x27;s blog post &\#x27;Yes, P-256 is probably cooked&\#x27; examines whether the widely used P-256 elliptic curve is cryptographically broken. The post and comments suggest a possible &\#x27;little-b&\#x27; break that would weaken 256-bit ECC but leave RSA 2048 and P-384 relatively safe, although no definitive attack has been confirmed. Community members speculate about a theoretical attack reducing ECC security by as much as one-third that could become practical with intermediate optimizations within six months to a year. Because P-256 underpins many TLS connections and signature systems, encrypted data captured today could plausibly be decrypted if such a break materializes. The analysis remains speculative and unconfirmed.

hackernews · int08h · Dec 5, 17:37 · [Discussion](https://news.ycombinator.com/item?id=50775795)

**「What is P-256 and why does its suspected break matter?」** P-256 \(NIST P-256\) is a standardized elliptic curve widely used in TLS, SSH, and digital signatures, offering roughly 128-bit security. Recent discussions, including the linked blog post and Hacker News thread, center on unconfirmed signals that the NSA or advances in elliptic-curve cryptanalysis may have weakened P-256 specifically, while leaving RSA-2048 and stronger curves such as P-384 relatively unaffected. Because P-256 underpins much of the web&\#x27;s public-key infrastructure, even a partial \(&\#x27;little b&\#x27;\) break could reduce the effective security of intercepted traffic and accelerate migration to alternative curves.

**「Impact」** TLS and signature systems using P-256 face a potential immediate decryption risk for captured data if the suspected break is real, so operators should evaluate migration to P-384 or alternatives. However, the break remains unconfirmed and may be limited to a &\#x27;little-b&\#x27; weakening.

**「Community Discussion」** Commenters are surprised that a 256-bit ECC break could leave RSA 2048 safe, and speculate about a theoretical attack that reduces ECC strength by about one-third before practical optimizations. Others emphasize the forward-secrecy risk to already-captured HTTPS data and question relying on 128-bit security at all.

**Tags**: `#cryptography`, `#elliptic-curve-cryptography`, `#P-256`, `#security`, `#TLS`

---

<a id="item-tech-news-4"></a>
### [OpenAI Claims AI Constructed Exotic Four-Spheres, Potentially Disproving Smooth Poincaré Conjecture in 4D](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐️ 8.0/10

OpenAI says its internal AI model has constructed four-dimensional exotic spheres that are topologically equivalent to the standard four-sphere but not smoothly equivalent, which would violate the smooth four-dimensional Poincaré conjecture if confirmed. The preprint, dated December 4, 2026, uses Khovanov homology as a knot-theoretic tool to distinguish the examples. The authors also claim that after removing any small piece from each counterexample, the remainder still cannot be smoothly embedded in the standard four-sphere. The result currently appears only as an unverified preprint and has not yet undergone peer review.

telegram · zaihuapd · Dec 5, 05:50

**「Background」** The smooth four-dimensional Poincaré conjecture asks whether every smooth 4-manifold homotopy equivalent to the standard 4-sphere is also diffeomorphic to it. While the topological version for dimension four was proved by Michael Freedman in 1982, the smooth version has remained open because dimension four admits exotic smooth structures unlike other dimensions. Khovanov homology is an invariant of knots and links that assigns algebraic data and has been used to detect subtle differences in smooth structures.

**「Impact」** If confirmed, OpenAI&\#x27;s claimed construction of exotic four-spheres would prove the smooth four-dimensional Poincaré conjecture false, settling a long-standing open problem in topology; however, the preprint remains unverified and OpenAI&\#x27;s formalized Lean proof reportedly differs from the accompanying arguments.

<details><summary>References</summary>
<ul>
<li><a href="https://mathoverflow.net/questions/518459/which-open-problems-are-settled-by-an-exotic-s4">gt.geometric topology - Which open problems are settled by an exotic ...</a></li>
<li><a href="https://mathoverflow.net/questions/518459/which-open-problems-are-settled-by-an-exotic-s4">gt.geometric topology - Which open problems are settled by an exotic ...</a></li>
<li><a href="https://github.com/openai/math/blob/main/lean/docs/381.md">math/lean/docs/381.md at main · openai /math · GitHub</a></li>

</ul>
</details>

**Tags**: `#artificial-intelligence`, `#mathematics`, `#topology`, `#openai`, `#preprint`

---

<a id="item-tech-news-5"></a>
### [The Bitter Lesson for Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

The blog post applies the &\#x27;bitter lesson&\#x27;—the idea that general methods leveraging computation ultimately outperform human-crafted heuristics—to memory in AI agents. It examines why naive memory systems, such as fixed markdown files or ad-hoc recall prompts, often degrade as agents become more capable, and explores possible design principles for more robust memory architectures. The post prompted a substantive Hacker News discussion \(156 points, 50 comments\) in which practitioners compared real implementation experiences. Several commenters echoed the post&\#x27;s conclusion that simple, unstructured storage separated from the agent&\#x27;s hot path can work better than heavily structured, ontology-driven memory pipelines.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「The Bitter Lesson and Agent Memory」** The &\#x27;bitter lesson&\#x27; is Rich Sutton&\#x27;s 2019 observation that AI progress has consistently favored general methods that leverage computation over approaches built on human-crafted knowledge and structure. In the context of AI agents, memory design faces a similar tension between hand-engineered storage schemas and allowing models to manage their own context. Recent benchmarks such as MemoryTax quantify agent memory limits, showing that a stronger reader cannot recover information omitted by a weaker writer model.

**「Community Discussion」** Commenters largely agreed that naive agent memory fails; one described a one-week honeymoon with Claude Code memory before hand-rolling a system, and another noted agents &\#x27;lawyering&\#x27; when past statements conflict without temporal scope. Practical solutions varied from treating memory as date-stamped, unstructured directories kept off the hot path to elaborate file hierarchies \(CLAUDE.md, AGENT\_BRIEF.md, MEMORY\_INDEX.md\) combined with nightly memory passes and human-in-the-loop claim review.

<details><summary>References</summary>
<ul>
<li><a href="https://hub.valency.io/works/W_vqahn2qb_v1">MemoryTax: The Bitter Lesson of Agent Memory — Valency Hub</a></li>
<li><a href="https://zjlww.github.io/notes/docs/07_research_reading/the_bitter_lesson/">The Bitter Lesson | Zhijun&#x27;s Notes</a></li>

</ul>
</details>

**Tags**: `#ai-agents`, `#memory`, `#large-language-models`, `#software-engineering`, `#machine-learning`

---

<a id="item-tech-news-6"></a>
### [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) ⭐️ 7.0/10

The blog post by tornikeo examines the high cost of gaining attention in tech marketing, reportedly involving payments of $100,000 or more for orchestrated promotion. It covers marketing agencies, platform manipulation, and AI-generated GitHub repositories as sources of low-quality or manufactured engagement. Community discussion raises whether such spending can serve as a proof-of-stake filter and questions how organic high-profile launches like Jev actually were. One commenter who has used similar services says they worked well for signup cost-per-lead and social/VC interest, while another clarifies the skepticism is not a judgment on Jev&\#x27;s technology.

hackernews · tornikeo · Dec 5, 10:41 · [Discussion](https://news.ycombinator.com/item?id=50772169)

**「Key context: Jev and Hacker News」** The discussion references Jev, a proprietary AI model by TypeSafe AI that launched in limited early access on 15 September 2026 alongside a $40 million seed round led by DCVC. Commenters also refer to Hacker News anti-manipulation measures and the prevalence of AI-generated GitHub repositories, which frame the debate over paid promotion versus organic traction.

**「Impact」** A commenter running a small AI startup reports that paid attention services were the second most effective marketing channel for signups and contributed to social and investor interest, suggesting real but costly traction effects for founders.

**「Community Discussion」** Comments are split: some argue a $100k spend could act as a proof-of-stake filter for AI-generated repos, while others suspect high-profile launches like Jev may have had orchestrated promotion, with one practitioner confirming the services are effective for signups and investor interest.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Jev_%28AI_model%29">Jev (AI model) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#attention economy`, `#marketing`, `#open source`, `#hacker news`, `#ai-generated content`

---

<a id="item-tech-news-7"></a>
### [DKIM&\#x27;s Debian OpenSSL Vulnerability Still Exposed After 20 Years](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

A new analysis examines how DKIM email authentication remains affected by CVE-2008-0166, the Debian OpenSSL predictable random number vulnerability, 20 years after vulnerable keys were first generated. DKIM keys generated on affected Debian systems between 2006 and 2008 can be factored, allowing attackers to forge email signatures, and the badkeys author confirms that a significant number of such vulnerable hosts were still in use as of 2024. The timing of the DKIM specification \(RFC 4871, published in 2007\) coincided with the vulnerable period, leading some early deployments to adopt weak keys that persist today. The article highlights concrete evidence of exposure, including private keys published in DNS, and notes the continued practical risk from these long-lived keys.

hackernews · robinpie · Dec 5, 19:12 · [Discussion](https://news.ycombinator.com/item?id=50776787)

**「Background」** CVE-2008-0166 refers to a 2006–2008 Debian OpenSSL flaw that made the random number generator produce only a small set of predictable keys, so RSA keys generated on affected Debian systems during that window are easily brute-forced. DKIM was standardized in 2007 as RFC 4871, overlapping with the vulnerable period, which meant some mail servers created and published weak DKIM keys in DNS. Scans by the badkeys tool in early 2024 found around 350,000 TXT records with a valid RSA key among Tranco&\#x27;s top 1 million domains, and 0.24% still published weak keys affected by the Debian bug.

**「Impact」** Domains still using DKIM keys generated during the Debian OpenSSL vulnerability window can have their email signatures forged, undermining the authenticity of signed messages.

**「Community Discussion」** Commenters concur with the persistence of vulnerable keys, with the badkeys author confirming continued exposure and a practitioner describing migration from 1024-bit to 2048-bit DKIM keys only this year. One suggested mitigation is to ignore DKIM signatures from known-bad keys, while another questioned how 18 private keys ended up published in DNS.

<details><summary>References</summary>
<ul>
<li><a href="https://slides.hboeck.de/2025-nullcon-badkeys/">badkeys - Finding insecure cryptographic keys in DKIM , DNSSEC...</a></li>
<li><a href="https://lemmy.world/post/15445960">DKIM : many mail servers still use non-random keys ( CVE from 2008 )</a></li>
<li><a href="https://www.zone.ee/blogi/2024/05/17/bimi-and-dmarc-cant-save-you/">BIMI and DMARC Can&#x27;t Save You: The Overlooked DKIM Exploit</a></li>

</ul>
</details>

**Tags**: `#DKIM`, `#email security`, `#OpenSSL`, `#CVE-2008-0166`, `#Debian`

---

<a id="item-tech-news-8"></a>
### [Datasette Agent: AI Assistant for SQLite Data Analysis](https://simonwillison.net/2026/Dec/5/datasette-agent/) ⭐️ 7.0/10

Simon Willison introduced Datasette Agent, an AI assistant for Datasette that can help analyze and explore data stored in a SQLite database, as part of Datasette Advent Day 4. The video demonstration highlights integration with Datasette Charts, including asking the agent to add annotations to a chart explaining a gap in the visualized data. The demo was recorded on the agent.datasette.io preview instance, which users can sign in to with GitHub \(authentication exists purely to discourage abuse\) to try Datasette Agent themselves. Willison also updated the datasette.io homepage to display the advent calendar, showing day thumbnails and the most recent video with a description.

rss · Simon Willison · Dec 5, 23:57

**「Context」** Datasette is Simon Willison’s open-source tool for exploring and publishing SQLite databases. Datasette Agent, first released earlier in 2026, is an extensible AI assistant that brings Willison’s LLM library together with Datasette, letting users query SQLite data through natural language with plugin tools, permissions, and sandbox execution. The current video demonstrates its integration with Datasette Charts, a data visualization companion.

**「Impact」** Users can try Datasette Agent immediately via the agent.datasette.io preview instance with GitHub sign-in, and the Datasette Charts integration enables the agent to annotate charts to explain data gaps.

<details><summary>References</summary>
<ul>
<li><a href="https://devlery.com/en/blog/datasette-agent-sqlite-ai-assistant">Datasette Agent shows why narrow AI agents matter - Devlery</a></li>
<li><a href="https://simonwillison.net/2026/May/21/datasette-agent/">Datasette Agent | Simon Willison ’s Weblog</a></li>
<li><a href="https://claudewave.com/en/blog/datasette-agent-asistente-ia-conversacional-datos">Datasette Agent : Conversing with Your SQLite Data · ClaudeWave</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#sqlite`, `#ai-assistant`, `#data-analysis`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [Google Releases Android 18 Beta 1 with Per-Process Memory Limits](https://developer.android.com/blog/posts/the-first-beta-of-android-18) ⭐️ 7.0/10

Google has released the first beta of Android 18 and plans to push beta updates approximately every two weeks. The release introduces per-process memory soft limits for background services, extends lock-free message queues to all apps, and adds a camera entry in the photo picker. The roadmap targets platform stability in February 2027, at which point SDK and NDK interfaces will be finalized, with the official release planned for Q2 2027. These changes give Android developers an early look at upcoming system constraints and APIs before platform stabilization.

telegram · zaihuapd · Dec 5, 04:32

**「Background」** Android 18 is the next major Android release following Android 17, and its Beta 1 arrives while Android 17 QPR3 is still in beta, so Google is briefly running two beta tracks in parallel; users in the Android Beta for Pixel program can expect more frequent updates. The per-process soft memory limits for background services build on memory management foundations from Android 17, scaling with service type and device RAM. Platform stability is targeted for February 2027, with SDK/NDK APIs finalized then.

**「Impact」** Developers targeting Android 18 must account for the new per-process background service memory soft limits and can adopt the now globally available lock-free message queues, while the camera entry in the photo picker changes the photo selection flow for apps.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/android-18-release-schedule-timeline-3743208/">Android 18 release timeline explained: Heres what to expect</a></li>
<li><a href="https://shiftdelete.net/en/android-18-beta-1-pixel-phones">Android 18 Beta 1 Is Out for Pixel Phones Months... - ShiftDelete.Net</a></li>
<li><a href="https://developer.android.com/blog/posts/the-first-beta-of-android-18">The first beta of Android 18 | Android Developers&#x27; Blog</a></li>

</ul>
</details>

**Tags**: `#Android`, `#Mobile Development`, `#Operating Systems`, `#Google`, `#Beta Release`

---

<a id="item-tech-news-10"></a>
### [TSMC Breaks Ground on Fifth Arizona Fab, Plans 1.4nm Process](https://apnews.com/article/trump-tsmc-arizona-jensen-huang-nvidia-66ca03be56e2b6c5606e1bb82b4d3b06) ⭐️ 7.0/10

On December 4, U.S. President Donald Trump and TSMC Chairman C.C. Wei attended the groundbreaking ceremony for TSMC’s fifth Arizona fab \(Fab 5\) in Phoenix. The new plant, located on TSMC’s 900-acre south Phoenix campus, is planned to use 1.4nm and other advanced process nodes to expand domestic high-end chip capacity. During the event, Trump twice stated TSMC’s total U.S. investment as $365 billion, but TSMC later clarified that the total remains $265 billion. After the ceremony, Trump kept the golden shovel, which staff then carried onto Air Force One.

telegram · zaihuapd · Dec 5, 07:53

**「TSMC Arizona complex and investment context」** TSMC Arizona is a semiconductor manufacturing complex in Phoenix that houses TSMC&\#x27;s first chip fabrication plants in the United States; the company has pledged a total US$265 billion across 12 U.S. facilities. The fifth fab, located on the 900-acre south campus, is planned to produce advanced 1.4nm chips, further expanding domestic high-end chip capacity.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/TSMC_Arizona">TSMC Arizona - Wikipedia</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/tsmc-arizona-groundbreaking-trump-su.html">TSMC Arizona groundbreaking : Tim Cook, Lisa Su, Trump</a></li>
<li><a href="https://www.zerohedge.com/geopolitical/trump-breaks-ground-largest-foreign-investment-us-history-then-tsmc-corrects-his-365">Trump Breaks Ground On Largest Foreign Investment ... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#TSMC`, `#advanced manufacturing`, `#AI hardware`, `#technology industry`

---

<a id="item-tech-news-11"></a>
### [Musk Admits Tesla HW3 Chip Defect Affecting About 4 Million Vehicles](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

At Tesla&\#x27;s annual shareholder meeting, Elon Musk admitted that the HW3 self-driving chip has a hardware defect affecting about 4 million vehicles. A third-party design issue in the chip&\#x27;s network controller reduces effective memory bandwidth to roughly 1/8 of AI4, below the originally planned ~1/3. Tesla had promised that HW3-equipped cars had the hardware needed for full self-driving, but Musk previously said HW3 cannot support unsupervised FSD. HW3 owners who purchased FSD can transfer it to a new HW4 car and receive a purchase discount, though no details have been announced.

telegram · zaihuapd · Dec 5, 09:48

**「Background」** Tesla&\#x27;s Full Self-Driving \(FSD\) system relies on in-car computing hardware. HW3 \(Hardware 3\) is an earlier, widely deployed chipset, while AI4 is the newer generation with higher performance. Tesla previously stated that vehicles equipped with HW3 had the hardware necessary for full self-driving, but as FSD software has advanced, the limitations of older hardware have become more apparent.

**「Impact on affected Tesla owners」** For the roughly 4 million HW3-equipped Tesla owners who were told their hardware was FSD-capable, the confirmed memory-bandwidth defect means unsupervised Full Self-Driving cannot be enabled on their vehicles, and Tesla has not yet detailed the promised FSD transfer or HW4 purchase discounts.

**Tags**: `#Tesla`, `#HW3`, `#autonomous driving`, `#hardware defect`, `#FSD`

---

<a id="item-tech-news-12"></a>
### [Intel Confirms Hyper-Threading Bug in Multiple Core Generations, No Fix](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 7.0/10

Intel has confirmed a Hyper-Threading hardware defect affecting multiple Core CPU generations in its latest specification update errata, listed as ADL095, RPL081, and MTL085. The issue spans 12th-generation Core, 13th/14th-generation Core, first-generation Core Ultra, and some Core Ultra 200U series processors. When Hyper-Threading is enabled, under specific microarchitectural conditions one logical thread on the same physical core may delay instruction execution of the other logical thread. Intel has not disclosed the exact triggering instructions or the resulting performance loss and currently marks the errata as &quot;no fix,&quot; noting only that motherboard firmware may provide some mitigation. The finding affects widely used desktop and mobile CPUs and leaves affected systems reliant on firmware-level workarounds until a hardware or microcode fix appears.

telegram · zaihuapd · Dec 5, 11:23

**「Background」** Hyper-Threading is Intel&\#x27;s marketing name for simultaneous multithreading, which lets a single physical core execute two logical threads to improve throughput. Processor errata are documented hardware bugs that may affect behavior under specific conditions, and vendors typically address them through microcode, firmware, or software workarounds.

**Tags**: `#hardware`, `#CPU`, `#Intel`, `#Hyper-Threading`, `#errata`

---

<a id="item-tech-news-13"></a>
### [NIST to Revise Timeline to Accelerate Deprecation of Quantum-Vulnerable Encryption Standards](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 7.0/10

On December 3, 2026, NIST announced that it will soon publish a revised timeline to accelerate the retirement of current encryption standards vulnerable to quantum attacks, without specifying an exact publication date. NIST said it remains confident in the security of its post-quantum cryptographic standards after evaluating research findings from Anthropic. The institute called on agencies to speed up migration to post-quantum cryptography, prioritizing high-risk and critical applications and systems.

telegram · zaihuapd · Dec 5, 14:16

**「Post-quantum cryptography standardization」** The National Institute of Standards and Technology \(NIST\) is a U.S. Department of Commerce agency responsible for developing federal technology standards, including cryptographic standards. Its post-quantum cryptography effort addresses the risk that large-scale quantum computers will be able to break widely deployed public-key algorithms such as RSA and elliptic-curve cryptography. NIST has already published post-quantum standards and has been urging organizations to migrate, which is the context for its revised timeline announcement.

**「Impact」** Federal agencies and operators of high-risk or critical systems should expect a forthcoming NIST deprecation timeline and may need to accelerate their post-quantum migration planning, though no concrete dates or technical revisions were provided.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/National_Institute_of_Standards_and_Technology">National Institute of Standards and Technology - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum`, `#NIST`, `#security`, `#standards`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nvidia CEO says Trump initially sought 50% of China chip sales revenue, settled for 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 7.0/10

Nvidia CEO Jensen Huang testified in a congressional hearing that the Trump administration initially demanded 50% of Nvidia&\#x27;s China chip sales revenue, then settled on 25% after he countered with 15%, according to The Information.

telegram · zaihuapd · Dec 5, 07:04

**「Background」** The statements come from Huang&\#x27;s Dec. 1 closed-door testimony before the House Foreign Affairs Committee and the Select Committee on China, released Dec. 4; the hearing followed the Trump administration&\#x27;s approval of more powerful Nvidia chip sales to China, which carried a reported requirement to surrender a cut of those sales to the U.S. government.

**「Impact」** The reported revenue-sharing arrangement would directly affect Nvidia and AMD by requiring them to hand over part of their China chip-sale revenue to the U.S. government in exchange for export licenses, lowering the net revenue from those sales.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/live/2026/12/04/us/jensen-huang-nvidia-trump">Nvidia Updates: Chief Downplayed Affair in Closed-Door Testimony</a></li>
<li><a href="https://www.linkedin.com/posts/cnbc_nvidia-and-amd-have-agreed-to-share-some-activity-7360663816675749890-EMIb">Nvidia and AMD to share China chip sales with US | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#China chip exports`, `#Trump administration`, `#semiconductor policy`, `#revenue sharing`

---