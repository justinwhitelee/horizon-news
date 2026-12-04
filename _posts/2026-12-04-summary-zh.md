---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 204 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Cloudflare 宣布 2027 年全面后量子迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [Qwen4-35B-A3B 开源模型发布及本地部署实践](#item-tech-news-2) ⭐️ 8.0/10
3. [AWS Re:Invent 2026：亚马逊发布 Trainium4、Graviton5 等新一代自研芯片](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Cloudflare 宣布 2027 年全面后量子迁移](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10



hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

#### 摘要

Cloudflare 宣布&quot;Project Quantum Leap&quot;计划，承诺在 2027 年前全面完成后量子密码学迁移。该举措的直接诱因是其 CEO 公开确认 RSA 和椭圆曲线（Elliptic Curve）密码体系已被攻破，并建议用户&quot;假设所有使用 RSA 或椭圆曲线密码学的内容均已泄露&quot;。这一声明使 Cloudflare 成为率先在核心基础设施层面推进全量后量子切换的主要互联网服务商，对依赖 TLS 的软件工程师和系统架构师有直接影响。在 Hacker News 的高热度讨论（865 分、429 条评论）中，一个核心分歧是：后量子算法的设计目标是抵抗 Shor 等量子算法，而非 AI 驱动的密码分析；若实际威胁来自 AI 而非量子计算机，单纯切换到后量子方案未必构成充分保护。同时有评论提及 Anthropic 的研究表明某些后量子算法的强度低于此前预期，进一步加剧了社区对迁移路线合理性的质疑。

#### 背景：后量子密码学与 AI 加速的密码分析

后量子密码学（PQC）是为抵抗量子计算机（尤其是 Shor 算法对 RSA 和椭圆曲线密码的威胁）而设计的新一代加密方案，IETF 和 NIST 已逐步推进其标准化。2026 年 7 月，Anthropic 研究团队利用 AI 加速的密码分析方法，发现了对 HAWK 等后量子数字签名方案的改进攻击，并揭示了一个存在约 14 年的底层数学问题，使部分原本被认为可抵御量子攻击的 PQC 算法安全性受到质疑。Cloudflare 作为承载全球大量网站流量的互联网基础设施提供商，其 TLS 层直接影响数百万终端用户的通信安全，过去近十年一直推动行业向 PQC 迁移，此次将全面落地时间从 2029 年提前至 2027 年。

#### 社区讨论

社区普遍肯定 Cloudflare 的行动方向，但对&quot;后量子&quot;这一限定词的有效性提出实质性质疑：若真正威胁是 AI 而非量子计算，后量子方案未必能解决核心问题，AI 同样可能发现后量子算法中的未知弱点。另有评论引用密码学家 Dan Boneh 的文章，警示标准化机构（NSA/IETF）存在引入弱算法的风险，后量子迁移需配合对标准化流程的独立审视。部分用户强调，不依赖 Cloudflare 的去中心化站点不应因这一宣布而放松自身安全投入，去中心化与安全应作为并行优先事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cloudflare`, `#cryptographic security`, `#infrastructure`, `#TLS migration`

---

<a id="item-tech-news-2"></a>
### [Qwen4-35B-A3B 开源模型发布及本地部署实践](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10



hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

#### 概要

Qwen 团队在 Hugging Face 发布了 Qwen4-35B-A3B，这是一款可在高端本地硬件上部署的大型开源模型，在 Artificial Analysis 智能指数 v5.0.2 中获得 25 分，接近 Mistral Large 4（26 分）和 Qwen3.8-Flash-Next（28 分）。实际部署方面，使用 RTX 6000 MaxQ 96GB 搭配 NVFP4 量化与 DFlash2（4 通道），可实现 1M 上下文、438 tokens/s 的推理速度，并支持视觉与视频输入；FP8 量化下约为 359 tokens/s，NVFP4 精度损失在测量误差范围内。该模型定位已进入&quot;小型企业&quot;级部署门槛，Unsloth 已同步提供 GGUF 量化权重及量化分析图表，方便社区选择适合的精度版本。结合 Qwen3.8-27B 曾催生大量微调生态的先例，社区预期 Qwen4-35B-A3B 在同等规模和智能水平下具备类似微调应用潜力。本次发布在 Hacker News 上获得 749 点和 167 条评论，引发大量本地部署实测与基准讨论。

#### 背景

Qwen（通义千问）是阿里巴巴旗下的开源大模型系列，Qwen 4 系列沿用了其旗舰模型 Qwen 4-Max 的架构与训练方法，专为长程智能体应用和高效推理设计。

#### 社区讨论

社区普遍对本地部署速度感到印象深刻，认为 RTX 6000 单卡超过 100 tokens/s（单客户端）标志着本地模型真正具备实用性；一位用户评价其编码能力&quot;相当不错&quot;，并指出这是首个能较好完成复杂图像转 HTML 任务的本地模型。主要分歧在于与旗舰 Qwen-3.8-Flash-Next 的对比：有用户指出在复杂任务指令遵循方面 Qwen4-35B-A3B 仍有明显差距，&quot;完全不在一个级别&quot;。此外，部分社区成员期待 Qwen 后续推出更小稠密模型以进一步降低部署门槛。

**标签**: `#Qwen model release`, `#local LLM deployment`, `#AI benchmarks`, `#open-source models`, `#large language models`

---

<a id="item-tech-news-3"></a>
### [AWS Re:Invent 2026：亚马逊发布 Trainium4、Graviton5 等新一代自研芯片](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10



rss · Semianalysis · 12月4日 04:01

#### 要点

亚马逊在 2026 年 AWS Re:Invent 大会上集中发布了多款新一代 Annapurna 自研芯片，涵盖训练、推理及通用计算三大方向。其中 Trainium4 面向下一代 AI 训练负载，Trainium3SR 则定位于低延迟推理场景，Graviton5 为新一代 ARM 服务器 CPU，此外还推出了 Ergo 芯片。此次发布的广度——从大规模训练到超低延迟推理再到通用 ARM 算力——表明亚马逊正加速构建覆盖 AI 基础设施全栈的自研硅片体系，进一步削弱对通用 GPU 及第三方芯片的依赖。Trainium3SR 的&quot;低延迟&quot;定位尤其值得推理侧工程师关注，意味着云端推理服务的尾延迟和首 token 响应时间有望显著缩短。

#### 背景：Annapurna 产品线与 AWS re:Invent

Annapurna Labs 是亚马逊的自研芯片设计部门，负责为 AWS 云基础设施开发 Trainium（AI 加速器）与 Graviton（ARM 服务器处理器）等定制硅片产品线。AWS re:Invent 是亚马逊每年举办的旗舰开发者大会，历来是云服务新硬件与新模型发布的核心舞台。Trainium3SR 在 Trainium 3 基础上面向低延迟推理场景优化，据报道结合 Trainium 3 系统可达成最高约 2,200 tokens/s 的吞吐；Ergo 则是亚马逊于 2026 年 12 月 1 日在大会上发布的开放权重 AI 模型，主要面向编码、软件工程及多步骤智能体工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mexc.com/crypto-pulse/article/amazon-ergo-ai-model-explained-196534">Amazon Ergo AI Model Explained: What 2,200... | MEXC Crypto Pulse</a></li>

</ul>
</details>

**标签**: `#AWS Annapurna`, `#AI Infrastructure`, `#Custom Silicon`, `#Cloud Hardware`, `#Inference Chips`

---