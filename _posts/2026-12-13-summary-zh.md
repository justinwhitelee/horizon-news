---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 115 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 Lean 形式化证明：abc 猜想与扩展黎曼假设](#item-tech-news-1) ⭐️ 9.0/10
2. [AI 辅助 Lean 形式化证明推进广义黎曼猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [联发科 mt\_wifi 驱动 WPA2/WPA3 认证绕过及密钥恢复漏洞](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 Lean 形式化证明：abc 猜想与扩展黎曼假设](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10



hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

#### 概要

2026 年 12 月 11 日，OpenAI 在其公开数学仓库（github.com/openai/math）中新增 12 篇由内部模型生成的数学文稿，声称以 Lean 给出 abc 猜想、沙纽尔猜想（Schanuel&\#x27;s conjecture）以及扩展黎曼假设（ERH）的形式化证明，其中扩展黎曼假设蕴含经典黎曼假设。整组 Lean 证明约含 10 万行代码（不含 mathlib），其中 abc 相关部分约 2.7 万行、超越数论部分约 7 万行。文稿还提及该证明揭示了数论与张量欧氏几何之间的关联。12 月 7 日，数学家 Levent Alpöge 已宣布其与同事利用 Claude 对文稿所涉问题族（383、384）取得了结果，因此 OpenAI 的发布在不到三周内形成了对黎曼假设的第二条独立证明路径。若该形式化证明经社区验证成立，将是 AI 驱动数学研究与形式化验证领域的重大里程碑，但截至目前尚无法独立确认文稿内容的完整细节。

#### 背景

abc 猜想（又称 Oesterlé–Masser 猜想）是 1985 年由 Joseph Oesterlé 和 David Masser 提出的数论猜想，刻画三个正整数的加法结构与质数乘法之间的关系；证明该猜想将使数论中大量著名开放问题降格为推论。扩展黎曼假设（ERH）是经典黎曼假设的推广，涉及狄利克雷 L-函数非平凡零点的位置，对素数分布规律有深远影响。2026 年 11 月 20 日，数学家 Levent Alpöge 宣布借助 Claude 模型完成了黎曼假设及其推广形式的证明，以 Lean 形式化代码发布，随后 Lean 与 Mathlib 社区验证通过；约三周后 OpenAI 发布了独立路线的正式证明，形成了两条不同的验证路径。

#### 社区讨论

Hacker News 线程（557 分、523 条评论）中，多数讨论聚焦于两周内出现两条独立黎曼假设证明路径的罕见节奏，以及对 Levent Alpöge 提前宣布却未公开结果的质疑。有用户补充了 10 万行代码的构成细节（abc 约 2.7 万行、超越数论约 7 万行，不含 mathlib），并指出该批次还包含沙纽尔猜想等形式化结果。整体氛围既兴奋于 AI 形式化验证能力的跃升，也保持了&quot;尚未完成同行评审&quot;的审慎态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/delimitter/lean-and-mathlib-communities-certify-alpoges-proof-of-the-riemann-hypothesis-as-correct-40h">Lean and Mathlib communities certify Alpöge &#x27;s proof of the Riemann ...</a></li>
<li><a href="https://www.fourfoldai.com/post/artificial-superintelligence-did-claude-solve-the-riemann-hypothesis">Artificial Superintelligence: Did Claude Solve the Riemann Hypothesis ?</a></li>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.senkohome.com/unsolved-abc/">The ABC Conjecture : A Proof That Still Divides Math</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#number-theory`, `#ai-mathematics`, `#riemann-hypothesis`, `#lean`

---

<a id="item-tech-news-2"></a>
### [AI 辅助 Lean 形式化证明推进广义黎曼猜想](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10



hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

#### 概要

MIT 数学家页面（math.mit.edu/~drew/erh）公布了一项关于广义黎曼猜想（extended Riemann hypothesis）的 AI 辅助形式化证明尝试，该猜想将经典黎曼猜想推广至所有 Dirichlet L-函数，要求其非平凡零点均落在临界线 Re\(s\)＝1/2 上。证明工作据分析可能基于 Lean 定理证明器及 mathlib 数学库，但当前版本仍包含若干&quot;sorry&quot;占位语句，表明部分引理尚未被机器验证完整封闭，尚不构成严格意义上的完整形式化证明。该帖在 Hacker News 上获得 371 个赞同与 188 条评论，讨论焦点集中在 AI 辅助证明是否具备与人类证明同等的学术价值、&quot;sorry&quot;缺口是否使整个工作丧失证明效力，以及此类工作是否类似于软件开发中&quot;vibe coding&quot;的演进路径。有评论者提到 Anthropic 此前发布过黎曼猜想的 Lean 形式化验证项目（由 Andrew 团队主导），视本次进展为该方向的延续；另有讨论指出各实验室可能正围绕 mathlib 构建共享基础库，但出于公关考量未必公开协作。

#### 背景：扩展黎曼假设与 AI 形式化证明

扩展黎曼假设（ERH）是黎曼假设（关于黎曼 zeta 函数非平凡零点均位于临界线上）和广义黎曼假设的进一步推广，将研究对象扩展至 Dedekind zeta 函数、Hecke L-函数和 Artin L-函数等更一般的对象。2026 年 12 月初，Anthropic 数学家 Levent Alpöge 利用 Claude 完成了广义黎曼假设的 Lean 形式化证明（约 1700 万行代码，通过 Lean 内核检查）；三周后（12 月 12 日），OpenAI 发布了一篇 145 页论文，声称证明了任意数域上 Dedekind zeta 函数的扩展黎曼假设，并附带 Lean 验证代码。该验证基于 Lean v4.34.1 与 Mathlib，由 MIT 的 Andrew Sutherland 使用 Claude Code 运行检查，页面显示所有检查已完成。

#### 社区讨论

社区对 AI 生成证明的学术价值存在明显分歧：一方认为随着工具迭代，AI 辅助形式化证明将沿&quot;vibe coding&quot;的曲线从粗糙走向精致且对数学家可读；另一方则担忧形式化过程中引入的&quot;sorry&quot;缺口可能掩盖关键推理步骤，使证明丧失传统数学中逐层深化理解的智力价值。在验证可信度方面，有评论者指出若证明能通过多个 Lean 内核的交叉验证，其正确性置信度可接近百分之百，而当前版本中五处&quot;sorry&quot;仍是主要争议点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://math.mit.edu/~drew/erh/">The extended Riemann hypothesis: verification status</a></li>
<li><a href="https://ismailhakkieren.com/en/blog/levent-alpoge-claude-riemann-hypothesis-lean-proof">Anthropic Mathematician Levent Alpöge Claims Riemann Hypothesis ...</a></li>

</ul>
</details>

**标签**: `#AI formal verification`, `#Riemann hypothesis`, `#Lean theorem prover`, `#AI mathematics`, `#number theory`

---

<a id="item-tech-news-3"></a>
### [联发科 mt\_wifi 驱动 WPA2/WPA3 认证绕过及密钥恢复漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10



hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

#### 事件概要

安全研究人员 Mohammed al-Ramadany 于 2026 年 12 月 12 日在 oss-security 邮件列表披露了联发科 mt\_wifi 无线驱动中的多个漏洞，并在 GL.iNet GL-MT6000 路由器上验证成功。攻击者无需密码即可绕过 WPA2 或 WPA3 认证接入网络，可恢复 WPA3 的 SAE 会话密钥，亦可在未完成认证的情况下触发路由器重启（预认证拒绝服务）。WPS 无需处于启用状态即可利用该漏洞。研究人员表示其检查的所有固件版本均未修复上述缺陷。由于联发科 SoC 被全球大量消费级和企业级路由器及无线接入点广泛采用，该漏洞的实际影响范围极广，相关基础设施管理员需尽快关注补丁情况。

#### 背景

联发科（MediaTek）是全球主要的无线路由器和接入点芯片供应商，其 mt\_wifi 驱动被嵌入大量消费级与企业级路由固件中，覆盖范围极广。WPA3 协议的核心安全改进之一是以 SAE（Simultaneous Authentication of Equals，又称 Dragonfly）密钥交换取代 WPA2 的 PSK 四次握手，旨在抵抗离线字典攻击；若 SAE 会话密钥可被攻击者恢复，则 WPA3 的主要安全承诺将不复存在。早在 2016 年，安全研究员 Vanhoef 和 Piessens 便已在一台搭载联发科驱动的华硕路由器上演示了 WPA2 组密钥的恢复方法（发表于 USENIX Security），此后相关工具亦在开源社区流传，表明联发科驱动层面存在反复出现的无线安全缺陷。

#### 社区讨论

多位用户指出类似漏洞此前已在 Broadcom 家路由 Wi-Fi 协议栈中被发现（允许未认证远程代码执行，且 Broadcom 认为无需分配 CVE 编号），表明该类解析器缺陷并非孤例。有用户回忆约十五年前即存在 WPS 在配置中&quot;禁用&quot;后仍可被利用的认证绕过漏洞，制造商彼时亦仅发布了不彻底的更新。另有用户分享在相同型号 GL.iNet MT-6000 上发现 SSH 默认绑定所有接口并对外暴露的实践经验，进一步凸显该系列设备在出厂安全配置上的隐患。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ... - Openwall</li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>

</ul>
</details>

**标签**: `#wireless-security`, `#vulnerability-disclosure`, `#mediatek`, `#wpa3`, `#network-infrastructure`

---