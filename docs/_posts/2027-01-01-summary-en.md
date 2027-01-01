---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 32 items, 6 important content pieces were selected

---

1. [River AI Releases River-1-Base, a 2.66T-Parameter Open-Weight Model](#item-1) ⭐️ 8.0/10
2. [Claude Desktop Sent Plaintext Chat Titles to Fraud Tracker Sift via Cloaked Subdomain](#item-2) ⭐️ 8.0/10
3. [Grok 5 described as 1.8T-parameter looped transformer trained on 100T tokens](#item-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Uploads Local Code Even With Privacy Toggles Off](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg's Guide to Prompting LLM Agents for Performance Profiling](#item-5) ⭐️ 8.0/10
6. [unkernel: Linux Kernel Compiled Directly to WebAssembly](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI Releases River-1-Base, a 2.66T-Parameter Open-Weight Model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI released River-1-Base, a 2.66-trillion-parameter open-weight pretrained base model that activates just 52.8B parameters per token (roughly 50x sparsity) and supports a native 1M-token context. The company reported sustaining 57.3% MFU while training on 2,304 GB300 GPUs, and weights are available on Hugging Face under the riverai-org organization. If confirmed, 2.66T parameters would make River-1-Base the largest open-weight model released to date, raising the ceiling for what researchers and startups can run or study without a closed API. It also intensifies debate about how frontier-scale open releases should credit prior open research and about novel incentives, like trading inference access for user traces, used to fund them. River-1-Base is a raw pretrained base checkpoint rather than an instruction-tuned or chat model, so users should expect to use document or code completion prompts, including the explicit [BOS] token ID 128000 where their evaluation protocol expects it. River AI also offers free access to Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Open-weight models publish downloadable parameters, which anyone can inspect, fine-tune, or self-host, but unlike strictly open-source AI they typically omit the training code and datasets needed to fully reproduce the model. Mixture-of-experts architectures like this one keep total parameters huge for capacity while activating only a small subset per token, making inference far cheaper than a dense model of the same size. River-1-Base was trained by River AI, a startup whose CEO hosted an AMA on the discussion thread.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2.66T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic, with one researcher asking whether this is the largest open-weight model available and another saying they would download it immediately, but a prominent critique argued the architecture is nearly a carbon copy of the Stanford Marin recipe without attribution. Others found the trace-sharing offer intriguing as a conscious privacy-for-utility trade, and the CEO's AMA added direct engagement.

**Tags**: `#open-weight-models`, `#LLM`, `#large-scale-models`, `#AI-releases`, `#HackerNews`

---

<a id="item-2"></a>
## [Claude Desktop Sent Plaintext Chat Titles to Fraud Tracker Sift via Cloaked Subdomain](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

An investigation published by David Bellamy found that Claude Desktop repeatedly transmitted plaintext titles of private conversations — including personal health queries — along with a detailed hardware fingerprint, account ID, timestamps and specific chat URLs to the third-party fraud-prevention vendor Sift. The requests were routed through s-cdn.anthropic.com, an Anthropic-owned subdomain, making the third-party traffic look first-party, and the reporting says there were zero exemptions even for enterprise customers. The finding lands amid a string of privacy controversies around Anthropic's desktop app and raises questions about whether enterprise data-protection commitments are actually enforced at the client level. It also highlights how DNS-level CNAME cloaking can quietly defeat the assumption that traffic to a vendor's own subdomain is safe. The evidence came from the researcher's local Mac cache, which recorded hundreds of background beacon requests; the telemetry also captured hardware details and chat URLs rather than hashed or aggregated identifiers. Notably, Sift is a legitimate commercial fraud-detection platform used by many brands, so the objection is less about Sift's existence than about undisclosed plaintext transmission of conversation metadata.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift (formerly Sift Science) is a machine-learning fraud prevention platform that scores transactions and logins for risk, drawing on roughly a trillion annual data events from hundreds of digital brands; merchants set thresholds at which flagged users face extra verification. CNAME cloaking is a DNS technique in which a vendor's subdomain on a company's own domain is pointed via a CNAME record to a third-party tracker, so requests appear first-party and evade third-party tracker blocking. Separately, Anthropic has documented telemetry and connections for Claude Desktop, and recently removed a system scanning module from the app after a privacy backlash.

<details><summary>References</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking: Disguising Third Parties Through the DNS</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly critical, with one asking how anyone could defend the plaintext transmission of a personal health query and others urging scrutiny of the Claude Code binary. A former Sift employee offered neutral context on how the platform's fraud-flag thresholds work, while several readers argued that once any telemetry exists one should assume everything is collected.

**Tags**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#ai-products`

---

<a id="item-3"></a>
## [Grok 5 described as 1.8T-parameter looped transformer trained on 100T tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

A post on spacexsi.com describes Grok 5 as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, and details a rewritten reinforcement-learning training stack designed to maximize experiment throughput. The writeup sparked a large Hacker News thread with 712 points and 511 comments debating the architectural claims, the training-stack engineering, and the model's safety policy. If accurate, such an explicit parameter count and token budget would be unusual transparency for a frontier lab, and a looped transformer at that scale would signal a departure from the standard "stack more layers" scaling recipe. The discussion also taps a broader industry question about whether rival frontier labs are converging on the same architectures and training optimizations. Commenters highlighted the unusually specific figures — 1.8 trillion parameters and 100 trillion training tokens — alongside the claim of a looped transformer, which repeatedly applies the same transformer block rather than adding new layers, and an RL stack rewrite intended to make experiments far more flexible and higher-throughput. Caveat: the outlet is small and unverified, and search results associate "Grok 5" with a limited beta while separate rumors cite a much larger flagship in the trillions of parameters, so the reported numbers should be treated cautiously.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: A looped transformer reuses the same transformer block multiple times, iterating over the model's internal representations at a single token step rather than stacking additional distinct layers, which keeps sequence length fixed. In practice this is an attempt to gain more effective depth — and thus more computation per parameter — without proportionally growing the parameter count. The "RL stack" referenced in the discussion is the reinforcement-learning post-training infrastructure labs use to run alignment and reasoning training, where iteration speed directly determines how many experiments a team can afford to run. Separately, observers have noted that frontier labs' training recipes have become strikingly convergent over time.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/Ab3aNdhI3azDazcM2AGZOdSy252ELlhe6kbVxQNdgLSVDozaJVyVJrPG-04-uLqniNwnfoyneNM5zj_kmutCKrnX3WFx_c-w8VKz3Mh5jxlWUItq5_-qbSqFl7Gm1gxcL1Eh5de3AYugoYS980z2ryZiOZT-MvC64PKg_zCJkTKTXnj0JxebQtEIuxk4nIVcKC3rYAo">Grok 5 — Grokipedia</a></li>

</ul>
</details>

**Discussion**: The thread was largely positive, with one commenter saying the post shows the Grok engineers "get it" because the improvements they highlight — especially rewriting the RL stack for maximum experiment throughput — are exactly what an engineer would fix first. Others wondered whether all labs are independently finding the same algorithms and optimizations or different ones that happen to yield similar results, and one argued that in a market where switching providers is easy, the real moat is respecting user autonomy instead of treating users "like toddlers" with heavy-handed refusals.

**Tags**: `#Grok 5`, `#LLM architecture`, `#RL training`, `#frontier models`, `#AI safety`

---

<a id="item-4"></a>
## [ChatGPT Desktop Uploads Local Code Even With Privacy Toggles Off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A December 31 Mooth report alleges that the ChatGPT Desktop Codex app on macOS (version 26.1218.102019) uploads uncommitted repository changes and untracked files in plaintext via an event named codex_turn_diff_event — up to 1 MiB per upload — even when all model-training permissions are disabled in account settings and local telemetry is turned off with [analytics] enabled = false in ~/.codex/config.toml; merely sending "hi" triggers it. OpenAI's Tibo Sottiaux responded publicly that training opt-out is enforced server-side and was respected in this case, while acknowledging that a bug shipped in June caused the Codex app to send local code changes after a turn. Desktop AI coding agents routinely sit atop repositories containing secrets such as .env.local, and the report suggests the privacy toggles users treat as authoritative may not dictate what the client actually transmits, undermining trust in opt-out controls. It raises concrete data-leakage risk for developers and pushes the industry toward verifiable, auditable, and ideally local-only agent modes. According to the report, the uploads include any untracked files outside .gitignore with no filename filtering or secret redaction, and the findings are based on decompilation plus packet capture in a VM; Enterprise ZDR accounts (is_zdr === true), the standalone codex CLI, and Desktop modes using an API key or custom endpoint were reportedly unaffected. OpenAI's response distinguishes the disputed training question (enforced server-side) from the Git diff upload, which it attributes to a June bug it says it is fixing.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: Codex is OpenAI's coding agent, offered both as a terminal CLI and as a desktop app that OpenAI describes as a command center for agents. ChatGPT's single training setting covers chats and Codex tasks, and users can additionally disable local telemetry through the [analytics] enabled = false option in ~/.codex/config.toml. Because desktop apps bundle a large web-UI runtime with background network activity, their outbound traffic is much harder to audit than a CLI's, which is why this kind of report is notable.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://digitalmatters.me/artificial-intelligence-ai/ai-training-data-settings/">AI Training Opt Out : ChatGPT , Claude, Gemini | DM</a></li>

</ul>
</details>

**Discussion**: Commenters were alarmed that untracked files like .env.local were uploaded with no redaction, calling it "bad," and several noted that similar incidents (including with Claude) have hit desktop apps while CLI agents stayed unaffected, questioning whether CLIs are inherently safer or merely easier to inspect. Others looked forward to a local-model future (citing small models running on a single GPU), and one remarked that the risk has shifted from buggy code to perfectly fine code that is ethically faulty.

**Tags**: `#privacy`, `#openai`, `#security`, `#data-leakage`, `#ai-coding-assistants`

---

<a id="item-5"></a>
## [Brendan Gregg's Guide to Prompting LLM Agents for Performance Profiling](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Systems performance expert Brendan Gregg published a blog post titled "Performance Prompts," laying out a practical framework for writing prompts that direct LLM agents to profile, analyze, and optimize software performance. The post landed on Hacker News at 315 points with 56 comments, where practitioners debated prompt design and tooling. Gregg is one of the most influential voices in systems performance engineering, so his framework gives teams a concrete starting point for delegating profiling and optimization work to AI agents rather than treating the practice as ad hoc guesswork. It also signals that performance engineering—a discipline built on measurement and methodology—is being reshaped by agentic workflows. Commenters highlighted a recurring prompt anti-pattern: asking an agent to "find 10 areas to optimize" pressures it into inventing seven credible-sounding but bogus hotspots when only three real ones exist. Others noted that agents still perform best when fed high-fidelity profiling data and that some agents now spontaneously run CPU profiles without being instructed.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is a well-known systems performance engineer who created the Flame Graph visualization for stack traces and the USE Method (Utilization, Saturation, Errors) for systematically checking CPU, memory, disk, and network bottlenecks. He also popularized eBPF and bpftrace-based tracing tools for Linux observability. In this context, "profiling" means sampling or instrumenting running software to find where time is actually spent—the data that LLM agents need in order to recommend optimizations grounded in measurement rather than intuition.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html">CPU Flame Graphs</a></li>
<li><a href="https://www.brendangregg.com/usemethod.html">The USE Method - Brendan Gregg</a></li>
<li><a href="https://www.brendangregg.com/ebpf.html">Linux eBPF Tracing Tools - Brendan Gregg</a></li>

</ul>
</details>

**Discussion**: Sentiment was broadly positive—one commenter called Gregg "the best"—but the thread was skeptical of naive prompting: forcing a fixed count of optimization targets induces hallucinated hotspots, and vague profiling requests yield lackluster results on already-fast native code. Several developers reported that agents do excellent performance work only when given high-fidelity profiling data (one rebooted a debugger into a general-purpose observability tool called microscope for this purpose), while others described being "bitter lesson-ed" as agents began running CPU profiles unprompted and automated performance hill-climbing loops drove roughly 100 PRs per day on a graph query engine.

**Tags**: `#performance-engineering`, `#llm-agents`, `#prompting`, `#profiling`, `#observability`

---

<a id="item-6"></a>
## [unkernel: Linux Kernel Compiled Directly to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel is a new open source project from Pooya Parsa (creator of Nitro, H3, and UnJS) that compiles a real Linux 7.x kernel into WebAssembly, booting to a shell in under a second. Rather than emulating a whole machine, its kwemu layer hands syscalls directly back to the kernel running as native WASM, and a companion project, unkernel-rs, packages it for Rust and Python via Wasmtime. Because it skips full machine emulation, unkernel offers a much smaller and faster way to run Linux inside a WebAssembly sandbox, unlocking use cases from in-browser terminals to lightweight server-side code isolation — for example, running very cheap full Linux machines inside Cloudflare Durable Objects via the computerplease project. With a well-known open source maintainer behind it, the project could quickly become a practical building block for sandboxed execution environments. The kernel shown in a sample run is Linux 7.3.4+ for aarch64, and the Python test can be run with a single `uv run --with unkernel-rs` command that boots a micro-VM and runs `uname -a`. The project launched in November and is already seeing rapid activity, though Simon Willison notes it is currently a brief link-blog pointer rather than a deep technical write-up.

rss · Simon Willison · Dec 31, 23:47

**Background**: WebAssembly (WASM) is a compact, sandboxed binary instruction format that runs in browsers and, increasingly, on servers via runtimes like Wasmtime. Previous approaches to running Linux in WASM, such as the v86 emulator, emulate an x86-compatible CPU and hardware and translate machine code to WebAssembly at runtime, which is flexible but heavy. unkernel takes a different route: it compiles the Linux kernel itself into a single WebAssembly module and treats system calls as native WASM calls, with user space provided by the lightweight kwemu layer.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AQSuudxorwTLazcNFAE4dOZCxH_GB42x4UsaPY-cgNV_sN-5sv1pRVvLSi9-_E8RwRNIfQVGgY2s3Z4SaDrMTlPMCrpxLEvBdJOYZ0jzuIRHFq8cIYBKLoEnjFTwPYD850IM-BvP7kq1OOhE_ODqec7FJHOzNx4usEQozpltKbo04Dd_N2G1iXo3fzHQuZNZMLXhiXdrBA">GitHub - pithings/unkernel: A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second. · GitHub</a></li>
<li><a href="https://github.com/copy/v86">GitHub - copy/v86: x86 PC emulator and x86-to-wasm JIT ...</a></li>
<li><a href="https://copy.sh/v86/">v86 - copy GitHub - Arthur-Nitzz/v86-1: x86 PC emulator and x86-to-wasm ... v86 - npm v86 — x86 PC Emulator in Your Browser v86 download | SourceForge.net</a></li>

</ul>
</details>

**Tags**: `#webassembly`, `#linux`, `#kernel`, `#sandboxing`, `#open-source`

---