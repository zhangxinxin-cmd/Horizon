---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 30 条内容中筛选出 4 条重要资讯。

---

1. [谷歌发现 Debian 的 anacron 软件包后门，可获取 root 权限执行代码](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：1055 次提交，新增大量模型与多模态支持](#item-2) ⭐️ 8.0/10
3. [NixOS 用户发现伪装成 Nix 更新服务的后门](#item-3) ⭐️ 8.0/10
4. [全球首款侵入式脑机接口医疗器械获批上市](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [谷歌发现 Debian 的 anacron 软件包后门，可获取 root 权限执行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在 oss-security 邮件列表上披露，Debian 的 anacron 软件包被植入后门，受影响版本为 2.3-46 至 2.3-53，攻击者可借此以 root 权限运行一个 4 KB 的载荷。该团队称后门自 2025 年 12 月起就存在于一项看似错误修复的代码中，并在本地验证其可用后于 12 月 23 日通报 Debian。 anacron 是众多 Debian 与 Ubuntu 系统长期自带的系统工具，且以 root 身份运行，因此一旦版本被篡改，这个平时几乎无人审计的组件就会成为 Linux 服务器集群上稳定的提权通道。这是一起已确认的供应链攻击事件，其性质常被安全人士拿来与 xz-utils 事件相提并论，因此运行受影响版本的用户需要将主机视为可能已被入侵，而不只是软件版本过旧。 载荷的具体内容尚不明确，推测其作用是充当加载器以获取或载入更多代码，并且据报道只有匹配特定 SHA256 哈希的载荷才会被触发，这使其非常难以被偶然发现。该问题被编号为 CVE-2026-159651，Debian 已发布 2.3-53.1 版本以回滚恶意改动，管理员可以通过查询已安装的软件包版本并检查文件特征来排查受影响主机。

telegram · zaihuapd · 12月25日 04:40

**背景**: anacron 是一个小型 Linux 工具，用于在并非一直开机的机器上执行 /etc/anacrontab 中列出的计划任务，弥补 cron 因系统关机而漏掉任务的空白。由于这些任务通常包含系统维护工作，anacron 以 root 身份运行，这使得其中任何代码都具有极高的权限。Debian 软件包由志愿者维护并通过项目仓库分发，因此一段看起来像例行错误修复的恶意改动很难被发现，除非有人专门审计代码差异；2024 年的 xz-utils 后门事件中，恶意代码同样藏在一段看似合理的改动里，这加剧了此类担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dritestudio.co.th/zh/article/debian-ubuntu-anacron-backdoor-2-3-46-2-3-53-guide">Debian/Ubuntu anacron 后门(2.3-46至2.3-53)：排查与应急指南 | Drit...</a></li>
<li><a href="https://blog.csdn.net/Co5mossr/article/details/173054864">报错示例里藏暗门！Debian与Ubuntu陷Anacron后门风波CVE-2026-159651...</a></li>
<li><a href="https://www.weibo.com/ttarticle/x/m/geoshow/id/2309405379978337845302?domain=digital">Debian 软件包里的 anacron 后门：一条潜伏 371 天的 root 执行链</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain-attack`, `#debian`, `#linux`, `#vulnerability-disclosure`

---

<a id="item-2"></a>
## [vLLM v0.36.0 发布：1055 次提交，新增大量模型与多模态支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含来自 427 位贡献者（其中 107 位新贡献者）的 1055 次提交，新增对 Qwen4 MoE（覆盖 NVIDIA、AMD ROCm 与 Intel XPU）、Molmo3 多模态、SigLIP2 NaFlex 嵌入、Cohere Transcribe 2.0 以及 CPU 上的 Nemotron 3 Nano Omni 等模型的支持。该版本还通过 FlashAttention 4 在 Hopper SM90 上提供原生 FP8-KV 注意力，为全注意力层引入 NVFP4 KV 缓存并与滑动窗口层的 FP8 搭配，新增 `--attention-backend CAKE` 选项，并带来大量投机解码相关的增强。 vLLM 是部署最广泛的开源大模型推理引擎之一，其版本迭代实际上为 NVIDIA、AMD 与 Intel 加速器上的推理性能设定了基线。本版本中围绕 KV 缓存、注意力后端与投机解码的改进，直接针对主导生产环境推理成本的内存带宽与延迟瓶颈。 面向 NVIDIA 的优化包括：Hopper 上 GLM-5.3-Flash 的完整专用 decode（端到端吞吐提升 11.8–12.0%）、分组 CuTeDSL MoE 内核（+4.2%）、以 Humming WNA16 线性层取代逐次前向反量化（端到端吞吐提升 1.1–3.4 倍），以及约快 3 倍的精确 Triton top-k/top-p 采样器。Rust 前端新增兼容 Anthropic 的 `/v1/messages` 与 `/v1/responses/render` 接口并支持 beam search，ROCm 10.1 镜像升级至 PyTorch 2.14，wheel 包开始采用 `cp311-abi3` 标签。

github · khluu · 12月25日 10:21

**背景**: vLLM 是一个开源的大模型推理与服务引擎，其核心效率技术包括分页式 KV 缓存（保存注意力的键和值以避免重复计算）以及投机解码——由小型草稿模型先行生成 token，再由目标模型并行验证。它支持混合专家（MoE）模型，并分别为 NVIDIA CUDA、AMD ROCm 与 Intel XPU 硬件提供独立后端。NVFP4 是 NVIDIA 面向 Blackwell 代 GPU 设计的 4 位浮点量化格式，FlashAttention 4 则是用于高速注意力计算的新一代 FlashAttention 内核族。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/nvfp4">NVFP 4 4-Bit Quantization | NVIDIA Developer</a></li>
<li><a href="https://arxiv.org/abs/2611.30027">[2611.30027] Faster than FP8 Without FP4 Hardware: 4-bit KV ...</a></li>
<li><a href="https://github.com/vllm-project/vllm/blob/main/docs/design/attention_backends.md">vllm/docs/design/attention_backends.md at main - GitHub</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#model-serving`, `#kv-cache`, `#multimodal`

---

<a id="item-3"></a>
## [NixOS 用户发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 8.0/10

一位用户在 NixOS 官方 Discourse 论坛上报告称，在自己的笔记本电脑上发现了一个伪装成 Nix 更新服务的后门，该帖在 Hacker News 上引发大规模讨论（524 分、407 条评论）。目前这只是单个用户的恶意软件发现，并未证实 NixOS 官方基础设施遭到入侵。 该事件成为软件供应链安全大讨论的焦点，评论者认为真正的风险不在 NixOS 本身，而在于把 curl 输出直接管道给 sh、不可信的 npm 与 PyPI 软件包，以及发行版包管理器无法追踪的静态链接 Go 二进制文件等普遍存在的安装方式。这也为 NixOS 用户提出了一个实际问题：能否利用系统严格的、经哈希校验的仓库模型，来阻止执行源自 Nix 仓库之外的二进制文件。 评论者指出，涉事实体似乎是一个静态链接的 Go 二进制文件，它在任何 Linux 发行版上都能造成同样程度的感染，因此没有证据表明攻击专门针对 Nix 官方渠道；有人推测来源可能是一个可疑的 agent 代理，或恶意的 npm/PyPI 软件包。讨论中常被提出的防御思路是配置系统禁止执行任何非来自 Nix 仓库的程序，仅保留少量例外。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**背景**: NixOS 是围绕 Nix 包管理器构建的 Linux 发行版，它使用函数式语言进行声明式配置，并将软件安装到按内容寻址的 /nix/store 中，从而实现可复现构建、原子化升级和可靠的版本回滚。系统更新通常由基于 systemd 的更新服务和定时器（nixos-upgrade.timer）自动执行，定期运行 Nix 的升级命令，这正是被报告的后门所冒充的合法机制。由于 Nix 只校验它自己获取的产物，通过其他途径安装的软件——例如 shell 脚本、语言级包管理器或手动下载的二进制文件——都处在这一信任边界之外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NixOS">NixOS - Wikipedia</a></li>
<li><a href="https://wiki.nixos.org/wiki/Automatic_system_upgrades">Automatic system upgrades - Official NixOS Wiki</a></li>
<li><a href="https://nixos.org/community/">Community | Nix & NixOS</a></li>

</ul>
</details>

**社区讨论**: 主流观点认为这并非 NixOS 特有的问题：评论者反复追问是否真有人证明该后门针对的是 Nix 官方渠道，并指出静态链接的 Go 二进制文件或恶意的 npm/PyPI 软件包同样能攻陷任何发行版。有人将责任归咎于 curl 管道执行安装脚本的常态化以及厂商自行提供的安装脚本，其中一位特别怀疑来源是一个可疑的 agent 代理；另一些人则建议只安装可信软件，并对可疑项目先审查或克隆源码，即便其在 GitHub 上有大量 star 也不可轻信。

**标签**: `#security`, `#supply-chain`, `#nixos`, `#linux`, `#malware`

---

<a id="item-4"></a>
## [全球首款侵入式脑机接口医疗器械获批上市](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

国家药监局近日批准博睿康医疗科技（上海）有限公司的“植入式脑机接口手部运动功能代偿系统”创新产品注册申请，标志着全球首个获批进入临床应用的侵入式脑机接口医疗器械诞生。

telegram · zaihuapd · 12月25日 07:55

**标签**: `#brain-computer-interface`, `#neurotechnology`, `#medical-devices`, `#regulatory-approval`, `#china`

---