---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 29 条内容中筛选出 3 条重要资讯。

---

1. [JSON Huang：基于前缀和的 GPU 并行 JSON 解析算法](#item-1) ⭐️ 8.0/10
2. [SHA-512 新碰撞攻击推进至 38 轮](#item-2) ⭐️ 8.0/10
3. [Asahi Linux 7.4 进展报告详解逆向工程工作](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [JSON Huang：基于前缀和的 GPU 并行 JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

一位署名为 JSON Huang 的开发者发布了系列博客的第一篇，介绍一种完全在 GPU 上解析 JSON 文档的算法：通过映射、幺半群（monoid）和前缀扫描等并行原语，把字节序列转换为扁平的 JSON token“磁带”。文章重点讲解了 Brent-Kung 并行前缀和算法（其上扫与下扫阶段实现 O(n) 总工作量），并结合单子（monad）状态机来跟踪解析器状态。 JSON 解析长期以来是数据密集型流水线中的串行瓶颈，将其迁移到 GPU 上有望加速大规模分析、日志处理和 ETL 等可批处理文档的场景。这篇文章还展示了一种可复用的范式——把传统的顺序解析器表达为前缀扫描加状态机——这种思路可推广到 JSON 之外的其他解析与分词问题。 该系列的动机之一也是展示作者自己的解析库 `pleasant`（github.com/friendlymatthew/pleasant），他表示正在本地对其进行优化，利用 graph.profile() 查看 GPU 时间开销，力求在原始吞吐量和能效上超越 simdjson。文章的部分分析聚焦于数据并行布局以及 Brent-Kung 扫描的归约树结构，作者也回应了读者希望对 simdjson 进行正面对比的请求。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**背景**: JSON 是一种基于文本的数据格式，通常需要逐字符顺序解析，因为嵌套结构和字符串转义会带来依赖上下文的状态；像 simdjson 这样的 SIMD 加速解析器利用 CPU 的宽向量指令每周期处理多个字节。相比之下，GPU 是为成千上万个线程并行执行相同操作而设计的，因此像解析器这种本质串行的算法必须用数据并行原语重新表达。前缀和（也称扫描）是最基础的数据并行原语之一：给定一串数值即可求出所有前缀累加结果，并且可以借助 Brent-Kung 等归约树算法并行完成。幺半群是具有结合律和单位元的代数结构，它允许解析器以任意分组顺序合并部分结果，这正是状态机能够并行化的前提。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AVYXP6cBWomEazG_0AE18mLuoA9s0An93oo2Wr_wAKDir_N20AaL3DgE-NaBZJ9jRpP1wgWvBuzzNyGNCJEHZc13xiUajDhMvzLPpPw0LuWI7kQG_06h2Jd1tMd5FAKL5zBrZw1qG5IBYt2djkPNYxaNUjH9yid2x4ATSQc_CKLjnNiDZZAL96COEK8dVCuUpUZZSQOiN1lpCQ">JSON Huang: an algorithm for parsing JSON on GPUs Part 1: maps, monoids, and prefix scans | chunkofcoal.com</a></li>
<li><a href="/go/v1/AZGVzYLZa70zazG_0AGXBhql0wIx3gQkjy-K0IDbAIp9nc4GiFBAl0m42Jw88ajiEsAKDFBmHTtcRXLxFXulpay9gdrgqiA9gUYvdQgfWQg_OUnZxTu8QSYRC-1wfI0HEJcMVtyKSzyns2v0RK9HkQRpgsFOYLm_8uF0JrRzH9njvonbN2sbQDUObeScPr9X6oNMrHo_upEQBg">JSON Huang: an algorithm for parsing JSON on GPUs Part 1: maps, monoids, and prefix scans | chunkofcoal.com</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞文章对前缀和的讲解以及用单子状态机来建模解析过程的思路非常有启发性，但也有人对实用性提出质疑：对于小文档，GPU 的开销很可能吞掉全部收益，而且不考虑主机与设备间数据传输的基准测试仍难有定论。多位读者提供了实际经验——有人提到 StringZilla v6 已具备 SIMD 与 GPU（NVIDIA、AMD、Apple）后端，并被用于某数据库引擎以打通 OLTP 与 OLAP；另一位读者分享了 Apple Metal 实验，其 GPU 版 ripgrep 在 256 MiB 日志的选择性查询工作负载上比原版快 3.4–3.8 倍。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#SIMD`, `#performance engineering`

---

<a id="item-2"></a>
## [SHA-512 新碰撞攻击推进至 38 轮](https://eprint.iacr.org/2026/3595) ⭐️ 8.0/10

一篇新的 IACR ePrint 论文（2026/3595）提出了针对简化轮 SHA-512 的碰撞攻击，攻击轮数推进到 38 步（2024 年为 28 步），同时在过去一年内将寻找 38 步碰撞的代价从 2^99 降到约 2^53.58，相当于大约 1479 个 V100 显卡小时。作者还指出，同样的方法可扩展到 38–39 步的 SHA-256。 SHA-512 是部署最广泛的哈希函数之一，广泛用于 TLS 证书、文件完整性校验、数字签名以及口令派生密钥，因此简化轮碰撞密码分析的稳步进展对所有依赖它的人都很重要。该结果并未攻破真实算法，但攻击代价和轮数快速改善的趋势值得安全工程师关注，以评估 SHA-2 家族的安全余量。 完整的 SHA-512 有 80 轮压缩，因此这仍是对大幅削弱版本的攻击——不足真实算法轮数的一半——距离实际攻破已部署的 SHA-512 还很远。值得注意的是，2005 年攻破 MD5 与 SHA-1 的论文作者之一、密码分析学者 Hongbo Yu 也参与了本文；有观察者指出，此前某些针对 SHA-2 的攻击已经覆盖了更多轮数。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**背景**: 碰撞攻击试图找到两个不同的输入，使它们产生相同的哈希摘要，而不是去匹配某个指定的目标输出。SHA-512 属于美国国家安全局设计、2001 年发布的 SHA-2 家族，它把 1024 位消息块经过 80 轮压缩，最终输出 512 位的内部状态。密码分析者通常研究被削弱的或简化轮的版本（对基于“步”的设计有时以“步”计数），以此衡量哈希函数实际还有多少安全余量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA - 512 (37- and 38-step...) | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://968t.com/en/articles/sha512-guide/">SHA - 512 Hash Algorithm Explained: Principles, Uses... - 968T Toolbox</a></li>

</ul>
</details>

**社区讨论**: 评论者对进展速度印象深刻，但反对耸人听闻的解读，强调 SHA-512 有 80 轮，且既有针对 SHA-2 的攻击已经达到更多轮数，因此已部署的 SHA-512 远未被攻破。有人指出 MD5 和 SHA-1 在发布后十年内即被攻破，而 SHA-256/512 已稳健运行 25 年；还有评论者主张“加密极大化”，即偏好更大的密钥与内部状态，因为攻击只会越来越强。另有人解释了术语，指出在基于“步”的哈希密码分析中使用“步”是常见做法。

**标签**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#hash-functions`, `#security-research`

---

<a id="item-3"></a>
## [Asahi Linux 7.4 进展报告详解逆向工程工作](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 Linux 7.4 进展报告，详细介绍了针对 Apple Silicon 硬件持续进行的逆向工程与驱动开发工作，其中包括对 Apple 触控板 Taptic Engine 的深入技术解析，以及关于音频采样率问题的一节内容。 Asahi Linux 是在 Apple Silicon Mac 上原生运行 Linux 的最主要项目，其进展报告已成为业界了解如何对无文档硬件进行逆向工程的重要参考，影响着 Apple 平台 Linux 用户以及更广泛的开源驱动开发社区。 报告解释了 Taptic Engine 本质上是一个由电磁感应驱动、带弹簧负载的配重模块，能够以极高的精度和速度运动，从而通过精确控制振动时序让波前在触控板表面的指定位置相长干涉；评论者还特别提到了音频采样率那一节。Touch ID 目前仍不受支持，一些用户因此暂未离开 macOS，同时 M1 Pro 等较旧硬件的支持问题也受到关注。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**背景**: Asahi Linux 是一个将 Linux 内核及相关软件移植到 Apple Silicon Mac（M1 及后续芯片）上的项目，而 Apple 从未公开提供这些芯片的官方硬件文档，因此该项目必须先对 SoC 进行逆向工程，才能编写自己的驱动。项目由 Hector Martin 发起，并以 Fedora Asahi Remix 作为主要发行形式，其逆向工程实现的图形驱动已支持 OpenGL 4.6 与 Vulkan 1.3 一致性。项目内部也曾出现波折，包括负责人在一场激烈的内核邮件列表争论后退出一线，这引发了外界对 Apple Silicon 支持向上游内核推进速度的担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/about/">About - Asahi Linux</a></li>
<li><a href="https://asahilinux.org/docs/platform/introduction/">Introduction to Apple Silicon - Asahi Linux Documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致赞赏报告的技术深度，特别指出 Taptic Engine 波前解释与采样率章节信息量极高。多位用户表示在自己的配置（例如 M1 Pro 上的 NixOS）中更倾向于 Asahi，而不是其他 Linux-on-Apple-Silicon 项目；也有人表示要等 Touch ID 支持后再考虑安装。另有一条持怀疑态度的讨论质疑了 Asahi 的许可证、对新硬件的支持速度，以及它与更新、更多借助 AI 辅助开发的替代项目相比孰优孰劣。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#hardware reverse engineering`, `#open source drivers`

---