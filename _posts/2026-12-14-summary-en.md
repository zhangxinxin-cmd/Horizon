---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 32 items, 2 important content pieces were selected

---

1. [Native macOS Boots on OnePlus Pad 2 Pro, Ported With AI Agent Help](#item-1) ⭐️ 8.0/10
2. [Dropbear SSH Timing Leak Lets Attackers Extract ECDSA Private Keys](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Native macOS Boots on OnePlus Pad 2 Pro, Ported With AI Agent Help](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 8.0/10

A GitHub project by developer yzddmr6 documents getting native macOS to boot on a OnePlus Pad 2 Pro, an ARM-based Android tablet, with the port apparently carried out using heavy AI-agent assistance. Notably, the repository's installation instructions are framed as an agent prompt rather than a conventional shell command. Beyond being an impressive low-level engineering feat — running Apple's OS on non-Apple ARM hardware — the project is a bellwether for how AI agents are reshaping systems hacking: an agent can now drive large parts of the bring-up loop. It also raises the possibility that agent prompts become a normal distribution format for complex, hardware-specific install procedures. The project is published as documentation in a GitHub README (with an English version) rather than as a packaged installer, so hardware-specific caveats matter. Commenters note that the OnePlus Pad 2 Pro is hard to buy in the US, and another contributor points to a separate project that gets Linux running on the same tablet.

hackernews · subtlemuffins · Dec 13, 21:00 · [Discussion](https://news.ycombinator.com/item?id=50881180)

**Background**: OS bring-up is the process of getting an operating system to boot and run on hardware it was never designed for, which requires bring-up work on the bootloader, kernel, device tree, and drivers. macOS has been ARM-native since Apple Silicon launched in 2020, which makes the idea of running it on other ARM devices less fantastical, but Apple ships no drivers for third-party tablet SoCs and its boot chain is locked down. AI coding agents are tools that can autonomously edit files, run commands, and iterate on errors, and commenters in this thread were curious exactly how such an agent can test changes on real target hardware during a bring-up.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cultofmac.com/news/apple-intern-worked-on-secret-project-porting-mac-os-x-to-arm">Apple Intern Worked On 'Secret' Project Porting Mac OS X To ARM</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread's 82 comments were broadly admiring but curious: commenters asked what the AI harness for an OS bring-up actually looks like and how an agent can test autonomously on target hardware, and several noted the oddity of a README whose install snippet is an agent prompt instead of a shell command. Others flagged the practical hurdle that the OnePlus Pad 2 Pro is barely purchasable in the US, added that Linux can also run on the tablet, and mused on what cheap, AI-assisted proprietary-software rewrites mean economically.

**Tags**: `#macOS`, `#OS bring-up`, `#ARM/tablet porting`, `#AI agents`, `#hacking/hardware modding`

---

<a id="item-2"></a>
## [Dropbear SSH Timing Leak Lets Attackers Extract ECDSA Private Keys](https://nvd.nist.gov/vuln/detail/cve-2026-146431) ⭐️ 8.0/10

CVE-2026-146431 discloses that Dropbear SSH before version 2026.95 allows remote extraction of private keys, because ECDSA signing in libtomcrypt leaks information through timing. An attacker can make a number of connections and observe timing differences to recover host private keys or user authentication keys. Dropbear is the SSH server inside a huge number of routers, embedded Linux devices, and network appliances that frequently never receive firmware updates, so a remotely exploitable key-extraction flaw leaves long-lived exposure. Because a leaked host key enables server impersonation and man-in-the-middle attacks against anyone connecting to the device, it undermines the trust model of SSH itself rather than just one vendor's product. Exploitation requires a large number of connections and careful timing measurement over the network, which the CVE notes makes recovery possible even remotely; the underlying weakness is non-constant-time ECDSA signing in libtomcrypt. Per the advisory description, both host keys and user authentication keys are at risk, though community analysis suggests the primary practical impact is host impersonation rather than unauthorized shell access, and OpenWrt's stable releases have shipped with ECDSA disabled by default (a related pull request enabling P-384 by default accompanies the package update).

hackernews · cyphar · Dec 14, 00:31 · [Discussion](https://news.ycombinator.com/item?id=50883369)

**Background**: Dropbear, written by Matt Johnston and distributed under an MIT-style license, is a compact SSH-compatible server and client designed as a drop-in replacement for OpenSSH on systems with little memory or processor power, such as wireless routers and embedded Linux devices. In SSH, the server's host key identifies the machine to clients and underpins the trust-on-first-use model, while ECDSA is a signature algorithm whose security depends on the attacker not learning the random nonce used in each signature. If signing time varies with the secret nonce or key material, an attacker collecting enough timing samples can reconstruct the private key, a class of flaw seen before in other libraries (for example CVE-2024-13176 in ECDSA timing).

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dropbear_(software)">Dropbear (software) - Wikipedia</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-146431">CVE-2026-146431 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2024-13176/">CVE-2024-13176: ECDSA Timing Side-Channel Vulnerability</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly substantive and partly reassuring: one noted that OpenWrt has historically shipped with ECDSA disabled by default, and that the accompanying package update PR enables P-384 by default. Others stressed that the leak appears limited to the host key, so worst case is server impersonation rather than unauthorized access, while several pointed to the deeper structural problem of Dropbear running in countless devices that will never get firmware updates and urged against exposing such systems to public networks.

**Tags**: `#security`, `#vulnerability`, `#ssh`, `#cryptography`, `#embedded-systems`

---