---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 32 items, 13 important content pieces were selected

---

**Technology News**
1. [NIST Publishes Post-Quantum Cryptography Transition Guidance with Deprecation Timelines](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird releases first Windows alpha](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen Releases Qwen-Image-3.5 for Generation and Editing](#item-tech-news-3) ⭐️ 8.0/10
4. [Down the USB-C rabbit hole](#item-tech-news-4) ⭐️ 7.0/10
5. [Fingerprinting Terminal Emulators via Escape Sequences](#item-tech-news-5) ⭐️ 7.0/10
6. [Holiday Website Shutdowns Expose Security Incidents and Bot Attacks](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model with 20-Hour Factory Operation](#item-tech-news-7) ⭐️ 7.0/10
8. [China&\#x27;s First Mandatory L2 Assisted Driving Standard Takes Effect 2027](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX Allegedly Used Anthropic Models to Train Grok, Then Access Was Cut](#item-tech-news-9) ⭐️ 7.0/10
10. [Open-Source UEFI Tool Unlocks Disabled RTX 40 GPU Cores](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [China Regulator Bans Food Delivery Platforms From Forcing Merchants and Riders to Pay Subsidy Costs](#item-finance-news-1) ⭐️ 8.0/10
2. [Chinese Regulators Conduct On-Site Payment-Term Inspections at BYD, Seres and Other Auto and Battery Firms](#item-finance-news-2) ⭐️ 7.0/10
3. [Samsung reported to secure ~30% mobile DRAM price hike from Apple; Q1 mobile DRAM prices reported up to 21% QoQ](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST Publishes Post-Quantum Cryptography Transition Guidance with Deprecation Timelines](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST has published cryptographic algorithm transition guidance that sets concrete deprecation timelines for moving away from current public-key algorithms toward post-quantum cryptography. A Telegram snippet included in the item reports that five US government agencies issued a joint statement on December 30 urging accelerated migration, and NIST updated its guidance the same day to deprecate elliptic-curve algorithms smaller than 384 bits immediately, with a ban after December 31, 2027. Community discussion additionally cites December 31, 2028 as the date after which RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated. Practitioners are asking which algorithms to use now for SSH keys and JWTs, and some speculate that the urgency may stem from classical cryptanalytic advances rather than quantum computers.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「NIST transition timelines」** The NIST Cryptographic Algorithm Transitions project publishes phased deprecation and disallowance deadlines for public-key algorithms vulnerable to quantum computing. On its transition timelines page, NIST states that after December 31, 2028 other quantum-vulnerable public-key algorithms such as RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated. This guidance is part of broader U.S. government efforts to move to post-quantum cryptography.

**「Migration deadlines」** Organizations using RSA or elliptic-curve cryptography must begin transitioning to post-quantum algorithms now: NIST has deprecated elliptic-curve algorithms smaller than P-384 immediately and will prohibit them after December 31, 2027, while RSA and elliptic-curve cryptography on P-384 or larger curves become deprecated after December 31, 2028.

**「Community Discussion」** Commenters expressed concern about the current administration&\#x27;s handling of the transition, debated whether the deprecation timelines are too long or too short, and asked for practical guidance on choosing algorithms for SSH keys and JWTs. One commenter speculated that the announced break may be a classical attack rather than a quantum-computer breakthrough, while another predicted a more concrete announcement in mid-January.

<details><summary>References</summary>
<ul>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li>Cryptographic Algorithm Transitions | CSRC | CSRC</li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#NIST`, `#cybersecurity`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird releases first Windows alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, the independent browser engine, has released its first Windows alpha, expanding platform support beyond macOS and Linux. This milestone brings its non-Chromium architecture, embedding-friendly APIs, small runtime, and permissive license to Windows developers. Early testers report generally fast performance and immediate memory reclamation after tab closes, though some canvas and WebAssembly workloads remain slightly slower than Chrome. The alpha is intended for testing and is not yet production-ready.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an independent browser engine written from scratch and backed by a 501\(c\)\(3\) non-profit, rather than being a fork of Chromium, Gecko, or WebKit. Its first alpha release was announced on November 23, and the project states that alpha builds are now available for Windows, macOS, and Linux.

**「Impact」** Windows developers now have an alpha-quality, non-Chromium embeddable engine to test, though it is not yet production-ready.

**「Community Discussion」** Early testers praise fast performance and immediate memory reclamation, reporting 112 MB empty, about 1.5 GB with heavy sites, and a drop to 180 MB after closing tabs. Some note that canvas and WebAssembly workloads are slightly slower than Chrome, while embedding potential and the lack of user monetization are seen as promising; uBlock Origin can be loaded via the Firefox-signed XPI.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://dev.to/joho_todai/ladybird-releases-first-alpha-of-its-independent-browser-engine-with-no-chromium-or-gecko-49gc">Ladybird Releases First Alpha of Its Independent Browser Engine ...</a></li>

</ul>
</details>

**Tags**: `#browser-engine`, `#open-source`, `#windows`, `#web-platform`, `#embedding`

---

<a id="item-tech-news-3"></a>
### [Qwen Releases Qwen-Image-3.5 for Generation and Editing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 8.0/10

On December 30, Qwen released Qwen-Image-3.5, an image generation and editing model that supports text-to-image, image-to-image, and multi-turn editing. The model maintains pixel-level consistency through more than 100 rounds of editing, can reference up to 10 images, natively outputs RGBA transparent images, and renders text in dozens of languages. Pricing is $0.008 per input image for both 1K and 2K resolutions. Output images cost $0.012 each at 1K resolution and $0.024 each at 2K resolution.

telegram · zaihuapd · Dec 30, 09:56

**「Qwen-Image Model Context」** Qwen is Alibaba Cloud&\#x27;s series of large language and multimodal models, with Qwen-Image being its image generation and editing model family. Qwen-Image-3.5 is described in Alibaba Cloud documentation as a unified model for text-to-image and image-to-image workflows, offering faster inference and improved visual consistency compared with its predecessor. It supports combining up to 10 reference images in a single request, alongside flexible input options for people, products, backgrounds, and styles.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>
<li><a href="https://docs.qwencloud.com/models/qwen-image-3-5">qwen-image-3.5 - QwenCloud</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#image generation`, `#image editing`, `#AI model`, `#multilingual`

---

<a id="item-tech-news-4"></a>
### [Down the USB-C rabbit hole](https://chuck.is/usb-c/) ⭐️ 7.0/10

This article from chuck.is explores USB-C standards and the common interoperability pitfalls that arise from the proliferation of cables and devices conforming to different subsets of the specification. It details how physical port compatibility no longer guarantees functional compatibility, leading to silent failures in charging, data transfer, and video output. Key technical issues include the need for proper pull-down resistors to signal device presence to USB Power Delivery chargers, and many inexpensive devices omit these, causing them not to charge from compliant PD chargers. The piece also highlights diagnostic tools such as whatcable for macOS and usbeehive/usbee for Linux/GNOME that can report cable capabilities after connection.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Background」** USB-C is a physical connector standard intended to unify charging and data ports, but it does not guarantee a single set of capabilities: cables and ports can differ in supported USB data speeds, alternate modes such as DisplayPort or Thunderbolt, and USB Power Delivery power profiles. Many users also misunderstand these differences, assuming that any USB-C cable or port will support the same features. This gap between the uniform connector shape and actual hardware capabilities underlies the interoperability pitfalls explored in the source article and mentioned in the community comments.

**「Impact」** For hardware engineers and end users, the practical consequence is that cable or device non-compliance often produces silent failures, requiring explicit verification with tools or carrying a USB-A to USB-C cable for legacy-charging devices.

**「Community Discussion」** Commenters are divided: some value USB-C unification and the EU&\#x27;s standardization push, while others criticize the hidden complexity and silent incompatibilities. Practical workarounds include charging noncompliant devices from USB-A ports and using whatcable or usbeehive to inspect cable capabilities, and one user requests a public compliance registry for part numbers.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/a/azVXV7BAfWb5Y4t1">Унификация разъёма USB - C не устраняет различия между... | Дзен</a></li>
<li><a href="https://www.slashgear.com/2065258/usbc-myths-that-you-need-to-stop-believing/">5 USB - C Myths That You Need To Stop Believing</a></li>

</ul>
</details>

**Tags**: `#usb-c`, `#hardware`, `#standards`, `#power-delivery`, `#debugging`

---

<a id="item-tech-news-5"></a>
### [Fingerprinting Terminal Emulators via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress \(40C3\) examines how terminal emulators can be fingerprinted by sending carefully crafted escape sequences. The presentation demonstrates that seemingly innocuous terminal settings such as Term=xterm-256color can expose identifying details about the user&\#x27;s software and environment. The technique reveals privacy and identification risks because terminal emulators respond to queries with measurable differences in behavior. The talk highlights that these responses can distinguish among terminal emulator versions and configurations without explicit consent. This exposes a privacy surface in command-line and TUI applications that is often overlooked.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators render command-line output and interpret ANSI escape sequences, which can query device status, cursor position, and color capabilities; the environment variable TERM, such as xterm-256color, declares terminal type and supported features. At the 40th Chaos Communication Congress \(40c3\), Ryan Castellucci presented a talk examining how crafted escape sequences can reveal identifiable implementation details and timing behavior of terminal emulators.

**「Impact」** Terminal emulator users can be fingerprinted when handling untrusted escape sequences, potentially allowing tracking or identification across sessions.

**「Community Discussion」** Commenters discuss alternative terminal identification methods, such as Unicode width measurement and cursor position response latency, and note legitimate uses like font detection for ASCII art rendering. Some argue that avoiding a traditional terminal emulator eliminates the leak, while others question the reliability and privacy implications of automatic detection heuristics.

<details><summary>References</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape-sequences`

---

<a id="item-tech-news-6"></a>
### [Holiday Website Shutdowns Expose Security Incidents and Bot Attacks](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

A list of websites closed for the holidays prompted reports of significant holiday-period outages and security incidents. DigitalOcean&\#x27;s Paperspace platform has been voluntarily offline since December 22, even for subscription customers, with console and API access disabled while the company investigates &\#x27;suspicious activity.&\#x27; Hanseatic Bank Germany&\#x27;s online banking has been down since December 21, initially attributed to maintenance, but the bank disclosed a cyber incident nine days later. Commenters also noted that Australian government websites are favoring security over availability, and that AI bot attacks targeting small websites for API endpoint and form vulnerabilities began around 10 a.m. PST on December 25 and have not stopped.

hackernews · hubraumhugo · Dec 30, 10:37 · [Discussion](https://news.ycombinator.com/item?id=51117176)

**「Background」** The item links to a community-compiled list of websites that are temporarily closed for holidays; the site notes the list began with precautionary shutdown announcements and expanded through suggestions. The Hacker News discussion adds context about longer, security-related platform outages, such as DigitalOcean Paperspace being offline since December 22 due to &\#x27;suspicious activity&\#x27; and Hanseatic Bank initially framing a cyber incident as maintenance. This context helps explain why holiday closures can be both routine and security-driven.

**「Impact」** DigitalOcean Paperspace subscription customers have lost platform access since December 22, and Hanseatic Bank online banking clients were without service for over nine days before learning of a cyber incident.

**「Community Discussion」** Commenters are concerned about prolonged shutdowns without transparent explanations, such as DigitalOcean Paperspace&\#x27;s eight-day offline period and Hanseatic Bank&\#x27;s delayed cyber incident disclosure. Some support prioritizing security over availability, while one user reports ongoing AI bot attacks originating from multiple countries and predicts websites may begin matching uptime to business hours.

<details><summary>References</summary>
<ul>
<li><a href="https://www.adriankrebs.ch/blog/holiday-shutdowns/">A list of websites that are closed for the holidays</a></li>

</ul>
</details>

**Tags**: `#tech industry`, `#security`, `#outages`, `#holiday shutdowns`, `#AI bot attacks`

---

<a id="item-tech-news-7"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model with 20-Hour Factory Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied AI model it claims is China&\#x27;s first &quot;out-of-the-box&quot; model for real scenarios. In evaluations across 48 open tasks, it achieved 78.1% average task progress and 54.2% success rate. At a Xiaomi car factory material-box dismantling station, the model drove two robots for 20 hours of continuous autonomous operation and folded 3,294 boxes. Xiaomi says the model reaches the previous generation&\#x27;s full-data performance using only one-fifth of the fine-tuning data. The company plans to open source the model and offer an API service.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied AI models, sometimes called robot foundation models, map perception directly to physical actions so a single set of weights can control robots across manipulation and tool-use tasks. Xiaomi&\#x27;s release follows its earlier general-purpose robot base models, with the company positioning Xiaomi-Robotics-2 as a next-generation version that improves multi-task success over the previous generation and can operate in previously unseen open scenarios.

**「Impact」** For robotics developers and factory operators, the claimed metrics suggest Xiaomi-Robotics-2 may reduce fine-tuning data requirements and enable long-duration real-world deployment, though the figures are vendor-reported and not independently validated.

<details><summary>References</summary>
<ul>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>
<li><a href="https://tech.cnr.cn/techgd/20261230/t20261230_527920850.shtml">小米发布Xiaomi-Robotics-2 多任务成功率较上一代明显提升</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#AI models`

---

<a id="item-tech-news-8"></a>
### [China&\#x27;s First Mandatory L2 Assisted Driving Standard Takes Effect 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced that GB 47955—2026, the mandatory national standard &\#x27;Intelligent Connected Vehicle—Combination Driver Assistance System Safety Requirements,&\#x27; will take effect on January 1, 2027. It is the country&\#x27;s first mandatory national standard for Level 2 combination driver assistance and defines three functional categories: basic single-lane, basic multi-lane, and navigation driving assistance. The standard specifies requirements for driver state detection and human-machine interaction, clarifies the responsibility boundary between driver and system, and includes domestic typical road scenarios such as construction zone recognition and response and roundabout passage, along with data recording requirements.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** China’s L2 combination driver assistance systems provide partial automation where the vehicle can control steering, acceleration, and braking in specified conditions but requires the driver to remain engaged. The mandatory national standard GB 47955—2026 was published on June 27, 2026 and is aligned with UN Regulation No. 171 on driver control assistance systems \(DCAS\). Its application guide, prepared by the National Technical Committee of Auto Standardization under MIIT, helps manufacturers and testing bodies interpret the requirements.

**「Impact」** Automakers and suppliers of L2 assisted driving systems in China must comply with the new safety, driver monitoring, scenario testing, and data recording requirements before the January 1, 2027, implementation date.

<details><summary>References</summary>
<ul>
<li><a href="https://www.catarc.org.cn/resources/file/2026/12/02/876818177192005.pdf">GB47955—2026 《智能网联汽车组合驾驶辅助系统安全要求》 应用指南</a></li>
<li><a href="https://www.miit-eidc.org.cn/art/2026/12/7/art_1730_13018.html">工业和信息化部装备工业发展中心 政策文件 关于发送GB 47955—2026《智...</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>

</ul>
</details>

**Tags**: `#automotive`, `#assisted driving`, `#safety standards`, `#regulation`, `#autonomous driving`

---

<a id="item-tech-news-9"></a>
### [SpaceX Allegedly Used Anthropic Models to Train Grok, Then Access Was Cut](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

According to people familiar with the matter, SpaceX engineers allegedly used Anthropic&\#x27;s AI models without authorization to train the Grok chatbot. When Anthropic executives learned of the practice, they raised objections, and SpaceX immediately cut off employee access to Anthropic models. The company also halted a project involving hundreds of employees who were training Grok; Tesla engineers&\#x27; access was cut at the same time. Days later, Tesla&\#x27;s access was restored and some SpaceX engineers regained access, but those involved in training Grok were permanently banned from the models. The report appeared in The New York Times and relies on unnamed sources.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Grok is the chatbot from Elon Musk&\#x27;s xAI, while Anthropic develops the rival Claude model. Reports state that Anthropic had provided access to its AI models at SpaceX and Tesla, and the two companies already had a major business relationship: Anthropic is expected to pay SpaceX around $36 billion a year for computing power. Musk later said he cut off that access over a dispute involving &quot;tainted data.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/spacex-got-caught-using-anthropic-184220681.html">SpaceX Got Caught Using Anthropic’s Claude to Train Its Grok AI</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/">Musk says he cut off Anthropic at SpaceX, Tesla over &#x27;tainted ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Anthropic`, `#SpaceX`, `#Grok`, `#model training`

---

<a id="item-tech-news-10"></a>
### [Open-Source UEFI Tool Unlocks Disabled RTX 40 GPU Cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

The open-source GitHub tool nv-uefi-unlocker enables soft-unlocking disabled cores on multiple RTX 40 GPUs by modifying temporary UEFI registers, requiring no hardware modification or VBIOS flashing, and the changes reset on power-off. Community testing reported that an RTX 4050 mobile gained 20% more cores \(up to 3072\) and a 13% benchmark improvement, approaching RTX 4060 levels; an RTX 4080 could unlock to match the 4080 Super; and an RTX 4090 reached 16896 cores. The tool does not bypass physical fuses or change memory specifications, and it requires adjusting secure boot settings, so it is recommended only for hardcore enthusiasts.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** GPU vendors sometimes disable compute units through firmware or register settings rather than physically fusing them off, often for product segmentation or yield management. UEFI is the pre-boot firmware environment where such register-level modifications can be made before the operating system loads.

**「Impact」** Hardcore enthusiasts with affected RTX 40 cards can temporarily unlock disabled cores and see measurable gains—such as a 13% benchmark improvement on an RTX 4050 mobile—without permanent modification, but the effect requires secure boot changes and disappears on power-off.

**Tags**: `#GPU`, `#RTX 40`, `#UEFI`, `#open source`, `#hardware unlocking`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Regulator Bans Food Delivery Platforms From Forcing Merchants and Riders to Pay Subsidy Costs](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China&\#x27;s State Administration for Market Regulation issued ten food delivery platform subsidy rules on December 30. Platforms can no longer force merchants or riders to bear subsidy costs and must publicly disclose subsidy amount, type, and start/end dates at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said platform competition based on subsidies, prices, and control of user traffic harms merchants, riders, and consumers and fuels irrational competition.

**「Impact」** The new rules create compliance obligations for food delivery platforms operating in China and reduce forced cost-shifting risk for merchants and riders.

**Tags**: `#市场监管`, `#外卖平台`, `#补贴规范`, `#反垄断`, `#平台经济`

---

<a id="item-finance-news-2"></a>
### [Chinese Regulators Conduct On-Site Payment-Term Inspections at BYD, Seres and Other Auto and Battery Firms](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology and State Administration for Market Regulation conducted on-site supervision of supplier payment terms at BYD, Seres, SAIC, Sunwoda, and CALB, and said they will establish a regular inspection and public evaluation mechanism for auto and power-battery enterprises.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The on-site supervision follows the June 2025 implementation of China’s revised rules requiring large companies to pay small and medium-sized suppliers within 60 days; after that, 17 automakers, including BYD and Seres, publicly committed to the 60-day deadline, and battery makers soon issued a similar initiative.

<details><summary>References</summary>
<ul>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c001907kt6c.html">动 力 电 池 行 业 倡议“60...” | 新 浪网</a></li>
<li><a href="https://m.guancha.cn/qiche/2026_07_01_822241.shtml">60天供应商 账 期 治理，由整 车 企 业 延伸至 电 池 行 业 -观察者网</a></li>

</ul>
</details>

**Tags**: `#policy`, `#regulation`, `#automotive`, `#supply chain`, `#China`

---

<a id="item-finance-news-3"></a>
### [Samsung reported to secure ~30% mobile DRAM price hike from Apple; Q1 mobile DRAM prices reported up to 21% QoQ](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

Seoul Economic Daily reported that Samsung secured a roughly 30% mobile DRAM price increase from Apple, while first-quarter 2027 mobile DRAM contract prices are reported to rise as much as 21% quarter on quarter.

telegram · zaihuapd · Dec 31, 00:47

**「Background」** Capacity is being shifted to HBM and server DDR5, tightening mobile DRAM supply, while NAND flash is showing oversupply, creating a split between memory and storage prices.

**「Impact」** The reported split would raise input costs for smartphone and device makers using mobile DRAM while lowering costs for buyers of NAND storage.

**Tags**: `#memory chips`, `#DRAM`, `#Samsung Electronics`, `#Apple`, `#semiconductor supply chain`

---