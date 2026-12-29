---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 28 items, 9 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy registry breached; verify collections since December 7](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 ships large fix batch and drops SSH-layer compression](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s First AI Law Draft Submitted for Initial NPC Review](#item-tech-news-3) ⭐️ 8.0/10
4. [Linux man-pages project loses maintainer over funding](#item-tech-news-4) ⭐️ 7.0/10
5. [Morris Worm source code recovered and released after 38 years](#item-tech-news-5) ⭐️ 7.0/10
6. [vLLM-Omni adds day-0 support for 482B MAGI-2 diffusion model](#item-tech-news-6) ⭐️ 7.0/10
7. [vime v0.4.0 adds multi-node async rollout and online speculative decoding](#item-tech-news-7) ⭐️ 7.0/10
8. [Critical Cacti flaw allows unauthenticated admin creation under some nginx setups](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [2026 Markets: AI Rally, Iran War Oil Shock and Fed Rate Hikes](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy registry breached; verify collections since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible&\#x27;s official Galaxy registry suffered a breach, and organizations that downloaded collections from it since December 7 — directly or through a mirror or cache — are being advised to verify their integrity. The supplied material gives no technical root-cause analysis, so the scope of the compromise and the specific artifacts affected remain unclear.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry from which users download Ansible collections and roles. According to Lava&\#x27;s report, the attacker exploited a zero-day vulnerability to compromise Galaxy&\#x27;s production infrastructure on December 26, 2026, with the intrusion dated to December 7; Lava reported it to Red Hat the same day, and Galaxy has been offline since.

**「Impact」** Teams that pulled Ansible collections from Galaxy, a mirror, or a cache on or after December 7 should treat those artifacts as potentially untrusted and check them against known-good integrity data before further use. One commenter noted that a previously shared method for listing installed collections and roles with their versions, paths, sources, and install dates is no longer available, and reposted the guidance on the Ansible forum.

**「Community discussion」** Commenters framed the incident as part of a broader supply-chain risk, with one arguing that package manager repositories are currently the highest-risk targets and another saying the breach prompted them to move self-hosted services behind a VPN. A separate thread of discussion speculated that AI-assisted attacks are making previously adequate protections easier to circumvent, though no evidence for that claim was offered in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#open-source`, `#security-incident`, `#devops`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 ships large fix batch and drops SSH-layer compression](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 is a release that, according to its notes, contains an unprecedented number of bug fixes, some with security impact; the project says more changes were committed in the 2.5 months since 10.6 than in all of 2025. The release also represents the project&\#x27;s initial response to growing uncertainty about classical cryptography, particularly finite-field and elliptic-curve cryptography in 256-bit prime fields, and it drops compression at the SSH layer. The supplied excerpt is partial and does not detail the specific fixes or the full cryptographic plan.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH 10.7 is the project&\#x27;s initial response to uncertainty about classical finite-field and elliptic-curve cryptography, and it also begins moving away from compression at the SSH layer. The release notes indicate that a future release will disable finite-field Diffie-Hellman in the client and elliptic-curve Diffie-Hellman below 384 bits in the server, while compression support is planned for removal over time.

**「Impact」** Operators running OpenSSH should review the 10.7 notes for the security-impacting fixes and for the removal of SSH-layer compression, which changes what can be negotiated on the wire. The cryptographic changes are described as an initial response rather than a completed migration, so existing key and algorithm choices still need attention.

**「Community discussion」** Commenters welcomed dropping compression at the SSH layer, with one arguing it was a separation-of-concerns problem long before its cryptographic implications. Others pointed to post-quantum OpenSSH packaging efforts, including an Ubuntu 24.04 preview PPA with an openssh-pq package at 10.6p2, and asked whether a return to ECDSA revives nonce-reuse concerns and what operational guidance, such as VM entropy sources, should follow.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">www.openssh.org</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#cryptography`, `#security`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First AI Law Draft Submitted for Initial NPC Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first draft AI law, the Artificial Intelligence Law of the People&\#x27;s Republic of China \(Draft\), was submitted on December 28 for initial review at the 26th session of the 14th NPC Standing Committee. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional room for sector-specific applications. It calls for coordinating development and security, establishing an AI coordination mechanism, building a full-lifecycle safety risk prevention system, and creating tiered, classified governance with a dynamically adaptive regulatory system. The draft also specifies legal liability for failing to meet safety obligations or causing safety risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** The submission marks the first time a national-level AI law has entered legislative review in China, moving AI governance from earlier policy and administrative measures toward a formal statutory framework. The draft&\#x27;s emphasis on tiered classification and dynamic supervision reflects a governance approach that adjusts requirements by risk level rather than applying uniform rules.

**「Impact」** If enacted, the law would impose statutory safety obligations across the AI lifecycle on developers and deployers, with liability for failures that cause risks or serious consequences. The draft&\#x27;s provision for sector-specific institutional space means industry application rules may still be set separately, so companies should track both the national framework and forthcoming sectoral measures.

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#technology industry`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages project loses maintainer over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is no longer maintained because of a lack of funding, according to a mailing-list announcement discussed on Hacker News. The project has long supplied the manual pages documenting Linux system calls, library interfaces, and related behavior. The announcement does not specify a successor maintainer or a timeline for resuming maintenance.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The Linux man-pages project documents the system calls, library functions, and other interfaces of the Linux user-space environment. Community discussion notes that Michael Kerrisk maintained the project from 2004 to 2021 before handing it over, and that the current maintainer has now stopped work on it.

**「Impact」** Developers and distributions that rely on man-pages for authoritative interface documentation now face a project with no active maintainer, so corrections and updates to documented behavior may go unaddressed unless another party takes over.

**「Community discussion」** Commenters framed the loss as part of a broader funding problem for technical writing, with one arguing that documentation roles have been hit hard by layoffs and AI adoption. Others described the project&\#x27;s history under Michael Kerrisk from 2004 to 2021 and reported that LLM-generated documentation still required substantial human guidance to be accurate and well organized.

**Tags**: `#linux`, `#open-source`, `#documentation`, `#maintenance`, `#funding`

---

<a id="item-tech-news-5"></a>
### [Morris Worm source code recovered and released after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere IPS blog post recounts how its author tracked down and publicly released the original source code of the Morris Worm, 38 years after the 1988 incident. The investigation began by compiling a list of more than 30 people involved in the original analysis and writing to all of them, and the recovered code is now available in a public Internet Archive release. The account is an archival recovery rather than a new technical development, and commenters flag gaps in its provenance reporting.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm was a self-replicating program that spread across VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX in November 1988. The new account describes a search for the worm&\#x27;s original source code, contacting more than 30 people involved in the 1988 analysis and releasing the recovered material publicly.

**「Community discussion」** Commenters questioned the investigation&\#x27;s scope, noting that Robert Morris, the worm&\#x27;s namesake, is conspicuously absent from the list of people contacted, and one asked whether the author had filed FOIA requests with any three-letter agencies. Others pressed on provenance, asking who held the archives the code came from and why the author says he is &quot;not authorized&quot; to identify them.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#security`, `#malware`, `#computer history`, `#archival research`, `#open source`

---

<a id="item-tech-news-6"></a>
### [vLLM-Omni adds day-0 support for 482B MAGI-2 diffusion model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 7.0/10

vLLM-Omni now supports Sand.ai&\#x27;s MAGI-2, a 482B-parameter diffusion transformer that generates video and stereo audio together. In a single-run test on eight B300s using the same ten-second café prompt, switching FlashInfer&\#x27;s routed experts from BF16 to NVFP4 cut peak GPU memory by 84.01 GiB, from 173.42 to 89.41 GiB, while generation time moved from 113.36 to 111.58 seconds. The authors caution that each configuration was timed once, so the 1.78-second difference should not be treated as a repeatable speedup, and they did not score audio quality or lip sync.

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2 uses a multi-head latent mixture-of-experts design in its middle 36 layers: each of 16 routing heads selects eight experts from its own bank of 256, so a token activates 128 of a layer&\#x27;s 4,096 routed experts. vLLM-Omni shards experts by routing head across eight GPUs, using all-to-all exchanges to send activations before expert selection and return results after reduction. The reported benchmark compared native BF16, FlashInfer BF16, FlashInfer MXFP8, and FlashInfer NVFP4 routed-expert configurations while keeping attention, shared experts, and other branches at their original precision.

**「Impact」** The NVFP4 result shows that quantizing only the routed experts can substantially reduce peak memory for a 482B-parameter diffusion model, but the reported RGB mean absolute error rose from 1.44 for FlashInfer BF16 to 7.23 for NVFP4 against native BF16 frames. Users evaluating the tradeoff should note that the measurements come from one timed request per configuration, exclude loading and encoding, and do not assess audio quality or lip sync.

**Tags**: `#inference`, `#diffusion models`, `#MoE`, `#quantization`, `#vLLM`

---

<a id="item-tech-news-7"></a>
### [vime v0.4.0 adds multi-node async rollout and online speculative decoding](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

vime v0.4.0 extends fully asynchronous RL rollout to multiple nodes, adds online training for DSpark and EAGLE3 draft models, and introduces sparse delta weight synchronization plus train-rollout consistency tooling and improved fault tolerance. The release also adds native Ascend NPU support and continued AMD ROCm improvements. In the vLLM team&\#x27;s benchmarks, DSpark cut mean rollout time from 93.1 s to 46.0 s \(2.02×\) and full step time from 178.3 s to 147.0 s \(1.21×\) on Qwen3-30B-A3B, while distributed async rollout reduced rollout time per step by 15.15% and raised end-to-end throughput by 19.22% on 2×16 NPUs. These are vendor-reported results from the release post, and the source content is truncated.

rss · vLLM Blog · Dec 29, 00:00

**「Background」** In asynchronous RL training, rollout generation and policy training overlap, so rollout engines must pick up updated policy weights without restarting and without discarding in-flight generation. vime&\#x27;s earlier fully asynchronous rollout ran on a single worker, which the release says can become a scheduling bottleneck as the inference cluster grows.

**「Impact」** Teams running disaggregated RL training can cut weight-sync traffic: on Qwen3-30B-A3B, sparse NCCL reduced the average payload per update by 99.33% \(56.87 GiB to 0.38 GiB\) and synchronization time by 60.2% \(31.63 s to 12.58 s\) across the three updates after the initial sync. Sparse sync currently uses unpacked transfers, and the release says packing multiple sparse updates could reduce communication overhead further.

**Tags**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#distributed training`, `#hardware acceleration`

---

<a id="item-tech-news-8"></a>
### [Critical Cacti flaw allows unauthenticated admin creation under some nginx setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical \(9.8\) vulnerability that lets an attacker create a permanent administrator account without logging in, but only when nginx passes requests to PHP-FPM without first checking whether the requested file exists. The advisory, tracked as GHSA-qpc4-4j9q-wc9g, lists no fixed release and no CVE identifier, and proof-of-concept code is public; researchers reproduced the flaw in a lab and identified three configurations that block it. No exploitation in the wild has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** The flaw depends on how nginx hands requests to PHP-FPM: when nginx does not first verify that the requested PHP file exists, a crafted request path can reach a different script than the one named. In this case, an unauthenticated visitor can reach user\_admin.php through a path such as logout.php, according to the advisory tracked as GHSA-qpc4-4j9q-wc9g.

**「Impact and mitigations」** Operators running affected Cacti versions should restrict access to the application, add a file-existence check to the PHP location in nginx, or set cgi.fix\_pathinfo=0, and should review administrator accounts and SNMP strings for unauthorized changes.

<details><summary>References</summary>
<ul>
<li>Cacti 1.2.31 and develop: a stranger without a login creates an administrator account (nginx without a file check) · Advisory · Cacti/cacti · GitHub</li>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Markets: AI Rally, Iran War Oil Shock and Fed Rate Hikes](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

The S&amp;P 500 rallied more than 20% from its March lows to a record close of 7,818.93 on Oct. 6, 2026, before sliding into a correction in November, according to CNBC&\#x27;s year-in-review. The Federal Reserve raised its benchmark rate twice, in September and December, to a range of 4.00% to 4.25%, its first hikes since 2023.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The year&\#x27;s swings came as the Iran war that began in late February cut shipping traffic through the Strait of Hormuz by nearly 96% by Dec. 20, pushing U.S. gasoline to $3.98 a gallon by late March from $2.98 in late February, while AI spending and valuations drew scrutiny.

**「Impact」** Higher rates and energy costs fed through to households and investors: gasoline was still $3.35 a gallon on Christmas Eve, 50 cents above a year earlier, and bitcoin fell more than 45% from Jan. 2 through Dec. 24, nearly three times gold&\#x27;s decline.

**Tags**: `#S&amp;P 500`, `#AI capex`, `#oil and energy`, `#Federal Reserve`, `#bitcoin`

---