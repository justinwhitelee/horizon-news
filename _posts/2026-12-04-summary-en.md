---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 204 items, 3 important content pieces were selected

---

**Technology News**
1. [Cloudflare Commits to Full Post-Quantum Migration by 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Qwen4-35B-A3B Released for Local Deployment with Frontier-Level Benchmarks](#item-tech-news-2) ⭐️ 8.0/10
3. [Amazon Unveils Trainium4, Trainium3SR, Graviton5, and Ergo at Re:Invent 2026](#item-tech-news-3) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Cloudflare Commits to Full Post-Quantum Migration by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10



hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

#### Summary

Cloudflare announced Project Quantum Leap, a commitment to complete a full post-quantum cryptography migration by 2027. The initiative was prompted by what Cloudflare&\#x27;s CEO characterized as a compromise of RSA and Elliptic Curve cryptography, with the guidance that anything relying on those schemes should be assumed broken. Because Cloudflare terminates TLS for a large share of global web traffic, the migration has direct implications for system architects and developers who depend on its edge network. No purpose-built quantum computer currently exists, a fact that has complicated the public framing of the threat. The announcement generated a high-engagement Hacker News thread \(865 points, 429 comments\) in which participants debated whether post-quantum algorithms address the correct threat vector and how the commitment interacts with non-quantum cryptographic risks.

#### Why post-quantum urgency has accelerated

Post-quantum cryptography \(PQC\) refers to a family of cryptographic algorithms designed to resist attacks from both classical and quantum computers; NIST began standardizing such schemes in the early 2020s so that internet infrastructure could migrate before large-scale quantum machines arrive. The specific urgency behind Cloudflare&\#x27;s two-year deadline pull-forward \(from 2029 to 2027\) is twofold: Cloudflare&\#x27;s CEO confirmed an apparent compromise of classical RSA and Elliptic Curve cryptography, and in July 2026 Anthropic researchers disclosed that AI-assisted analysis had found new attacks that significantly weaken HAWK, a NIST-standardized post-quantum digital signature scheme, by solving a 14-year-old mathematical problem that had underpinned it. A newly formed group called the Cryptography Incident Review Group has since reviewed the implications of that disclosure for the broader PQC ecosystem.

#### Community Discussion

A recurring concern was that post-quantum schemes were engineered to resist quantum algorithms such as Shor&\#x27;s, so commenters questioned whether they are a meaningful countermeasure against the apparent classical or AI-driven cryptanalysis that triggered the migration. Others warned against complacency among non-Cloudflare users and emphasized that decentralized, independent cryptographic hardening remains necessary. A linked essay by a cryptography researcher raised additional skepticism about the integrity of standardization processes, urging readers to approach the announcement with a healthy dose of caution.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/">Anthropic AI reveals major weakness in encryption that ...</a></li>
<li><a href="https://www.reuters.com/technology/anthropic-plans-announcement-around-security-post-quantum-encryption-sources-say-2026-11-30/">Anthropic says mathematical find raises questions about some ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cloudflare`, `#cryptographic security`, `#infrastructure`, `#TLS migration`

---

<a id="item-tech-news-2"></a>
### [Qwen4-35B-A3B Released for Local Deployment with Frontier-Level Benchmarks](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10



hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

#### Summary

The Qwen team released Qwen4-35B-A3B, a large open-weight model now available on Hugging Face, designed to run competitively on high-end consumer and workstation hardware. The model supports a 1M-token context window along with vision and video inputs, and benchmarks place it at 25 on the Artificial Analysis Intelligence Index v5.0.2, just behind Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28. On an NVIDIA RTX 6000 MaxQ \(96 GB\) with NVFP4 quantization and DFlash2 scheduling, users report 438 tokens/second at 4 lanes over 1M context, dropping to 359 t/s under FP8, with accuracy loss from quantization described as within measurement error. The release also drew attention to image-to-HTML generation, where community tests position it as the first local model to approach state-of-the-art output on structured front-end tasks. Analysts in the comments see the model as a strong candidate to spawn a fine-tuning ecosystem comparable to the one built around Qwen3.8-27B, while Unsloth has already published quantized GGUF weights and analysis charts to lower the entry barrier for local deployment.

#### Background

Qwen \(Tongyi Qianwen\) is a large-language-model family developed by Alibaba&\#x27;s Qwen team. The Qwen 4 series, released in December 2026, builds upon Qwen3.8-Flash-Next and shares the architecture of Qwen 4-Max, an ultra-sparse flagship model designed for long-horizon agentic applications and efficient inference. The &\#x27;35B-A3B&\#x27; designation denotes a sparse-mixture-of-experts architecture with 35 billion total parameters but only approximately 3 billion active per token, a design choice that allows the model to run on a single high-end GPU such as an RTX-6000 MaxQ while maintaining near-frontier quality. Earlier open releases in the Qwen line, such as Qwen3.8-27B, spawned an active fine-tuning cottage industry, making the community&\#x27;s interest in this release&\#x27;s local usability and fine-tuning potential a continuation of an established pattern.

#### Community Discussion

Commenters broadly agree that Qwen4-35B-A3B marks a turning point for practical local-model use, with multiple users confirming &gt;100 t/s single-client throughput on RTX 6000-class GPUs and praising the image-to-HTML results. However, several practitioners note that coding quality is &quot;quite good&quot; yet falls short of Qwen-3.8-Flash-Next on complex multi-step prompt adherence, and the AA Intelligence Index score still lags behind both Mistral Large 4 and Qwen3.8-Flash-Next. The prevailing view is that the model&\#x27;s value lies less in raw benchmark parity with frontier systems and more in making near-frontier capability accessible on a single high-end GPU, opening a window for a new fine-tuning cottage industry.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QwenLM/Qwen4">GitHub - QwenLM/ Qwen 4 : Qwen 4 is the foundation model developed...</a></li>
<li><a href="https://www.qwencloud.com/models/qwen4-35b-a3b?region=ap-southeast-1">Qwen 4 - 35 B - A 3 B - QwenCloud</a></li>

</ul>
</details>

**Tags**: `#Qwen model release`, `#local LLM deployment`, `#AI benchmarks`, `#open-source models`, `#large language models`

---

<a id="item-tech-news-3"></a>
### [Amazon Unveils Trainium4, Trainium3SR, Graviton5, and Ergo at Re:Invent 2026](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10



rss · Semianalysis · Dec 4, 04:01

#### Summary

At AWS Re:Invent 2026, Amazon announced a multi-chip family under its Annapurna Labs division, including Trainium4, Trainium3SR, Graviton5, and Ergo. Trainium4 is positioned as the next-generation AI training accelerator, while Trainium3SR targets low-latency inference, marking what SemiAnalysis characterizes as Amazon&\#x27;s entry into the low-latency arena. Graviton5 represents the next iteration of Amazon&\#x27;s ARM-based server CPU, and Ergo is another chip in the lineup whose specific role was not further detailed in the available coverage. The breadth of the announcement—spanning training accelerators, inference chips, and general-purpose CPUs—underscores Amazon&\#x27;s strategy of vertically integrating silicon across its cloud infrastructure to control cost and performance for both internal workloads and external customers.

#### Annapurna and Trainium Context

Annapurna Labs is Amazon&\#x27;s in-house silicon design division, responsible for the Trainium chips used for AI training and inference workloads and the Graviton ARM-based server CPUs that underpin general-purpose AWS compute. The Trainium3SR variant is positioned specifically for low-latency inference, targeting real-time scenarios such as agentic AI workflows where fast token generation is a key constraint. At the same re:Invent event, Amazon unveiled Ergo, an open-weight AI model designed for coding and multi-step agentic tasks, with a combined Trainium 3 and Trainium 3 SR system reported to achieve up to 2,200 tokens per second.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mexc.com/crypto-pulse/article/amazon-ergo-ai-model-explained-196534">Amazon Ergo AI Model Explained: What 2,200... | MEXC Crypto Pulse</a></li>

</ul>
</details>

**Tags**: `#AWS Annapurna`, `#AI Infrastructure`, `#Custom Silicon`, `#Cloud Hardware`, `#Inference Chips`

---