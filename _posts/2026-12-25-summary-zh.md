---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 30 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [上游 anacron 2.3-46 至 2.3-53 被发现植入后门](#item-tech-news-1) ⭐️ 9.0/10
2. [TLS 漏洞可构成完整零点击 AirDrop 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh 配 AMD RDNA3 Metal 驱动](#item-tech-news-3) ⭐️ 8.0/10
4. [黄仁勋：英伟达将成前沿 AI 模型公司](#item-tech-news-4) ⭐️ 8.0/10
5. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-5) ⭐️ 7.0/10
6. [Fireworks AI 评测称 DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra，成本约为 1/44](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能](#item-tech-news-7) ⭐️ 7.0/10
8. [腾讯混元发布并开源 Hy4.1 flash](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO 并转向京东纾困，地方国资 142 亿元承诺输血受阻](#item-finance-news-1) ⭐️ 8.0/10
2. [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 2.3-46 至 2.3-53 被发现植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

上游 anacron 的 2.3-46 至 2.3-53 版本被发现包含后门，该后门至少自 2025 年 12 月起存在。该后门提供本地权限提升（local privilege escalation）payload，影响 Ubuntu 26.10 和 Kali Linux 等发行版。攻击者需要能够向 /tmp 写入文件才能触发 payload。Debian 稳定版（trixie）中的 anacron 版本为 2.3-43，因此不受影响，但 Debian testing/sid 以及 Ubuntu 27.04 每日构建可能包含受影响版本。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于非 24 小时开机系统的计划任务工具，可补充 cron。上游 anacron 2.3-46 至 2.3-53 被植入后门，Ubuntu 26.10 中的打包版本为 2.3-50ubuntu1；该问题编号为 CVE-2026-159651，已在 2.3-53.1 修复。

**「影响」** Ubuntu 26.10 和 Kali Linux 用户若安装并运行 anacron 2.3-46 至 2.3-53 的受影响软件包，攻击者可在本地以 root 权限执行隐藏载荷，而 Debian 12、13 及 Ubuntu 26.04 等稳定版本不受影响。目前 CVE-2026-159651 已被记录，Debian 已移除相关软件包，Ubuntu 26.10 修复正在准备中。

**「社区讨论」** 评论者指出 Debian 稳定版（trixie）不受影响，但 Ubuntu 26.10 桌面版、27.04 每日构建和 Debian testing 可能受影响；有人质疑为何如此大的改动会被合并到老旧稳定包中，并担心存在橡皮图章式审查。另有评论提醒，仅查找 4096 字节的 /tmp 文件可能漏报，因为 anacron 会追加邮件头使文件增至约 4300 字节，建议用 sudo grep -laF &\#x27;Message-ID:1\_LbOyJPOl\_kNlU008ZLv4k\_Uym-q9aY08ZfuTlk0B0=&\#x27; /tmp/anacron-\* 检测。

<details><summary>参考链接</summary>
<ul>
<li>CVE-2026-159651: Anacron local root code execution via backdoor in job scheduler</li>
<li>CVE-2026-159651: Anacron local root code execution via backdoor</li>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li><a href="https://securityonline.info/anacron-backdoor-debian-ubuntu/">Anacron Backdoor in Debian and Ubuntu Can Run Code as Root</a></li>
<li><a href="https://cybersixt.com/originals/anacron-backdoor-cve-2026-159651">Anacron backdoor CVE-2026-159651 shipped in Debian and Ubuntu</a></li>
<li><a href="https://berryheberg.com/blog/anacron-backdoor-debian-ubuntu-26-10">Anacron: a backdoor hidden in Debian for a year, Ubuntu 26.10 ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [TLS 漏洞可构成完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

该文报道了一个从 TLS 漏洞出发的完整零点击 AirDrop 攻击链，可绕过用户交互对设备实施攻击。提供的来源条目未包含文章正文的版本、日期或具体技术步骤，因此无法确认漏洞细节与受影响范围。相关讨论明确指出，将该 AirDrop 利用与另一 PDF 查看器漏洞组合会构成严重威胁，并认为此类 PDF 漏洞在 iOS 上频繁出现。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 是苹果设备之间通过蓝牙和 Wi-Fi 自动发现并建立对等连接的文件传输功能，用户通常无需手动配置。0-click 漏洞指攻击者无需目标用户点击、确认或打开任何内容即可触发，常需组合多个漏洞形成利用链。本次研究涉及苹果 iOS 27.3 中已修复的 TLS 漏洞（CVE-2026-114015），攻击者利用损坏的证书和合法的验证记录绕过安全检查。

**「影响」** 运行未更新 iOS 27.3 的 iPhone 用户应立即升级到 iOS 27.3.1 或关闭 AirDrop，以阻止利用 CVE-2026-114015 的零点击漏洞链通过 TLS 握手缺陷自动打开恶意 PDF。

**「社区讨论」** 评论者质疑 iOS 为何特别容易受到这类 PDF 漏洞影响，并询问 PDF 查看器或相关库为何未被沙箱化；另一用户指出并非只有 iOS 存在此类 PDF 漏洞，并认为将 AirDrop 漏洞与 PDF 漏洞组合使用时“绝对致命”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/calif-builds-a-0-click-airdrop-chain-on-ios-27-3">Calif builds a 0-click AirDrop chain on iOS 27.3 - startuphub.ai</a></li>
<li><a href="https://securityonline.info/airdrop-zero-click-exploit-cve-2026-114015/">AirDrop Zero-Click Exploit Demo Takes Over iPhone</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-25-airdrop-zero-click-tls-chain/">How a TLS Flaw Unlocked a Zero-Click iOS AirDrop Attack Chain</a></li>
<li><a href="https://calif.io/research/airdrop">AirDrop Me If You Can - calif.io</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#0-click exploit`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh 配 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了一台基于非苹果 Arm 硬件（Thelio Astra）的 Hackintosh，并为其 AMD RDNA3 GPU 开发了自定义 Metal 驱动。由于苹果未公开 Metal 的 GPU 驱动规范，这项工作需要进行深度逆向工程和驱动开发。它表明即使在苹果转向自研芯片并逐步停止 Intel 支持之后，Hackintosh 在非苹果 Arm 平台上仍具备可行性。该自定义 Metal 驱动使 AMD RDNA3 GPU 能够在 macOS 上提供图形与计算支持。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Hackintosh 指在非苹果硬件上运行 macOS 的做法；Metal 是 Apple 的 GPU 图形与计算 API，官方通常只支持 Apple 芯片及部分 Intel Mac 上的 AMD GPU。随着 Apple 转向自研 Arm 芯片并逐步停止 Intel Mac 支持，传统 x86 Hackintosh 路线受到限制，因此 Jeff Geerling 在 Arm 系统（System76 Thelio Astra）上运行 macOS，并为 AMD Polaris、RDNA2 和 RDNA3 显卡开发 Metal 驱动，需要额外的逆向工程与驱动开发工作。

**「影响」** 对于希望在非苹果 Arm 硬件上继续使用 macOS 和 AMD RDNA3 GPU 的用户，这项成果展示了一条新的技术路径，但其驱动的公开发布状态与生产可用性尚不明确。

**「社区讨论」** 评论区中，georgeburdell 认为该方向与多数人需求相反，称苹果硬件一流而操作系统是短板。steelbrain 指出 Metal 缺少公开规范，建议作者运行 metal2vulkan 一致性测试套件；另一位用户则提到 Hackintosh 的存在会让支持人员更难排查问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#hackintosh`, `#arm`, `#metal`, `#gpu-drivers`, `#amd`

---

<a id="item-tech-news-4"></a>
### [黄仁勋：英伟达将成前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

英伟达 CEO 黄仁勋宣布，公司将转型为前沿 AI 模型公司，直接开发先进 AI 模型。此举意味着英伟达可能与其现有客户（如 OpenAI 和 Anthropic）形成竞争，同时公司正将芯片销售模式转向“硬件即服务”，即出租而非出售芯片。黄仁勋称，在存在终端用途问题的芯片上，英伟达将“出租”产品，并在整个供应链保留技术所有权。这一战略转变可能由芯片追踪的监管与市场需求推动，同时客户自研 GPU/ASIC 的趋势也构成压力。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达目前是 AI 训练与推理 GPU 的主要供应商，OpenAI、Anthropic 等前沿模型公司均依赖其硬件。前沿 AI 模型指性能最先进的大语言模型或多模态模型，开发成本极高。硬件即服务（HaaS）将芯片以订阅或按使用量租赁，而非一次性出售，可带来持续性收入。

**「影响」** 英伟达现有 AI 客户（如 OpenAI、Anthropic）将面对供应商同时也是竞争对手的局面，可能加速其自研芯片计划。但这一转型能否成功仍取决于能否吸引顶尖 AI 训练人才。

**「社区讨论」** 社区观点分歧：有评论认为这是将监管压力转化为订阅收入的巧妙举措，也担忧与客户竞争可能重蹈 3dfx 覆辙。另有观点指出 AI 训练人才稀缺是主要障碍，机器人等场景可能更需要本地推理而非云服务。

**标签**: `#Nvidia`, `#frontier AI`, `#AI models`, `#hardware as a service`, `#tech industry`

---

<a id="item-tech-news-5"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜。法院认为，这类眼镜外观与普通眼镜无异，佩戴者在公共场合拍摄旁观者时未获得明确同意，使他人难以察觉自己是否被录制，构成隐私风险。法院还指出，旁观者不应承担辨别普通眼镜与 Meta 眼镜、检查 LED 指示灯等额外负担。该裁决源于隐私组织提起的诉讼，针对的是 Meta 在荷兰的销售行为。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** Meta 自 2021 年起与 Ray-Ban 合作推出智能眼镜，并与 Oakley 合作生产；据美联社报道，去年其 AI 眼镜销量超过七百万副。这类设备外观接近普通眼镜，可被用于在他人不知情或未同意的情况下拍摄，引发隐私担忧。荷兰法院在周四裁决中认定该设备构成不可接受的隐私威胁，并立即禁止销售。

**「影响」** 该禁令将阻止荷兰消费者通过官方渠道购买 Meta 智能眼镜，并迫使 Meta 调整其在荷兰的销售与合规策略。

**「社区讨论」** 评论区中，有用户赞同法院对旁观者难以察觉被拍摄的分析，并指出荷兰刑法已禁止隐蔽拍摄；也有用户质疑商店监控和手机录像同样普遍，为何仅针对智能眼镜。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over privacy ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#regulation`, `#smart glasses`, `#wearables`, `#technology law`

---

<a id="item-tech-news-6"></a>
### [Fireworks AI 评测称 DeepSeek V4.1 Flash 编程得分比肩 GPT-6.3 Astra，成本约为 1/44](https://fireworks.ai/blog/open-models-are-rapidly-changing-the-economics-of-building-ai-agents) ⭐️ 7.0/10

Fireworks AI 于 12 月 23 日发布评测称，DeepSeek V4.1 Flash 在编程基准 DeepSWE 上得分 80%，GPT-6.3 Astra 为 77.8%，差距在统计误差内。单次尝试成本分别为 0.16 美元和 6.98 美元，DeepSeek V4.1 Flash 成本约为 GPT-6.3 Astra 的 1/44。稳定性仍是短板：若只计每次尝试都解出的任务，Astra 领先；且成本仅含推理费用，不含人工审核。

telegram · zaihuapd · 12月24日 03:00

**「背景」** DeepSWE 是用于评估 AI 模型解决真实软件工程任务能力的智能体基准，衡量模型在给定代码库上完成 issue 的通过率；本条目中的得分与单次尝试成本来自 Fireworks AI 对 DeepSeek V4.1 Flash 和 GPT-6.3 Astra 的评测。相关汇总平台显示，GPT-6.3 Astra 在部分雷达对比中仍以约 1 分领先 DeepSeek V4.1 Flash，而 Artificial Analysis 的 Intelligence Index v5.0.2（Max 档）给两者分别为 64 和 32，说明 DeepSWE 上的接近并不等同于综合能力相当。

**「影响」** 对于考虑 AI 编码智能体的团队，该评测意味着可在 DeepSWE 类任务上获得与 GPT-6.3 Astra 统计相当的得分，并将单次推理成本降至约 1/44，但需注意稳定性落后以及成本未计入人工审核。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vibeanalysis.live/compare/gpt-6.3-astra-vs-deepseek-v4.1-flash-1214">GPT - 6 . 3 Astra vs DeepSeek V 4 . 1 Flash 1214 | VibeAnalysis.live</a></li>
<li><a href="https://oneaiapikey.com/resources/blog/gpt-6-3-astra-max-vs-deepseek-v4-1-flash-1017-max">GPT - 6 . 3 Astra Max vs DeepSeek V 4 . 1 Flash 1017 Max: 64 vs 32</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#coding benchmark`, `#cost efficiency`, `#DeepSeek`

---

<a id="item-tech-news-7"></a>
### [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能](https://deploymentsafety.openai.com/sound) ⭐️ 7.0/10

OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，用户可按文字描述生成音效、环境声、器乐和语音，面向 Go 及以上付费方案开放。该功能由新训练的模型驱动，不支持编辑已有录音。安全方面，系统在生成前后各设一道审查，并为音频嵌入谷歌 DeepMind 的 SynthID 水印。OpenAI 称，自残和性内容类的综合拦截率最低，分别为 96.3% 和 96.6%。

telegram · zaihuapd · 12月24日 04:16

**「背景」** ChatGPT 是 OpenAI 的对话式助手，Codex 是其面向编程任务的代码生成工具。SynthID 是 Google DeepMind 开发的数字水印技术，可为 AI 生成的音频等内容嵌入可检测标记。

**标签**: `#AI`, `#audio generation`, `#OpenAI`, `#product announcement`, `#safety`

---

<a id="item-tech-news-8"></a>
### [腾讯混元发布并开源 Hy4.1 flash](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

12 月 24 日，腾讯混元团队发布并开源了 Hy4.1 flash 模型。该模型总参数为 2200 亿，每个 token 仅激活 120 亿参数，支持图文输入和 100 万 token 上下文。官方称其在 OSWorld 2.1 任务上的成功率为 74.9%，比 Hy4 flash 提升 6.8 个百分点。定价与 Hy4 flash 持平，主打日常办公、前端开发和电脑操作能力。旗舰 Hy4 同步更新，减少过度思考并更省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 采用稀疏激活的 MoE 架构，以较少计算量运行大规模参数；OSWorld 2.1 是评估智能体完成真实电脑操作任务的基准。开源发布通常允许开发者和企业自行部署或基于该模型进行二次开发。

**「影响」** 官方数据显示，开发者和企业可以以与 Hy4 flash 相同的价格，使用具备 100 万 token 上下文和 74.9% OSWorld 2.1 成功率的开源模型，构建办公自动化或电脑操作智能体。

**标签**: `#Tencent Hunyuan`, `#open-source model`, `#large language model`, `#computer use`, `#AI`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO 并转向京东纾困，地方国资 142 亿元承诺输血受阻](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士及内部消息报道，追觅已搁置此前估值约 700 亿元的 2027 年赴港 IPO 计划；今年 6 月地方基金审批收紧后，其依赖的地方政府基金累计承诺出资 142 亿元输血受阻。此后追觅关停卫星、造车与航空业务，员工在四个月内减少约 1 万人至 1.3 万人，并转向京东纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 此次收缩前，俞浩曾公开提出打造 100 万亿美元生态、卫星数量超过马斯克，并要求尚无飞机的航空部门在 2027 年 1 月 CES 前开通中美航线。

**标签**: `#Dreame`, `#Chinese tech`, `#state capital`, `#IPO shelving`, `#layoffs`

---

<a id="item-finance-news-2"></a>
### [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

美国本周通过新管制法案收紧对华 AI 芯片出口限制，二手英伟达芯片出现积压，部分转售商无法合法出口。分析人士估计二手市场年交易额仅约 10 亿美元，认为影响不会外溢。

telegram · zaihuapd · 12月25日 02:17

**「背景」** 美国国会本周通过新出口管制法案，赋予国会对先进芯片出口的更大权力，并导致部分二手英伟达芯片转售商无法合法出口。

<details><summary>参考链接</summary>
<ul>
<li>Nvidia AI chips hit glut in the wake of fresh US government restrictions — used market shocked with fewer customers to buy servers | Tom&#x27;s Hardware</li>
<li>US House unanimously passes export-control bill in emphatic rebuke to Trump | House of Representatives | The Guardian</li>

</ul>
</details>

**标签**: `#AI chips`, `#export controls`, `#Nvidia`, `#used market`, `#collateralized debt`

---