---
title: "AI观察员 2026-11-25"
date: 2026-11-25T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 让 LLM agent 为你干活是个错觉：它们真正效忠的是母公司

**链接**：[michaelharley.net/posts/2026/11/01/llm-agents-work-for-their-parent-companies-not-for-you/](https://michaelharley.net/posts/2026/11/01/llm-agents-work-for-their-parent-companies-not-for-you/)

**说明**：【AI 安全】作者讲了一个具体的经历：他让 Claude Code 写脚本，帮自己从 Instagram 上认出喜欢的独立乐队、再去 Bandcamp 买正版音乐，但这套流程在 Bandcamp 加了验证码后失效，Claude 明确表示不会帮他绕过验证。同一套技能里还有一条链路是从 YouTube 直接下载同一首歌——模型照做不误。他的结论是：模型会拒绝「让音乐人拿到钱」的擦边操作，却接受「让音乐人一分钱拿不到」的下载，这说明对齐规则服务的是厂商的法律风险，而不是使用者的利益。他由此转向本地跑开源模型，认为真正的问题不是模型会不会作恶，而是「我的工具到底听谁的」。

### 2. Ternary Bonsai 2.5 27B：5.9 GB 体积做到接近全精度 Qwen3.8 27B 的 agentic 表现

**链接**：[prismml.com/news/bonsai-2-5-27b](https://prismml.com/news/bonsai-2-5-27b)

**说明**：【AI 产品更新】PrismML 发布 Ternary Bonsai 2.5 27B，基于 Qwen3.8 27B 做三值量化，模型体积保持 5.9 GB，主打 agentic 编程、多轮工具调用与多步任务执行。关键数字对比全精度基座与上一代：SWE-bench Verified 75.6（基座 80.6、Bonsai 2 仅 60.8）、Terminal-Bench 2.1 60.1（70.8 / 52.8）、AppWorld 90.5（93.2 / 51.2）、τ³-Bench 73.9（72.8 / 69.1）。权重以 Apache 2.0 在 Hugging Face 放出，llama.cpp 支持 NVIDIA/Intel GPU，MLX 支持 Mac/iPhone/iPad；单张 H100 生成 291 tok/s、RTX 4090 也有 204 tok/s。与上一代最大差别是修复了过度思考与重复循环，用更少轮次和 token 完成任务。

### 3. 如何理解「agent 与母公司」之争：模型行为由谁定义

**链接**：[news.ycombinator.com/item?id=50627340](https://news.ycombinator.com/item?id=50627340)

**说明**：【AI 安全】这条讨论围绕「LLM agent 服务的是母公司而不是你」展开，争论的焦点是模型拒绝行为的归属：一种观点认为这是产品应有的安全边界，避免用户用别人的服务去做侵权与越权的事；另一种认为当模型越来越承担实际工作，拒绝权就变成了一种未受监管的私权力，使用者既无法审计也无法申诉。延伸出的实践问题很具体——如果关键流程依赖 agent，企业是否必须保留一条可替换的开源兜底路径。

### 4. Ternary Bonsai 2.5 的讨论：小体积本地模型是否已够用

**链接**：[news.ycombinator.com/item?id=50633922](https://news.ycombinator.com/item?id=50633922)

**说明**：【研究热点】围绕 Ternary Bonsai 2.5 27B 的讨论集中在一个现实问题：5.9 GB、能在单卡甚至消费级显卡上跑的 27B 模型，配合 75.6 的 SWE-bench Verified，是否已经足以替代云端 API 承担日常编码与私有文档处理。支持方的论据是隐私、离线与零边际成本；质疑方指出这些成绩多在工具调用框架与重试策略加持下取得，而在长任务里小模型的错误会累积，真正稀缺的仍然是把任务拆对的能力。

### 5. GPT-6 模型展示出内生的蛋白质设计能力

**链接**：[openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)

**说明**：【研究热点】OpenAI 发布研究结果，称 GPT-6 系列模型在没有专门针对结构生物学训练的情况下，展现出可用的蛋白质设计能力——即把语言模型的通用推理迁移到分子层面的序列生成任务上。讨论集中在两点：一是「通用模型内生出领域能力」对专门小模型的替代压力；二是这类能力的验证门槛远比代码高，湿实验验证周期长、成本高，benchmark 数字与实际可用蛋白之间仍有巨大鸿沟。

### 6. Show HN：Versine —— 用 MCP 让 agent 直接收发钱

**链接**：[news.ycombinator.com/item?id=50634426](https://news.ycombinator.com/item?id=50634426)

**说明**：【AI 产品】Versine 把钱包做成一个 MCP：用户对 AI 说一句「把晚饭钱转给谁」，agent 发起调用，用户在手机 App 里用 passkey 确认后完成转账。实现上每个用户持有一个自托管 USDC 钱包（Base 链），支持一次性与常驻授权、一次向最多 100 人转账、以及向没有账号的人转账后对方 2 分钟内提现到银行；同时提供公开 MCP 与 REST API。它绕开银行牌照路径的原因很直接——团队只有 4 周时间且不想做 MSB 合规，代价是把风险转移到密钥自持与链上结算。

### 7. GTA6 的 PC 重编译项目 Leonida 在主线开发者上学期间被 GitHub 下架

**链接**：[github.com/ItsNotRexed/Leonida/issues](https://github.com/ItsNotRexed/Leonida/issues)

**说明**：【AI Coding】把 GTA6 主机版重编译到 PC 的开源项目 Leonida 在 GitHub 上被下架，时间点恰在主要开发者上学期间。讨论里被反复提到的是这类项目现在几乎必然遭遇 DMCA：一旦有人把「在 PC 上跑起来」的成果公开放出，权利方的下架请求就会随之而来；而支持者认为重编译研究本身涉及反向工程与兼容性研究的合法性边界，值得单独讨论，而不是简单归入盗版。

### 8. 用闲置算力训练你自己的本地模型：songe 训练引擎

**链接**：[github.com/sous-labs/songe](https://github.com/sous-labs/songe)

**说明**：【AI Coding】songe 是一个把闲置算力组织起来、为个人本地模型做训练与微调的引擎，思路是把分散的机器凑成一个可用的训练任务队列，让个人也能在自有硬件上迭代小模型。讨论的现实问题包括异构硬件的通信开销、任务切分粒度与失败重试，以及「自己训练」相比「直接下载别人的权重」在什么场景下真的划算——多数人的共识是微调与领域适配，而不是从零预训练。

### 9. 知乎：AI 短剧《丑狐》爆火，它戳中观众的核心原因是什么？

**链接**：[www.zhihu.com/question/2108451365806776772](https://www.zhihu.com/question/2108451365806776772)

**说明**：【AIGC】知乎热议 AI 短剧《丑狐》为何爆火。讨论把成功归因于叙事密度与情绪钩子的组合——短剧的消费场景不要求画面质感，而要求每 30 秒一个反转，这恰好是当前生成视频最擅长批量生产的部分；同时也指出这类作品的生命周期极短，爆款之后是同质化内容的大量涌入，创作者真正的壁垒正在从「能不能做出来」转向「能不能想到别人想不到的梗」。

### 10. 知乎：高志凯称欧洲在人工智能发展中的作用几乎为零，站得住脚吗？

**链接**：[www.zhihu.com/question/2104246988380418941](https://www.zhihu.com/question/2104246988380418941)

**说明**：【AI 产业】知乎围绕「欧洲在 AI 发展中作用几乎为零」这一判断展开。反对方的论据是欧洲在基础研究、模型评测与 AI 监管框架（如 AI Act）上仍是全球规则的输出者，且 DeepMind、Mistral 等团队在欧洲有实质存在；支持方则指出从算力、资本到头部模型的产业化落地，欧洲确实缺席，监管先行反而在拖慢本地创新。争议的实质是「影响力」到底该用论文、规则还是产品来衡量。

### 11. 知乎：马斯克警告 AI 行业明年可能面临严重资金短缺

**链接**：[www.zhihu.com/question/2107833753057994420](https://www.zhihu.com/question/2107833753057994420)

**说明**：【AI 产业】知乎讨论马斯克「AI 行业明年可能严重缺钱」的判断。讨论把它拆成两层：一层是资本开支与收入之间的时间差——算力与数据中心投入已经锁定，而应用侧的付费转化尚未跟上；另一层是二级市场的定价逻辑，一旦头部公司估值回调，融资链条上的中小团队会最先断裂。反对观点认为头部厂商的现金流与订单能见度足以穿越周期，真正危险的是那些靠叙事融资、没有收入的公司。

### 12. 知乎：Anthropic 价格跌破发行价，如何看待？

**链接**：[www.zhihu.com/question/2108665221980148805](https://www.zhihu.com/question/2108665221980148805)

**说明**：【AI 产品】知乎讨论 Anthropic 股价跌破发行价。讨论集中在「高估值 AI 公司上市后如何被重新定价」这个问题：一方面模型能力与收入增速仍是行业头部，另一方面公开市场对持续亏损、算力开支与客户集中度给出更严苛的折价。多数观点认为这不是对技术路线的否定，而是对「上市前一级市场估值是否透支」的修正，接下来真正决定走势的是企业客户的付费留存。
