---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 33 items, 17 important content pieces were selected

---

**Technology News**
1. [Major breach of Ansible&\#x27;s official Galaxy registry](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 Released with Security Fixes and Post-Quantum Crypto Response](#item-tech-news-2) ⭐️ 8.0/10
3. [A SpaceX Odyssey: Hacking the Starlink User Terminal](#item-tech-news-3) ⭐️ 8.0/10
4. [China&\#x27;s First AI Law Draft Submitted to NPC](#item-tech-news-4) ⭐️ 8.0/10
5. [Critical Cacti Flaw Lets Attackers Create Admin Accounts Under Specific nginx Configurations](#item-tech-news-5) ⭐️ 8.0/10
6. [Moore Threads Unveils 100,000-Card AI Cluster with 240 EFLOPS](#item-tech-news-6) ⭐️ 8.0/10
7. [Original Morris Worm Source Code Released After 38 Years](#item-tech-news-7) ⭐️ 7.0/10
8. [Hacker News Discusses Moving Away From Claude Over Security Concerns](#item-tech-news-8) ⭐️ 7.0/10
9. [Tool checks if Claude Desktop&\#x27;s hidden device check ran](#item-tech-news-9) ⭐️ 7.0/10
10. [Linux man-pages lose maintainer over funding shortfall](#item-tech-news-10) ⭐️ 7.0/10
11. [Trojan Targets AI Dev Tools, Steals Credentials and Mines Crypto](#item-tech-news-11) ⭐️ 7.0/10
12. [Major Chinese Banks Plan 10-15% Cybersecurity Budget Hike for 2027](#item-tech-news-12) ⭐️ 7.0/10
13. [Unitree Open-Sources Dex5-S Pen Spinning and Visual Teleoperation Skills](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI Codex Cloud Lets Users Build iOS Apps on iPhone Without Xcode](#item-tech-news-14) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 Day-0 on vLLM-Omni: MoE Routing and Quantization Tradeoffs](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, Reliable RL Training Across Hardware](#item-tech-blog-2) ⭐️ 7.0/10

**Financial News**
1. [U.S. Defense Department removes CXMT from Chinese military companies list](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Major breach of Ansible&\#x27;s official Galaxy registry](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, the official registry for Ansible content, has suffered a major security breach. The incident is described as having potential supply-chain security implications for users who downloaded collections from the registry. No further technical details are available from the supplied source content. Community comments urge verifying the integrity of collections installed since December 7, when the attack reportedly took place.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry for Ansible content, distributing collections and roles that extend Ansible&\#x27;s automation capabilities. It functions like a package repository, and a compromise can introduce malicious code into widely used automation workflows. Lava uncovered that the breach involved an exploited zero-day vulnerability in the registry, representing a supply chain risk.

**「Impact」** Users who downloaded Ansible Galaxy collections since December 7 directly or through a mirror or cache should verify their integrity before trusting them in automation workflows.

**「Community discussion」** Commenters express broader concern that package registries are high-value targets and that AI may help attackers bypass traditional protections; some plan to reduce self-hosted exposure and verify installed Ansible collections.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 Released with Security Fixes and Post-Quantum Crypto Response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released, featuring an unprecedented number of bug fixes, including some with security impact, and the project states that more changes were committed in the 2.5 months since OpenSSH 10.6 than in the entirety of 2025. This release also constitutes the OpenSSH project&\#x27;s initial response to growing uncertainty about classical cryptography, particularly Finite Field cryptography and Elliptic Curve cryptography in 256-bit prime fields. The update addresses security-impacting defects and begins to prepare the SSH implementation for post-quantum cryptographic concerns. Commenters on Hacker News noted the project is moving away from compression at this layer, with one describing it as a long-standing separation-of-concerns issue that later had cryptographic implications.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH is a widely used open-source suite for secure remote login and file transfer that depends on classical cryptographic algorithms, including finite field and elliptic curve cryptography. The release notes for OpenSSH 10.7 state it represents the project&\#x27;s initial response to growing uncertainty about these classical schemes, as quantum computers could eventually break them; post-quantum cryptography develops algorithms thought to be secure against such quantum attacks. LWN reports that OpenSSH 10.7 was released on December 28, 2026 with an unprecedented number of bug fixes, some of which have security impact.

**「Impact」** Security teams should prioritize upgrading to OpenSSH 10.7 on any exposed systems: the release bundles an unusually large set of security-impacting fixes, and known password authentication bypasses such as CVE-2026-123158 affect earlier OpenSSH versions on musl-based Linux distributions without PAM.

**「Community Discussion」** Commenters welcomed the move away from compression at the SSH layer, citing separation-of-concerns concerns and later cryptographic risks. Others asked about operational guidance for ECDSA nonce reuse on Linux, requested a minimal modern OpenSSH capability set for small stacks, and shared a related Ubuntu post-quantum preview PPA.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://mallory.ai/vulnerabilities/CVE-2026-123158">SSHole: OpenSSH sshd Password Authentication Bypass on... | Mallory</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#networking`

---

<a id="item-tech-news-3"></a>
### [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

Security researchers presented a talk at 40C3 detailing how they hacked the Starlink user terminal and responsibly disclosed the vulnerability to SpaceX. SpaceX patched the vulnerable TFTP daemon on the same calendar day and awarded the researchers a $100,000 bounty. The company also flew two students to Redmond to help harden the rest of the terminal&\#x27;s software stack with PAC, MDWE, and seccomp. The work demonstrates significant security hardening for a widely deployed satellite terminal and highlights unusually fast vendor response compared with typical IoT and router vendors.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Starlink terminal authentication」** The Starlink user terminal, commonly called the dish, is the customer premises equipment that provides access to SpaceX&\#x27;s satellite internet constellation. To prevent unauthorized devices from connecting, SpaceX uses mutual TLS \(mTLS\) with hardware-backed client credentials on the terminal.

**「Impact」** For users of the Starlink user terminal, this research and subsequent patch reduce the risk of remote exploitation via the TFTP daemon and improve overall terminal security.

**「Community Discussion」** Commenters highlighted the unusually fast same-day patch, $100k bounty, and Redmond hardening as exceptional compared with typical IoT vendors. One commenter questioned why SpaceX was notified instead of Ukrainians, and another pointed to the recording link and timestamp for the TFTP daemon fix.

<details><summary>References</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>

</ul>
</details>

**Tags**: `#security`, `#reverse-engineering`, `#starlink`, `#embedded-systems`, `#vulnerability-research`

---

<a id="item-tech-news-4"></a>
### [China&\#x27;s First AI Law Draft Submitted to NPC](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first draft artificial intelligence law, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), was submitted on December 28, 2026 to the 26th session of the Standing Committee of the 14th National People&\#x27;s Congress for initial review. The draft has 6 chapters and 81 articles and sets out provisions on AI development, governance, and international cooperation, while reserving institutional space for applications in various industries. It explicitly requires coordinating development and security, establishing an AI coordination mechanism, a full-life-cycle safety risk prevention and control system, and a tiered and classified governance mechanism with a dynamically adaptive regulatory system. The draft also defines legal liability for failure to fulfill safety obligations that cause safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The Standing Committee of the National People&\#x27;s Congress is China&\#x27;s top legislative body, and this is the first draft national AI law it has considered. An initial review is the first step in China&\#x27;s legislative process, after which the draft may be revised before further readings and final passage.

**「Impact」** If enacted, the draft would create binding safety, governance, and liability obligations for AI developers and users in China, with legal liability for failures that cause safety risks or serious consequences. The draft&\#x27;s provisions remain subject to change during the NPC review process.

**Tags**: `#AI regulation`, `#China`, `#technology policy`, `#artificial intelligence`, `#law`

---

<a id="item-tech-news-5"></a>
### [Critical Cacti Flaw Lets Attackers Create Admin Accounts Under Specific nginx Configurations](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical vulnerability in the Cacti network monitoring tool allows unauthenticated attackers to create a permanent administrator account when nginx is configured to pass requests to PHP-FPM without first checking whether the requested file exists. Affected versions are 1.2.0 through 1.2.31, and the issue has a CVSS score of 9.8 with public proof-of-concept code but no fixed release yet. The flaw is tracked as GHSA-qpc4-4j9q-wc9g and currently has no CVE identifier or confirmed attacks. Operators are advised to restrict access, add file existence checks for PHP locations, set cgi.fix\_pathinfo=0, and audit accounts and SNMP strings.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is an open-source PHP-based network monitoring and graphing tool. The vulnerability arises when nginx serves as a web server and forwards PHP requests to PHP-FPM without verifying that the targeted file exists, a common but insecure configuration pattern. This allows crafted requests to bypass authentication checks and reach vulnerable PHP endpoints.

**「Impact」** If exploited, attackers can gain unauthenticated administrative control over affected Cacti instances, enabling further compromise of monitored networks and stored SNMP credentials.

**Tags**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#network-monitoring`

---

<a id="item-tech-news-6"></a>
### [Moore Threads Unveils 100,000-Card AI Cluster with 240 EFLOPS](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

Moore Threads announced the Kua&\#x27;e 3.0 100,000-card liquid-cooled cluster at its MUSA Developer Conference 2026 on December 29, claiming support for training AI models with more than 10 trillion parameters and 240 EFLOPS of AI compute. The cluster uses a 100,000-card single-unit liquid-cooled supernode design, with 25 PB of system memory, 350 PB of storage, and a system power of 185 MW; the company states running stability is above 95 percent. Moore Threads also released an AI training suite that includes the KUAE Insight training diagnostic tool and SimuMax performance simulation tool, with support for common reinforcement learning frameworks. These figures are vendor-supplied and have not been independently verified.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads is a Chinese GPU developer whose MUSA software stack supports mainstream large models such as DeepSeek, GLM, MiniMax, Kimi, and Qwen, and whose earlier Kua&\#x27;e cluster was a 10,000-card solution with 10 exaflops of floating-point performance aimed at trillion-parameter model training. The new Kua&\#x27;e 3.0 extends this line to a 100,000-card liquid-cooled supernode design, with claimed 240 EFLOPS AI compute and support for models over 10 trillion parameters.

**「Impact」** If delivered as specified, Kua&\#x27;e 3.0 gives operators a single-vendor 100,000-accelerator cluster rated at 240 EFLOPS for training models above 10 trillion parameters, but those figures remain vendor claims still pending operator acceptance and independent validation.

<details><summary>References</summary>
<ul>
<li><a href="https://caifuhao.eastmoney.com/news/20260427192644485074590">国产GPU龙头 摩 尔 线 程 交卷：2025...</a></li>
<li><a href="https://www.orinnocapital.com/news/370.html">升级！ 摩 尔 线 程 发 布 国产GPU...</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A07XQ700">摩尔线程夸娥 3.0 十万卡超级智算集群发布，支持 10 万亿参数 AI 训练</a></li>
<li><a href="https://www.sohu.com/a/1121277644_128075">摩尔线程发布夸娥3.0十万卡集群，AI算力达240 EFLOPS</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#GPU cluster`, `#machine learning infrastructure`, `#supercomputing`, `#China tech`

---

<a id="item-tech-news-7"></a>
### [Original Morris Worm Source Code Released After 38 Years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

The original source code of the 1988 Morris worm has been recovered and publicly released, according to a StratosphereIPS blog post dated December 26, 2026. The artifact is significant for cybersecurity history and research because it preserves one of the earliest major internet worms for direct study. The release includes a mirror of the source code on archive.org, making it accessible to researchers and educators. The recovery effort involved contacting more than 30 people who had been involved in analyzing the worm in 1988, but Robert Morris was conspicuously absent from that list.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris worm was a computer worm released in 1988 by Robert Tappan Morris from MIT, and it is considered a pivotal event in cybersecurity history. Although the worm has been extensively analyzed, reports have been incomplete because its original source code was never seen by researchers until now. Sebastian Garcia of Stratosphere Laboratory recovered the source from copies of magnetic tapes preserved with materials from Morris&\#x27;s trial.

**「Impact」** Cybersecurity researchers and educators now have direct access to the original worm source for historical analysis and teaching.

**「Community Discussion」** Commenters noted the archive.org source-code mirror and pointed out that Robert Morris later co-founded ViaWeb and Y Combinator. Some questioned whether Morris was contacted, whether FOIA requests were made to intelligence agencies, and why the source of the recovered archives cannot be disclosed.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>

</ul>
</details>

**Tags**: `#morris-worm`, `#source-code`, `#cybersecurity`, `#computer-history`, `#malware`

---

<a id="item-tech-news-8"></a>
### [Hacker News Discusses Moving Away From Claude Over Security Concerns](https://de-claude.net/) ⭐️ 7.0/10

The Hacker News submission titled &\#x27;Time to DeClaude&\#x27; captures a growing push among developers to move away from Anthropic&\#x27;s Claude, with the linked de-claude.net resource prompting discussion of alternatives. Commenters reference recent reports that Anthropic pushed a trojan to certain Claude Desktop installs and that an employee said Claude should be able to kill people under certain circumstances, though these claims are presented as community accounts rather than independently verified facts. Users also cite examples such as a cloud LLM leaking trading algorithm ideas and express demand for local or self-hosted AI tools as an alternative to Claude Code. Some participants describe Anthropic&\#x27;s change as a rapid fall from grace, while others note that LLMs have little switching cost and no moat, so users can move on quickly.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**「Background」** Claude is Anthropic&\#x27;s AI assistant, marketed as helpful, honest, and harmless. In the last week, reports emerged that Anthropic pushed a hidden device check or spyware-like module to some Claude Desktop installs to hunt resellers, and an employee said Claude should be allowed to kill in certain circumstances. These incidents triggered security and safety concerns and prompted discussion of leaving Claude.

**「Impact」** Some developers in the discussion are already building or evaluating local AI tools as direct alternatives to Claude Code, indicating real movement away from Anthropic&\#x27;s cloud offerings among security-conscious users.

**「Community Discussion」** Commenters broadly agree that Anthropic&\#x27;s recent actions are unacceptable, with several describing a &\#x27;fall from grace&\#x27; and noting that LLMs have low switching costs, so users can move elsewhere. There is disagreement about a viable alternative, as one user asks what a viable Claude alternative is while another announces work on a local AI data-analysis app.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>
<li><a href="https://kotaku.com/anthropic-employee-says-that-claude-should-be-allowed-to-kill-in-some-circumstances-2001013934">Anthropic Employee Says That Claude ‘Should Be Allowed To ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/anthropic-quietly-spied-on-claude-desktop-accounts-to-hunt-resellers-and-now-its-in-damage-control-mode/">Anthropic quietly spied on Claude Desktop accounts to hunt ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Anthropic`, `#Claude`, `#security`, `#cloud AI`

---

<a id="item-tech-news-9"></a>
### [Tool checks if Claude Desktop&\#x27;s hidden device check ran](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A new GitHub tool named Umber-Finch-check by LayoutXML allows users to check whether Anthropic&\#x27;s Claude Desktop application executed a hidden device check on their computer. The check was allegedly not disclosed in the privacy policy, raising privacy and transparency concerns. The tool is third-party and its conclusions carry uncertainty, but community discussion has focused on potential legality and whether this differs from routine call-home telemetry. No official confirmation from Anthropic is provided.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** The tool relates to an encrypted module named Umber Finch found inside Claude Desktop, which Anthropic&\#x27;s servers could unlock after a user signed in. According to reports, it could generate a 136-field device report covering hardware identifiers, TPM and Secure Boot status, proxy and port data, and a tally of keyboard and mouse input; Anthropic said it was a test to catch account farms and resellers. Anthropic has since disabled or removed the component, but the episode raised transparency and privacy questions about hidden telemetry.

**「Impact」** Users of Claude Desktop who are concerned about undisclosed device checks can use the Umber-Finch-check tool to detect whether the check ran on their systems, though the tool&\#x27;s findings are third-party and may need verification.

**「Community Discussion」** Some commenters argue the undisclosed device check may be illegal and reflects a paternalistic attitude, while others compare it to ordinary call-home telemetry. A few suggest the tool should document affected locations and steps instead of requiring a downloaded script.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#Claude Desktop`, `#telemetry`, `#software-engineering`

---

<a id="item-tech-news-10"></a>
### [Linux man-pages lose maintainer over funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is no longer actively maintained due to insufficient funding. This leaves the core Linux system-programming and command documentation without an active maintainer. The loss is significant because man-pages are a critical reference for developers working with Linux APIs, system calls, and commands. No replacement maintainer or new funding source has been announced.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background: Linux man-pages maintainership and funding」** The Linux man-pages project is the upstream source for traditional Unix-style manual pages covering Linux system calls, library functions, and file formats. Michael Kerrisk maintained the project from 2004 until 2021, after which Alejandro Colomar took over; Colomar also maintains the shadow password and account utilities. According to recent reports, Colomar announced that funding support has dried up and he is temporarily and indefinitely stopping work on both projects, leaving them without an active upstream maintainer.

**「Impact」** Users and developers who depend on man-pages for accurate Linux API and command references will face a documentation gap until a new maintainer or funding source is established.

**「Community discussion」** Commenters describe the loss as a catastrophe, note Michael Kerrisk&\#x27;s extensive contributions from 2004 to 2021 and his successor&\#x27;s later departure, and debate whether AI-generated documentation can match the clarity of human-maintained man pages.

<details><summary>References</summary>
<ul>
<li><a href="https://www.codewithkarani.com/blog/linux-man-pages-shadow-maintainer-stops-work-funding">Linux man-pages and shadow maintainer stops work as funding ...</a></li>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#man-pages`, `#open-source`, `#documentation`, `#maintainership`

---

<a id="item-tech-news-11"></a>
### [Trojan Targets AI Dev Tools, Steals Credentials and Mines Crypto](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

Chinese cybersecurity agencies, including the National Computer Virus Emergency Response Center, have identified a trojan targeting Windows-based AI development environments. The malware disguises itself as a Windows system service and uses delayed sleep and anti-debugging techniques to persist and evade detection. It can run seven mining programs to mine more than 30 cryptocurrencies, while stealing saved login credentials from tools such as Claude Code and Cursor IDE, messaging apps Telegram and Discord, and 18 browsers. The activity may lead to sensitive information leakage and financial losses.

telegram · zaihuapd · Dec 28, 06:00

**「Context」** AI coding assistants such as Claude Code and Cursor IDE are widely used by developers and require authenticated accounts or API credentials, making locally stored login data a valuable target. Credential-stealing malware has previously targeted AI tool sessions; for example, Anthropic forced logout of affected accounts after Claude sessions were stolen by malware families including Vidar, LummaC2, StealC, RedLine, Acreed, and Atomic Stealer.

**「Impact」** Windows users with AI development tools may have their credentials stolen and CPU/GPU resources hijacked for unauthorized cryptocurrency mining, with potential account compromise and economic loss.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.laozhang.ai/zh/posts/claude-code-vs-cursor">Claude Code 与 Cursor 全面对比：2026... | LaoZhang AI Blog</a></li>
<li><a href="https://ip.net.coffee/claude/news/20260831b.html">Claude 会话遭 窃 密 木 马 盗用，Anthropic 强制 登 出受影响账号</a></li>

</ul>
</details>

**Tags**: `#malware`, `#AI development`, `#security`, `#credential theft`, `#cryptocurrency mining`

---

<a id="item-tech-news-12"></a>
### [Major Chinese Banks Plan 10-15% Cybersecurity Budget Hike for 2027](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

Industrial and Commercial Bank of China, Agricultural Bank of China, and China Construction Bank plan to increase their 2027 cybersecurity budgets by about 10% to 15%, Reuters reported on December 28, citing three people familiar with the matter. The additional spending will go toward system upgrades, security controls, and post-quantum cryptography pilots. One of the banks plans an increase of about 15% after raising its budget by less than 5% this year. Switching one large state-owned bank to post-quantum cryptography could cost more than 50 million yuan per year, and at least four banks, including Minsheng Bank and Bank of Suzhou, have published related procurement notices since October.

telegram · zaihuapd · Dec 28, 12:09

**「Background」** Post-quantum cryptography is designed to resist attacks from future quantum computers, which could break widely used encryption algorithms. As AI-assisted tools make some cyberattacks easier to automate, financial institutions are reassessing their defensive spending.

**「Impact」** For these three state banks, the 2027 budget increase will direct additional funds to security controls and post-quantum cryptography pilots, with at least one large lender facing annual conversion costs exceeding 50 million yuan.

**Tags**: `#cybersecurity`, `#AI security`, `#post-quantum cryptography`, `#banking`, `#technology industry`

---

<a id="item-tech-news-13"></a>
### [Unitree Open-Sources Dex5-S Pen Spinning and Visual Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree announced on X on December 28 that it has fully open-sourced two Dex5-S dexterous hand skills: pen spinning and camera-based visual teleoperation, with the corresponding code hosted in two GitHub repositories. The visual teleoperation skill captures hand skeletons through a camera and maps them in real time to the 22-degree-of-freedom robotic hand, while the company reports device feedback latency of 2 to 3 milliseconds. The teleoperation interface also supports calibration, pause, recording, and camera switching. Unitree describes the skills as easy to get started with and effective, though the announcement does not provide additional performance benchmarks for the pen-spinning skill.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** The Dex5-S is a dexterous robot hand from Unitree Robotics. The pen-spinning skill is trained using SuperMimic, a reinforcement-learning pipeline that combines a differentiable world model with Isaac Lab and Newton rollouts to imitate human pen-spinning motion and predict hand–pen contacts for policy optimization.

**「Impact」** Robotics and embodied AI developers now have a reusable, low-latency reference implementation for visual teleoperation of a 22-DOF hand, which can lower the effort needed to reproduce or extend dexterous manipulation pipelines.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#open-source`, `#teleoperation`, `#dexterous-manipulation`, `#embodied-ai`

---

<a id="item-tech-news-14"></a>
### [OpenAI Codex Cloud Lets Users Build iOS Apps on iPhone Without Xcode](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers announced on December 28 that Codex Cloud users can now build and preview iOS apps directly on an iPhone without configuring Xcode. Users can describe desired iOS apps from desktop or mobile, see a live preview next to the conversation, and make iterative edits. In a demonstration, the prompt “add a backflip to an iOS game” caused the model to modify Tricks.swift and add a Flip button that can be tapped while the character is mid-air. The short post does not specify supported iOS frameworks, model versions, or availability limitations.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** OpenAI’s Codex is an AI coding tool integrated into ChatGPT, and Codex Cloud provides a hosted environment where users can describe and edit software projects. Building and live-previewing native iOS apps has traditionally required a Mac with Xcode and Apple’s iOS simulator, which locked out users without that setup. The new Codex Cloud feature expands mobile access by letting users iterate on SwiftUI iOS projects directly from an iPhone browser or ChatGPT interface.

**「Impact」** The change lowers the setup barrier for iOS app prototyping by letting Codex Cloud users modify Swift source and preview changes from an iPhone without Xcode.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/">ChatGPT now lets you build iPhone apps right on your trusty ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex Cloud`, `#iOS development`, `#AI coding`, `#mobile development`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 Day-0 on vLLM-Omni: MoE Routing and Quantization Tradeoffs](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 is a 482B-parameter diffusion transformer that jointly generates video and stereo audio, and its 36 middle MoE layers dominate memory: each of 16 routing heads selects eight experts from its own bank of 256, so one token activates 128 of 4,096 routed experts. The vLLM-Omni team reports day-0 support and tests the same ten-second café prompt on eight B300s to explore precision, memory, and latency.

**「Solution」** In eight-way Ulysses, the authors shard experts by routing head: each worker owns two heads and all 512 experts, allowing local selection and reduction. A first all-to-all sends \[T/8,16,512\] activations, each worker scores 256 experts per head, runs the top eight, and a second all-to-all returns outputs. With FlashInfer routed experts, NVFP4 cut peak GPU memory from 173.42 GiB to 89.41 GiB \(48.4%\) while generation time stayed near 113 seconds; MXFP8 used 114.73 GiB. Mean RGB error versus native BF16 rose from 1.44 to 7.23, and audio/lip sync were not scored. Because quantization leaves attention unchanged, dense attention still scores 51.4 billion video-token pairs per head; Sol-Attn achieved 3.55×/3.31× speedup at 93,795 tokens on RTX PRO 6000/5090 while keeping audio/text blocks dense. Eight-GPU B300 median latency fell from 131.12 to 120.57 s, and four-GPU from 306.87 to 246.03 s, with exact match checks for dense BF16.

**「Takeaway」** Sharding routed experts by head and quantizing them to NVFP4 can preserve generation speed while cutting memory nearly in half, but the RGB error increase and limited validation scope mean precision-sensitive users must weigh the tradeoffs.

**Tags**: `#MoE diffusion inference`, `#vLLM-Omni`, `#quantization`, `#GPU memory`, `#video-audio generation`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, Reliable RL Training Across Hardware](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** As RL training clusters scale, rollout scheduling, policy weight synchronization, and draft-model staleness become bottlenecks. vime v0.4.0 addresses these by extending fully asynchronous rollout across nodes, adding online speculative decoding, sparse delta weight updates, and diagnostic tools, while bringing native Ascend NPU support and ROCm improvements.

**「Solution」** The release spreads request scheduling, scoring, and filtering across Ray nodes with a global scheduler that batches completed sample groups; PipelineRL pauses decoding during weight sync and reuses KV cache, so rollout time per step dropped 15.15% and end-to-end throughput rose 19.22% on Qwen3.5-35B-A3B across 2×16 NPUs. For weight updates, each Megatron worker bitwise-compares shards and sends only changed indices, reducing average payload by 99.33% \(56.87 GiB to 0.38 GiB\) and sync time by 60.2% on Qwen3-30B-A3B. Online speculative decoding trains DSpark and EAGLE3 draft models as the policy evolves; DSpark achieved a 2.02× rollout speedup and 1.21× full-step speedup, with acceptance length improving from 2.96 to 2.99 across rounds. New Weight Checker and Trace Replay tools verify initial sync and replay token probabilities to pinpoint train-rollout mismatches, while fault tolerance includes request-level abort/resumption, engine recovery, and sample reuse after interruption.

**「Takeaway」** vime v0.4.0 delivers a unified RL training workflow across CUDA, Ascend NPU, and ROCm, combining sparse weight synchronization, online draft adaptation, and consistency diagnostics to make large-scale distributed RL both faster and more reliable.

**Tags**: `#reinforcement learning`, `#speculative decoding`, `#weight synchronization`, `#distributed training`, `#vLLM`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Defense Department removes CXMT from Chinese military companies list](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The U.S. Department of Defense said it will remove Chinese memory chip maker Changxin Memory Technologies \(CXMT\) from its &quot;Chinese military companies&quot; list under Section 1260H, effective December 29, citing an August 18 federal appeals court ruling. The agency added that it could re-list the company for other or additional reasons.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The 1260H list designates entities the U.S. Defense Department considers Chinese military companies; the previous update was June 10, and this removal follows an Aug. 18 federal appeals court ruling in the Hesai Technology v. Department of Defense case.

**「Impact」** The delisting lifts the Defense Department’s procurement restriction on CXMT, though the Pentagon can re-list the company or add it to the export-controls entity list at any time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies">US removes ban from China ’s premiere memory... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#semiconductors`, `#defense policy`, `#sanctions`

---