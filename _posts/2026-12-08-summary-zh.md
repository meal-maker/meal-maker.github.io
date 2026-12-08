---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 38 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [在 Zoom 自定义视频编解码器中发现零日 RCE](#item-tech-news-1) ⭐️ 9.0/10
2. [TeamViewer 修复 CVSS 10.0 远程代码执行漏洞链](#item-tech-news-2) ⭐️ 9.0/10
3. [Linux 内核 IPv6 分片缺陷可绕过防火墙](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux 4.11 及以上内核非特权用户可劫持 TCP 端口](#item-tech-news-5) ⭐️ 7.0/10
6. [现场“氛围编程”：非工程师用 AI 构建工具](#item-tech-news-6) ⭐️ 7.0/10
7. [Cohere 发布 Transcribe 2 开源语音识别模型](#item-tech-news-7) ⭐️ 7.0/10
8. [阿尔卑斯离网小屋的 LoRa 通信实践](#item-tech-news-8) ⭐️ 7.0/10
9. [GitHub 需建立集体审核机制应对 AI 垃圾 PR](#item-tech-news-9) ⭐️ 7.0/10
10. [GitHub 开放 Copilot Fusion 模型路由](#item-tech-news-10) ⭐️ 7.0/10
11. [阿里巴巴发布 HappyWan 视频生成模型，最长 45 秒](#item-tech-news-11) ⭐️ 7.0/10
12. [微软发布基于阿里千问 3.5 的本地安卓操作模型 Sico-GUI](#item-tech-news-12) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [在 Zoom 自定义视频编解码器中发现零日 RCE](https://mrbruh.com/zoom/) ⭐️ 9.0/10

该文章报告在 Zoom 的自定义视频编解码器中发现了零日远程代码执行漏洞。该漏洞位于 Zoom 自定义的视频编解码器组件内，可能允许攻击者远程执行代码。目前提供的来源内容未包含具体版本、触发条件、利用方式或修复状态等技术细节。因此无法确认受影响的具体 Zoom 版本或漏洞的严重性范围。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**「背景」** Zoom 使用自研视频编解码器处理会议视频流；远程代码执行（RCE）漏洞允许攻击者通过构造的输入执行任意代码。此前有安全研究者借助 AI 在 24 小时内发现 Zoom 的零日 RCE 漏洞，而研究者 MrBruh 随后手动逆向，在 IDA Pro 中花费 60–70 小时、历时四天，发现该自研编解码器中仍未修补的缓冲区溢出漏洞；Zoom 将报告定性为“Informative”后关闭。

**「影响」** 使用受影响 Zoom 原生客户端的会议参与者可能被同一会议中的攻击者远程执行代码；该漏洞位于自定义 H.264 解码器（zlt.dll），目前仍无补丁，影响 Windows、Linux、macOS、Android 等平台。

**「社区讨论」** 有用户评论称 Zoom 会安装每小时运行的更新计划任务，即使相关用户未登录也会执行，并曾导致在线监考软件因检测到未授权程序而中断考试。另有评论对博文中个人感受表述提出质疑，但未涉及漏洞技术内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh ...</a></li>
<li><a href="https://techstacks.page/posts/22446/finding-a-zero-day-rce-in-zoom-s-custom-video-codec">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://x.com/IntCyberDigest/status/2129718780716822773">International Cyber Digest on X: &quot;‼️ A researcher says Zoom ...</a></li>
<li><a href="https://daily.dev/posts/finding-a-zero-day-rce-in-zoom-s-custom-video-codec-bwv8egzs7">Finding a zero-day RCE in Zoom&#x27;s custom video codec</a></li>
<li><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom’s custom video codec</a></li>
<li><a href="https://a.security/blog/asecurity-zoomsday">ZOOMSDAY - A Security</a></li>

</ul>
</details>

**标签**: `#security`, `#zero-day`, `#RCE`, `#Zoom`, `#vulnerability-research`

---

<a id="item-tech-news-2"></a>
### [TeamViewer 修复 CVSS 10.0 远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 9.0/10

TeamViewer 披露其客户端存在一个 CVSS 3.1 评分为 10.0 的严重漏洞链，攻击者可通过网络远程执行代码。该漏洞影响所有受支持平台的客户端，TeamViewer 表示目前没有迹象表明已被利用。修复版本已发布，桌面版修复版本为 15.84.7，公司强烈建议用户立即更新。作为额外预防措施，TeamViewer 在服务器端实施限制：未更新的设备只接受此前成功连接过的伙伴发起新连接，更新后才允许新连接。技术细节暂不公布。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**「背景」** TeamViewer 是广泛使用的远程访问与支持软件，其客户端安装在需要被远程控制的设备上。通用漏洞评分系统（CVSS）以 0–10 分衡量漏洞严重性，10.0 表示最高风险级别。此次披露的漏洞链被分配编号 CVE-2026-125690，公告日期为 2026 年 12 月 7 日。

**「影响」** 所有使用 TeamViewer 客户端的用户应立即升级到修复版本，以消除 CVSS 10.0 远程代码执行风险；无法立即更新的设备将只能与以前成功连接过的伙伴建立新连接，且该服务器端措施不能替代安全更新。

**「社区讨论」** 社区讨论中，有用户建议改用浏览器版本以降低风险，也有用户希望像 SSH 一样提供纯客户端模式；有用户确认服务器端防护会在未更新设备上限制新连接，但不能替代安全更新。

<details><summary>参考链接</summary>
<ul>
<li>TV-2026-1017</li>
<li>CVE-2026-125690/TV-2026-1017: TeamViewer warns deadly CVSS 10 flaw allows hack over internet - Neowin</li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#remote-code-execution`, `#teamviewer`, `#remote-access`

---

<a id="item-tech-news-3"></a>
### [Linux 内核 IPv6 分片缺陷可绕过防火墙](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

Orca Security 披露了一个已存在 21 年的 Linux 内核 IPv6 分片处理缺陷。攻击者可利用特制 IPv6 数据包绕过防火墙，导致网络安全策略失效。该缺陷位于 IPv6 分片处理逻辑中，使未经授权的流量可能到达本应受保护的服务，构成重大安全风险。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**「背景」** 该缺陷位于 Linux 内核 Netfilter 的连接跟踪（conntrack）模块：在处理 IPv6 分片报文时，iptables 的 conntrack 看到的报文与内核最终转发的报文不一致，攻击者可通过精心构造的分片冒充同一主机上的不同连接，从而绕过有状态防火墙规则（CVE-2026-139281）。受影响范围包括启用了 IPv6 conntrack 的 Linux 内核 2.6.15 至 7.3.x，该问题已存在约 21 年。

**「影响」** 该缺陷可使攻击者通过特制 IPv6 数据包绕过 Linux 防火墙，导致受保护的服务暴露于未授权访问。

**「社区讨论」** 社区评论普遍认为 IP 分片，尤其是 IPv6 分片，是网络栈中反复出现漏洞的根源，几乎每次防火墙绕过都与其相关。也有评论担忧运行旧内核的路由器管理接口可能已暴露，并建议彻底取消分片机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">Linux Kernel CVE-2026-139281: IPv 6 Firewall Bypass | Orca</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800830">21 - year - old Linux kernel flaw enables firewall bypass via crafted ...</a></li>
<li><a href="https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html">Critical 21 - Year - Old Linux Kernel Flaw Lets Attackers Bypass ...</a></li>

</ul>
</details>

**标签**: `#security`, `#linux kernel`, `#ipv6`, `#netfilter`, `#vulnerability`

---

<a id="item-tech-news-4"></a>
### [英伟达、微软、OpenAI 与 Notion 组建智能体互操作联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 8.0/10

12 月 7 日，英伟达、微软、OpenAI 与 Notion 宣布组建行业联盟，推动不同 AI 智能体跨平台共享数据与上下文。该联盟由 Notion 发起并联系微软，英伟达和 OpenAI 随后加入，目标是解决企业多步骤智能体工具割裂、切换时需重复上传文档和指令的问题。联合公开信称，联盟将以 MCP、AGENTS.md、Agent Skills 及 Agent Plugins 等现有规范为起点，扩展并填补标准空白，同时邀请其他厂商加入或通过标准 API 实现兼容。用户的对话历史、长期记忆及偏好等内部状态仍留在原平台，不作强制共享。

telegram · zaihuapd · 12月8日 02:11

**「背景」** MCP（Model Context Protocol）是用于让 AI 应用访问外部数据和工具的开放协议；AGENTS.md 则是一种向智能体提供项目级指令的约定。Agent Skills 和 Agent Plugins 通常用于扩展智能体的能力，本次联盟计划在这些既有规范上补充缺口。

**「影响」** 对采用多智能体企业工作流的用户而言，该联盟若落地，可减少跨平台切换时重复提供上下文和指令的负担，同时用户记忆与偏好仍由原平台控制。

**标签**: `#AI agents`, `#interoperability`, `#industry alliance`, `#enterprise AI`, `#software engineering`

---

<a id="item-tech-news-5"></a>
### [Linux 4.11 及以上内核非特权用户可劫持 TCP 端口](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 7.0/10

2026 年 12 月 7 日通过 oss-security 列表披露，Linux 内核自 4.11 版本起存在一个漏洞，允许非特权用户劫持已被其他服务占用的 TCP 端口。该漏洞配有一篇技术文章（https://agus.red/writeups/tcp-port-hijack/），并引发了社区讨论。漏洞可能影响共享系统（如堡垒机、跳板机）以及依赖端口绑定作为安全边界的服务。具体利用条件包括服务是否支持 IPv6、端口是否小于 1024 的权限检查等；评论中还提到了反向利用方式，即 IPv6-only 监听可被 IPv4 种子劫持。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**「背景」** TCP 端口是网络服务监听连接的基础，Linux 中 1024 以下的端口通常需要 root 或相应 capability 才能绑定，1024 以上的端口可由非特权用户绑定。Linux 的 IPv6 双栈套接字（如 \[::\]:port）与 IPv4 通配地址（0.0.0.0:port）的绑定冲突检查在 4.11 及之后的内核中存在缺陷，使非特权用户可抢占已被其他进程绑定的 TCP 端口；该漏洞编号为 CVE-2026-143532，内核更新是推荐的修复方式。

**「影响」** 对共享主机、容器或跳板机等多用户场景，本地非特权用户可能在获得低权限 shell 后劫持其他服务的 TCP 端口，干扰服务或拦截连接；但攻击通常需要本地访问，且受 IPv6 支持、端口权限和系统缓解措施（如 SELinux 端口标签）限制。

**「社区讨论」** 社区普遍认为这不是普通用户的初始远程攻击向量，但可能在共享系统上被滥用；有用户指出若服务同时支持 IPv6 或端口小于 1024 且有权限检查则不易受此影响，另有用户发现 IPv6-only 监听也可被反向劫持，并提到 Auditd 可记录相关行为、SELinux 端口标签可能提供缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">oss-security - CVE-2026-143532: Linux TCP port hijack by...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4 . 11</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#tcp`, `#security`, `#vulnerability`, `#networking`

---

<a id="item-tech-news-6"></a>
### [现场“氛围编程”：非工程师用 AI 构建工具](https://fig.blue/posts/they-are-vibecoding-in-the-field/) ⭐️ 7.0/10

文章报道了非工程师在实地场景中利用 AI 辅助的“氛围编程”（vibe coding）构建工具，覆盖企业内部、海事监控和政府工程等案例。其中，Retool 平台被美国陆军工程兵团用于港口疏浚项目的支付处理，而海事监控项目帮助发展中岛国应对非法捕捞等犯罪。社区评论指出，当内部工具摩擦过大时，无论是否工程师都可能绕过现有系统，部分管理层选择禁止以维护现有工具的政治权力，也有团队通过开放 API 接纳扩展。这一现象反映了 AI 降低开发门槛后，非传统开发者正在释放此前被时间和资源限制的创造力。

hackernews · nathanfig · 12月7日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50797510)

**「背景」** Vibe coding 指非程序员通过自然语言提示让人工智能生成代码、快速拼装软件的工作方式，无需系统学习编程。作者在 Reef Futures 会议上观察到，海洋科学家和珊瑚礁保护人士正在现场用 AI 代理搭建自定义标注、注释系统和数据分析流水线；这类应用也出现在海事监控、政府工程等场景中。该背景来自 fig.blue 原文及聚合摘要。

**「影响」** 受影响的用户包括企业内部工具使用者、资源有限的海事监控团队以及政府工程人员，他们通过氛围编码快速替代或补充现有系统，但可能面临管理层禁令与合规风险。具体长期效果尚待观察。

**「社区讨论」** 评论者共识是氛围编程能释放被压抑的创造力并解决实际痛点，但存在分歧：有人担心内部政治导致工具被禁，也有人观察到开放 API 的团队更能从中获益。giobox、TrackerFF、dvdhsu 等提供了企业、海事和政府的具体实例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fig.blue/posts/they-are-vibecoding-in-the-field/">They are vibecoding in the field - fig.blue</a></li>
<li><a href="https://www.vibeleaderboard.ai/intel/447d80ec-791f-475b-bacd-fb22b3334790">They are vibecoding in the field - VibeLeaderboard</a></li>
<li><a href="https://daily.dev/posts/they-are-vibecoding-in-the-field-hzqfv4ezm">They are vibecoding in the field - daily.dev</a></li>

</ul>
</details>

**标签**: `#vibe coding`, `#ai-assisted development`, `#software engineering`, `#low-code/no-code`, `#technology adoption`

---

<a id="item-tech-news-7"></a>
### [Cohere 发布 Transcribe 2 开源语音识别模型](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere 发布了 Transcribe 2，一个开放权重的语音识别模型。该模型在 Hacker News 上引发了开发者讨论，主要集中在与 Whisper 的对比和实际用例上。一位重度用户称其在快速低语技术术语时仍非常准确，并已用于本地应用、Obsidian 插件、代理框架和 Android 手机。另一些评论者则认为现有 ASR 模型普遍“跑分好看”，实际会严重幻觉，Whisper v3 仍然更可靠。在一项 SDR 收听警方/消防无线电的测试中，Transcribe 2 的词错误率约为 Whisper large v3 的两倍（后者约 10%）。

hackernews · handfuloflight · 12月7日 19:49 · [社区讨论](https://news.ycombinator.com/item?id=50799662)

**「背景」** Cohere Transcribe 2 是一个开放权重的语音识别（ASR）模型，约 2B 参数，支持 14 种语言，是 cohere-transcribe-03-2026 的继任者。它支持 FLAC、MP3、OGG 和 WAV 音频输入，提供词级时间戳、自动语言检测以及逐字稿或清理稿两种转录模式。该发布引发了与 Whisper 等现有 ASR 模型的性能比较讨论。

**「影响」** 对于需要自动语音转录的开发者，Transcribe 2 在通用听写场景可能表现良好，但在无线电等特殊音频上明显弱于 Whisper large v3，选择前应在目标音频上自行评估。

**「社区讨论」** 社区反馈分歧：有用户称赞其对快速含糊技术用语的识别，也有用户认为基准分无法反映实际幻觉，Whisper v3 仍更可靠；一位用户在警用/消防无线电录音上测得词错误率约为 Whisper large v3 的两倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open - Weight Speech Recognition | Cohere</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>
<li><a href="https://openrouter.ai/cohere/transcribe-2">Transcribe 2 - Speech -to-Text API Pricing | OpenRouter</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#open-weight models`, `#artificial intelligence`, `#machine learning`, `#transcription`

---

<a id="item-tech-news-8"></a>
### [阿尔卑斯离网小屋的 LoRa 通信实践](https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) ⭐️ 7.0/10

这篇博客记录了一个在阿尔卑斯山离网小屋中部署 LoRa 通信系统的案例，系统利用 ESP32-C3 Super Mini 和一块小型 OLED 显示屏，可在数公里范围内通信，并将数据发送至 MQTT 代理用于仪表盘展示。该项目展示了无需互联网或蜂窝网络也能实现低功耗、长距离的遥测与消息传递。评论区围绕 LoRaWAN 与 The Things Network 展开，说明设备将消息广播给任意网关，由网关转发；同时提到 Lacuna Space 通过卫星接收 LoRa 信号，提供全球低功耗连接。

hackernews · quintussss · 12月7日 10:46 · [社区讨论](https://news.ycombinator.com/item?id=50793627)

**「背景」** LoRa（Long Range）是一种低功耗、远距离的无线调制技术，常用于没有蜂窝网络和市电的偏远地区。博主在奥地利阿尔卑斯山的小屋仅靠太阳能供电且无互联网，使用 ESP32 和 EBYTE E32 搭建点对点 LoRa 链路；山地地形可沿山脊形成良好的视距传播，但一旦落入山谷或鞍部后侧会产生严重衍射损耗。类似场景中，Meshtastic 等方案也用 LoRa 板实现无手机信号的离网短信网格。

**「影响」** 对于需要在偏远山区或无蜂窝覆盖区域采集传感器数据并接入现有物联网平台的开发者，这种基于 ESP32-C3 与 LoRa 的离网方案提供了一种经过实际验证的数公里回传路径；不过社区讨论提示 LoRaWAN 依赖网关覆盖，密集城市也可能出现仅靠远距离网关接收的情况。

**「社区讨论」** 评论区分享了实际经验：weinzierl 指出即使在慕尼黑这样的城市，LoRaWAN/TTN 消息也常只被远处的网关接收；而 dansitu 推荐 Lacuna Space 的卫星 LoRa 服务，称其超低功耗且每年仅需数百美元即可从全球任意地点发送数据。也有评论质疑在视野开阔的山谷中蜂窝信号可能同样可用，并有人因缺少具体项目而对 LoRa 保持观望。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/">No Internet , No Problem : LoRa for an Off - Grid Alpine Hut</a></li>
<li><a href="https://news.ycombinator.com/item?id=50793627">No Internet , No Problem : LoRa for an Off - Grid Alpine Hut</a></li>
<li><a href="https://www.youtube.com/watch?v=gqAsWtIjHUY">Texting with Zero Cell Service? What a Meshtastic Idea! LoRa and...</a></li>

</ul>
</details>

**标签**: `#LoRa`, `#IoT`, `#off-grid`, `#wireless-networking`, `#hardware`

---

<a id="item-tech-news-9"></a>
### [GitHub 需建立集体审核机制应对 AI 垃圾 PR](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) ⭐️ 7.0/10

2026 年 12 月 7 日，woodruffw 在博客中提出 GitHub 需要集体审核原语，以帮助维护者对抗人工智能代理产生的自动化、低质量拉取请求。文章认为，AI 生成的垃圾 PR 与过期贡献正成为开源维护者面临的日益严峻的问题，并给出了具体分析和解决方案。尽管现有材料未披露方案细节，但其核心主张是通过集体审核机制让社区协作管理不受欢迎的贡献。该议题在 Hacker News 上引发了大量讨论，反映出开源社区对这一问题的广泛关注。

hackernews · woodruffw · 12月7日 16:54 · [社区讨论](https://news.ycombinator.com/item?id=50797440)

**「背景」** 在开源维护中，GitHub 默认只提供仓库级别的审核选项，维护者无法跨项目共享封禁或限制决策。William Woodruff 因此提出为 GitHub 增加集体审核原语，例如订阅共享的屏蔽列表，让多个开源项目协作应对自动化垃圾拉取请求。这类需求源于 AI 代理和脚本大量生成低质量、无人维护的拉取请求，而单仓库的本地规则难以应对跨仓库的滥用。

**「对开源维护者的影响」** 如果不引入集体审核原语，开源维护者将继续面临 AI 生成 PR 造成的负担加剧与项目收缩：curl 已关闭漏洞赏金计划，到 2025 年中仅 5% 报告为真实漏洞且约 20% 疑似 AI 生成，同时 Tidelift 调查显示 60% 的开源维护者感到倦怠或超负荷。

**「社区讨论」** 评论区普遍认同自动化代理产生的低质量 PR 问题，有用户引用 gharchive 数据称某日 99% 的用户每天只向 1 个非自己维护的仓库提 PR，提 5 个以上仓库者几乎全是机器人或脚本。有人建议限制未注册机器人、对过期 PR 实行扣分制度，也有项目如 Lean 直接自动关闭未经批准的 PR；同时有提醒称集体审核需要明确的社区标准，以免在不同社区间误伤正常贡献者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/b/axcju9LLrS-Cr-4d">Уильям Вудрафф предложил GitHub общие списки... | Дзен</a></li>
<li><a href="https://en.andros.dev/blog/e83e9103/i-closed-pull-requests-and-issues-on-my-projects-and-im-happier/">I closed pull requests and issues on my projects... | Andros Fenollosa</a></li>
<li><a href="https://dctechpulse.com/blog/2026-04-20-dc-devs-face-ai-bug-flood-mythos--open-source-st/">DC Devs Face AI Bug Flood: Mythos &amp; Open Source ... | DC Tech Pulse</a></li>

</ul>
</details>

**标签**: `#github`, `#open-source`, `#moderation`, `#ai-agents`, `#software-engineering`

---

<a id="item-tech-news-10"></a>
### [GitHub 开放 Copilot Fusion 模型路由](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub 宣布 Copilot Fusion 向所有 Copilot 套餐正式开放，该功能按每轮任务自动选择模型，并分为三档强度。GitHub 称，Fusion Max 在 Artificial Analysis 编程智能体指数中排名第一，单任务成本约为 Claude Code 搭配 Opus 5.5 的三分之一。费用按所用模型的标准费率计算，付费套餐在 2026 年底前可享受七折优惠。

telegram · zaihuapd · 12月8日 00:23

**「背景」** GitHub Copilot Fusion 是 GitHub Copilot 中用于在 Anthropic 与 OpenAI 模型之间自动编排与路由的功能，于 2026 年 10 月 28 日面向 Copilot 用户推出。第三方基准 Artificial Analysis 的 Coding Agent Index 显示，Copilot Fusion Max 得分为 60，比 Claude Code 搭配 Opus 5.5 Max 低 2 分，但每任务平均 API 成本约为后者的一半，token 使用约一半，耗时少约 40%。

**「影响」** Copilot 付费套餐用户可在 2026 年底前以标准模型费率的七折使用该模型路由功能，从而降低单任务成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost">GitHub Copilot Fusion orchestrates Anthropic and OpenAI ...</a></li>
<li><a href="https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/">Route and orchestrate models with GitHub Copilot Fusion</a></li>

</ul>
</details>

**标签**: `#GitHub Copilot`, `#AI coding agents`, `#model routing`, `#software engineering`, `#technology news`

---

<a id="item-tech-news-11"></a>
### [阿里巴巴发布 HappyWan 视频生成模型，最长 45 秒](https://www.happywan.cn/) ⭐️ 7.0/10

阿里巴巴发布了新一代视频生成模型 HappyWan，单次生成最长可输出 45 秒连续视频。该模型最多支持 70 个参考输入；据接入方介绍，这些输入包括 50 张图片、10 段视频和 10 段音频。视频输出支持 480P、720P 和 1080P 分辨率。发布信息未包含技术细节、训练数据或基准测试结果。

telegram · zaihuapd · 12月8日 01:11

**「背景」** HappyWan 是阿里云百炼（Model Studio）推出的一体化参考视频生成模型，支持文生视频、图生视频（首帧、尾帧或首尾帧）、参考生视频和视频扩展等模式，输出分辨率包括 480P、720P 和 1080P，默认帧率为 24 fps。其“参考输入”机制允许用户用最多 70 个素材（50 张图片、10 段视频和 10 段音频）来引导角色、场景、动作、风格以及对话、音乐和音效的生成，从而在单次生成中产出最长 45 秒的连续视频。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan">Alibaba Cloud Model Studio:happywan</a></li>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-api-reference">HappyWan - Video Generation API Reference - Alibaba Cloud</a></li>
<li><a href="https://technode.com/2026/12/08/alibaba-launches-happywan-video-model-with-45-second-generation-and-70-reference-inputs/">Alibaba launches HappyWan video model with 45-second ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#video generation`, `#Alibaba`, `#machine learning`, `#multimodal`

---

<a id="item-tech-news-12"></a>
### [微软发布基于阿里千问 3.5 的本地安卓操作模型 Sico-GUI](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

微软于当地时间 12 月 5 日发布开源模型家族 Sico-GUI，可截取安卓屏幕、识别界面并按指令完成点击、滑动或输入，从而替用户操作应用。该模型有 8 亿至 90 亿参数四种规格，基于阿里千问 3.5 开发，而非微软自研 Phi 系列。在 AndroidWorld 的 116 项任务测试中，最大模型完成 61.5%，最小模型仅完成 29%。四款模型以 MIT 协议在 Hugging Face 免费开放下载，但需额外配置才能在真机运行。

telegram · zaihuapd · 12月8日 06:05

**「背景」** 阿里千问 3.5 是阿里巴巴开源的大语言模型版本，而微软此前在小型模型上更多使用自研 Phi 系列。AndroidWorld 是用于评测安卓 GUI 智能体的基准，要求模型依据屏幕截图在应用内完成多步操作任务。

**「影响」** 安卓 GUI 自动化与移动 AI 智能体开发者可免费获得 MIT 许可的四种规模 Qwen 3.5 微调模型，但真机运行需自行完成额外配置，且最小模型在 AndroidWorld 上仅完成 29% 的任务。

**标签**: `#AI`, `#GUI automation`, `#Android`, `#open source`, `#Microsoft`

---