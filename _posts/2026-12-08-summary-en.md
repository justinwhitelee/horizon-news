---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 198 items, 2 important content pieces were selected

---

**Technology News**
1. [Zero-Day RCE Discovered in Zoom&\#x27;s Custom Video Codec](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic RCT: Claude Code Boosts New Projects 14% but Not Paper Output](#item-tech-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Zero-Day RCE Discovered in Zoom&\#x27;s Custom Video Codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10



hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

#### Summary

Researcher mtlynch disclosed a zero-day remote code execution vulnerability in Zoom&\#x27;s proprietary video codec, published as a detailed blog post and discussed on Hacker News. The finding required reverse-engineering a custom media codec, a non-trivial task that highlights the security risks embedded in proprietary components processing untrusted input. Because Zoom is among the most widely deployed video conferencing platforms, a codec-level RCE carries significant real-world impact for users and administrators alike. The Hacker News thread, which reached 170 points, also drew discussion about Zoom&\#x27;s broader security posture, including concerns about its background processes and scheduled tasks running on client machines.

#### Why video codecs are a security concern

Zoom ships a proprietary H.264 video decoder implemented in its own zlt.dll library rather than depending on a widely audited open-source codec, making its parsing logic a less-examined attack surface. Video codecs are a well-known vector for memory-safety bugs because they must process complex, untrusted bitstreams in which subtle errors—such as a buffer overflow triggered by malformed macroblock data—can corrupt memory and lead to remote code execution. The specific vulnerability described in this article is reachable only when Zoom&\#x27;s &\#x27;Scalable Video Coding&\#x27; option is enabled, which narrows the set of affected configurations but still covers a meaningful subset of deployments.

#### Community Discussion

A commenter described how Zoom&\#x27;s hourly scheduled update task—running even for non-admin users—caused a proctored online exam to be interrupted when testing software flagged the background process as an unauthorized program. Another commenter questioned why the researcher included personal struggles such as ADHD and burnout in the writeup, reflecting a tension in the community between shared vulnerability experiences and the expectation of strictly technical disclosure.

<details><summary>References</summary>
<ul>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Researcher reports unpatched Zoom RCE in custom H.264 codec</li>

</ul>
</details>

**Tags**: `#security`, `#reverse-engineering`, `#vulnerability-research`, `#codec`, `#zoom`

---

<a id="item-tech-news-2"></a>
### [Anthropic RCT: Claude Code Boosts New Projects 14% but Not Paper Output](https://www.anthropic.com/research/social-science-rct) ⭐️ 8.0/10



telegram · zaihuapd · Dec 8, 05:07

#### Summary

Anthropic published the results of a six-month randomized controlled trial on December 7, in which 400 social-science researchers with no prior coding-agent experience received free Claude Code access for two months beginning in March. The treatment group started 14% more new empirical research projects than the control group, but showed no significant increase in paper submissions or publications, and paper-quality scores were statistically comparable to the control group. After the free period ended, 31% of treated researchers converted to paid Claude Max subscriptions versus 14% in the control group. The study&\#x27;s authors identified data availability and scientific writing—not coding—as the principal bottlenecks limiting research output. This is one of the first large-scale RCTs to directly measure an AI coding agent&\#x27;s real-world productivity impact in an academic research setting, offering concrete evidence that code-generation assistance shifts project initiation but does not automatically translate into more or better published work.

#### Background

Claude Code is Anthropic&\#x27;s AI coding agent that gives researchers command-line and IDE access for writing, debugging, and running code. The study, published as the working paper &quot;Coding Agents in the Social Sciences&quot; by Lyttelton, Massenkoff, and Wilmers, is the first large-scale randomized evaluation of sustained AI coding-agent access on researchers&\#x27; ongoing academic work rather than on isolated coding tasks. It recruited 1,208 qualified quantitative social scientists in the US and Canada, then randomly assigned 400 participants who had not previously used coding agents to receive two months of free Claude Code followed by a six-month observation window.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/research/social-science-rct">Can coding agents accelerate social science? \ Anthropic</a></li>
<li><a href="https://dev.to/shakeelahmed/anthropic-gave-400-scientists-claude-code-for-6-months-they-started-more-projects-and-finished-1ld5">Anthropic Gave 400 Scientists Claude Code for 6 Months. They ...</a></li>

</ul>
</details>

**Tags**: `#AI-agent-research`, `#RCT-methodology`, `#Claude-Code`, `#research-productivity`, `#Anthropic`

---