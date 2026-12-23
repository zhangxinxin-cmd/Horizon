---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 35 items, 8 important content pieces were selected

---

1. [SpaceX Starship Flight 16 Catches Both Booster and Ship](#item-1) ⭐️ 9.0/10
2. [SGLang Ships v1.0.1 Milestone With 2,256 PRs and Broad Model Support](#item-2) ⭐️ 8.0/10
3. [Mistral launches Discovery, bringing frontier AI to scientists via CERN, ASML, Samsung partnerships](#item-3) ⭐️ 8.0/10
4. [Aurora Silicon Ships Beta Linux Support for Apple Silicon M1–M6](#item-4) ⭐️ 8.0/10
5. [Anthropic publishes 221 AI-generated cryptography research notes on GitHub](#item-5) ⭐️ 8.0/10
6. [Git 2.98 released, jumping from 2.56.1 to pave the way for Git 3.0](#item-6) ⭐️ 8.0/10
7. [Samba patches CVSS 9.8 flaw letting anonymous attackers steal password hashes](#item-7) ⭐️ 8.0/10
8. [Kansas Declares Emergency After AI Cyberattack Downs Unemployment System](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SpaceX Starship Flight 16 Catches Both Booster and Ship](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 9.0/10

On December 22, 2026, SpaceX's Starship Flight 16 lifted off from Starbase in Texas and the launch tower's giant "chopstick" arms caught both the Super Heavy booster and the Starship upper stage, the first time both halves of an orbital-class launcher have been recovered intact in a single flight. Live coverage from BBC, CNN and Space.com framed it as a double-landing catch attempt that succeeded. Recovering both stages is the key step toward a fully and rapidly reusable launch system, the prerequisite for bringing cost-to-orbit down from the Space Shuttle's roughly $54,500/kg and Falcon 9's roughly $2,720/kg toward projected figures of under $100/kg. If Starship can fly often with airline-like turnaround, it reshapes access to orbit for satellites, lunar and Mars ambitions, and the broader commercial space economy. The catch eliminates the need for landing legs, saving weight and letting the booster be placed straight back onto the launch mount; before this flight the tower arms had caught three boosters and one upper stage (the Flight 15 ship catch), with automatic checks diverting several other boosters to the sea. A Hacker News commenter estimated the flight's methane and oxygen propellant at about $1 million for roughly 60,000 kg delivered to low Earth orbit — around $17/kg on fuel alone, a figure that ignores refurbishment, ground operations and amortized hardware costs.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**Background**: Starship is SpaceX's two-stage, fully reusable transportation system: the Super Heavy booster, which flew with 33 Raptor engines, and the Starship upper stage, both stacked on a roughly 146-meter steel launch tower at Starbase, Texas. Rather than landing on legs, the booster and ship are caught mid-air by pairs of mechanical arms on that tower, a mechanism SpaceX has been refining over successive test flights. The architecture is designed for crew and cargo to Earth orbit, the Moon and Mars, and full reusability depends on orbital propellant transfer to refuel the upper stage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scienceabc.com/innovation/how-spacex-mechazilla-chopstick-arms-catch-falling-rocket-booster">How Do SpaceX's "Chopstick" Arms Catch A Falling Rocket Booster?</a></li>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://spacedaily.com/t-launch-cost-shuttle-reusable-rockets-starship-below-100-per-kg/">Sending a kilogram to orbit cost roughly $55,000 in the Space Shuttle...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (568 comments, 1006 points) was overwhelmingly celebratory, with several commenters comparing the moment to the Wright brothers at Kittyhawk and noting that reaching orbit when the cost is "just the gas" would change the world. Discussion quickly turned technical: commenters worked through fuel-only cost-per-kilogram estimates (~$17/kg to LEO vs. rough figures for Shuttle and Falcon 9) and the air, water and energy needed to produce methane and oxygen at scale. Others offered historical perspective, noting the Starship program is only about nine years old from the original BFR designs, and recalling that 33 engines on one booster was once considered foolhardy given the Soviet N1's repeated failures with 30.

**Tags**: `#spacex`, `#starship`, `#reusable-rockets`, `#aerospace`, `#spaceflight`

---

<a id="item-2"></a>
## [SGLang Ships v1.0.1 Milestone With 2,256 PRs and Broad Model Support](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

The sgl-project/sglang team released v1.0.1, a major milestone aggregating 2,256 pull requests from 485 contributors. The release adds serving support for a long list of new LLM, VLM, diffusion, and VLA models — including Qwen4-35B-A3B, Mistral-Large-4, Tencent Hy4/Hy4-flash, Amazon Ergo, NVIDIA Nemotron 3.5 (Parse, Decision, Rerank), Ideogram 4.6, and Vidu S3 — alongside dozens of performance and usability improvements. Reaching v1.0 signals that SGLang has matured from a research-oriented structured generation language into a production-grade serving framework, and the breadth of new model support means teams deploying the latest open models can adopt it immediately rather than waiting for upstream integration. Since inference engines directly determine GPU utilization and cost at scale, the release's throughput and memory gains on H200/B200/GB300/MI355X hardware are relevant to anyone serving models in production. The release adds a training-free middle-layer looping mode (`--training-free-loop`) that lifts gpt-oss-20b's AIME 2025 score by 7.6 points at low reasoning effort with roughly 40% more reasoning tokens, and `--quantization nvfp4_online` now works on dense models so BF16/FP8 checkpoints can be served as NVFP4 without conversion — Qwen3.6-27B decodes 1.8x faster on a single B300 while using 19 GB instead of 51 GB. Other gains include ~12% faster Kimi-K3.1 prefill on GB300, 1.8x–2.2x throughput for Muse Spark Open on 8x H200 in multi-turn agent workloads, 2x faster DeepSeek-V4.1-Flash prefill on AMD MI355X for 128K-token prompts, plus CUDA-graph prefill for NVFP4 MoE on FlashInfer CuTe DSL/MegaMoE and the still-alpha `sglang serve <model>` command that auto-detects hardware and recommends a Cookbook launch command. Note that v1.0.1 requires PyTorch 2.15 for CUDA 13.4 and is installed via a prerelease/extra-index URL.

github · Fridge003 · Dec 22, 05:08

**Background**: SGLang is an open-source serving framework for large language and multimodal models that co-designs a front-end programming language with the runtime system, so developers can express chained generation, control flow, and multimodality while the backend handles optimizations like disaggregated prefill/decode, speculative decoding, parallelism, and a zero-overhead scheduler. An inference engine like SGLang sits between the application and the GPU, turning incoming requests into efficient GPU workloads; in benchmarks it is generally positioned between vLLM and TensorRT-LLM at high concurrency. The project publishes a Cookbook of per-model deployment recipes covering LLM, vision-language, and diffusion models across diverse hardware, which is why new model entries in a release point to cookbook links.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl-project/sglang: SGLang is a high-performance ... GitHub - sgl-project/sgl-cookbook: Cookbook of SGLang ... SGLang – Fast, Open-Source LLM & Multimodal Serving Framework SGLang Cookbook Multimodal Model Support | mingfeima/sglang | DeepWiki</a></li>
<li><a href="https://docs.sglang.io/cookbook/intro">SGLang Cookbook - SGLang Documentation</a></li>
<li><a href="https://www.yottalabs.ai/post/best-llm-inference-engines-in-2026-vllm-tensorrt-llm-tgi-and-sglang-compared">Best LLM Inference Engines (2026): vLLM, SGLang ... | Yotta Labs</a></li>

</ul>
</details>

**Tags**: `#sglang`, `#LLM inference`, `#model serving`, `#release notes`, `#open source`

---

<a id="item-3"></a>
## [Mistral launches Discovery, bringing frontier AI to scientists via CERN, ASML, Samsung partnerships](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral AI announced Mistral Discovery, a program aimed at putting frontier AI models in the hands of scientific researchers and industry partners. Through partnerships with CNRS, INRIA, universities, CERN, ASML and Samsung, Mistral says it will build new research tools across science and industry while letting partners' hardest problems feed back into its own research. The partnerships give Mistral a credible foothold in scientific and industrial research, a domain where frontier labs are competing for real-world validation and data. It also reinforces Mistral's positioning as a European, sovereign alternative to both US and Chinese AI providers. Mistral frames the program as a two-way loop: partners get access to advanced research tools, and their hardest problems shape Mistral's future model development. Specifics on model access, licensing or timelines were not detailed in the announcement, and Mistral's own materials describe its frontier lineup as open-weight models.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**Background**: Mistral AI is a French startup that has become the flag-bearer for European frontier AI, known for releasing open-weight models whose learned parameters anyone can download and run locally, in contrast to closed API-only systems. It markets itself around "sovereign AI" — keeping data in-house, private compute, and auditable production systems — which resonates with European research institutions and regulated industries. Frontier models are the most capable general-purpose systems at the leading edge of current AI capability, a moving target that changes from year to year.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/research/">Mistral Models & AI Research | Open-Weight Frontier Models</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mistral_AI">Mistral AI - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about Mistral, praising how much capability the tiny "nano" model packs and valuing Mistral as a third pole outside the US and Chinese AI camps, with one hobbyist comparing it favorably to Qwen. Others noted the program resembles OpenAI's Voyager initiative and suggested the key differentiator will be public perception and trust, while some newer readers asked whether Mistral was a recent phenomenon after seeing it trending.

**Tags**: `#AI`, `#Mistral`, `#LLM`, `#scientific research`, `#open weights`

---

<a id="item-4"></a>
## [Aurora Silicon Ships Beta Linux Support for Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon has announced a beta release that brings its Linux installers and adapted kernel/graphics drivers to Apple Silicon Macs spanning the M1 through M6 chip generations. The project says its installers cover several Linux distributions and enable the Mac's display, speakers, and Wi-Fi to work under Linux. Linux on Apple Silicon has largely depended on Asahi Linux's pioneering reverse-engineering work, so a second project offering broad, distribution-agnostic installers and a friendlier user experience raises the bar for hardware support across the whole ARM Linux ecosystem. It also makes Mac hardware a realistic option for people who want to dual-boot or run Linux full-time. The release is still a beta: community testers report that M1, M4 and M5 Max machines are already daily drivable with working deep sleep and good battery life, while M3 models are not yet strong for gaming and M6 Mac Mini setups required some display and GPU patches. Some users also object that the distribution is built on Omarchy as a base.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**Background**: Apple Silicon systems-on-chip ship without publicly available documentation, so running Linux on them requires reverse-engineering the hardware; Asahi Linux, started by Hector Martin, pioneered this work by porting the kernel and related software to Apple Silicon Macs. Aurora Silicon is a newer project aiming to deliver a complete Linux experience on Apple Silicon, from installation to everyday use, and says it is also developing the drivers Windows would need to run directly on Apple Silicon. Apple's M6, announced in August 2026, is the first Apple chip built on TSMC's 2nm process, which is why supporting the newest generation is notable.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute/">Apple introduces M6 and M5 Ultra for a big leap in ...</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly positive, with testers describing the alphas and beta as fast, battery-friendly and daily drivable today. Some pushed back on the Omarchy foundation, saying they would wait for alternative forks with M5 support, and one commenter argued that Asahi Linux's refusal to accept LLM-written code has already caused it to fall behind.

**Tags**: `#linux`, `#apple-silicon`, `#arm`, `#open-source`, `#asahi-linux`

---

<a id="item-5"></a>
## [Anthropic publishes 221 AI-generated cryptography research notes on GitHub](https://github.com/anthropics/crypto-notes) ⭐️ 8.0/10

Anthropic released a public GitHub repository, anthropics/crypto-notes, containing 221 cryptography research notes produced with Claude, spanning topics such as verifiable lower bounds for cryptographic functions and the cost of verifying hash-based signatures. Individual notes make formal claims — for example, Note 000012 asserts asymptotic lower bounds on the work required to verify a stateless hash-based signature and on the bytes a SPHINCS+-style signing device must send to a host. Cryptography still lacks proven lower bounds for its standard primitives, so an open, publicly inspectable corpus of AI-drafted lower-bound proofs is both a novel artifact of AI-assisted research and a natural test case for how the research community vets machine-generated mathematics. Because it is fully public on GitHub, anyone can check the theorem statements and judge whether the results are meaningful or merely weak asymptotic claims. Commenters noted that the repository's bundled index markdown is sparse and built their own searchable and ranked indexes on top of it, and they flagged that the example bound cited in the notes — a scheme that takes n gates to use but more than n(log n)^c gates to break — is far too weak to say anything about real cryptography. The notes are research-style write-ups rather than formally machine-checked proofs, so their correctness rests on manual scrutiny.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**Background**: A central gap in modern cryptography is that security is almost always assumed rather than proven: we believe factoring and other problems are hard, but have no unconditional proofs, so lower bounds are a long-sought goal. Related work such as lower bounds for verifiable random functions shows how hard it is to prove that verifiability itself imposes a cost, which is exactly the kind of statement the crypto-notes attempt. Hash-based signatures like SPHINCS+ are stateless, post-quantum signature schemes whose verification cost matters for applications such as blockchain validation, making the cost of verification a practically relevant target. Claude is Anthropic's large language model, and this repository is presented as research notes it helped produce.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2022/762">The Price of Verifiability: Lower Bounds for Verifiable ...</a></li>
<li><a href="https://people.inf.ethz.ch/dhofheinz/pdf/conf/tcc/BrandtHKU22.pdf">The Price of Veriﬁability: Lower Bounds for Veriﬁable Random ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was substantive rather than hyped: one commenter built a full-text searchable index because the bundled one was too bare (joking that Claude itself wouldn't have permitted the shortcut, so they used Gemini), another published a ranked summary of 187 of the 221 notes, and a third asked whether Claude refuses to summarize the repository. Others dug into specific notes and skeptically pointed out that the example lower bound is too weak to be meaningful for actual cryptography, while acknowledging that the goal of finding verifiable lower bounds is a genuine open problem.

**Tags**: `#cryptography`, `#LLM research`, `#formal verification`, `#lower bounds`, `#AI-assisted research`

---

<a id="item-6"></a>
## [Git 2.98 released, jumping from 2.56.1 to pave the way for Git 3.0](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98 has been released with 707 non-merge commits, bringing faster pushes to large repositories and better performance for repositories that share objects through the alternates mechanism, plus a new `git history squash` subcommand. The version number leaps from 2.56.1 straight to 2.98, a deliberate signal that Git 3.0 is approaching, which is planned to follow 2.99. Git underpins nearly all modern software development, so performance work on pushes to large repositories and on alternates-shared repositories directly affects monorepo and fork-heavy hosting platforms. The unusual version jump is a roadmap signal: Git 3.0 is expected to make SHA-256 and reftable the defaults for new repositories and to require Rust when building from source. The 3.0 milestone would flip new repositories created with `git init` to the SHA-256 object format and the reftable reference backend, while Git says it has no plan to deprecate the existing SHA-1 object format. The release notes also mention that building from source will require Rust in 3.0, and no firm release date for 3.0 has been announced yet.

telegram · zaihuapd · Dec 22, 05:53

**Background**: The reftable format is a new backend for storing references that was upstreamed into Git in version 2.45; it replaces the classic one-file-per-ref layout and is dramatically faster for bulk operations such as creating thousands of branches, which matters for hosting platforms. SHA-256 is a stronger hash function being phased in as the default for new repositories, since Git's object names and all internal references are hashes and SHA-1 is considered weak. The alternates mechanism lets a repository point at another repository's object directory via `.git/objects/info/alternates`, which is how forks on hosting services avoid duplicating the bulk of commit and tree history.

<details><summary>References</summary>
<ul>
<li><a href="https://git-scm.com/docs/reftable">Git - reftable Documentation</a></li>
<li><a href="https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/">A beginner's guide to the Git reftable format</a></li>
<li><a href="https://stackoverflow.com/questions/36123655/what-is-the-git-alternates-mechanism">What is the Git " alternates mechanism"? - Stack Overflow</a></li>

</ul>
</details>

**Tags**: `#Git`, `#version control`, `#release`, `#open source`, `#tooling`

---

<a id="item-7"></a>
## [Samba patches CVSS 9.8 flaw letting anonymous attackers steal password hashes](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

The Samba Team released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8-rated unauthenticated memory-disclosure vulnerability that affects every Samba release since 3.4.0. An anonymous attacker can read up to 8 KiB of server memory per request, leaking NT password hashes and potentially leading to full domain controller takeover. Because the flaw requires no credentials and has existed in Samba for over a decade, any internet- or network-exposed Samba server or Active Directory domain controller is a plausible target, making patching urgent for a huge installed base of Linux/Unix file servers and AD DCs. Worse, leaked hashes remain usable after upgrading, so remediation must include credential rotation. Setting "restrict anonymous = 2" only blocks anonymous exploitation and does not protect against authenticated attackers, so applying the patch is the only real fix. Administrators who suspect exploitation should change affected passwords, including domain controller machine account passwords and, in Active Directory domains, the krbtgt password (twice).

telegram · zaihuapd · Dec 22, 06:31

**Background**: Samba is the standard open-source implementation of the SMB/CIFS protocol, letting Linux and Unix systems share files and printers with Windows clients and act as Active Directory domain controllers. In Active Directory, password hashes and machine account passwords are held in server process memory during authentication checks, so a memory-disclosure bug in Samba's RPC services can expose them to an attacker who simply sends a malformed request. Stolen NT hashes can then be used to authenticate over SMB, including as Administrator on a domain controller.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://thecybersecguru.com/exploits/samba-domain-takeover-cve-2026-125632-cve-2026-135113/">Critical Samba Flaws: Domain Takeover, No Password Needed ...</a></li>
<li><a href="https://cybersecuritynews.com/samba-discloses-vulnerabilities/">Samba Discloses 15 Vulnerabilities Enabling Domain Takeover ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#CVE`, `#Samba`, `#SMB`

---

<a id="item-8"></a>
## [Kansas Declares Emergency After AI Cyberattack Downs Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

On December 21, 2026, Kansas Governor Laura Kelly declared a state of disaster emergency and signed an executive order that temporarily relaxes unemployment claim filing deadlines after an AI-driven cyberattack forced the state's unemployment insurance system offline. The Kansas Department of Labor said the Social Security numbers and bank account details of claimants who filed between July 1, 2018 and December 9, 2026 may have been exposed. This is a high-impact critical-infrastructure security incident: an AI-enabled attack not only knocked a state benefits system offline but also triggered a formal emergency declaration and potentially exposed sensitive personal and financial data of years of claimants. The executive order states that more than 30 states' unemployment insurance systems have been affected by such attacks, and the AP reports a federal investigation, meaning the fallout could extend well beyond Kansas to workers whose paychecks and benefits depend on these systems. Kansas says the attack has been contained, but no timeline has been given for fully restoring the system, and the potential exposure window spans roughly eight years of claims. AP reporting puts the number of targeted states at 17 or more, with at least seven taking their unemployment web portals offline starting around December 4, while other states such as South Carolina have described more limited exposure, including the last four digits of Social Security numbers, partial SSNs and wage data for roughly 2,400 people.

telegram · zaihuapd · Dec 22, 12:01

**Background**: Unemployment insurance is administered by individual state agencies rather than the federal government, so each state runs its own claim portal and holds its own claimant data, which is why an attack can ripple across dozens of jurisdictions at once. AI-powered cyberattacks use AI or machine learning to automate and accelerate parts of an attack — such as generating fraudulent claims, crafting convincing phishing messages, or probing systems at scale — making them cheaper and faster than manual campaigns. When a state suspects compromise, a common response is to take the online portal down entirely, which is why Kansas paired its outage with an executive order easing filing deadlines for affected claimants.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-b545275efc95e5df6670ea1ea192e53c">Federal government is investigating AI cyberattacks on states ...</a></li>
<li><a href="https://www.forbes.com/sites/steveweisman/2026/12/10/ai-powered-unemployment-fraud-attack-targets-agencies-in-17-states/">AI-Powered Unemployment Fraud Attack Targets ... - Forbes</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI`, `#critical-infrastructure`, `#data-breach`, `#government`

---