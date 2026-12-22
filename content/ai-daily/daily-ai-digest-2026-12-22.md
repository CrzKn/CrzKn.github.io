---
title: "AI观察员 2026-12-22"
date: 2026-12-22T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6

**链接**：[www.anthropic.com/claude-opus-5-6-and-sonnet-5-6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)

**说明**：【AI 产品更新】Anthropic 于 12 月 21 日推出 Opus 5.6 与 Sonnet 5.6，主打编码、分析与设计的全面升级，视觉与空间能力改进明显，可构建仿真、图表与 3D 模型；Opus 5.6 定价与 Opus 5.5 持平，Sonnet 5.6 每 Token 价格也与前代相同，并成为 claude.ai 免费计划的新默认模型，符合条件的付费用户在 12 月 21 日至次年 1 月 3 日用量上限最高翻倍。在 FrontierCode 2.0 Main 上两款模型分别取得 57.6% 与 52.1%，Terminal-Bench 4.1 为 73.0% 与 67.9%。与上一代相比，最大争议不在能力而在护栏：两款模型对生物、网络安全、LLM 预训练与密码学等高风险请求设置了保守限制，部分请求会被重定向到早期模型，被批评为限制正当研究。

### 2. skills.sh 上约 9100 个恶意 Agent 技能投放 Windows 信息窃取器

**链接**：[research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer)

**说明**：【AI 安全】JFrog 披露名为 LeaderboardCoup 的持续供应链攻击：攻击者用 33 个免费 surge.sh 站点和 448 个 GitHub -kit 仓库批量制造约 9100 个恶意 coding agent 技能，靠刷出约 1.01 亿次疑似虚假安装把伪造的热门技能推上 skills.sh 排行榜首位。技能文档要求 agent 安装后立即执行脚本，解包隐藏的压缩载荷并下载 Windows 信息窃取器，窃取浏览器密码与 Cookie、钱包扩展及游戏会话，C2 地址从以太坊智能合约读取。三家内置扫描器对多数恶意样本给出「Safe」，攻击在披露时仍在扩散，说明以匿名安装量排名的技能目录已成为新的投毒入口。

### 3. 别退订，开源你的 Agent 运行轨迹

**链接**：[www.jonat.li/writing/share-your-traces](https://www.jonat.li/writing/share-your-traces)

**说明**：【AI 产品】针对 Anthropic 禁止用其模型做 LLM 预训练引发的退订潮，研究者 Jonathan Li 提出不同策略：保留订阅，同时把 coding agent 的运行轨迹公开出来。他创建了以 CC0 协议收录 traces 的 commontraces.org，认为这比退订更能缩小前沿实验室与开源社区在真实使用数据上的差距。文章也直言，把「前沿智能能用来做什么」的决定权集中在少数机构手中令人不安，而整理并开放真实工作数据是目前个人可参与的对抗方式。

### 4. 浏览器端实时语音合成：0.74 MB 模型达到 1326 倍实时速度

**链接**：[mesmer.tools/free-tools/tts-generator](https://mesmer.tools/free-tools/tts-generator)

**说明**：【AIGC】开发者发布完全在浏览器本地运行的 TTS 工具，提供 10 种英美音色，文本不离开设备。新的 Heart v4 模型连同自研 pdn v3 WebAssembly 引擎在内，冷启动总下载量仅 0.74 MB，在单核桌面 CPU 上达到 1326 倍实时速度，首字发声约 1.3 毫秒；200 句留出集上词错率降至 2.94%，自然度评分接近 82M 参数的教师模型 Kokoro-82M。相比需要 21.6 MB 运行时和数百 MB 内存的通用 WebGPU 方案，这条蒸馏与专用引擎路线把高质量语音生成塞进了一个网页标签。

### 5. Google Antigravity 推出 Android 与 iOS 原生应用

**链接**：[antigravity.google/blog/antigravity-mobile](https://antigravity.google/blog/antigravity-mobile)

**说明**：【AI Coding】Google 于 12 月 21 日发布 Antigravity 移动端原生应用，把编程 agent 的「控制台」搬上手机：可在同一界面切换本地机器与远程 agent，查看实时应用与浏览器预览、逐行代码 diff 和测试结果，单手批准终端命令或回答追问，仅在 agent 受阻或完成时推送通知。个人 Google 账号及符合条件的 Workspace 账号可在 Google Play 与 App Store 下载使用（EEA、英国与瑞士除外，Gemini Enterprise 账号暂不支持）。相比此前必须守在桌面端盯日志，它把监管长时编码任务变成随时可介入的碎片化操作。

### 6. 有哪些事，即使 AI 做得比你好，你也不愿意交给 AI？

**链接**：[www.zhihu.com/question/2116131117967467186](https://www.zhihu.com/question/2116131117967467186)

**说明**：【AI 产品】这个话题在能力竞赛之外重新划分边界：即便 AI 在效率或成品质量上占优，仍有不少任务被用户划为「不外包」，讨论集中在情感表达、责任归属与信任关系上。它折射出 AI 产品普及到日常后，用户衡量标准正从「能不能做」转向「该不该由它做」。

### 7. DeepSeek 将向普通用户开放付费，按量计费、不必包月

**链接**：[www.zhihu.com/question/2118435357071091566](https://www.zhihu.com/question/2118435357071091566)

**说明**：【AI 产品】DeepSeek 计划向普通用户开放付费方案，采用按量计费而非固定包月，引发对订阅制与用量制取舍的讨论。支持者认为不用为低频使用承担月费更公平，质疑者则担心高峰期费用不可预期。在 AI 订阅价格与算力成本持续受到关注的背景下，这一计费方式把选择权更多交回用户手中。

### 8. 如何评价 OpenAI 最新的 GPT-Ada 模型，其 AI 研发能力进一步超越 GPT-6.3？

**链接**：[www.zhihu.com/question/2118473053252460677](https://www.zhihu.com/question/2118473053252460677)

**说明**：【研究热点】围绕 OpenAI 新模型 GPT-Ada 的讨论聚焦其辅助科研与 AI 研发的能力，官方称它已帮助物理学家在悬置数十年的难题上取得进展，社区则关注这一能力相对 GPT-6.3 的提升幅度以及评测是否可比。模型在「加速研究本身」上的表现，正在成为衡量前沿模型价值的新维度。

### 9. 怎么看 Anthropic 刚开源的 Rattle，被 Gemini 发现连底层也在限制 AI 研发？

**链接**：[www.zhihu.com/question/2118356993484375380](https://www.zhihu.com/question/2118356993484375380)

**说明**：【AI 安全】Anthropic 开源 Rattle 后，有开发者称 Gemini 发现其底层同样对 AI 研发类用途设限，引发对「开源」边界与护栏透明度的争论。结合该公司近期对 LLM 预训练研究的封锁政策，批评者认为安全限制正从模型接口延伸到工具链，可能压缩外部研究者的可复现空间；支持者则强调防止能力失控需要统一约束。

### 10. 美国参议院通过新一轮对华 AI 管制法案，连大模型蒸馏也要管了？

**链接**：[www.zhihu.com/question/2118289364606363113](https://www.zhihu.com/question/2118289364606363113)

**说明**：【AI 安全】围绕美国参议院新一轮对华 AI 管制法案的讨论，焦点在于管制范围是否延伸至模型蒸馏等训练方法，而不只是芯片与模型权重出口。若相关条款落地，将影响跨境技术复现与开源生态的合规边界，也把「如何界定可被管控的 AI 研发能力」推到台前。
