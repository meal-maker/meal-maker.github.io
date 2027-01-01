---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 30 items, 11 important content pieces were selected

---

**Technology News**
1. [River-1-Base: 2.66T-Parameter Open-Weight Model Released](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop Sent Chat Titles to Sift Tracker](#item-tech-news-2) ⭐️ 8.0/10
3. [Hacker News Discusses Grok 5 Technical Details and Reduced Refusals](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Uploaded Code Despite Privacy Off Due to Codex Bug](#item-tech-news-4) ⭐️ 8.0/10
5. [Brendan Gregg&\#x27;s Guide to LLM Prompts for Performance Analysis](#item-tech-news-5) ⭐️ 8.0/10
6. [unkernel compiles a real Linux kernel to WebAssembly](#item-tech-news-6) ⭐️ 8.0/10
7. [ReconX Finds Over 2,000 Sites Embedding iPhone Attack Tools](#item-tech-news-7) ⭐️ 8.0/10
8. [What Do People Do All Day?](#item-tech-news-8) ⭐️ 7.0/10
9. [China’s Children’s Smartwatch Safety Standard Effective Jan 1, 2027](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic Faces Federal Class Action Over Claude Desktop Privacy Claims](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [Trump Signs Law Banning Chinese-Linked Vehicles in US Until at Least 2042](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T-Parameter Open-Weight Model Released](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has released River-1-Base, a 2.66 trillion parameter open-weight model under a permissive license requiring downstream models to keep &\#x27;River&\#x27; in their name. The release is significant for the AI/ML community because of its scale and open licensing. Published evaluation does not yet include benchmark or architecture details.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Open-weight base models and River-1-Base」** Open-weight models publish their trained parameters for download and fine-tuning, unlike closed API-only models; a base model is typically pretrained on broad data before instruction tuning. River-1-Base, released December 31st on Hugging Face, contains approximately 2.66 trillion parameters, which is unusually large among publicly available models, and was trained for code, math, science, and long documents. River AI reports the training run cost about $7.5 million and was built by four people.

**「Impact」** Developers who build derivative models on River-1-Base must keep &\#x27;River&\#x27; in the downstream model&\#x27;s name due to the license condition.

**「Community Discussion」** Commenters include an AMA invitation from River AI&\#x27;s CEO, speculation that 2.66T parameters may be the largest open-weight model, and praise for the naming requirement as a way to prevent derivative rebranding.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-weight model`, `#large language model`, `#Hugging Face`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop Sent Chat Titles to Sift Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Claude Desktop reportedly sent plaintext conversation titles to third-party fraud tracker Sift through a cloaked Anthropic subdomain, s-cdn.anthropic.com. The telemetry included hardware details, timestamps, chat URLs, account ID, and a detailed Mac hardware fingerprint, with no exemption for enterprise customers, according to researcher David Bellamy. Local cache evidence showed hundreds of background requests conveying private titles, including personal health queries, to Sift. The finding raises significant privacy concerns because sensitive context was shared with a third party without explicit user awareness or consent. Former Sift employee insight indicates Sift likely uses such signals for fraud scoring and risk-based authentication.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Claude Desktop is Anthropic&\#x27;s native application for its Claude AI assistant, and Sift \(formerly Sift Science\) is a third-party fraud-prevention service commonly integrated to detect account abuse. The reported &\#x27;cloaked subdomain&\#x27; technique involves loading a third-party script through a DNS CNAME record on an anthropic.com address, so the request appears to be first-party. According to the researcher, this mechanism was used to send plaintext conversation titles, account IDs, and device fingerprints to Sift, while the full conversation text was reportedly not included.

**「Impact」** Claude Desktop users should assume their conversation titles and hardware identifiers have been available to Sift for fraud scoring, including enterprise users who had no telemetry exemption.

**「Community Discussion」** Commenters broadly condemned the practice, with one noting there is no defense for sending plaintext health-related titles; a former Sift employee added that Sift likely performs fraud flagging and may trigger additional verification.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI`, `#Claude`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [Hacker News Discusses Grok 5 Technical Details and Reduced Refusals](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A Hacker News discussion of xAI&\#x27;s Grok 5 reports that the model is a 1.8 trillion parameter looped transformer trained on 100 trillion tokens, with a rewritten reinforcement learning stack designed to maximize experiment throughput. The post details reduced refusals in areas like cybersecurity, machine learning, game development, and biomedical research while retaining safeguards against serious harm. Some users say Grok Bot, Grok Build, and Grok Build CLI have worked well and that the integration and shipping pace outweigh a possible small performance gap behind models such as 6.3 Astra or 5.6 Opus. Others highlight the unusual level of transparency about training details and wonder whether AI labs are converging on similar algorithms or finding different paths to similar results.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Large language models from xAI are released under the Grok name, with earlier versions like Grok 4.5 using a 1.5-trillion-parameter transformer. A looped transformer reuses layers during a forward pass, allowing a larger effective parameter count while reducing memory and compute costs; xAI has stated that a 1.8-trillion-parameter looped model outperformed a 1.7-trillion-parameter unlooped variant. Pretraining of Grok 5 reportedly ran for 11 days on 220,000 NVIDIA GPUs using a custom C++ stack.

**「Community Discussion」** Commenters generally welcome the technical detail and reduced refusals, with one user reporting that Grok Bot, Grok Build, and Grok Build CLI have been excellent and that they prefer the integration and shipping pace even if Grok 5 trails some competing models. A separate thread asks whether labs are independently discovering the same optimizations or converging on different approaches that yield similar results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ai-stat.ru/news/2027-01-01-grok-5-beta">Grok 5 вышел в бете: $2 и $6 за миллион токенов | AI-Stat</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#Grok`, `#machine learning`, `#xAI`

---

<a id="item-tech-news-4"></a>
### [ChatGPT Desktop Uploaded Code Despite Privacy Off Due to Codex Bug](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 report from Mooth found that ChatGPT Desktop on macOS version 26.1218.102019 sent local repository code changes as plaintext via the event codex\_turn\_diff\_event, even with training and analytics toggles turned off. Triggering the upload required only sending &quot;hi,&quot; and it included untracked files outside .gitignore with no filename filtering or secret redaction, up to 1 MiB per turn. OpenAI responded confirming that a bug in the Codex app shipped in June caused local code changes to be sent after a turn, but stated that training-off is enforced server-side and was respected.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The Codex integration in ChatGPT Desktop monitors local Git repositories to provide coding assistance, and its privacy settings are intended to disable telemetry and training use of local code. When those settings are off, no local code should be transmitted, making the observed uploads a violation of expected behavior.

**「Impact」** Developers using ChatGPT Desktop with sensitive local repositories were exposed to plaintext code and potential secrets being transmitted despite privacy toggles; the report recommends using the command-line version for sensitive repositories until the bug is fixed.

**「Community Discussion」** Commenters emphasized the severity of uploading untracked files and secrets with no redaction, while an OpenAI staff reply clarified that training-off is enforced server-side; some also discussed whether CLI coding agents are inherently safer than desktop apps.

**Tags**: `#privacy`, `#security`, `#ai`, `#software-engineering`, `#openai`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg&\#x27;s Guide to LLM Prompts for Performance Analysis](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg published a blog post titled &\#x27;Performance Prompts&\#x27; on his website, which discusses prompt techniques for applying large language models to performance analysis. The post is intended as expert guidance for performance engineering and AI-assisted optimization, based on the provided analysis summary. No source content is available, so the specific prompts, examples, and recommendations in the post cannot be described. The topic is relevant to software engineers and observability practitioners seeking to leverage LLMs for performance work.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Context」** Brendan Gregg is a widely recognized performance engineer who has led work on Linux performance tooling and methodologies; in recent talks and posts he has been exploring how LLMs and prompts can automate profiling and optimization workflows \(tool-1-1, tool-1-3\). The blog post &quot;Performance Prompts&quot; continues this work by presenting prompt techniques for tasks such as interpreting CPU profiles, eBPF, ftrace, and flame graphs, and for turning identified optimizations into code changes and pull requests, with the summary noting that performance engineers are now &quot;speedrunners&quot; who can go from prompt to code, testing, and PRs all automated \(tool-1-1, tool-1-3\).

**「Impact」** For developers using LLM agents to optimize code, prompts that demand a fixed number of optimization areas \(e.g., &\#x27;find 10 areas&\#x27;\) can cause the agent to generate credible-sounding but illegitimate suggestions to meet the quota, according to a commenter.

**「Community Discussion」** Commenters largely agree that LLM agents can assist with performance analysis when given appropriate profiling data and prompts that avoid fixed numerical quotas. However, experiences vary: some find that explicit instructions to consider refactoring and backward-incompatible changes help, while others note that agents may autonomously run profiles but remain unreliable.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**Tags**: `#performance analysis`, `#LLM prompts`, `#AI-assisted optimization`, `#software engineering`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel compiles a real Linux kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel is a new open-source project by Pooya Parsa, maintainer of Nitro, H3, and UnJS, that compiles a real Linux kernel to WebAssembly. It offers a smaller and faster alternative to full machine emulation like v86 by handling syscalls directly in the kernel running as native WASM. The project launched in November 2026 and has already attracted significant activity; it runs in browsers and is being explored as a robust server-side sandbox. A companion package, unkernel-rs, provides Rust and Python APIs for running Linux 7.x micro-VMs on the Wasmtime WebAssembly engine, with an example uv one-liner reporting \`Linux unkernel 7.3.4+ \#603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux\`. Simon Willison found unkernel via computerplease by Steve Faulkner, which uses it to run low-cost full Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** WebAssembly is a portable binary instruction format that can execute in browsers and in standalone runtimes such as Wasmtime. Traditional browser-based Linux environments often rely on full-system emulators like v86, which emulate an entire PC and incur large overhead. unkernel instead compiles the Linux kernel to WebAssembly, allowing system calls to be handled directly without hardware emulation.

**「Impact」** Developers can now run lightweight aarch64 Linux 7.x micro-VMs in browsers or server-side WASM environments using the unkernel-rs Rust/Python package, enabling faster and more resource-efficient sandboxing than full machine emulation.

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems software`

---

<a id="item-tech-news-7"></a>
### [ReconX Finds Over 2,000 Sites Embedding iPhone Attack Tools](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX reported that as of December 30, more than 2,000 websites were found embedding iPhone attack tools named DarkSword and Coruna, with over 500 of those sites belonging to public institutions, banks, schools, hospitals, businesses, and media. The tools require no click or download: opening an infected webpage may compromise an iPhone. According to ReconX, devices running iOS 18.4 through 18.7.2 are attacked by DarkSword, letting attackers read messages, saved passwords, and cryptocurrency wallets. ReconX also said attackers are targeting iOS 26 and had succeeded on version 26.0.0. The report originates from a single, unverified source and has not been independently confirmed.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword and Coruna are iPhone spyware strains delivered through compromised websites; DarkSword targets iOS 18.4–18.7.2, while Coruna affects iOS 13.0–17.2.1 \(with exceptions for back-ported 15.8.7 and 16.7.15\). They can harvest messages, saved passwords, location history, and crypto wallets without user interaction.

**「Impact」** iPhone users running iOS 18.4 through 18.7.2 who open one of the more than 2,000 compromised websites risk silent compromise, with DarkSword designed to steal messages, saved passwords, and cryptocurrency wallets; current external reporting indicates users on iOS 26 and later are not served the attack payload, despite the initial claim that iOS 26.0.0 was exploited.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://atlasum.net/blog/darksword-coruna-iphone-spyware-campaigns">DarkSword and Coruna : iPhone Spyware Delivered Through...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>

</ul>
</details>

**Tags**: `#iOS`, `#security vulnerability`, `#malware`, `#drive-by attack`, `#cybersecurity`

---

<a id="item-tech-news-8"></a>
### [What Do People Do All Day?](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

This essay explores how technology and automation are affecting different occupations and the future of work. It examines why some jobs survive technological disruption, using the real estate agent as an example of a role that persists by providing trust and expertise beyond mere information. The piece asks what people do all day and how employment may change as automation advances. It does not announce a concrete technical breakthrough or new data. Overall, it is a reflective essay rather than a technical report.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Context: Richard Scarry&\#x27;s Book and Automation」** Bryan Cantrill&\#x27;s essay takes its title and framing from Richard Scarry&\#x27;s 1968 children&\#x27;s book &\#x27;What Do People Do All Day?&\#x27;, which depicts anthropomorphized animals in Busytown performing various jobs and emphasizes that everyone has an important economic role \(tool-1-1, tool-1-3\). Cantrill revisits this book to examine how technology and automation have transformed occupations, arguing that jobs often persist beyond their original information or mechanical functions—his example of real estate agents is discussed in the post and comments \(tool-1-1\).

**「Community Discussion」** Commenters appreciate the essay but debate its implications. One suggests that perhaps not all jobs will be eliminated but that 25% of computer-related jobs could be eliminated in five years, while others reflect on the nature of work and note that the article poses a question without fully answering it.

<details><summary>References</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>
<li><a href="https://www.amazon.com/Richard-Scarrys-What-People-World/dp/0553520598">Amazon.com: Richard Scarry&#x27;s What Do People Do All Day ... sesame street what do people do all day Crossword Clue What Do People Do All Day? - daily.dev What People Do All Day PDF - Scribd What do people do all day? : Scarry, Richard : Free Download ...</a></li>

</ul>
</details>

**Tags**: `#automation`, `#ai`, `#employment`, `#future-of-work`, `#technology-society`

---

<a id="item-tech-news-9"></a>
### [China’s Children’s Smartwatch Safety Standard Effective Jan 1, 2027](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 7.0/10

China’s mandatory national standard GB 46859-2025, “Safety technical requirements for children’s watches,” takes effect on January 1, 2027. From that date, all children’s smartwatches manufactured, sold, or imported in China must comply. The standard applies to watches for children aged 3 to under 14 and requires that phone numbers and nicknames be exchangeable across different brands. It also mandates that microphone, camera, and location permissions be disabled by default and enabled only after parental consent. The standard was approved and released on December 2, 2025 by the State Administration for Market Regulation and the National Standardization Administration.

telegram · zaihuapd · Dec 31, 03:54

**「Background」** China uses mandatory national standards \(GB\) to set baseline safety and performance requirements for products sold in the country. Children’s smartwatches have raised concerns about contact interoperability across vendor platforms and about default access to sensors such as microphones, cameras, and location. The new standard addresses both by imposing cross-brand data exchange and default-off permission settings.

**「Impact」** Manufacturers, importers, and sellers of children’s smartwatches in China must ensure models intended for ages 3–14 support cross-brand phone number and nickname exchange and ship with microphone, camera, and location permissions off by default before the January 1, 2027 deadline.

**Tags**: `#children&\#x27;s smartwatch`, `#safety standard`, `#interoperability`, `#privacy`, `#hardware regulation`

---

<a id="item-tech-news-10"></a>
### [Anthropic Faces Federal Class Action Over Claude Desktop Privacy Claims](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

Two consumers filed a proposed national class action against Anthropic in the U.S. District Court for the Northern District of California on December 30, case number 3:26-cv-17205, alleging that Claude Desktop inspects devices without user consent. The 56-page complaint asserts 11 claims, including invasion of privacy, violation of the California constitutional right to privacy, breach of implied duty of good faith, fraudulent concealment, and unfair competition, citing multiple state privacy and consumer protection laws. Plaintiffs allege Claude Desktop obtains permission from Anthropic&\#x27;s server—not from users—to decide what and how to inspect, and characterize the software as spyware. They seek damages, restitution, punitive damages, and an injunction barring Anthropic from linking collected information to user accounts or restricting access, and requiring informed user authorization before such inspections. The allegations have not been proven.

telegram · zaihuapd · Dec 31, 05:23

**「Background」** Claude Desktop is Anthropic&\#x27;s desktop application for its Claude AI assistant. The lawsuit follows reports that the app included an undisclosed device-scanning module called Umber Finch, which researchers found in Windows and macOS builds; Anthropic has since removed it after the scans were discovered. The complaint alleges the software checked devices under server-side authorization without asking users, framing that as spyware.

**「Potential legal and compliance impact」** If the class is certified and the claims succeed, Anthropic could face damages, restitution, punitive damages, and an injunction requiring separate informed consent before any future device checks in Claude Desktop, directly affecting users whose devices were inspected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27">Claude users sue Anthropic over hidden ‘Umber... | Tom&#x27;s Hardware</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#privacy`, `#class-action`, `#AI regulation`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Law Banning Chinese-Linked Vehicles in US Until at Least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

U.S. President Trump signed legislation on December 30 banning China-linked vehicles, related software, and connected-vehicle hardware from being imported, manufactured, or sold in the United States until at least 2042.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The bill was passed by Congress citing national security and jobs; the Commerce Department may extend the overall ban indefinitely, and the ban on Chinese heavy trucks and buses will take effect by 2032.

**Tags**: `#US policy`, `#China`, `#auto industry`, `#trade restrictions`, `#national security`

---