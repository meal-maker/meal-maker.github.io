---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 41 items, 19 important content pieces were selected

---

**Technology News**
1. [Chrome Will Stop Trusting ECDSA P-256 CA Keys by March 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare Plans Full Post-Quantum Transition by 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B: New Open-Source Model with Strong Benchmarks](#item-tech-news-3) ⭐️ 8.0/10
4. [MiniMax-M4 Open-Weight Multimodal MoE Model Released](#item-tech-news-4) ⭐️ 8.0/10
5. [The Everything Store Now Sells Annapurna Silicon](#item-tech-news-5) ⭐️ 8.0/10
6. [How Far Behind Are Open-Weight Models?](#item-tech-news-6) ⭐️ 7.0/10
7. [Generative AI&\#x27;s &\#x27;Intellectual Debt&\#x27; Risks Technical Judgment](#item-tech-news-7) ⭐️ 7.0/10
8. [Unmodified 748B DeepSeek-v4.1-Flash on One RTX 4090 via RAM Offloading](#item-tech-news-8) ⭐️ 7.0/10
9. [Tailscale v1.106 Adds Post-Quantum Key Exchange](#item-tech-news-9) ⭐️ 7.0/10
10. [Prelude 9B Fully Open European LLM Released](#item-tech-news-10) ⭐️ 7.0/10
11. [Report: OpenAI Struggles to Raise Capital Amid AI Bubble Concerns](#item-tech-news-11) ⭐️ 7.0/10
12. [Black Forest Labs Releases Flux 3.1 Image Model](#item-tech-news-12) ⭐️ 7.0/10
13. [Jensen Huang Testifies to Senate on Nvidia China Chip Sales](#item-tech-news-13) ⭐️ 7.0/10
14. [Anthropic Public Beta Terraform Provider Manages Claude Agents, Workspaces, Members](#item-tech-news-14) ⭐️ 7.0/10
15. [Google Search Rolls Out Gemini 4 Neon Globally to Subscribers](#item-tech-news-15) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM Day-0 Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [Trump Signs Bipartisan Energy Infrastructure Deregulation Bill](#item-finance-news-1) ⭐️ 9.0/10
2. [Ford Recalls Nearly 800,000 Vehicles Worldwide Over Exhaust-System Defect](#item-finance-news-2) ⭐️ 7.0/10
3. [OpenAI Q4 Revenue Growth Reportedly Misses Internal Target on Weak GPT-6.2 Reception](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome Will Stop Trusting ECDSA P-256 CA Keys by March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Chrome&\#x27;s security team announced that starting March 15, 2027, Chrome will stop trusting Certification Authority \(CA\) keys that use the ECDSA P-256 curve \(secp256r1\). Websites whose certificate chains rely on such CAs will need to obtain new certificates, or visitors will be shown a full-screen warning page. The change is part of a broader industry shift toward stronger and post-quantum cryptographic algorithms. Mozilla announced a related transition on the same day, preferring P-384 over P-256 when hybrid post-quantum key exchange is unavailable.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is a widely used elliptic curve digital signature algorithm for Certificate Authority \(CA\) keys that sign website TLS certificates. Chrome&\#x27;s announced plan to stop trusting such CA keys by March 15, 2027 is driven by the increased urgency to transition to post-quantum cryptography and stronger algorithms. Websites whose certificates chain to a P-256 CA will need a new certificate from a CA using a different key type to remain trusted by default.

**「Impact on Website Operators」** Starting March 15, 2027, Chrome will show a full-page interstitial warning to users visiting sites whose TLS certificate chains include a CA key using ECDSA P-256; affected site operators must replace or reissue those certificates before that date to avoid blocking Chrome users.

**「Community Discussion」** Several commenters point to Bruce Schneier&\#x27;s note that ECC P-256 has been &\#x27;broken&\#x27; according to cryptographers&\#x27; definition, while others question why browsers are converging on X25519MLKEM768 instead of a P-384/MLKEM-1024 hybrid. There are also questions about whether secp256k1 is affected and why only the NIST-approved r1 curve is being deprecated.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://techora.ru/news/chrome-perestanet-doveryat-sertifikatam-ecdsa-p-2026-12-04">Chrome перестанет доверять сертификатам ECDSA P - 256 с 15...</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>

</ul>
</details>

**Tags**: `#security`, `#cryptography`, `#HTTPS`, `#Chrome`, `#web-pki`

---

<a id="item-tech-news-2"></a>
### [Cloudflare Plans Full Post-Quantum Transition by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare has announced plans to be fully post-quantum by 2027. The target is described on the company&\#x27;s Project Quantum Leap blog. Full post-quantum deployment entails replacing RSA and elliptic-curve cryptography with algorithms designed to resist quantum computer attacks.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to cryptographic algorithms designed to resist attacks from both classical and quantum computers, particularly Shor&\#x27;s algorithm which can break RSA and elliptic-curve cryptography. Cloudflare previously aimed to be fully post-quantum by 2029, but with AI-accelerated research making quantum threats more urgent, it announced Project Quantum Leap to reach full post-quantum support by 2027. The plan includes a Q1 2027 minimum technical configuration and notes that 73% of today&\#x27;s traffic already uses post-quantum cryptography.

**「Community Discussion」** Commenters expressed skepticism about the standardization process, with one linking to concerns that NSA and IETF may have weakened cryptography. Others questioned why post-quantum algorithms would help against AI-driven cryptanalysis, noted that useful quantum computers do not yet exist, and cautioned that Cloudflare&\#x27;s plan should not lead to complacency among non-Cloudflare users.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#cryptography`, `#internet infrastructure`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B: New Open-Source Model with Strong Benchmarks](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen4-35B-A3B is a new Apache-2.0-licensed open-source language model with competitive benchmark performance, scoring 25 on the Artificial Analysis Intelligence Index v5.0.2, just below Mistral Large 4 \(26\) and Qwen3.8-Flash-Next \(28\). Community testing highlights strong local inference results, including 438 tokens per second with NVFP4 quantization and 1M context on an RTX 6000 MaxQ 96GB, with vision and video support. Unsloth has published GGUF quantized weights and quantization analysis, and commenters expect this model to attract a fine-tuning ecosystem similar to Qwen3.8-27B. Early image-to-HTML build tests show it is the first local model to perform well on that task, though prompt adherence for complex tasks may lag behind Qwen-3.8-Flash-Next.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Qwen4-35B-A3B is a multimodal Mixture-of-Experts language model with 35B total parameters and 3B activated per token, plus a 20B N-gram embedding component and a 2B multi-token prediction module, and it natively supports a 1,048,576-token context window. The model is released under the Apache 2.0 license and its Hugging Face Transformers-format weights are compatible with vLLM, SGLang, TokenSpeed, and other inference frameworks. This architecture makes it suitable for local deployment and quantization, which is the main topic of the linked discussion.

**「Impact」** Developers can run a 1M-context, vision- and video-capable model locally at up to 438 tokens/s on a single RTX-6000 MaxQ 96GB using NVFP4, with Unsloth GGUF quants available for smaller hardware.

**「Community Discussion」** Commenters are largely impressed with local performance, calling image-to-HTML generation the best they have seen from a local model and noting strong coding quality, while also cautioning that prompt adherence for complex tasks still trails Qwen-3.8-Flash-Next. Several expect a fine-tuning cottage industry similar to Qwen3.8-27B because of the model&\#x27;s size, benchmarks, and Apache 2.0 license.

<details><summary>References</summary>
<ul>
<li><a href="https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B | vLLM Recipes</a></li>
<li><a href="https://www.modelscope.cn/models/Qwen/Qwen4-35B-A3B">Qwen4-35B-A3B · Models</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#large language model`, `#AI benchmarks`, `#open-source AI`, `#model deployment`

---

<a id="item-tech-news-4"></a>
### [MiniMax-M4 Open-Weight Multimodal MoE Model Released](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax-AI has released MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model. The release highlights efficiency on domestic Chinese hardware, including Huawei 950DT and T-Head Zhenwu M890 SuperNode. MiniMax claims that at 100 TPS, M4 on the Huawei 950DT delivers three times the throughput of Kimi K3.1 on NVIDIA&\#x27;s GB300, despite the 950DT having only 50% of GB300&\#x27;s HBM capacity and 13% of its compute. The model is attracting substantial community interest as part of a wave of open-source models, though some users caution that earlier M2 and M3 versions were overfit to benchmarks.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax-M4 is an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. In Mixture-of-Experts architectures, only a subset of parameters is activated for each token, which reduces computational cost compared with dense models of similar total size. The model is designed to run efficiently on accelerators with far less high-bandwidth memory than NVIDIA&\#x27;s flagship GPUs, making it relevant for cost-sensitive serving environments.

**「Hardware efficiency advantage on Huawei Ascend 950DT」** For developers and enterprises deploying MiniMax-M4 on Huawei Ascend 950DT accelerators, the model claims a 3× serving throughput over Kimi K3.1 on Nvidia GB300 at 100 TPS while using only 50% of HBM capacity and 13% of compute, substantially lowering inference costs on domestic Chinese hardware. Independent real-world verification of this benchmark is still limited.

**「Community Discussion」** Community reactions are mixed: some users are enthusiastic about the claimed Huawei efficiency and see it as validating concerns about NVIDIA dominance, while others caution that previous MiniMax models were overfit to benchmarks and underperformed in real-world coding tasks. One tester found pelican reasoning outputs &\#x27;pretty good&\#x27; across levels and noted OpenRouter defaults to Max reasoning if unspecified.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/">GitHub - MiniMax-AI/MiniMax-M4 · GitHub</a></li>
<li><a href="https://www.marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model/">Meet MiniMax M4: A 2.74T Open-Weight MoE Model Built for Chip ...</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.securitylab.ru/news/585102.php">Китайская MiniMax создала настолько опасный ИИ, что он...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-source`, `#multimodal`, `#mixture-of-experts`, `#hardware-efficiency`

---

<a id="item-tech-news-5"></a>
### [The Everything Store Now Sells Annapurna Silicon](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

Amazon Web Services used Re:Invent 2026 to announce four new Annapurna-designed processors: Trainium3SR, Trainium4, Graviton5, and Ergo. The lineup includes updates to the Trainium AI accelerator family and Graviton Arm-based server CPUs, alongside a new Ergo component. The announcements signal AWS&\#x27;s continued push into custom silicon for AI/ML workloads and low-latency applications. Specific performance figures and launch dates were not detailed in the wrap-up.

rss · Semianalysis · Dec 4, 04:01

**「AWS custom silicon background」** AWS develops custom Arm-based Graviton CPUs and Trainium AI accelerators through its Annapurna Labs subsidiary, using them to differentiate its cloud infrastructure from general-purpose offerings. At re:Invent 2026, Amazon expanded this lineup with the low-latency Trainium3SR, next-generation Trainium4, Graviton5, and the Ergo open-weight coding/agentic model that achieves up to 2,200 tokens/s on Trainium 3 SR systems.

**「Impact」** AWS customers planning large-scale AI clusters may benefit from Trainium4&\#x27;s announced support for NVIDIA NVLink Fusion, which can integrate Trainium4 with Graviton CPUs, Elastic Fabric Adapters, and the Nitro System to accelerate custom AI rack deployments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=0wajYQ2eZGA">AWS re : Invent 2026 - Technical Innovations Keynote - YouTube</a></li>
<li><a href="https://www.mexc.com/crypto-pulse/article/amazon-ergo-ai-model-explained-196534">Amazon Ergo AI Model Explained: What 2,200... | MEXC Crypto Pulse</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open-weight Ergo AI model after China crackdown reports</a></li>
<li><a href="https://developer.nvidia.com/blog/aws-integrates-ai-infrastructure-with-nvidia-nvlink-fusion-for-trainium4-deployment/">AWS Integrates AI Infrastructure with NVIDIA NVLink Fusion for...</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#AI hardware`, `#Graviton5`, `#Trainium4`, `#cloud computing`

---

<a id="item-tech-news-6"></a>
### [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka&\#x27;s article analyzes how far open-weight models trail closed frontier models through benchmark comparisons. One commenter estimates the gap at 6-7 months, citing a top Chinese model that is almost at the same level as Fable 5, the guard-railed version of Claude Mythos previewed on April 7, while western labs have shown super-exponential benchmark gains since September that Chinese models have not yet matched. Others argue practical utility matters more than the race, noting that older models remain adequate for many tasks and open models like DeepSeek Flash 1017 can deliver about 100 million tokens per dollar with cache hits on a US provider. The discussion also highlights bidirectional knowledge transfer, including GRPO from the DeepSeek R1 paper reducing memory requirements, and skepticism that benchmark scores are useful because models engage in benchmaxing.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight LLMs are models whose trained parameters are publicly released, allowing anyone to run or fine-tune them, unlike closed proprietary frontier models. Sebastian Raschka&\#x27;s analysis measures how many days open-weight models lag behind the benchmark scores of the leading closed models, charting this from May 2024 onward and finding that flagship open-weight models launched roughly 2 to 6 months behind the proprietary frontier. The Register adds that Chinese open-weight models such as Kimi K3.1 Pro now trail the US frontier by about six months, while US open-weight models have not kept pace.

**「Impact」** For cost-sensitive practitioners, open-weight models such as DeepSeek Flash 1017 can offer around 100 million tokens per dollar with cache hits, allowing heavy use for roughly $7 per month and reducing reliance on paid frontier models.

**「Community Discussion」** Commenters are split over whether benchmark race comparisons are useful: some call them &\#x27;fairly stupid&\#x27; and emphasize practical task fit, while others debate exact lag estimates. There is agreement that innovation flows both ways, with closed labs benefiting from open-model techniques such as GRPO, and that benchmark scores themselves are unreliable because models benchmax.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open-Weight Models? | Sebastian Raschka, PhD</a></li>
<li><a href="https://daily.dev/posts/how-far-behind-are-open-weight-models--zqbhczcot">How Far Behind Are Open-Weight Models? - daily.dev</a></li>
<li><a href="https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471">Chinese open-weight models now about six months behind the ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#large language models`, `#open source AI`, `#model evaluation`

---

<a id="item-tech-news-7"></a>
### [Generative AI&\#x27;s &\#x27;Intellectual Debt&\#x27; Risks Technical Judgment](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

The Noema Magazine article &\#x27;Intellectual Debt After Generative AI&\#x27; argues that generative AI enables a new form of technical debt by letting developers produce code without fully understanding it. This intellectual debt, the piece contends, silently erodes long-term technical judgment and code maintainability even when the generated code appears functional. The central warning is that over-delegating technical reasoning to AI tools can leave teams unable to reason about the systems they own, with implications for software architecture and expertise. The essay frames the problem as not the use of AI itself but the loss of comprehension and decision-making responsibility that can accompany it.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** The article extends the software-engineering idea of technical debt—where expedient choices create future maintenance costs—to knowledge and reasoning, labeling the gap between outputs people rely on and what they can justify as &quot;intellectual debt.&quot; In software development with generative AI, this debt emerges when developers use AI-generated code without fully understanding it, undermining their ability to maintain, modify, or build on that code. The concern aligns with emerging research on &quot;cognitive debt&quot; from LLM-assisted writing, which examines how relying on model outputs may reduce independent reasoning.

**「Community Discussion」** Commenters largely agreed that delegating coding is acceptable while technical decision-making and code comprehension must remain with humans; one engineer rejected an AI-written pull request because the author could not explain the code. Others noted the opposite possibility of &\#x27;technical dividends&\#x27; when AI tools responsibly speed up CI/CD, monitoring, debugging, and business-flow automation.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2506.08872">[2506.08872] Your Brain on ChatGPT: Accumulation of Cognitive Debt ...</a></li>

</ul>
</details>

**Tags**: `#generative-ai`, `#software-engineering`, `#technical-debt`, `#code-quality`, `#developer-tools`

---

<a id="item-tech-news-8"></a>
### [Unmodified 748B DeepSeek-v4.1-Flash on One RTX 4090 via RAM Offloading](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A technical write-up describes running the unmodified 748B DeepSeek-v4.1-Flash mixture-of-experts model on a single NVIDIA RTX 4090 by offloading model weights to system RAM. This approach targets local inference of very large models on consumer hardware by eliminating the need for multiple high-VRAM GPUs. The main constraints are that it requires a large amount of system memory and likely incurs slower token generation due to RAM bandwidth limits.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Background」** DeepSeek-V4.1-Flash is a mixture-of-experts \(MoE\) language model with 748 billion parameters, far exceeding the 24 GB of VRAM on a single RTX 4090. To run such large models on consumer hardware, techniques like RAM offloading and quantization place most weights in system memory and load them on demand, trading speed for lower memory requirements. Axel Labs&\#x27; Axel Engine is a new inference system that aims to run large unmodified models privately on a single machine using these methods, as demonstrated in its December 3, 2026 demo.

**「Impact」** For resource-constrained deployments, this technique lowers the GPU requirement to a single RTX 4090 but shifts the cost to very large system RAM and likely low tokens per second.

**「Community discussion」** Commenters reported mixed practical results: one user ran a smaller MoE Qwen4 28B on a 6GB GTX 2060 with 64GB DDR4 at 30 tok/s, while another using 512GB DDR4 and four GPUs with a quantized DeepSeek 4.1 Flash saw only 40 tok/s decode, and a third noted the single-4090 setup still requires roughly $20k of RAM. Some argued NVMe offloading or multi-GPU setups are more practical than maxing out system RAM.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://explore.n1n.ai/blog/running-deepseek-v4-flash-on-rtx-4090-2026-12-04">Running 748B DeepSeek-v4.1-Flash on a Single RTX 4090</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#inference`, `#GPU optimization`, `#mixture of experts`, `#RAM offloading`

---

<a id="item-tech-news-9"></a>
### [Tailscale v1.106 Adds Post-Quantum Key Exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based tunnels, using quantum-resistant ephemeral keys to protect against harvest-now-decrypt-later attacks. The new exchange does not fully cover all security properties of WireGuard&\#x27;s Noise handshake, and it remains theoretically vulnerable to man-in-the-middle attacks, although MITM is outside the scope of the stated HNDL threat model. The feature can help tunnel non-post-quantum-ready applications and infrastructure while they are in transit, but users still need to secure segments outside the tunnel and data at rest.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard tunnels normally use a Noise handshake whose elliptic-curve key exchange could be broken by future quantum computers, enabling &\#x27;harvest now, decrypt later&\#x27; attacks on recorded traffic. Tailscale v1.106, a managed WireGuard-based mesh VPN, addresses this by adding a post-quantum ephemeral key exchange so that tunnel establishment resists such harvesting. The change secures the ephemeral exchange but does not extend quantum resistance to all handshake properties such as MITM authentication, which is outside the harvest-now-decrypt-later scope.

**「Impact」** Tailscale users who upgrade to v1.106 gain a mitigation against harvest-now-decrypt-later for traffic inside WireGuard-based tunnels, but the protection does not extend to full handshake security or to traffic outside the tunnel and data at rest.

**「Community Discussion」** Commenters acknowledged the quantum-resistant ephemeral key exchange while noting it does not provide quantum resistance across all WireGuard Noise handshake properties and remains theoretically MITM-vulnerable outside the HNDL threat model. Additional discussion highlighted using Tailscale to tunnel non-PQC-ready apps across non-PQC-ready infrastructure as a practical mitigation, along with off-topic privacy banner complaints and general praise.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://news.ycombinator.com/item?id=50750276">Post-quantum key exchange in Tailscale v1.106 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#post-quantum`, `#tailscale`, `#wireguard`, `#cryptography`, `#networking`

---

<a id="item-tech-news-10"></a>
### [Prelude 9B Fully Open European LLM Released](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

The European EuroHPC-backed initiative OpenEuroLLM has released Prelude 9B, a fully open-source large language model under Apache 2.0. The release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, Weights &amp; Biases training logs, and evaluation results, with the instruct checkpoint still pending. Training used the European HPC systems Leonardo and LUMI, both backed by the EuroHPC Joint Undertaking. The initiative provides full observability and reproducibility for LLM research, though it is not presented as a breakthrough in model capability. A 32B model is planned next, with public training progress available.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Context」** OpenEuroLLM is a European initiative backed by the EuroHPC Joint Undertaking, which coordinates high-performance computing resources such as the Leonardo and LUMI supercomputers. Prelude 9B is the first released model from this initiative, trained on 10 trillion tokens \(80% English plus code and math, 20% multilingual\) on Leonardo. It is notable for releasing the training data, code, configuration, checkpoints, logs, and evaluation results under Apache 2.0, enabling reproducible research.

**「Impact」** Researchers and developers can inspect, reproduce, and build on a 9B model with complete training data, code, and logs under Apache 2.0, lowering barriers to transparent and reproducible LLM research in Europe.

**「Community Discussion」** Commenters welcome the model&\#x27;s genuine openness, including open data prep code and public training observability, but some remain skeptical that such initiatives mainly seek EU funding and may have limited impact. Others see the release as an important signal for European technological sovereignty and hope for future vision models.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#large-language-models`, `#europe`, `#training-data`, `#apache-2.0`

---

<a id="item-tech-news-11"></a>
### [Report: OpenAI Struggles to Raise Capital Amid AI Bubble Concerns](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐️ 7.0/10

Futurism reports that OpenAI is struggling to raise new capital, with the headline quoting the phrase &\#x27;Air has come out of the bubble.&\#x27; The item&\#x27;s analysis summary describes cooling AI investment sentiment and says the funding difficulty has sparked debate about whether this reflects OpenAI-specific problems or a broader AI bubble. The discussion also contrasts OpenAI&\#x27;s generalized, consumer-focused approach with enterprise-focused strategies, noting that this approach has not proved as cost-effective. The source content itself was not available, so these details come from the item title and analysis summary.

hackernews · ryan\_j\_naughton · Dec 4, 04:14 · [Discussion](https://news.ycombinator.com/item?id=50756365)

**「Background」** OpenAI, the developer of ChatGPT, has previously raised capital at very high valuations to fund expensive AI model training and infrastructure. According to recent reports, the company is now struggling to close a roughly $20 billion funding round after scaling back both its valuation and fundraising target, with investors worried about overvaluation and its ability to cover cash needs. This stands in contrast to rival Anthropic, which has attracted strong investor interest, contributing to broader debate about whether the AI market is in a bubble.

**「Community Discussion」** Comments reflect disagreement over whether OpenAI&\#x27;s capital-raising difficulty is company-specific or part of a broader AI credit contraction; one commenter notes OpenAI missed its previous raise target and Anthropic&\#x27;s debt remains junk-rated, while another says neocloud debt rates have reached double digits. Others debate consumer-first versus enterprise-first strategy, with one anecdotal report of better ML training experiences on OpenAI than Anthropic and speculation that Microsoft may eventually acquire OpenAI.

<details><summary>References</summary>
<ul>
<li><a href="https://futurism.com/artificial-intelligence/openai-financial-trouble">OpenAI Is Hitting Serious Financial Trouble</a></li>
<li><a href="https://nypost.com/2026/12/01/business/openai-struggles-to-close-20b-funding-round-as-investors-fear-ai-trade-report/">OpenAI struggles to close $20B funding round as investors fear AI ...</a></li>
<li><a href="https://www.ft.com/content/8426bab7-6a3a-474b-a900-e9cfc3a79b26?syn-25a6b1a6=1">OpenAI investor doubts grow over valuation and cash needs</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI industry`, `#funding`, `#venture capital`, `#technology bubble`

---

<a id="item-tech-news-12"></a>
### [Black Forest Labs Releases Flux 3.1 Image Model](https://bfl.ai/blog/flux-3-1) ⭐️ 7.0/10

Black Forest Labs has released Flux 3.1, an update to its popular image generation model, according to a Hacker News submission. The release follows community reports of issues in the previous generation version, including disfigured anatomy and hallucinations, and one commenter observed that a separate &\#x27;fast&\#x27; variant appears to be only 15% faster. Early community feedback is mixed, with some users finding the sample images bland and others interested in testing it as a replacement for a model nicknamed &\#x27;Nano Banana&\#x27; in 3D modeling pipelines. No official technical details or performance benchmarks from Black Forest Labs are included in the available source.

hackernews · leumon · Dec 3, 18:30 · [Discussion](https://news.ycombinator.com/item?id=50750293)

**「Background」** Black Forest Labs is the company behind the FLUX family of text-to-image generation and editing models, which has seen wide adoption in fields such as 3D modeling and digital content creation. This release, FLUX 3.1 Image, follows earlier FLUX models and adds precise editing controls like mask-based edits, the ability to specify clothing colors by hex code, and bounding boxes for object placement, while targeting generation and editing in about three seconds at 1 MP. The update is offered through Image Studio and the BFL API.

**「Community Discussion」** Community responses are divided: some commenters are disappointed by bland sample images and the push for product photos, while others see promise in the fast variant and hope it resolves the anatomy and hallucination problems reported for the previous generation. One 3D modeling user notes the fast version seems only 15% faster and plans to test whether it can replace Nano Banana in their pipeline.

<details><summary>References</summary>
<ul>
<li><a href="https://bfl.ai/blog/flux-3-1">Introducing FLUX 3.1 Image | Black Forest Labs - bfl.ai</a></li>
<li><a href="https://letsdatascience.com/news/black-forest-labs-releases-flux-31-image-with-3-second-gener-d24f9b7c">Black Forest Labs releases FLUX 3.1 Image with 3-second ...</a></li>
<li><a href="https://www.unite.ai/black-forest-labs-releases-flux-3-1-image-with-4k-editing/">Black Forest Labs Releases FLUX 3.1 Image with 4K ...</a></li>

</ul>
</details>

**Tags**: `#AI image generation`, `#Flux`, `#model release`, `#Black Forest Labs`, `#machine learning`

---

<a id="item-tech-news-13"></a>
### [Jensen Huang Testifies to Senate on Nvidia China Chip Sales](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

Jensen Huang, CEO of Nvidia, testified before a US Senate committee on December 3, 2026, about the company&\#x27;s China business. The hearing focused on chip exports to China and associated security concerns, drawing scrutiny over whether Nvidia&\#x27;s practices comply with US export controls. The submitted item provides links to Reuters and New York Times coverage but includes no full article text or official statements. Hacker News commenters disputed the characterization of Huang as &\#x27;defiant,&\#x27; with some describing him as unprepared or in a calculated containment.

hackernews · JumpCrisscross · Dec 3, 23:09 · [Discussion](https://news.ycombinator.com/item?id=50753804)

**「Background」** US export controls restrict sales of advanced AI chips to China, and Nvidia has been required to develop compliance mechanisms while still serving Chinese customers. The Senate Banking, Housing and Urban Affairs Committee called Jensen Huang to testify on December 3, 2026, focusing on whether distributor Megaspeed was bypassing those controls to sell Nvidia chips to Chinese companies. In his written testimony, Huang said Nvidia created a Chief Compliance Officer, a VP of Global Intelligence, and a board-level National Security and Export Control Oversight Committee to address such concerns.

**「Impact」** The hearing escalates regulatory and legal risk for Nvidia&\#x27;s China chip sales, potentially affecting enforcement of US export controls and AI hardware customers dependent on those products.

**「Community Discussion」** Commenters largely rejected the &\#x27;defiant&\#x27; framing, saying Huang appeared unprepared or contained. One commenter alleged that a substantial portion of Nvidia&\#x27;s business resembles chip smuggling, while another noted that Chinese companies can use US-based Blackwell GPUs remotely.

<details><summary>References</summary>
<ul>
<li><a href="https://www.banking.senate.gov/imo/media/doc/huang_testimony_12-3-26.pdf">December 3, 2026 - banking.senate.gov</a></li>
<li><a href="https://time.com/article/2026/12/03/jensen-huang-hearing-highlights-takeaways/">Jensen Huang Testimony: Highlights From a Blockbuster Hearing</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI chips`, `#export controls`, `#Senate hearing`, `#technology policy`

---

<a id="item-tech-news-14"></a>
### [Anthropic Public Beta Terraform Provider Manages Claude Agents, Workspaces, Members](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has launched a public beta Terraform provider for managing Claude-hosted agents, workspaces, and members through code. Developers can define configuration that creates and manages these resources, and the configuration can be versioned alongside other infrastructure with preview and review before changes take effect. In a demonstration, a single command created a workspace, members, and agents. Users enable the provider by specifying anthropics/anthropic in their Terraform setup.

telegram · zaihuapd · Dec 4, 04:35

**「Background」** Terraform is an infrastructure-as-code tool that lets teams define and version cloud resources declaratively, using provider plugins to interact with specific platforms. The Anthropic provider, now in public beta, manages resources in an Anthropic organization such as workspaces, service accounts, and Claude Managed Agents including agents, environments, and vaults. A guided setup is available in the Claude Platform docs.

**「Impact」** In the public beta, developers using Terraform can provision and manage Claude agents, workspaces, and members as versioned code, with changes previewable before they are applied.

<details><summary>References</summary>
<ul>
<li><a href="https://registry.terraform.io/providers/anthropics/anthropic/latest/docs">Docs overview | anthropics/anthropic | Terraform | Terraform ...</a></li>
<li><a href="https://x.com/claudedevs/status/2128621163396088106">The Anthropic Terraform provider is now in public beta ...</a></li>

</ul>
</details>

**Tags**: `#terraform`, `#anthropic`, `#claude`, `#infrastructure-as-code`, `#ai-agents`

---

<a id="item-tech-news-15"></a>
### [Google Search Rolls Out Gemini 4 Neon Globally to Subscribers](https://x.com/Google/status/2128672364518887798) ⭐️ 7.0/10

On December 4, Google announced that Gemini 4 Neon is rolling out globally in Google Search&\#x27;s AI Mode to Google AI Pro and Ultra subscribers. The new model is intended for complex, multi-step queries and can be selected from the model dropdown menu. The rollout is limited to paid subscription tiers. The announcement does not provide benchmark or performance data.

telegram · zaihuapd · Dec 4, 05:52

**「About Gemini 4 Neon」** Gemini 4 Neon is a Google AI model tailored for more complex, multi-step queries. It was previously available through the Gemini API, Google AI Studio, Google Antigravity, and the Gemini app for Google AI Pro and Ultra subscribers. The Search AI Mode rollout extends that availability to Google Search globally for those subscription tiers.

**「Impact」** Google AI Pro and Ultra subscribers can now select Gemini 4 Neon in Search AI Mode for complex multi-step queries; independent benchmarks report an Artificial Analysis Intelligence Index score of 62 \(xhigh\) and cybersecurity benchmark results, though these may not directly reflect Search-specific performance.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/whats-new-gemini-4-neon">What&#x27;s new in Gemini 4 Neon - Gemini API | Google AI Studio</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://benchlm.ai/models/gemini-4-neon">Gemini 4 Neon Benchmarks , Pricing &amp; Speed (November 2026)</a></li>
<li><a href="https://artificialanalysis.ai/models/gemini-4-neon">Gemini 4 Neon Models - Intelligence, Performance ... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#Google`, `#Gemini`, `#AI models`, `#Search`, `#Product rollout`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Day-0 Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is a multimodal mixture-of-experts model with 35B total and 3B active parameters, a 1M-token native context, and day-0 serving support from vLLM on NVIDIA, AMD, and T-Head Zhenwu hardware. Its small active parameter count makes per-step overhead a dominant challenge.

**「Solution」** The vLLM team reports that only 10 Qwen Sparse Attention layers keep an NVFP4 KV cache while 30 Gated DeltaNet layers store fixed-size state, reducing a 1M-token context to 8 GiB instead of 80 GiB; the 20B N-gram table is held in pinned host memory. To cut overhead, later MTP draft steps are replayed as one CUDA graph, top-k/top-p masking is split across SMs, and dependent kernels are overlapped with PDL. On one B300, an FP8 checkpoint serves one request at 514 tokens/s. Setting VLLM\_BATCH\_INVARIANT=1 produces zero bit mismatches \(0/682,536\) across 10 DAPO RL steps on GB200, versus 97.8% divergent tokens with it off, while keeping standard serving features at 92.7% of normal rollout throughput \(6,322 vs 6,821 tokens/s\); the cost ranges from 79.4% to 92.7% depending on workload.

**「Takeaway」** Qwen4-35B-A3B&\#x27;s day-0 vLLM support shows that architecture-specific memory reductions and latency mitigations can serve a 1M-context MoE on a single GPU while enabling bitwise-identical RL rollout with only modest throughput loss.

**Tags**: `#LLM serving`, `#vLLM`, `#Qwen4`, `#MoE`, `#KV cache`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump Signs Bipartisan Energy Infrastructure Deregulation Bill](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 9.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which eases environmental and permitting rules for power plants, transmission grids, and pipelines and requires data center operators to pay all transmission costs. The White House frames the move as catching up with China.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The Bipartisan American Affordability and Jobs Act was introduced in September 2026 with a core goal of shifting the full incremental cost of grid infrastructure to new and existing data centers while reducing permitting risk to speed new power supply onto the grid.

**「Impact on energy and data centers」** Data center operators will bear all transmission costs, likely raising their power expenses, while energy developers face shorter environmental reviews and permitting timelines that may speed up new power and pipeline projects.

<details><summary>References</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-affordability-in-the-bipartisan-american-affordability-and-jobs-act/">Explaining the “Affordability” in the Bipartisan American ...</a></li>
<li><a href="https://earthjustice.org/feature/bipartisan-american-affordability-and-jobs-act-2026-impact-guide">Guide to the Impacts of the Bipartisan American Affordability ...</a></li>
<li><a href="https://www.atlanticcouncil.org/dispatches/experts-react-how-the-just-passed-baaja-permitting-bill-will-change-us-energy/">Experts react: How the just-passed BAAJA permitting bill will ...</a></li>

</ul>
</details>

**Tags**: `#US policy`, `#energy regulation`, `#infrastructure`, `#data centers`, `#environment`

---

<a id="item-finance-news-2"></a>
### [Ford Recalls Nearly 800,000 Vehicles Worldwide Over Exhaust-System Defect](https://weibo.com/1642634100/RugL85SYQ) ⭐️ 7.0/10

Ford has announced a global recall of nearly 800,000 vehicles because a cracked catalytic converter component can let carbon monoxide into the cabin while the engine idles; about 704,000 are in the U.S., and NHTSA says Ford has learned of two deaths that may be linked to the defect.

telegram · zaihuapd · Dec 3, 15:35

**「Background」** The recall affects 2020-2022 Ford Escape and 2021-2024 Bronco Sport SUVs with 1.5-liter engines, where a crack in the catalytic converter can let carbon monoxide into the passenger cabin while the engine idles.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nhtsa.gov/press-releases/ford-recall-carbon-monoxide-risk">Recall: Ford Escape, Bronco Sport | Carbon Monoxide Risk | NHTSA</a></li>

</ul>
</details>

**Tags**: `#Ford`, `#vehicle recall`, `#exhaust system defect`, `#NHTSA`, `#automotive safety`

---

<a id="item-finance-news-3"></a>
### [OpenAI Q4 Revenue Growth Reportedly Misses Internal Target on Weak GPT-6.2 Reception](https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56) ⭐️ 7.0/10

OpenAI&\#x27;s fourth-quarter revenue growth reportedly fell short of its internal target, with annualized revenue roughly flat at $50 billion from late September to late November, The Wall Street Journal reported, citing people familiar. Those people attributed the slowdown mainly to weak market reception for its GPT-6.2 model.

telegram · zaihuapd · Dec 4, 03:54

**「Background」** The Wall Street Journal reported, citing people familiar with the matter, that OpenAI ended November with about $50 billion in annualized revenue—roughly unchanged from two months earlier—and that a weak market reception for its GPT-6.2 model was a factor in the slower growth.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/openai-trails-internal-fourth-quarter-revenue-targets-wsj-reports-2026-12-04/">OpenAI trails internal fourth-quarter revenue targets, WSJ ...</a></li>
<li><a href="https://www.wsj.com/tech/ai/anthropic-ipo-openai-funding-a98add56">Exclusive | OpenAI Trails Internal Targets in Year-End Push ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#revenue`, `#AI`, `#GPT-6.2`, `#earnings`

---