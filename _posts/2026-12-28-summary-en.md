---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 14 important content pieces were selected

---

**Technology News**
1. [Asahi Linux Progress Report 7.4](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Starts Early Mass Production of HBM4E with 8-Layer 32GB Version](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Says Its AI Has Proved Stronger Form of BSD Conjecture](#item-tech-news-3) ⭐️ 8.0/10
4. [Pulling Up the Ladder, Locking Down the Future](#item-tech-news-4) ⭐️ 7.0/10
5. [JSON Huang: an algorithm for parsing JSON on GPUs](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvidia&\#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023](#item-tech-news-6) ⭐️ 7.0/10
7. [40th Chaos Communication Congress Event Page and Livestreams](#item-tech-news-7) ⭐️ 7.0/10
8. [AI Debt Insurance Costs Hit Record as CoreWeave CDS Hits 1,400 bps](#item-tech-news-8) ⭐️ 7.0/10
9. [Simon Willison Highlights Armin Ronacher&\#x27;s Agentic Engineering Review](#item-tech-news-9) ⭐️ 7.0/10
10. [Google Antigravity Opens Cloud Deployment to All Users](#item-tech-news-10) ⭐️ 7.0/10
11. [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini](#item-tech-news-11) ⭐️ 7.0/10
12. [Japan Allows Driverless Vehicles Without Manual Controls from Dec 27](#item-tech-news-12) ⭐️ 7.0/10

**Financial News**
1. [Trump declines to sign semiconductor export control law; it takes effect Jan. 1, 2027](#item-finance-news-1) ⭐️ 10.0/10
2. [China industrial profits rise 14.8% in first 11 months of 2026; electronics profits up 103.1%](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux Progress Report 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux&\#x27;s Progress Report 7.4 details reverse-engineering advancements for Apple Silicon hardware. The report includes a deep technical breakdown of the trackpad&\#x27;s Taptic Engine, describing it as a tiny spring-loaded weight moved by electromagnetic induction that can create precise wavefronts through timed vibrations. It also covers audio subsystem improvements, including a section on &\#x27;sample rate shenanigans&\#x27; that required detailed reverse-engineering knowledge. These developments matter for Linux users on M1 and M2 Macs seeking improved haptic feedback and audio support, and the report continues Asahi Linux&\#x27;s pattern of detailed hardware documentation.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is a community project that ports Linux to Apple Silicon Macs, which requires reverse-engineering Apple&\#x27;s proprietary hardware and upstreaming drivers to the mainline kernel. The project publishes periodic progress reports tied to kernel releases; the current report follows Linux 7.4 after a long 6.x series and earlier reports such as Linux 7.0, documenting ongoing hardware support work.

**「Impact」** The report gives Linux developers concrete reverse-engineering details for Apple trackpad haptics and audio subsystems, potentially enabling future kernel driver improvements.

**「Community Discussion」** Community reaction is largely positive, with praise for the depth of reverse-engineering detail, but some users note they are waiting for Touch ID support before installing. One commenter questions whether other Linux-on-ARM-Mac projects outperform Asahi on newer hardware and LLM use, while another contrasts it with &\#x27;vibe coded&\#x27; alternatives.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://ideaverse.ai/blog/asahi-linux-progress-report-linux-7-0-and-installer-automation-mofqwmb4">Asahi Linux Progress Report : Linux 7.0 and Installer... | Ideaverse AI</a></li>

</ul>
</details>

**Tags**: `#asahi-linux`, `#apple-silicon`, `#linux`, `#reverse-engineering`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Starts Early Mass Production of HBM4E with 8-Layer 32GB Version](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix announced on December 27 that it has completed development of its next-generation AI DRAM, HBM4E, and started mass production earlier than originally planned. The initial production run is an 8-layer 32 GB version, built by vertically stacking eight 32 Gb DRAM dies. It uses a sixth-generation 10nm-class DRAM process, a 12nm base die, and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and energy efficiency improved by more than 20% compared with the previous-generation HBM4. The company had already begun sampling a 12-layer 48 GB version in June. Bloomberg notes the move occurs amid intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** High Bandwidth Memory \(HBM\) stacks DRAM dies vertically and is widely used in AI accelerators and GPUs to provide much higher bandwidth than conventional memory. HBM4E is the next iteration after HBM4, with higher per-pin data rates and improved power efficiency. SK Hynix is one of the main suppliers of HBM for AI hardware, competing with Samsung Electronics and Micron.

**「Impact」** AI accelerator makers will be able to use SK Hynix&\#x27;s 32GB HBM4E stacks for upcoming systems needing higher memory bandwidth and better energy efficiency than HBM4.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI hardware`, `#memory`, `#semiconductor`

---

<a id="item-tech-news-3"></a>
### [OpenAI Says Its AI Has Proved Stronger Form of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI claims that its internal AI has produced a proof of a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize problems. The result has been posted on GitHub, six days after the AI had proposed a proof of a weaker form on December 19. Both proofs still require independent review and verification. According to the report, the model introduced two new mathematical theories, one of which alone spans four companion long papers. London mathematics professor Abhishek Saha said the work shows signs resembling recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer \(BSD\) conjecture is one of the seven Millennium Prize Problems established by the Clay Mathematics Institute; the stronger form OpenAI claims to have proved is the version eligible for the $1 million prize. The reported result concerns the BSD rank conjecture for all elliptic curves over the rational numbers and includes a Lean formalization, meaning the proof is machine-readable. Independent mathematician review is still required to confirm the claim.

**「Impact」** The result does not yet change the status of the BSD conjecture or mathematics because independent verification is still pending; if confirmed, it would be the first AI-generated proof of a Millennium Prize problem, and the released Lean formalization would let researchers check the reasoning directly.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>
<li><a href="https://ifai.io/en/news/openai-claims-ai-proves-bsd-conjecture">OpenAI says its AI proved the Millennium BSD conjecture · IFAI</a></li>
<li><a href="https://ifai.io/en/news/openai-claims-ai-proves-bsd-conjecture">OpenAI says its AI proved the Millennium BSD conjecture · IFAI</a></li>

</ul>
</details>

**Tags**: `#AI`, `#mathematics`, `#theorem proving`, `#OpenAI`, `#BSD conjecture`

---

<a id="item-tech-news-4"></a>
### [Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

The article argues that AI capabilities are becoming concentrated among a few corporations, restricting open research and societal access to advanced models. It draws on concerns such as mathematician Terence Tao using open models for math, with commenters warning that only employees of select American companies may be able to conduct research in the future. The piece also explores broader societal parallels, including how challenging unjust laws is necessary for progress. The author indicates that frontier models deserve to be in the public domain.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**「Background」** The article argues that major AI companies are &quot;pulling up the ladder&quot; by restricting access to advanced models under the guise of safety, which could limit competition and open research. A community comment highlights a post showing mathematician Terence Tao using an open model, illustrating the potential loss of accessible AI tools for independent researchers. The broader discussion contrasts the goal of equality with practical independence, such as the ability to switch between different LLM providers.

**「Impact」** Researchers outside a small number of American corporations could lose the ability to perform advanced research if access to frontier AI models remains restricted.

**「Community Discussion」** Commenters largely agree with the author&\#x27;s concern about restricted AI access and the parallel between unjust laws and technological control, while one commenter argues that independence—being able to switch models—is more realistic than equality. The author acknowledges cutting a section on why frontier models belong in the public domain and says he may write more later.

<details><summary>References</summary>
<ul>
<li><a href="https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/">Pulling Up the Ladder , Locking Down the Future · Josh Strange</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-source`, `#industry`, `#ethics`, `#research`

---

<a id="item-tech-news-5"></a>
### [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

A developer shared an algorithm called JSON Huang for GPU-accelerated JSON parsing along with an associated library named pleasant. The author has received requests for benchmarks against simdjson and is working locally to outperform simdjson in both raw throughput and energy efficiency, using GPU profiling to guide optimizations, though public benchmarks are not yet provided. Community members pointed to existing GPU JSON parsers such as cuJSON, which has an ASPLOS paper and public code, and StringZilla v6&\#x27;s SIMD CPU and GPU backends, arguing the approach overlaps with prior art. Several commenters noted that GPU parsing likely only pays off for large documents or batched workloads where the result remains on the GPU, after accounting for data transfer overhead. The discussion also highlights the algorithm as a clear explanation of prefix sum and its application to a monadic state machine.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** To understand a GPU JSON parser, it helps to know that sequential JSON parsing has dependencies that prevent straightforward parallelization; prefix-sum/scan operations are a common way to propagate parser state in parallel. Existing high-performance CPU JSON parsers like simdjson use SIMD and microparallel algorithms, while prior GPU work such as cuJSON, presented at ASPLOS 2025, introduces techniques to break key dependencies and balance parsing and querying costs.

**「Impact」** Developers evaluating GPU JSON parsing should treat this as an algorithm demonstration rather than a ready performance winner until benchmarks against simdjson, cuJSON, and StringZilla v6 include data transfer costs.

**「Community Discussion」** Commenters note the algorithm overlaps with existing GPU JSON parsers such as cuJSON and StringZilla v6, and several emphasize that GPU parsing only makes sense for large documents or batches when results remain on the GPU. At the same time, some readers praise the article&\#x27;s explanation of prefix sum and its application to a monadic state machine.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/a/azFfo0TFqEiImg_t">JSON Huang : как последовательные зависимости... | Дзен</a></li>
<li><a href="https://github.com/ashkanvg/cuJSON">GitHub - ashkanvg/ cuJSON : Parsing Large JSON Files in GPU</a></li>
<li><a href="https://deepwiki.com/simdjson/simdjson">simdjson / simdjson | DeepWiki</a></li>

</ul>
</details>

**Tags**: `#GPU`, `#JSON`, `#parsing`, `#performance`, `#data processing`

---

<a id="item-tech-news-6"></a>
### [Nvidia&\#x27;s AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia&\#x27;s AI chips now account for 6–9% of global extreme ultraviolet \(EUV\) lithography capacity, up from 1% in 2023, according to an Epoch AI data insight. The rapid increase reflects surging demand for AI infrastructure and makes Nvidia a significant consumer of the advanced manufacturing process needed for leading-edge chips. The shift points to concentration in AI hardware supply chains and potential bottlenecks as demand continues to grow.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「EUV lithography and AI chip production」** Extreme ultraviolet \(EUV\) lithography is the advanced patterning technology used to fabricate the smallest features on leading-edge logic and memory chips, and it is currently supplied primarily by ASML. Because EUV machines are extremely expensive and production volumes are limited, the share of global EUV capacity consumed by a single chip designer is a key indicator of its manufacturing footprint and potential supply chain bottlenecks. Nvidia&\#x27;s rapid increase from about 1% in 2023 to 6–9% reflects both the company&\#x27;s shift to large, EUV-intensive data-center GPUs and the broader expansion of AI accelerator production at TSMC.

**「Impact」** For AI infrastructure buyers and other leading-edge chip designers, Nvidia&\#x27;s jump to 6–9% of global EUV capacity concentrates more of a single bottleneck process in one customer, increasing exposure to capacity allocation disruptions and input risks such as the helium supply issues affecting EUV lithography.

**「Community Discussion」** Commenters debated the implications, noting that roughly half of EUV capacity is used for high-bandwidth memory destined for AI data centers and warning that dependence on a single Dutch EUV supplier is a vulnerability; others speculated about China eventually catching up and a future of abundant &\#x27;dark silicon.&\#x27;

<details><summary>References</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/afzaltoall_ai-semiconductors-supplychain-activity-7493642247998115840-a7IU">AI Supply Chain Bottleneck Threatens Future | Afzal Khan... | LinkedIn</a></li>
<li><a href="https://market-pulse.co/article/6403/nvidia-and-tsmc-face-hidden-helium-supply-risk-in-geopolitical-tinderbox">Nvidia and TSMC Face Hidden Helium Supply Risk in... | MarketPulse</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#EUV lithography`, `#AI chips`, `#semiconductor manufacturing`, `#supply chain`

---

<a id="item-tech-news-7"></a>
### [40th Chaos Communication Congress Event Page and Livestreams](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

The 40th Chaos Communication Congress \(40C3\) event page is live, providing hub access to the schedule, talk information, and direct livestreams under the theme &\#x27;Model Citizens&\#x27;. Livestreams are available at streaming.media.ccc.de/40c3/. The program includes a talk by Pizlo at 19:55 and sessions such as &\#x27;Routing ohne CPU&\#x27;, &\#x27;Fuzzing is not dead&\#x27;, and &\#x27;Formal verification in Lean&\#x27; mentioned in community discussion. Commenters noted that the NewPipe app supports CCC videos but its discovery interface lists events in random order, and one user felt the selection of interesting talks has become slimmer over the years. The congress continues to serve as a major recurring venue for security, hardware, and open-source software topics.

hackernews · sebastian\_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**「Background」** The Chaos Computer Club \(CCC\) hosts the annual Chaos Communication Congress, Europe&\#x27;s biggest hacker gathering, with past events drawing around 9,000 to 11,000 guests. The 40th Chaos Communication Congress \(40C3\) takes place in Hamburg on 27–30 December 2026, organized by the CCC and volunteers as a four-day conference on technology, society, and utopia.

**「Impact」** Remote participants can access all 40C3 talks via streaming.media.ccc.de/40c3/, while NewPipe users seeking CCC videos still contend with an unordered event list.

**「Community Discussion」** Commenters shared direct livestream links and highlighted upcoming talks, including a Pizlo session at 19:55 and presentations on routing without CPU, fuzzing, and Lean verification. One user asked NewPipe developers to improve CCC video discovery because events appear in random order, while another expressed that the selection of interesting talks has become slimmer.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club">Chaos Computer Club - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/">40 th Chaos Communication Congress Infos</a></li>

</ul>
</details>

**Tags**: `#conference`, `#security`, `#hardware`, `#open-source`, `#software-engineering`

---

<a id="item-tech-news-8"></a>
### [AI Debt Insurance Costs Hit Record as CoreWeave CDS Hits 1,400 bps](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

The Financial Times reports that credit default swap costs for AI-related debt have surged to a record level. Hacker News commenters highlighted CoreWeave&\#x27;s credit default swaps at roughly 1,400 basis points, describing the level as brutal. One commenter compared this to bank CDS peaks of a little over 400 basis points during the global financial crisis, suggesting AI sector distress may exceed that benchmark. The discussion reflects broader concern that markets are hedging against or betting on deterioration in AI-related credit.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**「Background」** Credit default swaps \(CDS\) are financial derivatives that act like insurance against a borrower defaulting on debt, with the spread measured in basis points reflecting perceived credit risk. A CDS level of 1,400 basis points, as cited for CoreWeave in the discussion, indicates severe distress compared with bank CDS levels that peaked around 400 basis points during the 2008 financial crisis. CoreWeave is a cloud provider focused on AI infrastructure that has used significant debt financing, making its debt costs a key indicator of investor sentiment toward AI sector risk.

**「Impact」** For AI infrastructure borrowers like CoreWeave, the jump in CDS pricing indicates sharply higher perceived default risk, which could raise their future borrowing costs or financing availability.

**「Community Discussion」** Commenters debated whether the surge reflects rational hedging or outright bets against AI, with several noting spillovers such as cyber insurance exclusions and comparisons to 2008 bank CDS levels.

**Tags**: `#AI`, `#credit default swaps`, `#CoreWeave`, `#technology finance`, `#risk`

---

<a id="item-tech-news-9"></a>
### [Simon Willison Highlights Armin Ronacher&\#x27;s Agentic Engineering Review](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison points to Armin Ronacher&\#x27;s end-of-year review of agentic engineering and what needs to come next, sharing Ronacher&\#x27;s concern that people who have opted out of this new world are among those most needed to guide it. Ronacher writes that many former colleagues believe he has &quot;lost the plot,&quot; but he continues because the technology will have a painful impact on Python, Rust, and JavaScript communities. He argues the open source and free software fight for liberal licenses was won, yet the view must now shift to an environment where large language models are trained on open information while doors close behind the first companies. Ronacher acknowledges that many communities see this change as a threat to their existence, but says much of it aligns with the values originally fought for. He wishes the people currently opting out of the conversation would join it because of moral challenges and a possible complete reconfiguration of labor.

rss · Simon Willison · Dec 27, 11:54

**「Background: Agentic Engineering and Armin Ronacher」** Armin Ronacher is the creator of Flask and Jinja and founder of Earendil, and he has daily experience running the open-source coding agent Pi at scale \(tool-1-2; tool-1-3\). Agentic engineering refers to the use of LLM-powered coding agents that can write and modify code; Ronacher notes that new agentic languages produce minimal, largely human-unreadable compiler output optimized for agents rather than people \(tool-1-1\). His long background in open-source software informs his perspective on how LLM training on open-source code may reshape communities and licensing.

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>
<li><a href="https://www.tmfnk.com/see/videos/state-of-agentic-coding-6-armin-ronacher-ben-vinegar/">State of Agentic Coding #6 with Armin Ronacher and Ben Vinegar</a></li>
<li><a href="https://www.vibeleaderboard.ai/vibe/armin-ronacher">Armin Ronacher | VibeLeaderboard</a></li>

</ul>
</details>

**Tags**: `#agentic engineering`, `#open source`, `#AI`, `#software engineering`, `#technology commentary`

---

<a id="item-tech-news-10"></a>
### [Google Antigravity Opens Cloud Deployment to All Users](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind&\#x27;s Antigravity now lets all users deploy AI-generated apps to Google Cloud directly from chat, according to Varun Mohan. Users describe an app in conversation, and the system automatically configures Cloud Run, Firestore, and Google login, then generates a shareable HTTPS link. Eligible Google AI Pro or Ultra individual accounts can host up to 10 apps for free without linking a credit card, and no local cloud tool setup is required.

telegram · zaihuapd · Dec 27, 03:00

**「Background」** Google DeepMind&\#x27;s Antigravity is an agent harness that lets Gemini 4 and Claude 5.5 models inspect projects, edit files, run commands, and check results in a browser. It recently passed 5 million weekly active users, and Google has described its production systems—Orchestrator, /swarm, and cloud Remote Agents—across Gemini 4 models. Cloud deployment builds on those remote-agent capabilities by letting users publish apps to Google Cloud without local tool configuration.

**「Impact」** Antigravity users can now publish shareable web apps without local cloud configuration, and qualifying Google AI Pro or Ultra subscribers get up to 10 free hosted applications.

<details><summary>References</summary>
<ul>
<li><a href="https://sobasically.ai/stories/google-details-antigravity-orchestrator-and-multi-agent-swarm/">Google details Antigravity Orchestrator and multi-agent swarm...</a></li>
<li><a href="https://neurohive.io/en/guides/google-antigravity-guide/">Google Antigravity Tutorial: How to Use It and What It Costs</a></li>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/google-ceo-sundar-pichai-replies-to-google-deepminds-director-engineering-varun-mohan-as-he-shares-antigravitys-5-million-milestone-says-i-will-be-enjoying-my-/articleshow/136525136.cms">Google CEO Sundar Pichai replies to Google DeepMind &#x27;s director...</a></li>

</ul>
</details>

**Tags**: `#Antigravity`, `#Google Cloud`, `#AI deployment`, `#Cloud Run`, `#AI coding tools`

---

<a id="item-tech-news-11"></a>
### [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind announced that it has begun deploying cryptanalysis safeguards for its latest Gemini models, Carbon and Neon, and will update its generative AI prohibited use policy to bar using the models to weaken widely used encryption. The company expects the safeguards to affect only a very small number of specific requests. Legitimate uses such as migrating code to post-quantum cryptography, security reviews, teaching, and mathematical proof generation will remain available. DeepMind notes that the safeguards may produce false rejections and is working to reduce false positives; the change follows a U.S. agency call on December 2 to accelerate migration to post-quantum cryptography.

telegram · zaihuapd · Dec 27, 16:20

**「Background」** Cryptanalysis safeguards restrict model outputs that could help break widely used encryption, while post-quantum cryptography involves algorithms designed to survive attacks from quantum computers. The U.S. government recently urged faster adoption of post-quantum standards. Google DeepMind&\#x27;s latest Gemini models, Carbon and Neon, are the first to receive these targeted protections.

**「Impact」** Developers using Gemini for legitimate security work such as post-quantum migration and security reviews should see minimal disruption, though occasional false rejections are possible.

**Tags**: `#AI safety`, `#cryptography`, `#Gemini`, `#post-quantum`, `#policy`

---

<a id="item-tech-news-12"></a>
### [Japan Allows Driverless Vehicles Without Manual Controls from Dec 27](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

Japan’s Ministry of Land, Infrastructure, Transport and Tourism announced on December 25 a revision of vehicle safety standards that, from December 27, exempts driverless vehicles without a driver’s seat from requirements for steering wheels, pedals, and mirrors. The exemption is limited to vehicles whose manual driving speed does not exceed 6 km/h, and the occupant protection exemption applies only to driverless cargo vehicles, while passenger cars and buses must still meet those standards. The revision also adopts UN Level 3 and Level 4 autonomous driving standards, requiring safety no lower than a capable and careful human driver. New vehicle types must comply from January 30, 2027, and continuing production models from September 1, 2028.

telegram · zaihuapd · Dec 28, 02:34

**「Regulatory context」** Japan&\#x27;s road transport vehicle safety standards have traditionally assumed a human driver and required manual controls such as steering wheels, pedals, and mirrors. The December 2025 amendment creates an exemption for vehicles without a driver&\#x27;s seat, limited to those with manual driving speed of 6 km/h or less, and adopts UN Level 3/4 automated driving safety standards that require the system to be at least as safe as a competent and careful human driver.

**「Impact」** From December 27, developers can field driverless vehicles without steering wheels, pedals, or mirrors only when manual speed is capped at 6 km/h, and the occupant-protection exemption applies only to cargo vehicles; passenger cars and buses must still meet those standards, while newly introduced models must comply with UN Level 3/4 standards from January 30, 2027, and continued-production models from September 1, 2028.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mlit.go.jp/pubcom/02/kekka/pubcomk111_.html">mlit.go.jp/pubcom/02/kekka/pubcomk111_.html</a></li>

</ul>
</details>

**Tags**: `#autonomous-vehicles`, `#regulation`, `#vehicle-safety`, `#Japan`, `#policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump declines to sign semiconductor export control law; it takes effect Jan. 1, 2027](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 10.0/10

President Trump declined to sign the 2026 Export Control Modernization Act but did not veto it, so the measure becomes law on Jan. 1, 2027. It imposes sweeping semiconductor export restrictions, including bans on advanced AI chips like Nvidia&\#x27;s Blackwell-level products for China and controls on remote cloud access.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** Previously, U.S. chip restrictions on China relied on Commerce Department administrative rules that the president could adjust; the new law writes specific performance thresholds into statute and requires congressional action to loosen them.

**「Impact」** The law directly affects advanced chip suppliers such as Nvidia and semiconductor equipment makers like ASML, and extends controls to remote cloud access to U.S.-controlled AI chips and unauthorized model distillation.

**Tags**: `#semiconductor export controls`, `#US-China trade`, `#AI chips`, `#Nvidia`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [China industrial profits rise 14.8% in first 11 months of 2026; electronics profits up 103.1%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

China’s National Bureau of Statistics reported that industrial profits in the first 11 months of 2026 rose 14.8% year on year to 7.45 trillion yuan \(about $1.12 trillion\), with electronic equipment manufacturers’ profits up 103.1%.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The statistics agency attributed the growth to sustained demand for artificial-intelligence-related equipment.

**Tags**: `#industrial profits`, `#China economy`, `#electronics`, `#AI demand`, `#economic data`

---