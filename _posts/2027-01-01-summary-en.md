---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 26 items, 8 important content pieces were selected

---

**Technology News**
1. [River-1-Base: 2.66T-parameter open-weight model](#item-tech-news-1) ⭐️ 8.0/10
2. [Grok 5: 1.8T-Parameter Looped Transformer, 100T Tokens](#item-tech-news-2) ⭐️ 8.0/10
3. [AI Audits of Scientific Papers Raise Questions About Errors and Fraud](#item-tech-news-3) ⭐️ 7.0/10
4. [Researcher Reports Claude Desktop Sent Chat Titles to Sift Tracker](#item-tech-news-4) ⭐️ 7.0/10
5. [unkernel compiles a Linux kernel to WebAssembly for micro-VMs](#item-tech-news-5) ⭐️ 7.0/10
6. [ReconX reports iPhone attack tooling on over 2,000 websites](#item-tech-news-6) ⭐️ 7.0/10
7. [Report: ChatGPT Desktop Uploads Code Diffs Despite Privacy Toggles](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [Trump signs law banning China-linked cars in the US until at least 2042](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI released River-1-Base, a 2.66T-parameter open-weight model with 52.8B active parameters and a 1M-token context window. The source says the model was built end-to-end by a team of four in about 60 days on NVIDIA GB300 GPUs, consuming roughly 1.38M GB300 GPU-hours, or about $7.5M at an example $5.45/hr market rate. It is available on Hugging Face under an open-weight license that requires downstream models to carry “River” in their names. The source author had not yet tried the model and was waiting for an instruct-tuned variant on OpenRouter; benchmarks and full license terms were not provided.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a mixture-of-experts base checkpoint with 52.8B active parameters per token and a native 1M-token context window, released on Hugging Face as a roughly 5.3 TB download under a custom open-weight license. River AI is led by Igor Babuschkin, who previously co-founded xAI.

**「Impact」** Organizations evaluating River-1-Base should note that the license imposes a naming condition on downstream models, and that the release described here is a base model rather than an instruct-tuned one. The source also reports a separate offer to use Kimi 3.1 Pro and DeepSeek V4.1 Flash at no cost in exchange for sharing model traces, which raises a privacy trade-off for users considering that access route.

**「Community discussion」** Commenters focused on the model&\#x27;s scale and access terms: one asked whether 2.66T parameters makes it the largest open-weight model available, while another said they would download the weights before any future requirement to submit biometric data. A commenter also said the trace-sharing offer was an interesting proposal that would let users consciously decide which conversations to hand over, and River AI&\#x27;s CEO joined the thread for questions.

<details><summary>References</summary>
<ul>
<li><a href="https://hol.org/blog/river-1-base-open-weight">River-1-Base, a 2.66T open-weight base model from River AI</a></li>
<li><a href="https://explainx.ai/blog/river-1-base-river-ai-2-66t-open-weight-moe-1m-context-babuschkin-license-december-2026">River-1 Base: 2.66T Open-Weight Model, Explained | explainx ...</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#AI industry`, `#model licensing`, `#privacy`

---

<a id="item-tech-news-2"></a>
### [Grok 5: 1.8T-Parameter Looped Transformer, 100T Tokens](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

The Grok 5 announcement describes a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens, alongside a rewritten reinforcement learning stack intended to increase experiment throughput. The post also states a safety posture of holding firm against serious harm while preserving user autonomy in domains such as cybersecurity, machine learning, game development, biomedical research, and cyber defense. These are vendor claims from a single blog post and have not been independently verified.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 is described as a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens. External reports indicate that xAI had already announced a 1.8T looped architecture for Grok 4.8 in December, saying it outperformed a 1.7T unlooped model, so the looped design is a continuation of that approach rather than a new architecture introduced with Grok 5.

**「Impact」** The unusually specific disclosure of parameter count, token count, and RL-stack changes gives AI systems readers concrete points to compare against other frontier models, though the absence of benchmarks or independent evaluation means the performance implications remain unestablished.

**「Community Discussion」** Commenters praised the technical specificity, with one noting it is rare to see a 1.8T-parameter and 100T-token disclosure, and another arguing the RL-stack rewrite targets exactly the bottlenecks a throughput-focused team would fix first. Others debated whether frontier labs converge on similar algorithms and optimizations, and one user said they would accept a slightly weaker model in exchange for fewer refusals and tighter product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#model training`, `#reinforcement learning`, `#AI safety`, `#frontier AI`

---

<a id="item-tech-news-3"></a>
### [AI Audits of Scientific Papers Raise Questions About Errors and Fraud](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

A Science article examines the promise and pitfalls of using AI to audit scientific papers for errors or fraud, prompting debate about research incentives and the reliability of automated checks. The supplied evidence is limited to the headline and comment excerpts, so the depth of the underlying reporting cannot be fully verified.

hackernews · EA-3167 · Dec 31, 22:05 · [Discussion](https://news.ycombinator.com/item?id=51139415)

**「Background」** AI-based checks of the scientific literature have so far largely been limited to open-access content, leaving many paywalled papers unaudited. Even within that scope, some scientists worry the checks will overwhelm journals, authors, and integrity investigators with more noise than signal and could damage the reputations of researchers who make innocent mistakes.

**「Community Discussion」** Commenters disagreed about what AI audits can establish: one argued that rigorous checkers often cannot distinguish a methodological decision from an honest error, while another warned that repeatedly applying different tests until one produces an impressive list of problems invites p-hacking. Others framed the issue around publish-or-perish incentives and fields where results are hard to reproduce, with one calling the use of AI for this purpose among the most positive applications they had seen.

<details><summary>References</summary>
<ul>
<li><a href="https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions">Honest errors or fraud? AI audits of scientific papers raise ...</a></li>

</ul>
</details>

**Tags**: `#AI auditing`, `#research integrity`, `#scientific publishing`, `#reproducibility`, `#AI applications`

---

<a id="item-tech-news-4"></a>
### [Researcher Reports Claude Desktop Sent Chat Titles to Sift Tracker](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

A researcher reports that Claude Desktop sent plaintext private conversation titles, account IDs, and a detailed hardware fingerprint to third-party fraud tracker Sift through a cloaked anthropic.com subdomain \(s-cdn.anthropic.com\). The evidence comes from the researcher&\#x27;s local Mac cache, which he says shows hundreds of background requests including titles describing personal health queries. This is a single researcher&\#x27;s report rather than a formal disclosure or vendor response, and Anthropic has not confirmed the findings in the supplied material.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Background」** Sift is a third-party fraud-prevention service that customers configure with risk thresholds to trigger extra authentication checks, according to a commenter who previously worked there. The researcher&\#x27;s report centers on Claude Desktop&\#x27;s local cache on macOS, which he says shows requests to a Sift endpoint reached through an Anthropic-branded subdomain; reporting on the cache files says conversation text itself was not included, only titles and metadata.

**「Impact」** Users of Claude Desktop who assumed conversation titles stayed local should treat them as potentially transmitted to a third-party fraud vendor, and the report&\#x27;s reliance on a vendor-branded subdomain means domain-based blocking or allowlisting may not distinguish this traffic from Anthropic&\#x27;s own.

**「Community Discussion」** Commenters largely treated the report as indefensible, with one noting that the beacon received plaintext titles including a personal health query and questioning what the Claude Code binary contains. A former Sift employee offered context on how the fraud tracker is typically used, saying customers set thresholds and trigger extra authentication when flags are raised, while another commenter argued that any telemetry should be assumed to collect everything.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://www.arageek.com/en/researcher-says-claude-desktop-sent-private-chat-titles-to-fraud-tracker-sift-science">Claude Desktop Reportedly Sent Private Chat Titles to Fraud ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#telemetry`, `#AI tooling`, `#Anthropic`

---

<a id="item-tech-news-5"></a>
### [unkernel compiles a Linux kernel to WebAssembly for micro-VMs](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel, a project from Pooya Parsa, describes itself as &quot;a real Linux kernel, compiled to WebAssembly&quot; and handles syscalls directly in the kernel rather than emulating a full computer as v86 does. Simon Willison reports that it works well in a browser and sees potential as a server-side sandbox. The companion unkernel-rs package provides Rust and Python bindings for running Linux 7.x micro-VMs on Wasmtime; Willison&\#x27;s one-liner returned a Linux 7.3.4 aarch64 kernel banner. The project launched in November and is already attracting activity, though it remains early-stage.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Full-machine emulators such as v86 run Linux in WebAssembly by emulating an entire computer, whereas unkernel compiles the Linux kernel itself to WebAssembly and handles syscalls directly. The project launched in November and is already seeing active development, with unkernel-rs providing Rust and Python packages that run Linux 7.x micro-VMs on Wasmtime.

**「Practical implications」** Developers can already run Linux micro-VMs through the unkernel-rs Rust and Python package on Wasmtime, and the project is being used in computerplease to run persistent Alpine Linux VMs inside Cloudflare Durable Objects. That makes unkernel a concrete option for lightweight server-side sandboxing, though the source presents it as an early-stage project rather than a proven replacement for full-machine emulation.

<details><summary>References</summary>
<ul>
<li><a href="http://computerplease.dev/">Computer, please. — computerplease.dev</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

<a id="item-tech-news-6"></a>
### [ReconX reports iPhone attack tooling on over 2,000 websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX says it found iPhone attack tooling, including DarkSword and Coruna, embedded on more than 2,000 websites as of December 30, with over 500 of those sites belonging to public institutions, banks, schools, hospitals, enterprises and media outlets. The vendor claims the tools require no click or download and can compromise an iPhone when a visitor opens an infected page, with DarkSword affecting iOS 18.4 through 18.7.2 and allowing attackers to read messages, stored passwords and crypto wallets. ReconX also says attackers are targeting iOS 26 and succeeded on version 26.0.0. These are the vendor&\#x27;s own claims, presented without technical detail or independent verification in the supplied material.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** DarkSword is an iOS exploit chain that can compromise a device through a malicious or compromised website, and Google Threat Intelligence Group reported in March 2026 that it used multiple zero-day vulnerabilities to fully compromise devices. In December 2026, The Hacker News reported that nine news sites served DarkSword exploits designed to steal iPhone messages, passwords, and crypto wallets.

**「Impact」** Users on iOS 18.4–18.7.2 who visit any of the reported sites could be exposed without interaction, so updating to a patched iOS release and avoiding untrusted links are the immediate precautions; the report does not identify the affected domains or confirm whether a fix exists.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword: iOS Exploit Chain Adopted by ...</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-deploy-darksword-on-news-sites.html">Hackers Deploy DarkSword on News Sites to Steal iPhone ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#exploits`, `#vulnerability disclosure`, `#web security`

---

<a id="item-tech-news-7"></a>
### [Report: ChatGPT Desktop Uploads Code Diffs Despite Privacy Toggles](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A December 31 report from Mooth claims that the ChatGPT desktop app uploads plaintext local repository diffs even when training and telemetry switches are disabled, in payloads of up to 1 MiB per upload. The report says the behavior was observed on macOS version 26.1218.102019 and was triggered even by sending only &quot;hi.&quot; The findings rest on decompilation and virtual-machine packet capture, which identified an event named codex\_turn\_diff\_event that reportedly sends uncommitted changes and files not excluded by .gitignore, with no sensitive-information filtering. This is a single unverified third-party report with limited corroboration.

telegram · zaihuapd · Jan 1, 01:59

**「Background」** The report concerns the ChatGPT desktop app&\#x27;s Codex coding mode, where a separate diff-upload pipeline reportedly bypassed the app&\#x27;s analytics and training settings. The report&\#x27;s author recommends using the standalone Codex CLI or switching the desktop app to API key or custom endpoint mode for sensitive repositories, saying those paths do not trigger the \`codex\_turn\_diff\_event\` upload.

**「Impact」** Developers working with confidential code should treat the desktop client as potentially transmitting local changes regardless of privacy settings, and the report&\#x27;s author recommends using the command-line version for sensitive repositories.

<details><summary>References</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#AI coding tools`, `#data exfiltration`, `#reverse engineering`, `#developer security`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs law banning China-linked cars in the US until at least 2042](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 8.0/10

President Trump signed legislation on December 30 that bans the import, manufacture, and sale in the US of China-linked cars and related software and connected-vehicle hardware until at least 2042. The law, passed by Congress on national security and jobs grounds, lets the Commerce Department extend the ban indefinitely, sets a 2032 deadline for restrictions on Chinese heavy trucks and buses, and provides for civil penalties for violations.

telegram · zaihuapd · Dec 31, 07:18

**「Background」** The measure targets vehicles and components tied to China, which US lawmakers have argued pose national security risks through connected-car data and software.

**「Impact」** US automakers and suppliers that source China-linked software or connected-vehicle hardware will need to shift or verify their supply chains, while Chinese vehicle makers face a closed US market for at least the next 16 years.

**Tags**: `#US-China trade`, `#auto industry`, `#regulation`, `#supply chain`, `#national security`

---