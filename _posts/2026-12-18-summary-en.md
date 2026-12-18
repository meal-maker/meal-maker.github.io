---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 37 items, 18 important content pieces were selected

---

**Technology News**
1. [Mistral 5 Nano and Flash Released with Strong Benchmarks](#item-tech-news-1) ⭐️ 8.0/10
2. [Canada Passes Bill C-22, Sparking Privacy and Tech Policy Concerns](#item-tech-news-2) ⭐️ 8.0/10
3. [Keycloak authentication bypass/account takeover vulnerability \(CVE-2026-127227\)](#item-tech-news-3) ⭐️ 8.0/10
4. [Magnolia: Free European Post-Quantum CA Using Merkle Tree Certificates and ACME](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic Launches Claude Conjectures for AI-Generated Biology Hypotheses](#item-tech-news-5) ⭐️ 8.0/10
6. [CVE-2026-128988: PHP Shell Escaping Bypass via Legacy Charsets](#item-tech-news-6) ⭐️ 8.0/10
7. [Linux &\#x27;Dirty Wrap&\#x27; kTLS Flaw Enables Local Root Escalation](#item-tech-news-7) ⭐️ 8.0/10
8. [OpenCode v2.6.0 Swaps Electron for Rust Rune, 15x Faster Startup](#item-tech-news-8) ⭐️ 7.0/10
9. [1Password Autofill Leaks Name, Email, and Partial Card Numbers](#item-tech-news-9) ⭐️ 7.0/10
10. [Unshredding the Epstein Files with AI Reconstruction](#item-tech-news-10) ⭐️ 7.0/10
11. [Go 1.28 Release Candidate Announced with Tooling and Syntax Changes](#item-tech-news-11) ⭐️ 7.0/10
12. [Tesla and SpaceX Solar Fabs Revealed by ChipBook Data](#item-tech-news-12) ⭐️ 7.0/10
13. [CICC Report: Hongguo Reaches 224M DAU, 173 Minutes Daily](#item-tech-news-13) ⭐️ 7.0/10
14. [EU Fines TikTok €1.91 Billion Under DSA for Addictive Design](#item-tech-news-14) ⭐️ 7.0/10
15. [Anthropic Opens Zero Data Retention Public Beta for Claude-Based Products](#item-tech-news-15) ⭐️ 7.0/10

**Financial News**
1. [U.S. Senate passes bill to ban Chinese vehicles through 2042, awaits House vote](#item-finance-news-1) ⭐️ 8.0/10
2. [Global Carbon Project forecasts 0.9% fall in China&\#x27;s 2026 CO2 emissions](#item-finance-news-2) ⭐️ 7.0/10
3. [China Fines Kuaishou 417 Million Yuan Over Unverified &\#x27;Ghost Restaurant&\#x27; Listings](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Mistral 5 Nano and Flash Released with Strong Benchmarks](https://mistral.ai/news/mistral-5/) ⭐️ 8.0/10

Mistral has announced Mistral 5 Nano and Flash. Reported benchmarks show Nano scoring 64 on the AA cyber index, tying Kimi K3.1, and it is locally runnable on modest hardware such as a DGX Spark or Strix Halo using 5-bit or 6-bit quantization. Flash achieved an A on a data analytics exam with 41/43 correct, outperforming models in its price class like Haiku 5.5 \(B\), DeepSeek V4.1 Flash \(A-\), and Muse Ember 1.1 \(B+\). The release is a major improvement over Mistral&\#x27;s previous models, which scored C or D+ on the same exam, and commenters note significant parameter efficiency gains, though the models remain below the overall Pareto frontier.

hackernews · terramex · Dec 17, 18:33 · [Discussion](https://news.ycombinator.com/item?id=50940325)

**「Context」** Mistral AI is a Paris-based AI lab known for releasing open-weight models, but some earlier models such as Mistral Large 4 and Nemotron 3.5 Super VL were considered less competitive on benchmarks. The new Mistral 5 Nano and Flash models, introduced under the &\#x27;NemoChonks&\#x27; family, are jointly pretrained with NVIDIA and offered under a flexible open-weight license.

**「Impact」** Developers can run Nano locally on relatively modest hardware for always-on security scanning and auditing, while Flash offers competitive data analytics performance within its price class. However, real-world performance still needs validation.

**「Community Discussion」** Community reaction is largely positive, with praise for Nano&\#x27;s cybersecurity benchmark and local runnability and Flash&\#x27;s data analytics exam score, though some commenters caution that real-world performance remains uncertain and that the models still fall short of the overall Pareto frontier.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-5/">Mistral 5. Nano and Flash</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#Mistral`, `#machine learning`, `#benchmarks`

---

<a id="item-tech-news-2"></a>
### [Canada Passes Bill C-22, Sparking Privacy and Tech Policy Concerns](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake) ⭐️ 8.0/10

Canada&\#x27;s Bill C-22 has passed, raising major concerns about privacy, data retention, and its impact on technology companies and AI systems. Critics describe the bill as &\#x27;privacy-destroying,&\#x27; and a related Hacker News thread reports that companies are leaving Canada in response, including VPN provider Windscribe. The source also links to an analysis by law professor Michael Geist arguing that Bill C-22 creates a &\#x27;data target&\#x27; contrary to the government&\#x27;s own cyber security threat assessment. The passage is characterized as a generational mistake, though no enactment date or specific provisions are detailed in the source item.

hackernews · laurex · Dec 17, 14:24 · [Discussion](https://news.ycombinator.com/item?id=50936183)

**「Background」** Bill C-22 is Canadian federal legislation that establishes a lawful access framework, requiring telecommunications, internet, and social media companies to adapt their systems to enable police and the Canadian Security Intelligence Service to access user data with a warrant. The bill passed the Senate in its House of Commons version and subsequently received royal assent, becoming law. It has drawn criticism for potentially weakening encryption and creating data retention and cybersecurity risks.

**「Impact」** Canadian VPN provider Windscribe publicly warned that Bill C-22 could force providers to collect identifying user logs, breaking their privacy commitments and forcing relocation outside Canada, while tech companies warn that AI, encrypted communications, fintech, and cloud services may be deployed elsewhere to avoid mandatory access or surveillance vulnerabilities.

**「Community Discussion」** Commenters express both frustration and calls for action: one notes the historical pattern of legislative overreach spurring digital rights organizing, while another urges opposition to pending Bill C-34, which could affect zero-data-retention AI models and broadly defines chatbot services. Some demand a sober clause-by-clause analysis rather than catastrophizing, and others argue developers should shift toward decentralized, encrypted applications.

<details><summary>References</summary>
<ul>
<li><a href="https://progresschamber.org/news/bill-c-22-clears-final-legislative-hurdle/">Bill C - 22 Clears Final Legislative Hurdle - Chamber of Progress</a></li>
<li><a href="https://www.michaelgeist.ca/2026/12/lawful-access-vs-cyber-security-how-bill-c-22-creates-the-data-target-the-governments-own-threat-assessment-warns-about/">Lawful Access vs. Cyber Security: How Bill C - 22 Creates the Data ...</a></li>
<li><a href="https://ici.radio-canada.ca/rci/en/news/2253973/facing-mounting-backlash-anandasangaree-says-u-s-tech-companies-are-misinterpreting-his-lawful-access-bill">Opponents argue bill could compromise their encryption services.</a></li>
<li><a href="https://menafn.com/1111131735/Yanik-Guillemette-Bill-C-22-Could-Trigger-A-Canadian-Tech-Exodus-As-AI-Cloud-And-Cybersecurity-Companies-Reevaluate-Canada">Yanik Guillemette: Bill C - 22 Could Trigger A Canadian Tech Exodus...</a></li>
<li><a href="https://www.durhamregion.com/globenewswire/yanik-guillemette-bill-c-22-sparks-international-alarm-as-tech-giants-and-vpn-providers-warn-canada-risks-digital-flight/article_c2d8467a-a221-5fc2-8563-21397736b4cc.html">Yanik Guillemette: Bill C - 22 Sparks International Alarm as Tech Giants...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#legislation`, `#Canada`, `#technology-policy`, `#AI`

---

<a id="item-tech-news-3"></a>
### [Keycloak authentication bypass/account takeover vulnerability \(CVE-2026-127227\)](https://nvd.nist.gov/vuln/detail/cve-2026-127227) ⭐️ 8.0/10

A critical authentication bypass and account takeover vulnerability has been disclosed in Keycloak, a widely used open-source identity and access management system. The vulnerability is tracked as CVE-2026-127227 and has been referenced in an NVD entry and a CERT-EU security advisory. The advisory indicates potential severe impact, though specific technical details such as affected versions and exploit method are not fully detailed in the available snippet. Users of Keycloak should consult the CERT-EU advisory for remediation guidance.

hackernews · mahmoudimus · Dec 17, 20:44 · [Discussion](https://news.ycombinator.com/item?id=50942394)

**「Background」** Keycloak is an open-source identity and access management system that supports identity brokering, allowing users to sign in with external providers such as Google or Apple. When a broker login flow completes, Keycloak records that the flow finished in the authentication session without tracking which user completed it. As a result, a remote attacker with a valid brokered account can manipulate the active user in the session to bypass authentication and take over arbitrary realm accounts, including administrators.

**「Impact」** Keycloak deployments using identity brokering or passkeys are exposed to account takeover: an attacker can authenticate as any local user, including a realm administrator, without that user&\#x27;s password or multi-factor authentication.

**「Community Discussion」** Community comments highlight practical upgrade pitfalls, such as a large EVENT\_ENTITY table causing long index creation that can lock the database and make Keycloak unusable, with a suggestion to truncate events and set expiration before upgrading. Some users note the flaw allows switching users via passkeys and federated login and may affect non-RedHat Keycloak deployments, while others express concern about Keycloak&\#x27;s complexity and recurring security issues.

<details><summary>References</summary>
<ul>
<li><a href="https://access.redhat.com/security/cve/cve-2026-127227">CVE-2026-127227 - Red Hat Customer Portal</a></li>
<li><a href="https://cert.europa.eu/publications/security-advisories/2026-029/pdf">Critical Vulnerability in Keycloak 2026-12-17 - cert.europa.eu</a></li>
<li><a href="https://github.com/keycloak/keycloak/issues/56244">[ CVE - 2026 - 127227 ] Account takeover in 26.8.2: post-broker login ...</a></li>
<li><a href="https://blog.ostorlab.co/keycloak-broker-account-takeover-cve-2026-127227.html">Keycloak Identity Brokering Account Takeover ( CVE - 2026 - 127227 )</a></li>

</ul>
</details>

**Tags**: `#security`, `#authentication`, `#keycloak`, `#vulnerability`, `#identity-management`

---

<a id="item-tech-news-4"></a>
### [Magnolia: Free European Post-Quantum CA Using Merkle Tree Certificates and ACME](https://blog.magnolia-ca.eu/hello/) ⭐️ 8.0/10

Magnolia, a new free certificate authority operated in Europe, has been announced for issuing post-quantum certificates. It uses Merkle Tree Certificates and supports ACME issuance, with the goal of helping developers and security engineers prepare for quantum-resistant infrastructure. The announcement highlights the CA&\#x27;s European operation and free availability as key features. Technical details beyond the use of MTCs and ACME, such as launch dates or performance metrics, are not provided.

hackernews · toomuchtodo · Dec 17, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50942178)

**「Background: Merkle Tree Certificates and ACME」** The ACME protocol automates certificate issuance, and Merkle Tree Certificates \(MTCs\) batch many certificates into a single published Merkle tree, reducing size and overhead while making transparency an issuance property. Let&\#x27;s Encrypt has described a post-quantum future involving MTCs, and Cloudflare has launched an experiment with Chrome to evaluate fast, scalable, quantum-ready MTCs.

**「Impact」** The announcement gives developers and security engineers a concrete, free, EU-operated option to obtain post-quantum certificates via ACME using Merkle Tree Certificates, which may accelerate testing of quantum-resistant deployments.

**「Community Discussion」** Community discussion includes a caution that &\#x27;post-quantum&\#x27; reflects the absence of publicly disclosed attacks rather than proof of quantum resistance, alongside praise for the team&\#x27;s expertise. Practical questions focus on ACME issuance polling behavior with batched Merkle Tree Certificates, and one commenter hopes the CA will allow ccTLD operators to issue intermediates.

<details><summary>References</summary>
<ul>
<li><a href="https://letsencrypt.org/2026/06/03/pq-certs">A Post - Quantum Future for Let&#x27;s Encrypt - Let&#x27;s Encrypt</a></li>
<li><a href="https://blog.cloudflare.com/tag/tls/">Posts tagged &quot;TLS&quot; — Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#certificate authority`, `#PKI`, `#Merkle Tree Certificates`, `#ACME`

---

<a id="item-tech-news-5"></a>
### [Anthropic Launches Claude Conjectures for AI-Generated Biology Hypotheses](https://www.anthropic.com/conjectures) ⭐️ 8.0/10

Anthropic has announced Claude Conjectures, an initiative in which the company&\#x27;s AI generates novel biological research hypotheses and a grant program funds experimental validation. The program is positioned as a demonstration that AI can contribute original scientific ideas, moving beyond summarization or execution of existing work. Grants are intended to let external researchers test the AI-generated conjectures in laboratory settings. Experimental confirmation of the hypotheses has not yet been reported.

hackernews · acossta · Dec 17, 17:05 · [Discussion](https://news.ycombinator.com/item?id=50938868)

**「Background」** Anthropic, the company behind Claude, has launched a program in which AI agents comb through publicly available genomics data to generate novel biological hypotheses. The company is inviting external scientists to explore and experimentally validate these hypotheses through a grant-supported research effort.

**「Impact」** Researchers in biology may gain a new funding route to experimentally test AI-generated hypotheses, though validation has not yet been confirmed.

**「Community discussion」** Comments highlight that AI hypotheses still require external wet labs, with skepticism about whether the $120,000 cash and $100,000 in Claude credits per conjecture covers real experimental costs. Some also frame the program as a move to legitimize Anthropic&\#x27;s models for pharmaceutical applications rather than purely open scientific exploration.

<details><summary>References</summary>
<ul>
<li><a href="https://fortune.com/2026/12/17/anthropic-claude-ai-agents-biology-discoveries-conjectures-100-million-grants/">Anthropic &#x27;s AI agents make tens of thousands of possible... | Fortune</a></li>
<li><a href="https://www.nytimes.com/2026/12/17/science/anthropic-conjectures-biology-ai.html">Anthropic Releases a Trove of Hypotheses in Biology , Generated by...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#biology`, `#scientific-discovery`, `#Anthropic`, `#large-language-models`

---

<a id="item-tech-news-6"></a>
### [CVE-2026-128988: PHP Shell Escaping Bypass via Legacy Charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) ⭐️ 8.0/10

CVE-2026-128988 is a critical command injection vulnerability in PHP&\#x27;s shell escaping, as disclosed in security advisory GHSA-8w5p-3fr7-83xp. The flaw stems from a bypass in shell escaping when handling legacy charsets, allowing an attacker to inject commands. PHP is widely used, so developers should treat this as a prompt update requirement. The supplied item does not include specific affected PHP versions or remediation steps.

hackernews · petecooper · Dec 17, 14:22 · [Discussion](https://news.ycombinator.com/item?id=50936130)

**「Background」** PHP&\#x27;s shell escaping functions are designed to neutralize characters that could be interpreted by an OS shell, but their correct operation depends on reliably measuring character lengths in the input string. The advisory states that php\_escape\_shell\_cmd\(\) uses php\_mblen\(\) and the process LC\_CTYPE locale to determine each character&\#x27;s length; when a legacy, non-UTF-8 locale is active, certain byte sequences can be misinterpreted, allowing shell metacharacters to remain unescaped and leading to OS command injection \(CWE-78\). This is tracked as CVE-2026-128988 and affects environments that still rely on legacy charset locales rather than UTF-8.

**「Impact」** Developers using PHP&\#x27;s escapeshellcmd\(\), escapeshellarg\(\), or the mail\(\) fifth argument with legacy multibyte charsets \(GBK, GB18030, Big5, Shift\_JIS\) can have shell metacharacters bypass escaping, enabling command injection. CISA does not list the flaw as known exploited and EPSS shows no exploit probability, indicating low observed exploitation so far.

**「Community Discussion」** Commenters note that non-UTF-8 system locales, especially for CJK languages, are still used by legacy applications and can be affected by such charset handling issues. One commenter reports the fix took about five minutes across six servers, while another observes that the bug had seven unrelated reporters and speculates recent LLM-based discovery may be involved.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command ...</a></li>
<li><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">Shell escaping bypass with legacy charsets can lead to command...</a></li>
<li><a href="https://news.resiliencesecurities.com/cve/CVE-2026-128988">CVE - 2026 - 128988 : Shell escaping bypass... | Resilience Intel</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-128988">CVE - 2026 - 128988 - vulnerability database | Vulners.com</a></li>

</ul>
</details>

**Tags**: `#PHP`, `#security`, `#command injection`, `#charset`, `#CVE`

---

<a id="item-tech-news-7"></a>
### [Linux &\#x27;Dirty Wrap&\#x27; kTLS Flaw Enables Local Root Escalation](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html?hl=zh-CN&amp;amp;m=1) ⭐️ 8.0/10

Security researcher Juan Agustin Niccolini publicly released exploit code for &\#x27;Dirty Wrap&\#x27; \(CVE-2026-145930\), a vulnerability in the Linux kernel TLS subsystem \(kTLS\). The flaw lets a local unprivileged user modify read-only files in the memory page cache and escalate to root, and it has been verified on six major distribution families under default configurations. Affected systems include unpatched Linux kernels v4.20 through v7.4-rc6 and some backported kernels such as RHEL 8.10, specifically RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10, Debian 12/13, and Ubuntu 24.04. RHEL/CentOS 6 and 7 are unaffected, and Ubuntu 26.04 is typically difficult to exploit because tls module loading is restricted by default. The issue is not remotely exploitable, but requires local code execution and a loaded tls module; on Docker hosts with tls loaded, container escape is also possible.

telegram · zaihuapd · Dec 17, 03:32

**「Background」** Linux&\#x27;s kTLS subsystem handles TLS processing inside the kernel, while the page cache keeps file data in memory for performance. &\#x27;Dirty Wrap&\#x27; abuses the kTLS path to alter read-only cached pages, turning a local unprivileged process into a root-equivalent threat.

**「Impact」** Organizations running affected RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8-10, Debian 12/13, or Ubuntu 24.04 should treat any local user or compromised process on a host with tls loaded as able to gain root, and Docker hosts with tls loaded face container escape risk.

**Tags**: `#linux`, `#security`, `#vulnerability`, `#privilege-escalation`, `#kernel`

---

<a id="item-tech-news-8"></a>
### [OpenCode v2.6.0 Swaps Electron for Rust Rune, 15x Faster Startup](https://opencode.ai/changelog/v2.6.0) ⭐️ 7.0/10

OpenCode v2.6.0 replaces its Electron desktop app with the Rust-based Rune framework, moving to a native desktop and web implementation. The change is motivated by substantially faster startup and lower memory usage. Windows warm-startup measurements show first paint improving from 556 ms to 38.1 ms \(14.6x\) and editable/input readiness from 597 ms to 40.0 ms \(14.9x\). Specific memory savings are mentioned but not quantified in the available content. The migration reflects a larger trend toward avoiding a full browser engine in desktop applications.

hackernews · wondersky · Dec 17, 15:01 · [Discussion](https://news.ycombinator.com/item?id=50936753)

**「Background」** Electron is a widely used desktop app framework that bundles the Chromium browser engine and Node.js, enabling web technologies for desktop but adding substantial memory and startup overhead. Rune is a Rust-based framework used by OpenCode to render native desktop and web interfaces without bundling Chromium. The v2.6.0 changelog says the desktop app and embedded Web UI now run on Rune instead of Electron and SolidJS, with automatic migration from v2.5.1.

**「Community Discussion」** Commenters largely welcomed the shift, citing improved memory efficiency and native performance, though some pointed out Rust&\#x27;s slow compilation and large disk footprint as tradeoffs. Others discussed alternative languages such as Go, Clojure, and Idris2, indicating broader developer interest in memory-conscious stacks.

<details><summary>References</summary>
<ul>
<li><a href="https://opencode.ai/changelog/v2.6.0">Goodbye Electron : Native Desktop and Web on Rune | OpenCode</a></li>
<li><a href="https://github.com/anomalyco/opencode/releases">Releases · anomalyco/ opencode · GitHub</a></li>

</ul>
</details>

**Tags**: `#desktop-apps`, `#rust`, `#electron`, `#performance`, `#developer-tools`

---

<a id="item-tech-news-9"></a>
### [1Password Autofill Leaks Name, Email, and Partial Card Numbers](https://www.terra.security/blog/1leak-1password-autofill-leak) ⭐️ 7.0/10

1Password&\#x27;s autofill functionality was found to leak users&\#x27; names, email addresses, and partial card numbers. The disclosure describes a concrete vulnerability in the password manager&\#x27;s browser extension, which triggered substantial security discussion. The leak exposed sensitive personal and financial information during normal autofill operations. The incident has renewed concerns about the security of password manager browser extensions and the underlying browser security model. The item does not include patch or version-specific details.

hackernews · mkmk · Dec 17, 17:43 · [Discussion](https://news.ycombinator.com/item?id=50939439)

**「Background」** Password managers store credentials and other sensitive data in an encrypted vault and can automatically fill forms on matching websites. Browser extensions operate with elevated access to visited pages, so an unlocked vault may expose saved items to page scripts if the autofill logic is not properly isolated. This report describes a scenario where 1Password&\#x27;s autofill menu disclosed name, email addresses, and partial card numbers to any page while the vault was unlocked.

**「Impact」** Users relying on 1Password&\#x27;s browser autofill may have had their name, email address, and partial card number exposed during autofill interactions. The item does not specify affected browsers or versions.

**「Community Discussion」** Commenters disagreed on whether the flaw is specific to 1Password or reflects a broader browser security model issue, with some urging users to avoid browser extensions and use native autofill. Others noted similar risks in Bitwarden and suggested mitigations such as shorter vault lock timers and clipboard clearing, while one commenter asked whether the issue affects all browsers or only Chromium-based ones.

<details><summary>References</summary>
<ul>
<li><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">1 Password Autofill Leaked Name , Email &amp; Card Digits</a></li>
<li><a href="https://www.itechguides.com/how-password-managers-generate-autofill-and-protect-strong-passwords/">How Password Managers Generate, Autofill , and Protect Strong...</a></li>

</ul>
</details>

**Tags**: `#security`, `#password manager`, `#browser extension`, `#vulnerability`, `#1Password`

---

<a id="item-tech-news-10"></a>
### [Unshredding the Epstein Files with AI Reconstruction](https://thijs.net/posts/epstein-files-unshredded) ⭐️ 7.0/10

A project at jmail.world/jshred is reconstructing shredded FBI documents from the Jeffrey Epstein case using software and AI techniques applied to 109 pages of photographs of individual pieces released by the DOJ. The documents were discovered on Epstein&\#x27;s private island two days after his death, and the open-source effort is credited primarily to developer Thijs \(@thijs\), with Jmail dev members involved. The reconstruction work has drawn notable attention on Hacker News for its forensic and public-interest value. The project aims to recover previously unreadable content from the shredded evidence, potentially shedding light on the case.

hackernews · dvrp · Dec 17, 04:44 · [Discussion](https://news.ycombinator.com/item?id=50930817)

**「Context」** After Jeffrey Epstein died in 2019, FBI agents found shredded documents on his private island and photographed the individual pieces; the DOJ later released 109 pages of those scans. The FBI attempted to reconstruct the papers but left many fragments unrecovered. In late 2025, Stanford computer science student Thijs Simonian used OpenAI&\#x27;s Astra AI agent with ChatGPT to reassemble the shredded Epstein files, reportedly achieving more complete reconstructions than the FBI.

**「Impact」** The available tool and reconstructed images offer a concrete method for forensic analysts, journalists, and the public to examine previously unreadable Epstein-related documents, potentially aiding ongoing investigations and accountability efforts. The effectiveness for other shredded document cases remains unstated in the available materials.

**「Community Discussion」** Comments on Hacker News largely praise the technical feat and express hope that it helps victims get justice, with one user suggesting it deserves honorary special agent status. Another commenter notes the cautious language in Epstein&\#x27;s emails regarding underage sex, while one user questions the caption for photo 109/182 as potentially negligent.

<details><summary>References</summary>
<ul>
<li><a href="https://thijs.net/posts/epstein-files-unshredded">Unshredding the Epstein Files - Thijs&#x27;s Portfolio</a></li>
<li><a href="https://nypost.com/2026/12/17/business/stanford-student-reassembles-shredded-documents-seized-from-jeffrey-epsteins-island-with-chatgpt-beating-the-fbi/">Stanford student reassembles shredded documents seized from ...</a></li>
<li><a href="https://futurism.com/artificial-intelligence/hundreds-shredded-epstein-documents-reassembled-ai">Hundreds of Shredded Epstein Documents Reassembled Using AI</a></li>

</ul>
</details>

**Tags**: `#machine learning`, `#computer vision`, `#document reconstruction`, `#forensics`, `#open source`

---

<a id="item-tech-news-11"></a>
### [Go 1.28 Release Candidate Announced with Tooling and Syntax Changes](https://go.dev/doc/go1.28) ⭐️ 7.0/10

Go 1.28 Release Candidate has been released, serving as a pre-final version of the next major Go release. Community discussion highlights a new vetfiles tooling feature that makes the analysis framework easier to share across libraries, along with gofmt no longer rewriting ASCII quote sequences. The release also introduces a brace-based initialization syntax, such as var origin Point = \{\} and var ptr \*Point = \{1, 2\}, which some developers compare unfavorably to C++ initialization complexity.

hackernews · typical182 · Dec 17, 17:08 · [Discussion](https://news.ycombinator.com/item?id=50938897)

**「Background」** Go is a programming language designed for fast compilation and quick code-test-debug cycles, letting developers focus on problem solving rather than tooling. A release candidate such as Go 1.28 is a near-final build published for testing and feedback ahead of the official release, and it may still contain bugs that are fixed before the final version.

**「Impact」** Go 1.28&\#x27;s advanced profile-guided optimization \(PGO\) features let development teams evaluate automated profile collection and CI/CD integration now; the new workflow is reported to achieve 10–15% performance gains. Production use should await the final stable release, since this is only a release candidate.

**「Community Discussion」** Commenters generally praise Go&\#x27;s concurrency model and welcome the vetfiles and gofmt changes, while the new brace initialization syntax draws criticism as reminiscent of C++ initialization complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://go.dev/">The Go Programming Language</a></li>
<li><a href="https://techbytes.app/posts/go-1-28-performance-pgo-production-guide/">Go 1.28 Release: PGO Performance Guide for Production</a></li>

</ul>
</details>

**Tags**: `#go`, `#programming-languages`, `#release-candidate`, `#software-engineering`, `#open-source`

---

<a id="item-tech-news-12"></a>
### [Tesla and SpaceX Solar Fabs Revealed by ChipBook Data](https://newsletter.semianalysis.com/p/ingot-we-trust-musks-moves-towards) ⭐️ 7.0/10

Semianalysis used ChipBook data to investigate Tesla&\#x27;s Fort Bend and SpaceX&\#x27;s Bastrop solar fabs, revealing significant U.S. solar manufacturing capacity and technology choices. The tools arrived years early, and the facilities show a split between heterojunction \(HJT\) and tunnel oxide passivated contact \(TOPCon\) solar cell technologies. The data identify 2,102 crystal pullers, which translate into substantial gigawatts of ingot and wafer production along with corresponding land requirements. These findings indicate Musk&\#x27;s companies are building toward U.S. solar supply chain leadership.

rss · Semianalysis · Dec 17, 15:05

**「Background」** Tesla has been advancing a large solar manufacturing project in Fort Bend County, Texas, called Project Crystal Sun, with a $10.1 billion filing and earthworks on a roughly 3,000-acre site; SpaceX has also confirmed a Terafab chip plant nearby in Bastrop. The Semianalysis analysis uses ChipBook equipment data to examine these facilities&\#x27; manufacturing choices, including the split between heterojunction \(HJT\) and tunnel oxide passivated contact \(TOPCon\) solar cell technologies and the number of crystal pullers used to produce silicon ingots.

**「Impact」** Tesla&\#x27;s Fort Bend and SpaceX&\#x27;s Bastrop facilities appear to constitute a significant, previously underreported U.S. solar manufacturing expansion, involving 2,102 crystal pullers and a mix of HJT and TOPCon production lines, which could materially increase domestic solar wafer and module capacity and shift technology supply chains.

<details><summary>References</summary>
<ul>
<li><a href="https://www.teslarati.com/tesla-begins-10b-project-solar-panel-manufacturing-project/">Tesla begins groundworks on $10B &#x27;Project Crystal Sun&#x27; in Texas</a></li>
<li><a href="https://www.teslarati.com/inside-teslas-secretive-10-billion-project-crystal-sun-filing/">Inside Tesla’s secretive $10 Billion “Project Crystal Sun” filing</a></li>

</ul>
</details>

**Tags**: `#solar manufacturing`, `#hardware`, `#supply chain`, `#Tesla`, `#SpaceX`

---

<a id="item-tech-news-13"></a>
### [CICC Report: Hongguo Reaches 224M DAU, 173 Minutes Daily](https://weibo.com/1642634100/RwmRiDDh3) ⭐️ 7.0/10

CICC&\#x27;s report states Hongguo short drama platform reached 224 million daily active users in November, with average daily usage of 173 minutes per person, exceeding Douyin, Bilibili, WeChat, and Xiaohongshu. ByteDance has formed a closed loop by using Seedance and Jimeng for AI production tools, Fanqie for IP supply, and Douyin and Hongguo for distribution and monetization. In October, the top five Hongguo total chart were all AI short dramas, and ByteDance&\#x27;s overseas app PineDrama had monthly active users over 45 million. According to QuestMobile data cited in the report, as of May 2026, Hongguo free short drama monthly active users reached 356 million, up 79.1% year over year.

telegram · zaihuapd · Dec 17, 10:04

**「Background」** CICC \(China International Capital Corporation\) is a Chinese investment bank that issues sector research reports. Hongguo is a short drama platform in ByteDance&\#x27;s ecosystem, where AI tools like Seedance and Jimeng are used to produce short drama content.

**「Impact」** Because Hongguo&\#x27;s daily usage exceeds Douyin, Bilibili, WeChat, and Xiaohongshu, incumbents may face pressure to adopt AI short drama formats or risk losing user time.

**Tags**: `#AI短剧`, `#字节跳动`, `#红果`, `#用户数据`, `#科技行业`

---

<a id="item-tech-news-14"></a>
### [EU Fines TikTok €1.91 Billion Under DSA for Addictive Design](https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act?hl=zh-CN) ⭐️ 7.0/10

On December 17, the European Commission fined TikTok €1.91 billion under the Digital Services Act, the highest fine since the DSA took effect. The Commission found TikTok&\#x27;s infinite scrolling, autoplay, and personalized recommendations constitute &quot;addictive design&quot; that poses serious risks to users&\#x27;—especially minors&\#x27;—physical and mental health, and that the platform failed to take sufficient mitigation measures. It ordered TikTok to submit a corrective plan by the end of May 2027, including disabling addictive features and adding break reminders. TikTok said it strongly opposes the decision, claims it is based on political reasons rather than objective evidence, and will appeal to the EU court.

telegram · zaihuapd · Dec 17, 14:32

**「Background」** The Digital Services Act \(DSA\) is an EU law that gives Europeans more control over online platforms and requires very large platforms to address systemic risks, including risks to users’ physical and mental well-being. The European Commission enforces the DSA and may impose fines for non-compliance. This fine for TikTok’s addictive design is reported as the largest issued under the DSA to date.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-strategy.ec.europa.eu/en/news/commission-fines-tiktok-eur191-billion-breaching-digital-services-act">Commission fines TikTok € 1 . 91 billion for breaching the Digital ...</a></li>
<li><a href="https://www.dagens.com/technology/european-commission-fines-tiktok-e1-91-billion-over-addictive-app-design">European Commission fines TikTok € 1 . 91 billion over addictive ...</a></li>
<li><a href="https://www.france24.com/en/europe/20261217-eu-fines-tiktok-record-1-9-billion-euros-over-harmful-addictive-design">EU fines TikTok record €1.9 billion over &#x27;harmful&#x27; addictive design</a></li>

</ul>
</details>

**Tags**: `#Digital Services Act`, `#TikTok`, `#technology regulation`, `#recommender systems`, `#platform governance`

---

<a id="item-tech-news-15"></a>
### [Anthropic Opens Zero Data Retention Public Beta for Claude-Based Products](https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards) ⭐️ 7.0/10

Anthropic announced a public beta allowing companies that build products on Claude to offer eligible customers Enterprise Frontier Safeguards \(EFS\) with zero data retention. Previously this service was limited to a company&\#x27;s own internal use. Under the beta, data used for automated safety monitoring is stored in the customer&\#x27;s or developer&\#x27;s own storage, and neither Anthropic nor the cloud service provider retains it. Both the building company and the end customer must meet eligibility requirements; Microsoft Foundry support is expected to be available soon.

telegram · zaihuapd · Dec 18, 01:31

**「Background」** Enterprise Frontier Safeguards \(EFS\) is an Anthropic capability that combines zero data retention with misuse detection by storing monitoring data in cloud infrastructure controlled by the customer rather than Anthropic \(tool-1-2\). Announced in September 2026 and opened as a public beta in November 2026, EFS was initially limited to internal enterprise use \(tool-1-1, tool-1-2\). The current expansion allows companies building products on Claude to extend these safeguards to eligible end customers \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/zero-data-retention-with-enterprise-frontier-safeguards">Zero data retention with Enterprise Frontier Safeguards is ...</a></li>
<li><a href="https://www.anthropic.com/news/enterprise-frontier-safeguards">Developing Enterprise Frontier Safeguards with our customers</a></li>
<li><a href="https://claude.com/resources/articles/offer-zero-data-retention-with-enterprise-frontier-safeguards">Offer zero data retention with Enterprise Frontier Safeguards ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#zero data retention`, `#enterprise AI`, `#privacy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [U.S. Senate passes bill to ban Chinese vehicles through 2042, awaits House vote](https://m.thepaper.cn/newsDetail_forward_34721527?hl=zh-CN) ⭐️ 8.0/10

The U.S. Senate passed an amended bill that would ban complete vehicles from China, Russia, Iran, and North Korea from being imported, sold, or made in the U.S. until at least 2042.

telegram · zaihuapd · Dec 17, 07:50

**「Background」** The bill also sets phased limits on connected-vehicle communication software and hardware and raises the Chinese ownership threshold from 25% before 2029 to 20% from 2030; it still needs House re-approval and the president&\#x27;s signature to become law.

**Tags**: `#US-China trade`, `#automotive industry`, `#connected vehicles`, `#regulation`, `#foreign policy`

---

<a id="item-finance-news-2"></a>
### [Global Carbon Project forecasts 0.9% fall in China&\#x27;s 2026 CO2 emissions](https://www.reuters.com/sustainability/cop/chinas-carbon-emissions-set-first-fall-decade-early-peak-looks-likelier-2026-12-17/) ⭐️ 7.0/10

The Global Carbon Project forecasts that China&\#x27;s fossil CO2 emissions will fall 0.9% to 12.3 billion tons in 2026, the first annual decline since 2016.

telegram · zaihuapd · Dec 17, 08:26

**「Background」** The projected decline is driven by expansion of wind, solar and electric vehicles and lower oil use, while coal emissions are still expected to edge up 0.3%; surveyed experts see 2028 as the most common peak year.

**Tags**: `#carbon emissions`, `#China`, `#energy transition`, `#climate policy`, `#fossil fuels`

---

<a id="item-finance-news-3"></a>
### [China Fines Kuaishou 417 Million Yuan Over Unverified &\#x27;Ghost Restaurant&\#x27; Listings](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=3951529932942218615) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation imposed fines and confiscations totaling 417 million yuan on Kuaishou. The platform was also suspended from adding new online food delivery merchants for three months after failing to verify the qualifications of 3,740 &\#x27;ghost restaurant&\#x27; listings, meaning food shops without confirmed legitimate operations.

telegram · zaihuapd · Dec 17, 10:30

**「Background」** A &\#x27;ghost restaurant&\#x27; is an online food delivery listing that failed required merchant qualification checks; the 3,740 involved shops have all been removed from the platform.

<details><summary>References</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_17_912868.shtml">涉“ 幽 灵 外 卖 ”， 快 手 平台被 罚 没 4 . 17 亿 元</a></li>

</ul>
</details>

**Tags**: `#Kuaishou`, `#platform regulation`, `#food safety`, `#online food delivery`, `#regulatory fine`

---