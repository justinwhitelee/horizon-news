---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 212 items, 3 important content pieces were selected

---

**Technology News**
1. [AI cracks top-ranked math problem, raising questions next](#item-tech-news-1) ⭐️ 9.0/10
2. [👁️ 英伟达扩大出口管制合规计划，将要求非美新型云服务商使用设备核验工具](#item-tech-news-2) ⭐️ 9.0/10
3. [Anthropic finds quantum algorithm weakening structured lattice assumptions](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [AI cracks top-ranked math problem, raising questions next](https://news.google.com/rss/articles/CBMiqgFBVV95cUxNQWVoYVJQZ1ZILUthS0lXYXFNb3o3cHlER1V5WEg3ZXljaFUzNk1ON0RWM0JKM3FHdkdLVVlmYjJMVnFXcy0tZEhvenRscEFfM2tnQWJ2THpIbGhadVd2UXQ0ZUJGWUYtajIzV3VDXzcwbk51ZnlMdG82RHoyaExKT2xzNDdmRVo5dnVyWWdVbHNvSktCOEpKMlZ0S3RwVGx2aWZIZzI2OWxhZ9IBrwFBVV95cUxNTkFjbERUUk9ZcUtlMDhlN1oxVlh3cXZfeTNPMmhPTEFwMHVpazVCWm56TjNjbmRxa3p4M2plVU5SODdFYnBjdF85THBuaDd0ajZYaV8zc29yLXZudDhRejFpU2xFeUJXamhLRTc0c3JjRExJTjR5T0RTTjc5SFBsUlk3LTlTUWFaeVE3OHhVdTk2dTE3azVMMFIwdFFfZnFvMVkxTzN5aGpURi1Na1dB?oc=5) ⭐️ 9.0/10



rss · Google News \(Tech\) · Dec 1, 10:59

#### Summary

MIT Technology Review reports that an AI system has helped solve one of the top open problems in mathematics, marking a significant milestone in AI-assisted formal reasoning. The breakthrough signals a shift in how artificial intelligence interfaces with pure mathematical research, though the specific problem, the AI tools involved, and remaining challenges were not detailed in the source article.

**Tags**: `#artificial intelligence`, `#mathematics`, `#formal reasoning`, `#research impact`

---

<a id="item-tech-news-2"></a>
### [👁️ 英伟达扩大出口管制合规计划，将要求非美新型云服务商使用设备核验工具](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 9.0/10

NVIDIA expands export-control compliance with a live Fleet Intelligence device-verification system covering &gt;100k datacenter GPUs and new executive appointments focused on national-security auditing.

telegram · zaihuapd · Dec 1, 01:30

**Tags**: `#export controls`, `#cloud computing`, `#AI infrastructure`, `#enterprise security`

---

<a id="item-tech-news-3"></a>
### [Anthropic finds quantum algorithm weakening structured lattice assumptions](https://cirg.org/statements/1/) ⭐️ 8.0/10



hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

#### Summary

Anthropic published initial findings on lattice cryptography showing a new quantum algorithm that runs in quasi-polynomial time against structured module lattices, challenging the prior assumption that the fastest quantum attacks scale exponentially as polynomial size grows. The result does not break any NIST-standardized post-quantum security target — even theoretically at real-world key lengths — since the best-case estimate remains far worse than guessing a 128-bit key. However, it undermines confidence in the long-term security margin of ML-KEM and ML-DSA, whose underlying structures are module \(structured\) lattices. Complementary findings in three other papers strengthened the theoretical basis for unstructured lattices instead. The research was partially discovered by an unreleased Claude model and shared with external cryptographers and U.S. government reviewers before publication.

#### Background

Post-quantum cryptography aims to replace classical public-key schemes vulnerable to Shor&\#x27;s algorithm. ML-KEM \(formerly CRYSTALS-Kyber\) and ML-DSA \(formerly CRYSTALS-Dilithium\) are NIST-standardized algorithms based on module lattices, a structured subclass of lattice problems. Lattice-based cryptosystems come in two broad flavors: structured \(using ring or module algebraic shortcuts for efficiency\) and unstructured \(using generic high-dimensional lattices\), each with different known attack profiles.

#### Community Discussion

Commenters agreed the finding is less alarming than initially rumored, noting no NIST target is broken and unaffected PQC alternatives exist. Several emphasized the distinction between asymptotic advantage \(quasi-polynomial vs. exponential scaling\) and concrete insecurity at deployable key sizes, while also welcoming the complementary boost to confidence in unstructured lattice systems.

**Tags**: `#cryptography`, `#post-quantum`, `#lattice-based crypto`, `#research`, `#ML-KEM`

---