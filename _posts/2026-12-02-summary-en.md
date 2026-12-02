---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 38 items, 12 important content pieces were selected

---

**Technology News**
1. [NSA Advises Immediate Transition to Post-Quantum Cryptography](#item-tech-news-1) ⭐️ 8.0/10
2. [ATProto&\#x27;s Spaces Private Data Protocol Enters Public Beta](#item-tech-news-2) ⭐️ 8.0/10
3. [Astral’s ty Python type checker hits 1.0](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon launches Ergo open-weights model as US alternative to Chinese models](#item-tech-news-4) ⭐️ 8.0/10
5. [Tencent, Alibaba, ByteDance Shift 2027 Nvidia Budgets to Domestic Chips](#item-tech-news-5) ⭐️ 8.0/10
6. [DeepMind CellGemma Uses LLM Techniques for Single-Cell Cancer Therapy Discovery](#item-tech-news-6) ⭐️ 7.0/10
7. [Code-driven AI illustrations more useful than image models](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI Announces GPT-6.2 Cyber Cybersecurity Model with Token Efficiency](#item-tech-news-8) ⭐️ 7.0/10
9. [China Sets Domestic Record with 1 Tbps Laser Downlink](#item-tech-news-9) ⭐️ 7.0/10
10. [Malicious Disguised EXEs Reported in Wallpaper Engine Workshop](#item-tech-news-10) ⭐️ 7.0/10
11. [Xiaomi Releases Xiaomi-Robotics-U1 for Embodied Multi-View Generation and Editing](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Microsoft says November Outlook outage may cut Microsoft 365 cloud revenue growth by 1-2 points](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The U.S. National Security Agency has issued an advisory urging an immediate transition to post-quantum cryptography for national security systems. The advisory highlights harvest-now-decrypt-later risks, in which adversaries collect encrypted data today to decrypt it once quantum computers become capable. It signals a policy shift and increased urgency around cryptographic migration, but does not indicate a current break of RSA or ECDSA. The source item does not provide specific algorithm details, deadlines, or compatibility constraints.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against attacks from both classical and quantum computers, unlike RSA and elliptic-curve cryptography, which could be broken by future cryptographically relevant quantum computers. The NSA, along with CISA and NIST, has previously described migration to post-quantum cryptography as a long-term, intensive community effort requiring extensive collaboration between government and industry. More recently, the NSA, CISA, and Australia’s ASD ACSC provided guidance to help evaluate third-party vendors’ readiness for post-quantum cryptography.

**「Impact」** Organizations responsible for national security systems should immediately prioritize and implement post-quantum cryptographic migration to reduce the risk that intercepted data will be decrypted in the future.

**「Community Discussion」** Commenters largely agree the advisory does not signal a current RSA or ECDSA break, citing separate language that recent advances are not an immediate widespread threat but urging expeditious upgrades. One commenter notes that CNSA 2.0 still permits AES-256, SHA-384, and SHA-512 among classic algorithms while deprecating weaker ones.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>
<li><a href="https://dev.to/indirectb/post-quantum-readiness-just-became-a-procurement-question-5cd0">Post - quantum readiness just became... - DEV Community</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#cryptography`, `#cybersecurity`, `#NSA`, `#quantum-computing`

---

<a id="item-tech-news-2"></a>
### [ATProto&\#x27;s Spaces Private Data Protocol Enters Public Beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live) ⭐️ 8.0/10

AT Protocol’s Spaces private data protocol is now in public beta, as announced on the AT Protocol blog. Spaces adds a model for private and selectively shared data to AT Protocol, the open protocol standard and network used by Bluesky. Until now, everything published on AT Protocol was public and extensively mirrored across the network; the new work lets applications share data with any group of people rather than the entire public internet. A space can be as personal as a journal or as large as a community of thousands or even millions of people. The beta marks production availability after an earlier alpha period.

hackernews · pfraze · Dec 1, 19:07 · [Discussion](https://news.ycombinator.com/item?id=50719485)

**「Background」** AT Protocol \(ATProto\) is the open, decentralized social networking protocol behind Bluesky, a decentralized microblogging service. Until now, all data published on ATProto has been public and extensively mirrored across the network. Spaces is a new component that enables private and selectively shared data, allowing applications to share information with specific groups instead of the entire public internet.

**「Impact」** For developers building on AT Protocol, the Spaces public beta \(opened December 1, 2026\) enables applications that share data with chosen groups rather than the entire public internet, with records still kept on each user&\#x27;s Personal Data Server, marking the protocol&\#x27;s largest expansion since launch.

**「Community Discussion」** Commenters are largely enthusiastic, with developers praising Spaces as a major step that unlocks ATProto’s full potential and noting positive experiences using the alpha for friends-only apps. Some discussion centers on whether existing services like Tangled.org will support private repositories, and one commenter questions the encryption approach, suggesting encrypted boxes with locally stored keys could store archives anywhere on ATProto or other servers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bluesky">Bluesky - Wikipedia</a></li>
<li><a href="https://explainx.ai/blog/atproto-spaces-public-beta-permissioned-data-bluesky-december-2026">Bluesky AT Protocol Spaces: Private Groups Explained ...</a></li>

</ul>
</details>

**Tags**: `#atproto`, `#decentralized-web`, `#privacy`, `#protocols`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Astral’s ty Python type checker hits 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral has released version 1.0 of ty, its fast Python type checker, and now recommends it for production use. The release includes the announcement that ty is the default and most widely deployed type checker at OpenAI, covering many millions of lines of critical Python. OpenAI reports that migrating to ty delivered a median 24x speedup and a 73% reduction in peak memory usage. ty also offers built-in support for Django when the django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Background」** ty is Astral&\#x27;s Python type checker, designed for fast static analysis of Python codebases. Reaching version 1.0 signals that the project has matured to a stable, production-ready state.

**「Impact」** Python teams can now adopt ty as a production-recommended type checker, with documented large speed and memory gains on large codebases, particularly if they use Django via the django-types package.

**Tags**: `#python`, `#type-checking`, `#developer-tools`, `#performance`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Amazon launches Ergo open-weights model as US alternative to Chinese models](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

Amazon released Ergo, its first self-developed open-weights model, on December 1 at re:Invent. The 1.1-trillion-parameter mixture-of-experts model activates 55 billion parameters per token and is available on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens. Amazon claims Ergo ranks first or second among open-weights models on benchmarks, behind Moonshot AI&\#x27;s Kimi, but still trails closed models from OpenAI and Anthropic. It also says code-running costs are about one-tenth of Claude Opus 5.5 and 10% lower than Kimi K3.1 Pro. The launch is positioned as a US alternative as American authorities consider restrictions on Chinese models.

telegram · zaihuapd · Dec 2, 02:00

**「Background」** Open-weights models make their trained parameters available for download and self-deployment, unlike closed API-only models. Ergo uses a mixture-of-experts \(MoE\) architecture, which activates only 55 billion of its 1.1 trillion parameters per token to lower compute costs. Amazon introduced it at re:Invent, its annual cloud conference, against a backdrop of U.S. consideration of restrictions on Chinese AI models.

**「Impact」** US developers and enterprises can now self-host or access a 1.1-trillion-parameter open-weights MoE model from Amazon at $1/$3 per million tokens, providing a domestic alternative to Chinese open models as restrictions are discussed. Its significance may increase if proposed US restrictions on Chinese models are enacted.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open - weight Ergo AI model after China crackdown...</a></li>
<li><a href="https://www.cryptopolitan.com/amazon-launches-low-cost-ergo-model-to-challenge-openai-and-china/">Amazon launches low-cost Ergo model to challenge OpenAI and China</a></li>
<li><a href="https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/">Amazon Says Its Open - Weight Ergo AI Model Is the ‘Most... | WIRED</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-weights`, `#LLM`, `#Amazon`, `#MoE`

---

<a id="item-tech-news-5"></a>
### [Tencent, Alibaba, ByteDance Shift 2027 Nvidia Budgets to Domestic Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent, Alibaba, and ByteDance are redirecting part of their 2027 Nvidia chip and computing budgets to domestic alternatives after U.S. restrictions tightened on renting high-end computing power in overseas data centers. Tencent had planned to spend at least 30 billion yuan on Nvidia chips next year and now intends to shift up to half of that budget to domestic suppliers, while Alibaba and ByteDance, which have even higher Nvidia budgets, are also proceeding with transfers. Tencent will increase purchases from Huawei and Enflame, Alibaba will expand use of in-house T-Head chips, and ByteDance will continue buying from Huawei and Cambricon while growing its own designs. Because advanced process foundry capacity is tightening and domestic expansion is constrained, domestic chip supply cannot meet near-term demand, so Tencent&\#x27;s total spending next year is expected to decline and Alibaba may lower its long-term 20-gigawatt data center target.

telegram · zaihuapd · Dec 2, 05:34

**「Context」** The shift follows the United States tightening restrictions on renting high-end overseas computing power to Chinese firms, building on prior export controls that limited advanced Nvidia accelerators for China. Domestic Chinese chip alternatives include Huawei Ascend, Enflame, Cambricon, and in-house designs such as Alibaba&\#x27;s Pingtouge.

**「Impact」** Tencent&\#x27;s total 2027 spending is expected to fall, and Alibaba may revise its long-term 20-gigawatt data center target because domestic chip capacity cannot fully replace Nvidia supply in the near term.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">Tencent, Alibaba, and ByteDance shift Nvidia budgets to ...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#semiconductors`, `#export controls`, `#China tech`, `#cloud computing`

---

<a id="item-tech-news-6"></a>
### [DeepMind CellGemma Uses LLM Techniques for Single-Cell Cancer Therapy Discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind has introduced CellGemma, a model that applies large language model techniques to single-cell data with the goal of accelerating discovery of new cancer therapies. The model analyzes single-cell genomics and can provide mean expression under various contexts within its context window, enabling prediction across inputs such as chemical, cytokine, genetic, and clinical conditions. According to a reader of the accompanying paper, many competing models fail to beat a simple mean shift baseline, and CellGemma&\#x27;s inclusion of this mean expression baseline makes its comparison advantage less clear. The approach represents a notable attempt to use LLM-style context modeling for combinatorial prediction in single-cell perturbation experiments. Commenters remain divided on whether such high-level modeling can capture actual cellular mechanisms.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** CellGemma is Google DeepMind&\#x27;s biological foundation model built to help accelerate discovery of new cancer therapies, and it is available as a lightweight open model on Hugging Face and in Google Colab. It is fine-tuned from the Gemma 4 E4B architecture to predict how human cells respond to candidate treatments by processing baseline gene expression together with perturbational information. The model&\#x27;s aim is to help researchers prioritize cancer therapy strategies across different lab environments.

**「Impact」** Researchers evaluating single-cell foundation models should note that CellGemma provides mean expression under various contexts within its context window, so comparisons that omit this simple baseline may overstate model improvements.

**「Community Discussion」** Some commenters point out that several compared models fail to beat a simple mean shift baseline and that CellGemma&\#x27;s context window includes mean expression, raising concerns about the strength of the comparison. Others express broader skepticism about high-level cell modeling, while a few see the approach as the right direction despite open questions about small networks.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google/ cellgemma -e4b · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#machine learning`, `#computational biology`, `#single-cell genomics`, `#cancer research`

---

<a id="item-tech-news-7"></a>
### [Code-driven AI illustrations more useful than image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

In a blog post, Simon Willison argues that code-driven AI illustrations—where an LLM generates code \(e.g., SVG, HTML/CSS, or Python for Blender/FreeCAD\) rather than pixel outputs from text-to-image models—offer more practical utility for editable business design assets. He points to Anthropic&\#x27;s lack of a text-to-image model, despite OpenAI&\#x27;s ChatGPT Images and Google Gemini&\#x27;s Nano Banana, and argues it is not hurting adoption because Claude&\#x27;s code generation suffices for such assets. Community responses agree that code output is editable and tweakable, but some question whether the visual quality is acceptable for end products, and others highlight LLM-driven control of tools like Darktable and Photoshop.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** Frontier large language models released in the second half of 2026 show markedly improved visual reasoning and creative design capabilities compared to earlier models \(tool-1-1\). Rather than relying only on dedicated text-to-image models like OpenAI&\#x27;s ChatGPT Images or Gemini&\#x27;s Nano Banana, these LLMs can generate code—for example SVG, HTML/CSS, or Python scripts for Blender and FreeCAD—that produces illustrations which remain editable as code \(tool-1-3\). This code-driven approach yields design assets that business users can modify, in contrast to static raster images from image generation models.

**「Impact」** Designers and developers needing editable business graphics may benefit from using general-purpose LLMs to generate code rather than relying on dedicated image models, as code outputs can be adjusted programmatically; however, the visual quality for consumer-facing illustrations remains debated.

**「Community Discussion」** Commenters including a former Figma employee building an image-model design tool agree the outputs are editable but question whether the end result looks good, while others report positive experiences with LLMs driving editing tools and generating Python for Blender or FreeCAD. Simon Willison clarifies that the key point is Anthropic&\#x27;s absence of a text-to-image model not hurting business demand.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://aiweekly.co/alerts/willison-code-driven-illustrations-beat-nano-banana-output">Willison: Code-Driven Illustrations Beat Nano Banana Output</a></li>

</ul>
</details>

**Tags**: `#AI`, `#generative AI`, `#code generation`, `#LLM`, `#text-to-image`

---

<a id="item-tech-news-8"></a>
### [OpenAI Announces GPT-6.2 Cyber Cybersecurity Model with Token Efficiency](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 7.0/10

On December 2, OpenAI announced GPT-6.2 Cyber, a cybersecurity-focused model it says offers stronger security capabilities and more efficient token usage. Eligible customers can access the model early through the OpenAI API, Codex, and Amazon Bedrock. As part of an expanded AWS partnership, OpenAI will provide up to $25 million in AWS cloud service credits for cybersecurity projects in critical service industries. The announcement did not include benchmark details or additional technical depth, so the claimed improvements remain unquantified.

telegram · zaihuapd · Dec 2, 02:10

**「Background」** GPT-6.2 Cyber is part of a broader GPT-6.2 model family from OpenAI, which also includes GPT-6.2 Astra for software engineering and GPT-6.2 Sol for agentic workflows. The cybersecurity-focused model is being introduced as part of an expanded OpenAI and AWS partnership announced at AWS re:Invent 2026, with AWS hosting the model on Amazon Bedrock. OpenAI notes that organizations such as JPMorgan Chase are already using OpenAI Cyber models on Bedrock for red teaming and penetration testing.

**「Impact」** Eligible customers can start testing GPT-6.2 Cyber via OpenAI API, Codex, and Amazon Bedrock, and critical-service cybersecurity projects may receive AWS cloud credits of up to $25 million.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>
<li><a href="https://ismailhakkieren.com/en/blog/openai-launches-gpt-6-2-astra-and-gpt-6-2-sol-models">OpenAI Launches GPT - 6 . 2 Astra and... | İsmail Hakkı EREN</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#cybersecurity`, `#AI model`, `#AWS`, `#token efficiency`

---

<a id="item-tech-news-9"></a>
### [China Sets Domestic Record with 1 Tbps Laser Downlink](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute and partner organizations conducted an ultra-high-speed laser communication experiment at the Miyun station of the China Remote Sensing Satellite Ground Station, achieving a maximum downlink rate of 1 Tbps. The institute says this sets a new domestic speed record for laser communication in China. The test ran under strong atmospheric turbulence and maintained stable zero-bit-error communication for hours, with transmission efficiency above 95%. Researchers say the approach could provide Tbps-level communication technology for remote sensing satellites and 6G satellite networks.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Free-space laser communication uses optical beams between ground stations and satellites or aircraft to carry data at much higher rates than radio-frequency links, but atmospheric turbulence can distort the beam and cause errors. Ground-to-satellite optical links are being developed for high-throughput remote sensing and future 6G non-terrestrial networks.

**「Impact」** The result gives Chinese remote sensing satellite and 6G satellite efforts a demonstrated Tbps-class laser downlink with hour-scale zero-bit-error stability under strong turbulence, although it remains an experimental domestic record rather than a deployed global standard.

**Tags**: `#laser communication`, `#satellite communication`, `#wireless networking`, `#6G`, `#aerospace technology`

---

<a id="item-tech-news-10"></a>
### [Malicious Disguised EXEs Reported in Wallpaper Engine Workshop](https://www.bilibili.com/video/av117715910007539/) ⭐️ 7.0/10

An anonymous tip reports that malicious actors have compromised every section of Wallpaper Engine&\#x27;s Steam Workshop with items that appear to be scene or video wallpapers but download as Windows executable \(EXE\) files. The uploaders are allegedly using fake positive reviews and awards to make these entries look legitimate. The warning specifically flags entries labeled &\#x27;4K 60FPS&\#x27; as particularly suspicious. The report has not been independently confirmed and originates from an anonymous submission.

telegram · zaihuapd · Dec 2, 11:06

**「Background」** Wallpaper Engine is a Steam application that lets users set animated and interactive wallpapers. Its Steam Workshop hosts community-created wallpaper content, typically packaged as scene or video files rather than standalone executables, so an uploaded .exe is out of place. This context helps explain why disguised executables are a notable security threat.

**「Impact」** Wallpaper Engine users should treat workshop items labeled &\#x27;4K 60FPS&\#x27; as suspicious and verify that downloaded wallpaper files are not executable EXE files, because running disguised executables could install malware.

<details><summary>References</summary>
<ul>
<li><a href="https://steamcommunity.com/app/431960/workshop/">The Steam Workshop for Wallpaper Engine</a></li>

</ul>
</details>

**Tags**: `#security`, `#malware`, `#wallpaper-engine`, `#software-supply-chain`, `#user-generated-content`

---

<a id="item-tech-news-11"></a>
### [Xiaomi Releases Xiaomi-Robotics-U1 for Embodied Multi-View Generation and Editing](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-U1 on December 2, an embodied AI model that unifies multi-view generation and editing in a single model and supports transfer, replace, add, remove, and move operations. On Xiaomi&\#x27;s self-built evaluation set, the model achieved the highest scores in total score, instruction following, and multi-view consistency. Using editing data and only 1–8 hours of real demonstrations per task, the model reportedly raised average success rates on five tasks in unseen environments from 11.1% to 82.2%.

telegram · zaihuapd · Dec 2, 11:42

**「Background」** Xiaomi-Robotics-U1 is a 34B pure autoregressive model that generates and edits multi-view robot observations, including the head camera and both wrist cameras, via next-token prediction over visual tokens rather than task-specific diffusion denoising. Its input interface combines robot state, scene descriptions, and visual observations, while output images are indexed by camera view for downstream perception and policy components. The model supports five editing operations—transfer, replace, add, remove, and move—and is designed for controllable embodied multi-view synthesis.

**「Impact」** For robotics developers, Xiaomi&\#x27;s reported success-rate increase from 11.1% to 82.2% on five unseen-environment tasks with only 1–8 hours of demonstrations per task suggests editing data can improve generalization, though the result is self-reported from Xiaomi&\#x27;s own benchmark.

<details><summary>References</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#multi-view generation`, `#robotics`, `#Xiaomi`, `#model editing`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Microsoft says November Outlook outage may cut Microsoft 365 cloud revenue growth by 1-2 points](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft said on Dec. 1 that a nearly day-long November Outlook outage is expected to reduce Microsoft 365 commercial cloud revenue growth by 1–2 percentage points, and CNBC reported the lost revenue could be close to $500 million, with Europe and Asia hit hardest.

telegram · zaihuapd · Dec 2, 07:30

**「Background」** Microsoft 365 is the company&\#x27;s subscription cloud productivity suite that includes Outlook, and its commercial cloud revenue growth is reported as a year-over-year measure.

**Tags**: `#Microsoft`, `#Outlook outage`, `#cloud revenue`, `#revenue impact`, `#technology`

---