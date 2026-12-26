---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [谷歌发现 Debian anacron 后门可 root 执行代码](#item-tech-news-1) ⭐️ 10.0/10
2. [vLLM 0.36.0 发布：新模型、多模态与 KV 缓存优化](#item-tech-news-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布：Rust 与 WebAssembly 重写](#item-tech-news-3) ⭐️ 7.0/10
4. [Grug Brained Developer：简单设计对抗软件复杂性](#item-tech-news-4) ⭐️ 7.0/10
5. [NixOS 用户发现伪装成 Nix 更新服务的后门](#item-tech-news-5) ⭐️ 7.0/10
6. [日本数字厅被入侵 30 万人信息或泄](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发现 Debian anacron 后门可 root 执行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 10.0/10

谷歌安全团队在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本。该后门允许攻击者以 root 权限运行特定的 4 KB 载荷，自 2025 年 12 月起存在，并隐藏在一项错误修复代码中。载荷具体内容未知，团队推测其用于加载更多代码。谷歌已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景信息」** Anacron 是一个用于在非持续运行系统上定期执行任务的调度器，通常以 root 权限运行，因此其被植入后门会直接带来 root 级代码执行风险。该漏洞被编号为 CVE-2026-159651，属于供应链攻击；Ubuntu 26.10（Stonking）默认携带受影响版本 2.3-46 至 2.3-53（含 2.3-50ubuntu1），Kali Linux 和 Raspbian Testing 也受影响，而 Debian 稳定版和 Ubuntu LTS 不受影响。

**「影响」** 受影响系统的管理员应检查实际安装的 anacron 版本（例如使用 \`dpkg -l anacron\`）并优先应用修复，因为 Debian anacron 2.3-46 至 2.3-53、Ubuntu 26.10 的 2.3-50ubuntu1 等版本可被有限权限的攻击者利用，以 root 身份执行 4 KB 载荷。载荷内容尚未公开，因此具体利用方式仍有不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://borncity.com/blog/2026/12/25/backdoor-in-debian-anacron-seit-2025/">Backdoor in Debian anacron seit 2025Borns IT- und Windows-Blog</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#Debian`, `#backdoor`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [vLLM 0.36.0 发布：新模型、多模态与 KV 缓存优化](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM v0.36.0 正式发布，包含 1055 个提交，来自 427 位贡献者，其中 107 位为新贡献者。本版本新增多项模型与多模态支持，包括 Qwen4 MoE 在 NVIDIA、AMD ROCm 和 Intel XPU 上的支持，Amazon-FMR Ergo、Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex 等。注意力、KV 缓存与投机解码获得多项优化，如 Hopper SM90 上通过 FlashAttention 4 实现原生 FP8-KV 注意力、NVFP4 KV 缓存、CAKE 后端以及 Intel XPU 扩展 KV 缓存。NVIDIA 性能有显著提升，例如 GLM-5.3-Flash 专用解码端到端吞吐提升 11.8–12.0%，Humming WNA16 线性替换使端到端吞吐提升 1.1–3.4 倍。此外，Rust 前端与 API 新增 Anthropic 消息接口、beam search 和 gRPC 事件流，构建改为 cp311-abi3 wheel 标签并更新 ROCm 10.1、CUDA 13 等依赖。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是一个广泛使用的开源 LLM 推理引擎，用于高效部署大语言模型和多模态模型。该版本延续了对 NVIDIA、AMD、Intel 等硬件的适配，并持续优化注意力机制、KV 缓存与投机解码，以降低推理延迟并提高吞吐。

**「影响」** 对于使用默认 PyPI wheel 的用户，v0.36.0 面向 CUDA 13.2，ROCm 10.1 与 XPU 用户需使用对应的 extra-index 安装源；NVIDIA Hopper 用户可在 GLM-5.3-Flash 等路径上获得最高 12.0% 的端到端吞吐提升，或在 Humming WNA16 路径上获得 1.1–3.4 倍吞吐提升。

**标签**: `#vllm`, `#llm-inference`, `#open-source`, `#ai`, `#hardware-acceleration`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 与 WebAssembly 重写](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 是去中心化点对点平台的一次重大发布，使用 Rust 语言重写，并支持 WebAssembly。该项目由 Ian Clarke 发起，但它并非早期 2000 年代的 Java 版 Freenet：原项目已更名为 Hyphanet，而 Locutus 项目现在使用 Freenet 名称。此次 1.0 版本标志着开源网络与抗审查技术的显著里程碑。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 是一个去中心化网络平台，最初由 Ian Clarke 于 2000 年代初以 Java 实现，后旧项目更名为 Hyphanet；新 Freenet（此前名为 Locutus）采用 Rust 重写，并将应用编译为 WebAssembly 运行在点对点节点上，无需中心服务器或区块链。2026 年 12 月 25 日发布的 1.0 版本是这一长期项目的里程碑，官方应用目录 Atlas 已收录超 180 项应用。

**「对开发者与用户的影响」** Freenet 1.0 使开发者能够构建无需集中服务器、不可关闭且不追踪用户的实时 Web 应用，并通过 WebAssembly 在浏览器中运行，从而降低基础设施成本并增强抗审查能力；但当前版本在卸载时可能残留 root 所有的符号链接，会增加普通用户的尝试风险。

**「社区讨论」** 社区评论指出，今日被称为 Freenet 的项目并非早期 Java 版 Freenet（后者已更名 Hyphanet），而是 Ian Clarke 的 Rust 重写项目 Locutus 改名而来。部分用户担心若匿名性不足则缺乏独特卖点，还有 macOS 用户反映服务卸载后仍残留 root 所有的符号链接，认为当前版本过于侵入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://www.ic.work/article/freenet-1-0-released-serverless-realtime-network">Freenet 1.0 正式发布，无服务器实时网络收录超 180 项应用但不保证匿...</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://freenet.org/">Freenet</a></li>

</ul>
</details>

**标签**: `#freenet`, `#peer-to-peer`, `#decentralization`, `#open-source`, `#rust`

---

<a id="item-tech-news-4"></a>
### [Grug Brained Developer：简单设计对抗软件复杂性](https://grugbrain.dev/) ⭐️ 7.0/10

《The Grug Brained Developer》是一篇 2022 年发布的讽刺性文章，以原始人“grug”的口吻批评软件复杂性和过度设计。文章核心主张是“复杂性非常非常坏”，提倡简单、直观、低抽象的设计，并强调“表达式复杂度原则”：表达式越多，复杂度越高。它建议开发者少用复杂框架和魔法抽象，多用简单数据、函数和显式逻辑，以便未来维护者能够理解和修改。这篇指南虽不是新消息，但在软件工程社区被广泛引用，成为讨论降低复杂度和提高可维护性的经典文本。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是一篇以原始人“grug”口吻写成的讽刺性软件工程文章，最初于 2022 年发布，主题是反对软件复杂性。文章把复杂性描绘成进入代码库的“精神恶魔”和“顶级掠食者”，认为它是最大的敌人，主张简单、少抽象的代码风格。该文常被开发者用作理解过度工程化风险的入门材料。

**「社区讨论」** 社区评论中多数人认同简单和考虑未来维护者的价值，例如将文章推荐给初级程序员；但也有人反对，指出 spaghetti 代码往往源于过少的抽象和架构，而非过多，说明“复杂性”的定义和实践边界仍存在分歧。

<details><summary>参考链接</summary>
<ul>
<li>The Grug Brained Developer</li>
<li>Translation of grugbrain.dev into English · GitHub</li>
<li>The Grug Brained Developer (grugbrain.dev) | Tech Bytes</li>

</ul>
</details>

**标签**: `#software engineering`, `#complexity`, `#best practices`, `#developer productivity`, `#architecture`

---

<a id="item-tech-news-5"></a>
### [NixOS 用户发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在官方论坛报告，其笔记本电脑上发现一个伪装成 Nix 更新服务的后门。该后门被描述为静态链接的 Go 二进制文件，理论上可感染任何 Linux 发行版，并不限于 NixOS。目前尚无证据表明攻击针对官方 Nix 频道或分发机制，社区更怀疑是通过 \`curl \| sh\` 安装脚本或恶意 npm/PyPI 包等第三方渠道引入。相关讨论聚焦于 Linux 软件供应链风险，以及用户绕过发行版仓库直接执行远程脚本的普遍做法。由于原始报告细节有限，事件的确切植入路径和是否与 NixOS 特有配置相关仍不确定。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景」** NixOS 是一个基于 Nix 包管理器的 Linux 发行版，通常通过声明式配置和官方 channel 安装软件；但用户级 systemd 服务可以启动用户目录中的任意程序。本次事件中，用户在 \`~/.local/share/nix/nix-update\` 发现一个 12 MB 的 Go 二进制文件，并配有 \`~/.config/systemd/user/nix-update.service\` 用户服务，伪装成 Nix 更新组件。目前没有证据表明该恶意程序通过官方 Nix channel 分发，更可能来自用户手动执行的可疑安装脚本或其他第三方来源。

**「影响」** 对 NixOS 用户而言，此次事件的中短期影响主要是提醒而非证明官方渠道已被入侵：应重点审查第三方 \`curl \| sh\` 安装脚本和来源不明的二进制。

**「社区讨论」** 社区评论普遍认为该问题并非 NixOS 独有，而更可能是用户通过 \`curl \| sh\` 脚本或恶意软件包自行引入的静态链接 Go 程序；也有用户借此质疑现有操作系统在“当前安全危机”下的防护能力，并呼吁重新评估传统软件来源的安全假设。

<details><summary>参考链接</summary>
<ul>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>
<li>Found a backdoor on my NixOS laptop disguised as a &quot;nix-update&quot; service? - Help - NixOS Discourse</li>

</ul>
</details>

**标签**: `#security`, `#NixOS`, `#backdoor`, `#malware`, `#Linux`

---

<a id="item-tech-news-6"></a>
### [日本数字厅被入侵 30 万人信息或泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日通报，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄。其中约 9000 人的个人编号和 1.1 万人的账户号码受影响。该厅于 12 月 19 日检测到异常并当天停用相关服务。目前尚未确认出现二次损害，服务争取在明年 1 月尽早恢复，相关数字可能随调查变动。

telegram · zaihuapd · 12月25日 09:10

**「背景：Mynaportal 与相关电子政务系统」** Mynaportal（マイナポータル）是日本数字厅运营的面向居民的在线行政手续门户，与个人编号（My Number）制度关联，可办理电子申请等手续。此次涉及的另一系统“法人设立等一站式服务”则面向企业开办手续。两者均通过 Mynaportal 提供服务，因此可能涉及姓名、住址、个人编号和账户号码等个人信息。

**「影响」** 上述服务的使用者中约 30 万人可能面临个人信息泄露风险，其中约 9000 人的个人编号和 1.1 万人的账户号码被卷入，虽暂未发现二次损害，仍需警惕身份冒用和账户盗用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digital.go.jp/press/20261225_01">マイナポータルを利用した电子申请システム及び法人设立等ワンストッ...</a></li>
<li><a href="https://www.itmedia.co.jp/enterprise/articles/2612/25/news090.html">マイナポータル関连システムに不正アクセス、约30万人分漏えいか 中断...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#government IT`, `#Japan`, `#privacy`

---