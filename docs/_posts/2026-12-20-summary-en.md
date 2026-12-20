---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 31 items, 2 important content pieces were selected

---

1. [Opus 5.5 blanket-refuses 'biology-adjacent' research code, postdoc reports](#item-1) ⭐️ 8.0/10
2. [OpenAI Model Writes Etched Inference Kernels From Scratch, Hits 97% of Roofline in 28 Hours](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Opus 5.5 blanket-refuses 'biology-adjacent' research code, postdoc reports](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

A biomedical postdoc reports that Claude Opus 5.5 abruptly began refusing to touch any of their 'machine learning for biology' code, returning only a vague safeguard-flagged message with 'Details: [bio]', after about two months of the setup working well on a heavily discounted Claude for Science subscription. The same poster notes that the older Fable 5.2 model still works, and colleagues at their institute who bought the same package are seeing similar failures. If routine analysis of healthy-donor blood cell data trips biosecurity filters, a large swath of legitimate academic and industrial bioinformatics work becomes unusable on frontier models, pushing researchers toward competing providers, local models, or degraded older versions. The thread also fuels a broader policy debate over opaque, non-appealable guardrails and whether safety gates are being used to tier access to valuable capabilities. Commenters describe the failure as session-level 'context poisoning', where one bio-flagged request blocks all subsequent turns and attempts to clarify or narrow the request do not help; the poster stresses the work is steady-state data analysis on healthy donors with no biosafety relevance, and saw the same refusal when drafting a grant proposal for a generic bioinformatics tool. A practical workaround reported in the thread is to ask a downgraded model (reportedly Opus 4.8) to write the full context to a file, clear the session, and have the newer model read it back.

hackernews · f6v · Dec 19, 18:29

**Background**: Anthropic markets 'Claude for Science' and a team plan for scientists as discounted seats and an AI workbench for research labs, generating hypotheses, writing code, and running analyses on researchers' data. Frontier labs such as Anthropic and OpenAI pair these products with biosafety classifiers intended to prevent misuse for biological or chemical weapons, and OpenAI has publicly described work on an early-warning system for LLM-aided biological threat creation. Those classifiers have to judge intent from text and therefore produce false positives on legitimate bioinformatics and chemoinformatics work, including protein-sequence and cell-data modeling. In chat interfaces, once a request is flagged, the flag can persist in the conversation context and disable the session even for unrelated follow-up questions.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/programs/team-plan-for-scientists">Claude Team plan for scientists | Claude by Anthropic</a></li>
<li><a href="https://claude.com/product/claude-science">Claude Science (beta) | Claude by Anthropic</a></li>

</ul>
</details>

**Discussion**: Sentiment is largely critical: one highly upvoted comment argues Anthropic is piloting a business model that keeps 'frontier models' available but locks valuable capabilities like biopharma model training, microfluidic design, and cybersecurity behind safeguards unlocked only by enterprise contracts. A cryptography researcher reports the same context-poisoning behavior in their field and shares the file-dump workaround, while an AI-IT staffer at an R1 university says Claude has been unreliable for bio/chem researchers since Fable 5 and calls the 'certified researcher' safeguard exemption effectively a black hole; another commenter is skeptical of probabilistic classifiers and argues the incident is a case for utility-style regulation.

**Tags**: `#AI safety guardrails`, `#Anthropic Claude`, `#AI policy`, `#biomedical research`, `#developer experience`

---

<a id="item-2"></a>
## [OpenAI Model Writes Etched Inference Kernels From Scratch, Hits 97% of Roofline in 28 Hours](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI published results from a collaboration with chip startup Etched in which one of its models autonomously developed and tuned inference kernels for an Etched architecture it had never seen before. Starting from architecture documentation, the model wrote a Kimi-K3 Gated MLA kernel from scratch and optimized it to 97% of roofline performance within 28 hours, and it also lifted single-chip prefill throughput on an already-tuned Kimi-K3 workload by 14.2% in 30 hours while keeping output cosine similarity above 0.999. Kernel development for new silicon traditionally consumes months of scarce expert engineering time, so automating it could substantially shorten the bring-up cycle for accelerator startups and make exotic architectures far cheaper to support. If the approach generalizes, it shifts AI-for-systems from a research curiosity into a practical lever for hardware–software co-design, with direct consequences for inference throughput and cost across the industry. On DeepSeek-V3.1 671B decode, the model's kernels improved throughput by 27%, 49%, and 116% at concurrency 1, 16, and 256 respectively, and a Kimi KDA decode kernel gained 21.25% at concurrency 8. Caveats worth noting: the reported 97% figure is a roofline-relative efficiency number rather than a wall-clock claim, and this is currently only a brief secondhand summary with no released code, benchmark harness, or independent reproduction.

telegram · zaihuapd · Dec 19, 04:18

**Background**: The roofline model is an analytical performance model that bounds how fast a kernel can run given a chip's peak compute throughput and peak memory bandwidth, so reaching 97% of roofline means the kernel is very close to the hardware's theoretical limit. Multi-Head Latent Attention (MLA) is the KV-cache-compressing attention scheme used by DeepSeek and Kimi models, and Kimi's newer KDA attention is a linear-attention variant, both of which are non-trivial to map efficiently onto custom silicon. Etched builds Sohu, an ASIC on TSMC 4nm that hard-wires the transformer computation graph (attention, linear projections, softmax) rather than exposing a fully programmable GPU-like core, which is why its kernels are normally hand-crafted by specialists.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="/go/v1/Ad4QOMdD6E56ayceQAFg7OF0grUtR461Wrcd01pwgktZi9JD1Fr9tE5rMJhbE33lElhoWqW4vJNSFqlyDMQ_x6Bhwp93UVx83kPadpeb_53AVB4sRhHi_4Uobr34QOGag4czkI95xijz4SZCOytdgPdrp77Gsd35LZeTJ14hORulURaMw0cof00zkIfF9Tya5gZI_XT4IjY7j6TIofI0Gplp5gu4JoCgwc9gXIrPVR4LfCZ5jAmsJkL880fQ1rbgLPHfvkqxohlAYnq1JzCvv6mat6IM">Etched is building an AI chip that only runs one type of model | TechCrunch</a></li>

</ul>
</details>

**Tags**: `#AI-for-systems`, `#kernel-optimization`, `#LLM-inference`, `#hardware-co-design`, `#OpenAI`

---