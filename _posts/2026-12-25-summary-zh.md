---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 29 条内容中筛选出 4 条重要资讯。

---

1. [上游 anacron 2.3-46 至 2.3-53 版本被发现植入后门](#item-1) ⭐️ 8.0/10
2. [基于 Arm 的黑苹果在 AMD RDNA3 显卡上实现 Metal 驱动](#item-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-3) ⭐️ 8.0/10
4. [黄仁勋称英伟达现在将成为一家前沿 AI 模型公司](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [上游 anacron 2.3-46 至 2.3-53 版本被发现植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

开源安全邮件列表 oss-security 披露了上游 anacron 中的供应链后门，影响 2.3-46 至 2.3-53 版本，编号为 CVE-2026-159651。该恶意代码以 root 权限运行，当 /tmp 下存在符合特定 SHA-256 哈希的 4096 字节文件时便会执行其中的载荷；Debian unstable 已在 2.3-53.1 版本中修复。 anacron 是一个长期稳定、关注度很低的定时任务工具，在许多桌面和笔记本系统上默认安装，因此一个通过正常发行渠道进入的 root 级后门会让用户在毫无察觉的情况下暴露于本地提权风险。Ubuntu 26.10（搭载 2.3-50ubuntu1）和 Kali Linux 都发布了受影响版本，这也迫使维护者反思这样一份庞大且毫无实际价值的改动究竟是如何被合并进上游的。 Debian stable 不受影响（trixie 只包含 2.3-43），但 Debian testing 与 sid 处于暴露状态，且 Ubuntu 26.10 桌面镜像、27.04 每日构建镜像以及 Debian testing 的 live 镜像均默认安装存在后门的版本。检测的难点在于载荷执行后会在文件上追加邮件头、体积膨胀到约 4300 字节，因此研究者建议直接在所有 /tmp/anacron-* 文件中检索已知的 Message-ID 字符串，而不只是查找 4096 字节的文件。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: anacron 与 cron 的区别在于它只按天（或更长）的周期运行任务，并会补执行机器关机或休眠期间错过的作业，因此成为笔记本和台式机上的标准组件。植入上游代码的后门尤其危险，因为它会随正常的发行版构建与软件包签名流程原样送达用户，类似 2024 年的 XZ Utils 后门在被发现之前就已经进入了多个主流 Linux 发行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者厘清了具体影响范围：Debian stable 用户不受影响，而 Ubuntu 26.10 与 Kali 发布了带有后门的软件包；有人质疑这样一份庞大且毫无价值的改动为何能被合并进一个老而稳定的软件包，认为这种形同橡皮图章的放行令人担忧。还有人给出了基于邮件头 Message-ID 的更可靠检测命令，并猜测攻击者的真实目标，因为该后门需要能够向 /tmp 写入匹配文件，且只能实现本地提权。

**标签**: `#security`, `#supply-chain`, `#backdoor`, `#linux`, `#anacron`

---

<a id="item-2"></a>
## [基于 Arm 的黑苹果在 AMD RDNA3 显卡上实现 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 记录了他如何在基于 Arm 的 System76 Thelio Astra 工作站上运行 macOS，并让面向 AMD RDNA3 独立显卡的 Metal 驱动正常工作，这是一项相当罕见的 Arm 黑苹果成果。在配套视频中，他还展示了树莓派 5 启动 macOS，借助自定义 Metal 驱动支持多款 AMD 独立显卡，甚至为树莓派自身的 VideoCore VII GPU 提供了 Metal 支持。 在苹果转向自研芯片并逐步停止支持 Intel 平台之后，外界普遍认为黑苹果已经走到尽头，而这一成果证明 macOS 仍可在非苹果的 Arm 硬件上启动并获得 GPU 加速。它还表明社区自制的驱动可以让苹果从未正式支持的 GPU 用上 Metal，这对系统保存、实验探索以及低成本 macOS 兼容硬件都有意义。 Metal 并没有面向 GPU 驱动作者的公开规范，因此该驱动必须针对苹果未公开的行为进行逆向实现；Geerling 还提到，树莓派 5 搭配 AMD RX 580 在运行 Llama 3.2 3B 这类小模型时，token 生成速度超过了基础款 M4 Mac mini。这属于小众的实验性方案，并非受支持的配置，有人建议使用 metal2vulkan 的一致性测试套件来验证其正确性。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**背景**: 黑苹果传统上指的是在非苹果的 x86 PC 上运行 macOS，而苹果从 Intel 转向自研 Arm 架构 M 系列芯片后，这一爱好被普遍认为将走向终结。Thelio Astra 是 System76 推出的 Arm64 工作站，基于 128 核的 Ampere Altra 处理器，通常预装 Linux 并搭配 NVIDIA 显卡。Metal 是苹果的低层 GPU 接口，地位相当于 Vulkan 或 Direct3D，macOS 及众多 Mac 应用都依赖它来实现硬件加速的图形与计算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs</a></li>
<li><a href="https://system76.com/tech-docs/models/thelio-astra-a1-n1/specs">Thelio Astra (thelio-astra-a1-n1) | System76 Technical ...</a></li>
<li><a href="https://github.com/Helemen7/RedNavi">GitHub - Helemen7/RedNavi: Native macOS driver for AMD RDNA 3 ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍称赞这是一项技术含量很高的成果，同时指出在缺乏规范的情况下适配 Metal 极为困难，metal2vulkan 作者 steelbrain 还主动提出用自己的一致性测试套件来检验该驱动。也有人感叹本以为 Apple Silicon 会让黑苹果消失，社区却总能找到办法；另有观点认为这条路成本高且小众，甚至有人表示苹果真正的优势在硬件而非操作系统。

**标签**: `#hackintosh`, `#macOS`, `#Metal`, `#GPU drivers`, `#Arm`

---

<a id="item-3"></a>
## [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰法院在简易程序（kort geding）中裁定，Meta 必须立即停止在荷兰销售其 Ray-Ban 智能眼镜，此案由隐私组织 The Firewall 与 Offlimits 提起。法院的核心论据是：外观普通的眼镜会迫使旁观者猜测自己是否正在被拍摄、并去辨认是否有录制指示灯，法官认为这种负担不可接受。 这是首例阻止大型消费级 AI 可穿戴设备销售的禁令，可能为欧洲法院如何对待日常物品上隐蔽摄像头树立先例。如果该裁决得到维持或被其他司法辖区效仿，就可能重塑整个欧盟范围内带摄像头可穿戴设备的产品设计、营销与上市策略。 该命令通过简易程序作出，属于紧急情况下的临时救济而非实体终审判决，且仅适用于荷兰境内的销售。法院的论述聚焦于内置录制指示灯作为旁观者唯一的提示信号，而研究人员已证明该保护措施可被两美元的贴纸或改装固件绕过。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: kort geding（简易程序）是荷兰的一种快速民事诉讼程序，由临时救济法官审理，用于在拖延会造成不可挽回损害时获得临时命令。Meta 的 Ray-Ban 智能眼镜已售出数百万副，它把摄像头和麦克风嵌入看似普通眼镜的镜框中，并用一个小型 LED 指示灯提示正在录制。荷兰刑法（《刑法典》第 139a–b 条与第 441b 条）本就限制秘密拍摄他人，而 GDPR 与荷兰 UAVG 则规范此类设备所采集个人数据的处理方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://globallawexperts.com/summary-proceedings-netherlands/">Summary Proceedings Netherlands | Global Law Experts</a></li>
<li><a href="https://vr.org/articles/meta-ray-ban-privacy-lawsuit-smart-glasses">Meta is Being Sued Over Ray - Ban Smart Glasses Privacy . | VR.org</a></li>
<li><a href="https://www.recordinglaw.com/world-laws/world-recording-laws/netherlands-recording-laws/">Netherlands Recording Laws (2026): One-Party Consent Guide</a></li>

</ul>
</details>

**社区讨论**: 评论者大多认真讨论该裁决：一些人赞赏法官关于“旁观者负担”的论述，另一些人则质疑其逻辑一致性，指出商店监控和放在衬衫口袋里的手机随处可见地在拍摄。多位评论者提到，在公共场所秘密拍摄或录制陌生人在荷兰法律下已属刑事犯罪（第 139a–b、441b 条），还有人指出眼镜巨头 Luxottica 和颇受欢迎的 Ray-Ban 品牌同被列为被告，却几乎没有获得媒体关注。

**标签**: `#privacy`, `#surveillance`, `#Meta`, `#tech-regulation`, `#wearables`

---

<a id="item-4"></a>
## [黄仁勋称英伟达现在将成为一家前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

英伟达 CEO 黄仁勋宣布，公司打算成为一家前沿 AI 模型公司，可能将其芯片业务转向订阅式的“硬件即服务”，同时与 OpenAI 和 Anthropic 等关键客户展开竞争。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**标签**: `#Nvidia`, `#AI business strategy`, `#frontier models`, `#hardware-as-a-service`, `#industry news`

---