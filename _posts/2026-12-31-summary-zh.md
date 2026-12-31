---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 29 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎发布 Windows Alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [美五机构呼吁加速后量子密码迁移，NIST 设禁用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [Beeping Busy Beaver 变体创下超过 10↑↑↑3 的纪录](#item-tech-news-3) ⭐️ 7.0/10
4. [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](#item-tech-news-4) ⭐️ 7.0/10
5. [开源工具在 UEFI 阶段解锁 RTX 40 系被屏蔽核心](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：官员预计将进一步加息，部分人愿考虑更大幅度](#item-finance-news-1) ⭐️ 9.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立开发、从零编写的浏览器引擎 Ladybird 发布了 Windows Alpha 版，这是该项目首次面向 Windows 平台提供可试用版本。该版本仍处于 Alpha 阶段，官方未公布功能完整度、性能基准或正式版时间表。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写的独立开源浏览器引擎，由非营利组织支持。此前其 alpha 版已面向 macOS 和 Linux 发布，此次 Windows 版沿用同一引擎，并加入 Direct3D 渲染、GPU 视频解码、沙箱和自动更新等 Windows 原生集成。

**「社区讨论」** 有评论者认为 Ladybird 是首个适合嵌入的非 Chromium 引擎，并称其性能好、运行时小、API 与许可证合适，预期未来会出现基于它的 Electron/Tauri 类方案；也有人报告在 macOS 上部分重度 Canvas 站点和 WASM 乐器比 Chrome 略慢，延迟约多 50–100ms。另有用户实测首次启动约 112MB、打开 Google 约 204MB、播放 YouTube 视频约 570MB、同时打开 5–6 个重站点约 1.5GB，关闭后内存会迅速回落；还有人提到已可安装 uBlock Origin 的 Firefox 签名扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org Ladybird brings its from-scratch browser engine to Windows in ... Ladybird releases its independent browser for Windows as an ... Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ...</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#open source`, `#web platform`, `#software engineering`, `#Windows`

---

<a id="item-tech-news-2"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移。同日，NIST 更新指南：小于 384 位的椭圆曲线算法现已弃用，2027 年 12 月 31 日后禁用；RSA 等算法在 2028 年底后弃用，并拟于 2032 年底后全面禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱的三类，要求立即缓解，P-256、Ed25519 等椭圆曲线算法也在列。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 这份声明是此前美国政府联合声明的后续文件，NSA 与 NIST 的发布页面均将其称为“后续联合声明”，并提到椭圆曲线密码应按 NSA 的 CSA 以及 NIST、CISA 的指南尽快迁移。此次更新在此基础上给出了更具体的弃用与禁用时间表。

**「影响与行动」** 使用 P-256、Ed25519 等小于 384 位椭圆曲线的系统需在 2027 年底前完成替换，RSA 依赖方则需在 2028 年底前规划迁移，否则将面临禁用期限。

**「社区讨论」** 有评论者认为 2028 年对 RSA 和 P-384 及以上曲线的弃用时间表过长，在风险变化迅速的当下难以接受；也有人猜测 256 位椭圆曲线的突破可能来自经典攻击，并借迁移窗口推动后量子算法。另有评论者表示，声明未提供超出上月已知信息的新细节，唯一显著变化是更激进的后量子时间表。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#security policy`, `#cryptography standards`, `#compliance deadlines`

---

<a id="item-tech-news-3"></a>
### [Beeping Busy Beaver 变体创下超过 10↑↑↑3 的纪录](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 7.0/10

Nick Drozd 报告了一种 Busy Beaver 变体：它用“spinout”模式取代传统的停机状态，并取得了大于 10↑↑↑3 的纪录值。所谓 spinout，是指机器读到空白带、越过所有已改动区域后重复自身，形成最简单的无限循环；作者认为这种模式在“道德上等价于”停机状态。该结果属于可计算性理论中的理论构造，而非可直接用于工程实践的软件能力。

hackernews · nickdrozd · 12月30日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51125212)

**「背景」** 经典 Busy Beaver 游戏考察给定状态数的图灵机在停机前最多能运行多少步，或留下多少个非空白符号。Beeping Busy Beaver 变体则用“准停机”（quasihalting）替代停机状态：机器在有限次“beep”之后不再 beep，但可能继续运行。该变体此前已知的下界为 10↑↑3，本次记录将其提高到 10↑↑↑3 以上。

**「社区讨论」** 有评论者指出，10↑↑↑3 的规模难以直观想象：它相当于一座高度本身为 10↑↑10 的 10 的幂塔。另一位评论者认为，spinout 状态比传统停机状态更有用，因为它可以在图灵机的正常执行过程中被使用；也有人表示，虽然不能完全理解全部内容，但“准停机”概念和“在所有只鸣叫有限次的鸣叫中，哪一次是最后一次”的表述很有启发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Busy_beaver">Busy beaver - Wikipedia</a></li>
<li><a href="https://vexdynamics.com/news/threestate-threecolor-beeping-busy-beaver-new-quasihalting">Three-State Three-Color Beeping Busy Beaver: New Quasihalting ...</a></li>

</ul>
</details>

**标签**: `#busy beaver`, `#computability theory`, `#turing machines`, `#theoretical computer science`, `#large numbers`

---

<a id="item-tech-news-4"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。小米表示，该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂拆料箱工位，它驱动两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。小米还称，使用五分之一微调数据即可达到上一代使用全量数据的表现，并计划开源模型、提供 API 服务。上述数据均为厂商自报，尚无独立验证。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米称 Xiaomi-Robotics-2 是“真实场景开箱即用”的具身模型，并计划开源模型、提供 API 服务。其上一代模型的具体版本与评测口径未在报道中说明，因此“五分之一微调数据即可达到上一代全量数据表现”的比较对象和条件仍不明确。

**「对开发者的影响」** 小米计划开源模型并提供 API，若按计划落地，开发者可在不自行训练基础模型的情况下接入该具身模型；但开源时间、许可证和 API 可用范围尚未公布，当前只能依据厂商自报的评测与工厂数据评估其能力。

**标签**: `#embodied AI`, `#robotics`, `#foundation models`, `#open source`, `#industrial automation`

---

<a id="item-tech-news-5"></a>
### [开源工具在 UEFI 阶段解锁 RTX 40 系被屏蔽核心](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 开源工具 nv-uefi-unlocker 声称可在 UEFI 启动阶段修改临时寄存器，唤醒 RTX 40 系显卡中被软件屏蔽的计算单元，无需硬件改卡或刷写 VBIOS，断电后即恢复原厂状态。社区实测称 RTX 4050 移动版核心数增加 20% 至 3072 个、跑分提升 13%，RTX 4080 可解锁至追平 4080 Super，RTX 4090 核心数增至 16896 个。这些数据来自社区测量而非独立验证，且工具无法绕过物理熔断，显存规格不变，并需调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「背景」** 该工具在 UEFI 预驱动阶段运行，通过修改临时寄存器唤醒被软件屏蔽的计算单元，无需刷写 VBIOS，断电后即恢复原厂状态。据 GitHub 项目说明，它面向 GTX 16 及 RTX 20/30/40 系列，可从 U 盘启动并进入 Windows、Linux 等系统；Tom&\#x27;s Hardware 此前报道的版本主要针对 Tensor 计算性能限制，而本次社区实测则报告了核心数增加和跑分提升。

**「使用限制」** 该工具只影响软件屏蔽的核心，无法突破物理熔断，显存容量与位宽也不会改变，因此解锁后的显卡仍不等同于更高型号。由于需要改动安全启动设置，且属于非官方修改，来源仅建议硬核玩家尝鲜。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/open-source-usb-tool-unlocks-nvidias-half-speed-gpu-ai-limiter-on-windows-lifts-gpus-fp16-math-performance-up-to-65-percent-uefi-unlocker-covers-rtx-20-30-and-40-series-desktops-and-laptops">Open-source USB tool unlocks Nvidia&#x27;s half-speed GPU AI ...</a></li>

</ul>
</details>

**标签**: `#GPU hardware`, `#open source`, `#UEFI/firmware`, `#hardware modding`, `#NVIDIA`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：官员预计将进一步加息，部分人愿考虑更大幅度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员都认为，在其基准情景下，进一步上调联邦基金利率目标区间可能是合适的；少数官员表示，如果通胀未能令人信服地向 2%目标取得进展，50 个基点的加息幅度可能变得合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 该次会议一致同意加息 25 个基点，将关键隔夜借贷利率上调至 4%至 4.25%的区间，同时更新的点阵图指向 2027 年至少再加息两次；官员们还将既不刺激也不抑制增长的“中性利率”集体估计上调至 3.4%，比 9 月预测高 0.2 个百分点。

**「影响」** 若美联储按纪要所示继续加息，家庭和企业的借贷成本可能进一步上升，而市场目前预计 1 月 26 日至 27 日会议再加息 25 个基点的概率较高。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制平台内经营者参加补贴活动，也不得要求经营者、外卖骑手承担补贴成本；平台开展补贴须至少提前 7 日公开补贴金额、类型和起止时间等交易规则信息。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争，因此规范还要求平台不得以长期、大额补贴排除、限制竞争，不得利用资本优势实施垄断或不正当竞争。

**标签**: `#regulation`, `#food delivery platforms`, `#antitrust`, `#consumer protection`, `#China policy`

---