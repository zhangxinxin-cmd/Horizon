---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 4 important content pieces were selected

---

1. [Google Finds Backdoor in Debian's anacron Package Enabling Root Code Execution](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0: 1,055 commits, broad new model and multimodal support](#item-2) ⭐️ 8.0/10
3. [NixOS User Finds Backdoor Disguised as a Nix Update Service](#item-3) ⭐️ 8.0/10
4. [全球首款侵入式脑机接口医疗器械获批上市  国家药监局近日批准博睿康医疗科技（上海）有限公司“植入式脑机接口手部运动功能代偿系统”创新产品注册申请，标志着国际首个](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Google Finds Backdoor in Debian's anacron Package Enabling Root Code Execution](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google's security team reported via the oss-security mailing list on December 24 that a backdoor was planted in Debian's anacron package, affecting versions 2.3-46 through 2.3-53, and that it allows an attacker to execute a 4 KB payload with root privileges. The team says the backdoor has been present since December 2025, hidden inside what appeared to be an error-handling fix, and that it was reported to Debian on December 23 after being validated locally. anacron is a long-standing utility shipped in many Debian and Ubuntu installations and is run by root, so a compromised version turns an audited, low-attention package into a reliable privilege-escalation path across Linux server fleets. This is a confirmed supply-chain compromise of the kind security observers compare to the xz-utils incident, and anyone running an affected version needs to treat the host as potentially compromised rather than merely outdated. The payload's contents are unknown and are suspected to be a stager designed to fetch or load further code, and it is reportedly triggered only for a payload matching a specific SHA256 hash, which makes it hard to detect by accident. The issue is tracked as CVE-2026-159651, and Debian has released version 2.3-53.1 to roll back the malicious change; administrators can check the installed package version and inspect file characteristics to identify affected hosts.

telegram · zaihuapd · Dec 25, 04:40

**Background**: anacron is a small Linux utility that runs scheduled jobs listed in /etc/anacrontab on machines that are not reliably powered on, filling the gap left when cron misses a task because the system was down. Because those jobs typically include system maintenance tasks, anacron runs as root, which makes any code inside it extremely powerful. Debian packages are maintained by volunteers and distributed through the project's archive, so a malicious change that looks like a routine bug fix can slip in unnoticed unless someone audits the diff — a concern heightened by the 2024 xz-utils backdoor, where a similar plausible-looking change hid malicious code.

<details><summary>References</summary>
<ul>
<li><a href="https://dritestudio.co.th/zh/article/debian-ubuntu-anacron-backdoor-2-3-46-2-3-53-guide">Debian/Ubuntu anacron 后门(2.3-46至2.3-53)：排查与应急指南 | Drit...</a></li>
<li><a href="https://blog.csdn.net/Co5mossr/article/details/173054864">报错示例里藏暗门！Debian与Ubuntu陷Anacron后门风波CVE-2026-159651...</a></li>
<li><a href="https://www.weibo.com/ttarticle/x/m/geoshow/id/2309405379978337845302?domain=digital">Debian 软件包里的 anacron 后门：一条潜伏 371 天的 root 执行链</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain-attack`, `#debian`, `#linux`, `#vulnerability-disclosure`

---

<a id="item-2"></a>
## [vLLM v0.36.0: 1,055 commits, broad new model and multimodal support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM released v0.36.0 with 1,055 commits from 427 contributors (107 of them new), adding support for models such as Qwen4 MoE across NVIDIA, AMD ROCm and Intel XPU, Molmo3 multimodal, SigLIP2 NaFlex embeddings, Cohere Transcribe 2.0 and Nemotron 3 Nano Omni on CPU. The release also brings native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full-attention layers paired with FP8 for sliding-window layers, a new `--attention-backend CAKE` option, and many speculative decoding additions. vLLM is one of the most widely deployed open-source LLM serving engines, so its release cadence effectively sets the baseline for inference performance across NVIDIA, AMD and Intel accelerators. The KV cache, attention-backend and speculative decoding work in this release directly targets the memory bandwidth and latency bottlenecks that dominate production inference costs. NVIDIA-specific wins include a full specialized decode for GLM-5.3-Flash on Hopper (+11.8–12.0% end-to-end throughput), a grouped CuTeDSL MoE kernel (+4.2%), Humming WNA16 linear kernels replacing per-forward dequantization (1.1–3.4x end-to-end throughput), and a roughly 3x faster exact Triton top-k/top-p sampler. The Rust frontend gains Anthropic-compatible `/v1/messages` and `/v1/responses/render` endpoints plus beam search, the ROCm 10.1 image moves to PyTorch 2.14, and wheels are now tagged `cp311-abi3`.

github · khluu · Dec 25, 10:21

**Background**: vLLM is an open-source LLM inference and serving engine whose core efficiency techniques include a paged KV cache (storing attention keys and values so they are not recomputed) and speculative decoding, in which a small draft model proposes tokens that the target model verifies in parallel. It supports mixture-of-experts (MoE) models and ships separate backends for NVIDIA CUDA, AMD ROCm and Intel XPU hardware. NVFP4 is NVIDIA's 4-bit floating-point quantization format aimed at Blackwell-generation GPUs, and FlashAttention 4 is a newer generation of the FlashAttention kernel family used for fast attention computation.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/nvfp4">NVFP 4 4-Bit Quantization | NVIDIA Developer</a></li>
<li><a href="https://arxiv.org/abs/2611.30027">[2611.30027] Faster than FP8 Without FP4 Hardware: 4-bit KV ...</a></li>
<li><a href="https://github.com/vllm-project/vllm/blob/main/docs/design/attention_backends.md">vllm/docs/design/attention_backends.md at main - GitHub</a></li>

</ul>
</details>

**Tags**: `#vllm`, `#llm-inference`, `#model-serving`, `#kv-cache`, `#multimodal`

---

<a id="item-3"></a>
## [NixOS User Finds Backdoor Disguised as a Nix Update Service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 8.0/10

A user on the official NixOS Discourse forum reported discovering a backdoor on their laptop that was disguised as a Nix update service, prompting a major Hacker News discussion (524 points, 407 comments). The post is a single-user malware discovery rather than a confirmed compromise of official NixOS infrastructure. The incident has become a flashpoint for the wider debate over software supply-chain security, with commenters arguing the real risk lies not in NixOS itself but in ubiquitous install patterns such as piping curl output to sh, untrusted npm and PyPI packages, and statically linked Go binaries that are invisible to distro package managers. It also highlights a practical question for NixOS users: whether the system's strict, hash-verified store model can be used to block execution of binaries that originate outside the Nix store. Commenters noted the offending artifact appears to be a statically linked Go binary that could infect any Linux distribution equally well, so there is no evidence the attack targeted official Nix channels specifically; one suggested origin is a dubious agent proxy or a malicious npm/PyPI package. A frequently raised defensive idea was configuring the system to disallow execution of anything not coming from the Nix store, with narrow exceptions.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**Background**: NixOS is a Linux distribution built around the Nix package manager, which uses a functional language for declarative configuration and installs software into a content-addressed /nix/store, enabling reproducible builds, atomic upgrades and reliable rollbacks. System updates are typically automated through a systemd-based update service and timer (nixos-upgrade.timer) that runs Nix's upgrade commands on a schedule, which is the legitimate concept the reported backdoor was imitating. Because Nix only verifies artifacts it fetched itself, software installed by other means — a shell script, a language package manager, or a manually downloaded binary — sits outside that trust boundary.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS - Wikipedia</a></li>
<li><a href="https://wiki.nixos.org/wiki/Automatic_system_upgrades">Automatic system upgrades - Official NixOS Wiki</a></li>
<li><a href="https://nixos.org/community/">Community | Nix & NixOS</a></li>

</ul>
</details>

**Discussion**: The dominant sentiment was that this is not a NixOS-specific problem: commenters repeatedly asked whether anyone had actually shown the backdoor targets official Nix channels, and argued a statically linked Go binary or a malicious npm/PyPI package could compromise any distro. Several blamed the normalization of curl-pipe-to-sh installers and vendor-hosted scripts, one pointing specifically to a dubious agent proxy as a possible vector, while others recommended only installing trusted software and inspecting or cloning suspicious projects even if they have large GitHub star counts.

**Tags**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware`

---

<a id="item-4"></a>
## [全球首款侵入式脑机接口医疗器械获批上市  国家药监局近日批准博睿康医疗科技（上海）有限公司“植入式脑机接口手部运动功能代偿系统”创新产品注册申请，标志着国际首个](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

China's NMPA approved Boruikang Medical's implantable BCI hand-motor compensation system, marking the first globally approved invasive brain-computer interface medical device entering clinical application.

telegram · zaihuapd · Dec 25, 07:55

**Tags**: `#brain-computer-interface`, `#neurotechnology`, `#medical-devices`, `#regulatory-approval`, `#china`

---