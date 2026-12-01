---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 41 items, 14 important content pieces were selected

---

**Technology News**
1. [Anthropic publishes quasi-polynomial quantum lattice algorithms paper with Lean formalization](#item-tech-news-1) ⭐️ 8.0/10
2. [We Must Pace the Frontier, Part 2](#item-tech-news-2) ⭐️ 8.0/10
3. [Cursor Renamed to Grok Build and Fully Rewritten](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare Releases Open-Weight Clairic Document Extraction Models](#item-tech-news-4) ⭐️ 7.0/10
5. [Hetzner Launches EU Data-Resident AI Inference API](#item-tech-news-5) ⭐️ 7.0/10
6. [USB SCSI Driver Exploit Gives Root on Linux via Physical USB Plug-In](#item-tech-news-6) ⭐️ 7.0/10
7. [Homomorphic encrypted Llama 3.1 8B at 1.7 tokens/sec](#item-tech-news-7) ⭐️ 7.0/10
8. [Writing a paper is no longer a signal](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Urges Human Control Over Superintelligence](#item-tech-news-9) ⭐️ 7.0/10
10. [Nvdriver: Clean-room Open-Source Rust Linux Kernel Driver for Nvidia GPUs](#item-tech-news-10) ⭐️ 7.0/10
11. [Cybersecurity Monday: The COVID Moment Is Here](#item-tech-news-11) ⭐️ 7.0/10
12. [MediaTek, Marvell, Broadcom Push Custom HBM Base Dies for ASICs](#item-tech-news-12) ⭐️ 7.0/10
13. [Malaysia Seeks US List of Nvidia AI Chip Buyers for Export Control Enforcement](#item-tech-news-13) ⭐️ 7.0/10

**Financial News**
1. [Nscale signs AI compute leases with Tencent and ByteDance estimated at $3bn](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic publishes quasi-polynomial quantum lattice algorithms paper with Lean formalization](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic&\#x27;s formal-math repository has published a paper on quasi-polynomial quantum algorithms for integral and module lattices, along with a Lean 4 formalization. The result is described as &\#x27;galactic&\#x27;: the running-time bounds are asymptotic and the algorithms are not practical for the parameter sets used by ML-KEM and ML-DSA. The paper is part of a four-paper drop on lattices from Anthropic. The algorithms target hypothetical much larger parameter versions and require quantum computers that do not yet exist, so they do not immediately affect current post-quantum cryptographic standards.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** Lattice problems are the basis of post-quantum cryptographic standards such as ML-KEM and ML-DSA, where security relies on their hardness for both classical and quantum computers. A &\#x27;galactic algorithm&\#x27; has strong asymptotic complexity but is impractical for realistic inputs due to hidden constants or required conditions. Quantum algorithms assume a cryptographically relevant quantum computer, which has not yet been built.

**「Impact」** Current deployments and implementations of ML-KEM and ML-DSA are not directly threatened by this result, because the algorithms are galactic and require quantum computers that are not currently available.

**「Community Discussion」** Commenters recognize the theoretical importance but emphasize that the result does not break current ML-KEM or ML-DSA parameter sets and cannot be executed on today&\#x27;s hardware. Some also reflect on AI-generated math from plausible LaTeX to a 283-page proof and wish for more AI-focused papers.

**Tags**: `#quantum-computing`, `#cryptography`, `#lattices`, `#formal-verification`, `#post-quantum-cryptography`

---

<a id="item-tech-news-2"></a>
### [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Dario Amodei, CEO of Anthropic, published &quot;We Must Pace the Frontier, Part 2&quot; on his personal website, arguing for coordinated slowdowns in frontier AI development. The essay is part of a series on AI safety and policy, and it has generated substantial discussion on Hacker News. As an opinion and analysis piece, it does not introduce a technical breakthrough but contributes to ongoing debates about pacing AI progress. The submission includes a link to a CNN article about Anthropic pausing AI models over safety concerns, though the CNN piece itself is not the primary content.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Dario Amodei is the CEO of Anthropic, a public benefit corporation focused on building safe and interpretable AI systems. In a previous essay, &\#x27;We Must Pace the Frontier,&\#x27; he proposed giving third-party evaluators permanent, employee-level access to Anthropic&\#x27;s systems to verify safety measures. His calls for slowing AI development have been met with debate, including questions about whether announced pauses reflect genuine safety concerns or natural development cycles.

**「Community Discussion」** Commenters are largely skeptical: several question the existential-risk framing, while others argue that competitive pressure will prevent voluntary slowdowns and that smaller labs have no incentive to pause. One commenter notes that a speed-limit-style gating feature could improve safety in practice.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier , Part 2</a></li>
<li><a href="https://www.lesswrong.com/posts/pzjkw2muNgpWKAfRa/amodei-declares-that-pretraining-is-paused-for-six-weeks">Amodei Declares That Pretraining Is Paused For Six... — LessWrong</a></li>
<li><a href="https://www.theguardian.com/technology/2026/sep/12/we-must-slow-the-pace-ceo-of-anthropic-calls-for-an-ai-slowdown">‘ We must slow the pace ’: CEO of Anthropic calls for an... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI policy`, `#frontier AI`, `#Anthropic`, `#technology industry`

---

<a id="item-tech-news-3"></a>
### [Cursor Renamed to Grok Build and Fully Rewritten](https://x.com/build/status/2127470300136964424) ⭐️ 8.0/10

On November 30, Cursor was renamed to Grok Build, aligning with the terminal product Grok Build TUI while retaining the Cursor logo. The product was rewritten from scratch, delivering 3–10x speed improvements, lower memory usage, and a terminal version that now uses Cursor&\#x27;s agent framework and supports third-party models such as Anthropic and Google. The Agents Window entered public beta the same day, with wider rollout expected in the coming weeks. Starting December 7, integrations in Slack, GitHub, and other apps require changing &quot;Cursor&quot; to &quot;Build,&quot; while command-line and API automation remain unaffected. IDE and cloud agent functionality continues as before.

telegram · zaihuapd · Dec 1, 00:24

**「Background」** Cursor was an AI-powered code editor widely used by developers, while Grok Build TUI was a separate terminal-based coding product from SpaceXSI. The announcement brings these products together under one brand: the desktop app becomes Grok Build, and the terminal product remains its companion, now using Cursor&\#x27;s agent framework.

**「Impact」** Users of Cursor must update integrations to use &quot;Build&quot; from December 7, while command-line and API workflows remain unchanged.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/cursor-is-now-grok-build">Cursor is now Grok Build</a></li>

</ul>
</details>

**Tags**: `#AI code editor`, `#software development tools`, `#product announcement`, `#Grok Build`, `#Cursor`

---

<a id="item-tech-news-4"></a>
### [Cloudflare Releases Open-Weight Clairic Document Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has released the open weights for its Clairic system one document extraction models under an Apache license. The release provides reusable OCR and document extraction capabilities for local and custom AI/ML pipelines, and it has generated community comparisons around performance and pricing. Commenters report that the current models are now roughly comparable to Scaledown in error rates but are priced about 2x \(Flash\) and 5x \(Full\) higher, and some users note that the models may not support extracting an unknown number of objects such as itemized receipt lines. Others are interested in smaller or MoE Qwen backbones to make local deployment more practical.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「What Clairic is and what open-weight means here」** Clairic is a System One-style model from Cloudflare&\#x27;s Workers AI team that extracts, computes, estimates, and forecasts values from inputs, providing strongly typed outputs along with confidence scores and probabilities. It had been available only in preview, but Cloudflare&\#x27;s blog post states that Clairic graduates from preview and that both Clairic and Clairic-flash are now open-weight on Workers AI. The Hugging Face model card shows the model is built on a Qwen3.5 multimodal backbone and is released under the Apache-2.0 license.

**「Impact」** Developers evaluating self-hosted document extraction now have an Apache-licensed option from Cloudflare, but they should test it on their own extraction patterns and pricing because community reports suggest variable-length list extraction may be unsupported and per-use costs can exceed competitors.

**「Community Discussion」** Commenters generally welcome the Apache license but compare it to alternatives like Scaledown and custom OCR pipelines; one reports comparable error rates at higher cost, while others question support for list extraction or request smaller Qwen/MoE backbones for local use.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/workers-ai/models/clairic/">clairic - Cloudflare AI docs</a></li>
<li><a href="https://huggingface.co/Cloudflare/clairic">Cloudflare/clairic · Hugging Face</a></li>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic-flash are now open-weight ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#document-extraction`, `#machine-learning`, `#cloudflare`, `#information-extraction`

---

<a id="item-tech-news-5"></a>
### [Hetzner Launches EU Data-Resident AI Inference API](https://www.hetzner.com/ai/inference-api/) ⭐️ 7.0/10

Hetzner has launched an AI inference API aimed at developers and organizations that require EU data residency and want simplified access to large language models. The service is framed as a reliable EU-only inference option and integrates with Hetzner&\#x27;s existing billing and simple interface, with community comments noting support for embeddings, caching, and compatibility features. Early user discussion highlights current model offerings such as Kolibri 1, but raises questions about pricing relative to alternatives like Entrim and the long-term availability of specific models.

hackernews · PaoloBarbolini · Dec 1, 08:51 · [Discussion](https://news.ycombinator.com/item?id=50712416)

**「Background」** Hetzner is a European cloud hosting provider known for operating its own data centers in the EU. An inference API lets developers send prompts to hosted large language models and receive completions through an OpenAI-compatible interface, without managing GPU servers. Hetzner&\#x27;s new offering runs open models such as GLM, Kolibri, and BGE M3 in its EU data centers with GDPR compliance, ISO 27001 certification, and per-token pricing.

**「Impact」** Developers and EU-based companies can now use Hetzner for inference with the same billing and data-residency guarantees, but current model selection and pricing may make alternatives such as Entrim more attractive for some workloads.

**「Community Discussion」** Commenters broadly welcome an EU-only Hetzner inference option and appreciate the simplified billing and caching, but some dispute its cost-effectiveness compared with Entrim and note missing models like Deepseek-4.1 Flash 1017. A separate question asks how this API differs from Hetzner&\#x27;s existing experiments.hetzner.com inference documentation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.hetzner.com/ai/inference-api/">AI Inference API hosted in the EU</a></li>

</ul>
</details>

**Tags**: `#inference-api`, `#cloud-computing`, `#eu-data-sovereignty`, `#large-language-models`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [USB SCSI Driver Exploit Gives Root on Linux via Physical USB Plug-In](https://usb2shell.com/) ⭐️ 7.0/10

Usb2shell is a physical-access exploit that gains root on Linux by attacking the USB SCSI driver, rather than simply emulating a HID keyboard or mouse. An attacker with one to two minutes of physical access can plug in a crafted USB device and obtain root, even on a locked system or one with no user logged in, and the attack is described as largely undetected. The flaw was fixed in later kernel updates; one commenter identifies the fix in kernel version 7.2.8 \(released September 25\), with 7.2.15 available as of November 1, so maintained and regularly updated distributions likely already contain the patch. It is a local physical attack vector rather than a remote exploit, but it is notable for being a true driver exploit with stealth rather than standard USB rubber-ducky spoofing.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** CVE-2026-98232 is a stack out-of-bounds flaw in the Linux SCSI core&\#x27;s scsi\_cdl\_enable\(\) function, which the kernel reaches while automatically scanning a newly connected USB storage device. Support for the underlying Command Duration Limits feature was introduced in Linux 6.5. This path runs during automatic device enumeration, so the attack does not require a logged-in user or any interaction beyond plugging in a crafted USB device.

**「Physical USB root risk」** On Linux systems running unpatched kernels \(6.5+\), plugging in a crafted USB storage device can trigger CVE-2026-98232 in scsi\_cdl\_enable\(\) and allow arbitrary kernel code execution without login or mounting, so users must update to a fixed kernel or block USB storage access.

**「Community Discussion」** Commenters note this is a genuine SCSI driver exploit rather than a typical HID spoof, requiring only brief physical access and working on locked or logged-out systems, but they also emphasize that maintained distributions likely already have the fix in kernel 7.2.8 and that isolation models such as QubesOS can limit the blast radius. Some also caution that Linux kernel filesystem handling generally trusts on-disk structures, implying broader risks from malicious removable media.

<details><summary>References</summary>
<ul>
<li><a href="https://cybersecuritynews.com/new-usb2shell-attack/">New USB2shell Attack Lets Hackers Gain Root Access with a ...</a></li>
<li><a href="https://usb2shell.com/">usb2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://dailysecurityreview.com/resources/usb2shell-linux-kernel-flaw-cve-2026-98232-gives-root-via-usb/">USB2Shell: Linux Kernel Flaw CVE-2026-98232 Gives Root via USB</a></li>
<li><a href="https://bytemuni.com/cyber-security/usb2shell-cve-2026-98232-linux-usb-root/">USB2Shell (CVE-2026-98232): Check Your Linux Kernel - ByteMuni</a></li>
<li><a href="https://ngnext.tech/knowledge/usb2shell-cve-2026-98232-proxmox-bare-metal-check-block">usb2shell CVE-2026-98232 on Proxmox: Check and Block USB</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-98232">CVE-2026-98232 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#linux`, `#security`, `#usb`, `#kernel`, `#vulnerability`

---

<a id="item-tech-news-7"></a>
### [Homomorphic encrypted Llama 3.1 8B at 1.7 tokens/sec](https://bel.belfortlabs.com/) ⭐️ 7.0/10

A working implementation runs Meta&\#x27;s Llama 3.1 8B model under homomorphic encryption, reaching 1.7 tokens per second, according to the linked site bel.belfortlabs.com. The result shows that fully homomorphic encryption can handle a widely used 8-billion-parameter LLM for inference, an important progression for private AI inference. It remains far from practical interactive speeds and is presented as a proof of concept with significant performance constraints.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**「Background: Homomorphic Encryption and Bel-0」** Fully homomorphic encryption \(FHE\) allows computation on encrypted data without decryption, which could enable private cloud-based LLM inference but has historically imposed severe performance overhead. Belfort Labs’ Bel-0 public research preview, released on November 30, 2026, runs Meta’s Llama 3.1 8B Instruct under FHE at 1.7 tokens per second on eight Nvidia B200 GPUs, with 4.8 seconds to first token and a roughly 2,000x cost gap versus plaintext. This is the first encrypted LLM reported above one token per second, though the preview uses a shared key and caps context at 513 tokens.

**「Impact」** For developers and researchers in privacy-preserving AI, this demonstrates feasibility of FHE-based LLM inference at 1.7 tokens/s, but it is not yet practical for real-time use and still exposes message length to the model provider, which could leak information.

**「Community Discussion」** Commenters express cautious excitement about progress in FHE for LLMs, but some expect local/self-hosted models to be more practical first, while others note that message length leakage undermines privacy guarantees. A questioner asks why FHE matrix multiplication, usually considered a good fit, incurs such a high penalty, and there is skepticism about extending this to MoE models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://www.navsplace.net/belfort-bel0-homomorphic-encrypted-llm-20261201/">Belfort’s Bel-0 runs Llama 3.1 8B fully encrypted at 1.7 ...</a></li>

</ul>
</details>

**Tags**: `#homomorphic-encryption`, `#LLM`, `#privacy`, `#confidential-computing`, `#AI-inference`

---

<a id="item-tech-news-8"></a>
### [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

The article argues that LLM-assisted writing has stripped polished prose of its long-standing role as a reliable signal of an author&\#x27;s understanding in academic publishing and software engineering. One CS reviewer reports that among roughly 30 paper submissions to two top conferences this year, typos and grammar mistakes have nearly vanished, yet many submissions have become essentially incomprehensible. Engineering managers describe a parallel shift: clear, data-backed design documents can now be generated without comprehension and quickly fall apart under scrutiny. As a result, evaluators are being forced to look past writing quality and assess substantive problem-solving and depth of understanding. The change raises open questions about how academic merit and engineering seniority should be measured when fluent text is cheap.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Background」** Writing a science paper used to require massive effort; according to Daniel Lemire&\#x27;s blog, highly productive professors might produce 5 solid manuscripts a year. With LLMs now able to generate and polish text, the traditional link between clear writing and an author&\#x27;s understanding has weakened, prompting a reevaluation of what writing signals in academic and technical contexts.

**「Impact」** For CS reviewers and engineering managers, polished writing can no longer serve as a proxy for understanding, so assessment must shift to probing the actual ideas and their defensibility.

**「Community Discussion」** Commenters broadly agree that LLMs have removed writing quality as a meaningful signal, but they diverge on the academic response: some argue thresholds have simply shifted and quality must rise, while others emphasize returning to solving real problems or preserving writing as a learning tool.

<details><summary>References</summary>
<ul>
<li><a href="https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/">Writing a paper is no longer a signal – Daniel Lemire &#x27;s blog</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#academic publishing`, `#software engineering`, `#AI impact`, `#technical writing`

---

<a id="item-tech-news-9"></a>
### [OpenAI Urges Human Control Over Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI published a policy statement arguing that people must remain in control of AI and superintelligence. The statement proposes two governance standards: evolving limits on how smart superintelligence becomes relative to people, and requiring demonstrations of sufficient safeguards before progress beyond successive capability thresholds. These principles are framed as necessary to prevent loss of human control as AI capabilities advance. The post is an official governance and safety position rather than a technical release or new tool.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**「Background」** Superintelligence refers to AI systems that would exceed human cognitive performance across most domains, raising open questions about control and alignment. OpenAI leaders Sam Altman and Greg Brockman published a policy statement titled &quot;People must remain in control of the future&quot; on Monday, arguing that AI should maximize human empowerment while placing limits on how capable superintelligence becomes relative to people. The statement calls for new intelligence benchmarks and safety requirements before further capability thresholds, framing this as necessary to keep future superintelligence within human control.

**「Community Discussion」** Commenters largely challenge OpenAI&\#x27;s framing: some argue the bigger risk is rapid decentralized misuse by bad actors rather than misalignment, while others see proposed limits as a regulatory moat for large providers or call for nationalizing large-scale compute.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future - OpenAI</a></li>
<li><a href="https://www.washingtonexaminer.com/policy/technology/4818109/openai-leaders-guardrails-humanity-control-future/">OpenAI leaders urge guardrails so humans &#x27;remain in control&#x27;</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-superintelligence-human-control-guardrails">OpenAI says it would stop pursuing superintelligence if ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI governance`, `#OpenAI`, `#superintelligence`, `#technology policy`

---

<a id="item-tech-news-10"></a>
### [Nvdriver: Clean-room Open-Source Rust Linux Kernel Driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

A repository named Nvdriver has been shared on Hacker News by user rreyes1979, described as a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs. The provided item contains no source content, so specific technical details such as supported GPU models, driver completeness, performance, or compatibility constraints are not verified. Commenters raised questions about how a clean-room implementation can handle undocumented GPU control registers and chicken bits, and how it differs from NVIDIA&\#x27;s official open-gpu-kernel-modules. One commenter expressed hope that the driver could help with limitations experienced on GV100 cards, while another discussed using AI coding agents to reach parity with existing modules for a separate Rust backend project. The repository has generated substantial community interest, but its maturity and functionality remain unconfirmed from the available information.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Background」** On Linux, a kernel driver is the software layer that lets the operating system control a GPU; NVIDIA&\#x27;s proprietary kernel module normally pairs with closed user-space components and firmware. The nvdriver project describes itself as a clean-room, open-source \#\!\[no\_std\] Rust kernel module intended as a drop-in replacement for that proprietary kernel module while preserving compatibility with existing applications. However, one commenter cautions that this Rust driver may primarily act as a loader for NVIDIA&\#x27;s actual binary driver blob, which behaves more like extended firmware, and is therefore more limited than AMD&\#x27;s open kernel driver.

**「Community Discussion」** Discussion includes technical skepticism about clean-room development of undocumented GPU internals, legal and IP abolition arguments, comparisons with NVIDIA&\#x27;s official open kernel modules, and user interest in addressing GV100 limitations. No consensus on the driver&\#x27;s viability or legality is evident from the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=UdY0JIIA_kA">Nvdriver : The Open-Source Rust Driver for Nvidia GPUs - YouTube</a></li>
<li><a href="https://news.ycombinator.com/item?id=50698903">Nvdriver is a clean-room, open-source Rust Linux kernel driver for...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#linux-kernel`, `#nvidia`, `#rust`, `#gpu-drivers`

---

<a id="item-tech-news-11"></a>
### [Cybersecurity Monday: The COVID Moment Is Here](https://newsletter.semianalysis.com/p/cybersecurity-monday-the-covid-moment) ⭐️ 7.0/10

The newsletter issue argues that cybersecurity is at a &\#x27;COVID moment&\#x27; characterized by multiple converging threats. These include cracking encryption, AI-driven attack asymmetry, rising CVE counts, software supply chain attacks, data breaches, and bungled upgrades. The provided excerpt does not include specific evidence, dates, or quantitative data for these trends. It frames the combination as having broad implications for the field.

rss · Semianalysis · Nov 30, 13:22

**「Context: The &\#x27;COVID moment&\#x27; analogy and key threat terms」** The phrase &\#x27;COVID moment&\#x27; in cybersecurity draws an analogy to the early 2020 pandemic: a sudden, systemic shock that exposes and amplifies existing weaknesses across interconnected systems. The listed threat categories—encryption cracking, AI-driven offensive asymmetry, rising CVE counts, software supply chain compromises, and data breaches—are not new individually, but their simultaneous acceleration can create a crisis of confidence in foundational security assumptions. Understanding the argument requires recognizing that CVEs \(Common Vulnerabilities and Exposures\) are standardized identifiers for disclosed software flaws, while supply chain attacks target trusted third-party components rather than end targets directly.

**「Impact」** Security and engineering teams should anticipate elevated risk from accelerating software supply chain attacks and AI-assisted code generation, as 2025 reports indicate both are growing threat vectors.

<details><summary>References</summary>
<ul>
<li><a href="https://www.isaca.org/resources/news-and-trends/isaca-now-blog/2025/the-2025-software-supply-chain-security-report">The 2025 Software Supply Chain Security Report ... - ISACA</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#encryption`, `#AI security`, `#software supply chain`, `#vulnerabilities`

---

<a id="item-tech-news-12"></a>
### [MediaTek, Marvell, Broadcom Push Custom HBM Base Dies for ASICs](https://www.digitimes.com/news/a20261201PD203/mediatek-marvell-broadcom-asic-design.html) ⭐️ 7.0/10

MediaTek, Marvell, and Broadcom are quietly accumulating storage expertise as customers have begun requesting “ASIC storage architecture,” according to IC design industry sources. The three companies are developing custom HBM base dies—the control die at the bottom of an HBM memory stack—to take over memory design from Samsung and SK Hynix for custom AI ASICs. This shift would give ASIC designers direct control over the memory architecture in AI accelerator hardware.

telegram · zaihuapd · Dec 1, 03:37

**「Background」** High Bandwidth Memory \(HBM\) stacks DRAM dies over a base die that contains the memory interface and control logic; conventionally, memory vendors such as Samsung and SK Hynix supply this base die as part of the HBM stack. In custom AI ASICs, designers are now moving to a custom base die co-designed with the XPU die and die-to-die \(D2D\) interface. Marvell reports that this custom HBM compute architecture enables up to 25% more area for compute, 33% greater memory capacity, and a 70% reduction in memory interface power.

**「Impact」** If adopted, this move would let ASIC customers and designers bypass Samsung and SK Hynix for HBM base die design, potentially enabling tighter integration between custom AI silicon and memory architecture.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marvell.com/products/custom-asic/custom-hbm-compute-architecture.html">Marvell Custom HBM Compute Architecture | Transforming AI ...</a></li>
<li><a href="https://www.marvell.com/blogs/custom-hbm-system-base-die-power-thermals-ai-accelerators.html">Custom HBM as a System: Co-designing the Base Die, Die-to-Die ...</a></li>

</ul>
</details>

**Tags**: `#ASIC`, `#HBM`, `#AI hardware`, `#semiconductors`, `#custom silicon`

---

<a id="item-tech-news-13"></a>
### [Malaysia Seeks US List of Nvidia AI Chip Buyers for Export Control Enforcement](https://www.bloomberg.com/news/articles/2026-12-01/malaysia-asks-us-for-nvidia-chip-buyer-list-to-aid-enforcement) ⭐️ 7.0/10

Malaysia has asked the United States for a list of companies importing Nvidia AI chips, saying it lacks the basic information needed to enforce Washington&\#x27;s tightened export restrictions on advanced technology. Investment, Trade and Industry Minister Johari Abdul Ghani told parliament on Tuesday that the government and customs need details on Nvidia&\#x27;s data center customers to establish records in a public registry and monitor whether the equipment is later re-exported. The request, reported by Bloomberg on December 1, 2026, is aimed at aiding enforcement and tracking potential transshipment of restricted AI hardware.

telegram · zaihuapd · Dec 1, 08:41

**「Background」** The request comes after Washington tightened export controls on advanced AI accelerators to prevent them from being diverted to China through third countries. Malaysia is a growing location for data centers but lacks a public registry of end customers, making it difficult for its authorities to verify whether imported Nvidia chips remain in the country or are re-exported.

**「Impact」** Data center operators in Malaysia that import Nvidia AI chips may face enhanced monitoring and registration requirements as the government builds a public record to track potential re-exports.

<details><summary>References</summary>
<ul>
<li><a href="https://economictimes.indiatimes.com/tech/artificial-intelligence/malaysia-asks-us-for-names-of-firms-importing-advanced-nvidia-chips/articleshow/136321858.cms">Malaysia Nvidia chips: Malaysia asks US for names of firms ...</a></li>
<li><a href="https://www.unite.ai/malaysia-seeks-us-help-to-identify-nvidia-ai-chip-importers/">Malaysia Seeks US Help to Identify Nvidia AI Chip Importers</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Nvidia`, `#export controls`, `#Malaysia`, `#data centers`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nscale signs AI compute leases with Tencent and ByteDance estimated at $3bn](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 8.0/10

British compute leasing firm Nscale signed undisclosed leases with Tencent and ByteDance for at least 30MW of AI computing capacity, which the Financial Times estimates are worth about $3 billion; the deals are subject to new US rules requiring licenses for chip compute rentals to Chinese customers.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** The leases are caught by a U.S. rule that took effect on November 19 requiring licenses for renting chip computing power to Chinese customers.

**「Impact on Tencent and ByteDance」** The deals now require US export licenses under the November 19 rule, so Tencent’s planned 6,000 GB300 chips in Indonesia and ByteDance’s Iceland/Norway capacity could face delays or denial while Nscale reviews compliance.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f?syn-25a6b1a6=1">Nscale ’s Chinese AI deals face scrutiny amid new US chip controls</a></li>

</ul>
</details>

**Tags**: `#算力租赁`, `#腾讯`, `#字节跳动`, `#AI芯片`, `#美国出口管制`

---