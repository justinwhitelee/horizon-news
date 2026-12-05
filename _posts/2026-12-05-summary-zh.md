---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 189 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [SGLang 1.0.0 发布：引入 Rust 服务栈与统一路由](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome 将于三月停止信任主流 HTTPS 证书](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 与 Mozilla 响应 NSA 警告弃用广泛使用的加密标准](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang 1.0.0 发布：引入 Rust 服务栈与统一路由](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10



github · Fridge003 · 12月4日 22:25

#### 概述

SGLang 开源 LLM 推理框架正式发布 1.0.0 版本，整合 0.5 系列全部功能并开启 1.x 兼容性规则。架构层面，新版引入实验性 Rust 前端服务栈（sglang-server，默认关闭，需设置 SGLANG\_RUST\_SERVER=1 启用）和 sgl-router 0.1.0 统一路由器，后者取代已移除的 sgl-model-gateway，支持 PD 分离部署。性能方面，DeepSeek-V4.1-Flash 在 GB300 上的 PD 分离部署单 GPU 吞吐量提升最高 59%，4×B300 长共享前缀场景首 token 延迟降低 36%–49%；Paged Experts 磁盘分页机制使 167 GB 的 DeepSeek-V4-Flash 可在单张 16 GB RTX 5070 Ti 配 62 GB 内存上以约 14 tok/s 运行。兼容性方面，0.5 中曾被静默忽略或调整的配置项现在会在启动时拒绝或返回 4xx 错误，已废弃选项被移除，管理路由需独立的 --admin-api-key 鉴权。本次版本累计合并 1835 个 PR，来自 418 位贡献者，新增 Kimi-K3.1-Pro、ERNIE-5.5-Flash 等 12 个模型支持及寒武纪 MLU 平台适配。

#### 背景

SGLang 是 LMSYS 社区主导的开源 LLM 推理与服务框架，广泛用于大语言模型的生产部署，0.5 系列是其此前的主要开发线。1.0 版本标志着框架进入正式稳定期，引入明确兼容性策略：已废弃的接口须经一个 1.x 版本发出警告后方可移除，实验性功能须标注并附带测试覆盖后方可转正。

**标签**: `#LLM inference`, `#open source`, `#major release`, `#Rust`, `#performance`

---

<a id="item-tech-news-2"></a>
### [Chrome 将于三月停止信任主流 HTTPS 证书](https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/) ⭐️ 8.0/10



rss · Ars Technica · 12月4日 20:09

#### 概要

据 Ars Technica 报道，Google 正在加速推进后量子 HTTPS 过渡，Chrome 浏览器计划从明年三月起停止信任当前广泛使用的 HTTPS 证书。这一举措要求几乎所有网站运营者和安全团队进行大规模证书升级，以适配后量子密码学方案。该时间表的提前反映了 Google 对量子计算威胁的应对策略，意味着依赖传统 RSA 或 ECC 签名的网站必须迁移至兼容后量子算法的证书体系。目前文章篇幅有限，具体涉及的证书类型、过渡窗口期及兼容回退机制等细节尚待后续披露。

#### 背景：后量子密码学迁移与 P-256 证书的现状

ECDSA P-256（secp256r1）是当前 Web 上最通用的 TLS 证书密钥类型之一，据 ctlogs.dev 数据，截至 2026 年 11 月约九成新颁发的 TLS 证书使用 P-256 或 RSA-2048。为应对未来量子计算机对现有公钥密码体系的威胁，NIST 于 2024 年 8 月发布了首批三项最终后量子密码学（PQC）标准（包括 ML-KEM，编号 FIPS 203）；2026 年 12 月 2 日，Amazon、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 和 Anthropic 等公司亦公开支持美国政府加快向 PQC 迁移的倡议。Chrome 计划停信 P-256 CA 密钥，被视为向基于 Merkle 树证书（MTC）的后量子 TLS 认证机制全面过渡的关键节点，Cloudflare 等基础设施厂商也已在 2026–2027 年间完成内部 PQC 支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid...</a></li>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">9 in 10 new TLS certificates use P-256 or RSA-2048 | ctlogs.dev</a></li>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://ctlogs.dev/blog/post-quantum-tls-certificates">9 in 10 new TLS certificates use P-256 or RSA-2048 | ctlogs.dev</a></li>
<li><a href="https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards">NIST Releases First 3 Finalized Post-Quantum Encryption ...</a></li>

</ul>
</details>

**标签**: `#post-quantum-cryptography`, `#chrome-security`, `#tls-certificates`, `#web-infrastructure`, `#browser-standards`

---

<a id="item-tech-news-3"></a>
### [Google 与 Mozilla 响应 NSA 警告弃用广泛使用的加密标准](https://news.google.com/rss/articles/CBMiwwFBVV95cUxPdlhrUk1LMmZsTE0zbDVVZzQzNlhRTmVBNE5QVkVnd3VlS1RCSXBKYnRhOXlnUGhmWWpzWGZhajRzM0JXOUVrM19uVnJCeVp3aWJkR2xTM1N4NVpuZHdLSktiOXRfaWhXX1RLVE5sTVZLbks4OU5aSEt2UWt4UWtIWEJzZ2t2alV3eXJTUHlBd1VhZnlQSU1EMVJKeVdlc0hhTXBOVFpUdG1aZ1EtaGlONHk5Z1pwSWd6RW85RUxudnZOVlk?oc=5) ⭐️ 8.0/10



rss · Google News \(Tech\) · 12月5日 00:04

#### 摘要

据路透社报道，Google 和 Mozilla 计划弃用一项被广泛采用的加密标准，此举是在美国国家安全局（NSA）发出安全警告之后作出的。这一决定意味着两大主要平台厂商联合推动行业在加密方案上的重大转变，对 TLS 基础设施、加密工具链及依赖该标准的软件生态具有广泛影响。由于现有素材仅提供标题信息，被弃用的具体加密算法、时间线及迁移路径等细节尚无法确认。

#### 背景：加密标准与数字证书

数字证书是互联网信任链的核心组件，通过加密签名机制确保用户访问的是合法网站而非恶意站点，而支撑这一机制的加密算法标准会随计算能力的提升和密码学研究进展逐步暴露出弱点。美国国家安全局（NSA）与美国国家标准与技术研究院（NIST）定期发布关于现有加密体系安全性的评估与警告，提示机构及时迁移到更强的算法。当 Google 和 Mozilla 这类大型平台同时宣布弃用某项广泛采用的加密标准时，意味着该标准在主流浏览器和基础设施层面将不再被信任，依赖它的旧系统面临兼容性与安全性双重压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finwire.io/news/stock-markets-news/google-mozilla-move-to-ditch-widely-used-cryptographic-standard-after-nsa-warning">Google , Mozilla move to ditch widely used cryptographic standard ...</a></li>
<li><a href="https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security">NIST Statement on Implications of Recent Research on Cryptographic ...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security standards`, `#industry policy`, `#TLS`, `#open source`

---