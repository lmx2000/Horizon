---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 31 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [glibc 26 年旧漏洞可无密码获取本地 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：默认配置下可远程触发 Linux 内核内存破坏](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](#item-tech-news-3) ⭐️ 8.0/10
4. [vLLM-Omni 推出 Cloud TPU 后端，支持图像与视频生成](#item-tech-news-4) ⭐️ 7.0/10
5. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年旧漏洞可无密码获取本地 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一份技术披露报告称，glibc 中存在一个已存在 26 年的本地权限提升漏洞，攻击者可通过有缺陷的特权环境变量与字符集处理，在本地无密码获取 root 权限。披露涉及环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集名称接受可编程替换规则、未知选项被忽略以及 NUL 分隔字符串在 UTF-7 编码下长度计算不一致等环节。所给材料未提供利用代码，也未说明受影响版本、修复补丁或实际验证结果。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被编号为 CVE-2026-136270，涉及 glibc 对特权环境变量和字符集名称的处理：字符集名称可携带可编程替换规则，未知选项被忽略，而 UTF-7 编码会把 NUL 变成 \`+AA\`，从而改变 \`strlen\` 等函数计算的长度。据 Wakefield 的研究页面，作者在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现了该问题，并协助 glibc 修复；报道称 Ubuntu 和 Debian 已有修复，但多数系统仍可能受影响。

**「影响与关注点」** 由于 glibc 是广泛部署的核心库，该漏洞若被确认，会影响依赖其特权环境变量与字符集解析的本地提权防护；在补丁状态未明前，管理员应关注发行版的安全公告并限制不可信本地用户对相关特权程序的访问。

**「社区讨论」** 有评论者将问题归因于多层不必要的字符串操作，包括环境变量黑名单遗漏、字符集规则可编程以及 NUL 与 UTF-7 编码导致的长度不一致。另有读者指出文章未附 exploit.py，因此无法自行验证漏洞是否在具体系统上生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security`, `#privilege-escalation`, `#linux`, `#string-handling`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：默认配置下可远程触发 Linux 内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 邮件列表披露了一个名为 ConfusedTCP 的 Linux 内核远程内存破坏漏洞，据称在默认配置下即可触发，并附带了 iptables 临时缓解命令。该披露未给出受影响内核版本、触发条件或利用细节，因此目前无法判断具体影响范围。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该披露将漏洞编号为 CVE-2026-157840，并称其位于 Linux IP/TCP 协议栈中，可让远程未认证攻击者触发越界读取，并将读到的值用作内核指针进行递增操作。

**「影响与缓解」** 该漏洞在默认配置下可被远程触发，运行受影响内核且同时暴露 IPv4 与 IPv6 的主机需要尽快评估风险。披露附带了 iptables 临时缓解规则，但社区指出邮件列表归档中的命令因被误识别为邮箱地址而损坏，实际部署时应使用修正后的完整规则。

**「社区讨论」** 有评论者指出邮件列表归档中的 iptables 命令因部分内容被识别为邮箱地址而损坏，并给出了修正后的完整命令；另有评论者质疑此类漏洞为何常在补丁发布后才公开，并指出并非所有版本都受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://berryheberg.com/blog/linux-confusedtcp-kernel-flaw-cve-2026-157840">ConfusedTCP: a Linux kernel flaw lets attackers crash a ...</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型也未被触及。谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「事件背景」** 谷歌在 12 月 24 日至 25 日发现其托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用与员工凭据相关的漏洞获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队随后阻断了攻击者对测试环境的访问，并表示没有迹象显示模型被篡改、存在内部人员参与，或客户、用户及训练数据遭到未授权访问，未发布的下一代模型也未受影响。

**「对受影响方的影响」** 谷歌称此次入侵涉及员工凭据，攻击者获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本，但未发现模型被篡改，客户、用户及训练数据也未遭未授权访问。由于这两款模型已广泛提供，且谷歌表示未发布的下一代模型未被触及，目前没有证据表明现有用户需要采取额外措施；不过谷歌正配合执法部门调查，并称针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

**「社区讨论」** 有评论者认为谷歌安全团队过往记录良好，此次未涉及用户数据泄露是相对积极的一面，但专有模型代码流失仍是重大损失，并质疑在零信任和安全密钥等措施下为何仍会发生此类入侵。另有评论者指出，谷歌的表述在“获取两款广泛提供模型的代码副本”与“未发现攻击者访问其他模型”之间存在歧义，推测被窃取的可能是推理引擎等组件而非模型权重；也有人讨论谷歌主动公开此事的原因，以及前沿实验室与开放权重模型之间的信任争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google’s Gemini AI ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>

</ul>
</details>

**标签**: `#security`, `#AI`, `#Google`, `#data-exfiltration`, `#open-weights`

---

<a id="item-tech-news-4"></a>
### [vLLM-Omni 推出 Cloud TPU 后端，支持图像与视频生成](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 7.0/10

Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，为 vLLM-Omni 的图像和视频生成服务栈增加 Cloud TPU 后端。该版本让 vLLM-Omni 的流水线和调度器无需修改模型代码即可在 TPU v7x（Ironwood）上运行，首批支持 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族，并通过 Pallas 注意力内核、可选编译和单主机最多 8 台 TPU v7x 设备的并行执行加速推理。插件要求 Python 3.12，需与 vllm-torchtpu 同版本安装，可通过 pip 或 Docker Hub 镜像获取。

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，而该后端建立在 2026 年 10 月发布的 vllm-torchtpu 之上。插件作为 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 提供的 TPU 平台层之上，安装后会被自动检测。

**「影响」** 在 TPU 上部署生成式图像和视频模型的团队现在可以复用 vLLM-Omni 的 OpenAI 兼容 API 服务器，但需注意当前仅支持单主机最多 8 台设备，多主机服务尚未支持，且 LTX-2 的 torch.compile 仍在路线图中。TPU 会在每个新分辨率、帧数或步数下首次请求时编译模型，因此测量延迟前应先发送一次预热请求。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion models`, `#inference serving`, `#open source`

---

<a id="item-tech-news-5"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld，可根据提示词或图片生成可实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。该模型支持分别控制视角、物体运动和事件，可用键鼠或文字指挥角色、拖动物体指定轨迹，并同步生成声音；团队还称其可用于训练机器人、提高真机任务成功率。上述成绩均为团队自报，预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指能根据提示词或图像预测并生成可交互场景的生成式模型，物理预测、长时程模拟和相机控制是衡量其能力的常见公开基准。字节跳动 Seed 团队此次发布的 SeedWorld 1.0 Preview 即针对这些方向，团队称其在五项公开基准上超过此前最佳结果，但相关成绩为自报，预览版目前仅向受邀企业开放。

**「影响」** 对希望试用该模型的企业和机器人研究者而言，当前只能通过受邀预览或候补名单获取，且五项基准成绩尚无独立复现，实际可用性仍需验证。

<details><summary>参考链接</summary>
<ul>
<li>Seed News - ByteDance Seed Team</li>
<li>ByteDance&#x27;s SeedWorld Builds 4D Scenes and Bullet Time Shots | tech360tv</li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance`, `#benchmarks`, `#robotics`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划是“十五五”时期（2026—2030 年）城市基础设施建设的国家级部署，共提出 9 项发展指标，部署 5 个重点任务、7 个重大工程和 6 方面保障措施，涉及综合交通与停车设施、供水供热、无障碍适老化设施，以及燃气、排水防涝和道路桥梁等领域的安全韧性建设。

**标签**: `#China policy`, `#Infrastructure`, `#Urban development`, `#Construction`, `#15th Five-Year Plan`

---