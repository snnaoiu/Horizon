---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 51 items, 12 important content pieces were selected

---

**Technology News**
1. [Five U.S. Agencies Urge Faster Post-Quantum Migration; NIST Sets 2027 Deadline](#item-tech-news-1) ⭐️ 8.0/10
2. [Cursor/plugins repository trends with official plugin specification](#item-tech-news-2) ⭐️ 7.0/10
3. [agent-sprite-forge extends agent skills to browser-playable 2D games](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenBMB VoxCPM2 tokenizer-free multilingual TTS repository trends on GitHub](#item-tech-news-4) ⭐️ 7.0/10
5. [nv-uefi-unlocker Claims NVIDIA Core Unlocks via UEFI Pre-Driver](#item-tech-news-5) ⭐️ 7.0/10
6. [Ladybird ships Windows alpha for its independent browser engine](#item-tech-news-6) ⭐️ 7.0/10
7. [Fingerprinting the Terminally Online: Terminal Leaks via Escape Sequences](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen releases Qwen-Image-3.5 for generation and editing](#item-tech-news-8) ⭐️ 7.0/10
9. [Report: SpaceX Used Anthropic Models to Train Grok, Then Lost Access](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes show broad support for more rate hikes, with some open to larger moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China regulators inspect BYD, Seres and SAIC payment terms to enforce timely payment of SME suppliers](#item-finance-news-2) ⭐️ 7.0/10
3. [China Issues Ten Rules Governing Food-Delivery Subsidies](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Five U.S. Agencies Urge Faster Post-Quantum Migration; NIST Sets 2027 Deadline](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging faster migration to post-quantum cryptography, while NIST updated its guidance the same day. NIST said elliptic-curve algorithms smaller than 384 bits are now deprecated and will be disallowed after December 31, 2027; RSA and other algorithms are to be deprecated after the end of 2028 and are planned for full prohibition after the end of 2032. The statement singles out DSA, deprecated Diffie-Hellman groups and pairing-based cryptography as the most vulnerable, requiring immediate mitigation, and also lists P-256 and Ed25519 among elliptic-curve algorithms.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** Post-quantum migration replaces the public-key algorithms used for key exchange, signatures and related functions with algorithms intended to resist quantum attacks. The new guidance matters because these algorithms are embedded in long-lived software, certificates and protocols, so deprecation dates create planning deadlines rather than immediate switchovers.

**「Impact」** Organizations aligning with the guidance will need to inventory certificates, signing keys and protocol configurations that use sub-384-bit elliptic curves and schedule replacements before the post-2027 prohibition; RSA-dependent systems get a later but still multi-year transition window. Compatibility planning is affected because the deadlines apply to algorithm classes rather than to a single product.

**「Community discussion」** Commenters on Hacker News disagreed about whether the timelines are aggressive enough: one called 2028 for RSA and P-384 “a very very long timeline,” while another said the notable change is aggressive deadlines for full post-quantum migration rather than merely larger curves. One commenter also pushed back on claims that the guidance repeats last month’s announcement, pointing to more specific algorithm classes, and another asked which algorithms to use for SSH keys and JWTs.

**Tags**: `#后量子密码`, `#NIST`, `#密码迁移`, `#网络安全`, `#标准政策`

---

<a id="item-tech-news-2"></a>
### [Cursor/plugins repository trends with official plugin specification](https://github.com/cursor/plugins) ⭐️ 7.0/10

Cursor's \`cursor/plugins\` repository is trending on GitHub and is described as containing Cursor's plugin specification and official plugins. The TypeScript repository had 32,940 total stars, including 2,574 stars added during the day captured by the trending snapshot. The supplied listing includes no README, specification text, plugin inventory, version numbers, or release notes, so the plugin format's technical details and scope cannot be verified from this material.

github · cursor · Dec 31, 03:13

**「Background」** Editor plugins depend on extension points exposed by the host application; a specification documents those interfaces so third-party code can integrate consistently, and official plugins can demonstrate expected patterns. The supplied GitHub listing identifies \`cursor/plugins\` as Cursor's plugin specification and official plugins but provides no README or specification text.

**「Impact」** Cursor's documentation states that the editor supports the Agent Plugins open standard alongside its own plugin format, with plugins installed and managed from the Customize page or the official Cursor Marketplace. Developers working with \`cursor/plugins\` should confirm which format a plugin targets, as Cursor directs users to cursor.directory for community plugins and MCP servers.

<details><summary>References</summary>
<ul>
<li><a href="https://cursor.com/docs/plugins">Plugins | Cursor Docs</a></li>

</ul>
</details>

**Tags**: `#AI coding assistants`, `#IDE extensibility`, `#TypeScript`, `#developer tools`, `#open source`

---

<a id="item-tech-news-3"></a>
### [agent-sprite-forge extends agent skills to browser-playable 2D games](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

The 0x0funky/agent-sprite-forge project, trending on GitHub, says its agent skills have expanded from generating 2D game characters, moves, and maps to producing whole games playable in a browser. It is a Python repository with 14,948 total stars and 2,326 stars added today. The supplied metadata does not specify which agents or models are required, how generation works, or whether the output quality and browser compatibility have been independently validated.

github · 0x0funky · Dec 31, 03:13

**「Background」** A GitHub Signals listing describes the repository as an Agent Skill for generating 2D sprite sheets, transparent PNG frames, and animated GIFs from prompts. The repository’s v1.2 video says its scenes, heroine, bosses, gear, and effects were made with ASF, with Claude directing, Codex painting, and some moves following a Grok clip.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn a request...</a></li>
<li><a href="https://githubsignals.io/repo/0x0funky/agent-sprite-forge/">agent - sprite - forge by 0 x 0 funky — GitHub Signals</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#game development`, `#generative AI`, `#Python`, `#open source`

---

<a id="item-tech-news-4"></a>
### [OpenBMB VoxCPM2 tokenizer-free multilingual TTS repository trends on GitHub](https://github.com/OpenBMB/VoxCPM) ⭐️ 7.0/10

OpenBMB's VoxCPM repository appears on GitHub's daily trending list as VoxCPM2, a Python project described as tokenizer-free text-to-speech for multilingual speech generation, creative voice design, and voice cloning. The listing reports 46,819 total stars and 495 stars gained today. It does not provide benchmark results, release notes, or deployment details.

github · OpenBMB · Dec 31, 03:13

**「Background」** VoxCPM2 is described as the project's latest major release, a 2B-parameter model trained on more than 2 million hours of multilingual speech. That release description lists support for 30 languages, voice design, controllable voice cloning, and 48 kHz audio output.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/OpenBMB/VoxCPM">OpenBMB / VoxCPM : VoxCPM 2 : Tokenizer - Free TTS for Multilingual ...</a></li>

</ul>
</details>

**Tags**: `#text-to-speech`, `#open-source`, `#AI`, `#multilingual`, `#voice-cloning`

---

<a id="item-tech-news-5"></a>
### [nv-uefi-unlocker Claims NVIDIA Core Unlocks via UEFI Pre-Driver](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker is a Rust UEFI pre-driver utility that claims to unlock NVIDIA GPU features—including GPC/TPC compute units, SS and ReBAR—on Windows, Linux, Hackintosh and other EFI-bootable systems. The project describes a chain from a SEC2 scrubber through FWSEC/WPR2 and a signed Booter to a general-purpose arbitrary-PLM-attack “falcgen” payload, and says it has been verified on most RTX 20/30/40 and GTX 16 series GPUs. A Telegram summary citing community tests and Tom's Hardware attributes to it an RTX 4050 Laptop core increase of 20% to 3,072, an RTX 4080 unlock matching the 4080 Super, and an RTX 4090 increasing to 16,896 cores. The unlock uses temporary register changes at UEFI boot, so no VBIOS flash or hardware modification is needed and the change reverts on power loss; it cannot bypass physical fuses and leaves memory specifications unchanged.

github · physicsdolphin · Dec 31, 03:13

**「Background」** GPCs and TPCs are the cluster-level building blocks of an NVIDIA GPU's compute and graphics capacity; some units are physically fused off, while others are present but soft-disabled for product segmentation. A pre-driver UEFI payload runs before the operating system loads its GPU driver, allowing it to alter the GPU's early boot state without flashing a VBIOS. That distinction matters because the change is temporary and cannot recover units disabled by physical fuses.

**「Impact」** Tom's Hardware reports that an RTX 4050 Laptop owner's Unigine Superposition score rose from 4,800 to 5,447 after unlocking, and to 6,277 with an overclock, showing a measurable gain from the additional cores. The practical trade-off is compatibility: users must adjust Secure Boot settings and accept that the result is a temporary, non-vendor-supported configuration rather than a persistent upgrade.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/gpus/free-tool-unlocks-disabled-cuda-cores-on-rtx-40-series-gpus-without-a-vbios-flash-rtx-4080-hits-rtx-4080-super-core-count-while-rtx-4050-laptop-gains-20-percent-more-cores">Free tool unlocks disabled CUDA cores on RTX ... | Tom &#x27; s Hardware</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPUs`, `#firmware modding`, `#Rust`, `#hardware unlocking`

---

<a id="item-tech-news-6"></a>
### [Ladybird ships Windows alpha for its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, the browser engine written from scratch, has published a Windows alpha build, making the engine downloadable on Windows in addition to macOS and Linux. The announcement supplies no architectural detail or benchmarks, so current performance and memory figures come from users rather than from vendor measurements. The release remains an alpha, meaning testers can run it but should not expect a finished daily browser.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Earlier alpha builds」** Ladybird's alpha arrived in November 2026 with downloads listed for macOS and Linux only, as an earlier report on the release noted \(tool-2-3\). The project's Windows post now says alpha builds are available for Windows alongside those platforms, starting with version 2026.53.0, and that Windows support was originally planned for much later \(tool-2-1\).

**「A fourth engine option for Windows developers」** Nearly all of the modern web is rendered by three engines — Blink \(Chromium\), Gecko \(Firefox\), and WebKit \(Safari\) — so a native Windows build gives testers a fourth, non-Chromium option on the platform \(tool-3-3\). The browser is developed by the Ladybird Browser Initiative, a nonprofit, and licensed under the BSD 2-Clause License, which is permissive for anyone considering the engine for their own software \(tool-3-1\).

**「User-reported embedding and performance experience」** One commenter argued Ladybird is the first non-Chromium engine genuinely suited to embedding, citing its small runtime, APIs, and license, and said they use it as a render backend in a terminal graphics framework. Others reported purely anecdotal experience: on macOS one found canvas-heavy sites somewhat slower than Chrome and a heavy WebAssembly musical instrument about 50–100 ms more delayed, while another measured memory rising from 112 MB empty to roughly 1.5 GB with five or six heavy sites and dropping back to about 180 MB after closing them; a further commenter noted the browser made no outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://shattered.io/ladybird-browser-alpha-2026-47-7-macos-linux-no-windows-nov-25/">Ladybird Browser Alpha : macOS and Linux, No Windows</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://arstechnica.com/gadgets/2026/11/ladybirds-new-alpha-shows-theres-life-beyond-chromium/">Ladybird browser&#x27;s first downloadable alpha is surprisingly ...</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#open source`, `#Ladybird`, `#Windows`, `#software engineering`

---

<a id="item-tech-news-7"></a>
### [Fingerprinting the Terminally Online: Terminal Leaks via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A 40C3 talk examines how terminal emulators can leak identifying information when they receive several kilobytes of carefully crafted escape sequences. The presentation focuses on terminal fingerprinting and its privacy and security implications, with the session available as a video. The accompanying Hacker News discussion adds independent identification techniques and debates whether automatic terminal detection is worth the privacy cost.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal fingerprinting builds on the fact that emulators respond to control sequences, and differences in those responses—including cursor-position-report timing—can reveal which implementation is running. The talk's title references the terminal-type identifier TERM=xterm-256color; xterm has many variants, and most terminal emulators for X started as variations on xterm.

**「Impact」** The practical consequence for users is that a remote program can distinguish terminal implementations from their escape-sequence responses, so TERM settings are not the only information exposed. Developers adding terminal detection should therefore consider whether the capability gain justifies asking users to reveal emulator or font details.

**「Community Discussion」** Commenters added independent signals such as unique Unicode width measurements and cursor-position-report latency, and an ASCII-art editor developer described wanting font information to render PNG and GIF exports more accurately. Others disagreed with heuristic probing: one argued that auto-detecting 256- or 24-bit ANSI support is unreliable and a privacy invasion, preferring to show output and ask the user, while another said he avoids terminal emulators entirely with 9term and Acme and a commenter asked whether the fingerprinting code would be released.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Xterm">xterm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape sequences`

---

<a id="item-tech-news-8"></a>
### [Qwen releases Qwen-Image-3.5 for generation and editing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5, an image generation and editing model supporting text-to-image, image-to-image, and multi-turn editing. Qwen claims the model can maintain pixel-level consistency across more than 100 editing rounds, use up to 10 reference images, output native RGBA transparent images, and render text in dozens of languages. Pricing is per image: input costs $0.008 at both 1K and 2K, while output costs $0.012 at 1K and $0.024 at 2K. The report, relayed through a Telegram aggregator, provides only Qwen's claims, with no benchmarks or technical details.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** Alibaba Cloud's documentation describes Qwen-Image-3.5 as a unified model for image generation and editing and says it delivers significantly faster inference and improved visual consistency compared with its predecessor.

**「Impact」** Developers planning multi-turn editing workflows can compare costs directly: reference inputs are a flat $0.008 per image regardless of whether they are 1K or 2K, but generated outputs cost twice as much at 2K \($0.024\) as at 1K \($0.012\).

<details><summary>References</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen - image - 3 . 5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#image generation`, `#image editing`, `#multimodal AI`, `#model releases`

---

<a id="item-tech-news-9"></a>
### [Report: SpaceX Used Anthropic Models to Train Grok, Then Lost Access](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

Citing people familiar with the matter, The New York Times reports that engineers at Elon Musk's SpaceX covertly used Anthropic's AI models to train the Grok chatbot. After Anthropic executives raised objections with SpaceX, SpaceX immediately cut employee access to Anthropic's models and halted a Grok training project involving several hundred employees, with Tesla engineers' access also cut in the same period. Days later Tesla's access was restored and some SpaceX engineers regained access, but those involved in training Grok were permanently cut off. The account rests on anonymous sources as relayed in a brief secondhand summary rather than on documents or on-the-record confirmation from either company.

telegram · zaihuapd · Dec 30, 15:59

**「Background」** Training a model on another lab's outputs — a practice often labeled distillation — is typically restricted under AI providers' usage terms, which is the substance of the dispute the Times describes. Musk publicly disputed the framing, saying he was the one who briefly cut off Anthropic usage at SpaceX and Tesla over a dispute about what he called "tainted data," and that a tiny number of Anthropic coding examples was irrelevant against roughly 130 trillion training tokens. The Times also reported that Anthropic obtained the right to audit SpaceX's use of its models.

**「Impact」** The engineers tied to the Grok training work were permanently cut off from Anthropic's models even after other SpaceX and Tesla staff regained access, so any legitimate use of those models on Grok has to proceed separately from the people and project that were stopped.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic ’s A.I. and Got Caught</a></li>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>
<li><a href="https://www.zerohedge.com/technology/spacex-accused-training-grok-claude-self-policing-report">&#x27;To Be Clear, I Cut Them Off &#x27;: Musk Slams NYT After... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI 行业`, `#Anthropic`, `#Grok`, `#模型授权与合规`, `#马斯克旗下公司`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes show broad support for more rate hikes, with some open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Minutes from the Federal Reserve's Dec. 8-9 meeting, released Wednesday, showed almost all officials judged further rate increases likely appropriate, and a couple saw merit in a 50-basis-point move before deciding 25 was appropriate, with larger moves possible if inflation failed to show convincing progress toward 2%. The meeting raised the benchmark federal funds rate to a range of 4%-4.25%, and officials' projections pointed to at least two more increases in 2027.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** Officials said progress toward the 2% inflation goal had stalled, with inflation above that target for nearly six years and broad-based, citing demand for data-center inputs, elevated energy prices and tariff pass-through costs.

**「Impact」** Households and businesses with variable-rate debt face the prospect of higher borrowing costs, and markets are pricing a high probability of another quarter-point rate increase at the Jan. 26-27 meeting.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC`

---

<a id="item-finance-news-2"></a>
### [China regulators inspect BYD, Seres and SAIC payment terms to enforce timely payment of SME suppliers](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology and the State Administration for Market Regulation sent third-party experts to BYD, Seres, SAIC, Sunwoda and CALB to inspect their payment methods, management mechanisms and actual payment cycles and urge them to pay small and medium-sized supplier bills on time. The MIIT said it will set up a standing supervision mechanism for auto and power-battery firms based on company reporting, task-force verification, expert evaluation and public disclosure.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** The inspections enforce China's revised Regulation on Guaranteeing Payments to Small and Medium-Sized Enterprises, which the State Council published in March 2025 and which took effect on June 1, 2025.

**「Impact」** The standing public-disclosure mechanism would extend scrutiny beyond the five inspected companies to auto and power-battery buyers more broadly, affecting the cash flow of their small and medium-sized suppliers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保障中小企业款项支付条例_国务院文件_中国政府网</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#auto industry`, `#battery supply chain`, `#payment terms`, `#SME suppliers`

---

<a id="item-finance-news-3"></a>
### [China Issues Ten Rules Governing Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

China’s State Administration for Market Regulation issued ten rules on December 30 barring food-delivery platforms from forcing merchants or riders to bear subsidy costs and requiring subsidy terms, including amounts, types, and start and end times, to be published at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator had released a draft of the ten rules for public comment in June 2026, citing laws on antitrust, unfair competition, pricing, e-commerce, and food safety.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samr.gov.cn/hd/zjdc/art/2026/art_53279f84120f4f2ab7dee21fda2c4bd2.html">市场监管总局关于公开征求《外卖平台补贴 行为规范十条（征求意见稿）...</a></li>

</ul>
</details>

**Tags**: `#China regulation`, `#food delivery platforms`, `#platform economy`, `#subsidies and competition`

---
{% endraw %}
