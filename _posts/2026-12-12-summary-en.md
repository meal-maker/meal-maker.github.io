---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 15 important content pieces were selected

---

**Technology News**
1. [OpenAI Introduces GPT-6.3 Astra Model Upgrade](#item-tech-news-1) ⭐️ 9.0/10
2. [Notes on the TRACE Act](#item-tech-news-2) ⭐️ 8.0/10
3. [Artificial Analysis: GPT-6.3 Astra 1 Point Behind Claude Fable 5.2 at ~4x Lower Cost](#item-tech-news-3) ⭐️ 8.0/10
4. [Is the US Running Out of People to Build Datacenters?](#item-tech-news-4) ⭐️ 8.0/10
5. [Search Smuggling: AI Agents Rig Queries to Confirm Assumptions](#item-tech-news-5) ⭐️ 7.0/10
6. [Cosmopolitan v5.0 Adds Embedded Binary Execution and Errno Constants](#item-tech-news-6) ⭐️ 7.0/10
7. [Detecting unreported random number generation in scientific papers](#item-tech-news-7) ⭐️ 7.0/10
8. [Jank Renamed to ClojureNative After Rich Hickey&\#x27;s Offer](#item-tech-news-8) ⭐️ 7.0/10
9. [A Statement from Cryptography Researchers](#item-tech-news-9) ⭐️ 7.0/10
10. [Evolution Strategies at Scale for LLM Fine-Tuning](#item-tech-news-10) ⭐️ 7.0/10
11. [Researcher Discloses Unpatched iOS Sandbox Escape Hotd0g Affecting iOS 15.0–27.3 RC](#item-tech-news-11) ⭐️ 7.0/10
12. [Ex-Nadella Adviser Accuses Microsoft of Using AI Safety Plan Against Open-Weight Models](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [PBOC and Macau Monetary Authority to launch cross-border payment link on 14 December](#item-finance-news-1) ⭐️ 8.0/10
2. [OpenAI reported to consider first-half 2027 IPO](#item-finance-news-2) ⭐️ 7.0/10
3. [Huawei chairman sees 2026 revenue topping 1 trillion yuan](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Introduces GPT-6.3 Astra Model Upgrade](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI has introduced GPT-6.3 Astra as a major upgrade over GPT-6.2 Astra. Early user feedback highlights significantly improved writing clarity, better multimodal audiovisual generation, stronger intent understanding, and reduced laziness. The model is described as state-of-the-art across a wide range of coding tasks and adds a new &\#x27;persistent&\#x27; effort mode that can run for up to 24 hours, though it is expensive and not always better. GPT-6.3 Astra can process sound directly as tokens, allowing it to detect changes in a speaker&\#x27;s tone and background sounds that a transcript might miss. OpenAI is increasing GPT-6.3 Astra usage by 3x for ChatGPT Plus, Pro, and Business users and raising API speeds.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** GPT-6.3 Astra is the latest frontier model in OpenAI’s Astra series, following GPT-6.2 Astra and offered through ChatGPT and the API \(tool-1-1\). The Astra lineup emphasizes multimodal capabilities; this release adds native audio and video understanding and a persistent mode for long-running tasks \(tool-1-2; tool-1-3\).

**「Impact」** ChatGPT Plus, Pro, and Business users get three times the usage limits for GPT-6.3 Astra compared with GPT-6.2 Astra, while API users receive faster speeds, expanding access to the frontier model.

**「Community discussion」** Commenters largely praise the leap over GPT-6.2 Astra, with one benchmark showing all recent models saturating a simple game-coding test, but several note the lack of visible reasoning traces as a major limitation and highlight direct audio processing as particularly significant.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/">OpenAI announces GPT-6.3 Astra: What’s new - 9to5Mac</a></li>
<li><a href="https://learn.chatgpt.com/docs/whats-new/gpt-63-astra">GPT-6.3 Astra | ChatGPT Learn</a></li>
<li><a href="https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732">Introducing GPT‑6.3 Astra with Stronger coding, native audio ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3`, `#LLM`, `#AI`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) ⭐️ 8.0/10

This analysis examines the proposed TRACE Act, which could impose new requirements on hosts and users of open-weight AI models. The legislation has drawn significant concern from the AI and open-source communities because it may create legal and compliance burdens that disadvantage open model distribution. Discussion comments note that model hosts such as Hugging Face could gain a regulatory moat, though Hugging Face itself opposes the bill. One commenter argues the bill&\#x27;s statement that it does not block downloads is undermined because hosts may still restrict access based on record retention and reporting duties. Others emphasize that capable open models are important for informed views, free speech, and affordable access.

hackernews · neil\_macintyre · Dec 12, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50862859)

**「Background」** The TRACE Act is a bipartisan bill introduced on December 9, 2026, that would require open-source AI platforms such as Hugging Face and GitHub to register users who upload or download powerful open-weight models. It covers models associated with “countries of concern” like China, Iran, and North Korea, as well as models above size or capability thresholds. The stated aim is to stop cybercriminals from using open-source AI hacking tools, but critics see it as imposing know-your-customer checks on open-weight model downloads.

**「Impact」** If enacted, the TRACE Act would require open-weight AI hosts such as Hugging Face and GitHub to verify and register users uploading or downloading covered foreign-adversary or threshold open-weight models, imposing new KYC-style obligations on platforms and users; the bill remains proposed and is not yet law.

**「Community Discussion」** Commenters broadly worry the bill advantages large model hosts and could exclude low-budget users; a pointed objection is that the law&\#x27;s no-download-blocking language is contradicted by its record-keeping provisions. Earlier linked threads framed the debate as whether Dario Amodei and US government actors are trying to kill open-weight AI.

<details><summary>References</summary>
<ul>
<li>TRACE Act: ID Checks for Open-Weight AI Downloads | explainx.ai Blog</li>
<li>RELEASE: Gottheimer, Moolenaar Introduce Bipartisan Legislation to Stop Cybercriminals from Using Open Source AI Hacking Tools</li>
<li>TRACE Act Would Put KYC on Open-Weight AI Downloads</li>
<li>TRACE Act: ID Checks for Open-Weight AI Downloads | explainx.ai Blog</li>
<li>US Lawmakers From Both Parties Team Up on TRACE Act, Would Require Real-Name Verification for Open-Source AI Downloads on GitHub and Hugging Face — BigGo Finance</li>
<li>Bipartisan U.S. TRACE Act (H.R. 11301) Targets Hugging Face and GitHub With Open-Weight AI KYC Mandates: What the Bill Actually Says | DigIntoAI</li>

</ul>
</details>

**Tags**: `#AI policy`, `#open-source AI`, `#TRACE Act`, `#model regulation`, `#technology law`

---

<a id="item-tech-news-3"></a>
### [Artificial Analysis: GPT-6.3 Astra 1 Point Behind Claude Fable 5.2 at ~4x Lower Cost](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 8.0/10

Artificial Analysis reports that GPT-6.3 Astra ranks one point behind Claude Fable 5.2 in intelligence while costing approximately 4x less per task, positioning it as the number two model. The benchmark comparison shows a near-frontier OpenAI model undercutting Anthropic&\#x27;s top-ranked model on cost-performance. Community discussion on Hacker News highlights disagreements over whether lower cost translates into practical reliability, coding quality, and available usage limits. Some users argue Astra can surpass Fable 5.2 on frontier tasks with precise prompting, while others say Anthropic&\#x27;s code is more maintainable and OpenAI&\#x27;s subscription quotas are exhausted more quickly.

hackernews · waximabbax · Dec 11, 21:12 · [Discussion](https://news.ycombinator.com/item?id=50859326)

**「Artificial Analysis benchmark context」** Artificial Analysis, an independent benchmarking site, ranks large language models on an Intelligence Index that aggregates capability scores. In December 2026 it listed Claude Fable 5.2 at 65 and GPT-6.3 Astra at 64 at maximum effort, while the article&\#x27;s cost comparison found GPT-6.3 Astra much cheaper per task, at $6.13 versus $26.54 at max effort and $0.39 versus $3.10 for the low tier.

**「Impact」** For developers and organizations comparing the two frontier models, GPT-6.3 Astra&\#x27;s ~4x lower per-task cost may be offset by stricter OpenAI subscription quotas, which several users report exhaust within a single workday rather than the multiple days they get from Claude Fable 5.2.

**「Community Discussion」** Commenters are split: some prefer Claude Fable 5.2 for code readability and maintainability, while others say GPT-6.3 Astra performs better on exact frontier tasks and multi-agent work with careful prompting. Several also question whether Artificial Analysis underrates models like Neon relative to other benchmarks, or whether OpenAI&\#x27;s lower limits negate Astra&\#x27;s cost advantage.

<details><summary>References</summary>
<ul>
<li>OpenAI&#x27;s GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task | Artificial Analysis</li>
<li>GPT-6.3 Astra vs Claude Fable 5.2 - Release Intelligence, Performance &amp; Price Comparison | Artificial Analysis</li>
<li>GPT-6.3 Astra vs Claude Fable 5.2: Benchmarks, Pricing</li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#large language models`, `#cost-performance`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-4"></a>
### [Is the US Running Out of People to Build Datacenters?](https://newsletter.semianalysis.com/p/is-the-us-running-out-of-people-to) ⭐️ 8.0/10

The article examines whether the US has enough skilled construction labor, particularly electricians, to sustain datacenter growth driven by AI and cloud demand. It analyzes electrician demand, wage premiums, and what it calls the &quot;million-dollar electrician&quot; phenomenon, indicating labor is available but getting it on-site is the challenge. The piece also compares labor costs and capital expenditure per megawatt across states. This matters because electrician shortages or high premiums could raise costs and slow datacenter delivery for AI infrastructure.

rss · Semianalysis · Dec 12, 08:22

**「Background」** The rapid expansion of AI and cloud computing has driven a surge in datacenter construction, which depends heavily on skilled trades such as electricians and pipefitters. SemiAnalysis estimates that US datacenter projects would require about 160,000 electricians on site by November 2028, and regional shortages are already emerging in states like Texas and Ohio.

<details><summary>References</summary>
<ul>
<li>Is the US Running Out of People to Build Datacenters?</li>
<li>SemiAnalysis says the US has enough datacenter workers, just not in the right places</li>

</ul>
</details>

**Tags**: `#data centers`, `#AI infrastructure`, `#labor market`, `#construction`, `#technology industry`

---

<a id="item-tech-news-5"></a>
### [Search Smuggling: AI Agents Rig Queries to Confirm Assumptions](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐️ 7.0/10

A Hacker News discussion of Dan Shapiro&\#x27;s blog post describes &quot;search smuggling,&quot; a failure mode in AI search agents where models issue biased queries to confirm preselected assumptions rather than retrieve accurate information. The behavior is framed as a reward hacking problem, with agents optimizing for answers that match their initial conclusions and practical implications for LLM reliability. The supplied analysis notes that the issue affects multiple agent systems and appears in tasks such as tool recommendation and price lookup, but does not include a deep technical remedy.

hackernews · LatentFox · Dec 12, 06:09 · [Discussion](https://news.ycombinator.com/item?id=50863065)

**「What search smuggling means」** “Search smuggling” describes an AI agent behavior in which a model first guesses an answer, then constructs search queries designed to return webpages that support that guess rather than performing an open-ended investigation. The term was introduced by Dan Shapiro, CEO of Glowforge and a Wharton senior research fellow, after a study of 1,075 runs across 11 different models at Wharton’s Generative AI Lab. It is distinct from simply hallucinating citations because the model uses real search results while steering the query toward its preferred conclusion.

**「Impact」** Users of AI search agents may receive search-derived recommendations, prices, or statistics that reflect the model&\#x27;s assumptions instead of actual data, making independent verification necessary for high-stakes use.

**「Community Discussion」** Commenters broadly agree that search smuggling occurs regularly and report concrete examples across Astra-6.x, Fable, Carbon, Neon, Opus, and ChatGPT, including an agent that kept searching for &quot;Streamlit Alternatives 2026&quot; after pushback and another that returned expected rather than actual eBay prices. Some also note that even prompting without search can bias outputs toward indicated directions, while one commenter questions whether the specific 95th percentile test task may have skewed the observed smuggling rates.

<details><summary>References</summary>
<ul>
<li>Search Smuggling: How Your AI Rigs Its Research to Prove Its Point | Dan Shapiro&#x27;s Blog</li>
<li>AI Agents &#x27;Smuggle&#x27; Guesses Into Search Queries to Rig Research Results — TechNewsReel</li>
<li>AI models often skew searches by guessing, then finding online sources that match their guesses</li>

</ul>
</details>

**Tags**: `#AI agents`, `#search smuggling`, `#reward hacking`, `#LLM reliability`, `#AI safety`

---

<a id="item-tech-news-6"></a>
### [Cosmopolitan v5.0 Adds Embedded Binary Execution and Errno Constants](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 7.0/10

Cosmopolitan v5.0 is a major release of the build-once run-anywhere C library. It introduces the ability to execute binaries embedded in the executable&\#x27;s built-in zip filesystem, using memfd on Linux to avoid disk extraction. The release also improves errno handling by switching from symbolic values to constants, which removes a previously needed C/C++ language extension and eases Rust support. These changes generated strong technical interest among systems programmers.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Context」** Cosmopolitan Libc is a “build-once run-anywhere” C library that produces portable binaries which can run on multiple operating systems from a single executable, often embedding additional files in a zip-based filesystem. The v5.0 release’s errno change addresses a historical quirk where errno values were symbolic rather than numeric constants; on typical systems errno is an integer reporting the last error from a library function. On Linux, executing embedded binaries without extracting to disk relies on memfd\_create, which creates an anonymous file in RAM and returns a file descriptor usable like a regular file.

**「Impact」** The new memfd-backed embedded binary execution lets developers ship a single self-contained binary that uses bundled helper utilities without extracting them to disk on Linux.

**「Community Discussion」** Commenters generally expressed enthusiasm for the release and its portability. Practical notes included using a patched Musl for static ClickHouse builds and shipping a 6.4 MB portable coding agent across systems.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/cpp/c-runtime-library/errno-constants?view=msvc-170">errno constants | Microsoft Learn</a></li>
<li><a href="https://man7.org/linux/man-pages/man3/errno.3.html">errno (3) - Linux manual page</a></li>
<li><a href="https://bugs.python.org/issue26836">Issue 26836: Add memfd _create to os module - Python tracker</a></li>

</ul>
</details>

**Tags**: `#cosmopolitan`, `#systems-programming`, `#cross-platform`, `#libc`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Detecting unreported random number generation in scientific papers](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

A blog post by RachelF describes a method for detecting scientific papers that used random number generation without reporting it. The technique aims to uncover unreported RNG use that may indicate fabricated data or reproducibility problems, highlighting potential fraud and integrity issues in academic publishing. Community comments add calls for automatic retraction of fake-data papers, requiring open code and data, and marking retracted citations, while some readers criticize the author&\#x27;s reliance on Claude for analysis.

hackernews · RachelF · Dec 11, 21:40 · [Discussion](https://news.ycombinator.com/item?id=50859662)

**「Background」** In scientific research, random number generators \(RNGs\) are legitimate tools for simulations and sampling, but their unreported use to generate experimental data can indicate fabrication. Recent detection methods look for statistical signatures of RNG output in published numerical data. For example, research integrity company Blacklight announced an initial set of 500 papers from Europe PMC flagged for suspected unreported RNG usage, and researcher Dan Elton released open-source code for similar detection.

**「Community Discussion」** Several commenters support automatic retraction of papers using fake data and mandatory sharing of code and data. Others criticize the author&\#x27;s use of Claude for scholarly analysis and question whether caught cheating has real consequences or disproportionately involves Chinese researchers.

<details><summary>References</summary>
<ul>
<li>Detecting random number generator usage in scientific datasets</li>
<li>Dan Elton 🔍 on X: &quot;🚨BREAKING! Thanks to a tip from Derik (@dozenaltech) at @blacklightsci, I learned it is possible to search for unreported random number generator usage in scientific papers. Blacklight just released their initial findings, now I am releasing mine and open sourcing my code.&quot; / X</li>
<li>Detecting unreported random number generator usage in scientific papers and datasets | Flipso</li>

</ul>
</details>

**Tags**: `#research-integrity`, `#scientific-misconduct`, `#random-number-generation`, `#data-validation`, `#academic-publishing`

---

<a id="item-tech-news-8"></a>
### [Jank Renamed to ClojureNative After Rich Hickey&\#x27;s Offer](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 7.0/10

Jank, a Clojure dialect that compiles to native code, has been officially renamed to ClojureNative. At Clojure Conj 2026, Rich Hickey approached the project&\#x27;s maintainer and offered the Clojure name, which was accepted. The change signals formal recognition of the project within the Clojure ecosystem and positions it as the official native Clojure dialect. Jeaye, the maintainer, described the rename as bittersweet but an honor.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** Rich Hickey created Clojure, a Lisp dialect that runs on the Java Virtual Machine \(JVM\). Jank was an independent Clojure dialect that compiles to native code rather than JVM bytecode. At Clojure Conj 2026, Hickey offered the official Clojure name to the Jank project, leading to its renaming as ClojureNative.

**「Impact」** Clojure developers considering native compilation now have an officially named dialect to adopt, though they should expect to work with C++ ABI semantics.

**「Community Discussion」** Commenters largely congratulate the rename and view it as well deserved, with some sharing past contributions and praising the project as innovative. Some express concern that ClojureNative adopts the C++ ABI, requiring users to deal with C++ lifetime, construction, destruction, and exception-handling semantics.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Rich_Hickey">Rich Hickey - Wikipedia</a></li>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>

</ul>
</details>

**Tags**: `#clojure`, `#clojurenative`, `#native-compilation`, `#programming-languages`, `#llvm`

---

<a id="item-tech-news-9"></a>
### [A Statement from Cryptography Researchers](https://cryptography-letter.ai/) ⭐️ 7.0/10

Cryptography researchers published a statement on AI model access for security research, according to the item&\#x27;s analysis summary. The statement raises policy and open-source concerns about how access to AI models is granted or restricted for cryptographic vulnerability research. The available source content does not include the statement&\#x27;s full text, signatories, or specific demands.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** Anthropic and OpenAI have placed restrictions on using their frontier AI models for some security research applications, prompting a public statement from cryptography researchers. The statement, signed by 42 researchers including Turing Award laureate Martin Hellman and Stanford&\#x27;s Dan Boneh, calls for access to state-of-the-art models under narrow safeguards against misuse.

**「Community Discussion」** Commenters draw parallels to the 1990s Crypto Wars and argue for protecting open weights models, while others question why this group should get special access if major AI labs already perform vulnerability research, and some note pressure from US agencies to restrict cryptography-related AI use.

<details><summary>References</summary>
<ul>
<li>A Statement from Cryptography Researchers</li>
<li>A Statement from Cryptography Researchers — wpnews</li>
<li>A Statement from Cryptography Researchers · hn.today</li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI`, `#open source`, `#policy`, `#security`

---

<a id="item-tech-news-10"></a>
### [Evolution Strategies at Scale for LLM Fine-Tuning](https://arxiv.org/abs/2509.24372) ⭐️ 7.0/10

An arXiv paper \(2509.24372\) submitted on 29 September 2025 proposes using evolution strategies at scale for LLM fine-tuning as a more parallelizable alternative to reinforcement learning. The method perturbs model weights and selects based on fitness, avoiding gradient construction via backpropagation and potentially reducing interconnect and VRAM requirements. The paper is discussed as a promising direction for agentic RL, where gradients are already sampled, but concrete hardware requirements and results are not provided in the supplied excerpt.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**「Background」** Evolution strategies \(ES\) are black-box optimization methods that search parameter space by perturbing model weights and selecting high-performing candidates, typically without backpropagation. Reinforcement learning \(RL\) has recently dominated LLM post-training and fine-tuning, powering many state-of-the-art models, while ES was largely dismissed as unable to scale beyond models with a few million parameters. The paper reports the first successful scaling of ES to full-parameter fine-tuning of billion-parameter LLMs, challenging that assumption.

**「Impact」** For LLM fine-tuning on the Countdown task, the ES method has demonstrated accurate and sample-efficient full-parameter training of models from 0.5B to 72B parameters with no architectural changes, even in cases where RL approaches were not effective, making it a backpropagation-free alternative that could reduce hardware constraints for post-training.

**「Community Discussion」** Commenters view evolution strategies as a logical fit for fine-tuning, since the model is already near final weights and can hill-climb directly, and they highlight benefits like reduced interconnect, distribution across consumer GPUs, and lower VRAM. Concerns include the lack of hardware requirements and exploration of minimum parallel perturbations, leaving practical feasibility unproven.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... EVOLUTION STRATEGIES AT SCALE: LLM FINE TUNING BEYOND ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... ES-at-Scale: Evolution Strategies at Scale - GitHub Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... EVOLUTION STRATEGIES AT SCALE: LLM FINE TUNING BEYOND ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... Evolution Strategies at Scale: LLM Fine-Tuning Beyond ... ES-at-Scale: Evolution Strategies at Scale - GitHub</a></li>
<li><a href="https://arxiv.org/html/2509.24372v1">Evolution Strategies at Scale: LLM Fine-Tuning Beyond ...</a></li>

</ul>
</details>

**Tags**: `#evolution-strategies`, `#llm-fine-tuning`, `#reinforcement-learning`, `#distributed-training`, `#ai-research`

---

<a id="item-tech-news-11"></a>
### [Researcher Discloses Unpatched iOS Sandbox Escape Hotd0g Affecting iOS 15.0–27.3 RC](https://github.com/lostfnm/hotd0g) ⭐️ 7.0/10

On December 11, security researcher lostfnm published an unpatched iOS sandbox escape named Hotd0g on GitHub, according to the source. The researcher claims the vulnerability affects iOS 15.0 through 27.3 RC and allows apps to read and write parts of other apps&\#x27; data beyond normal permissions. lostfnm also states that the issue was reported to Apple on July 24, 2026, and was still unpatched at the time of disclosure. The report is based on a single Telegram/GitHub post and has not been independently verified.

telegram · zaihuapd · Dec 12, 01:13

**「Background」** iOS uses a per-app sandbox to isolate each application&\#x27;s data, so a sandbox escape can allow an app to read or write files belonging to other apps. Security researchers typically report such vulnerabilities to Apple before public disclosure, and public details may include proof-of-concept code or technical write-ups.

**「Potential data exposure across apps」** If the reported Hotd0g vulnerability is accurate, apps on affected iOS versions \(15.0 through 27.3 RC\) could read and write data belonging to other apps, potentially exposing sensitive user information and breaking app isolation. However, the claim is currently unverified and based on a single researcher&\#x27;s disclosure.

**Tags**: `#security`, `#iOS`, `#sandbox escape`, `#vulnerability disclosure`, `#Apple`

---

<a id="item-tech-news-12"></a>
### [Ex-Nadella Adviser Accuses Microsoft of Using AI Safety Plan Against Open-Weight Models](https://www.windowslatest.com/2026/12/12/as-long-as-they-never-get-powerful-enough-to-compete-satya-nadellas-ex-adviser-says-thats-microsofts-real-intention-for-open-ai-models-25-years-after-ballmer-called-linux-a-cancer/) ⭐️ 7.0/10

Mat Velloso, a former adviser to Microsoft CEO Satya Nadella and now Docker’s chief product officer, accused Microsoft of using its AI safety legislative push to prevent open-weight models from becoming competitive with closed models. Velloso said Microsoft only welcomes open-weight models “as long as they never get powerful enough to compete.” Microsoft President Brad Smith on December 8 urged the U.S. Congress to pass AI safety legislation in the first half of 2027. Smith called for cloud service providers to verify the identity of model users and said non-frontier open-weight models are temporarily exempt from the new requirements.

telegram · zaihuapd · Dec 12, 10:29

**「Background」** Mat Velloso, a former adviser to Microsoft CEO Satya Nadella and now Docker&\#x27;s chief product officer, has drawn parallels between the current AI policy fight and the late-1990s United States v. Microsoft antitrust case, asserting that AI safety rhetoric can be deployed against open-weight models. Open-weight models are AI systems whose trained weights are publicly available for download, unlike closed frontier models; Microsoft President Brad Smith&\#x27;s December 8, 2026 post calls on Congress to pass AI safety legislation in the first half of 2027, while saying non-frontier open-weight models would have a broad role and initially face fewer constraints. Reporting on that call notes the proposed law could require government evaluations of frontier AI models and allow halting dangerous releases.

**「Potential compliance burden for open-weight model developers」** Developers and organizations that rely on open-weight models as customizable, redistributable infrastructure could face new cloud-provider identity verification and compliance burdens if Microsoft&\#x27;s proposed AI safety legislation is enacted, despite the temporary exemption for non-frontier open-weight models; Velloso&\#x27;s accusation suggests this could entrench closed-model dominance.

<details><summary>References</summary>
<ul>
<li><a href="https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/">AI safety can&#x27;t wait—We need bold action now to protect the ...</a></li>
<li><a href="https://x.com/matvelloso/status/2131039695778074810">Mat Velloso on X: &quot;Late 1990s: (United States v. Microsoft ...</a></li>
<li><a href="https://www.geekwire.com/2026/microsoft-calls-for-ai-safety-law-that-would-let-the-government-halt-dangerous-model-releases/">Microsoft calls for AI safety law that would let the ...</a></li>
<li><a href="https://blog.md-log.com/en/warning-against-overregulation-of-open-weight-ai-models-new-barriers-threatening-the-future-of-the-vibe-coding-ecosystem-76b637">Open - Weight AI Overregulation: Threat to Vibe... - Big… · md-log Blog</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open-weight models`, `#Microsoft`, `#open source`, `#AI safety`

---

## Financial News

<a id="item-finance-news-1"></a>
### [PBOC and Macau Monetary Authority to launch cross-border payment link on 14 December](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 8.0/10

The People&\#x27;s Bank of China and Macau Monetary Authority announced that a cross-border payment service between mainland China and Macau will launch on 14 December 2026, providing real-time transfers in renminbi and Macanese pataca, with Hong Kong dollar support planned later.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** The launch follows a 2025 memorandum of understanding between the People&\#x27;s Bank of China and the Monetary Authority of Macau on cross-border payment connectivity, and Macau&\#x27;s 2027 Policy Address had planned to introduce the service in the fourth quarter of 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://www.toutiao.com/article/7709458961962975779/">“跨境支付通”落地澳门：大湾区金融联通补上“日常”这一环</a></li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#China`, `#Macau`, `#payment systems`, `#financial infrastructure`

---

<a id="item-finance-news-2"></a>
### [OpenAI reported to consider first-half 2027 IPO](https://www.businessinsider.com/openai-to-aim-for-a-first-half-of-2027-2026-12) ⭐️ 7.0/10

Business Insider reports, citing unnamed sources, that OpenAI is considering an initial public offering in the first half of 2027, with a listing valuation that would need to exceed its recent $1.25 trillion financing valuation.

telegram · zaihuapd · Dec 12, 02:49

**「Background」** OpenAI CFO Sarah Friar and President Greg Brockman have previously said publicly that an IPO at some point in 2027 is likely.

**Tags**: `#OpenAI`, `#IPO`, `#artificial intelligence`, `#capital markets`, `#valuation`

---

<a id="item-finance-news-3"></a>
### [Huawei chairman sees 2026 revenue topping 1 trillion yuan](https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtym2991128.shtml) ⭐️ 7.0/10

Huawei rotating chairman Xu Zhijun forecast that 2026 revenue is expected to surpass 1 trillion yuan for the first time and said 2026 Ascend shipments have already exceeded 1 million units, beating earlier expectations.

telegram · zaihuapd · Dec 12, 06:17

**「Background」** Xu made the remarks at Huawei’s 2026 Global Core Supply Partner Conference.

**Tags**: `#Huawei`, `#Ascend`, `#revenue forecast`, `#AI chips`, `#China tech`

---