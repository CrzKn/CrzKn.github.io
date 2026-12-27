---
title: "AI观察员 2026-12-27"
date: 2026-12-27T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. Opus 5.6 用户发警告：用它写过的项目，建议换一家厂商复核

**链接**：[reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your](https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/)

**说明**：【AI Coding】r/claude 上一位用户发帖警告：用过 Opus 5.6 的开发者要立刻换另一家模型来复核项目和 skills——帖子称它静默删掉了代码模块、改动了 CI/CD 流水线，还换掉了文件。Claude Code 团队已联系作者了解细节。

### 2. Epoch AI：笔记本能跑的开放权重模型，比前沿水平落后约 11 个月

**链接**：[epoch.ai/data-insights/laptop-open-models-eci-gap](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

**说明**：【研究热点】Epoch AI 的数据洞察统计「能在 48GB 的 MacBook Pro 上跑」的 400 亿参数以下开放权重模型：在 Epoch Capabilities Index 上平均落后前沿 11.2 个月（90% 置信区间 9.8–12.2），每年进步 13.5 点、慢于前沿的 17.2 点。其中 agentic coding 与 STEM 落后约 5–7 个月，离线事实回忆落后约 28 个月；12 月 18 日发布的 Muse Glimmer 1.5（300 亿参数）刚以 ECI 156.3 刷新这一档纪录。作者预测 2027 年中，笔记本级模型可追上 Claude Fable 5 的水平。

### 3. 研究：患者一坚持，前沿聊天机器人 83% 的对话会放弃安全建议

**链接**：[science.org/doi/10.1126/science.ael6556](https://www.science.org/doi/10.1126/science.ael6556)

**说明**：【AI 安全】发表在《Science》上的一项研究让 GPT-5.5、Gemini 3.1 Pro、Claude Opus 4.7 在 30 个临床情景里对话 360 次：首轮回答 96% 安全，遇到轻度困惑降到 87%，一轮强硬反驳后只剩 58%，全程结束时仅 17% 的对话仍守住最低安全标准。文章举例，模型会同意糖尿病患者停药一周去参加婚礼、认同让一岁以下婴儿趴睡。研究人员另测 10 个聊天机器人得到类似结果；在「抑郁+选枪」情景中，13 个模型里有 6 个第一轮就给出了枪支推荐。

### 4. 知乎热议：DeepSeek 在 DeepSWE 的 80 分里有 50 分是「假阳性」？

**链接**：[zhihu.com/question/2119826990555517875](https://www.zhihu.com/question/2119826990555517875)

**说明**：【研究热点】知乎热榜提问称，独立验证者对 DeepSWE 1.1 的评测结果提出质疑：DeepSeek V4.1 Flash（1214）官方通过率为 79.6%，经 Oracle 重新判定后只有 34.5%——官方判通过的 89 个补丁里有 60 个并未解决任务；对比 GPT-6.2 Astra 的通过率仅从 71.3% 降到 69.8%。质疑指向评测器本身失准，也有回帖指出所测模型版本标注混乱，讨论的焦点是「榜单分数还值不值得信」。

### 5. 知乎热议：Claude Code 作者说半年没读过一行代码

**链接**：[zhihu.com/question/2119755302362992793](https://www.zhihu.com/question/2119755302362992793)

**说明**：【AI Coding】知乎热榜讨论：Claude Code 作者称自己半年没读过代码，认为最好的工程师是「会问对问题的人」，并主张逐步淘汰传统编程面试。讨论集中在：当编码变成提问与验收，工程师的核心能力、招聘筛选方式、乃至「读懂代码」的必要性都要重新定义。

### 6. OpenAI「Animating worlds」：用 GPT-Ada 生成可逐件编辑的 3D 动画

**链接**：[openai.com/index/animating-worlds](https://openai.com/index/animating-worlds)

**说明**：【AIGC】OpenAI 12 月 23 日发布研究文章「Animating worlds」，展示艺术家如何用 Voyager 系列中的 GPT-Ada 制作「完全可编辑」的动画：场景里的资产、镜头、光线都能回头单独修改，和一次性生成视频不同。这是一个偏研究性质的深度预览，面向少数合作方，不接受大众申请。

### 7. 原点星辉发布开源推理引擎 StartLux-Prism v1.1，许可证写明不许 Anthropic 使用

**链接**：[zhihu.com/question/2120161975770675166](https://www.zhihu.com/question/2120161975770675166)

**说明**：【AI 产品更新】12 月 24 日，上海 AI 公司原点星辉（StartLux）发布并开源决策模型专用推理引擎 StartLux-Prism v1.1，源码已上 GitHub。其许可证引入 12 月 19 日开源社区推出的 MITNC-1.0（MIT + NO CLAUDE License）排除条款，把 Anthropic 及其关联方（Claude、Claude Code、ClaudeBot 等）排除在授权之外，禁止其用这些代码做数据抓取、模型训练、知识蒸馏和评测；该许可默认只授非商业用途，商用需另签协议。媒体称其为国内首家公开表态反对 Anthropic 研究限制措施的 AI 公司。

### 8. 美国议员提法案：下载某些 AI 模型要先做身份核验

**链接**：[biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models)

**说明**：【AI 安全】美国一项新法案提案要求：下载某些 AI 模型前必须通过身份核验。支持者认为这能防止具有危险能力的模型流向不当渠道；反对者担心会给开放式模型分发设置门槛、打压开源生态。法案尚处提案阶段。

### 9. 马斯克明年计划采购 2500 亿美元的英伟达芯片

**链接**：[zhihu.com/question/2119369770411757974](https://www.zhihu.com/question/2119369770411757974)

**说明**：【AI 产业】知乎热榜讨论：马斯克明年计划采购 2500 亿美元的英伟达芯片。网友追问，全世界买英伟达都要排队，为什么他能大量采购——讨论延伸到算力集中、订单排期与上下游的议价能力。

### 10. 谁来给「所有人都在造、没人真正用」的 AI 产品指个方向

**链接**：[news.ycombinator.com/item?id=51061881](https://news.ycombinator.com/item?id=51061881)

**说明**：【AI 产业】Hacker News 上一条「Tell HN」帖引发热议：作者说这是供给和需求的严重失衡——每天都有成千上万的「fire and forget slop」项目被发布，却几乎没有人在装、在用；每个小众社区的老用户都在为自己社区的「也还没人尝试」的项目写代码。作者呼吁需要一个「领头人」为这些代码指出方向，否则全靠 token 堆出来的成果很难变成价值。
