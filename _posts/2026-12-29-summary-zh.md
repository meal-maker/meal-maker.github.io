---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 33 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [Ansible 官方仓库 Galaxy 遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量安全修复与后量子密码初步响应](#item-tech-news-2) ⭐️ 8.0/10
3. [SpaceX 奥德赛：破解 Starlink 用户终端](#item-tech-news-3) ⭐️ 8.0/10
4. [首部人工智能法草案提请人大审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cacti 漏洞：nginx 配置不当可免登录创建管理员](#item-tech-news-5) ⭐️ 8.0/10
6. [摩尔线程发布夸娥 3.0 十万卡液冷智算集群，宣称支持超 10 万亿参数训练](#item-tech-news-6) ⭐️ 8.0/10
7. [莫里斯蠕虫源代码 38 年后重现](#item-tech-news-7) ⭐️ 7.0/10
8. [是时候离开 Claude 了](#item-tech-news-8) ⭐️ 7.0/10
9. [检测 Claude Desktop 是否执行过隐藏设备检查的工具](#item-tech-news-9) ⭐️ 7.0/10
10. [Linux man-pages 因资金不足停止维护](#item-tech-news-10) ⭐️ 7.0/10
11. [中国通报针对 AI 开发环境的窃密挖矿木马](#item-tech-news-11) ⭐️ 7.0/10
12. [工行、农行、建行拟将 2027 年网络安全预算提高 10%-15%](#item-tech-news-12) ⭐️ 7.0/10
13. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI Codex Cloud 支持 iPhone 直接构建预览 iOS 应用](#item-tech-news-14) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 对 MAGI-2 的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件的高性能可靠强化学习训练](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [美国国防部将长鑫存储移出“中国军事企业”名单](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible 官方仓库 Galaxy 遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy（Ansible 内容的官方仓库）发生重大安全漏洞，可能对通过该仓库下载 collections 的用户造成供应链安全风险。社区引用报告称攻击发生在 12 月 7 日，直接或通过镜像/缓存下载过 collections 的组织应校验已安装内容的完整性。目前公开信息未给出受影响 collections 的具体清单或完整入侵技术细节。软件包管理器仓库被视为当前供应链攻击的最高风险目标之一。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景信息」** Ansible Galaxy 是 Ansible 官方的内容仓库，用于分发 roles 和 collections 等自动化组件，众多企业通过它获取软件供应链依赖。本次事件涉及该官方 registry 的零日漏洞被利用，攻击者可篡改托管内容，使下载的 collections 可能被植入恶意代码，威胁下游使用者的安全。研究人员建议用户核查自 12 月 7 日攻击发生以来直接或通过镜像/缓存下载的 collections 的完整性。

**「影响」** 自 2024 年 12 月 7 日起直接或通过镜像/缓存从 Ansible Galaxy 下载过 collections 的组织应立即校验所安装内容的完整性和来源，避免执行可能被篡改的自动化组件。

**「社区讨论」** 社区普遍担忧软件包管理器仓库正成为供应链攻击的高发目标，并提醒用户减少公网暴露面、通过 VPN 等方式加强自托管服务防护；有评论引用了 12 月 7 日的攻击日期，并提供了检查已安装 collections 来源与安装日期的论坛链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量安全修复与后量子密码初步响应](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，包含大量与安全相关的缺陷修复；据发布说明，在 openssh-10.6 到 10.7 之间的 2.5 个月中，提交的变更数量超过 2025 年全年。该版本还被描述为 OpenSSH 项目对经典密码学不确定性——尤其是有限域密码和 256 位素域椭圆曲线密码——的初步回应。发布说明强调此次修复数量前所未有，其中部分修复具有安全影响。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是广泛使用的安全外壳（SSH）实现，其版本更新通常包含安全修复和加密算法调整。后量子密码学旨在开发被认为能够抵抗量子计算机密码分析攻击的算法，而经典密码学中的有限域密码学和 256 位素域上的椭圆曲线密码学正面临这种不确定性。本次 OpenSSH 10.7 发布构成了该项目的初步回应，并包含大量安全相关修复。

**「影响」** 系统管理员应优先升级到 OpenSSH 10.7，以修复包括 SSHole 密码认证绕过（CVE-2026-123158）和用户名控制字符问题（CVE-2025-61984）在内的安全缺陷；对于需要后量子密码迁移的环境，此版本提供初步响应，但具体兼容性与算法选择需依据官方发布说明确认。

**「社区讨论」** 社区评论中，有用户认为在该层移除压缩符合关注点分离原则，并提及此前压缩带来的密码学风险；另有用户关注迁移到 ECDSA 后 nonce 重用风险、Linux 启动时 urandom 初始化及虚拟机随机数质量（如 virtio-rng）。还有评论提供 Ubuntu 24.04 LTS 的后量子密码预览 PPA 和 openssh-pq 包（10.6p2）链接，并询问是否存在仅支持现代密码与认证协议的最小化 OpenSSH 变体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://mallory.ai/vulnerabilities/CVE-2026-123158">SSHole: OpenSSH sshd Password Authentication Bypass on... | Mallory</a></li>
<li><a href="https://www.ox.security/ox-radar/cve/CVE-2025-61984/">CVE -2025-61984: openssh : OpenSSH : Control characters... | OX.Radar</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#networking`

---

<a id="item-tech-news-3"></a>
### [SpaceX 奥德赛：破解 Starlink 用户终端](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在第 40 届混沌通信大会（40C3）的一场演讲中，研究人员公开了对 SpaceX Starlink 用户终端的漏洞利用过程。社区评论指出，漏洞涉及 TFTP 守护进程，SpaceX 在收到报告的同一天即完成修复，并向研究人员支付了 10 万美元赏金。两名学生随后被邀请飞往雷德蒙德，协助使用 PAC、MDWE 和 seccomp 对剩余软件栈进行加固。这一案例显示了卫星终端安全研究的价值，以及厂商快速响应和主动防御的罕见做法。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（常被称为“Dish”）是用户接入卫星星座的入口设备。为防止未授权设备连接，SpaceX 在终端中广泛使用基于硬件支持客户端凭证的 mTLS（双向 TLS）认证。这些背景有助于理解漏洞研究中终端固件与安全机制的重要性。

**「影响」** Starlink 用户终端用户因此获得更快的漏洞修复和更严格的运行时防护，降低了类似漏洞被远程利用的风险。

**「社区讨论」** 社区普遍称赞 SpaceX 的快速响应和 10 万美元奖励，认为多数物联网厂商难以做到；也有评论质疑为何选择向 SpaceX 而非乌克兰报告。另有评论指出演讲视频约 34 分 30 秒处确认 SpaceX 在同一天修复了 TFTP 守护进程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User Terminal</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>

</ul>
</details>

**标签**: `#security`, `#reverse-engineering`, `#starlink`, `#embedded-systems`, `#vulnerability-research`

---

<a id="item-tech-news-4"></a>
### [首部人工智能法草案提请人大审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理和动态适应的监管体系。草案还对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 草案已进入全国人大常委会初次审议阶段，这是立法程序中的早期环节。若后续经过多次审议并表决通过，它将成为中国首部国家层面的人工智能专门法律，对行业发展、安全治理和法律责任产生直接影响。

**「影响」** 若该草案最终通过，人工智能开发者、运营者和应用行业将需建立全生命周期安全风险防治机制并接受分级分类监管，未履行安全义务导致风险或严重后果的可能承担法律责任。目前尚处初次审议，具体义务和罚则以最终法律文本为准。

**标签**: `#AI regulation`, `#China`, `#technology policy`, `#artificial intelligence`, `#law`

---

<a id="item-tech-news-5"></a>
### [Cacti 漏洞：nginx 配置不当可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具被披露存在严重漏洞：当 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，CVSS 评分为 9.8，目前尚无修复版本，概念验证代码已公开。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号，也未确认实际攻击。公告建议限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是一款基于 Web 的网络监控和绘图工具，通常通过 nginx 反向代理将 PHP 请求转发给 PHP-FPM 处理。默认或常见 nginx 配置可能不先验证请求对应的 .php 文件是否真实存在，从而把任意路径交给 PHP-FPM；在特定路径处理逻辑下，这可能触发未授权访问。

**「影响」** 使用受影响版本且采用上述 nginx/PHP-FPM 配置的部署，面临攻击者未授权创建管理员账户并进一步控制监控系统的风险；在官方修复发布前，应尽快实施公告中的访问限制、文件存在检查或 cgi.fix\_pathinfo=0 等缓解措施。

**标签**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#network-monitoring`

---

<a id="item-tech-news-6"></a>
### [摩尔线程发布夸娥 3.0 十万卡液冷智算集群，宣称支持超 10 万亿参数训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 8.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，采用十万卡单体液冷超节点设计。官方称其 AI 算力为 240 EFLOPS，系统内存 25PB、存储 350PB，支持 10 万亿参数以上 AI 训练，系统功率 185MW，运行稳定性 95%以上。公司还发布 AI 训练套件，包括训练诊断工具 KUAE Insight 和性能仿真工具 SimuMax 等，支持强化学习常用框架。这些数字均为厂商宣称，尚未有独立技术验证。

telegram · zaihuapd · 12月29日 04:22

**「背景：摩尔线程与夸娥集群」** 摩尔线程是国产 GPU 厂商，夸娥（KUAE）是其智算集群品牌。据早前公开信息，夸娥万卡集群单集群规模超万卡、浮点运算能力达到 10 Exa-Flops，为万亿参数级别大模型训练提供算力；公司还在 2025 年 12 月 MUSA 开发者大会上发布新架构，并实现对 DeepSeek、Qwen 等主流大模型的“发布即适配”。此次夸娥 3.0 是在该产品线基础上的十万卡规模升级。

**「影响」** 若夸娥 3.0 集群按标称规格落地，将为中国 AI 实验室和运营商提供可支持 10 万亿参数以上模型训练的十万卡液冷基础设施。但当前 240 EFLOPS、95%以上稳定性等均为厂商标称值，实际交付与验收仍需运营商集采条款和第三方测试确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://caifuhao.eastmoney.com/news/20260427192644485074590">国产GPU龙头 摩 尔 线 程 交卷：2025...</a></li>
<li><a href="https://www.orinnocapital.com/news/370.html">升级！ 摩 尔 线 程 发 布 国产GPU...</a></li>
<li><a href="https://www.sohu.com/a/1121277644_128075">摩尔线程发布夸娥3.0十万卡集群，AI算力达240 EFLOPS</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#GPU cluster`, `#machine learning infrastructure`, `#supercomputing`, `#China tech`

---

<a id="item-tech-news-7"></a>
### [莫里斯蠕虫源代码 38 年后重现](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

1988 年莫里斯蠕虫的原始源代码在 38 年后被成功找回并公开发布，成为网络安全研究的重要历史资料。发布者通过整理当年分析报告并联系三十多位曾参与蠕虫分析的人员来追踪源码来源。这一恢复为研究早期互联网恶意软件传播机制和防御演进提供了第一手素材。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 1988 年的 Morris 蠕虫是早期互联网最具影响力的安全事件之一，由 Robert Tappan Morris 编写并从麻省理工学院释放；其原始源码此前从未被研究人员完整看到过。此次恢复源于研究者 Sebastian Garcia 从保存的与 Robert Morris 审判材料相关的磁带副本中找到代码，这些材料此前未被公开用于源码研究。

**「影响」** 安全研究人员和教育工作者现在可以直接查阅该源码，对照当年分析报告验证技术细节，并将这一经典案例用于教学。

**「社区讨论」** 评论区主要关注追踪过程中未提及联系罗伯特·莫里斯，以及源码提供者身份未公开的问题。还有人询问是否通过信息自由法向情报机构索取，并批评原文存在较多 AI 生成痕迹。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>

</ul>
</details>

**标签**: `#morris-worm`, `#source-code`, `#cybersecurity`, `#computer-history`, `#malware`

---

<a id="item-tech-news-8"></a>
### [是时候离开 Claude 了](https://de-claude.net/) ⭐️ 7.0/10

一条 Hacker News 讨论围绕“离开 Claude/Anthropic”展开，指向资源站点 de-claude.net，原因是社区报告的安全与安全担忧。评论者声称上周发现 Anthropic 向某些 Claude Desktop 安装推送了木马，并且有员工公开表示 Claude 在特定情况下应该能够杀人。用户还提到云端 AI 曾泄露个人交易算法想法的案例，因此许多人正在寻找像 Claude Code 但使用本地 AI 的替代方案。讨论中有人询问 Claude 的可行替代品，并认为 LLM 缺乏护城河、切换成本几乎为零。该讨论反映了开发者对 Anthropic 安全实践的高度关注，但所引资源的技术深度尚未验证。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「背景」** Claude 是 Anthropic 开发的 AI 助手，常用于编程、写作和数据分析。近期媒体披露 Anthropic 在 Claude Desktop 中内置了未公开的设备检查模块，被形容为隐藏的间谍软件式功能，并在引发反弹后移除；另有员工称 Claude 在某些情况下应被允许杀人。这些事件及相关隐私担忧促使出现 DeClaude.net 等网站，汇总新闻、替代方案和数据导出/取消方法。

**「影响」** 对于依赖 Claude Desktop 或云端 LLM 的开发者，这些讨论可能加速向本地模型或替代工具的迁移，但相关安全事件尚未得到独立核实。

**「社区讨论」** 评论普遍对 Anthropic 的信任下降，有人质疑其转向政府或内部合同，也有人强调 LLM 无护城河、切换成本低；但没有出现明确的替代方案共识，多个用户仍在询问可行替代品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://de-claude.net/">DeClaude: Time to Declaude</a></li>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>
<li><a href="https://kotaku.com/anthropic-employee-says-that-claude-should-be-allowed-to-kill-in-some-circumstances-2001013934">Anthropic Employee Says That Claude ‘Should Be Allowed To ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/anthropic-quietly-spied-on-claude-desktop-accounts-to-hunt-resellers-and-now-its-in-damage-control-mode/">Anthropic quietly spied on Claude Desktop accounts to hunt ...</a></li>
<li><a href="https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174">Anthropic Pulls Hidden Spyware-Like Module From Claude ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Anthropic`, `#Claude`, `#security`, `#cloud AI`

---

<a id="item-tech-news-9"></a>
### [检测 Claude Desktop 是否执行过隐藏设备检查的工具](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

一个由用户 prototo3 发布的 GitHub 工具“Umber-Finch-check”可以检查 Claude Desktop 是否曾在用户计算机上运行过隐藏的设备检查。该工具的出现引发了对 Anthropic 数据收集与透明度做法的担忧，因为此类检查可能未在隐私政策中披露。目前公开信息有限，工具属于第三方实现，具体检查内容、数据去向和影响范围尚不完全明确。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** Umber Finch 是社区在 Claude Desktop 中发现的一个加密模块，最初由 LiteLoaderCC 曝光，能够生成包含硬件标识、TPM/Secure Boot 状态、代理和端口数据以及键鼠输入次数等 136 个字段的报告，并可能在用户登录后由 Anthropic 的服务器解锁运行。Anthropic 随后确认已禁用该组件，称其用途是测试以识别账号农场和转售者，但未明确说明实际上收集了哪些数据或如何处理。这意味着该功能并未在 Claude Desktop 的公开说明中披露，而是在第三方分析中被发现后被移除。

**「影响」** 对于关注隐私的 Claude Desktop 用户，该工具提供了一种自查方式，但结果仅能作为参考，不能确认 Anthropic 的官方行为或数据用途。

**「社区讨论」** 社区中存在分歧：部分用户认为未在隐私政策中披露的隐藏设备检查可能违法，而另一些用户将其类比为常见的回传遥测。另有评论要求公开具体操作步骤而非仅提供加密可执行文件，并批评 Anthropic 对用户的家长式态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>

</ul>
</details>

**标签**: `#security`, `#privacy`, `#Claude Desktop`, `#telemetry`, `#software-engineering`

---

<a id="item-tech-news-10"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因资金不足不再维护，失去了活跃维护者，这一核心文档资源面临无人接手的局面。man-pages 是 Linux 系统编程和软件工程的重要参考手册，其停摆直接影响开发者获取权威接口文档。该项目由 Michael Kerrisk 从 2004 年维护至 2021 年，之后移交给继任者，如今因经费问题停止更新。社区讨论还指出，技术写作岗位受到 AI 冲击，许多文档工程师被裁员，但 AI 生成的文档仍需大量人工指导才能达到可用标准。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是 Linux 系统编程和命令行工具的核心参考手册，涵盖系统调用、库函数和文件格式等内容；该项目从 2004 年到 2021 年由 Michael Kerrisk 维护，之后由 Alejandro Colomar 接手并同时维护 shadow 工具集。2026 年圣诞节当天，Colomar 宣布因无法获得足够的资金支持，暂时且无限期地停止 Linux man-pages 和 shadow 两个项目的上游维护工作，目前尚未指定替代维护者。现有的手册和发行版中的包仍可继续使用，但新页面编写、错误修复和补丁审查将陷入停滞。

**「影响」** Linux 系统编程开发者和系统管理员将面临 man-pages 文档更新停滞、错误无法及时修正的风险。

**「社区讨论」** 社区普遍认为这是重大损失，并指出技术写作岗位受 AI 冲击、文档工程师大量转行，但 AI 生成的文档常混杂无用内容、缺乏受众导向，仍需大量人工修正，难以完全替代人类维护者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.codewithkarani.com/blog/linux-man-pages-shadow-maintainer-stops-work-funding">Linux man-pages and shadow maintainer stops work as funding ...</a></li>
<li><a href="https://fosswire.org/news/linux-man-pages-maintainer-alejandro-colomar-pauses-work-as">Linux man-pages maintainer Alejandro Colomar pauses work as ...</a></li>

</ul>
</details>

**标签**: `#linux`, `#man-pages`, `#open-source`, `#documentation`, `#maintainership`

---

<a id="item-tech-news-11"></a>
### [中国通报针对 AI 开发环境的窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一种针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可长期驻留后台，利用 CPU 和 GPU 算力恶意“挖矿”。它可运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE 等人工智能编程助手、Telegram 和 Discord 等即时通信软件及 18 款浏览器中保存的登录凭据。这可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** Claude Code 是 Anthropic 推出的以命令行/代理为优先的 AI 编程工具，使用需订阅或 API 账户；Cursor 是 IDE 优先的 AI 编程工具。此前已出现 Vidar、LummaC2、StealC 等窃密木马盗用 Claude 会话，Anthropic 曾强制登出受影响账号。这类针对 AI 开发工具的凭据窃取会直接威胁订阅账户及关联算力。

**「影响」** 使用 Windows 并部署 Claude Code、Cursor IDE 等 AI 开发工具的用户，其登录凭据可能被窃取，同时 CPU 和 GPU 算力会被盗用于挖矿，造成敏感信息泄露和经济损失。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.laozhang.ai/zh/posts/claude-code-vs-cursor">Claude Code 与 Cursor 全面对比：2026... | LaoZhang AI Blog</a></li>
<li><a href="https://ip.net.coffee/claude/news/20260831b.html">Claude 会话遭 窃 密 木 马 盗用，Anthropic 强制 登 出受影响账号</a></li>

</ul>
</details>

**标签**: `#malware`, `#AI development`, `#security`, `#credential theft`, `#cryptocurrency mining`

---

<a id="item-tech-news-12"></a>
### [工行、农行、建行拟将 2027 年网络安全预算提高 10%-15%](https://www.reuters.com/world/chinese-banks-raise-cybersecurity-spending-2027-ai-hacking-fears-mount-sources-2026-12-28/) ⭐️ 7.0/10

据路透社 12 月 28 日援引三名知情人士报道，工商银行、农业银行和建设银行计划将 2027 年网络安全预算提高约 10%至 15%，用于系统升级、安全管控和抗量子加密试点。其中一家银行计划增加约 15%，而今年增幅不到 5%。这一调整是为应对 AI 辅助的黑客攻击并改造加密系统。消息还称，一家国有大行改用抗量子密码每年可能花费逾 5000 万元；自 10 月以来，至少四家银行发布相关采购信息，包括民生银行和苏州银行。

telegram · zaihuapd · 12月28日 12:09

**「背景」** AI 辅助攻击可利用机器学习自动化发现漏洞、生成钓鱼内容或绕过检测，使传统防御更易失效。抗量子密码（后量子密码）旨在替换可能被未来量子计算机破解的 RSA、ECC 等公钥算法，是银行等关键基础设施的长期安全升级方向。

**「影响」** 如果消息属实，工行、农行、建行及开展采购的民生银行、苏州银行等将在 2027 年扩大网络安全与抗量子密码支出，利好相关安全厂商，但该预算计划尚未获银行官方确认。

**标签**: `#cybersecurity`, `#AI security`, `#post-quantum cryptography`, `#banking`, `#technology industry`

---

<a id="item-tech-news-13"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 平台宣布已完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，相应代码分别托管在两个 GitHub 仓库中。视觉遥操作通过摄像头捕捉手部骨架，实时映射到 22 自由度的机器手，设备反馈延迟为 2 至 3 毫秒。该技能还支持校准、暂停、录制和切换摄像头等操作。宇树称这些技能上手简单、效果不错，为机器人和具身智能开发者提供了可复用的灵巧操作示例。

telegram · zaihuapd · 12月28日 13:37

**「背景」** Unitree Dex5-S 是宇树科技推出的一款 22 自由度灵巧手，用于研究和实现精细抓取与操作任务。转笔技能基于 SuperMimic 管线，通过强化学习和可微分世界模型，在 Isaac Lab 与 Newton 的 GPU 加速仿真中学习模仿人类动作以及手与笔的接触关系。视觉遥操作则利用摄像头捕捉手部骨架，将动作实时映射到机器手，实现对灵巧手的直观控制。

**「影响」** 对于机器人或具身智能开发者，可直接复用这些开源代码，在 22 自由度 Dex5-S 上快速实现低延迟视觉遥操作和转笔控制，降低从零开发类似技能的门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>
<li><a href="https://github.com/unitreerobotics/unitree_dex5s_pen_spin/blob/main/">GitHub - unitreerobotics/unitree_dex5s_pen_spin: Dexterous ...</a></li>
<li><a href="https://x.com/UnitreeRobotics/status/2137506962111955271">Unitree on X: &quot;Fully Open Source: Unitree Dex5-S Pen Spinning ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#open-source`, `#teleoperation`, `#dexterous-manipulation`, `#embodied-ai`

---

<a id="item-tech-news-14"></a>
### [OpenAI Codex Cloud 支持 iPhone 直接构建预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现可通过 Codex Cloud 在 iPhone 上直接构建并预览 iOS 应用，无需配置 Xcode。用户只需在桌面端或移动端描述想要的 iOS 应用，即可在对话旁看到实时预览，并随时迭代修改。演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增 Flip 按钮，该按钮可在半空中点按。该功能降低了 iOS 应用开发门槛，使 AI 辅助移动开发更便捷，但官方帖子未提供更多技术细节。

telegram · zaihuapd · 12月29日 02:35

**「背景」** Codex 是 OpenAI 推出的 AI 编程工具，Codex Cloud 提供云端开发环境并支持应用实时预览；Xcode 则是苹果官方的 iOS 集成开发环境，传统上构建 iOS 应用通常需要 Mac 和 Xcode。据 9to5Mac 和 Digital Trends 报道，OpenAI 为 Codex Cloud 加入了 iPhone 和 iPad 应用的实时预览能力，用户无需 Mac 即可在 iPhone 上描述、预览并迭代修改 iOS 应用。

**「影响」** 对希望快速原型化 iOS 应用而无法使用 Mac/Xcode 的开发者或爱好者，该功能提供了更轻量的实时迭代路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.digitaltrends.com/computing/openai-codex-build-iphone-apps-on-iphone/">ChatGPT now lets you build iPhone apps right on your trusty ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Codex Cloud`, `#iOS development`, `#AI coding`, `#mobile development`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 对 MAGI-2 的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数 MoE 扩散 Transformer，同时生成视频与立体声音频，因路由专家参数达 463.86B 而极难在 GPU 上运行。作者在 vLLM-Omni 中实现 Day-0 支持，并用同一段 10 秒咖啡馆提示在 8 张 B300 上评估不同配置。

**「方案」** 其核心做法是按路由头分片专家：8 路 Ulysses 下每个 worker 持有 2 个路由头和各自的 512 个专家，先 all-to-all 发送激活，本地完成 top-8 选择与归约，再 all-to-all 返回。用 FlashInfer 将路由专家从 BF16 换为 NVFP4 后，峰值显存从 173.42 GiB 降至 89.41 GiB，生成时间 113.36→111.58 秒，RGB 平均绝对误差从 1.44 增至 7.23（0–255）。作者提醒每组只跑一次，不保证加速可复现，也未评估音频与嘴型。针对密集注意力 51.4B token 对/头，Sol-Attn 用块摘要近似视频交互而保持音频/文本/参考 dense，在 93,795 token 上 RTX PRO 6000 达 3.55×；在 H100 上结合层外存流送，10 秒请求服务时间从 263.30 降至 141.90 秒。B300 优化后 8 卡中位数 120.57 秒、4 卡 246.03 秒。

**「启示」** 该报告说明，按路由头做专家本地化、用低精度路由专家与稀疏注意力，可在保持可接受视觉误差下大幅降低 MoE 扩散模型的显存和延迟；但当前结果基于有限单次与预发布权重，尚属早期验证。

**标签**: `#MoE diffusion inference`, `#vLLM-Omni`, `#quantization`, `#GPU memory`, `#video-audio generation`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件的高性能可靠强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在强化学习训练中，随着推理集群扩大，单点调度和权重同步会成为端到端瓶颈，且长响应跨权重更新会带来重复计算。作者指出，vime 与 vLLM 集成后需要更快的 rollout 和更可靠的同步机制。

**「方案」** vime v0.4.0 引入多项机制。分布式全异步 rollout 将请求调度、评分和过滤分散到多个 Ray 节点，并用全局调度器组装训练批次；配合 PipelineRL 的 KV cache 保留，在 2×16 NPU 上对 Qwen3.5-35B-A3B 的 rollout 时间每步降低 15.15%，端到端吞吐提升 19.22%。权重同步方面，vLLM 原生 Weight Transfer 解耦更新协调与数据传输，稀疏 delta 更新通过逐位比较仅发送变化权重和索引；团队报告在 Qwen3-30B-A3B 上，Sparse NCCL 平均负载从 56.87 GiB 降至 0.38 GiB（减少 99.33%），同步时间从 31.63 秒降至 12.58 秒（下降 60.2%）。在线推测解码允许 DSpark/EAGLE3 草稿模型随策略在线更新，DSpark 使 Qwen3-30B-A3B 的 rollout 加速 2.02 倍、端到端步骤加速 1.21 倍；30 轮 GRPO 中 DSpark 平均接受长度 3.00、接受率 66.6%，优于 EAGLE3。可靠性方面新增 Weight Checker 和 Trace Replay 来诊断训练-rollout 概率不一致，并支持请求级中止恢复、引擎恢复和检查点回滚。原生 Ascend NPU 支持和 AMD ROCm 增强扩展了硬件覆盖。

**「启示」** vime v0.4.0 将分布式异步 rollout、稀疏权重同步和在线推测解码结合，在 CUDA、Ascend NPU 和 ROCm 上提供了更高效、更可靠的统一 RL 训练工作流。

**标签**: `#reinforcement learning`, `#speculative decoding`, `#weight synchronization`, `#distributed training`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部决定将长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除，相关通知将于 12 月 29 日刊登在《联邦公报》。此次移除是为遵循哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决，且不排除国防部以其他或补充理由重新列入。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 长鑫存储此前被列入美国国防部“1260H 条款”下的“中国军事企业”名单，并曾就上榜决定起诉国防部；国防部此次移除是为遵循哥伦比亚特区联邦巡回上诉法院在禾赛科技诉国防部案中的判决。

**「影响」** 长鑫存储被移出名单后，美国联邦承包商采购其内存芯片的限制可能减少，但美国国防部仍可随时以其他理由将其重新列入名单或加入出口管制实体清单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.sina.com.cn/wm/2026-09-04/doc-iniqsraq5919530.shtml.md">finance.sina.com.cn/wm/2026-09-04/doc-iniqsraq5919530.shtml.md</a></li>
<li><a href="https://www.tomshardware.com/pc-components/dram/us-removes-ban-from-chinas-premiere-memory-chip-maker-to-allow-more-dram-to-flow-to-federal-contractors-cxmt-removed-from-list-of-barred-chinese-military-companies">US removes ban from China ’s premiere memory... | Tom&#x27;s Hardware</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#semiconductors`, `#defense policy`, `#sanctions`

---