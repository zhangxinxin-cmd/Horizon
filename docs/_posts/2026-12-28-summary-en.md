---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 3 important content pieces were selected

---

1. [JSON Huang: parallel JSON parsing on GPUs via prefix sums](#item-1) ⭐️ 8.0/10
2. [New Collision Attacks Reach 38 Rounds of SHA-512](#item-2) ⭐️ 8.0/10
3. [Asahi Linux 7.4 Progress Report Details Reverse-Engineering Work](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [JSON Huang: parallel JSON parsing on GPUs via prefix sums](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A developer writing as JSON Huang published the first part of a blog series explaining an algorithm that parses JSON documents entirely on the GPU by reducing the task to parallel primitives: maps, monoids, and prefix scans that turn a byte sequence into a flat "tape" of JSON tokens. The post centers on the Brent-Kung parallel prefix-sum algorithm, whose up-sweep and down-sweep phases achieve O(n) total work, combined with a monadic state machine to track parser state. JSON parsing has long been a serial bottleneck in data-intensive pipelines, and moving it to GPUs could speed up large-scale analytics, log processing, and ETL workloads where documents can be batched. The write-up also illustrates a reusable pattern — expressing a traditionally sequential parser as prefix scans plus state machines — that generalizes beyond JSON to other parsing and tokenization problems. The series is motivated partly by showcasing the author's own parser library, `pleasant` (github.com/friendlymatthew/pleasant), which he says he is optimizing locally using graph.profile() to inspect GPU time in pursuit of beating simdjson in raw throughput and energy efficiency. Parts of the analysis focus on the data-parallel layout and the Brent-Kung scan's reduction-tree structure, and the author has acknowledged requests for head-to-head simdjson benchmarks.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: JSON is a text-based data format that is usually parsed sequentially, one character at a time, because nesting and string escapes create context-dependent state; SIMD-accelerated parsers such as simdjson use wide CPU vector instructions to process many bytes per cycle. GPUs, by contrast, are built for thousands of threads doing the same operation in parallel, so an inherently sequential algorithm like a parser must be re-expressed using data-parallel primitives. Prefix sum (also called scan) is one of the most basic such primitives: given a sequence of values it computes all running totals, which can be done in parallel with a reduction-tree algorithm such as Brent-Kung. A monoid is an associative operation with an identity element, which lets the parser combine partial results in any grouping order — a requirement for parallelizable state machines.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AVYXP6cBWomEazG_0AE18mLuoA9s0An93oo2Wr_wAKDir_N20AaL3DgE-NaBZJ9jRpP1wgWvBuzzNyGNCJEHZc13xiUajDhMvzLPpPw0LuWI7kQG_06h2Jd1tMd5FAKL5zBrZw1qG5IBYt2djkPNYxaNUjH9yid2x4ATSQc_CKLjnNiDZZAL96COEK8dVCuUpUZZSQOiN1lpCQ">JSON Huang: an algorithm for parsing JSON on GPUs Part 1: maps, monoids, and prefix scans | chunkofcoal.com</a></li>
<li><a href="/go/v1/AZGVzYLZa70zazG_0AGXBhql0wIx3gQkjy-K0IDbAIp9nc4GiFBAl0m42Jw88ajiEsAKDFBmHTtcRXLxFXulpay9gdrgqiA9gUYvdQgfWQg_OUnZxTu8QSYRC-1wfI0HEJcMVtyKSzyns2v0RK9HkQRpgsFOYLm_8uF0JrRzH9njvonbN2sbQDUObeScPr9X6oNMrHo_upEQBg">JSON Huang: an algorithm for parsing JSON on GPUs Part 1: maps, monoids, and prefix scans | chunkofcoal.com</a></li>

</ul>
</details>

**Discussion**: Commenters praised the explanation of prefix sum and the monadic state-machine framing as genuinely illuminating, while others pushed back on practicality: for small documents, GPU overhead is likely to erase any gains, and benchmarks that ignore host-to-device data transfer remain inconclusive. Several readers offered real-world context — one reported StringZilla v6's SIMD and GPU (NVIDIA, AMD, Apple) backends being used in a DBMS engine to bridge OLTP and OLAP, and another shared Apple Metal experiments where a GPU ripgrep implementation was 3.4–3.8× faster than stock ripgrep on selective workloads in a 256 MiB log.

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#SIMD`, `#performance engineering`

---

<a id="item-2"></a>
## [New Collision Attacks Reach 38 Rounds of SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 8.0/10

A new IACR ePrint paper (2026/3595) presents collision attacks on reduced-round SHA-512 that reach 38 steps, up from 28 steps in 2024, while cutting the cost of finding a 38-step collision from 2^99 to about 2^53.58 — roughly 1,479 V100-hours — within the past year. The authors note the same techniques extend to SHA-256 at 38–39 steps. SHA-512 is one of the most widely deployed hash functions, used in TLS certificates, file integrity checks, digital signatures and password-derived keys, so steady progress in reduced-round collision cryptanalysis matters to anyone relying on it. The result does not break the real algorithm, but the sharply accelerating trend in cost and round count is a signal for security engineers tracking the safety margin of the SHA-2 family. Full SHA-512 runs 80 compression rounds, so this is an attack on a heavily weakened variant — under half of the real algorithm — and is far from practical against deployed SHA-512. Notably, the cryptanalyst Hongbo Yu, co-author of the 2005 papers that broke MD5 and SHA-1, is among the authors, and observers point out that some prior attacks on SHA-2 already covered more rounds.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: A collision attack tries to find two distinct inputs that produce the same hash digest instead of matching a specific target output. SHA-512, part of the NSA-designed SHA-2 family published in 2001, processes 1024-bit message blocks through 80 compression rounds over a 512-bit internal state. Cryptanalysts study broken or reduced-round variants — sometimes counting in "steps" for step-based designs — to measure how much margin a hash function really has.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA - 512 (37- and 38-step...) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://968t.com/en/articles/sha512-guide/">SHA - 512 Hash Algorithm Explained: Principles, Uses... - 968T Toolbox</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the pace of progress but pushed back on sensational readings, stressing that SHA-512 has 80 rounds and that existing attacks on SHA-2 already reach more rounds, so deployed HAS-512 is nowhere near broken. Several noted MD5 and SHA-1 fell within a decade of publication while SHA-256/512 have stood for 25 years, and one commenter argued for "cryptomaxxing" — favoring larger keys and internal states — since attacks keep improving. Others clarified the terminology, noting that "steps" is common in step-based hash cryptanalysis.

**Tags**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security-research`

---

<a id="item-3"></a>
## [Asahi Linux 7.4 Progress Report Details Reverse-Engineering Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its Linux 7.4 progress report, detailing continued reverse-engineering and driver development for Apple Silicon hardware, including a deep technical explanation of the Apple trackpad's Taptic Engine and a section on audio sample rate issues. Asahi Linux is the most prominent effort to run Linux natively on Apple Silicon Macs, and these reports have become a widely followed reference for how undocumented hardware can be reverse-engineered, influencing both Linux-on-Apple users and broader open-source driver development. The report explains that the Taptic Engine is a spring-loaded weight driven by electromagnetic induction, capable of precisely timed vibrations whose wavefronts can constructively interfere at a chosen point on the trackpad surface; commenters also highlighted the audio sample rate section. Touch ID remains unsupported, which some users cite as the main reason they have not yet switched away from macOS, and support for older hardware such as the M1 Pro remains a concern.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a project that ports the Linux kernel and related software to Apple Silicon-powered Macs (M1 and later), which ship without any official public hardware documentation from Apple; the project therefore reverse-engineers the SoCs to write its own drivers. It was started by Hector Martin and distributes Fedora Asahi Remix as its flagship installation, with reverse-engineered graphics drivers reaching OpenGL 4.6 and Vulkan 1.3 conformance. The project has also seen internal turbulence, including its lead stepping back after a contentious kernel mailing list debate, which raises questions about the pace of upstreaming Apple Silicon support.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/about/">About - Asahi Linux</a></li>
<li><a href="https://asahilinux.org/docs/platform/introduction/">Introduction to Apple Silicon - Asahi Linux Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters overwhelmingly praised the depth of the technical writing, singling out the Taptic Engine wavefront explanation and the sample rate section as unusually informative. Several users said they prefer Asahi over competing Linux-on-Apple-Silicon projects for their setups (such as NixOS on an M1 Pro), while others said they are holding off until Touch ID works. A more skeptical thread questioned Asahi's licensing, its pace of support for newer hardware, and how it compares with newer, more heavily AI-assisted alternatives.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#hardware reverse engineering`, `#open source drivers`

---