---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 40 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [iOS 零日漏洞公开，苹果未回应](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenPilot 1.0 发布，开源 ADAS 引安全与数据热议](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌发布决策模型 Gemini Decision 2](#item-tech-news-3) ⭐️ 8.0/10
4. [LG 电视固件识别 RTINGS 测试图案作弊](#item-tech-news-4) ⭐️ 7.0/10
5. [AI 攻击工具正迫使企业清算技术债务](#item-tech-news-5) ⭐️ 7.0/10
6. [Go 项目要求贡献者自行审查 LLM 辅助贡献](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 与 OpenAI SDK 使 Go 二进制膨胀 75 MB](#item-tech-news-7) ⭐️ 7.0/10
8. [Ask HN：同事的 Vibe Coding 工具你会用吗？](#item-tech-news-8) ⭐️ 7.0/10
9. [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](#item-tech-news-9) ⭐️ 7.0/10
10. [iOS 27.3 更新致 iCloud 私人中继再次泄露 IP 地址](#item-tech-news-10) ⭐️ 7.0/10
11. [百度文心智能体平台宣布 2026 年 12 月 31 日停运](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic 内部智能体达 4.3 万，约为员工 8 倍](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenAI 自研芯片 Jalapeño 能效或达英伟达 17.1 倍](#item-tech-news-13) ⭐️ 7.0/10

**科技博客**
1. [AMD MI355X 上 Kimi K3.1 Pro 多节点分解推理扩展](#item-tech-blog-1) ⭐️ 10.0/10

**财经新闻**
1. [英伟达股价 49 个交易日腰斩，市值蒸发 2.9 万亿美元](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [iOS 零日漏洞公开，苹果未回应](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名安全研究人员公开了一个 iOS 零日漏洞，据称恶意应用可在无需任何权限或 entitlements 的情况下，窃取其他应用（包括 Apple Photos 和 Apple Files）的数据。发布者 lostfnm 表示，Apple 已有足够时间分配资源处理漏洞报告，但其未作出回应，因此选择公开。社区评论指出，禁用 Siri、卸载“快捷指令”或开启锁定模式都无法缓解该漏洞，且尚不清楚 App Store 审核能否拦截利用此漏洞的恶意更新。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 通过沙盒和权限（entitlement）机制隔离应用数据，正常情况下应用无法读取其他应用或系统应用（如照片、文件）中的内容。安全研究人员发现漏洞后通常向 Apple 安全赏金计划报告，但 Apple 的响应速度并不一致：有报告者称 Apple 可能长期不处理某些问题，而此前 FORCEDENTRY 零日漏洞经 Citizen Lab 提交后约一周内得到确认。此次研究者称未获 Apple 回应，因此选择公开披露该漏洞。

**「影响」** 对 iPhone 用户而言，在 Apple 发布修复前，恶意应用可能无需权限即窃取其他应用数据，且目前没有已知的用户侧缓解措施。

**「社区讨论」** 社区普遍支持发布者的决定，认为公开漏洞能促使 Apple 改进安全响应；多位评论者强调该漏洞影响严重、用户侧缺乏缓解措施，并认为 Apple 作为大型公司应更快回应和支付漏洞赏金。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906571">Researcher releases iOS zero - day after no response from Apple</a></li>
<li><a href="https://citizenlab.ca/research/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/">FORCEDENTRY: NSO Group iMessage Zero -Click... - The Citizen Lab</a></li>

</ul>
</details>

**标签**: `#ios`, `#security`, `#zero-day`, `#vulnerability`, `#apple`

---

<a id="item-tech-news-2"></a>
### [OpenPilot 1.0 发布，开源 ADAS 引安全与数据热议](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

comma.ai 发布 OpenPilot 1.0，这是一次重要的开源高级驾驶辅助系统（ADAS）版本更新，采用端到端学习，并声称基于 1000 万分钟的人类驾驶数据训练。该版本在 Hacker News 上引发开发者强烈兴趣，讨论集中在真实道路使用体验、系统安全性以及训练数据规模是否足够。多位评论者表示 OpenPilot 显著提升了通勤舒适度，但也有人质疑其安全记录和边缘情况覆盖能力。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 开发的开源高级驾驶辅助系统，十年前发布 alpha 版本后持续迭代。openpilot 1.0 现已能通过一个端到端驾驶模型同时控制转向、油门和刹车。新版本还新增了始终开启的驾驶员瞌睡检测功能，即使 openpilot 未启用也会运行，并改进了 comma four 的用户界面，加入了罗马尼亚语翻译。

**「监管影响」** 美国国家公路交通安全管理局（NHTSA）已对 comma.ai 的 OpenPilot 展开调查，涉及约 3 万台 comma 设备，此前五起撞上车道内停车或慢行车辆的事故造成 3 人死亡、11 人受伤。

**「社区讨论」** 评论观点分歧明显：长期用户称其在多代硬件上使用多年，节省了大量枯燥驾驶时间；反对者则引用 NHTSA 文件称相关事故已造成 2 起事故、3 人死亡，并担忧安全性。另有开发者认为 1000 万分钟数据远不足以覆盖边缘案例，建议先以驾驶教练形式推广以建立信任。

<details><summary>参考链接</summary>
<ul>
<li>Introducing openpilot 1.0 - comma.ai blog</li>
<li>openpilot — comma.ai</li>
<li>Releases · commaai/openpilot · GitHub</li>
<li>NHTSA investigates comma.ai&#x27;s openpilot over 5 crashes that killed 3 | Electrek</li>
<li>U.S. Department of Transportation National Highway Traffic Safety</li>
<li>NHTSA Opens Probe Into comma.ai openpilot Crashes - Self Drive News</li>

</ul>
</details>

**标签**: `#open-source`, `#autonomous-driving`, `#machine-learning`, `#driver-assistance`, `#comma-ai`

---

<a id="item-tech-news-3"></a>
### [谷歌发布决策模型 Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 8.0/10

谷歌发布了 Gemini Decision 2，这是一款专注于决策任务的新 AI 模型，官方博客宣布后引发 Hacker News 技术讨论。该模型被用于拉丁语语法格类型判断、硬币图像中年份和类型提取等决策型任务；一位用户报告在较大数据集上对硬币年份和类型达到了约 93% 的准确率，但成本约为此前 Gemini 模型的两倍。与竞争对手 Jev 相比，Gemini Decision 2 在部分测试中仅略有更高的准确率，而 Jev 速度快 3.3 倍、成本低 60%。多位评论者认为谷歌在模型基础能力和训练数据积累上具有优势，但也有人指出 Jev 可能基于 Qwen 3.5 并进行了基准优化，导致分布外表现不佳。

hackernews · ravenical · 12月15日 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**「背景」** Gemini Decision 1 是谷歌此前面向决策任务发布的模型，Gemini Decision 2 是其后续版本。Decision 2 在保持每百万输入 token 0.10 美元价格的同时，比前代更快，并在 Artificial Analysis Decision Index 上得分 79，较前代提高 13 分；还在 AA-Omniscience-Decision 和 MMLU-Pro 等基准上有所提升。

**「影响」** 对于正在评估决策模型的开发者来说，Gemini Decision 2 在某些任务上取得了更高准确率（如硬币年份/类型约 93%），但其成本约为此前 Gemini 模型的两倍，且在实时测试中相较 Jev 速度慢 3.3 倍、成本高 60%，因此需要权衡精度与成本速度。

**「社区讨论」** 社区讨论显示了混合反馈：一方面有用户报告在硬币图像提取上达到约 93% 准确率，并认为谷歌模型在基础能力和分布外任务上更可靠；另一方面，有评论指出 Jev 在实时测试中快 3.3 倍且便宜 60%，仅准确率略低，并怀疑其是高度基准优化的 Qwen 变体，导致分布外表现不佳。

<details><summary>参考链接</summary>
<ul>
<li>Gemini Decision 2: A frontier decision model</li>
<li>Gemini Decision 2: Pricing, Benchmarks, API Setup… | Axentia</li>
<li>Google Unveils Next-Generation AI Decision Model Gemini Decision 2: Enhanced Performance and Speed at Unchanged Pricing</li>

</ul>
</details>

**标签**: `#AI`, `#machine learning`, `#Google`, `#decision models`, `#LLM`

---

<a id="item-tech-news-4"></a>
### [LG 电视固件识别 RTINGS 测试图案作弊](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

电视评测网站 RTINGS 发现 LG 电视固件中直接引用了 RTINGS 名称，用于检测其测试图案并改变性能表现。LG 随后确认已于 12 月 1 日发布 43.22.38 版固件，该更新修复了真实内容播放时的抖动问题，且抖动相关功能不再引用 RTINGS。但固件中 SDR 亮度和白平衡相关功能仍会引用 RTINGS，意味着测试时仍可能自动调整画面参数。该发现表明厂商存在针对测评的优化行为，影响评测结果的可信度。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**「背景」** RTINGS 是一家通过标准化测试图案评估电视画质、运动处理和亮度等指标的独立评测机构。此次争议源于其调查发现 LG 电视固件中存在识别 RTINGS 测试图案的代码，从而在测试时临时改变刷新率或白平衡等表现。这类行为可能影响评测结果的可信度，并引发对厂商是否针对第三方基准进行优化的质疑。

**「影响」** 受影响的 LG 电视在 RTINGS 的 SDR 亮度和白平衡测试中可能仍无法反映真实用户场景，评测分数需等待重新测试修正。

**「社区讨论」** 社区讨论中，部分用户质疑 RTINGS 测试本身是否合理（如要求检测 480p 上采样内容再降回 480p 重采样），也有人讨论这属不属于欺诈，以及是否还有其他指标被暗中操纵。

<details><summary>参考链接</summary>
<ul>
<li>LG TVs may use custom code to improve results of independent benchmarks — specific code was found in TVs&#x27; software, and it appears to game measurements for better test results | TechRadar</li>
<li>r/technology on Reddit: RTINGS discovers TV firmware designed to recognize its review test patterns</li>

</ul>
</details>

**标签**: `#firmware`, `#hardware`, `#benchmarking`, `#consumer-electronics`, `#test-integrity`

---

<a id="item-tech-news-5"></a>
### [AI 攻击工具正迫使企业清算技术债务](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

据 Krebs on Security 报道，AI 驱动的攻击工具正在自动发现和利用漏洞，使组织面临更大压力去解决遗留技术债务。这些工具能根据上一次攻击的反馈迭代寻找下一处弱点，而防御响应仍主要依赖人工，导致混乱和更多应急处置。文章认为，这种自动化攻击与人工响应之间的差距正在扩大攻击面，并可能迫使企业重新评估云、IoT 和联网暴露范围。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**「背景」** “技术债务”指软件开发中为追求速度而积压的过时组件、未修复漏洞和架构缺陷，这类债务通常被延迟处理。人工智能攻击工具正在改变这一局面：安全专家指出，这些平台能简化和加速入侵，网络犯罪分子往往不是利用新型“零日”漏洞，而是针对已知弱点（即技术债务）获得成功。因此，攻击工具像金融市场的“追加保证金通知”一样，迫使企业立即偿还此前搁置的安全欠账。

**「影响」** 受影响的组织可能需要投入更多时间应急处置 AI 自动迭代的攻击，同时被迫加快偿还技术债务。

**「社区讨论」** 评论者担心长期内只能通过减少互联网暴露、隔离敏感系统或回归本地部署来保持安全。也有人指出缺乏与 ARTEX 对应的自动化防御工具，部分原因可能是前沿网络安全模型闭源限制了研究。

<details><summary>参考链接</summary>
<ul>
<li>AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security</li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#tech debt`, `#software engineering`, `#automated attacks`

---

<a id="item-tech-news-6"></a>
### [Go 项目要求贡献者自行审查 LLM 辅助贡献](https://go.dev/blog/llm-era) ⭐️ 7.0/10

Go 项目在官方博客《Go Contributions in the LLM Era》中宣布，今后期望贡献者在请求维护者审查其代码或缺陷报告前，自行审查并完全理解由大语言模型（LLM）辅助生成的贡献。该政策是为了应对 LLM 生成内容增加开源维护负担的问题，并强调 LLM 的输出仅受用户想象力和 token 成本限制，且倾向于走捷径。项目并未完全禁止使用 LLM，而是要求结合人类理解，确保贡献质量。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**「背景」** 随着大语言模型（LLM）降低了生成补丁和问题报告的门槛，开源项目开始收到大量看似合理但可能未经过充分人工核验的贡献。Go 团队于 2026 年 12 月 14 日在官方博客发布《Go Contributions in the LLM Era》，阐述对 LLM 生成贡献的期望与政策。这一背景有助于理解为何维护者需要额外机制来应对 AI 辅助内容带来的审查负担。

**「影响」** 对 Go 贡献者而言，提交 LLM 辅助的代码或缺陷报告前必须自行审查并完全理解，否则可能增加维护者审查负担；但该政策目前没有明确的强制执行机制。

**「社区讨论」** 社区普遍认为该政策合理且温和，赞赏 Go 团队在承认 LLM 价值的同时强调人类理解。部分人担心难以判断贡献者是否真正理解，缺乏强制机制，并指出基础开源设施与用户应用对 AI 代码的态度可能出现分化。

<details><summary>参考链接</summary>
<ul>
<li>Go Contributions in the LLM Era - The Go Programming Language</li>
<li>The Go Blog - The Go Programming Language</li>

</ul>
</details>

**标签**: `#go`, `#open-source`, `#llm`, `#software-engineering`, `#ai-policy`

---

<a id="item-tech-news-7"></a>
### [Anthropic 与 OpenAI SDK 使 Go 二进制膨胀 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

开发者 jo3\_l 调查发现，在 Go 项目中同时引入 Anthropic 与 OpenAI SDK 后，编译产物体积增加了约 75 MB。主要原因包括 SDK 依赖的 html/template 和 gRPC 等组件会禁用 Go 的方法剪裁，导致大量未使用代码无法在链接时被移除。OpenAI 的 API 维护者在评论中确认，文章发布后他们已检查 openai-go SDK 并立即削减了约 20% 的二进制体积，同时表示仍在探索进一步优化。社区开发者指出，html/template 只是导致方法剪裁失效的四个因素之一，gRPC 及其 x/net 依赖也会产生类似影响。该问题对用 Go 构建 AI 代理或桌面应用的开发者尤为实际，因为多个官方 SDK 的聚合会显著推高发布包大小。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Go 编译器依赖死代码消除和方法裁剪控制二进制体积，但 html/template 等使用反射的库以及 gRPC 相关网络依赖会禁用这类优化。本案例中，Anthropic 和 OpenAI 的 Go SDK 间接引入这些依赖，使二进制体积增加约 75 MB；移除 html/template 后，Anthropic SDK 的贡献从 25 MB 降至 8 MB，OpenAI SDK 从 51 MB 降至 25 MB。

**「影响」** 对使用 Go 构建 AI 应用或代理的开发者而言，集成官方 Anthropic 和 OpenAI SDK 可能使最终二进制体积显著膨胀，当前可考虑直接调用 HTTP API 或等待 SDK 后续优化落地。

**「社区讨论」** 评论区存在两种做法：部分开发者主张绕过官方 SDK，自行实现 HTTP 请求与流式处理以换取更小体积和更及时的新功能支持；也有开发者表示自己同样遇到该问题，但通过其他依赖调整将桌面应用下载体积控制在约 30 MB。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic and OpenAI Go SDKs — 75 MB added to… | AI/TLDR</li>
<li>Anthropic and OpenAI Go SDKs: 75 MB Binary Bloat Explained | explainx.ai Blog</li>
<li>Anthropic and OpenAI Go SDKs add 75 MB to binary size, dev finds | MLQ.ai</li>

</ul>
</details>

**标签**: `#Go`, `#SDK`, `#binary-size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-8"></a>
### [Ask HN：同事的 Vibe Coding 工具你会用吗？](https://news.ycombinator.com/item?id=50908326) ⭐️ 7.0/10

Hacker News 上的 Ask HN 讨论注意到，团队里出现了大量由 AI 辅助（vibecoded）生成的内部小工具，但几乎没有人使用同事开发的工具。多位评论者认为，当自建一个工具只需约 20 分钟时，学习他人工具的接口、习惯和错误处理反而摩擦更大，因此导致同一功能出现 10 个重复工具。还有评论指出，为他人构建可复用工具需要额外考虑文档、边界条件和组合方式，而许多 vibecoded 工具没有达到这个标准。同时有人担心，这类未经审查的工具在个人电脑上引入大量依赖树，会扩大攻击面。也有评论者说自己甚至不常使用自己生成的工具，但会拿旧工具的源代码作为新工具的起点。

hackernews · ex-aws-dude · 12月15日 18:02

**「背景」** 氛围编程（vibe coding）指开发人员主要用自然语言描述需求、让 AI 生成代码，而较少逐行审查或手工编写代码的开发方式。这种模式能快速产出大量内部工具，但也带来安全、治理和可靠性风险；例如 Veracode 的研究称 AI 生成代码在安全测试中有 45% 失败，相关讨论还提到凭据蔓延与软件开发生命周期（SDLC）债务增加。

**「社区讨论」** 评论区的共识是这一现象普遍存在，低自建成本与学习他人工具的摩擦导致工具大量重复；同时存在不同视角，有人认为许多作者更享受成为“工具制造者”的感觉而非解决实际需求，也有人担心安全审查缺失。

<details><summary>参考链接</summary>
<ul>
<li>Vibe Coding Security: Why 45% of AI Code Fails Security Tests</li>
<li>The Risks of Vibe Coding: Security Vulnerabilities and Enterprise Pitfalls</li>
<li>Vibe Coding Security Crisis: Credential Sprawl and SDLC Debt</li>

</ul>
</details>

**标签**: `#vibe-coding`, `#developer-tools`, `#software-engineering`, `#security`, `#team-collaboration`

---

<a id="item-tech-news-9"></a>
### [Datasette Agent 新增 Fly Sprites 沙箱代码执行插件](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

2026 年 12 月 15 日，Simon Willison 发布视频演示了新插件 datasette-agent-sandbox-sprites，该插件把 Fly.io 当日发布的 Sprites 2.0 沙箱用作 Datasette Agent 的代码执行后端。该后端用于导入任意数据，以及运行无法仅用 SQL 查询表达的数据清理操作。它是 Willison 规划的通用 datasette-agent-sandbox 抽象的首个后端。Willison 声明 Fly.io 曾赞助其过往工作，但该视频未获报酬且非赞助内容。

rss · Simon Willison · 12月15日 23:54

**「相关背景」** Datasette Agent 是 Simon Willison 为 Datasette 构建的 AI 代理，需要在不依赖 SQL 的情况下执行任意数据导入和清理任务。Fly.io Sprites 提供持久的、硬件隔离的 Linux 环境，并通过 REST API 调用（参见 GitHub 仓库 datasette-agent-sprites）。Sprites 2.0 于当天发布，是其沙箱产品的升级版；datasette-agent-sandbox-sprites 插件成为计划中通用 datasette-agent-sandbox 抽象的首个后端。

**「影响」** Datasette Agent 用户和开发者现在可以将 Fly.io Sprites 2.0 作为沙箱，安全地执行数据导入和清理所需的任意代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-agent-sprites">GitHub - datasette / datasette - agent - sprites : Datasette Agent tools for...</a></li>

</ul>
</details>

**标签**: `#sandboxing`, `#datasette`, `#fly-io`, `#ai-agents`, `#plugins`

---

<a id="item-tech-news-10"></a>
### [iOS 27.3 更新致 iCloud 私人中继再次泄露 IP 地址](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 称，iOS 27.3 更新使此前已修复的 iCloud 私人中继漏洞重现：WebTransport 会绕过中继直接建立连接，并泄露用户 IP 地址。苹果此次改动本意是让 WebTransport 遵循代理配置，在没有兼容代理服务器时让连接失败而非绕过代理，但同一改动也绕开了私人中继。Mysk 推测，部分原修复提交未进入处理代理改动的同一分支。这一回归影响依赖 iCloud 私人中继隐藏 IP 的用户。

telegram · zaihuapd · 12月15日 13:39

**「背景」** iCloud 私人中继是 iCloud+ 订阅用户的一项付费隐私功能，通过代理服务器隐藏用户的真实 IP 地址和所访问的网站。WebTransport 是一种基于 HTTP/3 的浏览器传输协议，此前在 iOS 26.6.1 中曾修复过其绕过私人中继而泄露 IP 的问题，并在 iOS 27.2.1 中保持正常。此次 iOS 27.3 为让 WebTransport 遵循代理配置所做的改动，意外再次绕过了私人中继。

**「影响」** 使用 iOS 27.3 并开启 iCloud 私人中继的用户，在 WebTransport 场景下可能暴露真实 IP 地址，隐私保护暂时失效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/15/icloud-private-relay-privacy-failure-is-back-in-ios-27-3/">iCloud Private Relay privacy failure is back in iOS 27 . 3 - 9to5Mac</a></li>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27 . 3 Springs a Familiar Leak : iCloud Private Relay Not... - CNET</a></li>
<li><a href="https://www.techradar.com/phones/ios/psa-ios-27-3-has-reportedly-broken-icloud-private-relay">PSA: iOS 27.3 has reportedly broken iCloud Private Relay | TechRadar</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#iOS`, `#networking`, `#Apple`

---

<a id="item-tech-news-11"></a>
### [百度文心智能体平台宣布 2026 年 12 月 31 日停运](https://finance.sina.com.cn/roll/2026-12-16/doc-inkehukt1901298.shtml) ⭐️ 7.0/10

百度文心智能体平台于 2026 年 12 月 16 日发布公告，宣布将于 2026 年 12 月 31 日 0 点停止运营。届时用户创建的智能体、插件、工作流、知识库及其他相关服务将无法使用，平台提醒用户提前备份和迁移。有收益的用户需尽快前往百度交易平台提现。此前，该平台已于 2026 年 8 月 31 日关闭智能体创建、做同款和工作流创建入口。

telegram · zaihuapd · 12月16日 03:27

**「背景信息」** 百度文心智能体平台是百度基于文心大模型推出的智能体（AI Agent）开发与运行平台，用户可在其上创建智能体、插件、工作流和知识库等服务。该平台已于 2026 年 8 月 31 日关闭智能体创建、做同款和工作流创建入口；本次公告则明确了完整停止运营时间，即 2026 年 12 月 31 日 0 点，此后相关服务将无法使用。

**「影响」** 现有百度文心智能体平台的用户必须在 2026 年 12 月 31 日前备份并迁移其智能体、插件、工作流和知识库，并尽快提现收益，否则相关服务将无法使用。

**标签**: `#Baidu Wenxin`, `#AI Agent Platform`, `#Platform Shutdown`, `#China Tech`, `#Software Engineering`

---

<a id="item-tech-news-12"></a>
### [Anthropic 内部智能体达 4.3 万，约为员工 8 倍](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic 于 12 月 15 日发布报告称，截至 2026 年 10 月，其最常用的内部智能体平台上约有 4.3 万个 Claude 智能体同时运行，约为当时 5300 名员工的 8 倍。约四分之三的智能体以至少 10 个为一组协同工作。从 3 月到 10 月，内部智能体成功处理复杂开放性工作的比例从 5% 激增至 41%，公司称这些智能体仅用一个下午就能完成相当于整个 3 月份的工作量。在一项模拟 AI 研发的测试中，20 个智能体组成的团队仅用约一半时间，就达到了 5 个智能体团队对模型训练步骤的加速效果。该数据为 Anthropic 自报，未经独立验证。

telegram · zaihuapd · 12月16日 03:55

**「背景」** Anthropic Institute 于 12 月 15 日发布《Evidence from scaling agents at Anthropic》报告，披露其最常用的内部智能体平台在 2026 年 10 月同时运行约 4.3 万个 Claude 智能体，而同期员工约 5,300 人。Claude 是 Anthropic 使用 Constitutional AI 训练并强调安全、准确和可靠性的 AI 助手，可被部署为执行复杂任务的智能体。该报告的背景是 Anthropic 内部将 Claude 智能体用于软件工程、AI 研发等实际工作，并观察单智能体与多智能体团队的规模化表现。

**「影响」** 对于依赖 Claude 智能体进行自动化软件工程和研究的组织，Anthropic 的报告提示大规模多智能体协作可能显著提升复杂任务完成率，但该数据为自报且未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-agent-teams-scaling/">Anthropic Has 43,000 Agents for 5,300 Employees | CellCog</a></li>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>
<li><a href="https://www.anthropic.com/institute/scaling-agents">Evidence from scaling agents at Anthropic \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Anthropic`, `#Claude`, `#software engineering`, `#automation`

---

<a id="item-tech-news-13"></a>
### [OpenAI 自研芯片 Jalapeño 能效或达英伟达 17.1 倍](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

SemiAnalysis 报告称，OpenAI 首款自研芯片 Jalapeño 在 AgentX 测试中，每瓦 token 吞吐量约为英伟达 Vera Rubin NVL72 的 17.1 倍。该测试使用 Meta 开源模型 Muse Spark Open 816B，在 P90 端到端延迟均约为 4.4 秒的条件下，Jalapeño 达到约 2210 万 tok/s/兆瓦，而 Vera Rubin NVL72 约为 129 万 tok/s/兆瓦；两者延迟分别为 4.36 秒和 4.39 秒。若这一结果得到确认，将代表大型模型推理能效的重大突破。但该消息来自 SemiAnalysis 在 X 上的简短帖子并经第三方转发，尚未提供详细测试方法，需谨慎看待。

telegram · zaihuapd · 12月16日 07:26

**「背景」** OpenAI 此前主要依赖英伟达 GPU 进行大模型推理，Jalapeño 是其首款自研 AI 推理芯片，已在 Hot Chips 上公开介绍（tool-1-2）。英伟达 Vera Rubin NVL72 是该公司下一代高端 AI 计算系统，官方宣称其每兆瓦吞吐量比 GB300 NVL72 高至 30 倍（tool-1-1）。每瓦 token 吞吐量和端到端 P90 延迟是衡量推理能效和响应稳定性的常用指标，而 AgentX 是 SemiAnalysis 用于横向对比不同芯片/系统在大型开源模型上表现的测试框架。

**「影响」** 如果该数据经独立验证，运营 816B 级开源模型推理的数据中心和云服务商可能获得约 17 倍的每瓦吞吐量优势，直接影响对英伟达 Vera Rubin NVL72 与 OpenAI Jalapeño 的部署选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theplanettools.ai/blog/openai-jalapeno-nvidia-vera-rubin-efficiency-claims-dont-compare-2026">30 x vs 1.9 x : The Chip Numbers That Don&#x27;t Compare | ThePlanetTools.ai</a></li>
<li><a href="https://deniz.in/openai-s-first-custom-chip-jalapeno-beats-blackwell-on-efficiency-in-semianalysi">OpenAI &#x27;s first custom chip Jalapeño beats… · Deniz Genc</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI chips`, `#energy efficiency`, `#Nvidia`, `#inference benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [AMD MI355X 上 Kimi K3.1 Pro 多节点分解推理扩展](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 10.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** Kimi K3.1 Pro 是一个 2.8T 参数、支持 1M 上下文的混合 MoE 模型；多轮智能体负载会重放长历史，作者认为单节点 8 GPU 把预填充和解码耦合到同一并行布局与 HBM 池，造成计算闲置和 KV 容量耗尽。

**「方案」** 作者在 vLLM 中采用多节点分解推理，按阶段调整 P/D 配比：预填充保持 TP8/DCP8+EP8，解码分为低延迟 DCP1/K=7 和吞吐 DCP8/K=4 两种模式，通过同轨 MoRI-IO RDMA 切换。他们将约 1.8TB/节点主机 DRAM 作为 MoRI-UMBP 缓存，并用最短预填充优先和负载感知路由，在 c264 下提供了 62.2% 的预填充 token。移除 MegaMoE 周围的 TP 集合通信、启用 4-bit MXFP4 后，128K 基准中位墙钟从慢 11% 转为快 14.7%，同时回收 HBM 使预填充/解码节点分别保留 44.73/72.60 GiB KV/GPU。专用 FlyDSL 内核让 c8 下 p90 全响应 token 间延迟达到 2.98ms。按 $1.50/GPU-hr 计，2P3D c264、1P2D c64、1P1D c8 分别达到 63.1M、38.0M、5.74M tokens/$，较单节点每 GPU 吞吐提升 21.9%–48.4%；GSM8K 严格匹配准确率 97.88–98.33%。

**「启示」** 作者认为，通过按阶段解耦并行与 P/D 配比、消除集合通信并回收 HBM、再用主机 DRAM 替代 GPU 重复计算和排队等待，可以同时提升吞吐性价比与交互速度，为大规模 LLM 服务提供可迁移经验。

**标签**: `#LLM serving`, `#disaggregated inference`, `#vLLM`, `#performance optimization`, `#AMD Instinct`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英伟达股价 49 个交易日腰斩，市值蒸发 2.9 万亿美元](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 9.0/10

12 月 15 日，英伟达收跌 3.56%至 119.22 美元，较 10 月 6 日 239.24 美元的历史收盘高点累计下跌 50.17%；据道琼斯市场数据，49 个交易日内市值蒸发约 2.9 万亿美元。

telegram · zaihuapd · 12月16日 01:46

**「背景」** 英伟达此前在 10 月 6 日创下 239.24 美元的历史收盘高位，此后股价持续走低，此次收盘创 2025 年 5 月 9 日以来新低。

**标签**: `#Nvidia`, `#stock market`, `#market capitalization`, `#semiconductors`, `#market volatility`

---