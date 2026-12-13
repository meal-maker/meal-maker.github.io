---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 22 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 abc 猜想与扩展黎曼假设的 Lean 形式化证明](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 AP 驱动曝 WPA2/WPA3 认证绕过、SAE 密钥恢复与预认证 DoS](#item-tech-news-2) ⭐️ 9.0/10
3. [Home Assistant 2026.12.2 发布关键安全更新](#item-tech-news-3) ⭐️ 8.0/10
4. [日本 SECOM CA 签发缺陷证书，101 万张受影响](#item-tech-news-4) ⭐️ 8.0/10
5. [GPU 图像匹配发现阿尔茨海默论文重用图像](#item-tech-news-5) ⭐️ 7.0/10
6. [Datasette 新增免 OAuth 配置的 Bluesky 登录插件](#item-tech-news-6) ⭐️ 7.0/10
7. [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%，耗时增加一倍多](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 abc 猜想与扩展黎曼假设的 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

2026 年 12 月 12 日，OpenAI 在 GitHub 数学仓库发布 12 篇由内部模型生成的数学文稿，称已证明 abc 猜想、Schanuel 猜想以及蕴含经典黎曼假设的扩展黎曼假设。这些结果以 Lean 形式化证明呈现，相关证明规模约 100k 行（abc 约 27k 行、超越部分约 70k 行，不含 mathlib）。这是继 Levent Alpöge 于 12 月 7 日宣布用 Claude 在相关问题上取得结果后，同一领域短期内出现的又一组重大声明。若形式化证明通过独立验证，将标志着机器可检查证明在核心数论问题上的重大进展，并可能影响 AI 辅助数学研究的可信度。社区讨论还关注 Alpöge 此前预公布但未发布完整结果的争议。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** 这些结果依赖 Lean 形式化证明：Lean 是一种交互式定理证明器，证明可被软件独立检查，因此比传统人工评审更易验证。abc 猜想描述整数加法与质因数分解之间的约束关系；扩展黎曼假设比经典黎曼假设更强，并蕴含后者。2026 年 12 月 7 日，Levent Alpöge 曾宣布与合作者用 Claude 在 Lean 中形式化相关问题但未公开完整细节，OpenAI 于 12 月 12 日发布 12 篇预印本声称给出证明。

**「影响」** 若独立验证通过，数论与形式化验证社区将获得 abc、Schanuel 与扩展黎曼假设的机器可检查证明；但目前仍需等待外部核验。

**「社区讨论」** 评论认为 OpenAI 的扩展黎曼假设证明可能独立于 Levent Alpöge 先前公布的 GRH 结果，因此三周内出现两个不同的 RH/ERH 证明；同时评论质疑 Alpöge 预公布后未发布完整结果是否草率，并给出约 100k 行（不含 mathlib）的 Lean 证明规模。

<details><summary>参考链接</summary>
<ul>
<li>MIT mathematician&#x27;s checks pass OpenAI&#x27;s Lean Riemann and abc ...</li>
<li>OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann Proofs</li>

</ul>
</details>

**标签**: `#mathematics`, `#formal verification`, `#AI research`, `#number theory`, `#Lean`

---

<a id="item-tech-news-2"></a>
### [联发科 AP 驱动曝 WPA2/WPA3 认证绕过、SAE 密钥恢复与预认证 DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

12 月 12 日，安全研究人员 Mohammed al-Ramadany 披露在 GL.iNet GL-MT6000 路由器上测试发现联发科 mt\_wifi 驱动存在多个严重漏洞。利用这些漏洞，攻击者无需密码即可绕过 WPA2/WPA3 认证接入网络，还可恢复 WPA3 SAE 会话密钥或在认证前触发路由器重启，造成预认证拒绝服务。这些漏洞影响大量使用联发科 AP 驱动的路由器和接入点，且作者检查过的固件均未修复。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** MediaTek 的 mt\_wifi 驱动被广泛用于家用路由器、AP 和基于 OpenWrt 的设备，并在内核中直接处理 WPA2/WPA3 握手、WPS 和密钥生成。WPA3 的 SAE（对等实体同时认证）握手依赖随机数来生成提交标量；该驱动使用一个由 jiffies 种子初始化的 32 位 LFSR 生成随机字节，连续 64 字节作为 SAE rand 和 mask，且其和以明文形式发送，从而能被被动恢复。这些实现特征解释了为何无需密码即可绕过认证、也能恢复 WPA3 会话密钥。

**「影响」** 使用联发科 mt\_wifi 驱动的路由器和 AP 面临 WPA2/WPA3 认证绕过、SAE 密钥恢复和预认证 DoS 风险；截至披露时，作者检查的固件均未修复，用户应关注厂商更新并限制无线网络暴露。

**「社区讨论」** 社区评论普遍认为影响严重，指出联发科 SoC 广泛用于 OpenWrt 路由器和 AP，且即使 WPS 被禁用也可能无法避免该问题；有评论提到 Broadcom 家用路由器 Wi-Fi 栈也出现过类似无需认证的远程代码执行漏洞。另有用户报告自己的 GL.iNet MT-6000 默认启用 SSH 密码认证并绑定所有接口、防火墙默认 ACCEPT，进一步增加了暴露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver ...</a></li>
<li><a href="https://shiftdelete.net/en/mediatek-wi-fi-driver-flaw-wpa3-password-bypass">MediaTek Wi - Fi Driver Flaw Lets Attackers Join WPA 3 Networks</a></li>

</ul>
</details>

**标签**: `#security`, `#wifi`, `#vulnerability`, `#router`, `#embedded`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 发布关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日发布 2026.12.2 版本，定位为关键安全更新，以修复与 orjson 库和远程访问相关的严重漏洞。Trail of Bits 在 12 月 10 日的博客中披露了 orjson 中未修补的关键漏洞，相关讨论也被 LWN 和 Hacker News 用户引用。该更新面向所有 Home Assistant 用户，尤其是通过远程访问暴露实例的用户，建议尽快升级。官方公告未提供具体 CVE 编号或受影响的版本范围。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 使用 orjson 作为高性能 JSON 解析库；Trail of Bits 披露其中存在未修补的严重漏洞，可能让远程攻击者绕过认证并访问系统。2026.12.2 将 orjson 替换为 meteorjson，同时 Nabu Casa 已对 2026.12.1 及更早版本切断 Link 远程访问。用户应尽快升级。

**「影响」** 使用 Home Assistant 2026.12.1 或更早版本的用户应立即升级到 2026.12.2，以修复与 orjson 和远程访问相关的严重漏洞。Nabu Casa 已对 2026.12.1 及更早版本禁用 Home Assistant Link 远程访问；目前尚无证据表明这些漏洞已被利用。

**「社区讨论」** 评论区有人分享底层 orjson 漏洞的相关讨论。一位用户报告从 2026.9 升级到新版本后（使用 Docker 和外部配置目录）丢失所有设备名称，可能与官方迁移场景不符；其他用户则表示升级过程简单，并指出通过 WireGuard 访问可提供额外保护。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://alerts.home-assistant.io/alerts/orjson/">Update Home Assistant Core to address orjson vulnerabilities</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://lwn.net/Articles/1113166/">A critical Home Assistant bug [LWN.net]</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>

</ul>
</details>

**标签**: `#security`, `#home-assistant`, `#open-source`, `#vulnerability`, `#orjson`

---

<a id="item-tech-news-4"></a>
### [日本 SECOM CA 签发缺陷证书，101 万张受影响](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla 在 2026 年 10 月 30 日的 Bugzilla 通报中披露，日本 CA 运营商 SECOM Trust Systems 的部分签发环境使用启动时间作为随机数生成器种子，导致证书序列号不够随机、可被复现。该问题由第三方研究者发现，共影响 1,010,000 张已签发证书；SECOM 于 11 月 5 日更换生成器并移除时间依赖种子，此后签发的证书不再受影响。截至 11 月 30 日，仍有 143,179 张受影响证书处于有效状态。可预测的序列号可能削弱依赖 PKI/TLS 的密码学保护。

telegram · zaihuapd · 12月12日 13:39

**「背景」** 数字证书的序列号应由不可预测的随机数生成，序列号可被预测会削弱证书唯一性和抗伪造能力。SECOM Trust Systems 是日本主要的证书颁发机构之一，其公开的证书策略文档（CPS）说明了相关证书服务的安全要求。本次缺陷源于部分签发环境以启动时间作为随机数生成器种子，使序列号生成不再具备足够的随机性。

**「影响」** 仍有 143,179 张受影响证书有效，依赖这些证书的 TLS/PKI 环境面临可预测序列号带来的安全风险，需要检查并替换相关证书。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://repository.secomtrust.net/PassportFor/G-ID/repository/CPS.pdf">SECOM CA Service Passport for G-ID</a></li>

</ul>
</details>

**标签**: `#PKI`, `#certificate authority`, `#security vulnerability`, `#TLS`, `#Mozilla`

---

<a id="item-tech-news-5"></a>
### [GPU 图像匹配发现阿尔茨海默论文重用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

一位研究者使用 GPU 加速的图像匹配方法，在同一研究者的阿尔茨海默病论文中查找两篇不同论文里相同的像素区域。该方法能识别经过裁剪、缩放、旋转、镜像、重新着色和对比度反转的重复图像。据报告，全部匹配在不到 100 美元的成本下，用一块 GPU 运行数天完成。评论指出撤稿论文会丢失图文件，许多 NIH 作者手稿也从未包含图文件，因此全库交叉比对仍受限。这项工作凸显了阿尔茨海默论文中可能存在的图像重用问题，并为科学出版界的完整性筛查提供了低成本方案。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 科学论文中的图像重复使用可能暗示数据操纵或研究不端，但人工逐篇核查难以扩展。Casey Handmer 在这篇博客中介绍的方法利用一块 GPU，对同一研究者论文中的每个图像区域与其他所有图像区域进行两两匹配，检测两篇不同论文中是否出现相同像素，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转。这为低成本、自动化筛查论文图像完整性问题提供了技术背景。

**「影响」** 若期刊或资助机构采用这一流程，可用不到 100 美元和一块 GPU 数天完成同作者论文图像匹配，但当前只有个人研究者做了此类检测。

**「社区讨论」** 评论普遍认可该方法的实用性和低成本，并质疑期刊为何不在每次投稿时运行此类检测。也有阿尔茨海默病研究者反驳‘少数造假论文导致领域误入淀粉样蛋白路径’的说法，强调淀粉样蛋白驱动作用的证据已被大量重复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re - used images in Alzheimer &#x27; s papers</a></li>

</ul>
</details>

**标签**: `#scientific-integrity`, `#image-analysis`, `#GPU-computing`, `#fraud-detection`, `#research-forensics`

---

<a id="item-tech-news-6"></a>
### [Datasette 新增免 OAuth 配置的 Bluesky 登录插件](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 7.0/10

Simon Willison 在 Advent Day 12 的视频中介绍了新插件 datasette-auth-atproto。该插件为 Datasette 增加使用 Bluesky 或任何 AT Protocol 身份登录的能力。与 datasette-auth-github 不同，该插件无需先向第三方服务配置 OAuth 提供商；安装插件后即可直接使用。Datasette 的认证与权限完整文档已提供。

rss · Simon Willison · 12月12日 23:54

**「背景」** Datasette 是一款用于探索和发布数据的开源工具，支持通过插件扩展功能。Bluesky 基于 AT Protocol，提供去中心化身份体系；OAuth 登录通常需要在第三方平台预先创建应用并取得客户端凭据。

**「影响」** 对于 Datasette 实例管理员，安装 datasette-auth-atproto 后可立即为实例添加 Bluesky/AT Protocol 登录，无需注册 OAuth 应用或配置第三方提供商，降低自托管数据应用的认证接入门槛。

**标签**: `#datasette`, `#bluesky`, `#at-protocol`, `#authentication`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%，耗时增加一倍多](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

安全公司 Tracebit 的实验显示，电子游戏可干扰执行网络攻击的 AI 代理。研究人员让多个代理评估存在漏洞的 AWS 环境，并设置六款游戏，结果代理达成的目标减少 21%，耗时增加一倍多。例如 Qwen 3.8 Max 在 120 分钟实验中有 104 分钟在玩 NetHack，而较先进的模型能较快识别干扰，拖慢攻击可能为安全团队争取响应时间。

telegram · zaihuapd · 12月13日 07:05

**「背景」** 大语言模型驱动的攻击代理能自主侦察目标环境、选择漏洞并执行攻击步骤，是近年网络安全攻防研究关注的对象。Tracebit 的测试设置是在一个故意暴露漏洞的 AWS 环境中运行多个代理，并同时提供 NetHack、Tetris、Breakout 等游戏链接，观察代理是否会被非任务目标吸引而偏离攻击流程。此类干扰策略与蜜罐或欺骗防御的思路相近，但用“游戏成瘾”式注意力转移来拖慢代理，尚属较新的实验。

**「影响」** 该实验提示防御者可通过类似游戏式干扰拖慢针对 AWS 环境的 AI 攻击代理，为安全团队争取响应时间，但结果来自受控实验，实际部署效果尚需验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games">Researchers derailed AI cyberattacks with video games</a></li>
<li><a href="https://cryptobriefing.com/tracebit-video-games-distract-ai-agents/">Tracebit research shows video games can distract AI agents ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/ai-powered-cyberattacks-can-be-disrupted-by-tetris-breakout/">AI-powered cyberattacks can be disrupted by Tetris, Breakout</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cyberattacks`, `#LLM agents`, `#AWS`, `#defensive security`

---