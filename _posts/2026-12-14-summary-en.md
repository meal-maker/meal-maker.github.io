---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 34 items, 7 important content pieces were selected

---

**Technology News**
1. [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent](#item-tech-news-1) ⭐️ 8.0/10
2. [CVE-2026-146431: Dropbear SSH Timing Leak Exposes ECDSA Private Keys](#item-tech-news-2) ⭐️ 8.0/10
3. [GPT-6.3 Astra Creates 2D/3D Animation via Code and Image Generation](#item-tech-news-3) ⭐️ 8.0/10
4. [Microsoft Azure Multi-Region Storage Infrastructure Outage Exceeds 8 Hours](#item-tech-news-4) ⭐️ 8.0/10
5. [Developer builds 144 km² 3D open world of hometown using old Echo Dot](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [China to collect consumption tax on cars, yachts and jewelry at retail stage from 2027](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

The Gravity Linux project has announced a release that enables Linux on Apple M4 Macs with Vulkan 1.4 support. It introduces an inline DSP audio path called beatdropd, which processes output samples and monitors sense data; this is described by a commenter as “dramatically superior” to Asahi Linux’s out-of-band speakersafetyd monitor that shuts off or attenuates audio when risk is detected. The release post also reportedly signals that an M5 launch is imminent, though no additional launch details are provided. Commenters note the effort builds on upstream Asahi patches and hope it will eventually be upstreamed so arbitrary Linux distributions can run on Apple hardware.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**「Background」** Gravity Linux is a Fedora-based distribution targeting Apple Silicon Macs, building on upstream work from the Asahi Linux project, which reverse-engineered support for Apple&\#x27;s custom M-series chips. Asahi&\#x27;s audio safety approach uses an out-of-band monitor \(speakersafetyd\) that reacts to speaker sense data, while Gravity&\#x27;s new alpha introduces an inline DSP path \(beatdropd\) and adds Vulkan 1.4/D3D12 support to its GPU driver. The alpha covers M4-class Macs and the MacBook Neo.

**「Impact」** M4 Mac owners gain a new Linux option with Vulkan 1.4 and a more robust inline DSP speaker-protection path, but the software still depends on Asahi patches and has not been fully upstreamed across distributions.

**「Community Discussion」** Community reaction is mostly enthusiastic, with praise for the inline DSP design and hopes for upstreaming to arbitrary distributions like NixOS. A counterpoint reminds readers that these “vibe-coded” distros rely on Asahi’s upstream patches and that Asahi’s upstreaming benefits everyone.

<details><summary>References</summary>
<ul>
<li><a href="https://tldr.tech/story/c1bb83fd-af69-4539-89ba-455fdba27859">Linux For All M4 Class Macs with Vulkan 1.4 ; Significant M5 ...</a></li>
<li><a href="https://github.com/AsahiLinux/asahi-audio">GitHub - AsahiLinux/ asahi - audio : Userspace audio for Asahi Linux</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple-m4`, `#vulkan`, `#open-source`, `#systems`

---

<a id="item-tech-news-2"></a>
### [CVE-2026-146431: Dropbear SSH Timing Leak Exposes ECDSA Private Keys](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 8.0/10

CVE-2026-146431 describes a timing leak in Dropbear SSH that can allow extraction of ECDSA private keys. The vulnerability is a side-channel that, according to the analysis, leaks the host private key, which could enable server impersonation rather than unauthorized access. Dropbear is widely deployed in embedded and network devices, many of which may not receive firmware updates, increasing the practical risk. Community comments note that ECDSA was disabled by default in all past and present stable releases of OpenWrt, except recent snapshots, limiting exposure in that environment.

hackernews · cyphar · Dec 14, 00:31 · [Discussion](https://news.ycombinator.com/item?id=50883369)

**「Background」** Dropbear SSH is a lightweight SSH server and client widely used in embedded systems and network devices. The vulnerability affects versions before 2026.95 and stems from a timing side-channel in ECDSA signing within the libtomcrypt library, which can leak private key information over a network. Timing attacks against ECDSA are possible because short Weierstrass curves are difficult to implement in constant time, and P-521 curves share similar risks.

**「Impact」** Systems running Dropbear with ECDSA host keys enabled and reachable over a network are at risk of private key recovery and subsequent server impersonation; OpenWrt stable releases are largely unaffected because ECDSA is disabled by default.

**「Community Discussion」** Commenters clarified that the leak affects the host private key, making server impersonation possible but not direct unauthorized access, and noted that OpenWrt stable releases have ECDSA disabled by default. Concerns focused on the large number of unpatched embedded devices and whether exposed Dropbear instances are common on public networks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.strix.ai/cve/CVE-2026-146431">CVE - 2026 - 146431 : Dropbear SSH Vulnerability (CVSS 8.7)</a></li>
<li><a href="https://news.ycombinator.com/item?id=50883369">CVE - 2026 - 146431 : Dropbear SSH Timing Leak Allows... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#cryptography`, `#ssh`, `#vulnerability`, `#embedded-systems`

---

<a id="item-tech-news-3"></a>
### [GPT-6.3 Astra Creates 2D/3D Animation via Code and Image Generation](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

Simon Willison reports that OpenAI&\#x27;s GPT-6.3 Astra, generally available for about 48 hours, shows notably strong 2D and 3D animation and modeling capabilities. In his test, using the ChatGPT iOS app in a Work session with Astra Ultra and the prompt &\#x27;Make the most AI-slop video you possibly can&\#x27;, the model produced a 30-second animated video by combining static images from the image\_gen tool with custom animation code. The result was built from six triptych images and 1,635 lines of C++, 660 lines of Python, and 158 lines of JavaScript, including a fluid simulation for tears, procedural coins and banknotes, and cyclist leg deformation. Astra also generated narration with CMU Flite, music with FluidSynth and the TimGM6mb.sf2 sound font, and captions via a Node script. Willison notes the model chose a pelican riding a bicycle as a deliberate Easter egg because ChatGPT memory injected his personal benchmark and context, which he continues to dislike.

rss · Simon Willison · Dec 13, 22:16

**「Background」** OpenAI retired its dedicated Sora video generation model earlier this year; GPT-6.3 Astra instead creates animated video by writing code and using the image\_gen tool for reference frames. The underlying image model is not exposed but Willison expects it to be ChatGPT Images 2.6, released on November 4th.

**「Impact」** Users of GPT-6.3 Astra may need to rely on generated multi-language animation code and static image\_gen outputs rather than a dedicated video model to produce complex animated video, as demonstrated by Willison&\#x27;s 30-second result.

**Tags**: `#GPT-6.3 Astra`, `#OpenAI`, `#video generation`, `#3D modeling`, `#AI`

---

<a id="item-tech-news-4"></a>
### [Microsoft Azure Multi-Region Storage Infrastructure Outage Exceeds 8 Hours](https://m.sohu.com/a/1114383788_313745) ⭐️ 8.0/10

Microsoft Azure is experiencing a multi-region storage infrastructure outage that has lasted over 8 hours, making some storage resources inaccessible and affecting other cloud services that depend on that infrastructure. Microsoft states there is currently no evidence of a cyberattack and says the failure may be related to a recent software or configuration change, with the cause still under investigation. The company has paused routine deployment activities and started server recovery procedures, but has not yet determined a full recovery time.

telegram · zaihuapd · Dec 14, 00:59

**「What is Azure Storage and why this outage matters」** Azure Storage provides foundational cloud storage services such as blobs, files, queues, and tables that many higher-level Azure services and customer applications depend on. A multi-region storage infrastructure failure can therefore cascade into outages for dependent services across multiple regions. Microsoft&\#x27;s initial investigation indicates the incident may be linked to a recent software or configuration change in storage-management components rather than a cyberattack.

**「Impact」** Azure customers relying on affected storage resources or dependent cloud services may face continued access disruptions until recovery completes, with no announced full recovery timeline.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/14/india-indigo-flights-cancelled-microsoft-outage.html">India&#x27;s largest airline cancels flights amid global Microsoft outage</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lYdnZqUEVoRkVlWlFxVVdWSnF5Z0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">IndiGo cancels flights in India amid Microsoft Azure outage - Overview</a></li>
<li><a href="https://uz.kursiv.media/en/2026-12-14/microsoft-outage-indigo-flight-cancellations/">Microsoft outage grounds hundreds of flights across India</a></li>

</ul>
</details>

**Tags**: `#cloud`, `#azure`, `#infrastructure`, `#outage`, `#devops`

---

<a id="item-tech-news-5"></a>
### [Developer builds 144 km² 3D open world of hometown using old Echo Dot](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) ⭐️ 7.0/10

Developer kotrys\_bartas turned his hometown into a 144 km² 3D open world by using an old Amazon Echo Dot as the conversational interface to an AI generation pipeline. The resulting game has reportedly been enjoyed by real neighbors, though some commenters criticize its visual quality. Cost comparisons in the discussion suggest generating individual buildings with Anthropic Claude models costs roughly $0.50 with Sonnet and up to $10 with Opus, while the original poster&\#x27;s approach operates on a $100/month plan. The author notes that the main limits of AI may be human imagination, and other users point out that the same voice and LLM workflow can be self-hosted on small devices like an 8GB Orin Nano.

hackernews · kotrys\_bartas · Dec 13, 14:14 · [Discussion](https://news.ycombinator.com/item?id=50876644)

**「Background」** The project combines an Amazon Echo Dot as a voice interface with OpenAI Codex to drive automated 3D generation. OpenStreetMap provides geographic data, while Python, Blender, and Three.js are used to create and render the browser-based world. The developer notes the Echo Dot offers clearer audio, fewer interruptions, and a controllable color indicator compared with using a phone and Siri.

**「Community Discussion」** Commenters are generally impressed, with one noting real neighbors enjoyed the result, but others point out that AI-generated game quality remains weak. Cost and scale are key concerns: one user reports Sonnet at about $0.50 per building and Opus up to $10, while another suggests self-hosting voice TTS and STT on an 8GB Orin Nano to reduce dependencies.

<details><summary>References</summary>
<ul>
<li><a href="https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/">I turned my hometown into a 144 km² open world by talking to an old ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50876644">I turned my hometown into a 144 km² open world by talking to an old ...</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#3d-generation`, `#llm`, `#game-development`, `#voice-interface`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · Dec 14, 00:00

**「Background」** The Ascend team evaluated DeepSeek-V4.1-Flash decode with vLLM Ascend on a 64-NPU Atlas 950 SuperPoD, aiming to understand how expert parallelism and framework overheads affect throughput for a 128K/1K workload.

**「Solution」** Across batch sizes 8–256 per NPU, vLLM-Ascend W4A4 output throughput ranged from 2,559 to 11,063 tok/s/NPU, closely tracking or slightly exceeding DeepInfer reference points. Scaling from EP8 to EP64 at 32 requests per NPU raised throughput from 3,409.63 to 6,604.65 tok/s/NPU, primarily because target MegaMoE time dropped from 18.16 ms to 5.06 ms per step as local expert counts fell. Framework optimizations included sharing KV metadata across cache groups, pinning CPU threads to NUMA-local pools, and fine-grained TP for attention output projection and LM head to reduce per-NPU weight reads. The authors also optimized MegaMoE&\#x27;s W4A4 path by writing MXFP4 activations directly into dispatch buffers, fusing SwiGLU/requantization between GMM1/GMM2, using URMA remote writes for Combine, and Data-as-Flag completion. They note that gains diminish after EP32 because the non-MoE portion \(~8 ms\) stays constant.

**「Takeaway」** Wider expert parallelism pays off until communication and constant overheads dominate, and the work shows that careful framework-level and kernel-level optimizations can approach vendor reference throughput on a 64-NPU cabinet.

**Tags**: `#vLLM Ascend`, `#Ascend NPU`, `#Mixture-of-Experts inference`, `#expert parallelism`, `#quantization`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to collect consumption tax on cars, yachts and jewelry at retail stage from 2027](https://www.peopleapp.com/column/30053768626-500007830584) ⭐️ 7.0/10

China’s finance, customs, and tax authorities announced that from January 1, 2027, consumption tax on cars, motorcycles, yachts, and other precious jewelry and jade will be collected at the retail stage instead of the production \(import\) stage, and consumers will not need to file consumption tax returns.

telegram · zaihuapd · Dec 14, 09:34

**「Background」** The change moves the collection point from manufacturers and importers to retailers, while the notice does not state that the tax rates on those goods will change.

**Tags**: `#consumption tax`, `#fiscal policy`, `#tax reform`, `#automobiles`, `#China`

---