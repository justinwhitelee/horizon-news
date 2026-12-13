---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 115 items, 3 important content pieces were selected

---

**Technology News**
1. [OpenAI Publishes Formal Lean Proofs of abc Conjecture and Extended Riemann Hypothesis](#item-tech-news-1) ⭐️ 9.0/10
2. [Extended Riemann Hypothesis: AI-Assisted Formal Proof with Unresolved Gaps](#item-tech-news-2) ⭐️ 8.0/10
3. [MediaTek AP Driver Flaws Enable WPA2/WPA3 Bypass, SAE Key Recovery, and Pre-Auth DoS](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Publishes Formal Lean Proofs of abc Conjecture and Extended Riemann Hypothesis](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10



hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

#### Summary

On December 12, 2026, OpenAI published 12 model-generated papers in its public math repository, claiming formal Lean proofs of the abc conjecture, Schanuel&\#x27;s conjecture, and the Extended Riemann Hypothesis \(which implies the classical Riemann Hypothesis\). The full Lean proof amounts to approximately 100,000 lines of code, split into roughly 27,000 LOC for the abc portion and 70,000 LOC for the transcendence portion, excluding the mathlib dependency. A notable technical contribution is a connection the proof draws between number theory and the Euclidean geometry of tensors. The release follows a December 7 announcement by Levent Alpöge and a colleague, who used Claude to obtain results on related problem families \(383 and 384\) by sharing formal problem statements in Lean, yielding two distinct proofs of the Riemann Hypothesis within three weeks. The milestone carries significant implications for both AI-assisted mathematical discovery and the formal-verification community, though independent peer review of the 100k-LOC proof remains an open question.

#### Background

The abc conjecture \(Oesterlé–Masser, 1985\) is a central open problem in number theory relating the additive and multiplicative structure of three integers; a proof would demote many other difficult number-theoretic results to corollaries. The Riemann Hypothesis concerns the non-trivial zeros of the Riemann zeta function and underpins the distribution of primes; its extension to Dirichlet L-functions is called the Generalized/Extended Riemann Hypothesis. In November 2026, Levent Alpöge released a Claude-assisted Lean proof of the classical Riemann Hypothesis \(initially ~17 million lines, later trimmed to ~76,000 lines\), and on December 7 he announced further AI-assisted results on adjacent problem families, creating the competitive context in which OpenAI published its independent ~100,000-line Lean proof spanning both the abc conjecture and the Extended Riemann Hypothesis.

#### Community Discussion

Commenters on Hacker News \(557 points, 523 comments\) broadly view the release as a landmark for AI-driven mathematics, with one user remarking, &quot;What a time to be alive\!&quot; A recurring concern is the gap between Levent Alpöge&\#x27;s December 7 pre-announcement of Claude-assisted results and the absence of a published proof, which several commenters found sloppy and argue created pressure for competing labs to publish first. The coexistence of two independent RH proofs in three weeks was highlighted as both exciting and a reminder that rigorous peer review of the 100k-LOC Lean code will be the true test of the work&\#x27;s significance.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/levent-alpoge-anthropic-riemann-hypothesis-claude-lean-proof-claimed-vs-verified-2026">Riemann Hypothesis Proof Claim: Claimed vs... | explainx.ai Blog</a></li>
<li><a href="https://dev.to/delimitter/lean-and-mathlib-communities-certify-alpoges-proof-of-the-riemann-hypothesis-as-correct-40h">Lean and Mathlib communities certify Alpöge &#x27;s proof of the Riemann ...</a></li>
<li><a href="https://www.fourfoldai.com/post/artificial-superintelligence-did-claude-solve-the-riemann-hypothesis">Artificial Superintelligence: Did Claude Solve the Riemann Hypothesis ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.senkohome.com/unsolved-abc/">The ABC Conjecture : A Proof That Still Divides Math</a></li>

</ul>
</details>

**Tags**: `#formal-verification`, `#number-theory`, `#ai-mathematics`, `#riemann-hypothesis`, `#lean`

---

<a id="item-tech-news-2"></a>
### [Extended Riemann Hypothesis: AI-Assisted Formal Proof with Unresolved Gaps](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10



hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

#### Summary

A webpage hosted at MIT \(math.mit.edu/~drew/erh/\) presents AI-assisted formal proof work on the extended Riemann hypothesis, one of the most significant open problems in analytic number theory. The proof work appears to be conducted using the Lean theorem prover and its mathlib library and contains five acknowledged &\#x27;sorry&\#x27; placeholders, indicating that portions of the formalization remain unverified. The post drew substantial attention on Hacker News \(371 points, 188 comments\), where discussion centered on whether machine-produced proofs carry the same mathematical value as traditionally developed proofs and how the unresolved gaps affect the status of the result. A related video by Anthropic, discussed on the Pretrained podcast, outlined the team&\#x27;s methodical procedure for producing Lean-based formal proofs, including cross-kernel verification to increase confidence. The work represents a notable milestone at the intersection of AI and formal mathematics, though the open &\#x27;sorry&\#x27; statements mean the proof is not yet complete or fully verified.

#### The Riemann Hypothesis Hierarchy and Recent AI-Assisted Proofs

The Riemann hypothesis \(RH\) asserts that all non-trivial zeros of the Riemann zeta function lie on the critical line; the generalized Riemann hypothesis \(GRH\) extends this statement to Dirichlet L-functions, and the extended Riemann hypothesis \(ERH\) further generalizes it to Dedekind zeta functions over arbitrary number fields. In late 2026, Anthropic mathematician Levent Alpöge published a 17-million-line Lean proof of GRH developed with Claude, and three weeks later OpenAI released a 145-page paper with a Lean verification of ERH for Dedekind zeta functions, maintained by Andrew Sutherland at MIT using Lean v4.34.1 and Mathlib. In the Lean theorem prover, a &\#x27;sorry&\#x27; statement marks a step where the proof is not yet formally closed, so a document containing such gaps is an incomplete or unverified proof rather than a finished one.

#### Community Discussion

Commenters raised two main lines of debate: whether &\#x27;sorry&\#x27; gaps disqualify the result as a valid proof \(one commenter noted that five &\#x27;sorry&\#x27; statements are typically treated as validation markers in Lean\), and whether AI-assisted proofs retain the intellectual value of traditionally developed proofs, where the struggle and learning process itself generates understanding. Several participants compared the trajectory to &\#x27;vibe coding,&\#x27; suggesting early AI &\#x27;vibe-mathing&\#x27; will improve from rough, oddly structured output to polished, human-readable formalizations. Others highlighted that multi-kernel verification, as described in the related Anthropic work, pushes confidence toward near-certainty even when individual steps are machine-generated.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://math.mit.edu/~drew/erh/">The extended Riemann hypothesis: verification status</a></li>
<li><a href="https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof">Anthropic Mathematician Levent Alpöge Claims Riemann Hypothesis ...</a></li>

</ul>
</details>

**Tags**: `#AI formal verification`, `#Riemann hypothesis`, `#Lean theorem prover`, `#AI mathematics`, `#number theory`

---

<a id="item-tech-news-3"></a>
### [MediaTek AP Driver Flaws Enable WPA2/WPA3 Bypass, SAE Key Recovery, and Pre-Auth DoS](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10



hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

#### Summary

Security researcher Mohammed al-Ramadany disclosed multiple vulnerabilities in MediaTek&\#x27;s mt\_wifi access-point driver, demonstrated on a GL.iNet GL-MT6000 router and posted to the oss-security mailing list on December 12, 2026. The flaws allow an attacker to join a WPA2 or WPA3 network without any password, recover the WPA3 SAE \(Simultaneous Authentication of Equals\) session key, and trigger a pre-authentication denial of service that can restart the router. Notably, the WPS \(Wi-Fi Protected Setup\) protocol does not need to be enabled for the authentication bypass to succeed, and every firmware version the researcher checked remained unpatched. Because MediaTek chipsets are used in a large share of consumer and enterprise routers and access points worldwide—including devices running OpenWRT—the exposure surface is broad. The author has published a detailed technical write-up at subjective.work/blog/saenguine/en.html describing exploit mechanics and affected components.

#### Background

MediaTek is the dominant chipset supplier for consumer and enterprise Wi-Fi routers and access points worldwide; its mt\_wifi AP driver is embedded in GL.iNet gateways, OpenWrt-based devices, and many ISP-provided CPEs, so driver-level flaws affect a very large installed base. WPA3, the current Wi-Fi security protocol, replaces WPA2&\#x27;s pre-shared-key exchange with SAE \(Simultaneous Authentication of Equals\), a password-based key agreement designed to resist offline dictionary attacks; recovering or reusing a stale SAE session key therefore undermines WPA3&\#x27;s central security guarantee. The disclosure follows a 2026 pattern in which major chipset vendors&\#x27; proprietary Wi-Fi stacks contained long-standing parser vulnerabilities: in October, a WPS EAP reassembly overflow in Broadcom&\#x27;s 802.11 stack \(present since at least 2010\) enabled unauthenticated remote code execution on millions of eCos and Linux routers, and Broadcom declined to assign a CVE \[tool-2-3\].

#### Community Discussion

Commenters flagged a recurring pattern: WPS-related vulnerabilities have previously exploited routers even when WPS was ostensibly disabled, a class of issue dating back at least 15 years. A similar unauthenticated wireless remote-code-execution flaw was independently found in Broadcom&\#x27;s home-router Wi-Fi stack, which Broadcom has not assigned a CVE. Several participants emphasized MediaTek&\#x27;s near-universal presence in consumer APs and its popularity in the OpenWRT ecosystem, heightening the urgency for vendor patches.

<details><summary>References</summary>
<ul>
<li><a href="https://proomt.com/item/one-parser-two-bugs-many-routers-exploiting-broadcom-wifi-across-ecos-li-70310e71-72dc-43c5-8528-f730f5b5c520">One parser, two bugs, many routers: Exploiting Broadcom WiFi ...</a></li>

</ul>
</details>

**Tags**: `#wireless-security`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`, `#network-infrastructure`

---