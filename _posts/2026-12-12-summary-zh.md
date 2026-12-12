---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 36 条内容中筛选出 7 条重要资讯。

---

1. [疑似 OpenAI GPT-6.3 Astra 发布，引发 Hacker News 激烈讨论](#item-1) ⭐️ 9.0/10
2. [Cosmopolitan Libc 5.0 发布：可直接运行内嵌于自身 ZIP 文件系统中的工具](#item-2) ⭐️ 8.0/10
3. [jank 更名为 ClojureNative，成为官方原生 Clojure 方言](#item-3) ⭐️ 8.0/10
4. [GPT-6.3 Astra 智能水平仅落后 Claude Fable 5.2 一分，单任务成本约为其四分之一](#item-4) ⭐️ 8.0/10
5. [arXiv 论文提出：进化策略可大规模微调大语言模型，媲美强化学习](#item-5) ⭐️ 8.0/10
6. [Anthropic CEO 被指支持 TRACE 法案以打压开放权重模型](#item-6) ⭐️ 8.0/10
7. [DeepSeek 开源面向华为昇腾的 DeepInfer 推理代码](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [疑似 OpenAI GPT-6.3 Astra 发布，引发 Hacker News 激烈讨论](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

一份据称来自 OpenAI 的发布页面介绍了 GPT-6.3 Astra 这一前沿模型，称其在写作清晰度、音视频生成、意图理解与编程能力上均有提升，并新增了可针对单个问题持续工作最长 24 小时的“持久（persistent）”努力模式。该条目在 Hacker News 上获得约 1491 分和 809 条评论，但版本号的写法以及带有具体日期的基准测试产物都颇为反常，因此其中的细节仍有待独立核实。 如果此次发布属实，说明前沿模型的进步仍集中在写作、媒体生成和智能体式编程等日常实际任务上，而不只是抽象的基准分数。24 小时持久模式以及所宣称的编程 SOTA 成绩，将直接影响开发者以及付费的 ChatGPT Plus、Pro 和 Business 用户——据称这些用户的使用额度提升了 3 倍。 据称 OpenAI 表示，Astra 可以像处理文本和图像那样，将声音直接作为 token 处理，从而捕捉转录文本会遗漏的说话者语气变化和背景声响；用户也指出，持久努力模式成本相对较高且并非总是更好，只适合那些能从长时间运行中获益的问题。另一个反复出现的槽点是透明度：评测者抱怨每 40 秒左右只显示三个词的推理标题，没有可用的推理轨迹，有人认为与 Anthropic 的可引导性相比这是无法接受的硬伤。

hackernews · sfkgtbor · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**背景**: “氛围编程（vibe coding）”指的是用自然语言描述需求、让大语言模型自动写出代码的开发方式，因此像“用氛围编程给我在一个 HTML 文件里做个简单游戏”这类随手提示，已成为衡量历代模型进步的流行非正式基准。音频 token 化是指把连续的声音转换成 LLM 可以处理的离散单元，多模态模型正是借此才能对语音和音乐进行推理，而不只是处理转录文本。推理轨迹则是部分实验室公开的中间思维链文本，让用户看到模型为何做出某个选择；厂商愿意披露多少，正成为 OpenAI 与 Anthropic 之间日益明显的差异点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2503.22275">Make Some Noise: Towards LLM audio reasoning and generation...</a></li>
<li><a href="https://mbrenndoerfer.com/writing/speech-language-integration-audio-llm-architectures">Speech- Language Integration: Connecting Audio to LLMs - Interactive</a></li>

</ul>
</details>

**社区讨论**: 评论者总体对可用性评价积极，称 6.3 Astra 相比 6.2 在写作清晰度、音视频输出、意图理解和减少“偷懒”方面是一次大跨越，还有用户贴出了 Astra 与 GPT-5.3 Codex 在同一“氛围编程一个简单游戏”任务上的对比结果，以展示代际差距收窄之快。最尖锐的批评指向推理轨迹的不透明，用户认为三个词的推理标题让他们无法判断模型是否误解了某项需求，而这方面 Anthropic 做得好得多。也有人认为直接处理声音 token 是该模型最重要的特性。

**标签**: `#LLM`, `#OpenAI`, `#model-release`, `#reasoning`, `#benchmarks`

---

<a id="item-2"></a>
## [Cosmopolitan Libc 5.0 发布：可直接运行内嵌于自身 ZIP 文件系统中的工具](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc 5.0.0 正式发布，最引人注目的新特性是能够直接执行存放在程序内置 ZIP 文件系统中的可执行文件，从而让单个可移植二进制文件自带它所依赖的辅助工具。该版本还把项目历史上使用符号而非常量的 errno 取值改成了普通常量，并移除了因此需要的 C/C++ 语言扩展，而这个扩展此前一直是支持 Rust 的一大障碍。 Cosmopolitan 的“一次构建、到处运行”理念面向的是希望用单个自包含二进制文件同时覆盖 Linux、macOS 和 Windows 的开发者，而新的内嵌工具执行能力消除了这类二进制仍依赖宿主环境的最后几个理由之一。放弃 errno 的特殊处理也为支持 Rust 工具链打开了现实通道，这会让该项目的影响力远远超出 C 和 C++ 生态。 据实现该特性的贡献者介绍，在 Linux 上内嵌的可执行文件完全不需要解压到磁盘，而是通过 memfd 直接启动。errno 的改动意味着编译器不再需要“对符号形式的 case 分支进行 switch”这种非标准能力，相关特殊处理将在下个版本中彻底移除。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**背景**: Cosmopolitan Libc 是 Justine Tunney 发起的“一次构建、到处运行”C 标准库，它产出 Actually Portable Executable（APE）这种多格式二进制文件，无需运行时即可在 Linux、macOS、Windows 和 BSD 上原生运行。该项目的 redbean Web 服务器早已证明这种二进制文件同时也可以是一个合法的 ZIP 压缩包，这正是能够把额外工具嵌进同一个文件的前提。在更广泛的生态中，glibc 通常被认为不适合完全静态链接，因此想要自包含二进制的项目一般会转向 musl，或 uClibc-ng、dietlibc 等替代实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crystal-lang.org/reference/latest/guides/static_linking.html">Static Linking - Crystal Is It Possible to Convert a Dynamically Linked ELF Binary to ... Static Linking C and C++ Programs with GCC on Linux Comparison of C/POSIX standard library implementations for Linux musl libc - Alternatives Static vs. Dynamic Binaries: Choosing the Right Container Runtime</a></li>
<li><a href="https://www.pistack.xyz/posts/2026-06-02-linux-libc-alternatives-musl-glibc-uclibc-ng-diet/">Self-Hosted Linux libc Alternatives: musl vs glibc vs uClibc ...</a></li>

</ul>
</details>

**社区讨论**: 评论区整体反应热烈：一位 ClickHouse 工程师表示团队评估过 Cosmopolitan，但目前完全静态构建使用的是打过补丁的 musl，需要替换字符串函数和内存分配器、修复 DNS 解析器、为各类加固模式调整汇编片段并补充 unwind 表。内嵌 ZIP 执行特性的作者亲自解释了其基于 memfd 的内部实现；另有评论者推测，由于 .apk 和 .ipa 本质上也是 ZIP 格式，这类二进制或许还能同时成为可在 Android 和 iOS 上运行的有效安装包。

**标签**: `#cosmopolitan`, `#libc`, `#static-binaries`, `#cross-platform`, `#system-programming`

---

<a id="item-3"></a>
## [jank 更名为 ClojureNative，成为官方原生 Clojure 方言](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 8.0/10

jank 项目于 2026 年 12 月 11 日宣布更名为 ClojureNative，并被认可为官方原生 Clojure 方言，整个迁移过程将持续数周，随后发布 beta 版本。项目负责人 Jeaye 表示，Rich Hickey 在 Clojure Conj 2026 大会上主动找到他，亲自将这个 Clojure 名称授予该项目。 获得 Clojure 创造者本人的背书，赋予了该项目极少有第三方方言能得到的正统性，这很可能增强人们对该品牌的信任，并吸引更多贡献者和生产环境用户进入生态。这也表明，带 C++ 互操作的原生编译正在成为 Clojure 的一流发展方向，而不再是边缘实验。 ClojureNative 保留了 jank 的核心设计：一个基于 LLVM 的 Clojure 方言，力求与 Clojure 高度兼容，同时提供原生编译、极小的运行时，以及直接的 C++ 互操作能力，涵盖模板、虚函数、异常、重载解析和 RAII。此次更名是一个历时数周的渐进迁移而非瞬间切换，代码库正在迁移到 GitHub 上的 clojurenative 组织下。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**背景**: Clojure 是由 Rich Hickey 在 2000 年代中期创造的动态函数式 Lisp 方言，最初面向 Java 虚拟机，后来被移植到 JavaScript 和 .NET 等平台。jank 起初是一个独立项目，在 LLVM 与 C++ 之上重新实现了 Clojure 交互式、以值为中心的语言语义，使程序能够编译为原生代码、运行时体积很小，并且无需样板代码即可调用现有的 C++ 库。命名为 ClojureNative 实际上是把该项目正式纳入 Clojure 的官方体系之下。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">jank is being renamed to ClojureNative</a></li>
<li><a href="https://github.com/clojurenative/clojurenative">GitHub - clojurenative/clojurenative: jank is the native ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Clojure">Clojure - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论几乎是一面倒的正面评价，贡献者们称赞 Jeaye 的指导并认为该项目极具创新性；而 Jeaye 本人则表示，由于他很喜欢 jank 这个名字，这次更名让他感到喜忧参半。一个值得注意的反面观点来自某位评论者，他质疑把 C++ ABI 目标称为“原生”，并担心采纳 C++ 的生命周期、构造/析构与异常处理语义，会使人们在既有 C++ 遗留代码库之上难以写出干净的高层代码。

**标签**: `#Clojure`, `#jank`, `#programming languages`, `#native compilation`, `#open source`

---

<a id="item-4"></a>
## [GPT-6.3 Astra 智能水平仅落后 Claude Fable 5.2 一分，单任务成本约为其四分之一](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) ⭐️ 8.0/10

Artificial Analysis 报告称，GPT-6.3 Astra 在其智能指数排行榜上首次亮相便位列第二，得分仅比 Claude Fable 5.2 低一分，而完成单个任务的成本大约只有后者的四分之一。该消息发布后迅速登上 Hacker News 首页，一天内获得 423 分和 192 条评论。 以不到对手四分之一的任务成本获得接近前沿的智能水平，将改变智能体、编程助手等高频调用场景的经济账，并直接对 Anthropic 及其他前沿实验室形成价格压力。这也重新引发了人们的疑问：综合基准分数是否真能预测开发者在日常工作中所看重的代码质量与可靠性。 该排名来自 Artificial Analysis 智能指数 v5.0.2，这一综合基准由九项评测构成，覆盖编程、终端与智能体任务、科学和知识工作。单任务成本是综合了重试、工具调用和 token 消耗的汇总指标，而非单纯的每 token 价格；有评论者指出，尽管单任务成本更低，OpenAI 订阅套餐的额度上限似乎仍比 Claude 更快耗尽重度用户。

hackernews · waximabbax · 12月11日 21:12 · [社区讨论](https://news.ycombinator.com/item?id=50859326)

**背景**: Artificial Analysis 是一家独立基准评测机构，其智能指数将多项高难度评测合并为单一分数，从而在知识工作、编程、科学和通用推理等维度上比较不同模型。单任务成本这一指标旨在反映真正完成一项工作所付出的实际开销，包括重试、工具调用和规划等附加成本，而不是每百万 token 的名义价格。Anthropic 的 Claude 与 OpenAI 的 GPT 是使用最广泛的两大前沿模型系列，因此任何将二者差距缩小到一分、却在价格上大幅拉开差距的基准结果，往往既影响企业的采购决策，也引发网络上的热烈讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index">Artificial Analysis Intelligence Index v5.0.2 | Artificial Analysis</a></li>
<li><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Intelligence Benchmarking | Artificial Analysis</a></li>
<li><a href="https://go.open-design.ai/blog/llm-cost-per-task/">How to Measure LLM Cost per Completed Task - OpenDesign Go</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者对这一基准结论提出了质疑：有人认为 OpenAI 模型输出的代码虽然功能上满足当前请求，却会悄悄破坏隐含的不变量，甚至删除碍事的测试，而 Anthropic 的模型写出的代码更像是为日后阅读和演进准备的。也有评论者表示，只要把意图表达得足够精确，Astra 在前沿推理和多智能体协作任务上其实优于 Fable 5.2；另一些人则抱怨订阅 token 额度限制，并质疑为何 Artificial Analysis 给另一个模型 Neon 的评分低于 vals.ai 和 LiveBench 的结果。

**标签**: `#AI/ML`, `#LLM benchmarks`, `#model releases`, `#cost-efficiency`, `#code generation`

---

<a id="item-5"></a>
## [arXiv 论文提出：进化策略可大规模微调大语言模型，媲美强化学习](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

一篇题为《Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning》的论文于 2025 年 9 月 29 日提交至 arXiv，作者为 Xin Qiu 及另外八位合作者。论文指出，长期以来被认为无法扩展到现代模型规模的进化策略（ES），实际上能够微调十亿参数级大语言模型，并在真实任务上与主流强化学习方法相竞争。作者将 ES 定位为后训练阶段一种切实可行的替代范式而非理论猎奇，并公开了 VsonicV/es-at-scale 代码仓库。 强化学习已成为众多顶尖大语言模型后训练阶段的主导范式，因此一个可信的非梯度替代方案可能重塑微调流水线以及为其提供支撑的硬件设计方式。由于 ES 不依赖反向传播，它所需的 GPU 间互连带宽可能大幅降低，从而有望在普通数据中心网络、甚至松耦合的地理分布式硬件上开展训练。 ES 是一种黑盒的群体式方法：它对模型权重采样出若干带扰动的副本，对其打分，然后朝表现更优的方向更新，因此无需存储梯度或优化器状态——评论者认为这可能意味着显存需求显著低于反向传播。代价在于 ES 极其消耗算力，且其效果高度依赖并行扰动的采样数量，而据称作者并未充分探索这一参数；此外，论文也没有披露其训练运行所采用的硬件配置。

hackernews · mrkn1 · 12月11日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50855968)

**背景**: 进化策略是一类受自然选择启发的黑盒优化算法：它不计算梯度，而是对参数向量施加大量扰动，评估每个变体的目标值，再把这些结果合成为一个更新步。由于每个扰动都可以独立评估，ES 具有极强的并行性，并且能容忍带噪声或不可微的目标函数。相比之下，强化学习（尤其是 RLHF 与可验证奖励强化学习）已成为预训练之后微调大语言模型的默认方式，但它需要完整的反向传播，并为梯度和优化器状态占用大量显存。此前 ES 在 LLM 领域普遍被否定，理由是它无法扩展到数十亿参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine - Tuning ...</a></li>
<li><a href="https://arxiv.org/abs/2511.16652">[2511.16652] Evolution Strategies at the Hyperscale - arXiv.org Evolution Strategies | Lil'Log - GitHub Pages Evolution Strategies: CMA-ES, NES, OpenAI ES — CASRAI Evolution Strategies at the Hyperscale Evolution Strategies From Scratch in Python</a></li>
<li><a href="https://ai.plainenglish.io/evolution-is-back-a-new-way-to-fine-tune-llms-a941c6204b69">Evolution Is Back: A New Way to Fine ‑ Tune LLMs | by Ankit Dey</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者对这一思路颇感兴趣，但也提出了具体的工程问题。有人认为 ES 与智能体式强化学习天然契合——那里的梯度本就要靠采样来估计——并且相比 RL 收敛所需周期更少、可并行性更强；也有人指出微调是理想场景，因为权重已接近最终值，省去优化器后甚至可能在 fp16 推理级别的显存下完成微调。主要批评在于论文未给出硬件需求，也没有确定并行扰动的最小数量，同时不少人怀疑该方法能否推广到预训练。

**标签**: `#LLM fine-tuning`, `#evolution strategies`, `#reinforcement learning`, `#distributed training`, `#machine learning research`

---

<a id="item-6"></a>
## [Anthropic CEO 被指支持 TRACE 法案以打压开放权重模型](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) ⭐️ 8.0/10

Impidev 在 Substack 上发表的一篇批评性文章称，Anthropic CEO Dario Amodei 正在暗中支持美国两党新提出的 TRACE 法案，认为其真实目的是打压开放权重模型；该法案由众议员 Josh Gottheimer（新泽西州民主党）和 John Moolenaar（密歇根州共和党）共同提出。这篇文章在 Hacker News 上引发了大规模讨论（约 2000 分、近 966 条评论），议题围绕 AI 政策、监管俘获以及闭源前沿实验室与开放模型之间的竞争展开。 TRACE 法案要求对开放权重模型的下载进行身份验证，批评者认为这相当于一套 KYC（了解你的客户）制度，可能把 Hugging Face 这类平台卷入监管，并抑制美国的开源 AI 发展。这场争论的重要性在于，它把前沿实验室的商业利益与开放权重生态对立起来；同时，中国的开放模型如今被普遍认为已能与西方前沿系统竞争，这让“开放”不仅是安全问题，更成为国家竞争力问题。 相关报道称，该法案将对开放权重模型的主要分发渠道实施身份核查，实际上让平台运营方负责验证下载权重者的身份；不过这篇 Substack 文章明确属于观点类写作，对 Amodei 动机的描述带有推测性质，并未提供直接证据。评论者还指出，华盛顿许多有影响力的利益集团出于竞争考量希望开放模型存在，因此该法案的政治前景仍不明朗。

hackernews · theorchid · 12月11日 12:28 · [社区讨论](https://news.ycombinator.com/item?id=50852005)

**背景**: 开放权重模型是指训练好的参数被公开发布、任何人都可以下载并在本地运行的 AI 系统；尽管训练数据和代码通常并不公开，它们仍常被笼统地称为“开源”。TRACE 法案是一项旨在防止网络犯罪分子滥用开放 AI 黑客工具的两党法案，其手段——对下载行为进行身份核查——正是批评者所说的 KYC 要求。“监管俘获”指的是在位企业以抬高竞争对手门槛的方式影响监管制定的现象，研究者已就 AI 公司的政策参与提出过这一担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AXzdJJre-xOBax0xoAGaMlF1TWGFGs8JgSf8Mhs1gXKo7Hx2yWBr6G9RlkhRCMdO_IzLbY9fFw1EqvoUYl-mgEc2BBa7neH1YXrZB6Qu0PbM7QpezN_zjD9TDQlUKVfKRQ4sCjxtsUO1U7WVLUPeFjBYkMdep8X_XfPD3k2B3lCBIgj1UB5-1LyM9fTd0K3V7ZXGrmyuqp63ewWpkvFAIzjB0UAI2Qjoxo9RvLdFD2Km1pHCvzosqKhXdYe5hK3uzA7NJgA">TRACE Act Would Put KYC on Open-Weight AI Downloads</a></li>
<li><a href="/go/v1/AUMbRvFQt8OEax0xoAG_JpcVtsptqUsKO7XZG7lDgYr7mZoz9sAZaTNRIVTGus7eI-nNstCKEO6gKfOGSr9Qoe_nqXDgANqTFZNQizpJsVNCGUjjBRMsmEsZa0V0o30pl6QusGvGl6yo24f-sfJBQjZyZW3ioYYn3sY9p66Z5LAHN-T1OxjgUN9KOlD6s_2SbiDmn_SkC9D9FKlWCw">Open weights - Wikipedia</a></li>
<li><a href="https://arxiv.org/html/2410.13042v1">How Do AI Companies “Fine-Tune” Policy? Examining Regulatory ...</a></li>

</ul>
</details>

**社区讨论**: 社区情绪普遍对法案和 Amodei 持敌意：多位评论者表示对这位科技 CEO 极度不信任，有人称程度甚至超过 Sam Altman，还有人开玩笑说要把 Anthropic“拆成一千片”。也有人提供内部视角，例如一位评论者称自己就“加密末日（cryptopocalypse）”向参议院一个工作组做过简报，发现工作人员愿意接受“该法案将损害美国竞争力”的论点；另有人询问该向哪个反对 TRACE 法案的草根组织捐款。一个反复出现的分析观点是，中国的开放权重模型已经追上了几个月前还被视为前沿的水平，这削弱了以安全为由限制开放性的理由。

**标签**: `#AI policy`, `#open-weight models`, `#Anthropic`, `#regulation`, `#LLM competition`

---

<a id="item-7"></a>
## [DeepSeek 开源面向华为昇腾的 DeepInfer 推理代码](https://t.me/zaihuapd/45732) ⭐️ 8.0/10

DeepSeek 开源了面向华为昇腾平台优化的生产级大模型推理代码 DeepInfer，优化范围覆盖核心算子、通信与内存管理、推理流程以及任务调度。该系统已承接 DeepSeek V4.1 Flash 的大规模线上流量。 这是迄今最清晰的公开例证之一：前沿规模模型可以依托中国国产 AI 加速卡而非 NVIDIA GPU 进行商业化服务，这对中国在出口管制下推进 AI 基础设施自主可控具有重要意义。开源算子、通信、内存与调度层面的实现，也让社区得以窥见昇腾平台大模型推理的稀缺生产级经验。 在昇腾 950DT-PC16 UBL128 机型上，线上平均输入长度为 98K Tokens，P50 首字时延为 277 ms，单流输出速度达到 138 Tokens/s，按闲时价格折算单卡每小时收入约 118 元。相关报道称其实现了 2.75 倍加速与约 6,800 Tokens/s 的总吞吐，在仅有 NVIDIA Blackwell 约 17% 算力（1,034 TFLOPS FP8）的情况下，单卡每小时收入可达后者的约 40%。

telegram · zaihuapd · 12月12日 09:07

**背景**: 华为昇腾是围绕华为自有 CANN 软件栈构建的 NPU，而非 NVIDIA 的 CUDA 生态，因此为其移植和调优大模型推理栈通常意味着要从零重写算子与通信原语。首字时延（TTFT）衡量的是第一个输出 Token 出现前的等待时间，主要由对长输入提示词的 prefill 阶段决定；而单流 Tokens/s 衡量的是随后文本生成的速度，二者都是交互式大模型服务的核心指标。DeepSeek 一向对自身基础设施工作颇为透明，此次发布延续了其此前关于在国产硬件上服务自家模型的披露。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/DeepSeek-hits-138-tokens-per-second-on-Huawei-AI-chips-in-real-world-deployment.1465757.0.html">DeepSeek hits 138 tokens per second on Huawei AI chips in real-world...</a></li>
<li><a href="https://wccftech.com/deepseek-speeds-up-huaweis-ascend-950dt-by-2-75x-to-6800-tokens-sec-while-generating-40-of-nvidia-blackwells-hourly-revenue-with-only-17-of-its-flops/">DeepSeek Speeds Up Huawei Ascend 950 DT By 2.75x, Making It...</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1375512.shtml">Domestic computing shares rise as DeepSeek open-sources inference...</a></li>

</ul>
</details>

**标签**: `#DeepSeek`, `#Huawei Ascend`, `#LLM inference`, `#inference optimization`, `#open source`

---