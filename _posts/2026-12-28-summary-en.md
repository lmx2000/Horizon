---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 27 items, 8 important content pieces were selected

---

**Technology News**
1. [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Stack](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](#item-tech-news-2) ⭐️ 8.0/10
3. [Reduced-round SHA-512 collision attack reaches 38 steps at lower cost](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia AI chips use 6–9% of global EUV capacity, Epoch AI says](#item-tech-news-4) ⭐️ 7.0/10
5. [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](#item-tech-news-5) ⭐️ 7.0/10
6. [GPU JSON parsing algorithm and the pleasant library](#item-tech-news-6) ⭐️ 7.0/10
7. [Trump Declines to Sign Chip Export Control Act, Letting It Become Law](#item-tech-news-7) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Industrial Profits Up 14.8% in First 11 Months](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SK Hynix Starts Early HBM4E Mass Production With 8-High 32 GB Stack](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix announced on December 27 that it has completed development of HBM4E, its next-generation AI DRAM, and begun mass production ahead of its original schedule. The first product is an 8-high 32 GB stack built from eight vertically stacked 32 Gb DRAM dies. It uses sixth-generation 10nm-class DRAM, a 12nm base die, and Advanced MR-MUF packaging, with per-pin speeds above 16 Gbps and more than 20% better energy efficiency than HBM4, according to the source.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** SK Hynix began sampling a 12-high 48 GB HBM4E version in June, according to the source. Bloomberg frames the early production start as part of intensifying competition with Samsung Electronics.

**「Impact」** The 8-high 32 GB stack is the first HBM4E configuration entering mass production, while the 12-high 48 GB version has so far only been reported as sampling; the source does not give a production date for that higher-capacity configuration.

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM packaging`, `#semiconductor industry`

---

<a id="item-tech-news-2"></a>
### [OpenAI Claims AI Proved Stronger Form of BSD Conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize problems, with results posted to GitHub. The claim comes six days after the company reported a proof of a weaker form on December 19. Both proofs still require independent review and verification, and the source provides no technical detail beyond noting that the model proposed two new mathematical theories, one of which spans four companion long papers.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the Clay Mathematics Institute&\#x27;s Millennium Prize Problems, with a $1 million prize attached to a solution. The source reports that OpenAI&\#x27;s internal AI had already proposed a proof of a weaker form on December 19, six days before the stronger claim, and that both results still await independent review and verification.

**「Impact」** Because both proofs remain unverified and have not undergone independent review, mathematicians and other researchers should treat the claimed stronger BSD result as an unconfirmed preprint rather than an established theorem. The claim follows OpenAI&\#x27;s earlier bulk release of manuscripts on open problems, including partial results on BSD, so independent scrutiny of the GitHub papers is the practical next step before relying on them.

<details><summary>References</summary>
<ul>
<li><a href="https://arabhardware.net/en/news/openai-full-bsd-claim">OpenAI claims a full BSD conjecture proof | ArabHardware</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers">OpenAI bulk release of mathematical papers - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#OpenAI`, `#theorem proving`, `#research verification`, `#BSD conjecture`

---

<a id="item-tech-news-3"></a>
### [Reduced-round SHA-512 collision attack reaches 38 steps at lower cost](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new cryptanalysis paper reports collision attacks on 38-step SHA-512 at a cost of roughly 2^53.58, down from about 2^99, and says the methods also apply to reduced-round SHA-256 at 38–39 steps. Full 80-step SHA-512 remains unbroken, so the result concerns a weakened variant rather than the deployed hash function.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is the 64-bit member of the NIST SHA-2 hash family \(FIPS PUB 180-4\), and its full compression function runs for 80 steps. Cryptanalysis of step-reduced SHA-512 is used to gauge the function&\#x27;s remaining security margin, since a collision attack that beats the generic birthday bound on a reduced version does not imply a break of the full 80-step function.

**「Impact」** Security engineers should treat this as progress against reduced-round SHA-512 and SHA-256, not as a reason to migrate away from the standard functions; the practical concern is for designs or analyses that rely on fewer rounds than the full specification.

**「Community discussion」** Commenters stressed that 38 steps is far short of SHA-512&\#x27;s 80 rounds, with one noting that attacks on 57 rounds are already known and another calling the result an attack on a very weakened version. One commenter argued that the pace of improvement favors larger security margins, while another asked why the paper uses “steps” rather than the more common “rounds.”

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#SHA-512`, `#collision-attacks`, `#security-research`, `#hash-functions`

---

<a id="item-tech-news-4"></a>
### [Nvidia AI chips use 6–9% of global EUV capacity, Epoch AI says](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

An Epoch AI data insight reports that Nvidia&\#x27;s AI chips now account for 6–9% of global EUV lithography capacity, up from 1% in 2023. The figure is an estimate from Epoch AI rather than an independently verified measurement, and the supplied material does not detail the methodology behind the range.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** EUV lithography uses extreme-ultraviolet light to pattern the most advanced semiconductor layers, and ASML is the sole supplier of commercial EUV systems. Epoch AI&\#x27;s estimate measures Nvidia&\#x27;s AI-chip production as a share of that global EUV capacity, which the report puts at 6–9% in 2026 versus 1% in 2023.

**「Supply-chain exposure」** Because ASML is the sole supplier of EUV lithography systems, Nvidia&\#x27;s rising share of global EUV capacity concentrates AI accelerator production behind a single equipment vendor. The Epoch AI figures are not independently verified in the supplied material, so the 6–9% share should be treated as an estimate rather than a measured allocation.

**「Community discussion」** Commenters focused on supply concentration, with one noting that a single Dutch company, ASML, is the sole supplier of EUV tools and calling that a vulnerable point. Another argued that roughly half of EUV capacity goes to HBM used only by AI data centers, which they said makes this hardware wave unusually capital-intensive and asymmetric for startups; a further commenter questioned what consumes the remaining capacity beyond CPUs, GPUs, and bitcoin miners.

<details><summary>References</summary>
<ul>
<li><a href="https://epignosisinsights.com/blog/asml-euv-lithography-monopoly-bottleneck">ASML &#x27;s EUV Monopoly : The €32.7B Chip Bottleneck Explained</a></li>
<li><a href="https://au.finance.yahoo.com/news/asml-euv-lithography-giant-navigating-130136031.html">ASML : The EUV Lithography Giant Navigating Challenges</a></li>
<li><a href="https://www.implicator.ai/asml-didnt-raise-guidance-because-ai-is-booming-it-raised-it-because-machine-time-is-scarce/">ASML raises 2026 outlook as chip capacity tightens</a></li>
<li><a href="https://axiobench.com/euv-lithography-industry-statistics/">Euv Lithography Industry Statistics | Verified 2026 Data – Axiobench</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#AI hardware`, `#EUV lithography`, `#supply chain`, `#HBM`

---

<a id="item-tech-news-5"></a>
### [Asahi Linux 7.4 Progress Report Details Apple Silicon Driver Work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux has published its 7.4 progress report, documenting ongoing reverse-engineering and driver development for Apple Silicon hardware. The report covers work on the Apple trackpad and Taptic Engine, including how timed vibrations can be made to constructively interfere at points on the trackpad surface, as well as a section on sample rate handling. The post is an incremental progress update rather than a new release announcement, and no source text was available to verify specific version numbers, hardware support, or availability claims.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an open-source project that reverse-engineers Apple Silicon hardware to run Linux on Macs, and it publishes periodic progress reports covering its driver and kernel work. The 7.4 report continues that series, detailing work on the Apple trackpad&\#x27;s Taptic Engine, audio sample-rate handling, and other Apple Silicon drivers.

**「Community Discussion」** Commenters praised the report&\#x27;s technical depth, with one highlighting the trackpad breakdown as going further than other explanations they had seen and another calling the sample rate section impressive for the reverse-engineering knowledge it requires. A NixOS user on an M1 Pro said they prefer Asahi Linux to another Apple Silicon Linux project for their use case, while another commenter said they are holding off installing until Touch ID is supported and hope M1 Pro support does not regress.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report: Linux 7.4 - Asahi Linux</a></li>
<li><a href="https://bytesprint.io/blog/asahi-linux-progress-report">Asahi Linux Progress Report: Audio and Trackpad Fixes</a></li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#open source`

---

<a id="item-tech-news-6"></a>
### [GPU JSON parsing algorithm and the pleasant library](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

An author has published a technical write-up on an algorithm for parsing JSON on GPUs, along with the accompanying \`pleasant\` library. The author says the series is meant to explain the underlying algorithm and that benchmarks against simdjson are still pending, with local work aimed at outperforming simdjson in raw throughput and energy efficiency. Commenters pointed to prior GPU JSON work, including cuJSON and StringZilla&\#x27;s GPU backends, and argued that transfer-aware benchmarks are needed to show where GPU parsing actually pays off.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Prior GPU JSON parsing work」** The author&\#x27;s GPU JSON parsing algorithm and \`pleasant\` library follow earlier work on GPU-based JSON parsing. cuJSON, published in December 2025, presents a redesigned parsing algorithm specifically tailored for GPUs, and commenters also point to StringZilla v6&\#x27;s SIMD CPU and GPU backends as related prior art.

**「Practical impact」** The author has not yet published benchmarks against simdjson, so the library&\#x27;s throughput and energy-efficiency advantages remain unverified. Commenters caution that for small documents, GPU overhead may erase any gains, and that transfer-aware measurements are needed to establish where GPU parsing becomes worthwhile, especially for large files or batches whose results stay on the GPU.

**「Community discussion」** Commenters questioned whether the approach reinvents cuJSON, which has an ASPLOS paper and published code, and ashvardanian noted that StringZilla v6 has had SIMD CPU and GPU backends for NVIDIA, AMD, and Apple hardware for several months. resarytrew argued that for small documents GPU overhead is likely to erase any gains, so the interesting question is the threshold for large files and batches, especially when results stay on the GPU; without measurements that account for data transfer, the work remains a demonstration of parallel scan.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance optimization`, `#SIMD`

---

<a id="item-tech-news-7"></a>
### [Trump Declines to Sign Chip Export Control Act, Letting It Become Law](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

President Trump said he would not sign the Export Control Modernization Act, calling it unnecessary and harmful to U.S.-China relations, but he also said he would not veto it, so the bill becomes law automatically on January 1, 2027. The act would write specific chip performance thresholds, including total processing performance and DRAM bandwidth, into federal law and bar exports of top-tier AI chips such as Nvidia&\#x27;s Blackwell class to China. It would also require location-verification mechanisms on controlled chips, licensing for remote cloud access to U.S. AI chips, per-shipment foundry licenses with a 50% cap on cumulative China and Macau shipments relative to U.S. deliveries, and controls extending to allied equipment and maintenance services. The source is a secondary Telegram summary of an AP report, and some details, including a 2026/2027 date inconsistency, are unverified.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on advanced AI chip exports to China have largely rested on Commerce Department administrative rules, which the executive branch can revise or relax without congressional action. The Export Control Modernization Act would move specific performance thresholds and related controls into federal statute, limiting that discretion.

**「Impact」** Because the thresholds and restrictions would be codified in statute rather than administrative rules, easing them later would require Congress to amend the law, reducing executive discretion. Chipmakers, foundries, and cloud providers serving Chinese customers would face licensing requirements for hardware, remote compute access, and maintenance, while allied suppliers such as ASML and Tokyo Electron would be drawn into the controls; Samsung and SK Hynix memory plants in China receive an exemption but must still apply annually for specific equipment licenses.

**Tags**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#US-China policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Industrial Profits Up 14.8% in First 11 Months](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

China&\#x27;s industrial enterprise profits rose 14.8% year-on-year to 7.45 trillion yuan in the first 11 months of 2026, with electronics equipment manufacturers&\#x27; profits up 103.1%, according to National Bureau of Statistics data released December 27. In November alone, industrial profits grew 4.9% from a year earlier.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The statistics bureau attributed the growth to continued demand for AI-related equipment.

**Tags**: `#China economy`, `#industrial profits`, `#electronics`, `#AI hardware`, `#economic data`

---