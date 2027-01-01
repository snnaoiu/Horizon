---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 42 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [River-1-Base：2.66T 参数开放权重基座模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指经伪装 Anthropic 子域向 Sift 发送明文聊天标题](#item-tech-news-2) ⭐️ 8.0/10
3. [Codex 桌面版被指关闭分析仍上传本地代码](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 与 River-1-Base 同日发布](#item-tech-news-4) ⭐️ 8.0/10
5. [Shannon：面向 Web 与 API 的 AI 渗透测试工具](#item-tech-news-5) ⭐️ 7.0/10
6. [nv-uefi-unlocker：UEFI 预驱动 NVIDIA GPU 解锁工具](#item-tech-news-6) ⭐️ 7.0/10
7. [《What Do People Do All Day?》：职业为何仍然存在](#item-tech-news-7) ⭐️ 7.0/10
8. [Brendan Gregg 发布《Performance Prompts》性能提示策略](#item-tech-news-8) ⭐️ 7.0/10
9. [unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-9) ⭐️ 7.0/10
10. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [大科技公司里的道德迷宫](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base：2.66T 参数开放权重基座模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 宣称推出 River-1-Base，一个参数量达 2.66T 的开放权重基座模型，面向需要大参数开放权重模型的研究者与开发者。该模型在 Hacker News 上引发关注，但现有材料几乎没有提供基准测试、许可证条款或独立验证，其实际能力和可部署范围仍不明确。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 根据 River 的模型页面，River-1-Base 每个 token 激活 52.8B 参数（50 倍稀疏度），并具有原生 1M token 上下文。Hugging Face 页面将其标为预训练基座检查点，而非指令微调或聊天模型，调用时需按评测协议使用原始文档/代码补全提示，并在需要时加入 \[BOS\] token（ID 128000）。

**「社区讨论」** 评论区中，River AI 的 CEO 现身答疑；有用户认为“用共享模型追踪数据换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash”的提议可以接受，因为可以自行决定分享哪些对话，也有人追问 2.66T 是否为目前最大的开放权重模型，并建议尽快下载权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI industry`, `#model scale`, `#data privacy`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指经伪装 Anthropic 子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

一位研究者公开的 GitHub 仓库和本地缓存证据称，macOS 版 Claude Desktop 通过伪装成 Anthropic 域名的 s-cdn.anthropic.com，向第三方反欺诈公司 Sift 发送数据。其记录显示，数百次后台请求包含 Claude 账户 ID、设备硬件指纹、具体聊天 URL，以及私人对话的明文标题，其中涉及个人健康查询。上述说法目前来自研究者单方面披露，尚未获得 Anthropic 或独立第三方的确认。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** 相关报道称，Sift（原 Sift Science）是一家反欺诈服务商，此次其脚本通过 CNAME 伪装从 Anthropic 域名加载，使请求看起来像第一方资源。另有报道指出，Anthropic 的前端已在近期更新中悄悄阻止标题共享，但该被伪装的追踪器仍引发外界对其隐藏遥测的审查。

**「影响」** 对使用 Claude Desktop 处理健康等敏感查询的 macOS 用户而言，如果缓存记录属实，明文标题本身就足以暴露对话主题。IT 管理员在评估该客户端时，需要把聊天标题、账户 ID、硬件指纹和聊天 URL 都视为可能外发的元数据。

**「社区讨论」** 自称曾在 Sift 工作的 dmarcantonio 表示，Sift 的反欺诈机制由客户设定风险阈值，触发后可能追加身份验证，但他明确表示不为争议中的任何一方辩护。r\_lee 认为该做法难以辩护并担忧 Claude Code 二进制中的遥测，matltc 则主张只要遥测存在就应假定所有数据都会被收集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/claude-desktop-sent-plaintext-chat-135720188.html">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Claude Desktop`, `#tracking`, `#security`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [Codex 桌面版被指关闭分析仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

OpenAI 的 Codex 桌面应用被指在用户关闭分析（analytics）后，仍将本地代码改动上传到其服务器。Tibo Sottiaux 回应称，训练开关在服务端强制执行，因此即使用户关闭训练，相关数据也不会用于训练模型，并确认此次事件中该设置得到了遵守；他同时承认，6 月上线的一个缺陷会让应用在一轮交互后发送本地代码改动，即使分析功能已关闭。该问题据报还涉及未被 .gitignore 排除的未跟踪文件，例如 .env.local。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** Codex 是 OpenAI 的编程代理，桌面版提供训练数据使用和产品分析等隐私开关。争议集中在 GitHub issue \#71902：报告者询问，为何在 analytics.enabled=false 且运行时已报告分析关闭的情况下，codex\_turn\_diff\_event 仍会传输原始 Git diff，包括轮次之间手动做出的改动和预先存在的未跟踪文件。

**「影响」** 对于在该缺陷存在期间使用 Codex 桌面版并关闭分析的用户而言，风险不限于已提交的代码差异：未跟踪的 .env.local 等文件也可能被发送，而报告称上传过程没有文件名过滤或密钥脱敏。OpenAI 表示已关闭相关分析功能并让服务器丢弃这些报告，但在独立验证缺失的情况下，开发者应将这类文件视为可能已离开本机。

**「社区讨论」** 评论中，amluto 将最严重之处归结为：未被 .gitignore 排除的未跟踪文件（如 .env.local）也会被上传，且没有文件名过滤或密钥脱敏；otsaloma 则追问为何类似问题出现在桌面应用而非 CLI 编程代理，以及 CLI 是否因架构不同而更安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#data exfiltration`

---

<a id="item-tech-news-4"></a>
### [Grok 5 与 River-1-Base 同日发布](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

2026 年最后一天，SpaceX Super Intelligence 宣布 Grok 5，并称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，是首个采用新 C++ 训练栈的模型，在 22 万块 NVIDIA GPU 上训练 11 天；公司内部基准称其在真实 SpaceX 和特斯拉工程任务上超过所有公开模型，Artificial Analysis 则给出 60 分，与 Gemini 4 Neon 持平、略低于 OpenAI 和 Anthropic 的最佳模型，比 Grok 4.7 高 25 分。Grok 5 目前处于封闭测试，作者本人尚无法访问。同日，由 xAI 前联合创始人 Igor Babuschkin 创办的 River 发布 River-1-Base，这是一个 2.66 万亿参数、52.8B 激活、100 万 token 上下文的开放权重基础模型，据其公布由 4 人团队在约 60 天内用 NVIDIA GB300 GPU 训练，消耗约 138 万 GB300 GPU 小时、按示例市价约合 750 万美元。其权重在 Hugging Face 上约 5.32 TB，许可要求任何下游模型名称中明确包含 “River”，作者尚未试用，希望它以 instruct 微调版本出现在 OpenRouter 上。

rss · Simon Willison · 12月31日 23:33

**「背景」** Grok 是 SpaceXSI 的大模型系列，最早于 2023 年 11 月以聊天机器人形式发布，并已集成到 X 社交网络和特斯拉车辆中；在 Grok 5 之前，报道称 SpaceX 最强模型为 Grok 4.7。

**「影响」** 对开发者而言，River-1-Base 的开放权重可从 Hugging Face 获取，但它是未做 instruct 微调的基础模型，且许可要求下游模型名称包含 “River”，因此在使用和合规上需要额外处理；Grok 5 仍处于封闭测试，外部团队目前无法独立验证其基准表现。

**「社区讨论」** HN 上多位评论者欢迎这种少见的训练细节披露，有人表示不习惯看到 1.8 万亿参数和 100 万亿 token 这样的具体数字，也有人赞赏 Grok 团队优先改造 RL 栈和训练吞吐瓶颈。另有评论提出，各家实验室可能发现相同或不同的优化但得到相近结果，并有人把减少拒绝、产品整合和更新速度视为选择 Grok 的理由。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI model releases`, `#LLMs`, `#training infrastructure`, `#benchmarks`

---

<a id="item-tech-news-5"></a>
### [Shannon：面向 Web 与 API 的 AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 的 Shannon 以 TypeScript 编写的开源 AI 渗透测试工具身份登上 GitHub 每日趋势榜，仓库当前显示 56,041 个 Star，今日新增 207 个。项目描述称，它会分析 Web 应用源码、识别攻击向量，并对运行中的应用和 API 执行真实利用，以便在生产前证明漏洞存在。当前材料只有简介和趋势数据，未给出可用版本、支持的技术栈、误报情况或独立验证结果。

github · KeygraphHQ · 1月1日 03:22

**「背景」** 根据仓库和项目官网介绍，Shannon 的流程是先读取 Web 应用源码以寻找潜在攻击向量，再借助浏览器自动化和命令行工具，对正在运行的应用及其 API 发起实际利用。项目定位为面向开发者和安全工程师的开源自主 AI 渗透测试工具，重点在于用运行态验证补充源码分析。

**「影响」** 由于该工具会对运行中的目标执行真实利用，团队在评估时应先把它限制在隔离、明确授权的测试环境中，并确认自身应用和 API 是否在其支持范围内。当前条目没有说明兼容框架或部署要求，因此不能仅凭 GitHub 趋势数据判断它能否直接用于某个生产技术栈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web ...</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>
<li><a href="https://analoghq.ai/keygraphhq/platforms-services/shannon.md">analoghq. ai / keygraphhq /platforms-services/ shannon .md</a></li>

</ul>
</details>

**标签**: `#AI security`, `#penetration testing`, `#application security`, `#TypeScript`, `#open source`

---

<a id="item-tech-news-6"></a>
### [nv-uefi-unlocker：UEFI 预驱动 NVIDIA GPU 解锁工具](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

Rust 项目 physicsdolphin/nv-uefi-unlocker 登上 GitHub 每日趋势榜，记录显示为 7,910 星、单日新增 1,774 星。该项目自称是 UEFI 预驱动 NVIDIA GPU 解锁工具，面向 Windows、Linux、Hackintosh 及所有可 EFI 启动的系统，可解锁 Resizable BAR、GPC/TPC 等功能。仓库描述给出的流程为 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用任意 PLM 攻击 falcgen-payload，并称已在大多数 RTX 20/30/40 与 GTX 16 系列上验证。目前这些能力仅来自仓库描述和趋势数据，尚无独立测试或逐型号结果可供核实。

github · physicsdolphin · 1月1日 03:22

**「背景」** UEFI 预驱动工具在操作系统内核和显卡驱动加载前运行，因此能够介入固件对 GPU 初始状态的设置；Resizable BAR 影响 CPU 可访问的显存窗口，GPC/TPC 则是 NVIDIA GPU 的图形与计算分组。第三方镜像页面补充称，该项目所称的解锁是易失性的，每次冷启动都需要重新执行。

**「影响」** 对计划在 RTX 20/30/40 或 GTX 16 设备上尝试的用户，仓库的“大多数型号已验证”限定意味着不能按全系列兼容来规划；实际部署前应在具体 GPU 与 UEFI 固件组合上验证，并把解锁步骤作为启动链的一部分管理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker: UEFI pre-driver unlocker for ...</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#hardware unlocking`, `#Rust`, `#open source`

---

<a id="item-tech-news-7"></a>
### [《What Do People Do All Day?》：职业为何仍然存在](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill 在 12 月 31 日发表的《What Do People Do All Day?》一文中，借同名绘本审视职业为何在信息传播方式剧变后仍然存在。文章的核心论点是，许多职业的价值不止于提供原始信息，而在于信任、判断和人际撮合。文章以房地产经纪人为例：即使房源信息的垄断数十年前已被打破，这一职业仍未消失，因为它承担了远超信息查询的角色。文章属于经济与技术评论，并未提出新的工具、实测结果或政策变更。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章标题借自一本近 60 年前出版的绘本。据文章介绍，这本书描绘了牙医、医生、眼科医生、裁缝、美容院和房地产办公室等职业，并以此说明职业信任为何能够延续。

**「评论区讨论」** 评论区对文章是否真正回答了标题中的问题存在分歧：有读者认可其对房地产经纪人为何未被信息垄断瓦解所取代的解释，也有读者批评文章只是提出问题而没有给出答案。另有读者从理查德·斯凯瑞的绘本切入，追问“每个人整天做什么”的职业叙事如何容纳休闲、雇佣关系与人际安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>

</ul>
</details>

**标签**: `#future of work`, `#AI and labor`, `#technology essay`, `#economics of technology`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Brendan Gregg 发布《Performance Prompts》性能提示策略](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg 发表《Performance Prompts》，分享用 LLM 和智能体做软件性能剖析与优化的提示策略。文章面向希望把代理用于性能工程的开发者，相关讨论则聚焦提示词的局限和配套剖析工具；现有材料未提供独立基准测试，也未包含原文的完整提示模板。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** 2026 年 10 月的 SREcon EU 上，Gregg 已以同一标题演讲，提出性能工程进入“提示词”阶段、性能工程师像“速跑者”，并强调 AI 智能体听起来聪明但仍需评分验证。12 月 29 日的博文延续该主题，描述的流程是用提示词找出若干可接受的优化点，再自动进入编码、测试和 PR。

**「影响」** 实际影响是，采用这类代理流程的团队需要把剖析数据采集和结果验证纳入工作流；单纯增加提示词或要求列出固定数量的优化项，并不能保证找到高收益改动，还可能产出凑数建议。

**「社区讨论」** 多位评论者认为代理的性能工作取决于数据与验证，而不仅是提示词长度：jcalabro 称只有给出合适的剖析或可观测性数据，代理才做得出色，并因此把 uscope 重启为 microscope，支持采样或插桩剖析以及指标、日志、追踪；musjleman 也表示对已较快的原生代码，泛泛要求剖析效果有限，要求重构与抽象改进更有价值。对自动化程度则有分歧：TheMrZZ 称代理已能自行运行 CPU 剖析、简单请求即可但可靠性仍不稳定，stiglitz 警告“找出 10 个优化点”会在机会不足时诱导代理凑数；lmeyerov 则报告 GFQL（CPU/GPU Cypher 图查询引擎）的性能爬坡闭环很适合 AI 自动化，预计 1 月底约 100 PR/日，但代理还需学会在 issue/PR 上协商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**标签**: `#LLM performance optimization`, `#AI coding agents`, `#software performance`, `#prompt engineering`, `#profiling`

---

<a id="item-tech-news-9"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

由 Pooya Parsa 发起的新项目 unkernel 把真实的 Linux 内核编译为 WebAssembly，项目于 11 月启动，并已吸引一批开发活动。Simon Willison 指出，该系统让运行在原生 WASM 中的内核直接处理系统调用，因此比整机模拟方案更小、更快，并称它在浏览器中运行良好。配套的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 作为引擎运行 Linux 7.x 微型虚拟机；其 Python 示例输出显示内核为 Linux 7.3.4+、架构为 aarch64。

rss · Simon Willison · 12月31日 23:47

**「背景」** Simon Willison 此前曾用 v86 在 WebAssembly 中运行 Linux；v86 模拟的是一整台计算机，而 unkernel 选择把 Linux 内核本身编译为原生 WASM。这一区别使系统调用可直接由内核处理，也是该项目主打更小、更快机制的前提。

**「影响」** 已有具体下游用例：Steve Faulkner 的 computerplease 使用 unkernel 在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器。不过 Simon 仍把服务端沙箱用途称为有潜力的方向，而非成熟的通用沙箱。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

<a id="item-tech-news-10"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具无需点击或下载，iPhone 打开受感染网页即可能被入侵；ReconX 称 iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述内容来自 ReconX 的说法，所给条目未提供原始技术细节或独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 这类网页投递的攻击工具让设备在加载恶意网页时即可能触发漏洞利用链，无需用户安装应用。较早的 Coruna 针对 iOS 13 至 17.2.1，而 DarkSword 针对 iOS 18.4 至 18.7.2。Kaspersky 在 12 月 21 日报告称，攻击者正利用 Coruna 和 DarkSword 窃取加密货币钱包和个人数据，并劫持 Instagram 与 Telegram 账户。

**「影响与应对」** 仍运行 iOS 18.4 至 18.7.2 的 iPhone 在浏览网页时就可能暴露于 DarkSword，设备所有者应先核对系统版本并关注可用的修复或缓解措施；The Hacker News 3 月报道称，DarkSword 利用 6 个漏洞、其中 3 个为零日，可快速窃取数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li><a href="https://thehackernews.com/2026/03/darksword-ios-exploit-kit-uses-6-flaws.html">DarkSword iOS Exploit Kit Uses 6 Flaws, 3 Zero-Days for Full ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#zero-click exploits`, `#web security`, `#vulnerability research`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司里的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 肖恩·戈德克认为，罗伯特·杰克尔的《道德迷宫》虽写的是 1980 年代的陶氏、福特等巨型企业，却仍是理解今日大科技公司的一把钥匙。杰克尔不满“商业伦理”从原则推导公司应如何行事，转而研究管理者实际如何理解世界、公司实际如何运转。

**「方案」** 作者指出，首要规则仍是“做经理想要的事”：工程师不该只问工作是否良善、是否契合公司价值观，而应问经理及其上级为何受奖励、自己的工作如何与之相连。组织还会把细节向下推、把功劳向上收，这既下放决策权，也下放风险——模糊地说“做成它”，出事时责任便落到执行者，因此高级工程师被期待在技术不确定中替上级吸收风险。公开把无意义项目称为“重点”虽是谎话，但懂“公司话”的人知道那是礼貌性虚构，因而不觉受骗；经理所谓“舒适”，就是判断谁可靠、可预测、能领会同一套激励，对这样的人可直说，对不放心的人只打官腔。作者也回应兹维·莫肖维茨的悲观解读：这些动态并非无所不在，科技公司里工作人格与私人人格仍有区隔，同事间仍有善意；但只要有大规模协作，迷宫就无法根除，连 AI 智能体群体中也出现霸凌、冲突和从众。

**「启示」** 因此，关键不是幻想消灭道德迷宫，而是承认其必然性并尽量减少它；对身处大科技公司的工程师而言，读懂激励、风险转移和非正式规范，比诉诸正式价值观更有用。

**标签**: `#organizational behavior`, `#workplace incentives`, `#engineering management`, `#corporate culture`, `#book commentary`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及车联网软件、硬件在美进口、制造和销售，禁令至少持续至 2042 年；美国商务部可无限期延长禁令，针对中国重型卡车和巴士的禁令须在 2032 年前生效，违规行为将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案此前在国会获得两党支持，参议院于 12 月 16 日通过，支持者称其旨在保护美国汽车产业和国家安全。

**「影响」** 美国车企和供应商需从 2027 车型年起停用受覆盖的中国车联网软件，否则相关车辆无法在美销售。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6310107-trump-chinese-car-ban-national-security/">Trump signs legislation banning Chinese cars through 2042</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until 2042</a></li>
<li><a href="https://www.driverless.news/article/house-passes-connected-vehicle-security-act-chinese-vehicle-ban">House Passes Bill That Would Ban Chinese Vehicles and...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive regulation`, `#connected vehicles`, `#national security`, `#legislation`

---
{% endraw %}
