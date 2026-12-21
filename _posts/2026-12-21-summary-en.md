---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 23 items, 10 important content pieces were selected

---

**Technology News**
1. [OpenAI Claims Lean-Formalized Proof of BSD Rank Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [Google Gemini Flaw Exposed Live Chat Titles](#item-tech-news-2) ⭐️ 8.0/10
3. [TypeScript&\#x27;s new Content Mapper API is a big deal](#item-tech-news-3) ⭐️ 8.0/10
4. [Inside Inner Mongolia&\#x27;s 34GW Datacenter Market](#item-tech-news-4) ⭐️ 8.0/10
5. [China Discloses Optimizely Vulnerability Attack on 178 Major Websites](#item-tech-news-5) ⭐️ 8.0/10
6. [Emby Server 4.10.2.0 Subtitle Conversion Flaw Allows Remote Code Execution](#item-tech-news-6) ⭐️ 8.0/10
7. [A 17 year old macOS bug](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepSeek AI Releases 3FS Distributed Filesystem for AI Workloads](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Codex study: staff couldn&\#x27;t identify agent behavior in 43% of cases](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Qualcomm Confirms Global Workforce Reduction; Sources Say About 7% of Staff Affected](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Claims Lean-Formalized Proof of BSD Rank Conjecture](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

OpenAI reported on December 19 that it has proved the Birch and Swinnerton-Dyer rank conjecture for all elliptic curves over Q, stating that the rank of E\(Q\) equals the order of vanishing of L\(E,s\) at s=1. The announcement also includes finiteness of Tate-Shafarevich groups for abelian varieties over number fields, the Riemann hypothesis for L-functions of elliptic curves over Q, and the full BSD formula over global function fields. A companion GitHub repository provides Lean formalization covering these results, but higher symmetric power generalizations are not included. Because the source is a Telegram post with limited independent verification, the breakthrough claim should be treated with caution.

telegram · zaihuapd · Dec 20, 01:54

**「Background」** The Birch and Swinnerton-Dyer \(BSD\) conjecture is one of the seven Clay Millennium Prize Problems. For an elliptic curve E over ℚ, it predicts that the rank of the finitely generated abelian group E\(ℚ\) equals the order of vanishing of its L-function L\(E,s\) at s=1, connecting arithmetic and analytic properties. Lean is a proof assistant with the Mathlib library; the associated repository reports formalization in Lean v4.34.1 with Mathlib v4.34.1, using axioms propext, Classical.choice, and Quot.sound.

**「Impact」** If independently confirmed, OpenAI&\#x27;s Lean-formalized proof would settle the BSD rank conjecture for all elliptic curves over Q—a central open problem in arithmetic geometry—and provide a machine-checkable artifact that could accelerate formal verification in mathematics; however, because the report originates from a Telegram post, the claim remains provisional until the paper and GitHub repository are reviewed.

<details><summary>References</summary>
<ul>
<li><a href="https://math.mit.edu/~drew/openai-bsd/">Lean exports of OpenAI ’s proofs of weak BSD and related results</a></li>
<li><a href="https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture">On the Birch and Swinnerton-Dyer Conjecture for elliptic... | alphaXiv</a></li>

</ul>
</details>

**Tags**: `#artificial-intelligence`, `#formal-verification`, `#mathematics`, `#open-source`, `#research`

---

<a id="item-tech-news-2"></a>
### [Google Gemini Flaw Exposed Live Chat Titles](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

A security researcher discovered a vulnerability in Google Gemini that provided a live feed of users&\#x27; chat titles. The flaw exposed titles from the AI service in real time, creating a serious privacy risk for a widely used consumer product. According to the report, the issue took about 70 days from disclosure to fix, drawing attention to Google&\#x27;s security response time.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** Gemini is Google&\#x27;s consumer AI assistant, where each conversation receives an automatically generated title based on its chat content. These titles can be sensitive because they summarize what users discussed. The affected component was part of Gemini&\#x27;s web interface, which used a live update mechanism for chat titles; a missing access check allowed one user&\#x27;s browser to receive title updates from other users.

**「Impact」** Google Gemini users may have had their chat titles exposed to unauthorized viewers until the vulnerability was patched roughly 70 days after disclosure.

**「Community Discussion」** Commenters were shocked that such a simple flaw reached production and criticized the 70-day fix timeline. Some questioned whether corporate Gemini accounts were also affected, and one noted that the $31,337 bounty seemed low for a potentially severe issue.

<details><summary>References</summary>
<ul>
<li><a href="https://paul.koeck.dev/writeups/gemini-chat-titles">How I Got a Live Feed of Everyone’s Gemini Chat Titles | Paul Koeck</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#ai`, `#google-gemini`, `#vulnerability`

---

<a id="item-tech-news-3"></a>
### [TypeScript&\#x27;s new Content Mapper API is a big deal](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 8.0/10

TypeScript has introduced a new Content Mapper API that enables type-safe mapping of external content formats such as SQL and JSON. This change aims to simplify data access and improve type safety across the ecosystem, potentially reducing the reliance on traditional ORMs and enabling developers to work more directly with external data. The API&\#x27;s strict typing could also provide a verification loop beneficial for AI-assisted development. Early community reaction is largely positive, with developers noting it may greatly simplify ORMs or make them unnecessary for many use cases.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** TypeScript 7.1 introduces Content Mappers, a first-party plugin system built directly into tsc for type-checking non-TypeScript files such as SQL, CSS Modules, Vue, and GraphQL. Content mappers generate a virtual TypeScript file from external content, which TypeScript then analyzes for diagnostics, navigation, hover, rename, and other editor commands. Companion extensions can activate content-mapped files, provide support for inferred projects, configure mapper options, and customize language server features beyond the base API.

**「Community Discussion」** Comments are generally enthusiastic, with several developers noting the API could reduce or eliminate the need for ORMs and boost TypeScript&\#x27;s role in AI-assisted development; however, some caution that global shared typing may be an anti-pattern and that TypeScript still carries JavaScript&\#x27;s runtime baggage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html">TypeScript: Documentation - Implementing content mappers</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>

</ul>
</details>

**Tags**: `#typescript`, `#content-mapper`, `#type-safety`, `#sql`, `#orm`

---

<a id="item-tech-news-4"></a>
### [Inside Inner Mongolia&\#x27;s 34GW Datacenter Market](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis reports on Inner Mongolia&\#x27;s 34GW datacenter market, describing busy racks, full substations, the world&\#x27;s tallest cooling tower, and a large pipeline waiting on chips, power, and land. The analysis highlights infrastructure constraints around power, cooling, and chips that are shaping this massive buildout. It provides a technical look at a region compared to West Texas for its energy and datacenter concentration, relevant to AI infrastructure and hardware trends.

rss · Semianalysis · Dec 20, 05:34

**「Context: Inner Mongolia&\#x27;s datacenter boom」** Often called &quot;China&\#x27;s West Texas&quot; for its abundant low-cost energy, Inner Mongolia has been developed as a major datacenter region due to its cheap renewable power, cold climate for cooling, and proximity to Beijing. Recent analyses put its committed pipeline at around 34 GW \(with roughly 25 GW in Ulanqab\), while actual energized capacity remains near 4 GW. This gap is shaped by substation congestion, land quotas, and power-delivery constraints, which are key to interpreting the region&\#x27;s expansion.

**「Impact」** Datacenter operators in Inner Mongolia face deployment delays and capacity limits because the pipeline is waiting on chips, power, and land, with existing substations already full and cooling infrastructure at record scale.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter ...</a></li>
<li><a href="https://www.unite.ai/semianalysis-estimates-inner-mongolias-34-gw-data-center-pipeline/">SemiAnalysis Estimates Inner Mongolia’s 34 GW Data Center ...</a></li>
<li><a href="https://news.lavx.hu/article/inner-mongolia-s-datacenter-market-reaches-34-gw-as-power-links-tighten">Inner Mongolia&#x27;s datacenter market reaches 34 GW as power ...</a></li>

</ul>
</details>

**Tags**: `#datacenters`, `#AI infrastructure`, `#China`, `#energy`, `#hardware`

---

<a id="item-tech-news-5"></a>
### [China Discloses Optimizely Vulnerability Attack on 178 Major Websites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

China&\#x27;s Ministry of State Security disclosed that attackers exploited a vulnerability in the website optimization platform Optimizely to inject malicious code into 178 major institutional websites, including BBC, CNN, HSBC, Zoom, and IKEA. According to the ministry, the victim website servers were not breached; the malicious script was delivered through Optimizely&\#x27;s official CDN alongside normal resources. The malicious payload was rewritten 26 times on the day of the incident, and blockchain records show the attackers&\#x27; cryptocurrency wallet received multiple payments. It remains unclear how many bank card numbers and login credentials were exfiltrated to attacker servers.

telegram · zaihuapd · Dec 20, 03:02

**「Background」** Optimizely is a web experimentation and personalization platform whose customers can add custom JavaScript through a Project JavaScript field, and that code is then delivered to site visitors via Optimizely&\#x27;s CDN. Because many large organizations embed this third-party script, a compromised Optimizely account or vulnerability in the platform can turn the CDN into a supply-chain channel for injecting malicious code without compromising the origin servers. Reports describe the disclosed incident as abuse of that mechanism rather than a direct breach of the affected websites.

**「Impact」** Visitors to the 178 affected sites—including BBC, CNN, HSBC, Zoom, IKEA, KLM, and Air France—were exposed to injected JavaScript that attempted to steal payment card data and swap cryptocurrency wallet addresses. The number of leaked card numbers and login credentials is still unknown.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261220A06ERE00">汇丰银行、宜家等178个机构官网被注入恶意代码，国安部：警惕正牌官网...</a></li>
<li><a href="https://news.now.com/home/life/player?newsId=669987">滙豐、CNN、BBC等178間機構網站捲網絡攻擊 惡意程式已全數清除 黑客涉...</a></li>
<li><a href="https://view.inews.qq.com/a/20261117A08IVB00">Optimizely 安全漏洞遭利用：汇丰、宜家、Zoom 等178家知名网站被投毒</a></li>
<li><a href="https://www.reflectiz.com/blog/optimizely-supply-chain-attack/">Optimizely Supply Chain Attack : Lessons From Zoom and... | Reflectiz</a></li>
<li><a href="https://jorgegraells.com/en/blog/optimizely-attack-malicious-code-cnn-bbc-klm-sites">Optimizely attack : malicious code on sites like CNN, BBC and KLM</a></li>
<li><a href="https://runtimeai.io/blog/2026-11-17-optimizely-supply-chain-attack.html">The Optimizely Supply - Chain Attack : 3 of... — RuntimeAI</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#supply-chain-attack`, `#web-security`, `#Optimizely`, `#CDN`

---

<a id="item-tech-news-6"></a>
### [Emby Server 4.10.2.0 Subtitle Conversion Flaw Allows Remote Code Execution](http://4.10.2.0/) ⭐️ 8.0/10

A GitHub security advisory discloses an unauthenticated parameter injection vulnerability in Emby Server&\#x27;s subtitle conversion endpoint, letting attackers inject parameters into ffmpeg. The flaw can trigger a bug in the built-in AC-4 decoder, causing a heap out-of-bounds write and arbitrary file write or control-flow hijack. A deterministic exploit chain without credentials has been verified on Emby Server 4.10.2.0; it can create or truncate files in writable paths, reset configuration to reach the startup wizard, gain administrator access, and execute code as the service user. Any deployment that exposes its HTTP port is affected.

telegram · zaihuapd · Dec 20, 11:18

**「Background」** Emby Server is a self-hosted personal media server that converts subtitles and media streams through ffmpeg. The affected subtitle conversion endpoint accepts unauthenticated requests and passes attacker-controlled arguments to a bundled custom ffmpeg fork, identified as version 5.1-emby\_2023\_06\_25\_p6. A published analysis guide explains the vulnerability&\#x27;s impact scope, exploitation methods, and protective measures for administrators.

**「Impact」** Any Emby Server 4.10.2.0 deployment with an accessible HTTP port is at risk of unauthenticated remote code execution as the service user.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/EmbySupport/Emby.Security/security/advisories/GHSA-vfxf-qh5w-fjfw">Unauthenticated argument injection in subtitle conversion → ...</a></li>
<li><a href="https://blog.lynxflow.co/en/posts/freebie-zaihuapd-45901/">Analysis and Protection Guide for Emby Subtitle Conversion ...</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#remote code execution`, `#Emby`, `#ffmpeg`, `#media server`

---

<a id="item-tech-news-7"></a>
### [A 17 year old macOS bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A technical investigation details a long-standing macOS bug involving HFS compression and file flag clearing. The core issue is that the filesystem allows the &\#x27;compressed&\#x27; flag to be cleared without decompressing the underlying file, which can leave files in an inconsistent state when utilities like install\(1\) modify flags on unmodified files. The bug highlights non-transparent behavior in Apple&\#x27;s filesystem compression, which retained the resource-fork style HFS Compression method when transitioning to APFS. Engineers working with Apple platforms and filesystems should be aware of these flag-handling quirks and their implications for POSIX file APIs.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** HFS Plus \(HFS+\) is Apple&\#x27;s legacy journaling file system introduced with Mac OS 8.1 and still supported on macOS alongside APFS. It can store transparently compressed files using a resource fork mechanism, with the compressed state indicated by a file flag such as UF\_COMPRESSED. The bug involves clearing that flag via APIs like chflags\(2\) or fchflags\(2\) without decompressing the file, causing the file to appear empty.

**「Impact」** Using \`install -C\` on macOS can clear the \`UF\_COMPRESSED\` flag from HFS-compressed files when the source and destination compare identical, making the destination file appear empty despite its data being intact.

**「Community Discussion」** Commenters largely agree the root cause is the filesystem&\#x27;s permission to clear the compressed flag without decompressing data, rather than install\(1\) itself. They note Apple kept the resource-fork HFS compression design for backward compatibility with older macOS versions like Leopard, but this leads to non-transparent behavior with POSIX file APIs and surprises for developers who still encounter data and resource forks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/HFS_Plus">HFS Plus - Wikipedia</a></li>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug</a></li>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug - blog.yossarian.net</a></li>
<li><a href="https://news.lavx.hu/article/17-year-old-macos-install-c-bug-can-make-hfs-compressed-files-appear-empty">17-year-old macOS install -C bug can make HFS-compressed ...</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#filesystems`, `#HFS+`, `#software bugs`, `#compression`

---

<a id="item-tech-news-8"></a>
### [DeepSeek AI Releases 3FS Distributed Filesystem for AI Workloads](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

DeepSeek AI has published 3FS, an open-source distributed filesystem targeting high-performance AI workloads, with FoundationDB used extensively for distributed metadata storage. The GitHub repository presents it as infrastructure for AI training, but the available item does not include detailed performance benchmarks or versioning information. The project&\#x27;s significance is that it offers a potential open-source alternative to expensive proprietary filesystems such as IBM GPFS in AI infrastructure.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background: 3FS Architecture and Metadata」** 3FS, also called Fire-Flyer File System, is a high-performance distributed file system designed to address the challenges of AI training and inference workloads. It uses a disaggregated architecture with a stateless metadata service that translates filesystem RPCs \(such as create, mkdir, and rename\) into transactions on FoundationDB, allowing metadata services to scale horizontally while FoundationDB handles data durability and concurrency control. The system is described as delivering high-performance distributed storage with support for specific AI workload requirements.

**「Community Discussion」** Comments note that the repository was previously published about two years ago with its commit history since cleared, and some question whether its throughput is low relative to underlying storage. Others highlight the complexity and cost of distributed filesystems at scale and confirm the use of FoundationDB.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/deepseek-ai/3FS">GitHub - deepseek-ai/3FS: A high-performance distributed file ...</a></li>
<li><a href="https://deepwiki.com/deepseek-ai/3FS/9-foundationdb-integration">FoundationDB Integration | deepseek-ai/3FS | DeepWiki</a></li>
<li><a href="https://deepwiki.com/deepseek-ai/3FS/1.1-system-architecture">System Architecture | deepseek-ai/3FS | DeepWiki</a></li>

</ul>
</details>

**Tags**: `#distributed-systems`, `#filesystem`, `#ai-infrastructure`, `#open-source`, `#deepseek`

---

<a id="item-tech-news-9"></a>
### [OpenAI Codex study: staff couldn&\#x27;t identify agent behavior in 43% of cases](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI released a study called &quot;Staying in the loop&quot; reporting that in quizzes about their own recent Codex sessions, researchers said they did not know what the agent had done in 43% of cases. The study involved 94 researchers answering 540 multiple-choice questions, and their attempted answers were correct only 45% of the time. The analysis examined 150,000 internal context windows from April to November. Codex mentioned fewer than half of its design decisions in its final answers. OpenAI noted that many experiments were low risk and that important results received additional checks.

telegram · zaihuapd · Dec 20, 16:56

**「Background」** Codex is an AI system that performs multi-step software engineering tasks within a session, and human oversight means users reviewing the agent&\#x27;s choices before accepting outputs. The study tested whether researchers could correctly recall or identify what Codex did in their own recent sessions.

**「Impact」** Developers using Codex may not be able to reliably audit agent decisions, as researchers failed to identify what the agent did in 43% of quizzed cases and Codex disclosed fewer than half of its design decisions.

**Tags**: `#AI agents`, `#human oversight`, `#Codex`, `#software engineering`, `#AI transparency`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Qualcomm Confirms Global Workforce Reduction; Sources Say About 7% of Staff Affected](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 7.0/10

Qualcomm confirmed on December 18 that it is reducing its global workforce; people familiar with the matter said the adjustment will involve about 7% of employees and continue through February 2027.

telegram · zaihuapd · Dec 20, 09:08

**「Background」** US media earlier reported 517 job cuts in California, and Qualcomm&\#x27;s mobile chip revenue fell 26% year-over-year to $5.137 billion last quarter.

**Tags**: `#Qualcomm`, `#layoffs`, `#semiconductors`, `#revenue decline`, `#workforce reduction`

---