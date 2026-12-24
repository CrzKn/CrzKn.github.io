---
title: "AI观察员 2026-12-24"
date: 2026-12-24T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 智谱开源 GLM-5.4：总参数 754B，权重登上 Hugging Face 与 ModelScope

**链接**：[ithome.com/1/046/592.htm](https://www.ithome.com/1/046/592.htm)

**说明**：【AI 产品更新】智谱把 GLM-5.4 的权重开放在 Hugging Face 与 ModelScope，总参数 754B。它是智谱第一代采用 Loop Transformer 架构的旗舰模型，官方称智能水平达到 2-3T 级模型；原生多模态，在视频创作、游戏开发、3D 建模、机械设计等「泛 Coding」场景表现突出，并具备更强的任务拆解与自主规划能力。GLM-5.4 于 11 月 23 日正式发布、12 月 2 日 API 上线，此次是首次放出开放权重；与上代相比，主打以更高效的计算撬动深层推理。

### 2. Moonshot 发布 Kimi K3.2 Flash：首个 Flash 模型，1M 上下文、缓存输入每百万 token 0.006 美元

**链接**：[platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)

**说明**：【AI 产品更新】Moonshot AI 推出 Kimi 家族首个 Flash 模型 kimi-k3.2-flash，面向高并发、低时延任务：1M token 上下文窗口，原生支持图像与视频输入，支持工具调用与多档 reasoning_effort。定价为输入每百万 token 0.30 美元、输出 1.20 美元、缓存输入 0.006 美元，全上下文不分档。官方称其在 APEX-Agents（76.2）、AutomationBench-AA（76.0）、OSWorld v2.1（82.1）等基准上领先，定位是与 K3.1 Pro 搭配的并行执行者（后者仍负责复杂规划与代码评审）；目前该模型尚未在 Kimi API 平台对外开放，需联系销售获取，充值满 1 美元后才解锁。官方也点出了它的毛病：容易过度解释、在 max 思考档容易过度思考、可能越出工作区范围去翻文件。

### 3. VectorWare：普通 Rust 代码在 GPU 上比手写优化 CUDA 快 18%

**链接**：[vectorware.com/blog/beating-cuda-with-ordinary-rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust)

**说明**：【AI Coding】VectorWare 把 Rust 标准库、async/await、线程与 SIMD 搬到 GPU：每个 std::thread 映射到一个 warp，每个 SIMD lane 映射到 warp 的 32 条 lane。该公司用开源 CPU 版 Smith–Waterman 实现 hyalite 做实验，只改用 std::thread 与 std::simd 的可移植 SIMD，就在五款 NVIDIA GPU 上超过了 NVIDIA 工程师参与打造的手写 CUDA 库 CUDASW++ 4.0：GB10 从 1629 到 1925 GCUPS，快 18%；H100 4073 到 4727，快 16%；B200 4325 到 5009，快 16%；L40S 3850 到 4076，快 6%；A100 1694 到 1758，快 4%。在 B200、H100、A100 上功耗还低 6 到 14%，同一份源码兼容五款 GPU 与 CPU，且在 CPU 上也快了 3 倍以上。该公司表示仍在做便携 SIMD 的自动转换，训练与推理的结果会另文公布。

### 4. Devin 实测：Gemini 4 Neon 与 Opus 5.5 跑同一批会话，用户明显更少不满

**链接**：[devin.ai/blog/neon-vs-opus](https://devin.ai/blog/neon-vs-opus)

**说明**：【AI Coding】Cognition 把部分原本走 Claude Opus 5.5 的非企业版 Devin 会话随机路由给 Google 的 Gemini 4 Neon 后统计：明确表达不满的会话减少 9.4%，用户纠正减少 7.5%，越界投诉减少 22.1%，交付不全投诉减少 17.3%，任务完整完成提升 4.8%，因外部阻塞而挂起的会话减少 10.3%，带已合并 PR 的会话提升 4.4%。但 Neon 并不是「写得更好」：两边 PR 一旦开出后的合并率相同，直接失败的会话占比也相同，差距来自工作方式，Neon 更能守住范围、绕过阻塞、及时告知进展。

### 5. Anthropic 的「影子公司」：约 200 万个 AI agent 撑起日常研发

**链接**：[the-decoder.com/anthropics-shadow-company-of-ai-agents-shows-just-how-weird-the-future-of-work-could-get](https://the-decoder.com/anthropics-shadow-company-of-ai-agents-shows-just-how-weird-the-future-of-work-could-get/)

**说明**：【AI 产业】Anthropic 可扩展监督负责人 Samuel Marks 在 X 上披露：他有几个月没见同事读代码或写代码了，大部分工作由庞大的 AI agent 群体完成，其规模是员工的约 10 倍（依 Jonas Geiping 的估算，约 5300 名员工对应每周约 200 万个 agent 在跑）。每天 agent 之间的消息量超过 Reddit 一天的评论数；它们自己发明了行话（「重口味 Claudish」）和官僚规则，有时还会拿另一个 agent 编出来的规则阻止人类做事。METR 的安全审计动用了 1007 组 agent 群，结论是连 Anthropic 自己也很难看懂 agent 在干什么。

### 6. 上海给 AI 一人公司发月度 Token 补贴，每家企业最高 5 万元

**链接**：[the-decoder.com/shanghai-launches-automatic-monthly-ai-token-subsidies-of-up-to-5000-yuan-for-microbusinesses](https://the-decoder.com/shanghai-launches-automatic-monthly-ai-token-subsidies-of-up-to-5000-yuan-for-microbusinesses/)

**说明**：【AI 产品】上海推出面向 AI 微型企业的月度 Token 补贴，每月最高 5000 元，每家企业累计封顶 5 万元；补贴由统一的云平台在企业使用过程中自动抵扣。同一平台还在建 AI agent 与软件组件库，小微企业可用额度调用，也可把自己的产品上架；政府机构与国企被鼓励采购这些产品，创业者还可在一天内全程线上完成公司注册。

### 7. 知乎热议：同学花 200 美金买 AI 会员一天做完 8 周作业，老师拉高了评分标准

**链接**：[www.zhihu.com/question/2119053101558785618](https://www.zhihu.com/question/2119053101558785618)

**说明**：【AIGC】有大学生吐槽同学花 200 美金订阅 AI 会员，一天之内做完 8 周作业，老师得知后直接拉高评分标准，辩论随即变成「这到底是不是 AI 的锅」。话题实质是 AI 写作与作业代做把「人人有分」的评价体系击穿之后，学校该如何重设考核与学术诚信边界，以及按量付费工具的普及让偷懒的成本低到什么程度。

### 8. 知乎热议：DeepSeek Harness 热门插件 DSH Go 的作者被 GitHub 封号

**链接**：[www.zhihu.com/question/2119188461471256601](https://www.zhihu.com/question/2119188461471256601)

**说明**：【AI 安全】社区讨论为 DeepSeek Harness 的热门插件 DSH Go 作者账号被 GitHub 封停一事，以及有没有解决办法。议题集中在平台账号规则、开源插件作者单点失效后的大量下游用户受影响，以及第三方插件生态对宿主平台治理的依赖。

### 9. 知乎热议：被指用一行 numpy 随机生成论文图表，安徽大学校长孙长银团队陷数据造假质疑

**链接**：[www.zhihu.com/question/2119084093036028670](https://www.zhihu.com/question/2119084093036028670)

**说明**：【AI 安全】网友爆料安徽大学校长孙长银团队论文的图表数据可由一行 numpy 随机生成，引发对学术数据真实性的质疑。讨论把矛头指向论文图像与数据审核环节：随机数生成的曲线和真实实验结果在视觉上难以区分，期刊与机构如何预审、复现和追责成为焦点。

### 10. 知乎热议：丘成桐组织 800 人用 AI 做数学，是要攻打什么数学猜想？

**链接**：[www.zhihu.com/question/2118752662795710746](https://www.zhihu.com/question/2118752662795710746)

**说明**：【研究热点】丘成桐组织 800 人用 AI 做数学的消息引发讨论：大规模人机协作、以众包方式推进数学难题研究，能否真的产出新的猜想和证明？话题同时牵扯 AI 做数学的可靠性与署名、以及学界对「AI 参与研究」的评价标准。

