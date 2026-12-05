---
layout: default
title: "Horizon Summary: 2026-12-05 (EN)"
date: 2026-12-05
lang: en
---

> From 189 items, 3 important content pieces were selected

---

**Technology News**
1. [SGLang 1.0.0 Ships Rust Serving Stack, Unified Router, and Stricter Validation](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome to Stop Trusting Popular HTTPS Certificates Starting March](#item-tech-news-2) ⭐️ 8.0/10
3. [Google and Mozilla to Deprecate Widely Used Cryptographic Standard After NSA Warning](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang 1.0.0 Ships Rust Serving Stack, Unified Router, and Stricter Validation](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10



github · Fridge003 · Dec 4, 22:25

#### Summary

SGLang v1.0.0, released by the sgl-project on GitHub, consolidates the 0.5 series and opens the 1.x line with 1,835 PRs from 418 contributors. The release introduces sgl-router 0.1.0 \(distributed via PyPI and Docker Hub\), which replaces the removed sgl-model-gateway, and an experimental Rust frontend server \(sglang-server\) that now covers nearly all of the Python HTTP API, enabled by setting SGLANG\_RUST\_SERVER=1. Compatibility rules tighten significantly: settings SGLang cannot honor now stop the server or return a 4xx instead of being silently adjusted, all flags and environment variables deprecated during 0.5 are removed, and administrative routes require a dedicated --admin-api-key that is kept out of logs. Performance gains include up to 59 % additional throughput per GPU for DeepSeek-V4.1-Flash PD serving on GB300, 36–49 % faster first-token latency on 4× B300 with long shared prefixes, and 5.6× multi-LoRA output throughput on Llama-3.1-70B across 2× H200 with pipeline parallelism. Twelve new models \(including Kimi-K3.1-Pro and ERNIE-5.5-Flash\) are added, along with initial Cambricon MLU support, broader T-Head SAIL PPU coverage for MLA models, and the ability to serve DeepSeek-V4-Flash \(167 GB checkpoint\) at roughly 14 tok/s on a single 16 GB RTX 5070 Ti with 62 GB of system RAM via Paged Experts. The project commits to a deprecation-before-removal policy for 1.x interfaces and labels the Rust server and unified-memory pool as experimental, with a formal written compatibility policy still forthcoming.

#### Background

SGLang is an open-source large-language-model serving framework developed under the LMSYS/SGLang project, providing high-throughput inference for autoregressive and multimodal models with features such as Radix-Attention prefix caching, speculative decoding, and multi-GPU tensor/pipeline parallelism. The 0.5.x series introduced PD-disaggregated serving, multi-LoRA support, and a growing model catalog; v1.0.0 is the first stable major release on the 1.x line and marks the point at which the project formalizes its interface-stability guarantees.

**Tags**: `#LLM inference`, `#open source`, `#major release`, `#Rust`, `#performance`

---

<a id="item-tech-news-2"></a>
### [Chrome to Stop Trusting Popular HTTPS Certificates Starting March](https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/) ⭐️ 8.0/10



rss · Ars Technica · Dec 4, 20:09

#### Summary

Google is accelerating its post-quantum HTTPS transition, with Chrome set to stop trusting widely used existing TLS certificates beginning in March. The change will force a large-scale upgrade across web security infrastructure, directly affecting virtually every site operator and security team that relies on currently trusted certificate chains. According to Ars Technica&\#x27;s Ryan Whitwam, Google is &quot;suddenly hitting the gas&quot; on the post-quantum migration. The accelerated timeline signals an industry-wide event requiring concrete action from web developers and administrators to adopt post-quantum-compatible certificates. The available source material is brief, so the specific certificate authorities, key types, and transitional timelines beyond the March deadline are not detailed.

#### Post-quantum TLS context

ECDSA P-256 \(secp256r1\) is one of the two dominant key types in today&\#x27;s TLS infrastructure; P-256 CA chains alone accounted for 27.5 % of new certificates in November 2026, and P-256 together with RSA-2048 cover nine in ten new certs \(tool-1-2\). NIST finalized its first post-quantum cryptography \(PQC\) standards in 2024, including ML-KEM \(standardised as FIPS 203\), which are designed to resist attacks from sufficiently advanced quantum computers on the elliptic-curve and RSA mathematics underpinning current TLS \(tool-3-1, tool-3-2\). Deploying PQC at scale in TLS requires new certification mechanisms such as Merkle Tree Certificates, and on 2 December 2026 a coalition of Amazon, Apple, Cloudflare, Google, Microsoft, OpenAI, Anthropic and Oracle publicly backed a US-government call for an accelerated industry-wide migration \(tool-1-3, tool-2-2\).

<details><summary>References</summary>
<ul>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">9 in 10 new TLS certificates use P-256 or RSA-2048 | ctlogs.dev</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">9 in 10 new TLS certificates use P-256 or RSA-2048 | ctlogs.dev</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML-KEM - Wikipedia</a></li>
<li><a href="https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards">NIST Releases First 3 Finalized Post-Quantum Encryption ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum-cryptography`, `#chrome-security`, `#tls-certificates`, `#web-infrastructure`, `#browser-standards`

---

<a id="item-tech-news-3"></a>
### [Google and Mozilla to Deprecate Widely Used Cryptographic Standard After NSA Warning](https://news.google.com/rss/articles/CBMiwwFBVV95cUxPdlhrUk1LMmZsTE0zbDVVZzQzNlhRTmVBNE5QVkVnd3VlS1RCSXBKYnRhOXlnUGhmWWpzWGZhajRzM0JXOUVrM19uVnJCeVp3aWJkR2xTM1N4NVpuZHdLSktiOXRfaWhXX1RLVE5sTVZLbks4OU5aSEt2UWt4UWtIWEJzZ2t2alV3eXJTUHlBd1VhZnlQSU1EMVJKeVdlc0hhTXBOVFpUdG1aZ1EtaGlONHk5Z1pwSWd6RW85RUxudnZOVlk?oc=5) ⭐️ 8.0/10



rss · Google News \(Tech\) · Dec 5, 00:04

#### Summary

Google and Mozilla have announced plans to deprecate a widely used cryptographic standard in response to a security warning issued by the U.S. National Security Agency. The joint move by two of the largest platform vendors signals a significant shift in how the industry approaches encryption and TLS infrastructure. The decision is expected to carry broad implications for software engineering, cryptographic tooling, and the wider TLS ecosystem. The involvement of both major browser-engine vendors alongside a government agency elevates the urgency of the change for security professionals and infrastructure maintainers. Engineers working with affected systems should plan for migration timelines and compatibility constraints as the deprecated standard is phased out across the web.

#### Background: Digital Certificates and Cryptographic Standards

Digital certificates underpin TLS \(Transport Layer Security\), the protocol that encrypts web traffic and verifies a site&\#x27;s identity; browsers such as those made by Google and Mozilla rely on widely deployed signature algorithms to validate these certificates and prevent users from being redirected to malicious sites \(tool-1-1\). Cryptographic standards are typically defined by bodies such as NIST and the IETF, and their deprecation triggers a multi-year transition across operating systems, libraries, servers, and browser code. An NSA security warning about a specific algorithm&\#x27;s vulnerability elevates urgency because the agency&\#x27;s guidance often preempts large-scale breaches; NIST issued a related statement in December 2026 noting that recent research highlights the need to move to the latest available cryptography \(tool-1-3\).

<details><summary>References</summary>
<ul>
<li><a href="https://finwire.io/news/stock-markets-news/google-mozilla-move-to-ditch-widely-used-cryptographic-standard-after-nsa-warning">Google , Mozilla move to ditch widely used cryptographic standard ...</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on Cryptographic ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security standards`, `#industry policy`, `#TLS`, `#open source`

---