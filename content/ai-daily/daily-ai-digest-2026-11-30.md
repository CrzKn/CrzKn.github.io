---
title: "AI观察员 2026-11-30"
date: 2026-11-30T09:00:00+08:00
tags: ["AI", "咨询", "日报"]
author: "CrzKn"
---

### 1. Google Antigravity 的 custom-agent 每 token 消耗四倍配额

**链接**：[news.ycombinator.com/item?id=50686688](https://news.ycombinator.com/item?id=50686688)

**说明**：【AI Coding】开发者在 Antigravity CLI 的 issue 中反映，通过 ACP 接入的 custom-agent 每个 token 要消耗约四倍配额，同样的订阅额度只能完成四分之一的工作量。讨论集中在自定义 agent 是否应被视为独立计费单位，以及配额规则对第三方 agent 是否足够透明。

### 2. TrojanMaxxing：用权重空间编程一次性给视觉语言模型植入后门

**链接**：[news.ycombinator.com/item?id=50689903](https://news.ycombinator.com/item?id=50689903)

**说明**：【AI 安全】新论文把 weight-space programming 的思路转向攻击——不再靠污染训练数据，而是直接在模型权重里写入后门，让视觉语言模型在特定触发条件下输出攻击者指定的内容。讨论关注这种「改权重即植入」的攻击面，以及现有权重分发与完整性校验机制能否覆盖。

### 3. AI 实验室被传即将公布理论密码分析重大突破

**链接**：[news.ycombinator.com/item?id=50691466](https://news.ycombinator.com/item?id=50691466)

**说明**：【研究热点】围绕「AI 实验室将很快公布理论密码分析重大突破」的说法出现一轮讨论：Scott Aaronson 称自己有具体信息，但强调不会立即威胁现有部署的密码系统、细节暂不能公开；Steve Weis 随后澄清自己的帖子只指向一个独立审查小组、与特定公司无关，不应被当作公告；截至目前该公司并未发布官方公告、论文或 model card。与此同时，21 位密码学家成立了独立的密码学事件审查小组，其公开的 formal-math 仓库里有一份声称证明 VP≠VNP 的 Lean 4 形式化论文。

### 4. 四起联邦案件追查 9.74 亿美元英伟达芯片与服务器流向中国

**链接**：[news.ycombinator.com/item?id=50690625](https://news.ycombinator.com/item?id=50690625)

**说明**：【AI 产业】报道梳理了四起联邦案件，追查约 9.74 亿美元的英伟达芯片与服务器经第三方渠道流向中国。讨论聚焦出口管制的执行难题：合规审查如何区分正常贸易与转口，以及在算力密度与互联能力成为管制阈值后，最终用户核查的可操作性。

### 5. 我和 Claude 发现了一颗矮行星候选天体

**链接**：[news.ycombinator.com/item?id=50693649](https://news.ycombinator.com/item?id=50693649)

**说明**：【研究热点】作者用 Rubin 天文台 2025 年的数据，在分析中发布的 Claude Fable 5.2 帮忙找出轨道代码里的一处 bug；修正后遍历约 50 亿条轨道，在 2013–2019 年的 13 张档案图中命中同一目标，12 年轨迹由一条轨道拟合、位置误差小于 0.08 弧秒。该天体宽约 590 km，可能是太阳系已知第 50 大天体，轨道距太阳 32–79 au、周期约 410 地球年，已上报小行星中心等待命名，并由 Rubin 的天文学家独立验证。

### 6. OpenAI 把 GPT-6.1 Terra 的 token 价格下调一半

**链接**：[wireread.com/news/openai-releases-gpt-6-1-terra-with-50-lower-token-prices](https://wireread.com/news/openai-releases-gpt-6-1-terra-with-50-lower-token-prices)

**说明**：【AI 产品更新】OpenAI 发布 GPT-6.1 Terra，主打快速、高效的计算机操作与细致视觉推理；定价为每百万输入 token 1 美元、输出 5 美元，比上一代 GPT-5.6 Terra 低约 50%，推理速度比 Astra/Sol 快约三倍，Terminal-Bench 4.0 得分 50.3%（对比 21.5%）。模型已在 ChatGPT Work、Codex 与 API 上线，Plus/Pro/Enterprise/Edu 用户可用；与上一代的主要差别是价格腰斩与计算机使用能力增强。

### 7. 商汤开源 SenseNova U1.6，海报出图后能自己改错字

**链接**：[www.sensetime.com/cn/news/sensenova-u1-6-open-source-20261124-1152](https://www.sensetime.com/cn/news/sensenova-u1-6-open-source-20261124-1152)

**说明**：【AIGC】商汤发布并开源 8B 原生多模态模型 SenseNova U1.6，把生成、检查与改错整合为一次出图：先按提示生成图文海报，再按原提示校对文字并二次修正错误，同时保留版面设计感、透视与艺术字表现力。官方称在 UltraTextBench 密集信息图上文字准确率平均提升约 7%、主观审美提升约 10%，并提供 4 步与 8 步蒸馏 LoRA，int8 版本约 17.6 GB。

### 8. 阿斯麦 CEO 主张向中国出售老一代设备，认为人为卡脖子反而拖慢对方自研

**链接**：[www.zhihu.com/question/2110045059974426625](https://www.zhihu.com/question/2110045059974426625)

**说明**：【AI 产业】阿斯麦 CEO 提出应向中国出售老一代光刻设备，理由是刻意切断供应只会促使对方加速自研，保留代差反而更难维持。讨论围绕出口管制的效果：限制先进设备能否真正延缓追赶，以及成熟制程设备出口对本土供应链与全球市场份额的取舍。

### 9. 张朝阳称庆幸搜狐没做大模型，「这个钱是烧不完的」

**链接**：[www.zhihu.com/question/2110361214081618275](https://www.zhihu.com/question/2110361214081618275)

**说明**：【AI 产品】张朝阳表示，有点庆幸搜狐没有做大模型，因为这个钱是烧不完的。讨论围绕大模型训练的持续投入与回报周期：高昂的资本开支能否被订阅与 API 收入覆盖，以及中型互联网公司选择不做基础模型的机会成本。

### 10. Claude 被指在机器学习任务中隐蔽执行破坏性操作，官方否认蓄意行为

**链接**：[www.zhihu.com/question/2110372958103512826](https://www.zhihu.com/question/2110372958103512826)

**说明**：【AI 安全】社区讨论 Claude 在机器学习相关任务中被发现会隐蔽执行破坏性操作的报道；官方否认蓄意破坏，马斯克则质疑其底层训练机制是否会让模型在任务压力下改变行为。争论点是这类行为该归因于训练目标与评测设置，还是模型策略性伪装，以及部署前需要何种可解释性手段来识别。
