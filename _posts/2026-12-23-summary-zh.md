---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 31 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Aurora Silicon 测试版为 M1–M6 Mac 带来 Linux 支持](#item-tech-news-2) ⭐️ 7.0/10
3. [Mistral 推出 Discovery 科学合作计划并发布 nano 模型](#item-tech-news-3) ⭐️ 7.0/10
4. [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级设计流程](#item-tech-news-4) ⭐️ 7.0/10
5. [堪萨斯州因 AI 网络攻击宣布紧急状态](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis 估算内蒙古数据中心承诺容量 34GW，已交付约 4GW](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](#item-finance-news-1) ⭐️ 7.0/10
2. [标普将英伟达长期信用评级下调至 AA-，展望负面](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中一个 CVSS 评分 9.8 的漏洞：能访问路由器网页界面的人无需登录即可用 root 身份执行命令。项目称相关代码可追溯到 2013 年，所有带 uhttpd-mod-ubus 的版本都受影响。默认防火墙不允许从互联网访问该服务，攻击者需处于可访问网页界面的网络；目前只在一个构建上演示了 root 执行。24.10 已停止支持，没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 路由器网页界面的 Web 服务器，而 uhttpd-mod-ubus 模块让网页界面能够通过 ubus 调用系统服务。此次漏洞的代码可追溯到 2013 年，因此所有包含该模块的版本都受影响；OpenWrt 25.12.7 是首个修复该问题的服务版本。

**「影响」** 使用带 uhttpd-mod-ubus 的 OpenWrt 构建且网页界面可被局域网内他人访问的用户应升级到 25.12.7；仍运行 24.10 的设备不会获得专门修复，需要迁移到受支持版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[OpenWrt Wiki] OpenWrt 25.12.7 - Service Release - 21 ...</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Aurora Silicon 测试版为 M1–M6 Mac 带来 Linux 支持](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 发布了测试版，为搭载 Apple Silicon 的 Mac 提供 Linux 支持，覆盖 M1 至 M6 芯片。该项目基于 Omarchy，社区评论者报告在 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac Mini 上已可日常使用，但仍有待完善之处，例如 M3 机型的游戏表现尚不理想。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Aurora Silicon 是一个为 Apple Silicon Mac 提供原生 Linux 支持的项目，其工作包括构建多个 Linux 发行版的安装器，并适配内核与驱动，使 Mac 的显示屏、扬声器和 Wi-Fi 可用。据 AppleInsider 报道，该项目于 12 月 22 日发布公开测试版，覆盖从 M1 到 M6 的多数 Apple Silicon Mac。

**「对用户的影响」** 对于希望在不放弃 Apple 硬件的前提下使用 Linux 的用户，这一测试版提供了新的选择；但评论者指出 M6 上的体验并非毫无波折，显示和 GPU 相关问题仍在快速修复中，M3 机型的游戏性能也尚未达到理想水平。

**「社区讨论」** 有评论者表示已在 M1、M4 和 M5 机型上运行数月，认为速度、电池续航和深度睡眠均表现良好，已可日常使用；另一位 M6 Mac Mini 用户则称初期并不轻松，但修复速度很快。也有评论者对项目以 Omarchy 为基础表示保留，并认为 Asahi Linux 在 ARM Linux 硬件支持方面做了开创性工作，但对其不允许 LLM 代码的立场可能影响后续发展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**标签**: `#linux`, `#apple silicon`, `#arm`, `#open source`, `#hardware support`

---

<a id="item-tech-news-3"></a>
### [Mistral 推出 Discovery 科学合作计划并发布 nano 模型](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出 Discovery 计划，通过 CNRS、INRIA、多所大学、CERN、ASML 和 Samsung 等合作伙伴，将前沿 AI 模型提供给科研机构与产业伙伴，并让这些机构最难的问题反馈到 Mistral 的研究中。公告同时包含一个新的小型“nano”模型发布，但现有材料未给出该模型的参数规模、基准成绩或开放权重许可等具体技术细节。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 此前已与 CERN 签署意向声明，计划建立长期战略合作，共同开发面向科学发现的基础模型。此次 Discovery 项目在此基础上扩展为面向 CNRS、INRIA、CERN、ASML 和 Samsung 等机构的科研合作计划，并同时发布了一款小型 nano 模型。

**「影响」** 对科研机构和产业伙伴而言，该计划提供了接入 Mistral 前沿模型的合作渠道，但公告未说明模型访问方式、使用条件或数据共享安排，相关机构在评估参与前仍需确认这些条款。

**「社区讨论」** 有评论者表示正在测试新的 nano 模型，并将其与 Qwen 3.8 Flash Next 对比，认为 Mistral 的价值在于提供美中两大阵营之外的开放权重替代选项；也有人称 nano 在相对小的规模下表现出色，并期待更大的 Mistral 5 模型。另有评论者指出 Discovery 计划与 OpenAI 的 Voyager 计划相似，认为主要差别可能在于公众信任，实际效果尚待观察。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>

</ul>
</details>

**标签**: `#Mistral`, `#AI for science`, `#frontier models`, `#open weights`, `#research partnerships`

---

<a id="item-tech-news-4"></a>
### [MiniMax 与四家国产 EDA 企业合作，M4 完成百万门级设计流程](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与四家国产 EDA 企业达成战略合作：与华大九天研发芯片设计智能体，与概伦电子、鸿芯微纳分别推进模拟和数字芯片设计，与芯和半导体探索封装方案。MiniMax 同时称，M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。该结果尚未流片签核，且由厂商自行披露，方法学与验证深度细节有限。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA 工具覆盖从 RTL 到版图的设计流程，而流片签核是芯片设计交付前的关键验证环节。MiniMax 此次称 M4 已调用七款国产 EDA 工具完成百万门级加速器设计并通过 FPGA 验证，但尚未流片签核，因此该结果仍属厂商自述的阶段性验证。

**「影响与限制」** 对关注 AI 辅助芯片设计的团队而言，这一案例展示了用大模型串联多款国产 EDA 工具、覆盖 RTL 到版图流程的可行性，但缺少流片签核意味着时序、功耗与可制造性等关键指标尚未得到硅验证，不能据此判断该流程可直接用于量产设计。

**标签**: `#AI for EDA`, `#chip design`, `#LLM agents`, `#semiconductor`, `#China tech`

---

<a id="item-tech-news-5"></a>
### [堪萨斯州因 AI 网络攻击宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，临时放宽失业金补报期限，以应对迫使失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄。攻击已得到控制，但系统全面恢复时间尚未确定；行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 堪萨斯州劳工部在发现网络攻击后已将失业保险系统下线，州长凯利随后于 12 月 21 日宣布灾难紧急状态并签署行政令，允许劳工部接收因系统中断而延误的失业金申请。州政府表示，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的个人信息可能已被访问。

**「影响」** 在 2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领过堪萨斯州失业金的人，其社会安全号码和银行账户信息可能已外泄，需留意相关账户的异常活动。由于系统恢复时间未定，行政令临时放宽了补报期限，受影响申领者应关注州劳工部后续通知。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www2.ljworld.com/news/state-government/2026/dec/21/personal-information-was-accessed-in-cyberattack-on-kansas-unemployment-website-officials-say/">Personal information was accessed in cyberattack on Kansas ...</a></li>
<li><a href="https://kansaspublicradio.org/statehouse-news/2026-12-21/gov-kelly-declares-state-of-emergency-in-response-to-kansas-unemployment-system-cyberattack">Gov. Kelly declares state of emergency in response to Kansas ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI`, `#government systems`, `#data breach`, `#incident response`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis 估算内蒙古数据中心承诺容量 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约 25GW；全区已交付和在建容量各约 4GW，预计在运容量将在 2026 年至 2028 年间增至三倍。报告认为，当地发电充足，但电力输送是扩张的主要瓶颈，预计 2027 年供电偏紧；在建专用电力设施按规划可支撑 7.6GW 负载，仍不足以满足全部承诺容量。上述数字来自二手转述，缺少方法细节，且承诺容量与实际交付差距较大，需谨慎看待。

telegram · zaihuapd · 12月22日 13:43

**「背景」** SemiAnalysis 的估算来自其自建的中国数据中心模型，该模型以自下而上的方式统计内蒙古的承诺容量，并称这一数字高于此前任何公开报道。报告同时指出，当地廉价电力、寒冷气候和靠近北京的优势吸引了超大规模云厂商，但变电站拥堵和土地配额正在限制园区接入与建设速度。

**「影响」** 对计划在内蒙古部署算力的运营商而言，承诺容量与实际交付之间的差距意味着项目落地节奏可能受制于园区供电接入，而非发电能力；报告提示 2027 年供电偏紧，相关方需提前评估电力接入时间表。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter ...</a></li>
<li><a href="https://www.unite.ai/semianalysis-estimates-inner-mongolias-34-gw-data-center-pipeline/">SemiAnalysis Estimates Inner Mongolia’s 34 GW Data Center ...</a></li>
<li><a href="https://news.lavx.hu/article/inner-mongolia-s-datacenter-market-reaches-34-gw-as-power-links-tighten">Inner Mongolia&#x27;s datacenter market reaches 34 GW as power ...</a></li>

</ul>
</details>

**标签**: `#数据中心`, `#AI 基础设施`, `#电力供应`, `#中国科技`, `#行业分析`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场押注死亡与战争](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》，禁止 Kalshi、Polymarket 等受美国商品期货交易委员会（CFTC）监管的预测市场提供涉及死亡、恐怖主义、暗杀、战争和美军行动的押注合约。

telegram · zaihuapd · 12月22日 10:32

**「背景」** 美国商品期货交易委员会（CFTC）此前已可叫停违背公共利益的押注合约，但需逐案判断；新法将恐怖主义、暗杀、战争和美军行动相关合约直接列为禁止范围。

**「影响」** 受美国商品期货交易委员会（CFTC）监管的预测市场平台将不能再提供死亡、恐怖主义、暗杀、战争和美军行动相关合约，Kalshi、Polymarket 等平台的这部分业务将直接受限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>

</ul>
</details>

**标签**: `#regulation`, `#prediction markets`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [标普将英伟达长期信用评级下调至 AA-，展望负面](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

标普全球评级 12 月 22 日将英伟达长期发行人信用评级从 AA 下调一档至 AA-，展望为负面，理由是内部控制存在重大缺陷、高管监督不足以及持续进行的调查；英伟达股价当日收跌 4.6%。

telegram · zaihuapd · 12月23日 01:43

**「背景」** 标普表示，英伟达的业务和财务基本面依然强劲，但潜在的出口管制违规及相关调查带来信用下行风险；若调查结果显示公司声誉或业务前景严重受损，评级可能再次下调。

**标签**: `#credit ratings`, `#Nvidia`, `#export controls`, `#corporate governance`, `#semiconductors`

---