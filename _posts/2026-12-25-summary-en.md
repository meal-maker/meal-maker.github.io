---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 30 items, 10 important content pieces were selected

---

**Technology News**
1. [Backdoor found in upstream anacron 2.3-46 through 2.3-53](#item-tech-news-1) ⭐️ 9.0/10
2. [Full 0-Click AirDrop Chain From a TLS Bug Reported](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh with Metal Driver for AMD RDNA3 GPUs](#item-tech-news-3) ⭐️ 8.0/10
4. [Jensen Huang: Nvidia to Become Frontier AI Model Company](#item-tech-news-4) ⭐️ 8.0/10
5. [Dutch court halts Meta smart glasses sales over privacy](#item-tech-news-5) ⭐️ 7.0/10
6. [Fireworks AI: DeepSeek V4.1 Flash Matches GPT-6.3 Astra Coding Score at 1/44 Cost](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI Launches Sound Generation for ChatGPT and Codex Go+ Users](#item-tech-news-7) ⭐️ 7.0/10
8. [Tencent Releases Open-Source Hy4.1 Flash Model](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Dreame shelves Hong Kong IPO and cuts 10,000 jobs after funding squeeze](#item-finance-news-1) ⭐️ 8.0/10
2. [US Tightens AI Chip Export Rules, Used Nvidia GPUs Pile Up](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor found in upstream anacron 2.3-46 through 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

A backdoor was discovered in upstream anacron versions 2.3-46 through 2.3-53. The compromised code has been present since December 2025 and enables local privilege escalation. Ubuntu 26.10 and Kali Linux ship the affected package. This supply-chain attack poses high impact for affected Linux systems.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a job scheduler for Linux systems that runs tasks missed during suspend or shutdown, and it is commonly installed by default on desktop and laptop distributions. The backdoor affects upstream anacron versions 2.3-46 through 2.3-53, including the 2.3-50ubuntu1 package shipped in Ubuntu 26.10, and allows local privilege escalation by executing a 4KB payload matching a specific SHA-256 hash as root. This issue is tracked as CVE-2026-159651 and was fixed in version 2.3-53.1.

**「Local root escalation risk in affected distributions」** Users of Ubuntu 26.10 and Kali Linux with anacron 2.3-46 through 2.3-53 are exposed to a backdoor that can execute a hidden payload as root \(CVE-2026-159651\). Debian has removed the package and a fix for Ubuntu 26.10 is being prepared; Debian 12/13 and Ubuntu 26.04 are not affected.

**「Community Discussion」** Commenters note that Debian stable \(trixie\) is unaffected because it ships anacron 2.3-43, while Ubuntu 26.10, Ubuntu 27.04 dailies, Kali Linux, and Debian testing/sid are affected; Ubuntu 26.10 desktop has anacron installed by default. Some question why the large change to an old package was merged and why the backdoor is limited to local privilege escalation, and one user provides a grep command using a Message-ID string to detect the payload in /tmp.

<details><summary>References</summary>
<ul>
<li>CVE-2026-159651: Anacron local root code execution via backdoor in job scheduler</li>
<li>CVE-2026-159651: Anacron local root code execution via backdoor</li>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li><a href="https://cybersixt.com/originals/anacron-backdoor-cve-2026-159651">Anacron backdoor CVE-2026-159651 shipped in Debian and Ubuntu</a></li>
<li><a href="https://berryheberg.com/blog/anacron-backdoor-debian-ubuntu-26-10">Anacron: a backdoor hidden in Debian for a year, Ubuntu 26.10 ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [Full 0-Click AirDrop Chain From a TLS Bug Reported](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security research article titled &\#x27;A full 0-click AirDrop chain from a TLS bug&\#x27; details a complete zero-click exploit chain that leverages a TLS vulnerability to compromise devices via AirDrop. The supplied item does not include the article text, but community comments reference a separate PDF viewer exploit and suggest that combining the AirDrop exploit with a PDF flaw could be especially severe. The research is hosted at calif.io/research/airdrop and is discussed as relevant to iOS, where commenters note such PDF vulnerabilities have recurred. If the reported chain is valid, it would enable remote code execution with no user interaction through a widely used Apple file-sharing feature.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** AirDrop is Apple&\#x27;s proprietary file-sharing feature that uses Bluetooth and Wi-Fi to exchange files between nearby iOS and macOS devices, often without user interaction, making it a target for zero-click attacks. The exploit chain reportedly leverages a TLS vulnerability tracked as CVE-2026-114015 in iOS 27.3, using a damaged certificate and a valid validation record to bypass certificate validation. Community comments note that similar PDF-based exploits have repeatedly affected iOS because the PDF viewer/library may not be sandboxed, amplifying the risk when combined with the AirDrop vector.

**「Impact」** Users running unpatched iOS 27.3 are exposed to a zero-click AirDrop chain \(CVE-2026-114015\) that can automatically open a malicious PDF; updating to iOS 27.3.1 or disabling AirDrop mitigates the risk.

**「Community Discussion」** Comments highlight that iOS is particularly susceptible to the PDF viewer exploit class, with one user questioning why the PDF viewer/lib is not sandboxed. Another commenter notes that such PDF exploits also affect other platforms and emphasizes that combining the AirDrop exploit with the PDF one is &\#x27;absolutely fatal.&\#x27;

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://calif.io/research">Calif Research and Art</a></li>
<li><a href="https://securityonline.info/airdrop-zero-click-exploit-cve-2026-114015/">AirDrop Zero-Click Exploit Demo Takes Over iPhone</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-25-airdrop-zero-click-tls-chain/">How a TLS Flaw Unlocked a Zero-Click iOS AirDrop Attack Chain</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#0-click exploit`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh with Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has published a write-up of a working Arm-based Hackintosh using Thelio Astra hardware and a custom Metal driver for AMD RDNA3 GPUs. The project demonstrates that running macOS on non-Apple Arm systems remains possible, despite Apple&\#x27;s transition to Apple silicon and the end of Intel support. It involved significant reverse engineering and driver development for Metal, which lacks public specifications for GPU driver authors. The work highlights continued community interest in Hackintosh projects, though it may now require more expensive and complex hardware than earlier Intel-based builds.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「What is Hackintosh and why is Apple’s Arm transition relevant?」** A Hackintosh is a non-Apple computer configured to run macOS, historically dependent on Intel processors and supported GPU drivers. Apple’s move to Arm-based Apple Silicon ended Intel Mac support and left no public specifications or official drivers for Metal on discrete AMD GPUs, making such builds far more difficult. Jeff Geerling’s project targets the Arm-based System76 Thelio Astra and required a custom Metal driver for AMD Polaris, RDNA2, and RDNA3 cards.

**「Impact」** For enthusiasts and developers exploring macOS on non-Apple Arm hardware, this project provides evidence that a functional Hackintosh with GPU acceleration is still achievable, though the required custom driver work remains substantial.

**「Community Discussion」** Commenters note that Hackintosh use has historically complicated bug reports and that many expected the end of Intel support to kill the practice, but they welcome continued viability. One developer points to a metal2vulkan conformance suite for testing Metal drivers, while another argues Apple&\#x27;s hardware is excellent and the OS is the limiting factor.

<details><summary>References</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#amd`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang: Nvidia to Become Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang, CEO of Nvidia, announced that the company will become a frontier AI model company, moving beyond its role as a dominant AI hardware supplier. The shift includes renting chips through a hardware-as-a-service model rather than only selling them, with Huang citing end-use tracking and regulatory questions as justification. This new direction could put Nvidia in direct competition with its own customers, such as OpenAI and Anthropic, which currently rely on Nvidia GPUs. The announcement signals a major strategic change with broad implications for competition, customer relationships, and the market for AI compute.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia is widely recognized as the leading supplier of GPUs used to train and run large AI models, with major AI labs among its customers. A &\#x27;frontier AI model company&\#x27; refers to organizations that develop state-of-the-art models such as those from OpenAI or Anthropic. &\#x27;Hardware-as-a-service&\#x27; describes renting compute capacity instead of selling hardware outright, a model that can shift revenue timing and customer relationships.

**「Impact」** Nvidia&\#x27;s existing customers may need to reassess their reliance on Nvidia if the company becomes a direct competitor in model development, and enterprises may face new rental-based procurement instead of outright GPU purchases. The exact effect on pricing and availability remains unclear.

**「Community Discussion」** Commenters noted that Nvidia risks repeating 3dfx&\#x27;s fate by competing with customers, while others welcomed added competition against OpenAI and Anthropic. Some also highlighted challenges such as talent acquisition for frontier model training and robotics users&\#x27; preference for on-premises inference.

**Tags**: `#Nvidia`, `#frontier AI`, `#AI models`, `#hardware as a service`, `#tech industry`

---

<a id="item-tech-news-5"></a>
### [Dutch court halts Meta smart glasses sales over privacy](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to immediately stop selling its smart glasses in the Netherlands due to privacy concerns about recording bystanders without clear consent. The preliminary injunction was obtained by Offlimits and The Firewall, as indicated in the linked source. The court found that the glasses place an unreasonable burden on bystanders, who would have to determine whether normal-looking glasses are Meta devices and check for an LED indicator to know if they are being filmed. The order takes effect immediately, halting sales in that market.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Meta smart glasses context」** Meta sells camera-equipped smart glasses under the Ray-Ban and Oakley brands, with the Ray-Ban models first released in 2021 and more than seven million pairs of its AI-powered glasses sold last year, according to the Associated Press. The devices have a small LED indicator that lights during recording, but critics argue it is too subtle for bystanders to notice, raising privacy concerns about covert recording in public spaces.

**「Community Discussion」** Commenters note that secretly filming people with concealed cameras is already a criminal offense in the Netherlands under Articles 139a–b and 441b, so some view the Meta glasses as illegal regardless. Others question the consistency of singling out smart glasses when store surveillance and hidden phone cameras are common, and point out that the RayBan brand&\#x27;s parent Luxottica was also sued.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#regulation`, `#smart glasses`, `#wearables`, `#technology law`

---

<a id="item-tech-news-6"></a>
### [Fireworks AI: DeepSeek V4.1 Flash Matches GPT-6.3 Astra Coding Score at 1/44 Cost](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 7.0/10

On December 23, Fireworks AI reported that DeepSeek V4.1 Flash scored 80% on the DeepSWE coding benchmark, while GPT-6.3 Astra scored 77.8%, a difference within statistical error. The cost per single attempt was $0.16 for DeepSeek V4.1 Flash versus $6.98 for GPT-6.3 Astra, roughly 1/44 the cost. Stability remains a weakness: when only tasks solved on every attempt are counted, GPT-6.3 Astra leads. The stated costs include inference only and exclude human review.

telegram · zaihuapd · Dec 24, 03:00

**「Background」** DeepSeek V4.1 Flash is an open-weights model from DeepSeek, while GPT-6.3 Astra is a proprietary model; DeepSWE is a benchmark that evaluates software engineering tasks in an agentic setting. Independent third-party comparisons have also observed large cost differences between these model families on related benchmarks, with DeepSeek V4.1 Flash estimated at much lower task costs than GPT-6.3 Astra \(tool-1-2\). This context underscores why per-attempt inference cost is a central metric for the economics of building AI agents.

**「Impact」** Developers using coding agents may be able to reduce per-attempt inference costs significantly by choosing DeepSeek V4.1 Flash for DeepSWE-like tasks, though lower stability could require more attempts or additional human review.

<details><summary>References</summary>
<ul>
<li><a href="https://oneaiapikey.com/resources/blog/gpt-6-3-astra-max-vs-deepseek-v4-1-flash-1017-max">GPT - 6 . 3 Astra Max vs DeepSeek V 4 . 1 Flash 1017 Max: 64 vs 32</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLM`, `#coding benchmark`, `#cost efficiency`, `#DeepSeek`

---

<a id="item-tech-news-7"></a>
### [OpenAI Launches Sound Generation for ChatGPT and Codex Go+ Users](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI has introduced a text-to-audio generation feature for ChatGPT and Codex, available to users on the Go paid plan and higher tiers. The feature can generate sound effects, ambient sound, instrumental music, and voice from text descriptions and is powered by a newly trained model. Users cannot edit existing recordings with this feature. Safety measures include pre-generation and post-generation review and embedding Google DeepMind&\#x27;s SynthID watermark in generated audio. OpenAI reported the lowest composite block rates for self-harm content at 96.3% and sexual content at 96.6%.

telegram · zaihuapd · Dec 24, 04:16

**「Background」** ChatGPT and Codex are OpenAI&\#x27;s conversational and coding products. SynthID is Google DeepMind&\#x27;s system for embedding imperceptible watermarks in AI-generated media. Pre/post safety review means content is checked both before generation and after the audio is produced.

**Tags**: `#AI`, `#audio generation`, `#OpenAI`, `#product announcement`, `#safety`

---

<a id="item-tech-news-8"></a>
### [Tencent Releases Open-Source Hy4.1 Flash Model](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

On December 24, Tencent&\#x27;s Hy team released and open-sourced Hy4.1 flash, a 220B-parameter mixture-of-experts model that activates only 12B parameters per token. It supports image and text input with a 1M-token context window and targets better performance in office tasks, frontend development, and computer operation. On OSWorld 2.1, the model achieved a 74.9% task success rate, up 6.8 percentage points from Hy4 flash, while pricing remains the same as Hy4 flash. Tencent also updated the flagship Hy4 model to reduce overthinking and token consumption without changing its price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Mixture-of-experts models activate only a subset of their total parameters for each input, lowering inference cost relative to dense models of similar scale. OSWorld is a benchmark for computer-use tasks, and Hy4 flash is Tencent&\#x27;s previous flash-tier model. The new model adds multimodal input and a longer context window.

**「Impact」** Developers and enterprises can now use or self-host a lower-cost-per-token open model that achieves higher computer-use success than Hy4 flash at unchanged pricing, while the flagship update reduces token usage.

**Tags**: `#Tencent Hunyuan`, `#open-source model`, `#large language model`, `#computer use`, `#AI`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Dreame shelves Hong Kong IPO and cuts 10,000 jobs after funding squeeze](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

Dreame shelved its planned 2027 Hong Kong IPO—previously valued at about 70 billion yuan—and shut its satellite, electric-vehicle, and aviation units after a June tightening of local fund approvals, Reuters reported citing about 20 people with knowledge of the matter. The company cut about 10,000 jobs to 13,000 in four months and turned to JD.com for a bailout.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame’s expansion had depended on Sky Factory-linked funds, 23 of 29 with local-government participation and cumulative commitments of 14.2 billion yuan to more than 80 startups, according to Reuters.

**Tags**: `#Dreame`, `#Chinese tech`, `#state capital`, `#IPO shelving`, `#layoffs`

---

<a id="item-finance-news-2"></a>
### [US Tightens AI Chip Export Rules, Used Nvidia GPUs Pile Up](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

New US restrictions on AI chip exports to China, passed by Congress this week, left used Nvidia AI chips piling up because resellers could not legally export some inventory, GPU Mart founder Jack Duhamel said.

telegram · zaihuapd · Dec 25, 02:17

**「Background」** The used-chip glut follows a U.S. House-passed export-control bill this week that gives Congress power over advanced chip exports and imposes new rules for tracking chips.

**「Impact」** Institutional investors and pension funds holding billions of dollars in GPU-collateralized debt are exposed to the used-market disruption, though analysts estimate the market at about $1 billion a year and see limited spillover.

<details><summary>References</summary>
<ul>
<li>US House unanimously passes export-control bill in emphatic rebuke to Trump | House of Representatives | The Guardian</li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#used market`, `#collateralized debt`

---