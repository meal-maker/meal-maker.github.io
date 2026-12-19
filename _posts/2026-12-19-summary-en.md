---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 44 items, 19 important content pieces were selected

---

**Technology News**
1. [Three Bugs Found in Anthropic&\#x27;s Verified Rattle Parser](#item-tech-news-1) ⭐️ 8.0/10
2. [Redis Confirms GitHub Breach Affecting Package Signing Key](#item-tech-news-2) ⭐️ 8.0/10
3. [CockroachDB New Versions Going Closed Source](#item-tech-news-3) ⭐️ 8.0/10
4. [GTA VI Now Playable at 30 FPS on Linux](#item-tech-news-4) ⭐️ 8.0/10
5. [Lies, Damned Lies, and AI Benchmarks](#item-tech-news-5) ⭐️ 8.0/10
6. [HMRC Hacked and Failed to Notify 8.5M People](#item-tech-news-6) ⭐️ 8.0/10
7. [Google Releases Gemini Helium for High-Throughput Multi-Step Agent Workloads](#item-tech-news-7) ⭐️ 8.0/10
8. [OpenAI Releases GPT-Live-1.2 with Real-Time Video and Screen Sharing](#item-tech-news-8) ⭐️ 8.0/10
9. [Meta Releases Muse Glimmer 1.5 Open-Weights 30B Vision Model](#item-tech-news-9) ⭐️ 7.0/10
10. [107.9 tok/s on RTX 3090 with Mistral 5 Nano \(95B\)](#item-tech-news-10) ⭐️ 7.0/10
11. [Swarmholler: Search Anna’s Archive and Other Catalogs Offline](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic Releases Early-Stage Rattle Language for Formal Verification](#item-tech-news-12) ⭐️ 7.0/10
13. [Google LiteRT accelerators speed Gemma 4 on Apple Neural Engine](#item-tech-news-13) ⭐️ 7.0/10
14. [Immich Releases Major Version 4.0 for Self-Hosted Photo Backup](#item-tech-news-14) ⭐️ 7.0/10
15. [The Future of Libjpeg-Turbo](#item-tech-news-15) ⭐️ 7.0/10
16. [Huawei targets over 2 million AI chips in 2027 as HBM shortage threatens goal](#item-tech-news-16) ⭐️ 7.0/10
17. [Nvidia Requires Cloud Providers to Vet Downstream Customers and Report Export Violations](#item-tech-news-17) ⭐️ 7.0/10

**Financial News**
1. [Nvidia Proposes Retaining Non-US Data Center Server Ownership and Sharing Revenue](#item-finance-news-1) ⭐️ 7.0/10
2. [Regulators find Zunjie V800 brake pedal defect; Jianghuai to recall](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Three Bugs Found in Anthropic&\#x27;s Verified Rattle Parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 8.0/10

A blog post by modulovalue reports three bugs in Anthropic&\#x27;s formally verified Rattle parser. The bugs demonstrate that formal verification does not guarantee real-world correctness when the specification itself misses edge cases or does not match intended semantics. Rattle&\#x27;s documentation acknowledges that its surface language has no formal semantics and its frontend is trusted, including known frontend bugs. Commenters on Hacker News broaden the point, arguing that software specifications are often large and subjective, and that specifications generated from code or prompts are validation rather than verification.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Background」** Rattle is Anthropic&\#x27;s experimental language that combines Rust-like syntax with formal verification, aiming to ensure correctness through machine-checkable proofs. Formal verification of software is more complex than in mathematics because program specifications can be large, include many edge cases, and may themselves contain errors. This background helps explain how the three parser bugs in the article could coexist with a &\#x27;verified&\#x27; claim, since verification only guarantees adherence to a specification that may not capture all intended behavior.

**「Impact」** Developers and users of Rattle should treat its formal verification as limited to the verified portions and not as a guarantee that the parser handles all inputs correctly.

**「Community Discussion」** Commenters generally agree that formal verification in software is not a silver bullet, because the specification itself may be incomplete or subjective. Some point out that Rattle&\#x27;s own documentation acknowledges the frontend is trusted and lists known frontend bugs, while others distinguish verification from validation when specifications are generated from code or prompts.

<details><summary>References</summary>
<ul>
<li>Anthropic Rattle: Verified Rust-Like Language Explained | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#formal verification`, `#compilers`, `#parser`, `#Anthropic`, `#bug analysis`

---

<a id="item-tech-news-2"></a>
### [Redis Confirms GitHub Breach Affecting Package Signing Key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 8.0/10

Redis confirmed that GitHub accounts were hijacked and the incident affected its package signing key, creating supply-chain risks for users of the open-source database. The signing key is used to verify package integrity, so its compromise could undermine trust in distributed Redis packages. One community report noted that the URL for Redis&\#x27;s public key changed, which caused a server build script to fail. The source did not include details about how the accounts were hijacked or which specific versions or packages were affected.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Package signing and CI/CD compromise context」** Redis distributes Linux packages through APT and RPM repositories that are cryptographically signed with a private package signing key, allowing users to verify that software updates come from Redis rather than a tampered source. Redis confirmed on December 16 that two engineer GitHub accounts were hijacked and used to access CI/CD workflows that held build secrets, including the package signing key; the attacker obtained secrets, though Redis has not confirmed whether the old private key was copied. In response, Redis replaced the signing key, separated APT and RPM signing keys, moved signing operations into AWS Key Management Service, and re-signed repository metadata and RPM packages.

**「Impact」** Users of Redis packages should check for official key updates and verify package signatures before updating, as the public key URL change can break automated builds and continuing to use an old or compromised key introduces package tampering risk.

**「Community Discussion」** Commenters focused on CI/CD secrets being a common attack vector, with one noting the public key URL change broke their build script. Others questioned why corporate GitHub accounts have weaker security than personal accounts and suggested that a second factor should become standard for sensitive publishing and deployment operations.

<details><summary>References</summary>
<ul>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach : hijacked engineer GitHub accounts...</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://cypro.co.uk/insights/cyber-bulletins/redis-development-breach-exposes-customer-data/">Redis Development Breach Explained | CyPro</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#redis`, `#github`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [CockroachDB New Versions Going Closed Source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

CockroachDB has announced that new versions of its distributed SQL database will no longer be released as source code, ending the source-available approach it has used since 2019. The company previously distributed releases under the Business Source License, and the last such release, version 23.1.28, was re-licensed as Apache-2.0 in April 2026 according to a community commenter. Downstream forks, including Oxide Computer&\#x27;s maintenance of version 22.1 and a Cloudflare fork tied to Durable Objects, are affected because they cannot base new work on future source releases. The change is seen as a business-driven decision to protect the codebase, though it also removes the ability for external parties to audit or contribute to new versions.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB is a distributed SQL database whose source code was previously available under the Business Source License; the most recent such release, version 23.1.28, was later re-licensed under Apache-2.0 in April 2026. Cockroach Labs has now announced that new versions of CockroachDB and its Pebble storage engine will no longer be published to public repositories. This change ends the source-available approach for future releases, though existing open-source versions remain available.

**「Impact」** Open-source users and fork maintainers will be locked to older Apache-licensed or BSL-licensed versions, with no access to source code for future releases, limiting security auditing and independent development.

**「Community discussion」** Comments highlight that Oxide and Cloudflare maintain forks of older CockroachDB versions, with Cloudflare hiring engineers for its Durable Objects fork. Some commenters view the move as purely business-driven, while others discuss whether closed source remains effective security through obscurity as AI-assisted reverse engineering improves.

<details><summary>References</summary>
<ul>
<li>CockroachDB Moves to Private Source Code Development</li>
<li>Cockroach Labs ends public source for new CockroachDB and Pebble releases — The Factum</li>

</ul>
</details>

**Tags**: `#open-source`, `#database`, `#licensing`, `#CockroachDB`, `#software-engineering`

---

<a id="item-tech-news-4"></a>
### [GTA VI Now Playable at 30 FPS on Linux](https://portwatch-vi.xyz/) ⭐️ 8.0/10

An unofficial Linux port of GTA VI is reported to be playable at 30 FPS, according to the linked PortWatch VI tracker and Hacker News discussion. The port is being developed through collaborative AI-assisted reverse engineering, with commenters noting that the original executable was released only 25 days before this level of playability was achieved. One observer reports playing it almost daily without crashes, and another predicts it may become fully playable and polished within a month or two. The achievement highlights how quickly AI-assisted software development and reverse engineering can produce functional versions of major proprietary titles.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**「Background」** Unofficial GTA VI PC ports have emerged from AI-assisted reverse engineering, with developers reporting playable frame rates around 25–30 FPS and gameplay footage circulating online. PortWatch VI tracks 30 active unofficial port projects, while Take-Two Interactive has issued DMCA takedowns against thousands of related GitHub repositories. This context frames the reported Linux port&\#x27;s 30 FPS playability as part of a broader, rapidly evolving effort.

**「Impact」** The port&\#x27;s rapid progression—from leaked executable to playable 30 FPS in 25 days—demonstrates that AI-assisted collaborative reverse engineering can bypass official platform restrictions for a major unreleased PC title, and commenters suggest it may pressure Rockstar to accelerate an official PC release.

**「Community Discussion」** Commenters are largely impressed, calling the port &\#x27;incredible&\#x27; and a landmark for AI-assisted development; some note it has not crashed and may become fully playable soon. Criticisms focus on the lack of 1% low frametime data and the visually grating LLM-generated website.

<details><summary>References</summary>
<ul>
<li><a href="https://www.news9live.com/technology/gaming/gta-6-pc-port-update-unofficial-developers-30-fps-4k-gameplay-3028016">GTA 6 PC port update: Russian developers reportedly get GTA ...</a></li>
<li><a href="https://www.tomshardware.com/video-games/pc-gaming/take-two-wipes-out-3-007-gta-6-pc-port-repos-from-github-in-massive-dmca-crackdown-as-ai-tools-fuel-wave-of-unofficial-builds">Take-Two wipes out 3,007 GTA 6 PC port repos from GitHub in ...</a></li>
<li><a href="https://twistedvoxel.com/gta-vi-pc-port-30-fps/">GTA VI Running at Over 30 FPS on PC in New Footage of ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#gaming`, `#reverse-engineering`, `#ai-assisted-development`, `#software-engineering`

---

<a id="item-tech-news-5"></a>
### [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

The blog post &quot;Lies, Damned Lies, and AI Benchmarks&quot; critically examines why AI benchmarks are unreliable for model selection. Community discussion highlights that frontier models are &quot;jagged,&quot; with strengths varying across tasks, so static benchmarks often fail to capture practical usefulness. Commenters also note the lack of experimental rigor in AI evaluation, the difficulty of constructing meaningful coding benchmarks, and propose signal-to-noise ratio as a metric to identify junk benchmarks. These issues matter for software engineers and AI practitioners who depend on benchmark rankings to choose models.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Context: Why AI Benchmarks Are Under Scrutiny」** AI benchmarks aim to measure model performance on standardized tasks, but their reliability is increasingly disputed. The hamel.dev article argues that public benchmark scores can mislead model-selection and spending decisions, echoing the practitioner advice &\#x27;Don&\#x27;t pick a model from someone else&\#x27;s benchmark score.&\#x27; Building trustworthy benchmarks is expensive: Epoch AI reported typical costs of $200 to $2,000 per task \(up to $20,000 for complex software\) across 18 industry interviews.

**「Community Discussion」** Commenters largely agree that current AI benchmarks are unreliable, observing that frontier models are jagged and require hands-on testing; some argue AI evaluation lacks experimental rigor, while others detail coding benchmark pitfalls and propose signal-to-noise ratio as a diagnostic.

<details><summary>References</summary>
<ul>
<li>Lies, Damned Lies, and AI Benchmarks – Hamel’s Blog</li>
<li>Lies, Damned Lies, and AI Benchmarks | TLDR</li>
<li>Lies, Damned Lies, and AI Benchmarks | daily.dev</li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#model evaluation`, `#large language models`, `#machine learning`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [HMRC Hacked and Failed to Notify 8.5M People](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 8.0/10

The UK tax authority HMRC was hacked, exposing sensitive caller metadata belonging to 8.5 million people. The agency did not notify the victims that their data had been stolen. HMRC was subsequently reprimanded for its failure to disclose the breach.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** HMRC is the United Kingdom&\#x27;s tax authority, while the Information Commissioner&\#x27;s Office \(ICO\) is the UK&\#x27;s data protection regulator. The breach at issue occurred in 2023, when an unauthorised third party accessed HMRC customer contact records. According to the ICO and HMRC, the affected data covered 8.5 million records containing names, addresses, and details of when customers contacted HMRC.

**「Impact」** HMRC faces a formal reprimand and potential fines up to £8.7m or 2% of global turnover for failing to notify the 8.5 million people whose data was stolen.

**「Community Discussion」** Commenters disputed HMRC&\#x27;s apparent treatment of caller names, addresses, and contact dates and times as low sensitivity, arguing that such metadata is valuable for impersonation scams and targeted advertising. Some also asked for the full text of the reprimand and compared HMRC&\#x27;s practices with security measures at Canada&\#x27;s revenue agency.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.uk/government/publications/hmrcs-response-to-the-information-commission-report/hmrcs-response-to-the-information-commission-report-on-a-2023-data-incident">HMRC’s response to the Information Commission report on a ...</a></li>
<li><a href="https://www.cityam.com/hmrc-reprimanded-by-data-watchdog-over-cyberattack-affecting-8-5m-people/">HMRC reprimanded by data watchdog over cyberattack affecting ...</a></li>
<li><a href="https://www.accountancydaily.co/85m-taxpayer-names-and-addresses-extracted-hmrc-hack">8.5m taxpayer names and addresses ‘extracted’ in HMRC hack</a></li>
<li><a href="https://ico.org.uk/for-organisations/law-enforcement/guide-to-le-processing/personal-data-breaches/">Personal data breaches | ICO</a></li>
<li><a href="https://ico.org.uk/for-organisations/report-a-breach/personal-data-breach/personal-data-breaches-a-guide">Personal data breaches: a guide | ICO Data protection fining - GOV.UK British tax agency was hacked and never told 8.5 million ... UK regulator reprimands HMRC over breach of 8.5 million ... UK regulator reprimands HMRC over breach of 8.5 million ... ICO breach notification: the 72-hour rule | Jera IT</a></li>

</ul>
</details>

**Tags**: `#security-breach`, `#HMRC`, `#data-privacy`, `#government-IT`, `#UK`

---

<a id="item-tech-news-7"></a>
### [Google Releases Gemini Helium for High-Throughput Multi-Step Agent Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google has announced Gemini Helium, a new high-throughput model targeting parallel sub-agent and complex multi-step tasks. Under default thinking settings, Helium matches the highest intelligence of the Hydrogen model while reducing output tokens by more than 40%, according to Google. Internal live coding tests show an expected 20% to 30% cost reduction in medium reasoning mode. Pricing is $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million token context window. It is available today through the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprises, the Gemini app, and Google AI Pro/Ultra subscriptions.

telegram · zaihuapd · Dec 18, 15:49

**「Background」** Gemini Helium joins Google&\#x27;s Gemini model family, which already includes models such as Hydrogen aimed at different speed, cost, and intelligence trade-offs. New variants are typically deployed across Google&\#x27;s API, AI Studio, and consumer products to address specific workloads like agent orchestration.

**「Impact」** Developers building multi-step or parallel agent systems can now use a Google model that claims Hydrogen-level intelligence with over 40% fewer output tokens and an expected 20–30% lower cost on Google&\#x27;s internal live coding tests, at $1.50/$7.50 per million tokens. These figures are Google-reported and may not apply to all use cases.

**「Community Discussion」** Commenters largely criticize Gemini&\#x27;s model naming and branding, saying it is hard to track and compare with other providers, while one user reports Helium performed best among Google models on a multi-agent Minecraft benchmark. Another commenter complains that Gemini used in Gmail/Docs produces poor email drafts despite having context.

**Tags**: `#artificial intelligence`, `#large language models`, `#Google`, `#Gemini`, `#model release`

---

<a id="item-tech-news-8"></a>
### [OpenAI Releases GPT-Live-1.2 with Real-Time Video and Screen Sharing](https://openai.com/index/introducing-gpt-live-1-2) ⭐️ 8.0/10

OpenAI has released GPT-Live-1.2, a voice model that lets ChatGPT listen, speak, and see simultaneously through real-time camera video and phone screen sharing. Plus, Pro, Business, and Enterprise users now get the model by default, with video and screen sharing available on iOS and Android. Free and Go users default to GPT-Live-1.2 Quip. Developers can use the model and its video capabilities through the API, and ChatGPT adds 15 new voices for a total of 41.

telegram · zaihuapd · Dec 18, 16:03

**「Background」** GPT-Live is OpenAI&\#x27;s real-time speech model series used in ChatGPT&\#x27;s voice mode, designed for natural conversational interaction with low latency. Earlier versions already supported full-duplex audio, allowing the model to listen while speaking, but did not process live video input. This release, GPT-Live-1.2, adds full-duplex video and screen sharing, meaning the model can simultaneously process what the user shows on camera and respond verbally without interrupting the conversation flow.

**「Impact」** Paying ChatGPT subscribers and API developers gain immediate access to full-duplex voice with camera and screen-sharing input, while free-tier users receive a Quip variant.

**「Community Discussion」** Early community reactions include enthusiasm for using GPT-Live-1.2 as a real-time gaming companion, alongside concerns about perceived performance regressions compared with earlier audio models, unclear product positioning, and questions about the boundaries of visual content moderation.

<details><summary>References</summary>
<ul>
<li>Introducing GPT-Live-1.2 with full-duplex video | OpenAI</li>
<li>GPT-Live-1.2 Model | OpenAI API</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#ChatGPT`, `#multimodal AI`, `#real-time video`, `#speech`

---

<a id="item-tech-news-9"></a>
### [Meta Releases Muse Glimmer 1.5 Open-Weights 30B Vision Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, a 30-billion-parameter open-weights model available on Hugging Face as meta-models/Muse-Glimmer-1.5-30B. The release adds improved vision capabilities and benchmark performance comparable to recent small open-weights models such as Mistral 5 Nano. Because Muse Glimmer 1.5 is a dense 30B model rather than a sparsely activated 7B model like Mistral 5 Nano, it may be slower on the same hardware. Community evaluations report a significant improvement over v1.0, especially for reading screens and documents, but image-to-HTML output is still considered barely usable and lacking finesse.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Muse Glimmer 1.5 is a 30-billion-parameter dense multimodal language model released by Meta as open weights, following the earlier Muse Glimmer 1.0. Dense models of this size aim to balance local runtime feasibility with strong coding, agentic, and vision capabilities, and are part of a recent wave of open-weight releases competing with smaller activated-parameter architectures like Mistral 5 Nano.

**「Community Discussion」** Commenters praise Muse Glimmer 1.5 as a major improvement over v1.0 and note it can produce surprisingly good solutions for coding tasks, such as custom context menu handling in Swift. They caution that it is much slower than Qwen 4 35B on M1 Max hardware and that its image-to-HTML evaluation is still barely usable, while some note its benchmark results are comparable to Mistral 5 Nano despite the dense architecture.

<details><summary>References</summary>
<ul>
<li>Muse Glimmer 1.5 - Meta AI</li>
<li>Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models</li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#open-source models`, `#computer vision`, `#large language models`

---

<a id="item-tech-news-10"></a>
### [107.9 tok/s on RTX 3090 with Mistral 5 Nano \(95B\)](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

V3sr&\#x27;s chonk.cpp project claims to serve the 95B Mistral 5 Nano model at 107.9 tokens per second on a single RTX 3090 using custom inference techniques. The v1.1 update increased 32K-context prefill throughput from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s in runs using Q8\_0 quantization and MTP-2 speculative decoding. A separate Q6\_K run achieved 1,605 tok/s for 4K of mixed prose cycling through 12 paragraphs. The project is an unverified individual Show HN submission rather than a formal benchmark or widely adopted tool.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is an open-weight 95-billion-parameter Mixture-of-Experts model with only 6.7 billion active parameters per token, developed jointly by Mistral and NVIDIA and released with a 1M-token context window. Its full weights do not fit in the 24 GB VRAM of an RTX 3090, so running it locally requires offloading most of the model to system memory. The chonk.cpp project patches llama.cpp with techniques such as a CUDA MoE hot-expert cache, asynchronous PCIe prefetch, compact GDP3, and MTP-2 rollback to keep only frequently used experts on the GPU and overlap transfers.

**「Impact」** Users with a single 24GB RTX 3090 may see significant local inference gains for Mistral 5 Nano under specific quantization and speculative decoding settings, but real-world coding quality and broad hardware compatibility remain unverified.

**「Community Discussion」** Commenters express cautious interest, with one reporting 70 tokens per second on an RTX 4090; others ask about Linux support, whether Mistral 5 Nano outperforms smaller 24GB models like Qwen3.8 and Inkling-2-Mini, and whether the 95B model fits in dual RTX 5060 Ti 16GB plus 64GB DDR5 systems.

<details><summary>References</summary>
<ul>
<li>GitHub - V3sr/chonk.cpp: Mistral 5 Nano (95B) at 107.9 tok/s on one RTX 3090 (24 GB): CUDA MoE hot-expert cache, async PCIe prefetch, compact GDP3, and MTP-2 rollback for llama.cpp · GitHub</li>
<li><a href="https://docs.mistral.ai/models/mistral-5-nano">Mistral 5 Nano | Mistral documentation</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#GPU optimization`, `#Mixture-of-Experts`, `#open source`, `#local AI`

---

<a id="item-tech-news-11"></a>
### [Swarmholler: Search Anna’s Archive and Other Catalogs Offline](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

Swarmholler is an open-source local search engine for books and papers that builds SQLite indexes from Anna’s Archive database dumps and other catalogs. It supports offline searching from a browser or terminal. When a file is selected, the tool can look up which torrent contains it, fetch only the needed pieces, and verify the result against the catalog hash. For papers with a DOI, it can also attempt to find an open-access PDF via OpenAlex. The project offers a technically useful way to create local indexes of large, overlapping collections, though its use with Anna’s Archive raises legal ambiguity.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**「Context」** Swarmholler builds local SQLite indexes from Anna&\#x27;s Archive database dumps and other book and paper catalogs, enabling offline search and optional torrent metadata lookups. Anna&\#x27;s Archive was an open-source shadow library search engine that aggregated metadata from Z-Library, Sci-Hub, and Library Genesis, but ceased operation on December 16, 2026, according to its Wikipedia entry. For papers with a DOI, Swarmholler can query OpenAlex to locate open-access PDFs.

**「Impact」** Users who want offline, self-hosted search over large book and paper catalogs can use Swarmholler to index Anna’s Archive dumps and retrieve files through torrents or OpenAlex, but the legality of using those dumps may vary by jurisdiction and content.

**「Community Discussion」** Commenters compared it to “Popcorn Time for books,” asked how duplicate copies across overlapping collections are ranked or merged, and debated whether hosting the metadata dumps is legal when the actual books are not hosted. One commenter noted the timing was bad but structures remain extensible, and another suggested the project could become a Streisand effect candidate.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/emberian/swarmholler/blob/main/README.md">swarmholler/README.md at main · emberian/swarmholler · GitHub</a></li>
<li><a href="https://news.ycombinator.com/item?id=50954980">Swarmholler: Search Anna&#x27;s Archive and other book and paper ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#search-engine`, `#offline`, `#books`, `#torrent`

---

<a id="item-tech-news-12"></a>
### [Anthropic Releases Early-Stage Rattle Language for Formal Verification](https://github.com/anthropics/rattle) ⭐️ 7.0/10

Anthropic has released Rattle, an early-stage research programming language focused on formal verification and refinement, on GitHub. The language is shared as a research artifact to present the ideas and gather feedback from the community. Its creators, including Ben Driscoll and Rohan Yadav, are answering questions and seeking feedback, with contact available via email. The project emphasizes formal methods for improving software correctness, though concrete details about the language&\#x27;s semantics and verification approach are not fully provided in the initial announcement. The release is aimed at exploring ideas rather than immediate production use.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Formal verification uses mathematical proofs to guarantee that a program meets its specification, but it has traditionally been costly to scale to production software. Rattle is a Rust-like, dependently-typed language that aims for end-to-end correctness, verifying programs down to their executable bytes. Its release follows Anthropic&\#x27;s October 2026 research showing that Claude can prove security properties at the assembly code level in over 100 real-world open-source libraries.

**「Impact」** Early adopters can experiment with Rattle and provide feedback, but its verification applicability remains hard to evaluate because key assumptions and unsupported cases are not yet fully documented.

**「Community Discussion」** The creators are actively engaging with commenters and seeking feedback. Some commenters are concerned that the verification assumptions are not clearly documented, while others suggest prioritizing human understanding; one user announced a related language called Cinch.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://www.anthropic.com/research/formal-verification">LLMs are making formal software verification feasible at a ...</a></li>

</ul>
</details>

**Tags**: `#programming-languages`, `#formal-verification`, `#anthropic`, `#research`, `#software-engineering`

---

<a id="item-tech-news-13"></a>
### [Google LiteRT accelerators speed Gemma 4 on Apple Neural Engine](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google has introduced new LiteRT accelerators that enable running Gemma 4 E2B on the Apple Neural Engine. In a document summarization benchmark on a MacBook Pro with M4 Pro, the Apple Neural Engine path finished 1.5x faster and consumed 13.2x less energy than LiteRT&\#x27;s GPU path. The benchmark summarizes 16k tokens to 128 tokens, which exercises prefill more heavily than decode. This makes the accelerator particularly relevant for on-device summarization and other prefill-heavy workloads.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「What is LiteRT and the Apple Neural Engine?」** LiteRT is Google&\#x27;s open-source inference framework for deploying large language models on edge devices, and LiteRT-LM is its production-ready LLM runtime \[tool-1-1\]\[tool-1-3\]. Gemma 4 E2B is a compact open model used for long-context summarization, while the Apple Neural Engine is a low-power accelerator in Apple Silicon chips \[tool-1-1\]\[tool-1-2\]. The new Core AI accelerator for LiteRT, built with Apple, lets Gemma 4 E2B run directly on that Neural Engine on a MacBook Pro with M4 Pro \[tool-1-1\]\[tool-1-2\].

**「Impact」** Developers running Gemma 4 E2B through LiteRT on Apple Silicon can now choose the Apple Neural Engine accelerator to cut energy use by 13.2x and speed up document summarization by 1.5x compared with the GPU path.

**「Community discussion」** Commenters praised the energy savings and noted the benchmark favors prefill over decode, with one suggesting a hybrid approach using the NPU for preprocessing and the GPU for decode; several users also asked when Gemma 5 will be released.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://appleinsider.com/articles/26/12/17/faster-more-efficient-local-ai-models-for-mac-built-by-apple-google-collaboration">Apple &amp; Google team up for faster local AI on the Mac</a></li>
<li><a href="https://github.com/google-ai-edge/LiteRT-LM">GitHub - google-ai-edge/ LiteRT -LM: LiteRT -LM is...</a></li>

</ul>
</details>

**Tags**: `#LiteRT`, `#Gemma 4`, `#Apple Neural Engine`, `#on-device inference`, `#performance optimization`

---

<a id="item-tech-news-14"></a>
### [Immich Releases Major Version 4.0 for Self-Hosted Photo Backup](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich has released version 4.0, a major update to its self-hosted photo and video backup platform. The release was announced on the official Immich blog, though the supplied source content does not include specific feature details, compatibility constraints, or performance data. As a major version bump, it may signal significant architectural or API changes, but users should consult the official release notes for concrete upgrade guidance. The project remains popular within the self-hosting and open-source communities, as reflected by ongoing Hacker News discussion about practical backup and restore workflows.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich is a popular open-source, self-hosted photo and video backup platform that allows users to manage their media libraries on their own infrastructure. Version 4.0 introduces several major features, including passkeys for authentication, Apprise notification integration, FUTO Backups \(now in public beta\), and HDR previews, according to the official release notes.

**「Critical security fix in Immich v4.0」** Immich v4.0.0-rc.3 fixed a critical remote code execution vulnerability triggered through exiftool during file upload, so administrators running earlier release candidates should update to the v4.0.0 release or latest candidate immediately.

**「Community Discussion」** Commenters broadly praise Immich&\#x27;s usability and its unencrypted on-disk media as a resilience advantage over alternatives like Ente, while raising concerns about the complexity of backup and restore for non-technical family members and the reliability of Tailscale-based access. Some users also ask for privacy-friendly local AI photo culling options that don&\#x27;t require uploading to external services.

<details><summary>References</summary>
<ul>
<li><a href="https://immich.app/blog/v4.0.0-release">Release v4.0.0 | Immich Blog</a></li>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich -app/ immich · GitHub</a></li>

</ul>
</details>

**Tags**: `#immich`, `#self-hosted`, `#open-source`, `#photo-management`, `#release`

---

<a id="item-tech-news-15"></a>
### [The Future of Libjpeg-Turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

The maintainer of libjpeg-turbo has posted a public discussion outlining the project&\#x27;s uncertain future and funding struggles, presenting possible options for slowing development or stepping back. The post emphasizes that after 17 years of experience with the code base, corporate users do not seem to value the maintenance enough to fund it. Community reactions include suggestions for sustainability models such as SQLite-style paid test suites, vetted contributors, and early exit before burnout. Some commenters dispute the maintainer&\#x27;s account of handling security reports, citing a 2024 report whose fix was eventually landed after being rewritten. The debate underscores the wider challenge of sustaining critical open-source infrastructure when companies depend on it without contributing.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** libjpeg-turbo is a widely used JPEG image codec that uses SIMD instructions \(MMX, SSE2, NEON, AltiVec\) to accelerate baseline and progressive JPEG compression and decompression on x86, x86-64, ARM, and PowerPC systems, generally running 2-6x faster than the original libjpeg. It is distributed through package ecosystems such as vcpkg.io and relies on sponsorship to fund maintenance, bug fixes, and feature development.

**「Maintenance risk for libjpeg-turbo users」** Companies that rely on libjpeg-turbo for high-speed JPEG compression and decompression may face reduced maintenance, slower security patches, and possible forks if the maintainer steps back, since the project&\#x27;s funding remains inadequate and the maintainer has explicitly appealed for support.

**「Community Discussion」** Commenters broadly agree that the situation reflects a broken funding model for open-source maintenance, with suggestions ranging from SQLite-style paid test suites to gated contribution processes. One commenter recounts making a security report in 2024 and says the fix eventually landed after the author rewrote it, disputing the maintainer&\#x27;s claim that no reports have been received in years.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>
<li><a href="https://libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://packages.ecosyste.ms/registries/vcpkg.io/packages/libjpeg-turbo/maintainers">libjpeg - turbo maintainers | vcpkg.io | Ecosyste.ms: Packages</a></li>
<li><a href="https://chat.drux.space/oss-security-and-funding-libjpeg-turbo-eylj2">OSS, security and Funding: libjpeg - turbo — Drux</a></li>

</ul>
</details>

**Tags**: `#open-source-sustainability`, `#libjpeg-turbo`, `#software-maintenance`, `#funding`, `#image-compression`

---

<a id="item-tech-news-16"></a>
### [Huawei targets over 2 million AI chips in 2027 as HBM shortage threatens goal](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Reuters reported on 18 December, citing three people familiar with the matter, that Huawei has issued planning guidance to suppliers targeting shipments of more than 2 million AI chips in 2027, about double the 2026 volume. The report said this is a planning guidance, not a firm delivery forecast. Huawei rotating chairman Xu Zhijun previously said Ascend chip shipments exceeded 1 million in 2026. High-bandwidth memory \(HBM\) shortages may derail the goal; Huawei has asked some customers to supply their own HBM and warned that some products may use older HBM2, HBM2E, or LPDDR5 memory.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** The Ascend series is Huawei’s line of AI accelerators for data-center training and inference. High-bandwidth memory \(HBM\) is a stacked DRAM technology that supplies the high memory bandwidth AI accelerators require, and newer HBM generations are in tight supply.

**「Impact」** If the memory shortage persists, Huawei may miss its 2027 shipment target or deliver Ascend products using older HBM2, HBM2E, or LPDDR5 memory, reducing performance for customers that cannot secure HBM themselves.

**Tags**: `#Huawei`, `#AI chips`, `#HBM`, `#Ascend`, `#semiconductor supply chain`

---

<a id="item-tech-news-17"></a>
### [Nvidia Requires Cloud Providers to Vet Downstream Customers and Report Export Violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is requiring cloud companies that rent its chips to vet downstream customers and report suspected export-control violations. The policy follows US rules that took effect on November 19 restricting remote access to advanced AI chips by Chinese entities. Under the requirement, cloud providers must check the downstream computing users beyond their direct customers and provide verification records when asked. Nvidia CEO Jensen Huang told the Senate on December 3 that chipmakers can barely know who uses chips after several layers of access.

telegram · zaihuapd · Dec 18, 14:24

**「Context」** The U.S. Bureau of Industry and Security \(BIS\) introduced rules effective Nov. 19 that restrict Chinese entities from remotely accessing advanced AI chips, closing a loophole that allowed rentals through cloud providers. In response, Nvidia has begun requiring “neoclouds” — cloud companies that rent Nvidia GPUs to end users — to vet customers beyond the direct renter and report suspected export-control violations; CEO Jensen Huang has acknowledged the difficulty of tracking chip use through multiple layers.

**「Impact」** The requirement shifts part of the export-control enforcement burden onto cloud providers renting Nvidia chips, which must now vet downstream users and keep records subject to inspection.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/26/neoclouds-nvidia-china-ai.html">Nvidia chip buyers told to rule out Chinese renters to purchase GPUs</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/11/30/nvidia-tightens-export-controls-ahead-of-huang-s-congress-grilling">Nvidia tightens export controls ahead of Huang’s Congress grilling</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#NVIDIA`, `#AI chips`, `#cloud computing`, `#compliance`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nvidia Proposes Retaining Non-US Data Center Server Ownership and Sharing Revenue](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

Nvidia has proposed to cloud providers that it retain ownership of servers in data centers outside the U.S. and share the resulting revenue, Bloomberg reported citing informed sources. Under the proposed terms, cloud providers would make multi-year commitments to use Nvidia’s latest Vera Rubin 200 chips.

telegram · zaihuapd · Dec 18, 05:00

**「Background」** The reported terms are preliminary, and the revenue-sharing ratio would depend on prices cloud providers charge customers, typically per hour of rented GPU use.

**Tags**: `#Nvidia`, `#cloud computing`, `#AI chips`, `#business model`, `#data centers`

---

<a id="item-finance-news-2"></a>
### [Regulators find Zunjie V800 brake pedal defect; Jianghuai to recall](https://mp.weixin.qq.com/s/L7lIVlNex5k5okmwGEs-8A) ⭐️ 7.0/10

A joint Chinese government investigation found that a structural strength design flaw in the brake pedal caused the Zunjie V800 failure, and Jianghuai Automobile will initiate a recall as required by law.

telegram · zaihuapd · Dec 19, 01:10

**「Background」** The joint investigation follows earlier public reports of a brake pedal bracket fracture on the Zunjie V800, which Jianghuai Automobile said in October it was still testing.

**「Owners to receive free brake pedal replacement」** Jianghuai Automobile will notify affected Zunjie vehicle owners via its app, SMS, or phone and will replace the brake pedal assembly free of charge to remove the safety risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.donews.com/news/detail/1/6733410.html">江 淮 汽 车 回 应 尊 界 V 800 刹 车 踏 板 断裂：正在 调 查 和测试- DoNews</a></li>
<li><a href="https://www.samr.gov.cn/zw/zh/art/2026/art_c149d770cdfe410d8734b52ec7fcb5b3.html">安徽江淮汽车集团股份有限公司召回部分尊界汽车</a></li>
<li><a href="https://www.jac.com.cn/news/20261219/11743.html">安徽江淮汽车集团股份有限公司召回部分尊界汽车 —— JAC江淮集团官网</a></li>
<li><a href="https://news.qq.com/rain/a/20261219A061HJ00">三部门通报尊界V800刹车踏板事件：江淮汽车将实施召回</a></li>

</ul>
</details>

**Tags**: `#automotive safety`, `#product recall`, `#Jianghuai Automobile`, `#China regulation`, `#company event`

---