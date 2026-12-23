---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 35 条内容中筛选出 8 条重要资讯。

---

1. [SpaceX 星舰第 16 次试飞同时捕获助推器与飞船](#item-1) ⭐️ 9.0/10
2. [SGLang 发布 v1.0.1 里程碑版本：2256 个 PR、新增大量模型支持](#item-2) ⭐️ 8.0/10
3. [Mistral 推出 Discovery 计划，携手 CERN、ASML、三星将前沿 AI 交到科学家手中](#item-3) ⭐️ 8.0/10
4. [Aurora Silicon 发布支持 Apple Silicon M1 至 M6 的 Linux 测试版](#item-4) ⭐️ 8.0/10
5. [Anthropic 在 GitHub 发布 221 篇由 Claude 生成的密码学研究笔记](#item-5) ⭐️ 8.0/10
6. [Git 2.98 发布，版本号从 2.56.1 跳号为 Git 3.0 铺路](#item-6) ⭐️ 8.0/10
7. [Samba 修复 CVSS 9.8 漏洞：匿名攻击者可窃取密码哈希](#item-7) ⭐️ 8.0/10
8. [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SpaceX 星舰第 16 次试飞同时捕获助推器与飞船](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 9.0/10

2026 年 12 月 22 日，SpaceX 的星舰第 16 次试飞从得克萨斯州星舰基地升空，发射塔的巨型“筷子”机械臂先后捕获了超重型助推器和星舰上面级，这是轨道级运载火箭首次在单次飞行中把两级全部完整回收。BBC、CNN 和 Space.com 的直播报道都将此次成功称为“双捕获”尝试的胜利。 把两级都回收回来，是走向完全、快速可重复使用发射系统的关键一步，也是将入轨成本从航天飞机约每公斤 54500 美元、猎鹰 9 号约每公斤 2720 美元的水平，压低到业内预测的每公斤 100 美元以下的前提条件。如果星舰能够以接近民航式的周转频率频繁飞行，卫星发射、登月与火星计划乃至整个商业航天经济的格局都将被重新改写。 塔臂捕获省去了着陆支腿，从而减轻了重量，并让助推器可以直接被放回发射台架上；在此次飞行之前，这座塔的机械臂已经捕获过三枚助推器和一枚上面级（即第 15 次试飞的飞船捕获），另有几枚助推器因自动检查判定不合格而被改道坠海。有 Hacker News 用户估算，本次飞行消耗的甲烷和氧气推进剂价值约 100 万美元，而送入近地轨道的载荷约为 60000 公斤，仅计算燃料相当于每公斤约 17 美元——但这个数字并未计入翻修、地面作业和硬件摊销成本。

hackernews · iamronaldo · 12月22日 19:46 · [社区讨论](https://news.ycombinator.com/item?id=51012156)

**背景**: 星舰是 SpaceX 的两级完全可重复使用运输系统，包括装有多达 33 台猛禽发动机的超重型助推器和星舰上面级，二者在得克萨斯州星舰基地约 146 米高的钢制发射塔上完成堆叠。与传统的着陆支腿不同，助推器和飞船都由塔上的成对机械臂在空中直接抓住，这套机构是 SpaceX 在多次试飞中逐步打磨的。该构型定位于向近地轨道、月球和火星运送乘员与货物，而实现完全重复使用还有赖于在轨推进剂转移来为上面级补加燃料。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scienceabc.com/innovation/how-spacex-mechazilla-chopstick-arms-catch-falling-rocket-booster">How Do SpaceX's "Chopstick" Arms Catch A Falling Rocket Booster?</a></li>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://spacedaily.com/t-launch-cost-shuttle-reusable-rockets-starship-below-100-per-kg/">Sending a kilogram to orbit cost roughly $55,000 in the Space Shuttle...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（568 条评论、1006 分）几乎一边倒地表示祝贺，有人把这个时刻与莱特兄弟在基蒂霍克的首飞相提并论，并指出当入轨成本“只剩下燃料钱”时世界将被改变。讨论很快转向技术层面：用户推算了只算燃料的每公斤成本（近地轨道约每公斤 17 美元，并与航天飞机、猎鹰 9 号的粗略数字对比），还谈到规模化生产甲烷和氧气所需的空气、水和能源。也有人提供历史视角，指出从最初的 BFR 设计算起星舰项目只有约九年，并回忆当年“一枚助推器塞 33 台发动机”曾被认为是鲁莽之举，因为苏联 N1 火箭的 30 台发动机曾屡屡导致爆炸。

**标签**: `#spacex`, `#starship`, `#reusable-rockets`, `#aerospace`, `#spaceflight`

---

<a id="item-2"></a>
## [SGLang 发布 v1.0.1 里程碑版本：2256 个 PR、新增大量模型支持](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

sgl-project/sglang 团队发布 v1.0.1，这是一个聚合了来自 485 位贡献者的 2256 个 PR 的重要里程碑版本。该版本新增了对大量 LLM、VLM、扩散模型和 VLA 模型的服务支持，包括 Qwen4-35B-A3B、Mistral-Large-4、腾讯 Hy4/Hy4-flash、Amazon Ergo、NVIDIA Nemotron 3.5（Parse、Decision、Rerank）、Ideogram 4.6 和 Vidu S3 等，同时还包含数十项性能与易用性改进。 跨过 v1.0 门槛说明 SGLang 已从面向研究的结构化生成语言成长为生产级服务框架，而新模型支持的广度意味着部署最新开源模型的团队可以立即采用，无需等待上游集成。由于推理引擎直接决定规模化部署时的 GPU 利用率与成本，本次发布在 H200、B200、GB300、MI355X 等硬件上的吞吐与显存收益对所有生产环境中的模型服务方都具有实际意义。 该版本新增免训练的中层循环模式（`--training-free-loop`），可让 gpt-oss-20b 在低推理努力下 AIME 2025 得分提升 7.6 分，同时推理 token 用量增加约 40%；`--quantization nvfp4_online` 现已支持稠密模型，无需预先转换即可直接以 NVFP4 部署 BF16 或 FP8 权重——Qwen3.6-27B 在单张 B300 上解码速度快 1.8 倍，显存占用从 51 GB 降至 19 GB。其他改进包括：Kimi-K3.1 在 GB300 上的 prefill 提速约 12%，Muse Spark Open 在 8 卡 H200 的多轮智能体负载下吞吐提升 1.8 至 2.2 倍，DeepSeek-V4.1-Flash 在 AMD MI355X 上处理 128K token 提示词的 prefill 速度翻倍，FlashInfer CuTe DSL 与 MegaMoE 后端的 NVFP4 MoE 模型在 prefill 阶段启用 CUDA graphs，以及仍处于 alpha 阶段的 `sglang serve <model>` 命令可根据硬件自动推荐 Cookbook 中的启动命令。需要注意的是，v1.0.1 依赖 PyTorch 2.15 与 CUDA 13.4，需通过预发布版和额外索引地址安装。

github · Fridge003 · 12月22日 05:08

**背景**: SGLang 是一个面向大语言模型与多模态模型的开源服务框架，它将前端编程语言与运行时系统协同设计，让开发者可以表达链式生成、控制流和多模态逻辑，而后端负责分离式 prefill/decode、投机解码、并行策略以及零开销调度器等优化。像 SGLang 这样的推理引擎位于应用与 GPU 之间，负责把传入请求转化为高效的 GPU 负载；在基准测试中，它通常在高并发场景下处于 vLLM 与 TensorRT-LLM 之间。该项目还维护一份 Cookbook，提供覆盖多种硬件、面向 LLM、视觉语言模型和扩散模型的逐模型部署配方，这也是为什么发布说明中每新增一个模型都会附带相应的 cookbook 链接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl-project/sglang: SGLang is a high-performance ... GitHub - sgl-project/sgl-cookbook: Cookbook of SGLang ... SGLang – Fast, Open-Source LLM & Multimodal Serving Framework SGLang Cookbook Multimodal Model Support | mingfeima/sglang | DeepWiki</a></li>
<li><a href="https://docs.sglang.io/cookbook/intro">SGLang Cookbook - SGLang Documentation</a></li>
<li><a href="https://www.yottalabs.ai/post/best-llm-inference-engines-in-2026-vllm-tensorrt-llm-tgi-and-sglang-compared">Best LLM Inference Engines (2026): vLLM, SGLang ... | Yotta Labs</a></li>

</ul>
</details>

**标签**: `#sglang`, `#LLM inference`, `#model serving`, `#release notes`, `#open source`

---

<a id="item-3"></a>
## [Mistral 推出 Discovery 计划，携手 CERN、ASML、三星将前沿 AI 交到科学家手中](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral AI 宣布推出 Mistral Discovery 计划，目标是把前沿 AI 模型交到科研人员和产业伙伴手中。通过与法国国家科学研究中心（CNRS）、INRIA、多所大学、CERN、ASML 和三星建立合作，Mistral 表示将在科学与产业领域打造新的研究工具，同时让合作伙伴最棘手的难题反哺自身的研究工作。 这些合作让 Mistral 在科研与工业研究领域获得了可信的立足点，而这正是各大前沿实验室争夺真实场景验证与数据的战场。这也进一步强化了 Mistral 作为欧洲“主权 AI”提供商的定位，成为区别于美国和中国 AI 厂商的替代选择。 Mistral 将该计划描述为一个双向循环：合作伙伴获得先进的研究工具，而他们最难的课题则反过来影响 Mistral 未来的模型研发方向。公告中并未详细说明模型访问方式、许可条款或时间表，而 Mistral 自身的资料将其前沿模型系列描述为开放权重模型。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**背景**: Mistral AI 是一家法国初创公司，已成为欧洲前沿 AI 的代表，以发布开放权重模型著称——这类模型的训练参数任何人都可以下载并在本地运行，与只能通过 API 访问的封闭系统形成对比。该公司主打“主权 AI”卖点，强调数据留存于机构内部、算力私有且生产系统可审计，这与欧洲科研机构和受监管行业的诉求高度契合。前沿模型是指在当前 AI 能力最前沿、能力最强的通用系统，这一概念本身是逐年变化的目标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/research/">Mistral Models & AI Research | Open-Weight Frontier Models</a></li>
<li><a href="https://en.wikipedia.org/wiki/Mistral_AI">Mistral AI - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上对 Mistral 持正面态度，称赞其极小的“nano”模型拥有惊人的能力，并看重 Mistral 作为美中两大阵营之外的“第三极”价值，有爱好者将其与 Qwen 相提并论并给出好评。也有人指出该项目与 OpenAI 的 Voyager 计划相似，认为关键差异在于公众认知与信任，还有一些此前没听说过 Mistral 的新读者询问这是否是近期才兴起的公司。

**标签**: `#AI`, `#Mistral`, `#LLM`, `#scientific research`, `#open weights`

---

<a id="item-4"></a>
## [Aurora Silicon 发布支持 Apple Silicon M1 至 M6 的 Linux 测试版](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon 宣布推出测试版（beta），将其 Linux 安装器和经过适配的内核与图形驱动带入覆盖 M1 至 M6 芯片代的 Apple Silicon Mac。该项目表示其安装器支持多个 Linux 发行版，并能让 Mac 的显示屏、扬声器和 Wi-Fi 在 Linux 下正常工作。 Apple Silicon 上的 Linux 长期主要依靠 Asahi Linux 的开创性逆向工程工作，因此出现第二个提供广泛、且不绑定单一发行版的安装器并改善用户体验的项目，将提升整个 ARM Linux 生态的硬件支持水准。这也让 Mac 硬件对希望双启动或长期运行 Linux 的用户成为更现实的选择。 该版本仍处于测试阶段：社区测试者反馈 M1、M4 和 M5 Max 机型已可日常使用，深度睡眠正常、续航表现良好，但 M3 机型在游戏方面尚不出色，M6 Mac Mini 还需要针对显示和 GPU 打一些补丁。此外，有用户对该发行版以 Omarchy 为基础表示抵触。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**背景**: Apple Silicon 系统级芯片没有公开的硬件文档，因此在其上运行 Linux 需要对硬件进行逆向工程；由 Hector Martin 发起的 Asahi Linux 率先开创了这一工作，将内核和相关软件移植到 Apple Silicon Mac 上。Aurora Silicon 是一个较新的项目，目标是提供从安装到日常使用的完整 Linux 体验，并表示也在开发让 Windows 能直接在 Apple Silicon 上运行所需的驱动。Apple 于 2026 年 8 月发布的 M6 是其首款基于 TSMC 2nm 工艺的芯片，因此对其最新一代产品的支持格外引人关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute/">Apple introduces M6 and M5 Ultra for a big leap in ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体非常正面，测试者称内测版和测试版速度快、续航好，如今已可日常使用。也有人对以 Omarchy 为基础表示不满，称会等待支持 M5 的其他分支版本；另有评论者认为，Asahi Linux 拒绝接受由 LLM 生成的代码，已经使其落后于人。

**标签**: `#linux`, `#apple-silicon`, `#arm`, `#open-source`, `#asahi-linux`

---

<a id="item-5"></a>
## [Anthropic 在 GitHub 发布 221 篇由 Claude 生成的密码学研究笔记](https://github.com/anthropics/crypto-notes) ⭐️ 8.0/10

Anthropic 在 GitHub 上公开了名为 anthropics/crypto-notes 的仓库，其中收录了 221 篇借助 Claude 生成的密码学研究笔记，主题涵盖可验证的密码学函数下界、哈希签名验证开销等。部分笔记给出了形式化命题，例如编号 000012 的笔记声称证明了验证无状态哈希签名的计算量下界，以及 SPHINCS+ 风格签名设备必须向主机发送的字节数下界。 密码学至今仍无法为其标准原语给出被证明的下界，因此这样一批公开、可被逐篇审查的 AI 起草的下界证明，既是 AI 辅助研究的新颖产物，也是检验学术界如何审核机器生成数学成果的天然样本。由于内容全部公开在 GitHub 上，任何人都能直接核查定理陈述，判断这些结果是真正有意义的结论，还是仅仅很弱的渐近式断言。 评论者指出仓库自带的索引文件相当简陋，于是自行在其上搭建了可全文检索的索引和排序摘要；他们还指出，笔记中举出的那个界——使用需 n 个门、破解需超过 n(log n)^c 个门——对于真正的密码学而言过于微弱，说明不了任何实际问题。这些笔记是研究风格的文稿，而非经过机器形式化验证的证明，其正确性只能依赖人工审阅。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**背景**: 现代密码学的一个核心缺口在于：安全性几乎总是被假设而非被证明——我们相信大整数分解等问题很难，却没有无条件的证明，因此下界是长期追求的目标。诸如可验证随机函数下界之类的相关工作表明，要证明“可验证性本身会带来额外代价”非常困难，而这正是 crypto-notes 试图给出的那类命题。像 SPHINCS+ 这样的哈希签名是无状态的后量子签名方案，其验证开销直接影响区块链验证等应用，因此验证成本是一个具有现实意义的研究目标。Claude 是 Anthropic 的大语言模型，该仓库被呈现为在其协助下产出的研究笔记。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2022/762">The Price of Verifiability: Lower Bounds for Verifiable ...</a></li>
<li><a href="https://people.inf.ethz.ch/dhofheinz/pdf/conf/tcc/BrandtHKU22.pdf">The Price of Veriﬁability: Lower Bounds for Veriﬁable Random ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论颇为务实而非一味追捧：有人因自带索引过于简陋而自行搭建了全文检索索引（并打趣说 Claude 不会允许这种取巧，所以改用了 Gemini），有人发布了 221 篇笔记中 187 篇的排序摘要，还有人好奇 Claude 是否会拒绝总结这个仓库。另一些人则深入具体笔记，审慎地指出其中举例的下界对真正的密码学而言过于微弱、缺乏实际意义，但也承认寻找可验证下界本身确实是一个真实的开放问题。

**标签**: `#cryptography`, `#LLM research`, `#formal verification`, `#lower bounds`, `#AI-assisted research`

---

<a id="item-6"></a>
## [Git 2.98 发布，版本号从 2.56.1 跳号为 Git 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 8.0/10

Git 2.98 已发布，包含 707 个非合并提交，提升了向大型仓库推送的速度，并改善了通过 alternates 机制共享对象的仓库性能，同时为 `git history` 新增了 squash 子命令。版本号从 2.56.1 直接跳至 2.98，是有意释放 Git 3.0 临近的信号，按计划 2.99 之后将推出 3.0。 Git 支撑着几乎所有现代软件开发，因此针对大型仓库推送以及 alternates 共享对象仓库的性能改进，会直接影响单体大仓库和大量 fork 的托管平台。异常的版本号跳跃是一份路线图信号：Git 3.0 预计会让新仓库默认使用 SHA-256 与 reftable，并在从源码构建时要求 Rust。 3.0 这一里程碑将使通过 `git init` 创建的新仓库默认采用 SHA-256 对象格式与 reftable 引用后端，而 Git 方面表示并无淘汰现有 SHA-1 对象格式的计划。发布说明还提到 3.0 从源码构建将需要 Rust，且 3.0 的具体发布时间尚未公布。

telegram · zaihuapd · 12月22日 05:53

**背景**: reftable 是一种新的引用存储后端，已在 Git 2.45 中合入上游；它取代了传统的“每个引用一个文件”的布局，在批量操作（例如一次性创建数千个分支）上速度大幅提升，这对代码托管平台尤为重要。SHA-256 是正在被引入、并将成为新仓库默认值的更强哈希算法，因为 Git 的对象名和所有内部引用都是哈希值，而 SHA-1 已被认为不够安全。alternates 机制允许一个仓库通过 `.git/objects/info/alternates` 指向另一个仓库的对象目录，托管服务上的 fork 正是借此避免重复存储大量提交与树对象历史。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://git-scm.com/docs/reftable">Git - reftable Documentation</a></li>
<li><a href="https://about.gitlab.com/blog/a-beginners-guide-to-the-git-reftable-format/">A beginner's guide to the Git reftable format</a></li>
<li><a href="https://stackoverflow.com/questions/36123655/what-is-the-git-alternates-mechanism">What is the Git " alternates mechanism"? - Stack Overflow</a></li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#release`, `#open source`, `#tooling`

---

<a id="item-7"></a>
## [Samba 修复 CVSS 9.8 漏洞：匿名攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 团队发布 4.25.4、4.24.11 和 4.23.15 版本，修复 CVE-2026-125632。该漏洞评分为 CVSS 9.8，属于无需认证的内存泄露缺陷，影响自 3.4.0 以来的所有版本。匿名攻击者每次请求最多可读取 8 KiB 服务器内存，从而窃取 NT 密码哈希，甚至可能完全接管域控制器。 由于该漏洞无需任何凭据即可利用，且已在 Samba 中存在十余年，任何暴露在网络中的 Samba 服务器或 Active Directory 域控制器都可能成为攻击目标，因此对数量庞大的 Linux/Unix 文件服务器和 AD 域控制器用户而言，打补丁十分紧迫。更麻烦的是，已泄露的哈希在升级后依然有效，所以修复措施必须包括轮换凭据。 设置“restrict anonymous = 2”只能阻止匿名攻击，对已认证的攻击者无效，因此安装补丁才是唯一有效的修复方式。怀疑已被攻击的管理员应更换受影响的密码，包括域控制器的机器账户密码，在 Active Directory 域中还应更换 krbtgt 密码（需更换两次）。

telegram · zaihuapd · 12月22日 06:31

**背景**: Samba 是 SMB/CIFS 协议的标准开源实现，使 Linux 和 Unix 系统能够与 Windows 客户端共享文件和打印机，并可充当 Active Directory 域控制器。在 Active Directory 中，密码哈希和机器账户密码会在身份验证检查期间驻留在服务器进程内存里，因此 Samba 的 RPC 服务中出现内存泄露缺陷时，攻击者只需发送一个构造的请求就可能将其读出。窃取到的 NT 哈希随后可用于通过 SMB 认证，包括以域控制器上管理员身份登录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://thecybersecguru.com/exploits/samba-domain-takeover-cve-2026-125632-cve-2026-135113/">Critical Samba Flaws: Domain Takeover, No Password Needed ...</a></li>
<li><a href="https://cybersecuritynews.com/samba-discloses-vulnerabilities/">Samba Discloses 15 Vulnerabilities Enabling Domain Takeover ...</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#CVE`, `#Samba`, `#SMB`

---

<a id="item-8"></a>
## [美国堪萨斯州因失业保险系统遭 AI 网络攻击宣布进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

2026 年 12 月 21 日，美国堪萨斯州州长劳拉·凯利宣布该州进入灾难紧急状态，并签署行政令临时放宽失业金补报期限，以应对一起迫使失业保险系统下线的 AI 网络攻击。州劳工部表示，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能已经外泄。 这是一起影响重大的关键基础设施安全事件：AI 驱动的攻击不仅让一个州的福利申领系统下线，还触发了正式的紧急状态声明，并可能导致多年申领者的敏感身份与金融信息外泄。行政令称已有 30 多个州的失业保险系统受到此类攻击影响，美联社也报道了联邦层面的调查，这意味着其影响可能远超堪萨斯州，波及依赖这些系统领取工资和失业金的广大劳动者。 堪萨斯州称攻击已得到控制，但系统全面恢复的时间表尚未确定，潜在的数据泄露窗口覆盖了约八年的申领记录。美联社报道称受影响州的数量至少为 17 个，其中至少 7 个州从 12 月 4 日前后起下线了失业金网上门户；其他州如南卡罗来纳州披露的泄露范围相对有限，仅涉及社会安全号码后四位、部分社会安全号码以及约 2400 人的工资信息。

telegram · zaihuapd · 12月22日 12:01

**背景**: 失业保险由各州机构而非联邦政府负责管理，因此每个州都各自运营申领门户并保存本州的申领人数据，这也是一次攻击能同时波及数十个辖区的原因。所谓 AI 驱动的网络攻击，是指利用人工智能或机器学习来自动化并加速攻击的某些环节，例如批量生成欺诈性申领、撰写逼真的钓鱼信息或大规模探测系统漏洞，其成本和速度都远优于纯人工操作。当州政府怀疑系统被入侵时，常见做法是直接下线网上门户，堪萨斯州正是因此在系统停摆的同时签署行政令，为受影响的申领人放宽补报期限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/unemployment-systems-offline-cyberattacks-ai-states-b545275efc95e5df6670ea1ea192e53c">Federal government is investigating AI cyberattacks on states ...</a></li>
<li><a href="https://www.forbes.com/sites/steveweisman/2026/12/10/ai-powered-unemployment-fraud-attack-targets-agencies-in-17-states/">AI-Powered Unemployment Fraud Attack Targets ... - Forbes</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI`, `#critical-infrastructure`, `#data-breach`, `#government`

---