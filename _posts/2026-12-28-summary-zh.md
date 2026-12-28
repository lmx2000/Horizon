---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 27 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 已证明 BSD 猜想更强形式](#item-tech-news-2) ⭐️ 8.0/10
3. [SHA-512 缩减轮碰撞攻击成本大幅下降](#item-tech-news-3) ⭐️ 7.0/10
4. [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](#item-tech-news-4) ⭐️ 7.0/10
5. [Asahi Linux 7.4 进展报告：Apple Silicon 驱动逆向工程](#item-tech-news-5) ⭐️ 7.0/10
6. [JSON Huang：在 GPU 上解析 JSON 的算法](#item-tech-news-6) ⭐️ 7.0/10
7. [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日成法](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润同比增长 14.8%](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产八层 32 GB 版本，由 8 颗 32 Gb DRAM 裸片垂直堆叠。该产品采用第六代 10 纳米级工艺 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。彭博社称，此举正值 SK 海力士与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** SK 海力士今年 6 月已开始为 12 层 48 GB 的 HBM4E 版本送样，此次量产则从八层 32 GB 版本起步。HBM4E 是 HBM4 的下一代产品，后者是当前 AI 加速器使用的高带宽内存。

**「影响」** 对 AI 芯片客户而言，八层 32 GB 版本先行量产意味着更高容量和能效的 HBM4E 供应可能早于原计划到位；但 12 层 48 GB 版本目前仍处于送样阶段，其量产时间尚未公布。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM packaging`, `#semiconductor industry`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 已证明 BSD 猜想更强形式](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 称其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，该猜想是七大千禧年大奖难题之一。结果已发布在 GitHub 上，距其 12 月 19 日提出较弱形式的证明仅隔 6 天。这两份证明仍需独立审查和验证。该模型在过程中提出两个新数学理论，其中一个独自就横跨 4 篇配套长文；伦敦数学教授 Abhishek Saha 称，这显示出类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想是千禧年大奖难题之一，其较弱形式与更强形式在数学上并不等价。据来源报道，OpenAI 于 12 月 19 日提出较弱形式的证明，六天后又声称其内部 AI 证明了更强形式，并将结果发布在 GitHub 上；两份证明均尚待独立审查和验证。

**「对数学界的影响」** 由于两份证明均未经独立审查，数学界目前无法据此确认 BSD 猜想更强形式已被解决，相关结论应视为待验证的声明。若后续审查通过，该结果将直接影响 BSD 猜想这一千禧年难题的研究进展，并可能促使研究者评估 AI 生成的多篇长文证明是否具备可核查性。

**标签**: `#AI for mathematics`, `#OpenAI`, `#theorem proving`, `#research verification`, `#BSD conjecture`

---

<a id="item-tech-news-3"></a>
### [SHA-512 缩减轮碰撞攻击成本大幅下降](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新的密码分析论文报告，针对 38 步缩减版 SHA-512 的碰撞攻击成本从约 2^99 降至 2^53.58，并称相关方法可适用于 38–39 步的 SHA-256。该结果仅针对缩减轮数版本，完整的 80 步 SHA-512 并未被攻破。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 哈希家族中的 64 位成员，完整版本共 80 步；密码学界通常通过评估缩减步数版本的碰撞抗性来衡量其剩余安全余量。此前针对 MD5 和 SHA-1 的碰撞攻击曾促使 NIST 举办哈希函数竞赛，而 SHA-2 至今未被攻破。

**「影响与限制」** 对安全工程师而言，这一结果不构成对标准 SHA-512 或 SHA-256 的直接威胁，但说明缩减轮数分析的安全余量正在缩小，评估自定义或缩减轮数哈希设计时应关注此类进展。

**「社区讨论」** 有评论者指出，38 步仅相当于 80 步 SHA-512 的不到一半，因此不应将其误读为完整算法被攻破；也有人提到过去两年缩减轮攻击的进展速度值得注意。另有评论者认为，既然攻击会持续改进，选择更大的密钥和内部状态是更稳妥的做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#security-research`, `#hash-functions`

---

<a id="item-tech-news-4"></a>
### [Epoch AI：英伟达 AI 芯片占全球 EUV 产能 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一项数据洞察报告称，英伟达 AI 芯片目前消耗全球 EUV 光刻产能的 6–9%，而 2023 年这一比例约为 1%。该数据来自 Epoch AI 的分析，所提供材料中未包含独立验证。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是制造最先进制程芯片的关键工艺，而 ASML 是目前唯一能大规模供应 EUV 光刻机的厂商，因此全球 EUV 产能高度集中。Epoch AI 的这项数据洞察正是以这一产能为分母，衡量 Nvidia AI 芯片所占的份额从 2023 年的 1% 升至 6–9%。

**「对 AI 硬件供应链的影响」** 若 Epoch AI 的估算成立，Nvidia AI 芯片对 EUV 产能的占用已从 2023 年的 1% 升至 6–9%，这意味着先进制程与 HBM 的产能分配正成为 AI 加速器扩产的实际约束，而非仅由 GPU 数量决定。相关报道指出，HBM 短缺已传导至光刻环节，ASML 预计 2026 年交付约 65 台低数值孔径 EUV 系统，并计划在 2027 年将低数值孔径 EUV 产能提高约 30%，采购方需据此评估交付周期与产能锁定风险。

**「社区讨论」** 有评论者指出，EUV 产能高度集中于一家荷兰公司（ASML），认为这是供应链的脆弱点；另有评论称约 50% 的 EUV 产能用于 HBM 制造，而 HBM 几乎只服务于 AI 数据中心，使这一轮硬件投入比以往依赖通用硬件的创业模式更加资本密集且不对称。也有评论质疑其余约 91% 的产能具体用于哪些产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epignosisinsights.com/blog/asml-euv-lithography-monopoly-bottleneck">ASML &#x27;s EUV Monopoly : The €32.7B Chip Bottleneck Explained</a></li>
<li><a href="https://au.finance.yahoo.com/news/asml-euv-lithography-giant-navigating-130136031.html">ASML : The EUV Lithography Giant Navigating Challenges</a></li>
<li><a href="https://www.implicator.ai/asml-didnt-raise-guidance-because-ai-is-booming-it-raised-it-because-machine-time-is-scarce/">ASML raises 2026 outlook as chip capacity tightens</a></li>
<li><a href="https://global-ai-watch.com/article/hbm-bandwidth-limits-ai-data-center-scaling-tightening-memory-supply-2026">HBM bandwidth limits AI data center scaling, tightening memory ...</a></li>
<li><a href="https://axiobench.com/euv-lithography-industry-statistics/">Euv Lithography Industry Statistics | Verified 2026 Data – Axiobench</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#supply chain`, `#HBM`

---

<a id="item-tech-news-5"></a>
### [Asahi Linux 7.4 进展报告：Apple Silicon 驱动逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 发布了 7.4 进展报告，记录了针对 Apple Silicon 的持续逆向工程与驱动开发工作。报告详细解释了 Apple 触控板与 Taptic Engine 的工作机制，以及采样率相关的技术问题。该报告属于增量式更新，而非重大架构变化。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是面向 Apple Silicon Mac 的 Linux 移植项目，其进展报告通常记录触控板、音频等硬件驱动的逆向工程与内核补丁工作。本次 7.4 报告延续这一形式，重点介绍 Apple 触控板中 Taptic Engine 的工作原理，以及采样率相关问题的处理。

**「社区讨论」** 评论者普遍称赞报告的技术深度，认为其对 Apple 触控板的拆解比他们见过的任何资料都更深入，并对采样率部分的逆向工程细节表示印象深刻。有用户表示在 NixOS 上使用 M1 Pro 时更偏好 Asahi Linux，但也有用户表示会等到 Touch ID 支持后再安装，并希望 M1 Pro 不会在支持列表中掉队。另有评论者询问其他 ARM Mac Linux 项目的状态，认为 Asahi 在较新硬件上的支持有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-6"></a>
### [JSON Huang：在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者发布了一篇技术文章，介绍一种在 GPU 上解析 JSON 的算法，并分享了配套的 \`pleasant\` 库。文章重点解释算法本身，包括用前缀和（prefix sum）实现并行计算，以及将状态机与 monad 结合的做法。作者在评论中表示，已收到不少要求与 simdjson 对比基准测试的请求，目前仍在本地优化，目标是让该解析器在原始吞吐量和能效上超过 simdjson，但相关基准结果尚未公布。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** cuJSON 是此前已发表的 GPU 并行 JSON 解析器，其论文与代码均公开，因此评论者质疑本文算法是否在重复已有工作。作者则说明，该系列文章的重点是分享 GPU 上解析 JSON 的底层算法，并展示其 \`pleasant\` 库；与 simdjson 的基准测试仍在进行中。

**「实际影响」** 对考虑采用 GPU JSON 解析的开发者而言，关键限制在于数据搬运开销：评论者指出，小文档的传输成本可能抵消并行解析收益，因此更值得关注的是大文件或批量数据在结果保留于 GPU 时的性能阈值。作者也承认，与 simdjson 的吞吐量和能效对比尚未完成，目前尚无独立测量证明其实际优势。

**「社区讨论」** 评论者指出该工作可能与 cuJSON 存在重叠，后者已有 ASPLOS 论文并公开了代码；另有评论者提到 StringZilla v6 发布候选版已在主分支提供 NVIDIA、AMD 和 Apple GPU 后端，并在其 UStore 数据库引擎中用于将 JSON 文档暂存到 GPU 常驻缓冲区。还有评论者认为，小文档的传输开销可能抵消 GPU 收益，更有意义的是测量大文件或批处理场景下的阈值，尤其是结果保留在 GPU 上时；在缺少计入数据传输的测量之前，这仍是一个不错的并行扫描演示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`, `#SIMD`

---

<a id="item-tech-news-7"></a>
### [特朗普拒签芯片出口管制法案，法案仍将于 1 月 1 日成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”且损害美中关系，但他同时表示不会行使否决权，法案将于 2027 年 1 月 1 日自动生效。该法案将此前依赖商务部行政规则的芯片出口限制写入联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并纳入芯片位置验证、远程算力租赁许可、代工产能与出货比例限制、盟友设备及维护服务管制、AI 模型蒸馏打击条款，以及将单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片出口限制主要依据商务部的行政规则，总统和行政部门在调整管制范围与放行许可上拥有较大裁量权。该法案将具体性能门槛写入联邦法律，使放松管制需经国会修法，并新增芯片位置验证、云算力租赁许可、代工出货比例上限及盟友设备与维护服务管制等条款。

**「影响与合规要点」** 对芯片厂商和云服务商而言，法案把性能门槛（如总处理性能 TPP、DRAM 带宽）写入法律，未来放松管制需经国会修法，行政部门难以单方面放行；受管制芯片需配备位置验证等安全机制，通过境外云数据中心远程访问美制受管制 AI 芯片也需申请许可。晶圆代工厂须逐笔申请许可，同型号受控芯片对华及澳门的累计出货量不得超过其在美国境内交付量的 50%，已售设备的维护与技术服务同样纳入许可制；韩国三星电子和 SK 海力士在华存储芯片工厂获得豁免，但仍需每年申请特定设备许可。

**标签**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#US-China policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润同比增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；其中电子设备制造商利润同比激增 103.1%，11 月当月工业企业利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局将工业利润增长归因于人工智能相关设备的持续需求。

**标签**: `#China economy`, `#industrial profits`, `#electronics`, `#AI hardware`, `#economic data`

---