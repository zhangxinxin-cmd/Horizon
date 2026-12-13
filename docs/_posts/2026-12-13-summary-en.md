---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 23 items, 7 important content pieces were selected

---

1. [OpenAI Preprint Claims abc Conjecture Proof With ~100k-Line Lean Formalization](#item-1) ⭐️ 10.0/10
2. [Casey Handmer's $100 GPU Pipeline Finds Reused Images in Alzheimer's Papers](#item-2) ⭐️ 8.0/10
3. [Hacker News Debates AI Math Proofs After MIT Extended Riemann Hypothesis Page](#item-3) ⭐️ 8.0/10
4. [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and pre-auth DoS](#item-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 Ships Critical Security Fix for orjson Flaws](#item-5) ⭐️ 8.0/10
6. [Japanese CA SECOM issued 1.01 million certificates with predictable serial numbers](#item-6) ⭐️ 8.0/10
7. [OpenAI Releases Flagship Model GPT-6.3 Astra With Native Audio/Video Understanding](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI Preprint Claims abc Conjecture Proof With ~100k-Line Lean Formalization](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI published a preprint dated December 11, 2026 in its openai/math repository claiming a proof of the abc conjecture along with a batch of related results, including the classical and extended Riemann Hypothesis and Schanuel's conjecture, backed by a full Lean formalization. The release comes just days after Levent Alpöge publicly announced that he and a colleague had used Claude to obtain results on several of the same problems (families 383 and 384) from Lean problem statements. The abc conjecture is one of the most consequential open problems in number theory, and a machine-checked proof of it — together with the Riemann Hypothesis — would be a paradigm shift for both number theory and AI-driven automated theorem proving. The fact that two competing labs appear to have reached Riemann Hypothesis results within roughly three weeks signals a sharp acceleration in AI-assisted mathematical discovery. According to community analysis of the repository, the Lean development totals roughly 100k lines excluding mathlib, split into about 27k lines for the abc conjecture and 70k lines for the transcendence material. The paper itself notes that it was written in awareness of Alpöge's December 7 announcement and claims its own approach reveals a remarkable connection between number theory and the Euclidean geometry of tensors, so the independence of the two Riemann Hypothesis proofs is asserted but not yet externally verified.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, posed by Joseph Oesterlé and David Masser in 1985, concerns triples of positive integers with a + b = c and relates them to the product of their distinct prime factors (the radical); it is considered extremely deep because it would imply many other results in number theory. Lean is an interactive theorem prover and dependently typed programming language whose community-maintained library mathlib provides a large body of formalized mathematics. Formalizing a proof in Lean means every step is checked by machine, which is why a ~100k-line development is treated as much stronger evidence than a prose preprint alone.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://leanprover-community.github.io/">Lean community</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by the apparent arrival of two independent Riemann Hypothesis proofs within three weeks, and one noted the batch also includes the Extended Riemann Hypothesis and Schanuel's conjecture. Others questioned why Levent Alpöge pre-announced a solution without releasing results, calling it sloppy and an invitation for competing labs to rush their work out first, while the formalization's scale (~100k lines, excluding mathlib) drew considerable attention.

**Tags**: `#abc-conjecture`, `#automated-theorem-proving`, `#Lean`, `#number-theory`, `#AI-for-math`

---

<a id="item-2"></a>
## [Casey Handmer's $100 GPU Pipeline Finds Reused Images in Alzheimer's Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer built a cheap GPU-based image-matching pipeline that compares every image region in a researcher's papers against every other region from the same author, tolerating cropping, rescaling, rotation, mirroring, recolouring and contrast inversion, and used it to surface re-used image regions across Alzheimer's research papers. The whole analysis ran in a few days on a single GPU for under $100. Publishers already have software for spotting duplicated figures, but it is rarely applied systematically to every submission, so a reproducible pipeline that costs under $100 undermines the argument that screening is prohibitively expensive. Because Alzheimer's research has already been shaken by high-profile image-manipulation allegations, findings like these sharpen questions about journal screening and research-integrity enforcement. The pipeline is author-filtered, matching images only within the same researcher's output, and commenters suggested extending it to an all-vs-all search across the literature. Practical coverage is limited because retracted papers often lose their figure files and many NIH author manuscripts never deposited them, and any match still needs verification by a human expert to rule out false positives.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Image-integrity screening looks for duplicated, spliced or inappropriately adjusted figures, and commercial tools such as ImageTwin and Proofig are already used by some publishers, typically alongside human experts who confirm each flagged case. Alzheimer's disease research, especially work on amyloid-beta oligomers, has drawn intense scrutiny over alleged image manipulation in high-profile papers, feeding a wider debate about retractions and replication. Handmer's contribution is not a new detection concept but a demonstration that a general-purpose GPU image-matching approach can be run cheaply and independently by an outside researcher.

<details><summary>References</summary>
<ul>
<li><a href="https://imagetwin.ai/posts/figure-reuse-detection/">Figure Reuse Detection - Imagetwin</a></li>
<li><a href="https://www.academia.edu/108221173/A_New_Database_and_Protocol_for_Image_Reuse_Detection">(PDF) A New Database and Protocol for Image Reuse Detection</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters focused on the cost figure, asking why journals don't run such a check on every submission if one person can do it in a weekend, and one suggested searching all images against all images rather than filtering by author. Others pushed back on the presentation rather than the method, criticizing the AI-generated prose as a slog and singling out the sentence "Care for the old is literally dimming the future of the young" as disturbing.

**Tags**: `#research-integrity`, `#image-forensics`, `#Alzheimers-research`, `#scientific-publishing`, `#GPU-tooling`

---

<a id="item-3"></a>
## [Hacker News Debates AI Math Proofs After MIT Extended Riemann Hypothesis Page](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

A Hacker News thread (363 points, 187 comments) formed around an MIT-hosted page on the extended Riemann hypothesis by Drew Sutherland, with commenters shifting the conversation toward AI-generated proofs, Lean formal verification, and whether machine-produced mathematics carries the same epistemic value as human proofs. Commenters noted that the discussed Lean summary contains five 'sorry' placeholders, which mark unproven gaps, and one pointed to a recent podcast interview with Andrew about verifying the Anthropic Riemann work across multiple kernels. The thread captures a real inflection point: AI systems are now producing candidate proofs of famous open problems, so the community's trust increasingly hinges on machine-checkable artifacts like Lean proofs rather than on the reputation of the author. How that verification pipeline and shared infrastructure such as Mathlib evolve will determine whether AI-assisted results in number theory are accepted as genuine mathematics. The extended Riemann hypothesis generalizes the classical Riemann hypothesis to Dedekind zeta-functions of arbitrary number fields, asserting that all non-trivial zeros in the critical strip have real part 1/2, and it reduces to the classical hypothesis for K = Q. A key caveat raised in the thread is that a Lean proof containing 'sorry' is formally incomplete: proof assistants accept such files but flag the gaps, so a 'verified' result is only as strong as the absence of these placeholders and the independence of the checking kernels.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The Riemann hypothesis, one of the most famous open problems in mathematics, concerns the location of the zeros of the Riemann zeta function and, if true, tightly constrains the distribution of prime numbers. The extended Riemann hypothesis is one of several generalizations, formulated for Dedekind zeta-functions attached to number fields, while the generalized Riemann hypothesis applies to Dirichlet L-functions. Formal verification means writing a proof in a formal language so that a proof assistant such as Lean, Rocq, or Isabelle can check every logical step mechanically, which is why projects like Mathlib — a large shared library of formalized mathematics — matter for AI-driven proof efforts. In Lean, the keyword 'sorry' lets an author leave an unproved obligation in place, so its presence signals that a proof is not actually complete.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment was curious but skeptical: one commenter compared 'vibe-mathing' to vibe coding and predicted AI math will follow a similar curve from odd, hard-to-read output to polished, human-readable proofs. Others questioned whether machine-generated proofs of long-open theorems deliver the layered understanding that human proofs historically produced, and asked why labs don't pool efforts into a shared foundation such as Mathlib; several commenters flagged the 'sorry' placeholders as disqualifying, while one expressed near-certainty once the result passes verification across multiple kernels.

**Tags**: `#mathematics`, `#number theory`, `#AI-assisted proofs`, `#formal verification`, `#community discussion`

---

<a id="item-4"></a>
## [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and pre-auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany disclosed vulnerabilities in MediaTek's mt_wifi access-point driver that let an attacker join WPA2 and WPA3 networks without the password, recover WPA3 SAE session keys, or trigger a pre-authentication reboot, based on tests on a GL.iNet GL-MT6000 router. MediaTek Wi-Fi chipsets are used in a very large number of consumer routers and OpenWrt devices, so a single unpatched driver flaw can expose many networks to wireless attackers without requiring credentials. The WPA3 SAE key-recovery issue is especially notable because SAE was designed to strengthen WPA3 against offline guessing and session-key compromise. The public disclosure is based on an over-the-air test of one GL.iNet GL-MT6000 router, and the researcher says the firmware versions he checked were all unpatched; the summary does not provide a full list of affected chipsets, firmware versions, or a CVE identifier. The term "SAE key recovery" in the summary refers to recovering WPA3 session keys, not necessarily the plaintext Wi-Fi password, but the exact mechanism and exploit reliability are not detailed in the provided summary.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: MediaTek's mt_wifi is the vendor-supplied Wi-Fi driver used in many of its router and access-point chipsets. WPA2-Personal relies on a pre-shared key handshake, while WPA3-Personal replaces it with SAE (Simultaneous Authentication of Equals), also called the Dragonfly handshake, which is designed to resist offline password-guessing attacks. A pre-authentication vulnerability is exploitable before a client proves knowledge of the network password, meaning anyone within radio range could potentially trigger it.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>
<li><a href="https://www.neoteo.com/en/mediatek-mt-wifi-wpa-bypass-reported-on-one-router">MediaTek mt_wifi WPA bypass reported on one router - NeoTeo</a></li>
<li><a href="https://www.systemdesign.academy/explained/mediatek-wifi-driver-vulnerabilities">MediaTek Wi-Fi driver flaws: WPA3 bypass explained</a></li>

</ul>
</details>

**Discussion**: Commenters described the impact as "brutal" because MediaTek SoCs are ubiquitous in routers and popular with OpenWrt, and several drew parallels to a similar Broadcom Wi-Fi stack flaw that reportedly received no CVE. Others recalled historical WPS authentication bypasses that worked even when WPS was disabled, and one user reported that SSH on their GL.iNet MT-6000 was exposed to the internet by default.

**Tags**: `#security`, `#wifi`, `#vulnerability-disclosure`, `#mediatek`, `#routers`

---

<a id="item-5"></a>
## [Home Assistant 2026.12.2 Ships Critical Security Fix for orjson Flaws](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

On December 11, 2026, Home Assistant released version 2026.12.2 as an urgent security update addressing critical vulnerabilities in the orjson JSON library, which security researchers at Trail of Bits and OpenAI independently disclosed on December 10, 2026. The project says there is no evidence that the flaws were exploited in any Home Assistant instance, but urged all users to update immediately. Home Assistant is one of the most widely deployed self-hosted automation platforms, and many instances are reachable from the internet through remote-access features, so a remotely triggerable code-execution path in a core dependency is a serious exposure for hobbyist and small-business users alike. The case also highlights the supply-chain risk of depending on a fast-moving native library whose maintainer has not yet shipped a fix. According to Trail of Bits, the orjson flaws allow arbitrary code execution when serializing untrusted data and let attackers alter what an application reads when parsing untrusted JSON; both Trail of Bits and OpenAI demonstrated code execution in their tests, and the issues remain unpatched upstream in orjson itself. Because no upstream fix exists, Home Assistant had to mitigate inside its own dependency stack, and the release notes stress that remote-access users should update first and then verify their setup.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a popular Python JSON library known for being significantly faster than the standard library and for natively serializing dataclasses, datetimes, UUIDs, and NumPy arrays, which is why performance-sensitive Python projects such as Home Assistant adopted it. JSON parsing and serialization libraries are unusually security-sensitive because they sit directly on the boundary between untrusted input and application logic, so a bug there can turn a simple API call into remote code execution. Home Assistant is an open-source home automation platform typically run on a Raspberry Pi, mini PC, or in Docker, and it maintains a curated set of pinned Python dependencies that it ships in each release.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/ orjson : Fast, correct Python JSON library supporting...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly split between caution and praise: one user reported losing all device names after upgrading from 2026.9 in a Docker setup with an external config directory, while another called Home Assistant "perhaps the easiest software I know of to upgrade," praising the one-click backup-and-update flow. Others shared links to the underlying orjson bug discussion and to Nabu Casa remote-access news, and one user noted they felt mostly protected because they only reach their instance over WireGuard.

**Tags**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#software updates`

---

<a id="item-6"></a>
## [Japanese CA SECOM issued 1.01 million certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla disclosed on Bugzilla that Japanese certificate authority SECOM Trust Systems generated X.509 certificate serial numbers in part of its issuance environment using the system start-up time as the seed for its random number generator, making roughly 1.01 million serial numbers insufficiently random and reproducible. SECOM replaced the generator and removed the time-based seed on November 5, and as of November 30 about 143,179 of the affected certificates were still valid. Serial numbers are supposed to be unique and unpredictable per issuer, so a weakly seeded generator undermines assumptions that browsers, certificate transparency logs and revocation tooling rely on, and it forces dependent systems to handle potential collisions or forged-looking duplicates. The incident also puts a spotlight on Mozilla's root program oversight and on how quickly a major CA must remediate and reissue at scale. The flaw was found by a third-party researcher and reported by Mozilla on Bugzilla on October 30; SECOM's fix landed November 5, so certificates issued after that date are unaffected. The root cause is a classic predictable-seed weakness (CWE-337) in a pseudo-random number generator, meaning the serial number space was far smaller and enumerable than it should have been rather than cryptographically compromised in the private-key sense.

telegram · zaihuapd · Dec 12, 13:39

**Background**: Publicly trusted certificate authorities issue X.509 certificates, the digital documents that bind a domain name to a cryptographic key and let browsers establish HTTPS connections. Each certificate carries a serial number that must be unique within the issuing CA, and because collision or predictability can enable confusion and mis-issuance attacks, CAs are expected to draw those values from a cryptographically secure random source. Browser root programs such as Mozilla's set these rules and can distrust a CA that violates them, which is why failures of this kind are publicly tracked in Bugzilla and remediated through mass reissuance and revocation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ietf.org/archive/id/draft-bonnell-lamps-chameleon-certs-04.xml">A Mechanism for Encoding Differences in Paired Certificates</a></li>

</ul>
</details>

**Tags**: `#PKI`, `#CA security`, `#certificate issuance`, `#random number generation`, `#Mozilla`

---

<a id="item-7"></a>
## [OpenAI Releases Flagship Model GPT-6.3 Astra With Native Audio/Video Understanding](https://t.me/zaihuapd/45738) ⭐️ 8.0/10

OpenAI has reportedly released GPT-6.3 Astra, its new flagship model, available from launch day to ChatGPT and Codex users on Plus, Pro, Business, Edu and Enterprise plans as well as through the API. The model understands audio and video natively for the first time, offers 3x the usage limits of the previous generation for Plus/Pro/Business users, delivers a 25% faster API, and keeps API pricing unchanged at $8 per million input tokens and $40 per million output tokens. Native audio/video comprehension would mark a real architectural step beyond the frame-sampling-plus-transcript pipelines most multimodal models still rely on, potentially making video analysis faster and cheaper for developers. Combined with unchanged API pricing and higher usage caps, such a release would put pressure on rival frontier labs and lower the cost barrier for teams building on OpenAI's models. The pricing stays at $8 per million input tokens and $40 per million output tokens, and the announcement also mentions a new "Persistent mode" alongside the faster API. Notably, this comes from a brief Telegram announcement with no accompanying technical report, benchmark numbers, or independent verification, so the performance claims remain unconfirmed.

telegram · zaihuapd · Dec 13, 02:29

**Background**: Most current multimodal models handle video indirectly: they sample frames as images, transcribe the audio track into text, and feed both into the model, which loses timing and audio-visual alignment cues and adds latency and cost. "Native" audio/video understanding means the model ingests those streams directly in a unified architecture. Codex, mentioned here as a launch surface, is OpenAI's AI coding agent family (Codex CLI, web, desktop and IDE integrations) that had grown to millions of weekly active users and is being positioned as a broader enterprise agent platform.

<details><summary>References</summary>
<ul>
<li><a href="https://www.haiai123.com/en/hot/13178">OpenAI launches GPT-6.3 Astra with native audio - video ... - HaiAi123</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_Codex">OpenAI Codex</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#model release`, `#API pricing`

---