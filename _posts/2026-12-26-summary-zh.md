---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 130 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [Debian anacron 软件包被曝植入 root 级后门](#item-tech-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 软件包被曝植入 root 级后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10



telegram · zaihuapd · 12月25日 04:40

#### 事件摘要

谷歌安全团队在审计 Debian 软件包时发现 anacron 包（版本 2.3-46 至 2.3-53）被植入 root 级后门，攻击者可借此以最高权限执行特定的 4 KB 载荷。团队称该后门自 2025 年 12 月起已存在，隐藏在一项错误修复代码中，载荷具体内容目前未知，推测其用途为加载额外代码。谷歌团队已在本地验证后门可用，并于 12 月 23 日将情况通报 Debian 维护团队。此消息经 oss-security 邮件列表发布；若后续得到 Debian 官方确认，将构成一起影响广泛使用的开源 Linux 发行版的严重供应链安全事件。

#### 背景

anacron 是 Linux 系统中一个类似 cron 的定时任务调度守护进程，由 Debian 以官方软件包形式分发，被广泛用于管理周期性批处理任务，因此是多数 Debian 系发行版（包括 Kali Linux 和 Ubuntu 桌面版）的默认组件。此次事件属于软件供应链攻击：攻击者将恶意后门植入受信任的官方软件包中，使其在常规更新流程中静默传播，难以通过普通签名或校验发现。该漏洞已被编号为 CVE-2026-159651；据 Tenable 与 BleepingComputer 报道，受影响版本曾随 Kali Linux 及 Ubuntu 26.10 Desktop 分发，但 Debian 稳定版和 Ubuntu LTS 版本不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE- 2026 -159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#debian`, `#supply-chain-attack`, `#open-source`, `#root-exploitation`

---