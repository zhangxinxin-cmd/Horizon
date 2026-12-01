---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 41 items, 9 important content pieces were selected

---

1. [Anthropic's Lattice Crypto Result Weakens a Theoretical Assumption, Breaks No NIST Standard](#item-1) ⭐️ 8.0/10
2. [Dario Amodei argues for deliberately slowing frontier AI development](#item-2) ⭐️ 8.0/10
3. [Belfort Labs runs Llama 3.1 8B inference fully under homomorphic encryption at 1.7 tokens/sec](#item-3) ⭐️ 8.0/10
4. [Writing a Paper Is No Longer a Reliable Signal of Competence](#item-4) ⭐️ 8.0/10
5. [nvdriver: A Clean-Room, Open-Source Rust Kernel Driver for Nvidia GPUs](#item-5) ⭐️ 8.0/10
6. [CDN77 Engineer Traces Nginx Slowdowns to Hidden cgroup TCP Throttling](#item-6) ⭐️ 8.0/10
7. [NVIDIA Expands Export-Control Compliance, Requiring Device Verification for Non-U.S. Neoclouds](#item-7) ⭐️ 8.0/10
8. [Nvidia halts AI server shipments to four Southeast Asian countries](#item-8) ⭐️ 8.0/10
9. [Tencent Leases 100,000 Advanced AI Chips from Oracle in $7B Overseas Deal](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic's Lattice Crypto Result Weakens a Theoretical Assumption, Breaks No NIST Standard](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic researchers released four theoretical papers on lattice cryptography, one of which presents a quantum algorithm that solves structured (module) lattice problems — the setting behind ML-KEM and ML-DSA parameter families — in quasi-polynomial rather than exponential time as n grows at fixed rank k. The Cryptography Incident Review Group (CIRG) published an initial assessment concluding that this falsifies a foundational hardness assumption but does not break any practical NIST security target or affect unstructured lattice schemes. Structured lattices underpin the two most widely deployed post-quantum standards, so any change in their assumed asymptotic quantum hardness is significant for how the field reasons about long-term security margins. The result is theoretically important precisely because it is not a practical break: it shows that a belief treated as settled was wrong, while leaving deployed and standardized schemes intact. The attack is a so-called galactic algorithm: the reported cost exceeds roughly 2^1000 operations, vastly worse than the ~2^128 classical effort benchmarked by AES-128, and it also requires a cryptographically relevant quantum computer that does not yet exist. Anthropic reportedly found no improvement in classical attacks on mainstream lattices of either flavor, nor in quantum attacks on unstructured lattices, and other results in the report actually strengthen the theoretical case for unstructured-lattice cryptography.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**Background**: Post-quantum cryptography replaces RSA and elliptic-curve schemes, which a sufficiently large quantum computer could break, with problems believed hard for quantum machines. Lattice-based constructions are the leading family: ML-KEM (formerly CRYSTALS-Kyber, standardized as FIPS 203 in 2024) and ML-DSA (formerly CRYSTALS-Dilithium, FIPS 204) both rely on module-lattice problems such as Module-LWE, which are 'structured' because they add algebraic structure to gain efficiency. Unstructured lattices lack that extra structure, which is why security arguments often treat the two flavors separately.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://www.digicert.com/insights/post-quantum-cryptography/dilithium">ML - DSA | Post-Quantum Cryptography | DigiCert Insights</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News broadly contextualized the result as a 'galactic algorithm' aimed at a hypothetical, much larger version of some preferred PQC schemes, stressing that no cryptographically relevant quantum computer exists and that unaffected alternatives remain available. Several noted that no NIST security target is broken even theoretically, since costs above 2^1000 dwarf a 2^128 classical benchmark, while still acknowledging the significance of an asymptotic assumption being overturned.

**Tags**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#security research`

---

<a id="item-2"></a>
## [Dario Amodei argues for deliberately slowing frontier AI development](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Dario Amodei, co-founder and CEO of Anthropic, published a follow-up essay titled "We Must Pace the Frontier, Part 2," arguing that the pace of frontier AI development should be deliberately slowed rather than pushed forward as fast as possible. The post quickly became a large Hacker News thread with roughly 1,000 comments, most of them skeptical. Because Amodei runs one of the small number of labs actually training frontier models, his argument carries unusual weight in the AI-governance debate and lands while policymakers are actively discussing slowing or pausing model releases. If leading labs genuinely slowed down, it would reshape competition between US frontier labs, Chinese labs, and open-weight developers — and anyone building products on top of their APIs. The piece is explicitly a second part, framed as a continuation of an earlier essay rather than a standalone statement, and the post links to a CNN report about Anthropic pausing AI models over safety concerns — a link whose date and details appear unverified, so readers should treat it cautiously. Critics in the thread note that previous announced pauses or pacing commitments have been followed shortly afterward by new model releases.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**Background**: Dario Amodei is co-founder and CEO of Anthropic, the AI lab behind the Claude model family and one of the leading US developers of "frontier models" — the most capable systems at the leading edge of capability, trained with the largest compute budgets. "Pacing the frontier" refers to the idea of coordinating how fast capability advances rather than letting labs race unilaterally, a proposal that sits alongside other voluntary safety-commitment efforts in the industry. The discussion took place on Hacker News, a widely read technical forum where AI safety and AI industry topics regularly draw long, expert-heavy threads.

**Discussion**: Sentiment is broadly skeptical. Commenters say existential-risk framings feel like a bad sci-fi plot and ask for fiction that lays out a plausible chain of events (losvedir), argue that labs below the Anthropic/OpenAI tier and non-US competitors have no reason to agree to slowing (tensor), pointedly ask who is actually setting the pace and absorbing the capex burden if not Google, OpenAI, China, or the US government (CoolestBeans), and predict that an announced pause will be followed by a new model release anyway (kylecazar); one commenter asks why AI can't follow other international sciences toward open cooperation (moffers).

**Tags**: `#ai-safety`, `#ai-governance`, `#frontier-models`, `#ai-industry`, `#existential-risk`

---

<a id="item-3"></a>
## [Belfort Labs runs Llama 3.1 8B inference fully under homomorphic encryption at 1.7 tokens/sec](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs released Bel-0 on November 30, 2026, a public research preview that runs Meta's Llama 3.1 8B Instruct entirely on encrypted data using fully homomorphic encryption (FHE). The company reports roughly 1.7 tokens per second of generation and about 4.8 seconds to the first token, with the host never seeing plaintext prompts, activations, or outputs. Running a production-grade 8B LLM end-to-end under FHE is a notable milestone for privacy-preserving AI, because it means a model host can process sensitive inputs such as source code or contracts without ever decrypting them. It also sets a concrete performance baseline that future FHE inference work, and competing approaches like confidential computing, will be measured against. The reported figures place Bel-0 firmly in research-preview territory: 1.7 tokens/sec is orders of magnitude slower than plaintext inference on the same model, and the setup still leaks metadata such as message length even though content stays encrypted. The demonstration targets dense Llama 3.1 8B, leaving open how well FHE scales to much larger mixture-of-experts architectures.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**Background**: Fully homomorphic encryption is a cryptographic technique, first proposed in the late 1970s and only made practical in the 2009-onward era, that lets a server compute directly on ciphertext without decrypting it. Because every operation adds cryptographic noise that must periodically be removed via bootstrapping, FHE carries a heavy compute and memory overhead, which is why encrypted LLM inference is so much slower than normal inference. An alternative is confidential computing, which keeps data in hardware-isolated enclaves and runs at near-native speed but requires trusting the hardware vendor and a solid remote-attestation trail.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026">Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...</a></li>
<li><a href="https://cloudsecurityalliance.org/blog/2024/08/22/understanding-the-differences-between-fully-homomorphic-encryption-and-confidential-computing">Fully Homomorphic Encryption vs Confidential Computing | CSA</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were cautiously positive but tempered their expectations: some expected better performance, and several doubted FHE can scale efficiently to large MoE models. Others argued confidential computing offers comparable confidentiality at far lower cost if providers publish proper attestation, and one commenter warned that leaking message length alone can let a malicious provider infer information about the content.

**Tags**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#FHE`, `#confidential computing`

---

<a id="item-4"></a>
## [Writing a Paper Is No Longer a Reliable Signal of Competence](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

In a blog post published on November 30, 2026, Daniel Lemire argues that writing a paper no longer functions as a trustworthy signal of research competence now that LLMs can generate fluent academic prose on demand. The argument drew heavy discussion on Hacker News (234 points, 212 comments), where peer reviewers and industry engineers reported the same erosion in conference submissions and corporate design documents. If polished writing no longer distinguishes capable researchers and engineers from those who merely prompted a model, then hiring, admissions, peer review, and promotion decisions must shift toward evaluating verifiable substance such as reproducibility, code artifacts, and live technical questioning. This affects anyone in academia or software engineering whose credentials rest on written output. One commenter who has reviewed CS papers for about a decade and is serving on two top-conference program committees this year reports that across roughly 30 submissions, typos and grammar mistakes have nearly vanished while a large share of papers became "essentially incomprehensible" — polished surface over incoherent reasoning. The post also implicitly challenges AI-text detectors, which are known to be unreliable and frequently flag human writing as machine-generated.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**Background**: Signaling theory, formalized by economist Michael Spence, explains how people convey unobservable qualities through costly, hard-to-fake signals — a university degree or a published paper is valuable precisely because not everyone can produce one. Academic peer review is the long-standing mechanism in which anonymous experts in the same field assess a manuscript's validity, originality, and clarity before publication, and it has always relied on the assumption that writing quality correlates with research quality. LLMs break that assumption by making competent-looking prose cheap and instantaneous to produce.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Signalling_(economics)">Signalling ( economics ) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Peer_review">Peer review - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The thread is broadly sympathetic to the thesis but splits on what should replace the old signal: a seasoned reviewer describes polished-but-incomprehensible submissions, and an industry engineer says design documents no longer mark the jump to senior engineer because anyone can generate one that collapses under scrutiny. A PhD candidate argues the thresholds have simply shifted and the answer is better papers rather than more of them, while others counter that writing is itself a way of learning and that the deeper problem is academia's reward system fixating on publication counts rather than the research itself.

**Tags**: `#LLMs`, `#academia`, `#peer-review`, `#software-engineering`, `#AI-impact`

---

<a id="item-5"></a>
## [nvdriver: A Clean-Room, Open-Source Rust Kernel Driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

A project called nvdriver (github.com/QuixiAI/nvdriver) has published a clean-room, open-source Linux kernel driver for Nvidia GPUs written in Rust, meaning it is built from scratch rather than derived from Nvidia's proprietary driver sources. The repository itself offers only a terse description, and the announcement quickly rose to roughly 886 points and 437 comments on Hacker News. Nvidia's Linux support has long been a sore point: the official driver is proprietary (with only kernel modules partially opened since 2022), while the reverse-engineered Nouveau driver historically trails the proprietary one by 30-70% in benchmarks. A memory-safe Rust driver built independently could offer a third path for Linux users, and the intense discussion shows how much pent-up demand exists for open Nvidia support. The project is at a very early stage, and the repository does not clearly spell out which class of GPUs or which parts of the driver stack it targets. Commenters with prior GPU driver experience caution that the real difficulty lies in undocumented hardware behaviors — micro-cache enables, so-called "chicken bits", and one-time register toggles — that are not written down anywhere outside Nvidia and only surface through long chains of operations.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**Background**: Writing a GPU driver from scratch is one of the hardest jobs in systems programming, because GPU vendors publish very little documentation about their hardware's registers and command streams. The existing open-source option for Nvidia on Linux is Nouveau, which works by reverse-engineering the proprietary driver, and Nvidia itself released partially open kernel modules in 2022 under the open-gpu-kernel-modules repository. "Clean-room" design is a legal technique where a team recreates a design by reverse engineering without copying the original code, and Rust for Linux has been an upstream kernel feature since Linux 6.1, offering memory safety for driver code.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Clean-room_design">Clean-room design - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nouveau_(software)">nouveau (software) - Wikipedia</a></li>
<li><a href="https://rust-for-linux.com/">Adding support for the Rust language to the Linux kernel</a></li>
<li><a href="https://www.phoronix.com/news/Nouveau-Starts-Envy-Turing">Nouveau Developers Begin Reverse - Engineering NVIDIA ... - Phoronix</a></li>

</ul>
</details>

**Discussion**: Sentiment is a mix of admiration and skepticism: a former ATI driver developer questions feasibility given the undocumented register-level details, while a GV100 owner is thrilled at the prospect of better support for their 8-card system. Others discuss whether frontier LLMs are well suited to this kind of "hill-climbing" work with a measurable parity target, and several commenters debate clean-room legality and ask how this differs from Nvidia's own open kernel modules.

**Tags**: `#rust`, `#linux-kernel`, `#gpu-drivers`, `#nvidia`, `#reverse-engineering`

---

<a id="item-6"></a>
## [CDN77 Engineer Traces Nginx Slowdowns to Hidden cgroup TCP Throttling](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A CDN77 engineer published a deep-dive debugging write-up showing that the Linux kernel's tcp_under_memory_pressure() check also consults the socket's memory cgroup, and that a reclaim shortfall over a tiny ~2MB scan window (freeing less than roughly 40% of scanned pages) flags the whole cgroup as under pressure, shrinking the receive window of every socket in it for one second. The team reported the issue upstream and contributed a counter to the kernel that landed in Linux 6.19, so the previously invisible throttling can now be observed. This is a cross-layer forensic case showing how a kernel heuristic can silently degrade application throughput on cache-heavy servers with hundreds of gigabytes of free RAM, while standard SNMP/TCP counters stay at zero — a scenario that affects CDN, web-hosting and任何高并发 Nginx 部署. It also gives operators a concrete mitigation and pushes the kernel community to reconsider a pressure formula that ignores actual free memory. The trigger is a per-cgroup ratio computed from a very small (~2MB) reclaim scan window rather than from global memory availability, so a mostly-cache workload can trip it continuously; the default boot parameter cgroup.memory=nosocket stops socket memory from being counted toward the cgroup limit (usually negligible) and sidesteps the throttling. Because the effect never surfaced in conventional TCP statistics, the newly added kernel counter was essential to confirming the root cause.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**Background**: cgroups are a Linux kernel feature that limits, accounts for and isolates resource usage (CPU, memory, I/O) for groups of processes; systemd places each service such as nginx into its own cgroup and enables the memory controller by default on most distributions. The kernel uses memory-reclaim pressure signals to decide when to throttle TCP sockets, a mechanism originally intended to protect the system when memory is genuinely scarce. Here the per-cgroup check misfires because its formula only looks at how many pages reclaim scanned and freed, not at how much memory the machine actually has free.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel - cdn77.com</a></li>
<li><a href="https://news.ycombinator.com/item?id=50699391">Uncovering Hidden TCP Throttling in the Linux Kernel | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cgroups">cgroups - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were enthusiastic, praising the rare cross-layer network debugging write-up and noting small details such as systemd's default per-service cgroups. One commenter highlighted the practical workaround cgroup.memory=nosocket, while another sharply questioned why the kernel's pressure heuristic ignores actual free memory, calling it absurd to limit TCP socket memory on a cgroup with terabytes available; others noted how many impactful TODOs likely remain in the kernel.

**Tags**: `#linux-kernel`, `#tcp`, `#networking`, `#debugging`, `#cgroups`

---

<a id="item-7"></a>
## [NVIDIA Expands Export-Control Compliance, Requiring Device Verification for Non-U.S. Neoclouds](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 8.0/10

NVIDIA announced an expanded national security and export-control compliance program that will require non-U.S. neocloud providers to use its Fleet Intelligence tool to verify GPU device identity and location, in support of U.S. Bureau of Industry and Security (BIS) audits. The tool now covers more than 100,000 data-center GPUs, and NVIDIA will continue conducting on-site post-shipment checks at customer sites. This effectively turns NVIDIA into an enforcement arm for U.S. export controls, embedding location-tracking and identity verification directly into the global AI supply chain. Non-U.S. GPU cloud providers — a fast-growing segment of AI infrastructure — will now face compliance obligations that could reshape how and where they deploy NVIDIA hardware. The program targets smuggling and illicit diversion of NVIDIA technology, and the company is also creating senior roles — a chief compliance officer and a vice president of global intelligence and national security — with the chief security officer reporting directly to the CEO. On-site post-shipment inspections add a physical layer of verification beyond the software-based Fleet Intelligence checks.

telegram · zaihuapd · Dec 1, 01:30

**Background**: Neoclouds are specialized cloud providers, such as CoreWeave and Nebius, that rent out GPU capacity for AI workloads rather than offering general-purpose cloud services; roughly 200 companies operate in the space worldwide. U.S. export controls on advanced AI chips, administered by BIS under the Export Administration Regulations (EAR), restrict where and to whom such hardware can be sold and re-exported. Fleet Intelligence is NVIDIA's data-center GPU management tool that monitors device status, operating conditions, and hardware information, and it is now being repurposed as a compliance-verification mechanism.

<details><summary>References</summary>
<ul>
<li><a href="https://news.mydrivers.com/1/1169/1169846.htm">英伟达出手！强制海外客户部署GPU定位 工 具 ：10万颗芯片已纳入监控</a></li>
<li><a href="https://baike.baidu.com/item/Neocloud/68695659">Neocloud（一类专注于提供GPU租赁服务的新型云服务商）_百度百科</a></li>
<li><a href="https://www.cisco.com/site/cn/zh/learn/topics/computing/what-is-neocloud.html">什么是 Neocloud? - Cisco</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#export controls`, `#AI infrastructure`, `#cloud computing`, `#compliance`

---

<a id="item-8"></a>
## [Nvidia halts AI server shipments to four Southeast Asian countries](https://t.me/zaihuapd/45481) ⭐️ 8.0/10

Nvidia has reportedly told major manufacturing partners to pause shipments of AI servers to Malaysia, Singapore, Thailand and Indonesia. Dell and Supermicro — which assemble Nvidia chips into complete systems — have notified buyers in those four countries that their orders cannot leave the factory, with three sources saying the freeze is tied to a new round of U.S. export controls and it remains unclear whether it is temporary. The four countries have served as transshipment hubs through which Chinese AI companies obtain Nvidia's most advanced processors, which cannot be sold directly to mainland China, so closing this route could squeeze Chinese AI labs' compute access. It also signals that U.S. export controls are expanding from chip-level restrictions toward the finished-server and cloud-service layers, which may reshape supply chains for server makers and regional data centers. The reported freeze affects finished AI servers — systems built by integrators such as Dell and Supermicro around Nvidia GPUs — rather than chips alone, and the report does not specify which Nvidia products are covered or how long the pause will last. Separately, a U.S. Commerce Department rule issued last week requires regional cloud service providers to obtain export licenses within 90 days and to verify that their customers do not include restricted Chinese entities.

telegram · zaihuapd · Dec 1, 08:41

**Background**: AI servers are high-performance systems built to run AI workloads such as large-model training and inference, and they typically pair GPUs — Nvidia's data-center accelerators in most cases — with CPUs, high-bandwidth memory and fast networking. Nvidia designs the chips but relies on partners like Dell and Supermicro to assemble them into rack-scale machines, so a hold placed on those partners can stop deliveries even before any formal rule names the end customer. Because top-tier Nvidia accelerators cannot be shipped directly to mainland China, Chinese buyers have increasingly routed purchases through third countries, making Southeast Asian hubs a focal point for U.S. enforcement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cisco.com/site/us/en/learn/topics/artificial-intelligence/what-is-an-ai-server.html">What is an AI server? - Cisco</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nvidia">Nvidia - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#AI servers`, `#Southeast Asia`, `#US-China tech`

---

<a id="item-9"></a>
## [Tencent Leases 100,000 Advanced AI Chips from Oracle in $7B Overseas Deal](https://t.me/zaihuapd/45482) ⭐️ 8.0/10

Tencent signed a roughly $7 billion, five-year lease with Oracle for about 100,000 advanced AI chips, to be housed in multiple Southeast Asian data centers — the largest overseas leasing deal in Tencent's history. About 30% of the payment reportedly must be prepaid, and the compute is intended to accelerate Tencent's AI model and agent-tool development. The deal shows how Chinese tech giants can keep scaling frontier AI training despite US export controls by renting compute abroad rather than buying chips, since the rules bar direct purchases but not overseas leasing. It also signals a new class of multi-billion-dollar demand for hyperscale GPU capacity, reshaping cloud and data-center economics in Southeast Asia and beyond. The chips involved are the kind of advanced accelerators that Chinese firms cannot buy directly, and the arrangement reportedly requires roughly 30% of the total payment upfront, meaning a substantial cash commitment before any compute is delivered. The lease spans multiple Southeast Asian data centers over five years, leaving Tencent dependent on cross-border data links and on Oracle's ability to secure capacity.

telegram · zaihuapd · Dec 1, 09:18

**Background**: US export controls, tightened repeatedly since 2022, prevent Chinese companies from buying top Nvidia accelerators such as the H100, H200 and Grace Blackwell systems without a US license, pushing Chinese firms to stockpile, smuggle, or rent compute abroad. Oracle operates a fast-growing cloud infrastructure business (OCI) that rents GPU capacity by the hour, making it a natural counterparty for firms seeking capacity outside restricted markets. Tencent, best known for WeChat and gaming, has been racing to build competitive large language models and AI agent tools.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/graphics/2025-china-data-centers-nvidia-chips/">China Wants to Use 115,000 Banned Nvidia Chips to Fulfil Its AI...</a></li>
<li><a href="https://fastgpu.co/vs/lambdalabs-vs-oci">Lambda vs Oracle Cloud : GPU prices, billing and egress... | FastGPU</a></li>
<li><a href="https://www.tweaktown.com/news/106623/nvidia-gb200-ai-servers-smuggled-into-china-despite-their-two-ton-weight/index.html">NVIDIA GB200 AI servers smuggled into China , despite their two-ton...</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#export controls`, `#Tencent`, `#Oracle`, `#GPU compute`

---