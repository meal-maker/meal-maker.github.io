---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 35 items, 11 important content pieces were selected

---

**Technology News**
1. [26-Year-Old glibc Local Privilege Escalation Gives Root Without Password](#item-tech-news-1) ⭐️ 9.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](#item-tech-news-2) ⭐️ 9.0/10
3. [Google Discloses Code Exfiltration from AI Testing Environment](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia Customers Explore Google and AMD Chips, Google Expects 2027 Parity](#item-tech-news-4) ⭐️ 8.0/10
5. [Anonymous GitHub Repo Claims Langlands Reciprocity and Grand Riemann Hypothesis](#item-tech-news-5) ⭐️ 7.0/10
6. [Telegram Open-Sources TinyASR: 75-Language On-Device Speech Recognition](#item-tech-news-6) ⭐️ 7.0/10
7. [SpaceX Files FCC Application for 605-Satellite Lunarlink Lunar Communications System](#item-tech-news-7) ⭐️ 7.0/10
8. [ByteDance Releases SeedWorld World Model, Tops Five Public Benchmarks](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Diffusion Serving](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [China Announces 2027 Subsidy Policy for Equipment Renewal and Consumer Trade-ins](#item-finance-news-1) ⭐️ 8.0/10
2. [Six Ministries Issue Urban Infrastructure &\#x27;15th Five-Year Plan&\#x27;, Target Modern System by 2030 with 770,000 km Pipeline Work](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-Year-Old glibc Local Privilege Escalation Gives Root Without Password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

A critical local privilege escalation vulnerability in glibc, present for 26 years, allows an attacker to gain root privileges without a password. The flaw lies in the dynamic linker&\#x27;s handling of privileged environment variables, where a blacklist can be bypassed by using the \`OUTPUT\_CHARSET\` variable instead of an explicitly blocked one. Attackers exploit programmable charset substitution rules and UTF-7 encoding quirks—such as NUL bytes being encoded as \`+AA\`—to manipulate string length calculations and achieve privilege escalation. The issue affects Linux systems using glibc and has drawn significant technical analysis and community attention due to the foundational nature of the library.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the GNU C Library, the core C library used by nearly all Linux systems, and setuid programs like su run with elevated privileges such as root, making flaws in their handling of untrusted input a serious local privilege escalation risk. The vulnerability, tracked as CVE-2026-136270, stems from glibc&\#x27;s processing of the OUTPUT\_CHARSET environment variable together with UTF-7 encoding, which allows a format-string injection that a local user can trigger through setuid binaries on affected distributions like Debian and Ubuntu.

**「Local privilege escalation risk」** Local users on systems with glibc versions 2.2 through 2.44 can potentially escalate to root without a password, as the unsanitized OUTPUT\_CHARSET environment variable is passed to AT\_SECURE programs; Red Hat and Ubuntu have published vulnerability entries for CVE-2026-136270.

**「Community Discussion」** Commenters emphasize that the vulnerability stems from multiple unsafe string operations, including a missed privileged environment variable blacklist entry for OUTPUT\_CHARSET, programmable charset substitution, and UTF-7 encoding changing NUL bytes to &\#x27;+AA&\#x27; and altering computed lengths. One commenter notes that no exploit script was provided, making independent verification difficult.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-136270">NVD-CVE-2026-136270</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE-2026-136270 | Ubuntu</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#vulnerability`, `#local-privilege-escalation`, `#linux`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

A report published to the oss-security mailing list on December 29, 2026, describes a Linux kernel vulnerability named ConfusedTCP that allows remote kernel memory corruption on default configurations. The flaw, identified by agusnicco, is characterized as a TCP-related issue and is critical because it can be triggered by remote attackers without non-default settings. Community comments note that the vulnerability is IPv6-related and that the blast radius may not be universal, with one commenter stating that version 7.4 is reportedly unaffected. A corrected iptables mitigation command is also provided in the discussion because the mailing list archive mangled the original.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** ConfusedTCP is a Linux kernel vulnerability that permits remote memory corruption on default configurations. According to the oss-security posting, the flaw became possible in kernel v3.6 \(released 2012-09-30\); the kernel follows a pointer to a per-CPU statistics counter and increments it, corrupting memory and potentially causing a kernel panic or remote code execution.

**「Impact」** Systems with affected Linux kernels using default network settings are at risk of remote kernel memory corruption, making remediation a priority even though the precise exploit impact and affected version ranges are not fully specified in the source item.

**「Community discussion」** Commenters describe the flaw as another IPv6 bug and caution that the &\#x27;universal&\#x27; blast radius claim is incorrect, with one noting that kernel version 7.4 is reportedly unaffected. A separate comment provides the correct iptables command for a destination-unreachable ICMP mitigation, noting the mailing list archive mangled the original.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#linux`, `#security`, `#vulnerability`, `#kernel`, `#tcp`

---

<a id="item-tech-news-3"></a>
### [Google Discloses Code Exfiltration from AI Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that an attacker used stolen employee credentials to exfiltrate code for versions of two widely available AI models from a testing environment. The company said no user data was compromised and that it has seen no indication the perpetrator accessed other models. The stolen material appears to be model-related code rather than complete model weights, though Google did not specify the exact form or versions. Media reports on 29 December 2026 linked the stolen code to Gemini AI models over the Christmas period. The incident highlights intellectual-property risks for frontier AI developers even when production systems and user data remain unaffected.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Testing environments often contain copies of model code and related artifacts so engineers can evaluate changes before deployment. Exfiltration of code from such an environment can reveal inference logic or internal architecture but typically does not include the trained parameters that define a model&\#x27;s behavior. Stolen employee credentials remain a common initial access vector even at organizations with strong security controls.

**「Impact」** Google faces the loss of proprietary model-related code, but there is no evidence of user data exposure or access to production AI systems.

**「Community Discussion」** Commenters expressed surprise that Google&\#x27;s security controls were bypassed, and several noted the confusing distinction between stolen code and model access, speculating the attacker took inference code rather than model weights. Others debated whether the disclosure reflects transparency or a broader intellectual-property race between frontier and open-weight labs.

**Tags**: `#security`, `#artificial intelligence`, `#Google`, `#Gemini`, `#code exfiltration`

---

<a id="item-tech-news-4"></a>
### [Nvidia Customers Explore Google and AMD Chips, Google Expects 2027 Parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

Nvidia&\#x27;s grip on the AI chip market is loosening as customers increasingly discuss using Google and AMD alternatives, according to a Reuters report citing people familiar with the matter. Google expects its chip production to reach parity with Nvidia in 2027, and Meta has agreed to rent most of the 2027 TPU capacity from a Google-Blackstone joint venture. The near-term financial impact on Nvidia may be limited, as the company says its chips are in short supply and projects 75% revenue growth next fiscal year. Microsoft&\#x27;s commercial business CEO said the company does not want to be dependent on any single supplier and will continue developing its own chips. Nvidia also faces continued scrutiny from U.S. lawmakers after CEO Jensen Huang&\#x27;s resignation last month and subsequent return.

telegram · zaihuapd · Dec 30, 02:09

**「Context: AI accelerator market」** AI model training has relied heavily on Nvidia&\#x27;s GPUs, making Nvidia the dominant supplier of AI accelerators. Google&\#x27;s tensor processing units \(TPUs\) are custom chips developed for AI workloads, and AMD also offers competing AI accelerators, giving customers alternatives. The reported shift includes Google projecting 2027 production parity with Nvidia and Meta leasing most 2027 TPU capacity from the Google-Blackstone venture.

**「Impact」** For Nvidia, the shift in customer willingness and Meta&\#x27;s 2027 TPU capacity commitment signal a potential erosion of its near-monopoly in AI accelerators, though the company&\#x27;s reported supply constraints and 75% next-fiscal-year revenue growth projection temper immediate financial impact.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/">Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist</a></li>
<li><a href="https://worldattention.com/stories/google-ai-chip-production-expansion-and-meta-tpu-lease-agreement-2026-2027-a616786e5d">Google Targets Nvidia Chip Output by 2027 as Meta ...</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#AMD`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [Anonymous GitHub Repo Claims Langlands Reciprocity and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 7.0/10

An anonymous GitHub repository at constantterm/gln has posted a paper claiming proofs of Langlands reciprocity for GL\_n over number fields and the Grand Riemann Hypothesis, drawing rapid attention on Hacker News. The work may involve AI assistance and remains unverified pending expert review. A Scientific American article link is included in the submission. Community comments suggest the repository may be an unredacted version of a release tied to mathematician Levent Alpoge or collaborators, and note that if valid it would settle multiple major open problems including modularity of elliptic curves, Fontaine-Mazur, and Generalized Ramanujan.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Background」** The Langlands program, named for Robert Langlands, is a set of conjectures formulated in the 1960s that proposes deep connections between number theory and harmonic analysis and is often called a &quot;grand unified theory of mathematics&quot; \(tool-1-1\). The case &quot;GL\_n over number fields&quot; is a central form of Langlands reciprocity, while the Grand Riemann Hypothesis is the statement that the nontrivial zeros of all automorphic L-functions lie on the critical line \(tool-2-1\). The claimed proof appears as a large Lean formalization, reportedly containing around 18 million lines of code, and is being examined for correctness before it can be accepted as established mathematics \(tool-1-2\).

**「Potential mathematical impact」** If the claimed proof is verified, it would establish Langlands reciprocity for GL\_n over number fields and imply that all functions covered by the Grand Riemann Hypothesis lie in the Selberg class; Lean formalization files have been posted, but acceptance still depends on peer review.

**「Community Discussion」** Commenters point to evidence that the repository matches a redacted release attributed to Levent Alpoge, with one noting the 100-column line break as a clue. Others discuss which open problems it would resolve and argue that if verified it could radically change how mathematical research is structured.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math ’ s ‘ grand unified theory ’ just solved ... | Scientific American</a></li>
<li><a href="https://www.youtube.com/watch?v=pGTt7OQWDnM">Grand Unifying Theory of Maths Solved !! The Langlands ... - YouTube</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity for GLn ...</a></li>

</ul>
</details>

**Tags**: `#mathematics`, `#AI`, `#Langlands-program`, `#Riemann-hypothesis`, `#proof-verification`

---

<a id="item-tech-news-6"></a>
### [Telegram Open-Sources TinyASR: 75-Language On-Device Speech Recognition](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has released TinyASR, an open-source speech recognition library on GitHub and Hugging Face. It includes an INT4-quantized Zipformer model that supports 75 languages and is approximately 30–38 MiB per model. Founder Pavel Durov stated it ranked first across all categories on Hugging Face and is the best on-device speech-to-text model for those 75 languages. The model runs on mobile, desktop, and browser via WebAssembly, and is free for anyone to use in their own projects.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR is an open-source speech recognition library from Telegram that provides quantized INT4 Zipformer models along with corresponding float32 checkpoints, optimized for small download size and on-device inference. The models cover 75 languages and are about 30–38 MiB each, with support for mobile, desktop, and WebAssembly runtimes, released under the Apache-2.0 license. Zipformer is a neural network architecture for automatic speech recognition, and INT4 quantization reduces model size and memory use while maintaining competitive accuracy.

**「Impact」** Developers can now integrate a free, compact multilingual speech recognition model into mobile, desktop, or WebAssembly-based applications without relying on cloud services.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source`, `#edge-ai`, `#quantization`, `#multilingual`

---

<a id="item-tech-news-7"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink Lunar Communications System](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has filed an FCC application for “Lunarlink,” a proposed 605-satellite lunar communications system. The constellation would include 288 satellites in lunar orbit to cover the lunar surface and 317 satellites in cislunar space to relay communications for spacecraft such as Starship. The lunar-orbit segment would use up to 10 orbital layers at altitudes between 300 and 1,800 kilometers, with an additional high-resolution lunar surface imaging layer below 300 kilometers. Each satellite would weigh about 2,500 kilograms, have a five-year design life, and be deployed by Starship, using optical links to connect with Starlink and phased array antennas to support lunar rover control, lunar navigation, and crewed spacecraft data transmission.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** SpaceX currently operates Starlink, a low Earth orbit satellite internet constellation, and has been expanding its satellite-based connectivity services. The Federal Communications Commission \(FCC\) must approve applications for US-licensed satellite systems, including those operating beyond Earth orbit. This Lunarlink filing is a first look at how SpaceX plans to extend its Starlink business beyond Earth as NASA and other space agencies prepare to return humans to the lunar surface.

**「Impact」** If approved and deployed, Lunarlink could provide dedicated lunar-surface and cislunar relay capacity for Starship and future lunar missions, but the proposal currently remains only an FCC application.

<details><summary>References</summary>
<ul>
<li><a href="https://interestingengineering.com/space/spacex-lunarlink-satellite-network-moon-fcc-approval">SpaceX seeks FCC approval for 605-satellite Lunarlink network ...</a></li>
<li><a href="https://finance.yahoo.com/technology/articles/spacex-seeks-fcc-approval-605-201700381.html?fr=sycsrp_catchall">SpaceX Seeks FCC Approval for 605 Satellite &quot;Lunarlink ...</a></li>

</ul>
</details>

**Tags**: `#spacex`, `#satellite-constellation`, `#lunar-communications`, `#cislunar-infrastructure`, `#fcc`

---

<a id="item-tech-news-8"></a>
### [ByteDance Releases SeedWorld World Model, Tops Five Public Benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance Seed released the interactive world model SeedWorld on December 29, which generates real-time virtual worlds from text prompts or images. The 1.0 Preview version claims to surpass previous best results on five public benchmarks, with a physics prediction score of 61.00 versus 55.10 for second place. Users can control viewpoint, object motion, and events via keyboard, mouse, or text commands, drag objects to specify trajectories, and receive synchronized sound generation. ByteDance states the model can also train robots and improve real-machine task success rates. The preview is currently available only to invited enterprises, with a waitlist for other users.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** ByteDance Seed is the company&\#x27;s AI research division responsible for foundation models such as the Doubao and Seed series, and it publishes models and benchmarks through Papers with Code. World models in generative AI aim to learn a simulation of an environment that can predict how it evolves under actions, which is useful for embodied AI and robotics training. Public benchmarks for these models typically measure physical prediction, visual quality, and action responsiveness, allowing comparisons like the five benchmarks cited for SeedWorld.

**「Access and practical use」** Invited enterprises can access the SeedWorld 1.0 Preview through ByteDance&\#x27;s Volcengine Ark as model ID doubao-seed-world-1-0-preview-261215, streaming 720p 24fps interactive video with synchronized audio for up to 60 seconds per session, while other users must join a waitlist. Robotics researchers may use it as a simulation environment to optimize VLA policies, with reported real-robot task success improving as reinforcement-learning compute increases.

<details><summary>References</summary>
<ul>
<li><a href="https://paperswithcode.co/orgs/bytedance-seed">ByteDance Seed — papers and benchmarks | Papers with Code</a></li>
<li><a href="https://aifrontierdb.com/models/seedworld/">ByteDance SeedWorld 1.0: Weights, 720p 24fps &amp; API</a></li>
<li><a href="https://robotics.hellobike.com/news/2026-12-29-seedworld-4d">字节发布SeedWorld世界模型，强化学习优化VLA真机策略 · 新闻</a></li>

</ul>
</details>

**Tags**: `#world model`, `#generative AI`, `#embodied AI`, `#robotics`, `#ByteDance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Diffusion Serving](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** The authors introduce vllm-omni-torchtpu 0.34.0, a Cloud TPU backend for vLLM-Omni, which extends vLLM serving to text, image, video, and audio models. Earlier vllm-torchtpu provided a TPU platform for core vLLM, but diffusion and omni-modality serving still lacked TPU support.

**「Solution」** The first release runs vLLM-Omni&\#x27;s pipelines and schedulers unmodified on TPU v7x \(Ironwood\) and validates FLUX, Qwen-Image, Wan, and LTX-2 for image and video tasks without model code changes. It uses Pallas flash attention as the default diffusion attention backend, a fused QK-norm/RoPE kernel for Wan, and optional torch.compile for FLUX, Qwen-Image, and Wan \(LTX-2 compile is on the roadmap\). Serving scales to 8 devices on a single host via tensor, CFG, Ulysses sequence, and ring attention parallelism, with flags such as --tensor-parallel-size and --ulysses-degree. Every PR runs CI on TPU v7x and nightly jobs verify outputs against diffusers references; multi-host serving is not yet supported, and the post reports no measured performance data.

**「Takeaway」** This first release is primarily a foundation for practitioners already deploying diffusion models on single-host Cloud TPU v7x, offering validated model coverage and TPU-specific kernels while leaving multi-host serving, v6e recipes, LTX-2 compilation, and FP8/caching optimizations for future work.

**Tags**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Announces 2027 Subsidy Policy for Equipment Renewal and Consumer Trade-ins](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 8.0/10

China&\#x27;s National Development and Reform Commission and Ministry of Finance announced the 2027 subsidy policy for equipment renewal and consumer trade-ins, broadly continuing 2026 support. The policy covers residential elevator upgrades and installations, household cleaning robots, and gas wall-hung boiler replacements for clean-heating users in northern regions, among other items.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The 2027 notice is issued by the National Development and Reform Commission and the Ministry of Finance with State Council approval, continuing the support categories from the 2026 national equipment renewal and consumer trade-in program.

**Tags**: `#China`, `#fiscal policy`, `#subsidies`, `#equipment renewal`, `#consumer trade-in`

---

<a id="item-finance-news-2"></a>
### [Six Ministries Issue Urban Infrastructure &\#x27;15th Five-Year Plan&\#x27;, Target Modern System by 2030 with 770,000 km Pipeline Work](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

China&\#x27;s six ministries issued the &\#x27;15th Five-Year Plan&\#x27; for urban infrastructure, targeting a modern system by 2030, including construction or renovation of 770,000 km of underground pipelines.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The &\#x27;15th Five-Year Plan&\#x27; is China&\#x27;s national five-year policy framework for the 2026–2030 period.

**Tags**: `#China`, `#urban infrastructure`, `#five-year plan`, `#construction`, `#policy`

---