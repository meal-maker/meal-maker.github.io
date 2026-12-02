---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 38 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [NSA 建议立即过渡到后量子密码](#item-tech-news-1) ⭐️ 8.0/10
2. [ATProto 私有数据协议 Spaces 进入公测](#item-tech-news-2) ⭐️ 8.0/10
3. [ty 1.0：Astral 的快速 Python 类型检查器正式推荐生产使用](#item-tech-news-3) ⭐️ 8.0/10
4. [亚马逊发布 1.1 万亿参数开放权重模型 Ergo](#item-tech-news-4) ⭐️ 8.0/10
5. [腾讯拟削减至半数英伟达预算 阿里字节加码国产算力](#item-tech-news-5) ⭐️ 8.0/10
6. [CellGemma：用于加速癌症疗法发现的单细胞数据分析模型](#item-tech-news-6) ⭐️ 7.0/10
7. [代码驱动 AI 插画比图像模型输出更实用](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI 公布网络安全模型 GPT-6.2 Cyber](#item-tech-news-8) ⭐️ 7.0/10
9. [中科院空天院完成国内 1Tbps 激光通信无线实验](#item-tech-news-9) ⭐️ 7.0/10
10. [壁纸引擎创意工坊现伪装 EXE](#item-tech-news-10) ⭐️ 7.0/10
11. [小米发布具身多视角生成编辑模型](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [微软称 11 月 Outlook 中断近一天 或致营收损失近 5 亿美元](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 建议立即过渡到后量子密码](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局发布建议，要求国家系统立即向后量子密码过渡，以防范未来量子计算机解密威胁。该建议强调“先收集、后解密”风险：对手现在收集加密数据，待量子能力成熟后再解密。官方同时表示近期进展未对 RSA/ECDSA 构成即时广泛威胁，当前建议不代表这些算法已被攻破。CNSA 2.0 套件允许的经典算法为 AES-256、SHA-384 和 SHA-512，其他旧算法已弃用。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** 后量子密码学（PQC）指能够抵抗量子计算机攻击的加密算法。美国国家安全局此前已与 CISA、NIST 等机构联合发布指南，将向量子安全时代过渡描述为需要政府与产业长期协作的社区工作；近期相关机构还发布了面向供应商的后量子就绪度评估问题。因此，此次“立即过渡”呼吁并非因为现有 RSA/ECDSA 已被实际破解，而是针对“先收集、后解密”的长期威胁升级行动。

**「影响」** 对管理国家安全系统的组织，该建议意味着需要立即规划并执行向 AES-256、SHA-384/512 及获批后量子算法的迁移。

**「社区讨论」** 评论普遍认为这不是 RSA/ECDSA 已被破解的信号，而是为应对“先收集、后解密”的未来威胁。还有人指出 CNSA 2.0 仅保留 AES-256、SHA-384 和 SHA-512，显示过渡范围超出算法替换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>
<li><a href="https://dev.to/indirectb/post-quantum-readiness-just-became-a-procurement-question-5cd0">Post - quantum readiness just became... - DEV Community</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#cryptography`, `#cybersecurity`, `#NSA`, `#quantum-computing`

---

<a id="item-tech-news-2"></a>
### [ATProto 私有数据协议 Spaces 进入公测](https://atproto.com/blog/the-spaces-public-beta-is-now-live) ⭐️ 8.0/10

ATProto 的私有数据协议 Spaces 现已进入公开测试阶段，为构建在 AT Protocol 上的去中心化应用引入私有、可选择共享的数据能力。此前该协议上发布的所有内容都是公开的，并被公共网络广泛镜像。Spaces 允许应用向任意群体共享数据，而非面向整个公共互联网；一个 space 可以小到个人日志，也可以大到成千上万甚至数百万人的社区。该功能是 Bluesky 所使用协议的重要扩展。

hackernews · pfraze · 12月1日 19:07 · [社区讨论](https://news.ycombinator.com/item?id=50719485)

**「背景」** AT Protocol（ATProto）是社交应用 Bluesky 所用的开放协议与去中心化网络；Bluesky 是一个美国去中心化微博服务，用户可发布短文本、图片和视频。此前在 ATProto 上发布的所有内容都是公开的，并会在公共网络中被广泛镜像；此次 Spaces 公测引入了一种私密且可选择共享的数据模型，允许应用让任意群体共享数据，而不是面向整个公开互联网。

**「影响」** 对于基于 AT Protocol 构建应用的开发者，此次 Spaces 公开测试版（2026 年 12 月 1 日启动）意味着他们可以创建与选定群体共享数据的应用，而非只能面向整个公开网络，且记录仍托管在用户的 Personal Data Server 上。

**「社区讨论」** 社区对 Spaces 公测普遍表示兴奋，认为它将释放 ATProto 的全部潜力；有开发者已在 alpha 阶段与朋友使用并体验良好。讨论中也提出对私有仓库支持的需求，以及是否应使用本地密钥加密数据再存储于协议的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bluesky">Bluesky - Wikipedia</a></li>
<li><a href="https://explainx.ai/blog/atproto-spaces-public-beta-permissioned-data-bluesky-december-2026">Bluesky AT Protocol Spaces: Private Groups Explained ...</a></li>

</ul>
</details>

**标签**: `#atproto`, `#decentralized-web`, `#privacy`, `#protocols`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [ty 1.0：Astral 的快速 Python 类型检查器正式推荐生产使用](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 的 Python 快速类型检查器 ty 已发布 1.0 版本，并正式推荐用于生产环境。ty 已成为 OpenAI 默认且部署最广泛的类型检查器，覆盖数百万行关键 Python 代码。在 OpenAI 内部迁移到 ty 后，中位速度提升 24 倍，峰值内存占用降低 73%。ty 还提供对 Django 的内置支持，前提是同时安装 django-types 包。

rss · Simon Willison · 12月1日 21:53

**「背景」** ty 是 Astral 开发的 Python 静态类型检查器，用于在不运行代码的情况下发现类型错误。Astral 是一家专注于开发者工具的公司，ty 以其检查速度快和内存占用低而受到关注。

**「影响」** Python 项目可以将 ty 作为生产级类型检查器，在大型代码库中获得更快的检查速度和更低的内存占用。

**标签**: `#python`, `#type-checking`, `#developer-tools`, `#performance`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [亚马逊发布 1.1 万亿参数开放权重模型 Ergo](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

亚马逊于 12 月 1 日 re:Invent 大会上发布了其首个自研开放权重模型 Ergo，采用 MoE 架构，总参数 1.1 万亿，每个 token 激活 550 亿参数，已上线 Amazon Bedrock。Ergo 定价为每百万 token 输入 1 美元、输出 3 美元，并被多家媒体视为美国考虑限制中国模型背景下的本土替代选项。亚马逊称，Ergo 在开放权重模型中跑分第一或第二，仅次于月之暗面的 Kimi，但落后于 OpenAI 和 Anthropic 的闭源模型。在编码成本上，Ergo 仅为 Claude Opus 5.5 的十分之一，比 Kimi K3.1 Pro 低 10%。

telegram · zaihuapd · 12月2日 02:00

**「背景」** 开放权重（open-weights）模型指其训练权重可下载，用户可在 Amazon Bedrock 上运行，也可从 Hugging Face 下载后自行部署。Ergo-1.0 采用混合专家（MoE）Transformer 架构，总参数 1.1 万亿、每个 token 激活 550 亿参数，官方称其面向智能体编码与专业工作。这为理解亚马逊将其作为美国本土替代选项提供了背景。

**「影响」** 依赖 AWS 的组织可以以输入每百万 token 1 美元、输出 3 美元的价格，通过 Amazon Bedrock 使用或自托管 Ergo（1.1 万亿参数 MoE 模型），从而获得一个可定制的美国本土开放权重替代选项。不过，该模型的基准跑分仍落后于 OpenAI 和 Anthropic 的闭源模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo: A fast, cost-effective open-weights ...</a></li>
<li><a href="https://aws.amazon.com/products/ergo/">Open-Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html">Amazon Ergo-1.0 - Amazon Bedrock - docs.aws.amazon.com</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html">AWS releases open - weight Ergo AI model after China crackdown...</a></li>
<li><a href="https://www.cryptopolitan.com/amazon-launches-low-cost-ergo-model-to-challenge-openai-and-china/">Amazon launches low-cost Ergo model to challenge OpenAI and China</a></li>
<li><a href="https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/">Amazon Says Its Open - Weight Ergo AI Model Is the ‘Most... | WIRED</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-weights`, `#LLM`, `#Amazon`, `#MoE`

---

<a id="item-tech-news-5"></a>
### [腾讯拟削减至半数英伟达预算 阿里字节加码国产算力](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

因美国收紧海外数据中心高端算力租用限制，腾讯、阿里和字节跳动正将部分 2027 年英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元采购英伟达芯片，现拟将至多一半预算转投国内；英伟达预算更高的阿里和字节也在推进类似转移。具体来看，腾讯将加大华为和燧原科技采购，阿里增持自研平头哥，字节在加码自研的同时继续采购华为及寒武纪芯片。受先进制程代工收紧和国内扩产受限影响，国产产能短期难以满足需求，腾讯明年总支出预计回落，阿里也可能下调 20 吉瓦数据中心长期目标。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国此前已对英伟达高性能 AI 芯片实施对华出口管制，近期的限制进一步覆盖海外数据中心高端算力租赁，使中国企业更难通过租用方式获取英伟达算力。中国国产 AI 芯片供应商包括华为升腾、寒武纪、燧原科技以及阿里平头哥等，但目前国产先进制程代工与产能扩张仍受到限制。

**「影响」** 对中国云厂商而言，2027 年英伟达芯片采购预算可能最多被削减一半，国产算力订单将增加，但产能不足可能限制替代速度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/">Tencent, Alibaba, and ByteDance shift Nvidia budgets to ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/02/news-tencent-alibaba-bytedance-reportedly-shift-2027-nvidia-budgets-toward-domestic-ai-chips-as-u-s-curbs-tighten/">[News] Tencent, Alibaba, ByteDance Reportedly Shift 2027 ...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#semiconductors`, `#export controls`, `#China tech`, `#cloud computing`

---

<a id="item-tech-news-6"></a>
### [CellGemma：用于加速癌症疗法发现的单细胞数据分析模型](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 发布了 CellGemma，一个用于分析单细胞数据、旨在加速癌症疗法发现的模型。据社区评论，该模型似乎是经过微调的大语言模型，并能在其上下文窗口内提供不同条件下的平均表达等上下文信息。评论指出，与其对比的多个模型未能超过均值偏移基线，而 CellGemma 只需超过均值基线即可，这引发了对其比较公平性和实际增益的质疑。目前尚无官方性能数据或独立验证结果，其在癌症研究中的具体作用仍待观察。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** CellGemma 是 Google DeepMind 基于 Gemma 4 E4B 架构微调的轻量级开放模型，用于预测人类细胞对药物、基因扰动等处理的响应；它接收基线基因表达和扰动信息，帮助研究人员优先筛选癌症治疗策略。这类模型将单细胞转录组数据与大规模扰动筛选结合起来，学习跨细胞类型和实验条件的表达模式，是生物基础模型方向的一种尝试。

**「影响」** 对癌症单细胞数据分析研究者而言，CellGemma 提供了一种可能用于疗法筛选的表达预测工具，但其超出简单均值基线的实际增益尚不确定，需独立基准验证。

**「社区讨论」** 社区对 CellGemma 的评价分歧明显：有评论指出许多对比模型连均值偏移基线都未超过，CellGemma 只需超过均值基线，质疑其比较公平性与增益；另有声音认为这种 AI 驱动方向是未来，但也有人从高层建模假设角度表示怀疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>
<li><a href="https://huggingface.co/google/cellgemma-e4b">google/ cellgemma -e4b · Hugging Face</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#machine learning`, `#computational biology`, `#single-cell genomics`, `#cancer research`

---

<a id="item-tech-news-7"></a>
### [代码驱动 AI 插画比图像模型输出更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 在 2026 年 11 月 28 日的文章中指出，代码驱动的 AI 插画相比图像模型生成的图片更具实用价值，尤其适合需要可编辑业务设计资产的场景。他强调 Anthropic 没有提供文本生成图像模型，但普通 Claude 通过代码产出视觉设计资产已能满足企业客户需求，并未因此受损。社区评论中，前 Figma 员工 jjcm 认可代码结果可编辑，但质疑最终视觉质量；另一位评论者则描述了 ChatGPT 控制 Darktable 进行复杂照片编辑的过程。其他讨论提到用 LLM 生成 Blender 或 FreeCAD 的 Python 代码并调整参数，但也有人指出输出仍带有明显的 AI 图像风格。

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**「背景」** “代码驱动插图”指让大语言模型通过编写绘图代码来生成图形，而不是直接调用专门的文本生成图像模型得到位图。西蒙·威利森在博客中观察到，2026 年下半年发布的前沿大语言模型在视觉推理和创意设计方面比前代大幅提升，使得这种代码生成方式对需要可编辑结果的商业设计资产更加实用。这一趋势的背景还包括 Anthropic 的 Claude 并未提供专门的文本生成图像模型，但仍能通过生成代码产出业务客户所需的视觉设计资产。

**「影响」** 对于需要可编辑业务设计资产的企业和开发者，代码驱动方式意味着可以直接修改底层 SVG、3D 场景或编辑脚本，而无需重新生成不可控的图像，从而降低迭代成本。

**「社区讨论」** 评论区的主要分歧在于代码驱动结果是否足够好：jjcm 认为可编辑不等于视觉质量好，bambax 认为结果仍像常见 AI 菜单图；但 jillesvangurp 和 simonw 的补充则强调这种流程在实际工具控制和企业设计资产上的价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://aiweekly.co/alerts/willison-code-driven-illustrations-beat-nano-banana-output">Willison: Code-Driven Illustrations Beat Nano Banana Output</a></li>

</ul>
</details>

**标签**: `#AI`, `#generative AI`, `#code generation`, `#LLM`, `#text-to-image`

---

<a id="item-tech-news-8"></a>
### [OpenAI 公布网络安全模型 GPT-6.2 Cyber](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 7.0/10

12 月 2 日，OpenAI 公布了网络安全模型 GPT-6.2 Cyber，声称其网络安全能力更强、Token 使用效率更高。符合条件的客户将可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用该模型。作为扩大与 AWS 合作的一部分，OpenAI 将为关键服务行业的网络安全项目提供总额最高 2500 万美元的 AWS 云服务额度。

telegram · zaihuapd · 12月2日 02:10

**「背景」** OpenAI 在 2026 年 re:Invent 上宣布扩大与 AWS 的合作，并推出 GPT-6.2 系列模型，其中包括面向复杂软件工程与科学发现的 Astra、面向快速智能体工作流的 Sol，以及面向网络安全任务的 Cyber。官方说明称 Cyber 的特点是网络任务性能更强、Token 使用更高效，并将首先通过 Amazon Bedrock 等渠道提供。

**「影响」** 符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 提前使用 GPT-6.2 Cyber，并获得最高 2500 万美元的 AWS 云服务额度用于关键服务行业网络安全项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>
<li><a href="https://ismailhakkieren.com/en/blog/openai-launches-gpt-6-2-astra-and-gpt-6-2-sol-models">OpenAI Launches GPT - 6 . 2 Astra and... | İsmail Hakkı EREN</a></li>
<li><a href="https://techjournal.org/openai-gpt-6-2-launch">OpenAI Launches GPT - 6 . 2 Astra and Sol</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#cybersecurity`, `#AI model`, `#AWS`, `#token efficiency`

---

<a id="item-tech-news-9"></a>
### [中科院空天院完成国内 1Tbps 激光通信无线实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高实现下行 1 Tbps，刷新国内激光通信速率纪录。实验在较强大气湍流条件下进行，实现了小时级稳定零误码通信，传输效率稳定在 95%以上。研究团队称，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级高速通信技术方案。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 激光通信利用激光束传输数据，相比传统射频具有更高带宽和抗干扰潜力，适合卫星与地面之间的高速链路。遥感卫星和 6G 卫星网络对 Tbps 级回传能力有明确需求，因此地面演示验证是推动该技术走向实用的关键步骤。

**「影响」** 该成果为遥感卫星和 6G 卫星网络提供了潜在 Tbps 级下行方案，但尚属地面实验，在轨性能仍需进一步验证。

**标签**: `#laser communication`, `#satellite communication`, `#wireless networking`, `#6G`, `#aerospace technology`

---

<a id="item-tech-news-10"></a>
### [壁纸引擎创意工坊现伪装 EXE](https://www.bilibili.com/video/av117715910007539/) ⭐️ 7.0/10

有匿名投稿称，壁纸引擎创意工坊所有分区均遭到入侵，部分条目看似场景或视频壁纸，下载后却是 EXE 可执行文件。投稿者表示，有人为这类条目刷好评和奖杯以进行推广。投稿者特别提醒用户留意标有“4K 60FPS”的条目。

telegram · zaihuapd · 12月2日 11:06

**「背景」** Wallpaper Engine 是 Steam 上的一款动态壁纸软件，其创意工坊允许用户上传和分享场景或视频壁纸。创意工坊中的内容通常以订阅后自动下载的壁纸文件形式存在，而不是独立的 EXE 可执行程序，因此出现伪装成壁纸的可执行文件属于异常情况。

**「影响」** 壁纸引擎创意工坊用户若下载标有“4K 60FPS”的可疑条目，可能获得并运行 EXE 可执行文件，面临恶意软件感染风险。该警告来自匿名投稿，尚未见官方确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://steamcommunity.com/app/431960/workshop/">The Steam Workshop for Wallpaper Engine</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#wallpaper-engine`, `#software-supply-chain`, `#user-generated-content`

---

<a id="item-tech-news-11"></a>
### [小米发布具身多视角生成编辑模型](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一到一个模型中，支持迁移、替换、添加、移除、移动五类操作。在自建评测集上，小米称该模型在总分、指令遵循和多视角一致性三项得分最高。当每项任务仅有 1 至 8 小时真实示范时，用编辑数据训练 Xiaomi-Robotics-1 后，未见环境中五项任务的平均成功率从 11.1%提升至 82.2%。这些指标为小米自报，且公开技术细节有限。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 具身智能模型需要为机器人提供多视角视觉观测，供下游感知与策略组件使用。Xiaomi-Robotics-U1 是一个 34B 纯自回归模型，输入包括机器人状态、场景描述和视觉观测，输出头部相机与双腕相机的多视角图像；图像通过视觉 token 的下一 token 预测生成，不采用任务特定的扩散去噪。

**「影响」** 对具身智能研发者而言，若小米自报的 82.2% 成功率可复现，少量真实示范加编辑数据训练有望大幅降低未见环境部署成本，但该数字尚未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#multi-view generation`, `#robotics`, `#Xiaomi`, `#model editing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [微软称 11 月 Outlook 中断近一天 或致营收损失近 5 亿美元](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日称，11 月 Outlook 服务中断近一天，预计拖累 Microsoft 365 商业云业务营收同比增速 1 至 2 个百分点。CNBC 报道称，损失可能接近 5 亿美元，微软股价当天下跌 2%。

telegram · zaihuapd · 12月2日 07:30

**「背景」** Outlook 属于 Microsoft 365 商业云订阅服务；微软称欧洲和亚洲用户受影响更重，并将按服务级别协议（服务可用性未达标时的补偿约定）承担相应代价。

**标签**: `#Microsoft`, `#Outlook outage`, `#cloud revenue`, `#revenue impact`, `#technology`

---