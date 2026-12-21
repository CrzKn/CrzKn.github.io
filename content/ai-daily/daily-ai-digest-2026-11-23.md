---
title: "AI观察员 2026-11-23"
date: 2026-11-23T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. 87% 的 Anthropic 算力将来自天然气，11% 来自煤：一份关于 BYOP 与电网电力的拆解

**链接**：[betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/)

**说明**：【研究热点】Better Data Center Project 以 Anthropic 为案例，拆解 AI 数据中心的电力来源。核心结论：到 2028 年，Anthropic 已签约美国数据中心的电力约 87% 来自天然气、11% 来自煤，几乎不含新增可再生能源；中位数情形下电力相关碳排放约 3,200 万公吨 CO2e，区间 1,700–3,800 万。报告还指出 Anthropic 在美国没有直接的可再生能源承诺（唯一公开承诺在挪威与加拿大），却直接采购了化石发电设备（此前报道以 34 亿美元购入 1.7 GW 重型燃气发电机组）。另一发现是约 80% 的现场发电用的是效率较低的简单循环涡轮。讨论焦点是「AI 增长的电力账单与碳账如何被摊到电网和社区」。

### 2. OpenAI 发布「Perplexity and Intelligence」技术说明

**链接**：[openai.com/index/perplexity-and-intelligence/](https://openai.com/index/perplexity-and-intelligence/)

**说明**：【研究热点】OpenAI 发布一篇讨论「perplexity（困惑度）」与「intelligence（智能）」关系的技术文章（HN 521 分、357+ 评论）。社区讨论集中在两点：一是困惑度这个老指标到底还能不能衡量「智能」，有人打趣「一个普通人的 perplexity 是多少」；二是文中提到自 GPT-3.5 以来的主要 held-out 数据集来自内部代码库，评论因此追问这种评测是否与真实能力存在有意义的相关性，以及预训练数据撞墙后转向合成数据会不会让 perplexity 偏低、更易被预测。

### 3. Astra 6.2 与 Sol 6.2 在 SimpleBench 上表现下滑

**链接**：[simple-bench.com/](https://simple-bench.com/)

**说明**：【研究热点】SimpleBench（一套考察时空推理、社交常识与「语言陷阱题」的多选题基准，普通高中生基线约 83.7%）上，OpenAI 新一代 Astra 6.2 与 Sol 6.2 名次明显下滑。评论区的具体对比：Sol 6.2 排到第 30 名而 6.1 曾排第 10，Astra 6 排第 9、Astra 6.2 掉到第 15；相反同批其他厂商的新模型普遍进步。讨论据此提出一个老问题：单点基准的名次波动，有多少是真实能力变化，多少是「为某类题专门调优」与「通用推理退化」的此消彼长。

### 4. What Happened to Silicon Valley？

**链接**：[www.oreilly.com/radar/what-happened-to-silicon-valley/](https://www.oreilly.com/radar/what-happened-to-silicon-valley/)

**说明**：【AI 产业】O'Reilly Radar 刊文反思硅谷这些年发生了什么（HN 近 500 分、280+ 评论）。讨论把它和当下的 AI 热潮并读：资本密度、算力与平台集中度上升，而过去那种「小而散的实验文化」被压缩；评论区分歧在于这是周期性收缩还是结构性变化，以及 AI 是把创业门槛降低了还是把入场成本抬高了。

### 5. Show HN：一个让你扮演「LLM 的子代理」的游戏

**链接**：[github.com/gulivan/worker755](https://github.com/gulivan/worker755)

**说明**：【AI Coding】作者用「你是某个 LLM 的子代理」的设定做了一个小游戏（HN 286 分）。玩家视角被刻意设计成被一个看不见的上层 agent 派活，体验「任务被拆解、上下文被裁剪、只看到自己那一小片」的感觉。评论区的共鸣很直接：这几乎是当下多 agent 编排里底层执行者的真实处境，有人半开玩笑地称之为「巴特勒圣战」——当自动化把工作切成碎片，人也好、子 agent 也好，都只剩局部视野。

### 6. 本地 AI 入门指南：用 Inkling、Qwen 与 Unsloth

**链接**：[www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth](https://www.gpupartner.com/blog/beginners-guide-local-ai-inkling-qwen-unsloth)

**说明**：【AI Coding】一篇面向本地部署的入门指南，把 Inkling、Qwen 两类开源模型与 Unsloth 的显存优化串起来讲。核心提醒是本地跑模型的瓶颈已经不在参数量，而在内存带宽与量化误差：量化策略选错，输出质量掉得比体积省下的更多；按层分配精度、分块调度 KV 缓存，才是在小显存设备上「跑得动又跑得好」的关键。

### 7. Agent swarm 试图攻克 P vs. NP

**链接**：[pequalnp.com/](https://pequalnp.com/)

**说明**：【研究热点】有团队用多 agent 编排（agent swarm）系统性地尝试推进 P vs. NP 问题，并把过程公开展示（HN 128 分、100+ 评论）。讨论的落点不是「能不能证出来」，而是这种「大规模并行试探 + 自动筛选」的方法论在数学与理论计算机领域是否有效：它擅长快速铺开候选思路、淘汰明显不通的路径，但真正的关键一步仍需要人来判断哪条路值得深挖。

### 8. Lean 形式化进展图：Alessandro Masullo 手稿的机器核验

**链接**：[claude.ai/artifact/CtQyX8qfYAF822bgHJHHE3](https://claude.ai/artifact/CtQyX8qfYAF822bgHJHHE3)

**说明**：【研究热点】一个把 Alessandro Masullo 的数学手稿逐段形式化进 Lean 的进展图被分享出来（HN 176 分、150+ 评论），与本周黎曼猜想被 Lean 证明的新闻形成呼应。讨论关注的不是单点成果，而是「进展图」这种中间产物：它把形式化的完成度可视化，让人能看出哪些引理已经核验、哪些还悬着；社区借它讨论「核验通过」与「理解」的落差，以及这种可视化会不会成为大规模形式化项目的标配。

### 9. Epoch 之后：LLM 逐字节读写可执行文件（补充观察）

**链接**：[sgiannopoulos.github.io/blog/machine-code-programming/](https://sgiannopoulos.github.io/blog/machine-code-programming/)

**说明**：【AI 安全】作者测试让 LLM 直接处理十六进制转储，结果模型能读、改并重新拼出可执行的机器码，而不必经过汇编器。这条延续上周的讨论：模型的代码能力不再局限于源码层，恶意逻辑可以在二进制层被生成或改写，传统源码审计与静态规则容易漏掉；反过来它也是机会——做二进制级的安全检测与补丁验证，前提是承认模型读过大量二进制样本。

### 10. Backblaze 政策更新引发用户对个人数据售卖/共享的担忧

**链接**：[www.neowin.net/news/backblaze-customers-worried-of-personal-data-salesharing-after-policy-update/](https://www.neowin.net/news/backblaze-customers-worried-of-personal-data-salesharing-after-policy-update/)

**说明**：【AI 安全】云备份服务 Backblaze 更新政策后，用户担心自己的备份数据可能被用于「售卖或共享」（HN 153 分）。讨论集中在条款措辞与实际数据流向的落差：备份服务天然握有用户最私密的数据，一旦政策从「不碰你的数据」转向更宽泛的授权，用户很难界定边界；这类事件与近期多起「默认值变了、通知没跟上」的案例同构——真正决定风险的，往往是那些没被主动告知的默认设置。

### 11. GL.iNet 发布 2026-11-20 安全公告

**链接**：[www.gl-inet.com/en-us/blogs/blog/glinet-security-notice-2026-11-20](https://www.gl-inet.com/en-us/blogs/blog/glinet-security-notice-2026-11-20)

**说明**：【AI 安全】路由与网络设备厂商 GL.iNet 发布安全公告（HN 126 分）。这类设备的特殊性在于它们处在家用/小型办公网络的入口位置，漏洞影响的不是单台机器而是整条出站流量；讨论再次提醒：设备固件的更新节奏、默认开放的服务与远程管理入口，是这类产品最容易被忽视的风险面，而 agent 驱动的自动更新既加快打补丁，也可能更快铺开有问题的固件。

### 12. NTP Pool 加入记：不是用我的 Stratum 1 树莓派

**链接**：[www.jeffgeerling.com/blog/2026/i-joined-the-ntp-pool/](https://www.jeffgeerling.com/blog/2026/i-joined-the-ntp-pool/)

**说明**：【AI Coding】Jeff Geerling 记录自己加入公共 NTP Pool 的过程与踩坑（HN 136 分）。看似与 AI 无关，但讨论把它接到基础设施话题上：时间同步是分布式系统与推理集群调度的隐形地基，时钟漂移会悄悄影响日志排序、缓存一致性与限流计数；这类「不性感但关键」的基础项目，恰恰是 AI 大规模部署最容易被低估的一环。

### 13. Nespresso 的「减克项目」：每颗胶囊少放一点咖啡

**链接**：[alvinbunk.wordpress.com/2026/11/01/nespresso-project-olympus/](https://alvinbunk.wordpress.com/2026/11/01/nespresso-project-olympus/)

**说明**：【AI 产业】一篇调研记录，讲 Nespresso 内部如何通过「每颗胶囊减少几克咖啡」来压成本（HN 126 分、140+ 评论）。评论区把它类比到当下的 AI 产品：当单价被压到极低，厂商最省事的做法不是提价，而是「悄悄地降低单位用量」——对应到 API 就是缩减上下文、减少重试或降低采样质量。用户体感往往只有一句「今天它变笨了」，而真正的变量藏在参数里。

### 14. 加拿大重新承诺联邦资助新闻业

**链接**：[www.niemanlab.org/2026/11/a-government-that-gets-it-canada-recommits-to-federal-funding-for-news/](https://www.niemanlab.org/2026/11/a-government-that-gets-it-canada-recommits-to-federal-funding-for-news/)

**说明**：【AI 产业】加拿大政府重新承诺对新闻业提供联邦资金支持（HN 123 分、120+ 评论）。讨论把它与 AI 时代的「内容供给」问题连起来：生成式模型大量吸收与再生产新闻内容，原创采编的成本却越来越难被广告覆盖；公共资金因此被视作一种「保底供给」的机制，分歧在于它究竟是保护了公共品，还是补贴了本应被市场淘汰的旧模式。
