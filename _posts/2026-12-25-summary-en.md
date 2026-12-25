---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 25 items, 7 important content pieces were selected

---

**Technology News**
1. [Backdoor Reported in Upstream anacron 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [Zero-click AirDrop chain combines TLS bug, PDF exploit, sandbox escape](#item-tech-news-2) ⭐️ 8.0/10
3. [Dutch court orders Meta to halt smart glasses sales](#item-tech-news-3) ⭐️ 7.0/10
4. [An Ode to Header Files: Explicit Interface Declarations](#item-tech-news-4) ⭐️ 7.0/10
5. [Arm Hackintosh Runs with Custom Metal Driver for AMD RDNA3 GPUs](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent Hunyuan releases open-source Hy4.1 flash model](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame Shelves Hong Kong IPO After State Funding Tightens](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor Reported in Upstream anacron 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

An oss-security report describes a backdoor introduced into upstream anacron affecting versions 2.3-46 through 2.3-53. Commenters say Debian stable is unaffected because trixie ships only 2.3-43, but Ubuntu 26.10 and Kali Linux did ship the affected package. The report is a mailing-list disclosure rather than a full technical writeup, and the comments raise open questions about the payload&\#x27;s purpose and how the change was merged.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** Anacron is a cron-like scheduler that runs periodic jobs on systems that are not continuously powered on, such as desktops and laptops. The oss-security report says the backdoor affects upstream versions 2.3-46 through 2.3-53, a range newer than the anacron package in Debian stable, though commenters report that Ubuntu 26.10 and Kali shipped affected builds.

**「Impact」** Debian users on stable releases are unaffected, while Ubuntu 26.10 and Kali users should check their installed anacron version. One commenter reports that the payload reads a file from /tmp and that anacron&\#x27;s mail headers can push the file past the 4096-byte size the backdoor looks for, so a simple size-based search may miss it.

**「Community Discussion」** Commenters questioned why a large change to an old, stable package was merged at all, with one asking whether it was rubber-stamped. Others debated the target of the backdoor, noting that the payload requires an attacker to be able to write files to /tmp and that the result appears to be local privilege escalation.

<details><summary>References</summary>
<ul>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Google Security have reported on a backdoor in the anacron package in Debian, which would execute a file as root.</li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#backdoor`, `#linux-packaging`, `#vulnerability`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Zero-click AirDrop chain combines TLS bug, PDF exploit, sandbox escape](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security researchers have published a write-up describing a full zero-click AirDrop attack chain on iOS that starts with a TLS bug, then chains a PDF viewer exploit and a sandbox escape. The post is a single research disclosure rather than a vendor-confirmed advisory, and the supplied material does not specify affected iOS versions, CVE identifiers, or whether the bugs were reported to Apple. The researchers also state that they are holding three critical iOS exploits, including a sandbox escape, and note that Lockdown Mode blocks automatic file acceptance but does not prevent the forged-identity aspect of the AirDrop request.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Background」** The research post describes a five-stage chain in which a TLS flaw lets an attacker impersonate the phone&\#x27;s owner so AirDrop accepts and opens a PDF, followed by a PDF viewer exploit, a separate sandbox escape, and a kernel exploit. The write-up frames the TLS bug as the entry point that makes the later stages reachable without user interaction.

**「Impact」** Because the chain requires no user interaction, iOS users who accept AirDrop requests from unknown senders are exposed without a tap; enabling Lockdown Mode forces a confirmation prompt before a file is accepted, though the researchers say the forged sender identity still works. The write-up does not establish which iOS releases are affected, so users cannot yet determine patch status from this disclosure alone.

**「Community discussion」** Commenters focused on why iOS PDF viewers remain a recurring exploit target and questioned whether the researchers disclosed the three held exploits to Apple or are waiting for a nation-state buyer. One commenter argued the combination of the AirDrop and PDF bugs is especially dangerous, while another noted that PDF viewer vulnerabilities are not unique to iOS.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>

</ul>
</details>

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#TLS`, `#exploit-chain`

---

<a id="item-tech-news-3"></a>
### [Dutch court orders Meta to halt smart glasses sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its smart glasses in the Netherlands, according to a Reuters report. The ruling turns on covert recording and bystander consent, with the court reasoning that people will have to check whether ordinary-looking glasses are Meta glasses and whether an LED indicator shows they are being filmed. The supplied material is mostly comment excerpts rather than the full ruling, so the order&\#x27;s scope, duration, and any appeal are not established here.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The ruling follows a Dutch consumer lawsuit against Meta and eyewear maker Luxottica, the brand behind the Ray-Ban glasses that integrate Meta&\#x27;s technology, according to a commenter. The court&\#x27;s reasoning, as quoted in the discussion, centers on bystanders being unable to tell whether ordinary-looking glasses are recording them.

**「Impact」** The order affects Meta&\#x27;s ability to sell the glasses in one national market and gives other regulators a concrete precedent for treating wearable cameras as a consent problem rather than a general surveillance issue. Commenters note that Dutch criminal law already restricts secretly filming or recording strangers in public, so the ruling&\#x27;s practical effect may be to shift the burden onto the device maker rather than the wearer.

**「Community discussion」** Commenters broadly welcomed the ruling, with one quoting the court&\#x27;s reasoning that bystanders would be left to determine whether normal-looking glasses are Meta glasses and whether an LED light indicates recording. Others pushed back that phones, shirt-pocket cameras, and storefront CCTV already film in public, while one commenter argued that covert filming of strangers is already a criminal act under Dutch law \(Articles 139a–b and 441b\) and that the case was a missed opportunity because Luxottica, the eyewear brand behind the Ray-Ban integration, was also sued but is rarely named.

**Tags**: `#smart glasses`, `#privacy regulation`, `#surveillance`, `#Meta`, `#wearable AI`

---

<a id="item-tech-news-4"></a>
### [An Ode to Header Files: Explicit Interface Declarations](https://blog.reverberate.org/2025/01/27/an-ode-to-header-files.html) ⭐️ 7.0/10

A 2025 essay argues that header-file-style explicit interface declarations are a useful way to keep a public API separate from implementation details, illustrated with C++ examples. The author reports having since built a working Rust tool that generates a per-crate \`foo.hdr.rs\` file from each crate \`foo\`, and says the approach has worked as hoped in a large Rust project. Commenters push back that Java interfaces and Rust traits already serve this purpose, and that C/C++ headers are not inherently interface-only files.

hackernews · faresahmed · Dec 24, 18:33 · [Discussion](https://news.ycombinator.com/item?id=51041097)

**「Background」** In C and C++, headers are text files included at the top of a source file, conventionally holding function prototypes and type declarations so that callers can compile against an interface without seeing the implementation. The essay&\#x27;s proposal generalizes that convention into an explicit, language-agnostic interface declaration, and the author&\#x27;s follow-up describes applying it to Rust crates.

**「Impact」** For C++ users, the discussion highlights a concrete limitation the essay acknowledges: private member variables and functions must be declared in the class body, so they appear in the header for any public class, leaking implementation details and affecting compile times. Commenters also note that Ada&\#x27;s spec files already provide a comparable separation between package interface and implementation.

**「Community Discussion」** One commenter argues that Java interfaces and Rust traits already deliver what the author wants, and that headers are simply files inserted at the head of a C/C++ file rather than guaranteed interface declarations. Another points to Ada spec files as an existing design meeting the author&\#x27;s criteria of modularity and freedom from implementation details.

**Tags**: `#C++`, `#Rust`, `#API design`, `#software architecture`, `#programming languages`

---

<a id="item-tech-news-5"></a>
### [Arm Hackintosh Runs with Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling has documented an Arm-based Hackintosh running with a custom Metal driver for AMD RDNA3 GPUs. The write-up describes a non-trivial engineering effort, since Metal ships without public specifications for GPU driver authors. The work is niche and aimed at a narrow audience, and the source provides no performance measurements or details on which systems it supports.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** Metal is Apple&\#x27;s GPU API, and its lack of public driver specifications makes writing a third-party driver difficult, as commenters note. Geerling&\#x27;s write-up describes building a native Arm Metal driver for AMD GPUs to use discrete AMD hardware on macOS on Arm, now that he has a workstation with PCIe slots.

**「Community Discussion」** Commenters praised the effort and noted that Metal&\#x27;s lack of driver specifications makes the work difficult; steelbrain offered to have the driver run against an extensive conformance suite in the metal2vulkan project. Others said they had assumed the end of Intel Mac support and the shift to Apple&\#x27;s Arm chips would end Hackintosh development, and one commenter argued the opposite view that Apple&\#x27;s hardware is strong while its OS is the limitation.

<details><summary>References</summary>
<ul>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>

</ul>
</details>

**Tags**: `#hackintosh`, `#Metal`, `#GPU drivers`, `#Arm`, `#AMD RDNA3`

---

<a id="item-tech-news-6"></a>
### [Tencent Hunyuan releases open-source Hy4.1 flash model](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hy team released and open-sourced Hy4.1 flash on December 24, a mixture-of-experts model with 220 billion total parameters and 12 billion active per token. It accepts image-text input, supports a 1-million-token context, and is reported to achieve a 74.9% success rate on OSWorld 2.1, a 6.8-percentage-point gain over Hy4 flash, with pricing unchanged. The company also updated its flagship Hy4 to reduce overthinking and token use at the same price. The benchmark figure comes from the release announcement rather than an independent evaluation.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash is the successor to Tencent&\#x27;s Hy4 flash, which the company described as its most cost-effective Hy model, with 220B total parameters \(including 64B Engram parameters\), 12B active parameters per token, native text and image input, and a 1M-token context window. The new release keeps those headline specifications while reporting a 6.8-percentage-point gain on OSWorld 2.1, to 74.9%, and unchanged pricing.

**「Impact」** Developers targeting office automation, front-end work, and computer-use agents can evaluate the open-source weights and the unchanged pricing, but should treat the single reported OSWorld 2.1 result as a vendor claim until independently reproduced.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent-Hunyuan/Hy4.1-flash</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent/Hy4-flash · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source models`, `#LLM release`, `#mixture-of-experts`, `#computer-use agents`, `#benchmarks`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame Shelves Hong Kong IPO After State Funding Tightens](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters reports that Dreame has shelved a planned 2027 Hong Kong IPO, previously valued at about RMB 70 billion, after tighter local-government fund approvals cut off financing. The report, citing about 20 people familiar with the matter, says Dreame shut down its satellite, auto and aviation units, cut its workforce by roughly 10,000 to 13,000 in four months, and turned to JD.com for a rescue.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** According to Reuters, 23 of 29 funds linked to Dreame&\#x27;s Sky Factory had local-government backing, with cumulative pledges of RMB 14.2 billion invested in more than 80 startups; former employees said the company treated government money as an alternative revenue source.

**Tags**: `#Dreame`, `#local government financing`, `#IPO`, `#corporate restructuring`, `#China tech`

---