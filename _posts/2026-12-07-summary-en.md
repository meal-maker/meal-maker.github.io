---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 30 items, 10 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean proof of resolution of singularities](#item-tech-news-1) ⭐️ 9.0/10
2. [Tencent Hy4, HyProver Solve 65 of 140 Open Math Problems](#item-tech-news-2) ⭐️ 9.0/10
3. [NSA Weighs Restrictions on AI-Powered Cryptography Work](#item-tech-news-3) ⭐️ 8.0/10
4. [China Inspects Registered AI Models: Over 60% Have Training Data Issues](#item-tech-news-4) ⭐️ 8.0/10
5. [Google DeepMind Open Sources Formal Papers with Lean 4](#item-tech-news-5) ⭐️ 8.0/10
6. [LLM UI smells and how to avoid them](#item-tech-news-6) ⭐️ 7.0/10
7. [ECDLP Benchmarking Site Draws Expert Discussion on Curve Security](#item-tech-news-7) ⭐️ 7.0/10
8. [Local Open-Weight Models Are Good Enough for Many Tasks, but Debate Remains](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz Reaches Preliminary Deal to Keep German Plants Open](#item-finance-news-1) ⭐️ 8.0/10
2. [Nasdaq reportedly starts 23/5 trading on Dec. 6, 2026](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

An anonymous submission claims to provide a Lean proof of the resolution of singularities, a long-standing open problem in algebraic geometry. No accompanying source text is available in the item, so the proof&\#x27;s correctness cannot be assessed from the supplied material. The problem is significant because Heisuke Hironaka won the Fields Medal for a restricted version, and the general case has remained open for roughly 60 years. If verified, the formalization would represent a major mathematical breakthrough and a notable validation of formal verification tools such as Lean.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities asks whether every algebraic variety can be transformed into a birationally equivalent smooth variety. Hironaka proved the characteristic-zero case in 1964 and received the Fields Medal for it, while the positive-characteristic case remains a major open problem and is the focus of recent workshops and partial results. A Lean formalization would provide a machine-checkable proof, but the available material does not yet specify whether the anonymous submission addresses the known characteristic-zero result or the open positive-characteristic case.

**「Potential impact on algebraic geometry and formal verification」** For algebraic geometers, a successful Lean verification of resolution of singularities in the remaining positive-characteristic case would settle a long-open problem and demonstrate that proof assistants can handle advanced mathematics. Until the code is publicly verified, the claim is unconfirmed.

**「Community Discussion」** Commenters focus on the unusual anonymity, with one suggesting the inference cost may have been in the millions of dollars, and another linking to a Lean Prover Zulip discussion. One asks about applicability to singularities in general relativity and quantum mechanics, while another prefers such anonymous proofs to AI companies&\#x27; self-promotion.

<details><summary>References</summary>
<ul>
<li><a href="https://www.math.columbia.edu/~woit/wordpress/?p=942">Proof of Resolution of Singularities in Characteristic p?</a></li>
<li><a href="https://hal.science/hal-00139445v2/document">Resolution of singularities of threefolds in positive characteristic II</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#lean`, `#algebraic-geometry`, `#mathematics`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Tencent Hy4, HyProver Solve 65 of 140 Open Math Problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 9.0/10

Tencent&\#x27;s open-source Hy4 model and HyProver multi-agent system solved 65 of 140 open mathematical problems, according to the project&\#x27;s reported results. The system integrates the Lean proof assistant as a trial-and-error verification loop, enabling formal proofs of previously open statements. Community commenters clarified that 52 problems were solved by the standalone Hy4 model and 13 additional problems when paired with HyProver, and noted that Hy4-Flash scored 32% on a 74-question AutoFormBench Lean subset. The result demonstrates meaningful progress in LLM-assisted theorem proving, though the extent to which Lean&\#x27;s feedback loop rather than the model&\#x27;s reasoning drove the successes remains debated.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Formal theorem proving with Lean requires mathematical statements and proofs to be expressed in a machine-checkable language, where a small trusted kernel verifies each inference step. Large language models have recently been used to propose candidate Lean proof steps, using the prover&\#x27;s feedback as a trial-and-error signal. This makes it possible to explore open mathematical problems by iteratively generating and checking formal proofs.

**「Impact」** Researchers and developers can access the open-source Hy4 and HyProver implementation to replicate or extend Lean-based theorem proving, but independent verification of the 65/140 result is still needed.

**「Community Discussion」** Commenters were impressed by Hy4&\#x27;s Lean benchmark performance relative to its modest general-intelligence index, but some argued that Lean&\#x27;s verification feedback loop is the primary enabler rather than the model&\#x27;s independent reasoning. Others cautioned that open-source models still trail systems like Claude Haiku on general intelligence and may not reliably solve open math problems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=WnKHskNts5Y">Intro to the Lean Theorem Prover | Jakob von Raumer... - YouTube</a></li>

</ul>
</details>

**Tags**: `#AI`, `#mathematics`, `#theorem-proving`, `#open-source`, `#LLMs`

---

<a id="item-tech-news-3"></a>
### [NSA Weighs Restrictions on AI-Powered Cryptography Work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported on December 6, 2026, that the U.S. National Security Agency is considering restrictions on AI-powered cryptography research by companies such as Google, OpenAI, and Anthropic, according to two people familiar with the matter. The proposed measures include requiring researchers to hold security clearances and giving the NSA priority access to major AI codebreaking discoveries. Google, OpenAI, and Anthropic have already paused such work at the NSA&\#x27;s request. If clearance requirements are imposed, this would be the most stringent U.S. restriction on cryptographic technology since the 1990s. OpenAI and Anthropic said that slowing legitimate research will not stop adversaries from making similar findings.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** US cryptography policy has historically included export controls and NSA influence over standards, most notably during the 1990s &\#x27;crypto wars,&\#x27; when strong encryption was treated as a munition. Recent AI advances have renewed concerns that machine learning could accelerate code-breaking, prompting the NSA to consider security clearances and a first-look rule for significant AI cryptanalysis findings; Reuters reported that Google, OpenAI, and Anthropic paused such research at the NSA&\#x27;s request.

**「Impact」** If implemented, U.S. AI researchers working on cryptanalysis would face security-clearance hurdles and NSA review or delay of breakthrough disclosures, potentially slowing open research without preventing foreign adversaries from achieving similar results.

**「Community Discussion」** Commenters expressed concern that the move signals NSA awareness of undisclosed classical cryptanalytic weaknesses, fears that frontier AI labs could be nationalized, and doubt about the legal authority to restrict domestic research. Others argued encryption may already be effectively dead due to recent AI capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-06/nsa-mulls-curbs-on-ai-powered-cryptography-work-reuters-says">NSA Weighs Limits on AI Cryptography Research, Reuters Reports</a></li>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#national security`, `#NSA`, `#AI research`

---

<a id="item-tech-news-4"></a>
### [China Inspects Registered AI Models: Over 60% Have Training Data Issues](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 8.0/10

China&\#x27;s Ministry of Public Security cybersecurity bureau stated that in 2026 it organized local public security cybersecurity departments to supervise and inspect registered AI large model services, finding that over 60% of enterprises had problems in training data source, labeling, and use. The inspection also found more than 200 AI services had not implemented the cybersecurity classified protection system. The bureau said that completing filing for an underlying large model does not exempt the caller from compliance; application-layer providers offering services to the public must independently complete registration and security assessment.

telegram · zaihuapd · Dec 6, 08:43

**「Regulatory context for AI services in China」** China requires generative AI services offered to the public to complete security assessments and register with the authorities, and operators must implement the Multi-Level Protection Scheme \(MLPS\) for network security. The Ministry of Public Security&\#x27;s Cybersecurity Bureau conducts inspections of registered AI model services to verify compliance with these obligations. In this context, the 2026 inspection found that underlying model registration does not exempt application-layer public-facing services from separate registration and security assessment.

**「Regulatory impact on AI service providers」** AI large model service providers in China must expect enforcement under the 2026 inspections: over 60% were found to have training data sourcing, labeling, or usage problems, and more than 200 services lacked required Multi-Level Protection Scheme compliance, with application-layer providers required to independently register and complete security assessments even if the underlying model is already filed.

**Tags**: `#AI regulation`, `#large language models`, `#data compliance`, `#cybersecurity`, `#China tech policy`

---

<a id="item-tech-news-5"></a>
### [Google DeepMind Open Sources Formal Papers with Lean 4](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of AI-generated Lean 4 formalizations of mathematics and computer science papers, distributed across 43 repositories. The initial release covers nearly 28,000 papers whose formalized code has been checked by the Lean 4 kernel. Among these, 1,109 papers are flagged as having key conclusions refuted, and DeepMind expects some of these contain errors or theorem statements that diverge from the original papers. The project provides a large-scale, machine-checkable corpus intended to support formal verification and AI-driven mathematical reasoning.

telegram · zaihuapd · Dec 7, 00:19

**「Lean 4 formal verification context」** Lean 4 is an interactive theorem prover that checks mathematical proofs using a small trusted kernel, so a formalization provides machine-verified assurance that definitions and theorem statements are consistent with the proof code. Formal Papers builds on PaperLib, a shared library of reusable definitions and theorems, to encode papers from mathematics and computer science; this enables large-scale, automated checking and comparison of key claims across many documents. Such machine-checked corpora help identify errors or misinterpretations when the formal statement diverges from the original paper, as with the flagged refutations.

**「Impact」** Researchers and developers can now use Google DeepMind&\#x27;s public, machine-checked Lean 4 corpus, including over 1,100 flagged refutations, to identify and avoid unreliable mathematical conclusions and to build on a shared PaperLib foundation. However, DeepMind notes the flagged refutations may include errors or theorem statements that deviate from the original papers, so they should be treated as candidates for review rather than definitive disproofs.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google- deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#lean4`, `#deepmind`, `#open-source`, `#ai-for-math`

---

<a id="item-tech-news-6"></a>
### [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A public gist titled &\#x27;LLM UI smells and how to avoid them&\#x27; catalogs common design pitfalls in interfaces generated by large language models and offers practical strategies to avoid them. The document was submitted to Hacker News, where it drew discussion, but the author \(HN user taylorfinley\) later said they did not submit it and intended it only as a quick reference to point an AI agent at when it produces a &\#x27;slop UI.&\#x27; The specific smells or avoidance techniques are not detailed in the provided source content. The item is relevant for frontend developers and others using LLM code generation because it addresses a common failure mode of generic AI-generated design.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**「Background」** Large language models trained on broad web data often produce user interfaces with common, generic design patterns—sometimes called &\#x27;slop&\#x27; or &\#x27;smells&\#x27;—such as unmotivated visual flourishes and layouts that fail to reduce cognitive friction. The gist is intended as a practical checklist for developers to recognize and avoid these patterns when instructing AI coding agents. The author later clarified that the document was a quick personal reference to throw at an agent, not a polished article for broad publication.

**「Impact」** Developers using LLM agents for frontend work can use the gist as a prompt or checklist to steer generated interfaces away from generic, formulaic UI patterns, though the full list of smells is not included in the available source.

**「Community Discussion」** Commenters debated whether LLMs are the sole cause of generic software design, with some pointing to Apple&\#x27;s human-directed UI trends; others argued that iterating beyond the &\#x27;average&\#x27; embedding vector is the developer&\#x27;s responsibility. One commenter challenged the gist&\#x27;s cinema camera analogy, and the author distanced themselves from the HN submission, stressing the gist is meant as an internal agent prompt.

<details><summary>References</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells . GitHub Gist : instantly share code, notes, and snippets.</a></li>

</ul>
</details>

**Tags**: `#UI/UX`, `#LLM`, `#AI code generation`, `#frontend`, `#design systems`

---

<a id="item-tech-news-7"></a>
### [ECDLP Benchmarking Site Draws Expert Discussion on Curve Security](https://ecdlp.live/) ⭐️ 7.0/10

ecdlp.live is an interactive site for benchmarking elliptic curve discrete logarithm \(ECDLP\) attacks against toy and model curves. In the Hacker News discussion, tptacek suggests the site&\#x27;s creator, Nick Sullivan, aims to demonstrate a new attack with a leaderboard, rather than a practical P-256 exploit, which would be an 8-figure cost at 80-bit security \(7 figures with AI assistance\). NelsonMinar adds that BN254 is used in production with an estimated work factor of 2^100 and links to an Ethereum Foundation security warning about the curve. Another commenter notes Satoshi&\#x27;s 18-year-old DSA-1024 PGP key has 80-bit security and speculates about the market impact if a wealthy firm cracked it.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** Elliptic-curve cryptography is a public-key approach whose security relies on the elliptic curve discrete logarithm problem \(ECDLP\): given a public base point and its scalar multiple, recovering the scalar is assumed to be computationally hard. For deployed curves, this hardness is often expressed as a bit-level work factor, and lower work factors mean a practical attack is closer even when no full public break exists.

**「BN254 security warning」** The Ethereum Foundation now treats BN254 as insecure against classical attackers, directly putting Tornado Cash and other zk-SNARK systems built on that curve at risk and prompting calls for users to withdraw funds rather than rely on its previously assumed ~100-bit security.

**「Community Discussion」** Commenters focus on practical security implications: tptacek estimates an 8-figure cost for demonstrating a P-256 exploit and suggests the site will show a gradient of effort on model curves, while NelsonMinar flags BN254&\#x27;s 2^100 work factor and Ethereum&\#x27;s warning. Another user raises the uncracked Satoshi DSA-1024 PGP key as a high-stakes target.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://blog.ethereum.org/2026/12/06/bn254-security-warning">A security warning about the BN254 curve | Ethereum ...</a></li>
<li><a href="https://thecybersecguru.com/advisory/bn254-insecure-ethereum-warning-tornado-cash/">BN254 Is Insecure: Ethereum&#x27;s Warning for Tornado Cash | The ...</a></li>
<li><a href="https://www.cryptotimes.io/2026/12/06/tornado-cash-at-risk-ethereum-foundation-calls-bn254-insecure-urges-user-withdrawals/">Tornado Cash at Risk: Ethereum Foundation Calls BN254 ...</a></li>

</ul>
</details>

**Tags**: `#elliptic-curve-cryptography`, `#ECDLP`, `#security`, `#cryptography`, `#blockchain`

---

<a id="item-tech-news-8"></a>
### [Local Open-Weight Models Are Good Enough for Many Tasks, but Debate Remains](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

The blog post argues that local open-weight language models are now practically good enough for many everyday tasks, citing recent models such as Qwen 3.8 27B as a turning point. The claim matters because developers could reduce dependence on cloud APIs for privacy, cost, and resiliency if local models meet their task-specific thresholds. Community comments add caveats: one user reports Qwen3.8-27B only matches Claude Haiku on average, another notes similar earlier claims around Gemma 4 26B A4B, and a third says local hardware economics remain unfavorable while GPU and RAM prices are high.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**「Background」** Local open-weight models are LLMs whose weights can be downloaded and run on user-owned hardware rather than through cloud APIs. The current &quot;good enough&quot; shift builds on earlier assessments such as Vicki Boykis&\#x27;s mid-2025 post claiming that local model capability crossed a line in the months prior. Community comparisons have cited models like Qwen3.8-27B and Gemma 4 26B A4B as notable turning points, often measured with benchmarks such as Epoch AI&\#x27;s ECI score.

**「Impact」** For developers considering replacing cloud LLM subscriptions with local models, the practical takeaway is to build task-specific benchmarks rather than assume broad parity: community reports range from &\#x27;solves nearly every task&\#x27; to &\#x27;only matches Claude Haiku,&\#x27; and hardware payback may require sustained high usage.

**「Community Discussion」** Commenters disagree on whether open-weight models are genuinely good enough: some report Qwen3.8-27B handles nearly all tasks in their domain, while others say it only trades blows with Claude Haiku and that local GPU economics don&\#x27;t yet pay off. Privacy remains the clearest reason to go local, with Qwen MoE models and tool calling noted as practical strengths.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50783316">Local models are good enough now | Hacker News</a></li>
<li><a href="https://sitepoint.moosend.com/show_campaign/352121f1-4ef3-4c6a-be42-c95482dd0eaa">Local models are good enough now</a></li>

</ul>
</details>

**Tags**: `#local LLMs`, `#open-weight models`, `#AI`, `#model evaluation`, `#software engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz Reaches Preliminary Deal to Keep German Plants Open](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary deal to keep all German plants open while workers give up the 35-hour week and work 2.5 extra unpaid hours per week; the company will invest over €7 billion in German vehicle assembly and parts plants.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The preliminary agreement follows months of dispute over labor costs and threatened plant closures, during which Mercedes-Benz warned that German production was losing competitiveness and workers staged warning strikes.

**「Impact」** The deal directly affects Mercedes-Benz&\#x27;s German plant workers, who lose the 35-hour workweek and must clock 2.5 extra unpaid hours per week, while keeping all German production sites open and securing over €7 billion in factory investment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usatoday.com/story/business/autos/foreign/2026/12/05/mercedes-benz-reaches-labor-deal-in-germany-after-strikes/93102504007/">Mercedes-Benz reaches labor deal in Germany after strikes</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/mercedes-benz-unions-agree-deal-170344684.html?fr=sycsrp_catchall">Mercedes-Benz and unions agree deal to keep German plants open</a></li>
<li><a href="https://www.politico.eu/article/mercedes-rules-out-closing-german-factories-after-deal-with-unions/">Mercedes rules out closing German factories after deal with ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/mercedes-benz-unions-agree-deal-170344684.html?fr=sycsrp_catchall">Mercedes-Benz and unions agree deal to keep German plants open</a></li>

</ul>
</details>

**Tags**: `#Mercedes-Benz`, `#labor agreement`, `#German auto industry`, `#manufacturing investment`, `#work hours`

---

<a id="item-finance-news-2"></a>
### [Nasdaq reportedly starts 23/5 trading on Dec. 6, 2026](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 8.0/10

A Telegram post claims Nasdaq launched a 23-hour, five-day trading week on local time Dec. 6, 2026 \(Dec. 7, 2026, 10:00 Beijing time\), with a one-hour daily maintenance pause from 09:00 to 10:00 Beijing time.

telegram · zaihuapd · Dec 7, 02:41

**「Background」** The launch follows a joint move by Nasdaq and NYSE Arca to extend U.S. equity trading beyond traditional daytime hours toward nearly continuous access.

**「Impact」** The post&\#x27;s editor note says the change creates several hours of overlapping trading with China&\#x27;s A-share market, so U.S. market events could affect A-shares and vice versa.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/06/nasdaq-nyse-arca-23-5-trading.html">U.S. stock exchanges begin 23 / 5 trading , moving ever closer to...</a></li>

</ul>
</details>

**Tags**: `#Nasdaq`, `#extended trading hours`, `#market structure`, `#A-shares`, `#global markets`

---