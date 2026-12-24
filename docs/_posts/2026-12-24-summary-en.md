---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 30 items, 5 important content pieces were selected

---

1. [Shellvetica: A TrueType Font That Doubles as an Interactive Shell](#item-1) ⭐️ 8.0/10
2. [Rust with portable SIMD beats optimized CUDA kernels](#item-2) ⭐️ 8.0/10
3. [Claude Code Creator: Claude Now Writes Nearly 100% of Anthropic's Merged Code](#item-3) ⭐️ 8.0/10
4. [SemiAnalysis Warns Congress Is Sleepwalking Into War With China Over Export Controls](#item-4) ⭐️ 8.0/10
5. [Zhipu open-sources GLM-5.4, its first Loop Transformer flagship](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Shellvetica: A TrueType Font That Doubles as an Interactive Shell](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Shellvetica is a TrueType font that functions as an interactive shell, using glyph substitution and font shaping to execute commands and maintain a reactive file/state model entirely within text rendering. It shows that font shaping and OpenType glyph-substitution logic can be pushed beyond typography into general-purpose, reactive computation, making it a notable creative-engineering and systems-hacking demonstration for font and browser-rendering communities. The project achieves this without HarfBuzz or WebAssembly, relying on the font's own shaping and glyph-substitution behavior; in the interactive browser demo, normal newlines are not supported, so commands must be written as one-liners, and editing an earlier command can immediately update later output.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**Background**: OpenType fonts include a GSUB (Glyph Substitution) table that stores rules for replacing glyphs with other glyphs, such as turning 'f' and 'i' into an 'fi' ligature. Text shaping engines such as HarfBuzz translate Unicode code points into the correct glyph identifiers and positions needed for rendering. Shellvetica repurposes that normally typographic substitution pipeline to carry out command execution and state changes during text layout.

<details><summary>References</summary>
<ul>
<li><a href="https://learn.microsoft.com/en-us/typography/opentype/otspec180/gsub">GSUB — Glyph Substitution Table ( OpenType ...) | Microsoft Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/HarfBuzz">HarfBuzz - Wikipedia</a></li>
<li><a href="https://github.com/harfbuzz/harfbuzz">GitHub - harfbuzz/harfbuzz: HarfBuzz text shaping engine</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic, calling it an 'unhinged project' and praising the feat of doing it without HarfBuzz or WebAssembly, while pointing to the related llama.ttf experiment. xg15 highlighted the functional, reactive data model—editing an echo command or redirect target immediately updates the displayed output—and pimlottc noted that commands must avoid normal newlines and use one-liners, with semicolons working even across directories.

**Tags**: `#fonts`, `#truetype`, `#shell`, `#creative-coding`, `#systems-hacks`

---

<a id="item-2"></a>
## [Rust with portable SIMD beats optimized CUDA kernels](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

VectorWare published a blog post showing that straightforward Rust code using portable SIMD (std::simd) can match or outperform hand-optimized CUDA kernels on the same workload. The post, which earned 301 points and 121 comments on Hacker News, argues the result comes from simply treating a GPU warp as what it really is: a CPU vector unit. The result challenges the assumption that GPU-specific toolchains are always needed for peak throughput, suggesting that well-written portable CPU SIMD code can compete on workloads normally delegated to CUDA. It also sharpens the debate over Rust's SIMD standardization status versus C++, where the comparable std::simd API is already in the C++26 standard. One commenter ported the workload to standard C++26 std::simd and got identical checksums (66468411924) with roughly the same timings — about 5.0–5.2 seconds for C++ versus 5.2–5.8 seconds for Rust. The Rust version requires the nightly-only #![feature(portable_simd)] gate, while std::simd is already part of the C++26 standard, and the author notes that the thread-per-core advice still needs care since over-subscribing threads causes context-switch thrash.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**Background**: SIMD (single instruction, multiple data) lets a CPU apply one instruction to a whole vector of values at once, which is why compilers and libraries expose vector types such as Rust's Simd<i32x2> or C++'s std::simd. GPUs use a SIMT model in which scalar threads are grouped into warps that execute in lockstep, so a warp is functionally a vector unit with per-lane masking for divergent branches. Rust's portable SIMD API is being developed through the std::simd RFC process and remains an unstable, nightly-only feature, unlike target-specific intrinsics in std::arch.

<details><summary>References</summary>
<ul>
<li><a href="https://doc.rust-lang.org/std/simd/type.i32x2.html">i32x2 in std :: simd - Rust</a></li>
<li><a href="https://beta.fermi.ai/wiki/cs-arch-gpus-and-simd">GPUs and SIMD Execution — Computer Architecture · Fermi</a></li>
<li><a href="https://cvw.cac.cornell.edu/gpu-architecture/gpu-characteristics/simt_warp">Cornell Virtual Workshop > Understanding GPU Architecture ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the framing that a GPU warp simply is a CPU vector unit, which makes the performance model far easier to reason about than the CUDA "thread is a SIMT lane" abstraction. Others shared hands-on experience cross-checking CPU and GPU results as mutual oracles for float correctness, comparing C++26 std::simd timings against the Rust version, and pushing back on the article's advice to simply use as many threads as possible.

**Tags**: `#rust`, `#simd`, `#cuda`, `#gpu-computing`, `#performance-optimization`

---

<a id="item-3"></a>
## [Claude Code Creator: Claude Now Writes Nearly 100% of Anthropic's Merged Code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny, creator of Claude Code, wrote in a post titled "We are entering the software singularity" that Claude now writes nearly 100% of the code merged at Anthropic, up from a low single-digit percentage when Claude Code launched in February 2025 and more than 80% fifteen months later. He added that he has not written a line of code by hand in over a year, and that the Claude Code team has abandoned long-term roadmapping because planning horizons collapsed from six months to about one month. This is a striking first-hand data point from the head of a flagship AI coding product, showing that AI-authored code has gone from a novelty to the default at a leading AI lab within about two years. The collapse of six-month roadmaps into ad hoc iteration also suggests that AI coding agents are changing not just how code is written, but how engineering organizations plan and prioritize at all. The claim is stated as a personal anecdote in a brief blog quote without supporting metrics, methodology, or independent verification, and "nearly 100%" is not precisely defined. Cherny frames the shift as a reason to focus on improving the process for iterating and deciding what to build next, rather than on fixed plans.

rss · Simon Willison · Dec 23, 10:29

**Background**: Claude Code is Anthropic's agentic coding tool, which runs in the terminal and can read, edit, and execute code across a project under human direction. Cherny's post invokes the idea of a "software singularity," a software-only variant of the technological singularity in which rapid AI-driven improvement in code generation accelerates development without requiring new hardware. Anthropic's CEO and other lab leaders have made similar claims about AI-generated code becoming standard fare inside their organizations.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AWUH7469VZ1fayx9GAFAndCSu3cjQGf46vqd2PO2ga9k830gYvZUltVv_Opn-MrYIcPToHyCtREQwfXkiccBto15xl41LtHyjFGibZRDN8ACckfi1pkNo5KzTB54MgvCsa1FbJhSc-G15SrA8EBRQD-HT3k0o36e9fdZKK6_L3bAiG1yKwzn22buKzfNN3y0Ex-GYW_nlk1LevkJAjKCluCXsZo7NDUWGb_2H1T-JhxaE01mS7_dANu5vD_UgnsJP1A45-4M">We're Entering the 'Software Singularity,' Claude Code Creator Says - Business Insider</a></li>
<li><a href="/go/v1/AbLZQ3PPHSKyayx9GAHxECKS4NfOB_bJTlCxl5CggmbbJ_Zmnp80JzyY_8JxJpPEE_XPowJIGK4kHMcvFfy2Gglb6txY10UOm_Uzl_ZVbcqsCMrfo9iv7NHBFkPTXEPTze2z_wEQaNhuzIVKkX2Vnyyqud_y3RTKcRFGvBQXCs9qnD435iQilJ0oETh73ncqI8d5tjRBjYwdhpjSOfKDPUL52wgclrGoVFmlusFfGShbe5cG_Jn4SbGQj84SQZ4lVHRCLrDnGmMEZ3Rs618BedFNraoD">State of AI Agent Code in Production | Knowledge Base | Crash Override</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#Anthropic`, `#software engineering practices`, `#AI productivity`

---

<a id="item-4"></a>
## [SemiAnalysis Warns Congress Is Sleepwalking Into War With China Over Export Controls](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 8.0/10

SemiAnalysis published a deep analysis of what it describes as the largest export-control package of all time, centered on the MATCH Act, the BLADE Act and "Super RASA" provisions aimed at semiconductor equipment and AI chips. The underlying legislation — the Export Controls Modernization Act of 2026 — passed the Senate by unanimous consent on December 20, 2026 and the House unanimously on December 21. The package could extend US export controls to foreign chipmaking-equipment vendors such as ASML and Tokyo Electron selling to China, reshaping equipment and AI-chip supply chains across the ecosystem. Dylan Patel's argument that Congress is underestimating escalation risk matters because near-unanimous passage signals strong bipartisan momentum, while Beijing is already reportedly weighing rare earth export restrictions in retaliation. The Act consolidates four previously introduced bills — the AI OVERWATCH Act, the MATCH Act, the Chip Security Act and the BLADE Act — and adds provisions strengthening BIS enforcement and licensing, including giving Congress advance visibility into covered export-license applications before the Commerce Department. Notably, chip stocks fell after the House vote and President Trump has signaled hesitation about signing the legislation.

rss · Semianalysis · Dec 23, 14:03

**Background**: US export controls on advanced chips and chipmaking tools are administered by the Commerce Department's Bureau of Industry and Security (BIS), which maintains lists restricting what US-origin technology can be sold to designated entities. The MATCH Act would extend that reach by compelling foreign firms to curb sales of machinery used to fabricate AI chips to China or face US-based export controls themselves, effectively putting allied suppliers in the regulatory crosshairs. Analysts have warned for months that tightening equipment controls could provoke Chinese countermeasures, and reports indicate Beijing is considering rare earth export restrictions — potentially extending those controls to foreign-made chipmaking equipment containing Chinese rare earths.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gtlaw.com/en/insights/2026/12/us-congress-passes-sweeping-export-controls-modernization-act-of-2026-targeting-ai-chips-and-compute-but-impacting-all-exporters">US Congress Passes Sweeping Export Controls Modernization Act ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Export_Controls_Modernization_Act_of_2026">Export Controls Modernization Act of 2026 - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/23/china-rare-earth-exports-us-curbs-ai-chips">China reportedly considering rare earth export ban... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#semiconductors`, `#us-china`, `#ai-chips`, `#tech-policy`

---

<a id="item-5"></a>
## [Zhipu open-sources GLM-5.4, its first Loop Transformer flagship](http://z.ai/) ⭐️ 8.0/10

Zhipu (Z.ai) has published GLM-5.4 on Hugging Face as its first flagship model built on a Loop Transformer architecture, claiming intelligence on par with models of 2–3 trillion parameters. The release supports local deployment via SGLang, vLLM, TokenSpeed and Transformers, is also reachable through the Z.ai API, and can be fine-tuned, batch-inferred, benchmarked or converted to 4-bit quantization through Hugging Face Jobs. An open-weights flagship from a major AI lab that claims 2–3T-class intelligence at a presumably much smaller parameter footprint pushes the efficiency frontier and gives the open ecosystem a strong, code-centric alternative. The Loop Transformer design also signals architectural experimentation beyond brute-force scaling, and outsiders can now inspect and run the weights directly rather than taking vendor claims on faith. According to Z.ai's documentation and third-party guides, the Loop Transformer reuses 28 layers of the GLM-5 base model, looping them twice instead of stacking entirely new layers, and adds native multimodal image input with up to a 1M-token context. The headline 2–3T comparison is a vendor claim with no benchmark tables in the summary, and TokenSpeed, one of the supported engines, is a newer MIT-licensed inference engine tuned specifically for agentic and coding workloads.

telegram · zaihuapd · Dec 23, 14:53

**Background**: A Loop Transformer (or recurrent-depth) design reuses the same transformer blocks multiple times rather than adding fresh layers, which aims to gain effective depth and extra computation without a proportional increase in parameters. Zhipu is one of China's most active open-weights publishers, so a flagship release from it is closely watched by the open-model community. SGLang and vLLM are widely used high-throughput LLM inference engines, Hugging Face Jobs is Hugging Face's managed compute service for training, batch inference and scheduled jobs, and the model is positioned around "generalized coding" — using code as a foundation for broader tasks rather than code generation alone.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AdfMpI5BfMKiayx9GAEn3sD7rkUPTFfll7-I_rdvgl235iW06uUR1VSHrPZpIw5XCx1b2KJ_c2CMeQBZhrnGqHX3ZUnCpkiSOkRivhMLrRXKKz6UWrskD70P53iZwZC4VTwnFo6s4hp4ppugDCacFyf8PwVCE19rPb1P0O1hjlehFrM6pfMBE9PuGhLYrdtNZgYnZg-LCA">GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT</a></li>
<li><a href="/go/v1/AdfMpI5BfMKiayx9GAEn3sD7rkUPTFfll7-I_rdvgaQgtPB8jAFOvQXDhqoIkAUS0_72dcq_SgGHH5pukjCs4dzv3759UnassKYMPhdCm8B001kaEWD9PXSuAJDmOt0QTBp6pzSpafUpJQaxYCx-CLSMXcXOFBZbjBVrTPJgHnmqA7kumwQHOGhOLkxDyHq4zLNcDg">GLM-5.4 Guide: Loop Transformer Architecture, 1M Context & QCode Integration</a></li>
<li><a href="https://techloghub.com/open-source/tokenspeed">TokenSpeed : Fast LLM Inference for Agentic Workloads | TechLogHub</a></li>

</ul>
</details>

**Tags**: `#llm`, `#open-source-models`, `#model-architecture`, `#zhipu-ai`, `#inference`

---