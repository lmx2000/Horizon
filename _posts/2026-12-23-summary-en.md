---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 31 items, 8 important content pieces were selected

---

**Technology News**
1. [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](#item-tech-news-1) ⭐️ 8.0/10
2. [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](#item-tech-news-2) ⭐️ 7.0/10
3. [Mistral launches Discovery program for scientific institutions](#item-tech-news-3) ⭐️ 7.0/10
4. [MiniMax partners with four Chinese EDA vendors; M4 completes million-gate design flow](#item-tech-news-4) ⭐️ 7.0/10
5. [Kansas Declares Emergency After AI Cyberattack Takes Unemployment System Offline](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis Estimates 34GW Committed Data Center Capacity in Inner Mongolia](#item-tech-news-6) ⭐️ 7.0/10

**Financial News**
1. [US Congress passes Death Bets Act banning prediction markets on death and war](#item-finance-news-1) ⭐️ 7.0/10
2. [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenWrt 25.12.7 patches 13-year-old uhttpd root execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt has released 25.12.7 to fix a CVSS 9.8 vulnerability in uhttpd that lets anyone able to reach the router&\#x27;s web interface execute commands as root without logging in. The project says the affected code dates to 2013 and that all builds including uhttpd-mod-ubus are vulnerable. The default firewall blocks internet access to the service, so an attacker must be on a network that can reach the web interface, and root execution has so far been demonstrated on only one build. Version 24.10 is end-of-life and has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** OpenWrt&\#x27;s uhttpd is the web server behind the router&\#x27;s web interface, and the uhttpd-mod-ubus package exposes Ubus over that interface. The project says the vulnerable code dates to 2013 and affects all builds that include uhttpd-mod-ubus, while the default firewall blocks internet access to the service, so an attacker must already be able to reach the web interface on the local network.

**「Impact」** Administrators running affected builds should upgrade to 25.12.7, since the flaw requires no credentials from anyone who can reach the web interface. Users still on 24.10 cannot rely on a dedicated patch and would need to move to a supported release.

<details><summary>References</summary>
<ul>
<li><a href="https://openwrt.org/releases/25.12/notes-25.12.7">[OpenWrt Wiki] OpenWrt 25.12.7 - Service Release - 21 ...</a></li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has released a beta that brings Linux to Apple Silicon Macs spanning the M1 through M6 generations. The announcement offers limited technical detail, but commenters report largely working, daily-drivable systems alongside some remaining rough edges. One commenter running the earlier alphas on M1 Air, M4 Air, and M5 Max MacBook Pro hardware described everything working, fast performance, good battery life, and working deep sleep, while noting M3 models are not yet great for gaming. Another, on an M6 Mac Mini for one to two weeks, said the experience was not painless but that fixes for display and GPU issues were landing quickly.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Background」** Aurora Silicon is a project that builds Linux installers for Apple Silicon Macs and adapts the kernel and drivers so the display, speakers, and Wi-Fi work; it is also developing Windows drivers for the hardware. The beta extends that effort across Apple Silicon generations from M1 through M6, with commenters noting the distribution is based on Omarchy.

**「Impact」** The beta gives Apple Silicon owners an alternative to macOS on hardware from M1 through M6, though the reported rough edges and the M3 gaming limitation suggest users should expect ongoing fixes rather than a finished experience. Commenters also noted the project is built on Omarchy, which one said they would avoid in favor of other forks with M5 support.

**「Community Discussion」** Commenters were broadly positive about the project&\#x27;s pace and community support, with one describing the Discord group as friendly and welcoming. A dissenting view objected to the Omarchy base, and another argued that Asahi Linux&\#x27;s policy against LLM-generated code has left it falling behind, though that is an opinion rather than an established fact.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://omarchy.org/">Omarchy - Beautiful, fun &amp; agentic Linux by DHH</a></li>

</ul>
</details>

**Tags**: `#linux`, `#apple silicon`, `#arm`, `#open source`, `#hardware support`

---

<a id="item-tech-news-3"></a>
### [Mistral launches Discovery program for scientific institutions](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral announced a program called Discovery that places its frontier AI models with scientific institutions and industry partners, naming CNRS, INRIA, universities, CERN, ASML, and Samsung as partners. The announcement also included a new small &quot;nano&quot; model release. The supplied material gives no technical specifications, availability terms, or measured results for either the program or the model, so the scope of the partnerships and the model&\#x27;s capabilities remain unverified.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Background」** Mistral Discovery is a research team combining domain scientists, AI researchers, and engineers to work on scientific discovery with open, sovereign, and frontier models, according to Mistral&\#x27;s announcement. The program follows a statement of intent signed in October 2026 between CERN and Mistral to establish a long-term partnership on foundation models for scientific discovery. Commenters also noted that the program resembles OpenAI&\#x27;s Voyager, which gives a select group of vetted companies and research organizations access to frontier AI capabilities not broadly available.

**「Impact」** Researchers at the named institutions would gain access to Mistral&\#x27;s frontier models for their own problems, with Mistral stating that those problems will feed back into its research. Because no access terms, licensing, or model details were provided, it is not yet clear whether outside researchers can obtain the same access.

**「Community discussion」** Commenters testing the nano model described it as unusually capable for its size and as a useful alternative to Qwen models, while one commenter argued Mistral&\#x27;s value lies in offering a strong option outside both US and Chinese AI camps. Another noted the program resembles OpenAI&\#x27;s Voyager program and suggested the difference may come down to public trust, which remains to be seen.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery: Open Science Research Team | Mistral</a></li>
<li><a href="https://home.cern/cern-and-mistral-join-forces-to-accelerate-ai-for-science/">CERN and Mistral join forces to accelerate AI for science</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://bige.si/en/news/openai-voyager/">OpenAI launches Voyager , giving select enterprises and researchers ...</a></li>

</ul>
</details>

**Tags**: `#Mistral`, `#AI for science`, `#frontier models`, `#open weights`, `#research partnerships`

---

<a id="item-tech-news-4"></a>
### [MiniMax partners with four Chinese EDA vendors; M4 completes million-gate design flow](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax announced on December 22 strategic partnerships with four Chinese EDA companies: Huada Empyrean for chip-design agents, Empyrean Technology and Hongxin Weina for analog and digital chip design respectively, and Xpeedic for packaging exploration. MiniMax also claims its M4 model orchestrated seven domestic EDA tools to complete a million-gate accelerator design flow from RTL to a 55 nm layout, with FPGA validation but no tape-out signoff yet. The claims are vendor-sourced, and the announcement provides little detail on methodology or verification depth.

telegram · zaihuapd · Dec 22, 10:15

**「Background」** MiniMax&\#x27;s announcement pairs four EDA partnerships with a claimed M4-driven design flow: the model reportedly invoked seven domestic EDA tools to take a million-gate accelerator from RTL to a 55 nm layout, with FPGA validation but no tape-out signoff. The source gives no methodology or verification depth, so the result remains a vendor claim rather than an independently confirmed design closure.

**「Impact」** The partnerships give MiniMax direct integration paths into Chinese EDA toolchains, but the M4 result remains an FPGA-validated design flow rather than a tape-out-qualified chip, so it does not yet demonstrate production signoff readiness.

**Tags**: `#AI for EDA`, `#chip design`, `#LLM agents`, `#semiconductor`, `#China tech`

---

<a id="item-tech-news-5"></a>
### [Kansas Declares Emergency After AI Cyberattack Takes Unemployment System Offline](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

Kansas Governor Laura Kelly declared a disaster emergency on December 21 and signed an executive order temporarily relaxing unemployment benefit filing deadlines after an AI-related cyberattack forced the state&\#x27;s unemployment insurance system offline. The state labor department said Social Security numbers, bank account details, and other information of claimants who filed between July 1, 2018, and December 9, 2026, may have been exposed. The attack is described as contained, but no full restoration date has been set, and the executive order states that unemployment insurance systems in more than 30 states have been affected by such attacks.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** Kansas Governor Laura Kelly declared a state of disaster emergency and issued an executive order on December 21, 2026, after the cyberattack forced the Kansas Department of Labor to take its unemployment system offline. The order allows the department to accept unemployment claims that would otherwise miss filing deadlines while the system remains down.

**「Impact」** Claimants who filed during the stated period should treat their Social Security numbers and bank details as potentially compromised, and the relaxed filing deadlines apply only to the temporary window covered by the executive order.

<details><summary>References</summary>
<ul>
<li><a href="https://www2.ljworld.com/news/state-government/2026/dec/21/personal-information-was-accessed-in-cyberattack-on-kansas-unemployment-website-officials-say/">Personal information was accessed in cyberattack on Kansas ...</a></li>
<li><a href="https://www.kshb.com/news/local-news/kansas-gov-kelly-issues-disaster-declaration-after-ai-driven-cyberattack">Kansas Gov. Kelly issues disaster declaration after AI-driven ...</a></li>
<li><a href="https://kansaspublicradio.org/statehouse-news/2026-12-21/gov-kelly-declares-state-of-emergency-in-response-to-kansas-unemployment-system-cyberattack">Gov. Kelly declares state of emergency in response to Kansas ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI`, `#government systems`, `#data breach`, `#incident response`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis Estimates 34GW Committed Data Center Capacity in Inner Mongolia](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates that as of November, Inner Mongolia had about 34GW of committed data center capacity, including roughly 25GW in Ulanqab. The report puts delivered and under-construction capacity at about 4GW each and projects operating capacity to triple between 2026 and 2028. It identifies power transmission, rather than generation, as the main expansion bottleneck, with supply expected to be tight in 2027; dedicated power facilities under construction are planned to support 7.6GW of load, still short of all committed capacity.

telegram · zaihuapd · Dec 22, 13:43

**「Background」** SemiAnalysis&\#x27;s China Datacenter Model produced the estimates, putting Ulanqab&\#x27;s committed capacity at about 25GW and Inner Mongolia&\#x27;s total at about 34GW as of November, a figure the firm says is higher than any previously reported. The report attributes the pipeline to cheap power, a cold climate, and proximity to Beijing, while noting that substation congestion and land quotas constrain how quickly projects can be connected.

**「Impact」** The gap between 34GW of commitments and roughly 4GW delivered means operators and planners should treat announced capacity as contingent on transmission buildout, not as near-term available compute.

<details><summary>References</summary>
<ul>
<li><a href="https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias">China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter ...</a></li>
<li><a href="https://www.unite.ai/semianalysis-estimates-inner-mongolias-34-gw-data-center-pipeline/">SemiAnalysis Estimates Inner Mongolia’s 34 GW Data Center ...</a></li>

</ul>
</details>

**Tags**: `#数据中心`, `#AI 基础设施`, `#电力供应`, `#中国科技`, `#行业分析`

---

## Financial News

<a id="item-finance-news-1"></a>
### [US Congress passes Death Bets Act banning prediction markets on death and war](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

The U.S. Congress passed the Death Bets Act on December 21, barring CFTC-regulated prediction markets such as Kalshi and Polymarket from offering contracts on death, terrorism, assassination, war, and U.S. military actions.

telegram · zaihuapd · Dec 22, 10:32

**「Background」** The Senate had already passed the DEATH BETS Act before the House approved it, according to Engadget and PlainBTC. The bill targets contracts on war, terrorism, assassination and deaths, which regulated prediction markets such as Kalshi and Polymarket had been able to offer.

**「Impact」** The ban directly affects CFTC-regulated prediction-market operators such as Kalshi and Polymarket, which will no longer be able to offer contracts on death, terrorism, assassination, war, or U.S. military actions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.engadget.com/2353629/house-votes-in-favor-of-death-bets-act/">House Votes In Favor Of Bill Banning Prediction Market Bets On...</a></li>
<li><a href="https://plainbtc.com/articles/senate-passes-death-bets-act-prediction-markets-nov-2026">Senate passes DEATH BETS Act on prediction markets | PlainBTC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Kalshi">Kalshi - Wikipedia</a></li>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>
<li><a href="https://laikalabs.ai/prediction-markets/kalshi-polymarket-risks-regulation">Kalshi and Polymarket : Risks, Regulation &amp; Reality 2026</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#prediction markets`, `#CFTC`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-2"></a>
### [S&amp;P cuts Nvidia&\#x27;s long-term credit rating to AA- with negative outlook](https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3679945) ⭐️ 7.0/10

S&amp;P Global Ratings downgraded Nvidia&\#x27;s long-term issuer credit rating by one notch, from AA to AA-, on December 22 and assigned a negative outlook, citing significant internal-control deficiencies, insufficient executive oversight, and ongoing investigations. S&amp;P said Nvidia&\#x27;s business and financial fundamentals remain strong, but potential export-control violations and related investigations pose downside credit risk.

telegram · zaihuapd · Dec 23, 01:43

**「Background」** A negative outlook signals that S&amp;P could lower the rating again if the investigations show serious damage to Nvidia&\#x27;s reputation or business prospects. Nvidia shares closed down 4.6% that day.

**Tags**: `#credit ratings`, `#Nvidia`, `#export controls`, `#corporate governance`, `#semiconductors`

---