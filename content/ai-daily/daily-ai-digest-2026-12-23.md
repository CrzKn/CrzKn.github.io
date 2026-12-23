---
title: "AI观察员 2026-12-23"
date: 2026-12-23T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. OpenAI 升级金融服务版 ChatGPT，接入 GPT-6.3 Astra

**链接**：[openai.com/index/chatgpt-financial-services-updates](https://openai.com/index/chatgpt-financial-services-updates)

**说明**：【AI 产品更新】OpenAI 于 12 月 23 日发布金融服务版 ChatGPT 的新版本，接入 GPT-6.3 Astra，带来更强的金融推理、改进的金融搜索、公司筛选工具以及扩展的金融数据。用户可通过 ChatGPT for Financial Services 直接使用，官方公告未披露新的单独定价。相比上一代金融版 ChatGPT，这次的核心变化是把更深的推理能力与更全的公司筛选、数据覆盖整合进同一工作流。

### 2. Google 复盘 Gemini 重回前沿：十万工程师转入 agent-first 工作流，Helium 成默认模型

**链接**：[blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)

**说明**：【AI Coding】Google DeepMind 副总裁 Melvin Johnson 披露，一年前 Gemini 3 在 agentic coding 崛起时存在真实差距，团队随后重建了编码与 agentic 数据、后训练配方和评测流水线，并用 Flash 3.5–3.8 小模型快速迭代反哺新预训练基座；目前超过 10 万名 Google 工程师每天以 agent-first 方式盲测。新模型 Neon 相比 Carbon 减少 43% 的 under-service 与 13% 的 overreach，agentic safety 错配动作率 0.09%，agent honesty 通过率 99.2%，编码任务偷懒率 2.45%。最新默认模型 Helium 在默认思考档达到 Hydrogen 最高智能分，输出 Token 少 40% 以上，内部编码测试成本降 20%–30%、编辑被撤销或回退少 40%，编码偷懒率从 Hydrogen 的 3.2% 降到 1.2%；该模型已作为 Gemini app 中 Gemini agent 的默认模型，并向 Google AI Pro/Ultra 订阅者开放。团队明确否认无人监督的递归自我改进，研究 agents 全程在人类监督下运行。

### 3. Mistral 成立 Mistral Discovery 科研团队，与 CNRS、INRIA、CERN 合作攻坚科学发现

**链接**：[mistral.ai/news/mistral-discovery/](https://mistral.ai/news/mistral-discovery/)

**说明**：【AI 产业】Mistral AI 组建约十几位科学家的 Mistral Discovery 团队，联合 CNRS、INRIA、CERN 等机构，面向物理、化学与数学构建用于科学发现的模型与模拟方法，并延续开放权重路线，公开方法、数据集和 thinking traces。公司称 Mistral 5 Flash 与 Nano 在前沿数学与物理的开源权重基准上领先：2026 年 IMO 中 Flash 与 Claude Fable 5 同为 42/42，而成本分别不到 1 美元与 51 美元；Nano 在学生笔记本上解出 4 道 Erdős 问题，花费不到 3 美元。争议在于 Mistral 5 系列与 NVIDIA Nemotron 合作预训练，其「欧洲主权 AI」叙事下的芯片与算力依赖仍受关注。

### 4. Mistral 推出 Max 订阅档位，含 1800 美元 Vibe 用量

**链接**：[mistral.ai/pricing/](https://mistral.ai/pricing/)

**说明**：【AI 产品】Mistral 上线新的 Max 档位，标称包含 1800 美元的 Vibe 用量，定位为「Pro 档全部功能 + 高峰期更快响应与优先接入」，Vibe 用量是 Pro 档的 5 倍，可在 CLI、IDE 或网页端使用。社区讨论指出，Max 与 Pro 的功能对照表几乎一致，订阅者主要买到的是额度与峰值速度；争议集中在长任务频繁被 Goal Blocked 中断、只能绑定自家 harness 而无法用第三方客户端，部分用户认为新增高档位是对此前额度不足批评的回应。

### 5. Cloudflare 责任 AI 页面删去「不用客户数据训练 LLM」表述

**链接**：[news.ycombinator.com/item?id=51016411](https://news.ycombinator.com/item?id=51016411)

**说明**：【AI 安全】网页存档显示，Cloudflare 的 Responsible AI 页面在 12 月 8 日仍写着「我们不自行训练大语言模型，因此客户无需担心数据被用于训练 LLM」，但到 12 月 15 日的快照中这句话已消失。这一改动引发用户追问：Cloudflare 现在究竟在用哪些 LLM、是否会用客户数据进行训练，公司尚未给出清晰说明，凸显云服务厂商在隐私承诺变更时的透明度风险。

### 6. 博客园因滥发 170 万篇 AI 生成 GEO 软文被罚 100 万

**链接**：[www.zhihu.com/question/2117893601418125503](https://www.zhihu.com/question/2117893601418125503)

**说明**：【AI 安全】博客园因批量发布 170 万篇 AI 生成的 GEO（生成式引擎优化）软文被罚 100 万元，话题围绕这类面向搜索引擎与 AI 问答系统的信息污染该如何治理展开。低成本批量生成内容正在把「提效」变成对公共信息生态的透支，平台责任与生成式内容标识成为讨论焦点。

### 7. 初中生用 AI 两个月做了一款种田经营游戏上架 Steam，玩的人很少，请教优化方向与后续学习路径

**链接**：[www.zhihu.com/question/2104312421636634404](https://www.zhihu.com/question/2104312421636634404)

**说明**：【AI Coding】一名初中生借助 AI 在两个月内完成了一款种田经营游戏并上架 Steam，但玩家数量很少，因此在社区询问产品优化与后续学习路径。这个案例展示了 AI 把个人开发者的原型门槛压到极低，同时也把「做完」与「有人愿意玩」之间的差距摆到了台面上：玩法设计、美术打磨与分发运营仍是 AI 难以代劳的部分。

### 8. 团队开会互丢 AI 生成的万字文档，这种「看起来很提效」的伪努力该怎么治？

**链接**：[www.zhihu.com/question/2113717825412112986](https://www.zhihu.com/question/2113717825412112986)

**说明**：【AIGC】不少团队把 AI 生成的万字文档当作沟通材料，开会时互相转发，表面上产出暴增，实际却把仔细阅读和明确判断的成本转嫁给了同事。讨论聚焦于如何区分「用于思考的写作」与「用于表演的写作」，以及是否该为 AI 辅助文档设定长度、信息来源与责任人等基本规范。

### 9. 如何看待人大高瓴「AI 天才」董冠 t(卡比) 多篇论文涉嫌造假？

**链接**：[www.zhihu.com/question/2118432967085265126](https://www.zhihu.com/question/2118432967085265126)

**说明**：【研究热点】被称作「AI 天才」的人大高瓴相关研究者董冠 t(卡比) 有多篇论文被指涉嫌造假，引发对 AI 学术成果核验机制的讨论。当论文产出速度被算力与自动化工具放大，同行评议、数据可复现性与机构审查是否跟得上，成为比单个案例更受关注的问题。

### 10. 沈向洋院士忠告：AI 时代中国孩子们最该学语文与数学，而非英语与编程

**链接**：[www.zhihu.com/question/2117536488628004251](https://www.zhihu.com/question/2117536488628004251)

**说明**：【AI 产业】微软前副总裁沈向洋院士提出，AI 时代中国孩子最该夯实的是语文与数学，而不是把英语和编程当作核心技能。这一观点引发争论：一方认为翻译与代码生成被 AI 廉价化后，定义问题、逻辑推理与清晰表达更稀缺；另一方则指出英语与编程仍是理解前沿技术和与工具协作的入口，基础学科与工具能力并非二选一。
