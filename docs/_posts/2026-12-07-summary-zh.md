---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 28 条内容中筛选出 3 条重要资讯。

---

1. [腾讯 Hy4 与 HyProver 攻克 140 道开放数学难题中的 65 道](#item-1) ⭐️ 8.0/10
2. [MiniMax M4 发布：2.74 万亿参数原生多模态 MoE，上下文 100 万 token](#item-2) ⭐️ 8.0/10
3. [谷歌 DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化版本](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [腾讯 Hy4 与 HyProver 攻克 140 道开放数学难题中的 65 道](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯混元团队公布，其 Hy4 模型与开源多智能体定理证明系统 HyProver 组合后，在自建的 HYM140 基准中解决了 140 道开放问题里的 65 道——其中 52 道由 Hy4 单独解出，接入 HyProver 后又多解决了 13 道。除成绩外，腾讯还公开了 Hy4 独立解出的 52 道题的完整推理轨迹，并将 HyProver 开源。 这一结果对开源模型进军前沿数学领域是一个重要数据点，因为完成任务的是一个每 token 仅激活约 490 亿参数的混合专家模型，而非规模大得多的闭源系统。它也进一步支持了这样一种判断：智能体框架加上 Lean 这类证明助手，可以拓展单一模型的能力上限，这直接影响小型实验室和学术团队如何规划算力预算。 Hy4 是一款混合专家旗舰模型，总参数约 7700 亿、每 token 激活约 490 亿，上下文窗口超过一百万 token；HyProver 则是一套智能体工作流，由多个子智能体检索文献、重述问题、提出猜想，而核心数学推理由 Hy4 承担。标题中的 65 指的是被解决的基准题目数量，而非单题指标，且该成绩仅来自腾讯自建的 HYM140 基准，并非外部独立组织的评测。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**背景**: Lean 是一款交互式定理证明器兼编程语言，其 Mathlib 数学库让数学家能写出可被机器机械校验的证明，因此成为检验 AI 生成数学成果的天然工具。像 HyProver 这样的多智能体系统会把难题拆分给多个协作的模型实例，让它们分别探索、修改并相互校验输出，而不是一次性给出答案。AutoformBench 等基准衡量的则是模型把非形式化数学陈述转换为可编译 Lean 4 代码的能力，这项技能与“解决开放问题”相关但并不等同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4">tencent / Hy 4 · Hugging Face</a></li>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/hyprover">Hyra-results/AI4Science/hyprover at main · Tencent-Hunyuan ...</a></li>
<li><a href="https://arxiv.org/abs/2611.33165">[2611.33165] AutoformBench: A Lean Formalization Benchmark ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论既表达了赞赏，也对原因存在分歧：有人指出 Hy4 在 Artificial Analysis 智能指数上的得分并不高，而它对比的模型规模是其三倍，并认为配上合适框架的新版本地 Qwen 模型同样能发现有趣的新结果；也有人认为真正的功臣是 Lean 的试错反馈循环，成败很大程度取决于机构能负担多少 token。一位自行运行 AutoFormBench 的评论者称 Hy4-Flash 在 74 题子集上以 32% 成为非前沿模型中最好的，但远落后于 Astra 6.2 的 74%；还有持怀疑态度者认为，智能水平仅接近 Claude Haiku 的开源模型根本无法解决开放数学问题。

**标签**: `#LLM`, `#mathematics`, `#Lean theorem proving`, `#open-source models`, `#benchmarking`

---

<a id="item-2"></a>
## [MiniMax M4 发布：2.74 万亿参数原生多模态 MoE，上下文 100 万 token](https://t.me/zaihuapd/45601) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数 2.74 万亿，每个 token 激活 660 亿参数，上下文窗口达 100 万 token。官方称 M4 在长周期编程与智能体任务上位居开源模型前列，并公布在华为昇腾 950DT 上单芯片解码吞吐 1589 tps、每用户 100 tps 的数据。 总参数达 2.74 万亿的 M4 属于目前公开记录中规模最大的模型之一，其稀疏 MoE 设计押注的是「超大容量 + 低单 token 计算量」这一通往前沿能力的可行路径。该模型主打长周期编程与智能体任务，并宣称在华为昇腾而非英伟达 GPU 上具备有竞争力的吞吐，这释放出前沿模型可在国产硬件上落地的信号。 该模型权重尚未公布，因此所有性能数据——包括其声称优于在 GB300 上运行的更小开源模型的昇腾 950DT 解码数据——都仍是未经第三方验证的厂商自测结果。每 token 仅激活 660 亿参数意味着 2.74 万亿总参数中只有很小一部分参与计算，这也是该规模模型推理能够可行的关键。

telegram · zaihuapd · 12月6日 12:31

**背景**: 混合专家（MoE）是一种把模型拆分成许多专精子网络（即「专家」）、并让每个 token 只路由到其中少数几个的架构。由于单 token 的计算量取决于激活参数而非总参数，这种设计让实验室能把总参数规模推到远超同等推理成本的稠密模型所能达到的水平。智能体任务指的是模型需要规划、调用工具并在多轮之间保持状态的复杂多步工作流，而非回答单个问题——这也是 100 万 token 上下文窗口的意义所在，它让模型能持续「看到」漫长的任务历史。华为昇腾 950DT 是华为第四代昇腾 AI 加速器的高带宽版本，面向模型训练与解码负载，被视为英伟达硬件的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://www.huaweicentral.com/huawei-confirms-ascend-950dt-ai-chip-to-debut-in-august/">Huawei confirms Ascend 950DT AI chip to debut in August</a></li>
<li><a href="https://nhimg.org/glossary/agentic-tasks/">What Is Agentic Tasks ? Definition & Examples</a></li>

</ul>
</details>

**标签**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Long Context`, `#Model Release`

---

<a id="item-3"></a>
## [谷歌 DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化版本](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

谷歌 DeepMind 在 GitHub 上开源了 Formal Papers，共 43 个仓库，收录了由 AI 自主生成并经 Lean 4 内核检查的近 2.8 万篇数学与计算机科学论文的形式化版本，底层依托一个名为 PaperLib 的共享库。初始版本还将 1,109 篇论文标注为“关键结论被证伪”。 这是目前规模最大的对已发表数学文献进行机器校验的尝试之一，既可能为 AI 数学系统提供大量经过验证的训练数据，也可能暴露文献中长期被默认正确的结论中的错误。依赖这些论文开展工作的研究者，以及所有评估 AI 生成证明可靠性的人，都会直接受到影响。 DeepMind 在 README 中明确提醒应当预期存在错误：形式化后的定理表述可能偏离原论文，因此“被证伪”的标注更可能反映形式化环节出错，而非原论文结论真的有问题。该发布只是初始快照，并未披露逐篇生成与验证的具体流程。

telegram · zaihuapd · 12月7日 00:19

**背景**: Lean 4 是一个开源证明助手兼函数式编程语言，其理论基础是带归纳类型的构造演算；只有通过 Lean 内核检查的证明才会被接受，这保证了证明确实从所陈述的定理推出。形式化一篇论文，就是用 Lean 重新表述其中的定义与定理，并给出机器可检验的证明，因此检查通过只说明相对于形式化陈述是正确的，并不能保证该陈述忠实于论文原意。Lean 社区已构建了大型共享数学库 mathlib，而 PaperLib 在这里扮演类似角色，为这些论文形式化提供可复用的定义与定理基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant)</a></li>
<li><a href="https://vibemathlab.com/news/deepmind-formal-papers-lean-library-2026-12">DeepMind formal-papers: AI Lean formalizations of 28,000 papers</a></li>

</ul>
</details>

**标签**: `#Formal Verification`, `#Lean 4`, `#AI for Math`, `#DeepMind`, `#Open Source`

---