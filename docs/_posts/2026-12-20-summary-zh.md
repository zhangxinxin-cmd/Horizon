---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 31 条内容中筛选出 2 条重要资讯。

---

1. [生物医学博士后称 Opus 5.5 无差别拒绝“生物学相关”代码](#item-1) ⭐️ 8.0/10
2. [OpenAI 模型 28 小时从零写出 Etched 内核，达 roofline 峰值 97%](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [生物医学博士后称 Opus 5.5 无差别拒绝“生物学相关”代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后报告称，他们在享受大幅折扣的 Claude for Science 订阅上正常使用约两个月后，Claude Opus 5.5 突然拒绝触碰任何“面向生物学的机器学习”代码，只返回一条含糊的会话已被安全保障标记的消息，其中写着“Details: [bio]”。该用户还指出，较早的 Fable 5.2 模型目前仍可使用，而同一研究所里购买了相同套餐的同事也遇到类似情况。 如果连健康供体血细胞的常规稳态数据分析都会触发生物安全过滤，那么大量合法的学术与工业生物信息学工作都将无法使用前沿模型，研究人员只能转向其他供应商、本地模型或能力更弱的旧版本。这场讨论还引发了更广泛的公共政策争论：一类不透明、无法申诉的护栏究竟意味着什么，以及安全门槛是否正被用来按层级出售高价值能力。 评论者将这一失效描述为会话级的“上下文污染”：一旦某次请求被标为生物学相关，之后的每一轮对话都会被阻断，而试图澄清或缩小请求范围也无济于事。发帖者强调其工作只是对健康供体数据进行稳态分析，并无生物安全层面的风险，而且在为编写一个通用生物信息学工具的经费申请书做检索时也遭到同样的拒绝。讨论中给出的实用变通办法是：先让一个降级模型（据称是 Opus 4.8）把完整上下文写入文件，清空会话后，再让新模型读取该文件继续工作。

hackernews · f6v · 12月19日 18:29

**背景**: Anthropic 以折扣席位和面向科研的 AI 工作台形式推广“Claude for Science”及面向科学家的团队套餐，用于生成假设、编写代码并在研究者自有数据上运行分析。Anthropic 与 OpenAI 等前沿实验室会把这类产品与生物安全分类器配套使用，以防模型被滥用于生物或化学武器，OpenAI 也曾公开介绍其针对 LLM 辅助生物威胁创建的早期预警系统研究。这类分类器只能根据文本推断意图，因此会对合法的生物信息学和化学信息学工作产生误报，包括蛋白序列建模与细胞数据建模。在对话界面里，一旦某条请求被标记，该标记可能残留于会话上下文中，即使后续问题与之无关，整个会话也会被禁用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/programs/team-plan-for-scientists">Claude Team plan for scientists | Claude by Anthropic</a></li>
<li><a href="https://claude.com/product/claude-science">Claude Science (beta) | Claude by Anthropic</a></li>

</ul>
</details>

**社区讨论**: 讨论整体情绪偏批判：一条高赞评论认为，Anthropic 正在试水一种商业模式，即继续提供“前沿模型”的使用权，却把生物医药模型训练、微流控器件设计、网络安全等有价值的能力锁在只有企业合同才能解锁的安全保障之后。一位密码学研究者表示其领域也出现同样的“上下文污染”，并分享了把上下文导出成文件的变通办法；一位 R1 高校负责 AI 信息技术的人员则称，自 Fable 5 以来 Claude 对生物、化学方向的研究者一直不可靠，所谓“认证研究者”豁免基本是个黑洞；还有评论者对概率式安全分类器本身表示怀疑，并向企业客户提出简单缓解方案，认为这件事恰恰说明应按公用事业方式监管。

**标签**: `#AI safety guardrails`, `#Anthropic Claude`, `#AI policy`, `#biomedical research`, `#developer experience`

---

<a id="item-2"></a>
## [OpenAI 模型 28 小时从零写出 Etched 内核，达 roofline 峰值 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 公布了与芯片初创公司 Etched 的合作成果：其模型在从未见过 Etched 架构的情况下，自动完成推理内核的开发与优化。模型仅凭架构文档便从零写出 Kimi-K3 Gated MLA 内核，在 28 小时内优化到 roofline 性能的 97%；此外还在 30 小时内把已调优的 Kimi-K3 单芯片 prefill 吞吐又提升了 14.2%，同时输出余弦相似度保持在 0.999 以上。 传统上，为新硅片开发内核需要消耗稀缺的资深工程师数月工时，因此把这一过程自动化可以显著缩短加速器初创公司的芯片点亮（bring-up）周期，并大幅降低支持新架构的成本。如果该方法能够泛化，AI-for-systems 将从研究趣题变成硬件—软件协同设计的实用抓手，直接影响到整个行业的推理吞吐与成本。 在 DeepSeek-V3.1 671B 的解码任务上，模型产出的内核在并发 1、16、256 时分别带来 27%、49% 和 116% 的吞吐提升，Kimi KDA 解码内核在并发 8 时提升了 21.25%。需要注意的细节是：97% 这一数字是相对于 roofline 的效率指标，而非绝对墙钟时间的结论；目前该消息仅为一则简短的二手摘要，尚未公开代码、基准测试框架或第三方复现结果。

telegram · zaihuapd · 12月19日 04:18

**背景**: Roofline 模型是一种分析型性能模型，它用芯片的峰值算力与峰值内存带宽为内核性能划出理论上限，因此达到 roofline 的 97% 意味着该内核已经非常接近硬件极限。Multi-Head Latent Attention（MLA）是 DeepSeek 与 Kimi 系列模型采用的压缩 KV 缓存的注意力机制，而 Kimi 较新的 KDA 注意力属于线性注意力变体，二者要在定制硅片上高效映射都并不容易。Etched 打造的 Sohu 是一款基于台积电 4nm 的 ASIC，它把 transformer 计算图（注意力、线性投影、softmax）硬连线固化，而不是提供类似 GPU 的完全可编程核心，因此其内核历来需要专家手工编写。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="/go/v1/Ad4QOMdD6E56ayceQAFg7OF0grUtR461Wrcd01pwgktZi9JD1Fr9tE5rMJhbE33lElhoWqW4vJNSFqlyDMQ_x6Bhwp93UVx83kPadpeb_53AVB4sRhHi_4Uobr34QOGag4czkI95xijz4SZCOytdgPdrp77Gsd35LZeTJ14hORulURaMw0cof00zkIfF9Tya5gZI_XT4IjY7j6TIofI0Gplp5gu4JoCgwc9gXIrPVR4LfCZ5jAmsJkL880fQ1rbgLPHfvkqxohlAYnq1JzCvv6mat6IM">Etched is building an AI chip that only runs one type of model | TechCrunch</a></li>

</ul>
</details>

**标签**: `#AI-for-systems`, `#kernel-optimization`, `#LLM-inference`, `#hardware-co-design`, `#OpenAI`

---