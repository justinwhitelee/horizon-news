---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 170 items, 3 important content pieces were selected

---

**Technology News**
1. [Ansible Galaxy Registry Compromised in Supply-Chain Attack Affecting December Downloads](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 Ships Post-Quantum Cryptography, Removes SSH Compression](#item-tech-news-2) ⭐️ 8.0/10
3. [China Submits First National AI Law for NPC Initial Review](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Ansible Galaxy Registry Compromised in Supply-Chain Attack Affecting December Downloads](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10



hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

#### Summary

Ansible Galaxy, the official registry for Ansible collections and roles, suffered a confirmed security breach that constitutes a significant supply-chain attack across the DevOps and infrastructure community. The compromise was reported by security research firm lava.security, and the attack window traces back to December 7. Any organization that pulled collections directly from Ansible Galaxy or through a mirror or cache since that date is advised to verify the integrity of their installed packages. The incident carries broad impact because Ansible Galaxy serves as a central distribution channel for infrastructure-as-code content used in countless production environments. The Hacker News thread drew substantial engagement \(498 upvotes, 126 comments\) with practitioners sharing concrete audit procedures and emphasizing that package-manager repositories are among the highest-risk vectors in the current threat landscape.

#### Ansible Galaxy and the Automation Supply Chain

Ansible Galaxy is the official registry for Ansible, an open-source automation framework widely used across the industry for infrastructure provisioning, configuration management, and application deployment. Collections—versioned packages bundling roles, modules, and plugins—are published to the registry and distributed to tens of thousands of organizations, either directly or through mirrors and caching proxies. Because the registry is treated as a trusted source in the software supply chain, any compromise of its production infrastructure can propagate malicious code to every downstream consumer the moment they pull or update a collection.

#### Community Discussion

Commenters converged on the urgency of auditing installed collections for integrity, with one user cross-posting a step-by-step method to identify which packages, versions, and sources are present on a system via the Ansible forum. A secondary thread noted that generative AI may have enabled attackers to bypass security controls designed for pre-AI threat models, drawing an analogy to how the airplane rendered 2D perimeter defenses obsolete. Several practitioners also flagged broader infrastructure instability, mentioning a concurrent multi-day DigitalOcean/Paperspace outage, though the central consensus remained that package-manager repositories demand immediate defensive attention.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://www.newsnow.co.uk/h/Technology/Cyber+Security">Cyber Security News | Latest Hacks &amp; Breaches - NewsNow</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#devops`, `#security-breach`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 Ships Post-Quantum Cryptography, Removes SSH Compression](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10



hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

#### Summary

OpenSSH 10.7 is a major release of the de facto SSH protocol implementation that includes what the project calls an unprecedented number of bug fixes, some with security impact. In the 2.5 months between 10.6 and 10.7, more changes were committed than in the entirety of 2025. The release removes data compression from the SSH protocol layer, an architectural simplification that also eliminates a long-standing source of cryptographic padding-oracle vulnerabilities. It additionally introduces the OpenSSH project&\#x27;s initial post-quantum cryptography measures, addressing growing uncertainty about the long-term security of classical Finite Field and Elliptic Curve cryptography in 256-bit prime fields. For anyone operating Unix/Linux infrastructure, the combination of security patches, protocol-layer simplification, and quantum-resistant key exchange makes this one of the most consequential OpenSSH releases in recent memory.

#### Background

OpenSSH is the reference implementation of the Secure Shell \(SSH\) protocol and the de facto standard for encrypted remote access and key management on Unix and Linux systems. Post-quantum cryptography \(PQC\) refers to public-key algorithms believed to resist attacks from large quantum computers, which would break widely deployed classical schemes such as RSA and elliptic-curve cryptography in small prime fields \(tool-1-1\). OpenSSH 10.7, released on December 28, 2026, marks the project&\#x27;s first concrete response to that cryptographic threat and also removes compression from the SSH transport layer, a long-standing protocol feature whose presence had raised separation-of-concerns and side-channel concerns \(tool-1-2, tool-1-3\).

#### Community Discussion

Commenters largely welcomed the removal of SSH-layer compression, with one noting it had long felt like a violation of separation of concerns before its cryptographic risks became well-known. Practical interest centered on distribution-level adoption: a commenter linked to an Ubuntu PPA offering an &quot;openssh-pq&quot; package \(based on 10.6p2\) for early post-quantum testing, while others asked whether a minimal, modern OpenSSH fork exists for small stacks paired with Tailscale. A recurring operational question was whether the shift back toward ECDSA reintroduces nonce-reuse risk on virtualized hosts, particularly around urandom initialization and virtio-rng configuration.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#post-quantum cryptography`, `#security`, `#protocol design`, `#Linux infrastructure`

---

<a id="item-tech-news-3"></a>
### [China Submits First National AI Law for NPC Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10



telegram · zaihuapd · Dec 28, 08:18

#### Summary

On December 28, 2026, the draft of the &quot;Law of the People&\#x27;s Republic of China on Artificial Intelligence&quot; was submitted for initial review at the 26th session of the Standing Committee of the 14th National People&\#x27;s Congress. The draft comprises 6 chapters and 81 articles, addressing AI development, governance, and international cooperation while reserving institutional space for industry-specific applications. Key structural provisions include a mandatory AI coordination mechanism, a full-lifecycle safety risk prevention and control system, a tiered and classified governance mechanism, and a dynamically adaptive regulatory framework. The draft also defines legal liability for entities that fail to fulfill safety obligations or whose actions result in safety risks or serious consequences. As China&\#x27;s first national-level AI law, it consolidates a comprehensive statutory framework from one of the world&\#x27;s largest AI markets, marking a significant shift from sectoral guidelines to unified legislation. The draft remains at the initial-review stage and has not yet been enacted.

#### Background

In China&\#x27;s legislative process, a bill submitted for initial review by the NPC Standing Committee typically undergoes two or three rounds of deliberation before final passage and presidential promulgation, so the current draft is not yet binding law. Prior to this comprehensive statute, China had relied on sectoral regulations such as algorithm and generative-AI guidance documents rather than a single overarching AI law.

**Tags**: `#AI regulation`, `#China policy`, `#legislative milestone`, `#governance`, `#technology law`

---