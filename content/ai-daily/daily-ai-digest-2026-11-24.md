---
title: "AI观察员 2026-11-24"
date: 2026-11-24T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 英伟达董事会宣布即日起恢复黄仁勋总裁、CEO 与董事职务

**链接**：[www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html](https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-ceo.html)

**说明**：【AI 产业】英伟达董事会以全票方式撤销此前的免职决定，黄仁勋在离开 11 天后重新出任总裁、首席执行官与董事。市场给出的反馈极其剧烈：美股当日英伟达单日暴涨超 31%，市值增加约 9500 亿美元，创下全球单日市值增幅纪录。争议点在于，11 天内推翻自家决议让公司治理的可信度受损，尤其在全球监管与国家安全审查的语境下，「谁能代表英伟达与政府谈判」这个问题被放大成了一桩更大的政治事件。

### 2. Yann LeCun：Dario 在制造恐慌，好让开源模型被禁、以便他继续掌控局面

**链接**：[twitter.com/ylecun/status/2124550037912920090](https://twitter.com/ylecun/status/2124550037912920090)

**说明**：【AI 安全】图灵奖得主 LeCun 公开指责 Anthropic CEO Dario Amodei 反复放大 AI 灾难叙事，动机是推动立法把开源权重模型打成非法，从而让少数闭源厂商垄断能力。这场辩论的实质是安全话语与商业护城河的边界：同一套「能力太危险所以不能公开」的论证，既可以是真的风险管理，也可以是有效的竞争壁垒，而目前没有外部机制能区分二者。

### 3. GLM-5.4：智谱用首个 Loop Transformer 走向通用编程

**链接**：[z.ai/blog/glm-5.4](https://z.ai/blog/glm-5.4)

**说明**：【AI 产品更新】智谱发布 GLM-5.4 并首次公开其 Loop Transformer 架构，主打「通用编程」能力，宣称在跨语言重构与多步工具调用上比上一代更稳。目前该版本已在智谱开放平台上线 API，个人开发者可注册直接调用，具体计费按其标准 token 档位；官方同时放出了技术博客与消融结果。与前代最大差别在架构层面——用循环复用的 Transformer 层替代单纯堆参数，代价是可解释性与训练稳定性的取舍。

### 4. NariQ：把 Qwen3.8-27B 压到 10 GB 文件里，保留 BF16 级表现

**链接**：[huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF)

**说明**：【研究热点】NariQ 团队对 Qwen3.8-27B 做 3 位及以下量化，宣称是首个在长程 agentic 任务上不掉 BF16 水平的极低比特量化。关键数字：DeepSWE 39.8（BF16）对 41.0（3-bit）、Terminal-Bench 2.1 62.6 对 63.8、AIME 97.7 对 98.3，到 2.5-bit 仍基本持平，2-bit 才开始明显下滑（DeepSWE 28.6）。挑战在于要用他们自己 fork 的 llama.cpp 才能跑，生态兼容性仍是硬门槛。

### 5. Shirudo：OpenAI 与思科联合开源的补丁前 Linux 防护运行时

**链接**：[openai.com/index/introducing-shirudo/](https://openai.com/index/introducing-shirudo/)

**说明**：【AI 安全】OpenAI 与思科联合发布 Shirudo，一个开源运行时，用于在漏洞已披露但补丁尚未落地的时间窗口内屏蔽未修补的 Linux 系统——相关 CVE 的攻击面在补齐之前就已封堵。发布方式是官方工程博客加开源仓库，企业可直接集成进现有运维链路。它针对的问题是安全运营里最尴尬的那段空当期：修复窗口动辄数周，而攻击者的武器化通常只需数小时。

### 6. Ladybird 浏览器进入 alpha 阶段

**链接**：[ladybird.org/posts/alpha/](https://ladybird.org/posts/alpha/)

**说明**：【AI Coding】Ladybird 宣布进入 alpha：从零自研渲染引擎与 JavaScript 引擎（LibWeb/LibJS），不基于 Chromium 或 Gecko，如今已经能作为日常浏览器跑完整页面。讨论焦点在于「一个非大厂团队重写浏览器引擎」这条路是否还有现实空间——规范体量与测试矩阵都是十年量级的投入，但 alpha 意味着它第一次可以被外界当作产品而不是实验来评估。

### 7. VP ≠ VNP 在所有域上成立（附 Lean 形式化论文）

**链接**：[github.com/anthropics/formal-math/tree/main/vp-vnp](https://github.com/anthropics/formal-math/tree/main/vp-vnp)

**说明**：【研究热点】有作者在 Anthropic 的形式化数学仓库里放出 VP ≠ VNP 在所有域上的证明及论文，并配套 Lean 形式化代码。这是复杂度理论里长期悬而未决的分支问题，一旦结论成立影响深远；讨论的谨慎点在于：形式化只保证「证明的推理链无错」，但前提定义是否符合领域公认表述、以及论文的原始思路是否正确，仍需要同行按数学传统逐条审阅。

### 8. Show HN：Type-C —— 给 C 语言加上变体、Optional、泛型与模式匹配

**链接**：[github.com/stass/type-c](https://github.com/stass/type-c)

**说明**：【AI Coding】Type-C 的做法是把 TypeScript 式的预处理器架在 C 之上：写 `.tc` 文件即可用 sum type、pattern matching、try/try 传播错误，最终仍由原 C 编译器生成目标码，因而不引入运行时、可编译进内核或裸机代码，且完整兼容 C11。作者的核心诉求是「不想为了一点表达力就把整个代码库迁到 Rust 或 OCaml」，只改单个文件就能受益。

### 9. 陶哲轩等：AI 时代的无我数学——论文注明由 GPT Astra 6.0 与 6.1 Sol 协助起草

**链接**：[terrytao.wordpress.com/2026/11/02/egoless-mathematics-in-the-ai-era/](https://terrytao.wordpress.com/2026/11/02/egoless-mathematics-in-the-ai-era/)

**说明**：【AI 产品更新】陶哲轩博客发布客座文章，作者为 Karthik C. S.、Amit Sahai 与 Jie Xue，并提出「无我数学（egoless mathematics）」的概念：在 AI 已能参与猜想生成与证明草拟的阶段，数学共同体需要新的署名与归因规范。文中明确声明起草过程使用了 GPT Astra 6.0 与 GPT 6.1 Sol 协助，属于公开披露 AI 参与学术写作的样本；与前代做法的差别不在工具，而在于把「AI 是合作者」写进了版面约定。

### 10. 知乎热议：英伟达暴涨 31%、单日市值增 9500 亿美元，行情能持续多久？

**链接**：[www.zhihu.com/question/2108463757307240853](https://www.zhihu.com/question/2108463757307240853)

**说明**：【AI 产业】知乎讨论围绕英伟达单日暴涨 31%、市值一夜增加约 9500 亿美元展开。看多一方认为这是对 AI 算力需求定价的一次重估，英伟达的订单能见度与毛利率仍未见顶；看空一方强调单日如此幅度的上涨更多来自空头挤压与治理事件的情绪修复，与基本面兑现之间存在时间差，且客户自研芯片的替代压力在加速。
