---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 25 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Freenet 发布 1.0：Rust 重写版与安装争议](#item-tech-news-1) ⭐️ 7.0/10
2. [《Grug Brained Developer》：以简单和显式对抗软件复杂度](#item-tech-news-2) ⭐️ 7.0/10
3. [作者分享自建 Ruby 编译器经历，社区讨论基准测试](#item-tech-news-3) ⭐️ 7.0/10
4. [日本数字厅系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Freenet 发布 1.0：Rust 重写版与安装争议](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 项目宣布发布 1.0 版本。据社区讨论，这一版本是 Rust 重写的新实现，与早期 Java 版 Freenet（后更名为 Hyphanet）同源但属于不同项目，后者由 Ian Clarke 主导。由于原始发布内容未提供，1.0 的具体功能、兼容性和可用性细节尚不明确。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 项目在 2023 年将原版 Freenet 更名为 Hyphanet，并把 Locutus 改名为 Freenet，由 Ian Clarke 主导将资源集中到新架构上。新版 Freenet 用 Rust 从零重写，定位为去中心化应用平台，而非旧版的文件共享网络。

**「社区讨论」** 有评论者认为，如果 Freenet 不能提供强匿名性，它相对于现有互联网就缺乏独特价值，并指出匿名性同时带来言论自由与有害内容两面。另有用户报告卸载体验不佳：执行 \`freenet service uninstall\` 并关闭 Mac 应用后服务仍在运行，最终需要手动删除 root 所有的符号链接，认为当前版本过于侵入。还有评论者指出，多数 WebAssembly 平台各自采用定制 ABI，使工具链难以自动支持宿主平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/history/">Freenet&#x27;s History</a></li>
<li><a href="https://freenet.org/about/people/ian-clarke/">Ian Clarke | Freenet</a></li>

</ul>
</details>

**标签**: `#decentralized networks`, `#privacy`, `#Rust`, `#open source`, `#peer-to-peer`

---

<a id="item-tech-news-2"></a>
### [《Grug Brained Developer》：以简单和显式对抗软件复杂度](https://grugbrain.dev/) ⭐️ 7.0/10

《The Grug Brained Developer》是一篇广受关注的软件工程随笔，主张用简单、显式的代码和朴素的工程判断来对抗复杂度。文章以“grug”这一原始人形象的口吻，给出“复杂度非常非常糟糕”等实用启发式，而非提出新的工具或技术方案。该文最初发表于 2022 年，此次在 Hacker News 上再次引发讨论。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 软件复杂度长期是工程实践中的核心议题：抽象层次、架构设计与代码可维护性之间的取舍，往往决定代码在作者离开后是否仍能被理解和修改。该文以通俗、夸张的原始人语言重述这些经验，因此常被推荐给刚入行的开发者阅读。

**「实际影响」** 对开发者而言，文章提供的是一组可操作的判断准则，例如在性能并非毫秒级敏感的场景下优先选择简单显式的实现，并考虑代码在五年后由他人维护的情形。它不涉及具体版本、兼容性或可测量的性能结果，价值在于帮助团队在抽象与复杂度之间做出取舍。

**「社区讨论」** 有评论者表示自己遵循“复杂度非常非常糟糕”和“表达式复杂度原则”，并建议初级开发者设想代码五年后由他人调试维护。也有评论提出不同看法：许多“意大利面条式”代码库恰恰是大量简单增量改动层层叠加的结果，问题可能在于抽象和架构不足，而非抽象过多。

**标签**: `#software engineering`, `#complexity`, `#programming practices`, `#developer culture`

---

<a id="item-tech-news-3"></a>
### [作者分享自建 Ruby 编译器经历，社区讨论基准测试](https://mpov.timmorgan.org/i-built-a-ruby-compiler-part-2/) ⭐️ 7.0/10

一位开发者撰文讲述自己构建 Ruby 编译器的过程，文章在 Hacker News 上引发关注。由于所给材料未包含原文内容，编译器的具体实现方式、性能数据与可用性均无法确认。

hackernews · azhenley · 12月25日 20:05 · [社区讨论](https://news.ycombinator.com/item?id=51053272)

**「背景」** TruffleRuby 是常被拿来比较的高性能 Ruby 实现，其项目文档称它在 yjit-bench 基准套件上是最快的 Ruby 实现，并建议在测量峰值性能时使用 JVM 配置。Crystal 则是语法受 Ruby 启发、但采用静态类型并在编译期检查类型的编译型语言，评论者将其视为精神上相关的项目。

**「社区讨论」** 有评论者希望看到与 TruffleRuby 的基准对比，并称其目前速度最快；另一位评论者指出，素数计数基准中的算法本身效率不高，因此表中耗时看起来有些反常，尽管该基准意在展示相对加速比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/truffleruby/truffleruby">GitHub - truffleruby/truffleruby: A high performance ...</a></li>
<li><a href="https://github.com/truffleruby/truffleruby/blob/master/doc/user/benchmarking.md">truffleruby/doc/user/benchmarking.md at master - GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Crystal_%28programming_language%29">Crystal ( programming language ) - Wikipedia</a></li>
<li><a href="https://www.sitepoint.com/a-quick-dive-into-the-crystal-programming-language/">A Quick Dive into the Crystal Programming Language — SitePoint</a></li>

</ul>
</details>

**标签**: `#ruby`, `#compilers`, `#benchmarking`, `#programming languages`, `#open source`

---

<a id="item-tech-news-4"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号和 1.1 万人的账户号码。该厅于 12 月 19 日检测到异常，并在当天停用了相关服务。目前尚未确认出现二次损害，服务争取在明年 1 月尽早恢复，上述数字也可能随调查进展而变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本数字厅运营的在线申请门户，供用户办理与 My Number 个人编号卡相关的电子申请，法人设立一站式服务也依托该门户。此次事件涉及这两个系统，数字厅称 12 月 19 日检测到异常并当天停用相关服务，目前尚未确认二次损害，服务争取明年 1 月尽早恢复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digital.go.jp/en/press/20261225_01">Online application Systems Using Mynaportal and the ...</a></li>
<li><a href="https://japannews.yomiuri.co.jp/news-services/jiji-press/20261225-365854/">Personal Data May Have Leaked from Mynaportal Website</a></li>

</ul>
</details>

**标签**: `#security incident`, `#data breach`, `#government systems`, `#Japan`, `#privacy`

---