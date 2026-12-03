---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 35 条内容中筛选出 9 条重要资讯。

---

1. [开源权重模型落后多少？Raschka 的差距分析引发激烈争论](#item-1) ⭐️ 8.0/10
2. [Tailscale v1.106 为 WireGuard 网状网络引入混合后量子密钥交换](#item-2) ⭐️ 8.0/10
3. [MiniMax-M4 发布：2.74 万亿参数开源多模态 MoE，宣称在华为芯片上取得高性能](#item-3) ⭐️ 8.0/10
4. [Cloudflare 承诺在 2027 年实现全面抗量子加密](#item-4) ⭐️ 8.0/10
5. [《科学》博客呼吁停止“X 年内治愈癌症”的承诺](#item-5) ⭐️ 8.0/10
6. [misa77 声称解压速度最高达 zstd 三倍且压缩率更优](#item-6) ⭐️ 8.0/10
7. [Adobe 停用 Acrobat Pro 2020 永久许可证，引发用户强烈不满](#item-7) ⭐️ 8.0/10
8. [八大科技巨头联合支持 NIST 后量子密码标准，呼吁加速迁移](#item-8) ⭐️ 8.0/10
9. [MiniMax 开源发布 M3 模型：100 万 token 上下文、原生多模态与 MSA 稀疏注意力](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [开源权重模型落后多少？Raschka 的差距分析引发激烈争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇题为《开源权重模型落后多少？》的新博文，通过基准测试对比分析了开源权重模型与闭源前沿 AI 模型之间的性能差距。该文章在 Hacker News 上引发了大规模讨论（约 358 个赞同、296 条评论），评论者对他估计的落后时间提出质疑，认为真实差距更接近 6 至 7 个月。 开源与闭源之间差距的大小，决定了企业、研究者和个人开发者究竟能现实地自托管具备竞争力的 AI，还是必须向少数几家前沿实验室租用。由于开源权重发布常被用来对冲供应商锁定和涨价风险，哪怕只落后几个月，也会对整个生态的成本结构与议价能力产生实际影响。 文章的技术论证建立在基准测试之间的横向比较上，而评论者指出这类比较对“以哪个模型作为参照点”极为敏感——有人称某个顶尖中国开源模型已几乎追平某款近期闭源发布，因此落后时间应为 6 至 7 个月，而非文章暗示的更大差距。还有人指出文章低估了一些不对称因素，例如闭源实验室在算力资源上的巨大优势，以及西方实验室的能力曲线出现陡峭化、而开源模型尚未呈现类似趋势的迹象。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开源权重模型是指训练好的权重被公开发布的模型，任何人都可以下载并在自己的硬件上运行，但训练代码和数据未必一并开放——按照开源促进会（OSI）的定义，这与完全开源的人工智能是有区别的。相比之下，闭源前沿模型只能通过 API 或托管产品访问。开源与闭源之间的差距通常用标准化基准来衡量，例如面向编程的 SWE-bench、面向专家级科学问题的 GPQA Diamond，以及面向广域知识与推理的 MMLU-Pro，各类排行榜会在数百项此类测试上追踪数百个模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://benchlm.ai/">LLM Leaderboard & AI Model Benchmarks — Dec 2026 | BenchLM</a></li>
<li><a href="https://www.digitalapplied.com/blog/open-weight-vs-closed-source-ai-models-q2-2026">Open - Weight vs Closed -Source AI Models 2026: Gap Analysis</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论区的整体情绪对文章的论述框架持怀疑态度：多位评论者认为“竞赛”叙事高估了基准分数差异的重要性，并指出只要配合恰当的防护措施，两年前的模型对许多任务已经足够。另一些人反驳文章对落后时间的估计，认为差距为 6 至 7 个月，并指出闭源实验室反而更多地从开源模型的创新中获益，例如 DeepSeek-R1 论文提出的 GRPO 大幅降低了内存需求。还有开发者给出了务实的反例：配合提示缓存（prompt caching）的廉价开源模型如今已能覆盖他们几乎全部的日常工作，前沿模型订阅变得没有必要。

**标签**: `#open-weight-models`, `#LLM-benchmarks`, `#AI-competition`, `#open-source-AI`, `#model-performance`

---

<a id="item-2"></a>
## [Tailscale v1.106 为 WireGuard 网状网络引入混合后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布了 1.106 版客户端，在其基于 WireGuard 的网状网络协议栈中引入了混合后量子密钥交换。这意味着 Tailscale 连接现在会把传统椭圆曲线密钥交换与后量子算法结合使用，即便未来量子计算机攻破了经典算法部分，会话密钥依然保持安全。 这是主流网状 VPN 中最早落地并大规模部署的后量子升级之一，把后量子密码学从论文推进到了日常开发者工具中。它对需要长期保密的数据尤为关键，因为攻击者可以今天就录下加密流量，等量子计算机成熟后再解密。 此次升级提供的是抗量子的临时密钥交换，而非 WireGuard 的 Noise 握手中所有安全属性都实现后量子化——身份认证仍依赖传统椭圆曲线密码学，因此该密钥交换在理论上仍可能遭受中间人攻击。有评论者指出，这与 Signal 的 PQXDH 类似，后者同样在认证环节依赖 X25519。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: WireGuard 的安全隧道构建在 Noise 协议框架之上，这是一个公有领域的密码学框架，用于基于 Diffie-Hellman 密钥交换原语构造安全协议；WhatsApp、Lightning 和 WireGuard 都使用它。混合后量子密钥交换指的是同时运行 X25519 之类的经典算法和后量子算法（例如 ML-KEM），并将两者的输出混合，因此只要其中一方未被攻破，安全性就得以维持。紧迫性来自“先存储、后解密”（harvest-now-decrypt-later）威胁模型：攻击者今天截获加密数据并存起来，等量子解密变得可行时再还原内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Noise_Protocol_Framework">Noise Protocol Framework - Wikipedia</a></li>
<li><a href="https://qsentinel.com/knowledge-base/post-quantum/harvest-now-decrypt-later-the-quantum-threat-you-face-today/">Harvest Now Decrypt Later : The Quantum Threat You Face Today</a></li>
<li><a href="https://radar.cloudflare.com/post-quantum">Post - Quantum Encryption Worldwide | Cloudflare Radar</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论技术性强且总体正面：tptacek 指出这一改动带来了抗量子的临时密钥，而中间人攻击并不属于“先存储、后解密”的威胁范围；thadt 则表示不依赖椭圆曲线的认证方式仍未解决，并提到 Signal 的 PQXDH 在认证上仍用 X25519。其他人称赞 Tailscale 的易用性，也有怀疑者把量子时限比作“千年虫”，并批评整个行业拖到最后一刻才着手迁移。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#network security`, `#key exchange`

---

<a id="item-3"></a>
## [MiniMax-M4 发布：2.74 万亿参数开源多模态 MoE，宣称在华为芯片上取得高性能](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 MiniMax-M4 技术报告，这是一个开放权重、原生多模态的混合专家（MoE）模型，总参数 2.74 万亿，每 token 激活 660 亿参数，上下文窗口达 100 万 token。官方称其在长周期编程和智能体任务上位居开源模型前列，并称部署在华为昇腾 950DT 与平头哥镇岳 M890 SuperNode 上时，单芯片解码吞吐达 1589 tokens/s、每用户 100 tokens/s，约为在 NVIDIA GB300 上运行 Kimi K3.1 的 3 倍。 这些能效宣称之所以重要，是因为它暗示在纸面规格落后于 NVIDIA 的国产加速器上也能实现很有竞争力的服务成本，这对于正在评估替代 NVIDIA 推理栈的机构意义重大。同时，一个 2.74 万亿参数的多模态模型配以详尽技术报告发布，也抬高了国内实验室的开放程度门槛，而其长上下文与智能体定位正对准企业当前最迫切的工作负载。 该对比是在固定 100 tokens/s 输出速度下进行的，MiniMax 指出昇腾 950DT 的高带宽内存（HBM）容量只有 GB300 的 50%、算力仅为其 13%，因此优势来自模型与系统的协同设计而非硬件本身。值得注意的是，报告发布时模型权重尚未公开；社区成员也提醒，此前的 MiniMax M2、M3 疑似过拟合基准测试，在实际编程场景中表现不及预期。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）模型的参数总量远大于每个 token 实际使用的参数：路由器会为每个输入只激活部分专家子网络，因此总参数可以非常庞大，而推理成本取决于小得多的激活参数——在这里是 2.74 万亿中的 660 亿。“原生多模态”指模型从一开始就在文本、图像等多种模态上联合训练，而不是在纯文本模型外挂一个视觉编码器；“开放权重”则意味着训练好的权重可以下载，但通常附带使用限制，不等于完全开源。NVIDIA 的 GB300 是基于 Blackwell 世代的旗舰 AI 系统，华为昇腾系列是其在中国的对应产品，而高带宽内存（HBM）容量与算力是衡量芯片服务大模型速度的常用标尺。模型与系统协同设计，是指针对目标硬件的内存、带宽和互联限制来调整架构选择，使部署后的模型运行成本更低。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf">MiniMax - M 4 /docs/ MiniMax _ M 4 _ Technical _ Report .pdf at main...</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing & Providers | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: 评论者对华为芯片上的能效数据印象深刻，有人称这一结果“离谱”，并打趣说黄仁勋对国产硬件的担忧是有道理的。但怀疑同样存在：一位用户表示 M2 和 M3 严重过拟合基准测试，实际使用中远不如 Kimi K2.7 和 K3/K3.1，提醒大家对 M4 保持谨慎；也有人称赞该技术报告在广度和深度上超出一般开源模型报告，尤其是对强化学习部分的详述。

**标签**: `#LLM`, `#Mixture-of-Experts`, `#open-weight`, `#multimodal`, `#Huawei`

---

<a id="item-4"></a>
## [Cloudflare 承诺在 2027 年实现全面抗量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布了“Project Quantum Leap”计划，目标是在 2027 年前让其整个网络和产品体系全面实现抗量子加密，逐步淘汰 RSA 与椭圆曲线密码学，改用抗量子算法。这一声明给出了明确的时间节点，而不是模糊、渐进的迁移路线。 由于 Cloudflare 作为 CDN、DNS 解析器和反向代理承载了互联网的相当大一部分流量，它的时间表实际上会成为众多网站、浏览器和企业客户的事实迁移基准。一个全面抗量子的边缘网络，意味着在量子计算机真正能攻破现有密码之前数年，抗量子 TLS 就会成为可观测到的互联网流量的默认配置。 落地取决于 NIST 标准化的抗量子密钥交换与签名算法（如 ML-KEM、ML-DSA）能否在 TLS 库、浏览器以及客户源站中得到支持，过渡期内预计会采用混合模式，以对冲新方案自身可能存在的缺陷。Cloudflare 并未详细说明性能开销，也未说明如何处理无法协商抗量子算法的老旧客户端；同时，这一声明恰逢业界争论的焦点——更紧迫的驱动力究竟是基于 AI 的密码分析，还是量子硬件本身。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 当今的公钥密码学——RSA 与椭圆曲线方案——依赖整数分解和离散对数问题，而足够强大的量子计算机运行 Shor 算法即可破解这两类问题。NIST 已于 2024 年发布首批三项抗量子密码标准，密码学者之所以推动尽早迁移，是因为存在“先收集、后解密”的攻击：今天被截获的数据，可能在量子硬件成熟后被解密。Mosca 定理把风险定义为“数据需要保密的时间”与“迁移所需时间”之间的差距，这正是多年期迁移计划要在实用量子计算机出现之前就启动的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**社区讨论**: 评论者的怀疑主要针对叙事而非工程本身：多人追问，在尚无实用量子计算机、且 AI 驱动的密码分析被视为更近的威胁时，为何“抗量子”成了核心限定词，并指出抗量子方案是为抵御 Shor 算法而设计，而非抵御 AI。也有人警告不应把某一家厂商的迁移当作去中心化、自主管理安全的替代品，还有评论者引用文章称标准化机构可能被引导采纳被刻意削弱的密码方案。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#quantum computing`, `#web infrastructure`

---

<a id="item-5"></a>
## [《科学》博客呼吁停止“X 年内治愈癌症”的承诺](https://www.science.org/content/blog-post/stop-it-just-stop-it) ⭐️ 8.0/10

《科学》（Science）博客上的一篇评论文章（文中原话为“停下来吧，就此打住”）认为，科学家、科研机构和公司应当停止宣称癌症及其他疾病将在“X 年内”被治愈。该文在 Hacker News 上引发热议，获得约 1187 分和 703 条评论，讨论围绕 AI 炒作、科研经费激励机制以及医学研究的真实瓶颈展开。 这一批评正值 AI 肿瘤学热潮之中——AI 设计药物、诊断工具和临床试验匹配常被宣传为通往治愈的加速器。如果评论者所言属实，即瓶颈并不在于生成候选药物，那么炒作就会把资金和公众耐心从更缓慢、也不那么光鲜的临床试验与现有治疗落地工作中转移走。 评论者指出，结核病已有约 70 年成本低廉的有效疗法，但去年仍导致约 110 万人死亡；他们还认为，大语言模型依赖编译器输出这类可被机器快速验证的反馈回路，而疾病治疗的临床研究无法提供这样的回路。也有人反驳说，作者误把研究者描绘成把精力花在公关宣传而非实际工作上，并指出 2003 年的乐观情绪与当时人类基因组计划刚刚完成密切相关。

hackernews · surprisetalk · 12月3日 12:40 · [社区讨论](https://news.ycombinator.com/item?id=50744748)

**背景**: 《科学》博客长期作为观点平台，供一线科学家批评科研文化；这篇文章属于对“承诺式叙事”的批评传统——即用未来时的保证而非当下的证据来推销研究。Hacker News 是由 Y Combinator 运营的技术类论坛，这类涉及 AI 的文章常被推上首页，本次讨论也演变成对 AI 在医学领域营销方式的一次全面审视。AI 药物发现因有望加快候选药物生成而吸引了大量投资，但每个候选分子仍须经过多年分阶段的临床试验，这一环节成本高昂、进展缓慢，且并未因建模能力提升而明显改变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.labiotech.eu/in-depth/ai-oncology/">The AI boom in cancer: Game-changer or just hype?</a></li>
<li><a href="https://www.cancer.gov/research/resources/ai-cancer-research">AI in Cancer Research - NCI</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0277953616306980">Promissory identities: Sociotechnical representations ...</a></li>

</ul>
</details>

**社区讨论**: 主流情绪是怀疑：仅靠 AI 或更好的科学传播无法解决疾病问题——评论者认为瓶颈在于人体试验和把已知疗法真正送达患者，结核病便是例证。不少人把“我们将在 Y 年内治愈 X”解读为争取经费的话术，还有人建议统计曾经严肃的机构发布耸动标题的频率，以此作为警报指标。也有反对意见认为作者的前提有误：实验室确实在踏实做事，2003 年的乐观源于人类基因组计划，而非市场宣传。

**标签**: `#cancer research`, `#science funding`, `#AI hype`, `#healthcare`, `#HN discussion`

---

<a id="item-6"></a>
## [misa77 声称解压速度最高达 zstd 三倍且压缩率更优](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 8.0/10

该项目以 Show HN 形式发布，是一个名为 misa77 的开源压缩算法。作者声称，在许多类型的数据上，它的解压速度最高可达 zstd 的 3 倍，同时压缩率更好。 如果这些声明能通过独立测试，misa77 对数据库、日志存储和内容分发等读多写少的系统会很有吸引力，因为这类场景中解压的 CPU 开销占主导。它还通过瞄准速度/压缩率权衡曲线上的不同位置，对 zstd 作为默认快速压缩方案的地位构成挑战。 代价在压缩速度：讨论中提到，misa77 在压缩率接近 zstd -2 时压缩速度约为 10 MB/s，而 zstd -2 在 AMD 平台的 lzbench 上约为 350 MB/s。该项目被描述为位于解压吞吐量与压缩率的帕累托前沿，但压缩相当慢，因此更适合读多写少的负载，而非写入密集型场景。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**背景**: zstd（Zstandard）是由 Meta 开发的一种广泛使用的开源压缩算法，专为实时压缩设计，并提供可调级别来在压缩速度与压缩率之间取舍。压缩工具通常处于一个光谱上：更强的设置会产生更小的文件，但消耗更多 CPU；更快的设置则会占用更多带宽或存储。解压速度在读多写少的系统中尤为重要，因为数据写入一次后可能会被解压多次。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/zxgv5/lib-misa77">GitHub - zxgv5/lib- misa 77 : Ridiculously fast decompression at good...</a></li>
<li><a href="https://github.com/meta/zstd">GitHub - meta/zstd: Zstandard - Fast real-time compression algorithm</a></li>

</ul>
</details>

**社区讨论**: 评论者感兴趣，但对这一宽泛声明持怀疑态度。一位正在开发竞品的实现者称，其 Rust 算法解压速度最高可达 zstd 的 6 倍，压缩率和压缩速度大致相当，并批评 misa77 约 10 MB/s 的压缩速度是严重短板；其他人分享了 TurboBench 和 ClickHouse 真实数据集测试链接，还有人提到将 Brotli 优化了 5 到 10 倍。

**标签**: `#compression`, `#algorithms`, `#zstd`, `#performance`, `#open-source`

---

<a id="item-7"></a>
## [Adobe 停用 Acrobat Pro 2020 永久许可证，引发用户强烈不满](https://community.adobe.com/questions-9/adobe-acrobat-pro-2020-perpetual-license-won-t-active-since-today-1658778) ⭐️ 8.0/10

Adobe 突然停用了此前有效的 Acrobat Pro 2020 永久许可证，联系客服的用户被告知“这些永久许可证已不再提供支持”，且官方没有提供任何恢复激活的解决办法。受影响的用户反映，那些已稳定使用多年的安装程序如今无法再激活或重新激活。 永久许可证本应意味着软件可以永久使用，因此厂商远程让有效许可证失效，直接动摇了“一次购买、永久拥有”这一核心承诺。该事件正在加剧关于消费者权益、澳大利亚和欧盟等地区法律救济途径的讨论，也让人们质疑用户是否还能信任任何由厂商控制的激活机制。 Adobe 公布的 Acrobat Pro 2020 停止支持日期是 2025 年 11 月 30 日，但该公告针对的是更新与安全补丁，而非让已购许可证失效，因此用户可能在官方截止日期前数月就失去使用权。由于激活依赖 Adobe 的服务器，一旦激活校验失败，即使本地机器上没有任何改动，已安装的副本也可能变得不可用。

hackernews · JamesHist · 12月3日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50747415)

**背景**: Adobe 过去销售“永久”许可证，即用户一次性付费后可无限期使用某个特定版本，这与需要持续付费的 Creative Cloud 等订阅模式形成对比。Acrobat Pro 2020 是 Adobe PDF 软件最后一个永久授权版本，而且和大多数现代商业软件一样，它依赖在线激活来向 Adobe 服务器验证许可证。当厂商关停这些激活服务器或不再承认某种许可证类型时，无论用户付了多少钱，软件都可能停止工作。

**社区讨论**: 评论者几乎一边倒地表达愤怒：有人呼吁澳大利亚的许可证持有者向 ACCC 投诉，称该机构确实会对这类投诉作出反应；也有人调侃说盗版 Adobe 软件如今应被视为基本人权。少数人推荐了诸如由 AI 工具构建的 ArtCraft 套件等替代方案（但对其可靠性表示怀疑），还有一位设计师将此事与开发者日益依赖少数几家 LLM 云服务商的现象相类比。

**标签**: `#Adobe`, `#software licensing`, `#consumer rights`, `#perpetual licenses`, `#subscription model`

---

<a id="item-8"></a>
## [八大科技巨头联合支持 NIST 后量子密码标准，呼吁加速迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）标准中的算法，并尽快加快迁移进程。与此同时，美国国家安全局于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即启动 PQC 迁移，第一步是清点密码资产，并将 TLS 升级至 1.3 且启用合规的加密配置。 这是主要云厂商、浏览器厂商、AI 公司与平台厂商首次公开就同一迁移时间表达成一致，实际上把 NIST 的 PQC 标准变成了整个互联网的事实性采购要求。美国国家安全局的公告进一步提高了紧迫性，表明 P-256、Ed25519 等 256 位椭圆曲线将不再被国家安全系统接受，这将迫使企业和供应商着手规划替代方案，而不再只是做实验性尝试。 密码工程师 Filippo Valsorda 对公告的解读认为，该指导意见实际上将 256 位椭圆曲线（P-256 以及 Curve25519/X25519/Ed25519 家族）排除在外，RSA-3072 与 P-384 只能作为过渡选项，ML-DSA 和 ML-KEM 才是真正的迁移目标。由于 TLS 1.3 的密钥协商机制需要与 TLS 1.2 分开配置，运营方必须显式启用混合后量子密钥交换，而不能依赖现有的密码套件默认值。

telegram · zaihuapd · 12月3日 04:50

**背景**: 后量子密码学指的是能够抵御未来量子计算机攻击的算法，因为 Shor 算法可以让足够大的量子计算机直接攻破 RSA 和椭圆曲线密码。NIST 已于 2024 年 8 月 13 日最终确定首批三项 PQC 标准：用于密钥封装的 FIPS 203（ML-KEM）、用于数字签名的 FIPS 204（ML-DSA），以及基于哈希的无状态签名 FIPS 205（SLH-DSA）。其紧迫性来自“先收集、后解密”攻击，即对手现在先记录加密流量，寄希望于量子硬件成熟后再进行解密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">Immediate Actions to Push Toward Post - Quantum</a></li>
<li><a href="https://www.zerotier.com/blog/nist-post-quantum-standards/">ZeroTier | RSA Is on Borrowed Time: What ML - KEM , ML - DSA , and...</a></li>
<li><a href="https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/">Why the NSA wants you to hurry | Unmitigated Risk</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#security`, `#NIST-standards`, `#industry-announcement`, `#TLS`

---

<a id="item-9"></a>
## [MiniMax 开源发布 M3 模型：100 万 token 上下文、原生多模态与 MSA 稀疏注意力](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax 正式发布开源模型 M3，采用自研的全新 MSA（MiniMax Sparse Attention，稀疏注意力）架构，支持最高 100 万 token 的上下文窗口，并可原生处理图片、视频和桌面操作类输入。官方称其在编程评测 SWE-Bench Pro 上得分 59%，超过 GPT-5.5 和 Gemini 3.1 Pro，同时在多模态 OmniDocBench 与 Agent 评测 Claw-Eval 上达到领先水平。 M3 被称为国内首个同时具备超长上下文、前沿编程能力和原生多模态能力且开源的模型，这降低了希望做长文档、智能体或屏幕理解类任务的团队的门槛，无需再依赖昂贵的闭源 API。若这些评测成绩经独立验证成立，那么一个可公开下载的模型就直接站到了编程智能体赛道顶级闭源旗舰的竞争位置上。 MSA 是构建在 GQA（分组查询注意力）之上的块级稀疏注意力：轻量的 FP4 精度「Lightning Indexer」索引分支为每个 GQA 分组打分并挑选 Top-k 的 KV 块，只有被选中的块才进入精确注意力计算，从而在百万 token 上下文下把单 token 计算量降至全注意力的约 1/20，复杂度为 O(n×k)。需要说明的是，所有核心成绩均来自 MiniMax 官方自述，发布时尚未见到 SWE-Bench Pro、OmniDocBench 或 Claw-Eval 结果的独立复现。

telegram · zaihuapd · 12月3日 13:37

**背景**: 上下文窗口大小决定了模型一次能「看到」多少文本、代码或对话内容；做到 100 万 token 之所以困难，是因为标准全注意力随序列长度呈平方级增长，因此各家实验室普遍采用稀疏注意力或线性注意力变体来控制推理成本。SWE-Bench Pro 是衡量模型能否修复真实代码仓库问题的软件工程评测，Claw-Eval 则评估智能体能否真正完成多步骤任务，二者常被用作衡量实际智能体可用性的代理指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2606.13392">[2606.13392] MiniMax Sparse Attention - arXiv.org</a></li>
<li><a href="https://blog.csdn.net/weixin_44822948/article/details/162249642">MiniMax M3 MSA稀疏注意力架构深度解析：百万Token上下文如何做到1/20...</a></li>
<li><a href="https://benchlm.ai/benchmarks/claw-eval">Claw - Eval Leaderboard & Scores — November 2026 | BenchLM.ai</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source models`, `#long context`, `#multimodal`, `#benchmarks`

---