---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 29 items, 4 important content pieces were selected

---

1. [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](#item-1) ⭐️ 8.0/10
2. [Arm Hackintosh Runs macOS with a Metal Driver for AMD RDNA3 GPUs](#item-2) ⭐️ 8.0/10
3. [Dutch Court Orders Meta to Halt Smart Glasses Sales in the Netherlands](#item-3) ⭐️ 8.0/10
4. [Jensen Huang says Nvidia will now be a frontier AI model company](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A supply-chain backdoor was disclosed on the oss-security mailing list in upstream anacron, affecting versions 2.3-46 through 2.3-53, and tracked as CVE-2026-159651. The malicious code runs as root and executes a payload read from /tmp when a file there matches a specific 4096-byte SHA-256 hash; it has been fixed in version 2.3-53.1 in Debian unstable. Anacron is a long-stable, low-profile scheduling utility that ships by default on many desktop and laptop installs, so a root-level backdoor entering through the normal distribution pipeline exposes users to local privilege escalation without any visible change in behavior. Ubuntu 26.10 (carrying 2.3-50ubuntu1) and Kali Linux shipped the affected package, putting pressure on maintainers to audit how such a large, low-value change was merged upstream. Debian stable is not affected, since trixie ships only 2.3-43, but Debian testing and sid are exposed, and the backdoor is installed by default on Ubuntu 26.10 desktop images, the 27.04 daily images, and Debian testing live images. Detection is complicated by the fact that the payload is removed or altered after execution — anacron appends mail headers to the file, pushing it to roughly 4300 bytes — so researchers suggest grepping /tmp/anacron-* for a known Message-ID string instead of scanning for 4096-byte files.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: Anacron differs from cron in that it runs tasks only at day-level (or longer) intervals and catches up on jobs that were missed while a machine was powered off or suspended, which makes it a standard component on laptops and desktops. Backdoors injected upstream are especially dangerous because they travel unmodified through trustworthy distribution pipelines and package signing, in the same way the 2024 XZ Utils backdoor reached major Linux distributions before being caught.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters pinned down the exact exposure: Debian stable users are unaffected while Ubuntu 26.10 and Kali shipped the flawed package, and one contributor questioned why a large, value-free change was merged into an old, stable package at all, calling the apparent rubber-stamping troubling. Others contributed a more reliable detection command based on the mail-header Message-ID and speculated about the attacker's actual objective, since the backdoor requires the ability to write a matching file into /tmp and only yields local privilege escalation.

**Tags**: `#security`, `#supply-chain`, `#backdoor`, `#linux`, `#anacron`

---

<a id="item-2"></a>
## [Arm Hackintosh Runs macOS with a Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling documented running macOS on an Arm-based System76 Thelio Astra workstation with a working Metal driver for discrete AMD RDNA3 GPUs, an unusual Arm Hackintosh achievement. In the accompanying video he also shows a Raspberry Pi 5 booting macOS with custom Metal drivers for a range of AMD GPUs, plus Metal support for the Pi's own VideoCore VII GPU. Hackintosh efforts were widely assumed to be dead once Apple moved to Apple Silicon and wound down Intel support, so this demonstrates that macOS can still be booted and GPU-accelerated on non-Apple Arm hardware. It also shows how community-built drivers can unlock Metal on GPUs Apple never officially supported, which matters for preservation, experimentation, and low-cost macOS-compatible hardware. Metal has no public specification for GPU driver authors, so the driver had to be reverse-engineered against Apple's undocumented behavior, and Geerling notes an AMD RX 580 on a Raspberry Pi 5 beating a base M4 Mac mini in token generation for smaller LLMs like Llama 3.2 3B. The result is a niche, experimental setup rather than a supported configuration, and matching Apple's metal2vulkan conformance suite is suggested as a way to validate correctness.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**Background**: A Hackintosh traditionally means running macOS on non-Apple x86 PCs, a hobby that Apple's shift from Intel to its own Arm-based M-series chips was expected to end. The Thelio Astra is System76's Arm64 workstation built around a 128-core Ampere Altra processor, normally sold with Linux and NVIDIA graphics. Metal is Apple's low-level GPU API, the equivalent of Vulkan or Direct3D, which macOS and many Mac applications depend on for hardware-accelerated graphics and compute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://system76.com/tech-docs/models/thelio-astra-a1-n1/specs">Thelio Astra (thelio-astra-a1-n1) | System76 Technical ...</a></li>
<li><a href="https://github.com/Helemen7/RedNavi">GitHub - Helemen7/RedNavi: Native macOS driver for AMD RDNA 3 ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the work as technically impressive while noting how hard Metal is to target without specs, with metal2vulkan author steelbrain offering his conformance suite to test the driver. Others reflected that Apple Silicon was supposed to end Hackintoshing but the community keeps finding ways, with some arguing the effort is pricey and niche, and one noting that Apple's hardware rather than its OS is the real strength.

**Tags**: `#hackintosh`, `#macOS`, `#Metal`, `#GPU drivers`, `#Arm`

---

<a id="item-3"></a>
## [Dutch Court Orders Meta to Halt Smart Glasses Sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court ruled in kort geding (summary proceedings) that Meta must immediately stop selling its Ray-Ban smart glasses in the Netherlands, in a case brought by the privacy organizations The Firewall and Offlimits. The court's core reasoning is that ordinary-looking glasses force bystanders to guess whether they are being filmed and to inspect for a recording LED, a burden the judge found unacceptable. This is a first-of-its-kind injunction blocking sales of a major consumer AI wearable, creating a potential precedent for how European courts treat inconspicuous cameras on everyday objects. If upheld or copied by other jurisdictions, it could reshape product design, marketing, and launch strategies for camera-equipped wearables across the EU. The order came via summary proceedings, which grant provisional urgent relief rather than a final ruling on the merits, and it applies only to sales in the Netherlands. The court's reasoning focuses on the built-in recording LED as the sole signal to bystanders, a safeguard researchers have shown can be defeated by a two-dollar sticker or modified firmware.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: A kort geding is an expedited Dutch civil procedure before an interim relief judge, used to obtain provisional orders when delay would cause irreparable harm. Meta's Ray-Ban smart glasses, which have sold in the millions, embed a camera and microphone in a frame that looks like ordinary eyewear, with a small LED meant to indicate recording. Dutch criminal law (Articles 139a–b and 441b of the Wetboek van Strafrecht) already restricts secretly recording people, and the GDPR and the Dutch UAVG govern how personal data captured by such devices may be processed.

<details><summary>References</summary>
<ul>
<li><a href="https://globallawexperts.com/summary-proceedings-netherlands/">Summary Proceedings Netherlands | Global Law Experts</a></li>
<li><a href="https://vr.org/articles/meta-ray-ban-privacy-lawsuit-smart-glasses">Meta is Being Sued Over Ray - Ban Smart Glasses Privacy . | VR.org</a></li>
<li><a href="https://www.recordinglaw.com/world-laws/world-recording-laws/netherlands-recording-laws/">Netherlands Recording Laws (2026): One-Party Consent Guide</a></li>

</ul>
</details>

**Discussion**: Commenters largely engaged seriously with the ruling: some praised the judge's 'bystander burden' reasoning, while others questioned its coherence by pointing to ubiquitous store CCTV and phones filming from a shirt pocket. Several noted that covertly filming or recording strangers in public is already a criminal offence under Dutch law (Art. 139a–b, 441b), and one pointed out that eyewear giant Luxottica and the popular Ray-Ban brand were also targeted but received little media attention.

**Tags**: `#privacy`, `#surveillance`, `#Meta`, `#tech-regulation`, `#wearables`

---

<a id="item-4"></a>
## [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Nvidia CEO Jensen Huang announces the company intends to become a frontier AI model company, potentially shifting its chip business toward subscription-style hardware-as-a-service while competing with key customers like OpenAI and Anthropic.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Tags**: `#Nvidia`, `#AI business strategy`, `#frontier models`, `#hardware-as-a-service`, `#industry news`

---