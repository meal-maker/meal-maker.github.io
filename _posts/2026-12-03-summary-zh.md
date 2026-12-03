---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 34 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [OpenEuroLLM 发布 Prelude 9B 全开放模型](#item-tech-news-1) ⭐️ 8.0/10
2. [开放权重模型落后闭源前沿多远](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 将在 2027 年全面实现后量子安全](#item-tech-news-3) ⭐️ 8.0/10
4. [MiniMax-M4：原生多模态 MoE 与华为芯片效率声明](#item-tech-news-4) ⭐️ 8.0/10
5. [科技巨头联合呼吁紧急迁移至后量子密码标准](#item-tech-news-5) ⭐️ 8.0/10
6. [深度求索发布 AI 系统性风险管理政策摘要，为模型权重开源设定三档标准](#item-tech-news-6) ⭐️ 8.0/10
7. [Rex 现已面向所有用户开放](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 引入后量子密钥交换](#item-tech-news-8) ⭐️ 7.0/10
9. [Adobe 确认 Acrobat Pro 2020 永久授权激活故障为 bug](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-10) ⭐️ 7.0/10
11. [国内首起 AI 开发者涉黄案二审：罪名改为制作传播淫秽物品牟利罪](#item-tech-news-11) ⭐️ 7.0/10
12. [工信部拟以强制性国标禁止人形机器人诱导情感依赖](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [比特币跌破 53000 美元，日内跌超 11%](#item-finance-news-1) ⭐️ 7.0/10
2. [福特因排气系统缺陷在全球召回近 80 万辆汽车](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenEuroLLM 发布 Prelude 9B 全开放模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 发布了 Prelude 9B，一个拥有 90 亿参数的欧洲大语言模型。该版本包含基座模型、退火前与退火后检查点（指令版尚未发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志及评估结果，全部采用 Apache 2.0 许可。这为模型训练提供了罕见的可复现性与透明度。据社区信息，32B 模型正在训练中，可通过 Hugging Face 进度页面公开监控；训练使用了欧洲高性能计算联合体（EuroHPC JU）支持的 Leonardo 和 LUMI 算力。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景信息」** OpenEuroLLM 是由欧洲多所大学、研究机构和公司组成的联合体，目标是构建透明、可复现的多语言大语言模型（LLM）。Prelude 9B 是该联合体发布的首个官方模型，它在 Apache 2.0 许可下不仅提供模型权重，还提供训练数据、代码、配置、W&amp;B 训练日志、评估结果和中间检查点。这种完全开放的发布方式在 LLM 领域较为罕见，因为多数开源模型仅公开最终权重和有限文档，难以独立复现训练过程。

**「影响」** 对需要可复现、可修改的 AI 开发者和研究者而言，该模型在 Apache 2.0 下提供训练数据、代码、日志与检查点，可直接复现训练或在其基础上微调，无需担心专有许可限制。不过其 9B 规模并非前沿，指令版也尚未提供，短期实际影响可能有限。

**「社区讨论」** 社区普遍赞赏其训练数据、代码与日志的完全开放，并关注 32B 模型训练进展；也有评论质疑项目主要动机是获取欧洲资金、实际影响有限，但多数参与者仍希望借此增强欧洲技术主权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source`, `#LLM`, `#AI`, `#training-transparency`, `#Apache-2.0`

---

<a id="item-tech-news-2"></a>
### [开放权重模型落后闭源前沿多远](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 的博客发布了一篇分析文章，试图通过基准测试数据衡量开放权重模型相对前沿闭源模型的滞后程度。文章引发社区对性能差距、时间线以及实际可用性的讨论。有评论认为头部中国模型与 Fable 5 水平接近，差距约为 6-7 个月；也有观点强调开放模型在信息与硬件资源不对称下仍能保持接近。用户实际经验显示，通过缓存和廉价托管，DeepSeek Flash 1017 可实现每美元 1 亿 token，使开放模型在高频任务中具有明显成本优势。不过，原文具体基准数据、版本和日期未见提供，以上细节主要来自社区评论。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指权重公开、可自行下载和部署的模型，而前沿封闭模型通常仅通过 API 提供。Sebastian Raschka 的这篇博客对比了 2024 至 2026 年间的开放权重模型与专有 LLM，以天数衡量开放权重模型达到早期前沿模型基准分数所需的时间。相关外部估算包括 Mozilla 在 9 月 15 日发布的约 4.4 个月差距，以及 Artificial Analysis 智能指数上 Kimi K3 与 Claude Opus 5 之间约 3 分的差距。

**「影响」** 对于需要低成本处理大量 token 的用户，开放权重模型配合缓存和托管可以实现显著成本节省；据社区估算，其性能仍落后前沿闭源模型约 6-7 个月。

**「社区讨论」** 社区对基准比较存在分歧：部分人认为追逐基准分数无益于实际问题解决，而另一些人则关注中国模型与西方前沿模型之间的时间差和性能曲线变化。有用户呼吁分享 Claude 和 Codex 会话日志以帮助改进开放模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://pastagi.com/news/open-weights-vs-frontier-models/">Open Weights vs Frontier Models Is a 4.4 Month Call - PastAGI</a></li>
<li><a href="https://runtheeval.com/open-source-vs-frontier-models-2026/">Open Weights vs the Frontier: The Gap Is 3 Points and $8 a ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI`, `#benchmarks`, `#LLMs`, `#model evaluation`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 将在 2027 年全面实现后量子安全](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 已承诺到 2027 年完全采用后量子密码技术。该声明涉及重大基础设施安全更新，并引发了围绕密码学、标准化以及人工智能威胁的广泛技术讨论。部分社区评论对后量子算法能否抵御超人类 AI 密码分析表示怀疑，另一些则提醒非 Cloudflare 用户不要因此自满，并强调去中心化兼容安全需要各自行动。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 当前广泛使用的公钥加密（如 RSA、ECC）依赖大数分解或离散对数等数学难题，而足够规模的量子计算机可通过 Shor 算法破解这些体系，因此需要迁移到能抵抗量子攻击的后量子密码。Cloudflare 原先计划在 2029 年实现全面后量子化，但考虑到 AI 加速的密码分析研究使威胁更加紧迫，于是将目标提前到 2027 年，并推出 Project Quantum Leap。目前 Cloudflare 约 73% 的流量已使用后量子加密，并计划在 2027 年第一季度完成相关迁移。

**「影响」** 对 Cloudflare 客户及其依赖的关键供应商而言，最直接后果是到 2027 年所有 Cloudflare 产品和内部基础设施将切换为后量子加密，且关键供应商必须采用后量子密码保护 Cloudflare 数据；这一进度从原定 2029 年提前至 2027 年。另据 Gizmodo 报道，Cloudflare CEO 关于 AI 加密威胁的警告曾引发比特币单日 14% 的下跌，显示该承诺的外溢市场影响。

**「社区讨论」** 评论中既有对标准化被弱化的警惕，也有对后量子算法在 AI 威胁下是否同样脆弱的质疑。还有用户提醒非 Cloudflare 用户不应自满，并讨论堆叠多种加密算法是否能在仅一个算法未被攻破时保证安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.macobserver.com/news/cloudflare-will-go-fully-post-quantum-in-2027-two-years-ahead-of-schedule/">Cloudflare Will Go Fully Post-Quantum in 2027, Two Years ...</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://gizmodo.com/cloudflare-ceo-sparks-massive-crypto-sell-off-with-encryption-warning-2000848670">Cloudflare CEO&#x27;s Encryption Warning Sparks Bitcoin Crash</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#infrastructure`, `#TLS`

---

<a id="item-tech-news-4"></a>
### [MiniMax-M4：原生多模态 MoE 与华为芯片效率声明](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 MiniMax-M4 技术报告，该模型被定位为开放权重、原生多模态的混合专家（MoE）模型，总参数 2.74 万亿、每 token 激活 660 亿，上下文窗口 100 万 token，但权重尚未公开下载。官方称其在长周期编程和智能体任务中位居开源模型前列，并宣称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、按每用户 100 tps 部署时吞吐是 NVIDIA GB300 上运行的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量和算力分别仅为 GB300 的 50% 和 13%。社区对此兴趣浓厚，但部分用户指出前代 M2、M3 曾出现明显的基准过拟合，实际编码表现不及 Kimi 系列，因此对 M4 应持谨慎态度。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax-M4 是 MiniMax 发布的开放权重、原生多模态混合专家（MoE）模型，总参数 2.74 万亿，每个 token 激活 66 亿参数，上下文窗口为 100 万 token。混合专家架构意味着推理时只激活部分专家参数，从而在保持较大总容量的同时降低计算成本；开放权重则允许开发者下载权重进行本地部署和微调。该模型原生支持文本和图像等多种模态，并发布了详细技术报告。

**「影响」** 若官方在华为升腾 950DT 上的吞吐与成本效率声明得到独立验证，可能为希望用国产芯片进行大规模多模态推理的开发者和云服务商提供明显更低成本的部署选项；但目前权重未公开且社区对基准过拟合的顾虑，使这一收益仍有待证实。

**「社区讨论」** 社区讨论集中在两点：一是对技术报告广度和深度（包括强化学习部分）给予好评，二是对前代 M2/M3 基准过拟合的批评，认为在真实编码任务中不如 Kimi K2.7/K3，因此对 M4 的实际表现保持谨慎乐观。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-source`, `#multimodal`, `#mixture-of-experts`, `#LLM`

---

<a id="item-tech-news-5"></a>
### [科技巨头联合呼吁紧急迁移至后量子密码标准](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，敦促各组织尽快采用 NIST 后量子密码（PQC）标准并加速迁移。Cloudflare 首席执行官 Matthew Prince 在引述该声明时称“不要忽视、不要低估”，表示已获知某些情况，虽无法透露细节，但加密系统迫切需要转向后量子（或更准确地说是后 AI）标准。美国国家安全局（NSA）于 12 月 1 日发布网络安全公告，要求国家安全系统运营方立即加速 PQC 迁移，第一步是清点密码资产、升级至 TLS 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 指出，该公告实际排除了 P-256、Ed25519 等 256 位椭圆曲线，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。

rss · Simon Willison · 12月3日 05:06

**「背景」** 后量子密码学旨在抵御量子计算机对现有公钥加密（如 RSA 和椭圆曲线）的破解。美国 NIST 已发布 ML-KEM 和 ML-DSA 等后量子算法标准。NSA 的公告和联合声明表明业界担心“先收集、后解密”威胁，即现在截获的加密数据未来可能被量子计算机解密。

**「影响」** 对于运行国家安全系统或处理敏感数据的组织，该联合声明与 NSA 公告意味着需立即清点密码资产、升级 TLS 1.3，并规划向 ML-KEM/ML-DSA 的迁移，同时注意 256 位椭圆曲线和 RSA 3072/P-384 并非最终目标。

**标签**: `#post-quantum cryptography`, `#encryption`, `#cybersecurity`, `#technology industry`, `#artificial intelligence`

---

<a id="item-tech-news-6"></a>
### [深度求索发布 AI 系统性风险管理政策摘要，为模型权重开源设定三档标准](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 8.0/10

深度求索（DeepSeek）发布 AI 系统性风险管理政策摘要，对权重开源与网页、API 服务分别评估，并在四个风险领域按 L1 至 L3 分档。所有拟开源模型都必须在关闭服务层防护后接受评测。L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型，还须通过红线分析确认剩余风险与红线之间留有充分的安全裕度，并记录依据。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重发布指公开模型权重供外部部署和修改，与仅通过 API 或网页提供服务不同。针对基础模型的安全评测常需关闭服务层防护，以测试模型本身的潜在风险。伦理委员会审批和红线分析属于高风险 AI 系统治理中的常见把关机制。

**「影响」** 该政策将直接限制 DeepSeek 开放权重的获取：开发者只能直接获得 L1 权重，L2 及以上需等待伦理委员会批准，L3 还须完成红线分析并保留安全裕度记录。

**标签**: `#AI`, `#open source`, `#risk management`, `#DeepSeek`, `#model weights`

---

<a id="item-tech-news-7"></a>
### [Rex 现已面向所有用户开放](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 的远程终端/代理访问工具 Rex 现已面向所有用户全面开放。该工具旨在让用户远程访问终端和 AI 代理会话，但官方公告本身缺少深入技术细节。在 Hacker News 上，Rex 的发布引发了大量讨论，联合创始人 mitchellh 也参与回答了关于平台支持的常见问题。一些用户对移动端体验的简洁和可靠性表示印象深刻，而另一些用户则希望解决无 SSH 或 Tailscale 情况下访问 Windows 云虚拟机上代理会话的难题。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景」** Rex 是 Superlogical 推出的终端与智能体远程访问工具，采用服务器/客户端分离架构：服务器会保留终端会话，用户即使关闭一个客户端，也能换到另一台设备打开并继续之前的工作（\[tool-1-1\]）。该工具提供端口转发、远程访问和面向智能体的技能，并以重新思考终端会话结构的方式与 tmux、Ghostty 等既有方案形成对比（\[tool-1-2\]\[tool-1-3\]）。

**「影响」** Rex 的正式发布为需要远程管理终端和 AI 代理会话的开发者提供了一个新选择，使其可以按状态整理会话并获得流畅的窗格体验。早期 Hacker News 反馈显示，该工具在界面、性能和远程访问方面受到好评，但目前缺少 Headscale 支持和快速选择功能。

**「社区讨论」** 社区反馈整体偏正面，部分用户起初怀疑与现有工具（如 happy）的差异，但试用后称赞其移动端界面简洁可靠。也有用户指出，在无法使用 SSH 或 Tailscale 的云 Windows 虚拟机上访问代理会话的需求仍未得到解决，并有人表示尚不清楚 Rex 相较于 Ghostty、SSH 和浏览器自动化等现有工作流的具体定位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.superlogical.com/rex/docs/what-is-rex">What&#x27;s Rex · Rex Docs</a></li>
<li><a href="https://news.sulat.com/2026/11/18/rex-superlogical-deep-dive/">Rex deep dive: how Superlogical ’s terminal ... - Sulat AI &amp; Tech News</a></li>
<li><a href="https://axel.md/">Axel: agent orchestration, designed for Rex</a></li>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://www.superlogical.com/rex">Rex. The magical, modern terminal. - superlogical.com</a></li>
<li><a href="https://hackerapproved.com/p/rex/">Rex by Superlogical: what 22 Hacker News commenters say</a></li>

</ul>
</details>

**标签**: `#developer-tools`, `#remote-access`, `#terminal`, `#ai-agents`, `#product-launch`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 在其基于 WireGuard 的组网中引入了抗量子的临时密钥交换。这一变化旨在缓解“先收集、后解密”（HNDL）攻击对会话密钥的威胁。不过，该保护仅覆盖临时密钥交换，并未涵盖 WireGuard Noise 握手的全部安全属性；理论上该交换仍可能遭受中间人攻击，但中间人攻击不在 HNDL 攻击的范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** Tailscale 是基于 WireGuard 的网状 VPN，其原有握手使用传统椭圆曲线密钥交换。此次 v1.106 在该握手之上增加临时 ML-KEM-768 密钥协商，形成混合后量子握手，以抵御“先收集、后解密”攻击。该改动仅在两端设备均运行 1.106 或更高版本时生效。

**「影响」** Tailscale 用户应升级到 v1.106，以降低被动收集流量在未来被量子计算机解密的会话密钥风险，但此更改不防护主动中间人攻击。

**「社区讨论」** 评论者普遍对更新表示欢迎，认为 Tailscale 简便易用。tptacek 指出，用户获得的不是 WireGuard Noise 握手所有属性的量子抗性，而是抗量子的临时密钥交换，且该交换理论上可能受到中间人攻击，但 MITM 超出了 HNDL 攻击的范畴。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://daily.dev/posts/post-quantum-key-exchange-in-tailscale-v1-106-02odwhknp">Post-quantum key exchange in Tailscale v1.106 - daily.dev</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#tailscale`, `#wireguard`, `#key-exchange`, `#network-security`

---

<a id="item-tech-news-9"></a>
### [Adobe 确认 Acrobat Pro 2020 永久授权激活故障为 bug](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 7.0/10

Adobe Acrobat Pro 2020 永久授权出现激活失败，用户报告服务中断。Adobe 支持最初声称“这些永久许可证已不再受支持”，但随后确认这是 bug 并正在修复。该版本的支持结束日期定于 2025 年 11 月 30 日，但官方说明并未提及会停用有效的永久许可证。问题暴露了永久授权仍需依赖许可证服务器，导致已付费用户无法正常使用。

hackernews · JamesHist · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747415)

**「背景」** Adobe Acrobat Pro 2020 是一次性买断的永久授权版本，但安装激活仍需通过 Adobe 官方安装程序并登录账户或输入许可证信息。Adobe 已将该版本的支持结束日期定为 2025 年 11 月 30 日，意味着之后不再提供更新或技术支持，但已购永久授权理论上应继续有效。此次激活故障暴露出永久授权仍依赖 Adobe 在线激活服务器，服务器异常或支持政策变化可能导致用户无法继续使用已购软件。

**「社区讨论」** 评论普遍批评永久授权依赖在线许可证服务器的做法，认为至少应提供离线节点锁定授权；有人建议澳大利亚用户向 ACCC 举报，也有评论者表达对订阅制软件的不满。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wps.com/office-quick-solution/installation-activation/fix-the-blank-sign-in-screen-during-adobe-acrobat-2020-installation/">Fix the Blank Sign-In Screen During Adobe Acrobat 2020 Installation</a></li>

</ul>
</details>

**标签**: `#Adobe`, `#software licensing`, `#DRM`, `#perpetual license`, `#tech industry`

---

<a id="item-tech-news-10"></a>
### [Anthropic 通过 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

12 月 2 日，Anthropic 宣布符合条件地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude 模型。模型推理全程在本地数据中心完成，输入和输出不会离开企业机房。AWS 负责搭建和运营专用基础设施，企业只需提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。这一部署方式将 Claude 的推理数据保留在企业本地，可直接支持对数据驻留和合规有要求的场景。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是亚马逊云科技面向企业推出的专用模型部署方案，由 AWS 在客户自有数据中心内构建并运营基础设施，客户提供机房、电力和冷却设施，并通过 Amazon Bedrock 调用模型。该方案面向获准地区的企业，可将模型推理数据保留在客户数据中心内，以满足数据主权与合规要求。

**「影响」** 获准地区的企业，尤其是受严格监管或数据主权要求的公共部门和行业，现在可在自有数据中心通过 AWS AI Factories 运行 Claude，使推理数据不离开本地，从而满足合规要求并降低采用障碍。实际可用性限于获准地区和客户，且依赖 AWS 部署和运营专用基础设施，企业需提供机房、电力和冷却设施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#Claude`, `#enterprise AI`, `#on-premises`

---

<a id="item-tech-news-11"></a>
### [国内首起 AI 开发者涉黄案二审：罪名改为制作传播淫秽物品牟利罪](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，国内首起 AI 服务提供者涉黄获刑案在上海市第一中级人民法院二审当庭宣判，两名被告人犯制作、传播淫秽物品牟利罪，分别获刑四年、一年半。案涉 APP Alien Chat（简称 AC）是一款 AI 伴侣聊天应用，因大量用户与 AI 智能体“聊黄”，主要开发和运营者被追究刑责。2025 年 9 月一审以“制作”淫秽物品牟利罪判处同样刑期，二审罪名改为“制作、传播”淫秽物品牟利罪，刑期不变。该案对 AI 产品的内容审核责任具有法律警示意义，显示开发者可能因用户生成色情内容承担刑事责任。

telegram · zaihuapd · 12月3日 10:33

**「背景」** AI 伴侣聊天应用（如本案中的 Alien Chat）允许用户与 AI 角色对话，平台是否对用户诱导生成的色情内容承担刑事责任属于新型法律问题。我国刑法对制作、传播淫秽物品牟利罪规定了刑罚；一审与二审罪名差异在于是否认定开发者同时实施了传播行为，而不只是制作行为。

**「对 AI 产品内容审核的法律警示」** 此案将 AI 服务提供者的刑事责任从“制作”扩展至“制作、传播”淫秽物品牟利罪，明确开发者需对用户利用 AI 伴侣生成色情内容承担传播环节的刑责，警示 AI 产品必须强化内容审核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45541">在花 科技圈 – Telegram</a></li>
<li><a href="https://duckseek.ai/community-post/c2b03aa7-554c-42b0-b853-53b628e34784">国 内 首 起 AI 服务提供 者 涉 黄 获 刑 案 二 审 将 开 庭 2025... | DuckSeek</a></li>

</ul>
</details>

**标签**: `#AI监管`, `#法律`, `#内容审核`, `#AI伴侣`, `#科技新闻`

---

<a id="item-tech-news-12"></a>
### [工信部拟以强制性国标禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部就制定人形机器人强制性伦理国家标准公开征求意见，拟限制情感陪伴功能并禁止机器人诱导用户产生情感依赖。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。具体要求包括：机器人开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，报废时须不可逆地清除全部数据。该标准并非最终版本，目前处于征求意见阶段。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 人形机器人情感依赖和隐私保护是人工智能伦理领域的核心争议之一，工信部此次公开征求意见属于强制性国家标准（GB 标准）制定前的法定程序，意味着后续通过后将在全国范围内具有强制约束力。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责，其中明确要求知情授权、情感依赖防范、亲密交互确认等，目的是在技术商业化之前设定底线规则。

**「影响」** 若该强制性国标通过，中国人形机器人制造商和运营方将必须遵守持续身份提示、亲密接触事先同意、一键关闭情感模式、生物识别数据加密及报废数据不可逆清除等设计与管理要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45544">在花 科技圈 – Telegram</a></li>
<li><a href="https://wallstreetcn.com/articles/3787227">华尔街 见 闻早餐FM-Radio | 2026年12月3日 - 华尔街 见 闻</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI regulation`, `#China`, `#AI ethics`, `#human-robot interaction`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [比特币跌破 53000 美元，日内跌超 11%](https://telegram.me/zaihuapd/45540) ⭐️ 7.0/10

12 月 3 日，比特币跌破 53000 美元，OKX 行情显示报价 52994.7 美元，日内跌幅达 11.23%。

telegram · zaihuapd · 12月3日 09:56

**「背景」** 该价格来自 OKX 交易所实时行情；比特币是一种高波动性加密资产，单日 11% 的跌幅属于较剧烈波动，但本消息未提供触发因素。

**标签**: `#Bitcoin`, `#cryptocurrency`, `#market volatility`, `#price decline`

---

<a id="item-finance-news-2"></a>
### [福特因排气系统缺陷在全球召回近 80 万辆汽车](https://weibo.com/1642634100/RugL85SYQ) ⭐️ 7.0/10

福特宣布因排气系统缺陷在全球召回近 80 万辆汽车，其中美国约 70.4 万辆；缺陷可能导致含一氧化碳的废气在发动机怠速时进入车厢。

telegram · zaihuapd · 12月3日 15:35

**「背景」** 召回涉及搭载 1.5 升发动机的部分 2020 至 2022 款锐际和 2021 至 2024 款烈马运动版；催化器部件可能开裂。美国国家公路交通安全管理局称，福特已获悉两起可能与该缺陷有关的死亡案例。

**「影响」** 受影响车型（福特锐际、烈马运动版）的车主可能因一氧化碳泄漏面临健康风险，需按召回通知安排维修。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.insurancebusinessmag.com/us/news/breaking-news/ford-recalls-nearly-800000-suvs-over-carbon-monoxide-leak-tied-to-two-deaths-with-no-fix-until-27-599685.aspx">Ford recalls nearly 800,000 SUVs over carbon monoxide leak ...</a></li>

</ul>
</details>

**标签**: `#Ford`, `#vehicle recall`, `#product safety`, `#NHTSA`, `#automotive`

---