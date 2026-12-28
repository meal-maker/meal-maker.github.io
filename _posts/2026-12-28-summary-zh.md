---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 进展报告 7.4：触觉与音频逆向突破](#item-tech-news-1) ⭐️ 8.0/10
2. [SK 海力士提前量产 HBM4E 八层 32GB 先行](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI 称其 AI 已证明 BSD 猜想更强形式](#item-tech-news-3) ⭐️ 8.0/10
4. [AI 能力被垄断，开放研究受限](#item-tech-news-4) ⭐️ 7.0/10
5. [GPU JSON 解析算法：并行前缀和与状态机](#item-tech-news-5) ⭐️ 7.0/10
6. [英伟达 AI 芯片占全球 EUV 产能 6–9%，2023 年仅 1%](#item-tech-news-6) ⭐️ 7.0/10
7. [40C3 活动页上线，提供直播与日程](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 债务保险成本飙升至创纪录水平](#item-tech-news-8) ⭐️ 7.0/10
9. [Simon Willison 分享 Armin Ronacher 对代理工程与开源未来的年终反思](#item-tech-news-9) ⭐️ 7.0/10
10. [Antigravity 开放云端部署，所有用户可发布应用](#item-tech-news-10) ⭐️ 7.0/10
11. [DeepMind 为 Gemini 部署密码分析防护](#item-tech-news-11) ⭐️ 7.0/10
12. [日本 12 月 27 日起放宽无驾驶座自动驾驶车标准](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [特朗普拒绝签署芯片出口管制法案但未否决，法案将于 2027 年 1 月 1 日自动生效](#item-finance-news-1) ⭐️ 10.0/10
2. [前 11 个月中国工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 进展报告 7.4：触觉与音频逆向突破](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 版进展报告，主要介绍针对 Apple Silicon 的逆向工程进展，重点包括触控板触觉反馈（Taptic Engine）和音频子系统的改进。报告详细解析了触觉引擎的电磁感应驱动结构及其精确振动能力，并讨论了音频采样率相关的兼容性问题。这些技术细节为 Apple Silicon 设备上的 Linux 驱动程序开发提供了更深层的硬件行为理解。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** 为推动 Apple Silicon Mac 运行 Linux，Asahi Linux 项目长期逆向工程苹果未公开的硬件驱动，并通过进展报告公布内核与用户空间支持细节。该系列报告此前已从 Linux 6.x 主线持续近三年后推进到 Linux 7.0；最新报告对应 Linux 7.4 发布，重点包括继续向内核邮件列表提交补丁和上游化工作。

**「影响」** 该报告主要影响开发者和硬件爱好者，为其提供 Apple Silicon 触觉与音频子系统的逆向资料，但短期内不会改变普通用户日常使用体验。

**「社区讨论」** 社区对报告细节普遍表示赞赏，尤其肯定触觉引擎和音频采样率的深入分析；部分用户因 Touch ID 未支持而暂未安装，也有人讨论 Asahi 在其他 Linux-on-ARM-Mac 项目中的定位和较新硬件支持情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://ideaverse.ai/blog/asahi-linux-progress-report-linux-7-0-and-installer-automation-mofqwmb4">Asahi Linux Progress Report : Linux 7.0 and Installer... | Ideaverse AI</a></li>

</ul>
</details>

**标签**: `#asahi-linux`, `#apple-silicon`, `#linux`, `#reverse-engineering`, `#hardware-support`

---

<a id="item-tech-news-2"></a>
### [SK 海力士提前量产 HBM4E 八层 32GB 先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布已完成 HBM4E 开发，并比原计划提前启动量产，首批为八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠而成。该产品采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效比上一代 HBM4 提升逾 20%。SK 海力士 6 月已开始送样 12 层 48 GB 版本；彭博称此次提前量产正值与三星电子竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM（高带宽内存）通过垂直堆叠 DRAM 裸片并用硅通孔互连，为 AI GPU、加速器等提供远高于传统 DRAM 的带宽。HBM4E 是 HBM4 之后的下一代标准，SK 海力士与三星电子等厂商在该领域竞争激烈。

**「影响」** SK 海力士的客户现在可以评估八层 32 GB HBM4E，其每引脚速度超过 16 Gbps、能效较 HBM4 提高逾 20%；12 层 48 GB 版本自 6 月起已送样。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI hardware`, `#memory`, `#semiconductor`

---

<a id="item-tech-news-3"></a>
### [OpenAI 称其 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。结果已发布在 GitHub 上，距其 12 月 19 日提出较弱形式证明仅隔 6 天。这两份证明仍需独立审查和验证。该模型在过程中提出两个新数学理论，其中一个独自横跨 4 篇配套长文；伦敦数学教授 Abhishek Saha 称，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** 伯奇和斯温纳顿-戴尔猜想（BSD 猜想）是克雷数学研究所七大千禧年大奖难题之一，关联椭圆曲线的 L 函数与有理点群结构；其“更强形式”通常要求给出中心点 L 函数导数的首项精确公式，并被 OpenAI 称为可竞争 100 万美元千禧年奖金的形式。OpenAI 称其内部模型针对有理数域上所有椭圆曲线证明了该强形式，并同时发布了 Lean 形式化证明；不过，该结果由公司自行公布，仍需独立数学家评审验证。

**「影响（待验证）」** 该声明若通过数学界独立验证，将标志着 AI 首次解决千禧年大奖难题（BSD 猜想更强形式），并可能符合克雷数学研究所 100 万美元奖金的奖励条件；同时发布的 Lean 形式化让研究者可直接核验推理。但目前证明尚未经独立确认，影响仍属条件性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton-Dyer...</a></li>
<li><a href="https://ifai.io/en/news/openai-claims-ai-proves-bsd-conjecture">OpenAI says its AI proved the Millennium BSD conjecture · IFAI</a></li>
<li><a href="https://ifai.io/en/news/openai-claims-ai-proves-bsd-conjecture">OpenAI says its AI proved the Millennium BSD conjecture · IFAI</a></li>

</ul>
</details>

**标签**: `#AI`, `#mathematics`, `#theorem proving`, `#OpenAI`, `#BSD conjecture`

---

<a id="item-tech-news-4"></a>
### [AI 能力被垄断，开放研究受限](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

这篇评论文章讨论了 AI 能力正被少数几家公司锁定的趋势，认为这可能限制开放研究和普通人的社会获取。文章引用了 HN 讨论中陶哲轩使用开放模型研究数学的推特截图，评论者担忧未来只有在美国少数几家公司的相关部门工作才能开展研究。作者还提到，他原本写了一段关于前沿模型应属于公共领域的论证，但后来删去，可能另文阐述。整体观点认为，2026 年可能成为普通人能有效使用 AI 的某个高点。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景：梯子与 AI 能力集中」** “拉上梯子”指的是已经借助某项技术或资源获得优势的个人或机构，在成功后限制后来者获得同样机会的做法。本文讨论的是前沿人工智能实验室以“安全”为名限制模型访问，导致先进 AI 能力集中在少数美国公司手中。背景还包括数学家陶哲轩使用开放模型提问的例子，以及社区担忧未来若不属于这些公司相关团队，普通研究者可能难以开展研究。

**「社区讨论」** 评论区出现了担忧与争论：有用户因陶哲轩依赖开放模型而感到沮丧，担心未来研究将仅限于少数美国公司员工；另有人主张“独立”比“平等”更现实，认为应保持可切换模型的能力。作者本人则表示删去了一些关于前沿模型应属公共领域的讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/">Pulling Up the Ladder , Locking Down the Future · Josh Strange</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-source`, `#industry`, `#ethics`, `#research`

---

<a id="item-tech-news-5"></a>
### [GPU JSON 解析算法：并行前缀和与状态机](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

本文介绍了一种在 GPU 上解析 JSON 的算法，作者 matthewmatthew 发布文章并展示其 \`pleasant\` 库。该方法利用并行前缀和（扫描）驱动状态机，将顺序解析步骤并行化。社区评论指出已有 cuJSON、StringZilla v6 等 CPU/GPU 解析方案，且 simdjson 常被用作对比基准。作者表示正在使用 \`graph.profile\(\)\` 优化，目标是使解析器在原始吞吐量和能效上超过 simdjson，但目前尚未提供基准数据。对小文档而言 GPU 开销可能抵消收益，真正优势需要在大文件或批量处理且结果留在 GPU 上时体现。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 上的 JSON 解析面临引号、嵌套等串行依赖，通常需要先通过并行前缀和（prefix sum）等方法打破这些依赖。已有相关工作包括面向 GPU 的 cuJSON（AutomataLab，ASPLOS 2025 论文，开源）和基于 CPU SIMD 的 simdjson；StringZilla v6 也提供了 NVIDIA、AMD、Apple 的 GPU 后端。本算法将并行扫描与前缀和应用于状态机/单子，属于该路线下的新实现。

**「影响」** 对于在 GPU 上处理大批量 JSON 数据的开发者，该算法可能提供吞吐量和能效优势，但在作者提供涵盖数据传输的实测基准前，难以判断其相对 simdjson 或 cuJSON 的实际收益。

**「社区讨论」** 评论普遍认为并行前缀和讲解清晰，但强调这不是新方向：cuJSON（ASPLOS）和 StringZilla v6 已有 GPU/SIMD 后端；也有用户提醒小文档开销、数据传输和结果是否留在 GPU 是评估关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/azFfo0TFqEiImg_t">JSON Huang : как последовательные зависимости... | Дзен</a></li>
<li><a href="https://github.com/ashkanvg/cuJSON">GitHub - ashkanvg/ cuJSON : Parsing Large JSON Files in GPU</a></li>
<li><a href="https://deepwiki.com/simdjson/simdjson">simdjson / simdjson | DeepWiki</a></li>

</ul>
</details>

**标签**: `#GPU`, `#JSON`, `#parsing`, `#performance`, `#data processing`

---

<a id="item-tech-news-6"></a>
### [英伟达 AI 芯片占全球 EUV 产能 6–9%，2023 年仅 1%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

根据 Epoch AI 的数据洞察，英伟达 AI 芯片目前消耗全球极紫外光刻（EUV）产能的 6–9%，而 2023 年这一比例仅为 1%。这一变化反映了 AI 基础设施需求的爆炸式增长。EUV 光刻设备主要由一家荷兰公司供应，是先进制程芯片制造的关键设备。该比例上升意味着 AI 硬件供应链对 EUV 产能的集中度正在快速提高，可能带来供应瓶颈。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外（EUV）光刻是制造先进逻辑芯片和高带宽内存（HBM）的关键步骤，目前全球仅有荷兰 ASML 一家公司供应 EUV 光刻机。Nvidia 的 AI 加速器主要依赖台积电等代工厂的先进制程，而这些制程需要使用 EUV 光刻；因此 EUV 产能占比变化直接反映 AI 芯片需求的增长与供应链压力。

**「对 AI 芯片供应的影响」** 对依赖 Nvidia AI 芯片的数据中心运营商和 AI 模型开发者而言，该占比从 1% 升至 6–9% 意味着供应瓶颈风险向 EUV 上游集中，氦气供应等 EUV 相关环节的扰动可能更快传导至 GPU 交付。

**「社区讨论」** 社区评论关注 EUV 产能集中于单一荷兰供应商的脆弱性，并讨论 HBM 制造占 EUV 产能约 50% 且主要服务 AI 数据中心，可能加剧硬件创新的不对称性；也有评论质疑其余 91% 产能的具体去向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://market-pulse.co/article/6403/nvidia-and-tsmc-face-hidden-helium-supply-risk-in-geopolitical-tinderbox">Nvidia and TSMC Face Hidden Helium Supply Risk in... | MarketPulse</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#EUV lithography`, `#AI chips`, `#semiconductor manufacturing`, `#supply chain`

---

<a id="item-tech-news-7"></a>
### [40C3 活动页上线，提供直播与日程](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

第 40 届混沌通信大会（40C3）的活动页已上线，提供实时直播链接和日程安排，方便远程参与。该大会是关注安全、硬件和软件的重要技术会议，本次页面集中展示相关演讲。社区分享的官方直播入口为 streaming.media.ccc.de/40c3/。不过有与会者认为，近年来值得关注的演讲选择有所减少。

hackernews · sebastian\_z · 12月27日 15:05 · [社区讨论](https://news.ycombinator.com/item?id=51074580)

**「背景：混沌通信大会」** 混沌计算机俱乐部（CCC）每年举办混沌通信大会，这是欧洲规模最大的黑客聚会，2016 年曾预计有 11000 人参加。第 40 届混沌通信大会（40C3）于 2026 年 12 月 27 日至 30 日在汉堡举行，由 CCC 和志愿者组织，主题涵盖技术、社会与乌托邦，会场设在汉堡展览中心。该大会固定在圣诞节与新年之间举办。

**「影响」** 无法到场的开发者与安全研究人员可通过 streaming.media.ccc.de/40c3/ 实时观看演讲，无需依赖现场参会。

**「社区讨论」** 评论区中，有人请求 NewPipe 开发团队改进 CCC 视频发现方式，目前视频列表顺序随机。另有用户分享直播链接，并感叹近年演讲选择变少，列出《Routing ohne CPU》《Fuzzing is not dead》《Formal verification in Lean》等期待演讲。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Computer_Club">Chaos Computer Club - Wikipedia</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/">40 th Chaos Communication Congress Infos</a></li>
<li><a href="https://www.bertrams-media.com/insights/tech-events/40c3-40th-chaos-communication-congress-2026">40C3: 40 th Chaos Communication Congress | bertrams-media</a></li>

</ul>
</details>

**标签**: `#conference`, `#security`, `#hardware`, `#open-source`, `#software-engineering`

---

<a id="item-tech-news-8"></a>
### [AI 债务保险成本飙升至创纪录水平](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

根据《金融时报》报道，AI 相关债务的信用违约互换（CDS）成本已飙升至创纪录水平。Hacker News 讨论中，有评论者指出 CoreWeave 的 CDS 约为 1400 个基点，远高于 2008 年金融危机期间银行 CDS 约 400 个基点的峰值。这一水平表明市场对 AI 基础设施公司债务违约风险的担忧急剧上升，投资者要求更高的风险溢价。飙升集中在高杠杆扩张的算力提供商，引发对 AI 行业财务可持续性的疑虑。

hackernews · cs702 · 12月27日 19:28 · [社区讨论](https://news.ycombinator.com/item?id=51077249)

**「背景：CDS 与 AI 债务」** 信用违约互换（CDS）是一种类似保险的金融衍生品，投资者用它来对冲债务违约风险，其价格以基点报价，数值越高表示市场认为违约风险越大。近年来，AI 基础设施公司（如 CoreWeave）通过大量举债来建设数据中心和采购 GPU，形成了规模可观的“AI 债务”。因此，CDS 成本上升表明市场对这类 AI 相关债务的信用风险定价正在提高，呼应了社区中提到的 CoreWeave CDS 高约 1400 个基点的情况。

**「影响」** 对于 AI 基础设施借款方及其贷款人，创纪录的 CDS 水平意味着违约风险感知显著上升，可能推高未来融资成本并收紧融资条件。

**「社区讨论」** Hacker News 评论者强调 CoreWeave 的 CDS 接近 1400 个基点，远超金融危机期间银行约 400 个基点的峰值，并争论这反映真实困境还是对冲行为。部分评论还提到与 AI 无关的保险变化（如网络风险除外条款）以及对 AI 行业敞口的普遍不安。

**标签**: `#AI`, `#credit default swaps`, `#CoreWeave`, `#technology finance`, `#risk`

---

<a id="item-tech-news-9"></a>
### [Simon Willison 分享 Armin Ronacher 对代理工程与开源未来的年终反思](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

2026 年 12 月 27 日，Simon Willison 在其博客中推荐了 Armin Ronacher 的年终文章《Endings and Beginnings》，该文回顾了代理工程（agentic engineering）的现状并指出下一步需要关注的问题。Ronacher 担心许多经验丰富的开发者选择退出这场对话，而他们的声音恰恰是引导技术发展方向所必需的。他指出，开源和自由软件社区过去争取自由软件许可的斗争已经取得胜利，但现在必须面对大语言模型在开放信息上训练、后来者却被关在门外的局面。Ronacher 认为这些变化既带来风险，也与社区最初追求的价值观有契合之处，并呼吁那些选择退出的人重新参与讨论。Willison 赞同这一担忧，并强调这些经验丰富者的声音对引导大家走向正确方向最为重要。

rss · Simon Willison · 12月27日 11:54

**「背景」** Armin Ronacher 是 Flask 和 Jinja 的创建者，也是 Earendil 的创始人，其写作基于他大规模运行开源编码代理 Pi 的日常经验（tool-1-2, tool-1-3）。他这篇年终回顾讨论的是“智能体工程”（agentic engineering），即由基于大语言模型的编码代理承担软件开发任务，并关注这一变化对 Python、Rust、JavaScript 社区和开源价值观带来的压力（tool-1-1）。

**「影响」** 对开源社区而言，这一变化可能导致劳动力结构重构与训练数据开放但后续封闭的不对称局面，尤其影响 Python、Rust 和 JavaScript 等生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>
<li><a href="https://www.tmfnk.com/see/videos/state-of-agentic-coding-6-armin-ronacher-ben-vinegar/">State of Agentic Coding #6 with Armin Ronacher and Ben Vinegar</a></li>
<li><a href="https://www.vibeleaderboard.ai/vibe/armin-ronacher">Armin Ronacher | VibeLeaderboard</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#open source`, `#AI`, `#software engineering`, `#technology commentary`

---

<a id="item-tech-news-10"></a>
### [Antigravity 开放云端部署，所有用户可发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 的 Antigravity 现已允许所有用户直接通过聊天界面将应用部署到 Google Cloud，无需在本地配置云工具。用户在对话中描述应用后，系统会自动配置 Cloud Run、Firestore 和 Google 登录，并生成可分享的 HTTPS 链接。符合条件的 Google AI Pro 或 Ultra 个人账号无需绑定信用卡，最多可免费部署 10 个线上应用。

telegram · zaihuapd · 12月27日 03:00

**「背景」** Antigravity 是 Google DeepMind 的智能体运行框架，让 Gemini 4 等模型能自动探索项目、编辑文件、运行命令并在浏览器中检查结果。此前其云端远程代理（Remote Agents）等生产系统已在 Gemini 4 模型中推出，本次更新将云端部署能力直接开放给所有用户。

**「影响」** 符合条件的 Google AI Pro/Ultra 用户现在可以免绑信用卡、从聊天界面直接免费部署最多 10 个线上应用，省去本地云工具配置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sobasically.ai/stories/google-details-antigravity-orchestrator-and-multi-agent-swarm/">Google details Antigravity Orchestrator and multi-agent swarm...</a></li>
<li><a href="https://neurohive.io/en/guides/google-antigravity-guide/">Google Antigravity Tutorial: How to Use It and What It Costs</a></li>

</ul>
</details>

**标签**: `#Antigravity`, `#Google Cloud`, `#AI deployment`, `#Cloud Run`, `#AI coding tools`

---

<a id="item-tech-news-11"></a>
### [DeepMind 为 Gemini 部署密码分析防护](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布已开始为最新 Gemini 模型 Carbon 和 Neon 部署密码分析防护，并更新生成式 AI 禁止使用政策，禁止用模型削弱广泛使用的加密方案。该公司预计防护仅影响极少数特定请求。开发者仍可将 Gemini 用于代码迁移到后量子加密、安全审查、教学与数学证明生成。此前美国机构于 12 月 2 日呼吁加快向后量子加密迁移。DeepMind 承认防护可能误拒，正在改进以减少误报。

telegram · zaihuapd · 12月27日 16:20

**「背景」** 密码分析防护是一种模型安全机制，用于识别并拦截可能帮助攻击弱化加密算法的请求。该措施与后量子密码迁移背景相关：现有公钥加密可能被未来量子计算机破解。

**「影响」** 对受影响的用户而言，使用 Gemini 进行后量子加密迁移、安全审查和教学等合法任务不应受到实质限制，但极少数边缘请求可能被误拒。

**标签**: `#AI safety`, `#cryptography`, `#Gemini`, `#post-quantum`, `#policy`

---

<a id="item-tech-news-12"></a>
### [日本 12 月 27 日起放宽无驾驶座自动驾驶车标准](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 7.0/10

日本国土交通省 12 月 25 日宣布修订车辆安全标准，自 12 月 27 日起，对不设驾驶座的自动驾驶车免除方向盘、踏板和后视镜等要求。豁免仅限手动驾驶速度不超过每小时 6 公里的车辆；碰撞乘员保护标准的豁免只适用于无驾驶座货车，乘用车和巴士仍须达标。修订引入联合国 3 级、4 级自动驾驶国际标准，要求安全性不低于具备能力且谨慎的人类驾驶员。新型车从 2027 年 1 月 30 日起适用，继续生产车型从 2028 年 9 月 1 日起适用。

telegram · zaihuapd · 12月28日 02:34

**「背景」** 日本车辆安全标准由国土交通省依据《道路运送车辆法》制定，传统上默认车辆配备人类驾驶员，因此将方向盘、踏板和后视镜等列为强制装置。联合国世界车辆法规协调论坛（WP.29）近年来制定了 3 级和 4 级自动驾驶的国际安全标准，可替代部分基于人类驾驶的装置要求。

**「影响」** 从 12 月 27 日起，无驾驶座且手动驾驶速度不超过 6 km/h 的自动驾驶货车可以省略方向盘、踏板和后视镜并通过车辆安全认证，为低速无人送货等场景提供合规路径；乘用车和巴士仍须满足乘员碰撞保护标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mlit.go.jp/pubcom/02/kekka/pubcomk111_.html">mlit.go.jp/pubcom/02/kekka/pubcomk111_.html</a></li>
<li><a href="https://paperzz.com/doc/6332727/%E9%81%93%E8%B7%AF%E9%81%8B%E9%80%81%E8%BB%8A%E4%B8%A1%E3%81%AE%E4%BF%9D%E5%AE%89%E5%9F%BA%E6%BA%96%E3%81%AE%E7%B4%B0%E7%9B%AE%E3%82%92%E5%AE%9A%E3%82%81%E3%82%8B%E5%91%8A%E7%A4%BA">道路 运 送 车 両 の保 安 基 准 の细目を定める告示</a></li>

</ul>
</details>

**标签**: `#autonomous-vehicles`, `#regulation`, `#vehicle-safety`, `#Japan`, `#policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普拒绝签署芯片出口管制法案但未否决，法案将于 2027 年 1 月 1 日自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 10.0/10

美国总统特朗普拒绝签署《2026 年出口管制现代化法案》但未行使否决权，该法案将于 2027 年 1 月 1 日自动生效。法案将英伟达 Blackwell 级 AI 芯片对华出口禁令、远程算力租赁许可和模型蒸馏限制写入联邦法律。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依赖商务部行政规则，总统有较大裁量权；新法案将具体芯片性能门槛写入法律，未来放松管制需经国会修法。

**「影响」** 英伟达等美国芯片商将无法向中国出口顶级 AI 芯片，三星电子和 SK 海力士在华工厂虽获豁免但仍需每年申请设备许可。

**标签**: `#semiconductor export controls`, `#US-China trade`, `#AI chips`, `#Nvidia`, `#trade policy`

---

<a id="item-finance-news-2"></a>
### [前 11 个月中国工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，利润总额达 7.45 万亿元人民币；其中电子设备制造商利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局称，电子设备利润翻倍主要由人工智能相关设备需求拉动，但 11 月单月工业企业利润同比增速回落至 4.9%。

**标签**: `#industrial profits`, `#China economy`, `#electronics`, `#AI demand`, `#economic data`

---