---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 198 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [Zoom 自研视频编解码器被曝存在零日远程代码执行漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 试验：Claude Code 增社科项目但论文未增](#item-tech-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Zoom 自研视频编解码器被曝存在零日远程代码执行漏洞](https://mrbruh.com/zoom/) ⭐️ 8.0/10



hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

#### 概述

研究者 mrbruh 在其个人博客上披露了在 Zoom 自研视频编解码器中发现的零日远程代码执行（RCE）漏洞。Zoom 作为全球使用最广泛的视频会议平台之一，其专有编解码器中存在的可被远程触发的代码执行缺陷具有极高的实际安全影响。该漏洞的发现需要对专有二进制格式进行逆向工程分析，技术门槛较高。此帖在 Hacker News 上获得 170 点，社区讨论进一步延伸至 Zoom 客户端整体安全实践的问题。

#### 背景

Zoom 在其桌面客户端中使用了自研的 H.264 视频解码器（位于 zlt.dll 中），而非依赖 FFmpeg 等通用开源编解码库。H.264 是业界广泛采用的视频压缩标准，但 Zoom 的私有实现额外集成了

#### 社区讨论

有用户分享了在共享电脑上 Zoom 安装了一个每小时运行的定时更新检查任务，导致另一位非管理员用户在进行在线监考考试时被检测软件判定为存在未授权程序而中途被踢出，追踪原因花费了大量时间。另有用户对该帖中作者提及个人 ADHD 与精力耗竭经历的段落表达了困惑，认为这与漏洞技术内容关联不大。

<details><summary>参考链接</summary>
<ul>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Finding a zero-day RCE in Zoom&#x27;s custom video codec | MrBruh&#x27;s Epic Blog</li>
<li>Researcher reports unpatched Zoom RCE in custom H.264 codec</li>

</ul>
</details>

**标签**: `#security`, `#reverse-engineering`, `#vulnerability-research`, `#codec`, `#zoom`

---

<a id="item-tech-news-2"></a>
### [Anthropic 试验：Claude Code 增社科项目但论文未增](https://www.anthropic.com/research/social-science-rct) ⭐️ 8.0/10



telegram · zaihuapd · 12月8日 05:07

#### 摘要

Anthropic 于 12 月 7 日公布一项为期六个月的随机对照试验结果：自今年 3 月起，向 400 名此前未使用过编程智能体的社科研究者免费提供两个月 Claude Code。六个月后，试验组新启动的实证项目比对照组多 14%，但提交或公开的论文数量未出现显著增加，论文质量评分也与对照组相当。研究团队将数据可得性和写作识别为主要瓶颈，说明 AI 编码代理当前对研究流程中数据获取和学术写作环节的增益有限。免费期结束后，31% 的试验组受试者付费订阅 Claude Max，对照组该比例为 14%，显示出一定的商业转化信号。这是首批以随机对照方法直接量化 AI 编码代理对真实科研生产力影响的大规模试验之一，为理解编码智能体在学术工作流中的实际作用边界提供了实证依据。

#### 背景

Claude Code 是 Anthropic 推出的 AI 编码智能体，能够自动完成代码编写、数据分析和模型构建等编程任务，近年已被各类领域研究者采用。随机对照试验（RCT）将受试者随机分配至实验组与对照组以衡量干预的净效应；本试验由 Lyttelton、Massenkoff 和 Wilmers 撰写的工作论文报告，从美国和加拿大的 1,208 名尚未使用过编码智能体的定量社会科学家中随机筛选出 400 人免费使用 Claude Code，是首批评估 AI 编码工具对研究者持续工作产出影响的随机化评估之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/social-science-rct">Can coding agents accelerate social science? \ Anthropic</a></li>
<li><a href="https://dev.to/shakeelahmed/anthropic-gave-400-scientists-claude-code-for-6-months-they-started-more-projects-and-finished-1ld5">Anthropic Gave 400 Scientists Claude Code for 6 Months. They ...</a></li>

</ul>
</details>

**标签**: `#AI-agent-research`, `#RCT-methodology`, `#Claude-Code`, `#research-productivity`, `#Anthropic`

---