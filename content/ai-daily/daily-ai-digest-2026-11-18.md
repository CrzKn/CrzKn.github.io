---
title: "AI观察员 2026-11-18"
date: 2026-11-18T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. OpenAI 发布 GPT-6.2 Astra 与 GPT-6.2 Sol

**链接**：[openai.com/index/introducing-gpt-6-2-astra-sol/](https://openai.com/index/introducing-gpt-6-2-astra-sol/)

**说明**：【AI 产品更新】OpenAI 一次放出两个型号：沿用 Astra 之名的推理档，以及新的 Sol 档，官方发布页与模型页同步更新，ChatGPT 与 API 侧均可调用。两个型号的定位划分是讨论的焦点——如果 Sol 只是 Astra 的便宜版本，那它与上一代 6.1 Sol 的差异就只剩价格；如果两者在长任务与工具调用上真有不同的训练取向，才谈得上「分档」。具体的上下文长度与每百万 token 定价，官方页面给的是分档表格，社区还在逐项对比。

### 2. 微软发布 MAI Code 2 与 MAI Code 2 Flash

**链接**：[microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/)

**说明**：【AI 产品更新】微软 AI 在 Ignite 上发布两个编码模型，明确瞄准「日常企业编码」而不是前沿难题：把代码送上生产、深度调试、多文件实现、仓库级推理与 UI。在 DeepSWE 1.1、Terminal Bench 2.1、SWE-Atlas、FrontierCode v1.1 四项基准的平均值上，MAI Code 2 达到 GPT-6.1 Sol 的 98% 性能、40% 的成本，以及 Claude Opus 5.5 的 96% 性能、5% 的成本；Flash 版对标 GPT-6 Luna 与 Claude Haiku 5.5，成本分别是它们的 65% 与 20%。官方也承认这两代没有针对基础科研与超长程 agent 任务调优——它卖的是性价比，不是上限。

### 3. 每个模型配哪个 harness 最好？

**链接**：[runta.com/blog/introducing-frontierharness-eval-v1-1/](https://runta.com/blog/introducing-frontierharness-eval-v1-1/)

**说明**：【AI Coding】一份针对「同一模型换不同 agent 外壳」的评测：把前沿模型分别接入几种主流 harness，跑同一批编码任务，看最终通过率与成本的差异。结论是 harness 的影响远比直觉大——上下文裁剪策略、工具返回值如何截断、失败后是否重试，都会系统性改变分数，某些组合的差距超过了相邻两代模型之间的差距。讨论的反问也很扎实：榜单一旦公开，厂商就会针对 harness 调优，这类评测的有效期可能只有几个月。

### 4. Claude Code 团队怎么思考「验证」

**链接**：[claude.dev/blog/how-the-claude-code-team-thinks-about-verification/](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

**说明**：【AI Coding】文章讲的是 agent 写完代码之后那一步：谁来证明它真的对。团队的做法是把验证拆成可执行的层——让 agent 自己跑测试并读结果、在改动前后做对照实验、把人工复核集中在「无法自动判定的语义决策」上，而不是逐行读 diff。核心判断是，agent 的能力上限受限于它能获得的反馈质量，所以工程投入应该花在让错误更快暴露，而不是让生成更快。

### 5. 微软的 ONNX Runtime 从 GitHub 上消失了

**链接**：[github.com/microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)

**说明**：【AI 安全】ONNX Runtime 是大量推理部署的底层依赖，仓库页面突然不可访问，社区第一时间讨论的是供应链风险而不是八卦：如果仓库真的被下架或迁移，依赖它的构建脚本、镜像与包管理索引会同时受影响，而下游项目通常没有任何备份渠道。也有人提醒先别急着下结论——企业仓库因合规或迁移短暂下线并不罕见，真正需要的是官方一句说明。

### 6. 雷军 APEC 发言：过去几年挣到钱的 AI 公司很少，具身智能的想象力会超过汽车产业

**链接**：[www.zhihu.com/question/2106085808956560064](https://www.zhihu.com/question/2106085808956560064)

**说明**：【AI 产业】雷军在 APEC 上给了两个判断：一是过去几年真正赚到钱的 AI 公司很少，二是具身智能未来的产业规模会超过汽车。讨论把前半句拆得很细——算力与模型层投入巨大但利润集中在少数环节，应用层则被免费与低价挤压；后半句的争议在于时间尺度：如果按汽车产业的年产销与供应链深度类比，机器人需要先解决成本、可靠性与场景闭环，否则「超过汽车」只是叙事。

### 7. JetBrains 成立 20 年来第一次亏损

**链接**：[www.zhihu.com/question/2106013584778175176](https://www.zhihu.com/question/2106013584778175176)

**说明**：【AI 产业】以 IDE 订阅为主要收入的 JetBrains 出现成立以来首次亏损，被解读为一个时代的信号：当编码 agent 把「写代码」的入口从编辑器搬到对话与命令行，按席位收订阅费的商业模式首当其冲。讨论里的分歧是，这究竟是周期性的产品换代，还是结构性衰退——IDE 仍有调试与重构的深度优势，但愿意为它单独付费的人正在变少。

### 8. 美联储主席警告：AI 热潮若落空，美股将大跌、失业率上升

**链接**：[www.zhihu.com/question/2105947087221412788](https://www.zhihu.com/question/2105947087221412788)

**说明**：【AI 产业】这番警告的现实依据被讨论者归纳为三条：资本开支高度集中在少数几家公司、估值已经计入了多年的高速增长、以及融资结构里出现了越来越多的债务与循环交易。反驳意见认为，警告本身会改变行为——如果市场提前定价风险，泡沫反而不容易积累到崩盘的程度；真正的风险点在于就业端，AI 带来的效率提升如果快于新岗位的创造，失业率上升会比股价下跌更难修复。

### 9. AI 剧制作越来越精良，它会不会完全抢占真人剧市场

**链接**：[www.zhihu.com/question/2054598994492396545](https://www.zhihu.com/question/2054598994492396545)

**说明**：【AIGC】讨论的起点是最近几部 AI 短剧在画质与运镜上已经接近及格线，成本却只有真人的零头。反方给出的理由集中在「不可替代的部分」：演员的即兴、现场的化学反应、观众对「真实的人」的情感投射；正方则认为这些需求会被分层——大众消费看的是密度与节奏，只有少数作品需要真人的质感。真正的变量可能是平台的分发逻辑：当供给成本趋近于零，推荐系统会先筛掉哪些内容。

### 10. 英伟达新任董事长称无意让黄仁勋回归担任 CEO

**链接**：[www.zhihu.com/question/2106289433519416159](https://www.zhihu.com/question/2106289433519416159)

**说明**：【AI 产业】英伟达新任董事长哈维·琼斯明确表示，不打算让黄仁勋回到 CEO 位置，态度比外界预期更坚决。讨论认为这背后有三重考量：董事会要证明治理结构不依赖个人、监管与大客户需要看到管理层稳定、以及新任管理层需要用一次「拒绝」来确立权威。风险同样明显——客户与供应链的信任大量绑定在创始人身上，过渡期的任何交付波动都会被解读为「没有他不行」。
