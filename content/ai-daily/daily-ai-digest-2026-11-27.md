---
title: "AI观察员 2026-11-27"
date: 2026-11-27T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. OpenAI 证明矩阵乘法指数 ω 恰为 9/4，首次给出 ω>2 的下界

**链接**：[scottaaronson.blog/?p=10379](https://scottaaronson.blog/?p=10379)

**说明**：【研究热点】OpenAI 上传论文，同时给出矩阵乘法指数 ω 的上下界——ω = 9/4，等于一个有理数。上界对应可构造的算法，下界证明任何算法都不可能更快，这是自 1969 年 Strassen 证明 ω<3 以来第一次有人证出 ω>2 这类下界。同一批论文还证明有限傅里叶变换所需线性门数为 N(log N)^{1/2+o(1)}，上下界兼得，超过 1960 年代 FFT 的 O(N log N)。计算机科学家 Scott Aaronson 称这是他第一次「从心底感到」P≠NP 的证明已经不远。

### 2. OpenAI 与 Anthropic 疑似掌握多项式时间整数分解，RSA 加密或面临根基动摇

**链接**：[www.morerss.com/%E6%9C%BA%E5%99%A8%E4%B9%8B%E5%BF%83](https://www.morerss.com/%E6%9C%BA%E5%99%A8%E4%B9%8B%E5%BF%83)

**说明**：【AI 安全】Aaronson 在博客中引用多个消息源称，OpenAI 与 Anthropic 中至少一家、甚至两家，可能已找到经典计算机上多项式时间的大整数因式分解算法。若属实且可实际运行，1977 年问世、至今支撑互联网加密与数字签名的 RSA 体系将失去安全基础——证书可被伪造、恶意更新可通过签名验证。他强调自己未看到细节、不愿传播未经证实的传闻，并提醒不要把注意力全放在「比特币钱包会不会没了」上。

### 3. GPT-6 Astra 或已参与发现量子引力突破，斯坦福物理论文引热议

**链接**：[arxiv.org/abs/2611.34924](https://arxiv.org/abs/2611.34924)

**说明**：【研究热点】arXiv 上出现一篇 83 页论文《An algebraic quantization of gravity from the null cone》，作者 Venkatesa Chandrasekaran 同时是 OpenAI 推理团队研究员与斯坦福 Leinweber 理论物理研究所学者。论文提出四维真空广义相对论的非微扰量子化候选方案：放弃传统的 3+1 类空切片，改用相交光锥拼成的「因果菱形」求解约束，走代数量子场论路线证明跃迁振幅绝对收敛，并以「引力时钟」导出离散面积谱与黑洞熵的 106/45 单圈修正（与 2013 年经典结果吻合）。致谢中披露与 GPT-6 Astra 协作数月、消耗约 4 亿 token。需要澄清的是，它处理的是纯引力、不含其他三种相互作用，尚非「大一统理论」，且未经同行评议。

### 4. 腾讯元宝被曝大裁员

**链接**：[www.zhihu.com/question/2109350965136705198](https://www.zhihu.com/question/2109350965136705198)

**说明**：【AI 产业】网传腾讯元宝团队大幅裁员。讨论集中在两件事：一是大厂 AI 助手在巨量投放后仍未跑出稳定留存，投入产出比被重新审视；二是团队收缩是否意味着产品路线从「自研 C 端助手」转向把模型能力嵌进微信、QQ 等既有流量入口，把 AI 当作功能而非独立 App。

### 5. 如何评价 DeepSeek 网页和 App 端开始展示消耗额度

**链接**：[www.zhihu.com/question/2109411707877695723](https://www.zhihu.com/question/2109411707877695723)

**说明**：【AI 产品】DeepSeek 开始在网页与 App 端向用户展示调用消耗的额度。讨论认为这是为后续计费或限流做的前置铺垫，也有人担心免费额度收紧会影响它此前靠「便宜好用」积累的口碑；另一派认为把用量透明化本身是好事，比悄悄降低上下文或响应速度更体面。

### 6. Claude 正式推出 Install as App 功能

**链接**：[www.zhihu.com/question/2108872908412032307](https://www.zhihu.com/question/2108872908412032307)

**说明**：【AI 产品更新】Anthropic 为 Claude 上线 Install as App 功能，用户可把 Claude 作为独立桌面应用安装到本机，脱离浏览器标签页使用，安装后可直接从桌面或任务栏启动。与上一代只能待在浏览器里的形态相比，这一步补上了它与 Codex、Gemini 等桌面端客户端在产品体验上的差距，争议点在于本地应用与网页版能力是否完全对齐、以及企业环境下的部署与权限管控如何处理。

### 7. Axios 报道 OpenAI 与 Anthropic 内部模型太强，可能已无法安全发布

**链接**：[www.zhihu.com/question/2108663109493715917](https://www.zhihu.com/question/2108663109493715917)

**说明**：【AI 产品】Axios 援引二十多位了解内部讨论的人士称，OpenAI 与 Anthropic 尚未公开的内部模型能力增长过快，不少员工开始担心这些模型能否被安全地向公众发布。OpenAI 发言人也表示新的安全要求可能拖慢发布节奏。讨论把它与此前的密码学传闻联系起来：如果模型真的具备足以威胁现有密码体系的数学能力，「不敢发」就不再是商业策略，而是安全评估的真实结果。

### 8. Google 将允许 AI agent 直接使用其 MCP 服务器

**链接**：[news.ycombinator.com/item?id=50392441](https://news.ycombinator.com/item?id=50392441)

**说明**：【AI Coding】Google 宣布让第三方 AI agent 通过 MCP 协议接入自家的服务端工具。讨论关注的不是接入本身，而是权限边界：agent 拿着用户的凭据去读邮件、改日历、动文档，一旦提示注入就能把「读」变成「写」；也有人指出 MCP 缺乏细粒度的授权与审计，走这一步之后出事很难追溯到底是谁授权的。

### 9. Show HN：Moat —— 一个 OpenRouter 的替代品

**链接**：[news.ycombinator.com/item?id=50393102](https://news.ycombinator.com/item?id=50393102)

**说明**：【AI 产品】作者做了个 OpenRouter 的替代路由层 Moat，统一多家模型供应商的接口。讨论的焦点是这类「模型网关」的真实价值：省掉多家 SDK 的适配成本、按成本与延迟自动切换，但代价是多一跳延迟、多一处能看到你全部 prompt 的中间人；也有人质疑在官方 SDK 越来越统一的今天，这层抽象还能撑多久。

### 10. AMD 专用版 llama.cpp 分支发布

**链接**：[news.ycombinator.com/item?id=50390855](https://news.ycombinator.com/item?id=50390855)

**说明**：【AI Coding】有人针对 AMD 显卡维护了一个专门的 llama.cpp 分支，补上上游对 AMD 支持不足的部分。讨论集中在本地推理的硬件现实：NVIDIA 靠 CUDA 生态一家独大，AMD 在 ROCm 的软件成熟度上仍有差距，靠社区打补丁能缓解但难成体系；对只求在自有机器上跑通模型的人来说，这类分支比等官方支持更实际。
