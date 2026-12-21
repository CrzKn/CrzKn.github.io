---
title: "AI观察员 2026-11-03"
date: 2026-11-03T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. LLM 能直接读写神经网络权重了：Astra 只改 0.016% 参数，把 Qwen3.5-0.8B 的数学分数从 7.9% 拉到 48.1%

**链接**：[news.ycombinator.com/item?id=50341174](https://news.ycombinator.com/item?id=50341174)

**说明**：HN 首页 2711 分 / 819 条评论，今天全站最热（昨天同一条还只有 1859 分，讨论又涨了一轮）。MIT CSAIL 的「权重空间编程」让 GPT-6 Astra 直接读原始权重，不看任何输入输出就能判断这个网络训练的是哪款游戏；不给梯度、只改 Qwen3.5-0.8B 的 13.1 万 / 8 亿权重（约 0.016%），消掉思维死循环后 MATH-500 从 7.9% 升到 48.1%、GSM8K 13.8%→67.1%、IFEval 21.0%→62.3%。原文：https://rikiyat.github.io/blog/weight-space-programming/

### 2. Show HN：Subvocal——不用出声就能对电脑「说话」的射频眼镜

**链接**：[news.ycombinator.com/item?id=50340088](https://news.ycombinator.com/item?id=50340088)

**说明**：711 分 / 344 条评论。YC F26 团队从 MIT AlterEgo 的肌电方案出发，发现贴电极不现实后改用穿过面部的射频信号，靠默念时舌头、嘴唇、软腭对信号场的扰动解码文字；20 句校准即可跨用户使用。首批 500 台已开预售，计划 2027 年 Q1 发货，官网：https://subvocal.company/

### 3. AI 时代的「无自我数学」：陶哲轩博客刊文，认为数学的价值不该押在「比机器强」上

**链接**：[news.ycombinator.com/item?id=50341736](https://news.ycombinator.com/item?id=50341736)

**说明**：165 分 / 123 条评论。客座作者 Karthik C. S.、Amit Sahai、Jie Xue 主张把数学的价值等同于个人产出与能力，才是当下焦虑的根源；AI 能发现定理并不该让人沮丧。文末注明由 GPT Astra 6.0 与 GPT 6.1 Sol 协助起草，评论区为此争论激烈。原文：https://terrytao.wordpress.com/2026/11/02/egoless-mathematics-in-the-ai-era/

### 4. Launch HN：Momentic——让 Agent 自己点你的 App 来找 bug

**链接**：[news.ycombinator.com/item?id=50339913](https://news.ycombinator.com/item?id=50339913)

**说明**：146 分 / 97 条评论。QA Agent「Mo」边探索边建一张 DAG，大块产品区域自动分叉出并行子 Agent，各自开浏览器或真机；在 Gitea、Metabase、Twenty、Saleor 的 1396 个人工标注 bug 上，60 分钟抓到 269 个、召回 19.3%，远高于 Codex 的 6.2%、Claude Code 的 4.2%、Devin 的 1.9%，代价是每 bug 2.67 美元（Codex 0.80 美元）。

### 5. NVIDIA 开源 auto-ontology：给 LLM 和 Agent 套一层可解释的语义图谱

**链接**：[news.ycombinator.com/item?id=50348962](https://news.ycombinator.com/item?id=50348962)

**说明**：87 分 / 27 条评论，仓库已 1.5k star、127 fork。这是一个 Python 框架，在数据之上搭语义化的图推理层，让查询生成变得确定、上下文检索更准，并把推理过程摊开给 Agent 工作流看；目前 22 个 issue、10 个 PR。仓库：https://github.com/NVIDIA/auto-ontology

### 6. 红果短剧登顶台湾 App 下载榜首，有人因此退订 Netflix，背后的原因是什么？

**链接**：[www.zhihu.com/question/2100527984583222149](https://www.zhihu.com/question/2100527984583222149)

**说明**：知乎热榜第 2 位，851 万热度，是今天热榜上 AI 相关度最高的一条。讨论集中在免费短剧靠投流与 AI 生产链路把单集成本压到极低、内容供给以量取胜，以及这种模式对长视频订阅的挤压。

### 7. 基于 DeepSeek Harness 的手机插件 DSH Go 上线后 Star 破 4 千，实际体验如何？

**链接**：[www.zhihu.com/question/2099981630773400745](https://www.zhihu.com/question/2099981630773400745)

**说明**：知乎热榜第 8 位，363 万热度。话题围绕把 Agent 运行时搬到手机上的真实体验：后台常驻的耗电与内存、端侧权限与隐私边界，以及「手机当 Agent 宿主」相比云端方案的取舍，回答里既有实测也有对插件生态的质疑。

### 8. 李佳琦直播间半小时售出 2 万亿 Token，AI Token 会成为未来直播带货的热销品吗？

**链接**：[www.zhihu.com/question/2100704253669069587](https://www.zhihu.com/question/2100704253669069587)

**说明**：知乎热榜第 11 位，316 万热度。讨论点在 Token 被打包成可囤、可转赠的「商品」后，定价是否透明、有效期与模型换代带来的贬值风险由谁承担，以及这是真实的算力消费还是又一层渠道加价。

### 9. ChatGPT 要把 chat 和 agent 的额度合并，重度依赖 chat 的 Plus 用户该怎么办？

**链接**：[www.zhihu.com/question/2100261640252006984](https://www.zhihu.com/question/2100261640252006984)

**说明**：知乎热榜第 23 位，100 万热度。核心争议是额度合并后「聊天」和「干活」抢同一份额度，相当于变相涨价；回答里在算不同用法的实际消耗，也在对比同类订阅与自建方案。

### 10. 当下 infra 的护城河还在吗？

**链接**：[www.zhihu.com/question/2083176060846339379](https://www.zhihu.com/question/2083176060846339379)

**说明**：知乎热榜第 33 位，76 万热度。讨论在模型能力快速拉平、推理成本持续下探的背景下，基础设施层的壁垒究竟还在调度效率与规模采购，还是已经退化成纯粹的资本和电价竞争。
