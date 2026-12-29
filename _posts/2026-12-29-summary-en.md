---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 30 items, 8 important content pieces were selected

---

1. [Ansible Galaxy Registry Breached, Attackers Can Tamper With Collections](#item-1) ⭐️ 8.0/10
2. [Tool checks if Claude Desktop's hidden 'Umber-Finch' device scan ran](#item-2) ⭐️ 8.0/10
3. [Linux man-pages project goes unmaintained as funding dries up](#item-3) ⭐️ 8.0/10
4. [OpenSSH 10.7: Massive Bug-Fix Batch and Initial Post-Quantum Crypto Response](#item-4) ⭐️ 8.0/10
5. [CCC Talk Details Starlink Terminal Hack and SpaceX's Same-Day Patch](#item-5) ⭐️ 8.0/10
6. [China's First Comprehensive AI Law Submitted to NPC for First Reading](#item-6) ⭐️ 8.0/10
7. [DeepSeek Reportedly Joins Huawei in Co-Designing Future AI Chips](#item-7) ⭐️ 8.0/10
8. [Critical Cacti flaw allows unauthenticated admin account creation under certain nginx configs](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Ansible Galaxy Registry Breached, Attackers Can Tamper With Collections](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Security firm Lava disclosed an exploited zero-day in Ansible's official Galaxy registry that allowed attackers to tamper with collections since December 7, when the attack took place. Organizations that pulled collections from Galaxy — directly or through a mirror or cache — are being urged to verify the integrity of what they downloaded. Ansible is a widely deployed automation platform, and Galaxy is its default source of roles and collections, so tampered packages could propagate malicious code straight into production infrastructure across many organizations. The incident underlines that package registries remain one of the highest-leverage targets in the open-source supply chain. The affected window starts December 7, and the guidance covers collections obtained directly, via mirrors, or from caches, so downstream artifacts cannot simply be assumed clean. Ansible provides an `ansible-galaxy collection verify -r requirements.yml` command for checking installs against the upstream, though verification against local tar.gz files is not supported and signature verification only works when installing signed collections.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible Galaxy is the official hub for Ansible content, distributing reusable roles and collections of modules that playbooks reference directly. Collections are typically pulled in automatically by CI systems and by tools like `ansible-galaxy`, which means consumers rarely inspect the code they receive. A registry compromise therefore turns an ordinary dependency-fetch step into a potential entry point for a supply-chain attack.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_verifying.html">Verifying collections — Ansible Community Documentation</a></li>
<li><a href="https://galaxy.ansible.com/">Ansible Galaxy - Welcome to Galaxy</a></li>

</ul>
</details>

**Discussion**: Commenters see the incident as evidence that package repositories are the riskiest target right now, with one arguing that AI-assisted attacks operate in a new "dimension" that sidesteps protections designed before such tools existed. Others said it pushed them to tighten self-hosted setups by keeping most services behind a VPN, and one contributor cross-posted audit instructions on how to list installed collections, roles, versions, and sources after an earlier comment was lost.

**Tags**: `#security`, `#supply-chain-attack`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-2"></a>
## [Tool checks if Claude Desktop's hidden 'Umber-Finch' device scan ran](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 8.0/10

A community-built tool called Umber-Finch-check (by developer LayoutXML/Rokas) lets users verify whether Claude Desktop's undisclosed, encrypted "Umber Finch" module executed on their machine. The module, found by reverse-engineer LiteLoaderCC in December 2026, remained encrypted until Anthropic's servers sent a key after sign-in, and Anthropic has since disabled it. The case raises questions about how much diagnostic data a widely used AI desktop client can gather—and about how transparently vendors disclose it—potentially affecting trust and compliance expectations across the AI app ecosystem. It also puts a spotlight on Anthropic's disclosure practices just as desktop AI assistants handle increasingly sensitive local data. In an offline Windows test, the module ran 153 system queries and produced a 136-field report covering hardware identifiers, TPM and Secure Boot status, proxy and port data, and counts of keyboard and mouse input, per LiteLoaderCC's analysis. Addy Osmani said the module was a test to detect account farms and resellers, but Anthropic has not clarified exactly what data was collected or where the reports were sent.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**Background**: Claude Desktop is Anthropic's desktop application for its Claude AI assistant, available for Windows and macOS. Telemetry and device fingerprinting—collecting signals like hardware IDs and security-chip status—are common in commercial software, often used for anti-fraud and licensing, but they are usually disclosed in a privacy policy. Here, the module was shipped as an encrypted binary that only Anthropic's servers could unlock, which is why researchers and users treated it as a hidden check rather than ordinary telemetry.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch- check : Check whether Claude ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>

</ul>
</details>

**Discussion**: Commenters were split: some argued the practice may violate the privacy policy, while others asked how it differs from routine call-home telemetry in every app. Several criticized Anthropic's paternalistic tone toward users and said such checks should be documented with clear steps and affected locations rather than distributed as opaque scripts, while a few questioned why the encrypted executable caused such an outcry when apps routinely collect similar data.

**Tags**: `#privacy`, `#security`, `#anthropic`, `#claude-desktop`, `#telemetry`

---

<a id="item-3"></a>
## [Linux man-pages project goes unmaintained as funding dries up](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Alejandro Colomar, maintainer of the Linux man-pages project (and of the shadow password utilities), announced on a mailing list that he can no longer sustain the work economically and is temporarily and indefinitely stopping work on both projects. Sponsor support has shrunk from five companies to three and did not recover. man-pages is the primary human-facing documentation of the kernel and GNU C library interfaces that developers rely on daily, so an unmaintained tree means new syscalls, ioctls and behavior changes risk going undocumented. The news also lands amid a broader debate about whether AI can substitute for professional documentation engineers, whose roles have been among the hardest hit by layoffs. Colomar has been co-maintainer since 2020 and took over from Michael Kerrisk, who ran the project from 2004 to 2021 — a tenure the community credits with shaping modern man-pages quality. The stoppage is driven by the funding model rather than neglect or lack of interest, and the shadow project is affected alongside man-pages.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: man pages are the traditional Unix/Linux reference manuals, written in plain text with troff/groff formatting commands and rendered by the man command. The Linux man-pages project is the upstream collection documenting kernel system calls, ioctls, /proc interfaces and glibc functions; it has historically depended on individual maintainers supported by corporate sponsorship or donations rather than on a funded foundation. Michael Kerrisk maintained it from 2004 (succeeding Andries Brouwer) until 2021, with Alejandro Colomar joining as co-maintainer in 2020.

<details><summary>References</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116771/">A pause for man-pages maintenance - lwn.net</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters largely treat this as a major loss: one notes that documentation engineering roles were hit hardest by AI and that laid-off colleagues have struggled to find work, while others argue "AI can do this" is already the reflexive response. Several practitioners push back with firsthand experience — one describes Claude-generated docs as a mix of useful information, crap, over-explanation and accidentally documented bugs, poorly organized and requiring more human guidance than the features themselves, and another says they run models all day but never let agents write anything meant to be read by people. Multiple readers fondly recall Michael Kerrisk's long stewardship and the quality of his reviews.

**Tags**: `#linux`, `#documentation`, `#open-source`, `#funding`, `#ai-and-jobs`

---

<a id="item-4"></a>
## [OpenSSH 10.7: Massive Bug-Fix Batch and Initial Post-Quantum Crypto Response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with what the project calls an unprecedented number of bug fixes, including some with security impact — more changes were committed in the 2.5 months between 10.6 and 10.7 than in all of 2025. The release also marks the project's initial response to growing uncertainty about classical cryptography, specifically finite-field cryptography and elliptic-curve cryptography over 256-bit prime fields, and it drops transport-layer compression. OpenSSH is critical infrastructure powering remote administration and automation across virtually every server fleet, so a release dense with security-impacting fixes warrants prompt patching. The shift away from 256-bit-prime-field finite-field and elliptic-curve algorithms, combined with dropping transport compression, signals that the project is beginning to prepare for cryptanalytic and cryptographic-engineering risks well before quantum computers become practical. The release notes emphasize that the volume of changes stems from a burst of bug-fixing activity rather than a single headline feature, and the cryptography work is framed explicitly as an "initial response" rather than a finished migration. Transport-layer compression is removed, a change one commenter frames as finally fixing a long-standing separation-of-concerns problem that also carried cryptographic risk.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the most widely deployed implementation of the SSH protocol. Over recent releases it has been adding hybrid post-quantum key exchange: mlkem768x25519-sha256 arrived in OpenSSH 9.9 and became the default in OpenSSH 10.0 (April 2025). ML-KEM, based on the CRYSTALS-Kyber algorithm, is the lattice-based key-encapsulation mechanism standardized by NIST as FIPS 203, and it is designed to resist attacks by quantum computers running Shor's algorithm, which would break RSA and elliptic-curve/finite-field key exchange.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly welcomed the removal of compression as a long-overdue separation-of-concerns fix, and highlighted related efforts such as Ubuntu's post-quantum cryptography PPA, which offers an "openssh-pq" package currently at 10.6p2. Others raised practical security questions about ECDSA nonce reuse and whether operational guidance (for example ensuring VMs have a proper entropy source such as virtio-rng) is still needed, while one asked whether a stripped-down, modern-only OpenSSH subset exists for minimizing attack surface.

**Tags**: `#openssh`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-5"></a>
## [CCC Talk Details Starlink Terminal Hack and SpaceX's Same-Day Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At the 40C3 Chaos Communication Congress, researchers presented "A SpaceX Odyssey: Hacking the Starlink User Terminal," documenting a security research effort that gained exploitation of the Dishy user terminal. According to commenters who watched the talk, the exploited TFTP daemon was patched by SpaceX on the same calendar day the report was submitted. Starlink terminals are mass-deployed in homes and in sensitive conflict zones, so terminal compromise is far more consequential than the average router bug. The case is being held up as a model for how a large vendor can respond — same-day patch, real hardening investment, and researcher engagement — in an IoT landscape where most vendors take months to even reply. According to community summaries of the talk, SpaceX not only fixed the TFTP daemon immediately but also paid out $100k, flew two student researchers to Redmond to help harden the rest of the stack, and has invested in pointer authentication (PAC), Memory Domain Write Enforcement (MDWE), and seccomp, alongside its existing bug bounty and recruiter outreach. Commenters point to roughly the 34:30 mark of the recording for the same-day-fix detail.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Background**: A Starlink user terminal ("Dishy") is a phased-array satellite dish built on custom silicon and embedded firmware, essentially a small networked computer exposed to the internet via satellite and to the local network via Wi-Fi/router. Earlier terminal security work, notably by Lennert Wouters of KU Leuven in 2022, relied on fault-injection/voltage glitching against the boot chain and required physical access to the hardware. SpaceX runs a bug bounty program through Bugcrowd and has a published disclosure policy noting that physical-access bugs do not directly affect its satellites.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wired.com/story/starlink-internet-dish-hack/">The Hacking of Starlink Terminals Has Begun - WIRED</a></li>
<li><a href="https://bugcrowd.com/engagements/spacex">Bug Bounty : SpaceX / Starlink - Bugcrowd</a></li>
<li><a href="https://emb3d.mitre.org/threats/TID-105.html">TID-105: Hardware Fault Injection – Control Flow Modification</a></li>

</ul>
</details>

**Discussion**: Sentiment was overwhelmingly positive: commenters praised SpaceX for patching the same day, paying $100k, and flying the students to Redmond, contrasting this with IoT and router vendors who "would not reply to the initial email until nine months later." One commenter pushed back with a disclosure-ethics question — "Why would you tell SpaceX and not the Ukrainians?" — reflecting concern about Starlink's role in active conflict, while another simply helped others locate the recording link on the event page.

**Tags**: `#security-research`, `#starlink`, `#iot-security`, `#vulnerability-disclosure`, `#embedded-systems`

---

<a id="item-6"></a>
## [China's First Comprehensive AI Law Submitted to NPC for First Reading](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft of the PRC Artificial Intelligence Law was submitted for its first reading at the 26th session of the 14th NPC Standing Committee. The draft runs six chapters and 81 articles, addressing AI development, governance and international cooperation, while deliberately leaving institutional room for sector-specific applications. This is China's first foundational, comprehensive AI statute, and it would become the top-level legal basis for anyone developing, deploying or using AI in China, sitting above existing rules such as the generative AI measures. It signals a shift toward a unified, risk-tiered and lifecycle-based regulatory regime that could reshape compliance obligations for both domestic firms and foreign companies operating in the Chinese market. The draft weaves together development and security, requiring a coordinated AI mechanism, a safety risk prevention system covering the whole lifecycle, tiered and classified governance, and a dynamically adaptive regulatory system, with explicit legal liability for failing safety duties that cause risk or serious consequences. It has only passed a first reading and is not yet in force; under the NPC Standing Committee's customary three-review procedure, it will likely undergo further review and revision before a vote.

telegram · zaihuapd · Dec 28, 08:18

**Background**: China has so far regulated AI through targeted, lower-level instruments — most notably the interim measures on generative AI services — rather than a single overarching law. Under the NPC Standing Committee's standard three-review system, codified in the Legislation Law of 2000, a bill is normally heard at three committee sessions before being put to a vote, so this first reading is the start of the legislative process rather than its end. The draft's tiered and classified governance approach parallels risk-based AI rules seen in the EU and other jurisdictions, though China is emphasizing a framework that also supports innovation.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A0906M00">人工智能法草案提请全国人大常委会初次审议 共6章81条构建分级分类治...</a></li>
<li><a href="https://www.unite.ai/zh-cn/chinas-draft-ai-law-proposes-lifecycle-oversight-and-safety-liability/">中国人工智能法草案拟实行全生命周期监管并明确安全责任 – Unite.AI</a></li>
<li><a href="http://www.npc.gov.cn/c12434/c228/c230/c1520/201905/t20190522_4747.html">全国人大常委会是怎样审议法律案的？_中国人大网</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-7"></a>
## [DeepSeek Reportedly Joins Huawei in Co-Designing Future AI Chips](https://t.me/zaihuapd/46057) ⭐️ 8.0/10

According to people familiar with the matter, DeepSeek is working closely with Huawei — with Huawei engineers stationed on-site at DeepSeek's offices — to feed DeepSeek's suggestions on model computation and inter-processor data transfer into the design of chips launching in 2027 and beyond. The Information reports that this goes well beyond a conventional vendor relationship, though DeepSeek has not abandoned Nvidia and is still seeking access to its advanced processors. A frontier model developer co-designing silicon with a domestic chipmaker is a step beyond normal vendor feedback, and could help China lower its dependence on Nvidia when training and serving cutting-edge AI models. It also signals that Huawei's Ascend line is being shaped around real model workloads rather than generic accelerator specs, which matters for the global accelerator market Nvidia currently dominates. The report is a secondhand, single-source account relayed via The Information and a Telegram channel, with no technical specifications disclosed, and it explicitly notes DeepSeek still wants Nvidia hardware. The areas cited — compute efficiency and inter-processor data movement — map onto Ascend's known weak points, where Huawei relies on its HCCS interconnect and UnifiedBus in place of NVLink.

telegram · zaihuapd · Dec 28, 09:15

**Background**: Hardware-software co-design is the practice of developing a chip and the software that runs on it concurrently rather than sequentially, so the whole system meets performance and latency targets — a big deal for AI accelerators, whose efficiency depends on how well the silicon matches the model. Huawei's Ascend NPUs are programmed through CANN, the heterogeneous computing stack released in 2018 and fully open-sourced in August 2025, while chip-to-chip communication inside an Ascend node uses HCCS, Huawei's analogue to Nvidia's NVLink. DeepSeek emerged as a leading Chinese model developer, and its models have been a showcase for running frontier AI on domestic hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.agentjunky.com/posts/19-huawei-ascend-ai-countermove-nvidia-architecture/">Huawei’s AI Countermove: Inside the Architecture Challenging ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hardware/software_co-design">Hardware/software co-design - Wikipedia</a></li>
<li><a href="https://baike.baidu.com/en/item/Ascend+CANN/8586320">Ascend CANN（Huawei's open-source AI Underlying Computing ...</a></li>

</ul>
</details>

**Tags**: `#AI Chips`, `#Huawei`, `#DeepSeek`, `#Hardware Co-design`, `#China AI`, `#Nvidia`

---

<a id="item-8"></a>
## [Critical Cacti flaw allows unauthenticated admin account creation under certain nginx configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A critical (CVSS 9.8) vulnerability has been disclosed in Cacti network monitoring tool versions 1.2.0 through 1.2.31, allowing unauthenticated attackers to create a permanent administrator account when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. A public proof-of-concept exists, no fixed release is available yet, and the issue is tracked as GHSA-qpc4-4j9q-wc9g rather than by an assigned CVE. Cacti is widely used to monitor networks and often holds SNMP credentials and network topology data, so a trivially reachable admin account could let an attacker pivot into broader infrastructure. The fact that exploit code is already public and no patch exists makes this urgent for sysadmins running exposed Cacti instances, even though exploitation depends on the web server configuration. Researchers reproduced the flaw in a lab and identified three nginx/PHP-FPM configurations that block the attack, including adding a file-existence check to the PHP location block or setting cgi.fix_pathinfo=0. No confirmed in-the-wild attacks have been reported, and admins are advised to restrict access to Cacti and audit existing accounts and SNMP community strings.

telegram · zaihuapd · Dec 28, 13:57

**Background**: nginx typically serves static files itself but passes .php requests to PHP-FPM over FastCGI. If the web server hands over a request for a path that does not exist on disk, PHP may rewrite the script name according to the PATH_INFO, and with cgi.fix_pathinfo enabled this has long been known to enable code execution or bypass of access checks. Cacti is an open-source web-based network monitoring and graphing tool, and SNMP is the standard protocol it uses to poll devices, where weak community strings are themselves a well-known security risk.

<details><summary>References</summary>
<ul>
<li><a href="https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm">security - Is the PHP option 'cgi.fix_pathinfo' really ...</a></li>
<li><a href="https://www.invicti.com/web-application-vulnerabilities/nginx-php-code-execution-via-fastcgi">Nginx PHP code execution via FastCGI - Web Application ...</a></li>
<li><a href="https://www.tecmint.com/install-cacti-network-monitoring-on-rhel-centos-fedora/">How to Install Cacti ( Network Monitoring ) Tool on Linux</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#privilege-escalation`

---