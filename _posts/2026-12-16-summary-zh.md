---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 197 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [研究员因苹果未回应将 iOS 零日漏洞公开](#item-tech-news-1) ⭐️ 8.0/10
2. [comma.ai 发布 OpenPilot 1.0 开源自动驾驶系统](#item-tech-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究员因苹果未回应将 iOS 零日漏洞公开](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10



hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

#### 事件概要

研究员 lostfnm 在苹果未对其漏洞报告作出回应后，将一款 iOS 零日漏洞以公开仓库（GitHub: lostfnm/hotd0g）的形式发布。该漏洞允许设备上任意已安装应用无需任何权限或 entitlement 即可窃取其他应用（包括 Apple Photos、Apple Files 等默认应用）的数据。根据现有信息，启用 Lockdown Mode、卸载 Shortcuts 应用或关闭 Siri 均无法缓解此漏洞，且尚不确定 App Store 的发布审查能否拦截利用该漏洞的恶意更新。该事件在 Hacker News 上引发大量讨论（2186 点、1087 条评论），核心争议围绕漏洞披露时间线、苹果赏金计划响应速度以及用户实际风险。目前苹果尚未对此事件作出公开回应。

#### 背景：iOS 沙箱与漏洞披露惯例

iOS 沙箱（sandboxing）是苹果用于隔离各应用的核心安全机制，每个应用运行在受限环境中，必须显式获取权限才能访问自身存储区域以外的文件或数据。Hotd0g 漏洞利用了 NSURL bookmark（书签）机制的缺陷：当应用向系统提交一段书签记录时，iOS 会解析其指向并返回附带沙箱扩展（sandbox extension）的 URL，从而绕过权限检查，使任意应用无需额外权限即可读取其他应用或系统默认应用的数据。零日漏洞（zero-day）指供应商尚未知晓或未修补的安全缺陷；协同披露（coordinated disclosure）则是安全社区通行的惯例——研究者先将漏洞报告给厂商并留出修复窗口，若厂商长期无响应，研究者可能选择公开披露以推动修补。

#### 社区讨论

研究员本人表示未对苹果进行催促，认为苹果拥有足够资源处理赏金报告，但不应由报告者承担追跟义务；有评论者援引 1983 年 kmem 漏洞公开先例，认为公开披露有助于推动安全改进；更多用户则聚焦实际威胁——任意应用可无权限跨应用窃取数据且现有防护手段无效，对苹果的沉默表达强烈不满，部分讨论将此事与苹果在 AI/Siri 领域的整体表现不佳联系起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lostfnm/hotd0g">GitHub - lostfnm / hotd 0 g · GitHub</a></li>
<li><a href="https://appleinsider.com/articles/26/12/14/hotd0g-lets-malicious-iphone-apps-break-out-of-apples-sandbox">Hotd 0 g flaw lets malicious iPhone apps escape Apple sandbox</a></li>

</ul>
</details>

**标签**: `#ios-security`, `#zero-day-exploit`, `#vulnerability-disclosure`, `#apple`, `#mobile-security`

---

<a id="item-tech-news-2"></a>
### [comma.ai 发布 OpenPilot 1.0 开源自动驾驶系统](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10



hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

#### 核心内容

comma.ai 正式发布 OpenPilot 1.0，这是其开源自动驾驶系统的一次重大里程碑更新，基于端到端学习架构，训练数据来源于 1000 万分钟的人类驾驶记录。该版本在 Hacker News 上获得 867 个点赞和 311 条评论，引发了关于训练数据充分性、安全记录及实际实用性的广泛讨论。OpenPilot 支持多品牌车辆，用户可安装 comma 硬件设备实现车道保持与自适应巡航等辅助驾驶功能。此次 1.0 版本的发布标志着该系统从实验性项目向成熟产品形态的跨越，但社区对其在极端场景下的覆盖能力仍存疑虑。

#### 背景

openpilot 是逗号（comma.ai）开发的开源驾驶辅助系统，通过安装在现有车辆上的硬件设备（如 comma four）提供转向、加速和制动功能，支持 335 款来自 26 个品牌的车型。该系统约十年前以 0.1 alpha 版本发布，1.0 版本首次将转向、油门和刹车统一交由一个基于 1000 万分钟人类驾驶数据端到端训练的单一模型控制。发布之际，NHTSA 已于 2026 年 9 月就 openpilot 涉及的 5 起追尾事故（致 3 人死亡、11 人受伤）启动联邦调查，使 1.0 的安全性成为社区讨论的焦点。

#### 社区讨论

社区评价呈两极分化：部分长期用户（使用 6 年、经历 3 代硬件）称赞该系统显著提升了通勤体验，称其为成本效益最高的生活质量改进；但也有评论者指出 comma 已涉及至少 2 起事故和 3 起死亡事件，并认为 1000 万分钟的训练数据不足以覆盖极端边缘场景。另有用户建议将 OpenPilot 定位为面向新手司机的&quot;驾驶教练&quot;工具，而非完全自动驾驶方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1.0 - comma.ai blog</a></li>
<li><a href="https://runtimewire.com/article/openpilot-1-0-routes-steering-acceleration-and-braking-through-a-single-driving">Comma.ai puts three driving controls under one model in ...</a></li>
<li>NHTSA investigates comma.ai&#x27;s openpilot over 5 crashes that killed 3 | Electrek</li>

</ul>
</details>

**标签**: `#autonomous-driving`, `#open-source`, `#end-to-end-ML`, `#comma-ai`, `#software-engineering`

---