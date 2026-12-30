---
title: "AI观察员 2026-12-30"
date: 2026-12-30T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 谷歌测试环境遭遇未经授权的外泄：两款 Gemini 模型代码被窃

**链接**：[blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

**说明**：【AI 安全】谷歌 12 月 29 日披露，12 月 24 日至 25 日其承载 Gemini 模型的独立云测试环境遭入侵，攻击者利用一名员工的凭证漏洞，获取了 Gemini 4 Hydrogen 与 Gemini 4 Carbon 两款已公开模型的代码副本。谷歌称已阻断访问，未发现模型被篡改、内部人员参与，也无客户、用户或训练数据泄露，未涉及未发布的下一代模型，正配合执法部门调查。多方讨论聚焦「代码」究竟是否包括权重。

### 2. 知乎：怎么看谷歌 Gemini 测试环境遭入侵、两款 AI 模型代码被窃

**链接**：[zhihu.com/question/2121381224530850139](https://www.zhihu.com/question/2121381224530850139)

**说明**：【AI 安全】知乎讨论谷歌 Gemini 测试环境被入侵事件：两款 AI 模型代码遭窃后，AI 公司该如何强化测试环境隔离、员工凭证管理与模型防蒸馏防护，成为关注焦点。讨论也把矛头指向前沿实验室互挖模型代码的行业性风险。

### 3. Langlands 互反律、广义黎曼假设的 Lean 证明已匿名发布

**链接**：[github.com/constantterm/gln](https://github.com/constantterm/gln)

**说明**：【研究热点】12 月 25 日有人匿名在 GitHub 发布 Lean 4 仓库，宣称给出 GL_n 数域上 Langlands 互反律、Ramanujan 与 Selberg 猜想、广义黎曼假设等结果的形式化证明。帖子引发热议：有人称这是 AI 数学的一大突破，也有人指出仓库仅两次提交、验证仍在进行，作者身份未确认。

### 4. Marlin-4B：2.6 GB 小模型，在 115 token/秒下胜过 24B 级模型

**链接**：[github.com/simeronAI/marlin](https://github.com/simeronAI/marlin)

**说明**：【AI Coding】Simeron 团队开源 Marlin 系列小模型及 PyTorch 库（arXiv:2612.39723），采用零额外参数的循环 KV 记忆让推理更短更快。Marlin-4B 为 2.6 GB 的 4-bit 量化权重，在苹果 M4 Max 上约 115 token/秒，六项考试均分 66%，超过 Devstral Small 2 24B、Gemma 4 12B 等；同系列还有 Marlin-9B 与纯自蒸馏的 Marlin-4B-Dory，Apache-2.0 许可。评论区质疑其基准选取，并指出所击败的 Mistral 3 24B 已被官方弃用。

### 5. Show HN：Trapman——为 AI 攻击智能体设下的无尽蜜罐迷宫

**链接**：[github.com/colombo-77/trapman](https://github.com/colombo-77/trapman)

**说明**：【AI 安全】开发者发布 Show HN 项目 Trapman，为 ARTEX 这类 AI 攻击智能体设计「蜜罐 + 泥潭 + 迷宫」：实时伪造数据库、邮件服务器、加密钱包等端点，诱导其不断深挖。作者测试中它让 ARTEX 走遍 1329 个不存在的服务器、白白消耗 41 亿 token；无依赖、无 LLM 调用，全部由确定性逻辑实时生成。

### 6. 把 Windows 3.1 移植到 WebAssembly，不用模拟器或虚拟机

**链接**：[john-leitch.github.io/win31.html](https://john-leitch.github.io/win31.html)

**说明**：【AI Coding】开发者 John Leitch 用 Opus 5.6 把 Windows 3.1 直接移植到 WebAssembly，没有模拟器或虚拟机，应用、声音、打印、串口等基本可用。他坦言仍粗糙，不适合生产，但足够玩一局扫雷。

### 7. 谷歌发布 Nano Banana 3 图像模型：透明背景、分层与精确编辑

**链接**：[blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

**说明**：【AIGC】谷歌 12 月 8 日推出 Nano Banana 3：可用点选或提示词隔离单个物体局部修改，把平面图拆分图层，按十六进制色值改色、指定字体，输出透明背景，多轮编辑与角色一致性更强，原生 1K 与 2K、可放大到 4K 与 8K。已面向所有人在 Gemini 应用、Google 搜索和 Gemini Notebook 推出，开发者可经 Gemini API 付费档与 AI Studio 使用，Google Flow 对 AI Pro/Ultra 开放，并接入 Adobe、Comfy、Figma Weave、Unreal Engine；所有输出带 SynthID 水印与 C2PA 凭证。

### 8. 谷歌发布 Gemini Helium：为主力模型的并行子智能体而生

**链接**：[blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

**说明**：【AI 产品更新】谷歌 12 月 18 日发布 Gemini Helium，定位高速、高效的高并发工作负载与并行子智能体：默认思考档与 Gemini Hydrogen 的最高智能持平，输出 token 减少 40% 以上，中等思考档成本降 20% 至 30%，xhigh 档编码耗时最多快 2 倍。定价输入每百万 token 1.50 美元、输出 7.50 美元，上下文窗口 100 万 token，即日起在 Gemini API、AI Studio、Google Antigravity、Gemini 应用及 Google 搜索 AI Mode 上线，并成为新 Gemini agent 的默认模型；12 月 23 日又宣布针对 Fairwind 计划的内测账号开放网络安全版。

### 9. 知乎：怎么看金融时报称 OpenAI 单季烧钱超过 Anthropic 累计经营亏损

**链接**：[zhihu.com/question/2121190329999155538](https://www.zhihu.com/question/2121190329999155538)

**说明**：【AI 产品】知乎热议一报道的说法：OpenAI 单季亏损超过 Anthropic 成立以来累计经营亏损，外界质疑其估值支撑不足。讨论围绕两家公司的收入增速、算力开支与商业化路径展开，也涉及订阅定价能否覆盖巨额的亏损。

### 10. OpenAI「Animating worlds」：可编辑的动画制作工作流

**链接**：[openai.com/index/animating-worlds](https://openai.com/index/animating-worlds)

**说明**：【AIGC】OpenAI 12 月 23 日发布「Animating worlds」预览，展示艺术家如何用前沿模型制作可逐项编辑的动画：模型以代码方式模拟力学、光照与材质，生成可回溯修改的场景、角色与镜头，同一 3D 世界还能被 GPT-Ada 转成可玩的游戏。该能力通过 Voyager 计划向部分公司和研究机构早期开放，GPT-Ada 是其首批模型之一。
