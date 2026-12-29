---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 28 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Ansible 官方 Galaxy 仓库遭入侵，需校验近期下载的集合](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量安全修复并调整经典密码学与压缩](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [莫里斯蠕虫原始源码在 38 年后被找回并公开](#item-tech-news-5) ⭐️ 7.0/10
6. [vLLM-Omni 首日支持 482B 参数 MAGI-2 扩散模型](#item-tech-news-6) ⭐️ 7.0/10
7. [vime v0.4.0 发布：多节点异步 RL 与在线投机解码](#item-tech-news-7) ⭐️ 7.0/10
8. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [2026 年市场回顾：AI 热潮、伊朗战争与美联储转向](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible 官方 Galaxy 仓库遭入侵，需校验近期下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方 Galaxy 仓库发生安全入侵。根据分析摘要，自 12 月 7 日攻击发生以来，直接或通过镜像、缓存下载过集合的组织应校验其完整性。目前公开信息缺少技术根因分析，尚不清楚具体受影响范围。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 生态的官方内容仓库，用户通过它下载 collection 和 role 等自动化内容。据 Lava 披露，攻击者利用一个零日漏洞入侵了 Galaxy 的生产基础设施，入侵时间可追溯至 12 月 7 日，Galaxy 自 12 月 26 日报告后一直处于离线状态。

**「影响与应对」** 使用 Ansible Galaxy 的组织需要核查 12 月 7 日以来安装的集合与角色，包括经由镜像或缓存获取的内容，并确认其来源、版本和安装路径。有评论者指出，原先用于查询已安装集合与角色来源的方法已失效，相关内容被转发到 Ansible 论坛。

**「社区讨论」** 有评论者认为，生成式 AI 可能让攻击者更容易绕过既有防护，并预计类似事件会增多；也有人表示，出于对暴露面风险的担忧，正考虑将自托管服务收回 VPN 之后。另有评论者称，包管理器仓库目前处于最高风险之列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-incident`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量安全修复并调整经典密码学与压缩](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，包含数量异常庞大的缺陷修复，其中部分具有安全影响。发布说明称，在 10.6 到 10.7 之间的 2.5 个月里提交的变更数量超过了整个 2025 年。该版本也是 OpenSSH 项目对经典密码学（尤其是有限域密码学和 256 位素数域上的椭圆曲线密码学）日益增长的不确定性的初步回应，同时开始在 SSH 层放弃压缩。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 的发布说明称，这是项目对经典密码学（尤其是有限域密码学和 256 位素数域上的椭圆曲线密码学）不确定性日益增长的初步回应。据发布说明，客户端中的有限域 Diffie-Hellman 已在 sshd 中默认禁用，服务器端 384 位以下素数域的椭圆曲线 Diffie-Hellman 也将默认禁用；项目还计划逐步移除压缩支持并弃用 scp -R。

**「影响与注意事项」** 由于修复中包含安全相关项，部署 OpenSSH 的运维方应优先评估升级到 10.7。SSH 层压缩被移除意味着依赖该功能的配置或对端协商需要相应调整，而项目对经典密码学的调整也提示用户关注后续的算法与密钥类型选择。

**「社区讨论」** 有评论者认为在 SSH 层放弃压缩符合关注点分离，并指出压缩此前已带来密码学层面的隐患。另有讨论关注回归 ECDSA 后 nonce 复用风险，以及是否仍需诸如为虚拟机配置 virtio-rng 之类的运维指引；还有人询问是否存在仅保留现代密码学与认证协议、可最小化攻击面的 OpenSSH 精简方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">www.openssh.org</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用发展预留制度空间。草案要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果的行为明确法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 这是中国首部人工智能法草案进入全国人大常委会审议程序，此前相关治理主要依托部门规章和规范性文件。草案目前仅处于初次审议阶段，尚未表决通过，具体条文和最终适用范围仍可能调整。

**「影响」** 若草案按现有框架通过，在中国提供或使用人工智能服务的企业将面临分级分类治理和全生命周期安全风险防治要求，并需为不履行安全义务导致的后果承担法律责任；各行业应用仍被预留制度空间，但具体合规义务取决于后续条文和配套规则。

**标签**: `#AI regulation`, `#China policy`, `#AI governance`, `#technology industry`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而不再维护。该公告发布在邮件列表中，目前没有提供具体的停止日期、后续维护安排或替代方案。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是记录系统调用、库函数和内核接口的长期项目，社区评论提到 Michael Kerrisk 曾在 2004 至 2021 年担任维护者，之后项目交由继任者接手。此次停更发生在继任维护者 Alejandro Colomar 身上，外部报道称他因赞助减少而暂停 man-pages 与 shadow 项目的工作。

**「影响」** 依赖 man-pages 查阅系统调用、库函数和配置文件说明的开发者与发行版维护者，今后可能需要自行跟进文档更新或寻找替代来源。

**「社区讨论」** 有评论者指出，技术写作岗位受 AI 冲击较大，并担心营利性公司裁撤文档工程师后，开源文档的维护会受到影响。另有评论者分享了使用大模型生成文档的经验，认为输出混杂了有用信息、错误和过度解释，仍需大量人工指导才能达到可用质量。

<details><summary>参考链接</summary>
<ul>
<li>Linux man-pages are no longer maintained due to lack of funding | Tech Bytes</li>
<li>Linux man-pages maintainer Alejandro Colomar pauses work as funding dries up</li>

</ul>
</details>

**标签**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [莫里斯蠕虫原始源码在 38 年后被找回并公开](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一篇调查文章记录了在 1988 年莫里斯蠕虫事件 38 年后，追踪并公开其原始源代码的过程。作者称，他先梳理了 1988 年参与蠕虫分析的 30 多人名单并逐一联系，最终获得源码，并将发布内容上传至互联网档案馆（archive.org）。该报道属于历史档案的恢复与公开，而非新的技术进展；评论者指出，报道似乎没有联系蠕虫作者罗伯特·莫里斯，且所获档案的来源与授权情况仍不清楚。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫是 1988 年 11 月 2 日出现的自复制程序，影响了运行 4.2 和 4.3 版 Berkeley UNIX 的 VAX 计算机与 SUN-3 工作站。此次公开的源码据称来自对 1988 年事件分析参与者的寻访，但评论者指出报道未说明是否联系过罗伯特·莫里斯，也未交代档案来源。

**「影响与注意事项」** 对安全研究者和系统史读者而言，这份公开档案提供了研究 1988 年蠕虫实现细节的一手材料，但评论者质疑其来源与授权链条，引用前需自行核实档案的出处与使用条件。

**「社区讨论」** 有评论者指出，报道联系了 30 多名当年参与分析的人，却明显遗漏了罗伯特·莫里斯本人，并质疑是否尝试过向相关机构申请信息公开；另有评论者追问档案提供者是谁、作者为何称自己“无权透露”。也有评论补充，莫里斯后来与保罗·格雷厄姆共同创办了 ViaWeb 和 Y Combinator。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#computer history`, `#archival research`, `#open source`

---

<a id="item-tech-news-6"></a>
### [vLLM-Omni 首日支持 482B 参数 MAGI-2 扩散模型](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

vLLM-Omni 宣布在发布首日支持 Sand.ai 的 MAGI-2，这是一个 482B 参数、可同时生成视频和立体声音频的 MoE 扩散 Transformer。团队在八张 B300 上对同一段十秒咖啡馆提示词测试了四种路由专家配置：将 FlashInfer 路由专家从 BF16 改为 NVFP4 后，峰值 GPU 内存从 173.42 GiB 降至 89.41 GiB，减少 84.01 GiB，生成时间从 113.36 秒变为 111.58 秒。由于每种配置只计时一次，作者明确表示不应期待这 1.78 秒的加速可复现；测试也未评估音频质量或口型同步。

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 的 40 层 Transformer 中有 36 层采用多头潜在混合专家（MHL MoE），每层 16 个路由头各自从 256 个专家中选 8 个，单个 token 每层激活 128 个专家。仅 BF16 路由权重就占 864 GiB，八卡均分后每卡 108 GiB，因此专家精度直接决定显存占用。vLLM-Omni 按路由头切分专家，并复用 Ulysses 进程组做两次 all-to-all 通信，使每个 worker 在本地完成专家选择和输出合并。

**「影响」** 对部署方而言，NVFP4 路由专家把单卡峰值显存压到 89.41 GiB，使八张 B300 上的显存余量明显增加，但代价是相对原生 BF16 参考帧的 RGB 平均绝对误差从 1.44 升至 7.23（0–255 标度），MXFP8 为 2.37。该结果来自早期 FlashInfer 集成、单次离线请求计时，且峰值仅统计 PyTorch 分配，实际选型仍需自行验证画质与稳定性。

**标签**: `#inference`, `#diffusion models`, `#MoE`, `#quantization`, `#vLLM`

---

<a id="item-tech-news-7"></a>
### [vime v0.4.0 发布：多节点异步 RL 与在线投机解码](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

vime v0.4.0 将完全异步 rollout 扩展到多节点，并新增在线投机解码、稀疏增量权重同步、训练与 rollout 一致性工具，以及原生 Ascend NPU 支持和 AMD ROCm 改进。官方基准显示，在 2×16 NPU 上运行 GRPO 时，分布式异步 rollout 使每步 rollout 时间下降 15.15%、端到端吞吐提升 19.22%；在 8×GPU 上，DSpark 将 rollout 提速 2.02 倍，完整训练步提速 1.21 倍。稀疏同步在 Qwen3-30B-A3B 上把每次更新的平均传输量从 56.87 GiB 降至 0.38 GiB，同步时间下降 60.2%。这些数字来自厂商发布博客的自测，且原文内容被截断，故障恢复等部分细节未完整呈现。

rss · vLLM Blog · 12月29日 00:00

**「背景」** vime 是 vLLM 团队面向强化学习训练推出的框架，此前已支持训练与 rollout 并行的完全异步模式，但请求调度和结果处理集中在单个 worker，集群扩大后容易成为瓶颈。v0.4.0 把调度、打分和样本过滤分散到多个 Ray 节点，并接入 vLLM 原生 Weight Transfer 框架，使 rollout 引擎无需重启即可加载新策略权重。

**「影响」** 对使用分离式部署的 RL 训练团队，稀疏增量同步可显著减少每次策略更新后的权重传输量，但当前仅支持未打包传输，且基准只覆盖初始同步后的三次更新。在线投机解码要求草稿模型在 Actor 的旧 logprob 计算过程中收集中间特征并单独训练，部署时需评估这部分额外开销；Ascend NPU 与 ROCm 支持则让同一套工作流可覆盖更多硬件。

**标签**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#distributed training`, `#hardware acceleration`

---

<a id="item-tech-news-8"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被曝存在严重漏洞：当 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。公告将 1.2.0 至 1.2.31 列为受影响版本，评分为 9.8，目前尚无修复版本，概念验证代码已公开。该问题以 GHSA-qpc4-4j9q-wc9g 跟踪，尚无 CVE 编号，也没有确认的在野攻击；研究人员在实验室复现，并指出三种配置可阻止攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该漏洞以 GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 跟踪，影响 Cacti 1.2.0 至 1.2.31。问题出在 nginx 未先确认 PHP 文件存在就把请求交给 PHP-FPM 的部署方式：攻击者可借路径解析差异，让未登录请求以 logout.php 等路径到达 user\_admin.php，从而创建永久管理员账户。

**「影响与缓解」** 受影响的是采用上述 nginx/PHP-FPM 配置的 Cacti 部署，在补丁发布前，管理员应限制访问、为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li>Cacti 1.2.31 and develop: a stranger without a login creates an administrator account (nginx without a file check) · Advisory · Cacti/cacti · GitHub</li>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 热潮、伊朗战争与美联储转向](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 的六张图表回顾显示，2026 年标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，随后在 11 月进入回调；同期美联储在 9 月和 12 月两次加息，将基准利率上调至 4.00%至 4.25%区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这一年市场同时受到关税不确定性、2 月底爆发的伊朗战争、利率上升以及投资者对人工智能热情反复的影响，霍尔木兹海峡航运量较战前下降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元。

**「影响」** 据高盛汇总的共识预期，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年合计资本支出预计为 8,000 亿美元、2027 年为 1.2 万亿美元，而甲骨文股价年内下跌逾 38%，显示投资者正重新评估 AI 投入与回报。

**标签**: `#S&amp;P 500`, `#AI capex`, `#oil and energy`, `#Federal Reserve`, `#bitcoin`

---