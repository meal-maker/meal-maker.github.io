---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 35 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [glibc 26 年漏洞可无密码获取 root 权限](#item-tech-news-1) ⭐️ 9.0/10
2. [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [Google 披露测试环境代码遭未授权窃取](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达面临替代，谷歌 2027 追平](#item-tech-news-4) ⭐️ 8.0/10
5. [匿名仓库声称证明朗兰兹互反与广义黎曼假设](#item-tech-news-5) ⭐️ 7.0/10
6. [Telegram 开源 TinyASR 语音识别模型支持 75 种语言](#item-tech-news-6) ⭐️ 7.0/10
7. [SpaceX 申请部署 605 颗“月链”卫星，打通地月通信与星舰中继](#item-tech-news-7) ⭐️ 7.0/10
8. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni Cloud TPU 后端发布](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [2027 年国家补贴政策公布，延续支持住宅电梯更新和清洁机器人](#item-finance-news-1) ⭐️ 8.0/10
2. [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年漏洞可无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

glibc 中存在一个已持续 26 年的本地提权漏洞，攻击者无需密码即可获得 root 权限。该漏洞利用了 glibc 对特权环境变量黑名单的遗漏——OUTPUT\_CHARSET 未被列入，并借助字符集名称可接受的程序化替换规则、忽略未知选项以及 UTF-7 编码将 NUL 变为 +AA 等特性，绕过长度检查并注入恶意载荷。由于 glibc 是几乎所有 Linux 系统的基础组件，此漏洞影响范围广泛，构成严重安全风险。披露的技术细节显示该缺陷涉及多个复杂的字符串操作环节，并非简单修补即可解决。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是几乎所有 Linux 系统的核心 C 库，负责程序启动时的环境变量解析；setuid 程序（如 su）会以 root 权限运行，因此 glibc 对高危环境变量（如 LD\_PRELOAD、GCONV\_PATH）设置了黑名单过滤，防止普通用户注入恶意配置。漏洞 CVE-2026-136270 涉及的 OUTPUT\_CHARSET 变量未被列入黑名单，且该变量可指定字符集转换规则；攻击者利用 UTF-7 编码中 NUL 字节被替换为 +AA 导致的长度计算差异，在 setuid 程序中触发格式字符串注入，进而实现本地提权。

**「影响」** 使用 glibc 2.2 至 2.44 的 Linux 系统面临本地提权风险：未净化的 OUTPUT\_CHARSET 环境变量会被传递给 AT\_SECURE 程序，攻击者可构造该变量值在无需密码的情况下获得 root 权限。

**「社区讨论」** 社区讨论普遍认为字符串操作是问题根源，一位评论者详细列举了黑名单遗漏、可编程字符集替换、忽略未知选项、NUL 分隔字符串和 UTF-7 编码改变长度等多个风险点。也有评论将话题扩展到用 AI 重构复杂代码库和对 GNU/Linux 桌面栈安全性的批评，而另一位用户指出文章未提供 exploit.py，难以实际测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://nvd.nist.gov/vuln/detail/cve-2026-136270">NVD-CVE-2026-136270</a></li>
<li><a href="https://ubuntu.com/security/CVE-2026-136270">CVE-2026-136270 | Ubuntu</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#vulnerability`, `#local-privilege-escalation`, `#linux`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

2026 年 12 月 29 日，oss-security 邮件列表公开了名为 ConfusedTCP 的 Linux 内核漏洞报告。据报告，该漏洞可在默认配置下被远程利用，造成内核内存破坏，属于严重安全问题。漏洞涉及 TCP 处理路径，可能与 IPv6 相关；题述材料未提供完整技术细节和受影响版本列表。报告作者 agusnicco 发布了补充技术文章。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该漏洞编号为 CVE-2026-157840，名为 ConfusedTCP，是一种可在 Linux 默认配置下触发的远程内核内存破坏漏洞；相关问题从 v3.6（2012-09-30）开始出现。攻击者可通过构造网络流量，使内核沿错误指针查找每 CPU 的 TCP 统计计数器并对其递增，造成内核内存写入。这可能导致内核崩溃，或在一定条件下被进一步利用实现远程代码执行。

**「影响」** 默认启用受影响 TCP 功能的 Linux 系统面临远程内核内存破坏风险，使用者应关注官方补丁并评估临时缓解措施。

**「社区讨论」** 评论中，jwilk 提醒邮件列表中的 iptables 命令被改写，并给出了正确的 ICMP destination-unreachable 过滤规则；grey-area 对漏洞披露时序表示疑惑，并称 7.4 版本不受影响。另有评论指出 OpenBSD 早已移除 IPv6 套接字使用 IPv4 的能力，作者 agusnicco 附上了技术文章链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#security`, `#vulnerability`, `#kernel`, `#tcp`

---

<a id="item-tech-news-3"></a>
### [Google 披露测试环境代码遭未授权窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 披露，攻击者利用被盗的员工凭证，从测试环境中窃取了两个广泛可用 AI 模型版本的代码。此次事件涉及与 Gemini AI 模型相关的代码，但未发现用户数据受到影响。Google 表示没有迹象表明攻击者访问了其他模型。目前尚不清楚被窃代码的具体功能或其可能造成的进一步影响。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** AI 模型的代码包括推理引擎、训练脚本或服务框架等，与已训练权重不同；测试环境通常用于在发布前验证功能，可能包含非生产版本。此类代码泄露可能帮助竞争者复制模型或寻找漏洞，但不等于用户数据或模型权重泄露。

**「影响」** 对 Google 而言，专有模型代码的泄露可能削弱其 AI 技术竞争优势；目前尚无证据表明用户数据或服务受到影响，事件的实际利用方式仍不明确。

**「社区讨论」** 社区评论对 Google 的安全记录表示意外，并指出公告措辞含糊，难以确定被窃代码的具体内容。还有用户质疑 Google 为何在无用户影响时公开此事，并讨论了开放权重模型与前沿实验室之间的紧张关系。

**标签**: `#security`, `#artificial intelligence`, `#Google`, `#Gemini`, `#code exfiltration`

---

<a id="item-tech-news-4"></a>
### [英伟达面临替代，谷歌 2027 追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

据路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 芯片，谷歌预计 2027 年芯片产量追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU 产能。短期财务影响可能有限，英伟达称芯片供不应求，预计下一财年营收增长 75%。微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片；黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 英伟达长期是 AI 训练和推理加速芯片的主要供应商，其客户包括 Meta 等大型云计算与互联网公司。谷歌自研 TPU（张量处理单元）用于 AI 计算，并与黑石合资成立 Crux AI 提供 TPU 算力；AMD 也提供 MI 系列 AI 加速器作为替代选项。此次报道涉及的 2027 年产能和租用协议，需要这些厂商关系作为背景。

**「影响」** 对英伟达客户和云厂商而言，谷歌、AMD 及自研芯片正在提供更多替代选择；但英伟达短期财务冲击可能有限，因其芯片仍供不应求并预计下一财年营收增长 75%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/">Nvidia&#x27;s grip on AI market loosens as Huang&#x27;s troubles persist</a></li>
<li><a href="https://worldattention.com/stories/google-ai-chip-production-expansion-and-meta-tpu-lease-agreement-2026-2027-a616786e5d">Google Targets Nvidia Chip Output by 2027 as Meta ...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#AMD`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [匿名仓库声称证明朗兰兹互反与广义黎曼假设](https://github.com/constantterm/gln) ⭐️ 7.0/10

一个匿名 GitHub 仓库（constantterm/gln）声称给出了数域上 GL\_n 的朗兰兹互反律和广义黎曼假设的证明。该声明尚未经过验证，但已引起数学界高度关注，Scientific American 还讨论了 AI 是否参与其中。评论区有用户指出，这份文件可能是 Levent Alpoge 或其合作者此前红 acted 版本的未涂改版，依据是 100 列换行等格式线索。如果证明成立，它将解决朗兰兹互反律、椭圆曲线模性、Fontaine-Mazur 猜想、广义拉马努金猜想等多个重大问题。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 该声明涉及两个核心数学对象：朗兰兹纲领与大黎曼猜想。朗兰兹纲领由罗伯特·朗兰兹在 20 世纪 60 年代提出，猜想数论中的伽罗瓦表示与自守形式之间存在系统性对应，被视为“数学的大统一理论”；大黎曼猜想则推广黎曼猜想和广义黎曼猜想，断言所有自守 L 函数的非平凡零点都位于实部为 1/2 的临界线上。此前安德鲁·怀尔斯证明的谷山-志村猜想特例（用于费马大定理）正是该纲领的特殊情形。

**「影响」** 若该证明通过验证，它将确立数域上 GL\_n 的 Langlands 互反律，并推出广义黎曼假设所涉及的函数属于 Selberg 类，从而同时解决多个重大未决问题；目前已有对应 Lean 验证文件，但完整审查尚未完成。

**「社区讨论」** 社区认为该声明意义重大但需严格验证；有评论根据格式线索推测作者为 Alpoge 团队，并列出若成立将解决的多个公开问题，另有讨论认为这会改变研究结构，使问题形式化后解决方案一周内可得。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math ’ s ‘ grand unified theory ’ just solved ... | Scientific American</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51102377">Langlands reciprocity for GL _ n over number fields and Grand ...</a></li>
<li><a href="https://math.mit.edu/~drew/gln/">Verification files for Lean proofs of Langlands reciprocity for GLn ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#AI`, `#Langlands-program`, `#Riemann-hypothesis`, `#proof-verification`

---

<a id="item-tech-news-6"></a>
### [Telegram 开源 TinyASR 语音识别模型支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 在 GitHub 与 Hugging Face 上发布了开源语音识别库 tinyasr，包含 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言里最好的端侧语音转文字模型。该模型可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可以免费用于自己的项目。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 是 Telegram 发布的轻量级语音识别库，包含多种量化后的 INT4 Zipformer 模型；这些模型采用流式 .tzf 加载和分块滑动窗口转录，单模型 gzip 后约 30–38 MiB，加载到内存后约 40–46 MB，权重在内存中保持 INT4 量化。Zipformer 是一种用于自动语音识别的模型架构，INT4 量化将权重压缩为 4 位整数，以减小下载和内存占用。根据 Hugging Face 页面，TinyASR 覆盖 75 种语言，可在移动端、桌面和 WebAssembly 环境运行。

**「影响」** 开发者可以将约 30–38 MiB 的 INT4 量化多语言端侧语音识别模型集成到移动端、桌面端或 WebAssembly 应用中，无需依赖云端 ASR 服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source`, `#edge-ai`, `#quantization`, `#multilingual`

---

<a id="item-tech-news-7"></a>
### [SpaceX 申请部署 605 颗“月链”卫星，打通地月通信与星舰中继](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交名为“Lunarlink”的月球通信系统申请，计划部署 605 颗卫星，为月表和地月空间航天器提供通信中继。该系统分为 288 颗月球轨道卫星和 317 颗地月空间卫星；环月部分设有最多 10 个轨道层，高度 300 至 1800 公里，并在 300 公里以下增设高分辨率月面成像专用层。单颗卫星约 2500 公斤、设计寿命 5 年，拟由星舰发射，通过光学链路与星链互联，并利用相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。目前该方案仍处于 FCC 申请阶段，尚未实际部署。

telegram · zaihuapd · 12月29日 16:39

**「背景」** SpaceX 目前运营的“星链”（Starlink）是近地轨道互联网星座，通过数千颗卫星向地面用户提供宽带服务。此次向美国联邦通信委员会（FCC）提交的“Lunarlink”申请，是该公司首次公开披露将类似卫星通信架构扩展到月球轨道和地月空间，为 NASA 等机构计划中的载人重返月球任务提供通信、导航和成像支持。FCC 负责管理美国商业卫星的无线电频率使用授权。

**「影响」** 若该系统获批并建成，可为月球任务和星舰等航天器提供地月中继与月面通信能力；但目前仅为申请文件，未有获批或部署时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/spacex-seeks-fcc-approval-605-201700381.html?fr=sycsrp_catchall">SpaceX Seeks FCC Approval for 605 Satellite &quot;Lunarlink ...</a></li>

</ul>
</details>

**标签**: `#spacex`, `#satellite-constellation`, `#lunar-communications`, `#cislunar-infrastructure`, `#fcc`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可通过提示词或图片生成能实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分 61.00，第二名为 55.10。用户可分别控制视角、物体运动和事件，用键鼠或文字指挥角色，也能拖动物体指定轨迹，并同步生成声音。该模型还被称可用于训练机器人，提高真机任务成功率。预览版目前只向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 字节跳动 Seed 是字节跳动旗下的人工智能研究团队，此前已推出视频生成模型 Seedance 等，并发表了针对具身世界的视频生成模型研究。世界模型通常指能够模拟环境动态并支持交互的生成模型，被视为训练机器人和具身智能体的重要基础设施。

**「影响」** SeedWorld 已通过火山方舟 Ark 以 doubao-seed-world-1-0-preview-261215 模型 ID 提供接口，但预览版仅向受邀企业开放，其他用户只能申请候补，因此个人开发者和小团队暂时无法直接调用其交互式世界生成能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/seedance2_0">Seedance 2.0</a></li>
<li><a href="https://paperswithcode.co/orgs/bytedance-seed">ByteDance Seed — papers and benchmarks | Papers with Code</a></li>
<li><a href="https://aifrontierdb.com/models/seedworld/">ByteDance SeedWorld 1.0: Weights, 720p 24fps &amp; API</a></li>

</ul>
</details>

**标签**: `#world model`, `#generative AI`, `#embodied AI`, `#robotics`, `#ByteDance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni Cloud TPU 后端发布](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** 作者宣布推出 vllm-omni-torchtpu 0.34.0，为 vLLM-Omni 提供 Cloud TPU 后端。vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频多模态，而此前 vLLM 的 TPU 支持并不覆盖扩散模型服务。

**「方案」** 该插件是构建在 vllm-torchtpu-core 之上的外部平台插件，安装后自动被 vLLM-Omni 识别，流水线、调度器与模型代码无需改动。首版在 TPU v7x 上验证了 FLUX、Qwen-Image、Wan 和 LTX-2 的图像/视频扩散模型，使用 Pallas flash attention 和 Wan 专用融合 QK-norm/RoPE 内核，并可选 torch.compile（FLUX、Qwen-Image、Wan；LTX-2 尚在路线图）。并行支持 TP、CFG、Ulysses 和 ring attention，单主机最多扩展到 8 个 TPU v7x 设备，多主机尚未支持。首次请求会按分辨率、帧数和步数编译，因此测量延迟前需先发一次预热请求；PR CI 与 nightly 单芯片/多芯片测试均在 TPU v7x 上运行，输出与 diffusers 参考结果比对。

**「启示」** 这是 vLLM-Omni 在 Cloud TPU 上的基础层，先把 FLUX、Qwen-Image、Wan、LTX-2 的单主机扩散服务跑通，并用 CI 对比 diffusers 保证正确性；后续多主机、更多模型与 FP8 等仍在路线图中。

**标签**: `#Cloud TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年国家补贴政策公布，延续支持住宅电梯更新和清洁机器人](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 8.0/10

国家发展改革委、财政部印发通知，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容。支持范围包括住宅电梯更新和老旧小区加装电梯、家庭清洁机器人购置、北方清洁取暖“煤改气”用户更换燃气壁挂炉等。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 2025 年 1 月，国家发展改革委、财政部已发布 27 条加力扩围实施大规模设备更新和消费品以旧换新政策，并继续安排超长期特别国债资金支持地方；2027 年通知在此基础上延续 2026 年支持内容。

**「影响范围」** 该政策将惠及住宅电梯、新能源公交车及动力电池、清洁机器人、新能源乘用车和皮卡车、燃气壁挂炉等相关行业的生产和销售企业，以及计划更新设备、换购消费品或进行清洁取暖和适老化改造的居民家庭，国家补贴将降低其购置或改造成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bjnews.com.cn/detail/1736303020129578.html">加力扩围大规模 设 备 更 新 和 消 费 品 以 旧 换 新 两 部 门出台27...</a></li>
<li><a href="https://www.cqnews.net/1/detail/1326499533405761536/web/content_1326499533405761536.html">家 电产 品 最高享售价20%补贴！ “ 以 旧 换 新 ”27条措施来了-华龙网</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0IDDE00">2027年“两新”政策发布，新购新能源乘用车、家庭清洁机器人等纳入“国补...</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202612/content_7089956.htm">关于2027年实施大规模设备更新和消费品以旧换新政策的通知_国务院部门...</a></li>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知(发改环资〔...</a></li>

</ul>
</details>

**标签**: `#China`, `#fiscal policy`, `#subsidies`, `#equipment renewal`, `#consumer trade-in`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划，2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划是中国城市基础设施领域的五年专项规划，覆盖 2026—2030 年，由住房城乡建设部等六部门联合制定。

**标签**: `#China`, `#urban infrastructure`, `#five-year plan`, `#construction`, `#policy`

---