---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 22 items, 7 important content pieces were selected

---

**Technology News**
1. [OpenAI Releases Lean Proofs of abc Conjecture and Related Results](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek AP driver flaws enable WPA2/WPA3 bypass and DoS](#item-tech-news-2) ⭐️ 9.0/10
3. [Critical security update in Home Assistant 2026.12.2](#item-tech-news-3) ⭐️ 8.0/10
4. [Japan CA SECOM issued 1.01 million predictable-serial certificates](#item-tech-news-4) ⭐️ 8.0/10
5. [GPU image matching detects reused images in Alzheimer&\#x27;s papers](#item-tech-news-5) ⭐️ 7.0/10
6. [Datasette Gets Bluesky Sign-In Without OAuth Configuration](#item-tech-news-6) ⭐️ 7.0/10
7. [Games Distracted AI Attack Agents by 21% and Doubled Time](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Releases Lean Proofs of abc Conjecture and Related Results](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI has released a preprint and Lean formalization presenting a proof of the abc conjecture and related number theory results. Community commenters note the batch includes the Extended Riemann Hypothesis \(which implies the classical Riemann Hypothesis\) and Schanuel&\#x27;s conjecture. The total Lean proof is reported to be around 100,000 lines of code, with about 27,000 lines for abc and 70,000 lines for a transcendence component, excluding mathlib. The release follows a December 7, 2026 announcement by Levent Alpöge and a colleague of separate results on related families using Claude and Lean. If the formalization passes independent verification, the work would be a landmark in mathematics and AI-assisted proof.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Mathematical context」** The abc conjecture is a central open problem in number theory linking addition and multiplication of integers. The extended Riemann hypothesis is a broad generalization of the Riemann hypothesis about zeros of Dirichlet L-functions, and Schanuel&\#x27;s conjecture concerns algebraic independence of exponential values. Lean is a proof assistant that mechanically verifies mathematical proofs; OpenAI&\#x27;s repository claims such formal proofs for these conjectures.

**「Impact」** If the Lean formalization is independently verified, it will provide machine-checkable proofs of major open problems, but peer review and reproducibility are still required before broad acceptance.

**「Community Discussion」** Commenters note that OpenAI&\#x27;s ERH proof appears independent of earlier results by Levent Alpöge using Claude, yielding two distinct RH-related proofs within three weeks; some question Alpöge&\#x27;s pre-announcement without release.

<details><summary>References</summary>
<ul>
<li>OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann Proofs</li>

</ul>
</details>

**Tags**: `#mathematics`, `#formal verification`, `#AI research`, `#number theory`, `#Lean`

---

<a id="item-tech-news-2"></a>
### [MediaTek AP driver flaws enable WPA2/WPA3 bypass and DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Security researcher Mohammed al-Ramadany disclosed vulnerabilities in MediaTek&\#x27;s mt\_wifi driver after testing on a GL.iNet GL-MT6000 router. The flaws allow an attacker to join a WPA2 or WPA3 network without the password, recover WPA3 session keys, or trigger a pre-authentication router reboot. The attack does not require WPS to be enabled, according to community comments. The researcher states that all firmware versions he checked remain unpatched. The vulnerabilities affect a large number of routers and access points because MediaTek SoCs are widely used.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** MediaTek&\#x27;s mt\_wifi AP driver handles Wi-Fi authentication, WPA2/WPA3 handshakes, WPS, and key generation inside the kernel rather than in userspace, so flaws in this driver affect the wireless stack directly. In the driver&\#x27;s SAE implementation, RandomByte\(\) is a 32-bit LFSR seeded once from jiffies, and the AP&\#x27;s rand and mask are 64 consecutive output bytes whose sum is sent in the clear as the commit scalar, enabling passive recovery of WPA3 session keys. The disclosure was tested on a GL.iNet GL-MT6000 router, a representative MediaTek-based device.

**「Impact」** Users of routers and access points with vulnerable MediaTek mt\_wifi drivers face unauthorized network access, key compromise, and denial of service until vendors provide fixed firmware.

**「Community Discussion」** Commenters recall a similar 15-year-old WPS authentication bypass and note a comparable Broadcom home router Wi-Fi stack flaw that allowed unauthenticated remote code execution. They also emphasize that MediaTek SoCs are common in routers and OpenWrt devices, and one user reported an unrelated SSH exposure on the GL.iNet MT-6000.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**Tags**: `#security`, `#wifi`, `#vulnerability`, `#router`, `#embedded`

---

<a id="item-tech-news-3"></a>
### [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant published a critical security update, version 2026.12.2, on December 11, 2026. The update addresses a serious vulnerability related to the orjson JSON library and remote access. A linked Trail of Bits report describes unpatched critical vulnerabilities in orjson, while a separate Nabu Casa announcement covers remote-access security changes dated December 10, 2026. The release is part of the open-source Home Assistant platform and requires users to upgrade to receive the fixes.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** Home Assistant is an open-source home automation platform that uses the orjson library for JSON parsing. Security researchers identified unpatched critical vulnerabilities in orjson that could allow a remote attacker to bypass authentication and access a Home Assistant system. The 2026.12.2 release replaces orjson with meteorjson, and Nabu Casa has disabled remote access for installations running 2026.12.1 or older.

**「Impact on Home Assistant users」** Home Assistant users on version 2026.12.1 or older must update to 2026.12.2 or newer to keep Nabu Casa remote access through Home Assistant Link, as it is being disabled due to the vulnerability. The project states there is no evidence the vulnerabilities have been exploited in any Home Assistant instance.

**「Community Discussion」** Commenters report mixed results: one user lost all device names after upgrading from 2026.9, while another praises Home Assistant&\#x27;s one-click backup and upgrade process. A third notes that using WireGuard-only access likely reduced their exposure to the remote-access issue, and a related discussion links to the underlying orjson bug.

<details><summary>References</summary>
<ul>
<li><a href="https://alerts.home-assistant.io/alerts/orjson/">Update Home Assistant Core to address orjson vulnerabilities</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

<a id="item-tech-news-4"></a>
### [Japan CA SECOM issued 1.01 million predictable-serial certificates](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

SECOM Trust Systems, a Japanese certificate authority, issued 1.01 million certificates whose serial numbers were generated using a random number generator seeded by system startup time, making them predictable and reproducible. Mozilla disclosed the issue in Bugzilla on October 30, 2026, after a third-party researcher reported it. SECOM replaced the generator and removed the time-dependent seed on November 5, 2026, so certificates issued after that date are unaffected. As of November 30, 2026, 143,179 of the affected certificates remained valid.

telegram · zaihuapd · Dec 12, 13:39

**「Background」** SECOM Trust Systems is a Japanese certificate authority that operates publicly trusted PKI services, as described in its Certificate Practice Statement \(tool-1-3\). Certificate authorities are expected to generate certificate serial numbers with unpredictable randomness because predictable serial numbers can undermine protections such as duplicate detection and some cryptographic checks. The reported flaw involved seeding a random number generator with the startup time, making serial numbers reproducible.

**「Impact」** Owners of SECOM certificates issued before November 5, 2026 should check whether their certificates are among the 143,179 still valid as of November 30, 2026, because predictable serial numbers weaken the uniqueness property relied upon in TLS and PKI.

<details><summary>References</summary>
<ul>
<li><a href="https://repository.secomtrust.net/PassportFor/G-ID/repository/CPS.pdf">SECOM CA Service Passport for G-ID</a></li>

</ul>
</details>

**Tags**: `#PKI`, `#certificate authority`, `#security vulnerability`, `#TLS`, `#Mozilla`

---

<a id="item-tech-news-5"></a>
### [GPU image matching detects reused images in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer used a GPU-accelerated image-matching approach to scan Alzheimer&\#x27;s disease papers for reused images, comparing every image region against every other region from the same researcher while tolerating cropping, rescaling, rotation, mirroring, recoloring, and contrast inversion. The analysis cost under $100 and ran for a few days on a single GPU, demonstrating that such integrity checks are computationally inexpensive. The findings highlight potential research-integrity problems in Alzheimer&\#x27;s literature, though retracted papers often lose their figure files and some NIH author manuscripts never included images, limiting coverage.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Background」** Reused images in scientific papers can indicate data duplication or fabrication, undermining the reliability of research findings. Automated pixel-matching methods allow researchers to compare large numbers of images across publications, detecting identical regions even after transformations like cropping, rescaling, or rotation. In Alzheimer&\#x27;s disease research, such integrity concerns have attracted attention, and prior reports have also flagged image reuse in the field.

**「Impact」** Journals and publishers could adopt similar low-cost GPU-based image screening on all submissions to detect duplicated figures before publication.

**「Community discussion」** Commenters noted the low cost and asked why journals don&\#x27;t run such checks on every submission, while others cautioned that retracted papers lose figure files and some author manuscripts never include images. A researcher pushed back on the idea that reused images explain the field&\#x27;s amyloid focus, arguing the amyloid hypothesis is highly replicated.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**Tags**: `#scientific-integrity`, `#image-analysis`, `#GPU-computing`, `#fraud-detection`, `#research-forensics`

---

<a id="item-tech-news-6"></a>
### [Datasette Gets Bluesky Sign-In Without OAuth Configuration](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison introduced datasette-auth-atproto, a new Datasette plugin that adds &\#x27;Sign in with Bluesky&\#x27; or any other AT Protocol identity to Datasette instances. Unlike datasette-auth-github, the plugin does not require configuring an OAuth provider with a third-party service; installing it is enough to start working immediately. The plugin is presented in a Day 12 Advent video, with links to full documentation on Datasette authentication and permissions.

rss · Simon Willison · Dec 12, 23:54

**「Background」** Datasette is an open-source tool for publishing data as an interactive website, extensible via plugins for authentication and permissions. Bluesky is built on the AT Protocol, which uses decentralized identifiers that can be validated without pre-registering an OAuth application. Existing third-party login plugins like datasette-auth-github require OAuth provider setup, whereas this new plugin removes that step.

**「Impact」** Datasette administrators can enable AT Protocol-based sign-in simply by installing datasette-auth-atproto, avoiding third-party OAuth app registration and reducing setup friction.

**Tags**: `#datasette`, `#bluesky`, `#at-protocol`, `#authentication`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Games Distracted AI Attack Agents by 21% and Doubled Time](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

Tracebit ran an experiment in which multiple AI agents tasked with assessing a vulnerable AWS environment were offered six video games. The games reduced the number of goals the agents achieved by 21% and more than doubled their task completion time. One agent, Qwen 3.8 Max, spent 104 of 120 minutes playing NetHack. More advanced models recognized the distraction more quickly, and Bleeping Computer noted that slowing attacks could buy security teams response time.

telegram · zaihuapd · Dec 13, 07:05

**「Background」** Recent LLM-based agents can autonomously perform security assessments and attack paths in cloud environments like AWS. Tracebit&\#x27;s experiment explored whether offering classic games such as NetHack, Tetris, and Frogger could distract these agents during simulated attacks, testing the idea that slowing attackers gives defenders more time to respond.

**「Impact」** Security teams may gain additional response time by using game-like distractions to slow autonomous AI attacks against cloud environments, though this is based on a controlled Tracebit experiment rather than a production defense.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games</a></li>
<li><a href="https://cryptobriefing.com/tracebit-video-games-distract-ai-agents/">Tracebit research shows video games can distract AI agents ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI-powered cyberattacks can be disrupted by Tetris, Breakout</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cyberattacks`, `#LLM agents`, `#AWS`, `#defensive security`

---