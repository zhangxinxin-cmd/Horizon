---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 37 items, 5 important content pieces were selected

---

1. [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE (CVSS 9.8)](#item-1) ⭐️ 9.0/10
2. [Anna's Archive, Major Shadow Library Search Engine, Appears to Have Shut Down](#item-2) ⭐️ 8.0/10
3. [Google launches Gemini Titanium, a gated frontier model for cyber defense](#item-3) ⭐️ 8.0/10
4. [Google Gemini Starts Operating Your Mac for You](#item-4) ⭐️ 8.0/10
5. [Jilin University teams set 270 K superconductivity record in La-Sc-H hydrides](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Oracle Patches Oracle24Shell, a 24-Year-Old Pre-Auth RCE (CVSS 9.8)](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle fixed CVE-2026-127507, dubbed Oracle24Shell, in its December 2026 Critical Patch Update; the flaw is a pre-authentication remote code execution bug in Oracle XML DB that lets an unauthenticated attacker run operating-system commands as the oracle account, rated CVSS 9.8. Administrators are urged to upgrade to 19.33 or 23.26.4 and above (21c gets the December patch) and to restrict access to the default TNS listener port 1521. Oracle Database underpins a huge share of enterprise ERP, financial and healthcare workloads, so an unauthenticated, network-reachable flaw that can yield full database compromise, data exfiltration and lateral movement is among the most dangerous classes of bug an organization can face. With technical analyses and third-party exploit code already circulating, exposure is highest for anyone who has left port 1521 open to untrusted networks. The bug is an out-of-bounds write caused by an integer underflow while parsing malformed HTTP authorization headers, and it can be triggered either through the regular web interface or directly via the database listener on port 1521, without leaving the usual failed-login audit trail. Affected releases are 19.3–19.32, 21.3–21.24 and 23.4.0–23.26.3 (including Free Edition), while unsupported versions such as 9.2 and 10.2 share the same underlying flaw but will never receive a normal patch and should be upgraded or strictly firewalled.

telegram · zaihuapd · Dec 16, 16:25

**Background**: Oracle XML DB (XDB) is a component that ships enabled by default with Oracle Database and exposes XML storage and HTTP-based access to the database. The Oracle Net Listener on TCP port 1521 is the standard entry point where clients hand off connections to the database, and Oracle's container images publish it by default, which is why researchers warn that administrators must check which services the listener exposes rather than only whether a separate web port is open. Pre-authentication RCE means the attacker needs no valid credentials at all, and an integer underflow occurs when a value drops below its minimum, here corrupting memory during header parsing.

<details><summary>References</summary>
<ul>
<li><a href="https://securityonline.info/oracle24shell-oracle-database-rce-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): Oracle Database RCE</a></li>
<li><a href="https://socradar.io/blog/oracle24shell-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): What You Need to Know</a></li>
<li><a href="https://orca.security/resources/blog/cve-2026-127507-oracle24shell-24-year-old-oracle-database-flaw-enables-pre-auth-remote-code-execution/">CVE-2026-127507: Oracle24Shell Pre-Auth RCE | Orca</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#Oracle`, `#CVE`, `#database`, `#RCE`

---

<a id="item-2"></a>
## [Anna's Archive, Major Shadow Library Search Engine, Appears to Have Shut Down](https://annas-archive.gl/) ⭐️ 8.0/10

Anna's Archive, the open-source metasearch engine that indexed pirated books and academic papers from sources like Sci-Hub, Z-Library, and Library Genesis, appears to have gone offline, with its .gl domain no longer serving the service. The apparent shutdown was reported via the site's own URL and triggered a score of 8.0/10 on Hacker News, where commenters treated it as a significant loss for open access. Anna's Archive had become the de facto front door to the shadow-library ecosystem, aggregating records from Sci-Hub, Z-Library, and LibGen into a single searchable catalog, so its disappearance removes a critical access point for researchers, students, and readers without institutional subscriptions. The event also sharpens debate over who bears responsibility for long-term digital preservation when informal, community-maintained infrastructure is the only thing standing between knowledge and paywalls. Anna's Archive launched shortly after law enforcement efforts to shut down Z-Library in 2022 and functioned as a meta-search layer rather than a host, pointing users to third-party download sources. Commenters noted that redundancy is fragile: one self-hoster reported spending roughly €11,000 on a Dell R740xd2 with 18 x 22TB drives plus about €100 per month in electricity to mirror Sci-Hub, Z-Library, and LibGen content, while others said the torrents themselves suffered from poor categorisation and too few seeders.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Background**: A shadow library is an online repository or index that provides free access to digital copies of books, academic articles, and other copyrighted material without the authorization of copyright holders or publishers, making it illegal or dubiously legal in many jurisdictions. Anna's Archive was an open-source search engine for such shadow libraries, launched by the pseudonymous Anna shortly after law enforcement efforts to shut down Z-Library in 2022; it operated as a metasearch engine that could locate content from third-party sources including Sci-Hub, Z-Library, and Library Genesis forks. Because academic publishers typically gate research behind paywalls, these sites became widely used by students and researchers who lack institutional subscriptions, even as publishers pursued legal action against them.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna ' s Archive - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://torrentfreak.com/annas-archive-opens-the-door-to-z-library-and-other-pirate-libraries-221118/">" Anna ' s Archive " Opens the Door to Z-Library and Other Pirate Lib...</a></li>

</ul>
</details>

**Discussion**: Commenters largely expressed sadness and pragmatic reflection rather than celebration, with one invoking David Graeber's argument that informal and sometimes illegal systems inevitably spring up when formal institutions under-serve people and are necessary for a functional society. Several shared practical workarounds — pointing to open-slum.org, Z-Library and LibGen as covering most of the same ground, and the newer WeLib — while others described how hard it is to sustain mirrors: unfiltered torrent categories deterred potential seeders, and even dedicated self-hosters found the costs and noise significant.

**Tags**: `#digital-preservation`, `#shadow-libraries`, `#open-access`, `#information-policy`, `#copyright-piracy`

---

<a id="item-3"></a>
## [Google launches Gemini Titanium, a gated frontier model for cyber defense](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

Google announced Gemini Titanium, a purpose-built frontier Gemini model for cyber defense covering vulnerability discovery, exploitability testing, red teaming and patch writing, released through its gated Fairwind Program alongside a companion offering called Fairwind Beacon. Google said Wiz, its largest-ever acquisition, used Titanium to find flaws in 10 hours that its general-purpose model had missed after more than 400 hours of effort. A frontier model tuned specifically for defensive security signals that major labs now see cyber as a first-class product category rather than a generic use case, and it could meaningfully compress the time defenders spend on triage, exploit validation and patching. At the same time, distributing offensive-capable security AI only to vetted customers raises hard questions about who gets to defend themselves and whether smaller teams are structurally excluded. Access is gated behind an application and vetting process rather than open availability, and Google's risk framing ranks reverse engineering as a higher-risk capability than penetration testing — a ranking commenters found counterintuitive given how useful decoding malicious scripts and executables is for defenders. The release sits under Google DeepMind's Fairwind Program umbrella for purpose-built Gemini cyber models.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**Background**: As frontier models have grown better at finding and exploiting software vulnerabilities, labs have started separating cyber-capable releases from general ones and shipping them through 'trusted access' programs that verify customers before granting use — OpenAI runs a comparable Trusted Access for Cyber program, and AWS now brokers such provider programs through Bedrock. Industry bodies such as the Frontier Model Forum and national agencies like the UK's NCSC have been publishing frameworks and warnings that distinguish deliberate misuse of cyber-capable models from unintended hazards that emerge from those capabilities, which is the policy backdrop against which gated releases like Titanium are designed.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models ... — Google DeepMind</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://openai.com/index/trusted-access-for-cyber/">Introducing Trusted Access for Cyber - OpenAI</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly skeptical: several questioned why reverse engineering is rated more dangerous than penetration testing, worried that vetting requirements across the industry (including open-weight vendors) lock out independent and non-enterprise developers, and pressed on who the 'trusted customers' actually are and whether small startups should care at all. One commenter offered the wry take that Google is 'the immortal snail' that will eventually win the AI race.

**Tags**: `#AI security`, `#Google Gemini`, `#LLM`, `#cybersecurity`, `#model access policy`

---

<a id="item-4"></a>
## [Google Gemini Starts Operating Your Mac for You](https://t.me/zaihuapd/45803) ⭐️ 8.0/10

Google has added a "computer operation" (computer use) feature to the Mac Gemini app, allowing the AI to click, type, navigate menus, and fill out forms on the user's behalf to complete tasks. It is available to US-based users of Gemini on Mac who subscribe to Google AI Plus, Pro, or Ultra, according to a Bloomberg-sourced report. This puts an autonomous desktop agent into a mainstream consumer app, following similar moves by OpenAI and Anthropic, so ordinary paying users—not just developers—can hand off multi-step GUI tasks to an AI. It also signals that Google is betting on shipped safety guardrails, rather than withholding the capability, as the differentiator for consumer agent adoption. Gemini runs in a separate background window so the user keeps their own screen, cursor, and control; users can restrict which apps it may access, watch its actions live, pause it at any time, and approve actions before critical steps. The rollout is currently limited to US subscribers of the paid Google AI tiers on macOS.

telegram · zaihuapd · Dec 16, 05:43

**Background**: "Computer use" agents are AI models that operate graphical user interfaces the way a person does—reading the screen, moving the cursor, clicking buttons, choosing menus, and typing into fields—instead of relying on APIs or scripts. OpenAI introduced this capability with its Computer-Using Agent (CUA) powering Operator in early 2025, and Anthropic and Microsoft have since shipped comparable desktop-automation tooling. Because such agents can act with the user's full permissions, vendors typically pair them with approval prompts, scoped app access, and the ability to pause or take over mid-task.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/computer-using-agent/">Computer-Using Agent - OpenAI</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html">AI Agent Security - OWASP Cheat Sheet Series</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#computer use`, `#Google Gemini`, `#macOS`, `#AI safety controls`

---

<a id="item-5"></a>
## [Jilin University teams set 270 K superconductivity record in La-Sc-H hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two independent teams at Jilin University's College of Physics — Liu Guangtao's group and Huang Xiaoli's group — each reported superconducting transitions at or above 270 K in high-pressure lanthanum-scandium hydrides, with two separate papers published back-to-back in Nature. Liu's team prepared the cage-like hydride LaSc₂H₂₄ and reproduced transitions above 270 K across more than ten samples, while Huang's team confirmed a similar transition in cubic La-Sc-H and verified the role of hydrogen vibrations via deuterium substitution. This is the highest superconducting transition temperature yet reported for a hydrogen-rich compound, pushing the field into the 270 K range — only a few degrees below the freezing point of water and roughly 20 K above the previous lanthanum hydride benchmark. Just as important, the results come from two separate groups working independently, addressing the reproducibility doubts that have shadowed high-pressure superhydride claims and giving theorists a clearer target for designing even higher-temperature materials. The hydrides still superconduct only under high pressure produced inside diamond anvil cells, so ambient-pressure applications remain far off, and the transition at 270 K is reached rather than comfortably exceeded, which makes precise determination of the critical temperature technically demanding. Huang's team replaced hydrogen with deuterium and saw the transition temperature fall by roughly 72 K, a large isotope effect that confirms hydrogen lattice vibrations (phonons) drive the electron pairing, consistent with conventional BCS superconductivity.

telegram · zaihuapd · Dec 17, 00:46

**Background**: Hydrogen-rich compounds called superhydrides are predicted to superconduct at high temperatures because hydrogen is the lightest element: its atoms vibrate at very high frequencies and couple strongly to electrons, which according to BCS theory raises the critical temperature. In 2015 hydrogen sulfide was found to superconduct near 203 K under extreme pressure, and in 2018–2019 lanthanum hydride LaH₁₀ reached roughly 250 K, though some of those claims were contested amid data-integrity disputes. Such materials are synthesized and measured inside diamond anvil cells at pressures of millions of atmospheres, and the La-Sc-H work builds on a design strategy proposed by Academician Ma Yanming and theoretical predictions by Professor Liu Hanyu at Jilin University.

<details><summary>References</summary>
<ul>
<li><a href="https://www.toutiao.com/article/7573265326721319464/">超导体中的同位素效应：微观机制与实验验证 - 今日头条</a></li>
<li><a href="https://www.bohrium.com/sciencepedia/feynman/condensed_matter_physics_graduate-isotope_effect_in_superconductors">超导体中的同位素效应 | Bohrium</a></li>
<li><a href="https://fanpusci.blog.caixin.com/archives/236465">压 力山大更 超 导 ｜ 超 导 “小时代”-返朴的财新博客-财新网</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#materials science`, `#condensed matter physics`, `#hydrogen-rich hydrides`, `#research breakthrough`

---