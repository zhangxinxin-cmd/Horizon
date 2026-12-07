---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 28 items, 3 important content pieces were selected

---

1. [Tencent Hy4 and HyProver Solve 65 of 140 Open Math Problems](#item-1) ⭐️ 8.0/10
2. [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](#item-2) ⭐️ 8.0/10
3. [Google DeepMind Open-Sources Formal Papers: Lean 4 Formalizations of ~28,000 Papers](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Tencent Hy4 and HyProver Solve 65 of 140 Open Math Problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent's Hunyuan team reported that its Hy4 model, combined with the open-sourced multi-agent theorem-proving system HyProver, solved 65 of the 140 open problems in its HYM140 benchmark — 52 solved by the standalone Hy4 model and 13 more once HyProver was added. Alongside the results, Tencent released the full reasoning traces for the 52 problems Hy4 solved on its own and open-sourced HyProver. The result is a notable data point for open-source models in frontier mathematics, since the work was done by a Mixture-of-Experts model with roughly 49B active parameters rather than a much larger proprietary system. It also strengthens the case that agent scaffolding plus a proof assistant like Lean can extend what a single model can achieve, a pattern that directly affects how smaller labs and academic groups plan their compute budgets. Hy4 is a Mixture-of-Experts flagship with 770B total parameters (about 49B activated per token) and a context window exceeding one million tokens, and HyProver is an agent workflow in which sub-agents search the literature, reformulate problems and propose conjectures while Hy4 does the core reasoning. The headline 65 is the count of benchmark problems solved, not a per-problem metric, and the report covers only Tencent's own HYM140 benchmark rather than an external, independently administered evaluation.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an interactive theorem prover and programming language whose library Mathlib lets mathematicians write proofs that a machine can mechanically check, which makes it a natural verifier for AI-generated mathematics. Multi-agent systems like HyProver split a hard problem among several cooperating model instances that explore, revise and check each other's output instead of answering in one pass. Benchmarks such as AutoformBench measure how well models translate informal mathematical statements into compilable Lean 4 code, a skill that is related to but distinct from solving an open problem.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4">tencent / Hy 4 · Hugging Face</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/hyprover">Hyra-results/AI4Science/hyprover at main · Tencent-Hunyuan ...</a></li>
<li><a href="https://arxiv.org/abs/2611.33165">[2611.33165] AutoformBench: A Lean Formalization Benchmark ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were impressed but split on the cause: one noted Hy4's modest score on the Artificial Analysis Intelligence index relative to models triple its size and bet that new local Qwen models with good harnesses could find similar results, while another argued the real star is Lean's trial-and-error feedback loop and that outcomes largely reflect how many tokens an organization can afford. A commenter running AutoFormBench reported Hy4-Flash as the best non-frontier model at 32% on a 74-question subset, far behind Astra 6.2 at 74%, and a skeptic doubted open models near Claude Haiku-level intelligence can solve open math problems at all.

**Tags**: `#LLM`, `#mathematics`, `#Lean theorem proving`, `#open-source models`, `#benchmarking`

---

<a id="item-2"></a>
## [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](https://t.me/zaihuapd/45601) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1 million-token context window. The company claims M4 leads open-source models on long-horizon coding and agentic tasks, and reports decoding throughput of 1,589 tokens per second per chip and 100 tokens per second per user on Huawei's Ascend 950DT. At 2.74 trillion total parameters, M4 is among the largest openly documented models, and its sparse MoE design is a bet that huge capacity with a small per-token compute footprint is the practical path to frontier capability. The emphasis on long-horizon coding and agentic workloads, plus competitive throughput claims on Huawei Ascend silicon rather than Nvidia GPUs, signals a push toward domestic-hardware-viable frontier models. The model weights have not been released, so all performance figures — including the Ascend 950DT decoding numbers, which MiniMax says beat smaller open-source models running on GB300 — remain unverified vendor benchmarks. The 66B active-parameter ratio means only a small fraction of the 2.74T total is engaged per token, which is what makes inference at this scale tractable at all.

telegram · zaihuapd · Dec 6, 12:31

**Background**: Mixture-of-Experts (MoE) is an architecture that splits a model into many specialized sub-networks, or "experts," and routes each token to only a few of them. This lets labs scale total parameter counts far beyond what a dense model of the same inference cost could reach, since compute per token depends on the active rather than total parameters. Agentic tasks refer to multi-step workflows where a model must plan, call tools, and carry state across many turns rather than answer a single prompt — which is why a 1M-token context window matters, as it lets the model keep long task histories in view. The Huawei Ascend 950DT is the high-bandwidth variant of Huawei's fourth-generation Ascend AI accelerator, aimed at training and decoding workloads as an alternative to Nvidia hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.huaweicentral.com/huawei-confirms-ascend-950dt-ai-chip-to-debut-in-august/">Huawei confirms Ascend 950DT AI chip to debut in August</a></li>
<li><a href="https://nhimg.org/glossary/agentic-tasks/">What Is Agentic Tasks ? Definition & Examples</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Long Context`, `#Model Release`

---

<a id="item-3"></a>
## [Google DeepMind Open-Sources Formal Papers: Lean 4 Formalizations of ~28,000 Papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind published Formal Papers on GitHub, an open collection spanning 43 repositories that contains AI-generated, Lean 4 kernel-checked formalizations of nearly 28,000 mathematics and computer science papers, built on top of a shared library called PaperLib. The initial release also flags 1,109 papers as having a "key result disproven." This is one of the largest attempts to machine-check published mathematical literature at scale, and it could both supply large volumes of verified training data for AI-for-math systems and expose errors in results that the literature has long taken for granted. Researchers who build on these papers, and anyone evaluating the reliability of AI-generated proofs, will be directly affected. DeepMind's own README cautions that mistakes should be expected: the formalized theorem statements may diverge from the original papers, so a "disproven" label more likely signals a formalization error than a genuine flaw in the published result. The release is an initial snapshot and does not document the per-paper generation or verification pipeline.

telegram · zaihuapd · Dec 7, 00:19

**Background**: Lean 4 is an open-source proof assistant and functional programming language based on the calculus of constructions with inductive types; a proof is accepted only if the Lean kernel checks it, which guarantees the proof follows from the stated theorem. Formalizing a paper means restating its definitions and theorems in Lean and supplying machine-checkable proofs, so a successful check confirms correctness relative to the formal statement — not that the statement faithfully matches what the paper claims. The Lean community has built mathlib, a large shared library of formalized mathematics, and PaperLib plays a similar role as a shared base of reusable definitions and theorems for these paper formalizations.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant)</a></li>
<li><a href="https://vibemathlab.com/news/deepmind-formal-papers-lean-library-2026-12">DeepMind formal-papers: AI Lean formalizations of 28,000 papers</a></li>

</ul>
</details>

**Tags**: `#Formal Verification`, `#Lean 4`, `#AI for Math`, `#DeepMind`, `#Open Source`

---