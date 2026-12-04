---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 40 条内容中筛选出 8 条重要资讯。

---

1. [Chrome 将于 2027 年 3 月停止信任 ECDSA P-256 的 CA 密钥](#item-1) ⭐️ 8.0/10
2. [Raschka 分析开放权重模型差距，引发基准争论](#item-2) ⭐️ 8.0/10
3. [Qwen 发布 Qwen4-35B-A3B：面向本地推理的稀疏 MoE 开放权重模型](#item-3) ⭐️ 8.0/10
4. [Cloudflare 宣布将于 2027 年实现全面后量子化](#item-4) ⭐️ 8.0/10
5. [MiniMax-M4 发布：2.74 万亿参数开源多模态 MoE，支持百万级上下文](#item-5) ⭐️ 8.0/10
6. [OpenEuroLLM 发布 Prelude 9B：完全开源的 Apache-2.0 欧洲大模型](#item-6) ⭐️ 8.0/10
7. [AWS 在 re:Invent 2026 发布 Trainium3SR、Trainium4 与 Graviton5](#item-7) ⭐️ 8.0/10
8. [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与 Oracle 联合支持美国后量子密码迁移指导](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Chrome 将于 2027 年 3 月停止信任 ECDSA P-256 的 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 安全博客发文称，Chrome 计划自 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥。凡是证书链锚定在 P-256 CA 上的网站，都需要换发由不使用 ECDSA P-256 密钥的 CA 签发的证书，最好还能符合 CNSA 1.0 规范。 由于 CA 密钥签发的正是浏览器默认信任的证书，这项弃用会沿着信任链向下传导，波及所有挂在该 CA 之下的网站、API 端点与设备，从而引发一轮范围广泛的证书换发。同时它也是整个行业向后量子迁移迈出的实质性一步，表明浏览器厂商已把旧式椭圆曲线 CA 密钥视为风险，而不再是可以接受的默认配置。 该政策针对的是 CA 的签名密钥，而非单个站点的叶子证书，因此运维方必须查清自己的证书挂在哪个 CA 链上，而不是简单地替换自己的密钥类型。公告并未弃用 RSA-2048 的 CA 密钥，而 Chrome 所说的“最好符合 CNSA 1.0”也暗示，P-384 等更大曲线以及后量子混合方案才是它期望的方向。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**背景**: ECDSA P-256（又称 secp256r1）是 NIST 标准化的椭圆曲线，自 2010 年代以来一直是 TLS 证书最常见的部署选项之一，因为它在密钥和签名远小于 RSA 的情况下仍能提供很强的安全性。浏览器维护着一个受信任 CA 的根证书库，网站出示的每张证书都必须能回溯到其中一个根，因此一旦某种 CA 密钥类型被移出信任，建立在它之上的整条证书链都会失效。紧迫性来自量子计算：攻击者今天就可以录下加密流量，等未来出现可用的量子计算机后再解密，这正是业界转向后量子密钥交换的原因——例如把 ML-KEM 与经典曲线组合成混合方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://www.digicert.com/tls-ssl/post-quantum-cryptography">Post Quantum Cryptography | PQC - DigiCert</a></li>

</ul>
</details>

**社区讨论**: 评论者既感兴趣又保持谨慎：有人把此举与 Bruce Schneier 博客中一条据匿名消息源称“ECC P-256 已被攻破”的说法联系起来，但大家普遍将其视为未经证实的猜测而非事实。也有人提到 Mozilla 发布的对等后量子迁移文章，追问为何浏览器都趋向混合方案 X25519MLKEM768，而不是 NSA 偏好的 P-384 加 MLKEM-1024 组合（有人猜测是 MTU 限制所致），还有人关心 secp256k1 是否同样受影响，并提醒浏览器更新根证书库很容易，但物联网、工业设备和车载系统则很难。

**标签**: `#HTTPS`, `#Chrome`, `#cryptography`, `#post-quantum`, `#certificates`

---

<a id="item-2"></a>
## [Raschka 分析开放权重模型差距，引发基准争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇题为“How far behind are open-weight models?”的博客分析，评估开放权重模型与闭源前沿大语言模型之间的性能差距。该文章在 Hacker News 上引发了热烈讨论，获得 679 分和 539 条评论。 这一差距的大小会影响开发者、企业和政策制定者在可获取的开放模型与专有前沿 API 之间做出选择。这场讨论还表明，头条式的基准排名可能掩盖实际可用性、成本以及整个 AI 生态中的信息流动不对称。 评论者对差距估计存在分歧，有人认为约为 6–7 个月，也有人认为接近两年，同时警告基准测试可能被刷分或污染。讨论还提到 DeepSeek R1 中的 GRPO，将其作为闭源实验室受益于开放模型创新的例子。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开放权重模型是公开训练参数的大语言模型，用户可以下载、检查并微调，而闭源前沿模型通常只能通过 API 使用。基准测试是用于比较模型能力的标准化测试，但如果测试数据泄漏到训练中，就可能被刷分或污染。蒸馏——用一个模型的输出训练另一个模型——常出现在开放与闭源的讨论中；评论者还提到与 DeepSeek 推理模型相关的强化学习技术 GRPO，作为被更广泛采用的开放创新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://sentryml.com/posts/llm-benchmarks/">LLM Benchmarks Explained: What the Numbers Mean and Miss</a></li>
<li><a href="https://promptengineering.org/llm-open-source-vs-open-weights-vs-restricted-weights/">Openness in Language Models : Open Source vs Open Weights vs...</a></li>

</ul>
</details>

**社区讨论**: 评论者反驳“竞赛”叙事，认为较旧的模型在许多实际任务中已经够用，基准比较可能产生误导。也有人强调信息流动不对称，指出闭源实验室同样受益于开放创新，并对差距是 6–7 个月还是接近两年存在分歧。

**标签**: `#open-weight-models`, `#llm`, `#ai-benchmarks`, `#model-distillation`, `#ai-industry`

---

<a id="item-3"></a>
## [Qwen 发布 Qwen4-35B-A3B：面向本地推理的稀疏 MoE 开放权重模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 在 Hugging Face 上发布了 Qwen4-35B-A3B，这是一个稀疏混合专家（MoE）模型，总参数量 35B，但每个 token 仅激活约 3B 参数，另配有 20B 的 N-gram 嵌入层和 2B 的多 token 预测（MTP）模块。该模型自带原生 NVFP4 KV 缓存和 100 万 token 的上下文窗口，在 Artificial Analysis 的 Intelligence Index v5.0.2 上得分 25。 由于每个 token 只激活一小部分参数，该模型可以在单块工作站 GPU 上实现很高的吞吐量，评论者认为这让本地部署从爱好者实验迈入了“小型企业”级别。其规模、开放权重以及编码与多模态能力的组合，使它很有可能像 Qwen3.8-27B 那样催生出一个微调生态圈。 一位用户报告称，在 96GB 显存的 RTX 6000 MaxQ 上使用 NVFP4 加 DFlash2、4 路并发、100 万上下文时可达到 438 token/s，换成 FP8 后降至 359 token/s，并称 NVFP4 带来的精度损失在测量误差范围内。Unsloth 已发布带质量图表的 GGUF 量化版本；尽管数据亮眼，该模型在复杂任务的提示遵循上仍不及 Qwen3.8-Flash-Next，在 AA 指数上也低于 Mistral Large 4（26）和 Qwen3.8-Flash-Next（28）。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 混合专家（MoE）模型将总参数量与每个 token 实际消耗的算力解耦：路由机制只激活一小部分专家，因此标为“A3B”的 35B 参数模型每个 token 只做约 3B 模型的计算量，却保留了远多的存储知识。这正是它能在单块 GPU 上跑出高 token/s 的原因；而量化——把权重和 KV 缓存压缩为 NVFP4、FP8 或 GGUF Q4/Q8 等格式——则是让大模型能塞进消费级或工作站显存的关键，代价是少量精度损失。Qwen4-35B-A3B 同时还是多模态的混合思考模型，具备推理模式与快速回复模式，两者使用不同的采样参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/qwen4">Welcome Qwen 4: Cutting-edge intelligence on-device</a></li>
<li><a href="https://unsloth.ai/docs/models/qwen4">Qwen 4 35B- A 3 B : How to Run Locally | Unsloth Documentation</a></li>
<li><a href="https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B">Qwen / Qwen 4-35B- A 3 B | vLLM Recipes</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论异常扎实：用户贴出具体基准数据而非空泛吹捧，既称赞吞吐量和量化质量，也指出该模型在复杂任务的提示遵循上还比不上 Qwen3.8-Flash-Next。其他人则拿它和 Minimax M4、Opus 5.5 对比图像转 HTML 的生成效果，称它是首个能较好完成此类任务的本地模型，并推测其“性能/规模比”将吸引一批微调社区。

**标签**: `#llm`, `#open-weights`, `#qwen`, `#local-inference`, `#benchmarks`

---

<a id="item-4"></a>
## [Cloudflare 宣布将于 2027 年实现全面后量子化](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布启动“Project Quantum Leap”计划，目标是在 2027 年前让其全线产品（包括 TLS/QUIC、DNS 以及边缘服务）实现完全后量子化。该公告发布于 Cloudflare 官方博客，在 Hacker News 上引发热烈讨论（858 分、427 条评论），其背景是 2026 年 12 月多家大型科技公司与美国机构联合呼吁紧急迁移到后量子密码学。 Cloudflare 位于大量公共网站的前端，因此其边缘网络全面采用后量子密钥交换与签名，将把后量子密码学（PQC）从标准文档推向数百万从未自行配置过加密的网站的实际流量中。这也表明业界已把“先窃取、后解密”的数据收集行为视为现实威胁而非理论风险，同时引发了一个疑问：互联网加密的未来在多大程度上依赖单一服务商。 后量子方案防范的是针对 RSA 和椭圆曲线密码学的 Shor 算法等量子攻击，它们并非为抵御人工智能驱动的密码分析而设计——这一区别让不少评论者感到困惑。实际迁移依赖于混合握手模式，以及客户端和浏览器提供兼容的 PQC 支持；Cloudflare 首席执行官也公开表示，在后量子时代，任何使用 RSA 或椭圆曲线密码学的东西都应被视为已被攻破。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 当今大多数公钥密码学——TLS 握手和签名中使用的 RSA 与椭圆曲线体系——都依赖于某些数学难题，而一台足够强大的、运行 Shor 算法的量子计算机可以求解这些问题。后量子密码学（PQC）转而采用（主要是格密码和哈希密码）被认为能够抵御此类攻击的方案，NIST 已于 2024 年发布首批三项 PQC 标准。紧迫性来自 Mosca 定理：迁移需要数年时间，而今天被截获的数据在量子计算机出现很久之后仍可能具有敏感性——这就是“先窃取、后解密”的情景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上欢迎这一举措，但在几个方面提出了质疑：有人分享了对标准化机构是否可能被引导采用弱化算法的怀疑；有人质疑如果真正的威胁是人工智能驱动的密码分析而非量子计算机，后量子方案能起什么作用；还有不少人认为，不使用 Cloudflare 的站点必须自行推进迁移，以免安全性以中心化为代价。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#internet infrastructure`, `#privacy`

---

<a id="item-5"></a>
## [MiniMax-M4 发布：2.74 万亿参数开源多模态 MoE，支持百万级上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告并推出 MiniMax-M4，这是一款开放权重、原生多模态的混合专家（MoE）模型，总参数 2.74 万亿，每 token 激活 660 亿参数，上下文窗口达 100 万 token。官方称其在长周期编程与智能体任务上位居开源模型前列，并公布在华为昇腾 950DT 上单芯片解码吞吐 1589 tps、单用户 100 tps 的数据。 最引人注目的点是国产芯片上的服务效率：MiniMax 称在 100 TPS 输出速度下，运行于华为昇腾 950DT 的 M4 吞吐量约为运行在 NVIDIA 最先进 GB300 上的 Kimi K3.1 的 3 倍，而 950DT 的 HBM 容量仅为 GB300 的约 50%、算力仅为其 13%。若该数据成立，将强化“中国加速器 stack 能够有竞争力地服务前沿规模 MoE 模型”的判断，这在供应链与地缘政治层面都有明显含义。 在讨论发生时模型权重尚未公布，因此这次发布目前更像“技术报告 + API 可用”，而非可直接下载的完整权重。社区通过 OpenRouter 测试时注意到模型提供 low、medium、high、xhigh、max 多档推理等级，未指定时 OpenRouter 默认使用 Max；也有用户观察到 high 档消耗的推理 token 反而多于 xhigh 档。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）模型把每层的前馈网络拆成许多更小的“专家”子网络，每个 token 只被路由到其中少数几个，因此模型可以拥有极大的总参数量，同时把单 token 计算量和推理成本压得很低；M4 的 2.74 万亿总参数对 660 亿激活参数就是这种比例的极端例子。“原生多模态”指模型从一开始就在文本、图像等多种模态数据上训练，而不是事后外挂一个视觉编码器。华为昇腾 950DT 是昇腾系列较新的 NPU 之一，面向大模型训练与推理，在中国市场被普遍视为 NVIDIA GPU 的国产替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://ascend-tech.io/">ascend -tech.io | Huawei Ascend AI Accelerators for Enterprise</a></li>

</ul>
</details>

**社区讨论**: 社区情绪出现分化：不少人对 MiniMax 在华为芯片上取得如此成本效率表示震惊，有人调侃“黄仁勋的担忧是有道理的”；但也有人提醒 M2 和 M3 曾“严重过拟合基准测试”，在实际编程场景中不如 Kimi K2.7 和 K3/3.1，因此对 M4 应谨慎看待。技术报告本身则获得好评，被认为覆盖面广、细节充分，尤其在强化学习部分着墨较多，还有用户分享了针对各推理档位的非正式对比测试。

**标签**: `#LLMs`, `#Mixture-of-Experts`, `#Multimodal`, `#Open-weight models`, `#Huawei`

---

<a id="item-6"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开源的 Apache-2.0 欧洲大模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 联盟发布了 Prelude 9B，这是首个以 Apache 2.0 许可完整开放的欧洲大语言模型，同时公开了基础模型、退火前与退火后的检查点、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评测结果（指令微调版本尚未发布）。该联盟还通过 Hugging Face 上的进度页面，让外界可以公开观察其下一代 32B 模型的训练进展。 在目前的大模型发布中，把数据、代码、中间检查点和训练日志一并开放（而不仅是最终权重）仍然十分罕见，这让外部研究者能够审计并复现整个训练过程，而不只是使用一个黑箱模型。这也是欧洲在由美中实验室主导的领域中推进“技术主权”的一次具体检验，背后依托的是 EuroHPC 资助的超级计算机。 据报道，Prelude 9B 在 Belebele、Global MMLU、INCLUDE、MultiBLiMP 和 xHellaSwag 等多语言基准上稳定位列最强开源模型之列，但其 9B 参数规模约为主流前沿模型的一千分之一，且实际部署时需要把整个模型放进显存。公开的产物包括训练过程中的中间检查点（例如 midtrain 第 5 阶段、64k 上下文的检查点）以及退火前和退火后的版本，但指令微调模型尚未发布。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: OpenEuroLLM 是一个欧洲联盟项目，目标是面向公共和私有应用构建最先进的开源语言模型，由欧洲高性能计算联合 undertaking（EuroHPC JU）资助，并在 Leonardo、LUMI 等超级计算机上训练。“退火前”和“退火后”指的是大模型预训练的最后一个阶段：在这一阶段，学习率会在经过筛选的更高质量数据混合上衰减；同时公开这两个阶段的检查点，可以让研究者观察模型在训练后期发生了哪些变化。此类完全开源的发布，评价标准不仅是基准分数，还包括数据、代码和训练日志是否足以复现整次训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM... | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/">OpenEuroLLM</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者对又一个真正完全开放的模型表示欢迎，并特别提到 32B 训练过程可公开观察，以及 Leonardo 和 LUMI 背后的 EuroHPC 资金来源。整体情绪积极但有保留：有人认为这类欧盟资助计划的现实影响力往往有限，并质疑获取欧洲资金是否是潜在动机；也有人表示，欧洲并未停滞不前这一信号本身可能比结果更重要，并希望随后能看到视觉模型。

**标签**: `#open-source-llm`, `#european-ai`, `#model-release`, `#training-transparency`, `#ai-sovereignty`

---

<a id="item-7"></a>
## [AWS 在 re:Invent 2026 发布 Trainium3SR、Trainium4 与 Graviton5](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

在 re:Invent 2026 上，AWS 公布了一系列新的自研芯片，覆盖 AI 训练、推理与通用计算：包括 Trainium3SR、Trainium4 的进展、192 核的 Graviton5 以及 Nitro v7 网络卡，并同时推出了低延迟的 Ergo 模型。Trainium3SR 将 Trainium 3 处理器与一颗专用的 SRAM 芯片搭配以加速推理，Amazon 声称新硬件可实现最高 5 倍的推理提速和 10 倍的计算能力提升。 这些发布表明 AWS 正通过 Annapurna Labs 进一步深化芯片、服务器与云服务的垂直整合，将其自研芯片业务（据报道年营收已超过 250 亿美元）定位为 Nvidia 和 AMD 通用 GPU 的直接替代方案。面对智能体（agentic）AI 工作负载对持续高吞吐 CPU 计算和极低延迟推理的双重需求，AWS 希望掌控更多技术栈，而不是围绕外部供应商的约束来设计系统。 Graviton5 拥有 192 个核心、扩大 5 倍的缓存以及最高降低 33%的核间延迟，并首次搭载于配备 Nitro v7 卡的全新 C9gn EC2 实例。在模型方面，Amazon 的 Ergo 被描述为一款开放权重的混合专家（MoE）模型（总参数约 1.1 万亿、激活参数 550 亿），在 Trainium3SR 上可达到每秒最高 2200 个输出 token，约为其常规速度的 5 倍。

rss · Semianalysis · 12月4日 04:01

**背景**: AWS 的自研芯片计划源自 Annapurna Labs 团队，AWS 收购该团队正是为了自行设计处理器，从而比使用 Intel 或 AMD 现成芯片更紧密地整合芯片、服务器与云服务的设计。Trainium 是 AWS 面向训练与推理的 AI 加速器系列，而 Graviton 则是其基于 Arm 架构、广泛用于 EC2 的服务器 CPU 产品线。SemiAnalysis 的标题《The Everything Store Now Sells Annapurna Silicon》意在指出，AWS 正越来越多地把自家 Annapurna 芯片作为产品差异化卖点来销售，而不再只是采购通用芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon ’s Trainium 3 SR , Trainium 4 , Graviton5, and Nitro v7 Explained</a></li>
<li><a href="https://aws.amazon.com/ec2/graviton/">ARM Processor - Performance Processor - AWS EC2 Graviton - AWS</a></li>
<li><a href="https://en.wikipedia.org/wiki/AWS_Graviton">AWS Graviton - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AWS`, `#custom silicon`, `#Trainium`, `#Graviton`, `#semiconductors`

---

<a id="item-8"></a>
## [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与 Oracle 联合支持美国后量子密码迁移指导](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 八家主要科技公司联合发表声明，强烈支持美国政府发布的指导意见，敦促各类组织机构采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法，并尽快加快迁移进程。声明还提到美国国家安全局 12 月 1 日发布的网络安全公告，建议国家安全系统运营方立即启动向 PQC 的迁移，第一步是清点密码资产并将 TLS 升级至 1.3。 当最大的云服务商、浏览器厂商和 AI 公司共同站到同一条迁移号召之下，PQC 就不再只是研究议题，而会变成所有依赖这些平台的企业必须面对的采购与工程期限。由于这些公司提供着互联网大多数环节所依赖的 TLS 库、操作系统、浏览器和云服务，它们的联合推动很可能加速经典公钥算法在整个软件供应链中被淘汰的进程。 这份声明刻意保持简短，未涉及具体技术细节：它只是背书 NIST 的 PQC 标准，并承诺协助各组织机构与政府落实这一变革，但没有给出时间表、算法或产品名称。相比之下，随附的美国国家安全局公告更为具体，把密码资产清点和采用 TLS 1.3 定位为必须完成的第一步，这意味着迁移将是一个由资产清点驱动的长期过程，而非一次性切换。

telegram · zaihuapd · 12月4日 06:27

**背景**: 后量子密码学指的是能够抵御经典计算机以及未来量子计算机攻击的算法——后者可能攻破如今广泛使用的 RSA 和椭圆曲线密钥交换。NIST 开展了历时多年的公开标准化流程，并于 2024 年 8 月正式定稿了首批三项 PQC 标准，第四项签名标准（基于 FALCON 的 FIPS 206）仍处于草案阶段。NIST 将威胁概括为“先收集、后解密”：今天被截获的加密数据，可能在具备实用能力的量子计算机出现后被解开，因此迁移必须在硬件到来之前就开始。TLS 1.3 于 2018 年定义，是传输层安全协议的当前版本，也是大多数组织在公网上承载后量子密钥交换的实际载体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/pqc">Post - quantum cryptography | NIST</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/TLS_1.3">TLS 1.3</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry coalition`, `#PQC migration`

---