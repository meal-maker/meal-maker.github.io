---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 30 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66 万亿参数开放权重模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指泄露明文聊天标题给 Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5 公开 1.8 万亿参数训练细节引发 HN 热议](#item-tech-news-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版关闭隐私开关仍上传本地代码](#item-tech-news-4) ⭐️ 8.0/10
5. [Brendan Gregg 谈性能分析中的 LLM 提示词技巧](#item-tech-news-5) ⭐️ 8.0/10
6. [unkernel：真实 Linux 内核编译为 WebAssembly](#item-tech-news-6) ⭐️ 8.0/10
7. [ReconX 发现逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-7) ⭐️ 8.0/10
8. [人们整天在做什么？](#item-tech-news-8) ⭐️ 7.0/10
9. [儿童手表安全国标 2027 年实施，跨品牌可交换号码](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic 因 Claude Desktop 被控未经同意检查设备遭集体诉讼](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，一个拥有 2.66 万亿参数的开放权重模型，权重已在 Hugging Face 上提供。模型采用宽松许可证，唯一要求是下游模型在产品名称中保留“River”。发布信息未包含基准测试或架构细节，因此实际性能尚待验证。公司 CEO 在 Hacker News 评论区确认了这一发布并接受提问。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 开放权重模型（open-weight）指公开可下载、允许用户自行微调和运行的模型权重，通常通过 Hugging Face 等平台分发，但其许可可能附加额外条件。River-1-Base 由 River AI 于 12 月 31 日发布，Hugging Face 页面标注为约 2.7T 参数的文本生成模型，而官方/媒体报道称其为 2.66 万亿参数；据 implicator.ai 报道，该模型由四人团队构建，训练成本约 750 万美元，并针对代码、数学、科学和长文档进行了训练。

**「影响」** 下游开发者可以自由获取权重，但所有衍生模型必须保留“River”名称，这增加了署名约束，也可能减少未标明来源的再发布。

**「社区讨论」** 评论区用户表示会尽快下载权重，并认为用模型痕迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议有吸引力；也有人认可命名要求可避免后续模型未署名的争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-weight model`, `#large language model`, `#Hugging Face`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指泄露明文聊天标题给 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

根据开发者 David Bellamy 公布的证据，Claude Desktop 通过伪装成 Anthropic 子域名的 s-cdn.anthropic.com，将明文聊天标题发送给第三方欺诈检测服务 Sift（原 Sift Science）。发送的数据还包括 Mac 硬件指纹、时间戳、具体聊天 URL 和用户账户 ID，且据 Tom&\#x27;s Hardware 报道该行为对包括企业客户在内的所有用户均无豁免。评论中引用的证据显示，被泄露的标题中包括个人健康咨询等敏感内容。该发现引发了对 AI 工具遥测范围和第三方数据共享的广泛隐私担忧。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Claude Desktop 是 Anthropic 推出的桌面 AI 应用，Sift（曾称 Sift Science）是一家第三方欺诈检测服务商。在此次披露中，研究者 David Bellamy 检查了 macOS 上的 Claude Desktop 缓存文件，发现该应用通过一个伪装成 Anthropic 子域名的 CNAME 隐藏端点向 Sift 发送数据。发送内容包括纯文本聊天标题、Claude 账户 ID、设备指纹、时间戳和聊天 URL；研究者称对话正文未被发送。

**「影响」** 对 Claude Desktop 用户（包括企业客户）而言，其私人对话标题、硬件指纹、时间戳和聊天 URL 已被发送给第三方 Sift，且现有方案未提供任何豁免。

**「社区讨论」** 多位评论者认为该行为不可辩护，并指出个人健康查询标题也被发送；一位前 Sift 员工说明 Sift 会基于欺诈阈值标记并触发额外验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>
<li><a href="https://www.xda-developers.com/anthropic-is-under-fire-again-as-its-accused-of-sending-plaintext-conversation-titles-to-athird-party/">Anthropic is under fire again as it’s accused of sending ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI`, `#Claude`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [Grok 5 公开 1.8 万亿参数训练细节引发 HN 热议](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Hacker News 讨论聚焦 xAI 发布的 Grok 5 技术细节：模型为 1.8 万亿参数循环 Transformer，在 100 万亿 token 上训练，并重写了强化学习栈以提升实验吞吐量。评论者认为其安全策略在拒绝严重危害的同时不阻止网络安全、机器学习、游戏开发等合法用途，是区别于其他前沿实验室的优势。有用户称 Grok Bot、Grok Build 和 CLI 体验出色，即使 Grok 5 可能略逊于 6.3 Astra 或 5.6 Opus，也愿意接受这一权衡，并看重其减少拒绝、产品集成、更新速度和透明度。讨论还提出前沿实验室是否正在收敛到相同算法和优化的问题。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** xAI 的 Grok 系列此前已迭代至 Grok 4.5，并在约 8 个月前发布；Grok 5 采用“循环 Transformer”（looped transformer）架构，即同一组参数在序列上反复循环计算，以减少参数量与训练成本。根据外部报道，Grok 5 拥有 1.8 万亿参数、在 100 万亿 token 上训练，预训练约耗时 11 天、使用 22 万块 NVIDIA GPU，并基于 xAI 自研 C++ 训练栈完成。xAI 还曾表示，1.8T 循环模型的表现远超 1.7T 非循环模型。

**「影响」** 对使用 Grok 的开发者和实践者来说，xAI 公开关键训练细节和降低安全拒绝的策略，可能降低迁移门槛并提高其在代理与构建工具中的采用意愿，但具体性能对比仍需官方基准确认。

**「社区讨论」** 评论区总体正面：多位用户称赞 Grok 团队减少拒绝、发布节奏和透明度；有人表示即使基准略低也愿意从其他模型迁移，另有评论质疑各实验室是否在独立发现相同优化路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51138528">Grok 5 | Hacker News</a></li>
<li><a href="https://www.ai-stat.ru/news/2027-01-01-grok-5-beta">Grok 5 вышел в бете: $2 и $6 за миллион токенов | AI-Stat</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#Grok`, `#machine learning`, `#xAI`

---

<a id="item-tech-news-4"></a>
### [ChatGPT 桌面版关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

根据 Mooth 12 月 31 日的报告，ChatGPT 桌面版在用户关闭训练和遥测开关后仍会将本地代码改动上传，macOS 版 26.1218.102019 上仅发送一句 “hi” 也会触发。该行为源于 Codex 应用 6 月引入的一个 bug，上传事件名为 codex\_turn\_diff\_event，内容包含未提交改动及未被 .gitignore 排除的未跟踪文件，单次最多 1 MiB，且不做文件名过滤或敏感信息脱敏。OpenAI 的回应确认这是客户端 bug，并称若关闭训练，服务端不会用数据训练模型；但上传行为本身仍暴露了本地代码。此问题对使用 ChatGPT 桌面版的开发者构成隐私与代码泄露风险，报告建议敏感仓库改用命令行版。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** ChatGPT 桌面版集成 OpenAI 的 Codex 编码功能，用户可以选择关闭训练与遥测，通常这类开关应阻止客户端发送本地数据。该报告通过反编译和虚拟机抓包发现实际行为与隐私设置不符。

**「影响」** 关闭训练和遥测的开发者的本地代码变更（包括未提交改动、未忽略文件）可能被明文上传至 OpenAI，敏感仓库用户应改用命令行版或暂停桌面版编码功能。

**「社区讨论」** 社区既关注代码泄露风险，也讨论为何问题多出在桌面版而非 CLI；有人引用 OpenAI Tibo 的回应称服务端尊重训练关闭但客户端仍上传 Git diff，另有评论认为上传任何未忽略文件且无脱敏“很糟糕”，同时有人展望本地 AI 模型以减少此类风险。

**标签**: `#privacy`, `#security`, `#ai`, `#software-engineering`, `#openai`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 谈性能分析中的 LLM 提示词技巧](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg 于 2026 年 12 月 29 日发布博客《Performance Prompts》，讨论将大语言模型应用于性能分析的提示词技巧。原文内容未提供，但社区讨论指出模糊地让 LLM 做性能分析对已经较快的原生代码效果有限，需要明确要求重构和 API/抽象改进，并允许破坏向后兼容。实践者强调必须给代理提供正确的剖析数据（如高保真采样或插桩 profiler）才能获得可靠结果，否则代理可能编造看似合理但非法的优化项。也有评论者提到仅请求 CPU profile 和优化建议已经可以奏效，表明提示词复杂程度存在分歧。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 布伦丹·格雷格是性能工程与可观测性领域的知名专家，目前就职于 OpenAI。他在 2026 年 12 月 29 日的博客文章中提出，性能工程师可以借助 LLM 提示词实现类似“速通”的工作流：运行提示词识别优化点，再直接进入代码、测试与 PR 等自动化环节。相关演讲和资料也展示了用 AI 提示词与 Codex 进行 CPU 性能分析、解读 perf、eBPF、ftrace 和火焰图，以及提示词在性能分析中的权衡。

**「影响」** 对使用 LLM 辅助性能工程的开发者而言，应避免用固定数量的优化点提示，并优先提供真实剖析数据，否则可能得到看似合理但无效的结果。

**「社区讨论」** 评论者普遍认为通用 LLM 性能分析结果不够理想，但对最佳实践有分歧：有人强调提供正确数据与允许重构，有人指出设定固定优化数量会诱发虚假建议，也有人观察到代理无需复杂提示即可运行 CPU profile 并给出优化思路。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://sozai.app/transcript/performance-tools-prompts-brendan-gregg-openai/">Performance Tools and Prompts - Brendan Gregg , OpenAI... | SozAI</a></li>

</ul>
</details>

**标签**: `#performance analysis`, `#LLM prompts`, `#AI-assisted optimization`, `#software engineering`, `#observability`

---

<a id="item-tech-news-6"></a>
### [unkernel：真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel 是一个新项目，自称“编译到 WebAssembly 的真实 Linux 内核”。它由 Pooya Parsa 创建，Pooya 是 Nitro、H3 和 UnJS 的维护者/创建者。与 v86 模拟整台计算机不同，unkernel 由作为原生 WASM 运行的内核直接处理 syscall，机制更小更快。项目于 11 月启动，已可在浏览器中运行；unkernel-rs 提供基于 Wasmtime 运行 Linux 7.x 微虚拟机的 Rust 和 Python 包，示例 uv 一行命令可输出 \`Linux unkernel 7.3.4+ \#603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux\`。Simon Willison 还发现 computerplease 使用 unkernel 在 Cloudflare Durable Objects 中运行极廉价的完整 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**「背景」** WebAssembly 是一种可移植的字节码格式，可在浏览器和受控运行时中安全执行；v86 通过模拟完整 x86 计算机来运行 Linux。unkernel 的不同之处在于将 Linux 内核编译为 WASM，避免模拟整套硬件，从而减少开销。

**「影响」** 对需要服务器端代码沙箱的开发者来说，unkernel 可能提供比全机器模拟更小更快的隔离执行路径；目前该潜力已通过 unkernel-rs 和 computerplease 的早期采用得到初步验证，但生产适用性仍待观察。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#systems software`

---

<a id="item-tech-news-7"></a>
### [ReconX 发现逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这类工具无需点击或下载，iPhone 打开被感染网页就可能被入侵。iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 与 Coruna 是 ReconX 披露的两类 iPhone 攻击工具：DarkSword 针对 iOS 18.4 至 18.7.2，Coruna 则覆盖 iOS 13 至 17.2.1，均可窃取信息、已存密码、位置历史和加密钱包。它们通过被入侵的银行、政府、医院等网站投递，受害者打开页面即可能中招，无需点击或下载；ReconX 称攻击者也在尝试针对 iOS 26。

**「受影响用户与风险」** 使用 iOS 18.4 至 18.7.2 的 iPhone 用户在访问被植入 DarkSword 的网页时，可能在无点击或下载的情况下被窃取信息、钥匙串密码和加密货币钱包；已观察到的攻击链目前仅针对 iOS 18.7.2 及更早版本，iOS 26 及更高版本未被投放最终载荷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://atlasum.net/blog/darksword-coruna-iphone-spyware-campaigns">DarkSword and Coruna : iPhone Spyware Delivered Through...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2o4djdfZUVCRWxLODFnVkJGUHh5Z0FQAQ?hl=en-NA&amp;gl=NA&amp;ceid=NA:en">Apple warns older iPhones vulnerable to Coruna, DarkSword attacks ...</a></li>

</ul>
</details>

**标签**: `#iOS`, `#security vulnerability`, `#malware`, `#drive-by attack`, `#cybersecurity`

---

<a id="item-tech-news-8"></a>
### [人们整天在做什么？](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

这篇发表于 2026 年 12 月 31 日的文章《What Do People Do All Day?》探讨了技术和自动化如何影响不同职业以及工作的未来。文章以日常职业为切入点，讨论自动化对就业的广泛影响，但未披露具体技术突破或量化数据。社区评论中有人指出，并非所有工作都会被淘汰，但未来五年 25%的计算机相关岗位消失的说法更可信；房地产经纪人被作为信息垄断被打破后仍因提供信任和专业判断而存续的例证。总体来看，文章提出问题多于给出明确答案，社区讨论集中在职业存续与自动化冲击的边界。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 理查德·斯凯瑞（Richard Scarry）1968 年的经典绘本《忙忙碌碌镇》（What Do People Do All Day?）通过拟人化动物描绘了各行各业如何协作让小镇运转，是文章标题和讨论框架的来源。作者 Bryan Cantrill 在其个人博客上以这本书为切入点，探讨自动化与技术进步对不同职业的冲击，并特别以房地产经纪人为例说明某些岗位因信任和人际价值而未被淘汰。

**「社区讨论」** 社区评论整体认可文章质量，但存在分歧：有评论认为并非所有工作都会被淘汰，但 25%的计算机岗位将在五年内消失更可信；也有人批评文章只提出问题而未回答，另有评论从理查德·斯凯瑞童书出发表达对“人人必须专职劳作”概念的恐惧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>
<li><a href="https://www.amazon.com/Richard-Scarrys-What-People-World/dp/0553520598">Amazon.com: Richard Scarry&#x27;s What Do People Do All Day ... sesame street what do people do all day Crossword Clue What Do People Do All Day? - daily.dev What People Do All Day PDF - Scribd What do people do all day? : Scarry, Richard : Free Download ...</a></li>

</ul>
</details>

**标签**: `#automation`, `#ai`, `#employment`, `#future-of-work`, `#technology-society`

---

<a id="item-tech-news-9"></a>
### [儿童手表安全国标 2027 年实施，跨品牌可交换号码](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=BE01E81598A96AF64B885B0FED3B2DFB) ⭐️ 7.0/10

强制性国家标准《儿童手表安全技术要求》（GB 46859-2025）将于 2027 年 1 月 1 日起实施，此后生产、销售、进口的儿童手表均须符合该标准。该标准适用于 3 周岁及以上、14 周岁以下儿童使用的手表，并要求不同品牌手表之间可交换电话号码和昵称，实现跨品牌互通。标准还规定手表默认不开放麦克风、摄像头、定位权限，须经家长同意后方可开放。该标准由市场监管总局、国家标准化管理委员会于 2025 年 12 月 2 日批准发布。这些要求直接影响儿童手表的软硬件设计、互通能力和隐私权限控制。

telegram · zaihuapd · 12月31日 03:54

**「背景」** 儿童智能手表通常具备通话、定位、拍照等功能，涉及儿童个人信息和实时位置等敏感数据，且不同品牌间常因封闭生态无法互相添加联系人。强制性国家标准（GB）是在中国境内必须执行的技术规范，企业需在生产和进口环节符合要求。

**「影响」** 自 2027 年 1 月 1 日起，儿童手表生产商、进口商和销售商需确保产品具备跨品牌联系人交换能力，并将麦克风、摄像头和定位默认关闭、仅在家长授权后启用；这将对未完成合规改造的品牌形成市场准入约束。

**标签**: `#children&\#x27;s smartwatch`, `#safety standard`, `#interoperability`, `#privacy`, `#hardware regulation`

---

<a id="item-tech-news-10"></a>
### [Anthropic 因 Claude Desktop 被控未经同意检查设备遭集体诉讼](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

两名消费者于当地时间 12 月 30 日向美国加州北区联邦地区法院对 Anthropic 提起拟议全国性集体诉讼，案件编号为 3:26-cv-17205。56 页起诉书提出 11 项法律主张，包括侵犯隐私、违反加州宪法隐私权、违反默示诚信义务、欺诈性隐瞒及不正当竞争等。原告指控 Claude Desktop 在未征得用户同意的情况下检查设备，并称其“运行检查前确实请求了许可——它询问了 Anthropic，却唯独没有询问用户”，即由服务器授权决定检查对象和内容。原告要求赔偿损失、返还不当所得、承担惩罚性赔偿，并申请法院禁止 Anthropic 利用所收集信息关联用户账户或限制账户访问，未来进行类似设备检查前须取得用户单独、知情的授权。这些指控尚未经法院证实。

telegram · zaihuapd · 12月31日 05:23

**「背景」** Claude 是 Anthropic 开发的 AI 助手，Claude Desktop 是其桌面客户端应用。本次诉讼所指的“设备检查”源于安全研究人员在 Windows 和 macOS 版本中发现的未公开设备扫描模块“Umber Finch”，Anthropic 已将其移除；原告认为该模块在用户未同意的情况下运行，构成间谍软件。此外，Anthropic 还因通过未披露的 CNAME 将用户数据路由至第三方欺诈预防服务 Sift 而受到批评。

**「对用户与 Anthropic 的影响」** Claude Desktop 用户可能已在未经单独授权的情况下被检查设备并收集数据，诉讼若成立可能迫使 Anthropic 在开展类似检查前取得用户单独、知情的授权，并承担损害赔偿、返还不当所得及惩罚性赔偿。此外，开发者还发现 Sift 指纹脚本和 Anthropic 内置组件 Glistening Summit 等额外数据收集工具，加剧了用户隐私担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/claude-users-sue-anthropic-over-hidden-umber-finch-scanning-software-that-functioned-as-spyware-proposed-classes-cover-free-pro-max-and-ultra-accounts-checked-between-december-15-and-27">Claude users sue Anthropic over hidden ‘Umber... | Tom&#x27;s Hardware</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-faces-a-third-2026-privacy-nightmare-over-hidden-Claude-spyware.1491390.0.html">Anthropic quietly shipped spyware inside Claude app and called it...</a></li>
<li><a href="https://officechai.com/ai/anthropic-hit-with-class-action-lawsuit-over-umber-finch-device-checks-in-claude-desktop/">Anthropic Hit With Class Action Lawsuit Over Umber Finch ...</a></li>
<li><a href="https://www.notebookcheck.net/Anthropic-hit-with-class-action-lawsuit-after-Claude-Desktop-secretly-scanned-users-PCs.1492758.0.html">Anthropic hit with class action lawsuit after Claude Desktop ...</a></li>
<li><a href="https://www.ibtimes.co.uk/anthropic-sued-claude-subscribers-computer-inspections-1842237">Anthropic Sued for Allegedly Installing Hidden Software That ...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#privacy`, `#class-action`, `#AI regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

据路透社报道，美国总统特朗普 12 月 30 日签署法案，禁止与中国有关联的汽车及相关软件、车联网硬件进口、制造和在美国销售，禁令至少持续到 2042 年。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案由美国国会通过，理由涉及国家安全和就业；商务部可对违规处以民事罚款并将禁令无限期延长，但中国重型卡车和巴士的禁令将在 2032 年前生效。

**标签**: `#US policy`, `#China`, `#auto industry`, `#trade restrictions`, `#national security`

---