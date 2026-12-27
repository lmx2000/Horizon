---
layout: default
title: "Horizon Summary: 2026-12-27 (EN)"
date: 2026-12-27
lang: en
---

> From 24 items, 5 important content pieces were selected

---

**Technology News**
1. [Essay argues biology resists compute-scaling &quot;bitter lesson&quot;](#item-tech-news-1) ⭐️ 7.0/10
2. [Proxmox VE console flaw allows host root escalation](#item-tech-news-2) ⭐️ 7.0/10
3. [WSJ: North Korean Hackers Used US AI Tools to Steal Files From 1,400+ Victims](#item-tech-news-3) ⭐️ 7.0/10
4. [GitHub project claims pure-Rust WeChat client with native protocol](#item-tech-news-4) ⭐️ 7.0/10
5. [AI-Assisted Hackers Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Essay argues biology resists compute-scaling &quot;bitter lesson&quot;](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

An essay published on Aaron Feller&\#x27;s Substack argues that biology does not follow the compute-scaling &quot;bitter lesson,&quot; because biological systems lack API-like boundaries and yield sparse, noisy, temporally smeared data. The piece is an opinion and analysis rather than a new technical result, and it prompted a substantial Hacker News discussion.

hackernews · JohnHammersley · Dec 26, 14:51 · [Discussion](https://news.ycombinator.com/item?id=51061657)

**「Background」** The essay responds to Rich Sutton&\#x27;s 2019 &quot;The Bitter Lesson,&quot; which argued that general methods leveraging computation—search and learning—ultimately outperform approaches built on hand-engineered domain knowledge. Commenters also pointed to a December 2026 paper by Carnegie Mellon&\#x27;s Michael J. Tarr on inductive biases in natural systems, which argues that contemporary AI learns from scratch solutions that evolution has already encoded.

**「Community discussion」** A commenter with five years in synthetic biology agreed with the author, citing the absence of &quot;API&quot; boundaries in biology and the context-dependence of molecules and enzymes. A chronobiologist argued that most studies collect single time points or data spread across the day, smearing meaningful phase and temporal structure into apparent noise. Another commenter pointed to a recent paper on inductive biases in natural systems, while a fourth suggested that much recent practical AI progress comes from neurosymbolic systems and agentic harnesses that add deterministic guardrails rather than from scaling alone.

<details><summary>References</summary>
<ul>
<li>Inductive Biases in Natural Systems</li>
<li>2/3/22, 9:31 PM | The Bitter Lesson</li>

</ul>
</details>

**Tags**: `#AI scaling`, `#computational biology`, `#scientific computing`, `#inductive bias`, `#data quality`

---

<a id="item-tech-news-2"></a>
### [Proxmox VE console flaw allows host root escalation](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

A vulnerability in Proxmox VE&\#x27;s container console path lets users who already have console access permissions on a container run commands as root on the host, according to the StepSecurity report. The flaw affects the VNC/SPICE console handling rather than the container boundary itself, so it is not a full container escape. No affected version numbers, patch details, or exploitation evidence are available in the supplied material.

hackernews · acossta · Dec 26, 17:35 · [Discussion](https://news.ycombinator.com/item?id=51063954)

**「Background」** The flaw, tracked as CVE-2026-157312, involves Proxmox VE&\#x27;s spiceterm console component, which runs as root on the host and is reachable from a container&\#x27;s terminal. External advisories describe the issue as affecting spiceterm before version 3.4.3, with a CVSS score of 9.9, and report that it was reproduced on Proxmox VE 9.3 \(pve-manager 9.3.1, pve-container 6.1.29, vncterm 1.9.2, spiceterm 3.4.2\).

**「Impact」** The exposure is limited to Proxmox VE deployments that grant console access permissions on containers to users who should not hold host-level privileges; administrators should review those permissions and apply the vendor fix once available.

**「Community discussion」** Commenters debated whether LXC containers should be replaced by microVMs for full Linux environments, with one arguing microVMs offer a smaller attack surface and another noting LXC is mostly seen in homelabs and testing. A Proxmox user summarized the bug as host root escalation for users with read-console permissions on a container, not a container escape, and judged most deployments unaffected.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE - 2026 - 157312 : Console Flaw Lets... - StepSecurity</a></li>
<li><a href="https://brandefense.io/knowledge-hub/vulnerabilities/cve-2026-157312/">CVE - 2026 - 157312 : Proxmox Console RCE, Fix Status</a></li>
<li><a href="https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/">CVE - 2026 - 157312 | Proxmox VE &lt;= 9.3: hypervisor... | John Jean</a></li>

</ul>
</details>

**Tags**: `#security`, `#virtualization`, `#proxmox`, `#containers`, `#privilege-escalation`

---

<a id="item-tech-news-3"></a>
### [WSJ: North Korean Hackers Used US AI Tools to Steal Files From 1,400+ Victims](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

A Wall Street Journal investigation reports that North Korean hackers used American AI tools to develop malware and that a related server held files stolen from more than 1,400 victims. Before the October theft of $6 billion from Binance, the group had compromised the computers of at least five Binance employees, including two executives, according to the report. The hackers&\#x27; Claude chat titles indicate attempts to steal passwords and keyboard input, and their common tactics included fake video calls to record victims, luring them into &quot;updating&quot; an app to install malware, and using the recordings to deceive the next target. The item does not corroborate the Binance loss figure independently.

telegram · zaihuapd · Dec 26, 05:56

**「Background」** The Wall Street Journal investigation links the campaign to North Korean hackers who used US AI tools to develop malware and social-engineering lures. The reported activity predates the October Binance theft, with at least five Binance employees, including two executives, said to have been compromised beforehand.

**「Impact」** The reported use of AI chat tools to plan credential theft and social-engineering lures means organizations should treat AI-assisted phishing and fake update prompts as a realistic attack path, particularly for employees with access to cryptocurrency assets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aa.com.tr/en/asia-pacific/north-korean-hackers-use-us-ai-tools-to-steal-over-400m-in-crypto-report/4171981">Anadolu Ajansı: North Korean hackers use US AI tools to steal over...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI misuse`, `#cryptocurrency`, `#North Korea`, `#social engineering`

---

<a id="item-tech-news-4"></a>
### [GitHub project claims pure-Rust WeChat client with native protocol](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

A GitHub project called agent-wechat claims to be a complete, standalone WeChat client written in pure Rust, reimplementing WeChat&\#x27;s native protocol stack from scratch and adding in-place read/write access to the official Linux encrypted database. The project says it avoids the official client, DLL hooks, and RPA, and spans 1:1 and group audio/video calls, SILK voice, Channels, Moments, favorites, transfers and red packets, official accounts, and mini-programs. It is presented as a unified Rust codebase with native desktop, CLI, HTTP/SSE/WebSocket API, and AI agent plugin forms, with no OpenSSL dependency and optional WASM compilation. These claims come from a single Telegram post and have not been independently verified; the headline figure of roughly 750,000 lines written in under 11 months, nearly solo with AI assistance, is also unverified and partly promotional.

telegram · zaihuapd · Dec 26, 14:33

**「Background」** The project&\#x27;s own documentation describes agent-wechat as a way to run a WeChat account on a server without the WeChat app, exposing chats, messages, files, and media through a CLI, an HTTP API, or an AI agent integration. Its repository lists separate components for official Linux profile I/O, call sessions, media utilities, and embedding the backend in another Rust binary.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent - wechat | agent - wechat</a></li>
<li><a href="https://thisnick.me/projects/agent-wechat/">Agent WeChat — Nick</a></li>

</ul>
</details>

**Tags**: `#rust`, `#reverse-engineering`, `#wechat`, `#open-source`, `#protocol-implementation`

---

<a id="item-tech-news-5"></a>
### [AI-Assisted Hackers Breach Settlement Accounts at 50+ Chinese Payment Firms](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 7.0/10

Caixin reported on December 26 that hackers used AI tools to breach settlement accounts on the bank-enterprise direct-connection \(银企直连\) business ports of more than 50 Chinese third-party payment institutions, with some corporate accounts losing millions of yuan. The most recent wave of attacks occurred on the night of December 24. According to payment industry sources, the attackers exploited vulnerabilities to enter corporate-side ERP and OA systems, modified system code, and then sent fraudulent transfer instructions to banks. Two sources confirmed that one company that suffered losses used a bank-enterprise direct-connection interface provided by an agent \(a fourth-party institution\) of a Shanghai third-party payment firm. Caixin described this as the first mainland China case in a wave of AI-assisted attacks on global financial systems since late September 2026. The account relies on unnamed industry sources and provides limited technical detail.

telegram · zaihuapd · Dec 26, 15:08

**「Background」** Bank-enterprise direct connection \(银企直连\) lets a company&\#x27;s own ERP or OA system send payment instructions straight to its bank, so a compromise of that internal system can reach settlement accounts without a human approver in the loop. Caixin&\#x27;s report says the attackers entered enterprise-side ERP and OA systems through vulnerabilities, modified system code, and then issued transfer instructions to the bank; one affected company&\#x27;s interface was provided by an agent \(a fourth-party institution\) of a Shanghai third-party payment provider.

**「Impact」** The reported attack path means organizations using bank-enterprise direct-connection settlement interfaces should treat their ERP and OA systems as part of the payment security perimeter, since compromise there can lead to fraudulent transfer instructions reaching banks. The involvement of a fourth-party agent also raises a due-diligence concern for firms relying on intermediary-provided interfaces.

**Tags**: `#security`, `#AI-assisted attacks`, `#payments infrastructure`, `#vulnerability exploitation`, `#China`

---