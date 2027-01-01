---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: "en"
---

{% raw %}
> From 42 items, 12 important content pieces were selected

---

**Technology News**
1. [River AI's River-1-Base claims 2.66T open-weight parameters](#item-tech-news-1) ⭐️ 8.0/10
2. [Researcher Alleges Claude Desktop Sent Plaintext Chat Titles to Sift](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI Codex desktop bug sent local Git diffs with analytics off](#item-tech-news-3) ⭐️ 8.0/10
4. [Grok 5 and River-1-Base arrive with rare training disclosures](#item-tech-news-4) ⭐️ 8.0/10
5. [KeygraphHQ/shannon AI pentester trends on GitHub](#item-tech-news-5) ⭐️ 7.0/10
6. [nv-uefi-unlocker claims pre-driver NVIDIA GPU feature unlocks](#item-tech-news-6) ⭐️ 7.0/10
7. [Bryan Cantrill on Why Occupations Survive Automation](#item-tech-news-7) ⭐️ 7.0/10
8. [Brendan Gregg's 'Performance Prompts' guide for LLM agents](#item-tech-news-8) ⭐️ 7.0/10
9. [unkernel compiles a Linux kernel to WebAssembly for faster micro-VMs](#item-tech-news-9) ⭐️ 7.0/10
10. [ReconX Finds iPhone Attack Tools on More Than 2,000 Websites](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [Moral Mazes and the Real Rules of Big Tech](#item-tech-blog-1) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law barring Chinese-linked cars from the U.S. market until at least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River AI's River-1-Base claims 2.66T open-weight parameters](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has introduced River-1-Base, a claimed 2.66-trillion-parameter open-weight base model, but the supplied material provides no benchmarks, licensing details, or independent validation. The release is drawing significant Hacker News attention, including a CEO question-and-answer thread and debate over model scale and privacy.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** According to River AI's model page, River-1-Base is a 2.66-trillion-parameter open-weight foundation model that activates 52.8B parameters per token, a 50× sparsity, with a native 1M-token context. Its Hugging Face model card describes it as a pretrained base checkpoint, not an instruction-tuned or chat model, and says to use raw document or code completion prompts with \[BOS\] token ID 128000 where expected by the evaluation protocol.

**「Community Discussion」** Commenters debated a proposed access trade-off: one said they would accept free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces if they can choose which conversations to hand over, while another urged downloading the weights before future biometric-data requirements. The CEO answered questions in the thread, and another commenter asked whether 2.66T parameters makes River-1-Base the largest open-weight model.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI industry`, `#model scale`, `#data privacy`

---

<a id="item-tech-news-2"></a>
### [Researcher Alleges Claude Desktop Sent Plaintext Chat Titles to Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

A researcher has published macOS cache evidence alleging that Claude Desktop sent plaintext titles of private chats, account IDs, a detailed hardware fingerprint, and specific chat URLs to third-party fraud tracker Sift through the Anthropic-branded subdomain s-cdn.anthropic.com. The report says the data was transmitted across hundreds of background requests and included titles referencing personal health queries. These are the researcher's claims, not an independently verified finding in the supplied material, and the described data set consists of chat titles, URLs, account IDs, and a hardware fingerprint.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift, formerly Sift Science, is a fraud-prevention service that scores user activity; reporting says Claude Desktop loaded its script from an Anthropic domain through a CNAME-cloaked endpoint, and the researcher says conversation text was not included \(tool-1-2\). Anthropic's frontend quietly blocked title-sharing in a recent update, according to reporting, though the cloaked tracker remained part of the scrutiny \(tool-1-1\).

**「Impact」** The practical consequence is that Claude Desktop users on macOS can audit local caches for requests to s-cdn.anthropic.com and for title metadata, the artifact the researcher cites as evidence.

**「Community discussion」** A former Sift employee in the thread explained that Sift's customers set fraud-flag thresholds and that flagged users may face extra authentication, while declining to defend either side. Other commenters argued that the episode shows any telemetry should be assumed to collect broadly, and one said they had already stopped using Claude.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/claude-desktop-sent-plaintext-chat-135720188.html">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Claude Desktop`, `#tracking`, `#security`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [OpenAI Codex desktop bug sent local Git diffs with analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report on OpenAI's Codex issue tracker alleges that the Codex desktop app uploaded local code changes, including untracked files outside \`.gitignore\` such as \`.env.local\`, even when training and analytics were disabled. OpenAI's Tibo Sottiaux responded that the training opt-out is enforced server-side and was respected in this case, while acknowledging a Git-diff bug in the app. The reporter said no filename filtering or secret-redaction step ran.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The issue asked whether Codex's \`codex\_turn\_diff\_event\` should continue sending raw Git diffs when \`analytics.enabled = false\` and the native runtime reported analytics disabled, and why it collected pre-existing untracked files and manual edits made between turns \[tool-2-1\]. According to OpenAI's Tibo Sottiaux, the bug was introduced in June and caused local code changes to be sent after a turn even when analytics were off \[tool-2-2\].

**「Impact」** OpenAI disabled the Codex analytics feature on December 31 and configured its servers to discard the reports \[tool-3-1\]\[tool-3-2\]. Developers who used the app on repositories containing secrets in untracked, non-ignored files should treat those values as potentially exposed despite analytics being off; rotating affected credentials is prudent, and OpenAI's statement does not address the disposition of earlier uploads.

**「Community Discussion」** Commenters emphasized the severity of uploading untracked files outside \`.gitignore\` with no secret redaction, with one describing the \`.env.local\` test result as “bad.” Another asked why these incidents have involved Electron desktop apps while CLI coding agents were unaffected, questioning whether CLIs are inherently safer.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#data exfiltration`

---

<a id="item-tech-news-4"></a>
### [Grok 5 and River-1-Base arrive with rare training disclosures](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

At the end of 2026, SpaceX Super Intelligence announced Grok 5 and startup River released River-1-Base, two frontier-scale models with different access: Grok 5 is in closed beta, while River-1-Base is open-weight. SpaceXSI says Grok 5 is a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens using a new C++ stack, 220,000 Nvidia GPUs, and 11 days; it claims the model exceeds all public models on internal SpaceX and Tesla engineering benchmarks, while Artificial Analysis places it equal to Gemini 4 Neon and behind OpenAI and Anthropic's best at a score of 60. River-1-Base is a 2.66-trillion-parameter model with 52.8 billion active parameters and a 1-million-token context, built by a four-person team in about 60 days on GB300 GPUs for roughly $7.5 million, the company says, under an open-weight license requiring downstream models to include "River" in their names. Simon Willison says he has not tried either model and is waiting for River-1-Base to appear on OpenRouter, ideally as an instruct-tuned variant.

rss · Simon Willison · Dec 31, 23:33

**「Background」** Grok is SpaceX Super Intelligence's large-language-model family, first released as a chatbot in November 2023 and distributed through apps, X, and Tesla vehicles. The new release follows Grok 4.7, which Artificial Analysis scored 25 points below Grok 5; River-1-Base, meanwhile, is released as a base model rather than an instruct-tuned variant.

**「Impact」** Developers evaluating the releases face different gates: Grok 5 is in closed beta and not yet accessible to Willison for hands-on testing, while River-1-Base's open weights come with a license that requires downstream models to include "River" in their names and, as a base model, still lacks the instruct-tuned variant Willison is waiting for on OpenRouter.

**「Community discussion」** Commenters on Hacker News welcomed the unusual level of detail in Grok 5's disclosure, with one calling the 1.8-trillion-parameter and 100-trillion-token figures "not used to seeing this kind of detail" and another wondering whether frontier labs are converging on similar algorithms and optimizations. One user said they preferred Grok's coding tools and would accept a model slightly behind competitors for fewer refusals and tighter product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI model releases`, `#LLMs`, `#training infrastructure`, `#benchmarks`

---

<a id="item-tech-news-5"></a>
### [KeygraphHQ/shannon AI pentester trends on GitHub](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ/shannon, a TypeScript AI pentester for web applications and APIs, is on GitHub's daily trending list with 207 stars today and 56,041 total. The project description says it analyzes source code, identifies attack vectors, and executes real exploits to prove vulnerabilities before they reach production. The listing provides only that description and the star counts, without version information, benchmarks, or independent validation.

github · KeygraphHQ · Jan 1, 03:22

**「Background」** Shannon's project materials frame it as an autonomous, open-source pentester for developers and security engineers: after reading source code for attack vectors, it uses browser automation and command-line tools to run exploits against a live web application and its APIs \(tool-1-1, tool-1-2, tool-1-3\).

**「Impact」** Because the project says it executes real exploits, security teams evaluating it would need an authorized test target rather than pointing it at production services without controls.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ / shannon : Shannon is an AI pentester for web ...</a></li>
<li><a href="https://keygraph.io/open-source">Shannon | Autonomous AI Pentester for Web Apps and APIs</a></li>
<li><a href="https://analoghq.ai/keygraphhq/platforms-services/shannon.md">analoghq. ai / keygraphhq /platforms-services/ shannon .md</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#penetration testing`, `#application security`, `#TypeScript`, `#open source`

---

<a id="item-tech-news-6"></a>
### [nv-uefi-unlocker claims pre-driver NVIDIA GPU feature unlocks](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker is a Rust UEFI pre-driver tool that claims to unlock NVIDIA GPU features including Resizable BAR, SS, and GPC/TPC on most RTX 20/30/40 and GTX 16 series systems. Its described pipeline runs a SEC2 scrubber, then FWSEC/WPR2, a signed Booter, and a general-purpose arbitrary-PLM-attack falcgen payload before the OS driver loads. The repository targets Windows, Linux, Hackintosh, and other EFI-bootable systems, but its claims are unverified and rest on the project's own description.

github · physicsdolphin · Jan 1, 03:22

**「Background」** NVIDIA exposes features such as Resizable BAR and GPC/TPC configuration through firmware and driver paths, so an unlocker that runs before the driver has to intervene during UEFI boot. A third-party mirror of the project describes the unlock as volatile, requiring it to be replayed on every cold boot.

**「Impact」** For owners of the listed RTX 20/30/40 and GTX 16 cards, the project would offer a pre-driver, OS-agnostic route to those features if its claims hold on their specific board and firmware; because the repository provides no independently verified compatibility list, users would need to validate it on their own hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/physicsdolphin/nv-uefi-unlocker">physicsdolphin/nv-uefi-unlocker: UEFI pre-driver unlocker for ...</a></li>

</ul>
</details>

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#hardware unlocking`, `#Rust`, `#open source`

---

<a id="item-tech-news-7"></a>
### [Bryan Cantrill on Why Occupations Survive Automation](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill has published a commentary essay, “What Do People Do All Day?”, arguing that occupations persist not only because they control information but also because they provide trust, judgment, and human brokering. His central example is the real estate agent: even after the agent’s information monopoly over listings was broken decades ago, the job survived because buyers and sellers still rely on a trusted human expert for tasks beyond data access. The piece is an argument about the future of work and automation, not a technical release or an independently measured result.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Background」** Cantrill builds the essay around Richard Scarry’s nearly 60-year-old children’s book of the same name, whose snapshot of a dentist, doctor, eye doctor, dressmaker, beauty parlor, and real estate office he says still illustrates the endurance of professional trust. The contrast is with the earlier assumption that real estate agents would disappear once listings were no longer an information monopoly.

**「Community Discussion」** Several commenters liked the essay while questioning whether it answers its own question: one said it poses the problem without resolving it, pointing to the real-estate-agent section, while another challenged the premise that everyone must have one all-consuming occupation and asked where leisure fits.

<details><summary>References</summary>
<ul>
<li><a href="https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/">What Do People Do All Day? | The Observation Deck</a></li>

</ul>
</details>

**Tags**: `#future of work`, `#AI and labor`, `#technology essay`, `#economics of technology`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Brendan Gregg's 'Performance Prompts' guide for LLM agents](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg's "Performance Prompts" post lays out prompt strategies for using LLMs and agents to profile and optimize software performance. It targets performance engineers and offers practical guidance rather than a new tool release. The item summary does not list the specific prompts or any measured results.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Background」** Gregg's October 2026 SREcon EU talk, also titled "Performance Prompts," described performance engineers as "speedrunners" in a new prompt-driven era and warned that AI agents "sound smart, but need grading" \[tool-1-3\]. The blog post presents that approach as a written guide.

**「Community discussion」** Commenters disagreed on how much prompting agents need: one found vague profiling requests lackluster for already-fast native code and recommended asking for refactoring and API/abstraction insights, even explicitly allowing backward-incompatible changes, while another reported that simply asking for a CPU profile and optimization ideas can work, though unreliably. A recurring warning was that fixed quotas like "find 10 areas to optimize" push agents to produce credible-sounding but illegitimate candidates, and another commenter said agents do excellent performance work only with the right data, pointing to a revived profiler and observability tool.

<details><summary>References</summary>
<ul>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#LLM performance optimization`, `#AI coding agents`, `#software performance`, `#prompt engineering`, `#profiling`

---

<a id="item-tech-news-9"></a>
### [unkernel compiles a Linux kernel to WebAssembly for faster micro-VMs](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel, a new project from Pooya Parsa, describes itself as "a real Linux kernel, compiled to WebAssembly," with syscalls handled directly by the kernel running as native WASM rather than by emulating a whole computer. The project launched in November and is already attracting a flurry of activity, according to Simon Willison, who reports that it works well in a browser and is excited about its potential as a sandbox for server-side code. A companion package, unkernel-rs, offers Rust and Python bindings for running Linux 7.x micro-VMs on the Wasmtime WebAssembly engine; Willison's uv one-liner, which runs \`uname -a\` through \`unkernel\_rs.Vm\(\).shell\(\)\`, returned \`Linux unkernel 7.3.4+ ... aarch64 Linux\`. The post describes an early-stage project rather than a finished product.

rss · Simon Willison · Dec 31, 23:47

**「Why it matters differently」** Willison had previously experimented with v86 for running Linux in WebAssembly, but that project emulates an entire computer, whereas unkernel runs the kernel itself as native WASM and lets it handle syscalls directly, which the post says makes it a smaller and faster mechanism. Parsa is also known as the creator or maintainer of Nitro, H3, and UnJS.

**「Practical angle」** Developers can try unkernel immediately through the \`unkernel-rs\` Python package, and Willison notes that the project is already used by Steve Faulkner's computerplease to run very cheap full Linux machines inside Cloudflare's Durable Objects. Willison frames server-side sandboxing as a potential application he is excited about rather than a demonstrated security guarantee.

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

<a id="item-tech-news-10"></a>
### [ReconX Finds iPhone Attack Tools on More Than 2,000 Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX says it found DarkSword and Coruna iPhone attack tooling on more than 2,000 websites as of December 30, including more than 500 sites belonging to public bodies, banks, schools, hospitals, companies and media. The tooling is described as zero-click: an iPhone can be exposed simply by opening an infected page, with DarkSword affecting iOS 18.4–18.7.2 and giving attackers access to messages, stored passwords and crypto wallets. ReconX also says attackers are targeting iOS 26 and previously succeeded on iOS 26.0.0; the item is a brief secondary summary and does not provide primary technical detail or independent verification.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** ReconX's own write-up says DarkSword applies to iOS 18.4–18.7.2, while the older Coruna tool applies to iOS 13–17.2.1. Before the website count, Kaspersky reported on December 21 a campaign using Coruna and DarkSword to steal cryptocurrency and hijack Instagram and Telegram accounts, and October coverage described both kits compromising outdated iPhones through malicious websites.

**「Impact」** Because DarkSword has been described elsewhere as an exploit chain that can fully compromise iOS devices using multiple flaws, users on iOS 18.4–18.7.2 should treat a visit to an infected page as potential credential and wallet exposure, not merely a malicious-ad encounter, and move to an unaffected iOS release if one is available. The report does not identify a fixed version or confirm that iOS 26.0.0 is safe, despite saying an attack succeeded there.

<details><summary>References</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which sites carry it</a></li>
<li><a href="https://www.kaspersky.com/about/press-releases/kaspersky-uncovers-iphone-attacks-using-coruna-and-darksword-to-steal-cryptocurrency-and-hijack-instagram-and-telegram-accounts">Kaspersky uncovers iPhone attacks using Coruna and DarkSword ...</a></li>
<li><a href="https://cybersecuritynews.com/coruna-and-darksword/">Coruna and DarkSword Exploit Kits Can Fully Compromise ...</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://thehackernews.com/2026/03/darksword-ios-exploit-kit-uses-6-flaws.html">DarkSword iOS Exploit Kit Uses 6 Flaws, 3 Zero-Days for Full ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#zero-click exploits`, `#web security`, `#vulnerability research`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Moral Mazes and the Real Rules of Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 7.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Engineers often assume that doing good work, matching company values, or solving technically hard problems will be rewarded, but the author argues this reflects formal “business ethics” rather than how large organizations actually operate. Drawing on Robert Jackall’s Moral Mazes, he proposes studying corporate incentives and informal norms as they really are, then reasoning backward from them.

**「Solution」** The central rule is to understand what your manager and their manager are rewarded for, then connect your work to those incentives. Hierarchies also push details downward while pulling credit upward: vague instructions may look empowering, but they transfer risk, because the person who makes the concrete call is blamed if it fails. That dynamic, the author argues, is why senior engineers are expected to absorb uncertainty and make decisions themselves. Managers must also navigate moral compromise by speaking in a kind of corporate-speak—public communications that sound like lies but are understood by experienced employees as polite fictions; engineers who cannot or will not read that dialect create friction. Jackall’s notion of “comfort” captures whether a manager trusts you to understand the same incentives: comfortable colleagues can be hinted to or spoken to bluntly, while uncomfortable ones are kept at arm’s length. The author rejects the idea that these mazes are totalizing—he has seen kindness and separation between work and non-work selves—but concludes that coordination at scale will always produce maze-like behavior.

**「Takeaway」** Rather than asking whether corporate moral mazes are good or bad, the author argues it is more useful to accept that large-scale coordination inevitably creates them and to learn how their incentives, risk transfer, and informal norms actually work. Understanding those dynamics, he concludes, leaves anyone working in big tech better off.

**Tags**: `#organizational behavior`, `#workplace incentives`, `#engineering management`, `#corporate culture`, `#book commentary`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law barring Chinese-linked cars from the U.S. market until at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on Dec. 30 that bans cars, trucks, buses and related connected-vehicle software and hardware tied to China from being imported, manufactured or sold in the U.S. until at least 2042.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** Congress passed the bill with bipartisan support, and the Senate approved it on Dec. 16, 2026; lawmakers cited national security and American jobs as reasons.

**「Impact」** The law is framed as protecting the U.S. auto industry from cheap Chinese electric vehicles, meaning buyers in the U.S. will no longer be able to purchase vehicles built in China.

<details><summary>References</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6310107-trump-chinese-car-ban-national-security/">Trump signs legislation banning Chinese cars through 2042</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until 2042</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/31/us-bans-chinese-car-sales-until-at-least-2042-trump-signs-bill">Trump signs bill banning Chinese car sales in US until at least 2042</a></li>

</ul>
</details>

**Tags**: `#US-China trade`, `#automotive regulation`, `#connected vehicles`, `#national security`, `#legislation`

---
{% endraw %}
