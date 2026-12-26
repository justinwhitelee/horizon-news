---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 130 items, 1 important content pieces were selected

---

**Technology News**
1. [Reported Root Backdoor Found in Debian&\#x27;s anacron Package by Google](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported Root Backdoor Found in Debian&\#x27;s anacron Package by Google](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10



telegram · zaihuapd · Dec 25, 04:40

#### Summary

Google&\#x27;s security team reported discovering a root-level backdoor in Debian&\#x27;s anacron package, affecting versions 2.3-46 through 2.3-53, during a routine package audit. The team stated the backdoor had been embedded since December 2025, concealed within a bug-fix code update, and allowed an attacker to execute a specific 4 KB payload with root privileges. The payload&\#x27;s exact contents remain unknown, though the team speculated it was designed to load additional code. The team confirmed the backdoor was functional through local verification before notifying Debian on December 23. The report was disseminated via the oss-security mailing list, and the account was relayed through a secondary Telegram channel. If confirmed, this incident represents a significant supply-chain security event affecting a widely used open-source Linux distribution, with root code execution capability on any system running the vulnerable anacron versions.

#### Background

Anacron is a system-level batch job scheduler in Linux, packaged by Debian and its derivatives, that executes scheduled tasks with root privileges. The vulnerability is tracked as CVE-2026-159651; the backdoor allows a specific 4 KB payload, identified by a known SHA-256 hash, to be executed in that root context. According to Tenable, affected versions reached Kali Linux and shipped with Ubuntu 26.10 Desktop, while Debian&\#x27;s stable and Ubuntu&\#x27;s LTS releases are not impacted.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#debian`, `#supply-chain-attack`, `#open-source`, `#root-exploitation`

---