---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 41 条内容中筛选出 9 条重要资讯。

---

1. [Anthropic 格密码研究动摇理论假设，但未攻破任何 NIST 标准](#item-1) ⭐️ 8.0/10
2. [Dario Amodei 撰文主张有意放缓前沿 AI 发展节奏](#item-2) ⭐️ 8.0/10
3. [Belfort Labs 实现全同态加密下的 Llama 3.1 8B 推理，速度达每秒 1.7 个 token](#item-3) ⭐️ 8.0/10
4. [写论文已不再是可靠的能力信号](#item-4) ⭐️ 8.0/10
5. [nvdriver：面向英伟达 GPU 的净室开源 Rust 内核驱动](#item-5) ⭐️ 8.0/10
6. [CDN77 工程师发现 Nginx 变慢源自 cgroup 隐藏的 TCP 限流](#item-6) ⭐️ 8.0/10
7. [英伟达扩大出口管制合规，要求非美新型云服务商使用设备核验工具](#item-7) ⭐️ 8.0/10
8. [英伟达叫停对东南亚四国 AI 服务器出货](#item-8) ⭐️ 8.0/10
9. [腾讯以约 70 亿美元向甲骨文租用 10 万枚先进 AI 芯片](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 格密码研究动摇理论假设，但未攻破任何 NIST 标准](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic 研究人员发布了四篇格密码理论论文，其中一篇提出的量子算法在固定秩 k、多项式维数 n 增长时，能以拟多项式而非指数级的时间求解结构化（模）格问题——这正是 ML-KEM 与 ML-DSA 参数族所依赖的设定。密码事件审查组（CIRG）发布了初步评估，认为该结果证伪了一项基础性困难假设，但并未攻破任何实际的 NIST 安全目标，也不影响非结构化格方案。 结构化格是两项部署最广的后量子标准的基础，因此其假定的渐近量子困难性一旦发生变化，对整个领域如何评估长期安全裕度都具有重要意义。该结果的理论重要性恰恰在于它并非实际攻破：它表明一个被视为定论的信念其实是错的，同时已部署和已标准化的方案仍然安全。 该攻击属于所谓“银河级算法”：据报道其代价超过约 2^1000 次运算，远高于以 AES-128 为基准的约 2^128 次经典运算量，而且还需要一台目前尚不存在的、具备密码学相关能力的量子计算机。据报道，Anthropic 未发现对两类主流格的经典攻击有任何改进，也未发现对非结构化格的量子攻击有改进；报告中的其他结果反而强化了非结构化格密码的理论基础。

hackernews · nwcs · 11月30日 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**背景**: 后量子密码学旨在用被认为对量子计算机也难以求解的问题，替代可能被足够大的量子计算机攻破的 RSA 与椭圆曲线方案。格基构造是其中的主流方向：ML-KEM（原 CRYSTALS-Kyber，2024 年标准化为 FIPS 203）与 ML-DSA（原 CRYSTALS-Dilithium，FIPS 204）都依赖 Module-LWE 等模格问题，这类问题被称为“结构化”，是因为它们附加了代数结构以换取效率。非结构化格不具备这种额外结构，因此安全性论证通常将两类格分开处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://www.digicert.com/insights/post-quantum-cryptography/dilithium">ML - DSA | Post-Quantum Cryptography | DigiCert Insights</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者普遍将该结果定位为针对某些主流后量子方案“假想的、规模大得多”版本的“银河级算法”，强调目前不存在具备密码学相关能力的量子计算机，而且还有未受影响的替代方案可用。多位评论者指出，即便在理论层面也没有攻破任何 NIST 安全目标，因为超过 2^1000 的代价远高于 2^128 的经典基准；但他们同时承认，一项渐近假设被推翻本身仍具有重要性。

**标签**: `#cryptography`, `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#security research`

---

<a id="item-2"></a>
## [Dario Amodei 撰文主张有意放缓前沿 AI 发展节奏](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

Anthropic 联合创始人兼 CEO Dario Amodei 发表了题为《We Must Pace the Frontier, Part 2》的续篇文章，主张应当有意放缓前沿 AI 的发展节奏，而不是尽可能快地向前推进。该文迅速在 Hacker News 引发约 1000 条评论的大型讨论，其中多数持怀疑态度。 由于 Amodei 掌管着少数真正在训练前沿模型的实验室之一，他的论点在 AI 治理讨论中分量不轻，而且恰逢政策制定者正在积极讨论放缓或暂停模型发布之际。如果头部实验室真的放缓，将重塑美国前沿实验室、中国实验室以及开放权重开发者之间的竞争格局，也会影响所有基于其 API 构建产品的团队。 该文明确标注为“第二部分”，是对早前一篇文章的延续而非独立声明；帖子还附有一条 CNN 关于 Anthropic 因安全担忧而暂停 AI 模型的报道链接，但该链接的日期与细节看起来未经核实，读者应谨慎对待。讨论中的批评者指出，此前宣布的暂停或“放缓节奏”承诺，往往在不久之后就有新模型发布。

hackernews · denysvitali · 11月30日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**背景**: Dario Amodei 是 Anthropic 的联合创始人兼 CEO，这家 AI 实验室开发了 Claude 系列模型，是美国领先的“前沿模型”开发者之一——所谓前沿模型，指能力处于最前沿、以最大算力预算训练出来的最强系统。“放缓前沿节奏”（pacing the frontier）指的是协调各方让能力提升的速度可控，而不是让各家实验室单方面竞速，这一主张与业界其他自愿性安全承诺努力一脉相承。相关讨论发生在 Hacker News 上，这是一个读者众多的技术论坛，AI 安全与 AI 产业话题常能吸引长篇、专业度较高的讨论串。

**社区讨论**: 整体情绪偏向怀疑。有评论者表示“生存风险”的论述听起来像蹩脚的科幻情节，并希望有人推荐能把事件链条讲得可信的虚构作品（losvedir）；有人认为未达到 Anthropic/OpenAI 级别的实验室以及美国以外的竞争者根本没有理由同意放缓（tensor）；有人尖锐追问：如果不是谷歌、OpenAI、中国或美国政府，那究竟是谁在设定节奏、承担资本开支的重负（CoolestBeans）；还有人断言宣布暂停之后照样会很快推出新模型（kylecazar）；另有一条评论则发问，AI 为何不能像其他国际科学领域那样走向开放合作（moffers）。

**标签**: `#ai-safety`, `#ai-governance`, `#frontier-models`, `#ai-industry`, `#existential-risk`

---

<a id="item-3"></a>
## [Belfort Labs 实现全同态加密下的 Llama 3.1 8B 推理，速度达每秒 1.7 个 token](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs 于 2026 年 11 月 30 日发布了 Bel-0 公开研究预览版，使用全同态加密（FHE）让 Meta 的 Llama 3.1 8B Instruct 完全在加密数据上运行。官方公布的指标约为每秒 1.7 个 token 的生成速度、首 token 延迟约 4.8 秒，且托管方始终看不到明文的提示词、激活值和输出结果。 在生产级 8B 大模型上端到端跑通 FHE 推理，是隐私保护 AI 领域的一个重要里程碑，因为它意味着模型托管方可以在不解密的情况下处理源代码、合同等敏感输入。同时它也为后续的 FHE 推理研究以及机密计算等竞争路线提供了一个可量化的性能基准。 这些数据表明 Bel-0 仍处于研究预览阶段：每秒 1.7 个 token 比同模型的明文推理慢了几个数量级，而且尽管内容保持加密，消息长度之类的元数据依然会泄露。该演示针对的是稠密的 Llama 3.1 8B，FHE 能否扩展到规模大得多的混合专家（MoE）架构仍是未知数。

hackernews · solyin · 11月30日 22:27 · [社区讨论](https://news.ycombinator.com/item?id=50707490)

**背景**: 全同态加密是一种密码学技术，最早在 20 世纪 70 年代末被提出，直到 2009 年之后才真正走向实用，它允许服务器直接在密文上做计算而无需解密。由于每次运算都会引入密码学噪声，必须定期通过“自举（bootstrapping）”来消噪，因此 FHE 带来巨大的计算与内存开销，这也是加密大模型推理远慢于普通推理的原因。另一条路线是机密计算，它把数据放进硬件隔离的可信执行环境中，速度接近原生，但需要信任硬件厂商并依赖完善的远程证明链条。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://explainx.ai/blog/belfort-bel-0-fhe-llm-llama-research-preview-november-2026">Bel-0 FHE LLM: Encrypted Llama 3.1 8B Preview (Nov 2026 ...</a></li>
<li><a href="https://cloudsecurityalliance.org/blog/2024/08/22/understanding-the-differences-between-fully-homomorphic-encryption-and-confidential-computing">Fully Homomorphic Encryption vs Confidential Computing | CSA</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论整体谨慎乐观：有人表示性能低于预期，也有多人怀疑 FHE 难以高效扩展到大型 MoE 模型。还有人认为，只要服务商提供完善的远程证明，机密计算能以低得多的成本提供相当的机密性；另有评论者提醒，仅泄露消息长度这一点，就可能让恶意服务商推断出内容的相关信息。

**标签**: `#homomorphic encryption`, `#privacy-preserving ML`, `#LLM inference`, `#FHE`, `#confidential computing`

---

<a id="item-4"></a>
## [写论文已不再是可靠的能力信号](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

在 2026 年 11 月 30 日发布的一篇博客文章中，Daniel Lemire 提出：既然大语言模型可以按需生成流畅的学术文字，写论文已不再是一种可信的研究能力信号。这一观点在 Hacker News 上引发激烈讨论（234 分、212 条评论），审稿人和工业界工程师纷纷表示，会议投稿与企业设计文档中出现了同样的信号失效现象。 如果流畅的文字已无法区分真正有能力的科研人员、工程师与只是让模型代笔的人，那么招聘、招生、同行评审和晋升决策就必须转向评估可验证的实质内容，例如结果的可复现性、代码产物和现场技术问答。所有依靠文字输出来证明自身资历的学术界人士和软件工程师都会受到影响。 一位审阅计算机科学论文约十年、今年同时担任两个顶级会议程序委员会委员的评论者称，在他阅读的约 30 篇投稿中，拼写和语法错误几乎绝迹，但相当一部分论文变得“基本无法理解”——表面工整而内在逻辑混乱。该文也间接对 AI 文本检测工具提出质疑，因为这些工具众所周知并不可靠，经常把人类写作误判为机器生成。

hackernews · zdw · 11月30日 21:27 · [社区讨论](https://news.ycombinator.com/item?id=50706635)

**背景**: 信号理论由经济学家 Michael Spence 系统提出，用来解释人们如何通过代价高昂、难以伪造的信号传递不可直接观察的特质——学位证书或已发表论文之所以有价值，恰恰是因为并非人人都能产出。学术同行评审是长期存在的机制，由同一领域的匿名专家在发表前评估稿件的有效性、原创性和清晰度，而它一直建立在“写作质量与研究质量相关”这一假设之上。大语言模型让看起来合格的文章变得廉价且唾手可得，从而打破了这一假设。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Signalling_(economics)">Signalling ( economics ) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Peer_review">Peer review - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论总体上认同这一论点，但对“用什么替代旧信号”存在分歧：一位资深审稿人描述了那些文笔工整却不知所云的投稿，一位工业界工程师则表示设计文档已不再是晋升高级工程师的标志，因为任何人都能生成一份经不起推敲的文档。一位博士生认为门槛只是发生了位移，正确回应是写出更高质量的论文而非更多论文；另一些人则反驳说写作本身就是一种学习方式，更深层的问题在于学术界奖励体系过度迷信论文数量，而忽视了研究本身。

**标签**: `#LLMs`, `#academia`, `#peer-review`, `#software-engineering`, `#AI-impact`

---

<a id="item-5"></a>
## [nvdriver：面向英伟达 GPU 的净室开源 Rust 内核驱动](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

一个名为 nvdriver 的项目（github.com/QuixiAI/nvdriver）发布了用 Rust 编写的、面向英伟达 GPU 的净室（clean-room）开源 Linux 内核驱动，即从零开始实现，而非基于英伟达专有驱动的源码衍生而来。该仓库本身的说明极为简短，但这一消息迅速在 Hacker News 上获得约 886 分和 437 条评论。 英伟达在 Linux 上的支持长期为人诟病：官方驱动是闭源的（2022 年起仅部分开放了内核模块），而靠逆向工程实现的 Nouveau 驱动在基准测试中历史上比专有驱动落后 30% 至 70%。一个独立实现、具备内存安全特性的 Rust 驱动可能为 Linux 用户提供第三条道路，而热烈的讨论也说明社区对英伟达开源支持的积压需求之大。 该项目仍处于非常早期的阶段，仓库并未清楚说明它针对哪一类 GPU 或驱动栈的哪些部分。有 GPU 驱动开发经验的评论者提醒，真正的难点在于那些未公开的硬件行为——微缓存使能位、所谓的“chicken bits”（关键开关位）以及一次性寄存器切换——这些细节在英伟达内部之外无处可查，往往只有在很长的一串操作链条之后才会暴露出问题。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**背景**: 从零编写 GPU 驱动是系统编程中最困难的工作之一，因为 GPU 厂商几乎不公开其硬件寄存器和命令流的文档。Linux 上现有的英伟达开源方案是 Nouveau，它通过逆向工程专有驱动来实现，而英伟达自己也在 2022 年以 open-gpu-kernel-modules 仓库的形式部分开放了内核模块。“净室”（clean-room）设计是一种法律层面的方法：团队通过逆向工程重新实现设计，但不复制原始代码；而 Rust for Linux 自 Linux 6.1 起已成为上游内核特性，可为驱动代码提供内存安全保障。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Clean-room_design">Clean-room design - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nouveau_(software)">nouveau (software) - Wikipedia</a></li>
<li><a href="https://rust-for-linux.com/">Adding support for the Rust language to the Linux kernel</a></li>
<li><a href="https://www.phoronix.com/news/Nouveau-Starts-Envy-Turing">Nouveau Developers Begin Reverse - Engineering NVIDIA ... - Phoronix</a></li>

</ul>
</details>

**社区讨论**: 社区情绪在赞叹与质疑之间：一位前 ATI 驱动开发者基于那些未公开的寄存器级细节质疑其可行性，而一位 GV100 用户则对自家 8 卡系统可能获得更好支持感到兴奋。还有人讨论前沿大模型是否适合这类有明确“对齐目标”的“爬山式”工作，另有多位评论者争论净室开发的合法性，并追问这与英伟达自家的开源内核模块有何区别。

**标签**: `#rust`, `#linux-kernel`, `#gpu-drivers`, `#nvidia`, `#reverse-engineering`

---

<a id="item-6"></a>
## [CDN77 工程师发现 Nginx 变慢源自 cgroup 隐藏的 TCP 限流](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

CDN77 的一位工程师发布了一篇深度调试文章，指出 Linux 内核的 tcp_under_memory_pressure() 检查还会参考套接字所属的 memory cgroup：只要在一次约 2MB 的小扫描窗口内回收的页面不足约 40%，整个 cgroup 就会被标记为处于内存压力之下，其中所有套接字的接收窗口都会被压缩一秒。团队已将问题上报上游，并向内核贡献了一个计数器，已合入 Linux 6.19，使此前完全不可见的限流行为变得可观测。 这是一个典型的跨层排查案例：内核的启发式逻辑会在机器尚有数百 GB 空闲内存的缓存型服务器上悄悄拖慢应用吞吐，而标准 SNMP/TCP 计数器却始终显示为零，这类问题会影响 CDN、Web 托管以及任何高并发的 Nginx 部署。文章同时给出了可落地的缓解手段，并促使内核社区重新审视一个忽略实际空闲内存的压力判定公式。 触发条件是依据一次极小的（约 2MB）回收扫描窗口计算出的每 cgroup 比例，而非全局可用内存，因此以页缓存为主的工作负载可能持续命中该判定；启动参数 cgroup.memory=nosocket 可以让套接字内存不计入 cgroup 限额（通常可忽略不计），从而绕开限流。由于该现象从不出现在常规 TCP 统计中，新增的内核计数器对最终确认根因至关重要。

hackernews · josefinaspidlen · 11月30日 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**背景**: cgroups 是 Linux 内核的一项特性，用于对一组进程的资源使用（CPU、内存、I/O 等）进行限制、统计和隔离；systemd 会把 nginx 这类服务各自放进独立的 cgroup，并且在多数发行版上默认启用内存控制器。内核会利用内存回收的压力信号来决定何时对 TCP 套接字限流，这一机制最初是为了在内存真正紧张时保护系统。而这里的每 cgroup 检查之所以误判，是因为其公式只看回收过程扫描了多少页、释放了多少页，却不看机器实际还有多少空闲内存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel - cdn77.com</a></li>
<li><a href="https://news.ycombinator.com/item?id=50699391">Uncovering Hidden TCP Throttling in the Linux Kernel | Hacker News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Cgroups">cgroups - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论反响热烈，读者称赞这类跨层网络调试文章十分难得，并注意到 systemd 默认为每个服务建立独立 cgroup 等细节。有评论者指出可用启动参数 cgroup.memory=nosocket 作为临时规避方案，也有人尖锐质疑内核的压力启发式为何不考虑实际空闲内存，认为在一个拥有 TB 级可用内存的 cgroup 上限制 TCP 套接字内存实在荒谬；还有人感叹内核中恐怕仍潜藏着许多影响重大的 TODO。

**标签**: `#linux-kernel`, `#tcp`, `#networking`, `#debugging`, `#cgroups`

---

<a id="item-7"></a>
## [英伟达扩大出口管制合规，要求非美新型云服务商使用设备核验工具](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 8.0/10

英伟达宣布扩大国家安全与出口管制合规计划，将要求非美国的新型云服务商（neocloud）使用其 Fleet Intelligence 工具核验 GPU 设备标识与位置，以配合美国商务部工业与安全局（BIS）的审计。该工具目前已覆盖超过 10 万颗数据中心 GPU，公司还将在出货后继续赴客户现场进行实地核查。 这实际上让英伟达成为美国出口管制的执行延伸，把位置追踪与身份核验直接嵌入全球 AI 供应链。作为 AI 基础设施中快速成长的板块，非美 GPU 云服务商如今要承担新的合规义务，这可能改变它们部署英伟达硬件的规模与地点。 该计划旨在防范英伟达技术被走私和违规转移，公司还新设了首席合规官以及全球情报与国家安全副总裁等高级职位，首席安全官将直接向 CEO 汇报。除基于软件的 Fleet Intelligence 核验外，出货后的现场检查还增加了一层实体核查。

telegram · zaihuapd · 12月1日 01:30

**背景**: Neocloud（新型云服务商）是指 CoreWeave、Nebius 等专注 AI 工作负载的 GPU 算力租赁云厂商，它们不提供通用云服务，而是组织电力、GPU 与数据中心资源提供 GPUaaS；截至 2025 年全球约有 200 家公司从事该业务。美国对先进 AI 芯片的出口管制由 BIS 依据《出口管理条例》（EAR）执行，限制相关硬件的销售对象、再出口与使用地点。Fleet Intelligence 原本是英伟达的数据中心 GPU 管理工具，可监测设备状态、运行情况和硬件信息，如今被进一步用作合规核验手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.mydrivers.com/1/1169/1169846.htm">英伟达出手！强制海外客户部署GPU定位 工 具 ：10万颗芯片已纳入监控</a></li>
<li><a href="https://baike.baidu.com/item/Neocloud/68695659">Neocloud（一类专注于提供GPU租赁服务的新型云服务商）_百度百科</a></li>
<li><a href="https://www.cisco.com/site/cn/zh/learn/topics/computing/what-is-neocloud.html">什么是 Neocloud? - Cisco</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#export controls`, `#AI infrastructure`, `#cloud computing`, `#compliance`

---

<a id="item-8"></a>
## [英伟达叫停对东南亚四国 AI 服务器出货](https://t.me/zaihuapd/45481) ⭐️ 8.0/10

据报道，英伟达已要求主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运 AI 服务器。戴尔、美超微等将英伟达芯片组装成整机的厂商已通知这四国的买家相关订单无法出厂；三名知情人士称，此次冻结与美方新一轮出口管制有关，是否为临时措施尚不清楚。 这四国一直是中国 AI 公司获取英伟达最先进处理器的中转地，因为这些芯片不能直接出口中国大陆，因此堵住这条通道可能会压缩中国 AI 实验室的算力来源。这也表明美国的出口管制正从芯片层面扩展到整机服务器和云服务层面，可能重塑服务器厂商与区域数据中心的供应链。 此次冻结针对的是整机 AI 服务器，即由戴尔、美超微等集成商围绕英伟达 GPU 组装完成的系统，而非单纯的芯片；报道未说明涉及哪些英伟达产品，也未说明暂停会持续多久。另外，美国商务部上周出台新规，要求区域云服务商在 90 天内取得出口许可，并核实其客户中不含受限制的中国实体。

telegram · zaihuapd · 12月1日 08:41

**背景**: AI 服务器是为运行大模型训练、推理等 AI 负载而构建的高性能系统，通常将 GPU（多数情况下是英伟达的数据中心加速卡）与 CPU、高带宽内存和高速网络组合在一起。英伟达负责设计芯片，但依赖戴尔、美超微等伙伴将其组装成机架级整机，因此对这些伙伴下达暂停指令，就能在正式规则点名终端客户之前先卡住交付。由于最高端的英伟达加速卡无法直接销往中国大陆，中国买家越来越多地通过第三国采购，东南亚中转地因此成为美国执法关注的焦点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cisco.com/site/us/en/learn/topics/artificial-intelligence/what-is-an-ai-server.html">What is an AI server? - Cisco</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nvidia">Nvidia - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#AI servers`, `#Southeast Asia`, `#US-China tech`

---

<a id="item-9"></a>
## [腾讯以约 70 亿美元向甲骨文租用 10 万枚先进 AI 芯片](https://t.me/zaihuapd/45482) ⭐️ 8.0/10

腾讯与甲骨文签订了一份价值约 70 美元、为期五年的租约，租用约 10 万枚先进 AI 芯片，这些芯片部署在东南亚的多个数据中心，这也是腾讯史上规模最大的海外租赁交易。据报道约 30%的款项需要预付，这批算力将用于加速腾讯的 AI 模型与智能体工具开发。 这笔交易表明，在美国出口管制之下，中国科技巨头可以通过在海外租用算力而非直接购买芯片，继续扩展前沿 AI 训练——相关规则禁止直接购买，但并未禁止海外租赁。它同时标志着数十亿美元级别的超大规模 GPU 算力需求正在形成，将重塑东南亚乃至全球的云服务与数据中心经济格局。 涉及的芯片属于中国企业无法直接采购的先进加速器类型，且该安排据称要求预付约 30%的总款项，意味着在算力交付前就要投入大笔现金。租约覆盖东南亚多个数据中心、为期五年，这使腾讯在相当程度上依赖跨境数据传输链路以及甲骨文获取并保障算力供应的能力。

telegram · zaihuapd · 12月1日 09:18

**背景**: 自 2022 年以来不断收紧的美国出口管制，使中国企业在没有美国政府许可的情况下无法购买 H100、H200 以及 Grace Blackwell 系统等英伟达顶级加速器，这促使中国企业通过囤货、走私或在海外租用算力等方式获取资源。甲骨文运营着快速增长的云基础设施业务（OCI），按小时出租 GPU 算力，因此成为受限市场之外寻求算力的企业天然的交易对手。以微信和游戏业务著称的腾讯，一直在竞相打造有竞争力的大语言模型和 AI 智能体工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/graphics/2025-china-data-centers-nvidia-chips/">China Wants to Use 115,000 Banned Nvidia Chips to Fulfil Its AI...</a></li>
<li><a href="https://fastgpu.co/vs/lambdalabs-vs-oci">Lambda vs Oracle Cloud : GPU prices, billing and egress... | FastGPU</a></li>
<li><a href="https://www.tweaktown.com/news/106623/nvidia-gb200-ai-servers-smuggled-into-china-despite-their-two-ton-weight/index.html">NVIDIA GB200 AI servers smuggled into China , despite their two-ton...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#export controls`, `#Tencent`, `#Oracle`, `#GPU compute`

---