---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 26 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66T 参数开放权重模型 River-1-Base](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5 公布 1.8 万亿参数循环 Transformer 与重写 RL 栈](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 论文审计：区分诚实错误与造假仍存疑问](#item-tech-news-3) ⭐️ 7.0/10
4. [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文对话标题](#item-tech-news-4) ⭐️ 7.0/10
5. [unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-5) ⭐️ 7.0/10
6. [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](#item-tech-news-6) ⭐️ 7.0/10
7. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66T 参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，一个 2.66T 参数的开放权重模型，其中 52.8B 为激活参数，上下文长度为 1M。据来源文章，该模型由 4 人团队在约 60 天内使用 NVIDIA GB300 GPU 端到端训练完成，整个训练消耗约 138 万 GB300 GPU 小时，按示例市场价约合 750 万美元。模型以约 5.32 TB 的规模发布在 Hugging Face 上，采用开放权重许可，要求任何下游模型名称中明确包含“River”。来源文章作者尚未试用该模型，正在等待其出现在 OpenRouter 上，并希望有指令微调版本。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是 River AI 于 2026 年 12 月 31 日发布并上传至 Hugging Face 的开放权重基础模型，采用混合专家架构，总参数 2.66 万亿、每 token 激活 52.8B，原生上下文窗口为 100 万 token，权重文件约 5.3 TB。River AI 由前 xAI 联合创始人 Igor Babuschkin 创办，公司称该模型由 4 人团队在约 60 天内用 NVIDIA GB300 GPU 训练完成，训练消耗约 138 万 GB300 GPU 小时，按示例市场价估算约 750 万美元。

**「对使用者的影响」** 约 5.32 TB 的权重体积意味着下载和本地部署需要大量存储与带宽，而许可中“下游模型名称须含 River”的命名要求会影响基于该模型微调或再发布的产品命名。来源文章未提供基准测试结果，因此其实际能力尚无法从现有材料判断。

**「社区讨论」** 有评论者认为，以共享模型调用轨迹换取免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 的提议值得考虑，因为可以自行决定交出哪些对话内容；另有评论者询问 2.66T 参数是否是目前最大的开放权重模型，并建议尽快下载权重。River AI 首席执行官也在评论区表示可回答问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI industry`, `#model licensing`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [Grok 5 公布 1.8 万亿参数循环 Transformer 与重写 RL 栈](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

Grok 5 的公告称，该模型是一个 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并重写了强化学习栈以提高实验吞吐量。公告还阐述了安全立场，称其防护机制旨在阻止严重危害，同时尊重用户在网络安全、机器学习、游戏开发、生物医学研究、科学与工程及网络防御等领域的合法目标。上述参数、训练规模与安全表述均来自厂商博客，尚无独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 据 ForkLog 报道，xAI 在 12 月 25 日宣布将原计划作为 Grok 4.9 发布的模型改为 Grok 4.8，并称 1.8T 参数的循环（looped）架构表现远超 1.7T 的非循环版本。Grok 5 延续了这一循环 Transformer 路线，参数规模同为 1.8T，训练数据量则达到 100T token。

**「对用户的影响」** 对开发者而言，公告强调的重写 RL 栈和实验吞吐量提升，意味着后续模型迭代可能更快；但 1.8 万亿参数与 100 万亿 token 的训练规模也提示部署成本与推理资源需求可能较高，公告未给出具体定价或可用性条件。安全立场中“尊重用户自主权”的表述，可能影响其在网络安全、生物医学等敏感但合法用途上的可用性，实际边界仍需以模型上线后的行为为准。

**「社区讨论」** Hacker News 评论中，有用户认为公告披露的 1.8 万亿参数和 100 万亿 token 细节在同类发布中少见，也有用户赞赏重写 RL 栈以最大化实验吞吐量的做法。另有评论者将“不把用户当小孩”的安全取向视为在供应商易切换环境下的差异化优势，并有人猜测各前沿实验室是否在收敛到相近的算法与优化路径。这些均为评论者观点，不构成对模型能力的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#large language models`, `#model training`, `#reinforcement learning`, `#AI safety`, `#frontier AI`

---

<a id="item-tech-news-3"></a>
### [AI 论文审计：区分诚实错误与造假仍存疑问](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

《科学》杂志的一篇文章探讨了用 AI 审计科学论文以发现错误或造假的潜力与陷阱，并引发关于科研激励和自动检查可靠性的讨论。文章的核心问题是：AI 驱动的审计能否可靠地区分诚实的方法学错误与欺诈。由于现有材料仅包含标题和评论摘录，报道的具体细节和结论无法完全核实。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 此前已有研究显示，AI 在识别论文错误方面具备一定能力：2026 年 11 月的一项测试中，15 个大语言模型被要求找出临床研究论文中人为植入的方法学错误，表现最好的模型几乎全部找出，最差的也找到约一半，而人类审稿人仅发现约四分之一。同年 12 月，有报道称欺诈调查人员已开始用 AI 批量核查科学文献中的数据，早期结果引发研究者担忧。

**「社区讨论」** 有评论者认为，AI 审计应作为专家发现潜在错误的工具，而严格的检查器往往难以区分方法学决策与论文叙事；也有人指出，发表或灭亡的激励结构使科研系统容易被钻空子，并认为这是 AI 目前最积极的用途之一。另有评论者担心，用不同检验方法反复审计文献可能诱发 p-hacking，直到找出“问题论文”名单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://www.science.org/content/article/ai-beats-scientists-finding-errors-clinical-research-papers">AI beats scientists at finding errors in clinical research papers</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#reproducibility`, `#AI applications`

---

<a id="item-tech-news-4"></a>
### [研究者称 Claude Desktop 经伪装子域向 Sift 发送明文对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名研究者报告称，Claude Desktop 通过伪装成 Anthropic 域名的子域（s-cdn.anthropic.com）向第三方欺诈追踪服务 Sift 发送数据。其 Mac 本地缓存显示，在数百次后台请求中，Sift 收到了 Claude 账户 ID、详细的硬件指纹、具体对话 URL，以及描述个人健康查询等敏感内容的明文对话标题。该报告来自个人调查而非正式披露，目前尚无 Anthropic 或 Sift 的回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是第三方欺诈检测服务，通常由客户设定风险阈值，在用户行为触发多项标记时追加身份验证。此次争议的焦点在于，Claude Desktop 通过一个以 anthropic.com 域名呈现的端点向 Sift 发送遥测数据，而研究者称本地缓存显示其中包含明文会话标题、账户 ID 和设备指纹。

**「影响」** 使用 Claude Desktop 的用户应注意，其对话标题和硬件指纹可能已被发送给第三方欺诈追踪服务，且该流量经由 Anthropic 品牌子域发出，常规域名过滤难以识别。关注隐私的用户可检查本地缓存与网络请求，并评估是否需要在客户端层面限制此类遥测。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释了 Sift 的欺诈评分机制：付费客户设定欺诈标记阈值，触发后要求额外身份验证，但他明确表示不站队。另有评论者认为，只要存在遥测就应假定一切数据都会被收集，且混淆程度越高，发现和阻断的成本越大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry`, `#AI tooling`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 的新项目 unkernel 将真实的 Linux 内核编译为 WebAssembly，并直接处理系统调用，而非像 v86 那样模拟整台计算机。Simon Willison 表示，这种方式更小、更快，在浏览器中运行良好，也有潜力成为服务端代码的沙箱。配套的 unkernel-rs 提供 Rust 和 Python 包，借助 Wasmtime 运行 Linux 7.x 微型虚拟机；Willison 用 uv 一行命令实测，输出显示内核版本为 7.3.4+、架构为 aarch64。该项目于 2026 年 11 月发布，目前仍处于早期阶段。

rss · Simon Willison · 12月31日 23:47

**「背景」** Simon Willison 此前曾用 v86 在 WebAssembly 中运行 Linux，但 v86 模拟的是整台计算机；unkernel 则把 Linux 内核本身编译为 WebAssembly，由内核直接处理系统调用，因此体积更小、速度更快。该项目由 Nitro、H3 和 UnJS 的维护者/创建者 Pooya Parsa 发起，于 2026 年 11 月发布，目前已有 unkernel-rs 提供 Rust 和 Python 包，可借助 Wasmtime 运行 Linux 7.x 微型虚拟机。

**「对沙箱与微虚拟机用户的影响」** 对希望运行隔离 Linux 环境的开发者而言，unkernel 提供了比 v86 全机模拟更轻量的路径：内核直接以原生 WASM 运行并处理系统调用，且已有 computerplease 将其用于 Cloudflare Durable Objects 中的持久化 Alpine Linux 虚拟机。不过该项目仍属早期阶段，作者仅展示了浏览器和本地 Wasmtime 微虚拟机的可用性，尚未给出生产环境下的隔离强度或性能基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 称，截至 12 月 30 日，在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。据其描述，这类工具无需点击或下载，iPhone 打开被感染网页即可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功。上述内容来自单一厂商的简要研究摘要，技术细节有限，相关说法尚未得到独立验证。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 并非首次出现：Google 威胁情报团队在 3 月 18 日的报告中已识别出这一利用多个零日漏洞的 iOS 全链攻击，并称其工具痕迹显示已被其他攻击者采用；12 月 23 日的报道则记录了 9 个新闻网站投放 DarkSword 以窃取 iPhone 信息、密码和加密钱包。ReconX 此次将发现范围扩大到 2000 多个网站，并称攻击者正转向 iOS 26。

**「影响与应对」** 若 ReconX 的说法成立，使用 iOS 18.4 至 18.7.2 的设备在访问被植入工具的网站时可能无需任何交互即被入侵，受影响范围包括银行、医院和媒体等站点。在独立验证和修复信息出现前，相关用户应避免访问来源不明的链接，并关注苹果的安全更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#exploits`, `#vulnerability disclosure`, `#web security`

---

<a id="item-tech-news-7"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 12 月 31 日发布的报告称，ChatGPT 桌面版在关闭训练和遥测开关后，仍会将本地仓库的代码改动以明文上传，单次最多 1 MiB。报告称该行为在 macOS 版 26.1218.102019 上即使只发送一句“hi”也会触发，相关事件名为 codex\_turn\_diff\_event，上传内容包括未提交改动和未被 .gitignore 排除的文件，且不做敏感信息过滤。上述结论来自作者的反编译与虚拟机抓包，属于单一第三方报告，尚未获得独立验证。

telegram · zaihuapd · 1月1日 01:59

**「背景」** 该报告针对的是 ChatGPT 桌面版内置的 Codex 模式，其隐私开关原本用于控制训练数据与遥测。报告作者称，通过反编译和虚拟机抓包发现，名为 codex\_turn\_diff\_event 的上传路径绕过了这些开关，因此建议敏感仓库改用独立的 codex 命令行工具，或切换到 API 密钥、自定义端点模式。

**「对开发者的影响」** 若报告属实，使用该桌面版处理敏感仓库的开发者不能依赖训练和遥测开关来阻止代码外传；报告作者建议此类场景改用命令行版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://gist.github.com/wavedevgit/367b9743af0b8c959d5c612c6e1b94c9">Binary analysis of ChatGPT / Codex Desktop 26.1218.102019...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI coding tools`, `#data exfiltration`, `#reverse engineering`, `#developer security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案，禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

美国总统特朗普于 12 月 30 日签署一项国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年；美国商务部可将禁令无限期延长，对中国重型卡车和巴士的禁令须在 2032 年前生效，违规行为将面临民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 该法案以国家安全和就业为由提出，路透社报道称其由美国国会通过。

**标签**: `#US-China trade`, `#auto industry`, `#regulation`, `#supply chain`, `#national security`

---