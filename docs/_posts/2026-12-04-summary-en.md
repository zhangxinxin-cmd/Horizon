---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 40 items, 8 important content pieces were selected

---

1. [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](#item-1) ⭐️ 8.0/10
2. [Raschka Analyzes Open-Weight Model Gap Amid Hacker News Benchmark Debate](#item-2) ⭐️ 8.0/10
3. [Qwen Releases Qwen4-35B-A3B, a Sparse MoE Open-Weights Model Built for Local Inference](#item-3) ⭐️ 8.0/10
4. [Cloudflare pledges to be fully post-quantum by 2027](#item-4) ⭐️ 8.0/10
5. [MiniMax-M4: 2.74T-Parameter Open-Weight Multimodal MoE With 1M Context](#item-5) ⭐️ 8.0/10
6. [OpenEuroLLM releases Prelude 9B, a fully open Apache-2.0 European LLM](#item-6) ⭐️ 8.0/10
7. [AWS Unveils Trainium3SR, Trainium4 and Graviton5 at re:Invent 2026](#item-7) ⭐️ 8.0/10
8. [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle back U.S. post-quantum cryptography guidance](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Chrome to Stop Trusting ECDSA P-256 CA Keys by March 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

In a Google Security blog post, Chrome outlined a plan to stop trusting Certification Authority (CA) keys that use ECDSA P-256 (secp256r1), with the change taking effect on March 15, 2027. Any website whose certificate chain roots in a P-256 CA will need a new certificate issued by a CA that does not use an ECDSA P-256 key, ideally one that is CNSA 1.0 compliant. Because CA keys sign the certificates that browsers implicitly trust, this deprecation cascades down to every site, API endpoint and device that chains to an affected CA, forcing a broad certificate reissuance cycle. It is also a concrete step in the industry's post-quantum migration, signalling that browser vendors now treat legacy elliptic-curve CA keys as a liability rather than an acceptable default. The policy targets CA signing keys, not the leaf certificates of individual sites, so operators must check which CA chain their certificates rely on rather than simply swapping their own key type. The announcement does not deprecate RSA-2048 CA keys, and Chrome's own phrase 'ideally CNSA 1.0 compliant' hints that larger curves such as P-384 and post-quantum hybrid schemes are the intended direction.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Background**: ECDSA P-256, also called secp256r1, is a NIST-standardised elliptic curve that has been one of the most widely deployed choices for TLS certificates since the 2010s because it offers strong security with much smaller keys and signatures than RSA. Browsers maintain a root store of trusted CAs, and every certificate a site presents must chain back to one of those roots, so removing trust in a CA key type effectively invalidates all chains built on it. The urgency comes from quantum computing: an adversary could record encrypted traffic today and decrypt it later once a cryptographically relevant quantum computer exists, which is why the industry is moving toward post-quantum key establishment such as ML-KEM combined with classical curves in hybrid schemes.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://www.digicert.com/tls-ssl/post-quantum-cryptography">Post Quantum Cryptography | PQC - DigiCert</a></li>

</ul>
</details>

**Discussion**: Commenters were intrigued but cautious: one reader connected the move to a Bruce Schneier blog note claiming, from an unnamed source, that ECC P-256 had been 'broken', a claim treated as unverified speculation rather than fact. Others pointed to Mozilla's parallel post-quantum transition post, asked why browsers converge on the hybrid X25519MLKEM768 rather than the NSA-preferred P-384 plus MLKEM-1024 combination (speculating about MTU limits), wondered whether secp256k1 is affected too, and warned that while browsers can update root stores easily, IoT, industrial equipment and car systems cannot.

**Tags**: `#HTTPS`, `#Chrome`, `#cryptography`, `#post-quantum`, `#certificates`

---

<a id="item-2"></a>
## [Raschka Analyzes Open-Weight Model Gap Amid Hacker News Benchmark Debate](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog analysis titled "How far behind are open-weight models?" examining the performance gap between open-weight and closed frontier LLMs. The post sparked a large Hacker News discussion with 679 points and 539 comments. The size of this gap affects how developers, companies, and policymakers choose between accessible open models and proprietary frontier APIs. The debate also shows that headline benchmark rankings can obscure practical adequacy, cost, and information-flow asymmetries across the AI ecosystem. Commenters disputed the gap estimate, with some arguing it is about 6–7 months and others suggesting it is closer to two years, while warning that benchmarks can be gamed or contaminated. The thread also cited GRPO from DeepSeek R1 as an example of open-model innovation that closed labs have benefited from.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are LLMs whose trained parameters are released publicly, so users can download, inspect, and fine-tune them, unlike closed frontier models typically available only through APIs. Benchmarks are standardized tests used to compare model capabilities, but they can be gamed or contaminated if test data leaks into training. Distillation—training a model on another model's outputs—is often part of the open-vs-closed debate, and commenters cite GRPO, an RL technique associated with DeepSeek's reasoning models, as an open innovation adopted more broadly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://sentryml.com/posts/llm-benchmarks/">LLM Benchmarks Explained: What the Numbers Mean and Miss</a></li>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back on the "race" framing, arguing that older models are adequate for many practical tasks and that benchmark comparisons can mislead. Others highlighted asymmetric information flows, noting that closed labs also benefit from open innovations, while disagreeing over whether the gap is 6–7 months or closer to two years.

**Tags**: `#open-weight-models`, `#llm`, `#ai-benchmarks`, `#model-distillation`, `#ai-industry`

---

<a id="item-3"></a>
## [Qwen Releases Qwen4-35B-A3B, a Sparse MoE Open-Weights Model Built for Local Inference](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen published Qwen4-35B-A3B on Hugging Face, a sparse mixture-of-experts model with 35B total parameters but only about 3B active per token, alongside 20B N-gram embeddings and a 2B multi-token-prediction (MTP) module. The model ships with a native NVFP4 KV cache and a 1M-token context window, and it lands at a score of 25 on Artificial Analysis' Intelligence Index v5.0.2. Because only a fraction of its parameters fire per token, the model can run at high throughput on a single workstation GPU, which commenters argue pushes local deployment into "small business" territory rather than hobbyist experimentation. Its combination of size, open weights, and coding/multimodal ability makes it a strong candidate to spawn the same kind of finetuning cottage industry that grew around Qwen3.8-27B. One user reports 438 tokens/s on an RTX 6000 MaxQ 96GB with NVFP4 plus DFlash2 across 4 lanes at 1M context, dropping to 359 tokens/s with FP8, with claimed accuracy loss from NVFP4 within measurement error. Unsloth has published GGUF quantizations with quality charts, and despite the strong numbers the model still trails Qwen3.8-Flash-Next on prompt adherence for complex tasks and scores below Mistral Large 4 (26) and Qwen3.8-Flash-Next (28) on the AA index.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Background**: Mixture-of-experts (MoE) models decouple total parameter count from the compute used per token: a routing mechanism activates only a small subset of experts, so a 35B-parameter model labeled "A3B" does roughly the work of a 3B model per token while retaining much more stored knowledge. That is what makes high tokens/s possible on a single GPU, and quantization — compressing weights and the KV cache to formats like NVFP4, FP8, or GGUF Q4/Q8 — is what makes large models fit in consumer or workstation VRAM at all, at the cost of a small accuracy trade-off. Qwen4-35B-A3B is also multimodal and a hybrid thinking model, meaning it has separate reasoning and fast-reply modes with different sampling settings.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/qwen4">Welcome Qwen 4: Cutting-edge intelligence on-device</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen 4 35B- A 3 B : How to Run Locally | Unsloth Documentation</a></li>
<li><a href="https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B">Qwen / Qwen 4-35B- A 3 B | vLLM Recipes</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is unusually substantive: users post concrete benchmarks rather than hype, praising throughput and quantization quality while noting the model is not yet as good as Qwen3.8-Flash-Next at prompt adherence for complex tasks. Others compare image-to-HTML generation against Minimax M4 and Opus 5.5, call it the first local model to handle such tasks well, and speculate that its size-to-intelligence ratio will attract a finetuning community.

**Tags**: `#llm`, `#open-weights`, `#qwen`, `#local-inference`, `#benchmarks`

---

<a id="item-4"></a>
## [Cloudflare pledges to be fully post-quantum by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced Project Quantum Leap, a plan to make its entire product lineup — including TLS/QUIC, DNS, and its edge services — fully post-quantum by 2027. The announcement, published on Cloudflare's blog, drew heavy discussion on Hacker News (858 points, 427 comments) and follows a December 2026 joint call from major tech companies and U.S. agencies for an urgent shift to post-quantum cryptography. Cloudflare sits in front of a huge share of the public web, so committing its edge to post-quantum key exchange and signatures would push PQC from standards documents into everyday traffic for millions of sites that never configured it themselves. It also signals that the industry now treats "harvest now, decrypt later" data collection as an active risk rather than a theoretical one, and it raises questions about how much of the internet's cryptographic future depends on a single provider. Post-quantum schemes defend against quantum attacks such as Shor's algorithm on RSA and elliptic-curve cryptography; they are not designed to resist AI-driven cryptanalysis, a distinction many commenters found confusing. Practical migration depends on hybrid handshakes and on clients and browsers shipping compatible PQC support, and Cloudflare's CEO has publicly stated that anything using RSA or elliptic-curve cryptography should be assumed compromised in a post-quantum world.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Most of today's public-key cryptography — the RSA and elliptic-curve systems used in TLS handshakes and signatures — relies on math problems that a sufficiently large quantum computer running Shor's algorithm could solve. Post-quantum cryptography (PQC) instead uses schemes, largely lattice- and hash-based, that are believed to resist such attacks, and NIST published its first three PQC standards in 2024. The urgency comes from Mosca's theorem: migration takes years, while data intercepted today could still be sensitive long after a quantum computer arrives — the "harvest now, decrypt later" scenario.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the effort but pushed back on several fronts: some shared skepticism about whether standardization bodies could be steered toward weakened algorithms, others questioned how post-quantum schemes help if the real threat is AI-driven cryptanalysis rather than quantum computers, and several argued that sites outside Cloudflare must pursue their own migration so that security does not come at the cost of centralization.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#internet infrastructure`, `#privacy`

---

<a id="item-5"></a>
## [MiniMax-M4: 2.74T-Parameter Open-Weight Multimodal MoE With 1M Context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released MiniMax-M4 on December 3 alongside a technical report, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The company claims best-in-class results among open models on long-horizon coding and agentic tasks, reporting 1,589 tokens-per-second single-chip decoding throughput and 100 TPS per user when served on Huawei's Ascend 950DT. The headline claim is serving efficiency on domestic Chinese silicon: MiniMax says M4 on Huawei's 950DT delivers roughly 3x the throughput of Kimi K3.1 on NVIDIA's GB300 at 100 output TPS, even though the 950DT has only about 50% of the GB300's HBM capacity and 13% of its compute. If that holds up, it strengthens the case that Chinese accelerator stacks can serve frontier-scale MoE models competitively, a point with obvious geopolitical and procurement implications. The model weights had not been published at the time of the discussion, so the release is currently a technical report plus API access rather than a fully downloadable checkpoint. Community testing via OpenRouter noted multiple reasoning levels (low, medium, high, xhigh, max), with OpenRouter defaulting to Max when no level is specified, and at least one user observed that the 'high' setting consumed more reasoning tokens than 'xhigh'.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) models split each layer's feedforward network into many smaller 'expert' subnetworks and route each token to only a few of them, so a model can have a very large total parameter count while keeping per-token compute — and serving cost — far lower; M4's 2.74T total versus 66B active parameters is an extreme example of that ratio. 'Natively multimodal' means the model was trained on multiple modalities such as text and images from the start rather than having a vision encoder bolted on afterwards. Huawei's Ascend 950DT is one of the newest NPUs in Huawei's Ascend line, built for LLM training and inference and widely positioned as a domestic alternative to NVIDIA GPUs in China.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://ascend-tech.io/">ascend -tech.io | Huawei Ascend AI Accelerators for Enterprise</a></li>

</ul>
</details>

**Discussion**: Sentiment was split: commenters were impressed that MiniMax achieved such cost efficiency on Huawei chips — one joked that 'Jensen's fears were warranted' — while others cautioned that M2 and M3 were 'heavily overfit to benchmarks' and did not hold up in real-world coding compared with Kimi K2.7 and K3/3.1. The technical report itself drew praise for its breadth and detail, particularly its coverage of reinforcement learning, and users shared informal side-by-side tests of the model's reasoning levels.

**Tags**: `#LLMs`, `#Mixture-of-Experts`, `#Multimodal`, `#Open-weight models`, `#Huawei`

---

<a id="item-6"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open Apache-2.0 European LLM](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

The OpenEuroLLM consortium released Prelude 9B, a European LLM published under Apache 2.0 together with the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, the training data, training configuration and code, W&B training logs, and evaluation results (the instruct variant is still pending). The consortium is also making the training of its next 32B model publicly observable through a Hugging Face progress space. Full-stack openness — data, code, intermediate checkpoints and logs, not just final weights — remains rare among LLM releases, and it lets outside researchers audit and reproduce the training process rather than merely use a black box. The release is also a concrete test of Europe's push for "technological sovereignty," backed by EuroHPC-funded supercomputers, in a field dominated by US and Chinese labs. Prelude 9B is reported to rank consistently among the strongest open models on multilingual benchmarks such as Belebele, Global MMLU, INCLUDE, MultiBLiMP and xHellaSwag, though at 9B parameters it is roughly a thousand times smaller than frontier models and must fit entirely in VRAM to be practical. The public artifacts include intermediate training checkpoints (for example a midtrain stage-5, 64k-context checkpoint) as well as the pre- and post-anneal stages, while the instruction-tuned model has not yet shipped.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is a European consortium project aiming to build state-of-the-art open language models for public and private applications, funded through the European High-Performance Computing Joint Undertaking (EuroHPC JU) and trained on machines such as Leonardo and LUMI. "Pre-anneal" and "post-anneal" refer to the final phase of LLM pretraining, where the learning rate is decayed on a curated, higher-quality data mix; releasing checkpoints from both sides of that phase lets researchers study how the model changes late in training. Fully open releases like this are judged not only on benchmark scores but on whether the data, code and training logs are sufficient to reproduce the run.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM... | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/">OpenEuroLLM</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News welcomed another genuinely fully open model and highlighted the public observability of the 32B training run and the EuroHPC funding behind Leonardo and LUMI. Sentiment was broadly positive but tempered: some argued that such EU-funded initiatives tend to have limited real-world impact and questioned whether securing European funding is an underlying motive, while others said the signal that Europe is not standing still may matter more than the results themselves, and hoped vision models would follow.

**Tags**: `#open-source-llm`, `#european-ai`, `#model-release`, `#training-transparency`, `#ai-sovereignty`

---

<a id="item-7"></a>
## [AWS Unveils Trainium3SR, Trainium4 and Graviton5 at re:Invent 2026](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

At re:Invent 2026, AWS announced a slate of new custom silicon spanning AI training and inference as well as general-purpose compute: Trainium3SR, progress on Trainium4, the 192-core Graviton5, and Nitro v7 networking cards, alongside the low-latency Ergo model. Trainium3SR pairs Trainium 3 processors with a specialized SRAM-based chip to accelerate inference, with Amazon claiming up to 5x faster inference and 10x more compute on the new hardware. The announcements show AWS deepening its vertical integration of chip, server and cloud design through Annapurna Labs, positioning its custom silicon business — now reportedly over $25B in annual revenue — as a direct alternative to merchant GPUs from Nvidia and AMD. With agentic AI workloads demanding both continuous high-throughput CPU compute and very low-latency inference, AWS is trying to own more of the stack rather than engineering around constraints imposed by outside suppliers. Graviton5 features 192 cores, a 5x larger cache and up to 33% lower inter-core latency, and debuts alongside the first C9gn EC2 instances equipped with Nitro v7 cards. On the model side, Amazon's Ergo is described as an open-weights mixture-of-experts model (roughly 1.1T total parameters with 55B active) that can generate up to 2,200 output tokens per second on Trainium3SR, roughly 5x its standard speed.

rss · Semianalysis · Dec 4, 04:01

**Background**: AWS's custom silicon program originated with the Annapurna Labs team, which AWS acquired to design its own processors so it could integrate chip, server and cloud-service design more tightly than is possible with off-the-shelf Intel or AMD chips. Trainium is AWS's family of AI accelerators aimed at training and inference, while Graviton is its line of Arm-based server CPUs used across EC2. SemiAnalysis's title, "The Everything Store Now Sells Annapurna Silicon," frames AWS as increasingly selling its own in-house silicon as a product differentiator rather than merely consuming merchant chips.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon ’s Trainium 3 SR , Trainium 4 , Graviton5, and Nitro v7 Explained</a></li>
<li><a href="https://aws.amazon.com/ec2/graviton/">ARM Processor - Performance Processor - AWS EC2 Graviton - AWS</a></li>
<li><a href="https://en.wikipedia.org/wiki/AWS_Graviton">AWS Graviton - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AWS`, `#custom silicon`, `#Trainium`, `#Graviton`, `#semiconductors`

---

<a id="item-8"></a>
## [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle back U.S. post-quantum cryptography guidance](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

Eight major technology companies — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle — issued a joint statement strongly endorsing U.S. government guidance that urges organizations to adopt the algorithms in NIST's post-quantum cryptography (PQC) standards and to accelerate migration. The statement also points to a December 1 National Security Agency cybersecurity advisory telling National Security System operators to begin PQC migration immediately, starting with a cryptographic asset inventory and an upgrade to TLS 1.3. When the largest cloud, browser, and AI vendors align behind a single migration call, PQC stops being a research topic and becomes a procurement and engineering deadline for everyone building on their platforms. Because these companies supply the TLS libraries, operating systems, browsers, and cloud services that most of the internet depends on, their joint push is likely to accelerate the deprecation of classical public-key algorithms across the whole software supply chain. The statement is deliberately short on technical specifics: it endorses the NIST PQC standards and promises to help organizations and governments implement the change, but names no timelines, algorithms, or products. The accompanying NSA advisory is more concrete, framing cryptographic asset inventory and TLS 1.3 adoption as the mandatory first steps, which implies a long, inventory-driven migration rather than a single flag-day cutover.

telegram · zaihuapd · Dec 4, 06:27

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical computers and future quantum computers, which could break today's widely used RSA and elliptic-curve key exchange. NIST ran a multi-year public standardization process and finalized its first three PQC standards in August 2024, with a fourth signature standard (FIPS 206, based on FALCON) still in draft. NIST frames the threat as "harvest now, decrypt later": encrypted data captured today could be decrypted once a cryptographically relevant quantum computer exists, so migration must start before the hardware arrives. TLS 1.3, defined in 2018, is the current version of the Transport Layer Security protocol and is the practical vehicle most organizations will use to carry new post-quantum key exchange on the public internet.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_1.3">TLS 1.3</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry coalition`, `#PQC migration`

---