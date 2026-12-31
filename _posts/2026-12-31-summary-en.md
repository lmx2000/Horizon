---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 29 items, 7 important content pieces were selected

---

**Technology News**
1. [Ladybird releases Windows alpha of its from-scratch browser engine](#item-tech-news-1) ⭐️ 8.0/10
2. [Five U.S. Agencies Urge Faster Post-Quantum Cryptography Migration](#item-tech-news-2) ⭐️ 8.0/10
3. [Beeping Busy Beaver variant exceeds 10↑↑↑3](#item-tech-news-3) ⭐️ 7.0/10
4. [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model, Claims 20-Hour Continuous Operation](#item-tech-news-4) ⭐️ 7.0/10
5. [Open-source UEFI tool unlocks disabled RTX 40-series GPU cores](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Fed Minutes Signal More Rate Hikes, Some Open to Bigger Moves](#item-finance-news-1) ⭐️ 9.0/10
2. [China&\#x27;s market regulator issues ten rules on food-delivery subsidies](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ladybird releases Windows alpha of its from-scratch browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, an independent browser engine written from scratch, has released an alpha build for Windows. The project positions itself as a non-Chromium rendering engine that can also be embedded in other applications. The release is an alpha, so it is not yet a stable or feature-complete browser.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source browser engine built from scratch by a nonprofit, with alpha builds previously available for macOS and Linux. The Windows release is a native x64 build using the same engine, with Direct3D rendering, GPU video decoding, sandboxed web content, and automatic updates.

**「Impact」** Developers looking for an embeddable rendering engine outside Chromium now have a Windows option to evaluate, though the alpha status means compatibility and stability should be tested before production use.

**「Community discussion」** Commenters praised Ladybird&\#x27;s embedding APIs, small runtime, and license, with one reporting it as a render backend in a terminal graphics framework. Others reported mixed performance on macOS, including slower canvas-heavy sites and roughly 50–100 ms more delay in an intensive WebAssembly instrument, while noting that uBlock Origin can be loaded as a Firefox-signed XPI. A user measuring memory saw usage rise from 112 MB on an empty start to about 1.5 GB with five or six heavy sites, then drop to 180 MB after closing them, and another noted that the browser made no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/">Ladybird Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org Ladybird brings its from-scratch browser engine to Windows in ... Ladybird releases its independent browser for Windows as an ... Ladybird Browser Windows Alpha Launches for Windows 10 and 11 ... Independent Engine Ladybird Lands on Windows—Can It Shake Up ...</a></li>
<li><a href="https://xerj.org/science/ladybird-2026-53-0-windows-browser-alpha">Ladybird 2026.53.0: Windows x64 Web Browser Alpha - xerj.org</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#open source`, `#web platform`, `#software engineering`, `#Windows`

---

<a id="item-tech-news-2"></a>
### [Five U.S. Agencies Urge Faster Post-Quantum Cryptography Migration](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies, including the NSA, issued a joint statement on December 30 urging accelerated migration to post-quantum cryptography. NIST updated its guidance the same day: elliptic-curve algorithms below 384 bits are now deprecated and will be prohibited after December 31, 2027. The statement names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as the most vulnerable and requiring immediate mitigation, while RSA and other algorithms are deprecated after 2028 and proposed for full prohibition after 2032.

telegram · zaihuapd · Dec 31, 01:54

**「Background」** The December 30 statement is a follow-up to an earlier U.S. government joint statement on post-quantum cryptography, which had already set out the government&\#x27;s determination on the migration. The new statement adds concrete NIST deprecation and prohibition dates and calls for faster transition of elliptic-curve cryptography in line with NSA, NIST, and CISA guidance.

**「Impact」** Organizations running systems that rely on sub-384-bit elliptic curves, DSA, or deprecated Diffie-Hellman groups face a concrete deadline to replace them before the end of 2027, and those using RSA have until the end of 2028 before deprecation takes effect.

**「Community Discussion」** Commenters debated the timelines: one argued that setting deadlines two years out is too slow for a fast-moving threat, while another speculated the agencies are preparing a more concrete announcement in mid-January and that the notable change is aggressive post-quantum timelines rather than larger curves alone. A separate commenter questioned whether the urgency stems from a classical attack on 256-bit elliptic curves rather than quantum computers, and another asked which algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>
<li>US Government Issues Accelerated Post Quantum Migration Plans</li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#security policy`, `#cryptography standards`, `#compliance deadlines`

---

<a id="item-tech-news-3"></a>
### [Beeping Busy Beaver variant exceeds 10↑↑↑3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 7.0/10

A Busy Beaver variant called BBB\(3, 3\) has reached a record value greater than 10↑↑↑3, according to the linked post. The variant replaces the usual halting state with a &quot;spinout&quot; pattern: a rule that reads an empty tape past the edge of all changes and repeats itself, which the author treats as morally equivalent to halting. The post describes this as a quasi-halting formulation, and the record is reported for the 3-state, 3-symbol case.

hackernews · nickdrozd · Dec 30, 22:09 · [Discussion](https://news.ycombinator.com/item?id=51125212)

**「Background」** The Busy Beaver game asks for the longest-running or highest-scoring n-state Turing machine, with the standard formulation ending when the machine enters a designated halting state. The Beeping Busy Beaver variant replaces that halting state with quasihalting: a machine is scored by the last time it beeps, and a &quot;spinout&quot; rule that reads an empty tape past the edge of all changes and repeats itself is treated as morally equivalent to halting.

**「Community discussion」** Commenters focused on the scale of the result and the spinout definition. One explained that 10↑↑↑3 is a power tower of 10s whose height is itself a 10-high power tower of 10s, while another noted that a spinout is the simplest possible infinite loop and argued it is more useful than a dedicated halting state because it can occur during normal execution. A commenter also recommended Scott Aaronson&\#x27;s 1999 essay &quot;Who Can Name the Bigger Number?&quot; as relevant background.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Busy_beaver">Busy beaver - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#busy beaver`, `#computability theory`, `#turing machines`, `#theoretical computer science`, `#large numbers`

---

<a id="item-tech-news-4"></a>
### [Xiaomi Releases Xiaomi-Robotics-2 Embodied Model, Claims 20-Hour Continuous Operation](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2, an embodied model it describes as China&\#x27;s first &quot;out-of-the-box&quot; model for real-world scenarios. Xiaomi reports that the model achieved 78.1% average task progress and 54.2% success across 48 open tasks, and that it drove two robots for 20 continuous hours at a Xiaomi auto factory bin-unpacking station, folding 3,294 bins. The company also claims the model matches the previous generation&\#x27;s full-data performance using one-fifth of the fine-tuning data, and says it plans to open-source the model and offer an API. All figures are vendor-reported and have not been independently validated.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Xiaomi-Robotics-2 is presented as a successor to an earlier Xiaomi robotics model, with the company claiming that fine-tuning on one-fifth of the data used for the previous generation matches its full-data performance. Xiaomi also says the model is designed to work out of the box across more than 200 open tasks in unseen scenes and to adapt to new tasks with less than two hours of data per task on average.

**「Impact」** Developers and industrial users evaluating embodied models should treat the benchmark and factory figures as vendor claims pending independent testing, and note that open-sourcing and API access are announced plans rather than shipped capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://robotics.xiaomi.com/">Xiaomi Robotics</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#foundation models`, `#open source`, `#industrial automation`

---

<a id="item-tech-news-5"></a>
### [Open-source UEFI tool unlocks disabled RTX 40-series GPU cores](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source tool called nv-uefi-unlocker reportedly unlocks software-disabled compute units on several RTX 40-series GPUs by patching temporary registers during UEFI boot, without hardware modification or VBIOS flashing. Community measurements cited in the report claim an RTX 4050 mobile card rises to 3,072 cores, a 20% increase, with a 13% benchmark gain, while an RTX 4080 can reportedly match an RTX 4080 Super and an RTX 4090 reaches 16,896 cores. The tool cannot bypass physical fuses, leaves VRAM specifications unchanged, and requires Secure Boot adjustments; the results are community-reported rather than independently verified.

telegram · zaihuapd · Dec 31, 00:00

**「Background」** The project&\#x27;s GitHub repository describes nv-uefi-unlocker as a UEFI pre-driver tool for NVIDIA GPUs that boots from USB, applies its changes before the operating system loads, and restores the original state after power-off without flashing the VBIOS. Earlier coverage of the same project focused on lifting a half-speed Tensor/AI performance limiter on RTX 20-, 30-, and 40-series desktop and laptop GPUs; the current report concerns unlocking software-disabled compute cores instead.

**「Impact」** Users attempting the unlock must change Secure Boot settings and accept that the change is temporary, reverting to factory state after power loss, so it is presented as an experiment for advanced users rather than a permanent upgrade.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/open-source-usb-tool-unlocks-nvidias-half-speed-gpu-ai-limiter-on-windows-lifts-gpus-fp16-math-performance-up-to-65-percent-uefi-unlocker-covers-rtx-20-30-and-40-series-desktops-and-laptops">Open-source USB tool unlocks Nvidia&#x27;s half-speed GPU AI ...</a></li>

</ul>
</details>

**Tags**: `#GPU hardware`, `#open source`, `#UEFI/firmware`, `#hardware modding`, `#NVIDIA`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed Minutes Signal More Rate Hikes, Some Open to Bigger Moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

Federal Reserve officials at their Dec. 8-9 meeting said further interest rate increases would likely be appropriate, with a couple of participants saying a 50-basis-point move could become warranted if inflation failed to show convincing progress toward the 2% target, according to minutes released Wednesday. The committee unanimously raised its key rate to a range of 4%-4.25% at that meeting.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** The Fed&\#x27;s updated projections pointed to at least two more increases in 2027, and officials raised their collective estimate of the neutral rate — the level that neither restricts nor boosts growth — to 3.4%, up 0.2 percentage point from September.

**「Impact」** A higher neutral rate estimate and expectations of further hikes imply borrowing costs for households and businesses may stay elevated longer, though the minutes describe officials&\#x27; views rather than a committed path.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China&\#x27;s market regulator issues ten rules on food-delivery subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation issued ten rules on December 30 governing food-delivery platform subsidies, barring platforms from forcing merchants or riders to bear subsidy costs and requiring at least seven days&\#x27; advance public disclosure of subsidy terms, including amounts, types and start and end dates.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said platforms&\#x27; competition through subsidies, prices and control of traffic harms merchants, riders and consumers and intensifies irrational competition; the rules also bar long-term, large-scale subsidies that exclude or restrict competition and the use of capital advantages for monopoly or unfair competition.

**Tags**: `#regulation`, `#food delivery platforms`, `#antitrust`, `#consumer protection`, `#China policy`

---