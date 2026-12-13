---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 23 条内容中筛选出 7 条重要资讯。

---

1. [OpenAI 发布预印本，声称证明 abc 猜想并给出约十万行 Lean 形式化](#item-1) ⭐️ 10.0/10
2. [Casey Handmer 用不到 100 美元的 GPU 流程在阿尔茨海默病论文中发现重复使用图像](#item-2) ⭐️ 8.0/10
3. [MIT 广义黎曼猜想页面引发 Hacker News 关于 AI 数学证明的激辩](#item-3) ⭐️ 8.0/10
4. [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并触发预认证 DoS](#item-4) ⭐️ 8.0/10
5. [Home Assistant 2026.12.2 发布关键安全更新，修复 orjson 漏洞](#item-5) ⭐️ 8.0/10
6. [日本 CA 机构 SECOM 签发 101 万张序列号可预测的缺陷证书](#item-6) ⭐️ 8.0/10
7. [OpenAI 发布旗舰模型 GPT-6.3 Astra，首次原生理解音视频](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 发布预印本，声称证明 abc 猜想并给出约十万行 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在其 openai/math 仓库中发布了一份日期为 2026 年 12 月 11 日的预印本，声称证明了 abc 猜想以及一批相关结果，包括经典黎曼猜想、广义（扩展）黎曼猜想和 Schanuel 猜想，并附带了完整的 Lean 形式化。这一发布距 Levent Alpöge 公开宣布其与同事借助 Claude、基于 Lean 问题陈述在同一批问题（family 383 与 family 384）上取得结果仅过去数日。 abc 猜想是数论中最具分量的未解问题之一，若其证明（连同黎曼猜想）能被机器验证，将是数论与 AI 驱动的自动定理证明的双重范式转变。而两个相互竞争的实验室似乎在约三周内先后得到黎曼猜想相关结果，这表明 AI 辅助数学发现的节奏正在急剧加快。 根据社区对仓库的分析，该 Lean 工程在 mathlib 之外总计约十万行，其中约 2.7 万行用于 abc 猜想、7 万行用于超越性相关内容。论文本身说明其写作时已知悉 Alpöge 12 月 7 日的公告，并声称自己的方法揭示了数论与张量欧氏几何之间的显著联系，因此两个黎曼猜想证明的独立性目前只是被主张，尚未经外部验证。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Joseph Oesterlé 与 David Masser 于 1985 年提出，讨论满足 a + b = c 的正整数三元组与其不同素因子乘积（根数，radical）之间的关系；它被视为极其深刻，因为可以推出数论中许多其他结果。Lean 是一个交互式定理证明器，也是一种依赖类型函数式编程语言，其社区维护的数学库 mathlib 提供了大量已形式化的数学内容。在 Lean 中形式化一个证明意味着每一步都由机器检查，正因如此，约十万行的工程被视为远比单纯的文字预印本更有力的证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://leanprover-community.github.io/">Lean community</a></li>
<li><a href="https://en.wikipedia.org/wiki/Automated_theorem_proving">Automated theorem proving - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者惊讶于三周内似乎出现了两个独立的黎曼猜想证明，并指出这一批成果还包括扩展黎曼猜想与 Schanuel 猜想。也有人质疑 Levent Alpöge 为何只预告而不发布结果，认为这显得草率，等于邀请竞争实验室抢先发表；同时形式化的规模（不含 mathlib 约十万行）引发了大量讨论。

**标签**: `#abc-conjecture`, `#automated-theorem-proving`, `#Lean`, `#number-theory`, `#AI-for-math`

---

<a id="item-2"></a>
## [Casey Handmer 用不到 100 美元的 GPU 流程在阿尔茨海默病论文中发现重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 搭建了一个低成本的 GPU 图像匹配流程，把同一作者不同论文中的每一个图像区域两两比对，并且能够容忍裁剪、缩放、旋转、镜像、重新着色和对比度反转，由此在阿尔茨海默病研究论文中找出了重复使用的图像区域。整个分析在单块 GPU 上只花几天时间、成本不到 100 美元。 出版机构其实已经有识别重复图片的软件，但很少系统性地用于每一篇投稿；一个成本不到 100 美元、可复现的流程，直接削弱了“筛查成本过高”这一理由。由于阿尔茨海默病研究此前已因备受关注的图像操纵指控而受冲击，这类发现让期刊筛查和研究诚信执法的疑问更加尖锐。 该流程按作者过滤，只在同一研究者的论文之间匹配图像，评论者建议将其扩展为覆盖整个文献库的全量两两比对。实际覆盖范围也有限：被撤稿的论文往往会丢失图件文件，许多 NIH 作者手稿从未提交过图件；而且任何匹配结果仍需人工专家核验以排除误报。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 图像诚信筛查旨在发现重复、拼接或不当调整的图件，ImageTwin、Proofig 等商业工具已被部分出版机构采用，通常还要由人类专家对每个被标记的案例进行确认。阿尔茨海默病研究，尤其是围绕淀粉样蛋白 β 寡聚体的工作，因一些高影响力论文被指存在图像操纵而受到严密审视，并推动了关于撤稿与可重复性的更广泛讨论。Handmer 的贡献不在于提出新的检测概念，而在于证明一个通用的 GPU 图像匹配方法可以由外部研究者以极低成本独立运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://imagetwin.ai/posts/figure-reuse-detection/">Figure Reuse Detection - Imagetwin</a></li>
<li><a href="https://www.academia.edu/108221173/A_New_Database_and_Protocol_for_Image_Reuse_Detection">(PDF) A New Database and Protocol for Image Reuse Detection</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者聚焦于成本问题，质疑既然一个人周末就能做完，期刊为何不在每篇投稿上都跑一遍这样的检查；也有人建议不要按作者过滤，而是把所有图像与所有图像进行比对。另一些人批评的不是方法而是呈现方式，认为 AI 生成的文风读起来很费劲，并特别指出“对老人的照护实际上正在让年轻人的未来变得黯淡”这句话令人不适。

**标签**: `#research-integrity`, `#image-forensics`, `#Alzheimers-research`, `#scientific-publishing`, `#GPU-tooling`

---

<a id="item-3"></a>
## [MIT 广义黎曼猜想页面引发 Hacker News 关于 AI 数学证明的激辩](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

一个 Hacker News 讨论帖（363 分、187 条评论）围绕 MIT 托管的、由 Drew Sutherland 维护的广义黎曼猜想（ERH）页面展开，讨论很快转向 AI 生成的数学证明、Lean 形式化验证，以及机器产出的数学是否具备与人类证明同等的认知价值。有评论者指出，讨论中涉及的 Lean 摘要包含 5 处 'sorry' 占位符，这标记着尚未证明的缺口；还有人提到最近一期播客访谈中 Andrew 谈到对 Anthropic 黎曼相关工作的验证，并强调要跨多个内核完成校验。 这场讨论折射出一个真实的转折点：AI 系统如今能给出著名未解问题的候选证明，因此社区的信任越来越依赖于 Lean 证明这类可被机器检查的产物，而不再依赖作者声誉。这条验证流水线以及 Mathlib 等共享基础设施如何演进，将决定数论领域 AI 辅助成果能否被承认为真正的数学。 广义黎曼猜想把经典黎曼猜想推广到任意数域的 Dedekind zeta 函数，断言临界带内所有非平凡零点的实部均为 1/2，且当数域 K = Q 时即退化为经典黎曼猜想。讨论中提出的一个重要警示是：含有 'sorry' 的 Lean 证明在形式化意义上并不完整——证明助手会接受此类文件但标记出缺口，因此一个“已验证”的结论其强度取决于这些占位符是否被彻底消除，以及校验所用内核是否相互独立。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 黎曼猜想是数学中最著名的未解问题之一，它关乎黎曼 zeta 函数零点的位置，若成立则能严格约束素数的分布规律。广义黎曼猜想是它的若干推广之一，针对的是与数域相伴的 Dedekind zeta 函数；而 generalized Riemann hypothesis（GRH）则针对 Dirichlet L 函数。形式化验证指的是用形式化语言书写证明，使 Lean、Rocq 或 Isabelle 等证明助手能够机械地检查每一步逻辑，这正是 Mathlib 这类大型共享形式化数学库对 AI 证明工作至关重要的原因。在 Lean 中，关键字 'sorry' 允许作者留下未证明的待办目标，因此它的出现意味着证明实际上并未完成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 整体情绪是好奇中带有怀疑：有评论者把“vibe-mathing”（凭感觉做数学）比作 vibe coding，预测 AI 数学会沿类似曲线演进，从结构怪异、难以阅读的输出变为精炼、易读的证明。也有人质疑机器给出的长期未解定理证明能否带来人类证明历来产生的多层次理解，并追问各家实验室为何不合力共建 Mathlib 这样的共享基础；多位评论者把 'sorry' 占位符视为不合格的标志，但也有人认为一旦结果通过多个内核的验证，可信度就接近百分之百。

**标签**: `#mathematics`, `#number theory`, `#AI-assisted proofs`, `#formal verification`, `#community discussion`

---

<a id="item-4"></a>
## [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并触发预认证 DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究员 Mohammed al-Ramadany 披露了联发科 mt_wifi 接入点驱动中的漏洞：攻击者无需密码即可接入 WPA2 和 WPA3 网络、恢复 WPA3 SAE 会话密钥，或在认证前触发路由器重启；相关测试基于 GL.iNet GL-MT6000 路由器。 联发科 Wi-Fi 芯片被大量消费级路由器和 OpenWrt 设备采用，因此一个未修复的驱动漏洞就可能让许多网络暴露于无需凭据的无线攻击之下。WPA3 SAE 密钥恢复问题尤其值得关注，因为 SAE 本应增强 WPA3 抵御离线猜测和会话密钥泄露的能力。 公开披露基于对一台 GL.iNet GL-MT6000 路由器的空口测试，研究员称其检查过的固件版本均未修复；摘要未给出受影响芯片、固件版本的完整列表，也未提及 CVE 编号。摘要中的“SAE 密钥恢复”指的是恢复 WPA3 会话密钥，而不一定是直接还原 Wi-Fi 明文密码，但具体机制和利用稳定性并未在摘要中详述。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: 联发科的 mt_wifi 是其许多路由器和接入点芯片组所使用的厂商 Wi-Fi 驱动。WPA2-Personal 依赖预共享密钥握手，而 WPA3-Personal 用 SAE（Simultaneous Authentication of Equals，同时认证对等实体，即 Dragonfly 握手）取而代之，旨在抵御离线密码猜测攻击。预认证漏洞可在客户端证明自己知道网络密码之前被利用，这意味着无线电覆盖范围内的任何人都可能触发它。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Simultaneous_Authentication_of_Equals">Simultaneous Authentication of Equals - Wikipedia</a></li>
<li><a href="https://www.neoteo.com/en/mediatek-mt-wifi-wpa-bypass-reported-on-one-router">MediaTek mt_wifi WPA bypass reported on one router - NeoTeo</a></li>
<li><a href="https://www.systemdesign.academy/explained/mediatek-wifi-driver-vulnerabilities">MediaTek Wi-Fi driver flaws: WPA3 bypass explained</a></li>

</ul>
</details>

**社区讨论**: 评论者称影响“极其严重”，因为联发科 SoC 在路由器中无处不在，且深受 OpenWrt 社区青睐；还有人将其与博通 Wi-Fi 协议栈的类似漏洞相提并论，后者据称未获得 CVE 编号。其他人回忆起历史上即使关闭 WPS 仍可奏效的 WPS 认证绕过漏洞，一名用户还报告其 GL.iNet MT-6000 的 SSH 默认暴露在互联网上。

**标签**: `#security`, `#wifi`, `#vulnerability-disclosure`, `#mediatek`, `#routers`

---

<a id="item-5"></a>
## [Home Assistant 2026.12.2 发布关键安全更新，修复 orjson 漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

2026 年 12 月 11 日，Home Assistant 发布了 2026.12.2 版本，作为一次紧急安全更新，用于修复 JSON 库 orjson 中的严重漏洞；这些漏洞由 Trail of Bits 和 OpenAI 的安全研究人员于 2026 年 12 月 10 日各自独立披露。官方表示目前没有证据表明这些漏洞在任何 Home Assistant 实例中被利用，但仍敦促所有用户立即升级。 Home Assistant 是部署最广泛的自托管自动化平台之一，许多实例通过远程访问功能暴露在公网上，因此核心依赖中出现可远程触发的代码执行路径，对个人爱好者和中小企业用户都构成严重风险。这一事件也凸显了依赖某个迭代迅速的原生库所带来的供应链风险——该库的维护者尚未发布修复版本。 根据 Trail of Bits 的说法，orjson 的这些漏洞会在序列化不可信数据时导致任意代码执行，并允许攻击者在解析不可信 JSON 时篡改应用程序读到的内容；Trail of Bits 和 OpenAI 都在测试中实现了代码执行，而 orjson 上游至今仍未修复。由于上游没有补丁，Home Assistant 只能在自己的依赖栈内部进行缓解，发布说明也强调使用远程访问的用户应优先升级，并随后验证自身配置是否正常。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个流行的 Python JSON 库，以远快于标准库的速度以及原生支持 dataclass、datetime、UUID 和 NumPy 数组的序列化而闻名，因此像 Home Assistant 这样对性能敏感的 Python 项目采用了它。JSON 解析与序列化库在安全上格外敏感，因为它们正好处在不可信输入与应用程序逻辑的交界处，一个缺陷就可能让普通的 API 调用变成远程代码执行。Home Assistant 是一个开源家庭自动化平台，通常运行在树莓派、迷你主机或 Docker 中，它在每个版本中都会附带一组经过筛选并锁定版本的 Python 依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/ orjson : Fast, correct Python JSON library supporting...</a></li>

</ul>
</details>

**社区讨论**: 评论者的态度大体分为谨慎与赞赏两派：一位用户报告在 Docker 加外置配置目录的环境下从 2026.9 升级后丢失了所有设备名称，另一位用户则称 Home Assistant “可能是我所知最容易升级的软件”，赞赏其一键备份并升级的流程。其他人分享了底层 orjson 缺陷的讨论链接和 Nabu Casa 远程访问的相关消息，还有用户表示自己只通过 WireGuard 访问实例，因此感觉基本不受影响。

**标签**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#software updates`

---

<a id="item-6"></a>
## [日本 CA 机构 SECOM 签发 101 万张序列号可预测的缺陷证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 8.0/10

Mozilla 在 Bugzilla 上披露，日本证书颁发机构 SECOM Trust Systems 在其部分签发环境中以系统启动时间作为随机数生成器的种子来生成 X.509 证书序列号，导致约 101 万张证书的序列号随机性不足、可被复现。SECOM 已于 11 月 5 日更换生成器并移除基于时间的种子，截至 11 月 30 日仍有约 143,179 张受影响证书处于有效状态。 按规范，同一签发者签出的证书序列号应当唯一且不可预测，而弱种子的生成器破坏了浏览器、证书透明度日志和吊销机制所依赖的前提，也使依赖方必须应对可能的序列号冲突或看似伪造的重复证书。该事件同时凸显了 Mozilla 根证书计划的监督作用，以及大型 CA 在多大规模上必须多快完成修复与重签。 该缺陷由第三方研究者发现，Mozilla 于 10 月 30 日在 Bugzilla 上通报；SECOM 的修复在 11 月 5 日上线，此后签发的证书不受影响。根本原因是伪随机数生成器中典型的可预测种子缺陷（CWE-337），这意味着序列号空间远小于应有规模且可被枚举，但并不等同于私钥在密码学意义上被攻破。

telegram · zaihuapd · 12月12日 13:39

**背景**: 受信任的公共证书颁发机构负责签发 X.509 证书，这类数字文件把域名与密码学密钥绑定，使浏览器能够建立 HTTPS 连接。每张证书都带有一个序列号，它必须在同一签发者范围内唯一，而由于冲突或可预测性可能引发混淆与错误签发攻击，CA 必须从密码学安全的随机源中取值。包括 Mozilla 在内的浏览器根证书计划负责制定这些规则，并可以对违规的 CA 取消信任，因此此类故障通常会在 Bugzilla 上公开追踪，并通过大规模重签与吊销来处置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ietf.org/archive/id/draft-bonnell-lamps-chameleon-certs-04.xml">A Mechanism for Encoding Differences in Paired Certificates</a></li>

</ul>
</details>

**标签**: `#PKI`, `#CA security`, `#certificate issuance`, `#random number generation`, `#Mozilla`

---

<a id="item-7"></a>
## [OpenAI 发布旗舰模型 GPT-6.3 Astra，首次原生理解音视频](https://t.me/zaihuapd/45738) ⭐️ 8.0/10

据报道，OpenAI 发布了新一代旗舰模型 GPT-6.3 Astra，并在发布当天向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户以及 API 开放。该模型首次可以原生理解音频和视频，Plus、Pro、Business 用户的用量提升至上一代的 3 倍，API 速度提升 25%，而 API 价格保持不变，仍为每百万 token 输入 8 美元、输出 40 美元。 原生音视频理解意味着模型不再依赖“抽帧加字幕转写”的多模态拼接方案，这在架构上是实质性的一步，可能让视频分析变得更快、更便宜。若再叠加 API 价格不变和更高的用量上限，此举将对其他前沿模型厂商形成压力，并降低开发者基于 OpenAI 模型构建应用的成本门槛。 定价维持每百万 token 输入 8 美元、输出 40 美元不变，公告中还提到新增“持久模式（Persistent mode）”以及更快的 API。需要注意的是，该消息仅来自一条简短的 Telegram 公告，既没有配套的技术报告，也没有基准测试数据或独立验证，因此其性能说法目前尚未得到确认。

telegram · zaihuapd · 12月13日 02:29

**背景**: 目前多数多模态模型处理视频的方式是间接的：先把视频抽成图像帧、把音轨转写成文字，再一起送入模型，这会丢失时间与音画对齐信息，并带来额外的延迟和成本。所谓“原生”音视频理解，指的是模型在统一架构中直接接收音视频流。文中提到的 Codex 是 OpenAI 的 AI 编程智能体产品线（包括 Codex CLI、网页版、桌面端和 IDE 集成），其周活跃用户已达数百万，OpenAI 正将其定位为更广泛的企业级智能体平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.haiai123.com/en/hot/13178">OpenAI launches GPT-6.3 Astra with native audio - video ... - HaiAi123</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_Codex">OpenAI Codex</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#model release`, `#API pricing`

---