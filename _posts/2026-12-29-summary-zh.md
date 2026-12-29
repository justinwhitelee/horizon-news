---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 170 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册表遭供应链攻击](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7：记录性安全修复与后量子密码学初探](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案提请人大初次审议](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表遭供应链攻击](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10



hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

#### 事件概要

安全研究公司 Lava Security 确认 Ansible Galaxy——Ansible 官方集合与角色注册表——遭到重大安全入侵，构成一起供应链攻击。攻击自 2024 年 12 月 7 日起发生，任何在该日期之后直接或通过镜像、缓存从 Ansible Galaxy 下载或缓存集合的组织均可能受到影响。Lava Security 建议受影响组织立即验证已安装集合和角色的完整性，重点核对版本、安装路径、来源记录及安装日期。该事件在 Hacker News 上获得 498 个赞同和 126 条评论，引发 DevOps 与基础设施社区对软件供应链安全的广泛讨论。

#### 背景

Ansible Galaxy 是 Ansible 官方的自动化代码注册中心，DevOps 团队通过它下载和共享可复用的代码集合（collections）和角色（roles），用于管理大规模基础设施。对这类受信任注册中心的供应链攻击意味着恶意代码可通过官方渠道分发至大量下游用户，影响面远超单一系统。据 Lava 安全研究团队报告，攻击者利用一个零日漏洞入侵了 Ansible Galaxy 的生产基础设施，攻击行为自 12 月 7 日起开始影响下载用户，于 12 月 26 日被正式发现。

#### 社区讨论

评论者普遍将包管理仓库视为当前最高风险攻击面，并建议将自托管服务置于 VPN 之后以缩小暴露面。有实践者（andreashaerter）因原帖中代码片段被过滤，将排查指南（如何确认本机已安装集合的版本、路径与来源）交叉发布至 Ansible 官方论坛。另有讨论延伸至 AI 时代安全防御范式转变，以及同期 DigitalOcean Paperspace 平台持续多日中断等其他基础设施事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#devops`, `#security-breach`, `#infrastructure`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7：记录性安全修复与后量子密码学初探](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10



hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

#### 摘要

OpenSSH 项目发布了 10.7 版本，该版本包含前所未有的安全修复数量——在 10.6 与 10.7 之间仅 2.5 个月内提交的变更量超过了 2025 年全年总和。此次发布同时标志着 OpenSSH 对后量子密码学的初步响应，重点应对传统有限域密码学和 256 位素数域椭圆曲线密码学面临的不确定性。协议层面正式移除了 SSH 层压缩功能，简化了协议架构并消除了已知的加密安全隐患。对管理 Unix/Linux 系统和设计安全协议的用户而言，此版本在安全基础设施层面具有显著意义。

#### 背景

OpenSSH 是 Unix/Linux 系统中事实上的标准 SSH 实现，为远程登录、文件传输及隧道代理提供加密通信通道，是网络基础设施的核心组件。后量子密码学（Post-Quantum Cryptography, PQC）指旨在抵抗量子计算机攻击的公钥密码算法，目前被认为（但尚未数学证明）能在量子计算时代保持安全性 \[tool-1-1\]。本版是 OpenSSH 项目首次针对经典密码学——尤其是有限域密码和 256 位素数域椭圆曲线密码——面临的不确定性做出的架构级回应 \[tool-1-2\]。协议层移除压缩功能消除了此前压缩与加密交互带来的潜在安全隐患，同时简化了协议设计。

#### 社区讨论

社区普遍支持移除压缩层，有用户指出这一设计长期违反关注点分离原则。Ubuntu 方面已提供包含后量子功能的 openssh-pq 测试包（基于 10.6p2），但尚未跟进 10.7。另有用户询问在回归 ECDSA 后是否仍需关注 nonce 重用风险及虚拟机随机数源（如 virtio-rng）配置，也有人希望找到 OpenSSH 最小化现代子集以便在小规模部署中缩小攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#security`, `#protocol design`, `#Linux infrastructure`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案提请人大初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10



telegram · zaihuapd · 12月28日 08:18

#### 概要

2026 年 12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议进行初次审议，这是中国首部专门针对人工智能的国家法律。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，同时为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系。草案还对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任。作为处于初审阶段的草案，该法若最终通过，将从立法层面为中国这一全球主要人工智能市场建立综合监管框架，对产业合规、国际人工智能协调及全球 AI 治理格局具有显著影响。

**标签**: `#AI regulation`, `#China policy`, `#legislative milestone`, `#governance`, `#technology law`

---