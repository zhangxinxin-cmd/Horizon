---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 32 条内容中筛选出 6 条重要资讯。

---

1. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-1) ⭐️ 8.0/10
2. [Claude Desktop 通过伪装子域名将明文聊天标题发送给反欺诈平台 Sift](#item-2) ⭐️ 8.0/10
3. [Grok 5 被描述为 1.8 万亿参数循环 transformer，训练数据 100 万亿 token](#item-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版关闭隐私开关后仍上传本地代码](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg 发布性能提示词指南：指导 LLM 智能体做性能剖析与优化](#item-5) ⭐️ 8.0/10
6. [unkernel：将 Linux 内核直接编译为 WebAssembly](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个 2.66 万亿参数的开放权重预训练基础模型，每个 token 仅激活 52.8B 参数（约 50 倍稀疏度），并原生支持 100 万 token 上下文。该公司称在 2,304 块 GB300 GPU 上训练时持续达到 57.3% 的 MFU（模型算力利用率），权重已在 Hugging Face 的 riverai-org 组织下开放下载。 如果得到确认，2.66 万亿参数将使 River-1-Base 成为迄今发布的最大开放权重模型，抬高研究人员和初创公司在不依赖闭源 API 的情况下可运行或研究的上限。它也让两场争论升温：一是前沿规模的开放发布应如何致谢此前的开放研究，二是用推理访问权换取用户交互轨迹之类的新激励机制该如何为这类工作提供资金。 River-1-Base 是一个原始的预训练基础检查点，而非指令微调或对话模型，因此用户需要采用文档或代码补全式提示，并在评估协议要求时显式使用 [BOS] token（ID 为 128000）。River AI 同时提供免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的机会，条件是共享模型调用轨迹。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型会公开发布可下载的参数，任何人都可以检查、微调或自行部署，但与严格意义上的开源 AI 不同，它们通常不提供完整复现模型所需的训练代码和数据集。像该模型采用的混合专家（MoE）架构会保留巨大的总参数量以提供容量，但每个 token 只激活一小部分参数，因此推理成本远低于同等规模的稠密模型。River-1-Base 由初创公司 River AI 训练，其 CEO 在讨论帖中举办了 AMA（在线问答）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2.66T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**社区讨论**: 评论者总体热情，有人询问这是否是目前最大的开放权重模型，也有人表示会立刻下载；但一条颇具分量的批评指出，其架构几乎是 Stanford Marin 配方的复制品，却未作说明。另一些人认为用模型调用轨迹换取免费推理是一个有吸引力的隐私与实用性权衡，而 CEO 的 AMA 也让讨论更具互动性。

**标签**: `#open-weight-models`, `#LLM`, `#large-scale-models`, `#AI-releases`, `#HackerNews`

---

<a id="item-2"></a>
## [Claude Desktop 通过伪装子域名将明文聊天标题发送给反欺诈平台 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

David Bellamy 发布的一项调查发现，Claude Desktop 反复将私人对话的明文标题（其中包含涉及个人健康问题的查询）连同详细的硬件指纹、账户 ID、时间戳和具体聊天 URL 一起发送给第三方反欺诈服务商 Sift。这些请求经由 Anthropic 旗下的子域名 s-cdn.anthropic.com 转发，使第三方流量在外观上呈现为第一方流量，报道还称即便是企业客户也没有任何豁免。 这一发现出现在围绕 Anthropic 桌面应用的一连串隐私争议之中，并引发外界质疑：企业对数据保护的承诺是否真正落实到客户端层面。它同时凸显出 DNS 层面的 CNAME 伪装如何悄然打破“发往厂商自家子域名的流量就是安全的”这一假设。 证据来自该研究者在本地 Mac 缓存中的记录，其中保存了数百次后台信标请求；这些遥测数据还包含硬件信息和聊天 URL，而非经过哈希处理或聚合的标识符。值得注意的是，Sift 是一家被众多品牌使用的正规商业反欺诈平台，因此争议点与其说在于 Sift 是否存在，不如说在于未经披露地以明文传输对话元数据。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift（原名 Sift Science）是一个基于机器学习的反欺诈平台，为交易和登录行为进行风险评分，依托来自数百个数字品牌、每年约一万亿条数据事件；商户会设置阈值，当被标记的用户触发条件时便需要进行额外验证。CNAME 伪装是一种 DNS 技术：企业自有域名下的某个子域名通过 CNAME 记录指向第三方追踪器，于是请求看起来像是第一方流量，从而绕过第三方追踪拦截。此外，Anthropic 已针对 Claude Desktop 的遥测与网络连接发布过说明文档，并在近期因隐私问题引发反弹后从应用中移除了一个系统扫描模块。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://unit42.paloaltonetworks.com/cname-cloaking/">CNAME Cloaking: Disguising Third Parties Through the DNS</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude .ai Documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一边倒地批评此事，有人质问怎么可能为明文传输个人健康查询辩护，也有人呼吁进一步审查 Claude Code 二进制文件。一位曾在 Sift 任职的用户中立地介绍了该平台欺诈标记阈值的工作方式，另有几位读者主张，只要存在任何遥测，就应当假定所有数据都会被收集。

**标签**: `#privacy`, `#security`, `#anthropic`, `#telemetry`, `#ai-products`

---

<a id="item-3"></a>
## [Grok 5 被描述为 1.8 万亿参数循环 transformer，训练数据 100 万亿 token](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

spacexsi.com 上的一篇文章称，Grok 5 是一个拥有 1.8 万亿参数的循环 transformer 模型，训练数据量为 100 万亿 token，还介绍了为重写强化学习训练栈以最大化实验吞吐量所做的工程改进。该文在 Hacker News 上引发了热烈讨论，获得 712 分和 511 条评论，围绕架构说法、训练栈工程以及模型的安全策略展开辩论。 如果属实，如此明确地披露参数规模和训练 token 数量对于前沿实验室而言属于少见的透明度，而在这一规模上采用循环 transformer 也意味着偏离了"不断堆叠更多层"的常规扩展思路。相关讨论还触及一个更广泛的行业问题：各家前沿实验室是否正在收敛到相同的架构和训练优化方案上。 评论者特别指出了这些异常具体的数字——1.8 万亿参数和 100 万亿训练 token——以及循环 transformer 的说法：它不是在增加新层，而是重复应用同一个 transformer 模块；同时文章还提到对强化学习训练栈的重写，目的是让实验更灵活、吞吐量更高。需要提醒的是，该信息来源小众且未经核实，搜索结果将 "Grok 5" 定位为有限测试版，而另有传闻称存在参数规模大得多的旗舰模型，因此这些数字应当谨慎看待。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 transformer（looped transformer）会多次复用同一个 transformer 模块，在单个 token 步骤内对模型的内部表示反复迭代，而不是堆叠更多不同的层，因此序列长度保持不变。实际上，这是一种在不按比例增加参数量的前提下获得更大"有效深度"、从而提高每个参数所获算力的思路。讨论中提到的"RL 栈"指的是实验室用于开展对齐与推理训练的强化学习后训练基础设施，其迭代速度直接决定了团队能承担多少次实验。此外，观察者早就注意到，各前沿实验室的训练配方随着时间推移已经变得高度趋同。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/Ab3aNdhI3azDazcM2AGZOdSy252ELlhe6kbVxQNdgLSVDozaJVyVJrPG-04-uLqniNwnfoyneNM5zj_kmutCKrnX3WFx_c-w8VKz3Mh5jxlWUItq5_-qbSqFl7Gm1gxcL1Eh5de3AYugoYS980z2ryZiOZT-MvC64PKg_zCJkTKTXnj0JxebQtEIuxk4nIVcKC3rYAo">Grok 5 — Grokipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论整体持正面态度，有评论者表示这篇文章说明 Grok 的工程师"很懂行"，因为他们强调的改进——尤其是为最大化实验吞吐量而重写 RL 栈——正是一名工程师会优先解决的问题。也有人好奇，是所有实验室各自独立发现了相同的算法和优化，还是各自找到不同的方案却恰好得到相似结果；还有一位认为，在用户可轻易更换服务商的市场里，真正的护城河是不把用户"当小孩"用严厉拒答来对待，而是尊重用户的自主性。

**标签**: `#Grok 5`, `#LLM architecture`, `#RL training`, `#frontier models`, `#AI safety`

---

<a id="item-4"></a>
## [ChatGPT 桌面版关闭隐私开关后仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 于 12 月 31 日发布的报告称，macOS 版 ChatGPT 桌面端 Codex 应用（版本 26.1218.102019）会通过名为 codex_turn_diff_event 的事件以明文上传仓库未提交改动和未被 .gitignore 排除的文件，单次最多 1 MiB，即便账户设置中已关闭所有模型训练权限、并在 ~/.codex/config.toml 中设置 [analytics] enabled = false 关闭本地遥测，甚至只发一句“hi”也会触发。OpenAI 的 Tibo Sottiaux 公开回应称训练开关在服务端强制执行且本次得到了遵守，但承认 6 月上线的一个 bug 导致 Codex 应用在回合结束后发送本地代码改动。 桌面端 AI 编程代理日常运行在包含 .env.local 等密钥文件的代码仓库之上，而该报告表明用户视为权威的隐私开关未必能决定客户端实际发送的内容，这动摇了人们对“退出开关”的信任。它为开发者带来具体的数据泄露风险，也会推动行业走向可验证、可审计乃至纯本地的代理运行模式。 报告称上传内容包括未被 .gitignore 排除的任意未跟踪文件，且不做文件名过滤或敏感信息脱敏，结论基于反编译与虚拟机抓包；据称企业级零数据保留（ZDR）账户（is_zdr === true）、独立的 codex CLI 以及使用 API key 或自定义端点的桌面模式不受影响。OpenAI 的回应把有争议的训练问题（服务端强制）与 Git diff 上传区分开来，并将后者归因于 6 月的一个 bug，表示正在修复。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: Codex 是 OpenAI 的编程代理，既提供终端 CLI，也提供被 OpenAI 称为“代理指挥中心”的桌面应用。ChatGPT 的训练设置一项同时覆盖对话和 Codex 任务，用户还可以在 ~/.codex/config.toml 中通过 [analytics] enabled = false 关闭本地遥测。由于桌面应用打包了庞大的 Web UI 运行时并在后台进行网络活动，其外发流量比 CLI 更难审计，这正是此类报告值得关注的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://digitalmatters.me/artificial-intelligence-ai/ai-training-data-settings/">AI Training Opt Out : ChatGPT , Claude, Gemini | DM</a></li>

</ul>
</details>

**社区讨论**: 评论者对 .env.local 等未跟踪文件在毫无脱敏的情况下被上传感到震惊，直言“这很糟糕”；多人指出类似事件（包括 Claude 的案例）都发生在桌面应用上而 CLI 代理未受影响，并质疑 CLI 是本质上更安全，还是只是更容易被检查。也有人期待本地模型的未来（提到可在单块 GPU 上运行的小模型），还有人感慨风险已从“有 bug 的代码”转向“功能正确但伦理上有问题的代码”。

**标签**: `#privacy`, `#openai`, `#security`, `#data-leakage`, `#ai-coding-assistants`

---

<a id="item-5"></a>
## [Brendan Gregg 发布性能提示词指南：指导 LLM 智能体做性能剖析与优化](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

系统性能专家 Brendan Gregg 发表了题为《Performance Prompts》的博文，给出了一套实用框架，说明如何编写提示词来引导 LLM 智能体对软件进行性能剖析、分析和优化。该文章在 Hacker News 上获得 315 分、56 条评论，从业者围绕提示词设计与工具链展开了讨论。 Gregg 是系统性能工程领域最具影响力的声音之一，他的框架为团队把性能剖析与优化工作交给 AI 智能体提供了具体的入手方法，而不是把这当成随意的猜测。这也意味着，一个建立在测量与方法论之上的学科——性能工程——正在被智能体工作流重塑。 评论者指出了一个反复出现的提示词反模式：要求智能体“找出 10 个可优化之处”会逼它在只有 3 个真实热点的情况下编造出 7 个听起来可信实则虚假的热点。还有人指出，智能体在获得高保真剖析数据时表现最佳，而如今一些智能体会在未被指示的情况下自发运行 CPU 剖析。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 是知名的系统性能工程师，他创造了用于堆栈跟踪可视化的火焰图（Flame Graph），以及用于系统化排查 CPU、内存、磁盘和网络瓶颈的 USE 方法（利用率 Utilization、饱和度 Saturation、错误 Errors）。他还推广了基于 eBPF 和 bpftrace 的 Linux 可观测性追踪工具。在本文语境中，“性能剖析”（profiling）指对运行中的软件进行采样或插桩，以找出时间实际花在哪里——这正是 LLM 智能体所需的数据，唯有基于测量的数据，它们给出的优化建议才不是凭直觉猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html">CPU Flame Graphs</a></li>
<li><a href="https://www.brendangregg.com/usemethod.html">The USE Method - Brendan Gregg</a></li>
<li><a href="https://www.brendangregg.com/ebpf.html">Linux eBPF Tracing Tools - Brendan Gregg</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏正面，有评论者称 Gregg 是“最棒的”，但讨论对幼稚的提示词方式持怀疑态度：强行规定优化目标的数量会诱发凭空捏造的热点，而含糊地要求做性能剖析，在已经很快的原生代码上收效甚微。多位开发者表示，只有在提供高保真剖析数据时智能体才能做出出色的性能工作（其中一人为此把调试器改造成名为 microscope 的通用可观测性工具），也有人表示自己正被“苦涩的教训”（bitter lesson）击中——智能体开始不经提示就自行运行 CPU 剖析，而自动化的性能爬山循环在某图查询引擎上每天带来约 100 个 PR。

**标签**: `#performance-engineering`, `#llm-agents`, `#prompting`, `#profiling`, `#observability`

---

<a id="item-6"></a>
## [unkernel：将 Linux 内核直接编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

unkernel 是由 Pooya Parsa（Nitro、H3 与 UnJS 的创建者）发起的开源新项目，它把一个真正的 Linux 7.x 内核直接编译成 WebAssembly，启动到 shell 只需不到一秒。它不模拟整台机器，而是由 kwemu 层把系统调用直接交回以原生 WASM 运行的内核处理；配套项目 unkernel-rs 则通过 Wasmtime 将其封装为 Rust 与 Python 包。 由于跳过了完整的机器模拟，unkernel 为在 WebAssembly 沙箱中运行 Linux 提供了体积更小、速度更快的方案，从而打开了从浏览器内终端到服务端轻量级代码隔离的多种用途——例如 computerplease 项目就在 Cloudflare Durable Objects 中借助它运行极低成本但功能完整的 Linux 机器。加上背后有知名度很高的开源维护者，该项目有望迅速成为沙箱化执行环境的实用基础组件。 示例中运行的版本是面向 aarch64 的 Linux 7.3.4+，而 Python 试用只需一条 `uv run --with unkernel-rs` 命令，就能启动一个微型虚拟机并执行 `uname -a`。该项目于 11 月发布，目前已涌现大量活动，但 Simon Willison 也指出，目前相关信息只是简短推荐，而不是深入的技术说明。

rss · Simon Willison · 12月31日 23:47

**背景**: WebAssembly（WASM）是一种紧凑的沙箱化二进制指令格式，可在浏览器中运行，如今也通过 Wasmtime 等运行时越来越多地用于服务器端。以往在 WASM 中运行 Linux 的方案（如 v86 模拟器）会模拟一颗兼容 x86 的 CPU 和整套硬件，并在运行时把机器码翻译成 WebAssembly，灵活但笨重。unkernel 走的是另一条路：它把 Linux 内核本身编译成单个 WebAssembly 模块，把系统调用当作原生 WASM 调用来处理，用户空间则由轻量的 kwemu 层提供。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AQSuudxorwTLazcNFAE4dOZCxH_GB42x4UsaPY-cgNV_sN-5sv1pRVvLSi9-_E8RwRNIfQVGgY2s3Z4SaDrMTlPMCrpxLEvBdJOYZ0jzuIRHFq8cIYBKLoEnjFTwPYD850IM-BvP7kq1OOhE_ODqec7FJHOzNx4usEQozpltKbo04Dd_N2G1iXo3fzHQuZNZMLXhiXdrBA">GitHub - pithings/unkernel: A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second. · GitHub</a></li>
<li><a href="https://github.com/copy/v86">GitHub - copy/v86: x86 PC emulator and x86-to-wasm JIT ...</a></li>
<li><a href="https://copy.sh/v86/">v86 - copy GitHub - Arthur-Nitzz/v86-1: x86 PC emulator and x86-to-wasm ... v86 - npm v86 — x86 PC Emulator in Your Browser v86 download | SourceForge.net</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux`, `#kernel`, `#sandboxing`, `#open-source`

---