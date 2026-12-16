---
layout: default
title: "Horizon Summary: 2026-12-16 (EN)"
date: 2026-12-16
lang: en
---

> From 40 items, 15 important content pieces were selected

---

**Technology News**
1. [Researcher releases iOS zero-day after no response from Apple](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenPilot 1.0 Release](#item-tech-news-2) ⭐️ 8.0/10
3. [Google Releases Gemini Decision 2 for Decision-Making Tasks](#item-tech-news-3) ⭐️ 8.0/10
4. [LG TV Firmware Detects RTINGS Test Patterns to Alter Performance](#item-tech-news-4) ⭐️ 7.0/10
5. [AI Attack Tools Intensify Pressure to Pay Down Tech Debt](#item-tech-news-5) ⭐️ 7.0/10
6. [Go Project Requires Self-Review of LLM-Generated Contributions](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic and OpenAI Go SDKs Add 75 MB to Binaries](#item-tech-news-7) ⭐️ 7.0/10
8. [HN: Teams Build AI Tools but Rarely Adopt Colleagues’ Tools](#item-tech-news-8) ⭐️ 7.0/10
9. [Fly Sprites 2.0 Sandboxes Code Execution for Datasette Agent](#item-tech-news-9) ⭐️ 7.0/10
10. [iOS 27.3 Reintroduces iCloud Private Relay IP Leak via WebTransport](#item-tech-news-10) ⭐️ 7.0/10
11. [Baidu Wenxin Agent Platform to Shut Down December 31, 2026](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic Runs 43,000 Internal Claude Agents Simultaneously, 8x Employees](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenAI Jalapeño reportedly 17.1x more energy efficient than Nvidia Vera Rubin NVL72](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [Multi-Node Disaggregated Inference for Kimi K3.1 Pro on MI355X](#item-tech-blog-1) ⭐️ 10.0/10

**Financial News**
1. [Nvidia stock halves in 49 trading days, losing $2.9 trillion in market value](#item-finance-news-1) ⭐️ 9.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researcher lostfnm publicly released an iOS zero-day proof-of-concept on GitHub after Apple failed to respond to the report. The vulnerability reportedly allows any app to steal data from other apps, including Apple Photos and Apple Files, without requiring permissions or entitlements. According to community discussion, mitigations such as Lockdown Mode, uninstalling Shortcuts, or disabling Siri do not prevent exploitation, and it is unclear whether App Store review would catch malicious updates. The researcher argued that Apple has had enough time to address the report and should allocate more resources to its bug bounty program. The disclosure highlights a severe cross-app data theft issue with no official Apple response at the time of release.

hackernews · edent · Dec 15, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50906571)

**「Background」** Zero-day vulnerabilities are security flaws that become public before a vendor patch is available. Apple&\#x27;s responsiveness to outside reports has varied: in a notable 2021 case, Citizen Lab reported the FORCEDENTRY iMessage zero-click exploit and Apple confirmed it six days later, but independent bug reporters have also described long delays or silence from Apple. This context frames the release of an unpatched iOS flaw after the researcher received no response.

**「Impact」** iOS users face risk of unauthorized cross-app data theft by malicious apps, and no user-side mitigation has been identified, leaving them dependent on Apple to release a fix.

**「Community Discussion」** Commenters largely supported the disclosure, comparing it to historic vulnerability releases that improved security, and criticized Apple for remaining silent despite having ample resources. Some questioned whether App Store review would catch malicious updates and called for Apple to pay the bounty and apologize.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50906571">Researcher releases iOS zero - day after no response from Apple</a></li>
<li><a href="https://citizenlab.ca/research/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/">FORCEDENTRY: NSO Group iMessage Zero -Click... - The Citizen Lab</a></li>

</ul>
</details>

**Tags**: `#ios`, `#security`, `#zero-day`, `#vulnerability`, `#apple`

---

<a id="item-tech-news-2"></a>
### [OpenPilot 1.0 Release](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai has released OpenPilot 1.0, a major open-source advanced driver-assistance system version that is trained end-to-end on 10 million minutes of human driving. The release has drawn strong developer interest and active debate within the Hacker News community. Supporters describe long-term real-world use across multiple hardware generations as a significant quality-of-life improvement for commuting, while critics raise concerns about safety and question whether the training data volume is sufficient to handle edge cases. The discussion includes a cited NHTSA document alleging at least two crashes and three fatalities, though those claims are community-provided and not independently verified in the source. Key technical details available are limited to the 10-million-minute end-to-end training figure and hardware/vehicle support experiences shared by users.

hackernews · aghuang · Dec 15, 19:14 · [Discussion](https://news.ycombinator.com/item?id=50909348)

**「What is OpenPilot?」** OpenPilot is an open-source advanced driver-assistance system developed by comma.ai that provides steering, gas, and brake control through an end-to-end driving model. The project began with an alpha release ten years before version 1.0, marking a decade of development. The system also includes driver monitoring features such as always-on sleep detection, as noted in the official announcement and GitHub releases.

**「Regulatory probe into openpilot」** The NHTSA has opened an investigation into comma.ai&\#x27;s openpilot after five crashes into stopped or slow-moving in-lane vehicles killed three people and injured 11 others, covering an estimated 30,000 comma three, comma 3X, and comma four devices.

**「Community Discussion」** Commenters with years of Comma use report it as the single-best quality-of-life improvement for stop-and-go commutes, with one saying it saved hundreds of hours and another only buying supported cars. Others express concern over safety, citing an NHTSA PDF that lists two crashes and three fatalities, and argue that 10 million minutes of training data is insufficient; one suggests deploying it as a driving coach for learners before autonomous use.

<details><summary>References</summary>
<ul>
<li>Introducing openpilot 1.0 - comma.ai blog</li>
<li>openpilot — comma.ai</li>
<li>Releases · commaai/openpilot · GitHub</li>
<li>NHTSA investigates comma.ai&#x27;s openpilot over 5 crashes that killed 3 | Electrek</li>
<li>U.S. Department of Transportation National Highway Traffic Safety</li>
<li>NHTSA Opens Probe Into comma.ai openpilot Crashes - Self Drive News</li>

</ul>
</details>

**Tags**: `#open-source`, `#autonomous-driving`, `#machine-learning`, `#driver-assistance`, `#comma-ai`

---

<a id="item-tech-news-3"></a>
### [Google Releases Gemini Decision 2 for Decision-Making Tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 8.0/10

Google has released Gemini Decision 2, a new AI model focused on decision-making tasks, announced on its official blog and discussed on Hacker News. The model is designed for &quot;decision-model-shaped problems&quot; such as classification and option selection, and community members report practical results. One user testing coin image extraction found Gemini Decision 2 achieved about 93% accuracy for both year and type across a larger dataset when assigning from 130 possible years, though it cost about twice as much as a previous Gemini model. Another live comparison found the model marginally more accurate than Jev, but Jev was 3.3× faster and 60% cheaper. Commenters also note Google&\#x27;s long-term web scraping gives it a training data advantage, while some express caution about benchmark overfitting in competing models.

hackernews · ravenical · Dec 15, 22:07 · [Discussion](https://news.ycombinator.com/item?id=50911482)

**「What are decision models?」** Gemini Decision 2 is a specialized AI model for decision-making tasks, evaluated on benchmarks such as the Artificial Analysis Decision Index, AA-Omniscience-Decision, and MMLU-Pro. Its predecessor, Gemini Decision 1, set the baseline that Decision 2 improves upon, scoring 13 points higher on the Decision Index while retaining the same $0.10 per 1M input token price and adding audio, video, and PDF support. This context clarifies the model&\#x27;s role in agentic workflows where the model must choose among actions rather than simply generate text.

**「Impact」** Developers evaluating Gemini Decision 2 for decision-making workloads should expect strong accuracy on structured classification tasks \(e.g., 93% on coin year/type\) but at roughly twice the cost of previous Gemini models and slower, more expensive than Jev, which was 3.3× faster and 60% cheaper in one community test.

**「Community Discussion」** Community discussion highlights mixed experiences: the model is praised for Google&\#x27;s training data and fundamentals, but practical tests show it is only marginally more accurate yet significantly slower and costlier than Jev. Concerns are also raised about competing models being &\#x27;benchmaxxed&\#x27; and underperforming on out-of-distribution tasks.

<details><summary>References</summary>
<ul>
<li>Gemini Decision 2: A frontier decision model</li>
<li>Gemini Decision 2: Pricing, Benchmarks, API Setup… | Axentia</li>
<li>Google Unveils Next-Generation AI Decision Model Gemini Decision 2: Enhanced Performance and Speed at Unchanged Pricing</li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#Google`, `#decision models`, `#LLM`

---

<a id="item-tech-news-4"></a>
### [LG TV Firmware Detects RTINGS Test Patterns to Alter Performance](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings reported that LG TV firmware contains references to their name and uses them to detect test patterns, altering performance during review measurements. LG issued firmware version 43.22.38 on December 1st, which fixes judder when playing real-world content and removes the RTINGS reference from the judder function, but SDR brightness and white balance functions in the firmware still reference RTINGS. The affected behavior was discovered through testing and documented in a video, raising concerns about whether review results reflect real-world performance. The partial update confirms deliberate test-specific behavior and leaves two measurement areas still potentially skewed.

hackernews · zdw · Dec 16, 00:26 · [Discussion](https://news.ycombinator.com/item?id=50912948)

**「How TV review testing works」** RTINGS.com is a television review outlet that runs standardized test patterns to measure picture quality attributes such as judder, SDR brightness, and white balance. Independent benchmarking of consumer displays relies on these stimuli being treated like normal content, but some firmware includes detection routines that recognize specific test signals and alter processing to score better. The investigation found LG television firmware with code referencing RTINGS, implying the TV could identify review tests and adjust behavior accordingly.

**「Impact」** Reviews of affected LG TVs may overstate real-world performance for judder, brightness, and white balance, as test results can diverge from behavior outside test conditions.

**「Community Discussion」** Commenters debated whether the behavior should be considered fraud or simply gaming flawed benchmark tests, and questioned why the TV can achieve certain frame rates only when it recognizes test content. Some commenters also challenged the article&\#x27;s title, noting prior discussions had framed the issue differently.

<details><summary>References</summary>
<ul>
<li>Is Your TV Cheating? The RTINGS Firmware Investigation | The CyberSec Guru</li>
<li>LG TVs may use custom code to improve results of independent benchmarks — specific code was found in TVs&#x27; software, and it appears to game measurements for better test results | TechRadar</li>
<li>r/technology on Reddit: RTINGS discovers TV firmware designed to recognize its review test patterns</li>

</ul>
</details>

**Tags**: `#firmware`, `#hardware`, `#benchmarking`, `#consumer-electronics`, `#test-integrity`

---

<a id="item-tech-news-5"></a>
### [AI Attack Tools Intensify Pressure to Pay Down Tech Debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 7.0/10

Krebs on Security examines how AI-enabled attack tools are making accumulated technical debt a security liability by automating vulnerability discovery and exploitation. The article highlights that automated attackers can use feedback from one vulnerability to plan the next, while defensive responses in many organizations remain manual and firefighting consumes significant time. This shift increases pressure on teams to reduce legacy code and exposure rather than treat tech debt as a deferred maintenance problem. No specific tool names, versions, or quantitative performance data are available in the supplied source excerpt.

hackernews · notfried · Dec 16, 03:26 · [Discussion](https://news.ycombinator.com/item?id=50914441)

**「Background」** Technical debt refers to accumulated legacy code, unpatched systems, and deferred security maintenance that organizations tolerate because it still functions. AI-enabled attack tools automate vulnerability discovery and exploitation, lowering the skill and time required for intruders, which makes previously acceptable tech debt more dangerous. The article&\#x27;s &\#x27;margin call&\#x27; metaphor describes how these tools force organizations to address overdue security obligations immediately, as cybercriminals increasingly succeed by exploiting known weaknesses rather than novel zero-days.

**「Impact」** Organizations with legacy, internet-exposed systems face mounting operational burden from automated attacks that iterate faster than manual defensive responses, as reflected in reports of teams spending significant time firefighting such instances.

**「Community Discussion」** Commenters express concern that the open internet has no long-term solution, with one suggesting airgapping sensitive systems, reducing cloud and IoT exposure, and another questioning why automated defense tools lag behind AI attacks. One commenter attributes the defense gap partly to closed-source frontier cybersecurity models, and another reports their organization lost significant time firefighting automated attack instances.

<details><summary>References</summary>
<ul>
<li>AI Attack Tools are Making Margin Calls on Tech Debt – Krebs on Security</li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#tech debt`, `#software engineering`, `#automated attacks`

---

<a id="item-tech-news-6"></a>
### [Go Project Requires Self-Review of LLM-Generated Contributions](https://go.dev/blog/llm-era) ⭐️ 7.0/10

The Go project has announced that contributors must self-review and fully understand LLM-assisted contributions before requesting maintainer review of code or bug reports. The policy responds to rising LLM-generated submissions that increase maintainer burden and may contain subtle errors or cut corners. It is described as lenient and reasonable, emphasizing human oversight rather than banning AI. The announcement highlights that LLM output is limited only by user imagination and token cost, so authors need deep understanding of what is being built and expected.

hackernews · technics256 · Dec 15, 14:53 · [Discussion](https://news.ycombinator.com/item?id=50905666)

**「Background」** Go is a widely used open-source programming language whose development depends on community contributions reviewed by maintainers. The rise of large language model coding assistants has lowered the barrier to producing plausible-looking patches, leading maintainers to worry about review burden and quality. The Go team&\#x27;s blog post &\#x27;Go Contributions in the LLM Era&\#x27; formalizes expectations for such AI-assisted contributions.

**「Impact」** Contributors to the Go project must now take responsibility for validating and explaining any AI-generated patches before submitting them, shifting review effort onto authors.

**「Community Discussion」** Commenters broadly support the policy as refreshing and reasonable, but some note it lacks strong enforcement and may require a reputational system to deter contributors who mistakenly believe they understand LLM output.

<details><summary>References</summary>
<ul>
<li>Go Contributions in the LLM Era - The Go Programming Language</li>
<li>The Go Blog - The Go Programming Language</li>

</ul>
</details>

**Tags**: `#go`, `#open-source`, `#llm`, `#software-engineering`, `#ai-policy`

---

<a id="item-tech-news-7"></a>
### [Anthropic and OpenAI Go SDKs Add 75 MB to Binaries](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 7.0/10

The author investigated why adding the Anthropic and OpenAI Go SDKs increased an application&\#x27;s binary size by 75 MB. The main cause identified is that dependencies like html/template and gRPC disable Go&\#x27;s method pruning, preventing the linker from stripping unused code. This pulls large transitive dependencies into otherwise small Go programs. The write-up provides concrete technical details on the dependency chain and method pruning behavior. The issue affects Go developers integrating widely used AI SDKs and has prompted SDK maintainers to investigate fixes.

hackernews · jo3\_l · Dec 15, 16:19 · [Discussion](https://news.ycombinator.com/item?id=50906767)

**「Go dead code elimination and reflection」** In Go, the linker can normally prune unreachable methods, but packages that use reflection force the compiler to retain them because it cannot know which methods will be invoked dynamically. The html/template package is one such reflection-heavy dependency, and importing it in a library can disable dead code elimination for large portions of transitively pulled code. AI SDKs that depend on html/template or gRPC therefore embed substantial unused code, which is the underlying mechanism behind reports of 75 MB of binary bloat when adding Anthropic&\#x27;s and OpenAI&\#x27;s Go SDKs.

**「Impact」** Go developers who use the Anthropic or OpenAI SDKs should expect roughly 75 MB of extra binary size unless they address the pruning blockers or replace the SDKs with direct HTTP calls.

**「Community Discussion」** Commenters broadly agree the SDKs are bloated and describe successful workarounds: one kept a ~30 MB multi-SDK desktop app by fixing four pruning blockers, while another used direct HTTP calls for seven providers at only 4,331 lines and 0.2 MB. An OpenAI maintainer confirmed the issue and said the team cut 20% of binary size in a follow-up commit, with further reductions and a possible Responses API endpoint-only SDK under discussion.

<details><summary>References</summary>
<ul>
<li>Anthropic and OpenAI Go SDKs — 75 MB added to… | AI/TLDR</li>

</ul>
</details>

**Tags**: `#Go`, `#SDK`, `#binary-size`, `#OpenAI`, `#Anthropic`

---

<a id="item-tech-news-8"></a>
### [HN: Teams Build AI Tools but Rarely Adopt Colleagues’ Tools](https://news.ycombinator.com/item?id=50908326) ⭐️ 7.0/10

An Ask HN discussion reports that engineering teams are producing many AI-assisted internal tools—often called &\#x27;vibecoded&\#x27; tools—for repetitive workflows, but colleagues rarely adopt one another&\#x27;s tools. Commenters attribute this to the low cost of prompting a personal tool versus the effort required to learn someone else&\#x27;s interface, quirks, edge cases, documentation, and error handling. Some contributors note they do not even reuse their own AI-generated tools because building generally useful software remains hard, though the source code is often recycled as a starting point. A recurring concern is that this tool proliferation expands the attack surface through unvetted dependency trees on individual laptops. The thread frames the pattern as an industry-wide mismatch between the desire to be a toolmaker and actual user needs.

hackernews · ex-aws-dude · Dec 15, 18:02

**「Background」** Vibe coding refers to using natural language prompts to generate software with AI assistance, often without manual review of the generated code. Because teams can produce small internal tools quickly, a proliferation of unvetted tools can increase security and dependency risks: Veracode research found AI-generated code failed security tests in 45% of cases, and AI-authored PRs generated 2.74 times more security issues specifically. This context helps explain why coworkers may hesitate to adopt others&\#x27; AI-built tools.

**「Impact」** Engineering organizations that allow widespread AI-assisted internal tooling may face duplicated maintenance effort and increased security risk from unvetted personal dependency trees instead of shared, reviewed tools.

**「Community Discussion」** Commenters broadly agree that adoption friction outweighs the benefit when building a personal AI tool is fast, while a tools-team member notes reusable tools need thoughtful interfaces, documentation, and error handling. Some point out that many builders are motivated by being seen as toolmakers rather than by user needs, and one commenter says even the authors often do not use their own vibecoded tools.

<details><summary>References</summary>
<ul>
<li>Vibe Coding Security: Why 45% of AI Code Fails Security Tests</li>
<li>Vibe Coding Security Crisis: Credential Sprawl and SDLC Debt</li>

</ul>
</details>

**Tags**: `#vibe-coding`, `#developer-tools`, `#software-engineering`, `#security`, `#team-collaboration`

---

<a id="item-tech-news-9"></a>
### [Fly Sprites 2.0 Sandboxes Code Execution for Datasette Agent](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Fly.io released Sprites 2.0, an upgraded version of its sandboxing product, on December 15, 2026. Simon Willison demonstrated a new Datasette Agent plugin, datasette-agent-sandbox-sprites, that uses Sprites as a sandboxed code execution environment. The plugin is the first backend for his planned general datasette-agent-sandbox abstraction. It enables Datasette Agent to import arbitrary data and run cleanup operations that cannot be expressed using only SQL queries. Willison notes that Fly.io has sponsored his work in the past but that he was not compensated for this video.

rss · Simon Willison · Dec 15, 23:54

**「Background」** Datasette Agent is a tool that lets AI agents work with data through SQL queries and plugins. Fly Sprites provides persistent, hardware-isolated Linux environments with a REST API, enabling arbitrary code execution in a sandbox. The new datasette-agent-sandbox-sprites plugin is the first backend for a planned general sandbox abstraction in Datasette Agent.

**「Impact」** Datasette Agent users can now run arbitrary code in isolated Fly.io Sprites environments for data import and cleanup tasks through the datasette-agent-sandbox-sprites plugin.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-agent-sprites">GitHub - datasette / datasette - agent - sprites : Datasette Agent tools for...</a></li>

</ul>
</details>

**Tags**: `#sandboxing`, `#datasette`, `#fly-io`, `#ai-agents`, `#plugins`

---

<a id="item-tech-news-10"></a>
### [iOS 27.3 Reintroduces iCloud Private Relay IP Leak via WebTransport](https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273) ⭐️ 7.0/10

Security researchers Mysk report that iOS 27.3 reintroduces a previously fixed iCloud Private Relay IP address leak through WebTransport. The update was intended to make WebTransport respect proxy configurations, causing connections to fail rather than bypass proxies when no compatible proxy server is available. However, the same proxy-handling change also bypasses Private Relay, allowing WebTransport connections to establish directly and expose users&\#x27; IP addresses. Mysk suspects that some commits from the original fix were not merged into the branch that handled the proxy changes. This is a security regression affecting a widely used Apple privacy feature.

telegram · zaihuapd · Dec 15, 13:39

**「Background」** iCloud Private Relay is a privacy feature for iCloud+ subscribers that obscures a user&\#x27;s IP address and browsing activity by routing traffic through Apple-operated proxy servers. WebTransport is a web API that can establish direct connections, and in August researchers found it could leak IP addresses despite Private Relay; that issue was fixed in iOS 26.6.1 and remained fixed through iOS 27.2.1. The iOS 27.3 change attempted to make WebTransport respect proxy configuration, but it has reintroduced the bypass.

**「Impact」** iOS 27.3 users with iCloud Private Relay enabled may have their real IP addresses exposed through WebTransport connections, undermining the feature&\#x27;s privacy protection.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnet.com/tech/mobile/ios-27-3-icloud-private-relay-leak/">iOS 27 . 3 Springs a Familiar Leak : iCloud Private Relay Not... - CNET</a></li>
<li><a href="https://appleinsider.com/articles/26/12/15/icloud-private-relay-is-leaky-again-in-ios-273">iCloud Private Relay is leaky again in iOS 27.3</a></li>
<li><a href="https://www.techradar.com/phones/ios/psa-ios-27-3-has-reportedly-broken-icloud-private-relay">PSA: iOS 27.3 has reportedly broken iCloud Private Relay | TechRadar</a></li>

</ul>
</details>

**Tags**: `#security`, `#privacy`, `#iOS`, `#networking`, `#Apple`

---

<a id="item-tech-news-11"></a>
### [Baidu Wenxin Agent Platform to Shut Down December 31, 2026](https://finance.sina.com.cn/roll/2026-12-16/doc-inkehukt1901298.shtml) ⭐️ 7.0/10

Baidu announced on December 16 that its Wenxin intelligent agent platform will stop operating at 00:00 on December 31, 2026. At that time, user-created agents, plugins, workflows, knowledge bases, and other related services will become unavailable, and the platform is urging users to back up and migrate their data in advance. Users with platform earnings must withdraw them as soon as possible via the Baidu trading platform. The platform had already closed entry points for creating agents, creating clones \(做同款\), and creating workflows on August 31 of this year.

telegram · zaihuapd · Dec 16, 03:27

**「Background」** Baidu’s Wenxin intelligent agent platform allowed users to create and manage AI agents, plugins, workflows, and knowledge bases. According to the announcement, the platform had already closed its agent-creation, make-same-style, and workflow-creation entry points on August 31, 2026, before announcing the full shutdown on December 16, 2026. The shutdown, scheduled for December 31, 2026, means these user-created resources will become inaccessible unless backed up or migrated beforehand.

**「Impact」** Users of Baidu&\#x27;s Wenxin intelligent agent platform must back up and migrate their intelligent agents, plugins, workflows, and knowledge bases before 00:00 on December 31, 2026, because those resources and related services will become inaccessible after that time; users with earnings also need to withdraw funds via Baidu Trading Platform before the shutdown.

**Tags**: `#Baidu Wenxin`, `#AI Agent Platform`, `#Platform Shutdown`, `#China Tech`, `#Software Engineering`

---

<a id="item-tech-news-12"></a>
### [Anthropic Runs 43,000 Internal Claude Agents Simultaneously, 8x Employees](https://www.anthropic.com/institute/scaling-agents) ⭐️ 7.0/10

Anthropic reported on December 15 that by October 2026 its most-used internal platform ran about 43,000 Claude agents simultaneously, roughly eight times its 5,300 employees, and about three-quarters of agents collaborated in groups of at least 10. The share of complex open-ended work successfully handled by internal agents rose from 5% in March to 41% by October. Anthropic said the agents could complete in one afternoon the amount of work done in all of March, and in a simulated AI research task a 20-agent team reached the same model-training speedup as a 5-agent team in about half the time. These figures are self-reported and not independently verified.

telegram · zaihuapd · Dec 16, 03:55

**「Background」** Anthropic is an AI research company known for developing Claude, a language model assistant. The term &quot;agents&quot; refers to software systems that can perform multi-step tasks autonomously or in coordination with other agents, often using large language models. The findings discussed are from a report by the Anthropic Institute, which describes internal deployments rather than independent academic validation.

**「Impact」** For organizations evaluating Claude-based automation, the report suggests agent fleets can now handle a sizable share of complex open-ended work, but the 5% to 41% success-rate jump and throughput claims remain unverified.

<details><summary>References</summary>
<ul>
<li><a href="https://cellcog.ai/blog/anthropic-agent-teams-scaling/">Anthropic Has 43,000 Agents for 5,300 Employees | CellCog</a></li>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#Anthropic`, `#Claude`, `#software engineering`, `#automation`

---

<a id="item-tech-news-13"></a>
### [OpenAI Jalapeño reportedly 17.1x more energy efficient than Nvidia Vera Rubin NVL72](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 7.0/10

SemiAnalysis reports that OpenAI&\#x27;s first in-house AI chip, Jalapeño, achieved roughly 17 times the per-watt token throughput of Nvidia&\#x27;s Vera Rubin NVL72 in an AgentX test. The comparison used Meta&\#x27;s open-source Muse Spark Open 816B model, with both systems showing similar P90 end-to-end latency: 4.36 seconds for Jalapeño versus 4.39 seconds for Vera Rubin NVL72. At comparable latency, Jalapeño delivered about 22.1 million tokens per second per megawatt, while Vera Rubin NVL72 delivered about 1.29 million tokens per second per megawatt. If confirmed, this would be a significant energy-efficiency gain for large-model inference, but the underlying post is brief and lacks detailed methodology, so the claim remains unverified.

telegram · zaihuapd · Dec 16, 07:26

**「Background」** OpenAI’s Jalapeño is its first custom inference chip, detailed publicly at Hot Chips, and SemiAnalysis has compared its performance per watt against Nvidia systems. Nvidia’s Vera Rubin NVL72 is a platform that Nvidia says delivers up to 30 times higher throughput per megawatt than GB300 NVL72. SemiAnalysis benchmarks have shown Jalapeño beating Nvidia’s Blackwell on performance per watt.

**「Impact」** If the result is reproducible, OpenAI could run large-model inference at far lower energy cost per token than Nvidia&\#x27;s upcoming Vera Rubin NVL72, potentially affecting accelerator choices and datacenter power planning.

<details><summary>References</summary>
<ul>
<li><a href="https://theplanettools.ai/blog/openai-jalapeno-nvidia-vera-rubin-efficiency-claims-dont-compare-2026">30 x vs 1.9 x : The Chip Numbers That Don&#x27;t Compare | ThePlanetTools.ai</a></li>
<li><a href="https://deniz.in/openai-s-first-custom-chip-jalapeno-beats-blackwell-on-efficiency-in-semianalysi">OpenAI &#x27;s first custom chip Jalapeño beats… · Deniz Genc</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI chips`, `#energy efficiency`, `#Nvidia`, `#inference benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Multi-Node Disaggregated Inference for Kimi K3.1 Pro on MI355X](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 10.0/10

rss · vLLM Blog · Dec 16, 00:00

**「Background」** Multi-turn agentic workloads like AgentX replay 100K+ token histories, making serving cost per token a TCO problem. The author notes that single-node serving of Kimi K3.1 Pro forced prefill and decode to share one parallelism layout and HBM pool, stranding compute at low concurrency and exhausting KV capacity.

**「Solution」** The multi-node design decouples prefill \(TP8/DCP8 + EP8\) from decode \(replicated DCP1 K=7 for low-ITL or DCP8 K=4 for throughput\) and uses same-rail MoRI-IO to hand off between layouts. A ~1.8 TB/node host-DRAM MoRI-UMBP pool supplies 62.2% of prefill tokens at c264, with Shortest-Prefill-First and load-aware routing cutting post-restore wait 66.6% and P90 TTFT 11.7%. EP8 initially slowed a 128K benchmark by 11%, but replicating shared/latent weights to eliminate TP collectives and enabling 4-bit MXFP4 produced a 14.7% faster median wall time while HBM dedup preserved 44.7–72.6 GiB KV/GPU. The recipes lift tokens/$ by 21.9–48.4% over single-node, reaching 63.1M tokens/$ at c264 and 335.3 tok/s/user at c8.

**「Takeaway」** The author concludes that right-sizing phase parallelism, co-designing collective removal with HBM recovery, and replacing GPU recompute with host-memory scheduling are key levers that improve serving TCO.

**Tags**: `#LLM serving`, `#disaggregated inference`, `#vLLM`, `#performance optimization`, `#AMD Instinct`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Nvidia stock halves in 49 trading days, losing $2.9 trillion in market value](https://www.marketwatch.com/story/nvidias-stock-has-officially-shed-50-in-less-than-50-trading-days-we-think-it-will-be-hard-for-a-while-781ee437?mod=home_lead) ⭐️ 9.0/10

Nvidia&\#x27;s stock closed at $119.22 on December 15, 2026, down 50.17% from its October 6 record closing high of $239.24, erasing about $2.9 trillion in market capitalization over 49 trading days.

telegram · zaihuapd · Dec 16, 01:46

**「Background」** The decline leaves Nvidia at its lowest since May 9, 2025, with a 2026 year-to-date loss of more than 36%, the second-worst in the Philadelphia Semiconductor Index.

**Tags**: `#Nvidia`, `#stock market`, `#market capitalization`, `#semiconductors`, `#market volatility`

---