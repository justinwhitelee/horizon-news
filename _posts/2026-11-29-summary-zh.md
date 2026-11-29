---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 123 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [头部 AI 实验室或发现 RSA 多项式破解算法](#item-tech-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [头部 AI 实验室或发现 RSA 多项式破解算法](https://www.nature.com/articles/d41586-026-03875-6) ⭐️ 9.0/10



telegram · zaihuapd · 11月28日 16:41

#### 概要

Nature 报道称，多名计算机科学家透露，部分头部 AI 实验室可能已发现能在多项式时间内破解 RSA 及同类公钥密码体系的算法，但该消息目前尚未得到正式证实。理论计算机科学家 Scott Aaronson 表示，他相信某家实验室确实取得了重大突破，但对具体细节仍无法确认。公钥密码技术是网上银行、电子签名和私人通信等现代数字安全基础设施的核心，若该算法属实且可高效运行，将对全球信息安全体系构成根本性威胁。即使算法确实存在，实际威胁程度仍取决于破解的覆盖范围和运行效率。值得注意的是，Anthropic 和 OpenAI 本周公布的理论研究成果提示，许多同类计算难题可能仍难以高效求解，这一结论与上述传闻形成对照，也为事件走向增添了不确定性。

#### 背景：RSA 与公钥密码体系

RSA 公钥密码体系的安全性建立在整数分解难题之上：将大整数分解为质因数目前没有已知的多项式时间算法，因此加密方可以高效地用两个大质数的乘积作为公钥，而攻击者若不知道其中任何一个质数就无法在合理时间内解密。若某实验室确实在多项式时间内找到了整数分解或等价地破解 RSA 的算法，则当前广泛部署的公钥加密、数字签名和 TLS 协议的安全性将受到根本性动摇。Scott Aaronson 是知名的理论计算机科学家，长期关注计算复杂性理论与密码学的交叉领域，他于 11 月 25 日发表博文警告新的数学成果可能影响现有密码体系，其判断在此背景下具有较高参考价值。Anthropic 近期还公布了在 zkSNARK（零知识简洁非交互式证明）方面的研究进展，表明前沿 AI 实验室确实在积极研究密码学相关课题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=8atIoX5v9no">OpenAI and Anthropic’s Unconfirmed RSA “Bombshell” - YouTube</a></li>
<li><a href="https://forklog.com/en/former-openai-employee-hints-at-ai-labs-breakthrough-in-rsa-encryption-vulnerability/">Former OpenAI Employee Hints at AI Labs ’ Breakthrough in RSA ...</a></li>
<li><a href="https://beincrypto.com/openai-anthropic-rsa-speculation-encryption-bitcoin/">Did OpenAI and Anthropic Just Break Encryption? What It Could Mean...</a></li>
<li><a href="https://beincrypto.com/openai-anthropic-rsa-speculation-encryption-bitcoin/">Did OpenAI and Anthropic Just Break Encryption? What It Could...</a></li>
<li><a href="https://www.anthropic.com/research">Research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#RSA cryptography`, `#AI breakthroughs`, `#public-key encryption`, `#computational complexity`, `#cybersecurity`

---