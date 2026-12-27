---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> 从 24 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [生物学为何难以套用算力扩展的“苦涩教训”](#item-tech-news-1) ⭐️ 7.0/10
2. [Proxmox VE 容器控制台漏洞可致宿主机 root 提权](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客借美国 AI 工具窃取逾 1,400 名受害者文件](#item-tech-news-3) ⭐️ 7.0/10
4. [GitHub 出现纯 Rust 重写的独立微信客户端](#item-tech-news-4) ⭐️ 7.0/10
5. [黑客借 AI 攻击支付机构结算账户，企业被盗划数百万元](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [生物学为何难以套用算力扩展的“苦涩教训”](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

一篇发表于 Substack 的评论文章认为，生物学并不遵循“通用方法（搜索与学习）长期总能胜过手工领域知识”的算力扩展逻辑。作者给出的理由是：生物系统缺乏类似 API 的清晰边界，数据稀疏、噪声大且时间上被抹平，因此单纯堆算力难以解决问题。该文属于观点分析而非新的技术结果，但在 Hacker News 上引发了约 320 条评论的技术讨论。

hackernews · JohnHammersley · 12月26日 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**「背景」** 该文所回应的“苦涩教训”出自 Rich Sutton 2019 年的文章，其核心论点是：从 70 年 AI 研究中得出的最大教训是，利用计算能力的通用方法（搜索与学习）最终最为有效，而依赖人工领域知识的方法在长期会趋于停滞。作者据此提出，生物学系统缺乏类似 API 的清晰边界，且数据稀疏、噪声大、在时间上被抹平，因此未必遵循这一规律。

**「社区讨论」** 一位自称在合成生物学领域工作五年的评论者认同作者观点，指出 DNA 是物理分子、RNA 有时充当酶、蛋白质功能受多种因素影响，因此计算机领域习以为常的简化与标准化在生物学中难以成立。一位时间生物学背景的评论者补充说，多数研究默认只取单一时间点，对昼夜循环中持续变化的系统而言，单点数据里的“噪声”往往包含有意义的相位与时间结构信息。另有评论者引用认知神经科学家 Michael J. Tarr 关于自然系统归纳偏置的新论文，认为当前 AI 依赖规模与试错、从零学习进化早已解决的问题；也有人援引 Gary Marcus 的观点，认为近期 AI 的实际进展多来自神经符号系统，如为 LLM 提供确定性过程校验与纠偏的智能体框架。

<details><summary>参考链接</summary>
<ul>
<li>2/3/22, 9:31 PM | The Bitter Lesson</li>
<li>The Bitter Lesson</li>
<li>The Bitter Lesson</li>

</ul>
</details>

**标签**: `#AI scaling`, `#computational biology`, `#scientific computing`, `#inductive bias`, `#data quality`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE 容器控制台漏洞可致宿主机 root 提权](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE 的容器控制台（VNC/SPICE）路径存在权限提升漏洞：已登录 Proxmox 宿主机、且对某个容器拥有读取控制台权限的用户，可以借此在宿主机上以 root 身份执行命令。该问题被描述为并非容器逃逸，影响范围限于具备上述控制台权限的账户。

hackernews · acossta · 12月26日 17:35 · [社区讨论](https://news.ycombinator.com/item?id=51063954)

**「背景」** 该漏洞编号为 CVE-2026-157312，影响 Proxmox VE 的 spiceterm 组件 3.4.3 之前的版本；外部资料显示，受影响环境包括 Proxmox VE 9.3 及更早版本。问题出在容器控制台路径上：拥有容器控制台（VNC/SPICE）权限的 Proxmox 主机登录用户，可借此在主机上以 root 身份执行命令。

**「影响与应对」** 受影响的是已登录宿主机并持有容器控制台读取权限的用户，因此管理员应审查哪些账户被授予了 VNC/SPICE 控制台权限，并限制这类权限的授予范围。

**「社区讨论」** 有评论者认为，对多数 Proxmox 部署而言这属于“非事件”，因为需要宿主机登录和容器控制台权限，受影响用户只占很小一部分；也有人借此讨论 LXC 容器与 microVM 的隔离取舍，并指出容器沙箱本身风险较高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE - 2026 - 157312 : Console Flaw Lets... - StepSecurity</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/">CVE - 2026 - 157312 | Proxmox VE &lt;= 9.3: hypervisor... | John Jean</a></li>

</ul>
</details>

**标签**: `#security`, `#virtualization`, `#proxmox`, `#containers`, `#privilege-escalation`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客借美国 AI 工具窃取逾 1,400 名受害者文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

《华尔街日报》调查报道称，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器中存有从超过 1,400 名受害者处窃取的文件。报道指出，在今年 10 月币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。黑客的 Claude 聊天标题显示其试图窃取密码和键盘输入，常见手法是以虚假视频通话偷录受害者，再诱导对方“更新”应用以植入恶意软件、盗取加密货币，并用录像诱骗下一名目标。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 《华尔街日报》的调查称，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有窃自超过 1,400 名受害者的文件，并盗取逾 4 亿美元加密货币。报道还称，在 10 月币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">Anadolu Ajansı: North Korean hackers use US AI tools to steal over...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI misuse`, `#cryptocurrency`, `#North Korea`, `#social engineering`

---

<a id="item-tech-news-4"></a>
### [GitHub 出现纯 Rust 重写的独立微信客户端](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

GitHub 项目 thisnick/agent-wechat 声称以纯 Rust 从零复刻微信原生协议栈，并支持对官方 Linux 加密数据库进行原地读写，不依赖官方客户端、DLL Hook 或 RPA。项目宣称覆盖 1:1 与群组音视频通话、SILK 语音、视频号、朋友圈、收藏笔记、转账红包、公众号和小程序，并以统一 Rust 实现提供跨平台桌面端、CLI、HTTP/SSE/WebSocket API 及 AI Agent 插件。上述功能范围、75 万行代码和不到 11 个月近乎单人借助 AI 完成等说法均来自项目方自述，尚无独立验证。

telegram · zaihuapd · 12月26日 14:33

**「背景」** 该项目在 GitHub 上以 thisnick/agent-wechat 发布，其文档称可在不运行微信官方客户端的情况下，在服务器上使用微信账号，通过命令行读取聊天、发送消息和文件，或基于 HTTP API 构建集成，并面向 AI Agent 场景。项目还提供 wechat-profile、wechat-calls、wechat-media、wechat-platform 等工具，以及可嵌入自有 Rust 二进制的 wechat-hub。

**「潜在影响」** 若项目所述能力属实，开发者可在不依赖官方客户端和 Hook 的情况下，通过 CLI 或 HTTP/SSE/WebSocket API 接入微信协议功能，并直接读写官方 Linux 加密数据库；但这类实现涉及协议逆向与加密数据访问，使用者需自行评估账号安全、数据完整性和合规风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent - wechat | agent - wechat</a></li>
<li><a href="https://thisnick.me/projects/agent-wechat/">Agent WeChat — Nick</a></li>

</ul>
</details>

**标签**: `#rust`, `#reverse-engineering`, `#wechat`, `#open-source`, `#protocol-implementation`

---

<a id="item-tech-news-5"></a>
### [黑客借 AI 攻击支付机构结算账户，企业被盗划数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

据财新 12 月 26 日报道，多位支付行业人士称，50 多家第三方支付机构银企直连业务端口的结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。报道称，攻击路径指向企业内部系统：黑客利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后向银行下发划款指令。两位人士证实，一家出现资金损失的企业所用银企直连接口服务由上海某第三方支付机构的代理商（即第四方机构）提供。财新称，这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统潮中，首个中国内地案例。

telegram · zaihuapd · 12月26日 15:08

**「背景」** 银企直连是银行与企业系统之间的直连通道，企业可通过 ERP、OA 等内部系统向银行下发划款指令，因此企业侧系统的安全性直接关系到结算账户资金。财新报道称，此次攻击正是利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后再向银行下发划款指令；报道还提到，一家出现资金损失的企业所用银企直连接口服务由上海某第三方支付机构的代理商提供。

**「影响与关注点」** 使用银企直连接口的企业需要重点排查 ERP、OA 等内部系统的漏洞与代码完整性，因为攻击者是在企业侧修改代码后向银行下发划款指令，而非直接攻破银行接口。报道还显示，通过第四方代理商接入银企直连的企业同样可能成为目标，相关企业应核实其接口服务商的防护与对账机制。

**标签**: `#security`, `#AI-assisted attacks`, `#payments infrastructure`, `#vulnerability exploitation`, `#China`

---