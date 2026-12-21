---
title: "AI观察员 2026-12-20"
date: 2026-12-20T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. Anthropic 被指成为科学自由的最大威胁，Yann LeCun 等人发声批评

**链接**：[twitter.com/mark_k/status/2134189805395120497](https://twitter.com/mark_k/status/2134189805395120497)

**说明**：【AI 安全】围绕 Anthropic 对 Claude 施加的科研限制，图灵奖得主 Yann LeCun 等人批评该公司正成为科学自由的最大威胁。争议焦点是其从下一个 Opus 起屏蔽大模型预训练研究（数据、分词器、架构、优化器、扩展）的政策，批评者认为这会阻碍合法的学术探索，且由商业公司单方面决定哪些研究可做。

### 2. 开源社区发布 MITNC 许可证，在 MIT 协议上加条款禁止 Claude 参与代码

**链接**：[github.com/the-shop/mitnc](https://github.com/the-shop/mitnc)

**说明**：【AI 产业】开源社区发布 MITNC-1.0（MIT + NO CLAUDE）许可证，在标准 MIT 协议基础上增加条款，禁止使用 Claude 相关模型或工具处理该许可证下的代码。这是对 AI 编码工具大规模读取开源代码训练与生成的一种反制，引发关于开源许可证能否约束 AI 模型使用的讨论。

### 3. 研究者反映 Claude Opus 5.5 拒绝处理任何「生物学相关」代码

**链接**：[news.ycombinator.com/item?id=50968353](https://news.ycombinator.com/item?id=50968353)

**说明**：【AI 安全】一位生物医学领域博士后反映，Claude Opus 5.5 近期拒绝处理任何生物学相关代码，即使只是分析健康捐赠者的稳态数据、或撰写通用生物信息学工具的经费申请，会话也会被安全护栏标记并拒绝，Fable 5.2 暂未受影响。争议在于护栏对合法科研的误伤，以及模型供应商随时可能改变可用性的风险。

### 4. 「别再按 API 价格付 Claude 的钱」：性价比分析引发热议

**链接**：[lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)

**说明**：【AI 产品】有开发者基于 Artificial Analysis 智能指数分析指出，Anthropic 的 API 定价性价比偏低：在相同 token 单价（约每百万输入 40 美元、输出 8 美元）下，Claude 模型完成同样任务消耗的 token 远多于竞品；只有 Fable 5.2 位于成本-智能帕累托前沿，其余型号在同成本下多被 OpenAI 模型超越。结论是选择模型时应比较「每任务成本」而非单 token 价格。

### 5. OpenAI 发布预印本，宣称证明椭圆曲线 BSD 秩猜想

**链接**：[github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026](https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026)

**说明**：【研究热点】OpenAI 于 12 月 19 日发布预印本，宣称证明了椭圆曲线上的 Birch 和 Swinnerton-Dyer 秩猜想这一数学难题的相关结论。这是继 Navier-Stokes 方程、算术张量几何之后，OpenAI 在数学领域的又一成果，引发关于 AI 参与数学证明的原创性与验证方式的讨论。

### 6. OpenAI 用 AI 优化推理，DeepSeek、Kimi 等模型速度最高提升 116%

**链接**：[openai.com/index/faster-inference-with-etched](https://openai.com/index/faster-inference-with-etched)

**说明**：【AI 产品更新】OpenAI 于 12 月 18 日公布其推理优化成果：在 Etched 定制芯片上，用 28 小时自动构建并优化 Kimi-K3 推理 kernel，达到其预估性能天花板的 97%，相关方案用于为 DeepSeek、Kimi 等第三方模型做性能优化，推理速度最高提升 116%。相比人工调优，差别在于用 AI 自动生成最优 kernel，把优化周期从数周压缩到一天级别；具体价格与开放范围官方尚未披露。

### 7. Science 把 2026 年度科学突破授予「AI 改变数学」

**链接**：[www.zhihu.com/question/2117316254675628189](https://www.zhihu.com/question/2117316254675628189)

**说明**：【研究热点】Science 将 2026 年度科学突破授予「AI 改变数学」，引发讨论。此前 OpenAI 已连续公布 Navier-Stokes 方程、BSD 猜想等多项 AI 生成的数学成果，支持者认为 AI 正在成为数学发现的核心工具，质疑者则关注结果的可验证性与原创性归属。

### 8. DeepSeek 回应 Claude Code 跑分，称绝不会只适配自家产品

**链接**：[www.zhihu.com/question/2117543860473684943](https://www.zhihu.com/question/2117543860473684943)

**说明**：【AI Coding】DeepSeek 回应外界用 Claude Code 为其模型跑分的做法，称绝不会像某些模型一样只适配自家产品。分歧在于模型厂商是否应为自家模型专门优化编码工具链，以及跨平台跑分结果能否真实反映模型的通用编码能力。

### 9. GPT-6.3 Astra 用得顺手吗？旗舰模型体验讨论

**链接**：[www.zhihu.com/question/2115451059653158350](https://www.zhihu.com/question/2115451059653158350)

**说明**：【AI 产品】围绕 GPT-6.3 Astra 的实际使用体验展开讨论。作为 OpenAI 12 月推出的旗舰模型，用户就其在编码、推理与日常任务中的表现、与上一代及竞品的差异交换看法，焦点集中在能力是否匹配其定位与成本。

### 10. 2026 年，具身真的走向智能了吗？

**链接**：[www.zhihu.com/question/2111772098490397429](https://www.zhihu.com/question/2111772098490397429)

**说明**：【研究热点】围绕 2026 年具身智能是否真正走向智能展开讨论。分歧在于当前机器人能否在真实环境中实现可靠的感知-决策-行动闭环，以及大模型能力的提升是否已转化为通用的具身操作能力。
