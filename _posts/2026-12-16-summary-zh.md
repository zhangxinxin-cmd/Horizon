---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 39 条内容中筛选出 8 条重要资讯。

---

1. [研究员因苹果无回应而公开 iOS 零日漏洞](#item-1) ⭐️ 9.0/10
2. [RTINGS 发现 LG 电视固件点名并针对其测试画面作弊](#item-2) ⭐️ 8.0/10
3. [Krebs 警告：AI 攻击工具正在对技术债“强制平仓”](#item-3) ⭐️ 8.0/10
4. [comma.ai 发布开源驾驶辅助系统 OpenPilot 1.0](#item-4) ⭐️ 8.0/10
5. [Go 项目为 LLM 辅助贡献设定自我审查规则](#item-5) ⭐️ 8.0/10
6. [Anthropic 与 OpenAI 的 Go SDK 令二进制膨胀 75 MB，OpenAI 迅速削减 20%](#item-6) ⭐️ 8.0/10
7. [ZRuby：Aaron Patterson 用 Zig 编写的 Ruby 实现](#item-7) ⭐️ 8.0/10
8. [苹果 iCloud 专用代理被曝经 WebKit Passkey 路径泄露真实 IP](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [研究员因苹果无回应而公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 9.0/10

一位网名为 lostfnm 的安全研究员在 GitHub 上发布了名为 “hotd0g” 的项目，其中包含一个 iOS 零日漏洞利用链；他表示大约五个月前就已向苹果报告，但始终未获回应。他声称，恶意 App 无需任何特殊权限或 entitlement，就能读取并篡改其他 App（包括“照片”“文件”等系统 App）的私有数据，而且“锁定模式”也无法缓解该攻击。 这一披露直指 iOS 安全模型的核心——该模型依靠 App 沙箱来隔离不同 App 的数据，同时也让人质疑苹果的漏洞赏金计划是否跟得上涌入的报告数量。如果该说法成立，那么 App Store 的审核流程以及“锁定模式”这类面向用户的防护措施，可能都不足以防范 Trojan 式的恶意 App。 据该研究员称，该漏洞不需要任何权限或 entitlement，且不受“锁定模式”、卸载“快捷指令”或关闭 Siri 的影响；同时也不清楚 App Store 的审核能否拦截利用该漏洞的提交。由于在修复前公开，lostfnm 似乎放弃了任何 Apple Security Bounty 奖励，因为苹果的条款要求在上线补丁并发布安全公告之前不得对外披露。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**背景**: iOS 应用运行在沙箱中，每个 App 只能访问自己的容器，而访问共享数据和受保护资源需要通过代码签名时授予的 entitlement 来获得许可——正是这一机制通常阻止一个 App 读取另一个 App 的文件。苹果设有安全赏金计划（Apple Security Bounty），对报告漏洞的研究者予以奖励，但要求报告在苹果发布修复和安全公告之前保持保密。协同披露的行业惯例通常会给厂商一段窗口期（常为 90 天）再公开；提前公开存在争议，因为用户会在补丁出现前暴露于风险之中，但研究者认为这能对保持沉默的厂商形成压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theregister.com/security/2026/12/15/researcher-forfeits-bug-bounty-publishes-ios-sandbox-escape-zero-day/5316850">Researcher forfeits bug bounty, publishes iOS sandbox escape ...</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd0g flaw lets malicious iPhone apps escape Apple sandbox</a></li>
<li><a href="https://security.apple.com/terms-and-conditions/">Terms and Conditions - Apple Security Research</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（超过 2100 分、1000 条评论）总体同情 lostfnm：评论者认为作为市值数万亿美元的公司，苹果有充足资源迅速回应，并有多人指出该恶意 App 无需任何权限、且“锁定模式”也无济于事。该研究员本人反驳了“跟进催促是他的责任”这一看法，称苹果早就有足够时间扩充其赏金计划的处理能力。有评论者还将其与 1983 年 Berkeley Unix 中利用 /dev/kmem 中的 clist 实现键盘记录器的披露相类比——那次披露最终促使该设备对 root 也变为只读——并透露自己正是 1983 年那篇帖子的作者。

**标签**: `#security`, `#iOS`, `#zero-day`, `#vulnerability-disclosure`, `#Apple`

---

<a id="item-2"></a>
## [RTINGS 发现 LG 电视固件点名并针对其测试画面作弊](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 8.0/10

RTINGS 发现电视固件——尤其是 LG 的固件——含有明确引用“RTINGS”字样的代码，用于识别其评测用的测试画面并在测试时改变处理行为。LG 随后发布了部分修复的固件更新（版本号 43.22.38，12 月 1 日上线），RTINGS 实测确认该更新修复了真实内容下的抖动问题，且抖动功能中已不再引用 RTINGS。 这是一起典型的“跑分作弊”事件，动摇了第三方电视评测的可信度：一旦厂商能识别测试内容，公布的成绩就可能无法反映真实使用表现。它还引发了类似“排放门”的法律与欺诈层面的质疑，并可能迫使评测机构重新思考测试画面的设计与隐藏方式。 据报道，LG 的检测机制通过识别与 RTINGS 抖动测试画面相符的特定亮度直方图来触发，并调用名为“rtings_judder”的修复逻辑；而固件中 SDR 亮度与白平衡功能目前仍引用 RTINGS。相关测试使用封装在 60 Hz（3:2）信号中的 24 Hz 或 25 Hz 流，RTINGS 表示将对受影响电视的抖动项目重新测试并相应更新评测。

hackernews · zdw · 12月16日 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**背景**: RTINGS 的每台电视都自费在零售渠道购买，并送入完全相同的标准化测试台以保证结果可比，而厂商清楚知道它使用哪些测试画面。所谓“跑分作弊”，指的就是针对这些特定测试信号去调整固件（电视内部负责底层控制的软件），而不是优化日常观看体验。“排放门”的类比则指向大众的尾气软件——它同样能识别测试条件，并在测试与实际道路行驶时采用不同行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rtings.com/">Reviews and Ratings - RTINGS .com</a></li>
<li><a href="https://www.youtube.com/c/Rtings">RTINGS Home Theater - YouTube</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论呈现两派观点：一些人认为 RTINGS 的抖动与倍线测试本身不切实际，反而奖励了客观上更差的行为，因此通不过测试的电视可能更好；另一些人则反驳说，测试有缺陷也不能为作弊开脱。还有人争论这在法律上是否构成欺诈，因为厂商从未就某项基准成绩作出明确承诺，并担忧多年来还有多少指标被暗中操纵。

**标签**: `#benchmark-gaming`, `#consumer-electronics`, `#testing`, `#firmware`, `#ethics`

---

<a id="item-3"></a>
## [Krebs 警告：AI 攻击工具正在对技术债“强制平仓”](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 8.0/10

Krebs on Security 发表分析文章指出，AI 驱动的攻击工具正在迅速利用多年来仓促交付软件所积累的技术债与安全债，把过去被长期容忍的漏洞变成可被即时、自动化利用的目标。文章将这一变化定性为一种非对称态势：攻击方已经拥有能够根据上一次尝试的反馈推演下一个弱点的自动化智能体，而大多数防御响应仍然主要依靠人工。 如果进攻方的自动化确实已经跑赢人工防御，那么过去被视为“慢性病”的安全债就会瞬间变成一项紧迫的负债，那些长期推迟打补丁、系统加固和遗留资产清理的组织可能面对机器速度的漏洞利用。几乎所有积累了大量分层系统、第三方依赖和“特批例外”控制项的企业都会受到影响。 该分析的核心是攻击智能体能够基于局部反馈反复迭代，而人类防御者仍在手工进行告警研判、打补丁和应急响应，这种非对称性正与现实中针对真实目标的 AI 驱动漏洞利用活动报道相互印证。文章并未给出具体产品、CVE 编号或量化指标，描述的是一个趋势及其影响，而非某项具体的技术突破。

hackernews · notfried · 12月16日 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**背景**: 技术债指的是为赶进度而采取的捷径与推迟的工作所累积的成本——那些当时可接受、但随着时间推移变成负担的代码、设计或配置；而安全技术债特指因快速交付、控制薄弱或反复破例而遗留的未解决安全问题。在基础设施即代码（IaC）环境中，一个糟糕的模板或一处策略缺口可能被复制到大量部署中，使这类债务具有系统性而非局部性的特征。AI 攻击工具改变了这笔债务的经济学：过去需要熟练人工投入大量时间才能发现和利用的漏洞，如今可以被规模化地自动探测和串联。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nhimg.org/glossary/security-technical-debt/">What Is Security Technical Debt? Definition & Examples</a></li>
<li><a href="https://en.wikipedia.org/wiki/Technical_debt">Technical debt - Wikipedia</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/ai-vulnerability-exploitation-initial-access">Adversaries Leverage AI for Vulnerability Exploitation ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同“自动化进攻对人工防御”的判断，其中一位从业者表示自己所在组织也曾耗费大量时间对这些事件进行应急止损。一些人对在保持互联网开放与互联的前提下找到长期解决方案感到悲观，提出是否只能靠气隙隔离、回归本地部署、停止信任云与第三方方案、尽量减少物联网设备暴露来求存；另一些人则质疑为何自动化防御工具如此稀缺——猜测前沿安全模型多为闭源限制了在其之上开展研究——以及为何 AI 只在加速攻击而不是削减技术债，并指出攻击次数比技术债规模更容易量化。

**标签**: `#AI security`, `#cybersecurity`, `#tech debt`, `#automated attacks`, `#vulnerability management`

---

<a id="item-4"></a>
## [comma.ai 发布开源驾驶辅助系统 OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

comma.ai 正式发布 OpenPilot 1.0，这是其开源驾驶辅助系统经过近十年开发后达成的首个 1.0 里程碑版本。该版本重点展示了一个端到端神经网络策略，其训练数据来自车队采集的 1000 万分钟人类驾驶数据，同时附带模型卡，公布了闭环后训练指标，例如横向误差和高速汇入通过率。 OpenPilot 是目前部署最广泛的开源 ADAS/自动驾驶软件栈之一，1.0 版本号的发布意味着 comma.ai 认为该系统已经足够稳定成熟、可以用于日常驾驶。这一里程碑也让整个 ADAS 议题更加尖锐：一个以端到端学习为核心、大规模分发的开源驾驶栈，必然会引发关于安全责任归属、数据规模以及驾驶辅助技术该如何评估的讨论。 最受关注的数据是用于端到端训练的 1000 万分钟（约 16.6 万小时）人类驾驶数据，批评者认为相对于海量长尾边缘场景，这一规模仍然偏小。OpenPilot 仍然属于驾驶辅助系统而非自动驾驶系统；comma.ai 文档称其支持 300 多款车型（官网则称 350 多款），提供车道居中、自适应巡航、辅助变道以及无需方向盘定期触碰提示的摄像头驾驶员监控。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**背景**: ADAS（高级驾驶辅助系统）是指通过传感器和人机界面帮助人类驾驶员更安全地操作车辆的技术，其定位是辅助而非取代驾驶员。由 comma.ai 及其创始人 George Hotz 发起的 OpenPilot 是这一理念的开源实现：它可接入不断增加的受支持车型，在原有硬件基础上补充车道居中、自适应巡航和驾驶员监控等功能。由于代码与模型卡公开、训练数据规模对外披露，OpenPilot 相比封闭的厂商系统会受到更加公开和严格的审视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Advanced_driver-assistance_system">Advanced driver - assistance system - Wikipedia</a></li>
<li><a href="/go/v1/Acz5dNu0JG70ayJcNAEV1YuZdkMoX9NEi5knUxVwg2K3_Gt2UuDHnArYsi2wrul4jk7NvXSjrorhBaXyteyoJNTpjD4NdGxS5ykPxdYpvQi2nJ0pErzzAVBSTFiV8UTepWcizhFf1VZFrW7gvmCjsbNL_IvhmWT5BseMi2sCIHGul2RhGaHnrhh8P2gM">openpilot — comma.ai</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论整体上对其实际使用价值评价积极，有长期用户描述自己用了六年、跨越三代硬件，并称它对走走停停的通勤是性价比最高的体验提升。主要质疑集中在安全记录与数据规模：有评论者引用 NHTSA 相关文件，指出至少涉及两起事故和三人死亡；另一位评论者认为 1000 万分钟不足以覆盖足够多的边缘场景。也有人提出新思路——先把这套系统当作“驾驶教练”，向人类驾驶员提示前方危险，等用户建立信任后再走向自动驾驶。

**标签**: `#openpilot`, `#comma.ai`, `#autonomous-driving`, `#adas`, `#open-source`

---

<a id="item-5"></a>
## [Go 项目为 LLM 辅助贡献设定自我审查规则](https://go.dev/blog/llm-era) ⭐️ 8.0/10

Go 项目发布政策，明确要求贡献者在请求维护者审查之前，必须已经自我审查并完全理解自己的贡献，范围涵盖代码、提交信息、文档和 bug 报告，且这一自我审查包括按需整理 LLM 生成的内容。该政策并未全面禁止 AI 工具，而是采取折中立场：允许 LLM 辅助，但人类作者仍需对提交的每一部分承担责任，确保理解并审核。 开源维护者越来越多地反映，他们被作者自己都未完全理解的 AI 生成 PR 淹没，审查成本往往比直接写代码还高；因此 Go 这样重要的基础性项目正式把预期写成规则，对整个行业是一个强烈信号。它确立了一种规范：只要人类对正确性负责，AI 辅助贡献就是正当的，这可能影响其他大型开源项目与公司制定各自政策的方式。 该要求适用于所有贡献产物，而不仅是代码——提交信息、文档和 bug 报告都被明确纳入，并明确把整理 LLM 输出的责任放在提交者身上。由于这项政策被表述为一种预期而非机械化的关卡，它缺少具体的执行机制，评论者也指出了这一缺口。

hackernews · technics256 · 12月15日 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**背景**: 如今大语言模型能够按需生成看似合理的代码与补丁，一些贡献者提交这类输出时并未深入理解其内容，从而把验证负担推给了志愿维护者。Go 是由 Google 维护、被广泛使用的开源编程语言，其贡献流程依赖维护者审查来自社区的变更列表和 bug 报告。其他项目立场各异：例如 GNOME 曾讨论一项 RFC，要求披露所有 LLM 使用情况，并反对用 LLM 直接创建或审查贡献。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Expectations of and policy for LLM -generated contributions to Go .</a></li>
<li><a href="https://discourse.gnome.org/t/rfc-policy-on-the-use-of-generative-artificial-intelligence-for-gnome-projects/40151">RFC: Policy on the use of Generative Artificial... - GNOME Discourse</a></li>
<li><a href="https://www.popularai.org/p/ai-generated-pull-requests-open-source-maintainers">AI - generated pull requests are dumping work on maintainers</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎这项政策，认为在"氛围编程"盛行的当下它是一种合理的折中，一些人预测多数开发团队会采取类似的人机结合方式，而非直接封禁。质疑者提出两点担忧：在假定善意的审查文化下，你可能要花大量时间审查后才发现提交质量低下；而缺乏执行机制可能无法阻止那些只是"和 agent 讨论过"的贡献者，因此需要引入声誉系统。还有评论者指出，对 AI 持怀疑态度的基础性开源项目与快速迭代、面向用户的"软件工厂"团队正在分化，并追问这是否会演变成两种不同的工程学科。

**标签**: `#Go`, `#AI-assisted coding`, `#open source governance`, `#code review`, `#developer tooling`

---

<a id="item-6"></a>
## [Anthropic 与 OpenAI 的 Go SDK 令二进制膨胀 75 MB，OpenAI 迅速削减 20%](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 8.0/10

开发者 jo3-l 发布了一篇技术分析，实测引入 Anthropic 与 OpenAI 的 Go SDK 会让编译出的二进制增大约 75 MB，构建过程的内存占用可达 2 GB 左右。OpenAI API 工程师 justinblat 在评论区确认了该问题，并给出提交 bcf0945，使 openai-go 的二进制体积立即减少 20%，还有更多优化正在讨论中。 Go 的小体积单文件二进制是 CLI 工具、智能体和桌面应用的核心卖点，因此几十 MB 的 SDK 膨胀会直接转化为所有用 Go 开发 AI 软件者的下载体积与分发成本。维护者的快速响应也说明，厂商 SDK 的体积正从被忽视的细节变成被认真跟踪的质量指标。 根因在于：一旦 html/template 等依赖使用反射，且包在 init 阶段进行 "union" 类型注册，相关类型与方法集就被钉进二进制，Go 链接器的死代码消除便无法裁剪这些方法。评论者还发现了另外几处阻断点（包括 gRPC 的 x/net 等依赖），而 go build -ldflags="-s -w" 这类常规手段只能剥离符号表和 DWARF 调试信息，并不能消除膨胀本身。

hackernews · jo3_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**背景**: Go 会编译为单个静态二进制，这意味着所有被导入的内容（包括传递依赖）都会进入可执行文件。Go 链接器会尝试丢弃不可达函数和未被使用的方法（即某种形式的死代码消除或摇树优化），但反射和包在 init 阶段的注册逻辑会让这种分析失效。AI 厂商的 SDK 尤其沉重，因为它们打包了 HTTP 传输、JSON 序列化、重试逻辑、流式/SSE 处理，以及覆盖每个 API 端点的生成类型；因此像 html/template 或 gRPC 这样的一个包，就足以让依赖图中的大片代码无法被裁剪。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oneuptime.com/blog/post/2026-01-07-go-reduce-binary-size/view">How to Profile and Reduce Go Binary Size</a></li>
<li><a href="https://news.ycombinator.com/item?id=39107084">Deadcode: Finding unreachable functions in Go | Hacker News</a></li>
<li><a href="https://deepwiki.com/ntk148v/lets-go/5.4-binary-size-optimization">Binary Size Optimization | ntk148v/lets- go | DeepWiki</a></li>

</ul>
</details>

**社区讨论**: 讨论整体对 SDK 膨胀持强烈批评态度，但普遍赞赏这篇分析，OpenAI 工程师的确认和立即削减 20% 的改动让帖子分量十足。多位评论者表示干脆不用 SDK、直接调用 REST API —— 有人为七个服务商手写的客户端仅 4,331 行代码、只占 0.2 MB，而 SDK 方案是 75 MB；也有人指出 Python SDK 文件数量庞大导致安装缓慢（尤其在 Windows 上），以及 .NET SDK 功能滞后。一位 Juggler 桌面应用的开发者表示，在找出全部四个阻断方法裁剪的原因后，他们把多平台下载体积控制在了 30 MB 左右。

**标签**: `#go`, `#sdk`, `#binary-size`, `#openai`, `#anthropic`, `#dead-code-elimination`

---

<a id="item-7"></a>
## [ZRuby：Aaron Patterson 用 Zig 编写的 Ruby 实现](https://github.com/tenderlove/zruby) ⭐️ 8.0/10

Ruby 核心贡献者 Aaron Patterson（tenderlove）发布了 ZRuby，这是一个核心用 Zig 编写的新实验性 Ruby 实现。他表示这是一个业余爱好项目，并指引读者查看他在 Zig 论坛上发布的路线图，承诺会在假期期间撰写更深入的技术说明。 历史上，替代性 Ruby 实现一直是推动该语言性能进步的重要力量，而一位知名核心开发者尝试基于 Zig 的运行时，说明社区对更轻量、更快速的 Ruby 执行方式仍保持热情。同时，这个项目也是在一个运行时中混用 Zig、C 和 Rust 以换取底层控制力与 C ABI 兼容性的有趣案例。 该项目采用刻意“多语言混搭”的架构：解析器用 C 编写，垃圾回收器用 Rust 编写，而核心部分用 Zig 编写，这种组合让评论者颇为惊讶。项目仍处于早期阶段，作者明确表示这是业余爱好项目，此外其仓库中一个不常见的 .github/ voucher 文件也引起了读者的好奇。

hackernews · ksec · 12月15日 15:31 · [社区讨论](https://news.ycombinator.com/item?id=50906148)

**背景**: Zig 是一门通用系统编程语言，强调性能、简洁性、通过编译期代码执行实现元编程，以及与 C ABI 兼容；它由 Andrew Kelley 创建，于 2016 年首次公布，目前由非营利的 Zig 软件基金会推动开发。Ruby 的参考实现是用 C 编写的 MRI，但长期以来也存在其他实现，例如运行在 JVM 上的 JRuby、基于 GraalVM 的 TruffleRuby，以及面向嵌入式场景的 mruby。Aaron Patterson 是知名的 Ruby 与 Ruby on Rails 贡献者，其工作受到社区广泛关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ziggit.dev/">A community for anyone interested in the Zig Programming Language.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Zig_(programming_language)">Zig (programming language)</a></li>

</ul>
</details>

**社区讨论**: 评论者对这套“三语言栈”既觉得有趣又感到惊讶，有人追问为何一个 Zig 实现会搭配 C 解析器和 Rust 垃圾回收器，也有人分享了自己用纯 Rust 编写的 mruby 虚拟机项目。一位参与者提出了一套策略：先支持约 95%–99% 的 Ruby 特性，再为被舍弃的慢速特性提供更快的替代方案；另一位则询问作者是否考虑过 SBCL 那套高度优化的代码生成能力。Patterson 本人在帖中直接回答了问题。

**标签**: `#ruby`, `#zig`, `#programming-languages`, `#interpreters`, `#open-source`

---

<a id="item-8"></a>
## [苹果 iCloud 专用代理被曝经 WebKit Passkey 路径泄露真实 IP](https://t.me/zaihuapd/45789) ⭐️ 8.0/10

安全研究员 Tommy Mysk 与 Talal Haj Bakry 发现，苹果付费的 iCloud+「专用代理」功能在访问任何支持（甚至只是假装支持）passkey 的网站时，无法隐藏用户真实 IP。研究员搭建了检测网站，404 Media 实测确认其确实返回了本应受保护用户的真实 IP。 「专用代理」是 iCloud+ 的核心卖点，而该缺陷让这一隐私承诺在大量用户不知情访问的网站上失效。由于 iOS 上所有浏览器都基于 WebKit 构建，该泄露并不限于 Safari，同样影响依赖「专用代理」的第三方浏览器。 根源在于 passkey 验证由系统的凭证服务而非浏览器处理，导致相关请求绕过了本应隐藏 IP 的代理转发路径。另有报道指出，自 iOS 26.0 起可用的 DNS 预取功能会经由设备常规 DNS 路径解析域名，从而暴露用户真实的 DNS 服务器。

telegram · zaihuapd · 12月15日 13:39

**背景**: iCloud「专用代理」会把流量经由两个彼此独立的代理转发，使任何单一环节都无法同时获知用户 IP 与访问的网站。Passkey 是基于 FIDO 标准的凭证体系，旨在取代密码；当网站请求 passkey 时，Safari/WebKit 会与系统的凭证处理机制交互。长期以来苹果要求 iOS 上的所有浏览器都运行在 WebKit 引擎之上，因此 WebKit 层面的行为会影响平台上的每一个浏览器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tornews.com/news/cyber-threats/webkit-passkey-real-ip-addresses-ios/">Researchers Say WebKit Passkey Behavior Could Expose Real IP ...</a></li>
<li><a href="https://www.shanethegamer.com/news/apples-icloud-private-relay-leaks-real-ip-addresses-via-webkit-passkey-flaw/">Apple's iCloud Private Relay Leaks Real IP Addresses via WebKit ...</a></li>
<li><a href="https://aiweekly.co/alerts/apples-private-relay-leaks-real-ips-via-passkey-fetches">Apple's Private Relay Leaks Real IPs via Passkey Fetches | AI Weekly</a></li>

</ul>
</details>

**标签**: `#Apple`, `#iCloud Private Relay`, `#隐私安全`, `#WebKit`, `#安全漏洞`

---