---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 51 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](#item-tech-news-1) ⭐️ 8.0/10
2. [Cursor 官方插件规范与插件仓库获关注](#item-tech-news-2) ⭐️ 7.0/10
3. [agent-sprite-forge：代理技能生成可玩 2D 游戏](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenBMB VoxCPM 无分词器多语言 TTS 登 GitHub 日趋势榜](#item-tech-news-4) ⭐️ 7.0/10
5. [nv-uefi-unlocker 借 UEFI 解锁 NVIDIA 计算单元](#item-tech-news-5) ⭐️ 7.0/10
6. [Ladybird 浏览器引擎推出 Windows alpha 版](#item-tech-news-6) ⭐️ 7.0/10
7. [转义序列可指纹识别终端模拟器](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX 被指秘密使用 Anthropic 模型训练 Grok](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计将进一步加息，部分支持更大幅度](#item-finance-news-1) ⭐️ 9.0/10
2. [工信部、市场监管总局现场督导比亚迪等五家企业账期管理](#item-finance-news-2) ⭐️ 7.0/10
3. [市场监管总局发布外卖补贴规范十条](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构 12 月 30 日发布联合声明，呼吁加速迁往后量子密码；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南还称，RSA 等算法将在 2028 年底后弃用，2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码迁移旨在量子计算机足以破解现行公钥算法之前，替换 RSA、椭圆曲线等加密基础，涉及密钥、协议和长期系统的同步升级。美国政府机构此次通过弃用与禁用时间表，把迁移从长期研究方向推进到具体的合规规划。

**「影响」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统需在 2027 年底前完成迁移，否则将落入指南的禁用范围；仍依赖 RSA 的组织则应把 2028 年底弃用和 2032 年底拟全面禁用纳入密码资产盘点与替换计划。

**「社区讨论」** 有评论者认为，把 RSA 以及 P-384 及以上椭圆曲线的弃用安排在 2028 年底之后过于漫长，并质疑在技术快速变化时提前两年设定时间表是否现实。另有评论者猜测，相关担忧可能源于经典攻击而非量子计算突破，并指出新指南相较此前公告对具体算法类别更明确；也有人仍在询问 SSH 密钥和 JWT 应改用哪些算法。

**标签**: `#后量子密码`, `#NIST`, `#密码迁移`, `#网络安全`, `#标准政策`

---

<a id="item-tech-news-2"></a>
### [Cursor 官方插件规范与插件仓库获关注](https://github.com/cursor/plugins) ⭐️ 7.0/10

Cursor 的官方插件规范与插件仓库 cursor/plugins 正在 GitHub 趋势榜上获得显著关注；该仓库使用 TypeScript，描述为“Cursor plugin specification and official plugins”。截至榜单快照，仓库累计获得 32,940 颗星，当日新增 2,574 颗星。当前可获得的信息仅为趋势页元数据，未包含 README、规范细节或插件清单，因此具体能力和兼容性尚无法据此核实。

github · cursor · 12月31日 03:13

**「背景」** 插件规范用于定义编辑器如何发现、加载和调用扩展能力，官方插件仓库则通常提供遵循该规范的示例与实现。cursor/plugins 将规范与官方插件放在同一个 TypeScript 仓库中，其热度体现了开发者对 Cursor 扩展生态的关注。

**「影响」** 根据 Cursor 文档，Cursor 同时支持 Agent Plugins 开放标准与自有插件格式，用户可在 Customize 页面安装和管理插件，或浏览 Cursor Marketplace 中的官方插件；社区插件与 MCP 服务器则可通过 cursor.directory 查找。开发者若基于该仓库构建或贡献插件，应先确认目标插件遵循的格式及对应的分发渠道，避免混用不同格式或渠道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cursor.com/docs/plugins">Plugins | Cursor Docs</a></li>

</ul>
</details>

**标签**: `#AI coding assistants`, `#IDE extensibility`, `#TypeScript`, `#developer tools`, `#open source`

---

<a id="item-tech-news-3"></a>
### [agent-sprite-forge：代理技能生成可玩 2D 游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

GitHub 趋势项目 agent-sprite-forge 提供一组 AI 代理技能，可将自然语言请求转化为 2D 游戏美术资源，包括角色、动作和地图，并已扩展到能够直接在浏览器中游玩的整款游戏。项目以 Python 编写，当前 GitHub 页面显示 14,948 个星标，其中当天新增 2,326 个。现有元数据未给出具体版本、安装方式、支持的代理或引擎，也没有独立验证结果，因此其游戏生成能力目前只能按项目自述理解。

github · 0x0funky · 12月31日 03:13

**「背景」** 该项目将资产生成流程封装为可供 AI 编程代理调用的技能；第三方仓库索引将其描述为可根据提示生成 2D 精灵图、透明 PNG 帧和动画 GIF 的工具。仓库演示视频的介绍还称，场景、角色、首领、装备与特效由 ASF 制作，其中 Claude 负责导演、Codex 负责绘制，部分动作参考 Grok 片段。

**「影响」** 对于需要快速制作 2D 原型的开发者，该项目允许通过代理技能从请求生成角色、动作、地图及浏览器可玩版本，覆盖从素材到可玩成果的多个环节。但来源未说明生成资产的授权、可商用性、引擎兼容性及质量控制，纳入正式项目前需要核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn a request...</a></li>
<li><a href="https://githubsignals.io/repo/0x0funky/agent-sprite-forge/">agent - sprite - forge by 0 x 0 funky — GitHub Signals</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#game development`, `#generative AI`, `#Python`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenBMB VoxCPM 无分词器多语言 TTS 登 GitHub 日趋势榜](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB 的 VoxCPM 登上 GitHub 每日趋势榜，项目自我定位为面向多语言语音生成、创意音色设计和逼真声音克隆的无分词器 TTS 工具，使用 Python 实现。GitHub 页面显示其累计获得 46,819 颗星，当天新增 495 颗。当前条目仅提供项目简介和热度数据，未给出独立性能基准、发布时间或部署条件，因此尚不能据此判断其合成质量或生产可用性。

github · OpenBMB · 12月31日 03:13

**「背景」** 项目页面介绍，VoxCPM 2 是 2B 参数模型，训练数据超过 200 万小时多语言语音，支持 30 种语言、Voice Design、可控声音克隆和 48kHz 音频输出。其名称中的 tokenizer-free 指该语音合成路线不依赖音频分词器。

**「影响」** 对评估多语言 TTS 的开发者而言，VoxCPM 提供了音色设计与声音克隆两个可进一步验证的能力方向；但在缺少基准、延迟、许可和硬件要求的情况下，不应仅凭趋势热度将其视为可直接上线的方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/OpenBMB/VoxCPM">OpenBMB / VoxCPM : VoxCPM 2 : Tokenizer - Free TTS for Multilingual ...</a></li>

</ul>
</details>

**标签**: `#text-to-speech`, `#open-source`, `#AI`, `#multilingual`, `#voice-cloning`

---

<a id="item-tech-news-5"></a>
### [nv-uefi-unlocker 借 UEFI 解锁 NVIDIA 计算单元](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源 Rust 项目 physicsdolphin/nv-uefi-unlocker 登上 GitHub 日榜，提供面向 Windows、Linux、Hackintosh 及其他 EFI 启动系统的 UEFI 预驱动 NVIDIA GPU 解锁流程。仓库称该流程经 SEC2 scrubber、FWSEC/WPR2、签名 Booter 和 falcgen-payload 执行，已在多数 RTX 20/30/40 与 GTX 16 系列上验证。随附的社区实测说法称，RTX 4050 移动版核心数增加 20% 至 3072，RTX 4080 可达到 4080 Super 的核心规模，RTX 4090 核心数增至 16896；这些是未经独立验证的个案数据。工具在 UEFI 阶段修改临时寄存器，无需刷写 VBIOS，断电后恢复原状，但无法绕过物理熔断，显存规格不变，且需要调整安全启动设置。

github · physicsdolphin · 12月31日 03:13

**「背景」** 此类解锁器利用的是 GPU 在启动早期、操作系统驱动接管之前的初始化窗口；nv-uefi-unlocker 自述的链路为 SEC2 scrubber、FWSEC/WPR2、签名 Booter，再到 falcgen-payload。GitDiscover 的仓库镜像条目还描述了 V67 四写负载并在写入后回读校验，验证范围列为多数 RTX 20/30/40 系列。

**「影响」** 对希望恢复被屏蔽计算单元的 RTX 显卡用户，Tom's Hardware 的实测案例显示 RTX 4050 移动版在 Unigine Superposition 中从 4,800 提升到 5,447，叠加超频后达到 6,277，且无需刷写 VBIOS。实际部署前需权衡安全启动调整与兼容性：项目自述仅验证了多数 RTX 20/30/40 与 GTX 16 系列，且物理熔断和显存规格限制仍无法改变。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://gitdiscover.org/repositories/physicsdolphin/nv-uefi-unlocker">nv - uefi - unlocker by physicsdolphin - GitHub ... | GitDiscover</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPUs`, `#firmware modding`, `#Rust`, `#hardware unlocking`

---

<a id="item-tech-news-6"></a>
### [Ladybird 浏览器引擎推出 Windows alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 项目发布了 Windows alpha 构建，使这个从零编写的独立浏览器引擎可在 Windows 上试用。当前仍是 alpha 版本，社区讨论集中在它的渲染性能、内存占用以及作为非 Chromium 引擎的可嵌入性上。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** 在此之前，Ladybird 的 alpha 构建只提供 macOS 和 Linux 下载，2026.47.7 版于 11 月 23 日发布时也未列出 Windows 版本。官方页面现在表示 Windows alpha 从 2026.53.0 起可下载，并称该项目原本计划更晚才推出 Windows 支持。

**「影响」** 对希望采用非 Chromium 渲染引擎的开发者而言，Windows alpha 新增了一个可评估的嵌入目标；Ladybird 采用 BSD 2-Clause 许可，且不使用 Blink、WebKit 或 Gecko 的代码，但 alpha 状态意味着当前更适合测试与评估，而非直接用于生产环境。

**「社区讨论」** 有用户称 Ladybird 是首个适合嵌入的非 Chromium 引擎，并已将其用作终端图形框架的渲染后端；另有用户报告，在 macOS 上部分高强度 canvas 站点和 wasm 乐器比 Chrome 慢，wasm 延迟约多 50–100ms，但认为从零实现本身令人印象深刻。内存测试显示空载约 112MB、播放 YouTube 视频约 570MB、打开 5–6 个重站点约 1.5GB，关闭后能回落到约 180MB。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://shattered.io/ladybird-browser-alpha-2026-47-7-macos-linux-no-windows-nov-25/">Ladybird Browser Alpha : macOS and Linux, No Windows</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird Independent Engine Ladybird Lands on Windows—Can It Shake Up ... Ladybird vs Servo vs WebKitGTK in 2026: Which Open-Source ... Ladybird Browser Alpha: A New Engine Challenges Chrome ... Ladybird (web browser) - Wikipedia Ladybird Browser Alpha: The Independent Engine Taking on ...</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#Ladybird`, `#Windows`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [转义序列可指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

40C3 大会的一场演讲检视了终端模拟器在接收数 KB 精心构造的转义序列时会泄露多少可识别信息，核心问题是终端实现差异如何被用于指纹识别。视频已在 media.ccc.de 发布，面向关注安全、隐私与终端实现的工程师；现有材料呈现的是问题分析与演示，并未给出受影响终端的清单或已公开发布的指纹识别代码。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器需要以转义序列回应程序查询（如设备属性、颜色支持等），不同实现的响应并不一致，这使响应行为本身成为可观测的识别特征。xterm 的众多变体曾是大多数 X 终端模拟器的起点，这种历史分化使不同终端对同一组转义序列可能给出不同答复。

**「影响」** 依赖启发式自动探测终端能力的软件（例如判断是否支持 256 色或 24 位色）会同时遇到兼容性与隐私问题：探测可能得出错误结果，而探测过程本身会暴露终端特征；有评论者建议改为向用户展示样例，再询问用户看到了什么或希望看到什么。

**「社区讨论」** 一位称在该领域工作数年的评论者补充了两种识别途径：用终端独特的 Unicode 字符宽度测量结果识别那些不主动自报身份的终端，以及利用光标位置报告（CPR）自动响应延迟的差异来判别终端软件。另有评论者反对自动探测，认为启发式方法既不可靠又侵犯隐私；还有人以 9term/Acme 搭配类 Notepad 文本区、仅通过标准流连接 /bin/sh 的用法，质疑该问题对非传统终端环境是否普遍适用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Xterm">xterm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-8"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称，该模型经过 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。价格方面，输入为每张 0.008 美元，1K 和 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。随附信息未给出基准测试或技术细节，相关能力仍有待独立验证。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 根据阿里云 Model Studio 文档，Qwen-Image-3.5 是一个将文生图与图生图、编辑等工作流统一在同一模型中的版本；文档还称，相较前代，它提供更快的推理速度和更好的视觉一致性。

**「影响」** 按图片计费且 1K、2K 输入同价，意味着使用多张参考图或进行长轮次编辑时，输入侧不会因分辨率提高而加价，但成本会随图片数量和输出分辨率上升；其中 2K 输出每张 0.024 美元，是 1K 输出每张 0.012 美元的两倍，开发者需按输出档位核算批量任务成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model releases`

---

<a id="item-tech-news-9"></a>
### [SpaceX 被指秘密使用 Anthropic 模型训练 Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》援引知情人士报道，马斯克旗下 SpaceX 的工程师被指秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人；Anthropic 高管提出异议后，SpaceX 立即关闭员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目，同期特斯拉工程师的访问也被切断。数日后，特斯拉和部分 SpaceX 工程师恢复访问，但参与 Grok 训练者被永久切断。

telegram · zaihuapd · 12月30日 15:59

**「背景与回应」** 据雅虎财经转述，Anthropic 还获得了审计 SpaceX 使用其模型的权利。据 ZeroHedge 转述，马斯克公开反驳“被抓”的说法，称是他本人因“受污染数据”争议切断了 SpaceX 和特斯拉对 Anthropic 的使用，并称 Grok 训练使用约 130 万亿 token，少量 Anthropic 编码示例无关紧要。

**「影响」** 若报道属实，最直接的受影响者是参与 Grok 训练的 SpaceX 工程师，他们被永久切断 Anthropic 模型访问；对其他使用第三方模型开展内部训练的组织而言，这意味着需要在项目启动前确认授权范围，并为访问被中断准备替代路径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#AI 行业`, `#Anthropic`, `#Grok`, `#模型授权与合规`, `#马斯克旗下公司`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计将进一步加息，部分支持更大幅度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在其基准情景下进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，若通胀未朝 2%目标取得令人信服的进展，单次加息 50 个基点也可能合适。该次会议已将利率目标区间上调至 4%-4.25%，点阵图指向 2027 年至少再加息两次。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 会议纪要还显示，官员将既不刺激也不抑制增长的“中性利率”估计上调至 3.4%，比 9 月预测高 0.2 个百分点、比一年前高 0.4 个百分点，部分官员将此归因于强劲的投资需求和生产率增长。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [工信部、市场监管总局现场督导比亚迪等五家企业账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航现场督导，检查货款支付方式、管理机制和实际付款周期，督促企业落实《保障中小企业款项支付条例》。工信部表示，下一步将建立常态化监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的方式评估汽车和动力电池企业账款支付情况。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》于 2025 年修订公布、自 2025 年 6 月 1 日起施行，要求及时支付中小企业供应商账款；账期即从交货到付款的等待时间。

**「影响」** 按计划，汽车和动力电池企业的账款支付情况将被常态化核查和公开，为其供货的中小企业的回款周期将受到更直接的监管约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#auto industry`, `#battery supply chain`, `#payment terms`, `#SME suppliers`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家、外卖骑手承担补贴成本，并须至少提前 7 日公开补贴金额、类型和起止时间。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局今年 6 月已就该规范征求意见稿公开征求意见，称此举旨在遏制外卖行业“内卷式”竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.samr.gov.cn/xw/zj/art/2026/art_a5745c4dd7124ac697521f345418cc5d.html">市场监管总局就《外卖平台补贴行为 规范十条》公开征求意见</a></li>
<li><a href="https://www.samr.gov.cn/hd/zjdc/art/2026/art_53279f84120f4f2ab7dee21fda2c4bd2.html">市场监管总局关于公开征求《外卖平台补贴 行为规范十条（征求意见稿）...</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food delivery platforms`, `#platform economy`, `#subsidies and competition`

---
{% endraw %}
