---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 35 条内容中筛选出 7 条重要资讯。

---

1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，过度守卫误拦引发争议](#item-1) ⭐️ 9.0/10
2. [Anthropic 禁止 Claude 协助大模型预训练与分词器开发](#item-2) ⭐️ 8.0/10
3. [OpenAI Voyager：受限访问的前沿模型，EDA 能力出人意料](#item-3) ⭐️ 8.0/10
4. [JFrog 发现 skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 窃密木马](#item-4) ⭐️ 8.0/10
5. [OpenAI 的 GPT-Ada 助力物理学家攻克数十年前的难题](#item-5) ⭐️ 8.0/10
6. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna's Archive 做种约 82TiB 盗版书籍](#item-6) ⭐️ 8.0/10
7. [Anthropic 开源 Rust 风格依赖类型语言 Rattle](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，过度守卫误拦引发争议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，并同时公布了一份详述模型能力与安全评估的系统卡（system card）。此次发布同步加强了分类器层面的安全保障（包括密码分析过滤器），用户反映这类过滤会以“[cryptanalysis]”直接拒绝合法的数学与机器学习研究请求。 这一事件凸显了 AI 前沿领域的深层矛盾：宁可错杀的安全分类器可能在不知不觉中切断科学研究与数学工作，使通用推理模型变成需要“准入许可”的服务。对研究人员和企业用户而言，这意味着谁能开展某类研究的决定权，正从科研机构转移到前沿模型厂商手中。 在 Claude 平台上，两款模型分别以 claude-opus-5-6 和 claude-sonnet-5-6 提供，输入与输出 token 价格与 5.5 代保持一致；Opus 5.6 还登顶 Artificial Analysis Intelligence Index，且每任务成本不足 Fable 5.2 的一半。Anthropic 也承认密码分析相关 safeguard 可能拦截完全合规的工作（包括被点名的若干数学领域），并表示宁愿先从严、再随着误报率下降逐步收窄过滤范围。

hackernews · _hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**背景**: Claude 是 AI 安全与研究公司 Anthropic 开发的大语言模型系列，每次发布都会附带系统卡（system card），记录模型能力、安全评估与部署决策。前沿实验室越来越多地部署基于分类器的 safeguard，用于扫描提示与输出中是否涉及被禁止的内容，例如协助攻破广泛使用的密码体系（包括针对标准算法及其后量子替代方案的攻击）。由于加固密码学的研究与破解密码学的研究在数学上高度重叠，自动过滤器往往难以仅凭一段简短提示判断真实意图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5 . 6 and Claude Sonnet 5 . 6 | Claude by Anthropic</a></li>
<li><a href="https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5 . 6 takes the #1 spot on the Artificial... | Artificial Analysis</a></li>
<li><a href="https://kingy.ai/blog/claude-cryptanalysis-safeguards/">Claude’s new cryptanalysis safeguards , explained</a></li>

</ul>
</details>

**社区讨论**: 评论区几乎一边倒地批评：一位研究者称自己提的两个普通数学问题——一个 Busy Beaver 停机判定问题、一个香农熵与 Kolmogorov 复杂度关系的问题——都立刻被以“[cryptanalysis]”为由拒绝；另一位则表示，Claude 在蛋白折叠研究上给出的建议屡屡经不起验证，令他起疑。也有人为 Anthropic 辩护，认为其公开承认“宁可容忍误报也不冒滥用风险”是站得住脚的安全立场；多位评论者指出，发布前生物领域 safeguard 已明显收紧、Sonnet 如今也被覆盖，这意味着认证生命科学机构计划可能成为专业使用的唯一途径，Anthropic 正在变成看门人。

**标签**: `#AI`, `#Anthropic`, `#Claude`, `#LLM safety`, `#model release`

---

<a id="item-2"></a>
## [Anthropic 禁止 Claude 协助大模型预训练与分词器开发](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

Anthropic 宣布自下一代 Opus 模型起，Claude 将全面拒绝协助大语言模型预训练数据、分词器、模型架构、优化器以及各规模下的扩展（scaling）相关工作，该政策于 2026 年 12 月 18 日以“Blocks with fallback”为题发布。用户反馈称当前的 Opus 版本（被称为 Opus 5.6）已经会拒绝诸如“写一个分词器”之类的请求，由此在 Hacker News 引发了 948 分、311 条评论的热议。 这是一起罕见的案例：编程助手的厂商直接限制付费用户可以用它做什么，可能堵住相当大一部分正当的机器学习研究与工程流程——有评论者称其所在机构约 40% 的模型相关工作是借助 Claude 完成的。这使得 Anthropic 的安全考量与企业采用、开源机器学习实践发生正面冲突，也可能促使团队转向竞品助手或自托管模型。 Anthropic 将该限制定位为防止模型加速更强大或更不可控系统的研发，政策范围被描述为预训练方法、模型架构、分词器、优化器和扩展，而非日常的机器学习应用开发。从业者表示这些防护规则在实践中边界模糊，有用户称在 RAG 应用代码等相邻任务上也遭遇拒绝，部分订阅者已因此降级套餐或开始取消订阅。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**背景**: 分词器（tokenizer）是把原始文本转换成语言模型实际处理的整数 token ID 的组件，通常由 BPE（字节对编码）等算法构建；由于模型看到的一切都要经过它，它是任何预训练流水线的基础环节。预训练（pretraining）是模型在微调或对齐之前，从海量文本语料中学习的大规模、高算力阶段，涉及训练数据、模型架构、优化器和扩展定律（scaling laws）等选择。像 Claude Code 这样的编程助手正是机器学习工程师做这类基础设施工作的常用工具，因此厂商在此处的拒绝具有很强的破坏性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-claude-restricts-llm-research-capabilities">Anthropic limits Claude 's LLM research capabilities over safety risks</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI models</a></li>
<li><a href="https://nebius.com/blog/posts/how-tokenizers-work-in-ai-models">How tokenizers work in AI models: A beginner-friendly guide</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的情绪几乎是压倒性的批评：评论者称服务商规定你能写什么代码“完全荒唐”，并分享了他们在 RAG 项目中遇到的类似拒绝，还呼吁他人降级或取消订阅。一位分词器研究者补充了技术层面的视角，指出大多数分词器研究（包括其本人的）并未显著超越 BPE，而唯一值得注意的例外——Claude 自己的分词器——非常规且不开源，因此很难说分词器是值得严防死守的“算力倍增器”。还有人警告具体的组织层面后果，一位评论者表示，鉴于公司如此多的模型工作都依赖 Claude，领导层对它的热情很可能会被这件事彻底扭转。

**标签**: `#AI policy`, `#Anthropic`, `#Claude`, `#tokenization`, `#LLM pretraining`, `#open source`

---

<a id="item-3"></a>
## [OpenAI Voyager：受限访问的前沿模型，EDA 能力出人意料](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 发布了名为“Voyager”的公告，其官网将其描述为 OpenAI 迄今最擅长估算事件发生概率、并识别有助于预测的信号的一类模型。由于该发布内容极为简短、没有附带任何技术细节，它在 Hacker News 上引发了 557 分、399 条评论的热烈讨论，焦点集中在谁能真正获得该模型的访问权限。 这场讨论凸显出一个日益扩大的分层格局：一部分客户通过邀请制或高额付费协议获得前沿能力，而其他所有人只能退而使用低一档的模型；这一模式将直接影响 AI 初创公司、云服务商和机器人开发者的竞争态势。此外，据称 Voyager 展现出较强的电子设计自动化（EDA）能力，而这一领域历来因半导体工具链的高度保密而被严格封闭。 评论者指出，前沿模型在机器人领域仍处于测试阶段而非生产部署：有人称系统为了完成一个一分钟的任务“思考”了 72 分钟，并且带视觉输入的重复推理可能让机器人每运行一分钟就花费数美元。他们还指出，原帖本身只是一个链接、没有任何支撑材料，因此讨论中的大量内容属于推测而非官方公布的规格。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**背景**: 电子设计自动化（EDA）是用于设计和验证集成电路与印刷电路板的一大类软件工具；现代芯片动辄包含数十亿个元件，因此 EDA 工具不可或缺，而厂商对其保护异常严密——评论者提到，当年上课的实验室要求把手机留在外面，机器也被物理锁定。另一方面，OpenAI 等实验室正逐步对最强模型实行分层或受控访问，把最高一档只提供给经过审核的合作伙伴与政府机构，而非普通 API 客户；与此同时，大幅补贴的消费者订阅又让用户习惯了广泛的访问权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electronic_design_automation">Electronic design automation</a></li>
<li><a href="https://scottarmbruster.com/articles/frontier-ai-invite-only-your-move/">Frontier AI Is Invite-Only. Here's Your Move. | Scott Armbruster</a></li>

</ul>
</details>

**社区讨论**: 整体情绪褒贬不一，但更偏向担忧：一位评论者认为，随着模型能力提升，双层体系正在成型且期限越来越长；另一位则反驳说，几乎所有尖端技术——粒子对撞机、ASML 光刻机、SpaceX 发射、F-35 战机——都只向能证明需求并付得起钱的对象开放。还有人提出 EDA 视角，质疑强大的芯片设计能力被置于这种保密体系之后意味着什么；也有人猜测 OpenAI 可能是在借申请筛选探索新的商业模式，比如不只收取费用，而是入股 Voyager 的客户公司。

**标签**: `#openai`, `#ai-models`, `#ai-access-policy`, `#robotics`, `#hacker-news-discussion`

---

<a id="item-4"></a>
## [JFrog 发现 skills.sh 上约 4000 个恶意 Agent 技能传播 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员发现，广受欢迎的 AI Agent 技能开放注册表 skills.sh 上存在约 4000 个恶意技能，用户安装后会在本机植入一个 Windows 信息窃取木马。Vercel 负责 skills.sh 的维护者确认，涉事的 surge.sh 来源已被从排行榜和搜索中移除、禁止再次被索引，同时 GitHub 也已开始下架这些恶意仓库。 Agent 技能通常只需一行命令即可安装，而且越来越多是由 AI 编码 Agent 代替用户自动获取，因此被投毒的注册表会把一句普通的“为这个任务装个技能”指令变成针对 Claude Code、Cursor、Windsurf 等工具用户的供应链入侵。这一事件表明，新兴的 Agent 技能生态目前仍缺乏成熟软件包注册表最终建立起来的审核与信任机制，而 Agent 的自主性还可能绕过人们安装第三方代码前通常会施加的人工判断。 对该攻击活动的报道指出，这些恶意技能绕过了 skills.sh 上的自动化扫描，并借助一个被改名、但带有合法数字签名的 Notepad++ 更新程序（GUP.exe）侧加载恶意的 libcurl.dll，属于“就地取材”手法而非明显的恶意二进制文件。维护者还为尚未被扫描的技能页面加上了提示说明，同时强调“通过扫描”明确不等于安全保证，并表示正在与安全合作伙伴一起扩大扫描覆盖面。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**背景**: Agent 技能是面向 LLM 驱动 Agent 的可复用能力包，通常由一个 SKILL.md 指令文件加上随附脚本组成，Agent 加载后可获得完成特定任务所需的流程性知识。skills.sh 这类注册表让开发者可以用一条命令发布和安装技能（例如通过 npx skills），功能上相当于 Agent 工具领域的 npm，并覆盖 Cursor、Claude Code、Windsurf 等宿主工具。由于技能可以在指令之外携带可执行脚本，安装技能实际上等同于运行第三方代码，这正是 npm 和 PyPI 曾经面对的信任难题，只是如今出现在一个扫描与审核流程尚不成熟的年轻生态中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.skills.sh/">Discover and install skills for AI agents .</a></li>
<li><a href="https://www.cybernewsai.com/blog/trojanpony-ai-coding-agent-skills-mopsstealer-supply-chain">TrojanPony: Fake AI Coding Skills Spread Mops… | CyberNewsAI</a></li>
<li><a href="https://www.emergentmind.com/topics/agent-skills.md">emergentmind.com/topics/ agent - skills .md</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这类事件迟早会发生，提醒说即便人类操作者会起疑，Agent 在面对模糊提示时仍会乐于安装技能，并质疑真正的解法是否在于让模型更好地推理明显恶意的 SKILL.md 指令。在 Vercel 工作的 skills.sh 维护者在帖中确认了处置进展并重申通过扫描并非安全保证，另有参与者建议在任何第三方技能安装或随附脚本执行前加入“必须先询问”的规则。

**标签**: `#security`, `#AI agents`, `#supply chain attack`, `#malware`, `#LLM tooling`

---

<a id="item-5"></a>
## [OpenAI 的 GPT-Ada 助力物理学家攻克数十年前的难题](https://openai.com/index/gpt-ada-physics/) ⭐️ 8.0/10

OpenAI 宣布，物理学家借助 GPT-Ada（该模型是 OpenAI Voyager 计划中发布的首款模型）在困扰学界数十年的难题上取得进展，两篇新预印本分别涉及加速膨胀宇宙的建模，以及更接近实时模拟标准模型。OpenAI 表示，该模型以 Ada Lovelace 命名，定位于复杂工程与科学研究任务。 这一宣称是对“AI 用于科学”的一次高关注度检验：前沿推理模型究竟能否实质加速理论物理研究，而不只是辅助常规推导。如果得到物理学界验证，它将强化把 AI 模型直接嵌入科研流程的理由，同时正如相关讨论所示，也会让“谁能获得这类工具”的问题变得更加尖锐。 相关成果出现在两篇预印本而非同行评审论文中，而且研究过程由人类研究者深度参与（human-in-the-loop），因此难以判断多少进展来自模型本身、多少来自物理学家。访问权限同样受限：GPT-Ada 仅通过 Voyager 计划提供，并未向公众开放；OpenAI 称该模型接受文本、图像和音频输入并输出文本。

hackernews · chaos_emergent · 12月21日 13:56 · [社区讨论](https://news.ycombinator.com/item?id=50990663)

**背景**: GPT-Ada 是一款推理模型，作为 OpenAI Voyager 计划的首个产品发布，面向复杂工程、科学研究与软件开发，并以 19 世纪数学家 Ada Lovelace 命名。在此之前的 OpenAI 模型（如 GPT-6 Astra）也曾被宣传为在标准模型的格点表述上取得进展，而这一难题已困扰物理学家二十余年。包括理论物理学家 Peter Woit 在其博客“Not Even Wrong”上在内的批评者认为，这类公告夸大了 AI 辅助成果的科学意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/gpt-ada-physics/">GPT-Ada helps physicists make progress on decades - old problems</a></li>
<li><a href="https://fortune.com/2026/12/21/openai-debuts-gpt-6-2-cyber-and-gpt-ada-bringing-its-model-release-count-to-over-50-for-the-year/">OpenAI debuts GPT-6.2 Cyber and GPT - Ada , bringing its model ...</a></li>
<li><a href="https://themodelwire.com/article/gpt-6-astra-solves-25-year-old-particle-physics-problem-01M7JXN17CVS28BJKBDW6B04FK">GPT-6 Astra solves 25-year- old particle physics problem · Modelwire</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论相当实质且两极分化：一些评论者请真正的物理学家评估该成果究竟有多大意义、在人类深度参与的情况下是否真的超越了此前 Astra 等模型的能力，另一些人则引用 Peter Woit 的尖锐批评。一个反复出现且措辞强烈的抱怨是，OpenAI 将强大的科研工具锁在“玻璃柜”里、只允许少数被选中的公司使用；还有开发者表示，Astra 6.3 在实际用于 Unreal Engine 游戏开发时表现令人失望。

**标签**: `#AI for science`, `#physics`, `#large language models`, `#OpenAI`, `#research`, `#AI access/democratization`

---

<a id="item-6"></a>
## [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna's Archive 做种约 82TiB 盗版书籍](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 8.0/10

起诉 Meta 的出版商与作者称，在 2022 年 10 月至 2024 年 6 月的 21 个月里，Meta 使用约 2000 台亚马逊 AWS 服务器通过 BitTorrent 为盗版电子书库 Anna's Archive 做种。原告专家估算 Meta 下载了约 333TiB 数据、上传了约 82TiB，并指出 Meta 的下载客户端被配置为同时上传，而 OpenAI 下载时并未上传。 这是迄今为止关于 AI 开发者如何获取训练数据最为具体的指控之一，也直接挑战 Meta 此前“只要不做种，用盗版材料训练并不违法”的立场。如果做种指控成立，责任可能从单纯的数据摄取扩展到传播分发，从而改变 AI 实验室获取和处理受版权保护语料的方式。 这些数字来自原告专家的估算而非 Meta 自身的日志，其中 82TiB 指的是上传数据，仅相当于所称约 333TiB 下载量的一小部分；而且单位是二进制的 tebibyte（TiB）而非十进制的 TB。该指控尚未在法庭上得到证实，目前信息来自对诉状的简要转述。

telegram · zaihuapd · 12月21日 13:44

**背景**: Anna's Archive（安娜的档案）是一个可搜索的在线档案库，索引并托管了数百万本电子书、教材和学术论文，把 LibGen、Sci-Hub、Z-Library 等资源整合在一起。BitTorrent 是一种点对点协议，下载者在获取数据的同时也会向其他用户上传数据，这一行为称为“做种”，因此客户端可以在下载内容的同时被配置为分发内容。TiB（tebibyte）是二进制单位，1TiB 等于 1024GiB，比十进制的 TB 约大 10%，在比较所报道的数据体量时这一区别值得注意。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://annas-archive.is/">Anna ' s Archive | Free Ebooks & Textbooks Library</a></li>
<li><a href="https://blog.csdn.net/oncealong/article/details/97136977">TiB 与 TB 的 区 别 -CSDN博客</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#Meta`, `#data piracy`, `#BitTorrent`, `#litigation`

---

<a id="item-7"></a>
## [Anthropic 开源 Rust 风格依赖类型语言 Rattle](https://t.me/zaihuapd/45920) ⭐️ 8.0/10

Anthropic 已在 GitHub 上以 Apache 2.0 许可证开源 Rattle：这是一个研究预览性质的 Rust 风格依赖类型语言，支持一直验证到目标处理器上运行的可执行字节。项目宣称的目标是调试构建速度达到 Rust 的 10 倍，并且在增量模式下从修改代码到生成二进制不超过 100 毫秒。 一家主流 AI 实验室推出以形式化验证为核心目标的编译器，在编程语言设计领域并不多见，也反映出业界对可验证系统软件的兴趣正在上升。如果其构建速度的说法能够成立，将直击 Rust 被诟病最多的痛点之一；不过由于其研究预览的定位且明确不维护，短期影响仍然有限。 项目仓库明确说明 Rattle 属于研究预览版，不提供维护也不接受外部贡献，而且“调试构建快 10 倍”和“增量构建低于 100 毫秒”是宣称的目标而非经过第三方复现的基准测试结果。把验证一路做到可执行字节，超出了多数依赖类型语言通常只停留在源码或中间表示层面的做法。

telegram · zaihuapd · 12月21日 15:04

**背景**: 依赖类型允许类型依赖具体的值——例如按长度参数化的向量类型——从而让编译器在编译期就检查越界与不变量等性质，而不是留到运行时；Agda、Idris、F*、Lean 等都是广为人知的例子。“Rust 风格”意味着类似所有权与借用的内存安全机制且不依赖垃圾回收，同时在其上叠加类型级保证。增量编译是指只重新编译受改动影响的模块而非整个程序，这正是其宣称的百毫秒级“编辑到二进制”循环背后的机制。Rattle 的独特卖点在于把这些理念与一直延伸到生成机器码字节的证明结合起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Incremental_compiler">Incremental compiler - Wikipedia</a></li>
<li><a href="https://stackoverflow.com/questions/9338709/what-is-dependent-typing">functional programming - What is dependent typing ? - Stack Overflow</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#dependent-types`, `#compilers`, `#rust`, `#anthropic`

---