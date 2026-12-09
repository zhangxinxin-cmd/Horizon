---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 39 items, 9 important content pieces were selected

---

1. [vLLM v0.35.0 ships 1,709 commits with broad new model support](#item-1) ⭐️ 8.0/10
2. [Google releases Anneal, a Lean 4 formal verifier for Rust](#item-2) ⭐️ 8.0/10
3. [Google launches Nano Banana 3, its most precise Gemini image model yet](#item-3) ⭐️ 8.0/10
4. [Donald Knuth Lectures on Claude and The Art of Computer Programming](#item-4) ⭐️ 8.0/10
5. [Niantic Spatial Unveils Vega, a Real-World Foundation Model for 4D Mapping](#item-5) ⭐️ 8.0/10
6. [HashiCorp Discloses CI System Security Update as Supply-Chain Fears Grow](#item-6) ⭐️ 8.0/10
7. [EU's Chat Control pushed through backdoor trilogue negotiations](#item-7) ⭐️ 8.0/10
8. [NSA Weighs Restrictions on AI Cryptography Research; Google, OpenAI, Anthropic Pause Work](#item-8) ⭐️ 8.0/10
9. [EU Designates AWS and Azure as DMA Gatekeepers, Giving Six Months to Comply](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [vLLM v0.35.0 ships 1,709 commits with broad new model support](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM released v0.35.0, a massive point release containing 1,709 commits from 571 contributors (193 of them first-time), which adds serving support for models such as Kimi K3.1 Pro, Tencent HY4/HY4 Flash, Thinking Machines Inkling 2 Small and Mini, NVIDIA Nemotron Shortcut and Nemotron Labs Diffusion 3B/8B, MiniCPM5-15B-A2.5B, Liquid AI LFM3-Omni, IBM Granite Docling, ShieldGemma 2, and DeepSeek-V4.1 on A100/H100. The release also moves all Docker images to Python 3.14 by default, bumps the default CUDA build to 13.2.1 with FlashInfer 0.7.6.post1, and upgrades ROCm images and wheels to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. vLLM is one of the most widely used open-source LLM inference and serving engines, so each release effectively determines which new models can be deployed at production scale on day one; this one covers the whole NVIDIA stack (Blackwell, Hopper, Ada, Ampere, Rubin) plus AMD MI355X/MI300X and RDNA. The performance work matters just as much: documented gains include roughly +27% end-to-end throughput for GLM-5.3-Flash on GB300, 2.63x decode/verify for Qwen4Exp Blackwell FP8 QSA, and 2.16x faster decode for DeepSeek-V4.1-Flash TP8 on 8x MI300X, which directly lowers serving cost for teams running these models. Much of the gain comes from backend-specific tuning rather than generic improvements — for example `latency_specialized` on GB300, CuTe DSL specialized decode kernels, Hopper SM90 MegaMoE for MXFP4/block-FP8, and `flashinfer_nvlink_one_sided` all2all enabled by default on Blackwell and Rubin for disaggregated serving. The engine also gains DSpine speculative decoding, anchor-first DFlash/DFlash2, `prefill_context_kv_only` for P/D prefillers, a configurable `--async-scheduling-depth`, a `/health_generate` readiness endpoint, and multiple structured-output backends on a single server; note these are release notes, so exact speedups are workload-dependent and many features are hardware-gated.

github · khluu · Dec 8, 11:07

**Background**: vLLM is an open-source engine for serving large language models, built around PagedAttention-style KV cache management and continuous batching, and it is commonly used behind chat services and API endpoints. Speculative decoding is a technique where a small draft model (or n-gram matching) proposes several tokens that the large model then verifies in one pass, speeding up generation without changing outputs. Prefill-decode (P/D) disaggregation runs the compute-heavy prefill phase and the latency-sensitive decode phase on separate instances or GPUs, so each can be scaled and parallelized independently to balance time-to-first-token against inter-token latency. Grouped-query attention (GQA), referenced by the GQA DSpark drafts in this release, lets several query heads share one key/value head, shrinking the KV cache with little quality loss — which is why KV cache formats like per-tensor FP8 and `mxfp4_mla` translate directly into more concurrent requests.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/speculative_decoding/">Speculative Decoding - vLLM</a></li>
<li><a href="https://docs.vllm.ai/en/stable/features/disagg_prefill/">Disaggregated Prefilling (experimental) - vLLM</a></li>
<li><a href="https://handbook.modular.com/inference-optimization/prefill-decode-disaggregation.md">handbook.modular.com/ inference -optimization/ prefill - decode ...</a></li>

</ul>
</details>

**Tags**: `#vllm`, `#llm-inference`, `#model-serving`, `#gpu-optimization`, `#release-notes`

---

<a id="item-2"></a>
## [Google releases Anneal, a Lean 4 formal verifier for Rust](https://github.com/google/anneal) ⭐️ 8.0/10

Google has published Anneal as an open-source alpha, an experimental tool that uses Lean 4 to formally verify Rust programs. Anneal aims to prove that unsafe Rust code is free of undefined behavior and obeys explicit contracts, rather than only covering the safe Rust guarantees already enforced by rustc. Rust's compiler guarantees stop at unsafe blocks, and Anneal targets exactly that gap, potentially giving systems programmers a proof-assistant-backed way to validate low-level code. The release also signals growing interest from major vendors in combining Rust with interactive theorem provers, which could influence how critical unsafe code is audited and verified. Anneal is currently an experimental alpha, not a production-ready verifier, and its focus is unsafe Rust plus explicit contracts rather than re-proving the memory safety that rustc already provides for safe code. It uses Lean 4 as the proof assistant, and community members are already comparing it with Aeneas, another framework that bridges Rust to Lean.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**Background**: Formal verification uses mathematical proof to show that a program satisfies a specification for all possible inputs, rather than relying only on tests. Lean 4 is an interactive theorem prover and programming language increasingly used to formalize mathematics and reason about software correctness. Rust's compiler guarantees memory safety for safe code, but unsafe blocks can still introduce undefined behavior, which is the gap Anneal targets. Other Rust verification efforts include Prusti, Kani, and Aeneas, the last of which also connects Rust to Lean.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://news.sulat.com/2026/12/09/google-anneal/">Google’s Anneal verifies Rust code in Lean 4 - Sulat AI ...</a></li>
<li><a href="https://arxiv.org/html/2410.01981v1">Surveying the Rust Verification Landscape - arXiv.org</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the release, with Anneal developer joshlf_ noting that the public reveal came earlier than planned. gr_norm asked how Anneal compares with Aeneas, while brandonpelfrey questioned whether Lean is the right formalism for programming-language semantics and described using LLMs to generate provably equivalent decompiled code. antimora highlighted the growing need to verify agent-generated code and pointed to a separate Rust-based relational model finder and SQL schema verifier.

**Tags**: `#Rust`, `#formal-verification`, `#Lean 4`, `#programming-languages`, `#Google`

---

<a id="item-3"></a>
## [Google launches Nano Banana 3, its most precise Gemini image model yet](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

Google announced Nano Banana 3, the newest version of its Gemini image-generation and editing model, and began a global rollout in the Gemini app and API. The release emphasizes precision editing: editing individual parts of an image, splitting visuals into reusable layers, exporting layered SVGs with live editable text via the API, and keeping characters and products consistent across successive edits. This is the first Nano Banana release aimed squarely at production workflows rather than one-off image generation, so designers, marketers, and developers building asset pipelines are the people most affected. The move also intensifies competition with rival image models by shifting the battleground from raw photorealism to controllability and editability. Beyond image quality, the headline capabilities are layer separation, layered SVG export with live editable text through the API, and style packs plus precision controls inside the Gemini app, all focused on consistency across repeated edits. Earlier members of the family, such as Nano Banana 2 Lite, were positioned around speed and cost, so NB3 is aimed at a different trade-off between fidelity and efficiency.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**Background**: Nano Banana is the informal nickname for Google's Gemini image generation and editing model family, which started with Gemini 2.5 Flash Image in August 2025 and was followed by Gemini 3.1 Flash Image, branded Nano Banana 2. These models accept natural-language instructions to create images or modify existing photos, a capability that has become a major selling point for Gemini against competing assistants. Layered SVG output matters because vector files with editable text can be dropped into design tools and websites, unlike flat raster images.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3">Announcing Nano Banana 3 | Google Cloud Blog</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/">Nano Banana 3 brings new image tools to Gemini - The Keyword</a></li>
<li><a href="https://deepmind.google/models/nano-banana/">Precise and intelligent image generation and editing models , built on...</a></li>

</ul>
</details>

**Discussion**: Hacker News reaction is enthusiastic but mixed: one commenter reported that diagram generation finally works, noting earlier models drew cars crashing into each other when asked for a zipper merge, while another built a throwaway head-to-head app to compare Nano Banana 3 with 2.1 on random prompts like "an alpaca sewing a quilt" and found quality similar. Others praised a transparent-image plus parallax-scrolling workflow for building websites quickly, argued for AI-to-code (Python/SVG/JS) pipelines because they are reproducible, and reported that a sailing-knot test still fails.

**Tags**: `#AI`, `#image-generation`, `#Google`, `#Gemini`, `#model-release`

---

<a id="item-4"></a>
## [Donald Knuth Lectures on Claude and The Art of Computer Programming](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 8.0/10

A LessWrong write-up summarizes Donald Knuth's lecture titled "Claude and The Art of Computer Programming," in which the 1974 Turing Award winner reflects on AI and the craft of programming. The Hacker News discussion of the piece reached 785 points and 540 comments, including first-hand accounts from people who attended the lecture in person. Knuth is one of the most revered figures in computer science, so his decision to publicly engage with an LLM in the context of his lifelong magnum opus is a culturally significant signal that AI has entered even the most tradition-bound corners of the field. The discussion also shows the community using the lecture as a lens to debate what expert and leadership work looks like in an AI era. The lecture reportedly frames Knuth and his peers as "corresponding secretaries" for their AI bots — a humbling but, in the commenters' view, increasingly essential role. The write-up is not a technical announcement but a reflective essay, and commenters noted the venue itself was the NVIDIA Auditorium in the Huang Engineering Center rather than the CS building.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**Background**: Donald Knuth is a Turing Award laureate (1974) and the author of The Art of Computer Programming, a multi-volume reference on algorithms and analysis that has shaped how programmers think about correctness and efficiency for decades. Claude is Anthropic's family of AI models, built with an approach called Constitutional AI and widely used for coding and writing tasks. LessWrong is a forum rooted in the rationalist community, where long-form essays about AI and its implications are commonly discussed, and Hacker News is a widely read forum where such posts often spark large technical debates.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/">Claude by Anthropic | The AI for problem solvers</a></li>
<li><a href="https://archive.org/details/artofcomputerpro0002knut">The art of computer programming : Knuth , Donald ... : Internet Archive</a></li>
<li><a href="https://www.youtube.com/watch?v=2BdBfsXbST8">Donald Knuth : Algorithms, Complexity, and The Art of Computer ...</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly positive: several praised the prose as extraordinarily skillful, with one saying they intended to skim but read every word, and another describing the piece as "irony on the move" given the NVIDIA Auditorium venue. Attendees added personal notes — one got Knuth to sign a copy of Surreal Numbers and noted additional "Claude" wordplay beyond Claude Shannon and Monet. A broader thread debated whether human intellectual effort is nearing the point of irrelevance, agreeing that even before AI, senior experts and leaders "do" less and are instead responsible for keeping many activities aligned with the invariants and goals of a project.

**Tags**: `#Donald Knuth`, `#AI/LLM`, `#computer science history`, `#programming`, `#community discussion`

---

<a id="item-5"></a>
## [Niantic Spatial Unveils Vega, a Real-World Foundation Model for 4D Mapping](https://www.nianticspatial.com/blog/vega) ⭐️ 8.0/10

Niantic Spatial announced Vega, which it describes as a real-world foundation model that converts customers' visual and sensor data into spatially accurate 4D representations and locates machines within those representations. The system is positioned as giving AI the spatial intelligence to measure, track, and predict the physical world at large scale. If it works as advertised, Vega would give robots and autonomous machines a shared, metrically accurate map of the real world rather than one-off, hand-built 3D scans, which is a prerequisite for city-scale robotics, AR, and spatial computing applications. It also marks Niantic Spatial's bid to turn mapping data into a foundation-model business after the company split from Niantic's gaming business. The key technical claims are 4D representations (3D geometry plus a time dimension) and machine localization inside those representations, and community members singled out a seamless city-scale reconstruction of San Francisco as the most impressive demo. Open questions include how quickly a changing space can be re-mapped, whether robots can update a shared map themselves, and whether the system can stream at suitable levels of detail for real-time client rendering.

hackernews · lnivlac · Dec 8, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50813095)

**Background**: Niantic Spatial is the San Francisco company spun out of Niantic — the studio behind Pokémon Go — to focus on "physical AI" and spatial computing rather than games. Its premise is that machines need a machine-readable model of real-world places the way language models capture text, so that a robot or headset can figure out precisely where it is and what is around it. "4D" here means a 3D scene that also records how it changes over time, and a "foundation model" means a large pre-trained model meant to be adapted to many downstream tasks rather than built for one narrow use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nianticspatial.com/blog/vega">Introducing Vega | Niantic Spatial , Inc.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Niantic_Spatial">Niantic Spatial - Wikipedia</a></li>
<li><a href="https://www.nianticspatial.com/">Real-world foundation models for physical AI | Niantic Spatial , Inc.</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were impressed by the city-scale San Francisco reconstruction, with several imagining a continuously updated, streamable "turbocharged Google Earth" and asking how Vega handles real-time changes and robot-driven re-mapping indoors. Sentiment turned sharply critical on two points: whether Pokémon Go players' camera data was used to train these models, and discomfort that player-contributed data may feed AI with military applications. One commenter also complained that declining the cookie banner was registered as a user gesture to auto-play page audio.

**Tags**: `#geospatial AI`, `#3D reconstruction`, `#spatial computing`, `#Niantic`, `#robotics`

---

<a id="item-6"></a>
## [HashiCorp Discloses CI System Security Update as Supply-Chain Fears Grow](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published advisory HCSEC-2026-64, a security update concerning its CI systems, which users interpreted as a possible compromise of the build pipeline used to produce and sign HashiCorp releases. The disclosure followed third-party reporting that HashiCorp release keys had been stolen, and commenters said other companies were hit by the same attacker over the Thanksgiving period. CI systems sit upstream of every artifact a vendor ships, so a compromise there can let attackers inject code or sign malicious releases that downstream users install with full trust. Because HashiCorp tools such as Terraform and Vault are widely embedded in production infrastructure, an incident here could ripple through many organizations' supply chains. The advisory itself is terse, and much of the concrete detail came from the community: one commenter from Gigasheet said the same actor created accounts using the domain euploading[.]com with traffic from 147[.]161[.]246[.]254 and 103[.]237[.]102[.]191, and listed decoy domains such as northwind-traders[.]io and acme-logistics[.]net for defenders to hunt for. These are indicators of compromise rather than confirmed attribution, so they should be treated as hunting leads rather than proof of a single campaign.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**Background**: A software supply-chain attack targets not the end victim directly but the vendors and tooling it trusts, so tampering with a build server or signing key lets attackers reach many customers at once. CI/CD pipelines are a favored target because they hold credentials, can push code to production, and are often less monitored than customer-facing systems. Indicators of compromise (IOCs) are forensic artifacts such as malicious domains, IP addresses, or file hashes that security teams use to detect whether they were also affected by the same campaign.

<details><summary>References</summary>
<ul>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/supply-chain-attack/">What Is a Supply Chain Attack? Types, Examples, and Prevention</a></li>
<li><a href="https://getdarkscout.com/blog/indicators-of-compromise/">What Are Indicators of Compromise ( IOCs )? Complete Guide</a></li>
<li><a href="https://www.cloudflew.com/article/Network_en/666">CI / CD Pipeline Security : Don’t Let Attackers Enter Production...</a></li>

</ul>
</details>

**Discussion**: Sentiment in the Hacker News thread was anxious and increasingly resigned, with one commenter noting that major breaches now seem to surface nearly every week and asking security experts whether this pace is the new normal. Others contributed hands-on value: a Gigasheet engineer shared the IOCs and decoy domains seen during their own incident response, links to earlier related threads and an Aikido write-up on stolen HashiCorp release keys were circulated, and a small-team operator asked for practical playbooks or tooling to audit and harden a standard Kubernetes-hosted web app.

**Tags**: `#security`, `#supply-chain`, `#ci-cd`, `#hashicorp`, `#incident-response`

---

<a id="item-7"></a>
## [EU's Chat Control pushed through backdoor trilogue negotiations](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 8.0/10

A new analysis by Thomas Fazi argues that the EU is trying to revive its Chat Control (CSAM Regulation) proposal — which would require providers to scan private messages, effectively breaking end-to-end encryption — through closed-door trilogue negotiations rather than open legislative debate. The community update confirms that the 7th trilogue ended without agreement, with the European Parliament and Council still far apart and all Parliament groups holding their red lines. If adopted in its blanket form, Chat Control would mandate client-side scanning of every user's messages across messaging platforms in the EU, normalising mass surveillance of private communications and creating a template that other jurisdictions could copy. The outcome directly affects anyone using encrypted messaging apps in Europe, and the closed-door trilogue format limits public scrutiny of a measure with major civil-liberties implications. The key legal ammunition against the proposal comes from the Council's own Legal Service, which concluded in 2023 that detection orders targeting all users of a service would amount to indiscriminate surveillance; the Parliament's 2023 mandate instead permits detection only against a specific subject and only with a judicial order. Since the 7th trilogue ended without agreement, an 8th trilogue is expected, meaning the fight is ongoing rather than settled.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**Background**: Chat Control refers to the EU's draft regulation to prevent and combat child sexual abuse (CSAM), which would oblige platforms to detect illegal material. Because the content is inside end-to-end encrypted apps, effective detection requires client-side scanning — checking messages on the user's device before encryption — which cryptographers and digital-rights groups say cannot be done without creating a general vulnerability. A trilogue is the informal interinstitutional negotiation where the European Commission, Parliament and Council hammer out a final compromise text, often away from public view; once a deal is struck, the text is usually difficult to amend.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Trilogue_meeting">Trilogue meeting - Wikipedia</a></li>
<li><a href="https://www.patrick-breyer.de/en/leaked-eu-council-legal-analysis-eu-chat-control-plans-for-indiscriminately-searching-private-messages-doomed-to-failure/">Leaked EU Council legal analysis: EU chat control plans for...</a></li>
<li><a href="https://blog.mailfence.com/client-side-scanning/">Client-side scanning and EU Chat Control explained ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News are sympathetic to the campaign but divided on whether it can be won: one notes that the 7th trilogue collapsed and urges continued pressure, another asks bluntly which side is actually winning after repeated revival attempts. Several frame the process as a one-way ratchet that only accumulates surveillance powers, and others express exasperation at how regulators can keep reintroducing the same proposal.

**Tags**: `#privacy`, `#EU policy`, `#surveillance`, `#encryption`, `#digital rights`

---

<a id="item-8"></a>
## [NSA Weighs Restrictions on AI Cryptography Research; Google, OpenAI, Anthropic Pause Work](https://t.me/zaihuapd/45649) ⭐️ 8.0/10

Two people familiar with the matter told Reuters that the U.S. National Security Agency is considering restricting AI companies' cryptography research, potentially requiring researchers to hold security clearances and giving the NSA priority access to major findings when AI breaks a cipher. Google, OpenAI and Anthropic have reportedly paused such research at the NSA's request. If implemented, security-clearance requirements would amount to the strictest U.S. restrictions on cryptographic technology since the 1990s, reshaping how frontier AI labs conduct dual-use security research. The move signals that governments now view AI-assisted cryptanalysis as strategically sensitive, which could slow open publication and widen the gap between cleared labs and the broader research community. The reported measures would combine clearance requirements with a right of first review for the NSA over any major AI-driven cipher-breaking result, and OpenAI and Anthropic argued on Saturday that slowing legitimate research will not stop adversaries from reaching similar findings. The reporting comes from Reuters based on two unnamed sources, so the specifics of any formal policy remain unconfirmed.

telegram · zaihuapd · Dec 9, 00:40

**Background**: Cryptography is the mathematics behind encrypting data and verifying identities, and cryptanalysis is the discipline of finding weaknesses in those algorithms — work that AI models are increasingly being applied to. Historically, civilian cryptography research has been published openly and peer reviewed, but governments have long treated strong encryption as a dual-use technology subject to export controls and, in the 1990s, to some of the tightest U.S. restrictions ever imposed. Security clearances would mean that only vetted researchers could see or discuss certain results, pulling a slice of AI security research behind a wall of secrecy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qnulabs.com/blog/ai-cryptanalysis-what-cisos-should-do">AI Cryptanalysis : Why CISOs Need Crypto Agility | QNu Labs</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/measuring-llms-ability-to-perform-cryptanalysis-2026/">AI 's Growing Role in Cryptanalysis : Insights from CryptanalysisBench...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#NSA`, `#security research`, `#regulation`

---

<a id="item-9"></a>
## [EU Designates AWS and Azure as DMA Gatekeepers, Giving Six Months to Comply](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

On December 8, the European Commission formally designated Amazon Web Services and Microsoft Azure as "gatekeepers" under the Digital Markets Act, following a preliminary finding in June that both should be bound by the law, and gave them six months to comply. Amazon called the designation wrong in both fact and law and said it will appeal to the EU courts, while Microsoft argued regulators overlooked the growing strength of Google Cloud and Gemini. This is the first time the EU's platform rulebook has been extended to core cloud infrastructure, meaning two of the world's largest cloud providers now face mandatory obligations on how they bundle software, price migration and treat enterprise customers in Europe. It could reshape the structure of the European cloud market and set a precedent for regulating infrastructure-as-a-service globally, directly affecting European enterprises that depend on AWS and Azure. The Commission justified the designation by calling the two the largest cloud providers in Europe, citing high enterprise dependence and the difficulty of switching to other suppliers. Both companies are contesting the decision, and Amazon has signalled a court challenge; the designation sits alongside a list of seven companies now formally regulated under the DMA, including Alphabet, Apple, Amazon, Microsoft, Meta, ByteDance and Booking.

telegram · zaihuapd · Dec 9, 02:53

**Background**: The Digital Markets Act is the EU's law to make digital markets fairer and more contestable, and it uses objective criteria to identify large platforms — the so-called "gatekeepers" — that provide core platform services to users in the EU; a company's headquarters location does not matter. Once designated, a gatekeeper must comply with a list of do's and don'ts within a set deadline, and the Commission can update obligations and design remedies when it finds systematic infringements. Cloud computing services are among the core platform services covered, which is why AWS and Azure can now be regulated the same way as app stores or messaging platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/index_en">Digital Markets Act</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/about-dma_en">About the Digital Markets Act</a></li>
<li><a href="https://secureprivacy.ai/blog/eu-digital-markets-act-dma">EU Digital Markets Act (DMA): Rules and 2026 Enforcement</a></li>

</ul>
</details>

**Tags**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Azure`, `#tech regulation`

---