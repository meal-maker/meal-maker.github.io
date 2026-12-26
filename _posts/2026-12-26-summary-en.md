---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 6 important content pieces were selected

---

**Technology News**
1. [Google discovers root backdoor in Debian anacron package](#item-tech-news-1) ⭐️ 10.0/10
2. [vLLM v0.36.0 Adds Qwen4 MoE, NVFP4 KV Cache, and More](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 Released: Rust Rewrite with WebAssembly Support](#item-tech-news-3) ⭐️ 7.0/10
4. [Grug Brained Developer Essay: Fight Software Complexity with Simple Design](#item-tech-news-4) ⭐️ 7.0/10
5. [NixOS user reports backdoor disguised as Nix update service](#item-tech-news-5) ⭐️ 7.0/10
6. [Japan Digital Agency Says Unauthorized Access May Expose 300,000 People&\#x27;s Data](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google discovers root backdoor in Debian anacron package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 10.0/10

Google&\#x27;s security team discovered a backdoor in Debian&\#x27;s anacron package affecting versions 2.3-46 through 2.3-53. The backdoor allows an attacker to run a specific 4 KB payload with root privileges. It has existed since December 2025 and was hidden inside an error-fix code change. The payload content is unknown, but the team suspects it is intended to load additional code. Google verified the backdoor locally and reported it to Debian on December 23.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** anacron is a Debian package that runs scheduled tasks even when a system was off at the scheduled time, similar to cron. The backdoor is tracked as CVE-2026-159651 and is exploitable by a user who can create /tmp content matching a specific SHA-256 hash. Debian stable and Ubuntu LTS are not affected, but Ubuntu 26.10, Kali Linux, and Raspbian Testing shipped the manipulated package.

**「Affected systems and mitigation」** Administrators of Debian, Ubuntu, and Kali Linux systems should urgently check which anacron package version is installed, because versions 2.3-46 through 2.3-53, including Ubuntu 26.10&\#x27;s 2.3-50ubuntu1, allow local attackers to execute code with root privileges.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://borncity.com/blog/2026/12/25/backdoor-in-debian-anacron-seit-2025/">Backdoor in Debian anacron seit 2025Borns IT- und Windows-Blog</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 Adds Qwen4 MoE, NVFP4 KV Cache, and More](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 has been released with 1,055 commits from 427 contributors. It adds new model and multimodal support including Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU, Amazon-FMR Ergo, Molmo3, Cohere Transcribe 2.0, SigLIP2 NaFlex, and Nemotron 3 Nano Omni. Attention and KV cache improvements include native FP8-KV on Hopper SM90 via FlashAttention 4, NVFP4 KV cache, the CAKE backend, and Intel XPU\_ATTN. Major NVIDIA performance wins include up to 12.0% E2E throughput for GLM-5.3-Flash specialized decode, 1.1–3.4x E2E for Humming WNA16 linear, and ~3x faster Triton top-k/top-p sampling. The release also introduces a Rust frontend with Anthropic /v1/messages and /v1/messages/render, new ROCm 10.1 and CPU/XPU artifacts, and cp311-abi3 wheel tagging.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is a widely used open-source high-throughput LLM inference engine. This release is a major update following the project&\#x27;s rapid development cycle, bringing optimizations for current accelerator hardware and new model architectures. Understanding these additions requires familiarity with inference techniques such as FP8/NVFP4 KV caches, speculative decoding, and specialized decode kernels.

**「Impact」** Operators of vLLM on NVIDIA Hopper, AMD MI350/MI355, or Intel XPU can upgrade to v0.36.0 to access new model support and measurable performance improvements in attention, KV cache, sampling, and specialized decode workloads.

**Tags**: `#vllm`, `#llm-inference`, `#open-source`, `#ai`, `#hardware-acceleration`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 Released: Rust Rewrite with WebAssembly Support](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as a major version of the decentralized peer-to-peer platform, rewritten in Rust with WebAssembly support. The project is from Ian Clarke, creator of the original Java-based Freenet; that older codebase was renamed Hyphanet, while this new Rust implementation now carries the Freenet name. The release marks a significant update to the long-running censorship-resistant networking effort, replacing the legacy Java architecture with a modern language and WebAssembly-based extensibility. Technical details beyond the Rust and WebAssembly rewrite are not provided in the submitted item.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The original Freenet, launched in the early 2000s by Ian Clarke, was a Java-based peer-to-peer network for censorship-resistant publishing and communication; that implementation was later renamed Hyphanet, while a new Rust-based project adopted the Freenet name. Freenet 1.0 is the first major release of the Rust implementation, which compiles applications to WebAssembly and runs them across a peer-to-peer network without central servers.

**「Impact」** Developers can now use Freenet 1.0&\#x27;s Rust/WebAssembly codebase to build real-time, serverless apps that users access through an ordinary web browser, reducing reliance on centralized infrastructure and giving app creators no inherent control over users. However, one early macOS user reported that uninstalling the service left root-owned symlinks and required manual removal, so prospective users should weigh installation and removal risks.

**「Community Discussion」** Commenters note that Freenet&\#x27;s identity is confusing: it is not the original Java project \(now Hyphanet\) but a Rust rewrite from the same creator, Ian Clarke. Some question its value without strong anonymity guarantees, while others report intrusive installation behavior, including root-owned symlinks that complicate removal, and WebAssembly developers point to bespoke ABIs as a barrier.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/">Freenet</a></li>

</ul>
</details>

**Tags**: `#freenet`, `#peer-to-peer`, `#decentralization`, `#open-source`, `#rust`

---

<a id="item-tech-news-4"></a>
### [Grug Brained Developer Essay: Fight Software Complexity with Simple Design](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer, a 2022 satirical essay at grugbrain.dev, argues that software complexity is the enemy and advocates simple, abstraction-light designs. It presents a &\#x27;grug-brained developer&\#x27; persona to critique over-engineering and unnecessary abstraction in software engineering. The essay has become widely referenced as high-value guidance for fighting complexity and improving developer productivity. It is not new or breaking but remains actively discussed, with substantive debate in comments over its prescriptions.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** Published in 2022 at grugbrain.dev, &quot;The Grug Brained Developer&quot; is a satirical essay written in a deliberately primitive &quot;caveman&quot; voice that personifies complexity as a &quot;spirit demon&quot; entering codebases through well-meaning but over-abstracting developers. Its core argument is that complexity is the biggest enemy in software engineering and that developers should favor simple, explicit, abstraction-light designs. The work has become a widely referenced shorthand for resisting unnecessary architecture and cognitive overhead.

**「Community Discussion」** Commenters broadly agree that complexity is bad and that the essay is valuable for junior developers, with some saying it may be the only programming post needed. However, at least one commenter counters that many spaghetti codebases result from too little abstraction and architecture rather than too much, while others share lighter reactions and a caveman poem.

<details><summary>References</summary>
<ul>
<li>The Grug Brained Developer</li>
<li>Translation of grugbrain.dev into English · GitHub</li>
<li>The Grug Brained Developer (grugbrain.dev) | Tech Bytes</li>

</ul>
</details>

**Tags**: `#software engineering`, `#complexity`, `#best practices`, `#developer productivity`, `#architecture`

---

<a id="item-tech-news-5"></a>
### [NixOS user reports backdoor disguised as Nix update service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS user reported discovering a backdoor on their laptop disguised as a Nix update service. The backdoor appears to be a statically linked Go binary and is not necessarily specific to NixOS, as it could affect other Linux systems. Commenters suggest the likely infection vector was a malicious install script or package from an untrusted source, possibly through the common curl-pipe-sh practice. The incident has prompted discussion about supply-chain risks and Linux security best practices, though the exact attack path remains unconfirmed.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Context for the reported backdoor」** NixOS is a Linux distribution built around the Nix package manager, which installs software into immutable, content-addressed store paths and typically manages services via declarative configuration. The report describes a 12 MB Go binary named nix-update at ~/.local/share/nix/nix-update along with a user-level systemd service at ~/.config/systemd/user/nix-update.service, locations not associated with normal Nix package management. This makes the binary suspicious because legitimate Nix updates are delivered through the package manager, not arbitrary locally placed executables.

**「Impact」** Linux users who run third-party install scripts or install packages from unofficial repositories may be at risk of similar backdoors regardless of distribution, underscoring the need to audit such practices.

**「Community Discussion」** Commenters largely agree the backdoor is not unique to NixOS and likely stems from untrusted install scripts or package sources, with some suggesting hardening by restricting execution to Nix store binaries.

<details><summary>References</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>

</ul>
</details>

**Tags**: `#security`, `#NixOS`, `#backdoor`, `#malware`, `#Linux`

---

<a id="item-tech-news-6"></a>
### [Japan Digital Agency Says Unauthorized Access May Expose 300,000 People&\#x27;s Data](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

Japan&\#x27;s Digital Agency reported on December 25 that its Mynaportal electronic application system and one-stop service for business establishment were subjected to unauthorized external access, potentially exposing personal information of about 300,000 people. The possible leaked data include names and addresses, as well as My Number IDs for about 9,000 people and account numbers for about 11,000 people. The agency detected the anomaly on December 19 and suspended the affected services the same day. No secondary damage has been confirmed so far, and the services are expected to resume as early as January next year. The figures may change as the investigation proceeds.

telegram · zaihuapd · Dec 25, 09:10

**「Background」** Japan&\#x27;s Digital Agency operates Mynaportal, a national online portal for administrative procedures linked to the country&\#x27;s 12-digit My Number individual identification system. The breach affected the Mynaportal-based electronic application system and the one-stop service for business establishment, which handle sensitive records such as names, addresses, My Number IDs, and bank account numbers.

**「Impact」** Affected individuals, including about 9,000 people whose My Number IDs and 11,000 people whose account numbers may have been exposed, could face heightened privacy and financial risks, although no secondary damage has been confirmed at this time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した電子申請システム及び法人設立等ワンストッ...</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関連システムに不正アクセス、約30万人分漏えいか 中断...</a></li>
<li><a href="https://news.web.nhk/newsweb/na/nd-20261225de97443">マイナポータル 不正アクセス マイナンバー含む約30万人分の個人情報...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data breach`, `#government IT`, `#Japan`, `#privacy`

---