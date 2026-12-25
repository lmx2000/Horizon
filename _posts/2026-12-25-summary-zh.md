---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> 从 25 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](#item-tech-news-2) ⭐️ 8.0/10
3. [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](#item-tech-news-3) ⭐️ 7.0/10
4. [为头文件辩护：显式接口声明与实现分离](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh 跑通 AMD RDNA3 自定义 Metal 驱动](#item-tech-news-5) ⭐️ 7.0/10
6. [腾讯混元开源 Hy4.1 flash：220B MoE，电脑操作能力提升](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO，扩张依赖地方国资后转向京东纾困](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [上游 anacron 被植入后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表报告称，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。评论者指出，Debian 稳定版（trixie 为 2.3-43）不受影响，但 Ubuntu 26.10 和 Kali Linux 已发布受影响版本。该报告目前是邮件列表披露，尚无完整技术分析。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是用于在系统未持续运行时补执行定时任务的工具，常随桌面和笔记本环境安装。oss-security 的审计报告称，上游 anacron 自 2025 年 12 月起被植入后门，影响 2.3-46 至 2.3-53 版本；评论者指出 Debian 稳定版 trixie 仅含 2.3-43，而 Ubuntu 26.10 和 Kali Linux 曾发布受影响版本。

**「影响与排查」** 评论者称，Ubuntu 26.10 桌面版默认安装 anacron，27.04 每日构建和 Debian testing 的 live 镜像也包含该软件包，因此这些环境的用户需要检查版本。一位评论者表示，后门从 /tmp 读取载荷，且 anacron 运行后会在文件中添加邮件头，使文件大小从 4096 字节增至约 4300 字节，因此按 4096 字节搜索可能漏检；其建议用 grep 搜索特定 Message-ID 字符串来排查残留文件。

**「社区讨论」** 评论者质疑这一改动为何能被合并：有人指出，对一个老旧稳定的软件包做出巨大且无实际价值的改动，可能只是被草率放行。另有评论者不解，攻击者为何将后门限制为本地提权，并推测其可能已具备向 /tmp 写入文件的能力。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#backdoor`, `#linux-packaging`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [研究人员披露基于 TLS 漏洞的零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员公开了一条针对 iOS 的完整零点击 AirDrop 攻击链：以 TLS 漏洞为入口，串联 PDF 查看器漏洞与沙箱逃逸，使攻击者无需用户交互即可完成利用。该研究为单一研究文章，未提供独立验证或受影响版本信息。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 该研究将攻击链描述为五个阶段：TLS 缺陷使攻击者设备能够冒充手机所有者，AirDrop 因此接受并打开 PDF，随后依次利用 PDF 查看器漏洞、沙箱逃逸和内核漏洞。此前已有研究者因向 Apple 报告后进展停滞而公开 iOS 沙箱逃逸零日漏洞，但当前材料未说明本次披露的漏洞是否已向 Apple 报告。

**「影响与缓解」** 评论指出，开启 Lockdown Mode 后设备不会自动接收文件，而是先询问用户，可阻断零点击路径；但伪造身份仍然有效，请求可能伪装成来自用户自己的设备或联系人，因此仍需谨慎处理接收提示。

**「社区讨论」** 有评论质疑 iOS 为何反复出现 PDF 查看器类漏洞，并认为该组件应被沙箱隔离；另有评论强调 AirDrop 漏洞与 PDF 漏洞的组合“极其致命”。还有评论关注研究人员是否已向 Apple 披露包括沙箱逃逸在内的三个关键漏洞，以及是否在等待被国家行为体利用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple... - MacRumors</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit-chain`

---

<a id="item-tech-news-3"></a>
### [荷兰法院下令 Meta 停止在荷兰销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰一家法院已下令 Meta 停止在荷兰销售其智能眼镜。据社区评论引述的判决理由，法院认为，当一群人日常佩戴 Meta 眼镜时，旁观者将不得不自行判断眼前看似普通的眼镜是否其实是 Meta 眼镜，并检查能否辨认出 LED 指示灯，以确认自己是否正在被拍摄。该报道未提供完整判决文本，因此禁令的具体范围、生效条件及 Meta 是否上诉尚不明确。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「背景」** 荷兰法院此次裁定针对的是 Meta 智能眼镜在荷兰的销售，而非此前已有的产品发布或功能更新。相关报道称，法院以隐私担忧为由下令立即停止销售，但现有材料未提供完整判决书，因此具体法律依据和适用范围仍不明确。

**「影响」** 对荷兰消费者而言，该命令意味着 Meta 智能眼镜的销售渠道可能中断；对可穿戴摄像头厂商而言，判决把旁观者识别拍摄设备的负担作为限制销售的理由，可能影响其他带摄像头的消费级硬件在荷兰的合规评估。由于判决细节未公开，实际执行方式和适用范围仍需以法院文件为准。

**「社区讨论」** 评论者围绕判决理由展开争论：有人赞同法院关注旁观者难以分辨普通眼镜与 Meta 眼镜的问题，也有人质疑为何商店监控和口袋里的手机摄像头不受同等限制。另有评论指出，荷兰刑法第 139a–b 条和第 441b 条已禁止秘密拍摄陌生人或录制音频，未经同意发布相关内容还会产生民事责任，因此争议焦点在于现有法律如何适用于可穿戴设备。

<details><summary>参考链接</summary>
<ul>
<li>Dutch court bans sales of Meta glasses in the Netherlands over privacy concerns</li>
<li>Dutch court bans sales of Meta glasses in the Netherlands, citing privacy concerns - ABC News</li>
<li>Sale of Meta smart glasses banned in Netherlands</li>

</ul>
</details>

**标签**: `#smart glasses`, `#privacy regulation`, `#surveillance`, `#Meta`, `#wearable AI`

---

<a id="item-tech-news-4"></a>
### [为头文件辩护：显式接口声明与实现分离](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html) ⭐️ 7.0/10

这篇 2025 年 1 月发布的文章主张借鉴头文件式的显式接口声明，把公共 API 与实现细节分开，并用 C++ 示例说明私有成员被迫出现在类声明中会泄露实现细节。作者在评论中表示，文章发表近两年来他已开发出一个工具，可为每个 Rust crate 生成对应的 foo.hdr.rs 头文件，并称这些想法在实践中达到了预期效果。

hackernews · faresahmed · 12月24日 18:33 · [社区讨论](https://news.ycombinator.com/item?id=51041097)

**「背景」** C/C++ 的头文件通常包含函数原型等声明，供其他翻译单元包含，但头文件本身并不强制只放接口，也可以放入任意内容。Java 的 interface 和 Rust 的 trait 提供了语言层面的抽象接口机制，因此评论者认为作者想要的效果已有现成方案。

**「影响」** 对 C++ 开发者而言，私有成员变量和函数必须写在类体中，而公共类的类体通常进入头文件，这既暴露实现细节，也会增加编译依赖；评论者指出这是头文件方案尚未解决的问题。

**「社区讨论」** 有评论者认为 Java 的 interface 和 Rust 的 trait 已经实现了作者的目标，并指出头文件的实际含义与作者的理解不同；另有评论者提到 Ada 的 spec 文件同样满足模块化和不暴露实现细节的要求。作者本人回应称，他已用 Rust 工具为每个 crate 生成头文件，并认为效果符合预期。

**标签**: `#C++`, `#Rust`, `#API design`, `#software architecture`, `#programming languages`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh 跑通 AMD RDNA3 自定义 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 记录了他让一台基于 Arm 的 Hackintosh 运行起来的过程，其中使用了为 AMD RDNA3 GPU 编写的自定义 Metal 驱动。由于 Metal 并未向 GPU 驱动作者公开规范，这项工作属于非平凡的工程尝试，实际受众也较窄。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Apple 自 M1 起转向自研 Arm 芯片，并逐步放弃 Intel Mac 支持，传统 Hackintosh 依赖的 x86 路线因此收窄。Jeff Geerling 此次在配备 PCIe 插槽的 System76 Thelio Astra（Ampere Altra Max CPU）上启动 macOS 27，并为其编写了原生 Arm Metal 驱动，使 AMD RDNA3 独立显卡可用；评论者指出 Metal 并未向驱动作者公开规范，并提议用 metal2vulkan 的一致性测试套件验证该驱动。

**「社区讨论」** 评论者 steelbrain 指出 Metal 相当复杂且没有面向驱动作者的规范，并提出可用其 metal2vulkan 项目中的一致性测试套件来验证该驱动。另有评论者表示，原以为 Apple 转向自研 Arm 芯片并放弃 Intel 支持后 Hackintosh 会终结，看到仍有可行路径感到意外，但也认为成本可能更高。

<details><summary>参考链接</summary>
<ul>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>
<li>Arm Hackintosh boots macOS 27 on 128-core Ampere CPU with AMD Metal driver | MLQ.ai</li>

</ul>
</details>

**标签**: `#hackintosh`, `#Metal`, `#GPU drivers`, `#Arm`, `#AMD RDNA3`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash：220B MoE，电脑操作能力提升](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

12 月 24 日，腾讯 Hy 团队发布并开源 Hy4.1 flash，主打办公、前端开发与电脑操作能力。该模型为混合专家架构，总参数 2200 亿、每个 token 仅激活 120 亿，支持图文输入和 100 万 token 上下文。官方称其在 OSWorld 2.1 上的任务成功率为 74.9%，较 Hy4 flash 提升 6.8 个百分点，定价与 Hy4 flash 持平；旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。上述数据来自腾讯单方公布，目前仅有单一基准结果，尚无第三方复现。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是腾讯混元 Hy4 flash 的迭代版本。据 Hugging Face 上的 Hy4 flash 模型卡，前代同样采用 220B 总参数（含 64B Engram 参数）、每 token 激活 12B 的 MoE 架构，原生支持图文输入和 1M token 上下文；此次 Hy4.1 flash 沿用这一规格，并报告 OSWorld 2.1 任务成功率较前代提升 6.8 个百分点。

**「对使用者的影响」** 对需要长上下文图文输入和电脑操作代理的开发者而言，Hy4.1 flash 以与上一代相同的价格提供开源权重，可直接在 Hugging Face 获取并自行部署或微调。不过 74.9% 的 OSWorld 2.1 成绩是厂商自报的单一基准，实际任务表现仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source models`, `#LLM release`, `#mixture-of-experts`, `#computer-use agents`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO，扩张依赖地方国资后转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

路透社援引约 20 名知情人士及内部消息称，追觅已搁置原定 2027 年的赴港 IPO 计划，此前一轮估值约 700 亿元。报道称，其旗下 Sky Factory 关联的 29 只基金中有 23 只获地方政府参投，累计承诺出资 142 亿元，投向 80 余家初创企业。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 报道称，追觅的扩张高度依赖地方国资，前员工称公司把政府资金视为“替代性收入来源”；今年 6 月地方基金审批收紧后，其融资受阻并遭遇追债，随后关停卫星、造车与航空业务，内部软件显示员工四个月内从约 2.3 万人减至 1.3 万人，最终转向京东纾困。

**标签**: `#Dreame`, `#local government financing`, `#IPO`, `#corporate restructuring`, `#China tech`

---