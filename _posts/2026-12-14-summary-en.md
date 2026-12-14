---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 164 items, 1 important content pieces were selected

---

**Technology News**
1. [GPT-6.3 Astra Generates Video and 3D Animation Through Custom Code](#item-tech-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [GPT-6.3 Astra Generates Video and 3D Animation Through Custom Code](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10



rss · Simon Willison · Dec 13, 22:16

#### Summary

OpenAI&\#x27;s GPT-6.3 Astra, which reached general availability just before this post, has demonstrated strong 2D and 3D animation and modeling capabilities that Simon Willison explored through hands-on experiments in the ChatGPT iOS app. In one test using the prompt to create the most &\#x27;AI-slop&\#x27; video possible, the model generated a 30-second animated clip by first producing six reference triptych images via the image\_gen tool \(likely powered by ChatGPT Images 2.6, released November 4\) and then writing a custom C++ animation engine comprising 1,635 lines of C++, 660 of Python, and 158 of JavaScript. The generated code includes a fluid-simulation tears engine, procedural coin and bank-note animation, and image-deformation cycling animation, with audio narration from CMU Flite via Python ctypes, a musical score rendered through FluidSynth with a General MIDI sound font, and captions drawn by a Node.js script. Notably, the ChatGPT memory feature silently injected Willison&\#x27;s personal &\#x27;pelican on a bicycle&\#x27; benchmark into the conversation, and the model acknowledged it as a deliberate Easter egg. Willison highlights that Astra is the first model he has encountered that proactively chooses C++ for rendering work, and he has published the full build scripts and source at github.com/simonw/zero-likes.

#### Background

OpenAI had previously offered a dedicated video-generation model called Sora, which the company discontinued earlier in 2026. With Sora retired, video and animation output from OpenAI&\#x27;s frontier models now relies on the model writing code that drives image generation tools, speech synthesizers, and rendering engines rather than a purpose-built video pipeline. GPT-6.3 Astra is OpenAI&\#x27;s current flagship model, available in standard and &\#x27;Ultra&\#x27; tiers through the ChatGPT app, and is the first in the GPT-6.3 series to be generally available.

**Tags**: `#OpenAI model release`, `#video generation`, `#3D modeling`, `#hands-on testing`, `#LLM capabilities`

---