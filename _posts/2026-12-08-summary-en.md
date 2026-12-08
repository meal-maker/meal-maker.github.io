---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 38 items, 12 important content pieces were selected

---

**Technology News**
1. [Zoom Zero-Day RCE in Custom Video Codec Reported](#item-tech-news-1) ⭐️ 9.0/10
2. [TeamViewer Patches Critical CVSS 10.0 Remote Code Execution Chain](#item-tech-news-2) ⭐️ 9.0/10
3. [21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia, Microsoft, OpenAI and Notion Form AI Agent Alliance](#item-tech-news-4) ⭐️ 8.0/10
5. [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](#item-tech-news-5) ⭐️ 7.0/10
6. [Vibe Coding in the Field: Non-Engineers Build Tools](#item-tech-news-6) ⭐️ 7.0/10
7. [Cohere Transcribe 2: Open-Weight Speech Recognition](#item-tech-news-7) ⭐️ 7.0/10
8. [Off-Grid Alpine Hut Uses LoRa and ESP32-C3](#item-tech-news-8) ⭐️ 7.0/10
9. [GitHub needs collective moderation primitives](#item-tech-news-9) ⭐️ 7.0/10
10. [GitHub Copilot Fusion Tops Coding Index at Lower Cost](#item-tech-news-10) ⭐️ 7.0/10
11. [Alibaba Releases HappyWan Video Generation Model With Up to 45-Second Output](#item-tech-news-11) ⭐️ 7.0/10
12. [Microsoft releases Qwen 3.5-based Sico-GUI models for Android app automation](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Zoom Zero-Day RCE in Custom Video Codec Reported](https://mrbruh.com/zoom/) ⭐️ 9.0/10

The article reports the discovery of a zero-day remote code execution vulnerability in Zoom&\#x27;s custom video codec. The vulnerability is described as critical because it could allow attackers to execute arbitrary code during video processing in Zoom clients. The available metadata does not include specific technical details such as affected versions, exploitation conditions, or a CVE identifier.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Background」** Zoom&\#x27;s video conferencing software uses a custom in-house video codec, which has been scrutinized after AI-assisted researchers found a remote code execution \(RCE\) flaw in under 24 hours. An RCE in such a codec can be triggered by a single malicious video frame, allowing an attacker to execute arbitrary code. In this case, researcher MrBruh reportedly found a still-unpatched buffer overflow after 60–70 hours of manual analysis, and Zoom closed his report as &\#x27;Informative&\#x27;.

**「Impact」** Zoom users across native clients are exposed to remote code execution by an attacker who joins a meeting, because the buffer overflow in the custom H.264 decoder remains unpatched. The exploit requires no interaction beyond attending the meeting.

**「Community Discussion」** The supplied comments do not discuss the zero-day RCE directly; one commenter describes Zoom installing a recurring update task that interfered with a proctored exam, and another questions a personal remark about burnout.

<details><summary>References</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh ...</a></li>
<li><a href="https://techstacks.page/posts/22446/finding-a-zero-day-rce-in-zoom-s-custom-video-codec">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://x.com/IntCyberDigest/status/2129718780716822773">International Cyber Digest on X: &quot;‼️ A researcher says Zoom ...</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom&#x27;s custom video codec</a></li>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://a.security/blog/asecurity-zoomsday">ZOOMSDAY - A Security</a></li>

</ul>
</details>

**Tags**: `#security`, `#zero-day`, `#RCE`, `#Zoom`, `#vulnerability-research`

---

<a id="item-tech-news-2"></a>
### [TeamViewer Patches Critical CVSS 10.0 Remote Code Execution Chain](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 9.0/10

TeamViewer has disclosed a critical vulnerability chain in its clients rated CVSS 3.1 10.0 that could allow remote code execution over a network. Fixed versions are available for all supported platforms, with the desktop client patched in version 15.84.7. The company says there is currently no evidence of exploitation and is not publishing technical details for now. As an additional server-side protection, affected devices will only accept connections from partners that have previously connected successfully, and new connections require the update. Users who cannot update immediately are advised to stop the affected applications and services.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Background」** TeamViewer is a widely used proprietary remote access and remote control application. The disclosed issue is tracked as CVE-2026-125690 and has a CVSS 3.1 base score of 10.0, the maximum possible severity on the Common Vulnerability Scoring System, indicating it can be exploited remotely over a network. TeamViewer published security bulletin TV-2026-1017 on December 7, 2026.

**「Impact」** TeamViewer users should update to version 15.84.7 or the latest fixed release for their platform immediately, because unpatched clients are vulnerable to a network-based remote code execution chain.

**「Community Discussion」** Some commenters recommend using browser-based alternatives to reduce installed client exposure, while others highlight the server-side restriction that limits unpatched devices to previously connected partners; one user wishes TeamViewer offered a separate client-only mode similar to SSH.

<details><summary>References</summary>
<ul>
<li>TV-2026-1017</li>
<li>CVE-2026-125690/TV-2026-1017: TeamViewer warns deadly CVSS 10 flaw allows hack over internet - Neowin</li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#remote-code-execution`, `#teamviewer`, `#remote-access`

---

<a id="item-tech-news-3"></a>
### [21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

A 21-year-old Linux kernel vulnerability in IPv6 fragment handling can allow attackers to bypass firewalls using crafted IPv6 packets, according to research reported by Orca Security. The flaw resides in how the kernel processes fragmented IPv6 traffic, enabling network packets to evade inspection and reach protected services. Because the issue has existed for over two decades, many systems running affected kernels may be exposed, particularly those reachable over IPv6. The available item summary does not provide a CVE identifier or patch status.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** IPv6 supports fragmentation at the sending host, and Linux&\#x27;s netfilter connection tracking \(conntrack\) reassembles fragmented packets to apply stateful firewall rules. The vulnerability, tracked as CVE-2026-139281, stems from a discrepancy where conntrack can interpret crafted IPv6 fragments differently than the kernel, allowing a remote attacker to bypass iptables/nftables rules. It has existed since kernel 2.6.15 and affects kernels up to 7.3.x when IPv6 conntrack is enabled.

**「Community Discussion」** Commenters expressed concern that many routers and devices running affected kernels may have management interfaces exposed over IPv6, with one suggesting all such devices should be considered compromised. Several practitioners noted that IP fragment handling has long been a source of firewall bypass bugs and argued for eliminating fragmentation entirely.

<details><summary>References</summary>
<ul>
<li><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">Linux Kernel CVE-2026-139281: IPv 6 Firewall Bypass | Orca</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800830">21 - year - old Linux kernel flaw enables firewall bypass via crafted ...</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21 - Year - Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#linux kernel`, `#ipv6`, `#netfilter`, `#vulnerability`

---

<a id="item-tech-news-4"></a>
### [Nvidia, Microsoft, OpenAI and Notion Form AI Agent Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

On December 7, NVIDIA, Microsoft, OpenAI, and Notion announced an industry alliance to enable AI agents to share context and data across platforms. The initiative was started by Notion, which contacted Microsoft; NVIDIA and OpenAI later joined. It aims to address fragmented multi-step agent workflows where users must repeatedly upload documents and instructions when switching tools. The alliance will start from existing specifications—MCP, AGENTS.md, Agent Skills, and Agent Plugins—extend them, and invite other vendors to join or support compatibility through standard APIs. Users&\#x27; internal state, such as conversation history, long-term memory, and preferences, will remain on the original platform and is not required to be shared.

telegram · zaihuapd · Dec 8, 02:11

**「Background」** AI agents built by different vendors often cannot exchange conversation context or files, forcing users to repeatedly upload documents and re-specify instructions when moving between tools. MCP, AGENTS.md, Agent Skills, and Agent Plugins are cited in the announcement as existing specifications that can support this kind of interoperability.

**「Impact」** For organizations using these vendors&\#x27; AI agents, the alliance commits the companies to promoting shared interoperability standards and APIs, which could eventually reduce the manual re-uploading and re-instruction currently required in multi-agent workflows. The practical timeline and scope of adoption remain open because other vendors must choose to join or implement the standard APIs.

**Tags**: `#AI agents`, `#interoperability`, `#industry alliance`, `#enterprise AI`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Unprivileged users can hijack TCP ports on Linux kernels since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 7.0/10

A vulnerability in the Linux kernel since version 4.11 allows unprivileged users to hijack TCP ports on shared systems. The bug involves socket binding behavior, enabling a local attacker to bind to a port already used by another service under certain conditions. According to community discussion, systems are not vulnerable if the legitimate service supports IPv6, or if the attacker could not bind to the port for reasons other than it already being in use, such as the privilege check for ports below 1024. The issue is considered most relevant after an attacker already has local shell access on systems like bastion or jump hosts, and auditd rules may help detect exploitation.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Background」** On Linux, binding to a TCP port normally requires ownership of the socket or sufficient privileges; ports below 1024 require root or equivalent capabilities, so unprivileged users typically cannot hijack standard services like SSH or web servers \(tool-1-2\). Since kernel 4.11, a vulnerability tracked as CVE-2026-143532 allows an unprivileged user to bind to a port already in use under certain conditions, effectively hijacking the port \(tool-1-1\). The recommended fix is updating the kernel; mitigations such as restricting unprivileged port binding or per-service port limits can help but require system-specific configuration \(tool-1-1\).

**「Impact」** Administrators of shared Linux hosts, especially bastion or jump boxes, should patch kernels and consider auditd rules to detect attempts by unprivileged local users to hijack TCP ports.

**「Community Discussion」** Commenters generally agree the bug is not an initial remote attack vector but could matter on shared systems like bastion or jump hosts once an attacker has a shell. Some note mitigations and caveats: the vulnerability does not apply if the service supports IPv6 or if the attacker cannot bind due to privilege checks, SELinux may enforce port labels, and auditd rules can help detect exploitation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE-2026-143532: Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4 . 11</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#tcp`, `#security`, `#vulnerability`, `#networking`

---

<a id="item-tech-news-6"></a>
### [Vibe Coding in the Field: Non-Engineers Build Tools](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 7.0/10

The article highlights real-world cases of non-engineers using AI-assisted &quot;vibe coding&quot; to build tools in field, enterprise, maritime, and government settings. Community comments describe internal software friction pushing employees to vibe-code workarounds, with some management banning unofficial tools to protect existing tool ownership while others support adoption by making APIs easier to consume. A commenter working on maritime surveillance for developing nations says their program helps micro states in Central America, the Caribbean, Africa, and Asia build tools against illegal fishing and other crimes. A Retool employee reports discovering a US Navy payment traced to the US Army Corps of Engineers using the platform for port dredging workflows. One commenter frames this as releasing pent-up creativity for people who previously lacked time or money to learn coding.

hackernews · nathanfig · Dec 7, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50797510)

**「Background」** The term &quot;vibe coding&quot; describes using generative AI tools to create useful software through natural language interaction rather than traditional hand-coding, lowering the barrier for non-engineers to build custom tools. The source article reports observing this practice among reef conservationists at the Reef Futures conference, where participants used AI agents to create tagging and annotation systems for their work. Related commentary describes similar ad-hoc AI-assisted development by non-coders in enterprise, maritime surveillance, and government settings.

**「Impact」** Internal software teams face either unofficial vibe-coded replacements when their tools cause friction or can reduce shadow IT by making their APIs easier to consume, according to one commenter&\#x27;s experience across software companies.

**「Community Discussion」** Comments reflect a split between optimism about AI enabling non-coders to express creativity and practical concerns about organizational pushback when unofficial tools threaten existing internal tool owners, with examples spanning software companies, maritime surveillance in developing nations, and the US Army Corps of Engineers.

<details><summary>References</summary>
<ul>
<li><a href="https://fig.blue/posts/they-are-vibecoding-in-the-field/">They are vibecoding in the field - fig.blue</a></li>
<li><a href="https://www.vibeleaderboard.ai/intel/447d80ec-791f-475b-bacd-fb22b3334790">They are vibecoding in the field - VibeLeaderboard</a></li>
<li><a href="https://daily.dev/posts/they-are-vibecoding-in-the-field-hzqfv4ezm">They are vibecoding in the field - daily.dev</a></li>

</ul>
</details>

**Tags**: `#vibe coding`, `#ai-assisted development`, `#software engineering`, `#low-code/no-code`, `#technology adoption`

---

<a id="item-tech-news-7"></a>
### [Cohere Transcribe 2: Open-Weight Speech Recognition](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere has released Transcribe 2, an open-weight speech recognition model. The release has generated developer discussion about its accuracy relative to Whisper and its practical use cases. A community benchmark on a small manually labeled set of police and fire radio recordings reported a word error rate roughly double that of Whisper large v3. Detailed benchmark methodology, model architecture, supported languages, and licensing terms are not provided in the source content.

hackernews · handfuloflight · Dec 7, 19:49 · [Discussion](https://news.ycombinator.com/item?id=50799662)

**「Background」** Cohere has released Transcribe 2 as an open-weight automatic speech recognition \(ASR\) model with about 2 billion parameters, supporting 14 languages and succeeding cohere-transcribe-03-2026. &quot;Open-weight&quot; means the model weights are publicly available, enabling developers to run the model locally or via APIs rather than only through a hosted service. Transcribe 2 is positioned against OpenAI&\#x27;s Whisper family, a widely used open-source ASR baseline, and is offered in a smaller &quot;Nano&quot; variant for greater speed and flexibility.

**「Impact」** Based on early community testing, developers evaluating local ASR should note that Transcribe 2 may be highly accurate for general dictation but could underperform Whisper large v3 on specialized audio such as radio recordings, though formal benchmarks are lacking.

**「Community Discussion」** Commenters are divided: one user reports using Transcribe 2 all day with high accuracy even for fast techno-gibberish, while another argues that ASR models are &\#x27;benchmaxxed&\#x27; and that Whisper v3 remains more reliable with fewer hallucinations. A third user benchmarked a small radio recording set and found Transcribe 2&\#x27;s word error rate roughly double that of Whisper large v3, and another reports it as an improvement over Parakeet ultra in brief testing.

<details><summary>References</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open - Weight Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>
<li><a href="https://openrouter.ai/cohere/transcribe-2">Transcribe 2 - Speech -to-Text API Pricing | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open-weight models`, `#artificial intelligence`, `#machine learning`, `#transcription`

---

<a id="item-tech-news-8"></a>
### [Off-Grid Alpine Hut Uses LoRa and ESP32-C3](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

A Hacker News-linked blog post describes a LoRa-based communication setup for an off-grid alpine hut. The described hardware combines an ESP32-C3 Super Mini and a small OLED display, reportedly enabling communication over several kilometers and sending data to an MQTT broker for use in a dashboard. Community discussion expands on LoRaWAN and The Things Network, noting that messages can be picked up by any gateway that hears them, and mentions satellite LoRa options such as Lacuna Space.

hackernews · quintussss · Dec 7, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50793627)

**「Background」** LoRa \(Long Range\) is a low-power wide-area network modulation technique that enables kilometer-scale wireless links at low data rates, making it suitable for remote, battery- or solar-powered sensors. The blog post uses an ESP32 microcontroller and an EBYTE E32 LoRa module to bridge an off-grid alpine hut to a home network. In mountainous terrain, LoRa can exploit line-of-sight along ridgelines but suffers sharp diffraction losses when a node moves behind a col or into a valley.

**「Impact」** Developers in remote areas can replicate the ESP32-C3 and LoRa combination for kilometer-range MQTT telemetry without relying on cellular networks.

**「Community Discussion」** Commenters share practical LoRaWAN/TTN experience in Munich, with one noting messages sometimes only reach distant gateways despite dense population. Others raise the possibility of cellular line-of-sight, mention Lacuna Space satellite LoRa as a low-power option, and express curiosity about LoRa tinkering.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/">No Internet , No Problem : LoRa for an Off - Grid Alpine Hut</a></li>
<li><a href="https://news.ycombinator.com/item?id=50793627">No Internet , No Problem : LoRa for an Off - Grid Alpine Hut</a></li>

</ul>
</details>

**Tags**: `#LoRa`, `#IoT`, `#off-grid`, `#wireless-networking`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [GitHub needs collective moderation primitives](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

Woodruffw&\#x27;s post argues that GitHub needs collective moderation primitives to help open-source maintainers combat automated, low-quality pull requests from AI agents. The post analyzes how AI-generated spam PRs and stale contributions are burdening maintainers and proposes collective moderation tools rather than leaving each project to handle abuse alone. The argument is supported by community discussion pointing to gharchive data showing most contributors submit PRs to just one repo a day, while a tiny fraction submit to many and are often bots or scripts. Commenters describe agents that self-assign issues, open PRs, and then disappear, stalling review and forcing duplicated work.

hackernews · woodruffw · Dec 7, 16:54 · [Discussion](https://news.ycombinator.com/item?id=50797440)

**「Background: AI-generated PRs and shared moderation」** GitHub lacks built-in mechanisms for maintainers to collectively block or limit automated, low-quality pull requests from AI coding agents. William Woodruff has proposed adding shared blocklist subscriptions so that open source projects can jointly defend against such spam. This follows growing reports of AI agents opening stale or unsolicited pull requests that burden maintainers.

**「Impact on maintainers」** Without GitHub-level collective moderation, maintainers are already forcing gatekeeping measures—some projects auto-close unsolicited PRs and curl shut its bug bounty after only 5% of reports were real vulnerabilities—which narrows legitimate contribution paths and shifts the burden onto individual projects.

**「Community Discussion」** Commenters largely agree that unsolicited AI-generated PRs are a real problem; one gharchive analysis found 99% of users submit PRs to one repo a day and the few submitting to 5+ are bots or scripts. Suggestions include rate-limiting unregistered bots, strike systems for stale PRs, and project-level policies like auto-closing unsolicited PRs, while some caution that collective rules need codified community standards to avoid punishing users unfairly.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/b/axcju9LLrS-Cr-4d">Уильям Вудрафф предложил GitHub общие списки... | Дзен</a></li>
<li><a href="https://www.forkable.io/p/when-ai-floods-the-commons-maintainers">When AI floods the commons, maintainers shut the gates</a></li>
<li><a href="https://en.andros.dev/blog/e83e9103/i-closed-pull-requests-and-issues-on-my-projects-and-im-happier/">I closed pull requests and issues on my projects... | Andros Fenollosa</a></li>

</ul>
</details>

**Tags**: `#github`, `#open-source`, `#moderation`, `#ai-agents`, `#software-engineering`

---

<a id="item-tech-news-10"></a>
### [GitHub Copilot Fusion Tops Coding Index at Lower Cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub has made Copilot Fusion available to all Copilot plans. It automatically routes each task across models in three intensity tiers. GitHub claims Fusion Max ranks first on the Artificial Analysis coding agent index, with per-task cost about one-third that of Claude Code using Opus 5.5. Pricing uses standard model rates, and paid plans receive a 30% discount through the end of 2026.

telegram · zaihuapd · Dec 8, 00:23

**「Background」** Artificial Analysis&\#x27;s Coding Agent Index benchmarks coding agents on performance, cost per task, token usage, time per task, safety refusals, and reward hacking. GitHub Copilot Fusion is GitHub&\#x27;s model-routing layer, introduced on October 28, 2026, that orchestrates Anthropic and OpenAI models across three task-intensity tiers. External measurement from Artificial Analysis reports Fusion Max scored 60 on that index, two points below Claude Code with Opus 5.5 Max \(rather than first\), at about half the average API cost per task and 40% less time per task.

**「Impact」** All Copilot plan users now have access to Fusion&\#x27;s three-tier automatic model routing, and paid-plan subscribers get a 30% discount through the end of 2026, making the claimed one-third-cost Max tier more accessible.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost">GitHub Copilot Fusion orchestrates Anthropic and OpenAI ...</a></li>
<li><a href="https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/">Route and orchestrate models with GitHub Copilot Fusion</a></li>

</ul>
</details>

**Tags**: `#GitHub Copilot`, `#AI coding agents`, `#model routing`, `#software engineering`, `#technology news`

---

<a id="item-tech-news-11"></a>
### [Alibaba Releases HappyWan Video Generation Model With Up to 45-Second Output](https://www.happywan.cn/) ⭐️ 7.0/10

Alibaba has announced HappyWan, a video generation model that can produce up to 45 seconds of continuous video per generation. It supports up to 70 reference inputs, which integrators report include 50 images, 10 videos, and 10 audio clips, and it outputs at 480P, 720P, and 1080P. The release adds a new multimodal video generation option for creators and developers, though the announcement lacks benchmark comparisons and detailed technical specifications.

telegram · zaihuapd · Dec 8, 01:11

**「Background」** HappyWan is available through Alibaba Cloud Model Studio as an all-in-one reference video generation model. According to Alibaba Cloud documentation, it supports text-to-video, image-to-video using first frame, last frame, or both, reference-to-video, and video extension, producing output at 480P, 720P, or 1080P with a default frame rate of 24 fps. The model accepts up to 70 reference inputs—50 images, 10 videos, and 10 audio clips—to guide characters, settings, movement, style, and audio.

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan">Alibaba Cloud Model Studio:happywan</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference">HappyWan - Video Generation API Reference - Alibaba Cloud</a></li>
<li><a href="https://technode.com/2026/12/08/alibaba-launches-happywan-video-model-with-45-second-generation-and-70-reference-inputs/">Alibaba launches HappyWan video model with 45-second ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#video generation`, `#Alibaba`, `#machine learning`, `#multimodal`

---

<a id="item-tech-news-12"></a>
### [Microsoft releases Qwen 3.5-based Sico-GUI models for Android app automation](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

Microsoft released Sico-GUI, an open-source family of local AI models that can take screenshots, recognize interfaces, and perform clicks, swipes, or text input to operate Android apps. The four model sizes range from 800 million to 9 billion parameters and are built on Alibaba Qwen 3.5 rather than Microsoft&\#x27;s own Phi series. In AndroidWorld&\#x27;s 116-task benchmark, the largest model completed 61.5 percent of tasks while the smallest completed 29 percent. All four models are available for free on Hugging Face under an MIT license but require additional configuration to run on real devices.

telegram · zaihuapd · Dec 8, 06:05

**「Background」** GUI automation models interpret screenshots and output touch actions, enabling agents to control mobile apps without platform-specific APIs. AndroidWorld is a benchmark of Android app tasks used to evaluate such agents. Microsoft&\#x27;s choice of Alibaba Qwen 3.5 instead of its own Phi family is notable because it signals openness to third-party base models for specialized agents.

**「Impact」** Developers can freely download and adapt the MIT-licensed Sico-GUI models for Android GUI automation research and prototypes, but practical real-device deployment requires additional configuration.

**Tags**: `#AI`, `#GUI automation`, `#Android`, `#open source`, `#Microsoft`

---