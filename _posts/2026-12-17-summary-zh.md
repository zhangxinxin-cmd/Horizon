---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 37 条内容中筛选出 5 条重要资讯。

---

1. [Oracle 修复潜伏 24 年的 Oracle24Shell 预认证远程代码执行漏洞（CVSS 9.8）](#item-1) ⭐️ 9.0/10
2. [大型影子图书馆搜索引擎 Anna's Archive 疑似已关闭](#item-2) ⭐️ 8.0/10
3. [谷歌发布 Gemini Titanium：面向网络防御的门控前沿模型](#item-3) ⭐️ 8.0/10
4. [Google Gemini 在 Mac 上推出“电脑操作”功能，可代用户点击输入](#item-4) ⭐️ 8.0/10
5. [吉林大学团队在笼型镧钪氢化物中实现 270K 以上超导，刷新纪录](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Oracle 修复潜伏 24 年的 Oracle24Shell 预认证远程代码执行漏洞（CVSS 9.8）](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 9.0/10

Oracle 在 2026 年 12 月关键补丁更新中修复了代号 Oracle24Shell 的 CVE-2026-127507，这是一个位于 Oracle XML DB 组件中的预认证远程代码执行漏洞，攻击者无需登录即可用 oracle 账户身份执行操作系统命令，CVSS 评分高达 9.8。安全团队建议管理员将数据库升级至 19.33 或 23.26.4 及以上版本（21c 安装 12 月补丁），并收紧默认 TNS 监听器 1521 端口的访问范围。 Oracle 数据库承载着大量企业 ERP、金融和医疗核心业务系统，一个无需认证、可经网络直接触发、并能导致数据库完全失陷、数据外泄和横向移动的漏洞，属于企业面临的最危险级别的缺陷。由于技术分析和第三方利用代码已经流出，任何将 1521 端口暴露在非可信网络中的环境风险都最高。 该漏洞是解析畸形 HTTP 认证头时因整数下溢引发的越界写，既可通过常规 Web 接口触发，也可直接经由 1521 端口的数据库监听器触发，且不会在常规登录失败审计记录中留下痕迹。受影响版本包括 19.3–19.32、21.3–21.24 与 23.4.0–23.26.3（含 Free 版）；9.2、10.2 等已停止支持的老旧版本存在同源底层缺陷，但官方不再提供常规补丁，应尽快升级或严格限制网络访问。

telegram · zaihuapd · 12月16日 16:25

**背景**: Oracle XML DB（XDB）是随 Oracle 数据库默认启用的组件，提供 XML 存储与基于 HTTP 的数据库访问能力。TCP 1521 端口上的 Oracle Net Listener 是客户端把连接移交给数据库的标准入口，Oracle 官方容器镜像默认就会发布该端口，因此研究人员提醒管理员必须检查监听器实际暴露了哪些服务，而不只是看是否开放了独立的 Web 端口。预认证远程代码执行意味着攻击者完全不需要任何有效凭据，而整数下溢则是数值跌破其最小值的情形，在此处导致解析认证头时发生内存破坏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityonline.info/oracle24shell-oracle-database-rce-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): Oracle Database RCE</a></li>
<li><a href="https://socradar.io/blog/oracle24shell-cve-2026-127507/">Oracle24Shell (CVE-2026-127507): What You Need to Know</a></li>
<li><a href="https://orca.security/resources/blog/cve-2026-127507-oracle24shell-24-year-old-oracle-database-flaw-enables-pre-auth-remote-code-execution/">CVE-2026-127507: Oracle24Shell Pre-Auth RCE | Orca</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#Oracle`, `#CVE`, `#database`, `#RCE`

---

<a id="item-2"></a>
## [大型影子图书馆搜索引擎 Anna's Archive 疑似已关闭](https://annas-archive.gl/) ⭐️ 8.0/10

开源元搜索引擎 Anna's Archive 疑似已经下线，其 .gl 域名不再提供服务；该站点原本索引来自 Sci-Hub、Z-Library 和 Library Genesis 等来源的盗版图书与学术论文。这一关闭消息通过该站点自身的网址被报道，并在 Hacker News 上获得 8.0/10 的评分，评论者普遍将其视为开放获取领域的重大损失。 Anna's Archive 已经成为通往影子图书馆生态的事实入口，它把 Sci-Hub、Z-Library 和 LibGen 的记录聚合到一个可搜索的目录中，因此它的消失让没有机构订阅的研究者、学生和读者失去一个关键访问渠道。这一事件也让一个争论更加尖锐：当非正式的、由社区维护的基础设施是知识与付费墙之间唯一的屏障时，长期数字保存的责任究竟该由谁承担。 Anna's Archive 是在 2022 年执法部门试图关闭 Z-Library 后不久上线的，它更像是一个元搜索层而非托管方，只负责把用户指向第三方下载源。评论者指出冗余备份其实很脆弱：一位自行托管者称他花了约 11,000 欧元购置一台配有 18 块 22TB 硬盘的 Dell R740xd2，每月电费约 100 欧元，用于镜像 Sci-Hub、Z-Library 和 LibGen 的内容；其他人则表示种子本身分类不完善、做种者也太少。

hackernews · jarboot · 12月16日 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**背景**: 影子图书馆是指未经版权持有者或出版商授权，就提供图书、学术论文及其他受版权保护材料数字副本免费访问的在线仓库或索引，在许多司法管辖区属于违法或法律地位存疑。Anna's Archive 是这类影子图书馆的开源搜索引擎，由化名 Anna 的创作者在 2022 年执法部门试图关闭 Z-Library 后不久推出；它以元搜索引擎的方式运作，可以定位来自 Sci-Hub、Z-Library 和 Library Genesis 分支等第三方源的内容。由于学术出版商通常把研究锁在付费墙后面，这类站点被缺乏机构订阅的学生和研究者广泛使用，即便出版商一直在对其采取法律行动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna ' s Archive - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Shadow_library">Shadow library - Wikipedia</a></li>
<li><a href="https://torrentfreak.com/annas-archive-opens-the-door-to-z-library-and-other-pirate-libraries-221118/">" Anna ' s Archive " Opens the Door to Z-Library and Other Pirate Lib...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多是惋惜与务实的反思，而非幸灾乐祸；有人引用 David Graeber 的论点，认为当正式制度未能服务好民众时，非正式甚至非法的系统必然会出现，并且是整个社会正常运转所必需的。一些人分享了实际的替代途径——指出 open-slum.org、Z-Library 和 LibGen 已经覆盖了大部分资源，还有较新的 WeLib——另一些人则描述了维持镜像有多困难：混乱的种子分类劝退了潜在做种者，即便是愿意投入的自托管者也发现成本和噪音不小。

**标签**: `#digital-preservation`, `#shadow-libraries`, `#open-access`, `#information-policy`, `#copyright-piracy`

---

<a id="item-3"></a>
## [谷歌发布 Gemini Titanium：面向网络防御的门控前沿模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 8.0/10

谷歌发布 Gemini Titanium，这是一款专为网络防御打造的前沿 Gemini 模型，能力覆盖漏洞发现、可利用性测试、红队演练与补丁编写，并通过需申请审核的 Fairwind Program 受限开放，同时推出名为 Fairwind Beacon 的配套项目。谷歌称，其史上最大收购对象 Wiz 使用 Titanium 在 10 小时内发现了通用模型耗费 400 多小时仍未找到的缺陷。 一款专门针对防御性安全调优的前沿模型表明，大型厂商已把网络安全视为独立的一等产品类别，而非通用场景，它有望显著压缩防御者在告警研判、漏洞可利用性验证和补丁修复上花费的时间。但只向经过审核的客户分发具备攻击潜能的安全 AI，也带来了尖锐问题：谁才有资格保卫自己，小型团队是否被结构性排除在外。 该模型并非公开可用，而是需要提交申请并通过审核流程才能访问；此外，谷歌的风险界定将逆向工程列为比渗透测试更高风险的能力，评论者认为这一排序有悖直觉，因为对防御方而言，快速解析恶意脚本和可执行文件极其有用。此次发布归属于 Google DeepMind 的 Fairwind Program 项目体系，该项目专门用于推出专用型 Gemini 网络安全模型。

hackernews · acossta · 12月16日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**背景**: 随着前沿模型在发现和利用软件漏洞方面能力不断增强，各实验室开始把具备网络攻防能力的模型与通用模型分开发布，并通过“可信访问”类项目对客户进行资格审核后再授予使用权——OpenAI 运行着类似的 Trusted Access for Cyber 项目，AWS 也已在 Bedrock 上代理分发此类厂商计划。Frontier Model Forum 等行业组织和英国 NCSC 等国家级机构陆续发布框架与警告，区分对网络能力模型的蓄意滥用与其能力本身带来的非预期风险，这正是 Titanium 这类受控发布所依托的政策背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models ... — Google DeepMind</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://openai.com/index/trusted-access-for-cyber/">Introducing Trusted Access for Cyber - OpenAI</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者普遍持怀疑态度：有人质疑为何逆向工程会被判定为比渗透测试更危险，有人担心全行业（包括开放权重厂商）的审核要求把独立开发者和非企业用户挡在门外，还有人追问“可信客户”究竟是谁、小型初创公司是否根本无需关注。也有评论者调侃称，谷歌是那只“不朽的蜗牛”，最终会在 AI 竞赛中胜出。

**标签**: `#AI security`, `#Google Gemini`, `#LLM`, `#cybersecurity`, `#model access policy`

---

<a id="item-4"></a>
## [Google Gemini 在 Mac 上推出“电脑操作”功能，可代用户点击输入](https://t.me/zaihuapd/45803) ⭐️ 8.0/10

Google 为 Mac 版 Gemini 应用新增了“电脑操作”功能，可代用户点击、输入、浏览菜单并填写表单以完成任务。据 Bloomberg 报道，该功能已向美国地区订阅 Google AI Plus、Pro 或 Ultra 的 Mac 版 Gemini 用户开放。 继 OpenAI 和 Anthropic 之后，Google 把自主桌面智能体带进了主流消费级应用，意味着普通付费用户（而非仅开发者）也能把多步骤的图形界面任务交给 AI 完成。这也表明 Google 押注于用已落地的安全护栏、而非暂缓推出该能力，来作为消费级智能体普及的差异化优势。 Gemini 在独立的后台窗口中运行，用户可继续使用自己的主屏幕与光标；用户还能限制它可以访问的应用、实时查看其操作、随时暂停，并在关键操作前进行审批。该功能目前仅限美国地区、在 macOS 上订阅 Google 付费 AI 档位的用户使用。

telegram · zaihuapd · 12月16日 05:43

**背景**: “电脑操作”类智能体是像人一样操作图形用户界面的 AI 模型：它们读取屏幕、移动光标、点击按钮、选择菜单并向输入框键入内容，而不依赖 API 或脚本。OpenAI 于 2025 年初通过驱动 Operator 的 Computer-Using Agent（CUA）引入了这一能力，Anthropic 和 Microsoft 随后也推出了类似的桌面自动化工具。由于这类智能体可以带着用户的完整权限行事，厂商通常会配套提供操作前审批、限定应用访问范围，以及任务中途暂停或接管的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/computer-using-agent/">Computer-Using Agent - OpenAI</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html">AI Agent Security - OWASP Cheat Sheet Series</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#computer use`, `#Google Gemini`, `#macOS`, `#AI safety controls`

---

<a id="item-5"></a>
## [吉林大学团队在笼型镧钪氢化物中实现 270K 以上超导，刷新纪录](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬和黄晓丽两个团队分别独立在高压镧钪氢化物中观测到 270K 及以上的超导转变，两篇独立论文同期发表于《自然》。刘广韬团队制备出笼型富氢化合物 LaSc₂H₂₄，并在十余组样品中重复观测到 270K 以上的超导转变；黄晓丽团队则证实立方结构 La-Sc-H 体系同样实现该转变，并通过氢氘替换验证了氢原子振动的关键作用。 这是迄今富氢化合物中报道的最高超导转变温度，把该领域推进到 270K 区间——距水的冰点仅几度，比此前氢化镧的标杆高出约 20K。同样重要的是，结果来自两个相互独立的研究组，这回应了长期困扰高压超氢化物研究的可重复性疑虑，也为理论设计更高温超导材料提供了更清晰的目标。 这些氢化物仍只能在金刚石对顶砧产生的极端高压下实现超导，因此常压应用依然遥远；而且 270K 属于刚刚达到而非大幅超越的转变温度，这使临界温度的精确判定在技术上颇具挑战。黄晓丽团队用氘替换氢后发现转变温度下降约 72K，这一显著的同位素效应证实氢原子晶格振动（声子）主导了电子配对，符合常规 BCS 超导机制。

telegram · zaihuapd · 12月17日 00:46

**背景**: 被称为“超氢化物”的富氢化合物被预言可在高温下超导，原因在于氢是最轻的元素：其原子振动频率极高、与电子耦合很强，按照 BCS 理论这会提高临界温度。2015 年科学家发现硫化氢在极端压力下可在约 203K 超导，2018 至 2019 年氢化镧 LaH₁₀又达到约 250K，但其中部分结论曾因数据可靠性争议而受到质疑。这类材料需在数百万大气压的金刚石对顶砧中合成与测量，而此次 La-Sc-H 工作基于吉林大学马琰铭院士提出的设计思路和刘寒雨教授的理论预测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.toutiao.com/article/7573265326721319464/">超导体中的同位素效应：微观机制与实验验证 - 今日头条</a></li>
<li><a href="https://www.bohrium.com/sciencepedia/feynman/condensed_matter_physics_graduate-isotope_effect_in_superconductors">超导体中的同位素效应 | Bohrium</a></li>
<li><a href="https://fanpusci.blog.caixin.com/archives/236465">压 力山大更 超 导 ｜ 超 导 “小时代”-返朴的财新博客-财新网</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#materials science`, `#condensed matter physics`, `#hydrogen-rich hydrides`, `#research breakthrough`

---