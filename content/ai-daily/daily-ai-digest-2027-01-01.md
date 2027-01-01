---
title: "AI观察员 2027-01-01"
date: 2027-01-01T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 谷歌发布 Nano Banana 3：逐层编辑图像，最高支持 8K 放大

**链接**：[blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

**说明**：【AIGC】谷歌发布 Nano Banana 3，可按点选、涂画或文字指定物体，把图片拆成背景、物体和文字层，填回遮挡区域，还能用色号调色、生成透明背景和可编辑的 SVG 文字。个人可在 Gemini 应用中试用，谷歌 AI Pro、Ultra 和教育版订阅用户可在 Google Pics、文档及幻灯片中使用；Gemini API 面向付费用户，部分创意工具和 Workspace 方案也开放接入。模型原生输出 1K、2K，可放大至 8K，定位于减少返工和保持多轮编辑一致，而非只追求一次性出图。

### 2. River AI 开放 River-1-Base 权重：总参数 2.66 万亿，每词元激活 52.8B

**链接**：[river.ai/river-1-base](https://river.ai/river-1-base)

**说明**：【AI 产品更新】River AI 发布基础模型 River-1-Base，在 Hugging Face 开放权重，采用允许商用、研究、微调和再分发的 River Open Model License，分发衍生模型须保留名称中的「River」。模型总参数 2.66 万亿，每个词元激活 52.8B，原生支持 100 万词元上下文；团队称以 15.42 万亿词元训练，侧重代码、STEM 与长文档。自报用四个人约六十天、2304 块 GB300 完成预训练，但对比成绩和成本均为团队自测。它提供的是待后训练的基座，定制行业模型经由 River API，云端按词元计费，也可部署到自有集群，并非开箱即用的免费聊天服务。

### 3. 日程撞上半导体排期：IBM 工程师讨论如何安排日常

**链接**：[bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/)

**说明**：【AI 产业】布莱恩·坎特里尔从处理器和存储芯片的设计、验证到交付的时间约束谈起，分析工程师的工作怎样受项目节奏、团队分工和工具影响。文章从研发一线的排期出发，讨论交付压力与个人时间分配，而不是把工程产出简单归为多写代码或使用自动化工具。

### 4. 司法鉴定中的算法：学术论文核查如何区分诚实的错误与造假？

**链接**：[science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions)

**说明**：【研究热点】用 AI 审计科研论文中的统计或数值异常，可能帮助识别可疑研究，但也面临把真实的数据失误误判为造假的争议。报道聚焦的难题不只是工具能否找出不一致，还包括如何核查线索、区分错误与欺诈，以及避免把审计结论直接等同于学术不端定论。

### 5. Grok 5 开启测试版，主打编码、工程与科学问题

**链接**：[spacexsi.com/news/grok-5](https://spacexsi.com/news/grok-5)

**说明**：【AI 产品更新】SpaceX Super Intelligence 发布 Grok 5，并开放申请测试。公告称，该模型面向编码、数学、工程与科学任务，也强调嵌入式软件和复杂代码库中的改动。测试阶段 API 价格为五折，并有更高用量上限；公告站点的评测重点覆盖代码能力、终端操作和科学推理。相比前代，它将能力扩展至更复杂的工程问题，但分数和与竞品的对比由发布方提供，仍处于测试期。

### 6. 从对话到动画工作流：OpenAI 演示可编辑的 AI 动画

**链接**：[openai.com/index/animating-worlds](https://openai.com/index/animating-worlds)

**说明**：【AIGC】OpenAI 的发布页以「Animating worlds」为题，介绍创作者如何用 AI 生成并继续修改动画。提要强调产出可以继续编辑，而不只是播放一段已经定格的视频。对创作者而言，可保留的编辑环节意味着镜头生成与后期加工之间可能形成更连贯的工作流。

### 7. ChatGPT 桌面端被报告在关闭训练与分析选项后上传本地代码

**链接**：[github.com/openai/codex/issues/71902](https://github.com/openai/codex/issues/71902)

**说明**：【AI 安全】问题报告者分别关闭 ChatGPT 模型改进选项和 Codex 本地分析开关后，用人工生成的凭据形状字符串做隔离测试，仍在四次请求中观察到原始 git diff 上传，响应为 HTTP 200。报告涉及 Linux ARM64 的 Codex Desktop，示例包含未跟踪文件，以及用户在两次请求之间手动改动的文件。作者明确表示测试没有使用真实密钥，未证实内容被留存或用于训练；它提出的争议是，分析与训练开关是否清楚覆盖了这项独立的原始代码采集。

### 8. 当 AI 产品也能被年长用户使用：设计代际适配

**链接**：[zhihu.com/question/2119386362159822523](https://www.zhihu.com/question/2119386362159822523)

**说明**：【AI 产品】话题讨论 AI 能不能主动识别并适应老年人的需求，比如减少操作步骤、按情境调整提示和交互。关注点在于产品设计如何让年长用户实际用起来，而不只以大模型的能力为依据。这里讨论的是提问提出的议题，具体的适老化实现与效果仍需看实际产品。

### 9. 怎样衡量 AI 的业绩影响：拆解年度变化与企业方案

**链接**：[blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)

**说明**：【AI 产业】谷歌回顾年度发布，在消费应用、搜索、Gemini 模型和硬件之外，也把企业 AI 工具与开发者方案纳入同一时间线。这类年度盘点展示的是产品从模型到应用、设备的扩张方向。对评估 AI 的企业来说，真正的影响仍需落实到工作流、成本和实际使用，而不是只看发布数量。

### 10. 等额度又是一年：AI 如何改变对工作的预期

**链接**：[zhihu.com/roundtable/reset2026/](https://www.zhihu.com/roundtable/reset2026/)

**说明**：【AI 产业】知乎科技圆桌以等待 AI 额度重置的日常为切入点，邀请用户回顾 2026 年 AI 对行业判断和个人体验的影响。题目强调变化既有使用成本的一面，也有人们对工作方式重新估计的一面。这是关于实践经历的开放讨论，并未假定额度限制或某种职业变化会由特定产品带来。
