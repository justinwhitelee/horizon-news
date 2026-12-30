---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 177 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [AI 辅助发现 glibc 26 年本地提权漏洞，可无密码获取 root](#item-tech-news-1) ⭐️ 9.0/10
2. [Linux 默认配置下 ConfusedTCP 远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [AI 辅助发现 glibc 26 年本地提权漏洞，可无密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10



hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

#### 摘要

研究人员通过 AI 辅助漏洞挖掘发现了一个存在于 glibc 中长达 26 年的本地提权漏洞，攻击者可无需密码、在未认证情况下获取 root 权限，影响几乎所有 Linux 系统。该漏洞的利用链条涉及 glibc 环境变量黑名单遗漏 OUTPUT\_CHARSET 变量、字符集名称接受可编程替换规则、字符集忽略未知选项（攻击者借此注入字节）、以及以 NUL 分隔的字符串列表在 UTF-7 编码后 NUL 变为 +AA 导致长度计算错误等多重缺陷。这一发现凸显了 AI 在关键系统库安全审计方面的突破能力，也暴露了人类代码审查在数十年间未能识别该漏洞的根本原因。该文章在 Hacker News 上获得 806 个点赞和 327 条讨论，引发广泛技术关注。

#### 背景：glibc 字符集处理与本地提权

glibc（GNU C 库）是几乎所有 Linux 发行版的基础运行时，负责字符串操作、环境变量解析和字符集（charset）转换等核心服务。本次漏洞（CVE-2026-136270）位于 glibc 约 2000 年引入的字符集处理路径中：当 setuid 程序（即 AT\_SECURE 模式）运行时，若环境变量 OUTPUT\_CHARSET 被设为 UTF-7，格式字符串注入可令任意本地用户无需密码即可提权至 root（CVSS 7.8）。攻击的关键在于 UTF-7 编码将 NUL 字节改写为 &quot;+AA&quot;，从而改变字符串长度计算，使 glibc 内部对受保护环境变量名称的黑名单过滤被绕过。

#### 社区讨论

社区讨论中，多位用户指出字符串操作是此类漏洞的根本原因，并逐条列举了漏洞链条中多处不必要的字符串处理。部分用户认为 AI 辅助漏洞发现将加速 glibc、GCC、LLVM 等基础组件被更安全替代品取代的进程，也有人借此讨论 GrapheneOS 对桌面 Linux 栈的既有批评。另有用户提到文章未提供 exploit.py 脚本，因此无法自行验证漏洞的实际可利用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/cve-2026-136270-centos-7">CVE-2026-136270: 26 - Year - Old glibc Root Flaw on CentOS 7</a></li>

</ul>
</details>

**标签**: `#glibc-vulnerability`, `#linux-security`, `#ai-vulnerability-discovery`, `#local-privilege-escalation`, `#c-library-bugs`

---

<a id="item-tech-news-2"></a>
### [Linux 默认配置下 ConfusedTCP 远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10



hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

#### 摘要

ConfusedTCP 是 Linux TCP 栈中存在的一个可远程利用的内核内存破坏漏洞，在默认配置下即可触发，于 2026 年 12 月 29 日通过 oss-security 邮件列表公开披露。社区讨论指出该漏洞与 IPv6 代码路径相关，内核 7.4 版本不受影响。披露者 agusnicco 同时发布了详细技术分析文档（agus.red/ConfusedTCP），并给出了一条基于 iptables 的临时缓解命令，用于在修补前丢弃特定 ICMP 不可达报文。由于 Linux 是服务器、云基础设施和嵌入式设备的主流操作系统，默认配置下即存在的远程内核内存破坏影响面极广，属于高严重度且时效性强的安全事件。

#### 背景

Linux 内核 TCP/IP 协议栈默认启用双栈套接字（AF\_INET6 且未设置 IPV6\_V6ONLY），使同一监听端点可同时处理 IPv4 与 IPv6 数据包，这种设计为类型混淆（type confusion）类漏洞提供了攻击面。类型混淆指内核将一种协议族的数据结构误当作另一种来解析，可导致越界读写等内存损坏；ConfusedTCP 无需竞态条件即可在出厂默认配置下被远程未认证攻击者触发。该漏洞由安全研究员 Juan Agustin Niccolini 于 2026 年 12 月 29 日通过 oss-security 邮件列表披露，该列表是 Linux 内核安全漏洞的长期权威发布渠道。

#### 社区讨论

讨论中，OpenBSD 曾主动移除 IPv4 复用 IPv6 套接字的设计，被引为通过削减功能来降低内核复杂度的预防性案例；有开发者指出邮件列表原文中 iptables 缓解命令因文本渲染问题被截断，并补充了正确的完整命令。部分评论者担忧大型代码库在超出一定规模后修补单个漏洞会引入新缺陷，陷入&\#x27;补丁的补丁&\#x27;循环；另有评论者质疑此类漏洞为何往往在补丁发布后才公开，并对&\#x27;7.4 不受影响&\#x27;这一限定条件表达了关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840)</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840) - agus.red</a></li>
<li><a href="https://explainx.ai/blog/confusedtcp-cve-2026-157840-linux-kernel-remote-memory-corruption-ipv6-llm-variant-analysis-december-2026">ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block ...</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security`, `#tcp-stack`, `#vulnerability`, `#open-source`

---