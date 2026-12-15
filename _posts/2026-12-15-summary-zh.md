---
layout: default
title: "Horizon Summary: 2026-12-15 (ZH)"
date: 2026-12-15
lang: zh
---

> 从 37 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [GPT-6.3 Astra 在视频和 3D 建模上表现强劲](#item-tech-news-1) ⭐️ 8.0/10
2. [Gemini 智能体免费向四国个人用户推出](#item-tech-news-2) ⭐️ 8.0/10
3. [英伟达暂停对华供应四款合规 AI 芯片](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI 推出语音控制桌面演示 Skydive](#item-tech-news-4) ⭐️ 7.0/10
5. [Oxide 技术评审 RFD 及其对 LLM 代码注释的立场](#item-tech-news-5) ⭐️ 7.0/10
6. [法国财政部信息系统遭未授权访问](#item-tech-news-6) ⭐️ 7.0/10
7. [开发者将 GTA Online 加载时间缩短 70%](#item-tech-news-7) ⭐️ 7.0/10
8. [Sarah Drasner：AI 改变 WebAssembly 成本效益分析](#item-tech-news-8) ⭐️ 7.0/10
9. [欧盟成员国投票支持特斯拉 TAD 辅助驾驶系统推广](#item-tech-news-9) ⭐️ 7.0/10
10. [iOS 27.3 致 iCloud 私人中继再次泄露 IP](#item-tech-news-10) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra 在视频和 3D 建模上表现强劲](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

近日，社区评测和用户反馈显示 GPT-6.3 Astra 在视频生成和 3D 建模方面表现显著提升，据称优于 Fable 5.2、Astra 6.2 和 Claude Opus 5.5 等前代或竞品模型。有用户通过“设计车祸模拟引擎并添加 AI 玩笑、在残骸上倒糖浆”等基准测试对比，认为 Astra 6.3 的表现远超此前饱和的 Fable 5.2。在成本效率上，有从事二战工业设计 3D 建模的用户表示，与 Claude Opus 5.5 相比，同样工作量下 Astra 6.3 仅消耗约 20-30% 的每月 200 美元 token 额度；另有用户称其可在约 3 小时内生成完整视频素材，并在 Persistent Mode 下快速产出演示内容。不过这些均为社区个人测试和轶事，尚无官方基准或全面验证。

hackernews · bigwheels · 12月15日 00:41 · [社区讨论](https://news.ycombinator.com/item?id=50899404)

**「背景」** 此前的 GPT-6.2 Astra 在社区基准测试中表现一般，常被 Opus、Sonnet 等模型击败或与 Neon、Carbon 持平。GPT-6.3 Astra 是 GPT-6.2 Astra 的后续版本，API 模型 ID 为 gpt-6.3-astra，定价与前代相同（每百万 token 输入 8 美元、缓存输入 0.40 美元、输出 40 美元）。已有测试显示其能生成 Blender 与 ThreeJS 中的简单 3D 游戏模型和动画，但尚未达到 Unreal Engine 5.9 的 AAA 级真实角色标准。

**「影响」** 对从事视频生成和 3D 建模的开发者而言，社区实测表明 GPT-6.3 Astra 有望将同类任务的 token 消耗降至原先的 20-30%并大幅缩短制作时间，但这些数据来自个人轶事，尚未经标准化基准验证。

**「社区讨论」** 评论区多位用户分享了个人基准测试和实际项目经验，普遍认为 GPT-6.3 Astra 在视频、3D 建模和代码驱动动画方面较前代及竞品有质的飞跃，尤其是 Persistent Mode 和低成本生成受到肯定；尚未出现明确的反例或批评。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50899404">GPT - 6 . 3 Astra is a beast at video creation and 3 D modeling</a></li>
<li><a href="https://www.youtube.com/watch?v=1am17rLoeIk">Can GPT 6 . 3 Astra Build and Animate AAA Game... - YouTube</a></li>
<li><a href="https://www.funvisiontutorials.com/news/gpt-6-3-astra-tennis-rally-video-reconstruction/">GPT - 6 . 3 Astra reconstructs a tennis rally from a single camera angle</a></li>

</ul>
</details>

**标签**: `#AI`, `#video generation`, `#3D modeling`, `#model benchmarks`, `#GPT`

---

<a id="item-tech-news-2"></a>
### [Gemini 智能体免费向四国个人用户推出](https://gemini.google/overview/agent/) ⭐️ 8.0/10

Google 正在将 Gemini 智能体免费推向美国、加拿大、澳大利亚和韩国的 18 岁以上个人 Google 账户，覆盖移动、网页和桌面端。该智能体会在聊天中主动发送与用户相关的事项提醒，例如附近新开店铺等。在未上线国家访问该链接会看到普通 Gemini 介绍页面。社区讨论指出它目前没有披露第三方集成或 MCP 支持，并选择先面向个人账户而非 Workspace。

hackernews · asdfologist · 12月14日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50893169)

**「背景」** Gemini 是谷歌的 AI 助手，此次推出的 Gemini agent 是一种能在多个应用间主动代用户执行任务的智能体，并与升级后的 Gemini Live 一起提供。该功能正在向部分国家和地区的个人账户免费推出，面向 18 岁及以上用户，覆盖移动端、网页和桌面端。

**「影响」** 因此，上述四国的符合条件个人用户可体验该主动式智能体，而其他地区或 Workspace 用户访问该页面不会获得此功能。

**「社区讨论」** 评论区中，有用户认为其主动建议非常贴合个人关注点，也有人因地区限制只看到普通页面而感到困惑；同时对先面向消费者、缺少第三方集成或 MCP 支持提出质疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/">Google introduces the new proactive Gemini agent</a></li>
<li><a href="https://gemini.google.com/?hl=bn">Google Gemini</a></li>

</ul>
</details>

**标签**: `#artificial-intelligence`, `#ai-agents`, `#google`, `#gemini`, `#product-launch`

---

<a id="item-tech-news-3"></a>
### [英伟达暂停对华供应四款合规 AI 芯片](https://www.reuters.com/world/china/nvidia-halts-china-shipments-ai-chips-that-comply-with-us-export-rules-sources-2026-12-15/) ⭐️ 8.0/10

路透社援引两名知情人士消息称，英伟达已通知中国客户，暂停供应 L20、RTX Pro 5000、RTX Pro 6000D 等四款符合美国出口管制规定的 AI 芯片。英伟达还取消了原定于 12 月小批量交付 RTX Pro 5500 的计划。目前尚不清楚暂停发货的具体原因和期限。这一变化可能影响中国 AI 硬件供应链，并反映美国对华出口管制执行中的新动态。

telegram · zaihuapd · 12月15日 06:31

**「背景」** 美国对华出口管制限制英伟达向中国出售最先进 AI 芯片，因此英伟达推出了 L20、RTX Pro 5000、RTX Pro 6000D 等性能受限但可合法出口的产品。路透社相关报道称，RTX Pro 5500 原计划在 2026 年 12 月小批量发货，商业交付预计从 2027 年第一季度开始，此次取消的是 12 月的小批量交付计划。

**「影响」** 此举直接影响依赖英伟达 L20、RTX Pro 5000、RTX Pro 6000D 等合规 AI 芯片的中国客户，相关供应链需尽快评估替代方案；且已取消的 RTX Pro 5500 服务器（256 GPU）因可能超出华盛顿性能限制，显示美方审查正在收紧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-918221">Nvidia shifts China strategy, pauses delivery of several AI chips to...</a></li>
<li><a href="https://www.usa-pulse-news.online/2026/12/nvidia-halts-china-ai-chip-shipments.html">Nvidia Halts China AI Chip Shipments in Major Reversal</a></li>
<li><a href="https://www.investing.com/news/stock-market-news/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-rules-reuters-5086417">Nvidia halts China shipments of AI chips that comply with U.S. rules...</a></li>
<li><a href="https://wire.fusion-42.com/stories/6efa4b06-3c1b-4831-b592-55557bd0bb65">Nvidia halts China shipments of AI chips that comply… | Fusion42</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/policy/nvidia-suspends-china-shipments-of-ai-chips-permitted-under-us-export-rules-cancels-planned-rtx-pro-5500-servers-move-comes-amid-heightened-scrutiny-on-firms-china-business">Nvidia suspends China shipments of AI chips ... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#China`, `#semiconductors`

---

<a id="item-tech-news-4"></a>
### [OpenAI 推出语音控制桌面演示 Skydive](https://openai.com/index/meet-skydive/) ⭐️ 7.0/10

OpenAI 推出了 Skydive，一个演示语音控制桌面交互的免手操作原型。该演示引发 Hacker News 上大量讨论（1590 分、1361 条评论），核心争议在于语音是否真能替代键盘鼠标进行精细操作。据评论引用的描述，Skydive 会向模型发送整个桌面的实时视频画面，让模型持续看到屏幕；用户语音则以音频 token 流形式直接输入，且应用中的图像、视频和音频不会被存储或保留。许多评论者将其与电影《Her》中的无键盘鼠标计算机类比，但对其实际生产力价值仍持保留态度。

hackernews · amima · 12月14日 19:02 · [社区讨论](https://news.ycombinator.com/item?id=50895017)

**「背景」** Skydive 是 OpenAI 在 macOS 版 ChatGPT 桌面应用中推出的新功能，允许 ChatGPT 通过实时画面观察并操作 Mac，用户可通过语音或文字下达指令并实时引导。该功能已向所有 Pro 用户开放，但欧洲经济区、瑞士和英国的用户除外。

**「影响」** 如果该演示的技术描述准确，它可能让用户必须持续将整个桌面画面和语音流发送给模型，这对涉及密码、信用卡或机密操作的用户构成直接隐私顾虑。

**「社区讨论」** 评论中反复出现与电影《Her》的类比，但不少用户表示语音不如键盘鼠标精确，且出声思考会打断非语言性的抽象思维。还有评论担心持续直播桌面与语音会暴露密码、信用卡号等敏感信息，认为当前演示忽略了现实使用中的犹豫和试错过程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use">OpenAI claims ChatGPT will use your computer faster... | The Verge</a></li>

</ul>
</details>

**标签**: `#AI`, `#voice-interface`, `#OpenAI`, `#human-computer-interaction`, `#product-demo`

---

<a id="item-tech-news-5"></a>
### [Oxide 技术评审 RFD 及其对 LLM 代码注释的立场](https://rfd.shared.oxide.computer/rfd/0801) ⭐️ 7.0/10

Oxide 发布了一份题为《Technical Review at Oxide》的内部 RFD，系统阐述其技术评审实践与理由。文档明确反对使用 LLM 撰写代码注释，认为撰写注释构成首要的自我评审，LLM 代写会剥夺这一过程，并因文风特征使他人评审更困难。该立场源于 Oxide 内部围绕评审方式的张力，也回应了在线软件工程讨论中“未读代码即评审”的现象。文档以请求讨论的形式发布，邀请组织内部和外部反馈。

hackernews · steveklabnik · 12月14日 19:25 · [社区讨论](https://news.ycombinator.com/item?id=50895419)

**「背景」** Oxide Computer Company 以“Request for Discussion”（RFD）文档来记录和讨论内部工程实践；RFD 801 并非机械规定，而是阐述技术评审的目标与指导原则，并明确保留模糊性和基于价值观的判断（tool-1-1）。在此之前，Oxide 已在 RFD 576 中探讨过在内部使用大语言模型（LLM）的问题，因此本文是在已有 LLM 使用框架下对代码评审实践的一次具体延伸（tool-1-3）。

**「社区讨论」** Hacker News 评论中，多名从业者认同对 LLM 注释的批评；有人提到其公司已使用 Greptile 对 PR 评分，5/5 时关键模块仍要求人工评审，其他模块可免人工。Oxide 的 bcantrill 补充说，该 RFD 源于内部观察到的善意张力，并希望了解其他组织处理类似问题的文章。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rfd.shared.oxide.computer/rfd/0801">RFD 801 Technical Review at Oxide | Oxide</a></li>
<li><a href="https://www.linkedin.com/posts/bryan-cantrill-b6a1_576-using-llms-at-oxide-rfd-oxide-activity-7404921189896327168-cyrZ">576 - Using LLMs at Oxide | RFD | Oxide | Bryan Cantrill | 24 comments</a></li>

</ul>
</details>

**标签**: `#software-engineering`, `#code-review`, `#llm`, `#engineering-process`, `#oxide`

---

<a id="item-tech-news-6"></a>
### [法国财政部信息系统遭未授权访问](https://presse.economie.gouv.fr/acces-illegitime-au-systeme-dinformation-de-la-direction-generale-du-tresor/) ⭐️ 7.0/10

法国财政部（Ministère de l&\#x27;Économie et des Finances）发布公告称，其下属国库总署（Direction générale du Trésor）的信息系统遭到未授权访问。公告未披露入侵发生时间、攻击手段、受影响范围、攻击者身份或是否发生数据泄露等具体信息。该事件涉及法国政府关键经济政策部门，安全影响值得关注；但官方未确认是否已横向扩展至其他政府系统。

hackernews · LelouBil · 12月14日 21:12 · [社区讨论](https://news.ycombinator.com/item?id=50897197)

**「背景」** Direction générale du Trésor（DGT）隶属于法国经济与财政部，主要负责经济政策建议、公共财政预测和债务管理，并不负责征税。法国媒体报道显示，此次未经授权访问可能与一个 Microsoft 漏洞有关，但官方尚未公布具体技术细节。

**「影响」** 该事件最直接的影响是法国财政部下属国库总司的内部政策与债务管理信息可能已遭未授权访问，但因其不负责征税，个人税务数据与普通纳税人不受直接影响。具体泄露范围和潜在后续风险仍有待官方进一步披露。

**「社区讨论」** 评论中，多位用户澄清国库总署是政策部门而非税务机构，因此关于攻击者针对加密货币持有者的猜测缺乏依据。另有评论推测漏洞可能与微软系统或 12 月 9-10 日的.NET IIS 远程代码执行问题有关，但这些均未获官方证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.franceinfo.fr/replay-radio/le-brief-eco/quand-l-administration-du-tresor-se-mele-du-debat-pour-lutter-contre-la-denatalite-en-france_8298543.html">Quand l&#x27;administration du Trésor se mêle du débat pour lutter contre...</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pTdU5mS0VoRkhHQ2poUDh6N1RDZ0FQAQ?hl=fr&amp;gl=FR&amp;ceid=FR:fr">Une faille Microsoft exploitée pour attaquer la direction du Trésor ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#government`, `#security breach`, `#France`, `#technology policy`

---

<a id="item-tech-news-7"></a>
### [开发者将 GTA Online 加载时间缩短 70%](https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/) ⭐️ 7.0/10

2021 年 2 月 28 日，开发者在 nee.lv 博客发布深度分析，定位并修复了 GTA Online 加载流程中的 JSON 解析瓶颈，将线上模式加载时间减少约 70%。这项调查识别出游戏在解析大量 JSON 数据时效率低下的问题，并通过针对性补丁消除了主要性能瓶颈。该工作展示了针对真实游戏性能问题的调试与优化思路，为软件工程师提供了可复用的诊断案例。

hackernews · ohy · 12月14日 18:00 · [社区讨论](https://news.ycombinator.com/item?id=50893962)

**「背景」** GTA Online 是《侠盗猎车手 V》的在线多人模式，长期以来因进入在线会话和切换模式时载入缓慢而广受诟病；原文章也提到仅进入故事模式就可能需要近一分钟。载入过程会读取并解析大量游戏数据，若相关解析实现效率低下，就可能显著增加等待时间；2021 年的这篇技术分析正是通过逆向定位并优化了其中的 JSON 解析瓶颈。

**「社区讨论」** 评论者分享了类似案例：Guilty Gear Strive 启动时约 127 个串行 HTTP 请求导致主菜单等待近 3 分钟，印证了网络或解析瓶颈的普遍性。多位开发者共鸣于性能问题难以察觉的“温水煮青蛙”现象，并怀念早期手工调优的时代；该帖在 Hacker News 获得 3883 点、699 条评论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nee.lv/2021/02/28/How-I-cut-GTA-Online-loading-times-by-70/">How I cut GTA Online loading times by 70 %</a></li>

</ul>
</details>

**标签**: `#performance optimization`, `#debugging`, `#reverse engineering`, `#game development`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [Sarah Drasner：AI 改变 WebAssembly 成本效益分析](https://simonwillison.net/2026/Dec/14/sarah-drasner/) ⭐️ 7.0/10

Simon Willison 引用了 Sarah Drasner 在《Recalculating How We Use WebAssembly》中的观点：AI 已改变 WebAssembly 的成本收益计算，它吸收了阻碍团队采用 WASM 的工具链和 FFI/绑定摩擦，同时带来了对快速、可移植沙箱的大量新需求。Drasner 认为，现在构建插件系统、边缘计算、多客户端共享逻辑或为智能体生成代码提供沙箱的团队，不再需要 Google 规模的平台团队也能受益。几年前放弃 WebAssembly 的人值得重新评估。

rss · Simon Willison · 12月14日 23:01

**「背景」** WebAssembly（WASM）是一种可移植的二进制指令格式，通常用于在浏览器或边缘环境中以接近原生速度运行沙盒化代码，但其工具链、跨语言绑定等一直是采用障碍。Sarah Drasner 提出，AI 现在能吸收大量工具链和 FFI/绑定摩擦，同时代理生成代码也带来了对快速、便携沙箱的新需求，因此 WASM 在插件系统、边缘计算和共享逻辑等场景中值得重新评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sarah.dev/blog/recalculating-how-we-use-webassembly/">Recalculating How We Use WebAssembly</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#sandboxing`, `#ai`, `#edge-computing`, `#plugin-systems`

---

<a id="item-tech-news-9"></a>
### [欧盟成员国投票支持特斯拉 TAD 辅助驾驶系统推广](https://x.com/teslaeurope/status/2132784551839637855) ⭐️ 7.0/10

当地时间 12 月 15 日，欧盟成员国在欧盟机动车辆技术委员会会议上投票通过提案，授权荷兰向特斯拉 TAD（即原 FSD 监督版的欧洲更名版本）辅助驾驶系统授予欧盟型式认证。特斯拉表示，将在欧盟委员会正式公布审批决定后启动推广。目前具体生效时间、覆盖国家以及各项功能的使用条件尚未公布。这一决定是特斯拉基于人工智能的驾驶辅助系统在欧洲取得的重要监管进展，但最终批准仍需等待欧盟委员会正式发布。

telegram · zaihuapd · 12月15日 12:56

**「背景」** 特斯拉 TAD（原 FSD 监督版）是该公司在欧洲推行的基于摄像头的 AI 辅助驾驶系统，并非完全自动驾驶，仍需驾驶员监督。欧盟对车辆系统的型式认证可由一个成员国主管机构（如荷兰车辆管理局 RDW）作出，并在其他成员国获得认可；此前欧盟机动车辆技术委员会的会议议程显示，12 月 15 日会议可能就该系统进行投票。有报道称，监管机构在约 18 个月的实际道路测试后评估了这套仅依赖摄像头的系统。

**「对用户与市场的影响」** 荷兰率先获得欧盟成员国支持，可向特斯拉 TAD 系统授予欧盟型式认证，这为特斯拉在荷兰及后续通过互认的欧盟国家推广该系统铺平道路。不过，具体可用车型和功能存在国别差异，例如丹麦仅限 Hardware 4 车辆，且正式生效时间仍待欧盟委员会公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notateslaapp.com/news/5098/eu-shares-agenda-for-tesla-fsd-meeting-with-possible-vote">EU Shares Agenda for Tesla FSD Meeting With Possible Vote</a></li>
<li><a href="https://asksurf.ai/pulse/en/tesla-eu-supervised-fsd-approval-netherlands">Tesla Gets EU Nod for Supervised Self-Driving While American Rivals...</a></li>
<li><a href="https://imcss.org/article/tesla-fsd-supervised-officially-approved-in-denmark-what-it-means-for-europe">Tesla FSD ( Supervised ) Officially Approved in Denmark: What It...</a></li>
<li><a href="https://opentools.ai/news/teslas-fsd-supervised-gains-ground-in-the-netherlands-sparks-a-european-drive-revolution">Tesla &#x27;s FSD Supervised Gains Ground in the... | OpenTools</a></li>
<li><a href="https://autonomous-mobility-briefing.ghost.io/autonomous-mobility-briefing-7/">Autonomous Mobility Briefing #7</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#ADAS`, `#EU regulation`, `#autonomous driving`, `#AI`

---

<a id="item-tech-news-10"></a>
### [iOS 27.3 致 iCloud 私人中继再次泄露 IP](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

安全研究团队 Mysk 报告，iOS 27.3 更新使此前已修复的 iCloud 私人中继漏洞重现：WebTransport 连接会绕过中继直接建立，并泄露用户的 IP 地址。苹果此次改动的本意是让 WebTransport 遵循代理配置，在没有兼容代理服务器时连接失败而非绕过代理，但同一改动也绕开了私人中继。Mysk 推测，部分原始修复提交未进入处理代理改动的同一分支。该隐私回退影响依赖 iCloud 私人中继隐藏 IP 的 iOS 用户。

telegram · zaihuapd · 12月15日 13:39

**「背景说明」** iCloud 私人中继是苹果为 iCloud 订阅用户提供的网络隐私功能，通过双跳中继隐藏用户的真实 IP 地址。WebTransport 是一种可建立端到端连接的 Web 协议；此前苹果曾修复过它绕过私人中继的问题。iOS 27.3 为让 WebTransport 遵循代理配置而改动了连接逻辑，但 Mysk 发现该改动导致 WebTransport 在无兼容代理时仍会绕过私人中继、直接暴露用户 IP。

**「对用户的影响」** 已更新到 iOS 27.3 并启用 iCloud 私人中继的用户，其真实 IP 地址可能通过 WebTransport 连接绕过中继而泄露，使该隐私保护功能失效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forums.appleinsider.com/discussion/247015/icloud-private-relay-is-leaky-again-in-ios-27-3">iCloud Private Relay is leaky again in iOS 27 . 3 — AppleInsider ...</a></li>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27 . 3 Springs a Familiar Leak : iCloud Private Relay Not... - CNET</a></li>
<li><a href="https://www.techradar.com/phones/ios/psa-ios-27-3-has-reportedly-broken-icloud-private-relay">PSA: iOS 27 . 3 has reportedly broken iCloud Private Relay | TechRadar</a></li>
<li><a href="https://www.iclarified.com/101676/researchers-warn-webkit-flaws-let-icloud-private-relay-leak-real-ip-addresses">Researchers Warn WebKit Flaws Let iCloud Private Relay Leak Real...</a></li>

</ul>
</details>

**标签**: `#iOS`, `#security`, `#privacy`, `#iCloud Private Relay`, `#WebTransport`

---