---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 32 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [NIST 加密算法过渡指南与后量子迁移时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 发布首个 Windows Alpha 版本](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen 发布 Qwen-Image-3.5 图像生成编辑模型](#item-tech-news-3) ⭐️ 8.0/10
4. [USB-C 标准与互操作性陷阱详解](#item-tech-news-4) ⭐️ 7.0/10
5. [Term=xterm-256color 背后的终端指纹识别](#item-tech-news-5) ⭐️ 7.0/10
6. [假期关停网站列表引发安全事件与 AI 攻击讨论](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2 具身模型，可连续作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [我国首个 L2 辅助驾驶强制性国标 2027 年 1 月 1 日起实施](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX 被指用 Anthropic 模型训练 Grok，涉事员工访问被永久切断](#item-tech-news-9) ⭐️ 7.0/10
10. [开源 UEFI 工具软解锁 RTX 40 系显卡，性能提升 13%](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [市场监管总局发布外卖补贴规范十条：平台不得强制商家骑手承担补贴成本](#item-finance-news-1) ⭐️ 8.0/10
2. [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](#item-finance-news-2) ⭐️ 7.0/10
3. [三星据报向苹果提出移动 DRAM 涨价 30%，2027 年 Q1 合约价或最高涨 21%](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 加密算法过渡指南与后量子迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家标准与技术研究院（NIST）发布了加密算法过渡指南，推动从易受攻击的传统算法向后量子密码迁移。根据该指南，小于 384 位的椭圆曲线算法现已被列为弃用，并将于 2027 年 12 月 31 日后禁止使用。12 月 30 日，美国国家安全局等五家机构发布联合声明，呼吁加速后量子密码迁移。该指南为 RSA 和椭圆曲线加密提供了具体的弃用时间表，软件工程师和安全从业者需及时关注。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的加密算法过渡指南旨在推动向抗量子密码（post-quantum cryptography）迁移，因为量子计算的发展可能使基于 RSA 和传统椭圆曲线的公钥算法变得不再安全。该指南给出了具体的弃用时间线，例如在 2028 年 12 月 31 日之后，RSA 以及 P-384 和更大曲线的椭圆曲线密码将被列为弃用。

**「影响」** 受影响的系统管理员与应用开发者需按 NIST 新时间表优先停用短密钥椭圆曲线算法（小于 384 位现已弃用，2027 年 12 月 31 日后禁用），并为 RSA 及 P-384 以上曲线在 2028 年底弃用做准备；迁移初期可先采用抗量子与经典算法的混合方案以兼顾兼容性（tool-2-2）。

**「社区讨论」** 社区评论中，有用户认为两年时间表在快速变化的环境中过长，也有人推测 1 月中旬将发布更具体方案。另有开发者询问当前应使用哪些算法生成 SSH 密钥和 JWT，还有评论猜测 256 位椭圆曲线被破解可能源于经典攻击而非量子计算机。

<details><summary>参考链接</summary>
<ul>
<li>Transition Timelines - Cryptographic Algorithm Transitions | CSRC | CSRC</li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post - Quantum Cryptography Standards</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum cryptography`, `#NIST`, `#cybersecurity`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [Ladybird 发布首个 Windows Alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 独立浏览器引擎已发布面向 Windows 的首个 Alpha 版本，将其支持平台从 Linux 和 macOS 扩展到 Windows。该版本为早期 Alpha 阶段，主要面向开发者和测试者，稳定性和兼容性尚未达到日常使用标准。Ladybird 采用非 Chromium 架构，其嵌入式渲染潜力吸引了社区关注。社区试用反馈显示，内存占用会在关闭重页面后快速回落，例如从约 1.5GB 降至 180MB，并可通过安装 uBlock Origin 等 Firefox 扩展增强功能。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开始编写的独立浏览器引擎，由 501\(c\)\(3\) 非营利组织支持，并非 Chromium、Gecko 或 WebKit 的分支。其首个 alpha 版本已于 11 月 23 日发布，官方站点将 Windows、macOS 和 Linux 列为可用的 alpha 平台；同时存在基于上游 2026.52.0 alpha（提交 839165a）的非官方 Windows 构建。

**「影响」** Windows 开发者现在可以在原生 Windows 环境试用 Ladybird 的嵌入和渲染能力，无需依赖 Linux 或 macOS；但作为 Alpha 版本，兼容性和稳定性尚未保证。

**「社区讨论」** 社区反馈总体积极，称赞其无默认搜索交易、无用户货币化及启动时无外联请求；有人注意到在密集 Canvas 绘图和 WebAssembly 乐器场景下比 Chrome 稍慢，但认为对从零编写的独立引擎而言已非常惊人。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://dev.to/joho_todai/ladybird-releases-first-alpha-of-its-independent-browser-engine-with-no-chromium-or-gecko-49gc">Ladybird Releases First Alpha of Its Independent Browser Engine ...</a></li>
<li><a href="https://github.com/ElRobaMichis/ladybird-browser-windows/releases">Releases · ElRobaMichis/ ladybird - browser - windows · GitHub</a></li>

</ul>
</details>

**标签**: `#browser-engine`, `#open-source`, `#windows`, `#web-platform`, `#embedding`

---

<a id="item-tech-news-3"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 8.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。输入价格为每张 0.008 美元，1K 和 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 是阿里云推出的大模型系列，此前已发布多款图像生成模型。Qwen-Image-3.5 是其统一的图像生成与编辑模型，官方文档称其相比前代推理速度更快、视觉一致性更好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#image generation`, `#image editing`, `#AI model`, `#multilingual`

---

<a id="item-tech-news-4"></a>
### [USB-C 标准与互操作性陷阱详解](https://chuck.is/usb-c/) ⭐️ 7.0/10

作者 speckx 在《Down the USB-C rabbit hole》一文中系统梳理了 USB-C 标准及其常见互操作性陷阱。文章重点说明同一物理接口背后存在不同数据速率、供电能力和线缆规格，连接后可能出现静默故障，用户难以判断是线缆、端口还是设备的问题。社区评论补充了具体案例：许多廉价中国设备带 USB-C 充电口，却因缺少两颗电阻而无法从合规的 PD 充电器充电，只能通过 USB-A 转 USB-C 线从 USB-A 口充电。讨论还推荐了 macOS 工具 whatcable 和 Linux/Rust 工具 usbeehive（含 GNOME 扩展 usbee）来识别线缆能力。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景：USB-C 的物理统一与协议差异」** USB-C 只统一了连接器外形，实际能力取决于电缆内部标记芯片、所支持的 USB 数据版本以及电力传输（Power Delivery）协商结果。许多低成本的 USB-C 设备没有按规范配置 CC 引脚上的下拉电阻，导致它们无法从符合 PD 标准的充电器取电，只能用 USB-A 转 USB-C 线连接普通充电端口。因此，仅凭接口外形无法判断线缆或设备是否支持所需的数据速率与供电能力。

**「影响」** 对于试图标准化 USB-C 充电的用户，这类兼容性陷阱意味着不能仅凭接口外形判断可用性，往往需要借助 whatcable、usbeehive 等诊断工具，或额外携带 USB-A 转 USB-C 线来规避静默失败。

**「社区讨论」** 社区对 USB-C 的态度分化：有用户批评它把明显的物理不兼容变为难以定位的静默失败，反而更加讨厌；也有用户称赞统一接口让线缆和充电器真正标准化，并称其为欧盟的第二次真正胜利。实际经验集中在廉价 USB-C 设备缺少 PD 所需电阻导致的充电失败，以及使用额外线缆和诊断工具来应对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dzen.ru/a/azVXV7BAfWb5Y4t1">Унификация разъёма USB - C не устраняет различия между... | Дзен</a></li>

</ul>
</details>

**标签**: `#usb-c`, `#hardware`, `#standards`, `#power-delivery`, `#debugging`

---

<a id="item-tech-news-5"></a>
### [Term=xterm-256color 背后的终端指纹识别](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

一场 CCC 演讲展示了如何通过向终端模拟器发送精心构造的转义序列来对其指纹识别，进而揭示隐私和身份识别风险。演讲提到的技术细节包括利用终端对转义序列的自动响应、Unicode 宽度测量以及光标位置报告的延迟差异来区分不同终端模拟器。相关讨论中，研究者补充了基于 Unicode 宽度和自动响应延迟的终端识别方法，例如 ttyscan 项目；也有用户提到通过字体检测可以让 Durdraw 等 ASCII 编辑器更准确地导出 PNG 或 GIF。整体上，这些方法表明终端模拟器在看似被动的使用场景中也可能泄露可用于追踪或识别的信息。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器通过 TERM 环境变量（如 xterm-256color）声明兼容能力，但这一声明并不完全决定实际行为。终端还会对转义序列（例如光标位置报告）做出响应，不同终端在响应内容和时间上存在差异。在第 40 届混沌通信大会（40C3）上，Ryan Castellucci 的演讲展示了如何利用这些差异对终端进行指纹识别。

**「影响」** 对于通过 SSH 等渠道运行不受信任的远程内容、查看日志或处理恶意文本的终端用户，攻击者可利用特制转义序列诱导终端自动回复，从而收集可用于识别终端模拟器、字体和配置的行为特征。

**「社区讨论」** 评论区既有相关研究者补充了基于 Unicode 宽度和光标位置响应延迟的识别方法，也有人提出字体检测可用于 Durdraw 等 ASCII 编辑器；但部分用户认为自动探测终端能力本身不可靠且侵犯隐私，最好直接询问用户，还有人举出使用 9term/Acme 而非传统终端模拟器从而不泄露信息的反例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://streaming.media.ccc.de/40c3/distribute">Live streaming from the 40th Chaos Communication Congress</a></li>
<li><a href="https://unix.stackexchange.com/questions/118806/tmux-term-and-256-colours-support">terminal - tmux, TERM and 256 colours support - Unix &amp; Linux Stack...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#security`, `#privacy`, `#escape-sequences`

---

<a id="item-tech-news-6"></a>
### [假期关停网站列表引发安全事件与 AI 攻击讨论](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 7.0/10

一篇整理假期关停网站的列表在 Hacker News 上引发讨论，披露了多个与安全相关的事件。DigitalOcean Paperspace 自 12 月 22 日起自愿关闭整个平台，仅保留落地页，订阅客户的控制台和 API 访问均被禁用，官方称正在调查“可疑活动”，关停已持续八天以上。德国 Hanseatic Bank 的网上银行服务自 12 月 21 日中断，最初以“维护”为由，九天后才披露为网络事件。评论还指出，自 12 月 25 日上午 10 点（PST）起，针对小型网站的 AI 机器人攻击持续不断，扫描开放 API 端点、尝试注册账户并测试表单漏洞，流量来自德国、荷兰、洛杉矶、阿什本、俄罗斯、泰国等多地数据中心。这些案例显示假期期间安全事件与攻击加剧，部分机构采取“安全优先于可用性”的策略。

hackernews · hubraumhugo · 12月30日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=51117176)

**「背景：节假日关闭列表」** 该列表来自 GitHub 上的 holiday-shutdowns 数据集，最初收录作为预防措施公布的临时关闭网站，后经社区建议扩充。此类关闭可能涉及维护、安全调查或应对节假日攻击风险等不同原因。

**「影响」** DigitalOcean Paperspace 订阅客户和 Hanseatic Bank 用户已遭受多日服务中断，且恢复时间和安全影响信息有限。

**「社区讨论」** 评论者普遍担忧平台以“调查”为由长时间全面关停缺乏透明度，认为用户至少应获得更明确说明。也有开发者报告假日期间 AI 机器人攻击未停，并预测未来网站可能将可用时间与业务时间对齐。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.adriankrebs.ch/blog/holiday-shutdowns/">A list of websites that are closed for the holidays</a></li>

</ul>
</details>

**标签**: `#tech industry`, `#security`, `#outages`, `#holiday shutdowns`, `#AI bot attacks`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布了具身模型 Xiaomi-Robotics-2，宣称是国内首个“真实场景开箱即用”的具身模型。它在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂的拆料箱工位，该模型驱动两台机器人连续 20 小时自主作业，折叠了 3,294 个料箱。小米还表示，使用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型是将感知、决策与控制集成到同一机器人基座模型中的技术路线，目标是让机器人无需为每个新场景单独训练即可直接执行物理操作任务。Xiaomi-Robotics-2 于 2026 年 12 月 30 日发布，在训练中未见过的环境里实测完成 200 多个开放任务的零样本泛化，覆盖柔性物体操作、铰链机构开合、工具使用与精细操作，为后续在小米汽车工厂的连续作业验证提供了模型基础。

**「影响」** 对机器人与具身智能开发者而言，小米计划开源并开放 API，有望降低其在真实工厂场景中的部署门槛；但当前 78.1% 平均任务进度、54.2% 成功率及 20 小时连续作业均为厂商数据，尚缺独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g">小米发布Xiaomi-Robotics-2：具身模型走向开放场景“开箱即用”</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#open source`, `#AI models`

---

<a id="item-tech-news-8"></a>
### [我国首个 L2 辅助驾驶强制性国标 2027 年 1 月 1 日起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准自 2027 年 1 月 1 日起实施。这是我国 L2 级组合驾驶辅助的首个强制性国标，按功能分为基础单车道、基础多车道和领航驾驶辅助三类。标准对驾驶员状态检测与人机交互作出明确规定，以厘清驾驶员和系统的责任边界；试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，并规定数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）于 2026 年 6 月 27 日发布，与联合国技术法规 UN R171（关于批准车辆驾驶员控制辅助系统）相衔接，是我国首个针对 L2 级组合驾驶辅助的强制性国家标准。标准将产品分为基础单车道、基础多车道、领航驾驶辅助三类，分别提出安全要求，重点覆盖功能安全、数据记录与人机交互，并配套应用指南帮助行业理解和实施。

**「影响」** 自 2027 年 1 月 1 日起，面向中国市场的 L2 级组合驾驶辅助系统及其车辆必须满足 GB 47955—2026 中三类功能安全要求，通过施工区域、环岛等场景测试并具备驾驶员状态检测和数据记录能力，否则无法合规上市。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.catarc.org.cn/resources/file/2026/12/02/876818177192005.pdf">GB47955—2026 《智能网联汽车组合驾驶辅助系统安全要求》 应用指南</a></li>
<li><a href="https://www.miit-eidc.org.cn/art/2026/12/7/art_1730_13018.html">工业和信息化部装备工业发展中心 政策文件 关于发送GB 47955—2026《智...</a></li>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>

</ul>
</details>

**标签**: `#automotive`, `#assisted driving`, `#safety standards`, `#regulation`, `#autonomous driving`

---

<a id="item-tech-news-9"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，涉事员工访问被永久切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管得知后向 SpaceX 提出异议，SpaceX 随即关闭了员工对 Anthropic 模型的访问，并叫停了涉及数百名员工训练 Grok 的项目。同期特斯拉工程师的访问也被切断，但几天后恢复访问。部分 SpaceX 工程师随后恢复访问，但参与 Grok 训练者被永久切断访问。报道基于匿名消息源，尚未有官方公开确认。

telegram · zaihuapd · 12月30日 15:59

**「背景」** Anthropic 是开发 Claude 系列 AI 模型的科技公司，Grok 则是马斯克旗下 xAI 推出的聊天机器人，两者在模型层面存在竞争。据工具结果，Anthropic 还预计每年向 SpaceX 支付约 360 亿美元购买计算服务，因此本次切断访问涉及技术竞争与商业合作的多重关系；马斯克则回应称短暂切断访问是因“受污染数据”争议，而非不当训练。

**「影响」** 参与 Grok 训练相关工作的 SpaceX 员工因此被永久切断对 Anthropic 模型的访问，涉及数百人的训练项目被叫停。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/spacex-got-caught-using-anthropic-184220681.html">SpaceX Got Caught Using Anthropic’s Claude to Train Its Grok AI</a></li>
<li><a href="https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/">Musk says he cut off Anthropic at SpaceX, Tesla over &#x27;tainted ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#Anthropic`, `#SpaceX`, `#Grok`, `#model training`

---

<a id="item-tech-news-10"></a>
### [开源 UEFI 工具软解锁 RTX 40 系显卡，性能提升 13%](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 在 UEFI 阶段通过修改临时寄存器，可软解锁多款 RTX 40 系显卡被屏蔽的计算单元，无需硬件改卡或刷写 VBIOS。社区实测显示，RTX 4050 移动版核心数增至 3072 个（增长 20%），跑分提升约 13%，接近 RTX 4060 水平；RTX 4080 可解锁至 4080 Super 规格，RTX 4090 核心数增至 16896 个。该工具无法绕过物理熔断，显存规格不变，且需要调整安全启动设置，断电后恢复原厂状态。

telegram · zaihuapd · 12月31日 00:00

**「背景」** GPU 厂商常通过软件屏蔽部分核心来划分产品线，UEFI 是操作系统加载前运行的固件环境，可以访问底层硬件寄存器。此前类似解锁多依赖修改 VBIOS 或硬件改动，风险较高；该工具在每次启动时临时修改寄存器，重启后失效。

**「影响」** 对可解锁的 RTX 40 系显卡用户，该工具可在不改变硬件和显存规格的情况下带来约 13% 的跑分提升，但需调整安全启动，且无法突破物理熔断限制。

**标签**: `#GPU`, `#RTX 40`, `#UEFI`, `#open source`, `#hardware unlocking`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局发布外卖补贴规范十条：平台不得强制商家骑手承担补贴成本](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本；开展补贴须至少提前 7 日公开补贴金额、类型和起止时间。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争，新规还禁止平台以长期、大额补贴排除、限制竞争或利用资本优势实施垄断或不正当竞争。

**标签**: `#市场监管`, `#外卖平台`, `#补贴规范`, `#反垄断`, `#平台经济`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导优化账期管理，调查企业向供应商付款的方式和实际周期，督促落实《保障中小企业款项支付条例》。下一步将建立监督检查机制，常态化调研评估汽车和动力电池企业的账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 2025 年 6 月修订后的《保障中小企业款项支付条例》施行后，比亚迪、赛力斯等 17 家车企已承诺将供应商账期缩短至不超过 60 日，此次督导是该政策在汽车和动力电池行业的延续落实。

**「影响」** 受督导企业被要求及时支付供应商账款，这有助于其中小供应商加快回款、缓解资金压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://k.sina.com.cn/article_7857201856_1d45362c001907kt6c.html">动 力 电 池 行 业 倡议“60...” | 新 浪网</a></li>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供应商苦“ 账 期 ”久矣！ 广 汽 / 比 亚 迪 /吉利等集体宣布缩短至60...</a></li>

</ul>
</details>

**标签**: `#policy`, `#regulation`, `#automotive`, `#supply chain`, `#China`

---

<a id="item-finance-news-3"></a>
### [三星据报向苹果提出移动 DRAM 涨价 30%，2027 年 Q1 合约价或最高涨 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星向苹果提出移动 DRAM 涨价约 30%，且苹果据悉已接受；2027 年第一季度移动 DRAM 合约价预计环比上涨最高 21%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 报道称，产能向高带宽内存（HBM）和服务器 DDR5 倾斜，导致移动 DRAM 供应趋紧；同期通用 NAND 闪存出现供应过剩迹象。

**标签**: `#memory chips`, `#DRAM`, `#Samsung Electronics`, `#Apple`, `#semiconductor supply chain`

---